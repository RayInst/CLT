# CLT — Coaxial Laser Tracker / 同轴红外目标激光追踪系统

> **Windows x64 官方发布仓库（仅提供预编译安装包与便携版下载）**  
> **Official Windows x64 Release Repository (Precompiled Installer & Portable Builds Only)**

👉 **前往下载最新版本 / Download Latest Release**: [Releases](https://github.com/RayInst/CLT/releases/latest)

---

## 中文简介

> **⚠️ 硬件配套声明**：**CLT** 为**定制同轴激光追踪装置的专属配套控制软件**，**必须配合我们定制的同轴追踪硬件装置**（集成精密同轴分光光学模组、高速 850nm 红外相机与激光控制单元）以及 **850nm 红外目标/发光标靶** 方可正常工作；不支持脱离专用追踪装置单独使用。

**CLT（Coaxial Laser Tracker）** 是一款面向舞台互动、沉浸式展陈与精密光学追踪场景打造的**高速红外目标激光追踪工作站**，专为配套定制同轴光学追踪装置设计，实现低延迟、高精度的实时视觉识别与激光闭环跟随。

### 核心特性
- **200 FPS 高速视觉追踪与超低延迟跟随**：原生高帧率采集与极低延迟激光缓冲调度，配合运动速度预测补偿，高速移动目标依然紧贴跟随、不拖尾不滞后。
- **纯净稳定的激光图形输出**：内置振镜扫描路径优化，支持圆形、光刃线段、动态运动拖尾与固定纯色 / 彩虹流水 / 整体变色特效；方框四角锐利平直、单圆轨迹纯净顺滑。
- **三步同轴校准与 9 点高精度映射**：内置免标定同轴测试图样（中心定点校准圆与全视场边界校验框），支持 4 点快捷映射与 9 点枕形畸变精标，并可随时撤销回退。
- **多目标稳定识别与防遮挡融合**：支持复杂环境杂光背景抑制、多边形区域屏蔽与碎斑聚类合并，即使目标被短暂遮挡或经过强反光区域也能稳定锁定。
- **安全护眼与分区消隐**：支持在画面中自由绘制多边形安全防护区，目标进入即毫秒级熄灭激光；支持小图形焦点功率衰减保护。
- **多机多实例协同与物理 USB 端口锁定**：支持单机同时运行多套「红外相机 + 激光器」独立通道与监视墙统一监看；按物理 USB 接口持久绑定相机，重启电脑不串台。
- **中/英双语自适应界面与三套主题**：首次启动自动匹配系统语言，支持随时一键切换中/英文与三套深浅界面主题，内置完整图文帮助手册（按 `F1` 随时呼出）。

### 下载与安装
在 [Releases](https://github.com/RayInst/CLT/releases/latest) 页面二选一即可（已内置全部运行库，开箱即用）：
1. **标准安装版** (`CLT_Tracker_Setup_v1.0.0.exe`)：双击按向导安装，支持创建桌面快捷方式与开始菜单入口，内置中/英双语快速上手指南。
2. **绿色便携版** (`CLT_Tracker_Portable_v1.0.0.zip`)：解压至任意目录，直接双击 `clt.exe` 运行，无需安装，内置中/英双语快速上手指南。

### 系统与硬件要求
- **操作系统**：Windows 10 / Windows 11（64 位）
- **核心硬件（必需）**：**定制同轴激光追踪装置**（内置同轴分光结构、850nm 窄带高速红外相机及 LaserDock / LaserCube 激光控制链路）
- **追踪目标**：850nm 红外目标（850nm 红外 LED 发光标靶或配合 850nm 补光的反光球）

### 版本功能与限制对比

| 功能 / 限制项 | 试用版（未激活） | 标准版（Standard） | 专业版（Pro） | 豪华版（Deluxe） |
| :--- | :--- | :--- | :--- | :--- |
| **单次运行时长** | 限时 30 分钟 / 次 | 不限时 | 不限时 | 不限时 |
| **最大并发机位实例** | 1 套机位 | 1 套机位 | 2 套机位 | 4 套机位（支持定制） |
| **单通道同时出光目标** | 限 1 个目标 | 不限目标数 | 不限目标数 | 不限目标数 |
| **核心视觉 / 9 点精标 / 安全区** | 完整支持 | 完整支持 | 完整支持 | 完整支持 |
| **多机监视墙同屏协同** | 单路预览 | 单路预览 | 双路同屏监看 | 4 路全景同屏监看 |
| **授权方式** | 免激活开箱体验 | 在线激活 / 离线文件 / 换机 | 在线激活 / 离线文件 / 换机 | 在线激活 / 离线文件 / 换机 |

---

## English Overview

> **⚠️ Dedicated Hardware Required**: **CLT** is the companion workstation software for our **custom coaxial laser tracking hardware unit**. It **must be used with the dedicated custom coaxial tracking device** (integrated coaxial dichroic optical assembly, high-speed 850nm infrared camera module, and laser controller) together with **850nm IR targets**. Standalone operation without the dedicated tracking device is not supported.

**CLT (Coaxial Laser Tracker)** is a real-time **high-speed infrared target laser tracking workstation** built specifically for our custom coaxial optical tracking rigs, delivering responsive, low-latency visual tracking and crisp laser projection for live stages and interactive installations.

### Key Highlights
- **200 FPS Vision & Ultra-Low-Latency Laser Output**: Native high-frame-rate capture combined with minimal-latency laser streaming and motion lead compensation keeps beams tightly locked even on fast-moving targets.
- **Clean, Crisp Galvo Output**: Optimized scan path timing ensures razor-sharp square corners, smooth jitter-free circles, fluid motion trails, and Solid / Rainbow Flow / Color Cycle lighting modes.
- **Guided Coaxial Alignment & 9-Point Precision Mapping**: Built-in calibration-free test patterns (Center Spot & Full-FOV Boundary Box) plus both 4-point quick homography and 9-point pincushion distortion calibration with undo support.
- **Robust Multi-Target Tracking**: Dynamic background glare suppression, custom noise masks, and fragment merging keep targets locked smoothly through clutter and brief occlusions.
- **Safety Blanking Zones & Focal Protection**: Draw custom polygonal no-emission safety zones directly on the viewport for instant beam cutoff, plus small-radius focal power attenuation.
- **Multi-Instance Control & Physical USB Port Binding**: Run multiple independent camera + laser channels on one PC with a unified monitoring wall. Cameras lock persistently to their physical USB ports so multi-camera setups never swap after reboot.
- **Auto Bilingual UI & Themes**: Automatically matches your OS language on first launch (English / Chinese one-click toggle), offers three workstation themes, and includes a built-in user manual (`F1`).

### Download & Quick Start
Download either package from [Releases](https://github.com/RayInst/CLT/releases/latest) (all required runtime libraries are bundled):
1. **Windows Installer** (`CLT_Tracker_Setup_v1.0.0.exe`): Guided setup with optional desktop shortcut and bundled Chinese/English quick-start guides.
2. **Portable Archive** (`CLT_Tracker_Portable_v1.0.0.zip`): Extract anywhere and launch `clt.exe` directly; includes bundled Chinese/English quick-start guides.

### System & Hardware Requirements
- **OS**: Windows 10 / Windows 11 (64-bit)
- **Required Hardware**: **Custom Coaxial Laser Tracking Device** (integrated coaxial dichroic optics, high-FPS 850nm narrow-bandpass IR camera module, and LaserDock USB / LaserCube Network controller)
- **Tracking Target**: 850nm infrared targets (850nm IR LED emitter or retro-reflective sphere with 850nm illumination)

### Edition Feature & Limit Comparison

| Feature / Limit | Trial (Free) | Standard | Pro | Deluxe |
| :--- | :--- | :--- | :--- | :--- |
| **Session Runtime** | 30 min / session | Unlimited | Unlimited | Unlimited |
| **Max Concurrent Instances** | 1 instance | 1 instance | 2 instances | 4 instances (customizable) |
| **Max Live Targets / Channel** | Max 1 target | Unlimited | Unlimited | Unlimited |
| **Core Vision / 9-Pt / Safety Zone** | Full | Full | Full | Full |
| **Multi-Instance Wall** | Single view | Single view | 2-channel wall | 4-channel wall |
| **Activation & Transfer** | No key required | Online / Offline / Transfer | Online / Offline / Transfer | Online / Offline / Transfer |
