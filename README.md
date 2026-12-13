# OnePlus 13T（PKX110）OxygenOS 回刷 ColorOS 并回锁 Bootloader 教程

面向已刷 OxygenOS、想回到国行 ColorOS 的 OnePlus 13T 用户。使用社区 "Super Flasher COS" 线刷包（原脚本来自 FTH PHONE 1902 与 Venkay，由 docnok63、Jonas Salo & Daniel 修改），全程 fastboot/fastbootd 完成，**同时放弃 root 并回锁 Bootloader**。

> **免责声明**：刷机与回锁均有变砖风险，数据会全部清空。请先完整阅读本文，确认每一步都理解后再动手。因操作不当造成的任何损失由自己承担。

---

## 0. 这个包会做什么

`Super_Flasher_COS.bat` 的流程：

1. 在 **Fastboot 模式** 下把 ColorOS 的 boot / dtbo / init_boot / modem / recovery / vbmeta（含 system、vendor）/ vendor_boot 刷入 **a、b 两个槽位**；
2. 刷入 12 GB 的 `super.img`（含 system / vendor / product 等全部动态分区）；
3. 自动重启进入 **fastbootd**，补刷其余镜像；
4. 切换活动槽位为 a；
5. 询问是否保留国行预装（my_preload）；
6. 提示你在 recovery 里 **格式化数据（Format Data）**。

**root 不需要提前处理**：脚本会把两个槽位的 boot / init_boot / vbmeta 和整个 super 全部重刷，之后数据再被格式化，Magisk / KernelSU 自然清除。

## 1. 风险与前提

- **数据全清**：刷机后格式化一次，回锁时再清一次。开始前务必备份。
- **防回滚（anti-rollback）**：如果你手机当前的 OxygenOS 固件比本包的 ColorOS 构建更新，刷固件分区时可能被防回滚机制拦截。日志一旦出现 `FAILED` 或 `anti` 字样，**立即停止**，不要格式化、不要回锁。
- **回锁时机**：必须先确认手机能正常开机进入 ColorOS 系统，再执行回锁。带着残缺系统回锁 = 硬砖。
- 电量保持 **50% 以上**，数据线插在主机后置 USB 口，全程不要拔线。
- 如果登录了 Google 账号，刷机前先在设置里**移除账号**；如果 ColorOS 开过"查找手机"，格式化数据时会要求验证账号密码，提前记牢。

## 2. 线刷包内容

```
FlashCOS/
├── Super_Flasher_COS.bat   # 一键刷机脚本
├── super.img               # ColorOS 动态分区完整镜像（约 12 GB）
├── COS_FILES_HERE/         # ColorOS 各分区镜像（boot、vbmeta、xbl、tz、modem 等）
├── OOS_FILES_HERE/
│   └── my_preload.img      # OxygenOS 的预装镜像（用于"去臃肿"选项）
└── Platform-Tools/         # 官方 adb / fastboot
```

## 3. 手机应处的状态

开始刷机前，手机应处在 **Fastboot 模式**（黑底、显示 `Fastboot Mode` 字样的界面）：

- **不是** Recovery；
- **不是** fastbootd（脚本中途会自己重启过去）。

进入方法（二选一）：

1. 在系统里开启 USB 调试后执行 `adb reboot bootloader`；
2. **关机后按住 音量下键 + 电源键** 不放，直到出现 Fastboot 界面。

电脑上运行 `Platform-Tools\fastboot.exe devices` 能看到设备序列号，即可开始。

## 4. 刷机步骤

1. **备份完成、Google 账号已移除**。
2. 手机进入 Fastboot 模式，连上电脑。
3. 双击运行 `Super_Flasher_COS.bat`。刷 12 GB 的 `super.img` 需要几分钟，耐心等待，不要拔线。
4. 中途手机会自动重启到 **fastbootd**，手机屏幕会提示选语言，**在手机上点 English**，然后回电脑按任意键继续。
5. 回答脚本的第一个提问：

   ```
   Do you want full chinese bloat? [Y/N]
   ```

   | 选择 | 结果 |
   |------|------|
   | **Y（推荐）** | 保留 ColorOS 自带 my_preload（国行预装应用），系统为原版国行 ColorOS，可正常回锁 |
   | N | 把 OxygenOS 的 my_preload 刷进来，变成混合系统，**不适合回锁** |

6. 回答脚本的第二个提问：

   ```
   Are you flashing from ColorOS or Want to WIPE DATA?? (y/n)
   ```

   | 选择 | 结果 |
   |------|------|
   | **Y（本教程场景）** | 需要清数据——从 OxygenOS 回来、或想彻底重置时都选这个。脚本结束后手机停在 fastbootd |
   | N | 不清数据直接重启。仅在"手机本来就是 ColorOS、只是重刷同版本"时使用 |

   > 注意：第二个提示**不会显示选项字母**，直接按 `Y` 即可。

7. 脚本日志结尾应无 `FAILED`。若出现任何 `FAILED`、`anti-rollback`、`waiting for device`，**停止操作**，参见第 7 节。

## 5. 格式化数据

脚本结束后手机停在 fastbootd。新开一个命令行窗口：

```bat
cd /d D:\Downloads\FlashCOS
Platform-Tools\fastboot.exe reboot recovery
```

在 recovery 里：

1. 点 **Format Data**（格式化数据）；
2. 输入屏幕上显示的验证码，确认格式化；
3. 手机自动重启进入 ColorOS。

看到开机设置向导（"Hello"界面）即说明刷机成功。**不必走完设置向导**，直接进行回锁；回锁后还要再清一次数据，走完向导也是白走。

## 6. 回锁 Bootloader

确认手机能进入 ColorOS 开机向导后：

1. 长按电源键强制重启，黑屏瞬间按住 **音量下键 + 电源键** 进入 Fastboot 模式（或在系统里 `adb reboot bootloader`）；
2. 电脑上执行：

   ```bat
   cd /d D:\Downloads\FlashCOS
   Platform-Tools\fastboot.exe devices
   Platform-Tools\fastboot.exe flashing lock
   ```

3. 手机屏幕会出现回锁确认界面，**用音量键选择锁定，电源键确认**；
4. 手机自动清空数据并重启，之后正常完成开机设置即可。

回锁后 Bootloader 为锁定状态、AVB 验证开启，与出厂一致。

## 7. 排错

| 现象 | 处理 |
|------|------|
| 日志出现 `FAILED` / `anti-rollback` | 立即停止。多半是当前固件比本包新，被防回滚拦截，不要继续刷、不要格式化、不要回锁 |
| `waiting for device` | 数据线/驱动问题。换后置 USB 口、换线，检查 Windows 设备管理器里的 Android 驱动 |
| fastbootd 卡住不动 | 手机上选了语言但电脑端没按任意键；回脚本窗口按键继续 |
| `fastboot flashing lock` 报错 | 确认用的是包内 `Platform-Tools\fastboot.exe`（本目录自带版本较新，支持该命令）；确认手机在 Fastboot（bootloader）模式而非 fastbootd |
| 格式化数据要求验证账号 | 即 ColorOS"查找手机"功能，输入你的 ColorOS（欢太）账号密码 |
| 回锁后卡开机 | 如实无法进入系统，音量下 + 电源进 Fastboot 重新刷一遍本包，并在 recovery 里重新 Format Data |

## 8. 本包校验记录

在发布本文档前，对包内镜像做了如下核验（2026-12）：

- `boot` / `init_boot` / `vendor_boot` / `recovery` / `dtbo` / `pvmfw` 的内容摘要与其内嵌 AVB 签名描述符**逐一比对一致**，未发现被 Magisk / KernelSU 篡改的痕迹；
- `vbmeta` / `vbmeta_system` / `vbmeta_vendor` 均为 RSA 签名，`flags = 0`，**未关闭 dm-verity / AVB 校验**，可以安全回锁；
- **未核验**：`super.img` 内部的 system / vendor / product 内容、fastbootd 阶段刷入的固件分区（xbl、abl、tz 等），以及签名密钥是否为 OnePlus 官方链——因此**第 5 节"先开机确认再回锁"这一步不要省略**。

## 9. 线刷包下载

仓库体积所限，线刷包本体（`super.img` 及各分区镜像，约 13 GB）不在本仓库中，通过网盘分发：

> **网盘链接**：https://www.guangyapan.com/s/1979060614228144197_almqraYA-L1jDEAo?code=72ow
>
> 提取码：72ow

下载后请核对文件完整（`super.img` 约 12 GB），解压到任意**纯英文路径**的目录再运行脚本。

## 参考

- XDA：[Convert OnePlus 13T to 13S (PKX110)](https://xdaforums.com/t/closed-rom-pkx110-oxygenos-convert-oneplus-13t-to-13s.4743853/)
- DroidWin：[How to Convert OnePlus 13T to 13S: ColorOS to OxygenOS](https://droidwin.com/how-to-convert-oneplus-13t-to-13s-coloros-to-oxygenos)

## 许可证

本教程以 [**CC BY-SA 4.0**](https://creativecommons.org/licenses/by-sa/4.0/deed.zh)（署名-相同方式共享 4.0 国际）发布，全文见 [LICENSE](LICENSE)。

转载或改编请注明出处并链接本仓库，衍生作品需以相同协议开放。线刷包中的 ColorOS 固件镜像（`super.img` 及各分区镜像）版权归 OnePlus / OPPO 所有，脚本与刷机流程出自 [koaaN 的 XDA 原帖](https://xdaforums.com/t/closed-rom-pkx110-oxygenos-convert-oneplus-13t-to-13s.4743853/)，本许可证仅覆盖本文档的整理与写作内容。

