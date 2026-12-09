# MCU 软件接口标准调查

完整报告：[MCU Software Interface Standards：ARM、RISC-V 与 C51](MCU_Software_Interface_Standards_Report.md)。

- 自顶向下说明标准层次，以及 API、ABI、源码和工具兼容边界。
- 分别调查 ARM CMSIS、RISC-V RVM-CSI / CMSIS-like、C51 MCS51-ELL 的概念、架构、作用、交付与开发环境。
- 特别覆盖 C51 的代码空间、不同 RAM 空间、指针、overlay、栈及裁剪与测量方法。
- 独立章节给出多架构、多系列 SDK 的单仓库主线、芯片元数据、IP 驱动复用、模板生成、构建配置、版本发布和 CI 方案。
- 给出型号描述 YAML、计划建设的命令接口、包清单、新芯片接入步骤和迁移验收条件。

核验日期：2026-12-08。原始架构图保存在 `assets/`；一手资料快照及使用边界见 [本地证据说明](sources/README.md)。随附图片应与报告一起交付，以保证离线阅读。
