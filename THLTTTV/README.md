<div align="center">
  <img src="screenshot/logo.png" width="180" alt="糖葫芦T界 THLUSE Logo" style="border-radius: 24px; box-shadow: 0 10px 24px rgba(0,0,0,0.3); margin-bottom: 20px;" />
  <h1>糖葫芦T界 (THLUSE) · Apple TV 硬件诊断与显示检测终端</h1>
  <p><strong>🖥️ System Hardware Diagnostics, Real-Time Performance Monitor & Display Calibration for tvOS</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Platform-tvOS_17.0+-lightgrey?logo=apple&style=flat-square" alt="Platform" />
    <img src="https://img.shields.io/badge/Language-SwiftUI-orange?logo=swift&style=flat-square" alt="SwiftUI" />
    <img src="https://img.shields.io/badge/Localization-简体中文_%7C_English-blue?style=flat-square" alt="Localization" />
    <img src="https://img.shields.io/badge/Privacy-Zero_Data_Collection-green?style=flat-square" alt="Privacy" />
  </p>
</div>

> **📢 产品简介 / Overview：**  
> **糖葫芦T界（THLUSE）** 是一款专为 Apple TV 与 tvOS 大屏打造的系统硬件诊断、实时性能监控与大屏光学检测控制台工具，完整支持 **简体中文** 与 **English** 双语切换。  
> **THLUSE** is a dedicated system hardware diagnostics, real-time performance monitor, and big-screen display inspection console built natively for Apple TV and tvOS with full Simplified Chinese and English support.

---

## 📸 4K 实机界面预览 / Showcase

### 01 / 全息系统硬件诊断主看板 · Holographic Diagnostics Dashboard
<div align="center">
  <img src="screenshot/zh_01_diagnostics_dashboard.png" width="48%" style="border-radius: 12px; margin-right: 2%;" />
  <img src="screenshot/en_01_diagnostics_dashboard.png" width="48%" style="border-radius: 12px;" />
  <p><em>左：简体中文全息看板 · 右：English Diagnostics Dashboard（支持 Siri Remote 遥控一键焦点切换）</em></p>
</div>

### 02 / CPU & RAM 实时性能负载图表 · Live CPU & Memory Charts
<div align="center">
  <img src="screenshot/zh_02_cpu_realtime_chart.png" width="48%" style="border-radius: 12px; margin-right: 2%;" />
  <img src="screenshot/zh_03_ram_realtime_chart.png" width="48%" style="border-radius: 12px;" />
  <p><em>中央处理器核心实时占用曲线（左）与统一系统内存占用水位趋势（右）</em></p>
</div>

### 03 / 网络上下行实时带宽监测 · Real-Time Network Throughput Monitor
<div align="center">
  <img src="screenshot/zh_04_network_speed_chart.png" width="48%" style="border-radius: 12px; margin-right: 2%;" />
  <img src="screenshot/en_04_network_speed_chart.png" width="48%" style="border-radius: 12px;" />
  <p><em>实时监测 Apple TV 网络接口下行 / 上行吞吐速率，快速排查大屏网络带宽瓶颈</em></p>
</div>

### 04 / 电视大屏坏点检测 & 桌面图标定制 · Screen Test & Custom App Icons
<div align="center">
  <img src="screenshot/zh_05_screen_dead_pixel_test.png" width="48%" style="border-radius: 12px; margin-right: 2%;" />
  <img src="screenshot/zh_06_app_icon_customizer.png" width="48%" style="border-radius: 12px;" />
  <p><em>全屏六色光学坏点/漏光检测（左）与 18 款精选 tvOS 分层桌面图标实时切换（右）</em></p>
</div>

---

## 🌟 核心功能特性 / Features

### 🔍 全息硬件与系统状态看板
* **设备与系统识别**：实时读取 Apple TV 机型、tvOS 系统内核版本、持续运行时长与热控状态（Thermal State）。
* **存储与缓存管理**：直观展示磁盘已用/可用容量与本地运行缓存大小，支持**一键清理缓存碎片**。
* **遥控器状态监测**：实时显示配对 Siri Remote 遥控器的电池电量与连接状态。

### 📊 多维实时性能动态图表
* **CPU 处理器监控**：毫秒级采样多核处理器使用率，通过动态渐变折线图呈现实时负载波动。
* **RAM 统一内存监控**：精确追踪系统活跃内存、非活跃内存与总容量分配趋势。
* **网络带宽实时追踪**：实时监测网卡上下行吞吐速率与速率曲线，助您评估客厅有线/无线网络链路质量。

### 🖥️ 大屏光学显示与坏点诊断
* **全屏纯色均匀度校准**：内置 **红 / 绿 / 蓝 / 白 / 黑 / 灰** 六种标准校准色块全屏切换。
* **Siri Remote 直观交互**：轻按方向左/右键切换测试色彩，轻松排查电视 OLED / Mini-LED 面板坏点、亮点、暗斑与背光不均问题；按返回键随时退出。

### 🎨 个性化桌面图标与 Top Shelf 扩展
* **18 款内置应用图标堆栈**：支持直接在应用内无缝更换 18 套精美立体图层 Apple TV 图标（遵循 `UIApplication.shared.setAlternateIconName` 规范）。
* **tvOS 原生 Top Shelf 支持**：集成桌面顶部推荐栏扩展，支持自定义展示风格与内容样式。

---

## 🔒 隐私与本地安全 / Privacy & Security

* **100% 本地实时运算**：所有硬件指标采样、图表渲染及屏幕检测逻辑均在 Apple TV 设备本地完成。
* **零个人数据收集**：无任何外部统计追踪、广告 SDK 或后台上传行为。
* 完整条款请参阅：[糖葫芦T界 (THLUSE) 隐私政策 / Privacy Policy](PrivacyPolicy.md)

---

## 📮 技术支持与联系 / Support & Contact

* **技术支持邮箱 / Support Email**：`husanbo@gmail.com` / `hsb@myit2017.cn`
* **反馈与建议 / Feedback & Issues**：<https://github.com/never88gone/thldytv/issues>
