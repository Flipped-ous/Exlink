# DEV-ENV-02｜本轮 Codex 并行开发与全套烧录环境任务书 V1.0
2026-11-30。用户要求现在集中完成配套软件和烧录环境，并将本轮任务一次性交给Codex。复用DEV-ENV-01已验收成果，S1 R2优先交付；独立工作可并行。以下仅限当前列明范围，不自动授权后续业务、Studio A00整改、生产协议、硬件修改、真实烧录、驱动替换或代码推送。S1 R2如已完成直接提交既有包，不无理由重做。所有交付待ChatGPT独立审查及用户验收。

## 0. 开工准备
读取项目总管理分支 AGENTS.md V1.6、docs/exlink-pro/tasks/S0-06-final-acceptance.md、S1-codex-foundation-implementation.md、DEV-ENV-01-codex-environment-preparation.md、S2-simulator-detailed-design.md、S3-D-debug-tools-design.md、S5-03-common-protocol-design.md；确认各分支实际HEAD/git status/未提交文件。目标固件为嵌入式固件，模拟器为虚拟设备，手机为手机助手；独立工作目录/worktree隔离，不覆盖S1。现行ESP32基线PIO 6.1.18、espressif32 6.5.0、Arduino 2.0.14、LVGL 8.2.0；RP2040 Pico SDK 2.1.0、CH549 CH55xDuino 0.0.26/SDCC 4.2.2为既有候选证据。其他版本实际核查，不擅自升级或冻结候选。

## A｜S1 R2（P0，已授权）
按原整改任务提交 S1-foundation-review-R2.zip；包含源码/补丁、原始构建及测试日志、Safety关断失败、调压超时/未知状态、资源释放、命令优先级与状态一致性等回归证据。三构建环境、格式、静态检查、CI证据与未执行项按原任务书，不重复开发已完成部分。不将自测标为最终验收。

## B｜DEV-ENV-02 全套开发、烧录、调试及恢复环境（P0）
参考原作者复刻教程 https://blog.csdn.net/physicsexpert/article/details/145067001 、原版 https://github.com/physicsexpert/Exlink_Tool 、ExlinkPro https://oshwhub.com/expert/project_joovmbzw 、方屏固定版 https://github.com/hajimi-yzy/Exlink-Tool-Square/tree/259434f5f6addb91ea0c2b1fa0ffe756d9f4d628 。读取原始教程实际软件/烧录/驱动章节与方屏firmware/README.md，核对版本、适用板、文件哈希及授权。旧板R60、下载地址、BOOT线路及完整镜像不直接用于新板；应用OTA镜像不同于完整USB镜像。
| 子项 | 工作及无样机验收 |
|---|---|
| B01 ESP32-S3 | VS Code/PlatformIO、esptool、官方Flash Download Tool、串口监视器；验证实际版本/启动、构建、镜像类型/分区/地址检查、下载/恢复流程 |
| B02 RP2040 | Pico SDK、编译器、picotool兼容候选、BOOTSEL/UF2检查与恢复；PulseView、Zadig启动及驱动说明；原始sigrok协议兼容性与许可 |
| B03 CH549G | WCHISPTool、SDCC/CH55xDuino、USB CDC；核查DAPLink/ARM SWD、WCH-LinkUtility/MounRiver等适用工具、Keil/STM32CubeProgrammer候选及CMSIS-DAP实际兼容条件；ISP恢复；不保证所有工具均支持 |
| B04 配套软件 | PulseView、串口调试软件、原版BLE调试器、方屏参考APP、ADB；合法可得安装包/参考固件本地整理，核版本/来源/哈希/许可，记录实际启动或检查证据 |
| B05 Android | 补齐ENV-02/03 Android平台、Build-Tools、JDK、Gradle/Maven，验证Flutter候选探针实际APK构建；无样机或模拟器则安装运行单列未执行；不冻结Mobile选型 |
| B06 工具管理 | 本地统一工具目录、机器可读manifest、官方获取途径、版本、路径、哈希、许可、检测及恢复步骤；不重复安装已验收工具 |
| B07 脚本及手册 | 独立环境检测、各主控镜像检查/烧录辅助脚本、USB枚举/驱动、首板分主控验收及故障恢复文档；默认dry-run，只检查/展示命令，不访问或写入真实设备；验证错误目标、非法地址、超界、缺文件、错误哈希、错误镜像类型、取消等；实际写入能力若预留必须有明确确认与新板兼容门槛，本轮不执行 |

本轮目标是尽可能完成全部无样机准备，包括之前Android环境遗留；遇网络、付费授权、管理员权限或无法获得合法固件时，提供实际失败证据、官方获取方式、具体下一步，不能虚构完成或绕过权限。需安装商业软件时仅合法可用版本，不购买、不破解。无需样机可做实际安装、启动、版本、构建、离线镜像及脚本测试；USB驱动绑定、实际枚举、真实烧录、目标下载/采集及恢复必须等明确授权及实物。只将合法工具元数据和原创脚本/文档交付审查，不把第三方安装包/固件放入公开仓库。

## C｜S2 独立基础框架（P0）
复用DEV-ENV-01 LVGL 480×480探针，隔离宿主显示/输入/时钟/生命周期，补正常退出测试、干净依赖恢复及字体许可记录；准备确定性场景/故障注入测试设施、测试运行器、Python本地模拟服务启停/连接生命周期的独立探针。仅本机回环、测试消息与隔离测试数据，不冻结生产线级协议、鉴权、公共接口，不复制S1业务服务或另造最终UI。S1未验收前不接入R2核心、不做依赖正式接口的S2-03/04业务模型；记录后续接入点。此为独立框架任务准备，不自动授权S2全部正式业务。

## D｜RP2040/CH549前置研究（P1）
与B02/B03共享工具/证据，不重复建环境。依据S0-06 D及S3-D核查参考源码、固定SHA、文件/函数/行号、构建可复现性、USB协议、引脚差异和分发许可；RP2040 sigrok-pico GPLv3、CH549 DAP/WCH授权及完整源码缺口重点处理。只做合法独立探针与研究，未确认不替换生产固件、不分发原BIN/UF2、不烧录。明确保留/适配/独立实现选择及实际硬件待验项。

## 质量、交付与审查
严格执行AGENTS.md V1.6 §3.1：模块职责清晰、接口类型和生命周期明确、配置集中、可重复构建、有界资源、错误处理、中文用户文案、自动化测试、格式/静态检查、文档及小粒度本地提交；不硬编码个人路径、不泄漏凭据，不以大规模重构掩盖任务。可执行的CI配置/本地等价检查提供真实证据，在线CI未运行不得声称通过。独立阻塞继续其他允许项。
分别交付（可先后完成，不必等全部）：A S1-foundation-review-R2.zip；B EXLINK-DEV-ENV-02-REVIEW.zip；C S2-foundation-preparation-review.zip；D S3-15-16-research-review.zip（可引用B共享证据）。
每包包含README/任务状态逐项表（通过、失败、受阻、未执行）、原创源码或完整可复核patch、依赖及许可清单、真实命令/原始日志/截图、基准SHA/git diff --stat、测试源码及结果、SHA-256清单、遗留风险和下一步；脱敏，不含凭据、私人资料或未经许可第三方二进制。根目录可附总交付索引。严禁未经批准推送、合并、发布、烧录、改板、启动S6-A00或其他正式业务。Codex自测后由ChatGPT独立审查，用户确认最终阶段验收。

状态：用户要求集中准备环境，本任务书已准备供用户一次性转交；未实际派发或执行。C/D仅以上独立准备范围，正式业务授权另行确认。
