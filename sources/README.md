# 本地证据与图片来源

**核验日期：2026-12-08。** 本目录保存报告调查过程中直接读取的一手资料快照。部分来源通过官方 GitHub Contents / Trees / Commits / Releases API 读取；API 返回的 base64 正文经解码留存。目录树文件仅用于核对模块范围，不证明对应功能已经移植或验证。

## 版本基线

| 对象 | 本次核验结果 | 注意事项 |
| --- | --- | --- |
| CMSIS_6 正式 Release | v6.4.0，2026-10-08 发布 | 不把 `latest` 文档或 `main` 等同于该发布的逐字快照 |
| CMSIS_6 main | `0de7d9444cd869a73a2226d450e37e27d5826891`，2026-12-07 | 作为本次源码调查标识；实际 SDK 应选择自己的依赖基线 |
| CMSIS-Compiler 正式 Release | v2.3.0，2026-06-09 发布 | 标签下 Pack 描述已经列出 IAR 实现，优先于概览页仍保留的计划性表述 |
| CMSIS-Compiler main | `eba29814ecc8704a6730906318a819f894b897a5`，2026-11-18 | 基础 CMSIS Pack 与本组件单独版本化 |
| RVM-CSI main | `e2366501c5a0a3d3cccc2628159af9fda1e96279`，2026-03-06 | `header.adoc` 明确为 Development；查询 Releases 当时为空 |
| MCS51-ELL master | `745f2b7df179248f12ffea24230a53e1ea628034`，2026-08-23 | README 自报 1.1.6.0725；查询 Releases 当时为空 |
| SDCC 手册 | PDF 首页标 SDCC 4.6.4；PDF 元数据显示创建于 2026-10-29 | 首页还保留较早的文档修订宏；不据此推荐某个生产工具链版本 |

## 资料快照

| 本地位置 | 来源及用途 |
| --- | --- |
| `arm/General-index.html` | CMSIS General 用户指定页面：概念、组件和原图入口 |
| `arm/Driver-index.html` | CMSIS-Driver 用户指定页面：接口和实现交付 |
| `arm/Core-index.html` | CMSIS-Core 用户指定页面：内核能力与页面测试工具链 |
| `arm/Compiler-index.html` | CMSIS-Compiler 用户指定页面：运行库重定向及原图入口 |
| `arm/cmsis-driver-operation.html` | Driver 的生命周期、回调及 Access Struct |
| `arm/open-cmsis-pack-device.html` | Open-CMSIS-Pack 器件描述规范 |
| `arm/cmsis-tree.json` | CMSIS_6 源码目录树及官方图像路径 |
| `arm/compiler-*.md` | 取得成功的 CMSIS-Compiler 独立组件文档源码；不是对 SDK 的编译验证 |
| `arm/ARM.CMSIS-Compiler.pdsc`、`arm/ARM.CMSIS-Compiler-v2.3.0.pdsc` | 独立组件 main 与正式标签下的 Pack 描述，核对实际 IAR / GCC / Clang 条件；源码中的开发版本字段由发布脚本处理，不代替 Release 元数据 |
| `arm/cmsis-compiler-commit.json`、`arm/cmsis-compiler-releases.json` | 独立组件提交及发行元数据 |
| `riscv/readme.adoc`、`riscv/intro.adoc`、`riscv/header.adoc`、`riscv/index.adoc`、`riscv/chapter2.adoc` | RVM-CSI 规范正文与开发状态声明 |
| `riscv/gcc-riscv-options.html` | GCC 官方 RISC-V 目标选项 |
| `riscv/isa-index.html` | RISC-V 官方 ISA 规范目录 |
| `riscv/nmsis-README.md` | NMSIS 官方定位、组件和适用条件 |
| `riscv/task-group-README.md` | RVM-CSI 管理仓库只用于管理资料的说明 |
| `c51/mcs51-ell-README.md` | ELL 项目定位、架构、工具和支持边界 |
| `c51/mcs51-ell-tree.json` | ELL 源码和工程组织的核对依据 |
| `c51/sdccman.pdf`、`c51/sdccman.txt` | SDCC 官方手册及本地 `pdftotext -layout` 提取文本 |
| `*-commit.json`、`*-releases.json` | 目录根下 CMSIS_6、RVM-CSI、ELL 的 GitHub 提交及发行 API 返回记录 |
| `sdk/cmake-toolchains.html` | CMake 官方交叉工具链说明；支撑构建后端设计 |
| `sdk/git-cherry-pick.html` | Git 官方回移命令及 `-x` 来源记录说明 |

报告中还使用了直接读取的官方源文件和 API 元数据；完整来源入口在报告资料区，不能仅凭此快照目录推断已离线归档整个上游仓库。网络超时或只返回站点框架、未能读到正文的页面不作为实质结论依据。例如旧 Keil 在线帮助入口发生重定向，本报告没有将其返回的空壳页面当作 Keil 手册正文。

## 原始图像

| 本地文件 | 原始来源 | 属性及使用说明 |
| --- | --- | --- |
| `../assets/arm/cmsis-components.png` | https://arm-software.github.io/CMSIS_6/latest/General/cmsis_components_630.png | Arm 官方组件总览图，未修改 |
| `../assets/arm/cmsis-driver.png` | https://arm-software.github.io/CMSIS_6/latest/Driver/driver.png | Arm 官方驱动架构图，未修改 |
| `../assets/arm/cmsis-compiler.png` | https://arm-software.github.io/CMSIS_6/latest/Compiler/cmsis_compiler_overview.png | Arm 官方运行库重定向图，未修改 |
| `../assets/riscv/rvm-csi-bare-metal.png` | https://github.com/riscv-non-isa/riscv-rvm-csi/blob/e2366501c5a0a3d3cccc2628159af9fda1e96279/images/RVM-CSI_Bare-Metal.png | RISC-V International，CC BY 4.0，未修改 |
| `../assets/riscv/rvm-csi-with-rtos.png` | https://github.com/riscv-non-isa/riscv-rvm-csi/blob/e2366501c5a0a3d3cccc2628159af9fda1e96279/images/RVM-CSI_with_RTOS.png | RISC-V International，CC BY 4.0，未修改 |
| `../assets/c51/mcs51-ell-framework.png` | https://github.com/gevico/mcs51-ell/blob/745f2b7df179248f12ffea24230a53e1ea628034/doc/image/8051-ELL-FrameWork.png | ELL 项目原图，未修改；项目声明 Apache-2.0，具体再分发仍应核对文件及项目条款 |

原图保留各项目原始标识和内容。报告将 ELL 图中的设计范围与实际仓库实现边界分开说明；不从图中出现某模块推断该模块在某器件上已经可用。Mermaid 图是报告自己的解释和建议，不属于上述原图。

## 验证边界

- 本次是资料研究和文档交付，不是目标芯片 SDK 移植或认证。
- 未安装或运行目标 MCU 工具链，未取得目标芯片内存地图，未做 Flash / RAM / 栈 / 周期测量。
- 报告资源矩阵是可执行测试方案，不是实测结果。
- 多系列 SDK 章节为拟实施方案；型号、配置和发布号为示例，`tools/sdk.py` 为待建设工具接口。
- 新增 YAML 示例已检查语法、系列引用、外设实例子集和容量一致性；配置生成器、构建后端和目标硬件验证待实施。
- 已执行报告格式校验和本地链接 / 图片完整性检查；正文表格、引用定义及六张 PNG 文件检查通过。
- 本地没有 Mermaid 模块或 Mermaid CLI；未进行 Mermaid 解析与图像渲染验证，图的组织和语法仅人工检查。
- 在对外重新发布资料快照或原图前，应核查各来源许可和再分发条件；此目录不是一份默认可任意再授权的 SDK。
