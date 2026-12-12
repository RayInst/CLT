# CLT — Coaxial Laser Tracker / 同轴红外目标激光追踪系统

> **Windows x64 官方发布仓库（仅提供预编译安装包与便携版下载）**  
> **Official Windows x64 Release Repository (Precompiled Installer & Portable Builds Only)**

👉 **前往下载最新版本 / Download Latest Release**: [Releases](https://github.com/RayInst/CLT/releases/latest)

---

## 中文简介

**CLT（Coaxial Laser Tracker）** 是一款面向舞台互动、沉浸式展陈与精密光学追踪场景打造的**高速红外目标激光追踪工作站**。软件专为同轴二色镜光学结构设计，配合高速红外相机与 LaserDock / LaserCube 激光控制卡，实现低延迟、高精度的实时视觉识别与激光闭环跟随。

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

### 系统要求
- **操作系统**：Windows 10 / Windows 11（64 位）
- **相机**：支持 UVC 的高速 850nm 红外工业相机（需配合 850nm 红外窄带滤光片与 850nm 红外目标/光源）
- **激光设备**：LaserDock（USB）或 LaserCube（网络）

---

## English Overview

**CLT (Coaxial Laser Tracker)** is a real-time **high-speed infrared target laser tracking workstation** designed for live stages, interactive installations, and coaxial dichroic mirror optical rigs. Paired with high-FPS UVC infrared cameras and LaserDock / LaserCube controllers, CLT delivers responsive, low-latency visual tracking and crisp laser projection.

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

### System Requirements
- **OS**: Windows 10 / Windows 11 (64-bit)
- **Camera**: High-FPS UVC 850nm infrared camera (with 850nm narrow-bandpass filter and 850nm IR targets/markers)
- **Laser Hardware**: LaserDock (USB) or LaserCube (Network)
