# 清静 · AiGoodBro

帮助关闭安卓手机里有开关的系统广告、推荐内容、营销通知，以及支持的快应用跳转和广告组件。打开即是「一键清静」，自动处理已适配的项目，确认后执行；其他功能收进「更多」。成功清理后会用默认浏览器打开 https://aigoodbro.com，每轮一次。

**1.0.5 · 1112v1** 提供 Mac Apple 芯片与 Intel 版、Windows 安装版与便携版、Android arm64 签名版。下载只认本仓库 [Releases](https://github.com/BLACKIELF/qingjing-aigoodbro/releases)。

「一键清静」沿用超级清静模式，自动处理已适配的广告项，无需逐项选择。开始前备份，跳过未适配的机型脚本，保留服务通知和受保护组件。启动后在后台检查一次更新；需要时可在「更多 → 检查更新」手动检查。发现新版后由你决定是否下载和安装，不在后台自动下载。Windows 与安卓安装前核验文件摘要及应用身份；当前 Mac 包没有 Developer ID 签名，提供 DMG 手动安装入口。

## v1.0.5 新增支持

| 机型 | 型号 | 系统 | 适配与验证范围 |
|---|---|---|---|
| 一加 16 | `PYB110` | ColorOS 17 / Android 17 | 新增专用脚本。上游记录整轮执行及重复执行 |
| 真我 GT5 Pro | `RMX3888` | ColorOS 15 / Android 15 | 新增专用脚本，路径来自报告者。脚本整轮待验证 |
| REDMI K90 | `2510DRK44C` | HyperOS 4 / Android 17 | 新增型号匹配，与小米 18 Pro Max 共用脚本。社区记录九段中八段直接跑通，主题段另有条件 |
| 华为 Pura X Max | `HOP-AL10` | HarmonyOS 7.0.0.111 | 新增 Mac / Windows 原生鸿蒙 USB 通道，要求 API 20 及以上。规则来源为上游在该机的实测 |
| 一加 Ace 2 Pro | `PJA110` | ColorOS 14 / Android 14；ColorOS 16 / Android 16 | ColorOS 14 有部分记录。新增 ColorOS 16 脚本，覆盖搜索、商店和浏览器，待真机验证 |
| OPPO Find N6 | `PLP120` | ColorOS 16；ColorOS 17 / Android 17 | ColorOS 16 有部分记录。ColorOS 17 补充小布建议和游戏中心入口，待复测 |

验证记录来自上游维护者或社区。本分支未对这些新增适配做真机清理复测。

## 全部适配机型

v1.0.5 共收录 **46 个安卓型号**，均有本型号脚本或可直接匹配的共用脚本，另有上表中的 **1 个原生鸿蒙机型**有上游实测记录。下表与上面的新增支持表合起来是完整清单。可在手机「关于本机」中核对型号和系统。

| 机型 | 型号 | 系统 | 适配与验证范围 |
|---|---|---|---|
| 荣耀 Magic V Flip2 | `CLE-AN00` | MagicOS 10 / Android 16 | 台账有部分验证记录 |
| 荣耀 | `PNM-AN10` | MagicOS 10 | 台账有部分验证记录 |
| 荣耀 | `WKL-AN20` | MagicOS 11 / Android 17 | 台账有部分验证记录 |
| 魅族 21 Pro | `MEIZU 21 Pro` | Flyme 12.6 / Android 16 | 台账有部分验证记录 |
| 一加 Ace 2 | `PHK110` | ColorOS 15 / Android 15；ColorOS 16 / Android 16 | 台账有部分验证记录 |
| 一加 13T | `PKX110` | ColorOS 16 / Android 16 | 台账有部分验证记录 |
| 一加 Ace 6T | `PLR110` | ColorOS 17 / Android 17 | 台账有部分验证记录 |
| 一加 15T | `PLZ110` | ColorOS 17 | 台账有部分验证记录 |
| OPPO Find N5 | `PKH110` | ColorOS 17 | 台账有部分验证记录 |
| OPPO Find X8s | `PKT110` | ColorOS 17 / Android 17 | 台账有部分验证记录 |
| OPPO Find X9 Pro | `PLG110` | ColorOS 16 / Android 16 | 台账有部分验证记录 |
| OPPO Find X9 Ultra | `PMA110` | ColorOS 17 / Android 17 | 台账有部分验证记录 |
| OPPO Find X10 Pro Max | `PMX110` | ColorOS 17 / Android 17 | 台账有部分验证记录 |
| 真我 GT Neo5 SE | `RMX3700` | ColorOS 16 / Android 16 | 台账有部分验证记录 |
| REDMI Note 12 Turbo | `23049RAD8C` | HyperOS 3 / Android 15 | 台账有部分验证记录 |
| REDMI K70 | `23113RKC6C` | HyperOS 3 / Android 16 | 台账有部分验证记录 |
| REDMI K70 Pro | `23117RK66C` | HyperOS 3 / Android 16 | 台账有部分验证记录 |
| REDMI Note 14 5G | `24094RAD4C` | HyperOS 3 / Android 16 | 台账有部分验证记录 |
| REDMI K80 Pro | `24122RKC7C` | HyperOS 3 / Android 16 | 台账有部分验证记录 |
| REDMI K80 至尊版 | `25060RK16C` | HyperOS 2 / Android 16 | 台账有部分验证记录 |
| REDMI Note 14 Pro | `24090RA29C` | HyperOS 3 | 台账有部分验证记录 |
| REDMI K90 Pro Max | `25102RKBEC` | HyperOS 4 / Android 17 | 台账有部分验证记录 |
| REDMI K90 至尊版 | `M332BF` | HyperOS 4 / Android 17 | 台账有部分验证记录 |
| 三星 Galaxy Note10+ 5G（国行） | `SM-N9760` | One UI 4 | 台账有部分验证记录 |
| iQOO Neo 系 | `V1986A` | Funtouch OS 13 / Android 12 | 台账有部分验证记录 |
| vivo | `V2303A` | OriginOS 7 / Android 17 | 台账有部分验证记录 |
| vivo | `V2309A` | OriginOS 6 / Android 16 | 台账有部分验证记录 |
| iQOO | `V2324HA` | OriginOS / Android 16 | 台账有部分验证记录 |
| vivo | `V2361A` | OriginOS / Android 16 | 台账有部分验证记录 |
| vivo | `V2417A` | Android 16 | 台账有部分验证记录 |
| vivo X Fold6 | `V2545A` | OriginOS 6 Fold / Android 16 | 台账无真机验证记录 |
| vivo X300 Ultra | `V2547A` | OriginOS 7 / Android 17 | 台账有部分验证记录 |
| vivo X300 Ultra 卫星通信版 | `V2547DA` | OriginOS 6 / Android 16；OriginOS 7 / Android 17 | 台账有部分验证记录 |
| 小米 13 Ultra | `2304FPN6DC` | HyperOS 3 / Android 16 | 台账有部分验证记录 |
| 小米 14 Pro | `23116PN5BC` | HyperOS 3 / Android 16 | 与小米 13 Ultra 共用脚本，有社区记录 |
| 小米平板 7 | `2410CRP4CC` | HyperOS 2 / Android 15 | 台账有部分验证记录 |
| 小米 15 | `24129PN74C` | HyperOS 3 / Android 16；HyperOS 4 / Android 17 | 台账有部分验证记录 |
| 小米 MIX Flip 2 | `2505APX7BC` | HyperOS / Android 16（合盖外屏） | 台账有部分验证记录 |
| 小米 17 Ultra（标准版） | `2512BPNDAC` | HyperOS 4 / Android 17 | 台账有部分验证记录 |
| 小米 18 Pro Max | `M154FF` | HyperOS 4 / Android 17 | 台账有部分验证记录 |
| 小米 18 Fold | `2608BPX34C` | HyperOS 4 / Android 17 | 与小米 18 Pro Max 共用脚本，有社区记录 |

安卓验证范围以 [上游脚本台账](recipes/verified.toml) 和各机型记录为准。台账按脚本及系统版本记录覆盖情况。同型号的其他系统版本仍需检查实际匹配结果，共用脚本的验证记录按机型区分。

未列出的安卓型号可根据检测结果使用通用功能，也可查阅[各品牌手动清单](docs/清单/README.md)。原生鸿蒙的连接条件见[鸿蒙适配说明](harmony/README.md)。

## Mac

- Apple 芯片（M1 及以后），最低系统版本以包内检查结果为准；本版未公证。
- 打开开发者选项与 USB 调试，用能传数据的数据线连接手机，在手机上完成调试授权。
- 首页点「一键清静」，检测设备并确认后执行；连接多台手机时先选目标手机。不要操作手机干扰脚本。
- 系统应用只采用允许的挂起方式；不 root、不解锁、不刷机、不修改系统分区。
- 营销通知、快应用、广告组件有还原入口；App 内的开关按清单手动打开。

## Android

- Android 11 及以上可用内置无线调试配对；Android 8–10 需自行准备已授权的 Shizuku。
- 首次连 Wi-Fi，跟随引导打开开发者选项和无线调试并完成配对。
- 有后台屏支持时可以继续用手机；提示不要碰手机时请等待。
- APK 使用本项目独立签名和应用 ID，可与原版并存。卸载会删除本 App 的备份与授权，不会自动撤销系统改动。

## 范围

- 系统广告、广告跟踪、热榜、负一屏资讯、部分浏览器和商店推广。
- 按通知渠道处理营销信息，保护订单、物流、聊天等服务通知。
- 具体项目依赖机型、系统及机型脚本。第三方 App 自带的开屏广告不在范围内；无关闭开关的内容无法保证消失。
- Mac / Windows 新增原生鸿蒙 HDC 通道，仅接受 API 20 及以上已授权 USB 设备；规则来自 Pura X Max（HOP-AL10）HarmonyOS 7.0.0.111 的上游记录，本项目未做鸿蒙真机复测。安卓 APK 仅用于安卓设备。
- 没有实际手机结果时，不宣称整机去广告验证通过。

## 隐私与反馈

诊断只在本机预览、复制，不向原项目服务器上传。自行提交 GitHub 反馈前请再检查内容。软件内提供官网现用的企业微信客服二维码，由你主动打开扫码。设备备份保存在本项目独立数据目录，不覆盖原版数据。

## 开源与构建

本项目为 MIT 开源软件的衍生版本。原始项目、作者说明和完整许可可在软件的“关于清静”中查看；源码保留原始 [MIT LICENSE](LICENSE)。

- Mac：`gui/build_mac.sh`（需要 uv、macOS 构建环境）。
- Android：见 [Android 构建说明](android/README.md)；正式签名存于忽略目录或本仓库 Actions Secrets，不提交密钥。
- 设备无关测试：Python 3.13，安装 `requirements.txt`，`npm ci`，`python -m unittest discover -s tests`。

本仓库不承诺每台机型均已验证；构建、桌面界面测试和真机执行分别报告。
