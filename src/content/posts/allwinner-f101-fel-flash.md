---
title: "Windows 11 下全志 F101 的固件烧录：驱动签名限制与 xfel 方案"
pubDatetime: 2026-12-05T02:00:00+08:00
tags:
  - 嵌入式
  - 全志
  - F101
  - 踩坑记录
description: "全志 F101 板卡在 Windows 11 上无法加载官方 USB 驱动（Code 39）。本文分析其签名证书与内核驱动策略层面的原因，并给出基于 xfel 的完整烧录与校验流程。"
---

## 引言

手上有一块 YuzukiNeko（全志 F101S3）开发板，要烧录固件。

![YuzukiNeko 开发板实物图](../../assets/images/f101-board.jpg)

按教程打开 LYNX Imager：

![LYNX Imager 未检测到烧录设备](../../assets/images/f101-lynx-no-device.png)

装完驱动还是不认，设备管理器里顶着黄色感叹号：

![设备管理器里的 Code 39](../../assets/images/f101-code39.png)

折腾一晚上，结论：**不是板子坏了，也不是操作不对，是 Win11 的驱动签名策略和一颗 2013 年的驱动八字不合。正解是换工具。**

---

## 一、板子没坏

能识别出 `VID_1f3a / PID_efe8` 就说明芯片活着——这个标识只有 BROM 报得出来。芯片真坏了，插上电脑什么都不会出现。

后来用 xfel 读到：

```text
AWUSBFEX ID=0x00193700(F101) dflag=0x44 dlength=0x08 scratchpad=0x00020000
Found spi nor flash 'SFDP' with 16777216 bytes
```

一直进 FEL 也不是故障：SPI NOR 里没有可启动固件时，BROM 就停在 FEL 等命令。这是设计行为。

---

## 二、驱动为什么加载不了

驱动其实装上了——`pnputil` 报"已成功添加驱动程序程序包""驱动程序包已安装在设备上"。但设备是 **Code 39**：匹配成功，内核拒绝加载。

Code Integrity 日志：

```text
3004  文件哈希在系统目录中找不到
3077  未满足 Authenticode 签名级别要求 (Policy ID:{8f9cb695-...})
```

签名信息：

| 项目 | 值 |
| --- | --- |
| 签名者 | Allwinner Technology Co.,Ltd. |
| 有效期至 | **2014-01-22** |
| 中间 CA | VeriSign Class 3 Code Signing 2010（2020-02-08 过期） |
| `.cat` | 不含该 `.sys` 的哈希（`0xE000024B`） |

微软 2015-07-29 就终止了内核驱动的旧交叉签名，而 Win11 要求内核驱动必须有微软签名。**所以这不是"缺驱动"，是"驱动被拒绝加载"。**

---

## 三、试过的路

| 尝试 | 结果 |
| --- | --- |
| `bcdedit /set testsigning on` | ❌ WDAC 驱动策略优先级更高 |
| 重装官方最新驱动包 | ❌ "最新"就是 2013 年那版 |
| 第三方重打包驱动 | ❌ 同一个驱动 |
| Zadig 换 WinUSB | ⚠️ 驱动能装、能读芯片，但工具写不进去 |
| 安全模式安装 | ❌ 同样被拦 |
| 关闭内存完整性 | ➖ 本来就关着 |

安全模式那条最有价值：照样被拦，说明不是启动期服务或内存完整性的问题。

---

## 四、顺便记一下 LYNX Imager 的问题

这些跟驱动签名无关，是工具本身的问题。

**1. 能识别设备，但烧不进去**

绑好 WinUSB 后它反而能认出板子了：

![LYNX Imager 检测到设备](../../assets/images/f101-lynx-detected.png)

点烧录一秒内失败，写入 0 字节：

```text
phase: raw_bootstrap_vendor_fes
Failed to open device: USB transfer failed
```

**2. 设备定位自相矛盾**

`openixcli 0.2.11` 内部有两套互相打架的定位：

| 来源 | 位置 |
| --- | --- |
| `openixcli scan` | `libusb:0:7` |
| `spinor-readback` 实际能打开 | **`libusb:1:3`** |
| LYNX 传给 `raw` 的参数 | `pciroot(0)#pci(1400)#usbroot(0)#usb(3)` |

同一个程序，读取路径能完整跑通 FEL 引导、下载 606 KB U-Boot、进入 FES；写入路径却连设备都打不开。十种定位格式全试过，无一成功。

**3. 安装驱动会伪造一个根设备**

```text
Instance ID        : ROOT\USB\0000
Device Description : USB Device(VID_1f3a_PID_efe8)
```

`ROOT\` 前缀说明它不是真实 USB 设备。副作用：拔线也不消失、一直挂着黄色感叹号、按 `InstanceId` 搜 `VID_1F3A` 找不到它（得按设备描述匹配）。清掉要用 `pnputil /remove-device ROOT\USB\0000`。

**4. 会自动把驱动装回来**

Lynx Imager / OpenixSuit 在后台运行，一检测到 FEL 设备就自动装 `usbUDisc`，手动删了过会儿又回来。

---

## 五、正解：xfel

官方文档写的工具是 `xfel`，基于 libusb，**不需要那个内核驱动**。

先用 Zadig 给 `1f3a:efe8` 绑 **WinUSB**（默认是 `libusbK`，要手动改，否则工具打不开设备）：

![Zadig 绑 WinUSB](../../assets/images/f101-zadig-winusb.png)

`winusb.sys` 是微软签名，Win11 不拦，死结就此绕开。

```bash
xfel version          # AWUSBFEX ID=0x00193700(F101) ... scratchpad=0x00020000
xfel spinor           # Found spi nor flash 'SFDP' with 16777216 bytes
xfel spinor write 0 image.img
xfel spinor read 0 <字节数> readback.bin
xfel reset
```

几个要点：

- **进 FEL 要按住 FEL 键上电**。Flash 里有有效固件时不会自动进 FEL。
- 核对芯片 ID `0x00193700`。`0x00191800`（V881）是另一个目标，不能混。
- **必须读回比对 SHA-256**——官方文档明确说部分失败仍返回退出码 0：

  ```text
  原镜像: 1674d504456301b57e5a09a1887e78677e3c31c6da565d24c3f8e4e2722eb7af
  读回  : 1674d504456301b57e5a09a1887e78677e3c31c6da565d24c3f8e4e2722eb7af
  ```

- 复位后设备从 USB 消失（`Disconnected`）是**成功标志**，说明 BROM 跳去执行 Flash 里的固件了。
- 镜像合法性：偏移 `0x04` 处应有 `eGON.BT0`。

---

## 六、经验

1. **Code 39 ≠ 缺驱动**。Code 28 是没驱动，Code 39 是加载被拒。前者装驱动就好，后者装一万遍也没用。
2. **`testsigning` 不是万能钥匙**。WDAC 优先级更高，安全模式也一样。
3. **先看官方文档用什么工具**。我抓着 GUI 不放，绕了很久。
4. **能识别设备 ≠ 能烧录**。这是两条完全不同的代码路径。
5. **烧完必须读回校验**。工具报"成功"不算数。
6. **板子没那么容易坏**。BROM 在 ROM 里，还能被识别就还有救。
