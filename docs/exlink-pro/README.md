# EXLINK PRO 2.0｜整机开发管理入口

状态（2026-12-04）：S0-06及DEV-ENV-01阶段验收通过；S1 R2待独立复审，DEV-ENV-02集中准备任务已确认，实际交付待取得。S3/S5设计方向确认，S4 A01–A11初稿确认，详细UI随开发迭代；下一设计线Studio UI。正式业务授权、硬件/许可/OTA实测风险仍开放。

## 模块分支

- [硬件](https://github.com/Flipped-ous/Exlink/tree/%E7%A1%AC%E4%BB%B6%E8%AE%BE%E8%AE%A1)（硬件设计）
- [设备固件](https://github.com/Flipped-ous/Exlink/tree/%E5%B5%8C%E5%85%A5%E5%BC%8F%E5%9B%BA%E4%BB%B6)（嵌入式固件）
- [Studio](https://github.com/Flipped-ous/Exlink/tree/%E8%B0%83%E8%AF%95%E5%8A%A9%E6%89%8B)（调试助手，Electron基础工程与未验收功能原型）
- [EXLINK Mobile](https://github.com/Flipped-ous/Exlink/tree/%E6%89%8B%E6%9C%BA%E5%8A%A9%E6%89%8B)（手机助手）
- [Simulator](https://github.com/Flipped-ous/Exlink/tree/%E8%99%9A%E6%8B%9F%E8%AE%BE%E5%A4%87)（虚拟设备）
- [分支管理规范](branches.md)
- [Codex 全局开发规范](../../AGENTS.md)
- [Codex 开发任务书模板](codex-task-template.md)
- [公共协议](../../protocol/)
- [第三方参考](../../third_party/)
- [项目资料索引与最新来源](sources/README.md)
- [R4 后续决议](sources/latest-decisions.md)
- [S0-05 参考固件审计](source-audit.md)
- [S0-06 Codex Arduino 技术栈与可靠性验证任务书](tasks/S0-06-codex-feasibility.md)
- [软件架构评审稿](architecture.md)
- [S0-08 固件工程目录与依赖规范](firmware-layout.md)
- [S0-09 FreeRTOS 任务与调度设计](firmware-tasks.md)
- [S0-10 硬件资源管理](firmware-resources.md)
- [S0-11 内存与 Flash](firmware-memory.md)
- [S0-12 模块通信与事件机制](firmware-events.md)
- [S0-13 精简电源安全状态机](firmware-safety.md)
- [S0-14 设备通信协议与双无线OTA](../../protocol/device-protocol.md)
- [S0-15 LVGL与组件化联合工作台](firmware-ui.md)
- [S0-16 系统配置与数据存储](firmware-storage.md)
- [S0-17 系统启动与低功耗管理](firmware-power-management.md)
- [S0-18 OTA详细实现设计](firmware-ota.md)
- [S0-19 虚拟设备与模拟测试](simulator-design.md)
- [S0-20 EXLINK Mobile 手机助手架构](mobile-design.md)
- [S0-21 EXLINK Studio 集成架构](studio-integration.md)
- [S0-22 总体复审与开发任务拆分](development-plan.md)
- [S1-01 固件基础工程详细设计](tasks/S1-01-foundation-design.md)
- [S1-02 BSP板级支持包详细设计](tasks/S1-02-bsp-design.md)
- [S1-03 HAL硬件抽象层详细设计](tasks/S1-03-hal-design.md)
- [S1-04 日志与系统诊断详细设计](tasks/S1-04-logging-diagnostics-design.md)
- [S1-05 命令、事件与状态管理详细设计](tasks/S1-05-events-state-design.md)
- [S1-06 至 S1-10 基础工程合并设计](tasks/S1-06-10-foundation-review.md)
- [S0-06A 最小工程交付证据审查摘要](tasks/S0-06A-review-summary.md)
- [S2 虚拟设备合并详细设计](tasks/S2-simulator-detailed-design.md)
- [S3-A 数控电源功能设计](tasks/S3-A-power-design.md)
- [S3-B 测量系统功能设计](tasks/S3-B-measurement-design.md)
- [S3-C 信号工具功能设计](tasks/S3-C-signal-tools-design.md)
- [S3-D 调试工具功能设计](tasks/S3-D-debug-tools-design.md)
- [S3-E 系统管理功能设计](tasks/S3-E-system-management-design.md)
- [S0-06 最终阶段验收与开发基线](tasks/S0-06-final-acceptance.md)
- [S1 Codex无样机实施任务书](tasks/S1-codex-foundation-implementation.md)
- [S5-01 无线连接及设备发现](tasks/S5-01-connectivity-design.md)
- [S5-02 设备配对、鉴权与多端控制](tasks/S5-02-auth-multiclient-design.md)
- [S5-03 公共通信协议](tasks/S5-03-common-protocol-design.md)
- [S5-04 实时数据传输与断连恢复](tasks/S5-04-stream-recovery-design.md)
- [S5-05 固件与自定义桌宠资源OTA](tasks/S5-05-ota-pet-design.md)
- [阶段任务与进度](roadmap.md)

## 管理规则

每项固件任务先查两套参考源码，记录固定版本、文件/函数/行号、现有行为、缺陷、新板差异及授权；优先保留成熟行为并最小适配，必要时独立实现。没有源码或授权时明确缺口，不假称已读取或可复用；不为分层而重复封装或重写。方屏为主要软件技术参考，ExlinkPro 为 MP28167 等电源和原硬件工具参考。

设计经用户明确确认后提交；常规技术细节可合并评审，重大功能、UI交互、硬件、安全及技术选型变更和最终验收由用户决定。确认不授权未确认设计或代码实施。

所有用户可见界面统一简体中文，包括设备 LVGL、手机 EXLINK Mobile、电脑 Studio、虚拟设备界面、设置/系统诊断、OTA、弹窗、错误及状态提示。USB、Wi-Fi、BLE、PWM、I²C、UART 等标准缩写及品牌名称可保留；内部代码标识符、协议字段、错误码仍用英文，界面映射中文文案。集中管理文案及中文字体，嵌入式优先验证字库裁剪、缺字及内存占用；首版不额外增加多语言切换。

每个任务记录版本、变更、依赖、遗留问题及测试证据。区分需求规划、架构确认、详细设计、代码初步实现、功能测试、用户验收、正式完成；构建、模拟及实物测试证据单独记录，未通过必要验收不得标记完成。最终硬件网表是 GPIO 和接口的依据。具体依赖版本须在兼容性及编译验证后冻结；已确认的 Arduino 框架不得自行变更。

当前仓库公开；内部硬件文件、采购资料、密钥及未获许可的第三方固件不纳入本次提交。

## 开发分工

ChatGPT 负责需求、架构、任务书与审查；Codex 负责代码实现、构建和测试；用户负责最终决策与硬件验收。开发前须读取全局规范及当前任务书。

手机助手对外名称为 EXLINK Mobile（原 EXLINK Companion），工程目录仍为 companion/，中文分支名仍为手机助手；历史资料中的 Companion 指同一产品。

## Studio 当前前置任务
[S6-A00 工程治理与核心架构重构（Codex任务书）](tasks/S6-A00-studio-foundation-refactor.md)。优先于Studio新业务开发，待实际实现与验收。

## 并行开发环境准备
[DEV-ENV-01 环境准备任务书与阶段验收](tasks/DEV-ENV-01-codex-environment-preparation.md)：2026-11-30用户确认阶段验收通过；LVGL最小PC探针已具备运行证据，Android构建/Studio退出等遗留按对应任务跟踪。S1 R2待独立复审，S2正式实施及A00整改尚未启动。

## 当前并行任务及设计入口
[DEV-ENV-02 集中开发与全套烧录环境任务书](tasks/DEV-ENV-02-parallel-development-and-flashing.md)：用户确认A/B/C/D范围，待转交及实际交付。设备端[S4 UI初稿](firmware-ui.md) A01–A11已确认，详细UI开发时迭代；下一设计线Studio UI。
