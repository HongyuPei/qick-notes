# QICK 量子测控系统｜从一次脉冲实验读懂整个仓库

[直接查逐文件索引](#ch14)　·　[跟读编译案例](#ch04)　·　[XY8 相位示例](#ch11)　·　[tProc v2 与 XY8 全流程](#xy8-tproc-v2)

**版本基准**　[openquantumhardware/qick · 5fd628d](https://github.com/openquantumhardware/qick/tree/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d)　·　软件包 0.2.458　·　2026 年 12 月 19 日的 main 提交

QICK 把一台可编程微波源、数字时序发生器、相干接收机和能根据测量结果分支的小型实时处理器，组合在一块 RFSoC 开发板上。读这个工程最有效的办法，是追踪一个具体的问题。给定一个 500 MHz、相位 90°、宽度 100 ns 的脉冲，谁决定它什么时候发出，谁把它变成一串 DAC 样点，谁又把返回信号变成一个复数？

本导读沿这条路径展开。先读第 1–3 章建立整体认识，第 4 章有可复现的编译结果。第 5–7 章解释软件、时间与测量，第 8–10 章下到处理器、信号链和板级工程。第 11–13 章用于部署、排查和选读，最后按真实路径列出 1,572 个文件。

> 范围说明　依据固定提交的完整 Git 树、源码、文档、Notebook 与三份硬件描述文件编写。核对了三个 tProc v2 程序的离线编译。文中的数字会区分配置值、编译值与推算值。未连接开发板，未进行 Vivado 综合、RTL 波形仿真或射频测量。逐文件索引覆盖全部路径，重复生成物、图片、压缩包和二进制按工程用途说明，部分条目依据命名和引用关系归类。



**分章阅读**

- [01　根 README 的中文总结](#ch01)
- [02　从物理实验到仓库目录](#ch02)
- [03　先看一次完整的程序生命周期](#ch03)
- [04　把 500 MHz 脉冲编译到底](#ch04)
- [05　Python 软件层逐文件精读](#ch05)
- [06　实验程序里最容易混淆的量](#ch06)
- [07　读出数据怎样成为实验结果](#ch07)
- [08　tProc 怎样把一条脉冲命令变成定时输出](#ch08)
- [09　射频信号链｜从一条脉冲命令追到 DAC，再从 ADC 追回一个 I/Q 点](#ch09)
- [10　板级工程与仿真｜追踪一条真实的发射、接收和反馈路径](#ch10)
- [11　从实验需求反查文件](#ch11)
  - [11.3　tProc v2 架构详解｜从 XY8 的一行 Python 追到 DAC 输出](#xy8-tproc-v2)
- [12　部署、维护与排错](#ch12)
- [13　各级 README 摘要和建议阅读顺序](#ch13)
- [14　逐文件索引](#ch14)

<a id="ch01"></a>

## 01　根 README 的中文总结

### 1.1 项目交付了什么

[根 README](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/README.md) 把 QICK 展开为 Quantum Instrumentation Control Kit。项目面向多种量子系统的控制与读出，硬件基础是 Xilinx RFSoC。开发板提供高速模数／数模转换、可编程逻辑与处理系统。可选射频前端承担外部信号调理。使用者可以从预编译固件和 Python 示例开始，也可以重构 FPGA 数据通路。

| README 主题 | 要点 | 对使用者的实际影响 |
|---|---|---|
| 开发板 | 正式列出 ZCU111、ZCU216、RFSoC4x2，作者倾向后两款新一代板卡 | 型号相同也可能加载完全不同的工程，查清通道和 tProc 代际再选教程 |
| 固件 | 提供 FPGA 设计、可复用 IP 和预编译镜像 | 只改脉冲、延时、扫描参数时通常无需重跑 Vivado |
| 软件 | `qick` 包提供程序编写、硬件驱动和测量接口 | PC 可以参与程序构建，实物访问由板上 PYNQ 完成 |
| 示例与文档 | 入口包括 Jupyter、[官方文档](https://docs.qick.dev/) 和 [快速入门](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/quick_start.rst) | 首页链接到传统示例，v2 教程另放在文档源目录 |
| 兼容性 | 主线持续更新，API 及演示之间可能短时失配。此版明确不支持 PYNQ 3.1 | 复现实验时固定镜像、Python 包和教程的版本，保留配置快照 |
| 版本号 | 采用 major.minor.PR，末段跟随合并的 PR 号，可能跳号甚至减小。新 minor 的标签形如 major.minor.0 | 实验记录同时留 Git 提交号。正式标签强调示例、库、板卡镜像相互匹配并附迁移说明 |
| 参与与引用 | 通过 GitHub Issues、Fork 和 PR 参与，Python 遵循 PEP 8。项目采用 MIT 并声明继续开放 | [CITATION.cff](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/CITATION.cff) 给出首选论文，DOI 为 [10.1063/5.0076249](https://doi.org/10.1063/5.0076249)。嵌入的 IPQ 工具有自己的 BSD 3-Clause 文件 |

根 README 适合判断项目范围。若要实际使用，下一步查的是板上已经装了哪些功能。仓库提供某个 IP 的源码，只说明可以把它集成进设计。特定固件的可用通道、缓存、相位复位和触发口，要看该设计的硬件描述以及程序读到的配置。

### 1.2 同一仓库中几个容易混淆的版本号

| 看到的名称 | 版本属于谁 | 如何核实 |
|---|---|---|
| `0.2.458` | Python 软件包 | `qick_lib/qick/VERSION` 与 `qick.__version__` |
| `ZCU216` | RFSoC 开发板型号 | `soc.get_cfg()['board']` |
| `tProc v1 / v2` | 实时处理器的指令集和程序接口 | `soc.get_cfg()['tprocs'][0]['type']` |
| `revision=27` | 特定 tProc v2 硬件核修订号 | `asm_v2.py` 第 2050–2059 行接受 21 到 27。此范围只对应本次提交 |
| `axis_signal_gen_v6` | 波形发生器 IP 的版本 | 同一款 v6 发生器可由不同代际 tProc 驱动 |
| `axis_readout_v2` | 读出 IP 版本 | 看到这个名称仍可能是在使用 tProc v1 |
| `bd_2023-1.tcl` | 生成该块设计的 Vivado 版本线索 | 按各自工程脚本选择工具，不能据此判断 Python 版本 |

### 1.3 先分清随包固件和教程固件

我对 `qick_lib/qick/` 中三份 HWH 的 `MODULE` 元素按 `MODTYPE` 计数。下表是这些具体镜像所配的元数据，不能外推成板卡的物理通道上限。HWH 中还存在 DMA、时钟、互联等模块，表内只列核心实例。

| 随包硬件描述 | tProc 型号与行号 | v6 发生器 | 静态 readout v2 | avg_buffer | mr_buffer_et |
|---|---|---:|---:|---:|---:|
| [qick_111.hwh](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_111.hwh#L19304) | axis_tproc64x32_x8 · 19304 | 7 | 2 | 2 | 1 |
| [qick_216.hwh](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_216.hwh#L20112) | axis_tproc64x32_x8 · 20112 | 7 | 2 | 2 | 1 |
| [qick_4x2.hwh](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_4x2.hwh#L17109) | axis_tproc64x32_x8 · 17109 | 2 | 2 | 2 | 1 |

**三份随包描述都指向 tProc v1。** 要复现 v2 的 `AveragerProgramV2`，应另选带 `qick_processor` 的固件和同构建的 HWH，或者先按第 4 章做离线编译。`docs/source/beta.rst` 在本提交仍将 tProc v2 列为 Beta。v1 和 v2 工程输出可能都叫 `qick_216.bit`，仅看文件名会选错。

<a id="ch02"></a>

## 02　从物理实验到仓库目录

### 2.1 一次实验如何分工

设想用一个通道产生射频激励，经实验对象返回另一个通道，观察相位或幅度变化。整个过程可以分为四种工作。编译时准备“做什么”，启动前配置“用哪些硬件”，执行时在统一参考时间上发出事件，结束后把结果整理成有物理含义的数组。

| 层次 | 输入 | 在这一层发生的事 | 输出与源码入口 |
|---|---|---|---|
| 实验定义 | MHz、μs、度、增益、重复数 | 选择通道、声明包络、描述循环和触发 | Python 程序类，见 `docs/source/tutorials/01_Basic_Sequencing.ipynb` |
| 程序编译 | 程序类与 `soccfg` | 检查能力、量化参数、计算时间、分配寄存器、展开指令 | v2 的 PMEM、WMEM、DMEM，见 `asm_v2.py` 和 `tprocv2_assembler.py` |
| 板上处理系统 PS | 编译结果、HWH、时钟和通道参数 | ARM 上运行 Linux/PYNQ，驱动寄存器并通过 DMA 装载程序和包络 | `QickSoc`、`ip.py`、`drivers/` |
| 可编程逻辑 PL | 定时指令、波形参数和数据 | tProc 调度，发生器并行合成样点，触发窗口，读出链进行数字下变频与累加 | `firmware/ip/`，通过 `firmware/projects/` 连接 |
| 转换器与外部链路 | 数字样点或模拟信号 | RF-DAC 输出模拟波形，外部链路改变信号，RF-ADC 重新采样 | RFDC、接线、射频前端、被测器件 |
| 结果与反馈 | 抽取序列、窗口积分值或事件 | 可在 FPGA 内条件分支，也可经 DMA 回到 Python 计算均值、拟合或画图 | `drivers/readout.py`、`streamer.py`、`qick_asm.py` |

PS 是处理系统，PL 是可编程逻辑。RFDC 是芯片上的 RF Data Converter 子系统。DMA 负责把成块数据搬到目标存储器。AXI-Lite 常用于少量寄存器读写，AXI4-Stream 负责按拍传递命令或样本。它们解决的是不同问题，例如“设定积分长度”和“把几千个采样点传回内存”使用的路径就不同。

### 2.2 一定要分开的三条路径

**控制路径。** Python 生成程序，板上 ARM 装载程序，tProc 在 PL 内运行。它可提前把带时间戳的命令排进端口队列。Python 调用 `pulse()` 的墙钟时刻和模拟输出沿没有一一对应关系。软件循环有操作系统与通信开销，紧密的脉冲间隔应交给硬件程序。

**样点路径。** 发生器接收参数，直接数字频率合成器 DDS 产生相位连续演进的载波。需要整形时再与 I/Q 包络相乘。RF-DAC 输出模拟信号，经过外部路径回到 RF-ADC。读出数字下变频、滤波和抽取，按窗口保存样本或做复数累加。一个波形参数字可以驱动很多个样点。

**反馈路径。** 当固件把累加器输出接回处理器输入端口，程序可以读积分结果、比较并跳转。若每次都先将数据送给 PC，再用 Python 发下一条命令，网络和操作系统也进入反馈延迟。两条路径适合解决不同时间尺度的问题。

### 2.3 顶层文件和目录

| 位置 | Git 文件数 | 第一眼该看哪里 |
|---|---:|---|
| 根目录直属文件 | 6 | `README.md` 定义范围，`setup.py` 定义安装，`CITATION.cff` 与 `LICENSE` 说明引用和许可。另有两项构建配置 |
| `qick_lib/` | 78 | Python 源码、驱动、随包镜像与时钟配置。从 `qick/__init__.py` 进入 |
| `qick_demos/` | 21 | v1 示例、示意材料和示例数据。从 00 的脉冲收发开始 |
| `docs/` | 125 | Sphinx 文档、v2 实验教程、v1 教程链接、时序及固件说明 |
| `firmware/` | 1,313 | 处理器、信号处理、板级 Vivado Tcl、仿真和测试数据。先看 projects 的连接，再进 ip 的实现 |
| `hardware/` | 5 | ZCU111 射频前端原理图、制板资料和装配修订 |
| `pyro4/` | 6 | 名称服务、板上服务、客户端和常驻服务模板 |
| `aws/` | 7 | 通过 SideQICK 提交、拉取、执行和回传排队任务 |
| `graphics/` | 6 | 项目标志、板卡和系统读出示意素材 |
| `.github/` | 5 | 支持说明、依赖更新、实板测试、版本更新和打包工作流 |

仓库共 1,572 个 Git 文件条目，含 51 个符号链接。`firmware/` 约占 83.5%。先辨认 `component.xml`、`.xci`、`.veo/.vho`、`.coe`、`.wcfg` 等配套文件，可以避免把封装描述、系数和实例化模板当成一套套独立算法。

<a id="ch03"></a>

## 03　先看一次完整的程序生命周期

### 3.1 一次性配置和每次执行的边界

1. **选硬件。** 在板上构造 `QickSoc`。从匹配的 `.hwh` 得到 IP 类型、参数和连接关系，再按需把 `.bit` 装到 FPGA。若在 PC 离线编译，只需 `QickConfig` 和一份配置快照。
2. **选资源。** 读 `gens`、`readouts`、`tprocs`。决定使用哪个发生器、哪种读出、哪一路物理接头，以及触发去哪里。逻辑通道号、DAC/ADC 编号和处理器端口号属于不同的编号系统。
3. **声明实验。** 在 `_initialize` 里调用 `declare_gen`、`declare_readout`，必要时定义 I/Q 包络和读出参数。`add_pulse` 把名称关联到波形参数，重复使用同一脉冲通常只需多次调度。
4. **安排事件。** 在 `_body` 里调用 `pulse`、`trigger`、`delay_auto` 等。Python 把这些操作收集为宏。编译器展开宏，构造汇编、波形参数和可选数据。
5. **装载与启动。** `config_all` 准备硬件和程序，`prepare_round` 设置本轮缓冲、重装被改变的存储内容、清计数器并选择启动源。内部启动由驱动发起，外部启动还需要匹配的实际触发信号。
6. **实时执行。** tProc 运行硬件循环，按参考时间调度命令。波形发生器和读出核可并行工作。积分结果可写缓冲区，也可在接线支持时回到处理器。
7. **整理结果。** `finish_round` 收集本轮结果，`finish_acquire` 汇总软件轮次。第一轮调试通常先看时间轨迹，再选择积分窗口并进行参数扫描。

### 3.2 逐调用追踪，适合作为断点清单

| 从这里进入 | 接下来读 | 看什么变量或结果 |
|---|---|---|
| [qick.py · QickSoc 初始化](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick.py#L947) | `Overlay.__init__`、`config_clocks`、`map_signal_paths` | `ip_dict`、`metadata`、`TPROC_VERSION` 和 `soc.get_cfg()` |
| [asm_v2.py · 构造 AveragerProgramV2](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py#L2736) | `compile → make_program` | `loops`、`macro_list`、`pulses`、`waves` |
| [asm_v2.py · 编译宏](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py#L2192) | `preprocess → translate → _add_asm` | `loop_dict`、`reg_dict`、`prog_list`、`labels` |
| [asm_v2.py · 生成二进制](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py#L2177) | `_compile_prog`、`_compile_waves`、`compile_datamem` | `binprog` 的三个键和各自深度限制 |
| [qick_asm.py · 采集入口](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_asm.py#L1912) | `config_all → prepare_round → finish_round` | `loop_dims`、`avg_level`、`ro_chs[ch]['trigs']` |
| [qick.py · 驱动入口](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick.py#L1857) | [drivers/tproc.py · load_bin_program](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/drivers/tproc.py#L756) | PMEM 先载入，WMEM/DMEM 可以按轮次恢复 |
| [streamer.py · 读回线程](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/streamer.py#L83) | `get_tproc_counter → get_accumulated` | `newshots`、`newpoints`、`addr`、`data_queue` |
| [qick_asm.py · 结果处理](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_asm.py#L2048) | `_average_buf` 或 `_process_decimated` | 是按重复次数平均，还是保留每次采样的时间轴 |

### 3.3 三种容易被叫作“波形”的东西

| 层次 | 对象 | 以高斯脉冲为例 |
|---|---|---|
| 实验动作 | `QickPulse` | 叫作 Xπ 的一次操作，有通道和持续时间，可以被多次调度 |
| 波形描述字 | `Waveform` 存入 WMEM | 频率、相位、包络地址、增益、长度和配置。一个平顶脉冲可能拆成多个字 |
| 包络样本 | `envelopes` 中的 I/Q 数组，送入发生器本地 RAM | 一个个整型数据点描述高斯曲线。改相位或增益通常可以继续用同一段包络 |

如果你曾经用过 AWG，最容易产生的误解是把 WMEM 当成保存几万点电压值的内存。看 `Waveform.compile` 就能分清。它只打包六个字段。真正的 I/Q 样点要沿 `add_envelope → load_envelopes → QickSoc.load_envelope → AbsArbSignalGen.load` 这条独立路径查找。

<a id="ch04"></a>

## 04　把 500 MHz 脉冲编译到底

### 4.1 使用仓库中真实存在的测试配置

本章使用 [soccfg.json](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/soccfg.json)，文件记录 ZCU216、tProc v2 revision 27、一个 `axis_signal_gen_v6` 和一个 `axis_dyn_readout_v1`，代表这个测试系统的视图。它和第 1 章的随包 v1 镜像、后文的 v2 完整板级工程分别对应三套配置。

| 参数 | 配置值 | 在本例中的含义 |
|---|---:|---|
| `refclk_freq` | 245.76 MHz | 用整数倍／分频关系推导可共同表示的频率网格 |
| `f_core` | 约 200 MHz | 处理器核心执行指令 |
| `f_time` | 430.08 MHz | 事件时间戳每拍约 2.325 ns |
| `gens[0].fs` 与 `f_fabric` | 9584.64、599.04 MHz | 发生器并行输出 16 个样点，长度按 599.04 MHz 量化 |
| `readouts[0].fs` 与 `f_output` | 2457.6、307.2 MHz | ADC 采样率与抽取结果的输出速率，后者决定窗口内的点数 |
| `tproc_ch`、`tproc_ctrl`、`trigger_port` | 发射 0、读出配置 4、触发 10 | 后面反汇编输出的 p0、p4、p10 各有不同职责 |
| `pmem_size / wmem_size / dmem_size` | 4096 / 1024 / 16384 | 三种存储器各自的字数上限，不能直接按字节理解 |

### 4.2 可复现的最小实验

在固定版本的仓库根目录，使用装有相应版本 `qick`、NumPy 和 tqdm 的 Python 环境。下列代码只构造程序、打印汇编，不会启动板卡。配套 `QICK_Offline.py` 还会编译五点扫描、检查编码和构造人工数组核对返回维度。

```python
from qick import QickConfig
from qick.asm_v2 import AveragerProgramV2, QickSweep1D

class Probe(AveragerProgramV2):
    def _initialize(self, cfg):
        self.declare_gen(ch=0, nqz=1)
        self.declare_readout(ch=0, length=0.50)
        self.add_readoutconfig(ch=0, name="rx", freq=500.0, gen_ch=0)
        self.send_readoutconfig(ch=0, name="rx", t=0)
        if cfg["sweep"]:
            self.add_loop("amp", 5)
            gain = QickSweep1D("amp", 0.10, 0.50)
        else:
            gain = 0.25
        self.add_pulse(ch=0, name="p", style="const", freq=500.0,
                       ro_ch=0, phase=90, gain=gain, length=0.100)

    def _body(self, cfg):
        self.pulse(ch=0, name="p", t=0)
        self.trigger(ros=[0], t=0.20)

soccfg = QickConfig("firmware/testbench/qick_testbench/soccfg.json")
p = Probe(soccfg, reps=4, final_delay=0.5, cfg={"sweep": False})
print(p.asm())
print(p.binprog["wmem"])
```

`declare_gen` 指定发生器 0 和第一奈奎斯特区。`declare_readout` 定义 0.50 μs 的读出窗口。这个读出由 tProc 动态控制，所以先用 `add_readoutconfig` 定义名为 rx 的配置，再用 `send_readoutconfig` 把它安排在初始化阶段。`gen_ch=0` 和脉冲中的 `ro_ch=0` 让两端在计算频率时考虑对方的量化步长。

`add_pulse` 只定义名为 p 的矩形脉冲。`_body` 先安排时刻零的脉冲，再安排 0.20 μs 处的触发。这个窗口故意与发射时间分开，便于分辨各字段。在实物上，窗口能否截到回波取决于 DAC、外部链路、ADC 和滤波器的总延迟。需要先看回环轨迹，不能直接照搬 0.20 μs。

### 4.3 从物理量逐项算到寄存器

| 参数 | 写入程序 | 编译结果 | 解释 |
|---|---:|---:|---|
| 发射频率 | 500 MHz | 224054700 | 与读出匹配后为 499.9999980926513 MHz，低约 1.907 Hz |
| 下变频频率字 | 请求同一频率 | −873813330 | 动态读出使用相反符号进行下变频。两端频率字不同，物理频率幅值相同 |
| 相位 | 90° | 1073741824 | 32 位整周中占四分之一，即 2³⁰ |
| 增益 | 0.25 | 8191 | 以 32766 为满量程，向零截断。实际相对增益约 0.24998474 |
| 脉冲长度 | 0.100 μs | 60 个发生器周期 | 60 ÷ 599.04 ≈ 0.100160256 μs，相当于 960 个并行展开后的 DAC 样点 |
| 触发时刻 | 0.20 μs | 86 个 tProc 时间周期 | 86 ÷ 430.08 ≈ 0.199963 μs |
| 触发高电平 | 省略 width | 10 个时间周期 | 约 23.25 ns。它只形成启动事件，窗口长度另行设置 |
| 读出窗口 | 0.50 μs | 154 个抽取采样点 | 154 ÷ 307.2 ≈ 0.501302083 μs |

**频率为什么有小数误差。** 32 位 DDS 的最小频率间隔是 `f_dds / 2³²`。这里两侧分别约为 2.232 Hz 和 0.572 Hz。共同网格要同时落在两套整数频率字上。`calc_fstep_int` 用参考时钟的整数倍分频关系求最小公倍数，得到发射端每 10 步对应接收端 39 步，共同间隔为 22.315979 Hz。这也解释了为什么要从 `get_pulse_param` 读取实际横坐标。

### 4.4 汇编和存储器里真的有什么

以下指令来自本例的一次离线编译，省略部分循环跳转和标签准备。@ 后面表示相对时间拍数，方括号内的 & 数字是 WMEM 地址。

```text
REG_WR s12 imm #0
WPORT_WR p4 wmem [&0] @0
TIME #430 inc_ref
REG_WR r0 imm #0
reps:
WPORT_WR p0 wmem [&1] @0
TRIG p10 set @86
TRIG p10 clr @96
REG_WR s15 label SKIP
WAIT [s15] @302 time
TIME #517 inc_ref
REG_WR s12 op -op(s12 + #1)
```

- `s12` 从零开始计数。`WPORT_WR p4` 读 WMEM[0] 配置动态读出。`TIME #430 inc_ref` 把参考时刻前移约 1 μs，来自默认 `initial_delay=1.0`。
- `WPORT_WR p0` 调出 WMEM[1] 发脉冲。这里的 @0 和上一条 p4 的 @0 已经处在不同的参考时间下。
- `TRIG` 分别置位、清位。两个时间之差决定触发信号的宽度。读出持续 154 个抽取点，触发清零后仍会继续采。
- `WAIT` 等到读出窗口对应的调度时间附近。`TIME #517 inc_ref` 为下一次重复重新定位时间原点。两者不能当成连续两段睡眠时间相加。
- `s12` 在每个 shot 后递增。驱动用这个计数判断完成多少次。`reps=4` 让同一段循环执行四次，Python 无需逐次调用板卡。

| 存储区 | 普通单脉冲 | 加五点增益扫描 | 数据用途 |
|---|---:|---:|---|
| PMEM | 18 字 | 28 字 | 指令。汇编伪指令可能展开成多个机器字 |
| WMEM | 2 字 | 2 字 | 地址 0 存读出配置，地址 1 存发射参数 |
| DMEM | 未初始化 | 未初始化 | 该例 `compile_datamem()` 返回 None，硬件本身仍有数据存储器 |

本例普通脉冲的 WMEM 传输内容如下。两行各八个 32 位整数，最后两个数是填充。编码规则见 [Waveform.compile](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py#L393)。

```text
rx   [-873813330,          0, 0,    0,  3, 264, 0, 0]
p    [ 224054700, 1073741824, 0, 8191, 60,   9, 0, 0]
```

rx 行中的 3 是配置波形的长度字段，积分窗的 154 点另由缓冲器配置。发射行中包络地址为 0，这条 `const` 脉冲选 DDS 输出，无需额外上传 960 点波形表。

### 4.5 五点扫描为什么没有多占五份波形存储

把 `sweep` 改为 True 后，循环维度由 `[4]` 变成 `[4, 5]`。每轮执行 20 个 shot，编译器在内循环中读出 WMEM[1]，更新代表增益的 w3，再写回原地址。每步增量为 3276，内循环结束时回退 16380，以便下一轮 reps 从起点开始。

| 目标增益 | 0.10 | 0.20 | 0.30 | 0.40 | 0.50 |
|---|---:|---:|---:|---:|---:|
| 编译后增益 | 0.09998169 | 0.19996338 | 0.29994507 | 0.39992675 | 0.49990844 |

扫描步长也有量化。起点和跨度先转成寄存器单位，`QickRawParam.to_steps` 再把跨度分成四个相等的整数步长。若要求非零跨度但整数步长为零，编译会报错。减小点数或加大扫描跨度可解决这一类问题。

**复核边界。** 仓库中这份旧配置记录软件版本 0.2.367，编译使用 0.2.458，因此会打印版本差异警告。本次保留原始配置完成两组离线检查。验证环境缺少 tqdm，运行时仅对未调用的进度条导入作占位，编译器、汇编器和数据处理函数使用仓库源码。示例给正常安装环境使用，未写入该占位处理。

<a id="ch05"></a>

## 05　Python 软件层逐文件精读

本章相对路径从 `qick_lib/qick/` 开始。Python 包的实际入口由根目录 [setup.py](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/setup.py) 中的 `package_dir` 和 `find_namespace_packages` 决定。理解依赖时，先把可移到 PC 的编译逻辑和依赖板卡的驱动分开。

### 5.1 包入口与板卡发现

**`__init__.py` 与 `VERSION`。** `get_version` 读取纯文本版本，`bitfile_path` 依据环境变量 BOARD 选择默认镜像。文件还按运行架构决定是否导入硬件驱动。在普通 x86 电脑上，可以导入 `QickConfig`、v1 编程类或从 `qick.asm_v2` 导入 v2 类。直接 `from qick import QickSoc` 可能找不到对象。板卡端另有 PYNQ 版本检查。包入口有 RFSoC2x4 的名称映射，但当前随包目录没有 `qick_2x4.bit` 或相应 HWH，不能据名称假定镜像齐备。

**`qick.py`。** 这个文件同时提供 `AxisSwitch`、`RFDC` 和 `QickSoc`。第一个类选择 DMA 对应的逻辑路径。第二个类解析转换器参数并处理时钟、混频器、奈奎斯特区和校准。第三个类继承 PYNQ 的 Overlay 与 `QickConfig`，既允许查询参数，也能真的控制设备。`soc` 和 `soccfg` 在板上可以恰好指向同一对象，离线和远程运行时应清楚地区分它们。

从 [947–1066 行](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick.py#L947-L1066) 顺读，入口先建立配置并解析 HWH，再检查 RFDC 参考时钟和硬件电源要求，按参数下载位流，建立元数据对象，设置时钟和可选采样率，然后映射信号路径，最后构造流式读取器。构造 `QickSoc` 可能改变硬件状态。只想读保存在磁盘上的配置时，使用 `QickConfig` 即可。

**`ip.py`。** `SocIP` 将驱动定义的寄存器名联系到 MMIO 地址。`QickMetadata` 为图中的端口寻找前驱和后继。出现“这个 ADC 到底接到哪里”的问题，先读 `trace_bus`、`trace_back`、`trace_forward`，再读 `trace_dma`、`trace_clk_back` 和 `trace_trigger`。`BusParser` 和 `SigParser` 分别面向总线与单独信号。调试自定义 IP 时，常见断点是驱动无法穿过新插入的层级或转换模块继续追踪连接。

**通道排序规则。** [qick.py 第 1149–1198 行](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick.py#L1149-L1198) 将发生器按 tProc 端口和可选时分复用子端口排序，平均缓冲按 switch 端口排序。对外的 `readouts` 配置由缓冲和读出核合并而成，重复键加 `avgbuf_`、`ro_` 前缀。程序里的 RO 0 可以连接 ADC 20，每种板级设计要单独确认。

### 5.2 公共配置、程序和采集

[`qick_asm.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_asm.py) 是连接两代处理器的公共部分。一个文件包含三个层次，阅读时按下表定位。

| 行号与对象 | 负责的问题 | 推荐跟踪的入口 |
|---|---|---|
| 21 起 `QickConfig` | 现有硬件允许生成什么 | `description`、`get_cfg`、`dump_cfg`。配置可以来自字典或 JSON 文件路径 |
| 297–730 | 用户给定的数值怎样表示 | `calc_fstep_int`、`freq2reg`、`deg2reg`、`us2cycles` 以及反向转换 |
| 731–968 | 混频器、复用音调、PFB 如何分配频率 | `calc_mixer_freq`、`calc_muxgen_regs`、`calc_ro_freq`、`check_pfb_collisions` |
| 969 起 `AbsQickProgram` | 哪些资源由程序声明，哪些在装载前配置 | `declare_gen`、`declare_readout` 留下意图，`config_gens`、`config_readouts` 应用静态设置 |
| 1387–1642 | 包络怎样产生并装入设备 | `add_envelope` 校验数据，`add_gauss`、`add_DRAG` 等构造样本，`load_envelopes` 负责下发 |
| 1670–1730 | 如何记住最后一个动作的结束时间 | `_gen_ts`、`_ro_ts`、`get_max_timestamp` 为自动调度提供依据 |
| 1731 起 `AcquireMixin` | 循环的计数和结果怎样还原 | `setup_acquire`、`acquire`、`acquire_decimated`、`prepare_round`、`finish_round`、`finish_acquire` |

**`helpers.py`。** 将量化、波形函数、序列化和频率折叠放在一起。`to_int` 支持取整、向零截断和量化倍率，关系到扫描端点。`gauss`、`cosine`、`DRAG` 和 `triang` 生成数组。`NpEncoder`、`decode_array`、`progs2json` 和 `json2progs` 处理 NumPy 对象及程序传递。`nqz`、`folded_freq`、`nyquist_image` 可辅助分析高频镜像。

### 5.3 v1 路线，先理解寄存器再看模板

**`asm_v1.py`。** `QickProgram` 从 514 行开始。发生器使用 `FullSpeedGenManager`、`InterpolatedGenManager` 或 `MultiplexedGenManager`。`ch_page` 和 `sreg` 找到寄存器页和特殊寄存器编号。`set_pulse_registers` 先设置频率字、相位字、地址、增益与模式。`pulse` 再安排具体时间。`measure` 把触发、发射及若干同步逻辑组合起来。`compile_instruction` 和 `compile` 将指令与标签解析为 v1 的 64 位程序。

**`averager_program.py`。** 模板负责循环。`AveragerProgram` 适合反复执行同一实验体。`RAveragerProgram` 在多个实验点之间调用 `update`，可以在硬件上改寄存器。`NDAveragerProgram` 配合 `QickSweep` 与 `merge_sweeps` 组织多轴扫描。要判断哪个变量变化最快，先看相应 `make_program` 中开闭循环的顺序，再看该类如何整理输出。

**`parser.py`。** 从文本汇编进入 v1 的另一条路。先看 `parse_prog` 如何识别操作、寄存器与标签，再看 `parse_to_bin`。需要和 Python 生成的程序比对时，可配合 `qick_demos/01_phase_calibration.asm`。普通 v1 程序的 `compile` 有自己的指令编码路径，不必先保存成文本。

### 5.4 v2 路线，先描述动作再展开成指令

| `asm_v2.py` 区域 | 关键对象 | 解决的问题 |
|---|---|---|
| 21–379 | `QickParam`、`QickRawParam`、`QickSweep1D`、`QickSpan` | 物理参数与各循环跨度怎样变成初值和整数步进 |
| 380–520 | `Waveform`、`QickPulse` | 把有名字的动作拆成一条或多条硬件可消费的描述字 |
| 534–799 | `Macro`、`AsmInst`、`OpenLoop`、`CloseLoop` | 高层操作如何变成寄存器读写、循环跳转、波形更新与复原 |
| 800–1132 | `TimedMacro`、`Delay`、`Wait`、`Pulse`、`Trigger` | 解析自动时间、转换时钟单位并选择端口 |
| 1133–1561 | `AsmV2` | 实验程序调用的命令集合。多条方法先把宏附到列表 |
| 1562–1996 | `StandardGenManager`、`MultiplexedGenManager`、`ReadoutManager` | 把不同 IP 的合法字段和工作模式转成硬件参数 |
| 1997–2683 | `QickProgramV2` | 检查处理器版本、管理声明与寄存器、构造汇编和二进制 |
| 2684 至文件末 | `AcquireProgramV2`、`AveragerProgramV2` | 增加测量能力和重复／扫描模板，生成可运行的完整程序 |

`AveragerProgramV2.__init__` 会调用 `compile`。`make_program` 先调一次 `_initialize`，加入初始化延时与外层循环，再调 `_body` 生成一次实验的指令，随后自动加入可选等待、延时、计数、逆序闭环、清理和结束。**在 `_body` 里写普通 Python 的 print，看到的是构建程序的次数。** 若要每个 shot 都发生某个动作，需要写能生成硬件指令的调用。

`_make_asm` 的顺序有实际必要性。先收集全部循环名和长度，再把扫描跨度拆成步长。得到真实脉冲长度后才能推算后续 `auto` 时刻。预处理还决定需要分配哪些寄存器。之后插入寄存器初始化，逐个宏翻译，最后才生成二进制。看不懂某条指令从何而来时，对照 `macro_list`、`prog_list`、`p.asm()`、`p.binprog` 这四级表示。

**`tprocv2_assembler.py`。** [Assembler.list2bin](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/tprocv2_assembler.py#L1008) 按命令类型进入 `Instruction` 的编码函数。第 1093–1119 行检查单条指令为 72 位，再拆作 32、32、8 位的有效片段，补成 8 个 32 位传输槽。`AsmV2` 决定生成哪些指令，汇编器决定这些指令如何编码。修改高层实验语法时，通常先改宏或参数管理器，只有改变指令格式才需同时核对汇编器与 RTL 译码器。

### 5.5 驱动和远端执行边界

| 文件 | 关键入口 | 追踪重点 |
|---|---|---|
| `drivers/generator.py` | `AbsArbSignalGen.load`、`AbsPulsedSignalGen`、`AxisSignalGen` | 检查 I/Q 数组、容量、switch 与 DMA。还包括 int4、多音和恒定 I/Q 类 |
| `drivers/readout.py` | `AbsPFBReadout`、`AbsDynReadout`、`AxisAvgBuffer` | 读出核决定如何解调，缓冲核决定何时收数据、怎样传回。MR、DDR、加权缓冲也在这里 |
| `drivers/tproc.py` | `AxisTProc64x32_x8`、`Axis_QICK_Proc` | 处理器版本、时钟、启动源、计数器和程序装载。定位驱动和固件的交界 |
| `drivers/peripherals.py` | `QICK_Time_Tagger`、`QICK_Com` 等 | 事件计时、通信等可选 IP。类存在不保证某镜像已接入相应模块 |
| `drivers/xcom.py` | `QICK_Xcom` | XCOM 命令、标志、板号与寄存器。多板实验要结合时钟和物理互连 |
| `drivers/hardware.py` | `spi`、`FilterADMV8818`、`LoSynthLMX2594` 等 | 读写板外衰减器、偏置 DAC、滤波器、可调增益和本振芯片 |
| `rfboard.py` | `RFQickSocMixin`、`RFQickSoc111V1/V2`、`RFQickSoc216V1` | 组织实际 DAC、ADC 射频链和子卡。它使用上一行的芯片对象 |
| `streamer.py` | `DataStreamer._run_readout` | 处理积累数据的生产与读取速率差，避免软件落后导致缓冲被覆盖 |
| `pyro.py`、`pyro_cli.py` | `start_nameserver`、`start_server`、`make_proxy` | 将本机调用拆为远端硬件代理与本地配置。控制命令仍在板上落地 |

### 5.6 板级工具为什么单独存在

`board_utils/__init__.py` 依据板型选择 DAC 供电监测方式和逻辑 I²C 总线，`gpio.py` 封装 Linux GPIO 字符设备，`pmbus.py` 操作 IRPS5401 等供电相关接口，`sensors.py` 经传感器库查询测量值。它们服务于板级初始化和监测，设置一次实验的 `gain` 无需直接操作供电接口。

`ipq_pynq_utils/` 是随库保留的工具子树。`boards.py` 描述 RFDC 与 ZCU208/CLK104 配置，`clock_models.py` 把字段、寄存器和 LMK/LMX 芯片抽象成可计算对象，`spidev.py` 连接 SPI 设备，`data_processing.py` 处理 BRAM 打包格式。`data/` 给出寄存器映射、参考配置和时钟表。`regmap_preparation/` 记录生成或校订这些表的过程。整棵子树的存在不能用来推断所有板卡都采用同一时钟分配方案。

<a id="ch06"></a>

## 06　实验程序里最容易混淆的量

### 6.1 四个时钟问题

**什么时候发？** 查 `tprocs[0]['f_time']`。**一条脉冲能持续多久？** 查 `gens[g]['f_fabric']` 和发生器描述字的长度字段。**每个包络点间隔多大？** 再结合 `samps_per_clk` 和插值。**窗口里能得到多少个点？** 查 `readouts[r]['f_output']`。另外，核心时钟 `f_core` 影响指令执行和供给速度，也不能当作输出采样率。

```python
# us2cycles 的数值单位就是微秒
print(soccfg.us2cycles(1.0))            # 430 个时间周期
print(soccfg.us2cycles(1.0, gen_ch=0))  # 599 个发生器周期
print(soccfg.us2cycles(1.0, ro_ch=0))   # 307 个读出点
```

[units.rst](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/topics/units.rst) 中把 1 μs 写成了 `us2cycles(1e-6)`。结合 [qick_asm.py 第 718–729 行](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_asm.py#L718-L729) 实现，输入直接与以 MHz 计的频率相乘，应传 1.0。对本章配置，照抄 1e-6 会舍入到零。汇编里 @ 后面写整数拍，不能再把微秒值原封不动传进去。

### 6.2 时间原点、执行等待和自动排程

| v2 调用 | 改变什么 | 适合什么情形 |
|---|---|---|
| `pulse(..., t=0.25)` | 为指定端口安排相对参考时刻 0.25 μs 的事件 | 不同端口对齐到相同时间戳 |
| `pulse(..., t="auto")` | 沿同一发生器已记录的结束时间继续排列 | 同路脉冲紧接前一段输出 |
| `delay(t)` | 推进参考时间，后续事件改用新原点 | 把下一个子序列整体后移 |
| `delay_auto(t)` | 默认取已跟踪的发生器及读出最晚结束时刻，再加 t | 为下一段留出恢复或弛豫时间 |
| `wait(t)` | 核心等待到相对参考时间 t，参考原点保持不变 | 需要确认时间推进后才读取硬件输入 |
| `wait_auto(t)` | 默认只计算读出结束，再加 t。可用 gens、ros 改范围 | 反馈前额外留出结果到达时间 |

例如在同一通道上安排 0.10 μs 的脉冲，再调用 `delay(0.30)` 并以 `t=0` 发第二个。理想起点间隔约 0.30 μs。改用 `delay_auto(0.30)` 且只有这一个发生器参与，起点间隔约 0.40 μs。若还存在持续更久的读出窗，默认自动延时会考虑该窗口。写 Ramsey、回波或 XY8 时先定义横坐标究竟是脉冲中心距、边沿间隔，还是自由演化总时长。

调度能力还受指令供给、端口 FIFO、跨时钟和下游接收能力限制。单条脉冲的最短可编码宽度、连续两条命令的最小稳定间隔、模拟输出的上升时间和反馈延迟，是四个应分别测量的量。

### 6.3 矩形、高斯、平顶和多音

| 需求 | 应如何表示 | 编译时检查 |
|---|---|---|
| 定长正弦 | `style="const"` | 直接选 DDS，长度按发生器时钟转换。标准描述要求 3 至 65535 拍 |
| 任意包络 | `add_envelope` 或 `add_gauss` 后用 `style="arb"` | I/Q 等长、样点数可被每拍并行点数整除、幅度与累计容量合法。时长来自样本表 |
| 整形边沿加平台 | `style="flat_top"` | 将包络前后半段作为升降沿，`length` 只给平台。包络建议取偶数个发生器周期 |
| 同时发若干音调 | 使用支持多音的发生器，声明频率及允许的相位、增益，播放时给 mask | 检查 `n_tones`、`has_gain`、`has_phase` 与混频方式。各版能力有差异 |

[asm_v2.py 第 1816–1859 行](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py#L1816-L1859) 说明平顶波形为何通常分三段。某些 int4 发生器还会附加一条零增益短波形来处理 FIR 尾部。若观察脉冲间隔与预计不符，先看 `list_pulse_waveforms` 并求各段实际长度。v1 的 `GAUSS_BUG=True` 还保留历史宽度定义，移植同样的 sigma 时应对照第 1498 行的缩放和波形面积。

### 6.4 相位与频率的实验含义

发生器可抽象为 `x[n] = Re{g · (I[n]+jQ[n]) · exp(j(2πfn/Fs+φ))}`。这条式子描述带复包络的基本混频关系。具体输出还取决于 IP 的选择位、插值和 RFDC 混频。固定相位偏置、相位累加器是否复位、每次脉冲何时开始是三件事。设置 90° 通常表示加四分之一周的偏置，若要每次脉冲从指定相位重新开始，还需核实 `phrst` 与相位相干模式。

对 4 GHz 一类目标，先用实际采样率和奈奎斯特区找出候选频谱，再核对 RFDC 混频、模拟通带、滤波器、镜像和信号幅相。数字频率字能够编码一个数，只能证明算术表示可行。脉冲切换时的相位跳变、开关比、带外杂散和功率平坦度仍依赖实际硬件。

<a id="ch07"></a>

## 07　读出数据怎样成为实验结果

### 7.1 管理读出频率和管理积分窗分属两套操作

[declare_readout](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_asm.py#L1216-L1236) 以配置里有没有 `tproc_ctrl` 区分路径。静态读出在声明时给 `freq`，可以同时给 `gen_ch` 做频率匹配。动态读出先声明窗口，再定义 `add_readoutconfig` 并在合适时刻 `send_readoutconfig`。给动态声明直接传 freq，或者不给静态声明传 freq，都会在这里失败。

数字下变频相当于输入乘一个复本振，再低通、抽取。理想同频的返回波在基带接近一个静止的复向量。发射和接收存在 Δf 时，基带相位随时间约变化 2πΔf·t。积分窗过长时向量会相互抵消，所以看到积分很小，先调时间轨迹和频率匹配，再判断是不是信号弱。

### 7.2 两个采集入口各保留了什么

| 观察目标 | `acquire_decimated` | `acquire` |
|---|---|---|
| 物理问题 | 回波何时来、波形稳不稳、相位是否转动 | 在指定窗口内的平均响应随参数怎样变化 |
| 每窗硬件数据 | L 个抽取后的复样本 | 常规模式下为一对累加 I/Q |
| 数据搬运 | 本轮结束后按已配置长度读取波形缓冲，同时取积分值 | 后台线程按 shot 计数分批读积分缓冲 |
| 软件处理 | 保留时间轴，通常按 rounds 平均 | 普通积分按窗长归一，对 reps、rounds 平均。阈值和边沿计数另有处理 |
| 容量约束 | 本轮所有触发窗口都要装入缓冲 | 关键在软件读回前积压的结果数量 |

第 4 章测试程序用一次触发、154 点窗口。按 v2 的 `AcquireMixin`，返回值最外层是按声明顺序排列的列表。下表给出列表第一个元素的形状，用人工数组运行 [结果处理函数](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_asm.py#L2245-L2270) 核对过。这里只检查维度和归一化，数值没有物理测量含义。

| 每轮设置 | 未平均的累加数组 | 普通 `acquire` 处理后 | `acquire_decimated` 处理后 |
|---|---|---|---|
| 4 次重复，无扫描 | (4, 1, 2) | (1, 2) | (4, 154, 2) |
| 4 次重复 × 5 档增益 | (4, 5, 1, 2) | (1, 5, 2) | (20, 154, 2) |

最后一维是 I 与 Q。积分输出首维 1 表示每次实验读取一次。对于含一次触发的扫描，逐点模式把 4 × 5 展开成 20 次。只有一个 shot 且各通道均触发一次时，逐点模式可直接得到 (154, 2)。v1 的平均模板会进一步改造返回值，不应把这张表照套在 v1 的解包语句里。

```python
# 下列片段供实际板卡使用，需先匹配程序与物理接线
trace = p.acquire_decimated(soc, rounds=1)[0]
t_us = p.get_time_axis(0)
z = trace[..., 0] + 1j * trace[..., 1]
# 另一次执行，换用积分读出
iq = p.acquire(soc, rounds=1)[0]
z_mean = iq[..., 0] + 1j * iq[..., 1]
```

`get_time_axis(0)` 的 0 表示首个声明的读出，时间轴从窗口开端算起。`z` 可用于看幅度与相位。要把结果换为伏特、功率或量子态概率，还需模拟链路标定或已知状态的判别标定。两次采集调用各自执行一次程序，不能假定对应同一个随机事件。

### 7.3 缓冲容量、轮次和溢出

用第 4 章配置举例，逐点缓冲容量为 4096。4 × 5 × 1 × 154 = 3080 点可以装下，若改成 6 × 5 次，就需 4620 点。可减少每轮 reps、缩短窗口，或把一部分平均移到 rounds。相同总次数下，两种循环次序改变了实验的交错方式，因此也可能改变慢漂移的影响。

边界上有个具体差异。`qick_asm.py` 第 2225 行用大于号检查总点数，`drivers/readout.py` 第 771、791 行对相应配置或传输使用大于等于。对这一路驱动，正好填满也可能报错，设计采集长度时应留余量。

积分读回看 [streamer.py 第 105–150 行](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/streamer.py#L105-L150)。默认每批取各通道可容纳 shot 数最小值的约 10%，至少 1 次。用当前累计 shot 数减已读数量，乘每次读取的窗口数，得到本批结果个数。读地址按缓冲深度取模。未读点数达到容量会抛出溢出异常。增加单次实验间隔或减少每次读取数，有助于缓解持续吞吐不足。

### 7.4 软件阈值和硬件反馈阈值

`acquire(threshold=..., angle=...)` 走 [软件判别路径](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_asm.py#L2110-L2118)。先除以窗长，按需减偏置，再计算 `I cos θ + Q sin θ`。这里 angle 用弧度，而脉冲 phase 用度。超过阈值记 1，等于阈值记 0，重复后 I 分量给出超过阈值的比例。

`read_and_jump` 则在 tProc 中读端口并检查原始积分分量。假设窗长 154，偏置为零、无旋转，软件阈值 100 约对应原始积分 15400。还需区别严格大于和大于等于。若做过旋转、加权、改变窗长或采用边沿计数，应重新推导阈值。反馈分支必须等到本次结果有效，提前读可能读到上一次结果。

<a id="ch08"></a>

## 08　tProc 怎样把一条脉冲命令变成定时输出

以 v2 的一条波形端口写指令为例。先读控制核怎样取到参数，再跟踪命令何时离开端口。这样可以分别确定 Python 何时编完程序、FPGA 何时发出命令，以及射频脉冲何时到达实验台。以下 v2 RTL 文件名均相对 `firmware/ip/qick_processor/src/`，Python 文件名相对 `qick_lib/qick/`。

### 从编译结果反查实验语句

`docs/source/tprocv2_trm.rst` 第 4577 行给出一个便于手算的例子。

```text
WPORT_WR p1 wmem [&5] @2000
```

它要求向波形端口 1 发送第 5 号 WMEM 条目的参数，指定时刻为相对于当前参考时刻的 2,000 个计时周期。这里的 1 是处理器输出端口号，5 是波形描述字地址，2,000 是输出时间偏移。三个数字各自属于不同的编号或计时体系。第 5 号条目按零起始计数是第六个条目。

在 Python 里，假设一个命名脉冲只含一个波形描述字。执行 `self.pulse(ch=g, name="probe", t=t0)` 时，`asm_v2.py` 的 `Pulse.preprocess()` 先检查脉冲是否属于逻辑发生器 g，结合该通道时间戳处理 `t="auto"` 和已有脉冲的冲突，再把微秒转换成计时周期。`Pulse.expand()` 从 `soccfg['gens'][g]['tproc_ch']` 查到实际端口，按波形名查 `wave2idx`，每个波形描述字生成一条端口写命令。已知常数时刻可放入指令，动态时刻则先写时间寄存器。见第 811–828、986–1024 行。只有实际映射、波形索引和换算结果分别为 1、5 和 2,000 时，才对应上面这条指令。

为了直观理解，假设计时时钟为 400 MHz，每周期 2.5 ns，2,000 周期就是 5 μs。如果生成器时钟为 250 MHz，0.2 μs 的恒幅脉冲长度对应 50 个生成器周期。前者用来安排发出命令的时刻，后者决定生成器播放多久。两处换算可对照 `asm_v2.py` 第 828、1825 行。这里的频率用于演算，实际工程应核对板卡配置。

### 分清三种片上存储器与 DMA 传输格式

`asm_v2.py` 第 2148–2190 行分别编译程序、波形和可选数据，并逐项检查容量。`drivers/tproc.py` 第 644–697、747–762 行将程序写入 PMEM，按调用参数决定是否同时重载波形与数据。驱动可以读回已写内容进行核对。每个 DMA 传输字由 8 个 32 位整数构成，到了控制核内部，用于计算和取指的有效位数因目标存储器而异。

| 存储器 | 每个条目的有效宽度 | 核心用途 | 对应例子 |
|---|---:|---|---|
| PMEM | 72 位 | 存储处理器指令，程序计数器按地址取指 | 存放上述 WPORT_WR 的编码 |
| WMEM | 168 位 | 存储频率、相位、包络地址、增益、长度和模式 | 读出地址 5 的描述字 |
| DMEM | 32 位 | 存放可读写的数据或中间结果 | 反馈实验可分别保存 I 和 Q |

对照 `qcore_mem.v` 第 54–123 行，三个双端口 RAM 分别接板载处理系统的 `ps_clk_i` 和处理器核心的 `c_clk_i`。程序和数据在运行前就能装入，运行期间核心可以在本地访问。

WMEM 最容易被误解。`Waveform.compile()` 按从低位到高位的顺序装入 32、32、24、32、32 和 16 位共六个字段。包络字段保存地址，真正逐点变化的 I/Q 样本保存在对应发生器的包络存储器中。一个只需改变相位的序列可以引用同一段包络，让不同描述字携带不同相位。

还可以逐字节交叉检查。六个字段共 21 字节。软件在前 11 字节后插入一个零字节，再在尾部补 10 个零字节，得到 32 字节。硬件 `qproc_mem_ctrl.v` 第 117–142 行按相同布局取出字段并重新拼接。调试自定义 DMA 发送程序时，若前几个字段正确、增益和长度却异常，首先检查这里的对齐。软件对应 `asm_v2.py` 第 380–408 行。

### 指令如何经过控制核

`axis_qick_processor.sv` 第 395–473 行把顶层时钟、DMA、外设和各输出端口交给 `qick_processor.sv`。进入后，按以下次序追踪一条命令即可。

1. **取指与译码。** `qcore_cpu.sv` 第 114–115 行把 72 位指令拆成高 16 位与低 56 位。第 161–230 行根据指令头及各控制位辨认动作。对应的软件编码在 `tprocv2_assembler.py` 第 1547–1654 行，波形端口写、数字端口写、触发和输入读取都属于头码为 110 的指令族。
2. **取波形。** `qcore_cpu.sv` 第 389、423、433 行生成 WMEM 地址并选择数据来源。示例使用 `wmem_r_dt_i`。若选择 `r_wave`，处理器可以把刚改过的波形寄存器整组发出。`qcore_ctrl_hazard.sv` 第 305–324 行处理相关数据依赖，必要时插入等待周期。
3. **组成事件。** `_qproc_defines.svh` 第 47–52 行规定 `PORT_DT` 包含 32 位时间、1 位端口类型、6 位地址与 168 位数据。`qcore_cpu.sv` 第 713–719 行选择立即数时间或寄存器时间，在 `port_we_o` 有效时提交事件。
4. **进入分发器。** `qick_processor.sv` 第 704–726 行把事件交给 `qproc_dispatcher.sv`。代码第 135–142 行先区分波形与数字类，后者再按地址第 5 位分成普通数字输出和触发输出。汇编器编码 TRIG 时给端口号加 32，正好对应此位。

### 计时器、参考时刻与队列

板载处理系统用 `ps_clk_i` 进行配置与传输，控制核用 `c_clk_i` 计算和组织事件，分发器用 `t_clk_i` 计时并输出。`drivers/tproc.py` 第 444–445 行分别读取核心频率 `f_core` 和计时频率 `f_time`。用 DAC 每秒采样点数直接换算指令时间会把多样点并行和插值因素混进来。

`qproc_time_ctrl.sv` 保存 48 位绝对时间。`qproc_ctrl.sv` 第 294–348 行在核心侧维护 48 位参考时间，启用 TIME_READ 时还把同步过来的绝对时间减去参考时间，截成 32 位供程序读取。`qproc_dispatcher.sv` 第 168 行则执行另一个运算，将事件的 32 位有符号偏移扩展成 48 位，再加上参考时间，得到队列中的目标时刻。

仍用前面的例子。若参考时间已推进到第 12,000 周期，命令将在队列里带上第 14,000 周期这个目标值。此后再改变参考时间只影响后续入队的事件。由此可以理解 `delay()` 与 `wait()` 的区别。前者让下一批命令使用新的时间原点，核心还可以继续提前安排事件。后者让程序等到指定时刻再继续执行，适合等待读出结果。具体展开见 `asm_v2.py` 第 865–953 行。

同一端口的命令按先入先出处理。若先压入目标为 14,000 的命令，再压入目标为 13,000 的命令，第二条仍要等第一条离开。不同端口有各自队列，能提前排好并行事件。`qproc_dispatcher.sv` 第 247–277 行显示波形队列每项含 168 位数据和 48 位时间。比较器判断寄存后的绝对时间是否已大于队首时间，弹出逻辑还要检查队列非空、前几拍的弹出状态和下游 `m_axis_tready`。第 367–391 行再寄存输出。因此，队列目标时间、数字接口握手时刻和射频接口上的物理边沿需要分别核对。校准多通道相对延迟时，宜安排同一目标时刻，使用实际连接链路测量各端口的到达时间。

**文档与实现有一处位号差异。** 本次提交中，`docs/source/topics/timing.rst` 第 140 行和 `docs/source/tprocv2_trm.rst` 第 467 行把 FIFO 满暂停控制写在配置位 10。对照 `qproc_ctrl.sv` 第 102–103、206–209 行，位 10 实际参与外部启停，位 11 决定队列满时是否暂停核心。`drivers/tproc.py` 第 550–570 行同样使用位 10 选择外部启动，并对硬件修订号设有限制。调试时应核对所加载固件的修订号，优先通过驱动配置。默认暂停机制还能解释一种现象，即某一路队列挤满时，核心可能暂时无法为其他端口继续下发命令。

### 从波形端口到发生器，从读出结果到下一次决定

对接需要格式转换的 IP 时，查看 `firmware/ip/qick_sg_translator/src/sg_translator.v` 第 51–150 行。该模块按 OUT_TYPE 选择目标格式。以 v6 为例，频率和相位各保留 32 位，地址、增益和长度各取低 16 位。int4 分支还把频率、相位缩到 16 位。修改通用字段宽度时要同时检查接收端，否则高位可能在这里被截掉。某一具体板卡是否经过翻译器，要看该工程的实际连线。

反馈路径从另一侧进入。`qproc_inport_reg.sv` 第 39–58 行在每次有效输入到达时覆盖该端口的 64 位数据，并记录新数据标志。`qproc_core.sv` 第 131–136 行执行端口读取时才把选中端口复制到核心。`asm_v2.py` 第 1331–1383 行把累计 I、Q 分别映射到 `s_port_l` 和 `s_port_h`。`read_and_jump()` 取一个分量减去阈值，按结果符号决定是否跳转。核心可以据此跳过或发出下一条脉冲，无需等待主机读回数据。

调试时建议复用 `docs/source/tutorials/04_Real_Time_Feedback.ipynb` 中的 `LatencyMeasurementProgram`。先发已知脉冲并触发积分，逐渐增加 `wait_auto(read_wait)` 的余量，读取输入并把两分量写入 DMEM 的 0、1 号地址。交替改变测试脉冲相位能帮助辨认读到的是本轮还是上轮数据。确认输入稳定后，再运行 `ConditionalPulseProgram` 的分支逻辑。阈值应按原始积分值标定，若积分窗长度变化，应随之重新核对。

### 怎样对照旧版设计和附加外设

v1 的入口在 `firmware/ip/axis_tproc64x32_x8_v1/src/`。`tproc64x32_x8.v` 第 95–96、154–164、562–570 行显示 64 位取指、8 个通道和定时队列格式。每项含 8 位操作码、48 位时间和 5 个 32 位参数，恰好也有 216 位。v2 的波形队列则是 48 位时间加 168 位描述字。两代总宽度相同，位域和指令体系各异。v1 的 `timed_ictrl.vhd` 第 78–149 行在目标时刻到达后按操作码执行等待、短写或整组写。分析旧例程时，配合 `regfile/regfile_8p.vhd` 的分页寄存器和 `ctrl.sv` 的状态机阅读。迁移时先还原每个事件的物理时间与参数，再用 v2 的命名脉冲和循环表达。

沿 `firmware/ip/` 还可继续读三组按设计选配的外设。`qick_com/src/qcom_link.sv` 负责 PMOD 收发与超时判断，`qick_com.sv` 处理标志、数据寄存器和同步启动。`qick_time_tagger/src/qtt_tag_calc.sv` 对并行 ADC 样本或其差分做阈值比较，确定命中的样点位置，可选插值并抑制重复触发。它输出的是事件时间，和前面的积分 I/Q 反馈用途不同。若要加入自定义外设，先看 `qick_interfaces/qick_peripheral_rtl.xml` 定义的命令、操作数和返回信号，再到 `qick_peripheral_template/src/qick_periph.sv` 替换示例处理逻辑。


<a id="ch09"></a>

## 09　射频信号链｜从一条脉冲命令追到 DAC，再从 ADC 追回一个 I/Q 点

### 先把三种“波形”分开

想在同一条射频线上依次打出两个高斯脉冲，第二个相位比第一个多 90°。在支持 DDS 的全速发生器上，可以共用一张高斯表，只改第二条描述中的相位字。发射过程中无需 Python 在两个脉冲之间重传样本。理解这一点后，再看下面三种数据各自存在哪里。

| 内容 | 存放位置和作用 | 源码入口 |
|---|---|---|
| 包络样本 | 发生器自己的块存储器 BRAM。逐点给出复幅度 I、Q，可被不同频率和相位的脉冲反复引用 | `qick_lib/qick/drivers/generator.py` 第 161–218 行 |
| 波形描述 | tProc v2 的波形存储器 WMEM。每条描述记录频率、相位、包络起址、增益、长度和配置位 | `qick_lib/qick/asm_v2.py` 第 380–408 行 |
| 播放指令 | tProc 程序存储器 PMEM。按指定时间和端口把相应描述送到输出路径 | 同文件第 1008–1024、2148–2181 行 |

`AbsArbSignalGen.load()` 检查数据类型、容量以及通道是否接受复包络。它按每点 4 字节打包，低 16 位为 I，高 16 位为 Q。经可选的 AXI 流交换机选通目标后，驱动写入 `start_addr_reg`、置位 `we_reg`，发起 DMA，等待传输完成再关闭写使能。

以 `firmware/ip/axis_signal_gen_v6/src/` 为例，`signal_gen_top.v` 第 50–62、92–210 行把两条输入分开。32 位 `s0_axis` 负责装样本，160 位 `s1_axis` 负责收命令。后者连接 `fifo_xpm`，配置深度为 16，`fifo_full` 会让 `s1_axis_tready_o` 拉低。这个队列只缓存等待播放的描述。其深度、WMEM 容量、包络表样本数是三个独立限制。

`data_writer.vhd` 第 104–106、141–156 行解释了一个容易弄反的地址换算。设每拍并行 16 点，写入时样点序号低 4 位选择存储单元，高位选行。播放时所有单元共用读行地址，一拍就能读出 16 点。若包络从样点 320 开始、共 960 点，描述里填的起始行是 20，长度是 60 拍。对应的 Python 除法在 `asm_v2.py` 第 1816–1819 行。插值发生器每拍读取的原始包络点数不同，应使用该通道的 `samps_per_clk`。

### 把一次恒幅脉冲拆成具体的位

`Waveform.compile()` 按 4、4、3、4、4、2 字节顺序组织六项参数，合计 21 字节，即 168 位。DMA 传输时在前 11 字节后插入一个空字节，尾部再补 10 个空字节，组成 256 位。这解释了为什么调试打印里一行有 8 个 32 位整数，而发生器接口宽度是 160 位。真正改变目标字段宽度的是 `firmware/ip/qick_sg_translator/src/sg_translator.v` 第 51–99 行。

下表采用仓库 `firmware/testbench/qick_testbench/soccfg.json` 的 0 号发生器。以 500 MHz、90°、归一化增益 0.25、时长 0.100 µs 的恒幅脉冲为例，频率同时匹配 0 号读出。位号按高位到低位书写。

| 字段 | tProc v2 输出位 | SG-v6 输入位 | 这个例子的值 |
|---|---|---|---|
| 频率增量 | 31…0 | 31…0 | 224054700，对应约 499.9999981 MHz |
| 相位偏置 | 63…32 | 63…32 | 1073741824，即完整相位圈的四分之一 |
| 包络地址 | 87…64 | 79…64 | 0，恒幅模式不使用包络 |
| 增益 | 119…88 | 111…96 | 8191，由 32766 × 0.25 向零截取 |
| 长度 | 151…120 | 143…128 | 60 个发生器时钟周期，约 100.160 ns |
| 配置 | 167…152 | 148…144 | 低五位是 `01001`，意为不重置相位、结束后归零、单次播放、选择 DDS |

该通道每拍 16 点，时钟 599.04 MHz，DDS 样率为 9584.64 MS/s。60 拍就是 960 个数字样点。改成 90° 相位偏置会改变载波相位，不会把发射事件的时间戳推迟四分之一个载波周期。对依靠相位循环工作的序列，这一区别尤其重要。

`StandardGenManager.params2wave()` 第 1725–1738 行规定单个标准描述为 3 至 65535 拍，扫描的最小、最大值也进入检查。该例的三拍约为 5.008 ns。这个数是本配置下单条标准波形的最短可编码持续时间，不能用来承诺两条命令的间隔、实际射频上升时间或反馈延迟。

### DDS 怎样在每拍并行输出 16 个连续样本

`ctrl_sg_v6.sv` 第 292–313、388–398、426–438 行有两类计数器。状态机在 `READ_ST` 尝试取命令，在 `CNT_ST` 按 `cnt_nsamp_r` 管理剩余播放时间。另一个计数器 `cnt_n` 标记流逝的样本数，通常每拍增加 `N_DDS`，即便两个脉冲之间有静默也继续走。只有在同步加载且 `phrst` 置位时才重新归零，复位信号也会清除计数器。

把频率字记作 K、相位偏置记作 P、起始样本计数记作 n，忽略为流水对齐插入的寄存器，则并行线 i 的起始相位字为 `[P + K × (n + i)] mod 2^32`，同一条线下一拍增加 `N_DDS × K`。第 460–529 行把乘法分段，随后把同步位、各并行线的相位和每拍增量拼成 DDS 控制字。例如上述 K 在 16 路上的每拍增量为 3584875200。16 个硬件运算单元在这里共同生成一个高速载波。

这也说明同频重复、跳频和重新起相的区别。同频且保留计数时，两段波形服从同一个时间参考。改频后，新频率按当前计数重新计算相位，切换点两侧的瞬时相位未必相接。要求每段都从指定相位起步时，要检查该型号对 `phrst` 的支持。要求跳频边界相位连续时，还需根据切换计数补偿相位偏置，并核查实际模拟链路。

`signal_gen.v` 第 340–383 行给出输出计算。复包络为 I+jQ，载波实、虚分量为 C、S，选择 `product` 时形成实数 `I × C − Q × S`，再经过定点位截取和增益乘法。`dds` 直接选载波实部，`input` 选包络实部，`zero` 选零。第 325–327、381–383、481 行还区分了末值和有效标志。选择 `last` 时各并行线都取最后一路的最后一个样本，`tvalid` 仍跟随播放使能。要判断连接器上的静默电平，还要看后级如何使用这些信号。

### 由实验需求选择发生器

| 任务 | 适用核心 | 需要核对的实现差异 |
|---|---|---|
| 任意包络、相位循环、宽带脉冲 | `axis_signal_gen_v4/v5/v6` | v4 保留复乘的实虚计算，v5 只计算所需实部。v6 增加相位重置与末样点保持修正，可在综合时关闭 DDS 或去掉虚部存储 |
| 低速包络与 DAC 混频 | `axis_sg_int4_v1/v2` | 一拍读取一个复包络点，FIR 插值成 4 点。v1 频率和相位各 16 位，v2 各 32 位。驱动将包络默认幅度系数设为 0.9，给滤波过冲留余量 |
| 同时点亮多个预设频率 | `axis_sg_mux4_v1/v2/v3` | v1 的驱动无独立增益，v2 增加增益并扩展频率字，v3 改为实输出。三者都没有单独可写的逐音相位参数 |
| 多音且需要逐音相位 | `axis_sg_mux8_v1`、`axis_sg_mixmux8_v1` | 前者输出实数，后者输出 I/Q 并配合 DAC 数字混频器。频率、相位和增益先预设，定时命令选择掩码与时长 |
| 固定复幅度 | `axis_constant_iq` | 写寄存器后持续输出常量，载波依赖后级混频。另一个 `axis_constant` 把 valid 也置零，两者用途不同 |

驱动对照见 `qick_lib/qick/drivers/generator.py` 第 246–362、477–584 行。另有两处会直接影响实测幅度和时长。

- **平顶脉冲。** `asm_v2.py` 第 1797–1806、1832–1859 行把 `flat_top` 分为上升沿、恒幅段、下降沿。参数 `length` 只指定中间段。两翼取包络的前后两半，若包络拍数为奇数，中间一拍会被跳过。平段使用经缩放的 DDS 增益来匹配两翼，int4 还附加零增益描述以清空 FIR 的残留响应。
- **多音幅度。** `firmware/ip/axis_sg_mux8_v1/src/sg_mux8.v` 第 330–348、402 行按掩码中置位数选取和信号的 16 位。1、2、3–4、5–8 个音分别右移 0、1、2、3 位。原来只开一个音时，增加第二个音会使原音的数字幅度约减半。比较多音读出结果时应同时记录掩码与逐音增益。

### 接收端分开处理本振配置、数字混频和采样窗口

以 `firmware/ip/axis_dyn_readout_v1/src/` 为例，`axis_dyn_readout_v1.v` 第 43–57 行的 `s0_axis` 是 88 位定时配置，`s1_axis` 才接 ADC 数据。这里的端口分工和 SG-v6 不同。动态读出可以先在一个时刻更新本振，再在另一个时刻触发缓冲器记录结果。

1. **设置本振。** `asm_v2.py` 第 1943–1964、2046–2048 行处理与发生器共同的频率栅格、DAC 混频偏置及下变频符号。v2 默认使用绝对频率并翻转下变频频率字的符号。`ctrl_dyn_ro_v1.sv` 第 315–364 行再将频率、相位、持续拍数和模式分配给 DDS。配置中的持续拍数控制命令调度，积分窗口由缓冲器的长度寄存器决定。
2. **复数混频。** `down_conversion.v` 第 186–205 行将每个实样本分别乘以本振实部和虚部，组成低 16 位 I、高 16 位 Q 的输出。可切换到 DDS、输入或零来分段排查。输入模式经后续 FIR 后仍会被滤波，观察它时要确认取样位置。
3. **滤波和抽取。** `down_conversion_fir.v` 第 65–99 行将同一混频结果送往全速端口 `m0_axis` 和 FIR。后者做 8 倍抽取并从 `m1_axis` 输出。例中 ADC 为 2457.6 MS/s，RFDC 抽取为 1，读出输出为 307.2 MS/s。0.50 µs 对应 153.6 点，取整成 154 点后窗宽约 501.30 ns。多速率设计应先除以 RFDC 抽取倍数，再除以读出抽取倍数，见 `qick_lib/qick/drivers/readout.py` 第 29–33 行。

早期 `axis_readout_v1` 使用 16 位频率寄存器。`axis_readout_v2` 由处理系统写入配置，在写使能上升沿送入 FIFO。`axis_readout_v3` 也是 tProc 控制，但使用每拍 4 个实样本、4 倍抽取，驱动还对重采样后的逻辑时钟做了修正。判别读出方式时应同时查看 IP 类型、`tproc_ctrl` 和 `f_output`。

### 多频读出时，先看 DDS 位于选路之前还是之后

本节及后文各 IP 目录均相对于 `firmware/ip/`。多相滤波器组（PFB）先用并行 FIR 和 FFT 把宽带频谱分成若干子带，再用 DDS 把目标频率细调至基带。一个子带可以包含多个待测频率，能否把它们同时分开取决于混频器的位置。

- `axis_pfb_readout_v2/src/pfb_dds_mux.sv` 第 120、146 行依次连接 `ddsprod_v`、`pfb_mux`。8 个子带各自有 DDS，再选 4 个出口。两个出口若复用同一子带，就共享该子带的细调频率。
- `axis_pfb_readout_v3/src/pfb_readout.v` 第 60–120 行先选 4 个出口，再独立细调。v4 将出口增至 8 个。同一个子带可以重复选取并分别使用不同本振。两版 README 所述设计均有 64 个子带、50% 重叠和 32 倍抽取。查选路错误可看 `src/pfb/pfb_chsel.sv` 的 `ID_REG`，低字节指帧内拍号，高字节指并行线索引。
- 需要理解滤波算法时，从 v3 的 `src/pfb/pfb.sv` 第 46–145 行依次读 `firs`、`pfb_switch`、`ssrfft_8x64_sync` 和 `pimod_pfb`。最后一级按帧对奇数频点交替改符号。FFT 子目录的 README 提醒，帧中断流时这版实现可能舍弃样本后重新同步。另两套 `axis_pfba_pr_4x256_v1`、`axis_pfbs_pr_4x256_v1` 分别用于分析与合成，适合对照其 MATLAB 级联模型研究信号重建。

### 缓冲器决定最后看到的是曲线、积分点还是计数

`firmware/ip/axis_avg_buffer/src/avg_buffer.v` 第 142–221 行把触发和数据送往两套并行逻辑。通道若还接了反馈端口，tProc 可以在主机读回之前获得结果。

| 外部端口 | 内部路径 | 可观察的量 |
|---|---|---|
| `m0_axis` | `avg.sv` → 结果 RAM → 读出 | 正常模式下每窗一个 I/Q 累加结果，适合做扫描或判别 |
| `m1_axis` | `buffer.sv` → 波形 RAM → 读出 | 窗内每个有效 I/Q 样本，可观察脉冲抵达、稳定和衰减 |
| `m2_axis` | `avg_top.v` 的即时结果 FIFO | 可供 tProc 做低延迟条件分支。驱动追踪不到连接时将 `tproc_ch` 记为 −1 |

`avg.sv` 第 147–226、264–266 行在 `START_REG` 有效后等待触发，按有效样本累计，写完后等待触发撤销。若 154 个复样本全为 100+j20，普通模式向结果 RAM 写入 15400+j3080。后续按窗长归一化才得到 100+j20，跨多次重复取均值又是单独一步。光子计数模式改为统计 I 分量越过双阈值形成的上升沿，持续高电平不会每拍都加一。

其他三种硬件各有明确的取样位置。`axis_weighted_buffer/src/avg_buffer.v` 第 160–254 行把匹配滤波结果同时送到累加与逐点缓冲，解释轨迹时要考虑已加载的复权重。`mr_buffer_et/src/mr_buffer.vhd` 第 245–316 行实现多路并行写、集中读出，若接在动态读出模块的 `m0_axis` 全速混频输出，可观察抽取前的细节。`axis_buffer_ddr/src/axi_mst_write.sv` 第 238–274 行按触发和突发数组织 DDR 写入，适合较长记录，实际采样率仍由接入的上游流决定。

调试时先用逐点波形确定回波何时进入缓存，再调整触发偏移和窗口，最后切换到积分读出做扫描。若轨迹相位随时间缓慢旋转，先检查发射、接收的实际量化频率和时钟参考。若只有脉冲边缘缺失，优先检查触发与数字滤波延迟。上述源码可以解释数据格式和控制关系，连接器到连接器的时延仍需在目标硬件上测量。


<a id="ch10"></a>

## 10　板级工程与仿真｜追踪一条真实的发射、接收和反馈路径

### 从 12 个工程中选出要读的那个

先看 `firmware/projects/`。每个目录都决定一套具体的接线、采样率和存储深度。目录中的 `tprocv1` 或 `tprocv2` 指定定时处理器，`rfbv1` 和 `rfbv2` 标明射频前端版本。这两个版本号各管一件事。例如 `qick_tprocv1_111_rfbv2_standard` 把第一代处理器与第二代射频板组合起来。以下数量来自各自块设计脚本的 `create_bd_cell` 语句，表示 IP 实例数。一个复用发生器可以输出多个音调，一个滤波器组可以产生多路数字读出，二者都不能直接换算为物理接头数。

| 工程目录中 `qick_` 后的部分 | 发生器与读出配置 | 选读理由 |
|---|---|---|
| `tprocv1_111_standard`、`tprocv1_216_standard` | 各 7 个 V6、2 个 readout_v2 | 比较同一代处理器在两种板卡上的 RFDC 和时钟配置 |
| `tprocv1_111_rfbv1_standard`、`tprocv1_111_rfbv2_standard` | 各 7 个 V6、2 个 readout_v2、4 个 AXI Quad SPI | 追踪射频前端控制。两版分别引入双路和三路本振 SPI 复用逻辑 |
| `tprocv1_2x4_standard`、`tprocv1_4x2_standard` | 分别有 4、2 个 V6，各 2 个 readout_v2 | 两份 `proj.tcl` 第 23–24 行都选用 Real Digital RFSoC4x2 板定义 |
| `tprocv2_111_standard` | 8 个 V6、4 个动态读出 | 观察多路同类发生器与动态读出怎样接入 v2 |
| `tprocv2_216_demo` | V6、int4、mux8、mixmux8 四种发生器，含静态、动态、快速和 PFB 读出 | 对照不同接口，注意它与同板标准版的通道表有别 |
| `tprocv2_216_standard` | 4 个 V6、11 个 int4_v2、1 个 mixmux8、2 个动态读出、1 个 PFB v4 | 下面用它追踪一路收发 |
| `tprocv2_216_rfbv2_standard` | 发生器构成同上，3 个动态读出、1 个 PFB v4、11 个平均缓冲，另有时间标记器 | 查子卡控制、额外接收路径与事件计时 |
| `tprocv2_2x4_standard`、`tprocv2_4x2_standard` | 前者 4 个 V6、2 个动态读出。后者 2 个 V6、3 个动态读出，含加权缓冲与时间标记器 | 同一板定义下的两种资源分配 |

### 一次构建产生哪些文件

以 `firmware/projects/qick_tprocv2_216_standard/` 为例。`proj.tcl` 第 16–39 行创建面向 XCZU49DR 的工程，选定 ZCU216，注册 `../../ip` 并重建 IP 目录。第 48–60 行加入引脚约束 `ios.xdc` 和时序约束 `timing.xdc`，随后导入 `bd_2023-1.tcl`。第 68–83 行生成顶层封装 `d_1_wrapper.v`，设置综合和实现策略。查板级连接时先打开 BD 脚本，生成的顶层封装只承担端口衔接。

1. 按 `firmware/README.md` 第 6–20 行准备与芯片匹配的 Vivado 和许可。在本次快照中，两个 ZCU111 v1 射频板工程要求 2020.2，其余十项要求 2023.1。各脚本第 23 行附近检查工具版本。
2. 在 Vivado 的 Tcl Console 切换到所选工程目录，运行 `source ./proj.tcl`。脚本使用相对路径。若根目录不对，IP 仓库与约束文件都可能找不到。检查 BD 验证结果并查看地址分配。
3. 选择 **Generate Bitstream**。完成后检查实现后的时序汇总、未约束路径、跨时钟域报告和资源占用。若只改了 Python 的脉冲参数，通常只需重新编译实验程序。若要更换 FPGA 内部的 IP、连线或 BRAM 深度，才需要重新生成这套设计。
4. 将同一次构建的 `.bit` 和 `.hwh` 按相同文件名前缀配对。前者配置 FPGA，后者让软件识别 IP、参数和接口。`out/` 中的文件在 Git 树里是符号链接。Windows 若显示几十字节的文本，按里面的相对路径到 `top/top.runs/impl_1/` 和 `top/top.gen/sources_1/bd/d_1/hw_handoff/` 查找真实产物。另有的 `.ltx` 供调试探针使用。仓库 `qick_lib/qick/` 下随包提供的位流与这些工程链接需分开看。

### 用 ZCU216 v2 标准版读懂一条信号链

以下行号均指上面的 `bd_2023-1.tcl`。先搜实例名，再查 `connect_bd_intf_net` 两端的具体引脚。连接名称有时沿用旧编号，例如第 2395 行网名含 `translator_6`，实际连接的实例却是 `sg_translator_16`。

**发射端有三路输入。** 以 `axis_signal_gen_v6_0` 为例，处理系统经 AXI 访问控制寄存器。另两路分别送包络样点和定时指令。了解这一区别后，可以单独排查“波形已上传但端口无输出”的问题。

| 要追踪的内容 | 按数据方向依次经过的节点 | 关键行 |
|---|---|---|
| 控制寄存器 | `ps8_0_axi_periph/M02_AXI` → 发生器 `s_axi`，地址偏移为 `0x0004001C0000` | 2325、2518 |
| 包络装载 | `axi_dma_gen` → `axis_switch_gen` 的 M00 → 发生器 `s0_axis` | 2186、2298 |
| 定时命令 | `qick_processor_0/m0_axis` → `axis_cdcsync_v1_0` → `sg_translator_0` → `axis_register_slice_4` → 发生器 `s1_axis` | 2365、2246、2382、2278 |
| 生成的数字样点 | 发生器 `m_axis` → `axis_register_slice_0` → RFDC `s00_axis`。转换器的 `vout00` 接顶层 `vout0` | 2294、2274、2405 |

这一路的包络容量也能从源码算出。第 455–462 行把 0 号发生器的 N 设为 12，把 1 号设为 10。按 `firmware/README.md` 第 80–91 行给出的 V6 组织方式，每地址放 16 个样点，两路各有 65,536 和 16,384 个样点。按第 949–953、974、990 行的 DAC0 标称 9,584.64 MS/s、每拍 16 点、1 倍插值计算，单次顺序读完整张表约需 6.84 和 1.71 µs。恒幅段可单独设定时长，同一包络也可重复调用，因此这两个时间仅表示一遍放完包络表的长度。

**接收端从独立的模拟输入开始。** 顶层 `vin20_0` 接 RFDC 的 `vin20`，数字端 `m20_axis` 接 `axis_dyn_readout_v1_0/s1_axis`（2421、2402 行）。若要做实物回环，板外还要建立相应的模拟通路。读出配置从 tProc 的 `m4_axis` 经过 `axis_tmux_v1_0` 的 m1、`axis_cdcsync_v1_2` 和 `sg_translator_16` 到读出的 `s0_axis`（2375、2318、2250、2395 行）。采集窗口另由 `trig_10_o` 接到 `axis_avg_buffer_0/trigger`（2441 行）。读出频率已配好时，仍需检查触发及积分窗是否覆盖了返回脉冲。

**同一路读出如何同时服务软件和反馈。** 动态读出的 m0 接多速率缓冲选择器，m1 经广播器分到平均缓冲与 DDR 选择器（2262–2263、2226–2227、2316 行）。该平均缓冲有三种输出。

- m0 经 `axis_switch_avg` 和 `axi_dma_avg` 送回每个窗口的积分结果。m1 经 `axis_switch_buf` 和 `axi_dma_buf` 送回抽取后的 I/Q 时间序列（2196–2197、2299–2300 行）。第 2111–2112 行的 13 和 12 是地址位数，分别对应 8,192 个积分结果位置和 4,096 个抽取样点位置。
- m2 经 `axis_clk_cnvrt_avg_0` 到处理器 `s0_axis`（2198、2252 行），使程序可在片上使用单次积分结果。具体反应时间还包含积分窗、流水线、跨时钟和指令调度，不能用某一个时钟周期代替。
- 另一条 RFDC 数据流 `m21_axis` 进入 PFB v4，八个输出分别接 2 至 9 号广播器（2403、2266–2273 行）。因此在这个设计中，2 路动态读出与 PFB 的 8 路数字输出合计接到 10 个平均缓冲。

**时间单位要对准时钟域。** 第 882、922–925、950–963、2437 和 2469 行给出核心请求频率 215.04 MHz、定时端所接 DAC2 时钟 430.08 MHz、DAC0 逻辑时钟 599.04 MHz 和 ADC2 逻辑时钟 307.2 MHz。一个定时刻度约为 2.325 ns，DAC0 一拍约为 1.669 ns。要安排脉冲起点看前者，要解释 V6 的包络长度看后者。`timing.xdc` 第 38–67 行还说明哪些时钟域按异步关系约束。最终计算应读取实际加载固件的配置。

### 从离线程序到 RTL 仿真

`firmware/testbench/qick_testbench/` 是单独的仿真工程。它适合逐拍观察所选链路。先用随附向量可省去 Python 端重建步骤。

1. 用 Vivado 2023.1 打开 `qick_testbench.xpr`，确认仿真集 `sim_1`、顶层 `tb_qick` 和相关 IP 仿真文件就绪（第 2、48、544、668–679 行）。在 `src/tb/tb_qick.sv` 第 76–92 行保留默认 `test_basic_pulses` 和 `TEST_OUT_LOOPBACK`，运行行为仿真并让它继续到 `$finish`。若找不到文件，检查 XSim 工作目录到 `../../../../src/tb/` 的相对路径。
2. `tb_qick_tasks.svh` 第 18–112 行先用 `$readmemh` 装入指令、波形描述和数据存储器，再从 `sg_0.mem` 逐行读取十进制 I,Q，打包为高 16 位 Q、低 16 位 I。`tb_qick_stimuli.svh` 第 113–175 行负责复位、配置、启动、停止和发起读回。仿真直接初始化了三块 RAM，未覆盖实机的完整程序 DMA 装载路径。
3. 在 `qick_dut.sv` 里观察 tProc 的 m0 发射命令、发生器输出、ADC 返回、动态读出、触发以及缓冲 m0 和 m1 的有效位与数据。第 1024 行把缓冲触发接到 `trig_0_o`，第 1049–1052 行将 m2 数据和有效位留空。前述板级设计用的是 `trig_10_o`，并有完整反馈连线。调试触发要同时对照测试向量和被测模块。
4. 如果要换一组激励，先核对 `firmware/notebooks/qick_testbench/tests_generator.ipynb` 开头的模块搜索路径和 `soccfg.json` 位置。以 notebook 所在目录为工作目录时，配置文件应指向 `../../testbench/qick_testbench/soccfg.json`。编译后将 `print_pmem2hex()`、`print_wmem2hex()` 的标准输出分别保存为对应文件，再用 `print_sg_mem(sg_idx=0, gen_file=True)` 写包络。补上实验需要的 `dmem.mem` 后放到独立测试目录，并匹配 `TEST_NAME` 和读回窗口。

**可以手算验证的例子。** `src/tb/test_basic_pulses/wmem.mem` 第 3 行的频率字是 `02abc2bc`。结合 `soccfg.json` 第 439–489 行，按 32 位 DDS 公式计算，0x02abc2bc × 9584.64 / 2³² ≈ 99.99999962 MHz。第 11 行的 `f5955556` 按有符号值、2457.6 MHz 时钟换算约为 −99.99999962 MHz。两者对应同一音调的发射和反向数字混频。再看第 8 行的 `40000000`，对应 32 位相位满量程的四分之一，即 90°。这给出了检查波形和 I/Q 旋转的具体预期。

**把仿真和实板对齐。** `soccfg.json` 第 474、550–551 行记录 10 号触发和约 200 MHz 核心时钟。测试 DUT 只接了 0 号触发，测试顶层按约 200 MHz 驱动核心。前述 ZCU216 标准版则接 10 号读出触发，并请求 215.04 MHz 核心时钟。示例 notebook 同时使用 `ros=[...]` 和 `pins=[0]`。若删去数字输出后收不到数据，优先检查哪一个触发脉冲实际到达缓冲，再核对读出窗口。仿真参数、编译配置和板上位流应逐项比对。

**两个有针对性的练习。** 切换到 `test_issue361` 时，`tb_qick_stimuli.svh` 第 308–327 行让接收端的 `tready` 每 16 拍切换一次。观察 `m1_axis_buf_dec_tvalid` 与 `m1_axis_buf_dec_tdata`，在有效但下游未就绪时检查数据能否保持，统计两侧都就绪的传输次数并与读取长度 30 比较。切换到 `test_tproc_basic` 后，第 223–268 行直接修改内部计时信号以快速接近二次幂边界。这适合观察边界前后触发顺序，不能代替等长的实时时间稳定性测试。

**验证边界。** `tb_qick.sv` 第 476–531 行选择线性采样模型并显式加入 250 ns 传播延迟。这是仿真假设。第 647–677 行的量子位模拟器切换分支仍被注释。仿真运行到终点只能说明激励流程已经走完，还需对照预期波形、样点数及握手判定功能。实际射频频谱、触发抖动、模拟延迟和闭环响应都需要在目标硬件上测量。


<a id="ch11"></a>

## 11　从实验需求反查文件

### 11.1 例子，按 XY8 的顺序切换相位

> [跟读 11.3 节的完整实例](#xy8-tproc-v2)，从第二个 Y 脉冲查到汇编、72 位机器码、定时 FIFO 和 RF-DAC 输出。

若目标是做 NV 自旋操控，先单独测试相位序列。这个例子只编译 XY8 的八个相位标签，复用第 4 章的配置，用 `X Y X Y Y X Y X` 排列。两个脉冲均设 100 ns，名义起点间隔 250 ns。这些是教学取值，没有假设它们对应已校准的 π 旋转。

```python
from qick import QickConfig
from qick.asm_v2 import AveragerProgramV2

class PhaseTrain(AveragerProgramV2):
    def _initialize(self, cfg):
        self.declare_gen(ch=0, nqz=1)
        for name, deg in (("X", 0), ("Y", 90)):
            self.add_pulse(ch=0, name=name, style="const",
                           freq=500.0, phase=deg, gain=0.25,
                           length=0.100)

    def _body(self, cfg):
        for i, name in enumerate("XYXYYXYX"):
            self.pulse(ch=0, name=name, t=0.25*i)

cfg = QickConfig("firmware/testbench/qick_testbench/soccfg.json")
train = PhaseTrain(cfg, reps=1, final_delay=0.5, cfg={})
print(train.asm())
print(train.binprog['wmem'])
```

离线编译可见两条发射描述，改变的字段是 0° 与 90° 对应的相位字。每次调用只换 WMEM 地址和时间戳。

| 第几个脉冲 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 名义旋转轴 | X | Y | X | Y | Y | X | Y | X |
| WMEM 地址 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 时间戳，拍 | 0 | 108 | 215 | 323 | 430 | 538 | 645 | 753 |

**两个可以从编译结果直接看出的现象。** 0.25 × 430.08 等于 107.52，因此从绝对起点分别量化后，相邻脉冲间隔交替出现 107 或 108 拍。如果机械地每次加 108 拍，末端会累积偏差。第二，这段程序没有读出匹配，发射频率字是 224054701，比第 4 章的 224054700 多 1。名义频率相同，是否启用共同网格会改变实际值。

要把它扩展到真正的 NV 实验，需要另行安排激光初始化、首尾分析脉冲、校准后的 π 脉冲与自由演化间隔、信号及参考光子计数窗。先核对射频相位基准、各路传播延时和数字触发电平。仓库 `qick_demos/09_photon_counting.ipynb` 演示边沿计数，`qick_time_tagger` 处理事件时间，两条路线得到的数据不同。若只要求窗内计数，不必先实现逐事件时间记录。

### 11.2 不同改动对应的最短阅读路线

| 目标 | 先打开 | 再看 | 判断是否需要改固件 |
|---|---|---|---|
| 扫频或 ODMR | v2 教程 02、06 | `QickSweep1D`、`get_pulse_param`，若需同步解调还要更新 RO 配置 | 已有合适 DDS 和触发资源时多为程序改动。外部本振重调和 DDS 换频分开评估 |
| 相位循环与 XY8 | v2 教程 01、03、05 | `Pulse.expand`、`ctrl_sg_v6.sv`、`phrst` | 若时序和相位功能已有，先在软件内验证编译结果与示波器输出 |
| 光子计数或事件计时 | v1 示例 09 与 `drivers/peripherals.py` | `AxisAvgBuffer` 的边沿能力、`qick_time_tagger` 与其输入接线 | 缺相应计数器、比较器或输入时才考虑新工程 |
| 改积分权重 | `declare_readout(weights=...)` | `AxisWeightedBuffer.load_weights` 与 `axis_weighted_buffer` | 必须有支持权重输入的路径 |
| 加读出或增加输出 | 目标板 `bd_*.tcl` | 时钟、DMA、switch、buffer、端口、BRAM 和时序约束 | 通常要重建位流，并复查 HWH 和通道排序 |
| 增加自定义反馈运算 | 教程 04、`read_and_jump` | `qick_peripheral_template`、`qick_interfaces`、`qproc_core` | 先确认已有比较、算术和分支是否足够，再决定新增逻辑 |
| 做多板同步 | 教程 10、14 | `reference_clock.rst`、`xcom.rst`、`drivers/xcom.py` | 共同频率参考、共同起点、通道时延与相位校准要分别核实 |

<a id="xy8-tproc-v2"></a>

### 11.3　tProc v2 架构详解｜从 XY8 的一行 Python 追到 DAC 输出

**先跟踪第二个脉冲。** 在 Python 里写下 `self.pulse(ch=0, name="Y", t=0.25)` 后，编译器把它放到程序存储器的第 5 号地址。FPGA 读取第 1 号波形描述字，给这条命令附上绝对目标时刻 538，排入 0 号波形端口的队列。到达调度条件后，发生器用带 90° 偏置的 DDS 生成 960 个连续采样点，交给同一路 RF-DAC。

这条路径中有三个不同的时刻需要分清。**CPU 提交命令、调度器发出命令、模拟端出现电压**分别发生在不同模块中。用一条指令顺着电路往下读，就能看清每个模块负责哪一段时间。

[系统与实验](#xy8-arch) · [Python 和波形参数](#xy8-python) · [汇编和机器码](#xy8-asm) · [FPGA 处理器内核](#xy8-core) · [定时调度](#xy8-time) · [信号发生器与 DAC](#xy8-dac) · [源码索引与实验验证](#xy8-files)

> **复现范围**　源码固定为 [openquantumhardware/qick · 5fd628d](https://github.com/openquantumhardware/qick/tree/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d)。汇编、机器码和 WMEM 数据取自 QICK 0.2.458 编译 `PhaseTrain` 的结果。仓库中的 [测试配置](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/soccfg.json) 记录的软件版本为 0.2.367，运行时会有版本差异提示。板级连线另以 [ZCU216 的 tProc v2 标准工程](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_standard/bd_2023-1.tcl) 为例。下文区分离线编译结果、RTL 行为和按时钟推算的数值。没有连接开发板，也没有进行 RTL 仿真、示波器测量或 π 脉冲标定。

<a id="xy8-arch"></a>

#### 01　系统分工与信号路径

在 NV 色心实验里，需要同时决定微波何时打开、相位如何切换、激光何时触发，以及什么时候允许探测器计数。QICK 把这几类任务交给不同模块。

| 部分 | 主要职责 | 对于本例 |
|---|---|---|
| 上位机或板载 Python | 组织实验，编译控制程序 | 将 `XYXYYXYX` 展开为八次输出 |
| RFSoC 处理系统 PS | ARM 运行 Linux、PYNQ 和硬件驱动，通过 AXI / DMA 加载数据 | 配置通道并启动 tProc |
| FPGA 可编程逻辑 PL 中的 tProc v2 | 取指、计算、分支、循环和事件定时 | 安排八个脉冲的目标时刻 |
| PL 中的信号发生器 SG-v6 | 直接数字频率合成、包络处理和幅度控制 | 按相位偏置生成正弦波采样点 |
| RF Data Converter | 数模与模数转换 | RF-DAC 输出模拟微波，RF-ADC 可用于接收 |

`tProc v2` 是一颗由 FPGA 逻辑实现的专用处理器，具有独立的指令集、寄存器、程序存储器、算术单元和定时调度器。ARM 将程序装入后，FPGA 就能自主执行一轮或多轮序列，无须 Python 在每个脉冲开始时重新下发命令。

```mermaid
flowchart TB
    U["Python 实验与编译器"] --> PS["ARM / PYNQ / DMA"]
    subgraph PL["FPGA 可编程逻辑"]
        PM["程序存储器 PMEM"] --> CORE["tProc v2 内核"]
        WM["波形参数存储器 WMEM"] --> CORE
        CORE --> DISP["时间调度器"]
        DISP --> SG["SG-v6 信号发生器"]
        DISP --> IO["触发与数字输出"]
        DISP --> RO["读出与反馈"]
        RO --> CORE
    end
    PS --> PM
    PS --> WM
    SG --> DAC["RF-DAC"]
    DAC --> OUT["微波输出"]
    IO --> EXT["激光器与外部仪器"]
    ADC["RF-ADC"] --> RO
```

图中的读出与数字触发支路展示系统能力。本例只编译发射支路。

#### 02　XY8 的物理含义和时序

在共振、旋转波近似下，选取下面的相位约定，旋转坐标系中的驱动哈密顿量为

$$
H_{\mathrm{drive}}=\frac{\hbar\Omega}{2}
\left(\cos\phi\,\sigma_x+\sin\phi\,\sigma_y\right).
$$

相位偏置 $\phi=0^\circ$ 时对应 X 轴，$\phi=90^\circ$ 时对应 Y 轴。理想矩形脉冲满足 $\Omega t_p=\pi$ 才产生 π 旋转，其中 $\Omega$ 以弧度每秒表示。仅凭一个名为 X 的波形和 100 ns 的时长，无法断定自旋已经翻转。

| 参数 | 本例设定 | 物理意义 |
|---|---:|---|
| 微波载频 | 500 MHz | 编译演示值，实际实验按跃迁和射频链路确定 |
| 相位顺序 | X Y X Y Y X Y X | 同一条输出通道复用两种相位偏置 |
| 脉冲宽度 | 100 ns | 请求的有效输出时间 |
| 起点间隔 | 250 ns | 相邻等宽脉冲的名义中心距也为 250 ns |
| 边沿间的空闲时间 | 150 ns | 前一脉冲结束到下一脉冲开始 |
| 归一化增益 | 0.25 | 由数字满量程换算 |
| 重复次数 | 1 | 只运行一个八脉冲块 |

**八个脉冲的时序对照。** 每一行都能从下面的汇编与机器码表交叉验证。相对目标时刻从参考零点计算，最后一列假设初始参考时间已从 0 推进到第 430 拍。数字反映命令目标时间，实际模拟边沿还取决于后续链路。

| 脉冲 | 相位 | PMEM | WMEM | 请求起点 / ns | 指令时间 | 相对目标 / ns | 绝对目标 / 拍 |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | X · 0° | 4 | 0 | 0 | `@0` | 0.000 | 430 |
| 2 | Y · 90° | 5 | 1 | 250 | `@108` | 251.116 | 538 |
| 3 | X · 0° | 6 | 0 | 500 | `@215` | 499.907 | 645 |
| 4 | Y · 90° | 7 | 1 | 750 | `@323` | 751.023 | 753 |
| 5 | Y · 90° | 8 | 1 | 1000 | `@430` | 999.814 | 860 |
| 6 | X · 0° | 9 | 0 | 1250 | `@538` | 1250.930 | 968 |
| 7 | Y · 90° | 10 | 1 | 1500 | `@645` | 1499.721 | 1075 |
| 8 | X · 0° | 11 | 0 | 1750 | `@753` | 1750.837 | 1183 |

第二个脉冲的目标起点为 251.116 ns，第一个脉冲的数字宽度为 100.160 ns。按这两个数推算，首个空闲间隔约为 150.956 ns。下一段间隔略短，这是起点量化造成的。此处没有把模拟滤波器的上升、下降时间算进去。

<a id="xy8-python"></a>

#### 03　从 Python 实验类开始

下面是本章 `PhaseTrain` 的完整离线示例。在对应提交的仓库根目录执行，需要可用的 QICK v2 Python 环境。它只读取配置并编译，运行代码不会驱动射频端口。

```python
from qick import QickConfig
from qick.asm_v2 import AveragerProgramV2

class PhaseTrain(AveragerProgramV2):
    def _initialize(self, cfg):
        self.declare_gen(ch=0, nqz=1)
        for name, deg in (("X", 0), ("Y", 90)):
            self.add_pulse(ch=0, name=name, style="const",
                           freq=500.0, phase=deg, gain=0.25,
                           length=0.100)

    def _body(self, cfg):
        for i, name in enumerate("XYXYYXYX"):
            self.pulse(ch=0, name=name, t=0.25*i)

cfg = QickConfig("firmware/testbench/qick_testbench/soccfg.json")
train = PhaseTrain(cfg, reps=1, final_delay=0.5, cfg={})
print(train.asm())
print(train.binprog['wmem'])
```

[`AveragerProgramV2.__init__` 与 `make_program()`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py#L2736-L2860) 管理外层实验结构。`_initialize()` 定义可以重复使用的波形，`_body()` 定义一轮实验的具体操作。生成器的声明记录通道和奈奎斯特区，真正的硬件配置在加载程序时完成。

```mermaid
flowchart TD
    A["创建 PhaseTrain 对象"] --> B["清空实验计数器"]
    B --> C["_initialize 定义 X 和 Y"]
    C --> D["初始参考时间加 430 拍"]
    D --> E["建立 reps 硬件循环"]
    E --> F["执行八条波形写指令"]
    F --> G["等待、推进参考时间、计数"]
    G --> H{"重复次数已满足？"}
    H -->|否| F
    H -->|是| I["结束位置自跳转"]
```

`declare_gen(ch=0, nqz=1)` 选用逻辑生成器 0 和第一奈奎斯特区。`Pulse.expand()` 通过 `soccfg['gens'][0]['tproc_ch']` 得到端口号。当前配置映射到 `p0`，再由板级工程连接到 `axis_signal_gen_v6_0` 和 RF-DAC 的 `s00_axis`。更换固件后要重新查映射。

#### 04　从物理量计算控制字

[`StandardGenManager.params2pulse()`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py#L1740-L1826) 根据发生器能力调用 [`QickConfig` 的转换函数](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_asm.py)，把物理参数转换成硬件整数。这里的 SG-v6 具有 32 位频率字、32 位相位字、16 路并行 DDS，频率换算使用 9,584.64 MHz，逻辑时钟为 599.04 MHz。

**频率。** 频率字给出相邻采样点之间的相位增量。

$$
F=\operatorname{round}\left(\frac{500}{9584.64}\,2^{32}\right)=224054701.
$$

换回实际数字频率约为 500.000000324249 MHz，数字频率步进约为 2.232 Hz。这一节没有声明与接收端共用频率网格。第 4 章的 `Probe` 使用了 `ro_ch=0`，得到 224054700。相同的请求值在两种配置中相差一个频率字单位。

**相位。** 一个完整周期用 $2^{32}$ 个单位表示。相位偏置字 $P=\operatorname{round}(\phi\,2^{32}/360^\circ)$。

| 偏置 | 十进制 | 十六进制 |
|---:|---:|---|
| 0° | 0 | `0x00000000` |
| 90° | 1073741824 | `0x40000000` |
| 180° | 2147483648 | `0x80000000` |
| 270° | 3221225472 | `0xC0000000` |

**幅度。** 当前发生器的缩放上限为 32766。向零截断后，$G=\operatorname{trunc}(0.25\times32766)=8191$。数字满量程的四分之一不能直接换算成 0.25 V，实际电压还取决于 DAC 工作点、负载、滤波器和放大器。

**宽度。** 发生器以 599.04 MHz 计数，每个逻辑时钟约 1.66934 ns。

$$
L=\operatorname{round}(0.100\times599.04)=60,\qquad
t_p=\frac{60}{599.04}\ \mathrm{\mu s}=100.160256\ \mathrm{ns}.
$$

每拍产生 16 点，故每个有效脉冲含 $60\times16=960$ 个样点。这个 60 是发生器计数值，与调度器中的 108 拍属于不同的时钟域。

#### 05　波形描述字与三种存储器

[`Waveform.compile()`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py#L380-L408) 把频率、相位、包络地址、增益、长度和模式打包。以下各位段按 tProc 内部有效的 168 位格式列出。

| 字段 | 位段 | 宽度 | X | Y |
|---|---|---:|---:|---:|
| `freq` | 31…0 | 32 | 224054701 | 224054701 |
| `phase` | 63…32 | 32 | 0 | 1073741824 |
| `env` | 87…64 | 24 | 0 | 0 |
| `gain` | 119…88 | 32 | 8191 | 8191 |
| `length` | 151…120 | 32 | 60 | 60 |
| `conf` | 167…152 | 16 | 9 | 9 |

[`cfg2reg()`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py#L1600-L1649) 生成的模式值为 `9`，低五位是 `01001`。第 4 位 `phrst=0` 保留相干相位参考，第 3 位 `stdysel=1` 在空闲时输出数字零，第 2 位 `mode=0` 选择单次播放，最低两位 `outsel=01` 选择 DDS 直出。本例不需要另存逐点包络。

```python
# train.binprog["wmem"] 的传输格式，每行 8 个 32 位字
[
    [224054701,          0, 0, 8191, 60, 9, 0, 0],
    [224054701, 1073741824, 0, 8191, 60, 9, 0, 0]
]
```

| 存储器 | 单项有效位宽 | 测试配置深度 | 本例占用 | 功能 |
|---|---:|---:|---:|---|
| PMEM | 72 | 4096 | 22 | 存放 CPU 机器指令 |
| WMEM | 168 | 1024 | 2 | 存放 X 和 Y 的波形参数 |
| DMEM | 32 | 16384 | 0 | 按需存放数据、参数、计算结果或反馈信息 |

若把八个有效脉冲各自展开并逐点存成 16 位整数，仅活动段就需要 $8\times960\times2=15360$ 字节。当前方案重复引用两组参数，WMEM 有效内容共 42 字节，另外还需程序和传输填充。高斯、DRAG 等整形脉冲可以把 I/Q 包络存入发生器专用的 RAM，WMEM 中的 `env` 只给出地址。

<a id="xy8-asm"></a>

#### 06　从 `pulse()` 到汇编指令

`add_pulse()` 定义波形，`pulse()` 安排调用。看第二个 Y 脉冲时，可以同时沿两条路径跟踪。第一条计算“播放什么”，第二条计算“何时、从哪个端口播放”。

```mermaid
flowchart TD
    A["add_pulse 定义 Y"] --> B["params2pulse"]
    B --> C["Waveform 编译参数"]
    C --> W["WMEM 地址 1"]
    D["pulse 安排 Y"] --> E["Pulse.preprocess"]
    E --> F["时间换算为 108"]
    F --> G["Pulse.expand"]
    W -->|引用地址| G
    H["配置中的端口 p0"] --> G
    G --> I["WPORT_WR 汇编指令"]
    I --> J["Assembler 编码到 PMEM"]
```

1. [`pulse()`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py#L1496-L1514) 把 `Pulse(ch=0, name="Y", t=0.25)` 加入宏列表。
2. [`_make_asm()`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py#L2192-L2224) 运行预处理和翻译步骤。[`Pulse.preprocess()`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py#L986-L1007) 检查这个脉冲是否属于指定通道，更新该通道的预计结束时刻，也会检查时序冲突。
3. [`TimedMacro.convert_time()`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py#L811-L842) 使用 [`us2cycles()`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_asm.py#L696-L729) 换算时间。此次使用 430.08 MHz 的计时时钟，$0.25\times430.08=107.52$，四舍五入得到 108。
4. [`Pulse.expand()`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py#L1008-L1024) 查询 `wave2idx` 和 `tproc_ch`。立即数时间可直接编码在写端口指令中，动态时间则可能需要额外寄存器操作。
5. [`_make_binprog()`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py#L2148-L2190) 生成 PMEM、WMEM 和可选的 DMEM 内容。

第二个脉冲的指令字典为

```python
{"CMD": "WPORT_WR", "DST": "0", "SRC": "wmem",
 "ADDR": "&1", "TIME": "@108", "P_ADDR": 5, "LINE": 6}
```

`P_ADDR=5` 是程序地址，`&1` 是波形参数地址，`p0` 是端口，`@108` 是时间偏移。四者各有独立含义。八个时间戳分别对 $i\times0.25\times430.08$ 取整。若每次都把 108 累加到上一个时间戳，第八个就会得到 756，较本例的 753 多出 3 拍。

#### 07　完整汇编与循环语义

下面保留 `train.asm()` 的指令及标签，调整了缩进和空行。

```asm
NOP
REG_WR s12 imm #0
TIME #430 inc_ref
REG_WR r0 imm #0

reps:
WPORT_WR p0 wmem [&0] @0
WPORT_WR p0 wmem [&1] @108
WPORT_WR p0 wmem [&0] @215
WPORT_WR p0 wmem [&1] @323
WPORT_WR p0 wmem [&1] @430
WPORT_WR p0 wmem [&0] @538
WPORT_WR p0 wmem [&1] @645
WPORT_WR p0 wmem [&0] @753

REG_WR s15 label SKIP
WAIT [s15] @0 time
TIME #1011 inc_ref

REG_WR s12 op -op(s12 + #1)

REG_WR s15 label reps
TEST -op(r0 - #0)
JUMP [s15] -if(NZ) -wr(r0 op) -op(r0 + #1)

REG_WR s15 label NEXT
JUMP [s15]
```

| PMEM 地址 | 动作 | 对实验的影响 |
|---|---|---|
| 0–3 | 空操作，清零 `s12`，推进参考时间，清零 `r0` | 为第一轮预留约 1 µs 提前量，准备重复计数 |
| 4–11 | 八条 `WPORT_WR` | 按 X、Y、X、Y、Y、X、Y、X 顺序向端口 0 写事件 |
| 12–14 | 给 `s15` 装载地址并执行 `WAIT` | 时间等待伪指令展开为测试和条件跳转 |
| 15 | `TIME #1011 inc_ref` | 将后续事件的参考时间推进约 2.350725 µs |
| 16 | `s12` 加 1 | 更新实验计数器 |
| 17–19 | 装载循环入口，测试 `r0` 并条件跳转 | 本例 `reps=1`，执行一轮 |
| 20–21 | 装载结束地址并自跳转 | CPU 保持在结束位置，调度器仍可处理已入队的命令 |

**为什么会出现 `WAIT @0`？** [`wait_auto()`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py#L1451-L1474) 默认只考虑读出通道。`PhaseTrain` 没有读出窗，故时间参数是 0。该指令不会等到第八个微波脉冲结束。[`Instruction.WAIT()`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/tprocv2_assembler.py#L1876-L1912) 用测试和条件跳转实现等待，这也解释了为什么一条汇编伪指令占两个 PMEM 地址。

**为什么末尾要加 1011 拍？** 编译器按最后一个脉冲的计划结束位置，再加 `final_delay=0.5` µs，计算下一轮的时间原点。近似计算为 $(1.75+0.100160256+0.5)\times430.08\approx1010.76$ 拍，取整得到 1011。`inc_ref` 只移动参考原点，CPU 不会停在那里空等 1011 拍。`s12` 加一也不能用作 DAC 播放结束的回执。

**两种循环。** `enumerate("XYXYYXYX")` 在 Python 编译阶段展开成八条写端口指令。把 `reps` 改成 10000 时，原有的硬件循环计数、测试和跳转负责重复整个块，程序存储器无需保存一万份脉冲清单。

#### 08　把第二条波形指令拆成 72 位

汇编器 [`Assembler.list2bin()`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/tprocv2_assembler.py#L1008-L1119) 遍历指令列表。[`Instruction.PORT_WR()`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/tprocv2_assembler.py#L1595-L1654) 处理端口写入格式。

```asm
WPORT_WR p0 wmem [&1] @108
```

对应 `PMEM[5] = 0xDCE000200000003600`。一位十六进制数对应四个二进制位，因此 18 位十六进制正好是 72 位。

| 位段 | 位宽 | 本条指令的解码结果 |
|---|---:|---|
| 71…56 | 16 | `0xDCE0`，指定操作与数据来源的控制字段 |
| 55…45 | 11 | 1，立即数 WMEM 地址 |
| 44…39 | 6 | 0，目标波形端口 |
| 38…7 | 32 | 108，时间偏移 |
| 6…0 | 7 | 0，本例没有使用的低位字段 |

用 Python 可以对照解码。位段解释仅针对这条端口写指令，其他指令有各自的编码格式。

```python
word = 0xDCE000200000003600
assert (word >> 56) == 0xDCE0
assert (word >> 45) & 0x7ff == 1
assert (word >> 39) & 0x3f == 0
assert (word >> 7) & 0xffffffff == 108
assert word & 0x7f == 0
```

**完整 PMEM 对照表。** 机器码按高位在左的十六进制显示，保留前导零，便于同仿真或片上逻辑分析仪的结果对照。

| 地址 | 72 位机器码 | 指令或展开步骤 |
|---:|---|---|
| 0 | `000000000000000000` | `NOP` |
| 1 | `8C600000000000000C` | `REG_WR s12 imm #0` |
| 2 | `4C080000000000D700` | `TIME #430 inc_ref` |
| 3 | `8C6000000000000020` | `REG_WR r0 imm #0` |
| 4 | `DCE000000000000000` | `WPORT_WR p0 wmem [&0] @0` |
| 5 | `DCE000200000003600` | `WPORT_WR p0 wmem [&1] @108` |
| 6 | `DCE000000000006B80` | `WPORT_WR p0 wmem [&0] @215` |
| 7 | `DCE00020000000A180` | `WPORT_WR p0 wmem [&1] @323` |
| 8 | `DCE00020000000D700` | `WPORT_WR p0 wmem [&1] @430` |
| 9 | `DCE000000000010D00` | `WPORT_WR p0 wmem [&0] @538` |
| 10 | `DCE000200000014280` | `WPORT_WR p0 wmem [&1] @645` |
| 11 | `DCE000000000017880` | `WPORT_WR p0 wmem [&0] @753` |
| 12 | `8C600000000000070F` | `REG_WR s15 label SKIP` |
| 13 | `0811000005FFFFFB00` | `WAIT 展开 · TEST 时间条件` |
| 14 | `2911000005FFFFFB00` | `WAIT 展开 · JUMP 条件跳转` |
| 15 | `4C080000000001F980` | `TIME #1011 inc_ref` |
| 16 | `88000000060000008C` | `REG_WR s12 op -op(s12 + #1)` |
| 17 | `8C600000000000020F` | `REG_WR s15 label reps` |
| 18 | `081100001000000000` | `TEST -op(r0 - #0)` |
| 19 | `2988000010000000A0` | `JUMP [s15] -if(NZ) -wr(r0 op) -op(r0 + #1)` |
| 20 | `8C6000000000000A8F` | `REG_WR s15 label NEXT` |
| 21 | `2C0000000000000000` | `JUMP [s15]` |

#### 09　从 ARM 加载到 FPGA

离线的 `train.asm()` 只返回汇编文本。真正上板需要与板卡相匹配的 tProc v2 位流和 HWH 硬件描述，按实际 `soccfg` 重新生成实验程序，再向实际的 `soc` 对象调用 `train.run(soc)`。此处只解释调用关系。

```mermaid
flowchart TD
    R["train.run"] --> C["config_all"]
    C --> A["装载包络并配置发生器和读出"]
    A --> B["soc.load_bin_program"]
    B --> D["tProc 驱动与 DMA"]
    D --> P["PMEM · 22 项"]
    D --> W["WMEM · 2 项"]
    D -.-> M["可选 DMEM · 本例为空"]
    P --> S["选择启动源并启动 tProc"]
    W --> S
```

| 层级 | 源码入口 | 发生的操作 |
|---|---|---|
| 程序对象 | [`qick_asm.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_asm.py#L1099-L1158) | `config_all()` 处理停止、配置和加载，`run()` 选择启动源并执行启动 |
| 板卡 | [`qick.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick.py#L1857-L1875) | `load_bin_program()` 组织三类存储内容并调用驱动 |
| 驱动 | [`drivers/tproc.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/drivers/tproc.py#L644-L762) | `load_mem()` 经 DMA 写入，装入程序后按需加载 WMEM、DMEM，也可读回检查 |
| RTL | [`qproc_mem_ctrl.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_mem_ctrl.v#L117-L142) | 取出传输字中的有效位，写入目标存储器 |
| 存储器 | [`qcore_mem.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qcore_mem.v#L54-L123) | 双端口 RAM 分别服务 PS 侧访问与核心侧执行 |

每个传输项为 256 位。22 个程序项与 2 个波形项共需 $(22+2)\times32=768$ 字节，不含控制寄存器写入、校验回读等额外开销。这里的传输量和 42 字节的 WMEM 有效参数量是不同的统计口径。

<a id="xy8-core"></a>

#### 10　tProc v2 的 RTL 结构

从 [处理器源码目录](https://github.com/openquantumhardware/qick/tree/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src) 打开顶层文件。`axis_qick_processor.sv` 提供 AXI 接口，内部的 `qick_processor.sv` 连接核心、时钟、存储器访问、外设和调度器。`qproc_core.sv` 进一步把 CPU 与本地存储器组织起来。

```mermaid
flowchart TB
    ARM["ARM / AXI / DMA"] --> AXI["axis_qick_processor"]
    subgraph P["qick_processor"]
        MC["存储接口 qproc_mem_ctrl"]
        CTRL["运行控制 qproc_ctrl"]
        subgraph C["qproc_core"]
            PM["PMEM"] --> CPU["qcore_cpu"]
            WM["WMEM"] --> CPU
            DM["DMEM"] <--> CPU
            REG["寄存器组与运算单元"] <--> CPU
        end
        MC --> PM
        MC --> DM
        MC --> WM
        CTRL --> CPU
        CTRL --> T["qproc_time_ctrl"]
        INPUT["输入与反馈"] --> CPU
        CPU --> D["qproc_dispatcher"]
        T --> D
    end
    AXI --> MC
    AXI --> CTRL
    D --> OUT["波形、触发和数字输出端口"]
```

| RTL 文件 | 在这轮 XY8 中的职责 |
|---|---|
| [`axis_qick_processor.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/axis_qick_processor.sv) | 连接板级 AXI、时钟、寄存器及波形端口 |
| [`qick_processor.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qick_processor.sv) | 集成控制核和调度器，将端口事件交给分发逻辑 |
| [`qproc_core.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_core.sv) | 连接 CPU、存储器和内核接口 |
| [`qcore_cpu.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qcore_cpu.sv) | 取指、译码、选择 WMEM 并提交写端口事件 |
| [`qcore_reg_bank.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qcore_reg_bank.sv) | 保存通用寄存器、特殊寄存器和波形寄存器 |
| [`qcore_mem.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qcore_mem.v) | 保存编译得到的 22 条指令和 2 组波形 |
| [`qcore_ctrl_hazard.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qcore_ctrl_hazard.sv) | 检查流水线相关性与端口写冲突，必要时插入空拍 |
| [`qproc_ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_ctrl.sv) | 启动、停止和复位控制，并维护参考时间 |
| [`qproc_time_ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_time_ctrl.sv) | 维护共享的绝对时间计数器 |
| [`qproc_dispatcher.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_dispatcher.sv) | 计算事件目标时间、排队并驱动各输出端口 |
| [`_qproc_defines.svh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/_qproc_defines.svh#L47-L52) | 定义内部 `PORT_DT` 等数据结构 |

#### 11　CPU 怎样执行 PMEM 地址 5

```mermaid
flowchart TD
    A["IF 取指"] --> B["ID 译码"]
    B --> C["RD 读操作数"]
    C --> D["X1 产生地址 1"]
    D --> E["X2 选择波形与时间"]
    D --> M["读取 WMEM 条目 1"]
    M --> E
    E --> O["提交端口 0 的命令"]
    E -.-> W["WR 其他指令写回寄存器"]
    H["冲突检测"] -.-> B
    H -.-> C
```

**IF 取指。** 当程序计数器指向地址 5 时，[取指逻辑](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qcore_cpu.sv#L106-L139) 把 72 位机器码拆成高 16 位控制字段和低 56 位操作数字段。

```verilog
assign if_op_code = pmem_dt_i[71:56];
assign if_op_data = pmem_dt_i[55:0];
```

**ID 译码和 RD 读操作数。** [译码逻辑](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qcore_cpu.sv#L161-L268) 辨认波形端口写操作。地址与时间都采用立即数，取出的值分别为 1、108。像 `s12 + #1` 这样的运算还需要读取寄存器。`r0` 等是通用寄存器，`s12`、`s15` 等有特殊用途，`w0` 至 `w5` 保存一组波形参数。

**X1 产生地址。** [X1 阶段](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qcore_cpu.sv#L369-L394) 从地址操作数的低位生成 `x1_wave_addr`，本次选中 WMEM 的地址 1。

```verilog
assign x1_wave_addr = x1_rsA0_dt[WMEM_AW-1:0];
```

**X2 取得波形。** [X2 数据选择器](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qcore_cpu.sv#L423-L433) 可以选择波形寄存器或 WMEM 输出。这条指令选择 `wmem_r_dt_i`，获得带 90° 相位偏置的完整描述字。

```verilog
assign x2_wave_w_dt = x2_ctrl.cfg_port_src ? reg_wave_dt : wmem_r_dt_i;
```

[端口输出逻辑](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qcore_cpu.sv#L712-L720) 同时选择时间、类型、地址和数据。`port_we_o` 有效时，调度器接收一条 207 位的内部事件。

| 字段 | 位宽 | 此时的数值或含义 |
|---|---:|---|
| `p_time` | 32 | 108，由立即数提供 |
| `p_type` | 1 | 波形端口类 |
| `p_addr` | 6 | 端口 0 |
| `p_data` | 168 | Y 的频率、相位、包络地址、增益、长度和模式 |

写端口的主要效果在 X2 已经完成。涉及寄存器运算的指令还要写回结果。各流水阶段可以重叠，但 [写端口冲突检测](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qcore_ctrl_hazard.sv#L216-L221) 会在需要时插入空拍，因此不能把八条波形指令直接等同于八个 CPU 周期。

<a id="xy8-time"></a>

#### 12　定时调度器如何让 CPU 提前安排事件

假设 CPU 在目标时间前 200 ns 就执行到了这条 Y 指令。它可以把命令提前放入队列，继续安排后面的 X、Y 脉冲。每个端口的调度器按同一个硬件时间基准检查队首命令。这个机制让 CPU 计算、微波发射和其他端口的定时输出可以重叠进行。

| 时间量 | 位宽 | 来源与含义 |
|---|---:|---|
| $t_{\mathrm{abs}}$ | 48 位 | [绝对时间计数器](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_time_ctrl.sv)，由计时时钟推进 |
| $t_{\mathrm{ref}}$ | 48 位 | [参考时间寄存器](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_ctrl.sv#L294-L348)，定义用户时间零点 |
| $t_{\mathrm{usr}}$ | 32 位 | 启用时间读取时，核心读取绝对时间与参考时间之差的低 32 位，按有符号数解释 |
| $t_{\mathrm{instruction}}$ | 32 位 | 端口写指令给出的有符号偏移，本例为 108 |
| $t_{\mathrm{target}}$ | 48 位 | 入队时参考时间与符号扩展后的偏移之和 |

$$
t_{\mathrm{usr}}=t_{\mathrm{abs}}-t_{\mathrm{ref}},\qquad
t_{\mathrm{target}}=t_{\mathrm{ref}}+t_{\mathrm{instruction}}.
$$

从零参考开始，`TIME #430 inc_ref` 使 $t_{\mathrm{ref}}=430$。第一个 X 的目标为 $430+0=430$，第二个 Y 的目标为 $430+108=538$。相对于硬件时间原点，Y 的命令目标为 $538/430.08=1.250930$ µs。相对于第一个 X，则是 $108/430.08=0.251116$ µs。两个数的差来自参考时间。

[`qproc_dispatcher.sv` 的写入逻辑](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_dispatcher.sv#L135-L169) 用端口号选择 FIFO，把 32 位相对时间符号扩展后加到 48 位参考时间上。队列里保存的是 **168 位波形参数副本和 48 位绝对目标时间**，每项共 216 位。端口类型和地址已经用于选择队列，所以这里与 CPU 的 207 位内部事件宽度不同。

```mermaid
flowchart TB
    subgraph C["CPU 时钟域 c_clk_i"]
        A["读取 WMEM 条目 1"] --> P["Y 的 168 位描述字"]
        B["时间偏移 108"] --> S["相加得到 538"]
        R["参考时间 430"] --> S
    end
    P --> Q["端口 0 的双时钟 FIFO"]
    S --> Q
    subgraph T["计时时钟域 t_clk_i"]
        Q --> H["读取队首波形与时间戳"]
        H --> K{"时间已超过目标且允许传输？"}
        TIME["48 位绝对时间"] --> K
        K -->|否| H
        K -->|是| OUT["弹出队首并发往 SG-v6"]
    end
```

[波形 FIFO 与时间比较器](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_dispatcher.sv#L247-L279) 用 `c_clk_i` 写入，用 `t_clk_i` 读出。某个端口的命令按先进先出顺序处理，队列不负责重新排序。如果先放入一个很晚的事件，再放入一个更早的事件，后者必须等前一个离队。不同端口可以各自排队。已入队数据保留当时的波形值与时间，后续修改参考时刻只影响新事件。

**硬件何时放行。** RTL 比较注册后的绝对时间与队首目标时间，采用严格大于判断。还需满足计时已使能、队列非空、前两拍没有相邻弹出冲突以及下游准备就绪等条件。[输出寄存器](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_dispatcher.sv#L365-L391) 随后驱动 AXI Stream 的 `tvalid` 和 `tdata`。

```mermaid
sequenceDiagram
    participant CPU as tProc CPU
    participant Q as 端口 0 FIFO
    participant T as 时间调度器
    participant SG as 信号发生器
    participant D as RF-DAC
    CPU->>Q: X 参数与目标 430
    CPU->>Q: Y 参数与目标 538
    CPU->>Q: X 参数与目标 645
    CPU->>Q: 其余五条命令
    Note over CPU,Q: 核心继续执行后续程序
    T->>Q: 首条命令满足输出条件
    Q->>SG: X 的波形参数
    SG->>D: 连续 60 拍，每拍 16 点
    T->>Q: 第二条命令满足输出条件
    Q->>SG: Y 的波形参数
    SG->>D: 连续 60 拍，每拍 16 点
```

图中箭头表示先后和依赖关系，不按时间比例绘制。把这条指令放进队列、从队列取出、生成第一个采样点、在示波器上看到电压边沿，分别隔着不同的硬件阶段。若要给出模拟端相对外触发的绝对延迟，需要测量整条链路。

<a id="xy8-dac"></a>

#### 13　从 tProc 端口到发生器控制口

在 [ZCU216 标准工程的 Block Design](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_standard/bd_2023-1.tcl#L2246-L2405) 中，从 `qick_processor_0/m0_axis` 开始追踪 0 号通道，实际连接顺序如下。

```mermaid
flowchart TB
    A["qick_processor_0 / m0_axis"] -->|"168 位波形参数"| B["axis_cdcsync_v1_0"]
    B --> C["sg_translator_0"]
    C -->|"160 位控制字"| D["axis_register_slice_4"]
    D --> G["axis_signal_gen_v6_0 / s1_axis"]
    ENV["独立的包络装载通道 s0_axis"] -.-> G
    G -->|"m_axis 每拍 256 位样点"| E["axis_register_slice_0"]
    E --> F["usp_rf_data_converter_0 / s00_axis"]
    F --> OUT["vout00 连接 vout0"]
```

- [`cdcsync.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_cdcsync_v1/src/cdcsync.sv) 负责跨时钟域。定时输出逻辑和发生器分别工作在 430.08 MHz 和 599.04 MHz，需要把控制字完整地交给目标时钟域。
- [`sg_translator.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_sg_translator/src/sg_translator.v#L51-L99) 将 168 位通用描述字重新排列为 160 位的 SG-v6 命令。不同类型的发生器和读出模块各自使用相应格式。
- AXI Register Slice 为数据和握手插入寄存器级。`s1_axis` 携带波形命令，独立的 `s0_axis` 用于加载包络。当前恒幅脉冲没有逐点包络装载的需求。

| SG-v6 位段 | 内容 | 本例 Y 脉冲 |
|---|---|---:|
| 31…0 | 频率控制字 | 224054701 |
| 63…32 | 相位偏置 | 1073741824 |
| 79…64 | 包络地址，取低 16 位 | 0 |
| 111…96 | 增益，取低 16 位 | 8191 |
| 143…128 | 长度，取低 16 位 | 60 |
| 145…144 | 输出选择 | 01 |
| 146 | 单次或周期播放 | 0 |
| 147 | 空闲输出选择 | 1 |
| 148 | 相位复位 | 0 |

其余保留位由翻译器填零。检查自定义波形参数时，除了 WMEM 的字段宽度，还要检查目标 IP 实际接收的位数。

#### 14　SG-v6 的命令 FIFO、状态机与数据通路

[`axis_signal_gen_v6.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/axis_signal_gen_v6.v) 是 IP 顶层，[`signal_gen_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/signal_gen_top.v) 集成输入命令 FIFO、包络存储器、控制与生成逻辑。这里的 FIFO 缓冲已到达发生器的控制字，前面的 tProc FIFO 负责带时间戳的未来事件。两者在不同位置承担不同任务。

```mermaid
flowchart TB
    A["来自 s1_axis 的命令"] --> B["命令 FIFO"]
    B --> C["ctrl_sg_v6 状态机"]
    C --> FP["频率和相位"]
    C --> LEN["长度计数与使能"]
    C --> G["增益"]
    FP --> D["16 路 DDS"]
    E["I/Q 包络 RAM"] --> P["复数乘法器"]
    D --> P
    D -->|本例直出| M["输出源选择器"]
    E --> M
    P --> M
    M --> A1["增益乘法与定点截取"]
    G --> A1
    A1 --> O["有效输出或空闲输出"]
    LEN --> O
    O --> DATA["每拍 16 个 16 位样点"]
```

[`ctrl_sg_v6.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/ctrl_sg_v6.sv#L292-L398) 中的两个主要状态是 `READ_ST` 和 `CNT_ST`。读取 Y 命令后，控制逻辑加载频率、相位、增益和长度，安排 60 个逻辑时钟的有效数字输出。状态转移提前考虑了流水线，所以 RTL 在内部计数接近结束时便切回读取状态。

```mermaid
stateDiagram-v2
    [*] --> READ_ST
    READ_ST --> READ_ST: 等待命令
    READ_ST --> CNT_ST: 得到波形参数
    CNT_ST --> CNT_ST: 推进样点和长度计数
    CNT_ST --> READ_ST: 准备读取下一条
```

#### 15　500 MHz 正弦波和 16 路并行 DDS

直接数字频率合成器用相位累加器得到每个采样点的相位。先把并行电路想象成按样点顺序做运算。若频率字是 $F$，相位偏置为 $P$，则在理想余弦约定下

$$
\Phi_{n+1}=(\Phi_n+F)\bmod 2^{32},\qquad
x[n]=A\cos\left(2\pi\frac{\Phi_n+P}{2^{32}}\right).
$$

X 取 $P=0$，Y 取 $P=2^{30}$。在同一相位参考下，这等于给 Y 增加 $\pi/2$。频率由相邻采样点相位的增量决定，整体偏置决定旋转轴，幅度由后级乘法器控制。

**如何用 599.04 MHz 逻辑提供 9.58464 GS/s？** 采样率除以逻辑时钟恰好为 16。FPGA 把相邻 16 个样点分配给 16 条并行数据通路，在一次逻辑时钟内交给 RF-DAC。

| 逻辑时钟 | DDS 0 | DDS 1 | DDS 2 | … | DDS 15 |
|---:|---|---|---|---|---|
| 0 | x[0] | x[1] | x[2] | … | x[15] |
| 1 | x[16] | x[17] | x[18] | … | x[31] |
| 2 | x[32] | x[33] | x[34] | … | x[47] |
| 3 | x[48] | x[49] | x[50] | … | x[63] |
| 59 | x[944] | x[945] | x[946] | … | x[959] |

同一拍中相邻通路的相位差为 $F$，同一条通路跨一拍前进 $16F$。[并行相位逻辑](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/ctrl_sg_v6.sv#L437-L529) 中的 `pinc_N` 和 `phase_v0[i]` 分别对应这两个量。

```verilog
assign pinc_N      = pinc_r2*N_DDS;
assign phase_v0[i] = pinc_r2*i;
```

#### 16　X 和 Y 共用怎样的相位参考

两个脉冲之间即使输出数字零，发生器内部的相位参考仍可以继续推进。[`ctrl_sg_v6.sv` 的计数逻辑](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/ctrl_sg_v6.sv#L306-L314) 在同步及相位复位条件同时满足时清零，否则每个发生器时钟增加 `N_DDS`。

```verilog
if (sync_reg == 1'b1 && phrst_int == 1'b1)
    cnt_n <= 0;
else
    cnt_n <= cnt_n + N_DDS;
```

设 $n_0$ 是为当前脉冲捕获的样点时间参考，$k$ 是该脉冲内的数据组序号，$j=0,\ldots,15$ 是并行通路编号。理想相位字可写作

$$
\Phi_{k,j}=\left[(n_0+16k+j)F+P\right]\bmod 2^{32}.
$$

当 `phrst=0`，X 和 Y 的 90° 差异指相对于同一连续参考的相位偏置差。X 的第一个样点没有必须等于余弦峰值的约束，Y 的第一个样点也未必是零。若每段都重置相位，则要重新分析每段起点与旋转坐标系之间的关系。

在 500 MHz 下，载波周期为 2 ns，90° 在时间上等效于四分之一周期，即 0.5 ns。直接写入相位字可以完成旋转轴切换，无须把整个包络移动 0.5 ns。**载波相位分辨率和包络起点分辨率是两项不同的指标。**

#### 17　从数字波形到模拟端口

[`signal_gen.v` 的输出路径](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/signal_gen.v#L340-L383) 先选择信号源，再完成增益运算和空闲控制。

| `outsel` | 数据来源 | 典型用途 |
|---:|---|---|
| 0 | DDS 与 I/Q 包络相乘的结果 | 高斯或 DRAG 脉冲 |
| 1 | DDS 直出 | 当前的恒幅载波 |
| 2 | 波形存储器 | 直接输出自定义样点 |
| 3 | 数字零 | 零数据 |

本例选择 DDS 直出，实数样点经过定点乘法。`[30 -: 16]` 表示从第 30 位向下取 16 位，即第 30 至 15 位。

```verilog
assign prodg_y_full_real[i] = prodg_a_real[i] * gain_la;
assign round[i] = prodg_y_full_real_r2[i][30 -: 16];
```

可近似理解为 $y[n]\approx x[n]\times8191/2^{15}$。空闲时，`stdysel=1` 使电路输出数字零。实际射频端的残余载波、关断时间和振铃还会受到 DAC、模拟滤波器与放大器的影响。

每个逻辑时钟输出 $16\times16=256$ 位数据。[RF Data Converter 配置](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_standard/bd_2023-1.tcl#L949-L991) 中该通道的采样率为 9.58464 GS/s，发生器时钟为 599.04 MHz，每拍 16 个样点，插值倍率为 1。数据经 `axis_register_slice_0` 到 `s00_axis`，最终由 `vout00` 接到板级端口 `vout0`。一个样点间隔约 104.334 ps，960 点对应约 100.160 ns 的数字有效段。

<a id="xy8-files"></a>

#### 18　第二个 Y 脉冲的逐文件追踪表

沿下表顺读，就能把同一条命令在各层的表示对应起来。调试时可以从第一处与预期不符的步骤开始，缩小需要检查的范围。

| 步骤 | 文件或模块 | 对第二个 Y 脉冲做了什么 |
|---:|---|---|
| 1 | [本节 Python 示例](#xy8-python) | `PhaseTrain._body()` 在 `i=1` 时选择 Y，起点 0.25 µs |
| 2 | [`asm_v2.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py#L1740-L1826) | `add_pulse` 建立 X、Y 两个可复用定义 |
| 3 | [`qick_asm.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_asm.py) | 计算频率 224054701、相位 1073741824、长度 60 和时间 108 |
| 4 | [`asm_v2.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py#L986-L1024) | `Pulse.expand()` 确定端口 p0、地址 1 和时间 @108 |
| 5 | [`tprocv2_assembler.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/tprocv2_assembler.py#L1595-L1654) | 产生 `0xDCE000200000003600`，放到 PMEM 地址 5 |
| 6 | [`qick.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick.py#L1857-L1875) | 将编译结果交给板卡驱动 |
| 7 | [`drivers/tproc.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/drivers/tproc.py#L644-L762) | 加载程序及波形存储器 |
| 8 | [`qproc_mem_ctrl.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_mem_ctrl.v) | 从 DMA 字中提取 72 位和 168 位的有效数据 |
| 9 | [`qcore_mem.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qcore_mem.v) | 保存 PMEM[5] 和 WMEM[1] |
| 10 | [`qcore_cpu.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qcore_cpu.sv) | 取指、译码、读取 Y 描述字并提交 207 位端口事件 |
| 11 | [`qproc_time_ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_time_ctrl.sv) 与 [`qproc_ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_ctrl.sv) | 分别提供绝对计数和参考时刻 |
| 12 | [`qproc_dispatcher.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_dispatcher.sv) | 将目标 538 和 Y 的参数写入 216 位队列，按条件发出 |
| 13 | [`cdcsync.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_cdcsync_v1/src/cdcsync.sv) | 跨到发生器时钟域 |
| 14 | [`sg_translator.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_sg_translator/src/sg_translator.v) | 将 168 位描述字转换为 160 位控制字 |
| 15 | [`signal_gen_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/signal_gen_top.v) | 从 `s1_axis` 接收命令并缓冲 |
| 16 | [`ctrl_sg_v6.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/ctrl_sg_v6.sv) | 配置相位偏置、频率增量和 60 拍有效窗口 |
| 17 | [`signal_gen.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/signal_gen.v) | DDS 和增益电路生成 960 个连续采样点 |
| 18 | [`bd_2023-1.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_standard/bd_2023-1.tcl#L2246-L2405) | 定义数据经寄存器切片送往 RF-DAC 的连接 |
| 19 | RF Data Converter | 通过 `vout0` 输出模拟微波，电压和到达时间需实测 |

#### 19　四种时钟分别限制什么

| 时钟或速率 | 本例数值 | 周期或样点间隔 | 影响 |
|---|---:|---:|---|
| tProc 内核 `f_core` | 200 MHz | 5 ns | 指令流水线吞吐率，还受指令类型和停顿影响 |
| tProc 计时 `f_time` | 430.08 MHz | 2.32515 ns | 事件时间戳步进 |
| 发生器 `f_fabric` | 599.04 MHz | 1.66934 ns | 恒幅脉冲长度步进 |
| DAC 采样率 $f_s$ | 9.58464 GS/s | 104.334 ps | 模拟载波对应的数字采样间隔 |

200 MHz 来自本例离线测试配置。[标准 ZCU216 工程](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_standard/bd_2023-1.tcl#L882) 的内核时钟请求值为 215.04 MHz。两份资料分别用于复算编译结果与追踪工程连线。实际板卡须重新读取配置，不能把其中一份的数值直接套到另一份上。

如果想把一个脉冲延后，先查 `f_time`。如果要调整矩形脉冲的宽度，查 `f_fabric`。若只想给载波增加 90° 偏置，改相位字。需要评估最密集的事件流能否持续运行时，再检查核心吞吐率、FIFO、背压与发生器忙碌时间。

#### 20　从相位演示扩展到 NV 色心实验

```mermaid
flowchart TB
    P["Python 实验参数"] --> T["tProc v2"]
    T --> W["波形端口"]
    T --> G["激光触发"]
    T --> R["读出与计数窗"]
    W --> D["DDS 与 RF-DAC"]
    D --> A["微波放大器与天线"]
    G --> L["AOM 与激光"]
    A --> NV["NV 色心"]
    L --> NV
    NV --> F["荧光探测器"]
    F --> C["计数或模拟采集"]
    R --> C
    C --> Q["FPGA 处理与可选反馈"]
    Q -.-> T
```

一轮真实的实验通常从激光极化开始，接着用制备 π/2 脉冲建立相干叠加态，加入对称自由演化时间和校准过的八个 π 脉冲，最后用分析 π/2 脉冲把相位映射到布居，再安排激光读出、信号窗与参考窗。具体相位循环、首尾半间隔和有限脉宽修正需要按目标测量确定。

| 实验需求 | 可复用的 QICK 功能 | 上板前后要确认的事项 |
|---|---|---|
| 切换微波频率和相位 | DDS 的频率与相位字 | 实际跃迁、射频链路、参考源与相干性 |
| π 和 π/2 旋转 | 增益、脉宽和包络 | 用 Rabi 振荡标定幅度与脉宽 |
| 关断微波 | 空闲数字零或外部开关触发 | 消光比、振铃、关断时间与泄漏 |
| 激光同步 | tProc 触发输出 | 电平、极性、AOM 响应与传播延迟 |
| 光子计数 | 固件中的计数或事件计时模块 | APD 输出接口、计数带宽、时间窗与实际固件资源 |
| 多次积分或扫描 | 硬件循环、寄存器和参数扫描 | 重复周期、计数溢出和长期漂移 |
| 实时反馈 | 输入端口、比较和条件跳转 | 读出结果就绪时刻与后续事件提前量 |

若 APD 提供数字脉冲，可先对照 [光子计数示例](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/09_photon_counting.ipynb) 和板卡实际输入。只关心窗内总计数与需要逐个记录光子到达时间的实验，对硬件要求不同。现有固件没有合适输入或计数器时才需要增加相应逻辑。

**建议的验证顺序**

1. 以数字触发作为示波器参考，同时观察微波包络，测量到达延迟、八个起点和宽度。检查的是实际输出边沿。
2. 用共同参考进行相干下变频或 I/Q 解调，比较 X、Y 段的相位偏置与跨次运行的重复性。
3. 观察空闲段的残余载波、关断速度和振铃，必要时评估外部射频开关。
4. 通过 Rabi 实验标定 π 与 π/2 条件，再加入准备、分析和读出步骤。
5. 重复采集并记录漂移，分别检查时钟参考、射频链路与光子计数窗。

#### 21　源码阅读顺序与结论

第一次读可以分成三轮。先读 `asm_v2.py`、`qick_asm.py` 和 `tprocv2_assembler.py`，用手算结果核对 `PMEM[5]` 与 `WMEM[1]`。第二轮读 `qcore_mem.v`、`qcore_cpu.sv`、`qproc_time_ctrl.sv` 和 `qproc_dispatcher.sv`，重点跟踪 108 如何变为 538。第三轮读 `sg_translator.v`、`ctrl_sg_v6.sv`、`signal_gen.v` 和板级 Tcl，追踪 90° 相位偏置、60 拍长度和 960 个采样点。

**整个例子可以归纳成四层。** Python 定义实验，编译器生成控制程序和参数，tProc v2 按统一时间基准调度事件，SG-v6 与 RF-DAC 生成最终的模拟信号。设计类似仪器时，可以将时间戳 FIFO 与并行相干 DDS 分开验证，再标定从数字命令到实验端的固定延迟与重复性。

**延伸阅读**　[tProcessor v2 技术手册](https://docs.qick.dev/latest/tprocv2_trm.html) · [tProcessor v2 时间模型](https://docs.qick.dev/latest/topics/timing.html) · [Signal Generator v6 文档](https://docs.qick.dev/latest/firmware/generators/sg_v6.html) · [固定提交的源码](https://github.com/openquantumhardware/qick/tree/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d)

[返回第 11 章](#ch11) · [继续阅读部署与排错](#ch12) · [查找逐文件索引](#ch14)

<a id="ch12"></a>

## 12　部署、维护与排错

### 12.1 三种运行方式

**板上直接运行。** ARM 端 Jupyter 导入 `QickSoc`，用对应位流和 HWH 初始化板卡，获取 `soc.get_cfg()`。先确认 tProc 类型、发生器和实际接线，再做一次低风险回环。判断时间窗口是否合适时，先看 `acquire_decimated`。在同一块板上反复构造 `QickSoc` 可能导致重新加载位流并重置硬件状态。

**PC 离线与远程。** 只做量化和编译可以读取保存的配置 JSON。要控制真实板卡，可参考 `pyro4/00_nameserver.ipynb`、`01_server.ipynb`、`02_client.ipynb` 的顺序。以 [pyro.py](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/pyro.py#L99) 的实际返回值为准，使用 `soc, soccfg = make_proxy(ns_host)`。`ns_host` 是名称服务器地址，名称服务和板上代理是两个角色。该版 [快速入门](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/quick_start.rst#L675-L690) 特别提示 Pyro4 采用 pickle，避免在不受信任网络暴露该服务。

**队列执行。** `aws/` 里的 SideQICK 是共享设备的另一种方式。用户侧 `WorkloadManager` 组织实验程序，设备侧 `QickClient` 获取工作负载、执行并回传。实际使用还需部署相应队列、配置设备和用户。此链路承担任务分发，单次实验内的脉冲间隔仍由板上程序决定。

### 12.2 开始实验前先保存这些信息

```python
# 已与目标板建立连接，且 soccfg 为 QickConfig 或 QickSoc
import qick
print(qick.__version__)
print(soccfg["board"], soccfg["sw_version"], soccfg["fw_timestamp"])
print(soccfg["tprocs"][0])
for i, g in enumerate(soccfg["gens"]):
    print(i, g["type"], g.get("dac"), g.get("tproc_ch"), g.get("f_fabric"))
for i, r in enumerate(soccfg["readouts"]):
    print(i, r.get("adc"), r.get("tproc_ctrl"), r.get("trigger_port"),
          r.get("f_output"), r.get("buf_maxlen"))
```

同时保存位流与 HWH 的来源、外部参考、物理连线、触发定义、程序配置、编译后实际扫点和单位。`QickConfig.dump_cfg` 可用于保存配置信息。对时序敏感的实验，再记录示波器或采集卡看见的物理时间，分别标明软件请求值、硬件量化值和仪器实测值。

### 12.3 有症状时按路径定位

| 现象 | 第一项检查 | 继续定位 |
|---|---|---|
| PC 导入 QickSoc 失败 | `__init__.py` 的平台判断 | 编译用 QickConfig，板上运行才需要完整硬件驱动 |
| 创建 v2 程序时报处理器不匹配 | 读 `tprocs[0].type` 和 revision | 核对 HWH、随包镜像和另外构建的 v2 工程 |
| 读出声明报频率设置错误 | 配置中是否存在 tproc_ctrl | `qick_asm.py` 第 1216–1224 行区分静态和动态 |
| 程序有脉冲指令，端口无输出 | 确认启动源、DAC 映射、增益和输出选择 | 检查 `p.asm()`、WMEM、时钟锁定以及实际射频前端路由 |
| 发射正常，读出始终接近零 | 确认实际回环、ADC 映射、触发端口 | 扫描触发偏移，观察逐点波形，核对读出本振和滤波延迟 |
| 平均后信号变小、相位漂移 | 查看单次 I/Q 和收发实际频率 | 确认共用参考、DDS 网格、相位复位语义及模拟电缆延迟 |
| 反馈像是滞后一拍 | 确认结果端口确实连回 tProc | 用相反相位交替输入，扫等待余量并比较 DMEM 中的值 |
| 一加扫描就溢出 | 区分是逐点总长度还是积分未读积压 | 查 `buf_maxlen`、`avg_maxlen`、每次触发数、软件吞吐和时间间隔 |
| 新增 IP 后 Python 看不到 | 检查 HWH 里有没有该实例、VLNV 和接口 | 查看驱动 bindto、`configure_connections`、元数据追踪和 `map_signal_paths` |

### 12.4 测试覆盖和文档差异

本提交的 `.github/workflows/test_zcu111.yml` 在特定 ZCU111 运行器上测试部分传统 Notebook。`update_version.yml` 处理版本号，`wheels.yml` 负责包发布。固件仿真、CI 实板测试、离线编译分别能验证不同内容，某一类通过不能推导其他层也已验证。

| 容易照抄的地方 | 本提交的核实结果 |
|---|---|
| 教程目录的 `README.rst` 提到 `emulator/` | 固定提交的根目录未发现该路径。本文用现有测试配置做离线编译，没有把它称为完整模拟器 |
| v2 教程将 `_body` 描述为每次 shot 的主体 | Python 在构建阶段调用它生成硬件循环体，实时重复由 tProc 执行 |
| 示例把 `make_proxy` 整体赋给 soc | 对照真实返回值，应解包为硬件代理和配置对象 |
| 1 μs 换算、FIFO 位号、触发口 | 分别见第 6、8、10 章。涉及实际运行时优先比对同一提交的驱动、RTL、目标 BD 和读回的配置 |
| 看到根目录 `hardware/README.md` 中的前端开发状态 | 还需结合 `rfboard.py` 与教程 15 阅读，不宜用旧说明推定当前能取得哪些子卡 |

<a id="ch13"></a>

## 13　各级 README 摘要和建议阅读顺序

### 13.1 29 份 README 各自解决什么问题

| 路径或文件组 | 数量 | 重点 |
|---|---:|---|
| `README.md` | 1 | 项目范围、支持板卡、软件固件兼容、发布规则、贡献和开源承诺。详见第 1 章 |
| `qick_demos/README.md` | 1 | 传统示例的能力清单，包含脉冲、相干控制、扫描、条件分支和量子测量 |
| `docs/README.md` | 1 | Sphinx 构建、严格检查引用与检查外链 |
| `docs/source/tutorials/README.rst` | 1 | 两代教程地图。v2 有 00–10、14、15，v1 有 00–09 的链接。高级教程有额外硬件条件 |
| `firmware/README.md`、`firmware/ip/README.md` | 2 | 前者重点是 Vivado 建工程、RFDC 格式、连线、BRAM 和 DMA 参数，后者只有 IP 总目录简介 |
| `axis_signal_gen_v5/v6` 下的 README | 2 | v5 说明实部输出的精简设计，v6 还说明相位相干、相位复位及末样本逻辑 |
| `axis_pfb_readout_v2/v3/v4` 下的 README | 3 | v2 为 8 子带选 4 路，v3 与 v4 在 64 子带中分别选 4 或 8 路并进行独立细调 |
| `axis_pfba_pr_4x256_v1` 和 `axis_pfbs_pr_4x256_v1` | 2 | 可级联的分析和合成两侧，用来研究多相滤波器组信号重建 |
| 以上模块中的 FFT 子目录 | 4 | SSR FFT、TLAST 对齐和中途断流后的重同步限制 |
| `firmware/testbench/qick_testbench/src/tb/test_*/README` | 8 | 普通脉冲、极短脉冲、多包络、问题 359 和 361、量子比特模拟、随机基准与 tProc 基础功能 |
| `hardware/README.md` 与 `hardware/ZCU111_v2/README.md` | 2 | 前端资料索引和 V2 装配修订。装配文件有具体元件和吸波材料更改 |
| `aws/README.md` | 1 | SideQICK 的用户端、板上端和云队列依赖 |
| `qick_lib/qick/ipq_pynq_utils/README.md` | 1 | IPQ 时钟工具的原始说明，涉及 CLK104、PLL、SYSREF 和多 tile 同步 |

### 13.2 三轮阅读，每轮都有可以核对的结果

1. **先以实验使用者的身份读。** 看 `quick_start.rst`、第 1 章随包镜像表和相应的 00、01。做完后应能解释自己的发生器和读出接在哪个转换器上、触发从何处进入。
2. **再以程序开发者的身份读。** 运行第 4 章离线例子，依次翻 `asm_v2.py` 的 `make_program`、`Pulse.expand`、`_make_asm` 和 `qick_asm.py` 的 `acquire`。试改一个脉宽、一个相位或一个扫描点数，检查 WMEM、PMEM 和结果形状分别怎样变化。
3. **最后以 FPGA 设计者的身份读。** 在第 10 章的 BD 中定位发射参数、包络、触发和积分反馈，转到 `qick_processor`、`qick_sg_translator`、`axis_signal_gen_v6`、`axis_dyn_readout_v1`、`axis_avg_buffer`。用仿真刺激检查有效位、就绪信号、样点数和时间戳，再决定哪些路径要上板量测。

根目录说明回答“项目提供什么”。实际板卡的配置和 BD 回答“现在接了什么”。Python 程序与汇编回答“将要执行什么”。RTL、仿真与物理测量则分别回答逻辑如何实现、在给定激励下怎样响应、仪器端口最终出现什么。读到某一层时，带着明确的观察量继续往下查，通常比从目录第一行开始顺读更快。

<a id="ch14"></a>

## 14　逐文件索引

逐一列出本次提交中的每个文件和符号链接。按模块归组，同名文件可用完整路径区分。共有 1,572 项、1,086 种不同的 Git 文件内容。51 条链接按路径计入，链接对象的大小指路径文本。文件用途依据源码、配置、项目引用或命名归纳，二进制与重复生成物只说明工程角色。点击文件路径可打开相同提交的 GitHub 页面。

**目录定位**

[根目录](#g0)　·　[.github](#g1)　·　[qick_lib/qick](#g2)　·　[qick_lib/qick/board_utils](#g3)　·　[qick_lib/qick/drivers](#g4)　·　[qick_lib/qick/ipq_pynq_utils](#g5)　·　[qick_demos](#g6)　·　[docs](#g7)　·　[docs/source](#g8)　·　[docs/source/_static](#g9)　·　[docs/source/firmware](#g10)　·　[docs/source/images](#g11)　·　[docs/source/topics](#g12)　·　[docs/source/tutorials](#g13)　·　[firmware](#g14)　·　[firmware/board_files](#g15)　·　[firmware/common_ip_files](#g16)　·　[firmware/hdl](#g17)　·　[firmware/ip](#g18)　·　[firmware/ip/axis_avg_buffer](#g19)　·　[firmware/ip/axis_buffer_ddr](#g20)　·　[firmware/ip/axis_cdcsync_v1](#g21)　·　[firmware/ip/axis_constant](#g22)　·　[firmware/ip/axis_constant_iq](#g23)　·　[firmware/ip/axis_dyn_readout_v1](#g24)　·　[firmware/ip/axis_kidsim_v3](#g25)　·　[firmware/ip/axis_pfb_readout_v2](#g26)　·　[firmware/ip/axis_pfb_readout_v3](#g27)　·　[firmware/ip/axis_pfb_readout_v4](#g28)　·　[firmware/ip/axis_pfba_pr_4x256_v1](#g29)　·　[firmware/ip/axis_pfbs_pr_4x256_v1](#g30)　·　[firmware/ip/axis_readout_v1](#g31)　·　[firmware/ip/axis_readout_v2](#g32)　·　[firmware/ip/axis_readout_v3](#g33)　·　[firmware/ip/axis_register_slice_nb](#g34)　·　[firmware/ip/axis_reorder_iq_v1](#g35)　·　[firmware/ip/axis_resampler_2x1_v1](#g36)　·　[firmware/ip/axis_set_reg](#g37)　·　[firmware/ip/axis_sg_int4_v1](#g38)　·　[firmware/ip/axis_sg_int4_v2](#g39)　·　[firmware/ip/axis_sg_mixmux8_v1](#g40)　·　[firmware/ip/axis_sg_mux4_v1](#g41)　·　[firmware/ip/axis_sg_mux4_v2](#g42)　·　[firmware/ip/axis_sg_mux4_v3](#g43)　·　[firmware/ip/axis_sg_mux8_v1](#g44)　·　[firmware/ip/axis_signal_gen_v4](#g45)　·　[firmware/ip/axis_signal_gen_v5](#g46)　·　[firmware/ip/axis_signal_gen_v6](#g47)　·　[firmware/ip/axis_terminator](#g48)　·　[firmware/ip/axis_tmux_v1](#g49)　·　[firmware/ip/axis_tproc64x32_x8_v1](#g50)　·　[firmware/ip/axis_weighted_buffer](#g51)　·　[firmware/ip/mr_buffer_et](#g52)　·　[firmware/ip/qick_com](#g53)　·　[firmware/ip/qick_interfaces](#g54)　·　[firmware/ip/qick_peripheral_template](#g55)　·　[firmware/ip/qick_processor](#g56)　·　[firmware/ip/qick_sg_translator](#g57)　·　[firmware/ip/qick_time_tagger](#g58)　·　[firmware/ip/qick_vec2bit](#g59)　·　[firmware/notebooks](#g60)　·　[firmware/projects/qick_tprocv1_111_rfbv1_standard](#g61)　·　[firmware/projects/qick_tprocv1_111_rfbv2_standard](#g62)　·　[firmware/projects/qick_tprocv1_111_standard](#g63)　·　[firmware/projects/qick_tprocv1_216_standard](#g64)　·　[firmware/projects/qick_tprocv1_2x4_standard](#g65)　·　[firmware/projects/qick_tprocv1_4x2_standard](#g66)　·　[firmware/projects/qick_tprocv2_111_standard](#g67)　·　[firmware/projects/qick_tprocv2_216_demo](#g68)　·　[firmware/projects/qick_tprocv2_216_rfbv2_standard](#g69)　·　[firmware/projects/qick_tprocv2_216_standard](#g70)　·　[firmware/projects/qick_tprocv2_2x4_standard](#g71)　·　[firmware/projects/qick_tprocv2_4x2_standard](#g72)　·　[firmware/testbench](#g73)　·　[hardware](#g74)　·　[pyro4](#g75)　·　[aws](#g76)　·　[graphics](#g77)

<a id="g0"></a>

### 根目录　·　6 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`.gitignore`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/.gitignore) | 配置与数据 | 设置 Git 忽略项，含 Jupyter 检查点等本地生成物。 |
| [`.readthedocs.yaml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/.readthedocs.yaml) | 配置与数据 | 线上文档构建环境，指定 Sphinx 配置、依赖文件和呈现 Notebook 所需的 Pandoc。 |
| [`CITATION.cff`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/CITATION.cff) | 文档 | 机器可读引用信息，指定首选论文与 DOI，科研引用优先核对这里。 |
| [`LICENSE`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/LICENSE) | 文档 | 主项目 MIT 许可文本，发布副本时查看声明要求。内嵌子项目另有许可文件。 |
| [`README.md`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/README.md) | README | 项目定位、板卡、软件与固件入口、发布兼容承诺和贡献约定。第 1 章是该文件的中文摘要。 |
| [`setup.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/setup.py) | Python | 根安装脚本。读 VERSION 和 README，发现 qick_lib 下的包，按平台选择 PYNQ 依赖，把位流、HWH 和时钟数据打包。 |

<a id="g1"></a>

### .github　·　5 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`.github/SUPPORT.md`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/.github/SUPPORT.md) | 文档 | 反馈问题前的支持渠道和说明。 |
| [`.github/dependabot.yml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/.github/dependabot.yml) | 配置与数据 | 自动依赖更新配置。查看扫描目录和更新周期。 |
| [`.github/workflows/test_zcu111.yml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/.github/workflows/test_zcu111.yml) | 配置与数据 | 在带 zcu111 标签的运行器安装软件并用 pytest/nbmake 运行选定传统教程。覆盖范围不能代替所有板卡实测。 |
| [`.github/workflows/update_version.yml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/.github/workflows/update_version.yml) | 配置与数据 | 把 PR 编号写入包版本末段，解释同一 minor 下版本号的变化。 |
| [`.github/workflows/wheels.yml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/.github/workflows/wheels.yml) | 配置与数据 | 构建并发布 Python wheel，核对打包与 PyPI 发布条件。 |

<a id="g2"></a>

### qick_lib/qick　·　21 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`qick_lib/qick/VERSION`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/VERSION) | 配置与数据 | 包版本读数 0.2.458。和固件时间戳、处理器 revision 分别记录。 |
| [`qick_lib/qick/__init__.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/__init__.py) | Python | 读取版本，选默认板级位流，按架构导出 QickSoc，常规导出 QickConfig 与 v1 程序类。v2 类从 asm_v2 导入。 |
| [`qick_lib/qick/asm_v1.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v1.py) | Python | 第一代汇编程序生成器。声明通道，分配寄存器页，写脉冲参数、时间和触发，解析标签并生成 64 位指令。先看 QickProgram。 |
| [`qick_lib/qick/asm_v2.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/asm_v2.py) | Python | 第二代高级编译器。参数量化与扫描、波形管理、计时宏、循环、寄存器分配、汇编和测量模板。第 4 章示例的主体。 |
| [`qick_lib/qick/averager_program.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/averager_program.py) | Python | v1 的重复、寄存器扫描和多维循环模板。对照三个 make_program 及其输出整理方法。 |
| [`qick_lib/qick/helpers.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/helpers.py) | Python | 数值量化、余弦／高斯／DRAG／三角包络、NumPy 序列化及奈奎斯特区换算等通用函数。 |
| [`qick_lib/qick/ip.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ip.py) | Python | 硬件绑定公共层。SocIP 映射寄存器，QickMetadata 追踪 AXI 流、DMA、时钟与触发网络。 |
| [`qick_lib/qick/parser.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/parser.py) | Python | 从 v1 汇编文本进入二进制编码。用于手写 .asm 的解析、转换与加载。 |
| [`qick_lib/qick/pyro.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/pyro.py) | Python | 名称服务、设备代理注册与客户端连接函数。make_proxy 返回 (soc, soccfg)。 |
| [`qick_lib/qick/pyro_cli.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/pyro_cli.py) | Python | 解析名称服务地址、端口及代理名称，调用 start_server 的命令行入口。 |
| [`qick_lib/qick/qick.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick.py) | Python | 板卡控制总入口。QickSoc 组合 Overlay 与 QickConfig，发现连接、配置 RFDC、处理程序装载、启动和读回。 |
| [`qick_lib/qick/qick_111.bit`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_111.bit) | 硬件产物 | ZCU111 随包可编程逻辑位流，需配同名 HWH，处理器代际依据匹配描述文件识别。 |
| [`qick_lib/qick/qick_111.hwh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_111.hwh) | 硬件产物 | ZCU111 随包镜像的硬件交接元数据。实查包含 tProc v1、7 个 v6 发生器、2 个静态 v2 读出及 2 个积分缓冲。 |
| [`qick_lib/qick/qick_216.bit`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_216.bit) | 硬件产物 | ZCU216 随包可编程逻辑位流，需配同名 HWH，处理器代际依据匹配描述文件识别。 |
| [`qick_lib/qick/qick_216.hwh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_216.hwh) | 硬件产物 | ZCU216 随包镜像的硬件交接元数据。实查包含 tProc v1、7 个 v6 发生器、2 个静态 v2 读出及 2 个积分缓冲。 |
| [`qick_lib/qick/qick_4x2.bit`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_4x2.bit) | 硬件产物 | RFSoC4x2 随包可编程逻辑位流，需配同名 HWH，处理器代际依据匹配描述文件识别。 |
| [`qick_lib/qick/qick_4x2.hwh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_4x2.hwh) | 硬件产物 | RFSoC4x2 随包镜像的硬件交接元数据。实查包含 tProc v1、2 个 v6 发生器、2 个静态 v2 读出及 2 个积分缓冲。 |
| [`qick_lib/qick/qick_asm.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/qick_asm.py) | Python | 两代公用。QickConfig 换算单位，AbsQickProgram 保存资源，AcquireMixin 实现测量与数组处理。 |
| [`qick_lib/qick/rfboard.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/rfboard.py) | Python | ZCU111 RF 板与 ZCU216 子卡层。把衰减器、混频器、滤波器和开关按实际信号链组合。 |
| [`qick_lib/qick/streamer.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/streamer.py) | Python | DataStreamer 后台线程轮询 shot 计数，分批搬运积分结果。出现数据积压时检查步长、地址回绕与异常队列。 |
| [`qick_lib/qick/tprocv2_assembler.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/tprocv2_assembler.py) | Python | 将 v2 指令字典或文本转换为 72 位机器码及 DMA 排列。按指令族查 Instruction 对应编码。 |

<a id="g3"></a>

### qick_lib/qick/board_utils　·　4 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`qick_lib/qick/board_utils/__init__.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/board_utils/__init__.py) | Python | 按环境板型选择供电监测、风扇控制、DAC AVTT 和 I²C 路径。 |
| [`qick_lib/qick/board_utils/gpio.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/board_utils/gpio.py) | Python | Linux GPIO 字符设备封装，定义请求结构、输入输出行句柄及批量读写。 |
| [`qick_lib/qick/board_utils/pmbus.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/board_utils/pmbus.py) | Python | IRPS5401 和 PMBus 电压管理接口，供初始化代码调用。 |
| [`qick_lib/qick/board_utils/sensors.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/board_utils/sensors.py) | Python | Linux 传感器库封装，提供芯片与特征遍历、读取和板上监测。 |

<a id="g4"></a>

### qick_lib/qick/drivers　·　7 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`qick_lib/qick/drivers/__init__.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/drivers/__init__.py) | Python | 空的驱动子包标识文件，具体实现由并列模块提供。 |
| [`qick_lib/qick/drivers/generator.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/drivers/generator.py) | Python | 脉冲、任意包络、插值、多音和恒定 I/Q 发生器驱动。沿 configure_connections 和 load 追踪样本。 |
| [`qick_lib/qick/drivers/hardware.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/drivers/hardware.py) | Python | SPI 与射频前端芯片驱动，含偏置、衰减、增益、开关、滤波和本振设置。 |
| [`qick_lib/qick/drivers/peripherals.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/drivers/peripherals.py) | Python | 时间标记、通信、网络及串扰补偿对象。使用前先查对应 IP 是否在目标固件中。 |
| [`qick_lib/qick/drivers/readout.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/drivers/readout.py) | Python | 静态／动态／PFB 读出、常规和加权缓冲、MR 与 DDR 驱动。检查 transfer_avg 和 transfer_buf。 |
| [`qick_lib/qick/drivers/tproc.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/drivers/tproc.py) | Python | v1、v2 实时处理器寄存器、连接和存储读写。程序装载、启动源与执行计数的底层入口。 |
| [`qick_lib/qick/drivers/xcom.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/drivers/xcom.py) | Python | QICK_Xcom 多板通信驱动。包括本地标志、板号、控制命令和状态寄存器。 |

<a id="g5"></a>

### qick_lib/qick/ipq_pynq_utils　·　46 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`qick_lib/qick/ipq_pynq_utils/.gitignore`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/.gitignore) | 配置与数据 | IPQ 子包对 Python、编辑器和打包产物的忽略规则。 |
| [`qick_lib/qick/ipq_pynq_utils/LICENSE`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/LICENSE) | 文档 | IPQ PYNQ 工具自身的 BSD 3-Clause 许可文本。 |
| [`qick_lib/qick/ipq_pynq_utils/MANIFEST.in`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/MANIFEST.in) | 配置与数据 | 单独发布 IPQ 工具时附带许可、说明、寄存器映射、C 声明和时钟文件的清单。 |
| [`qick_lib/qick/ipq_pynq_utils/README.md`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/README.md) | README | IPQ 工具原说明。涵盖 CLK104、LMK/LMX、MTS 与参考时钟规划，适用板型要独立核对。 |
| [`qick_lib/qick/ipq_pynq_utils/docs/images/dataconverter_clocking_overview.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/docs/images/dataconverter_clocking_overview.png) | 图片与附件 | RF 数据转换器时钟结构概览，辅助理解参考频率和采样时钟的关系。 |
| [`qick_lib/qick/ipq_pynq_utils/docs/images/dataconverter_context.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/docs/images/dataconverter_context.png) | 图片与附件 | RF 数据转换器在板级系统中的位置示意。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/__init__.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/__init__.py) | Python | 导出 CLK104、LMX2594、ZCU208Board 等主要对象。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/boards.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/boards.py) | Python | RFTileConfig、RFDCConfig 和 ZCU208Board。读取转换器要求并协调相应时钟配置。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/clock_models.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/clock_models.py) | Python | 将字段、寄存器、多寄存器值组合成 LMX2594、LMK04828B 和 CLK104 等器件模型。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-0204M80_10172019_I_D.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-0204M80_10172019_I_D.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 204.80 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-0245M76_10172019_I_D.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-0245M76_10172019_I_D.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 245.76 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-0491M52_10172019_I_D.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-0491M52_10172019_I_D.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 491.52 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-1024M00_11052019_D.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-1024M00_11052019_D.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 1024.00 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-1966M08_10172019_I_D.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-1966M08_10172019_I_D.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 1966.08 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-2211M84_10172019_I_D.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-2211M84_10172019_I_D.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 2211.84 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-2457M60_10172019_I_D.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-2457M60_10172019_I_D.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 2457.60 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-3072M00_10172019_I_D.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-3072M00_10172019_I_D.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 3072.00 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-3932M16_10172019_I.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-3932M16_10172019_I.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 3932.16 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-4096M00_11052019_D.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-4096M00_11052019_D.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 4096.00 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-4423M68_10172019_I_D.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-4423M68_10172019_I_D.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 4423.68 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-4915M20_10172019_I_D.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-4915M20_10172019_I_D.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 4915.20 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-5898M24_10172019_I_D.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-5898M24_10172019_I_D.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 5898.24 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-6144M00_10172019_I_D.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-6144M00_10172019_I_D.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 6144.00 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-6881M28_10172019_I_D.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-6881M28_10172019_I_D.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 6881.28 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-7372M80_10172019_I_D.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-7372M80_10172019_I_D.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 7372.80 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-7864M32_10172019_I.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-7864M32_10172019_I.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 7864.32 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-8192M00_11052019.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-8192M00_11052019.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 8192.00 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-8847M36_10172019_I.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-8847M36_10172019_I.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 8847.36 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-9830M40_10172019_I.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/clockFiles/LMX2594_REF-245M76__OUT-9830M40_10172019_I.txt) | 配置与数据 | LMX2594 时钟寄存器预设，文件名标示参考 245.76 MHz、输出 9830.40 MHz。按设计参考频率选取，与实验脉冲载频分开。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/lmk04828b_regdump_defaults.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/lmk04828b_regdump_defaults.txt) | 配置与数据 | LMK04828B 默认寄存器值，供时钟模型初始化。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/lmk04828b_regmap.json`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/lmk04828b_regmap.json) | 配置与数据 | LMK04828B 运行时寄存器和字段映射，供 RegisterDevice 装载。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/lmx2594_regmap.json`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/lmx2594_regmap.json) | 配置与数据 | LMX2594 运行时寄存器和字段映射，供频率合成器模型装载。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/xrfdc_cdefs.h`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data/xrfdc_cdefs.h) | 其他代码 | 供 Python 与 RFDC 底层库交互的 C 类型、函数声明。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data_processing.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/data_processing.py) | Python | 拆解 ADC 的 BRAM 打包样本及组织 DAC 数据，用于 IPQ 工具的数据转换。 |
| [`qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/spidev.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/ipq_pynq_utils/spidev.py) | Python | spidev 绑定与底层 SPI 字节写入封装。 |
| [`qick_lib/qick/ipq_pynq_utils/regmap_preparation/clockfile.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/regmap_preparation/clockfile.txt) | 配置与数据 | 寄存器转换工作区的时钟文本输入样例。 |
| [`qick_lib/qick/ipq_pynq_utils/regmap_preparation/clockfile_out.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/regmap_preparation/clockfile_out.txt) | 配置与数据 | 处理后的时钟文本，和同目录 clockfile.txt 对照核验。 |
| [`qick_lib/qick/ipq_pynq_utils/regmap_preparation/lmk04828b_regmap.json`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/regmap_preparation/lmk04828b_regmap.json) | 配置与数据 | LMK 寄存器映射制作阶段的 JSON，和运行时 data 目录区分。 |
| [`qick_lib/qick/ipq_pynq_utils/regmap_preparation/lmk04828b_regmap.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/regmap_preparation/lmk04828b_regmap.txt) | 配置与数据 | LMK 寄存器映射的文本材料，配合解析 Notebook。 |
| [`qick_lib/qick/ipq_pynq_utils/regmap_preparation/lmk04828b_regmap_fix.json`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/regmap_preparation/lmk04828b_regmap_fix.json) | 配置与数据 | LMK 字段校订版本，用于检查解析和人工修正差异。 |
| [`qick_lib/qick/ipq_pynq_utils/regmap_preparation/lmx2594.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/regmap_preparation/lmx2594.txt) | 配置与数据 | LMX2594 寄存器信息的原始文本材料。 |
| [`qick_lib/qick/ipq_pynq_utils/regmap_preparation/lmx2594_regmap.json`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/regmap_preparation/lmx2594_regmap.json) | 配置与数据 | LMX 映射准备版本，和输出 JSON 对照使用。 |
| [`qick_lib/qick/ipq_pynq_utils/regmap_preparation/lmx2594_regmap_out.json`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/regmap_preparation/lmx2594_regmap_out.json) | 配置与数据 | LMX 映射加工输出，检查字段和地址转换。 |
| [`qick_lib/qick/ipq_pynq_utils/regmap_preparation/regmap_creation.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/regmap_preparation/regmap_creation.ipynb) | Notebook | 按器件建立 LMK 和 LMX 时钟芯片的寄存器模型。 含 17 个代码单元。 |
| [`qick_lib/qick/ipq_pynq_utils/regmap_preparation/regmap_parsing.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/regmap_preparation/regmap_parsing.ipynb) | Notebook | 解析原始寄存器文本并整理结构化字段。 含 33 个代码单元。 |
| [`qick_lib/qick/ipq_pynq_utils/setup.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_lib/qick/ipq_pynq_utils/setup.py) | Python | 原 IPQ 包发布元数据，与仓库根目录的 QICK 安装脚本分开。 |

<a id="g6"></a>

### qick_demos　·　21 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`qick_demos/000_Install_qick_package.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/000_Install_qick_package.ipynb) | Notebook | v1 示例。核对 PYNQ 与 qick 安装并测试导入。 含 8 个代码单元。 |
| [`qick_demos/00_Send_receive_pulse.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/00_Send_receive_pulse.ipynb) | Notebook | v1 示例。从接线开始发送和接收基本脉冲，对比逐点和积分读出。 含 18 个代码单元。 |
| [`qick_demos/01_Phase_coherent_readout.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/01_Phase_coherent_readout.ipynb) | Notebook | v1 示例。对比手写汇编、QickProgram 和平均模板的相干读出。 含 12 个代码单元。 |
| [`qick_demos/01_phase_calibration.asm`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/01_phase_calibration.asm) | 其他代码 | v1 相位校准的手写汇编，与 01 中 Python 定时程序和平均程序实现对照。 |
| [`qick_demos/02_Sweeping_variables.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/02_Sweeping_variables.ipynb) | Notebook | v1 示例。比较寄存器扫描与 Python 外循环，理解每个点是否重新下发。 含 8 个代码单元。 |
| [`qick_demos/03_Conditional_logic.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/03_Conditional_logic.ipynb) | Notebook | v1 示例。在 tProc 中根据阈值判断是否执行脉冲，观察两个分支。 含 8 个代码单元。 |
| [`qick_demos/04_Reading_Math_Writing.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/04_Reading_Math_Writing.ipynb) | Notebook | v1 示例。学习寄存器算术、读写数据存储器和中间值检查。 含 8 个代码单元。 |
| [`qick_demos/05_PhaseCoherence_QickProgram.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/05_PhaseCoherence_QickProgram.ipynb) | Notebook | v1 示例。旧版相位校准流程，Notebook 自标 obsolete，仅供历史对照。 含 12 个代码单元。 |
| [`qick_demos/06_qubit_demos.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/06_qubit_demos.ipynb) | Notebook | v1 示例。真实量子比特实验示例，包含飞行时间和谐振器测量。通道参数需按器件标定。 含 21 个代码单元。 |
| [`qick_demos/07_Sweep_ND_variables.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/07_Sweep_ND_variables.ipynb) | Notebook | v1 示例。以增益和相位为例做二维或联合扫描，观察扫描顺序。 含 10 个代码单元。 |
| [`qick_demos/08_Special_buffers.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/08_Special_buffers.ipynb) | Notebook | v1 示例。比较常规、MR 和 DDR 等硬件缓存的使用与输出。 含 27 个代码单元。 |
| [`qick_demos/09_photon_counting.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/09_photon_counting.ipynb) | Notebook | v1 示例。读出边沿计数，先单独观察计数器再用回环脉冲检查。 含 15 个代码单元。 |
| [`qick_demos/README.md`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/README.md) | README | 传统示例能力地图，按脉冲收发、硬件扫描、条件判断、寄存器操作和量子测量分类。 |
| [`qick_demos/images/Conditional_False_Pulse.pdf`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/images/Conditional_False_Pulse.pdf) | 图片与附件 | 条件判断为假时出现脉冲的配套示意，用于和真分支对照。 |
| [`qick_demos/images/Conditional_True_NoPulse.pdf`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/images/Conditional_True_NoPulse.pdf) | 图片与附件 | 条件判断为真时跳过脉冲的示意。 |
| [`qick_demos/images/Gain_sweep.pdf`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/images/Gain_sweep.pdf) | 图片与附件 | 增益扫描的参考输出图。 |
| [`qick_demos/images/Gain_sweep_python.pdf`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/images/Gain_sweep_python.pdf) | 图片与附件 | Python 外层增益扫描的参考图，与硬件循环示例对照。 |
| [`qick_demos/images/Phase_calibration.pdf`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/images/Phase_calibration.pdf) | 图片与附件 | 相位校准配套参考图。 |
| [`qick_demos/images/Phase_sweep.pdf`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/images/Phase_sweep.pdf) | 图片与附件 | 相位扫描示意，辅助读取相位控制效果。 |
| [`qick_demos/images/QICK_wiring_new.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/images/QICK_wiring_new.png) | 图片与附件 | 示例接线图。实物连接按板卡、前端和本次固件通道核实。 |
| [`qick_demos/sds_trace_data.dat`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/qick_demos/sds_trace_data.dat) | 配置与数据 | 随演示提供的轨迹数据文件。未从本提交示例定位到直接读取语句，不能据文件名认定仪器或单位。 |

<a id="g7"></a>

### docs　·　4 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`docs/Makefile`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/Makefile) | 配置与数据 | 在 docs 目录生成 HTML、检查链接等 Sphinx 任务的入口。 |
| [`docs/README.md`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/README.md) | README | 本地构建与链接检查步骤，介绍 READTHEDOCS 环境变量和 Sphinx 参数。 |
| [`docs/make.bat`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/make.bat) | 其他代码 | 在 Windows 命令行构建文档的批处理版本。 |
| [`docs/requirements.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/requirements.txt) | 配置与数据 | 文档环境依赖，包含 Sphinx、nbsphinx、MyST、主题和运行 Notebook 所需工具。 |

<a id="g8"></a>

### docs/source　·　11 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`docs/source/alpha.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/alpha.rst) | 文档 | 尚在早期开发的功能导航，包含 XCOM，注意外部硬件依赖。 |
| [`docs/source/beta.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/beta.rst) | 文档 | 本提交中 v2 的成熟度说明与指令参考、迁移入口。 |
| [`docs/source/conf.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/conf.py) | Python | Sphinx 主配置。读取版本、选择扩展及主题，配置文档构建时的环境。 |
| [`docs/source/contact.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/contact.rst) | 文档 | 社区交流、提问和联系渠道。 |
| [`docs/source/contributions.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/contributions.rst) | 文档 | 外部贡献及扩展入口，查找项目附加功能及引用来源。 |
| [`docs/source/index.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/index.rst) | 文档 | 文档站点首页及章节目录树，了解官方推荐的阅读次序。 |
| [`docs/source/modules.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/modules.rst) | 文档 | Python 自动 API 参考目录，从类名、函数名追到 docstring。 |
| [`docs/source/papers.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/papers.rst) | 文档 | QICK 相关论文与应用统计，供判断系统已有研究场景。 |
| [`docs/source/quick_start.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/quick_start.rst) | 文档 | 板卡准备、PYNQ 镜像、网络、Jupyter 与安装测试，含远程访问风险说明。 |
| [`docs/source/tprocv1.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tprocv1.rst) | 文档 | 第一代处理器参考手册，查寄存器分页、64 位指令、定时输出与输入。 |
| [`docs/source/tprocv2_trm.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tprocv2_trm.rst) | 文档 | 第二代处理器技术参考手册，查指令、流水线、寄存器、存储器、端口与时序。 |

<a id="g9"></a>

### docs/source/_static　·　1 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`docs/source/_static/custom.css`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/_static/custom.css) | 配置与数据 | 文档侧栏和表格等页面样式。 |

<a id="g10"></a>

### docs/source/firmware　·　15 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`docs/source/firmware/generators/index.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/firmware/generators/index.rst) | 文档 | 波形发生器选型与各版本文档导航。 |
| [`docs/source/firmware/generators/sg_int4_v2.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/firmware/generators/sg_int4_v2.rst) | 文档 | 四倍插值发生器结构和波形参数，结合 RFDC 混频阅读。 |
| [`docs/source/firmware/generators/sg_mixmux8.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/firmware/generators/sg_mixmux8.rst) | 文档 | 混频多音发生器结构及参数，适合多频点并行激励。 |
| [`docs/source/firmware/generators/sg_mux8.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/firmware/generators/sg_mux8.rst) | 文档 | 八音发生器的并行音调和选择方式。 |
| [`docs/source/firmware/generators/sg_v4.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/firmware/generators/sg_v4.rst) | 文档 | 早期全速发生器的信号路径和参数，供与后续版本对照。 |
| [`docs/source/firmware/generators/sg_v6.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/firmware/generators/sg_v6.rst) | 文档 | v6 全速发生器、并行 DDS、包络与输出模式。和第 9 章对照。 |
| [`docs/source/firmware/index.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/firmware/index.rst) | 文档 | 固件总览，开始追踪处理器、发生器、接收器及互联。 |
| [`docs/source/firmware/readouts/avg_buffer.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/firmware/readouts/avg_buffer.rst) | 文档 | 积分与逐点缓冲的结构、触发和接口。可和 avg_buffer.v 逐口核对。 |
| [`docs/source/firmware/readouts/index.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/firmware/readouts/index.rst) | 文档 | 读出模块和缓存功能导航，区分解调和存储。 |
| [`docs/source/firmware/readouts/kidsim.md`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/firmware/readouts/kidsim.md) | 文档 | 谐振器模拟链说明，查分析滤波器组、谐振器响应及合成路径。 |
| [`docs/source/firmware/readouts/mr_buffer_et.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/firmware/readouts/mr_buffer_et.rst) | 文档 | 多速率缓存的概念和接口。文中引用的具体模块名需与该版本 VHDL 实现比照。 |
| [`docs/source/firmware/readouts/readout_dynamic.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/firmware/readouts/readout_dynamic.rst) | 文档 | 动态读出如何在实验中切换解调配置及其结构。 |
| [`docs/source/firmware/readouts/readout_pfb.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/firmware/readouts/readout_pfb.rst) | 文档 | 多相滤波器组分频、通道选择及各版本差别。 |
| [`docs/source/firmware/readouts/readout_v2.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/firmware/readouts/readout_v2.rst) | 文档 | 由处理系统静态配置的 v2 读出 IP，适合对照随包固件。 |
| [`docs/source/firmware/support_cores.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/firmware/support_cores.rst) | 文档 | 辅助 IP 总览，包括互连、同步及数据适配。实际提供的模块以 Git 树为准。 |

<a id="g11"></a>

### docs/source/images　·　55 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`docs/source/images/firmware/dyn_readout-blocks.svg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/firmware/dyn_readout-blocks.svg) | 图片与附件 | 固件结构图，展示 dyn readout 的模块连接和数据流，供配套章节引用。 |
| [`docs/source/images/firmware/firmware-overview.svg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/firmware/firmware-overview.svg) | 图片与附件 | 固件结构图，展示 firmware-overview 的模块连接和数据流，供配套章节引用。 |
| [`docs/source/images/firmware/kidsim-blocks.svg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/firmware/kidsim-blocks.svg) | 图片与附件 | 固件结构图，展示 kidsim 的模块连接和数据流，供配套章节引用。 |
| [`docs/source/images/firmware/mr_buffer_et-blocks.svg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/firmware/mr_buffer_et-blocks.svg) | 图片与附件 | 固件结构图，展示 mr buffer et 的模块连接和数据流，供配套章节引用。 |
| [`docs/source/images/firmware/readout_pfb_v2-blocks.svg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/firmware/readout_pfb_v2-blocks.svg) | 图片与附件 | 固件结构图，展示 readout pfb v2 的模块连接和数据流，供配套章节引用。 |
| [`docs/source/images/firmware/readout_pfb_v3-blocks.svg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/firmware/readout_pfb_v3-blocks.svg) | 图片与附件 | 固件结构图，展示 readout pfb v3 的模块连接和数据流，供配套章节引用。 |
| [`docs/source/images/firmware/readout_v2-blocks.svg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/firmware/readout_v2-blocks.svg) | 图片与附件 | 固件结构图，展示 readout v2 的模块连接和数据流，供配套章节引用。 |
| [`docs/source/images/firmware/sg_int4_v2-blocks.svg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/firmware/sg_int4_v2-blocks.svg) | 图片与附件 | 固件结构图，展示 sg int4 v2 的模块连接和数据流，供配套章节引用。 |
| [`docs/source/images/firmware/sg_mixmux8-blocks.svg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/firmware/sg_mixmux8-blocks.svg) | 图片与附件 | 固件结构图，展示 sg mixmux8 的模块连接和数据流，供配套章节引用。 |
| [`docs/source/images/firmware/sg_mux8-blocks.svg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/firmware/sg_mux8-blocks.svg) | 图片与附件 | 固件结构图，展示 sg mux8 的模块连接和数据流，供配套章节引用。 |
| [`docs/source/images/firmware/sg_v4-blocks.svg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/firmware/sg_v4-blocks.svg) | 图片与附件 | 固件结构图，展示 sg v4 的模块连接和数据流，供配套章节引用。 |
| [`docs/source/images/firmware/sg_v6-blocks.svg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/firmware/sg_v6-blocks.svg) | 图片与附件 | 固件结构图，展示 sg v6 的模块连接和数据流，供配套章节引用。 |
| [`docs/source/images/firmware/support_cores-blocks.svg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/firmware/support_cores-blocks.svg) | 图片与附件 | 固件结构图，展示 support cores 的模块连接和数据流，供配套章节引用。 |
| [`docs/source/images/firmware/tprocv2-blocks.svg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/firmware/tprocv2-blocks.svg) | 图片与附件 | 固件结构图，展示 tprocv2 的模块连接和数据流，供配套章节引用。 |
| [`docs/source/images/papers/QICKpapers_count_Jan26.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/papers/QICKpapers_count_Jan26.png) | 图片与附件 | 论文统计存档图，主题为数量，版本标记 Jan26。 |
| [`docs/source/images/papers/QICKpapers_count_May26.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/papers/QICKpapers_count_May26.png) | 图片与附件 | 论文统计存档图，主题为数量，版本标记 May26。 |
| [`docs/source/images/papers/QICKpapers_count_Sep26.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/papers/QICKpapers_count_Sep26.png) | 图片与附件 | 论文统计存档图，主题为数量，版本标记 Sep26。 |
| [`docs/source/images/papers/QICKpapers_qubit_types_Jan26.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/papers/QICKpapers_qubit_types_Jan26.png) | 图片与附件 | 论文统计存档图，主题为量子比特类型，版本标记 Jan26。 |
| [`docs/source/images/papers/QICKpapers_qubit_types_May26.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/papers/QICKpapers_qubit_types_May26.png) | 图片与附件 | 论文统计存档图，主题为量子比特类型，版本标记 May26。 |
| [`docs/source/images/papers/QICKpapers_qubit_types_Sep26.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/papers/QICKpapers_qubit_types_Sep26.png) | 图片与附件 | 论文统计存档图，主题为量子比特类型，版本标记 Sep26。 |
| [`docs/source/images/papers/QICKpapers_qubit_types_pie_May26.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/papers/QICKpapers_qubit_types_pie_May26.png) | 图片与附件 | 论文统计存档图，主题为量子比特类型，版本标记 May26，采用饼图。 |
| [`docs/source/images/papers/QICKpapers_scaling_Jan26_final.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/papers/QICKpapers_scaling_Jan26_final.png) | 图片与附件 | 论文统计存档图，主题为规模，版本标记 Jan26。 |
| [`docs/source/images/papers/QICKpapers_scaling_May26.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/papers/QICKpapers_scaling_May26.png) | 图片与附件 | 论文统计存档图，主题为规模，版本标记 May26。 |
| [`docs/source/images/papers/QICKpapers_scaling_Sep26.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/papers/QICKpapers_scaling_Sep26.png) | 图片与附件 | 论文统计存档图，主题为规模，版本标记 Sep26。 |
| [`docs/source/images/papers/QICKpapers_scaling_pie_May26.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/papers/QICKpapers_scaling_pie_May26.png) | 图片与附件 | 论文统计存档图，主题为规模，版本标记 May26，采用饼图。 |
| [`docs/source/images/quick_start/Bootmodeswitch.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/Bootmodeswitch.png) | 图片与附件 | 快速入门配图，启动模式拨码。 |
| [`docs/source/images/quick_start/Eafterwrite.PNG`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/Eafterwrite.PNG) | 图片与附件 | 快速入门配图，写卡后盘符状态。 |
| [`docs/source/images/quick_start/boardpic_cartoon.PNG`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/boardpic_cartoon.PNG) | 图片与附件 | 快速入门配图，开发板接口和连接。 |
| [`docs/source/images/quick_start/ciscorouter.PNG`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/ciscorouter.PNG) | 图片与附件 | 快速入门配图，路由器连接。 |
| [`docs/source/images/quick_start/correctpynqversion.PNG`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/correctpynqversion.PNG) | 图片与附件 | 快速入门配图，PYNQ 版本检查。 |
| [`docs/source/images/quick_start/jupyternotebook1.PNG`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/jupyternotebook1.PNG) | 图片与附件 | 快速入门配图，Jupyter 仓库入口。 |
| [`docs/source/images/quick_start/jupyternotebook2.PNG`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/jupyternotebook2.PNG) | 图片与附件 | 快速入门配图，Jupyter 文件导航。 |
| [`docs/source/images/quick_start/largeimagefile.PNG`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/largeimagefile.PNG) | 图片与附件 | 快速入门配图，镜像文件选择。 |
| [`docs/source/images/quick_start/port_forward.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/port_forward.png) | 图片与附件 | 快速入门配图，端口转发说明。 |
| [`docs/source/images/quick_start/pscpfolderstructure.PNG`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/pscpfolderstructure.PNG) | 图片与附件 | 快速入门配图，文件复制的目录结构。 |
| [`docs/source/images/quick_start/pullingdataofftheboard.PNG`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/pullingdataofftheboard.PNG) | 图片与附件 | 快速入门配图，从板上下载文件。 |
| [`docs/source/images/quick_start/pushingdatatotheboard.PNG`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/pushingdatatotheboard.PNG) | 图片与附件 | 快速入门配图，向板上复制文件。 |
| [`docs/source/images/quick_start/putty1.PNG`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/putty1.PNG) | 图片与附件 | 快速入门配图，PuTTY 会话设置。 |
| [`docs/source/images/quick_start/putty2.PNG`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/putty2.PNG) | 图片与附件 | 快速入门配图，PuTTY 连接过程。 |
| [`docs/source/images/quick_start/putty3.PNG`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/putty3.PNG) | 图片与附件 | 快速入门配图，PuTTY 终端操作。 |
| [`docs/source/images/quick_start/pynqstartup.PNG`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/pynqstartup.PNG) | 图片与附件 | 快速入门配图，PYNQ 启动状态。 |
| [`docs/source/images/quick_start/pynqversion.PNG`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/pynqversion.PNG) | 图片与附件 | 快速入门配图，查看 PYNQ 版本。 |
| [`docs/source/images/quick_start/static_ip.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/static_ip.png) | 图片与附件 | 快速入门配图，静态网络地址设置。 |
| [`docs/source/images/quick_start/writetoEdrive.PNG`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/quick_start/writetoEdrive.PNG) | 图片与附件 | 快速入门配图，系统镜像写入目标盘。 |
| [`docs/source/images/topics/fig1_xcom_block_diag.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/topics/fig1_xcom_block_diag.png) | 图片与附件 | 多板通信配图，XCOM 系统框图。 |
| [`docs/source/images/topics/fig3_fanout_box.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/topics/fig3_fanout_box.png) | 图片与附件 | 多板通信配图，同步信号分配盒。 |
| [`docs/source/images/topics/fig4_xcom_sync.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/topics/fig4_xcom_sync.png) | 图片与附件 | 多板通信配图，板间同步机制。 |
| [`docs/source/images/topics/xcom_architecture.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/topics/xcom_architecture.png) | 图片与附件 | 多板通信配图，XCOM 整体结构。 |
| [`docs/source/images/topics/xcom_cfg_if.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/topics/xcom_cfg_if.png) | 图片与附件 | 多板通信配图，配置接口。 |
| [`docs/source/images/topics/xcom_if.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/topics/xcom_if.png) | 图片与附件 | 多板通信配图，XCOM 接口。 |
| [`docs/source/images/topics/xcom_new_architecture.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/topics/xcom_new_architecture.png) | 图片与附件 | 多板通信配图，更新的 XCOM 结构图。 |
| [`docs/source/images/topics/xcom_periph_timing.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/topics/xcom_periph_timing.png) | 图片与附件 | 多板通信配图，外设时序。 |
| [`docs/source/images/topics/xcom_reg_timing.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/topics/xcom_reg_timing.png) | 图片与附件 | 多板通信配图，寄存器读写时序。 |
| [`docs/source/images/topics/xcom_registers.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/topics/xcom_registers.png) | 图片与附件 | 多板通信配图，XCOM 寄存器。 |
| [`docs/source/images/topics/xcom_waves.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/images/topics/xcom_waves.png) | 图片与附件 | 多板通信配图，XCOM 信号波形。 |

<a id="g12"></a>

### docs/source/topics　·　15 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`docs/source/topics/XCOM-commands.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/topics/XCOM-commands.rst) | 文档 | XCOM 本地和网络命令的操作码和参数参考。 |
| [`docs/source/topics/asmv2_cheatsheet.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/topics/asmv2_cheatsheet.rst) | 文档 | v2 汇编指令及常用写法速查，适合对照 p.asm()。 |
| [`docs/source/topics/changing_fs.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/topics/changing_fs.rst) | 文档 | 在固件允许范围内修改转换器采样率，关注时钟网络和可达取值。 |
| [`docs/source/topics/freq_matching.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/topics/freq_matching.rst) | 文档 | 发射与解调共同频率网格，解释相干接收时残余相位旋转。 |
| [`docs/source/topics/gen_config.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/topics/gen_config.rst) | 文档 | 发生器工作模式、参数和配置选择，用于辨认通道能力。 |
| [`docs/source/topics/index.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/topics/index.rst) | 文档 | 主题教程入口，按实验问题进入时间、频率和读出说明。 |
| [`docs/source/topics/playing_pulses.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/topics/playing_pulses.rst) | 文档 | 用声明、定义和播放三步建立 v2 脉冲实验。 |
| [`docs/source/topics/pyro4.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/topics/pyro4.rst) | 文档 | Python 客户端、名称服务与板上服务的分工。配合 quick_start 的安全提示。 |
| [`docs/source/topics/readout_modes.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/topics/readout_modes.rst) | 文档 | 对照积分和逐点读出方法、平均策略、输出维度及使用场景。 |
| [`docs/source/topics/reference_clock.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/topics/reference_clock.rst) | 文档 | 参考时钟来源及板级设置，多板相干前先查这里。 |
| [`docs/source/topics/timing.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/topics/timing.rst) | 文档 | v2 的绝对时间、参考时间、定时端口和 FIFO。控制位差异见本导读第 8 章。 |
| [`docs/source/topics/tprocv1_timing.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/topics/tprocv1_timing.rst) | 文档 | v1 的时间模型与同步、等待操作。 |
| [`docs/source/topics/tprocv2_migration.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/topics/tprocv2_migration.rst) | 文档 | 旧程序迁移到 v2 时的单位、扫描和指令接口变化。 |
| [`docs/source/topics/units.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/topics/units.rst) | 文档 | 时间单位和各通道时钟的概念。微秒示例中的 1e-6 应按第 6 章修正为 1.0。 |
| [`docs/source/topics/xcom.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/topics/xcom.rst) | 文档 | 多板网络的整体架构和同步路径。需要额外互连硬件。 |

<a id="g13"></a>

### docs/source/tutorials　·　24 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`docs/source/tutorials/00_Getting_Started.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/00_Getting_Started.ipynb) | Notebook | v2 教程。连接 RFSoC，检查配置和通道信息，确认加载的是目标固件。 含 4 个代码单元。 |
| [`docs/source/tutorials/01_Basic_Sequencing.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/01_Basic_Sequencing.ipynb) | Notebook | v2 教程。第一个单脉冲与多脉冲序列，跟踪声明、动态读出和触发。 含 5 个代码单元。 |
| [`docs/source/tutorials/02_Parameter_Sweeps.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/02_Parameter_Sweeps.ipynb) | Notebook | v2 教程。由一维到二维硬件扫描，比较输入参数与编译后的实际点。 含 5 个代码单元。 |
| [`docs/source/tutorials/03_Advanced_Timing.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/03_Advanced_Timing.ipynb) | Notebook | v2 教程。比较 delay、wait、自动排程和同通道冲突。 含 5 个代码单元。 |
| [`docs/source/tutorials/04_Real_Time_Feedback.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/04_Real_Time_Feedback.ipynb) | Notebook | v2 教程。测读出结果可用延迟，再写条件脉冲与实时反馈。 含 5 个代码单元。 |
| [`docs/source/tutorials/05_Dynamic_Parameters_Subroutines.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/05_Dynamic_Parameters_Subroutines.ipynb) | Notebook | v2 教程。动态参数、虚拟 Z 操作和可复用子程序。 含 6 个代码单元。 |
| [`docs/source/tutorials/06_Generators_And_Readouts.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/06_Generators_And_Readouts.ipynb) | Notebook | v2 教程。基本波形发生器、整形脉冲、解调与读出。 含 6 个代码单元。 |
| [`docs/source/tutorials/07_Advanced_Generators_And_Readouts.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/07_Advanced_Generators_And_Readouts.ipynb) | Notebook | v2 教程。多音、PFB 和动态读出，含电延迟及 IQ 偏置等校准主题。 含 16 个代码单元。 |
| [`docs/source/tutorials/08_Hardware_Buffers.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/08_Hardware_Buffers.ipynb) | Notebook | v2 教程。MR 与 DDR4 硬件缓冲配置和数据获取，要求相应数据通路。 含 6 个代码单元。 |
| [`docs/source/tutorials/09_Appendix_Tips_And_Limits.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/09_Appendix_Tips_And_Limits.ipynb) | Notebook | v2 教程。程序内存、波形与资源边界、常见报错及排查。 含 13 个代码单元。 |
| [`docs/source/tutorials/10_Multi_Board_Synchronization.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/10_Multi_Board_Synchronization.ipynb) | Notebook | v2 教程。多板参考时钟和公共启动，需要多板及同步接线。 含 14 个代码单元。 |
| [`docs/source/tutorials/14_XCOM_Network_Synchronization.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/14_XCOM_Network_Synchronization.ipynb) | Notebook | v2 教程。使用 XCOM 网络同步和通信，需要相应收发硬件与固件。 含 19 个代码单元。 |
| [`docs/source/tutorials/15_QICKBox_RF_Daughtercards.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/15_QICKBox_RF_Daughtercards.ipynb) | Notebook | v2 教程。QICKBox 子卡、衰减器、可调滤波器和饱和检查，需要相应前端。 含 10 个代码单元。 |
| [`docs/source/tutorials/README.rst`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/README.rst) | README | 教程清单和运行前提。远端示例的返回值及 emulator 路径需和本版源码核对。 |
| [`docs/source/tutorials/tprocv1/00_Send_receive_pulse.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/tprocv1/00_Send_receive_pulse.ipynb) | 符号链接 | 符号链接，指向 qick_demos/00_Send_receive_pulse.ipynb。v1 示例。从接线开始发送和接收基本脉冲，对比逐点和积分读出。 |
| [`docs/source/tutorials/tprocv1/01_Phase_coherent_readout.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/tprocv1/01_Phase_coherent_readout.ipynb) | 符号链接 | 符号链接，指向 qick_demos/01_Phase_coherent_readout.ipynb。v1 示例。对比手写汇编、QickProgram 和平均模板的相干读出。 |
| [`docs/source/tutorials/tprocv1/02_Sweeping_variables.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/tprocv1/02_Sweeping_variables.ipynb) | 符号链接 | 符号链接，指向 qick_demos/02_Sweeping_variables.ipynb。v1 示例。比较寄存器扫描与 Python 外循环，理解每个点是否重新下发。 |
| [`docs/source/tutorials/tprocv1/03_Conditional_logic.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/tprocv1/03_Conditional_logic.ipynb) | 符号链接 | 符号链接，指向 qick_demos/03_Conditional_logic.ipynb。v1 示例。在 tProc 中根据阈值判断是否执行脉冲，观察两个分支。 |
| [`docs/source/tutorials/tprocv1/04_Reading_Math_Writing.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/tprocv1/04_Reading_Math_Writing.ipynb) | 符号链接 | 符号链接，指向 qick_demos/04_Reading_Math_Writing.ipynb。v1 示例。学习寄存器算术、读写数据存储器和中间值检查。 |
| [`docs/source/tutorials/tprocv1/05_PhaseCoherence_QickProgram.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/tprocv1/05_PhaseCoherence_QickProgram.ipynb) | 符号链接 | 符号链接，指向 qick_demos/05_PhaseCoherence_QickProgram.ipynb。v1 示例。旧版相位校准流程，Notebook 自标 obsolete，仅供历史对照。 |
| [`docs/source/tutorials/tprocv1/06_qubit_demos.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/tprocv1/06_qubit_demos.ipynb) | 符号链接 | 符号链接，指向 qick_demos/06_qubit_demos.ipynb。v1 示例。真实量子比特实验示例，包含飞行时间和谐振器测量。通道参数需按器件标定。 |
| [`docs/source/tutorials/tprocv1/07_Sweep_ND_variables.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/tprocv1/07_Sweep_ND_variables.ipynb) | 符号链接 | 符号链接，指向 qick_demos/07_Sweep_ND_variables.ipynb。v1 示例。以增益和相位为例做二维或联合扫描，观察扫描顺序。 |
| [`docs/source/tutorials/tprocv1/08_Special_buffers.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/tprocv1/08_Special_buffers.ipynb) | 符号链接 | 符号链接，指向 qick_demos/08_Special_buffers.ipynb。v1 示例。比较常规、MR 和 DDR 等硬件缓存的使用与输出。 |
| [`docs/source/tutorials/tprocv1/09_photon_counting.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/docs/source/tutorials/tprocv1/09_photon_counting.ipynb) | 符号链接 | 符号链接，指向 qick_demos/09_photon_counting.ipynb。v1 示例。读出边沿计数，先单独观察计数器再用回环脉冲检查。 |

<a id="g14"></a>

### firmware　·　3 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/.gitignore`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/.gitignore) | 配置与数据 | 忽略 top* 构建目录及仿真 AXI 主机的再生成文件，并单独保留 .xci 配置规则。 |
| [`firmware/README.md`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/README.md) | README | 从选工程、匹配 Vivado 到生成位流的入口。还列出各信号源、读出、缓冲和 tProc 的 RFDC 设置、BRAM 估算及旧版程序存储器扩容注意事项。 |
| [`firmware/tProcessor_64_and_Signal_Generator_V4.pdf`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/tProcessor_64_and_Signal_Generator_V4.pdf) | 图片与附件 | 文件名指向 64 位 tProcessor 与 V4 信号源的旧版联合说明。作为历史参考，未校阅 PDF 正文。 |

<a id="g15"></a>

### firmware/board_files　·　6 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/board_files/rfsoc4x2/1.0/LICENSE`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/board_files/rfsoc4x2/1.0/LICENSE) | 文档 | 此 RFSoC4x2 板卡描述包的 Apache 2.0 许可文件。 |
| [`firmware/board_files/rfsoc4x2/1.0/board.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/board_files/rfsoc4x2/1.0/board.xml) | IP 配置与模板 | 声明 Real Digital RFSoC4x2 板上器件 xczu48dr-ffvg1517-2-e、接口和引脚映射文件，供 Vivado 识别板卡。 |
| [`firmware/board_files/rfsoc4x2/1.0/part0_pins.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/board_files/rfsoc4x2/1.0/part0_pins.xml) | IP 配置与模板 | 描述板级端口对应的芯片管脚和电平标准，例如 GPIO 拨码开关与 LED。 |
| [`firmware/board_files/rfsoc4x2/1.0/preset.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/board_files/rfsoc4x2/1.0/preset.xml) | IP 配置与模板 | 板级 IP 参数预设，包含 Zynq UltraScale+ 处理系统和 GPIO 等外设。新建板级设计时可复用。 |
| [`firmware/board_files/rfsoc4x2/1.0/rfsoc4x2_board.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/board_files/rfsoc4x2/1.0/rfsoc4x2_board.png) | 图片与附件 | RFSoC4x2 板卡描述包内的板卡图片，供板卡浏览界面展示（按资源路径识别）。 |
| [`firmware/board_files/rfsoc4x2/1.0/xitem.json`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/board_files/rfsoc4x2/1.0/xitem.json) | 配置与数据 | Vivado 板卡目录条目，记录 rfsoc4x2 的名称、厂商、版本和相关元数据。 |

<a id="g16"></a>

### firmware/common_ip_files　·　1 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/common_ip_files/ip_logos/logoQICK_128x128.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/common_ip_files/ip_logos/logoQICK_128x128.png) | 图片与附件 | 共用 QICK 图标资源，文件名标称 128×128，供 IP 封装展示。 |

<a id="g17"></a>

### firmware/hdl　·　6 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/hdl/bram_dp_xpm.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/hdl/bram_dp_xpm.sv) | HDL 源码 | 封装双端口、双时钟 XPM RAM。两侧各有时钟和使能，N 设地址位数，B 设数据位宽。 |
| [`firmware/hdl/fifo_dc_axi_xpm.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/hdl/fifo_dc_axi_xpm.sv) | HDL 源码 | 借助双时钟 FIFO 在两个 AXI-Stream 接口之间传输数据，用于跨时钟域缓冲。 |
| [`firmware/hdl/fifo_xpm.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/hdl/fifo_xpm.sv) | HDL 源码 | 单时钟 XPM FIFO 的读写接口，参数 B 和 N 控制位宽与深度配置。 |
| [`firmware/hdl/lo_spi_mux.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/hdl/lo_spi_mux.vhd) | HDL 源码 | 射频板 v1 本振 SPI 返回数据选择。拆出两路片选，按低有效片选从两个 SDO 选择一路。 |
| [`firmware/hdl/lo_spi_mux_v2.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/hdl/lo_spi_mux_v2.vhd) | HDL 源码 | 射频板 v2 的三路本振片选和 SDO 返回复用，给 ZCU111 的 rfbv2 工程使用。 |
| [`firmware/hdl/vect2bits_16.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/hdl/vect2bits_16.v) | HDL 源码 | 从 160 位输入总线 din 拆出低 16 位，逐位送到独立 dout0 至 dout15 外部信号。 |

<a id="g18"></a>

### firmware/ip　·　1 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/README.md`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/README.md) | README | IP 子树的极简入口。具体参数与连接示例主要在上级 firmware/README.md 和各核的 component.xml 中。 |

<a id="g19"></a>

### firmware/ip/axis_avg_buffer　·　31 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_avg_buffer/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_avg_buffer 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_avg_buffer/src/avg.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/avg.sv) | HDL 源码 | 按触发窗累加有效 I、Q，光子计数模式则对 I 的双阈值上升沿计数。 |
| [`firmware/ip/axis_avg_buffer/src/avg_buffer.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/avg_buffer.v) | HDL 源码 | 向 avg_top 和 buffer_top 分配数据、时钟和触发，区分三条结果输出。 |
| [`firmware/ip/axis_avg_buffer/src/avg_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/avg_top.v) | HDL 源码 | 把累加状态机、结果存储和读取逻辑连在一起，并提供即时结果端口。 |
| [`firmware/ip/axis_avg_buffer/src/axi_mst_0/axi_mst_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/axi_mst_0/axi_mst_0.veo) | IP 配置与模板 | 仿真 AXI 主机的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_avg_buffer/src/axi_mst_0/axi_mst_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/axi_mst_0/axi_mst_0.vho) | IP 配置与模板 | 仿真 AXI 主机的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_avg_buffer/src/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_avg_buffer/src/axi_mst_0/axi_mst_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/axi_mst_0/axi_mst_0.xml) | IP 配置与模板 | 仿真 AXI 主机的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_avg_buffer/src/axi_slv_avg_buf.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/axi_slv_avg_buf.vhd) | HDL 源码 | AXI-Lite 从接口，映射触发窗、存储和读出控制寄存器。 |
| [`firmware/ip/axis_avg_buffer/src/axis_avg_buffer.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/axis_avg_buffer.v) | HDL 源码 | 平均与波形双缓冲。把同一触发分给累加器和逐点存储，另送出供即时反馈的结果。 |
| [`firmware/ip/axis_avg_buffer/src/buffer.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/buffer.sv) | HDL 源码 | 控制逐点采集窗口，只有有效输入才产生写使能并推进存储地址。 |
| [`firmware/ip/axis_avg_buffer/src/buffer_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/buffer_top.v) | HDL 源码 | 把逐点采集状态机、BRAM 和读出控制连接成完整波形缓存。 |
| [`firmware/ip/axis_avg_buffer/src/data_reader.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/data_reader.vhd) | HDL 源码 | 按配置的起始地址与长度读取 BRAM，形成带结束标志的数据流。 |
| [`firmware/ip/axis_avg_buffer/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_avg_buffer/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_avg_buffer/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_avg_buffer/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_avg_buffer/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_avg_buffer/src/outreg.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/outreg.sv) | HDL 源码 | 暂存单个 I/Q 数据，用状态机控制接收与输出握手。是否启用需检查上层实例。 |
| [`firmware/ip/axis_avg_buffer/src/synchronizer_n.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/synchronizer_n.vhd) | HDL 源码 | 多级寄存器同步单比特控制量，如写使能或触发。 |
| [`firmware/ip/axis_avg_buffer/src/tb/data_iq.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/tb/data_iq.txt) | 配置与数据 | 仿真使用的 I/Q 样本数据，可与对应测试平台的读写逻辑对照。 |
| [`firmware/ip/axis_avg_buffer/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/tb/tb.sv) | HDL 源码 | axis_avg_buffer 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_avg_buffer/src/tb/tb_avg.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/tb/tb_avg.sv) | HDL 源码 | 针对 avg 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_avg_buffer/src/tb/tb_avg_buffer.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/tb/tb_avg_buffer.sv) | HDL 源码 | 针对 avg_buffer 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_avg_buffer/src/tb/tb_avg_top.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/tb/tb_avg_top.sv) | HDL 源码 | 针对 avg_top 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_avg_buffer/src/tb/tb_buffer.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/tb/tb_buffer.sv) | HDL 源码 | 针对 buffer 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_avg_buffer/src/tb/tb_buffer_top.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/tb/tb_buffer_top.sv) | HDL 源码 | 针对 buffer_top 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_avg_buffer/src/tb/tb_waves.wcfg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/src/tb/tb_waves.wcfg) | 配置与数据 | Vivado 仿真波形视图，保存信号分组和显示格式，波形数据需通过仿真获得。 |
| [`firmware/ip/axis_avg_buffer/xgui/axis_avg_buffer_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/xgui/axis_avg_buffer_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_avg_buffer_v1_0 的参数展示、校验或传递。 |
| [`firmware/ip/axis_avg_buffer/xgui/axis_avg_buffer_v1_1.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/xgui/axis_avg_buffer_v1_1.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_avg_buffer_v1_1 的参数展示、校验或传递。 |
| [`firmware/ip/axis_avg_buffer/xgui/axis_avg_buffer_v1_2.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_avg_buffer/xgui/axis_avg_buffer_v1_2.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_avg_buffer_v1_2 的参数展示、校验或传递。 |

<a id="g20"></a>

### firmware/ip/axis_buffer_ddr　·　23 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_buffer_ddr/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_buffer_ddr 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_buffer_ddr/src/axi_mst.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/axi_mst.sv) | HDL 源码 | 组合 DDR 读写通道，衔接地址、数据及响应信号。 |
| [`firmware/ip/axis_buffer_ddr/src/axi_mst_read.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/axi_mst_read.sv) | HDL 源码 | 发起 AXI 存储器读事务，并与下游数据接收接口协调。 |
| [`firmware/ip/axis_buffer_ddr/src/axi_mst_write.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/axi_mst_write.sv) | HDL 源码 | 同步触发，依次处理突发写地址、写数据与响应，按照设定突发数停止。 |
| [`firmware/ip/axis_buffer_ddr/src/axi_slv.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/axi_slv.v) | HDL 源码 | AXI-Lite 从接口，映射DDR 传输地址、长度与启动寄存器。 |
| [`firmware/ip/axis_buffer_ddr/src/axis_buffer_ddr.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/axis_buffer_ddr.sv) | HDL 源码 | 连接触发、寄存器与 AXI 读写主机，适合将长记录按突发传输写入外部 DDR。 |
| [`firmware/ip/axis_buffer_ddr/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/fifo/bin2gray.vhd) | HDL 源码 | 二进制计数器编码为格雷码，供 FIFO 指针跨时钟域使用。 |
| [`firmware/ip/axis_buffer_ddr/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_buffer_ddr/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_buffer_ddr/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_buffer_ddr/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_buffer_ddr/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟异步 FIFO，用于写时钟和读时钟不同的连接。 |
| [`firmware/ip/axis_buffer_ddr/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/fifo/gray2bin.vhd) | HDL 源码 | 将同步后的格雷码指针还原为二进制值，供计数和状态判断。 |
| [`firmware/ip/axis_buffer_ddr/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_buffer_ddr/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 同步多位向量，常配合格雷码指针。独立同步各位无法保证任意总线原子更新。 |
| [`firmware/ip/axis_buffer_ddr/src/synchronizer_n.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/synchronizer_n.vhd) | HDL 源码 | 多级寄存器同步单比特控制量，如写使能或触发。 |
| [`firmware/ip/axis_buffer_ddr/src/tb/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/tb/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_buffer_ddr/src/tb/axi_slv_0/axi_slv_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/tb/axi_slv_0/axi_slv_0.xci) | IP 配置与模板 | 仿真 AXI 从机的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_buffer_ddr/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/tb/tb.sv) | HDL 源码 | axis_buffer_ddr 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_buffer_ddr/src/tb/tb_axi_mst.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/tb/tb_axi_mst.sv) | HDL 源码 | 针对 axi_mst 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_buffer_ddr/src/tb/tb_axis_buffer_ddr_behav.wcfg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/src/tb/tb_axis_buffer_ddr_behav.wcfg) | 配置与数据 | Vivado 仿真波形视图，保存信号分组和显示格式，波形数据需通过仿真获得。 |
| [`firmware/ip/axis_buffer_ddr/xgui/axis_buffer_ddr_v1_1.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/xgui/axis_buffer_ddr_v1_1.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_buffer_ddr_v1_1 的参数展示、校验或传递。 |
| [`firmware/ip/axis_buffer_ddr/xgui/axis_buffer_ddr_v1_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_buffer_ddr/xgui/axis_buffer_ddr_v1_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_buffer_ddr_v1_v1_0 的参数展示、校验或传递。 |

<a id="g21"></a>

### firmware/ip/axis_cdcsync_v1　·　14 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_cdcsync_v1/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_cdcsync_v1/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_cdcsync_v1 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_cdcsync_v1/src/axis_cdcsync_ooc.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_cdcsync_v1/src/axis_cdcsync_ooc.xdc) | 工程与约束 | axis_cdcsync 的独立综合约束，核对实现和时序设置时查阅。 |
| [`firmware/ip/axis_cdcsync_v1/src/axis_cdcsync_v1.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_cdcsync_v1/src/axis_cdcsync_v1.sv) | HDL 源码 | 多端口跨时钟同步。将各路 valid 和数据一起装入双时钟 FIFO，保留同拍事件的对应关系。 |
| [`firmware/ip/axis_cdcsync_v1/src/cdcsync.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_cdcsync_v1/src/cdcsync.sv) | HDL 源码 | 按启用的端口数打包数据与有效位。任一发送有效即申请写入，接收端全部就绪时申请出队。 |
| [`firmware/ip/axis_cdcsync_v1/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_cdcsync_v1/src/fifo/bin2gray.vhd) | HDL 源码 | 二进制计数器编码为格雷码，供 FIFO 指针跨时钟域使用。 |
| [`firmware/ip/axis_cdcsync_v1/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_cdcsync_v1/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_cdcsync_v1/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_cdcsync_v1/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_cdcsync_v1/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_cdcsync_v1/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_cdcsync_v1/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_cdcsync_v1/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_cdcsync_v1/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_cdcsync_v1/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟异步 FIFO，用于写时钟和读时钟不同的连接。 |
| [`firmware/ip/axis_cdcsync_v1/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_cdcsync_v1/src/fifo/gray2bin.vhd) | HDL 源码 | 将同步后的格雷码指针还原为二进制值，供计数和状态判断。 |
| [`firmware/ip/axis_cdcsync_v1/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_cdcsync_v1/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_cdcsync_v1/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_cdcsync_v1/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 同步多位向量，常配合格雷码指针。独立同步各位无法保证任意总线原子更新。 |
| [`firmware/ip/axis_cdcsync_v1/xgui/axis_cdcsync_v1_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_cdcsync_v1/xgui/axis_cdcsync_v1_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_cdcsync_v1_v1_0 的参数展示、校验或传递。 |

<a id="g22"></a>

### firmware/ip/axis_constant　·　3 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_constant/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_constant/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_constant 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_constant/src/axis_constant.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_constant/src/axis_constant.vhd) | HDL 源码 | AXI 流空源，数据与 tvalid 均固定为零。不会产生持续有效的直流样本。 |
| [`firmware/ip/axis_constant/xgui/axis_constant_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_constant/xgui/axis_constant_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_constant_v1_0 的参数展示、校验或传递。 |

<a id="g23"></a>

### firmware/ip/axis_constant_iq　·　10 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_constant_iq/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_constant_iq/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_constant_iq 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_constant_iq/src/axi_mst_0/axi_mst_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_constant_iq/src/axi_mst_0/axi_mst_0.veo) | IP 配置与模板 | 仿真 AXI 主机的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_constant_iq/src/axi_mst_0/axi_mst_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_constant_iq/src/axi_mst_0/axi_mst_0.vho) | IP 配置与模板 | 仿真 AXI 主机的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_constant_iq/src/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_constant_iq/src/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_constant_iq/src/axi_mst_0/axi_mst_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_constant_iq/src/axi_mst_0/axi_mst_0.xml) | IP 配置与模板 | 仿真 AXI 主机的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_constant_iq/src/axi_slv.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_constant_iq/src/axi_slv.vhd) | HDL 源码 | AXI-Lite 从接口，映射实、虚部常数及写使能寄存器。 |
| [`firmware/ip/axis_constant_iq/src/axis_constant_iq.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_constant_iq/src/axis_constant_iq.vhd) | HDL 源码 | 从 AXI-Lite 锁存实、虚部常数，复制到各并行通道，典型用法是交给 RFDC 混频。 |
| [`firmware/ip/axis_constant_iq/src/synchronizer_n.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_constant_iq/src/synchronizer_n.vhd) | HDL 源码 | 多级寄存器同步单比特控制量，如写使能或触发。 |
| [`firmware/ip/axis_constant_iq/src/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_constant_iq/src/tb.sv) | HDL 源码 | axis_constant_iq 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_constant_iq/xgui/axis_constant_iq_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_constant_iq/xgui/axis_constant_iq_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_constant_iq_v1_0 的参数展示、校验或传递。 |

<a id="g24"></a>

### firmware/ip/axis_dyn_readout_v1　·　27 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_dyn_readout_v1/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_dyn_readout_v1 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_dyn_readout_v1/src/axis_dyn_readout_v1.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/axis_dyn_readout_v1.v) | HDL 源码 | 接受 tProc 的 88 位读出描述与每拍 8 个实样本，分别输出混频后全速 I/Q 和 8 倍抽取结果。 |
| [`firmware/ip/axis_dyn_readout_v1/src/ctrl_dyn_ro_v1.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/ctrl_dyn_ro_v1.sv) | HDL 源码 | 解码 88 位总线中的频率、相位、长度、源选择和复位位，构造并行 DDS 控制字。 |
| [`firmware/ip/axis_dyn_readout_v1/src/dds_compiler_0/dds_compiler_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/dds_compiler_0/dds_compiler_0.veo) | IP 配置与模板 | DDS 数字本振的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_dyn_readout_v1/src/dds_compiler_0/dds_compiler_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/dds_compiler_0/dds_compiler_0.vho) | IP 配置与模板 | DDS 数字本振的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_dyn_readout_v1/src/dds_compiler_0/dds_compiler_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/dds_compiler_0/dds_compiler_0.xci) | IP 配置与模板 | DDS 数字本振的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_dyn_readout_v1/src/dds_compiler_0/dds_compiler_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/dds_compiler_0/dds_compiler_0.xml) | IP 配置与模板 | DDS 数字本振的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_dyn_readout_v1/src/down_conversion.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/down_conversion.v) | HDL 源码 | 并行生成 DDS 样本，与实输入相乘得到 I/Q，再按输出选择信号切换数据源。 |
| [`firmware/ip/axis_dyn_readout_v1/src/down_conversion_fir.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/down_conversion_fir.v) | HDL 源码 | 接出混频后的全速数据，并将另一支交给抽取 FIR，产生低速复数样本。 |
| [`firmware/ip/axis_dyn_readout_v1/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/fifo/bin2gray.vhd) | HDL 源码 | 二进制计数器编码为格雷码，供 FIFO 指针跨时钟域使用。 |
| [`firmware/ip/axis_dyn_readout_v1/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_dyn_readout_v1/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_dyn_readout_v1/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_dyn_readout_v1/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_dyn_readout_v1/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟异步 FIFO，用于写时钟和读时钟不同的连接。 |
| [`firmware/ip/axis_dyn_readout_v1/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/fifo/gray2bin.vhd) | HDL 源码 | 将同步后的格雷码指针还原为二进制值，供计数和状态判断。 |
| [`firmware/ip/axis_dyn_readout_v1/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_dyn_readout_v1/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 同步多位向量，常配合格雷码指针。独立同步各位无法保证任意总线原子更新。 |
| [`firmware/ip/axis_dyn_readout_v1/src/fir.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/fir.coe) | 配置与数据 | 读出 FIR 的滤波系数，决定抽取前的低通响应。 |
| [`firmware/ip/axis_dyn_readout_v1/src/fir_compiler_0.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/fir_compiler_0.v) | HDL 源码 | 读出抽取 FIR 的生成式 Verilog 包装，连接厂商 FIR 实例与工程端口。 |
| [`firmware/ip/axis_dyn_readout_v1/src/fir_compiler_0/fir_compiler_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/fir_compiler_0/fir_compiler_0.veo) | IP 配置与模板 | 读出抽取 FIR 的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_dyn_readout_v1/src/fir_compiler_0/fir_compiler_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/fir_compiler_0/fir_compiler_0.vho) | IP 配置与模板 | 读出抽取 FIR 的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_dyn_readout_v1/src/fir_compiler_0/fir_compiler_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/fir_compiler_0/fir_compiler_0.xci) | IP 配置与模板 | 读出抽取 FIR 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_dyn_readout_v1/src/fir_compiler_0/fir_compiler_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/fir_compiler_0/fir_compiler_0.xml) | IP 配置与模板 | 读出抽取 FIR 的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_dyn_readout_v1/src/readout_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/readout_top.v) | HDL 源码 | 连接读出配置 FIFO 和下变频滤波链，每拍接收 8 个实样本并输出两档数据。 |
| [`firmware/ip/axis_dyn_readout_v1/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/src/tb/tb.sv) | HDL 源码 | axis_dyn_readout_v1 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_dyn_readout_v1/xgui/axis_dyn_readout_v1_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_dyn_readout_v1/xgui/axis_dyn_readout_v1_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_dyn_readout_v1_v1_0 的参数展示、校验或传递。 |

<a id="g25"></a>

### firmware/ip/axis_kidsim_v3　·　25 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_kidsim_v3/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_kidsim_v3 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_kidsim_v3/src/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_kidsim_v3/src/axi_slv.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/axi_slv.v) | HDL 源码 | AXI-Lite 从接口，映射模拟器控制寄存器。 |
| [`firmware/ip/axis_kidsim_v3/src/axis_kidsim_v3.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/axis_kidsim_v3.sv) | HDL 源码 | 动力学电感探测器（KID）模拟器，选择时分数据后进行可调下混频、IIR 与回混。 |
| [`firmware/ip/axis_kidsim_v3/src/dds/dds_0/dds_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/dds/dds_0/dds_0.xci) | IP 配置与模板 | DDS 数字本振的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_kidsim_v3/src/dds/dds_ctrl.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/dds/dds_ctrl.v) | HDL 源码 | 形成模拟谐振器用的数字本振控制字，关联频率参数与调制逻辑。 |
| [`firmware/ip/axis_kidsim_v3/src/dds/dds_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/dds/dds_top.v) | HDL 源码 | 为 KID 的下混频和上混频产生可调制的本振。 |
| [`firmware/ip/axis_kidsim_v3/src/dds/mod_ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/dds/mod_ctrl.sv) | HDL 源码 | 收到触发后生成分段保持的线性调制量，按 W_REG 指定的节拍更新，结束时归零。 |
| [`firmware/ip/axis_kidsim_v3/src/dds/tb/tb_dds_top.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/dds/tb/tb_dds_top.sv) | HDL 源码 | 针对 dds_top 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_kidsim_v3/src/dds/tb/tb_mod_ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/dds/tb/tb_mod_ctrl.sv) | HDL 源码 | 针对 mod_ctrl 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_kidsim_v3/src/iir/iir.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/iir/iir.sv) | HDL 源码 | 单路递归滤波运算，检查系数与状态更新可追踪模拟响应的记忆性。 |
| [`firmware/ip/axis_kidsim_v3/src/iir/iir_iq.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/iir/iir_iq.sv) | HDL 源码 | 组合 I 和 Q 两路递归滤波，给出复数谐振器响应。 |
| [`firmware/ip/axis_kidsim_v3/src/iir/tb/tb_iir.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/iir/tb/tb_iir.sv) | HDL 源码 | 针对 iir 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_kidsim_v3/src/kidsim.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/kidsim.sv) | HDL 源码 | 先下变频，经复数 IIR 模拟谐振响应，再上变频回到原频段。 |
| [`firmware/ip/axis_kidsim_v3/src/kidsim_top.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/kidsim_top.sv) | HDL 源码 | 按时分槽选取需要模拟的数据，在处理结果与延迟后的旁路间选择。 |
| [`firmware/ip/axis_kidsim_v3/src/mems/latency_reg.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/mems/latency_reg.v) | HDL 源码 | 插入参数化流水延迟，使控制、使能和样本抵达后续运算级的时刻一致。 |
| [`firmware/ip/axis_kidsim_v3/src/mems/synchronizer_n.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/mems/synchronizer_n.vhd) | HDL 源码 | 多级寄存器同步单比特控制量，如写使能或触发。 |
| [`firmware/ip/axis_kidsim_v3/src/prod.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/prod.sv) | HDL 源码 | 复数相乘单元，在模拟器中承担下混频和回混运算。 |
| [`firmware/ip/axis_kidsim_v3/src/punct.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/punct.sv) | HDL 源码 | 按帧对有效拍计数，由 ID_REG 指定要处理的时隙，并输出使能标记。 |
| [`firmware/ip/axis_kidsim_v3/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/tb/tb.sv) | HDL 源码 | axis_kidsim_v3 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_kidsim_v3/src/tb/tb_kidsim.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/tb/tb_kidsim.sv) | HDL 源码 | 针对 kidsim 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_kidsim_v3/src/tb/tb_kidsim_top.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/tb/tb_kidsim_top.sv) | HDL 源码 | 针对 kidsim_top 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_kidsim_v3/src/tb/tb_punct.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/tb/tb_punct.sv) | HDL 源码 | 针对 punct 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_kidsim_v3/src/tb/tdm_demux.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/src/tb/tdm_demux.sv) | HDL 源码 | 拆分时分复用数据，便于区分每个槽位的信号。 |
| [`firmware/ip/axis_kidsim_v3/xgui/axis_kidsim_v3_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_kidsim_v3/xgui/axis_kidsim_v3_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_kidsim_v3_v1_0 的参数展示、校验或传递。 |

<a id="g26"></a>

### firmware/ip/axis_pfb_readout_v2　·　61 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_pfb_readout_v2/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/README) | README | 8 子带多相滤波器组（PFB）。先逐子带混频，再将选中的结果送到 4 个输出。 |
| [`firmware/ip/axis_pfb_readout_v2/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_pfb_readout_v2 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_pfb_readout_v2/src/axi_mst_0/axi_mst_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/axi_mst_0/axi_mst_0.veo) | IP 配置与模板 | 仿真 AXI 主机的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_pfb_readout_v2/src/axi_mst_0/axi_mst_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/axi_mst_0/axi_mst_0.vho) | IP 配置与模板 | 仿真 AXI 主机的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_pfb_readout_v2/src/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v2/src/axi_mst_0/axi_mst_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/axi_mst_0/axi_mst_0.xml) | IP 配置与模板 | 仿真 AXI 主机的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_pfb_readout_v2/src/axi_slv.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/axi_slv.vhd) | HDL 源码 | AXI-Lite 从接口，映射通道化及输出选路参数寄存器。 |
| [`firmware/ip/axis_pfb_readout_v2/src/axis_pfb_readout_v2.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/axis_pfb_readout_v2.v) | HDL 源码 | 8 子带多相滤波器组（PFB）。先逐子带混频，再将选中的结果送到 4 个输出。 |
| [`firmware/ip/axis_pfb_readout_v2/src/dds_0/dds_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/dds_0/dds_0.veo) | IP 配置与模板 | DDS 数字本振的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_pfb_readout_v2/src/dds_0/dds_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/dds_0/dds_0.xci) | IP 配置与模板 | DDS 数字本振的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v2/src/ddsprod.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/ddsprod.sv) | HDL 源码 | 把一条数据通道与本地 DDS 合成的复载波相乘，用于单路频率细调。 |
| [`firmware/ip/axis_pfb_readout_v2/src/ddsprod_v.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/ddsprod_v.sv) | HDL 源码 | 按通道并行实例化 ddsprod，分配配置参数并重新拼接结果。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/Makefile`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/Makefile) | 配置与数据 | 组织多路 FIR 核生成、复制、XCI 路径处理与临时工程清理。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/add.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/add.tcl) | 工程与约束 | 把 8 路现有 FIR 的 XCI 文件加入 Vivado 工程。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/coef/fir_0.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/coef/fir_0.coe) | 配置与数据 | 多相支路 0 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/coef/fir_1.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/coef/fir_1.coe) | 配置与数据 | 多相支路 1 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/coef/fir_2.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/coef/fir_2.coe) | 配置与数据 | 多相支路 2 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/coef/fir_3.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/coef/fir_3.coe) | 配置与数据 | 多相支路 3 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/coef/fir_4.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/coef/fir_4.coe) | 配置与数据 | 多相支路 4 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/coef/fir_5.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/coef/fir_5.coe) | 配置与数据 | 多相支路 5 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/coef/fir_6.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/coef/fir_6.coe) | 配置与数据 | 多相支路 6 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/coef/fir_7.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/coef/fir_7.coe) | 配置与数据 | 多相支路 7 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/fir.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/fir.tcl) | 工程与约束 | 批量创建和参数化 8 个 FIR Compiler 核，关联各自系数文件。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/fir_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/fir_0.veo) | IP 配置与模板 | 多相滤波支路 0 的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/fir_0/fir_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/fir_0/fir_0.xci) | IP 配置与模板 | 多相滤波支路 0 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/fir_1/fir_1.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/fir_1/fir_1.xci) | IP 配置与模板 | 多相滤波支路 1 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/fir_2/fir_2.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/fir_2/fir_2.xci) | IP 配置与模板 | 多相滤波支路 2 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/fir_3/fir_3.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/fir_3/fir_3.xci) | IP 配置与模板 | 多相滤波支路 3 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/fir_4/fir_4.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/fir_4/fir_4.xci) | IP 配置与模板 | 多相滤波支路 4 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/fir_5/fir_5.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/fir_5/fir_5.xci) | IP 配置与模板 | 多相滤波支路 5 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/fir_6/fir_6.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/fir_6/fir_6.xci) | IP 配置与模板 | 多相滤波支路 6 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/fir_7/fir_7.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/fir_7/fir_7.xci) | IP 配置与模板 | 多相滤波支路 7 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/gen.pl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/gen.pl) | 其他代码 | 读取各分支系数文件并套用模板，生成交给 Vivado 的 fir.tcl。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/tcl/fir.tcl.template`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/tcl/fir.tcl.template) | 配置与数据 | 单路 FIR 核的配置模板，供 gen.pl 按分支展开。 |
| [`firmware/ip/axis_pfb_readout_v2/src/fir/tcl/ipgen.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/fir/tcl/ipgen.tcl) | 工程与约束 | 创建 Vivado 临时工程，加载 fir.tcl 并生成核的实例化模板。 |
| [`firmware/ip/axis_pfb_readout_v2/src/firs.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/firs.sv) | HDL 源码 | 按多相分支组织输入样本、并行 FIR 和滤波后的数据，供 FFT 级处理。 |
| [`firmware/ip/axis_pfb_readout_v2/src/matlab/base_h.fda`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/matlab/base_h.fda) | 配置与数据 | MATLAB 滤波器设计会话文件，与原型滤波器系数配套。 |
| [`firmware/ip/axis_pfb_readout_v2/src/matlab/base_h.mat`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/matlab/base_h.mat) | 配置与数据 | MATLAB 原型滤波器数据，供多相系数生成和数值检查使用。 |
| [`firmware/ip/axis_pfb_readout_v2/src/matlab/gen_coeffs_multilane.m`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/matlab/gen_coeffs_multilane.m) | 其他代码 | 将原型滤波器分解为多路 FIR 系数，供多相硬件使用。 |
| [`firmware/ip/axis_pfb_readout_v2/src/matlab/gen_input.m`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/matlab/gen_input.m) | 其他代码 | 生成用于检验通道化结果的 MATLAB 输入向量。 |
| [`firmware/ip/axis_pfb_readout_v2/src/matlab/gen_input_multi.m`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/matlab/gen_input_multi.m) | 其他代码 | 生成多信号输入，便于同时检查多个子带的响应。 |
| [`firmware/ip/axis_pfb_readout_v2/src/matlab/read_dout.m`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/matlab/read_dout.m) | 其他代码 | 在 MATLAB 中读取仿真输出，检查选定通道的结果。 |
| [`firmware/ip/axis_pfb_readout_v2/src/matlab/read_dout_all.m`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/matlab/read_dout_all.m) | 其他代码 | 读取多路仿真结果，便于对照各子带响应。 |
| [`firmware/ip/axis_pfb_readout_v2/src/pfb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/pfb.sv) | HDL 源码 | 连接多相 FIR、8 点并行 FFT 和奇数频点 π 调制。 |
| [`firmware/ip/axis_pfb_readout_v2/src/pfb_dds_mux.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/pfb_dds_mux.sv) | HDL 源码 | 连接 PFB、每个子带的 DDS 和后级选路，决定 4 路输出的来源。 |
| [`firmware/ip/axis_pfb_readout_v2/src/pfb_mux.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/pfb_mux.sv) | HDL 源码 | 从完成细调的 8 路子带中按控制寄存器选择输出。 |
| [`firmware/ip/axis_pfb_readout_v2/src/pimod.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/pimod.vhd) | HDL 源码 | 对单拍 FFT 的奇数频点交替乘以 +1、−1，补偿频谱相位。 |
| [`firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/conv_pkg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/conv_pkg.vhd) | HDL 源码 | SSR FFT 生成代码中的类型和数值转换函数包。 |
| [`firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/single_reg_w_init.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/single_reg_w_init.vhd) | HDL 源码 | 带初始值的单级寄存器，供 FFT 生成逻辑调用。 |
| [`firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/srl17e.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/srl17e.vhd) | HDL 源码 | FFT 流水延迟用的 SRL17E 移位寄存器模块。 |
| [`firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/srl33e.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/srl33e.vhd) | HDL 源码 | FFT 流水延迟用的 SRL33E 移位寄存器模块。 |
| [`firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/ssr_8x8.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/ssr_8x8.vhd) | HDL 源码 | SSR FFT 8x8 的自动生成硬件实现，查看蝶形运算与并行流水时使用。 |
| [`firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/ssr_8x8_entity_declarations.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/ssr_8x8_entity_declarations.vhd) | HDL 源码 | SSR FFT 8x8 的实体和接口声明，供自动生成模块关联使用。 |
| [`firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/synth_reg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/synth_reg.vhd) | HDL 源码 | FFT 可综合寄存器延迟模块，根据参数插入流水级。 |
| [`firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/synth_reg_reg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/synth_reg_reg.vhd) | HDL 源码 | 使用寄存器实现的 FFT 延时基础单元。 |
| [`firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/synth_reg_w_init.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/synth_reg_w_init.vhd) | HDL 源码 | 带初始化设置的可综合寄存器延迟模块。 |
| [`firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/xlclockdriver_rd.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssr_fft_8x8/xlclockdriver_rd.vhd) | HDL 源码 | FFT 生成逻辑的时钟与时钟使能驱动。 |
| [`firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssrfft_8x8.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/ssrfft_8x8.vhd) | HDL 源码 | SSR FFT 8x8 包装层，连接变换核心与上层数据接口。 |
| [`firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/tb.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/ssrfft_8x8/tb.vhd) | HDL 源码 | SSR FFT 局部仿真，观察变换结果及输出帧时序。 |
| [`firmware/ip/axis_pfb_readout_v2/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/src/tb/tb.sv) | HDL 源码 | axis_pfb_readout_v2 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_pfb_readout_v2/xgui/axis_pfb_readout_v2_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v2/xgui/axis_pfb_readout_v2_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_pfb_readout_v2_v1_0 的参数展示、校验或传递。 |

<a id="g27"></a>

### firmware/ip/axis_pfb_readout_v3　·　88 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_pfb_readout_v3/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/README) | README | 64 子带 PFB 实现。先选 4 路再分别用 DDS 细调，同一子带可以重复选取。 |
| [`firmware/ip/axis_pfb_readout_v3/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_pfb_readout_v3 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_pfb_readout_v3/src/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v3/src/axi_slv.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/axi_slv.vhd) | HDL 源码 | AXI-Lite 从接口，映射通道化及输出选路参数寄存器。 |
| [`firmware/ip/axis_pfb_readout_v3/src/axis_pfb_readout_v3.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/axis_pfb_readout_v3.v) | HDL 源码 | 64 子带 PFB 实现。先选 4 路再分别用 DDS 细调，同一子带可以重复选取。 |
| [`firmware/ip/axis_pfb_readout_v3/src/dds/cmult_16x16.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/dds/cmult_16x16.v) | HDL 源码 | 以 16 位实、虚分量构建复乘，用于子带信号和本振混频。 |
| [`firmware/ip/axis_pfb_readout_v3/src/dds/cmult_sub.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/dds/cmult_sub.v) | HDL 源码 | 复乘内部运算单元，配合 cmult_16x16 的分项乘加和流水对齐。 |
| [`firmware/ip/axis_pfb_readout_v3/src/dds/dds_0/dds_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/dds/dds_0/dds_0.xci) | IP 配置与模板 | DDS 数字本振的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v3/src/dds/dds_ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/dds/dds_ctrl.sv) | HDL 源码 | 用样本计数、相位增量和偏置产生 DDS 输入，并补偿有效信号的延迟。 |
| [`firmware/ip/axis_pfb_readout_v3/src/dds/dds_top.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/dds/dds_top.sv) | HDL 源码 | 衔接细调 DDS 的相位控制、有效信号与复本振输出。 |
| [`firmware/ip/axis_pfb_readout_v3/src/dds/mult_32x32.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/dds/mult_32x32.v) | HDL 源码 | 32 位乘法流水线，计算时间计数与频率控制字的乘积。 |
| [`firmware/ip/axis_pfb_readout_v3/src/ddsprod.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/ddsprod.sv) | HDL 源码 | 把一条数据通道与本地 DDS 合成的复载波相乘，用于单路频率细调。 |
| [`firmware/ip/axis_pfb_readout_v3/src/ddsprod_v.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/ddsprod_v.sv) | HDL 源码 | 按通道并行实例化 ddsprod，分配配置参数并重新拼接结果。 |
| [`firmware/ip/axis_pfb_readout_v3/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/fifo/bin2gray.vhd) | HDL 源码 | 二进制计数器编码为格雷码，供 FIFO 指针跨时钟域使用。 |
| [`firmware/ip/axis_pfb_readout_v3/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_pfb_readout_v3/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_pfb_readout_v3/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_pfb_readout_v3/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_pfb_readout_v3/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟异步 FIFO，用于写时钟和读时钟不同的连接。 |
| [`firmware/ip/axis_pfb_readout_v3/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/fifo/gray2bin.vhd) | HDL 源码 | 将同步后的格雷码指针还原为二进制值，供计数和状态判断。 |
| [`firmware/ip/axis_pfb_readout_v3/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_pfb_readout_v3/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 同步多位向量，常配合格雷码指针。独立同步各位无法保证任意总线原子更新。 |
| [`firmware/ip/axis_pfb_readout_v3/src/latency_reg.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/latency_reg.v) | HDL 源码 | 插入参数化流水延迟，使控制、使能和样本抵达后续运算级的时刻一致。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fft/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fft/README) | README | 说明 SSR FFT 的来源、TLAST 对齐和帧内 valid 中断时丢弃样本后重同步的行为。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fft/framing.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fft/framing.vhd) | HDL 源码 | 依据帧边界对齐 SSR FFT 数据，配合有效信号处理失步与重同步。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/conv_pkg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/conv_pkg.vhd) | HDL 源码 | SSR FFT 生成代码中的类型和数值转换函数包。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/single_reg_w_init.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/single_reg_w_init.vhd) | HDL 源码 | 带初始值的单级寄存器，供 FFT 生成逻辑调用。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/srl17e.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/srl17e.vhd) | HDL 源码 | FFT 流水延迟用的 SRL17E 移位寄存器模块。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/srl33e.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/srl33e.vhd) | HDL 源码 | FFT 流水延迟用的 SRL33E 移位寄存器模块。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/ssr_8x64.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/ssr_8x64.vhd) | HDL 源码 | SSR FFT 8x64 的自动生成硬件实现，查看蝶形运算与并行流水时使用。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/ssr_8x64_entity_declarations.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/ssr_8x64_entity_declarations.vhd) | HDL 源码 | SSR FFT 8x64 的实体和接口声明，供自动生成模块关联使用。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/synth_reg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/synth_reg.vhd) | HDL 源码 | FFT 可综合寄存器延迟模块，根据参数插入流水级。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/synth_reg_reg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/synth_reg_reg.vhd) | HDL 源码 | 使用寄存器实现的 FFT 延时基础单元。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/synth_reg_w_init.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/synth_reg_w_init.vhd) | HDL 源码 | 带初始化设置的可综合寄存器延迟模块。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/xlclockdriver_rd.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssr_fft_8x64/xlclockdriver_rd.vhd) | HDL 源码 | FFT 生成逻辑的时钟与时钟使能驱动。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssrfft_8x64_sync.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fft/ssrfft_8x64_sync.vhd) | HDL 源码 | SSR FFT 8x64 包装层，连接变换核心与上层数据接口。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fft/tb.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fft/tb.vhd) | HDL 源码 | SSR FFT 局部仿真，观察变换结果及输出帧时序。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fft/tlast_gen.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fft/tlast_gen.vhd) | HDL 源码 | 按帧计数生成 AXI 流末拍标志 TLAST。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/Makefile`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/Makefile) | 配置与数据 | 组织多路 FIR 核生成、复制、XCI 路径处理与临时工程清理。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/add.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/add.tcl) | 工程与约束 | 把 8 路现有 FIR 的 XCI 文件加入 Vivado 工程。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/coef/fir_0.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/coef/fir_0.coe) | 配置与数据 | 多相支路 0 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/coef/fir_1.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/coef/fir_1.coe) | 配置与数据 | 多相支路 1 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/coef/fir_2.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/coef/fir_2.coe) | 配置与数据 | 多相支路 2 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/coef/fir_3.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/coef/fir_3.coe) | 配置与数据 | 多相支路 3 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/coef/fir_4.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/coef/fir_4.coe) | 配置与数据 | 多相支路 4 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/coef/fir_5.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/coef/fir_5.coe) | 配置与数据 | 多相支路 5 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/coef/fir_6.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/coef/fir_6.coe) | 配置与数据 | 多相支路 6 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/coef/fir_7.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/coef/fir_7.coe) | 配置与数据 | 多相支路 7 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir.tcl) | 工程与约束 | 批量创建和参数化 8 个 FIR Compiler 核，关联各自系数文件。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir_0.veo) | IP 配置与模板 | 多相滤波支路 0 的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir_0/fir_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir_0/fir_0.xci) | IP 配置与模板 | 多相滤波支路 0 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir_1/fir_1.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir_1/fir_1.xci) | IP 配置与模板 | 多相滤波支路 1 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir_2/fir_2.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir_2/fir_2.xci) | IP 配置与模板 | 多相滤波支路 2 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir_3/fir_3.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir_3/fir_3.xci) | IP 配置与模板 | 多相滤波支路 3 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir_4/fir_4.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir_4/fir_4.xci) | IP 配置与模板 | 多相滤波支路 4 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir_5/fir_5.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir_5/fir_5.xci) | IP 配置与模板 | 多相滤波支路 5 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir_6/fir_6.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir_6/fir_6.xci) | IP 配置与模板 | 多相滤波支路 6 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir_7/fir_7.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/fir_7/fir_7.xci) | IP 配置与模板 | 多相滤波支路 7 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/gen.pl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/gen.pl) | 其他代码 | 读取各分支系数文件并套用模板，生成交给 Vivado 的 fir.tcl。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/tcl/fir.tcl.template`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/tcl/fir.tcl.template) | 配置与数据 | 单路 FIR 核的配置模板，供 gen.pl 按分支展开。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/fir/tcl/ipgen.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/fir/tcl/ipgen.tcl) | 工程与约束 | 创建 Vivado 临时工程，加载 fir.tcl 并生成核的实例化模板。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/firs.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/firs.sv) | HDL 源码 | 按多相分支组织输入样本、并行 FIR 和滤波后的数据，供 FFT 级处理。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/pfb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/pfb.sv) | HDL 源码 | 依次连接多相 FIR、重排交换、64 点并行 FFT 和奇数频点 π 调制。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/pfb_cfg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/pfb_cfg.vhd) | HDL 源码 | 生成多相 FIR 的配置计数与帧结束信号，协调配置握手。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/pfb_chsel.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/pfb_chsel.sv) | HDL 源码 | 从交织输出中提取一个子带，ID_REG 分别指出帧内拍号与并行线索引。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/pfb_ctrl.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/pfb_ctrl.vhd) | HDL 源码 | 将分帧与配置状态机接到不同的 FIR 输入通道。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/pfb_ctrl_pkg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/pfb_ctrl_pkg.vhd) | HDL 源码 | 提供 PFB 控制逻辑复用的 VHDL 声明，供控制层编译时引用。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/pfb_framing.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/pfb_framing.vhd) | HDL 源码 | 为多相 FIR 的输入组织有效拍与帧边界。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/pfb_reorder.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/pfb_reorder.sv) | HDL 源码 | 按通道位置重排多相滤波或变换数据，为交换级准备正确的拍内顺序。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/pfb_swap.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/pfb_swap.sv) | HDL 源码 | 控制帧分段的缓存与交换，配合 pfb_reorder 调整数据先后顺序。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/pfb_switch.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/pfb_switch.v) | HDL 源码 | 串接 pfb_reorder 与 pfb_swap，将路内排列及跨拍交换合并。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/pfb_top.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/pfb_top.sv) | HDL 源码 | 组合滤波器组和通道提取逻辑，提供选出的多路子带数据。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/pimod_pfb.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/pimod_pfb.vhd) | HDL 源码 | 按帧控制奇数频点上的交替符号，完成多相滤波所需的 π 相位调制。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb/zn_nb.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb/zn_nb.vhd) | HDL 源码 | 多级移位寄存器，提供固定拍数的数据延迟。 |
| [`firmware/ip/axis_pfb_readout_v3/src/pfb_readout.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/pfb_readout.v) | HDL 源码 | 先选取 4 路子带，再给每个输出分配独立频率和相位细调。 |
| [`firmware/ip/axis_pfb_readout_v3/src/synth/xdcs/axis_pfb_readout_v3.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/synth/xdcs/axis_pfb_readout_v3.xdc) | 工程与约束 | axis_pfb_readout_v3 的约束，核对实现和时序设置时查阅。 |
| [`firmware/ip/axis_pfb_readout_v3/src/synth/xdcs/dds_ctrl.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/synth/xdcs/dds_ctrl.xdc) | 工程与约束 | dds_ctrl 的约束，核对实现和时序设置时查阅。 |
| [`firmware/ip/axis_pfb_readout_v3/src/synth/xdcs/dds_top.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/synth/xdcs/dds_top.xdc) | 工程与约束 | dds_top 的约束，核对实现和时序设置时查阅。 |
| [`firmware/ip/axis_pfb_readout_v3/src/synth/xdcs/ddsprod.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/synth/xdcs/ddsprod.xdc) | 工程与约束 | ddsprod 的约束，核对实现和时序设置时查阅。 |
| [`firmware/ip/axis_pfb_readout_v3/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/tb/tb.sv) | HDL 源码 | axis_pfb_readout_v3 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_pfb_readout_v3/src/tb/tb_dds_ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/tb/tb_dds_ctrl.sv) | HDL 源码 | 针对 dds_ctrl 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_pfb_readout_v3/src/tb/tb_dds_top.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/tb/tb_dds_top.sv) | HDL 源码 | 针对 dds_top 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_pfb_readout_v3/src/tb/tb_ddsprod.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/tb/tb_ddsprod.sv) | HDL 源码 | 针对 ddsprod 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_pfb_readout_v3/src/tb/tb_pfb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/tb/tb_pfb.sv) | HDL 源码 | 针对 pfb 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_pfb_readout_v3/src/tb/tb_pfb_chsel.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/tb/tb_pfb_chsel.sv) | HDL 源码 | 针对 pfb_chsel 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_pfb_readout_v3/src/tb/tb_pfb_top.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/tb/tb_pfb_top.sv) | HDL 源码 | 针对 pfb_top 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_pfb_readout_v3/src/tb/tdm_demux.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/src/tb/tdm_demux.sv) | HDL 源码 | 拆分时分复用数据，便于区分每个槽位的信号。 |
| [`firmware/ip/axis_pfb_readout_v3/xgui/axis_pfb_readout_v3_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v3/xgui/axis_pfb_readout_v3_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_pfb_readout_v3_v1_0 的参数展示、校验或传递。 |

<a id="g28"></a>

### firmware/ip/axis_pfb_readout_v4　·　80 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_pfb_readout_v4/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/README) | README | 64 子带 PFB 实现。选路与细调扩展到 8 个独立输出。 |
| [`firmware/ip/axis_pfb_readout_v4/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_pfb_readout_v4 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_pfb_readout_v4/src/axi_slv.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/axi_slv.v) | HDL 源码 | AXI-Lite 从接口，映射通道化及输出选路参数寄存器。 |
| [`firmware/ip/axis_pfb_readout_v4/src/axis_pfb_readout_v4.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/axis_pfb_readout_v4.v) | HDL 源码 | 64 子带 PFB 实现。选路与细调扩展到 8 个独立输出。 |
| [`firmware/ip/axis_pfb_readout_v4/src/dds/cmult_16x16.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/dds/cmult_16x16.v) | HDL 源码 | 以 16 位实、虚分量构建复乘，用于子带信号和本振混频。 |
| [`firmware/ip/axis_pfb_readout_v4/src/dds/cmult_sub.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/dds/cmult_sub.v) | HDL 源码 | 复乘内部运算单元，配合 cmult_16x16 的分项乘加和流水对齐。 |
| [`firmware/ip/axis_pfb_readout_v4/src/dds/dds_0/dds_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/dds/dds_0/dds_0.xci) | IP 配置与模板 | DDS 数字本振的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v4/src/dds/dds_ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/dds/dds_ctrl.sv) | HDL 源码 | 用样本计数、相位增量和偏置产生 DDS 输入，并补偿有效信号的延迟。 |
| [`firmware/ip/axis_pfb_readout_v4/src/dds/dds_top.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/dds/dds_top.sv) | HDL 源码 | 衔接细调 DDS 的相位控制、有效信号与复本振输出。 |
| [`firmware/ip/axis_pfb_readout_v4/src/dds/mult_32x32.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/dds/mult_32x32.v) | HDL 源码 | 32 位乘法流水线，计算时间计数与频率控制字的乘积。 |
| [`firmware/ip/axis_pfb_readout_v4/src/ddsprod.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/ddsprod.sv) | HDL 源码 | 把一条数据通道与本地 DDS 合成的复载波相乘，用于单路频率细调。 |
| [`firmware/ip/axis_pfb_readout_v4/src/ddsprod_v.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/ddsprod_v.sv) | HDL 源码 | 按通道并行实例化 ddsprod，分配配置参数并重新拼接结果。 |
| [`firmware/ip/axis_pfb_readout_v4/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/fifo/bin2gray.vhd) | HDL 源码 | 二进制计数器编码为格雷码，供 FIFO 指针跨时钟域使用。 |
| [`firmware/ip/axis_pfb_readout_v4/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_pfb_readout_v4/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_pfb_readout_v4/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_pfb_readout_v4/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_pfb_readout_v4/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟异步 FIFO，用于写时钟和读时钟不同的连接。 |
| [`firmware/ip/axis_pfb_readout_v4/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/fifo/gray2bin.vhd) | HDL 源码 | 将同步后的格雷码指针还原为二进制值，供计数和状态判断。 |
| [`firmware/ip/axis_pfb_readout_v4/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_pfb_readout_v4/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 同步多位向量，常配合格雷码指针。独立同步各位无法保证任意总线原子更新。 |
| [`firmware/ip/axis_pfb_readout_v4/src/latency_reg.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/latency_reg.v) | HDL 源码 | 插入参数化流水延迟，使控制、使能和样本抵达后续运算级的时刻一致。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fft/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fft/README) | README | 说明 SSR FFT 的来源、TLAST 对齐和帧内 valid 中断时丢弃样本后重同步的行为。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fft/framing.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fft/framing.vhd) | HDL 源码 | 依据帧边界对齐 SSR FFT 数据，配合有效信号处理失步与重同步。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/conv_pkg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/conv_pkg.vhd) | HDL 源码 | SSR FFT 生成代码中的类型和数值转换函数包。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/single_reg_w_init.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/single_reg_w_init.vhd) | HDL 源码 | 带初始值的单级寄存器，供 FFT 生成逻辑调用。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/srl17e.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/srl17e.vhd) | HDL 源码 | FFT 流水延迟用的 SRL17E 移位寄存器模块。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/srl33e.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/srl33e.vhd) | HDL 源码 | FFT 流水延迟用的 SRL33E 移位寄存器模块。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/ssr_8x64.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/ssr_8x64.vhd) | HDL 源码 | SSR FFT 8x64 的自动生成硬件实现，查看蝶形运算与并行流水时使用。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/ssr_8x64_entity_declarations.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/ssr_8x64_entity_declarations.vhd) | HDL 源码 | SSR FFT 8x64 的实体和接口声明，供自动生成模块关联使用。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/synth_reg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/synth_reg.vhd) | HDL 源码 | FFT 可综合寄存器延迟模块，根据参数插入流水级。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/synth_reg_reg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/synth_reg_reg.vhd) | HDL 源码 | 使用寄存器实现的 FFT 延时基础单元。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/synth_reg_w_init.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/synth_reg_w_init.vhd) | HDL 源码 | 带初始化设置的可综合寄存器延迟模块。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/xlclockdriver_rd.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssr_fft_8x64/xlclockdriver_rd.vhd) | HDL 源码 | FFT 生成逻辑的时钟与时钟使能驱动。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssrfft_8x64_sync.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fft/ssrfft_8x64_sync.vhd) | HDL 源码 | SSR FFT 8x64 包装层，连接变换核心与上层数据接口。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fft/tb.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fft/tb.vhd) | HDL 源码 | SSR FFT 局部仿真，观察变换结果及输出帧时序。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fft/tlast_gen.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fft/tlast_gen.vhd) | HDL 源码 | 按帧计数生成 AXI 流末拍标志 TLAST。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/Makefile`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/Makefile) | 配置与数据 | 组织多路 FIR 核生成、复制、XCI 路径处理与临时工程清理。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/add.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/add.tcl) | 工程与约束 | 把 8 路现有 FIR 的 XCI 文件加入 Vivado 工程。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/coef/fir_0.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/coef/fir_0.coe) | 配置与数据 | 多相支路 0 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/coef/fir_1.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/coef/fir_1.coe) | 配置与数据 | 多相支路 1 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/coef/fir_2.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/coef/fir_2.coe) | 配置与数据 | 多相支路 2 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/coef/fir_3.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/coef/fir_3.coe) | 配置与数据 | 多相支路 3 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/coef/fir_4.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/coef/fir_4.coe) | 配置与数据 | 多相支路 4 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/coef/fir_5.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/coef/fir_5.coe) | 配置与数据 | 多相支路 5 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/coef/fir_6.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/coef/fir_6.coe) | 配置与数据 | 多相支路 6 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/coef/fir_7.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/coef/fir_7.coe) | 配置与数据 | 多相支路 7 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir.tcl) | 工程与约束 | 批量创建和参数化 8 个 FIR Compiler 核，关联各自系数文件。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir_0.veo) | IP 配置与模板 | 多相滤波支路 0 的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir_0/fir_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir_0/fir_0.xci) | IP 配置与模板 | 多相滤波支路 0 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir_1/fir_1.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir_1/fir_1.xci) | IP 配置与模板 | 多相滤波支路 1 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir_2/fir_2.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir_2/fir_2.xci) | IP 配置与模板 | 多相滤波支路 2 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir_3/fir_3.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir_3/fir_3.xci) | IP 配置与模板 | 多相滤波支路 3 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir_4/fir_4.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir_4/fir_4.xci) | IP 配置与模板 | 多相滤波支路 4 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir_5/fir_5.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir_5/fir_5.xci) | IP 配置与模板 | 多相滤波支路 5 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir_6/fir_6.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir_6/fir_6.xci) | IP 配置与模板 | 多相滤波支路 6 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir_7/fir_7.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/fir_7/fir_7.xci) | IP 配置与模板 | 多相滤波支路 7 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/gen.pl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/gen.pl) | 其他代码 | 读取各分支系数文件并套用模板，生成交给 Vivado 的 fir.tcl。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/tcl/fir.tcl.template`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/tcl/fir.tcl.template) | 配置与数据 | 单路 FIR 核的配置模板，供 gen.pl 按分支展开。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/fir/tcl/ipgen.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/fir/tcl/ipgen.tcl) | 工程与约束 | 创建 Vivado 临时工程，加载 fir.tcl 并生成核的实例化模板。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/firs.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/firs.sv) | HDL 源码 | 按多相分支组织输入样本、并行 FIR 和滤波后的数据，供 FFT 级处理。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/pfb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/pfb.sv) | HDL 源码 | 依次连接多相 FIR、重排交换、64 点并行 FFT 和奇数频点 π 调制。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/pfb_cfg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/pfb_cfg.vhd) | HDL 源码 | 生成多相 FIR 的配置计数与帧结束信号，协调配置握手。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/pfb_chsel.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/pfb_chsel.sv) | HDL 源码 | 从交织输出中提取一个子带，ID_REG 分别指出帧内拍号与并行线索引。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/pfb_ctrl.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/pfb_ctrl.vhd) | HDL 源码 | 将分帧与配置状态机接到不同的 FIR 输入通道。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/pfb_ctrl_pkg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/pfb_ctrl_pkg.vhd) | HDL 源码 | 提供 PFB 控制逻辑复用的 VHDL 声明，供控制层编译时引用。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/pfb_framing.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/pfb_framing.vhd) | HDL 源码 | 为多相 FIR 的输入组织有效拍与帧边界。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/pfb_reorder.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/pfb_reorder.sv) | HDL 源码 | 按通道位置重排多相滤波或变换数据，为交换级准备正确的拍内顺序。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/pfb_swap.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/pfb_swap.sv) | HDL 源码 | 控制帧分段的缓存与交换，配合 pfb_reorder 调整数据先后顺序。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/pfb_switch.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/pfb_switch.v) | HDL 源码 | 串接 pfb_reorder 与 pfb_swap，将路内排列及跨拍交换合并。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/pfb_top.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/pfb_top.sv) | HDL 源码 | 组合滤波器组和通道提取逻辑，提供选出的多路子带数据。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/pimod_pfb.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/pimod_pfb.vhd) | HDL 源码 | 按帧控制奇数频点上的交替符号，完成多相滤波所需的 π 相位调制。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb/zn_nb.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb/zn_nb.vhd) | HDL 源码 | 多级移位寄存器，提供固定拍数的数据延迟。 |
| [`firmware/ip/axis_pfb_readout_v4/src/pfb_readout.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/pfb_readout.v) | HDL 源码 | 先选取 8 路子带，再给每个输出分配独立频率和相位细调。 |
| [`firmware/ip/axis_pfb_readout_v4/src/synth/xdcs/axis_pfb_readout_v3.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/synth/xdcs/axis_pfb_readout_v3.xdc) | 工程与约束 | axis_pfb_readout_v3 的约束，核对实现和时序设置时查阅。 |
| [`firmware/ip/axis_pfb_readout_v4/src/synth/xdcs/dds_ctrl.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/synth/xdcs/dds_ctrl.xdc) | 工程与约束 | dds_ctrl 的约束，核对实现和时序设置时查阅。 |
| [`firmware/ip/axis_pfb_readout_v4/src/synth/xdcs/dds_top.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/synth/xdcs/dds_top.xdc) | 工程与约束 | dds_top 的约束，核对实现和时序设置时查阅。 |
| [`firmware/ip/axis_pfb_readout_v4/src/synth/xdcs/ddsprod.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/synth/xdcs/ddsprod.xdc) | 工程与约束 | ddsprod 的约束，核对实现和时序设置时查阅。 |
| [`firmware/ip/axis_pfb_readout_v4/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/src/tb/tb.sv) | HDL 源码 | axis_pfb_readout_v4 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_pfb_readout_v4/xgui/axis_pfb_readout_v4_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfb_readout_v4/xgui/axis_pfb_readout_v4_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_pfb_readout_v4_v1_0 的参数展示、校验或传递。 |

<a id="g29"></a>

### firmware/ip/axis_pfba_pr_4x256_v1　·　71 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_pfba_pr_4x256_v1/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/README) | README | 分析侧多相滤波器组，分解宽带输入，与 pfbs 配对用于重建实验。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_pfba_pr_4x256_v1 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/axi_mst_0/axi_mst_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/axi_mst_0/axi_mst_0.veo) | IP 配置与模板 | 仿真 AXI 主机的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/axi_mst_0/axi_mst_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/axi_mst_0/axi_mst_0.vho) | IP 配置与模板 | 仿真 AXI 主机的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/axi_mst_0/axi_mst_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/axi_mst_0/axi_mst_0.xml) | IP 配置与模板 | 仿真 AXI 主机的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/axi_slv.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/axi_slv.vhd) | HDL 源码 | AXI-Lite 从接口，映射通道化及输出选路参数寄存器。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/axis_pfba_pr_4x256_v1.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/axis_pfba_pr_4x256_v1.sv) | HDL 源码 | 分析侧多相滤波器组，分解宽带输入，与 pfbs 配对用于重建实验。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fft/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fft/README) | README | 说明 SSR FFT 的来源、TLAST 对齐和帧内 valid 中断时丢弃样本后重同步的行为。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fft/framing.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fft/framing.vhd) | HDL 源码 | 依据帧边界对齐 SSR FFT 数据，配合有效信号处理失步与重同步。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/conv_pkg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/conv_pkg.vhd) | HDL 源码 | SSR FFT 生成代码中的类型和数值转换函数包。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/single_reg_w_init.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/single_reg_w_init.vhd) | HDL 源码 | 带初始值的单级寄存器，供 FFT 生成逻辑调用。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/srl17e.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/srl17e.vhd) | HDL 源码 | FFT 流水延迟用的 SRL17E 移位寄存器模块。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/srl33e.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/srl33e.vhd) | HDL 源码 | FFT 流水延迟用的 SRL33E 移位寄存器模块。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/ssr_8x256.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/ssr_8x256.vhd) | HDL 源码 | SSR FFT 8x256 的自动生成硬件实现，查看蝶形运算与并行流水时使用。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/ssr_8x256_entity_declarations.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/ssr_8x256_entity_declarations.vhd) | HDL 源码 | SSR FFT 8x256 的实体和接口声明，供自动生成模块关联使用。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/synth_reg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/synth_reg.vhd) | HDL 源码 | FFT 可综合寄存器延迟模块，根据参数插入流水级。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/synth_reg_reg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/synth_reg_reg.vhd) | HDL 源码 | 使用寄存器实现的 FFT 延时基础单元。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/synth_reg_w_init.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/synth_reg_w_init.vhd) | HDL 源码 | 带初始化设置的可综合寄存器延迟模块。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/xlclockdriver_rd.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssr_fft_8x256/xlclockdriver_rd.vhd) | HDL 源码 | FFT 生成逻辑的时钟与时钟使能驱动。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssrfft_8x256_sync.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fft/ssrfft_8x256_sync.vhd) | HDL 源码 | SSR FFT 8x256 包装层，连接变换核心与上层数据接口。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fft/tb.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fft/tb.vhd) | HDL 源码 | SSR FFT 局部仿真，观察变换结果及输出帧时序。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fft/tlast_gen.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fft/tlast_gen.vhd) | HDL 源码 | 按帧计数生成 AXI 流末拍标志 TLAST。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fifo/bin2gray.vhd) | HDL 源码 | 二进制计数器编码为格雷码，供 FIFO 指针跨时钟域使用。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟异步 FIFO，用于写时钟和读时钟不同的连接。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fifo/gray2bin.vhd) | HDL 源码 | 将同步后的格雷码指针还原为二进制值，供计数和状态判断。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 同步多位向量，常配合格雷码指针。独立同步各位无法保证任意总线原子更新。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/Makefile`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/Makefile) | 配置与数据 | 组织多路 FIR 核生成、复制、XCI 路径处理与临时工程清理。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/add.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/add.tcl) | 工程与约束 | 把 8 路现有 FIR 的 XCI 文件加入 Vivado 工程。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/coef/fir_0.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/coef/fir_0.coe) | 配置与数据 | 多相支路 0 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/coef/fir_1.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/coef/fir_1.coe) | 配置与数据 | 多相支路 1 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/coef/fir_2.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/coef/fir_2.coe) | 配置与数据 | 多相支路 2 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/coef/fir_3.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/coef/fir_3.coe) | 配置与数据 | 多相支路 3 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/coef/fir_4.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/coef/fir_4.coe) | 配置与数据 | 多相支路 4 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/coef/fir_5.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/coef/fir_5.coe) | 配置与数据 | 多相支路 5 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/coef/fir_6.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/coef/fir_6.coe) | 配置与数据 | 多相支路 6 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/coef/fir_7.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/coef/fir_7.coe) | 配置与数据 | 多相支路 7 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir.tcl) | 工程与约束 | 批量创建和参数化 8 个 FIR Compiler 核，关联各自系数文件。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir_0.veo) | IP 配置与模板 | 多相滤波支路 0 的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir_0/fir_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir_0/fir_0.xci) | IP 配置与模板 | 多相滤波支路 0 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir_1/fir_1.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir_1/fir_1.xci) | IP 配置与模板 | 多相滤波支路 1 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir_2/fir_2.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir_2/fir_2.xci) | IP 配置与模板 | 多相滤波支路 2 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir_3/fir_3.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir_3/fir_3.xci) | IP 配置与模板 | 多相滤波支路 3 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir_4/fir_4.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir_4/fir_4.xci) | IP 配置与模板 | 多相滤波支路 4 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir_5/fir_5.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir_5/fir_5.xci) | IP 配置与模板 | 多相滤波支路 5 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir_6/fir_6.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir_6/fir_6.xci) | IP 配置与模板 | 多相滤波支路 6 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir_7/fir_7.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/fir_7/fir_7.xci) | IP 配置与模板 | 多相滤波支路 7 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/gen.pl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/gen.pl) | 其他代码 | 读取各分支系数文件并套用模板，生成交给 Vivado 的 fir.tcl。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/tcl/fir.tcl.template`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/tcl/fir.tcl.template) | 配置与数据 | 单路 FIR 核的配置模板，供 gen.pl 按分支展开。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/fir/tcl/ipgen.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/fir/tcl/ipgen.tcl) | 工程与约束 | 创建 Vivado 临时工程，加载 fir.tcl 并生成核的实例化模板。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/firs.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/firs.sv) | HDL 源码 | 按多相分支组织输入样本、并行 FIR 和滤波后的数据，供 FFT 级处理。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/matlab/cascaded_channelizer.m`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/matlab/cascaded_channelizer.m) | 其他代码 | 串联模拟分析、选频和合成，绘制重建输出频谱。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/matlab/filter_design.m`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/matlab/filter_design.m) | 其他代码 | 设计分析窗和合成低通，检查相邻通带叠加及频谱镜像。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/matlab/gen_coeffs_multilane_analysis.m`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/matlab/gen_coeffs_multilane_analysis.m) | 其他代码 | 为分析端的并行多相分解生成各路滤波系数。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/pfb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/pfb.sv) | HDL 源码 | 依次连接多相 FIR、重排交换、256 点并行 FFT 和奇数频点 π 调制。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/pfb_cfg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/pfb_cfg.vhd) | HDL 源码 | 生成多相 FIR 的配置计数与帧结束信号，协调配置握手。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/pfb_ctrl.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/pfb_ctrl.vhd) | HDL 源码 | 将分帧与配置状态机接到不同的 FIR 输入通道。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/pfb_ctrl_pkg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/pfb_ctrl_pkg.vhd) | HDL 源码 | 提供 PFB 控制逻辑复用的 VHDL 声明，供控制层编译时引用。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/pfb_framing.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/pfb_framing.vhd) | HDL 源码 | 为多相 FIR 的输入组织有效拍与帧边界。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/pfb_reorder.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/pfb_reorder.sv) | HDL 源码 | 按通道位置重排多相滤波或变换数据，为交换级准备正确的拍内顺序。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/pfb_swap.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/pfb_swap.sv) | HDL 源码 | 控制帧分段的缓存与交换，配合 pfb_reorder 调整数据先后顺序。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/pfb_switch.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/pfb_switch.v) | HDL 源码 | 串接 pfb_reorder 与 pfb_swap，将路内排列及跨拍交换合并。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/pimod_pfb.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/pimod_pfb.vhd) | HDL 源码 | 按帧控制奇数频点上的交替符号，完成多相滤波所需的 π 相位调制。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/tb/tb.sv) | HDL 源码 | axis_pfba_pr_4x256_v1 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/src/zn_nb.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/src/zn_nb.vhd) | HDL 源码 | 多级移位寄存器，提供固定拍数的数据延迟。 |
| [`firmware/ip/axis_pfba_pr_4x256_v1/xgui/axis_pfba_pr_4x256_v1_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfba_pr_4x256_v1/xgui/axis_pfba_pr_4x256_v1_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_pfba_pr_4x256_v1_v1_0 的参数展示、校验或传递。 |

<a id="g30"></a>

### firmware/ip/axis_pfbs_pr_4x256_v1　·　74 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_pfbs_pr_4x256_v1/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/README) | README | 合成侧多相滤波器组，合并子带，与 pfba 配对用于重建实验。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_pfbs_pr_4x256_v1 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/axi_mst_0/axi_mst_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/axi_mst_0/axi_mst_0.veo) | IP 配置与模板 | 仿真 AXI 主机的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/axi_mst_0/axi_mst_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/axi_mst_0/axi_mst_0.vho) | IP 配置与模板 | 仿真 AXI 主机的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/axi_mst_0/axi_mst_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/axi_mst_0/axi_mst_0.xml) | IP 配置与模板 | 仿真 AXI 主机的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/axi_slv.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/axi_slv.vhd) | HDL 源码 | AXI-Lite 从接口，映射通道化及输出选路参数寄存器。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/axis_pfbs_pr_4x256_v1.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/axis_pfbs_pr_4x256_v1.sv) | HDL 源码 | 合成侧多相滤波器组，合并子带，与 pfba 配对用于重建实验。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/README) | README | 说明 SSR FFT 的来源、TLAST 对齐和帧内 valid 中断时丢弃样本后重同步的行为。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/framing.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/framing.vhd) | HDL 源码 | 依据帧边界对齐 SSR FFT 数据，配合有效信号处理失步与重同步。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/conv_pkg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/conv_pkg.vhd) | HDL 源码 | SSR FFT 生成代码中的类型和数值转换函数包。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/single_reg_w_init.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/single_reg_w_init.vhd) | HDL 源码 | 带初始值的单级寄存器，供 FFT 生成逻辑调用。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/srl17e.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/srl17e.vhd) | HDL 源码 | FFT 流水延迟用的 SRL17E 移位寄存器模块。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/srl33e.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/srl33e.vhd) | HDL 源码 | FFT 流水延迟用的 SRL33E 移位寄存器模块。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/ssr_8x256.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/ssr_8x256.vhd) | HDL 源码 | SSR FFT 8x256 的自动生成硬件实现，查看蝶形运算与并行流水时使用。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/ssr_8x256_entity_declarations.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/ssr_8x256_entity_declarations.vhd) | HDL 源码 | SSR FFT 8x256 的实体和接口声明，供自动生成模块关联使用。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/synth_reg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/synth_reg.vhd) | HDL 源码 | FFT 可综合寄存器延迟模块，根据参数插入流水级。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/synth_reg_reg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/synth_reg_reg.vhd) | HDL 源码 | 使用寄存器实现的 FFT 延时基础单元。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/synth_reg_w_init.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/synth_reg_w_init.vhd) | HDL 源码 | 带初始化设置的可综合寄存器延迟模块。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/xlclockdriver_rd.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssr_fft_8x256/xlclockdriver_rd.vhd) | HDL 源码 | FFT 生成逻辑的时钟与时钟使能驱动。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssrfft_8x256_sync.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/ssrfft_8x256_sync.vhd) | HDL 源码 | SSR FFT 8x256 包装层，连接变换核心与上层数据接口。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/tb.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/tb.vhd) | HDL 源码 | SSR FFT 局部仿真，观察变换结果及输出帧时序。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/tlast_gen.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fft/tlast_gen.vhd) | HDL 源码 | 按帧计数生成 AXI 流末拍标志 TLAST。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fifo/bin2gray.vhd) | HDL 源码 | 二进制计数器编码为格雷码，供 FIFO 指针跨时钟域使用。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟异步 FIFO，用于写时钟和读时钟不同的连接。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fifo/gray2bin.vhd) | HDL 源码 | 将同步后的格雷码指针还原为二进制值，供计数和状态判断。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 同步多位向量，常配合格雷码指针。独立同步各位无法保证任意总线原子更新。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/Makefile`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/Makefile) | 配置与数据 | 组织多路 FIR 核生成、复制、XCI 路径处理与临时工程清理。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/add.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/add.tcl) | 工程与约束 | 把 8 路现有 FIR 的 XCI 文件加入 Vivado 工程。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/coef/fir_0.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/coef/fir_0.coe) | 配置与数据 | 多相支路 0 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/coef/fir_1.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/coef/fir_1.coe) | 配置与数据 | 多相支路 1 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/coef/fir_2.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/coef/fir_2.coe) | 配置与数据 | 多相支路 2 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/coef/fir_3.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/coef/fir_3.coe) | 配置与数据 | 多相支路 3 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/coef/fir_4.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/coef/fir_4.coe) | 配置与数据 | 多相支路 4 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/coef/fir_5.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/coef/fir_5.coe) | 配置与数据 | 多相支路 5 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/coef/fir_6.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/coef/fir_6.coe) | 配置与数据 | 多相支路 6 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/coef/fir_7.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/coef/fir_7.coe) | 配置与数据 | 多相支路 7 的 FIR 系数，与同名 XCI 配对检查滤波响应。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir.tcl) | 工程与约束 | 批量创建和参数化 8 个 FIR Compiler 核，关联各自系数文件。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir_0.veo) | IP 配置与模板 | 多相滤波支路 0 的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir_0/fir_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir_0/fir_0.xci) | IP 配置与模板 | 多相滤波支路 0 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir_1/fir_1.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir_1/fir_1.xci) | IP 配置与模板 | 多相滤波支路 1 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir_2/fir_2.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir_2/fir_2.xci) | IP 配置与模板 | 多相滤波支路 2 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir_3/fir_3.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir_3/fir_3.xci) | IP 配置与模板 | 多相滤波支路 3 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir_4/fir_4.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir_4/fir_4.xci) | IP 配置与模板 | 多相滤波支路 4 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir_5/fir_5.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir_5/fir_5.xci) | IP 配置与模板 | 多相滤波支路 5 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir_6/fir_6.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir_6/fir_6.xci) | IP 配置与模板 | 多相滤波支路 6 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir_7/fir_7.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/fir_7/fir_7.xci) | IP 配置与模板 | 多相滤波支路 7 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/gen.pl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/gen.pl) | 其他代码 | 读取各分支系数文件并套用模板，生成交给 Vivado 的 fir.tcl。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/tcl/fir.tcl.template`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/tcl/fir.tcl.template) | 配置与数据 | 单路 FIR 核的配置模板，供 gen.pl 按分支展开。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/tcl/ipgen.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/fir/tcl/ipgen.tcl) | 工程与约束 | 创建 Vivado 临时工程，加载 fir.tcl 并生成核的实例化模板。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/firs.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/firs.sv) | HDL 源码 | 将变换后重排的频段信号送入并行 FIR，形成合成滤波输出。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/matlab/cascaded_channelizer.m`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/matlab/cascaded_channelizer.m) | 其他代码 | 串联模拟分析、选频和合成，绘制重建输出频谱。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/matlab/filter_design.m`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/matlab/filter_design.m) | 其他代码 | 设计分析窗和合成低通，检查相邻通带叠加及频谱镜像。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/matlab/gen_coeffs_multilane_synthesis.m`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/matlab/gen_coeffs_multilane_synthesis.m) | 其他代码 | 为合成端的多相重建生成各路滤波系数。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/pfb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/pfb.sv) | HDL 源码 | 按 π 调制、共轭、FFT、共轭、交换和 FIR 的顺序实现合成。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/pfb_cfg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/pfb_cfg.vhd) | HDL 源码 | 生成多相 FIR 的配置计数与帧结束信号，协调配置握手。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/pfb_conjugate.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/pfb_conjugate.sv) | HDL 源码 | 逐路保留 I、取反 Q，计算复共轭，并同步传递 valid 与 last。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/pfb_ctrl.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/pfb_ctrl.vhd) | HDL 源码 | 将分帧与配置状态机接到不同的 FIR 输入通道。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/pfb_ctrl_pkg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/pfb_ctrl_pkg.vhd) | HDL 源码 | 提供 PFB 控制逻辑复用的 VHDL 声明，供控制层编译时引用。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/pfb_framing.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/pfb_framing.vhd) | HDL 源码 | 为多相 FIR 的输入组织有效拍与帧边界。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/pfb_reorder.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/pfb_reorder.sv) | HDL 源码 | 按通道位置重排多相滤波或变换数据，为交换级准备正确的拍内顺序。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/pfb_swap.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/pfb_swap.sv) | HDL 源码 | 控制帧分段的缓存与交换，配合 pfb_reorder 调整数据先后顺序。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/pfb_switch.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/pfb_switch.v) | HDL 源码 | 串接 pfb_reorder 与 pfb_swap，将路内排列及跨拍交换合并。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/pimod_pfb.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/pimod_pfb.vhd) | HDL 源码 | 按帧控制奇数频点上的交替符号，完成多相滤波所需的 π 相位调制。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/tb/tb.sv) | HDL 源码 | axis_pfbs_pr_4x256_v1 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/tb/tb_pfb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/tb/tb_pfb.sv) | HDL 源码 | 针对 pfb 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/tb/tb_switch.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/tb/tb_switch.sv) | HDL 源码 | 针对 switch 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/src/zn_nb.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/src/zn_nb.vhd) | HDL 源码 | 多级移位寄存器，提供固定拍数的数据延迟。 |
| [`firmware/ip/axis_pfbs_pr_4x256_v1/xgui/axis_pfbs_pr_4x256_v1_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_pfbs_pr_4x256_v1/xgui/axis_pfbs_pr_4x256_v1_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_pfbs_pr_4x256_v1_v1_0 的参数展示、校验或传递。 |

<a id="g31"></a>

### firmware/ip/axis_readout_v1　·　27 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_readout_v1/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_readout_v1 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_readout_v1/src/axi_mst_0/axi_mst_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/axi_mst_0/axi_mst_0.veo) | IP 配置与模板 | 仿真 AXI 主机的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_readout_v1/src/axi_mst_0/axi_mst_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/axi_mst_0/axi_mst_0.vho) | IP 配置与模板 | 仿真 AXI 主机的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_readout_v1/src/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_readout_v1/src/axi_mst_0/axi_mst_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/axi_mst_0/axi_mst_0.xml) | IP 配置与模板 | 仿真 AXI 主机的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_readout_v1/src/axi_slv.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/axi_slv.vhd) | HDL 源码 | AXI-Lite 从接口，映射读出本振和输出选择寄存器。 |
| [`firmware/ip/axis_readout_v1/src/axis_readout_v1.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/axis_readout_v1.v) | HDL 源码 | 早期寄存器控制的下变频读出，使用 16 位频率字，具备滤波前后两个输出。 |
| [`firmware/ip/axis_readout_v1/src/ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/ctrl.sv) | HDL 源码 | 将 16 位频率增量换算为并行 DDS 的相位偏置和步进。 |
| [`firmware/ip/axis_readout_v1/src/dds_compiler_0/dds_compiler_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/dds_compiler_0/dds_compiler_0.veo) | IP 配置与模板 | DDS 数字本振的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_readout_v1/src/dds_compiler_0/dds_compiler_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/dds_compiler_0/dds_compiler_0.vho) | IP 配置与模板 | DDS 数字本振的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_readout_v1/src/dds_compiler_0/dds_compiler_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/dds_compiler_0/dds_compiler_0.xci) | IP 配置与模板 | DDS 数字本振的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_readout_v1/src/dds_compiler_0/dds_compiler_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/dds_compiler_0/dds_compiler_0.xml) | IP 配置与模板 | DDS 数字本振的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_readout_v1/src/down_conversion.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/down_conversion.v) | HDL 源码 | 并行生成 DDS 样本，与实输入相乘得到 I/Q，再按输出选择信号切换数据源。 |
| [`firmware/ip/axis_readout_v1/src/down_conversion_fir.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/down_conversion_fir.v) | HDL 源码 | 接出混频后的全速数据，并将另一支交给抽取 FIR，产生低速复数样本。 |
| [`firmware/ip/axis_readout_v1/src/fir.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/fir.coe) | 配置与数据 | 读出 FIR 的滤波系数，决定抽取前的低通响应。 |
| [`firmware/ip/axis_readout_v1/src/fir_compiler_0/fir_compiler_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/fir_compiler_0/fir_compiler_0.veo) | IP 配置与模板 | 读出抽取 FIR 的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_readout_v1/src/fir_compiler_0/fir_compiler_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/fir_compiler_0/fir_compiler_0.vho) | IP 配置与模板 | 读出抽取 FIR 的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_readout_v1/src/fir_compiler_0/fir_compiler_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/fir_compiler_0/fir_compiler_0.xci) | IP 配置与模板 | 读出抽取 FIR 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_readout_v1/src/fir_compiler_0/fir_compiler_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/fir_compiler_0/fir_compiler_0.xml) | IP 配置与模板 | 读出抽取 FIR 的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_readout_v1/src/readout_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/readout_top.v) | HDL 源码 | 将寄存器频率和输出选择送入下变频链，引出全速与滤波结果。 |
| [`firmware/ip/axis_readout_v1/src/tb/data_iq.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/tb/data_iq.txt) | 配置与数据 | 仿真使用的 I/Q 样本数据，可与对应测试平台的读写逻辑对照。 |
| [`firmware/ip/axis_readout_v1/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/tb/tb.sv) | HDL 源码 | axis_readout_v1 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_readout_v1/src/tb/tb_ctrl.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/tb/tb_ctrl.v) | HDL 源码 | 针对 ctrl 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_readout_v1/src/tb/tb_down_conversion.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/tb/tb_down_conversion.sv) | HDL 源码 | 针对 down_conversion 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_readout_v1/src/tb/tb_down_conversion_fir.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/tb/tb_down_conversion_fir.sv) | HDL 源码 | 针对 down_conversion_fir 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_readout_v1/src/tb/tb_fir.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/src/tb/tb_fir.sv) | HDL 源码 | 针对 fir 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_readout_v1/xgui/axis_readout_v1_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v1/xgui/axis_readout_v1_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_readout_v1_v1_0 的参数展示、校验或传递。 |

<a id="g32"></a>

### firmware/ip/axis_readout_v2　·　36 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_readout_v2/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_readout_v2 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_readout_v2/src/axi_mst_0/axi_mst_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/axi_mst_0/axi_mst_0.veo) | IP 配置与模板 | 仿真 AXI 主机的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_readout_v2/src/axi_mst_0/axi_mst_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/axi_mst_0/axi_mst_0.vho) | IP 配置与模板 | 仿真 AXI 主机的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_readout_v2/src/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_readout_v2/src/axi_mst_0/axi_mst_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/axi_mst_0/axi_mst_0.xml) | IP 配置与模板 | 仿真 AXI 主机的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_readout_v2/src/axi_slv.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/axi_slv.vhd) | HDL 源码 | AXI-Lite 从接口，映射读出本振和输出选择寄存器。 |
| [`firmware/ip/axis_readout_v2/src/axis_readout_v2.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/axis_readout_v2.v) | HDL 源码 | 由处理系统写寄存器设置 32 位频率和相位，输出全速与 8 倍抽取的数据。 |
| [`firmware/ip/axis_readout_v2/src/ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/ctrl.sv) | HDL 源码 | 处理寄存器写入的读出配置，按持续拍数更新并行 DDS 和输出源选择。 |
| [`firmware/ip/axis_readout_v2/src/dds_compiler_0/dds_compiler_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/dds_compiler_0/dds_compiler_0.veo) | IP 配置与模板 | DDS 数字本振的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_readout_v2/src/dds_compiler_0/dds_compiler_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/dds_compiler_0/dds_compiler_0.vho) | IP 配置与模板 | DDS 数字本振的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_readout_v2/src/dds_compiler_0/dds_compiler_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/dds_compiler_0/dds_compiler_0.xci) | IP 配置与模板 | DDS 数字本振的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_readout_v2/src/dds_compiler_0/dds_compiler_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/dds_compiler_0/dds_compiler_0.xml) | IP 配置与模板 | DDS 数字本振的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_readout_v2/src/down_conversion.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/down_conversion.v) | HDL 源码 | 并行生成 DDS 样本，与实输入相乘得到 I/Q，再按输出选择信号切换数据源。 |
| [`firmware/ip/axis_readout_v2/src/down_conversion_fir.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/down_conversion_fir.v) | HDL 源码 | 接出混频后的全速数据，并将另一支交给抽取 FIR，产生低速复数样本。 |
| [`firmware/ip/axis_readout_v2/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/fifo/bin2gray.vhd) | HDL 源码 | 二进制计数器编码为格雷码，供 FIFO 指针跨时钟域使用。 |
| [`firmware/ip/axis_readout_v2/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_readout_v2/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_readout_v2/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_readout_v2/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_readout_v2/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟异步 FIFO，用于写时钟和读时钟不同的连接。 |
| [`firmware/ip/axis_readout_v2/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/fifo/gray2bin.vhd) | HDL 源码 | 将同步后的格雷码指针还原为二进制值，供计数和状态判断。 |
| [`firmware/ip/axis_readout_v2/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_readout_v2/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 同步多位向量，常配合格雷码指针。独立同步各位无法保证任意总线原子更新。 |
| [`firmware/ip/axis_readout_v2/src/fir.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/fir.coe) | 配置与数据 | 读出 FIR 的滤波系数，决定抽取前的低通响应。 |
| [`firmware/ip/axis_readout_v2/src/fir_compiler_0.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/fir_compiler_0.v) | HDL 源码 | 读出抽取 FIR 的生成式 Verilog 包装，连接厂商 FIR 实例与工程端口。 |
| [`firmware/ip/axis_readout_v2/src/fir_compiler_0/fir_compiler_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/fir_compiler_0/fir_compiler_0.veo) | IP 配置与模板 | 读出抽取 FIR 的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_readout_v2/src/fir_compiler_0/fir_compiler_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/fir_compiler_0/fir_compiler_0.vho) | IP 配置与模板 | 读出抽取 FIR 的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_readout_v2/src/fir_compiler_0/fir_compiler_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/fir_compiler_0/fir_compiler_0.xci) | IP 配置与模板 | 读出抽取 FIR 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_readout_v2/src/fir_compiler_0/fir_compiler_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/fir_compiler_0/fir_compiler_0.xml) | IP 配置与模板 | 读出抽取 FIR 的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_readout_v2/src/readout_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/readout_top.v) | HDL 源码 | 在 WE 上升沿将频率、相位、长度和模式打包入队，并连接下变频与抽取。 |
| [`firmware/ip/axis_readout_v2/src/synchronizer_n.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/synchronizer_n.vhd) | HDL 源码 | 多级寄存器同步单比特控制量，如写使能或触发。 |
| [`firmware/ip/axis_readout_v2/src/tb/data_iq.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/tb/data_iq.txt) | 配置与数据 | 仿真使用的 I/Q 样本数据，可与对应测试平台的读写逻辑对照。 |
| [`firmware/ip/axis_readout_v2/src/tb/dout.csv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/tb/dout.csv) | 配置与数据 | 留存的仿真输出数据，用于离线检查时序和幅度。 |
| [`firmware/ip/axis_readout_v2/src/tb/dout_fs.csv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/tb/dout_fs.csv) | 配置与数据 | 留存的全速输出数据，适合与抽取结果对照。 |
| [`firmware/ip/axis_readout_v2/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/src/tb/tb.sv) | HDL 源码 | axis_readout_v2 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_readout_v2/xgui/axis_readout_v2_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v2/xgui/axis_readout_v2_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_readout_v2_v1_0 的参数展示、校验或传递。 |

<a id="g33"></a>

### firmware/ip/axis_readout_v3　·　23 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_readout_v3/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_readout_v3 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_readout_v3/src/axis_readout_v3.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/axis_readout_v3.v) | HDL 源码 | 由 tProc 定时配置，每拍 4 个实样本下变频、抽取为 1 个复样本。 |
| [`firmware/ip/axis_readout_v3/src/ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/ctrl.sv) | HDL 源码 | 从定时配置中提取频率、相位和长度，生成各并行路的 DDS 控制信号。 |
| [`firmware/ip/axis_readout_v3/src/dds_0/dds_0/dds_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/dds_0/dds_0/dds_0.xci) | IP 配置与模板 | DDS 数字本振的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_readout_v3/src/down_conversion.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/down_conversion.sv) | HDL 源码 | 执行 4 路实样本的复数混频，向抽取滤波器送入并行数据。 |
| [`firmware/ip/axis_readout_v3/src/down_conversion_fir.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/down_conversion_fir.sv) | HDL 源码 | 组合混频与 FIR 抽取，使每拍的四个实输入对应一个滤波后的 I/Q 输出。 |
| [`firmware/ip/axis_readout_v3/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/fifo/bin2gray.vhd) | HDL 源码 | 二进制计数器编码为格雷码，供 FIFO 指针跨时钟域使用。 |
| [`firmware/ip/axis_readout_v3/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_readout_v3/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_readout_v3/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_readout_v3/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_readout_v3/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟异步 FIFO，用于写时钟和读时钟不同的连接。 |
| [`firmware/ip/axis_readout_v3/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/fifo/gray2bin.vhd) | HDL 源码 | 将同步后的格雷码指针还原为二进制值，供计数和状态判断。 |
| [`firmware/ip/axis_readout_v3/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_readout_v3/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 同步多位向量，常配合格雷码指针。独立同步各位无法保证任意总线原子更新。 |
| [`firmware/ip/axis_readout_v3/src/fir_0/fir.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/fir_0/fir.coe) | 配置与数据 | 读出 FIR 的滤波系数，决定抽取前的低通响应。 |
| [`firmware/ip/axis_readout_v3/src/fir_0/fir_0.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/fir_0/fir_0.v) | HDL 源码 | 读出抽取 FIR 的生成式 Verilog 包装，连接厂商 FIR 实例与工程端口。 |
| [`firmware/ip/axis_readout_v3/src/fir_0/fir_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/fir_0/fir_0.veo) | IP 配置与模板 | 读出抽取 FIR 的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_readout_v3/src/fir_0/fir_0/fir_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/fir_0/fir_0/fir_0.xci) | IP 配置与模板 | 读出抽取 FIR 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_readout_v3/src/latency_reg.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/latency_reg.v) | HDL 源码 | 插入参数化流水延迟，使控制、使能和样本抵达后续运算级的时刻一致。 |
| [`firmware/ip/axis_readout_v3/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/tb/tb.sv) | HDL 源码 | axis_readout_v3 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_readout_v3/src/tb/tb_down_conversion.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/src/tb/tb_down_conversion.sv) | HDL 源码 | 针对 down_conversion 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_readout_v3/xgui/axis_readout_v3_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_readout_v3/xgui/axis_readout_v3_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_readout_v3_v1_0 的参数展示、校验或传递。 |

<a id="g34"></a>

### firmware/ip/axis_register_slice_nb　·　4 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_register_slice_nb/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_register_slice_nb/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_register_slice_nb 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_register_slice_nb/src/axis_register_slice_nb.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_register_slice_nb/src/axis_register_slice_nb.vhd) | HDL 源码 | 给不支持反压的连续数据流增加 N 级寄存器延时，上游 ready、下游 valid 均置高。 |
| [`firmware/ip/axis_register_slice_nb/src/tb.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_register_slice_nb/src/tb.vhd) | HDL 源码 | axis_register_slice_nb 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_register_slice_nb/xgui/axis_register_slice_nb_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_register_slice_nb/xgui/axis_register_slice_nb_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_register_slice_nb_v1_0 的参数展示、校验或传递。 |

<a id="g35"></a>

### firmware/ip/axis_reorder_iq_v1　·　4 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_reorder_iq_v1/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_reorder_iq_v1/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_reorder_iq_v1 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_reorder_iq_v1/src/axis_reorder_iq_v1.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_reorder_iq_v1/src/axis_reorder_iq_v1.sv) | HDL 源码 | 将分组排列的多路 I、Q 改成每路相邻的 Q:I 对，适配 PFB 输入。 |
| [`firmware/ip/axis_reorder_iq_v1/src/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_reorder_iq_v1/src/tb.sv) | HDL 源码 | axis_reorder_iq_v1 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_reorder_iq_v1/xgui/axis_reorder_iq_v1_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_reorder_iq_v1/xgui/axis_reorder_iq_v1_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_reorder_iq_v1_v1_0 的参数展示、校验或传递。 |

<a id="g36"></a>

### firmware/ip/axis_resampler_2x1_v1　·　5 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_resampler_2x1_v1/axis_resampler_2x1_v1_0.xcix`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_resampler_2x1_v1/axis_resampler_2x1_v1_0.xcix) | IP 配置与模板 | axis_resampler_2x1_v1_0 的 Vivado 打包核容器，内部生成产物需用相应工具查看。 |
| [`firmware/ip/axis_resampler_2x1_v1/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_resampler_2x1_v1/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_resampler_2x1_v1 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_resampler_2x1_v1/src/axis_resampler_2x1_v1.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_resampler_2x1_v1/src/axis_resampler_2x1_v1.sv) | HDL 源码 | 将输入总线的两半依次送出，通道数减半。输入有效信号必须隔拍出现。 |
| [`firmware/ip/axis_resampler_2x1_v1/src/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_resampler_2x1_v1/src/tb.sv) | HDL 源码 | axis_resampler_2x1_v1 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_resampler_2x1_v1/xgui/axis_resampler_2x1_v1_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_resampler_2x1_v1/xgui/axis_resampler_2x1_v1_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_resampler_2x1_v1_v1_0 的参数展示、校验或传递。 |

<a id="g37"></a>

### firmware/ip/axis_set_reg　·　3 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_set_reg/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_set_reg/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_set_reg 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_set_reg/src/axis_set_reg.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_set_reg/src/axis_set_reg.vhd) | HDL 源码 | 捕获有效 AXI 流字，保持至下一次写入，适合把瞬时数字命令转为持续电平。 |
| [`firmware/ip/axis_set_reg/xgui/axis_set_reg_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_set_reg/xgui/axis_set_reg_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_set_reg_v1_0 的参数展示、校验或传递。 |

<a id="g38"></a>

### firmware/ip/axis_sg_int4_v1　·　39 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_sg_int4_v1/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_sg_int4_v1 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_sg_int4_v1/src/axi_mst_0/axi_mst_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/axi_mst_0/axi_mst_0.veo) | IP 配置与模板 | 仿真 AXI 主机的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_sg_int4_v1/src/axi_mst_0/axi_mst_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/axi_mst_0/axi_mst_0.vho) | IP 配置与模板 | 仿真 AXI 主机的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_sg_int4_v1/src/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_sg_int4_v1/src/axi_mst_0/axi_mst_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/axi_mst_0/axi_mst_0.xml) | IP 配置与模板 | 仿真 AXI 主机的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_sg_int4_v1/src/axi_slv.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/axi_slv.vhd) | HDL 源码 | AXI-Lite 从接口，映射包络写入起址与使能寄存器。 |
| [`firmware/ip/axis_sg_int4_v1/src/axis_sg_int4_v1.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/axis_sg_int4_v1.v) | HDL 源码 | 4 倍插值包络发生器，使用 16 位频率和相位字，输出复数供 RFDC 上变频。 |
| [`firmware/ip/axis_sg_int4_v1/src/bram.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/bram.v) | HDL 源码 | 双端口包络存储，用于将波形装载和按地址回放分开。 |
| [`firmware/ip/axis_sg_int4_v1/src/ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/ctrl.sv) | HDL 源码 | 从队列取出 16 位频率和相位字，生成并行相位、包络地址、增益与输出使能。 |
| [`firmware/ip/axis_sg_int4_v1/src/data_writer.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/data_writer.vhd) | HDL 源码 | 从指定起址连续写低采样率的复包络表，供插值 FIR 使用。 |
| [`firmware/ip/axis_sg_int4_v1/src/dds_compiler_0/dds_compiler_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/dds_compiler_0/dds_compiler_0.veo) | IP 配置与模板 | DDS 数字本振的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_sg_int4_v1/src/dds_compiler_0/dds_compiler_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/dds_compiler_0/dds_compiler_0.vho) | IP 配置与模板 | DDS 数字本振的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_sg_int4_v1/src/dds_compiler_0/dds_compiler_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/dds_compiler_0/dds_compiler_0.xci) | IP 配置与模板 | DDS 数字本振的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_sg_int4_v1/src/dds_compiler_0/dds_compiler_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/dds_compiler_0/dds_compiler_0.xml) | IP 配置与模板 | DDS 数字本振的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_sg_int4_v1/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/fifo/bin2gray.vhd) | HDL 源码 | 二进制计数器编码为格雷码，供 FIFO 指针跨时钟域使用。 |
| [`firmware/ip/axis_sg_int4_v1/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_sg_int4_v1/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_sg_int4_v1/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_sg_int4_v1/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_sg_int4_v1/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟异步 FIFO，用于写时钟和读时钟不同的连接。 |
| [`firmware/ip/axis_sg_int4_v1/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/fifo/gray2bin.vhd) | HDL 源码 | 将同步后的格雷码指针还原为二进制值，供计数和状态判断。 |
| [`firmware/ip/axis_sg_int4_v1/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_sg_int4_v1/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 同步多位向量，常配合格雷码指针。独立同步各位无法保证任意总线原子更新。 |
| [`firmware/ip/axis_sg_int4_v1/src/fir_0/fir_0.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/fir_0/fir_0.coe) | 配置与数据 | 4 倍插值的 FIR 滤波系数，决定包络插值响应。 |
| [`firmware/ip/axis_sg_int4_v1/src/fir_0/fir_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/fir_0/fir_0.veo) | IP 配置与模板 | 4 倍插值 FIR 的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_sg_int4_v1/src/fir_0/fir_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/fir_0/fir_0.vho) | IP 配置与模板 | 4 倍插值 FIR 的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_sg_int4_v1/src/fir_0/fir_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/fir_0/fir_0.xci) | IP 配置与模板 | 4 倍插值 FIR 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_sg_int4_v1/src/fir_0/fir_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/fir_0/fir_0.xml) | IP 配置与模板 | 4 倍插值 FIR 的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_sg_int4_v1/src/latency_reg.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/latency_reg.v) | HDL 源码 | 插入参数化流水延迟，使控制、使能和样本抵达后续运算级的时刻一致。 |
| [`firmware/ip/axis_sg_int4_v1/src/signal_gen.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/signal_gen.v) | HDL 源码 | 以 4 倍 FIR 插值展开复包络，经并行 DDS 复乘、选源、增益处理后输出 I/Q。 |
| [`firmware/ip/axis_sg_int4_v1/src/signal_gen_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/signal_gen_top.v) | HDL 源码 | 连接低速复包络 RAM、描述队列和带 4 倍插值的信号生成逻辑。 |
| [`firmware/ip/axis_sg_int4_v1/src/synchronizer_n.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/synchronizer_n.vhd) | HDL 源码 | 多级寄存器同步单比特控制量，如写使能或触发。 |
| [`firmware/ip/axis_sg_int4_v1/src/tb/gen_gauss.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/tb/gen_gauss.py) | Python | 生成高斯包络测试向量，用于仿真中的波形装载或加权。 |
| [`firmware/ip/axis_sg_int4_v1/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/tb/tb.sv) | HDL 源码 | axis_sg_int4_v1 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_sg_int4_v1/src/tb/tb_dds.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/tb/tb_dds.sv) | HDL 源码 | 针对 dds 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_sg_int4_v1/src/tb/tb_fir.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/tb/tb_fir.sv) | HDL 源码 | 针对 fir 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_sg_int4_v1/src/tb/tb_latency_reg.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/tb/tb_latency_reg.sv) | HDL 源码 | 针对 latency_reg 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_sg_int4_v1/src/tb/tb_signal_gen_top.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/src/tb/tb_signal_gen_top.sv) | HDL 源码 | 针对 signal_gen_top 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_sg_int4_v1/xgui/axis_sg_int4_v1_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v1/xgui/axis_sg_int4_v1_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_sg_int4_v1_v1_0 的参数展示、校验或传递。 |

<a id="g39"></a>

### firmware/ip/axis_sg_int4_v2　·　23 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_sg_int4_v2/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_sg_int4_v2 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_sg_int4_v2/src/axi_slv.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/axi_slv.vhd) | HDL 源码 | AXI-Lite 从接口，映射包络写入起址与使能寄存器。 |
| [`firmware/ip/axis_sg_int4_v2/src/axis_sg_int4_v2.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/axis_sg_int4_v2.v) | HDL 源码 | 4 倍插值包络发生器，频率和相位扩展为 32 位，接收 160 位描述字。 |
| [`firmware/ip/axis_sg_int4_v2/src/bram.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/bram.v) | HDL 源码 | 双端口包络存储，用于将波形装载和按地址回放分开。 |
| [`firmware/ip/axis_sg_int4_v2/src/ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/ctrl.sv) | HDL 源码 | 从队列取出 32 位频率和相位字，生成并行相位、包络地址、增益与输出使能。 |
| [`firmware/ip/axis_sg_int4_v2/src/data_writer.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/data_writer.vhd) | HDL 源码 | 从指定起址连续写低采样率的复包络表，供插值 FIR 使用。 |
| [`firmware/ip/axis_sg_int4_v2/src/dds_compiler_0/dds_compiler_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/dds_compiler_0/dds_compiler_0.xci) | IP 配置与模板 | DDS 数字本振的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_sg_int4_v2/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/fifo/bin2gray.vhd) | HDL 源码 | 二进制计数器编码为格雷码，供 FIFO 指针跨时钟域使用。 |
| [`firmware/ip/axis_sg_int4_v2/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_sg_int4_v2/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_sg_int4_v2/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_sg_int4_v2/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_sg_int4_v2/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟异步 FIFO，用于写时钟和读时钟不同的连接。 |
| [`firmware/ip/axis_sg_int4_v2/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/fifo/gray2bin.vhd) | HDL 源码 | 将同步后的格雷码指针还原为二进制值，供计数和状态判断。 |
| [`firmware/ip/axis_sg_int4_v2/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_sg_int4_v2/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 同步多位向量，常配合格雷码指针。独立同步各位无法保证任意总线原子更新。 |
| [`firmware/ip/axis_sg_int4_v2/src/fir_0/fir_0.coe`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/fir_0/fir_0.coe) | 配置与数据 | 4 倍插值的 FIR 滤波系数，决定包络插值响应。 |
| [`firmware/ip/axis_sg_int4_v2/src/fir_0/fir_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/fir_0/fir_0.xci) | IP 配置与模板 | 4 倍插值 FIR 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_sg_int4_v2/src/latency_reg.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/latency_reg.v) | HDL 源码 | 插入参数化流水延迟，使控制、使能和样本抵达后续运算级的时刻一致。 |
| [`firmware/ip/axis_sg_int4_v2/src/signal_gen.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/signal_gen.v) | HDL 源码 | 以 4 倍 FIR 插值展开复包络，经并行 DDS 复乘、选源、增益处理后输出 I/Q。 |
| [`firmware/ip/axis_sg_int4_v2/src/signal_gen_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/signal_gen_top.v) | HDL 源码 | 连接低速复包络 RAM、描述队列和带 4 倍插值的信号生成逻辑。 |
| [`firmware/ip/axis_sg_int4_v2/src/synchronizer_n.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/src/synchronizer_n.vhd) | HDL 源码 | 多级寄存器同步单比特控制量，如写使能或触发。 |
| [`firmware/ip/axis_sg_int4_v2/xgui/axis_sg_int4_v2_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_int4_v2/xgui/axis_sg_int4_v2_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_sg_int4_v2_v1_0 的参数展示、校验或传递。 |

<a id="g40"></a>

### firmware/ip/axis_sg_mixmux8_v1　·　22 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_sg_mixmux8_v1/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_sg_mixmux8_v1 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/axi_slv.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/axi_slv.v) | HDL 源码 | AXI-Lite 从接口，映射各预设音调及更新使能寄存器。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/axis_sg_mixmux8_v1.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/axis_sg_mixmux8_v1.v) | HDL 源码 | 8 音复数合成，按掩码选择预设音调，输出复数 I/Q 供 RFDC 混频。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/ctrl.sv) | HDL 源码 | 从命令队列提取音调掩码和持续拍数，控制 8 音合成的启停。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/dds_compiler_0/dds_compiler_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/dds_compiler_0/dds_compiler_0.xci) | IP 配置与模板 | DDS 数字本振的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/dds_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/dds_top.v) | HDL 源码 | 对一个预设音调生成并行 DDS 输出，供掩码选择和多音求和。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/fifo/bin2gray.vhd) | HDL 源码 | 二进制计数器编码为格雷码，供 FIFO 指针跨时钟域使用。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟异步 FIFO，用于写时钟和读时钟不同的连接。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/fifo/gray2bin.vhd) | HDL 源码 | 将同步后的格雷码指针还原为二进制值，供计数和状态判断。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 同步多位向量，常配合格雷码指针。独立同步各位无法保证任意总线原子更新。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/latency_reg.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/latency_reg.v) | HDL 源码 | 插入参数化流水延迟，使控制、使能和样本抵达后续运算级的时刻一致。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/mult_32x32.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/mult_32x32.v) | HDL 源码 | 32 位乘法流水线，计算时间计数与频率控制字的乘积。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/phase_ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/phase_ctrl.sv) | HDL 源码 | 把频率控制字、时基和并行路序号转换成各 DDS 的相位设置。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/sg_mux8.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/sg_mux8.v) | HDL 源码 | 根据掩码选出参与求和的音调，归并 8 个音调，按已选数目调整位宽，输出复数 I/Q。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/synchronizer_n.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/synchronizer_n.vhd) | HDL 源码 | 多级寄存器同步单比特控制量，如写使能或触发。 |
| [`firmware/ip/axis_sg_mixmux8_v1/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/src/tb/tb.sv) | HDL 源码 | axis_sg_mixmux8_v1 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_sg_mixmux8_v1/xgui/axis_sg_mixmux8_v1_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mixmux8_v1/xgui/axis_sg_mixmux8_v1_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_sg_mixmux8_v1_v1_0 的参数展示、校验或传递。 |

<a id="g41"></a>

### firmware/ip/axis_sg_mux4_v1　·　32 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_sg_mux4_v1/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_sg_mux4_v1 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_sg_mux4_v1/src/axi_mst_0/axi_mst_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/axi_mst_0/axi_mst_0.veo) | IP 配置与模板 | 仿真 AXI 主机的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_sg_mux4_v1/src/axi_mst_0/axi_mst_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/axi_mst_0/axi_mst_0.vho) | IP 配置与模板 | 仿真 AXI 主机的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_sg_mux4_v1/src/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_sg_mux4_v1/src/axi_mst_0/axi_mst_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/axi_mst_0/axi_mst_0.xml) | IP 配置与模板 | 仿真 AXI 主机的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_sg_mux4_v1/src/axi_slv.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/axi_slv.vhd) | HDL 源码 | AXI-Lite 从接口，映射各预设音调及更新使能寄存器。 |
| [`firmware/ip/axis_sg_mux4_v1/src/axis_sg_mux4.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/axis_sg_mux4.v) | HDL 源码 | 4 音复数合成，采用 16 位频率字，驱动不提供独立增益和相位参数。 |
| [`firmware/ip/axis_sg_mux4_v1/src/ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/ctrl.sv) | HDL 源码 | 从命令队列提取音调掩码和持续拍数，控制 4 音合成的启停。 |
| [`firmware/ip/axis_sg_mux4_v1/src/dds_compiler_0/dds_compiler_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/dds_compiler_0/dds_compiler_0.veo) | IP 配置与模板 | DDS 数字本振的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_sg_mux4_v1/src/dds_compiler_0/dds_compiler_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/dds_compiler_0/dds_compiler_0.vho) | IP 配置与模板 | DDS 数字本振的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_sg_mux4_v1/src/dds_compiler_0/dds_compiler_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/dds_compiler_0/dds_compiler_0.xci) | IP 配置与模板 | DDS 数字本振的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_sg_mux4_v1/src/dds_compiler_0/dds_compiler_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/dds_compiler_0/dds_compiler_0.xml) | IP 配置与模板 | DDS 数字本振的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_sg_mux4_v1/src/dds_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/dds_top.v) | HDL 源码 | 对一个预设音调生成并行 DDS 输出，供掩码选择和多音求和。 |
| [`firmware/ip/axis_sg_mux4_v1/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/fifo/bin2gray.vhd) | HDL 源码 | 二进制计数器编码为格雷码，供 FIFO 指针跨时钟域使用。 |
| [`firmware/ip/axis_sg_mux4_v1/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_sg_mux4_v1/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_sg_mux4_v1/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_sg_mux4_v1/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_sg_mux4_v1/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟异步 FIFO，用于写时钟和读时钟不同的连接。 |
| [`firmware/ip/axis_sg_mux4_v1/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/fifo/gray2bin.vhd) | HDL 源码 | 将同步后的格雷码指针还原为二进制值，供计数和状态判断。 |
| [`firmware/ip/axis_sg_mux4_v1/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_sg_mux4_v1/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 同步多位向量，常配合格雷码指针。独立同步各位无法保证任意总线原子更新。 |
| [`firmware/ip/axis_sg_mux4_v1/src/latency_reg.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/latency_reg.v) | HDL 源码 | 插入参数化流水延迟，使控制、使能和样本抵达后续运算级的时刻一致。 |
| [`firmware/ip/axis_sg_mux4_v1/src/phase_ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/phase_ctrl.sv) | HDL 源码 | 把频率控制字、时基和并行路序号转换成各 DDS 的相位设置。 |
| [`firmware/ip/axis_sg_mux4_v1/src/sg_mux4.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/sg_mux4.v) | HDL 源码 | 根据掩码选出参与求和的音调，归并 4 个音调，按已选数目调整位宽，输出复数 I/Q。 |
| [`firmware/ip/axis_sg_mux4_v1/src/synchronizer_n.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/synchronizer_n.vhd) | HDL 源码 | 多级寄存器同步单比特控制量，如写使能或触发。 |
| [`firmware/ip/axis_sg_mux4_v1/src/tb/dout.csv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/tb/dout.csv) | 配置与数据 | 留存的仿真输出数据，用于离线检查时序和幅度。 |
| [`firmware/ip/axis_sg_mux4_v1/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/tb/tb.sv) | HDL 源码 | axis_sg_mux4_v1 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_sg_mux4_v1/src/tb/tb_ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/tb/tb_ctrl.sv) | HDL 源码 | 针对 ctrl 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_sg_mux4_v1/src/tb/tb_dds_top.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/tb/tb_dds_top.sv) | HDL 源码 | 针对 dds_top 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_sg_mux4_v1/src/tb/tb_sg_mux4.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/src/tb/tb_sg_mux4.sv) | HDL 源码 | 针对 sg_mux4 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_sg_mux4_v1/xgui/axis_sg_mux4_v1_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v1/xgui/axis_sg_mux4_v1_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_sg_mux4_v1_v1_0 的参数展示、校验或传递。 |

<a id="g42"></a>

### firmware/ip/axis_sg_mux4_v2　·　29 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_sg_mux4_v2/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_sg_mux4_v2 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_sg_mux4_v2/src/axi_mst_0/axi_mst_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/axi_mst_0/axi_mst_0.veo) | IP 配置与模板 | 仿真 AXI 主机的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_sg_mux4_v2/src/axi_mst_0/axi_mst_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/axi_mst_0/axi_mst_0.vho) | IP 配置与模板 | 仿真 AXI 主机的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_sg_mux4_v2/src/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_sg_mux4_v2/src/axi_mst_0/axi_mst_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/axi_mst_0/axi_mst_0.xml) | IP 配置与模板 | 仿真 AXI 主机的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_sg_mux4_v2/src/axi_slv.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/axi_slv.vhd) | HDL 源码 | AXI-Lite 从接口，映射各预设音调及更新使能寄存器。 |
| [`firmware/ip/axis_sg_mux4_v2/src/axis_sg_mux4.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/axis_sg_mux4.v) | HDL 源码 | 4 音复数合成，采用 32 位频率字、独立增益，配合 DAC 数字混频器。 |
| [`firmware/ip/axis_sg_mux4_v2/src/ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/ctrl.sv) | HDL 源码 | 从命令队列提取音调掩码和持续拍数，控制 4 音合成的启停。 |
| [`firmware/ip/axis_sg_mux4_v2/src/dds_compiler_0/dds_compiler_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/dds_compiler_0/dds_compiler_0.veo) | IP 配置与模板 | DDS 数字本振的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_sg_mux4_v2/src/dds_compiler_0/dds_compiler_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/dds_compiler_0/dds_compiler_0.vho) | IP 配置与模板 | DDS 数字本振的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_sg_mux4_v2/src/dds_compiler_0/dds_compiler_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/dds_compiler_0/dds_compiler_0.xci) | IP 配置与模板 | DDS 数字本振的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_sg_mux4_v2/src/dds_compiler_0/dds_compiler_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/dds_compiler_0/dds_compiler_0.xml) | IP 配置与模板 | DDS 数字本振的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_sg_mux4_v2/src/dds_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/dds_top.v) | HDL 源码 | 对一个预设音调生成并行 DDS 输出，供掩码选择和多音求和。 |
| [`firmware/ip/axis_sg_mux4_v2/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/fifo/bin2gray.vhd) | HDL 源码 | 二进制计数器编码为格雷码，供 FIFO 指针跨时钟域使用。 |
| [`firmware/ip/axis_sg_mux4_v2/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_sg_mux4_v2/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_sg_mux4_v2/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_sg_mux4_v2/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_sg_mux4_v2/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟异步 FIFO，用于写时钟和读时钟不同的连接。 |
| [`firmware/ip/axis_sg_mux4_v2/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/fifo/gray2bin.vhd) | HDL 源码 | 将同步后的格雷码指针还原为二进制值，供计数和状态判断。 |
| [`firmware/ip/axis_sg_mux4_v2/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_sg_mux4_v2/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 同步多位向量，常配合格雷码指针。独立同步各位无法保证任意总线原子更新。 |
| [`firmware/ip/axis_sg_mux4_v2/src/latency_reg.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/latency_reg.v) | HDL 源码 | 插入参数化流水延迟，使控制、使能和样本抵达后续运算级的时刻一致。 |
| [`firmware/ip/axis_sg_mux4_v2/src/phase_ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/phase_ctrl.sv) | HDL 源码 | 把频率控制字、时基和并行路序号转换成各 DDS 的相位设置。 |
| [`firmware/ip/axis_sg_mux4_v2/src/sg_mux4.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/sg_mux4.v) | HDL 源码 | 根据掩码选出参与求和的音调，归并 4 个音调，按已选数目调整位宽，输出复数 I/Q。 |
| [`firmware/ip/axis_sg_mux4_v2/src/synchronizer_n.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/synchronizer_n.vhd) | HDL 源码 | 多级寄存器同步单比特控制量，如写使能或触发。 |
| [`firmware/ip/axis_sg_mux4_v2/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/src/tb/tb.sv) | HDL 源码 | axis_sg_mux4_v2 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_sg_mux4_v2/xgui/axis_sg_mux4_v1_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/xgui/axis_sg_mux4_v1_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_sg_mux4_v1_v1_0 的参数展示、校验或传递。 |
| [`firmware/ip/axis_sg_mux4_v2/xgui/axis_sg_mux4_v2_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v2/xgui/axis_sg_mux4_v2_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_sg_mux4_v2_v1_0 的参数展示、校验或传递。 |

<a id="g43"></a>

### firmware/ip/axis_sg_mux4_v3　·　22 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_sg_mux4_v3/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_sg_mux4_v3 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_sg_mux4_v3/src/axi_mst_0.xcix`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/axi_mst_0.xcix) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 打包核容器，内部生成产物需用相应工具查看。 |
| [`firmware/ip/axis_sg_mux4_v3/src/axi_slv.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/axi_slv.vhd) | HDL 源码 | AXI-Lite 从接口，映射各预设音调及更新使能寄存器。 |
| [`firmware/ip/axis_sg_mux4_v3/src/axis_sg_mux4_v3.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/axis_sg_mux4_v3.v) | HDL 源码 | 4 音实数合成，采用 32 位频率字、独立增益，驱动标记为无 DAC 混频器。 |
| [`firmware/ip/axis_sg_mux4_v3/src/ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/ctrl.sv) | HDL 源码 | 从命令队列提取音调掩码和持续拍数，控制 4 音合成的启停。 |
| [`firmware/ip/axis_sg_mux4_v3/src/dds_compiler_0/dds_compiler_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/dds_compiler_0/dds_compiler_0.xci) | IP 配置与模板 | DDS 数字本振的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_sg_mux4_v3/src/dds_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/dds_top.v) | HDL 源码 | 对一个预设音调生成并行 DDS 输出，供掩码选择和多音求和。 |
| [`firmware/ip/axis_sg_mux4_v3/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/fifo/bin2gray.vhd) | HDL 源码 | 二进制计数器编码为格雷码，供 FIFO 指针跨时钟域使用。 |
| [`firmware/ip/axis_sg_mux4_v3/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_sg_mux4_v3/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_sg_mux4_v3/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_sg_mux4_v3/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_sg_mux4_v3/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟异步 FIFO，用于写时钟和读时钟不同的连接。 |
| [`firmware/ip/axis_sg_mux4_v3/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/fifo/gray2bin.vhd) | HDL 源码 | 将同步后的格雷码指针还原为二进制值，供计数和状态判断。 |
| [`firmware/ip/axis_sg_mux4_v3/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_sg_mux4_v3/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 同步多位向量，常配合格雷码指针。独立同步各位无法保证任意总线原子更新。 |
| [`firmware/ip/axis_sg_mux4_v3/src/latency_reg.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/latency_reg.v) | HDL 源码 | 插入参数化流水延迟，使控制、使能和样本抵达后续运算级的时刻一致。 |
| [`firmware/ip/axis_sg_mux4_v3/src/phase_ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/phase_ctrl.sv) | HDL 源码 | 把频率控制字、时基和并行路序号转换成各 DDS 的相位设置。 |
| [`firmware/ip/axis_sg_mux4_v3/src/sg_mux4.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/sg_mux4.v) | HDL 源码 | 根据掩码选出参与求和的音调，归并 4 个音调，按已选数目调整位宽，输出实样本。 |
| [`firmware/ip/axis_sg_mux4_v3/src/synchronizer_n.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/synchronizer_n.vhd) | HDL 源码 | 多级寄存器同步单比特控制量，如写使能或触发。 |
| [`firmware/ip/axis_sg_mux4_v3/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/src/tb/tb.sv) | HDL 源码 | axis_sg_mux4_v3 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_sg_mux4_v3/xgui/axis_sg_mux4_v3_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux4_v3/xgui/axis_sg_mux4_v3_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_sg_mux4_v3_v1_0 的参数展示、校验或传递。 |

<a id="g44"></a>

### firmware/ip/axis_sg_mux8_v1　·　26 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_sg_mux8_v1/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_sg_mux8_v1 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_sg_mux8_v1/src/axi_mst_0.xcix`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/axi_mst_0.xcix) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 打包核容器，内部生成产物需用相应工具查看。 |
| [`firmware/ip/axis_sg_mux8_v1/src/axi_slv.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/axi_slv.v) | HDL 源码 | AXI-Lite 从接口，映射各预设音调及更新使能寄存器。 |
| [`firmware/ip/axis_sg_mux8_v1/src/axis_sg_mux8_v1.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/axis_sg_mux8_v1.v) | HDL 源码 | 8 音实数合成，频率、相位、增益分别预设，定时命令只需选择掩码与持续时间。 |
| [`firmware/ip/axis_sg_mux8_v1/src/ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/ctrl.sv) | HDL 源码 | 从命令队列提取音调掩码和持续拍数，控制 8 音合成的启停。 |
| [`firmware/ip/axis_sg_mux8_v1/src/dds_compiler_0/dds_compiler_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/dds_compiler_0/dds_compiler_0.xci) | IP 配置与模板 | DDS 数字本振的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_sg_mux8_v1/src/dds_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/dds_top.v) | HDL 源码 | 对一个预设音调生成并行 DDS 输出，供掩码选择和多音求和。 |
| [`firmware/ip/axis_sg_mux8_v1/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/fifo/bin2gray.vhd) | HDL 源码 | 二进制计数器编码为格雷码，供 FIFO 指针跨时钟域使用。 |
| [`firmware/ip/axis_sg_mux8_v1/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_sg_mux8_v1/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_sg_mux8_v1/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_sg_mux8_v1/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_sg_mux8_v1/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟异步 FIFO，用于写时钟和读时钟不同的连接。 |
| [`firmware/ip/axis_sg_mux8_v1/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/fifo/gray2bin.vhd) | HDL 源码 | 将同步后的格雷码指针还原为二进制值，供计数和状态判断。 |
| [`firmware/ip/axis_sg_mux8_v1/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_sg_mux8_v1/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 同步多位向量，常配合格雷码指针。独立同步各位无法保证任意总线原子更新。 |
| [`firmware/ip/axis_sg_mux8_v1/src/latency_reg.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/latency_reg.v) | HDL 源码 | 插入参数化流水延迟，使控制、使能和样本抵达后续运算级的时刻一致。 |
| [`firmware/ip/axis_sg_mux8_v1/src/mult_32x32.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/mult_32x32.v) | HDL 源码 | 32 位乘法流水线，计算时间计数与频率控制字的乘积。 |
| [`firmware/ip/axis_sg_mux8_v1/src/phase_ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/phase_ctrl.sv) | HDL 源码 | 把频率控制字、时基和并行路序号转换成各 DDS 的相位设置。 |
| [`firmware/ip/axis_sg_mux8_v1/src/sg_mux8.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/sg_mux8.v) | HDL 源码 | 根据掩码选出参与求和的音调，归并 8 个音调，按已选数目调整位宽，输出实样本。 |
| [`firmware/ip/axis_sg_mux8_v1/src/synchronizer_n.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/synchronizer_n.vhd) | HDL 源码 | 多级寄存器同步单比特控制量，如写使能或触发。 |
| [`firmware/ip/axis_sg_mux8_v1/src/synth/xdcs/top_sg_mux8.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/synth/xdcs/top_sg_mux8.xdc) | 工程与约束 | top_sg_mux8 的约束，核对实现和时序设置时查阅。 |
| [`firmware/ip/axis_sg_mux8_v1/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/tb/tb.sv) | HDL 源码 | axis_sg_mux8_v1 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_sg_mux8_v1/src/tb/tb_dds.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/tb/tb_dds.sv) | HDL 源码 | 针对 dds 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_sg_mux8_v1/src/tb/tb_dds_top.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/src/tb/tb_dds_top.sv) | HDL 源码 | 针对 dds_top 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_sg_mux8_v1/xgui/axis_sg_mux8_v1_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_sg_mux8_v1/xgui/axis_sg_mux8_v1_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_sg_mux8_v1_v1_0 的参数展示、校验或传递。 |

<a id="g45"></a>

### firmware/ip/axis_signal_gen_v4　·　38 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_signal_gen_v4/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_signal_gen_v4 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_signal_gen_v4/src/axi_mst_0/axi_mst_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/axi_mst_0/axi_mst_0.veo) | IP 配置与模板 | 仿真 AXI 主机的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_signal_gen_v4/src/axi_mst_0/axi_mst_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/axi_mst_0/axi_mst_0.vho) | IP 配置与模板 | 仿真 AXI 主机的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_signal_gen_v4/src/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_signal_gen_v4/src/axi_mst_0/axi_mst_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/axi_mst_0/axi_mst_0.xml) | IP 配置与模板 | 仿真 AXI 主机的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_signal_gen_v4/src/axi_slv.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/axi_slv.vhd) | HDL 源码 | AXI-Lite 从接口，映射包络写入起址与使能寄存器。 |
| [`firmware/ip/axis_signal_gen_v4/src/axis_signal_gen_v4.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/axis_signal_gen_v4.v) | HDL 源码 | 全速任意波形发生器，计算复乘的实部与虚部，最终向 DAC 送实样本。 |
| [`firmware/ip/axis_signal_gen_v4/src/bram.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/bram.v) | HDL 源码 | 双端口包络存储，用于将波形装载和按地址回放分开。 |
| [`firmware/ip/axis_signal_gen_v4/src/ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/ctrl.sv) | HDL 源码 | 从队列取出 32 位频率和相位字，生成并行相位、包络地址、增益与输出使能。 |
| [`firmware/ip/axis_signal_gen_v4/src/data_writer.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/data_writer.vhd) | HDL 源码 | 按地址低位选并行存储单元，高位选行，将顺序输入的包络分路写入。 |
| [`firmware/ip/axis_signal_gen_v4/src/dds_compiler_0/dds_compiler_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/dds_compiler_0/dds_compiler_0.veo) | IP 配置与模板 | DDS 数字本振的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_signal_gen_v4/src/dds_compiler_0/dds_compiler_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/dds_compiler_0/dds_compiler_0.vho) | IP 配置与模板 | DDS 数字本振的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_signal_gen_v4/src/dds_compiler_0/dds_compiler_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/dds_compiler_0/dds_compiler_0.xci) | IP 配置与模板 | DDS 数字本振的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_signal_gen_v4/src/dds_compiler_0/dds_compiler_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/dds_compiler_0/dds_compiler_0.xml) | IP 配置与模板 | DDS 数字本振的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_signal_gen_v4/src/dither.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/dither.v) | HDL 源码 | 把移位衰减的随机数叠加在信号上再量化。是否接入主链需看上层实例。 |
| [`firmware/ip/axis_signal_gen_v4/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/fifo/bin2gray.vhd) | HDL 源码 | 二进制计数器编码为格雷码，供 FIFO 指针跨时钟域使用。 |
| [`firmware/ip/axis_signal_gen_v4/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_signal_gen_v4/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_signal_gen_v4/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_signal_gen_v4/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_signal_gen_v4/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟异步 FIFO，用于写时钟和读时钟不同的连接。 |
| [`firmware/ip/axis_signal_gen_v4/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/fifo/gray2bin.vhd) | HDL 源码 | 将同步后的格雷码指针还原为二进制值，供计数和状态判断。 |
| [`firmware/ip/axis_signal_gen_v4/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_signal_gen_v4/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 同步多位向量，常配合格雷码指针。独立同步各位无法保证任意总线原子更新。 |
| [`firmware/ip/axis_signal_gen_v4/src/random_gen.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/random_gen.v) | HDL 源码 | 生成供 dither 使用的伪随机数序列。 |
| [`firmware/ip/axis_signal_gen_v4/src/signal_gen.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/signal_gen.v) | HDL 源码 | 完成 DDS、复包络的复乘与选源，再处理增益、量化及末值。 |
| [`firmware/ip/axis_signal_gen_v4/src/signal_gen_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/signal_gen_top.v) | HDL 源码 | 管理包络写入、并行双端口存储与命令 FIFO，向运算核心提供回放数据。 |
| [`firmware/ip/axis_signal_gen_v4/src/synchronizer_n.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/synchronizer_n.vhd) | HDL 源码 | 多级寄存器同步单比特控制量，如写使能或触发。 |
| [`firmware/ip/axis_signal_gen_v4/src/tb/gauss.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/tb/gauss.txt) | 配置与数据 | 高斯波形测试数据，配合仿真激励检查幅度或权重。 |
| [`firmware/ip/axis_signal_gen_v4/src/tb/gen_gauss.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/tb/gen_gauss.py) | Python | 生成高斯包络测试向量，用于仿真中的波形装载或加权。 |
| [`firmware/ip/axis_signal_gen_v4/src/tb/gen_ramp.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/tb/gen_ramp.py) | Python | 生成斜坡测试向量，便于检查样本次序与地址递增。 |
| [`firmware/ip/axis_signal_gen_v4/src/tb/ramp.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/tb/ramp.txt) | 配置与数据 | 斜坡波形测试数据，可用来检查并行通道的样本顺序。 |
| [`firmware/ip/axis_signal_gen_v4/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/tb/tb.sv) | HDL 源码 | axis_signal_gen_v4 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_signal_gen_v4/src/tb/tb_ctrl.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/tb/tb_ctrl.v) | HDL 源码 | 针对 ctrl 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_signal_gen_v4/src/tb/tb_dds.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/tb/tb_dds.v) | HDL 源码 | 针对 dds 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_signal_gen_v4/src/tb/tb_signal_gen.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/tb/tb_signal_gen.sv) | HDL 源码 | 针对 signal_gen 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_signal_gen_v4/src/tb/tb_signal_gen_top.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/src/tb/tb_signal_gen_top.sv) | HDL 源码 | 针对 signal_gen_top 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_signal_gen_v4/xgui/axis_signal_gen_v4_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v4/xgui/axis_signal_gen_v4_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_signal_gen_v4_v1_0 的参数展示、校验或传递。 |

<a id="g46"></a>

### firmware/ip/axis_signal_gen_v5　·　37 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_signal_gen_v5/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/README) | README | 概括 32 位频率和相位字，以及删除复乘中未使用虚部计算的设计。 |
| [`firmware/ip/axis_signal_gen_v5/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_signal_gen_v5 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_signal_gen_v5/src/axi_mst_0/axi_mst_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/axi_mst_0/axi_mst_0.veo) | IP 配置与模板 | 仿真 AXI 主机的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_signal_gen_v5/src/axi_mst_0/axi_mst_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/axi_mst_0/axi_mst_0.vho) | IP 配置与模板 | 仿真 AXI 主机的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_signal_gen_v5/src/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_signal_gen_v5/src/axi_mst_0/axi_mst_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/axi_mst_0/axi_mst_0.xml) | IP 配置与模板 | 仿真 AXI 主机的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_signal_gen_v5/src/axi_slv.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/axi_slv.vhd) | HDL 源码 | AXI-Lite 从接口，映射包络写入起址与使能寄存器。 |
| [`firmware/ip/axis_signal_gen_v5/src/axis_signal_gen_v5.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/axis_signal_gen_v5.v) | HDL 源码 | 全速任意波形发生器，省去复乘中未使用的虚部结果运算。 |
| [`firmware/ip/axis_signal_gen_v5/src/bram.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/bram.v) | HDL 源码 | 双端口包络存储，用于将波形装载和按地址回放分开。 |
| [`firmware/ip/axis_signal_gen_v5/src/ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/ctrl.sv) | HDL 源码 | 从队列取出 32 位频率和相位字，生成并行相位、包络地址、增益与输出使能。 |
| [`firmware/ip/axis_signal_gen_v5/src/data_writer.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/data_writer.vhd) | HDL 源码 | 按地址低位选并行存储单元，高位选行，将顺序输入的包络分路写入。 |
| [`firmware/ip/axis_signal_gen_v5/src/dds_compiler_0/dds_compiler_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/dds_compiler_0/dds_compiler_0.veo) | IP 配置与模板 | DDS 数字本振的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_signal_gen_v5/src/dds_compiler_0/dds_compiler_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/dds_compiler_0/dds_compiler_0.vho) | IP 配置与模板 | DDS 数字本振的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_signal_gen_v5/src/dds_compiler_0/dds_compiler_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/dds_compiler_0/dds_compiler_0.xci) | IP 配置与模板 | DDS 数字本振的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_signal_gen_v5/src/dds_compiler_0/dds_compiler_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/dds_compiler_0/dds_compiler_0.xml) | IP 配置与模板 | DDS 数字本振的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_signal_gen_v5/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/fifo/bin2gray.vhd) | HDL 源码 | 二进制计数器编码为格雷码，供 FIFO 指针跨时钟域使用。 |
| [`firmware/ip/axis_signal_gen_v5/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_signal_gen_v5/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_signal_gen_v5/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_signal_gen_v5/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_signal_gen_v5/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟异步 FIFO，用于写时钟和读时钟不同的连接。 |
| [`firmware/ip/axis_signal_gen_v5/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/fifo/gray2bin.vhd) | HDL 源码 | 将同步后的格雷码指针还原为二进制值，供计数和状态判断。 |
| [`firmware/ip/axis_signal_gen_v5/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_signal_gen_v5/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 同步多位向量，常配合格雷码指针。独立同步各位无法保证任意总线原子更新。 |
| [`firmware/ip/axis_signal_gen_v5/src/latency_reg.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/latency_reg.v) | HDL 源码 | 插入参数化流水延迟，使控制、使能和样本抵达后续运算级的时刻一致。 |
| [`firmware/ip/axis_signal_gen_v5/src/signal_gen.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/signal_gen.v) | HDL 源码 | 只计算包络与 DDS 复乘的实部，随后切换数据源、调增益并输出。 |
| [`firmware/ip/axis_signal_gen_v5/src/signal_gen_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/signal_gen_top.v) | HDL 源码 | 管理包络写入、并行双端口存储与命令 FIFO，向运算核心提供回放数据。 |
| [`firmware/ip/axis_signal_gen_v5/src/synchronizer_n.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/synchronizer_n.vhd) | HDL 源码 | 多级寄存器同步单比特控制量，如写使能或触发。 |
| [`firmware/ip/axis_signal_gen_v5/src/tb/dout.csv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/tb/dout.csv) | 配置与数据 | 留存的仿真输出数据，用于离线检查时序和幅度。 |
| [`firmware/ip/axis_signal_gen_v5/src/tb/gauss.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/tb/gauss.txt) | 配置与数据 | 高斯波形测试数据，配合仿真激励检查幅度或权重。 |
| [`firmware/ip/axis_signal_gen_v5/src/tb/gen_gauss.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/tb/gen_gauss.py) | Python | 生成高斯包络测试向量，用于仿真中的波形装载或加权。 |
| [`firmware/ip/axis_signal_gen_v5/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/tb/tb.sv) | HDL 源码 | axis_signal_gen_v5 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_signal_gen_v5/src/tb/tb_ctrl.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/tb/tb_ctrl.v) | HDL 源码 | 针对 ctrl 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_signal_gen_v5/src/tb/tb_dds.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/tb/tb_dds.v) | HDL 源码 | 针对 dds 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_signal_gen_v5/src/tb/tb_signal_gen.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/tb/tb_signal_gen.sv) | HDL 源码 | 针对 signal_gen 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_signal_gen_v5/src/tb/tb_signal_gen_top.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/src/tb/tb_signal_gen_top.sv) | HDL 源码 | 针对 signal_gen_top 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_signal_gen_v5/xgui/axis_signal_gen_v5_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v5/xgui/axis_signal_gen_v5_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_signal_gen_v5_v1_0 的参数展示、校验或传递。 |

<a id="g47"></a>

### firmware/ip/axis_signal_gen_v6　·　28 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_signal_gen_v6/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/README) | README | 概括 32 位相位和频率字、仅保留复乘实部、相干与复位控制，以及最后一点保持修正。 |
| [`firmware/ip/axis_signal_gen_v6/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_signal_gen_v6 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_signal_gen_v6/src/axi_slv_sg_v6.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/axi_slv_sg_v6.vhd) | HDL 源码 | AXI-Lite 从接口，映射包络写入起址与使能寄存器。 |
| [`firmware/ip/axis_signal_gen_v6/src/axis_signal_gen_v6.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/axis_signal_gen_v6.v) | HDL 源码 | 全速任意波形发生器。包络和描述字从两条输入进入，支持相位重置及编译时选择 DDS 和包络类型。 |
| [`firmware/ip/axis_signal_gen_v6/src/ctrl_sg_v6.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/ctrl_sg_v6.sv) | HDL 源码 | 解码 160 位描述，管理 READ_ST/CNT_ST、样本计数、分路相位、地址、增益和使能。 |
| [`firmware/ip/axis_signal_gen_v6/src/data_writer.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/data_writer.vhd) | HDL 源码 | 按地址低位选并行存储单元，高位选行，将顺序输入的包络分路写入。 |
| [`firmware/ip/axis_signal_gen_v6/src/dds_compiler_0/dds_compiler_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/dds_compiler_0/dds_compiler_0.veo) | IP 配置与模板 | DDS 数字本振的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_signal_gen_v6/src/dds_compiler_0/dds_compiler_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/dds_compiler_0/dds_compiler_0.vho) | IP 配置与模板 | DDS 数字本振的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_signal_gen_v6/src/dds_compiler_0/dds_compiler_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/dds_compiler_0/dds_compiler_0.xci) | IP 配置与模板 | DDS 数字本振的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_signal_gen_v6/src/dds_compiler_0/dds_compiler_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/dds_compiler_0/dds_compiler_0.xml) | IP 配置与模板 | DDS 数字本振的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_signal_gen_v6/src/latency_reg.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/latency_reg.v) | HDL 源码 | 插入参数化流水延迟，使控制、使能和样本抵达后续运算级的时刻一致。 |
| [`firmware/ip/axis_signal_gen_v6/src/signal_gen.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/signal_gen.v) | HDL 源码 | 根据 GEN_DDS 选择是否生成载波，将复乘实部、基带、DDS 或零送入增益和保持逻辑。 |
| [`firmware/ip/axis_signal_gen_v6/src/signal_gen_ooc.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/signal_gen_ooc.xdc) | 工程与约束 | signal_gen 的独立综合约束，核对实现和时序设置时查阅。 |
| [`firmware/ip/axis_signal_gen_v6/src/signal_gen_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/signal_gen_top.v) | HDL 源码 | 汇合 160 位命令 FIFO、分路包络写入、XPM 双端口 RAM 和播放核心。 |
| [`firmware/ip/axis_signal_gen_v6/src/signal_gen_v6.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/signal_gen_v6.xdc) | 工程与约束 | signal_gen_v6 的约束，核对实现和时序设置时查阅。 |
| [`firmware/ip/axis_signal_gen_v6/src/synchronizer_n.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/synchronizer_n.vhd) | HDL 源码 | 多级寄存器同步单比特控制量，如写使能或触发。 |
| [`firmware/ip/axis_signal_gen_v6/src/tb/axi_mst_0/axi_mst_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/tb/axi_mst_0/axi_mst_0.veo) | IP 配置与模板 | 仿真 AXI 主机的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_signal_gen_v6/src/tb/axi_mst_0/axi_mst_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/tb/axi_mst_0/axi_mst_0.vho) | IP 配置与模板 | 仿真 AXI 主机的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_signal_gen_v6/src/tb/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/tb/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_signal_gen_v6/src/tb/axi_mst_0/axi_mst_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/tb/axi_mst_0/axi_mst_0.xml) | IP 配置与模板 | 仿真 AXI 主机的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_signal_gen_v6/src/tb/axi_mst_0/axi_mst_0_ooc.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/tb/axi_mst_0/axi_mst_0_ooc.xdc) | 工程与约束 | axi_mst_0 的独立综合约束，核对实现和时序设置时查阅。 |
| [`firmware/ip/axis_signal_gen_v6/src/tb/gauss.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/tb/gauss.txt) | 配置与数据 | 高斯波形测试数据，配合仿真激励检查幅度或权重。 |
| [`firmware/ip/axis_signal_gen_v6/src/tb/gen_gauss.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/tb/gen_gauss.py) | Python | 生成高斯包络测试向量，用于仿真中的波形装载或加权。 |
| [`firmware/ip/axis_signal_gen_v6/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/tb/tb.sv) | HDL 源码 | axis_signal_gen_v6 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_signal_gen_v6/src/tb/tb_behav_waves.wcfg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/tb/tb_behav_waves.wcfg) | 配置与数据 | Vivado 仿真波形视图，保存信号分组和显示格式，波形数据需通过仿真获得。 |
| [`firmware/ip/axis_signal_gen_v6/src/tb/tb_ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/tb/tb_ctrl.sv) | HDL 源码 | 针对 ctrl 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_signal_gen_v6/src/timing.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/src/timing.xdc) | 工程与约束 | timing 的约束，核对实现和时序设置时查阅。 |
| [`firmware/ip/axis_signal_gen_v6/xgui/axis_signal_gen_v6_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_signal_gen_v6/xgui/axis_signal_gen_v6_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_signal_gen_v6_v1_0 的参数展示、校验或传递。 |

<a id="g48"></a>

### firmware/ip/axis_terminator　·　3 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_terminator/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_terminator/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_terminator 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_terminator/src/axis_terminator.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_terminator/src/axis_terminator.vhd) | HDL 源码 | AXI 流终端，用于连接无需继续传送的流端口。 |
| [`firmware/ip/axis_terminator/xgui/axis_terminator_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_terminator/xgui/axis_terminator_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_terminator_v1_0 的参数展示、校验或传递。 |

<a id="g49"></a>

### firmware/ip/axis_tmux_v1　·　6 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_tmux_v1/axis_tmux_v1_0.xcix`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tmux_v1/axis_tmux_v1_0.xcix) | IP 配置与模板 | axis_tmux_v1_0 的 Vivado 打包核容器，内部生成产物需用相应工具查看。 |
| [`firmware/ip/axis_tmux_v1/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tmux_v1/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_tmux_v1 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_tmux_v1/src/axis_tmux_v1.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tmux_v1/src/axis_tmux_v1.sv) | HDL 源码 | 利用输入字高位选择输出目的地。在多个下游间分配单个命令端口。 |
| [`firmware/ip/axis_tmux_v1/src/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tmux_v1/src/tb.sv) | HDL 源码 | axis_tmux_v1 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_tmux_v1/src/tmux.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tmux_v1/src/tmux.sv) | HDL 源码 | 解析最高 8 位目的编号，复制数据并只拉高被选出口的 valid。 |
| [`firmware/ip/axis_tmux_v1/xgui/axis_tmux_v1_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tmux_v1/xgui/axis_tmux_v1_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_tmux_v1_v1_0 的参数展示、校验或传递。 |

<a id="g50"></a>

### firmware/ip/axis_tproc64x32_x8_v1　·　52 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_tproc64x32_x8_v1/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/component.xml) | IP 配置与模板 | Vivado IP 封装清单，顶层 axis_tproc64x32_x8。检查进入综合的 HDL 与 xgui 脚本，尤其注意它选用了 VHDL 版 bram。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/alu/alu.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/alu/alu.v) | HDL 源码 | v1 ALU 顶层。根据操作码选择 math 或 bitw，输出计算结果和判零信号。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/alu/bitw.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/alu/bitw.vhd) | HDL 源码 | 位运算流水线。对两个输入执行与、或、异或、取反和左右移位，文件注释标明延迟为三拍。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/alu/math.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/alu/math.vhd) | HDL 源码 | 有符号加减和乘法支路。乘法仅取两输入各自的低半位宽，判零与运算输出延迟不同。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/axi_mst_0/axi_mst_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/axi_mst_0/axi_mst_0.veo) | IP 配置与模板 | Verilog 例化模板。AXI-Lite 主端验证 IP，模拟处理器系统的寄存器访问。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/axi_mst_0/axi_mst_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/axi_mst_0/axi_mst_0.vho) | IP 配置与模板 | VHDL 例化模板。AXI-Lite 主端验证 IP，模拟处理器系统的寄存器访问。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | Vivado IP 参数定义。AXI-Lite 主端验证 IP，模拟处理器系统的寄存器访问。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/axi_mst_0/axi_mst_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/axi_mst_0/axi_mst_0.xml) | IP 配置与模板 | 工具生成的接口和组件元数据。AXI-Lite 主端验证 IP，模拟处理器系统的寄存器访问。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/axi_slv_custom.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/axi_slv_custom.sv) | HDL 源码 | 自定义 AXI-Lite 从端，区分寄存器区与数据存储区。流传输占用内存时单次访问可返回 SLVERR。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/axis_mst_0/axis_mst_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/axis_mst_0/axis_mst_0.veo) | IP 配置与模板 | Verilog 例化模板。AXI-Stream 主端验证 IP，向被测模块提供流数据。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/axis_mst_0/axis_mst_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/axis_mst_0/axis_mst_0.vho) | IP 配置与模板 | VHDL 例化模板。AXI-Stream 主端验证 IP，向被测模块提供流数据。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/axis_mst_0/axis_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/axis_mst_0/axis_mst_0.xci) | IP 配置与模板 | Vivado IP 参数定义。AXI-Stream 主端验证 IP，向被测模块提供流数据。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/axis_mst_0/axis_mst_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/axis_mst_0/axis_mst_0.xml) | IP 配置与模板 | 工具生成的接口和组件元数据。AXI-Stream 主端验证 IP，向被测模块提供流数据。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/axis_slv_0/axis_slv_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/axis_slv_0/axis_slv_0.veo) | IP 配置与模板 | Verilog 例化模板。AXI-Stream 从端验证 IP，接收数据并产生 ready 信号。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/axis_slv_0/axis_slv_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/axis_slv_0/axis_slv_0.vho) | IP 配置与模板 | VHDL 例化模板。AXI-Stream 从端验证 IP，接收数据并产生 ready 信号。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/axis_slv_0/axis_slv_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/axis_slv_0/axis_slv_0.xci) | IP 配置与模板 | Vivado IP 参数定义。AXI-Stream 从端验证 IP，接收数据并产生 ready 信号。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/axis_slv_0/axis_slv_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/axis_slv_0/axis_slv_0.xml) | IP 配置与模板 | 工具生成的接口和组件元数据。AXI-Stream 从端验证 IP，接收数据并产生 ready 信号。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/axis_tproc64x32_x8.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/axis_tproc64x32_x8.v) | HDL 源码 | v1 总线顶层，连接启动寄存器、外部程序存储接口、双端口数据存储区和 8 路处理器输出。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/bram.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/bram.v) | HDL 源码 | 单端口 BRAM 的 Verilog 实现，带读写使能。与同目录 VHDL 实现同名，本 IP 封装选用后者。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/bram.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/bram.vhd) | HDL 源码 | 单端口 BRAM 的 VHDL 实现，深度与数据宽度可调。stack 使用这一类存储接口。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/cond.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/cond.vhd) | HDL 源码 | 两数的有符号比较器，生成大于、等于、不等于等条件标志，供 v1 条件控制使用。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/ctrl.sv) | HDL 源码 | v1 指令解码与多周期状态机。查 set、synci、waiti 等指令时，从对应状态追踪寄存器、FIFO 和 PC 使能。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/data_mem/axis_read.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/data_mem/axis_read.v) | HDL 源码 | 数据存储器读出引擎。按起始地址和长度生成 AXI-Stream 主端传输，在末字给出 TLAST。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/data_mem/axis_write.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/data_mem/axis_write.v) | HDL 源码 | 数据存储器写入引擎。接收 AXI-Stream 从端数据，按起始地址递增写入，识别末字。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/data_mem/data_mem.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/data_mem/data_mem.v) | HDL 源码 | 整合单字读写、流读和流写，将三类请求送到数据存储器同一侧端口。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/data_mem/data_mem_ctrl.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/data_mem/data_mem_ctrl.v) | HDL 源码 | 数据存储器访问仲裁器。管理流操作的启动、完成和繁忙标志，控制访问路径选择。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/data_mem/mem_rw.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/data_mem/mem_rw.v) | HDL 源码 | 单次存储器访问控制器，锁存地址与数据，执行读或写后应答。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/fifo/bin2gray.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/fifo/bin2gray.vhd) | HDL 源码 | 将二进制值转成格雷码，配合同目录双时钟 FIFO 的跨域指针逻辑阅读。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口 BRAM，提供两侧端口的读写。可对照顶层的数据存储器两侧接线。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分离写口和读口，供 FIFO 顺序缓存数据。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/fifo/fifo.vhd) | HDL 源码 | 单时钟 FIFO，维护读写位置、空满信号。v1 处理器按输出通道实例化它来存定时命令。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/fifo/fifo_axi.vhd) | HDL 源码 | 将 fifo 与 rd2axi 组合成带首字预读的队列，对外仍用 rd_en、dout、empty 等信号。未列入本 IP 封装。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/fifo/fifo_dc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/fifo/fifo_dc.vhd) | HDL 源码 | 双时钟 FIFO，利用格雷码和同步器传递读写指针。v1 主定时队列实际使用 fifo.vhd。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/fifo/gray2bin.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/fifo/gray2bin.vhd) | HDL 源码 | 将格雷码转回二进制，用于还原跨域传来的 FIFO 指针。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/fifo/rd2axi.vhd) | HDL 源码 | FIFO 读侧适配器，按等待、预读首字、连续读、保留末字四种状态产生读使能与空标志。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/fifo/synchronizer_vect.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/fifo/synchronizer_vect.vhd) | HDL 源码 | 多位同步寄存器，供 FIFO 指针等跨时钟域信号使用。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/gen_sim/gen_sim.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/gen_sim/gen_sim.sv) | HDL 源码 | 发生器简化仿真模型，从队列取长度与模式以模拟周期或单次播放，不合成真实射频波形。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/regfile/regfile.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/regfile/regfile.vhd) | HDL 源码 | 单页寄存器堆，7 个读地址和 1 个写地址，读 0 号寄存器时固定返回 0。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/regfile/regfile_8p.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/regfile/regfile_8p.vhd) | HDL 源码 | 将寄存器堆扩展成 8 页，每页 32 个编号。v1 汇编中页号和寄存器号在这里起作用。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/s_axis_read.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/s_axis_read.vhd) | HDL 源码 | 输入 AXI-Stream 锁存器，保存有效输入字供处理器读取。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/soft/compile.pl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/soft/compile.pl) | 其他代码 | 随 v1 RTL 保存的 Perl 汇编工具。解析指令、解析标签引用并生成编码，可与 Python 汇编器对照。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/soft/prog.asm`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/soft/prog.asm) | 其他代码 | v1 仿真示例，构造模式位和长度，利用 setbi 与 loopnz 循环向通道 7 发命令。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/soft/prog.asm.old`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/soft/prog.asm.old) | 配置与数据 | 备份汇编程序，含频率、增益、同步与循环等练习。当前测试默认使用 prog.bin。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/soft/prog.bin`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/soft/prog.bin) | 配置与数据 | v1 测试台用 $readmemb 读入的程序存储器初始化数据。对应指令可查同目录转储表。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/soft/prog.bin-dump`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/soft/prog.bin-dump) | 配置与数据 | 地址、十六进制机器字和 v1 汇编语句的对照表，适合逐条验证 prog.asm 编码。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/stack.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/stack.vhd) | HDL 源码 | 以 BRAM 实现的栈，提供 push、pop、空和满信号。文件定义 256 个存储位置。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/synchronizer_n.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/synchronizer_n.vhd) | HDL 源码 | 多级同步器，用于启动等控制信号进入处理器时钟域。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/tb/tb.sv) | HDL 源码 | v1 处理器系统测试台。配置 AXI 与 AXI-Stream VIP，预装 prog.bin，并接入简化发生器。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/tb/tb_alu.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/tb/tb_alu.sv) | HDL 源码 | 对 ALU 单独施加操作码与操作数的测试台，可用来观察计算延迟。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/timed_ictrl.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/timed_ictrl.vhd) | HDL 源码 | 每个输出通道的定时状态机，比较队首目标时刻与计时器，区分等待、短写、整组写和阻塞握手。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/src/tproc64x32_x8.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/src/tproc64x32_x8.v) | HDL 源码 | v1 处理器核心，汇合取指、控制、寄存器、运算与通道 FIFO。第 564 行可查看入队命令的拼接次序。 |
| [`firmware/ip/axis_tproc64x32_x8_v1/xgui/axis_tproc64x32_x8_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_tproc64x32_x8_v1/xgui/axis_tproc64x32_x8_v1_0.tcl) | 工程与约束 | v1 IP 在 Vivado 中的配置界面，管理参数输入及其向硬件模型的传递。 |

<a id="g51"></a>

### firmware/ip/axis_weighted_buffer　·　52 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/axis_weighted_buffer/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 axis_weighted_buffer 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/axis_weighted_buffer/src/avg.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/avg.sv) | HDL 源码 | 触发后按有效样本数累计 I、Q，完成后输出存储地址和写使能。 |
| [`firmware/ip/axis_weighted_buffer/src/avg_buffer.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/avg_buffer.v) | HDL 源码 | 向 avg_top 和 buffer_top 分配数据、时钟和触发，区分三条结果输出。 |
| [`firmware/ip/axis_weighted_buffer/src/avg_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/avg_top.v) | HDL 源码 | 把累加状态机、结果存储和读取逻辑连在一起，并提供即时结果端口。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/axi_mst_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/axi_mst_0.veo) | IP 配置与模板 | 仿真 AXI 主机的 Verilog 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/axi_mst_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/axi_mst_0.vho) | IP 配置与模板 | 仿真 AXI 主机的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | 仿真 AXI 主机的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/axi_mst_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/axi_mst_0.xml) | IP 配置与模板 | 仿真 AXI 主机的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/axi_mst_0_ooc.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/axi_mst_0_ooc.xdc) | 工程与约束 | axi_mst_0 的独立综合约束，核对实现和时序设置时查阅。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/doc/axi_vip_v1_1_changelog.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/doc/axi_vip_v1_1_changelog.txt) | 配置与数据 | 厂商 AXI VIP 版本变更记录。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/hdl/axi_infrastructure_v1_1_0.vh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/hdl/axi_infrastructure_v1_1_0.vh) | HDL 源码 | AXI 仿真基础设施的头文件定义。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/hdl/axi_infrastructure_v1_1_vl_rfs.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/hdl/axi_infrastructure_v1_1_vl_rfs.v) | HDL 源码 | AXI 仿真基础设施的Verilog 支持模块。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/hdl/axi_vip_v1_1_vl_rfs.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/hdl/axi_vip_v1_1_vl_rfs.sv) | HDL 源码 | 厂商 AXI VIP 的 SystemVerilog 仿真支持实现。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/hdl/axi_vip_v1_1_vlsyn_rfs.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/hdl/axi_vip_v1_1_vlsyn_rfs.sv) | HDL 源码 | 厂商 AXI VIP 的 SystemVerilog 综合支持定义。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/sim/axi_mst_0.cpp`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/sim/axi_mst_0.cpp) | 其他代码 | AXI 主机验证模型实现代码。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/sim/axi_mst_0.h`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/sim/axi_mst_0.h) | 其他代码 | AXI 主机验证模型接口声明。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/sim/axi_mst_0.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/sim/axi_mst_0.sv) | HDL 源码 | 针对仿真生成的 AXI 主机验证核包装层。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/sim/axi_mst_0_pkg.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/sim/axi_mst_0_pkg.sv) | HDL 源码 | AXI 主机验证模型使用的 SystemVerilog 包。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/sim/axi_mst_0_sc.cpp`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/sim/axi_mst_0_sc.cpp) | 其他代码 | AXI 主机的 SystemC 适配层实现代码。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/sim/axi_mst_0_sc.h`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/sim/axi_mst_0_sc.h) | 其他代码 | AXI 主机的 SystemC 适配层接口声明。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/sim/axi_mst_0_stub.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/sim/axi_mst_0_stub.sv) | HDL 源码 | AXI 主机的占位模块声明，供工具解析外部接口。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/synth/axi_mst_0.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/synth/axi_mst_0.sv) | HDL 源码 | 针对综合生成的 AXI 主机验证核包装层。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/sysc/axi_vip.cpp`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/sysc/axi_vip.cpp) | 其他代码 | AXI VIP 的 SystemC 支持层实现代码。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/sysc/axi_vip.h`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/sysc/axi_vip.h) | 其他代码 | AXI VIP 的 SystemC 支持层接口声明。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/sysc/sim_ipc_aximm_master.cpp`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/sysc/sim_ipc_aximm_master.cpp) | 其他代码 | 仿真进程间的存储器映射 AXI 主机通信模块实现代码。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/sysc/sim_ipc_aximm_master.h`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/sysc/sim_ipc_aximm_master.h) | 其他代码 | 仿真进程间的存储器映射 AXI 主机通信模块接口声明。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/sysc/sim_ipc_aximm_slave.cpp`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/sysc/sim_ipc_aximm_slave.cpp) | 其他代码 | 仿真进程间的存储器映射 AXI 从机通信模块实现代码。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_mst_0/sysc/sim_ipc_aximm_slave.h`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_mst_0/sysc/sim_ipc_aximm_slave.h) | 其他代码 | 仿真进程间的存储器映射 AXI 从机通信模块接口声明。 |
| [`firmware/ip/axis_weighted_buffer/src/axi_slv.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axi_slv.vhd) | HDL 源码 | AXI-Lite 从接口，映射触发窗、存储和读出控制寄存器。 |
| [`firmware/ip/axis_weighted_buffer/src/axis_weighted_buffer.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/axis_weighted_buffer.v) | HDL 源码 | 带复权重的双缓冲。数据先进入匹配滤波，再进入逐点存储与窗内累加两条链。 |
| [`firmware/ip/axis_weighted_buffer/src/buffer.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/buffer.sv) | HDL 源码 | 控制逐点采集窗口，只有有效输入才产生写使能并推进存储地址。 |
| [`firmware/ip/axis_weighted_buffer/src/buffer_top.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/buffer_top.v) | HDL 源码 | 把逐点采集状态机、BRAM 和读出控制连接成完整波形缓存。 |
| [`firmware/ip/axis_weighted_buffer/src/data_reader.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/data_reader.vhd) | HDL 源码 | 按配置的起始地址与长度读取 BRAM，形成带结束标志的数据流。 |
| [`firmware/ip/axis_weighted_buffer/src/data_writer.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/data_writer.vhd) | HDL 源码 | 将流入的 I/Q 权重从指定地址写入匹配滤波权重存储器。 |
| [`firmware/ip/axis_weighted_buffer/src/dsp_macro_0/dsp_macro_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/dsp_macro_0/dsp_macro_0.xci) | IP 配置与模板 | 匹配滤波 DSP 乘法器的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/axis_weighted_buffer/src/fifo/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/fifo/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/axis_weighted_buffer/src/fifo/bram_simple_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/fifo/bram_simple_dp.vhd) | HDL 源码 | 简单双端口 RAM，分别接收写地址和读地址。可与 FIFO 指针逻辑对照。 |
| [`firmware/ip/axis_weighted_buffer/src/fifo/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/fifo/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/axis_weighted_buffer/src/fifo/fifo_axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/fifo/fifo_axi.vhd) | HDL 源码 | 面向流接口的 FIFO 封装，配合读侧握手管理数据出队。 |
| [`firmware/ip/axis_weighted_buffer/src/fifo/rd2axi.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/fifo/rd2axi.vhd) | HDL 源码 | 将 FIFO 读操作转换为流接口的有效、就绪握手。 |
| [`firmware/ip/axis_weighted_buffer/src/matched_filter.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/matched_filter.vhd) | HDL 源码 | 存储复权重，使用四项乘积组合实部与虚部，并对齐触发、有效信号与滤波输出。 |
| [`firmware/ip/axis_weighted_buffer/src/outreg.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/outreg.sv) | HDL 源码 | 暂存单个 I/Q 数据，用状态机控制接收与输出握手。是否启用需检查上层实例。 |
| [`firmware/ip/axis_weighted_buffer/src/synchronizer_n.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/synchronizer_n.vhd) | HDL 源码 | 多级寄存器同步单比特控制量，如写使能或触发。 |
| [`firmware/ip/axis_weighted_buffer/src/tb/data_iq.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/tb/data_iq.txt) | 配置与数据 | 仿真使用的 I/Q 样本数据，可与对应测试平台的读写逻辑对照。 |
| [`firmware/ip/axis_weighted_buffer/src/tb/gauss.txt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/tb/gauss.txt) | 配置与数据 | 高斯波形测试数据，配合仿真激励检查幅度或权重。 |
| [`firmware/ip/axis_weighted_buffer/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/tb/tb.sv) | HDL 源码 | axis_weighted_buffer 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/axis_weighted_buffer/src/tb/tb_avg.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/tb/tb_avg.sv) | HDL 源码 | 针对 avg 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_weighted_buffer/src/tb/tb_avg_buffer.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/tb/tb_avg_buffer.sv) | HDL 源码 | 针对 avg_buffer 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_weighted_buffer/src/tb/tb_avg_top.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/tb/tb_avg_top.sv) | HDL 源码 | 针对 avg_top 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_weighted_buffer/src/tb/tb_buffer.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/tb/tb_buffer.sv) | HDL 源码 | 针对 buffer 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_weighted_buffer/src/tb/tb_buffer_top.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/src/tb/tb_buffer_top.sv) | HDL 源码 | 针对 buffer_top 的单元仿真，查看激励、时序及预期观察点。 |
| [`firmware/ip/axis_weighted_buffer/xgui/axis_weighted_buffer_v1_3.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/axis_weighted_buffer/xgui/axis_weighted_buffer_v1_3.tcl) | 工程与约束 | IP 定制面板脚本，负责 axis_weighted_buffer_v1_3 的参数展示、校验或传递。 |

<a id="g52"></a>

### firmware/ip/mr_buffer_et　·　22 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/mr_buffer_et/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/component.xml) | IP 配置与模板 | Vivado IP 封装清单，记录 mr_buffer_et 的标识、参数、接口及所引用的文件。 |
| [`firmware/ip/mr_buffer_et/src/bram_dp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/bram_dp.vhd) | HDL 源码 | 双端口块存储器模型，为独立的写入与读取提供端口。 |
| [`firmware/ip/mr_buffer_et/src/data_reader.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/data_reader.vhd) | HDL 源码 | 依次读取各并行 BRAM，把捕获的多路数据复原为单一输出流。 |
| [`firmware/ip/mr_buffer_et/src/data_writer.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/data_writer.vhd) | HDL 源码 | 在使能与触发后把一路输入样本写入对应 BRAM。 |
| [`firmware/ip/mr_buffer_et/src/fifo.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/fifo.vhd) | HDL 源码 | 同步先进先出队列，负责读写指针与空满状态。 |
| [`firmware/ip/mr_buffer_et/src/mr_buffer.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/mr_buffer.vhd) | HDL 源码 | 按 NM 生成各路 BRAM 和 data_writer，汇合到共用的 data_reader。 |
| [`firmware/ip/mr_buffer_et/src/mr_buffer_v1_0.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/mr_buffer_v1_0.vhd) | HDL 源码 | 触发式并行波形存储。按通道并行写 BRAM，再将数据串行送往 DMA。 |
| [`firmware/ip/mr_buffer_et/src/mr_buffer_v1_0_S00_AXI.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/mr_buffer_v1_0_S00_AXI.vhd) | HDL 源码 | 负责 MR 缓冲的 AXI-Lite 访问及采集、读出寄存器。 |
| [`firmware/ip/mr_buffer_et/src/synchronizer.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/synchronizer.vhd) | HDL 源码 | 同步跨时钟域的控制信号。查看级数可判断控制路径增加的周期。 |
| [`firmware/ip/mr_buffer_et/src/tb/axi4stream_vip_0/axi4stream_vip_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/tb/axi4stream_vip_0/axi4stream_vip_0.vho) | IP 配置与模板 | AXI 流验证核 0 的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/mr_buffer_et/src/tb/axi4stream_vip_0/axi4stream_vip_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/tb/axi4stream_vip_0/axi4stream_vip_0.xci) | IP 配置与模板 | AXI 流验证核 0 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/mr_buffer_et/src/tb/axi4stream_vip_0/axi4stream_vip_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/tb/axi4stream_vip_0/axi4stream_vip_0.xml) | IP 配置与模板 | AXI 流验证核 0 的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/mr_buffer_et/src/tb/axi4stream_vip_1/axi4stream_vip_1.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/tb/axi4stream_vip_1/axi4stream_vip_1.vho) | IP 配置与模板 | AXI 流验证核 1 的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/mr_buffer_et/src/tb/axi4stream_vip_1/axi4stream_vip_1.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/tb/axi4stream_vip_1/axi4stream_vip_1.xci) | IP 配置与模板 | AXI 流验证核 1 的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/mr_buffer_et/src/tb/axi4stream_vip_1/axi4stream_vip_1.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/tb/axi4stream_vip_1/axi4stream_vip_1.xml) | IP 配置与模板 | AXI 流验证核 1 的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/mr_buffer_et/src/tb/axi_vip_0/axi_vip_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/tb/axi_vip_0/axi_vip_0.vho) | IP 配置与模板 | AXI 验证核的 VHDL 实例化模板，展示端口名和连线方式。 |
| [`firmware/ip/mr_buffer_et/src/tb/axi_vip_0/axi_vip_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/tb/axi_vip_0/axi_vip_0.xci) | IP 配置与模板 | AXI 验证核的 Vivado 核配置，用于重建对应实例和核对接口参数。 |
| [`firmware/ip/mr_buffer_et/src/tb/axi_vip_0/axi_vip_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/tb/axi_vip_0/axi_vip_0.xml) | IP 配置与模板 | AXI 验证核的 IP 元数据，记录接口及配置，配合 XCI 核定义使用。 |
| [`firmware/ip/mr_buffer_et/src/tb/tb.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/tb/tb.sv) | HDL 源码 | mr_buffer_et 的模块级仿真入口，沿实例查看输入激励和输出信号。 |
| [`firmware/ip/mr_buffer_et/src/tb/tb_behav_waves.wcfg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/src/tb/tb_behav_waves.wcfg) | 配置与数据 | Vivado 仿真波形视图，保存信号分组和显示格式，波形数据需通过仿真获得。 |
| [`firmware/ip/mr_buffer_et/xgui/mr_buffer_et_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/xgui/mr_buffer_et_v1_0.tcl) | 工程与约束 | IP 定制面板脚本，负责 mr_buffer_et_v1_0 的参数展示、校验或传递。 |
| [`firmware/ip/mr_buffer_et/xgui/mr_buffer_et_v1_1.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/mr_buffer_et/xgui/mr_buffer_et_v1_1.tcl) | 工程与约束 | IP 定制面板脚本，负责 mr_buffer_et_v1_1 的参数展示、校验或传递。 |

<a id="g53"></a>

### firmware/ip/qick_com　·　11 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/qick_com/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_com/component.xml) | IP 配置与模板 | Vivado 封装清单，明确 AXI 顶层 axi_qick_com、仿真顶层 tb_qcom 和实际引用的 GUI 文件。 |
| [`firmware/ip/qick_com/src/TB/tb_behav.wcfg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_com/src/TB/tb_behav.wcfg) | 配置与数据 | QCOM 仿真的 Vivado 波形窗口配置，用于恢复信号分组和显示方式。 |
| [`firmware/ip/qick_com/src/TB/tb_qcom.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_com/src/TB/tb_qcom.sv) | HDL 源码 | 实例化两个 QCOM 端点，包含 Python 经 AXI 下发、tProc 发命令、标志、数据与同步启动等测试任务。 |
| [`firmware/ip/qick_com/src/_qcom_ips.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_com/src/_qcom_ips.sv) | HDL 源码 | 定义 sync_reg 同步模块，将控制信号送入目标时钟域。 |
| [`firmware/ip/qick_com/src/axi_qick_com.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_com/src/axi_qick_com.sv) | HDL 源码 | 通信 IP 总线顶层，接入 AXI 寄存器、tProc 指令和物理链路。 |
| [`firmware/ip/qick_com/src/axi_slv_qcom.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_com/src/axi_slv_qcom.vhd) | HDL 源码 | QCOM 的 VHDL AXI 从端，实现软件可访问的控制和数据寄存器。 |
| [`firmware/ip/qick_com/src/qcom_link.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_com/src/qcom_link.sv) | HDL 源码 | PMOD 收发链路。发送侧编码包头和数据，接收侧检测边沿、计算包长并判断超时。 |
| [`firmware/ip/qick_com/src/qick_cmd.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_com/src/qick_cmd.sv) | HDL 源码 | 汇合处理器与 Python 两条命令来源，跨域同步并产生执行请求。 |
| [`firmware/ip/qick_com/src/qick_com.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_com/src/qick_com.sv) | HDL 源码 | QCOM 协议控制。解析标志和 8、16、32 位数据，更新结果寄存器并处理同步启动握手。 |
| [`firmware/ip/qick_com/xgui/axis_qick_com_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_com/xgui/axis_qick_com_v1_0.tcl) | 工程与约束 | 以 axis_qick_com 命名的备用 GUI 脚本。当前 component.xml 指向 qick_com_v1_0.tcl。 |
| [`firmware/ip/qick_com/xgui/qick_com_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_com/xgui/qick_com_v1_0.tcl) | 工程与约束 | 该通信 IP 的 Vivado 参数界面脚本，由当前封装直接引用。 |

<a id="g54"></a>

### firmware/ip/qick_interfaces　·　8 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/qick_interfaces/Debug_Core.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_interfaces/Debug_Core.xml) | IP 配置与模板 | 定义名为 Debug_Core 的 Vivado 总线类型，供相关 IP 声明调试接口。 |
| [`firmware/ip/qick_interfaces/Debug_Core_rtl.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_interfaces/Debug_Core_rtl.xml) | IP 配置与模板 | Debug_Core 的 RTL 端口规范，列出 Data_32_0 至 Data_32_5 六组调试数据。 |
| [`firmware/ip/qick_interfaces/qick_peripheral.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_interfaces/qick_peripheral.xml) | IP 配置与模板 | 定义处理器与自定义外设之间共用的 qick_peripheral 总线类型。 |
| [`firmware/ip/qick_interfaces/qick_peripheral_rtl.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_interfaces/qick_peripheral_rtl.xml) | IP 配置与模板 | 外设接口逐信号约定，包含使能、操作、四路操作数、两路返回值、就绪、标志与有效位。 |
| [`firmware/ip/qick_interfaces/qick_qproc_ctrl.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_interfaces/qick_qproc_ctrl.xml) | IP 配置与模板 | 定义处理器启停控制接口，内部类型名为 qick_qproc_control。 |
| [`firmware/ip/qick_interfaces/qick_qproc_ctrl_rtl.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_interfaces/qick_qproc_ctrl_rtl.xml) | IP 配置与模板 | 启停控制的 RTL 映射，规定 start 与 stop 信号的接口方向。 |
| [`firmware/ip/qick_interfaces/qproc_time_ctrl.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_interfaces/qproc_time_ctrl.xml) | IP 配置与模板 | 定义 qick_time_control 总线类型，用于传递计时控制请求。 |
| [`firmware/ip/qick_interfaces/qproc_time_ctrl_rtl.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_interfaces/qproc_time_ctrl_rtl.xml) | IP 配置与模板 | 时间控制接口的 RTL 信号清单，含 time_rst、time_updt、time_init 和 time_dt。 |

<a id="g55"></a>

### firmware/ip/qick_peripheral_template　·　10 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/qick_peripheral_template/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_peripheral_template/component.xml) | IP 配置与模板 | 自定义外设模板的 Vivado 清单，指定 axi_qick_peripheral 为顶层，列明模板的综合文件。 |
| [`firmware/ip/qick_peripheral_template/src/TB/tb_enc.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_peripheral_template/src/TB/tb_enc.sv) | HDL 源码 | 构造并行样本并试验优先编码、事件抑制和计数的测试代码。未列入模板封装。 |
| [`firmware/ip/qick_peripheral_template/src/TB/tb_periph.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_peripheral_template/src/TB/tb_periph.sv) | HDL 源码 | 包含通信收发与 AXI 测试任务的旧测试台，实例名仍为 axis_qick_com。套用到新外设前需改接。 |
| [`firmware/ip/qick_peripheral_template/src/_qp_ips.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_peripheral_template/src/_qp_ips.sv) | HDL 源码 | 外设模板通用模块，提供控制同步和双时钟双端口 RAM。 |
| [`firmware/ip/qick_peripheral_template/src/axi_qick_peripheral.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_peripheral_template/src/axi_qick_peripheral.sv) | HDL 源码 | 外设模板外层，连接 AXI 从端、处理器的外设端口与用户逻辑。 |
| [`firmware/ip/qick_peripheral_template/src/axi_slv_qp.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_peripheral_template/src/axi_slv_qp.vhd) | HDL 源码 | AXI 寄存器从端。为软件配置模板外设、读取数据与状态提供接口。 |
| [`firmware/ip/qick_peripheral_template/src/qick_periph.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_peripheral_template/src/qick_periph.sv) | HDL 源码 | 用户扩展入口。演示锁存软件或 tProc 命令以及寄存器回送，具体计算逻辑留给开发者。 |
| [`firmware/ip/qick_peripheral_template/xgui/axis_qick_com_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_peripheral_template/xgui/axis_qick_com_v1_0.tcl) | 工程与约束 | 沿用 axis_qick_com 名称的 GUI 脚本，当前外设模板的 component.xml 未引用。 |
| [`firmware/ip/qick_peripheral_template/xgui/qick_com_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_peripheral_template/xgui/qick_com_v1_0.tcl) | 工程与约束 | 沿用 qick_com 名称的 GUI 脚本，当前外设模板的 component.xml 未引用。 |
| [`firmware/ip/qick_peripheral_template/xgui/qick_peripheral_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_peripheral_template/xgui/qick_peripheral_v1_0.tcl) | 工程与约束 | 当前模板使用的 Vivado 定制界面，入口参数与硬件模型联动。 |

<a id="g56"></a>

### firmware/ip/qick_processor　·　40 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/qick_processor/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/component.xml) | IP 配置与模板 | v2 IP 的封装清单。综合顶层为 axis_qick_processor，仿真配置指向 tb_qick_processor_issue35，列有对应三份初始化文件。 |
| [`firmware/ip/qick_processor/src/_qproc_defines.svh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/_qproc_defines.svh) | HDL 源码 | 集中定义指令头、流水线控制结构、PORT_DT 输出事件和 AXI 接口类型。追位宽时先看这里。 |
| [`firmware/ip/qick_processor/src/_qproc_ips.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/_qproc_ips.sv) | HDL 源码 | 基础硬件模块合集，包含双端口 RAM、栈、跨域 FIFO、ALU、DSP 算术、除法器和 LFSR。宏选择 XPM 实现。 |
| [`firmware/ip/qick_processor/src/axi_slv_qproc.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/axi_slv_qproc.vhd) | HDL 源码 | v2 AXI-Lite 寄存器从端，处理地址译码、读写握手及各控制、状态寄存器的映射。 |
| [`firmware/ip/qick_processor/src/axis_qick_processor.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/axis_qick_processor.sv) | HDL 源码 | v2 Vivado 顶层。将独立编号的 AXI-Stream 等端口整理成数组，接入 qick_processor，并处理未用端口。 |
| [`firmware/ip/qick_processor/src/axis_read.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/axis_read.v) | HDL 源码 | 从选中存储器读出数据，按指定长度产生 AXI-Stream 回读事务。由 qproc_mem_ctrl 以 256 位配置。 |
| [`firmware/ip/qick_processor/src/axis_write.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/axis_write.v) | HDL 源码 | 接收 DMA 送来的 AXI-Stream 数据，转换成连续存储器写请求。由 qproc_mem_ctrl 实例化。 |
| [`firmware/ip/qick_processor/src/data_mem_ctrl.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/data_mem_ctrl.v) | HDL 源码 | 仲裁 AXI-Stream 读、写与单次访问，产生 busy 和路径选择信号。 |
| [`firmware/ip/qick_processor/src/dsp_macro_0/dsp_macro_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/dsp_macro_0/dsp_macro_0.xci) | IP 配置与模板 | Xilinx DSP Macro 配置，给出 A×B、乘加减、预加后乘等操作，对应 _qproc_ips.sv 中 ARITH_DSP。 |
| [`firmware/ip/qick_processor/src/logoQICK_128x128.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/logoQICK_128x128.png) | 图片与附件 | QICK 的 128×128 PNG 标识资源，无处理器执行逻辑。 |
| [`firmware/ip/qick_processor/src/mem_rw.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/mem_rw.v) | HDL 源码 | 独立单字读写状态机。分析 v2 实际单次访问时要核对 qproc_mem_ctrl.v 的直接连接。 |
| [`firmware/ip/qick_processor/src/qcore_cpu.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qcore_cpu.sv) | HDL 源码 | 取指、译码、寄存器读取、地址计算、执行与写回。第 713–719 行给出最终端口类型、地址、时间与载荷。 |
| [`firmware/ip/qick_processor/src/qcore_ctrl_hazard.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qcore_ctrl_hazard.sv) | HDL 源码 | 流水线冒险处理，检测数据、条件、时间、端口等依赖，执行数据前递或插入等待周期。 |
| [`firmware/ip/qick_processor/src/qcore_mem.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qcore_mem.v) | HDL 源码 | 双端口存储器组，实例化 72 位 PMEM、32 位 DMEM 与 168 位 WMEM。控制核和板载处理系统分别访问两侧。 |
| [`firmware/ip/qick_processor/src/qcore_reg_bank.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qcore_reg_bank.sv) | HDL 源码 | 数据、波形与特殊寄存器堆。查 I/Q 输入、当前时间、输出时间及波形字段时可分别查 s8、s9、s11、s14 和 w 寄存器。 |
| [`firmware/ip/qick_processor/src/qick_processor.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qick_processor.sv) | HDL 源码 | v2 内部集成层，连接控制器、存储器访问、CPU、输入端口、外设和定时分发器。追踪 FIFO 满信号时沿此文件回溯。 |
| [`firmware/ip/qick_processor/src/qick_processor.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qick_processor.xdc) | 工程与约束 | 处理器时序约束。对跨时钟域同步器、状态读回等具体路径设置例外，修改时需复核层级匹配。 |
| [`firmware/ip/qick_processor/src/qick_processor_ooc.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qick_processor_ooc.xdc) | 工程与约束 | 处理器独立综合时的三路时钟约束，写入的周期用于独立综合，实际板上频率查具体工程。 |
| [`firmware/ip/qick_processor/src/qproc_axi_reg.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_axi_reg.sv) | HDL 源码 | 将 SystemVerilog 的 AXI 接口与 VHDL 从端的离散信号连接，导出控制、配置、存储器和调试寄存器。 |
| [`firmware/ip/qick_processor/src/qproc_core.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_core.sv) | HDL 源码 | 连接 CPU 与三类片上存储器。执行输入端口读时按端口号选取一份 64 位数据快照。 |
| [`firmware/ip/qick_processor/src/qproc_ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_ctrl.sv) | HDL 源码 | 核心与计时器的启停、复位、单步和参考时刻控制。第 207 行是 FIFO 满时暂停执行的关键条件。 |
| [`firmware/ip/qick_processor/src/qproc_dispatcher.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_dispatcher.sv) | HDL 源码 | 把每个端口写事件配上绝对目标时刻，分别送入跨域 FIFO。比较队首时刻后更新波形、数字或触发输出。 |
| [`firmware/ip/qick_processor/src/qproc_inport_reg.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_inport_reg.sv) | HDL 源码 | 逐端口锁存最近一次有效的 64 位输入和新数据标志。连续到来的数据会更新寄存器。 |
| [`firmware/ip/qick_processor/src/qproc_mem_ctrl.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_mem_ctrl.v) | HDL 源码 | 处理系统访问存储器的入口，按选择位分发 DMA 数据并去除填充。第 123–142 行可核对波形字格式。 |
| [`firmware/ip/qick_processor/src/qproc_time_ctrl.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/qproc_time_ctrl.sv) | HDL 源码 | 维护 48 位绝对时间计数器，通过状态机实施常规递增、复位、初始偏移与时间修正。 |
| [`firmware/ip/qick_processor/src/tb/axi_mst_0/axi_mst_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/tb/axi_mst_0/axi_mst_0.veo) | IP 配置与模板 | Verilog 例化模板。v2 测试台的 AXI 主端验证 IP，产生控制寄存器读写。 |
| [`firmware/ip/qick_processor/src/tb/axi_mst_0/axi_mst_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/tb/axi_mst_0/axi_mst_0.vho) | IP 配置与模板 | VHDL 例化模板。v2 测试台的 AXI 主端验证 IP，产生控制寄存器读写。 |
| [`firmware/ip/qick_processor/src/tb/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/tb/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | Vivado IP 参数定义。v2 测试台的 AXI 主端验证 IP，产生控制寄存器读写。 |
| [`firmware/ip/qick_processor/src/tb/axi_mst_0/axi_mst_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/tb/axi_mst_0/axi_mst_0.xml) | IP 配置与模板 | 工具生成的接口和组件元数据。v2 测试台的 AXI 主端验证 IP，产生控制寄存器读写。 |
| [`firmware/ip/qick_processor/src/tb/dmem_issue35.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/tb/dmem_issue35.mem) | 配置与数据 | Issue 35 测试用十六进制数据存储器初值，测试台用 $readmemh 载入 D_MEM。 |
| [`firmware/ip/qick_processor/src/tb/prog.bin`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/tb/prog.bin) | 配置与数据 | 常规 v2 测试台读取的程序二进制位串，装入 P_MEM。仿真初始化数据与 FPGA 配置位流用途不同。 |
| [`firmware/ip/qick_processor/src/tb/prog_issue35.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/tb/prog_issue35.mem) | 配置与数据 | Issue 35 测试用十六进制指令字，装入 P_MEM。 |
| [`firmware/ip/qick_processor/src/tb/tb_axis_qick_processor.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/tb/tb_axis_qick_processor.sv) | HDL 源码 | 常规 v2 测试台，从 prog.bin 和 wave.bin 初始化存储器，包含 AXI 单次访问、DMA 和状态测试任务。 |
| [`firmware/ip/qick_processor/src/tb/tb_qick_processor_issue35.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/tb/tb_qick_processor_issue35.sv) | HDL 源码 | 当前 IP 封装选中的针对 Issue 35 的测试台。第 478–481 行分别载入程序、波形和数据。 |
| [`firmware/ip/qick_processor/src/tb/tb_qproc.wcfg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/tb/tb_qproc.wcfg) | 配置与数据 | 常规 v2 仿真用 Vivado 波形窗口配置。 |
| [`firmware/ip/qick_processor/src/tb/tb_qproc_issue35.wcfg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/tb/tb_qproc_issue35.wcfg) | 配置与数据 | Issue 35 的波形查看配置，列入当前 v2 IP 的仿真文件集。 |
| [`firmware/ip/qick_processor/src/tb/tb_qproc_issue37.wcfg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/tb/tb_qproc_issue37.wcfg) | 配置与数据 | 针对 Issue 37 保留的波形窗口配置。当前清单的仿真顶层为 Issue 35 用例。 |
| [`firmware/ip/qick_processor/src/tb/wave.bin`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/tb/wave.bin) | 配置与数据 | 常规 v2 测试台读取的波形参数初始化位串，用于 W_MEM。 |
| [`firmware/ip/qick_processor/src/tb/wave_issue35.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/src/tb/wave_issue35.mem) | 配置与数据 | Issue 35 测试用十六进制波形描述字，装入 W_MEM。 |
| [`firmware/ip/qick_processor/xgui/qick_processor_v2_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_processor/xgui/qick_processor_v2_0.tcl) | 工程与约束 | v2 IP 的 Vivado 参数面板脚本，组织寄存器、存储器、输入输出端口等配置项。 |

<a id="g57"></a>

### firmware/ip/qick_sg_translator　·　4 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/qick_sg_translator/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_sg_translator/component.xml) | IP 配置与模板 | 波形翻译器的 IP 封装，指定 sg_translator 模块和对应 GUI 脚本。 |
| [`firmware/ip/qick_sg_translator/src/sg_translator.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_sg_translator/src/sg_translator.v) | HDL 源码 | 按 OUT_TYPE 将 168 位通用参数字改排为 v6、int4、mux4 或读出格式，并将所选下游的就绪信号传回上游。 |
| [`firmware/ip/qick_sg_translator/xgui/qick_sg_translator_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_sg_translator/xgui/qick_sg_translator_v1_0.tcl) | 工程与约束 | 保留 qick 前缀的参数界面脚本，当前清单使用无前缀的 sg_translator_v1_0.tcl。 |
| [`firmware/ip/qick_sg_translator/xgui/sg_translator_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_sg_translator/xgui/sg_translator_v1_0.tcl) | 工程与约束 | 当前封装使用的翻译器参数脚本，设置下游目标格式。 |

<a id="g58"></a>

### firmware/ip/qick_time_tagger　·　26 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/qick_time_tagger/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/component.xml) | IP 配置与模板 | 时间标记器封装，综合顶层为 axi_qick_time_tagger，仿真顶层为 tb_qtt_cmp。 |
| [`firmware/ip/qick_time_tagger/src/TB/tb_fifo_dma.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/TB/tb_fifo_dma.sv) | HDL 源码 | FIFO 与 DMA 联合测试台，包含并发读写、请求和应答等场景，复用时检查当前端口名。 |
| [`firmware/ip/qick_time_tagger/src/TB/tb_fifo_dma_behav.wcfg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/TB/tb_fifo_dma_behav.wcfg) | 配置与数据 | FIFO 与 DMA 联合仿真的波形分组配置。 |
| [`firmware/ip/qick_time_tagger/src/TB/tb_qtag.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/TB/tb_qtag.sv) | HDL 源码 | 时间标记器的集成测试台，设置 ADC 输入、缓存深度和读取方式等仿真参数。 |
| [`firmware/ip/qick_time_tagger/src/TB/tb_qtag_behav.wcfg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/TB/tb_qtag_behav.wcfg) | 配置与数据 | 时间标记器集成测试的 Vivado 波形窗口配置。 |
| [`firmware/ip/qick_time_tagger/src/TB/tb_qtt_cmp.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/TB/tb_qtt_cmp.sv) | HDL 源码 | 当前封装指定的比较测试台，并列实例化多个 thr_cmp 来检查样本检测过程。 |
| [`firmware/ip/qick_time_tagger/src/TB/tb_qtt_cmp_behav.wcfg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/TB/tb_qtt_cmp_behav.wcfg) | 配置与数据 | 比较器测试的 Vivado 波形窗口配置。 |
| [`firmware/ip/qick_time_tagger/src/TB/tb_smp_fifo.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/TB/tb_smp_fifo.sv) | HDL 源码 | 面向 smp_mem 的样本缓存测试台，构造并行 ADC 数据并模拟读取。 |
| [`firmware/ip/qick_time_tagger/src/TB/tb_smp_fifo.wcfg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/TB/tb_smp_fifo.wcfg) | 配置与数据 | 样本缓存测试的波形窗口配置。 |
| [`firmware/ip/qick_time_tagger/src/TB/tb_tag_fifo.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/TB/tb_tag_fifo.sv) | HDL 源码 | 面向 tag_mem 的事件缓存测试台，含写入标签和弹出标签的测试任务。 |
| [`firmware/ip/qick_time_tagger/src/TB/tb_tag_fifo.wcfg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/TB/tb_tag_fifo.wcfg) | 配置与数据 | 时间标签 FIFO 测试的波形窗口配置。 |
| [`firmware/ip/qick_time_tagger/src/TB/thr_cmp.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/TB/thr_cmp.sv) | HDL 源码 | 仿真目录中的阈值检测、优先编码和插值模块。综合路径则查 qtt_tag_calc.sv。 |
| [`firmware/ip/qick_time_tagger/src/_qtt_dma.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/_qtt_dma.sv) | HDL 源码 | 实现 dma_fifo_rd，按请求长度从 FIFO 提取数据，生成流接口数据、有效位与 TLAST。 |
| [`firmware/ip/qick_time_tagger/src/_qtt_ips.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/_qtt_ips.sv) | HDL 源码 | 时间标记器共用逻辑，包含同步器、优先编码、脉冲跨域与交点插值模块。 |
| [`firmware/ip/qick_time_tagger/src/_qtt_mem.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/_qtt_mem.sv) | HDL 源码 | 存储基础模块合集，提供双端口存储器、格雷码计数器、双时钟 FIFO 和单时钟存储器。 |
| [`firmware/ip/qick_time_tagger/src/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | 用于验证 AXI 访问的 Xilinx AXI VIP 配置，产生测试用主端事务。 |
| [`firmware/ip/qick_time_tagger/src/axi_qick_time_tagger.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/axi_qick_time_tagger.sv) | HDL 源码 | 时间标记器总线顶层，接入软件寄存器、处理器命令、采样输入、DMA 和标记逻辑。 |
| [`firmware/ip/qick_time_tagger/src/axi_slv_qtt.vhd`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/axi_slv_qtt.vhd) | HDL 源码 | 标记器的 VHDL AXI 从端，负责可访问寄存器的读写与握手。 |
| [`firmware/ip/qick_time_tagger/src/qick_time_tagger.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/qick_time_tagger.sv) | HDL 源码 | 管理采集使能与时间计数器，接入标签、每次使能的触发计数和样本缓存，选择 DMA 读出对象。 |
| [`firmware/ip/qick_time_tagger/src/qtt_cmd.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/qtt_cmd.sv) | HDL 源码 | 解码来自 tProc 和软件的命令，处理外部使能及跨域握手，控制布防、撤防、取数、阈值、抑制与复位。 |
| [`firmware/ip/qick_time_tagger/src/qtt_tag_calc.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/qtt_tag_calc.sv) | HDL 源码 | 单通道检测核心。比较样本或差分值，编码命中位置，按配置执行插值并在事件后抑制重复触发。 |
| [`firmware/ip/qick_time_tagger/src/smp_mem.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/smp_mem.sv) | HDL 源码 | 保存事件附近的 ADC 样本，定义 SMP_FIFO_DC 并向 DMA 提供读出接口。上层连接 ADC 输入 0。 |
| [`firmware/ip/qick_time_tagger/src/tag_gen.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/tag_gen.sv) | HDL 源码 | 为每路 ADC 生成 qtt_tag_calc 实例，汇集时间标记输出。独立 trig_o 与 cmp_o 取第 0 路。 |
| [`firmware/ip/qick_time_tagger/src/tag_mem.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/src/tag_mem.sv) | HDL 源码 | 组织逐通道时间标签队列，提供 DMA 通道选择与处理器读出。通道 0 有独立的处理器访问路径。 |
| [`firmware/ip/qick_time_tagger/xgui/axi_qick_time_tagger_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/xgui/axi_qick_time_tagger_v1_0.tcl) | 工程与约束 | 保留 axi 前缀的时间标记器参数脚本，当前封装使用 qick_time_tagger_v1_0.tcl。 |
| [`firmware/ip/qick_time_tagger/xgui/qick_time_tagger_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_time_tagger/xgui/qick_time_tagger_v1_0.tcl) | 工程与约束 | 当前封装关联的定制界面，管理 ADC 路数、比较、缓存等硬件参数。 |

<a id="g59"></a>

### firmware/ip/qick_vec2bit　·　7 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/ip/qick_vec2bit/component.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_vec2bit/component.xml) | IP 配置与模板 | 向 Vivado 注册向量拆位模块，选定 qick_vec2bit.v 和 qick_vec2bit_v1_0.tcl。 |
| [`firmware/ip/qick_vec2bit/gui/qick_vect2bits_v1_0.gtcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_vec2bit/gui/qick_vect2bits_v1_0.gtcl) | 工程与约束 | 自动生成的 GUI 条件表达式，按 IN_DW 控制 OUT_QTY 的可编辑性。 |
| [`firmware/ip/qick_vec2bit/src/qick_vec2bit.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_vec2bit/src/qick_vec2bit.v) | HDL 源码 | 当前选用的向量拆位模块，将输入的各位分别连接到 dout0 至 dout15。 |
| [`firmware/ip/qick_vec2bit/src/qick_vect2bits.v`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_vec2bit/src/qick_vect2bits.v) | HDL 源码 | 同功能的另一命名版本。模块名为 qick_vect2bits，当前 IP 清单没有选择它。 |
| [`firmware/ip/qick_vec2bit/xgui/qick_vec2bit_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_vec2bit/xgui/qick_vec2bit_v1_0.tcl) | 工程与约束 | 当前使用的向量拆位 IP 参数界面。 |
| [`firmware/ip/qick_vec2bit/xgui/qick_vec2bits_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_vec2bit/xgui/qick_vec2bits_v1_0.tcl) | 工程与约束 | 名为 qick_vec2bits 的备用界面脚本，未被当前 component.xml 选中。 |
| [`firmware/ip/qick_vec2bit/xgui/qick_vect2bits_v1_0.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/ip/qick_vec2bit/xgui/qick_vect2bits_v1_0.tcl) | 工程与约束 | 与旧名 qick_vect2bits 对应的界面脚本，未被当前 component.xml 选中。 |

<a id="g60"></a>

### firmware/notebooks　·　4 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/notebooks/qick_rb/RB_tProc_v1_experiment.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/notebooks/qick_rb/RB_tProc_v1_experiment.ipynb) | Notebook | tProc v1 随机基准测试。用 Clifford 群生成门序列，再用 AveragerProgram 实现 RBSequenceProgram。 |
| [`firmware/notebooks/qick_rb/RB_tProc_v2_experiment.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/notebooks/qick_rb/RB_tProc_v2_experiment.ipynb) | Notebook | tProc v2 随机基准测试。对照 AveragerProgramV2、LFSR 种子、采集路径和 RTL 测试向量输出。 |
| [`firmware/notebooks/qick_testbench/test01_basic_multipulse.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/notebooks/qick_testbench/test01_basic_multipulse.ipynb) | Notebook | 在指定 ZCU216 固件上构造多脉冲程序，打印 PMEM、WMEM 并输出包络。位流路径需要本地适配。 |
| [`firmware/notebooks/qick_testbench/tests_generator.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/notebooks/qick_testbench/tests_generator.ipynb) | Notebook | 生成基础脉冲、多种包络、处理器功能及问题复现等仿真激励。可用 soccfg.json 离线编译，需检查开头的本地模块和配置路径。 |

<a id="g61"></a>

### firmware/projects/qick_tprocv1_111_rfbv1_standard　·　7 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/projects/qick_tprocv1_111_rfbv1_standard/bd_2020-2.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_rfbv1_standard/bd_2020-2.tcl) | 工程与约束 | ZCU111 tProc v1 射频板工程（RFB v1）。Vivado 2020.2 的块设计脚本，实例化并连接 7 个 V6 发生器、2 个 readout_v2 及 4 个 AXI Quad SPI，配置地址与时钟。 |
| [`firmware/projects/qick_tprocv1_111_rfbv1_standard/ios.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_rfbv1_standard/ios.xdc) | 工程与约束 | ZCU111 tProc v1 射频板工程（RFB v1）。约束 PMOD、衰减器、串行接口与本振信号，注释行不生效。 |
| [`firmware/projects/qick_tprocv1_111_rfbv1_standard/out/qick_111_rfbv1.bit`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_rfbv1_standard/out/qick_111_rfbv1.bit) | 符号链接 | ZCU111 tProc v1 射频板工程（RFB v1）。链接到 ../top/top.runs/impl_1/d_1_wrapper.bit。实现后生成，加载可编程逻辑。 |
| [`firmware/projects/qick_tprocv1_111_rfbv1_standard/out/qick_111_rfbv1.hwh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_rfbv1_standard/out/qick_111_rfbv1.hwh) | 符号链接 | ZCU111 tProc v1 射频板工程（RFB v1）。链接到 ../top/top.gen/sources_1/bd/d_1/hw_handoff/d_1.hwh。与同次构建的位流配对，供软件解析 IP 和连线。 |
| [`firmware/projects/qick_tprocv1_111_rfbv1_standard/out/qick_111_rfbv1.ltx`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_rfbv1_standard/out/qick_111_rfbv1.ltx) | 符号链接 | ZCU111 tProc v1 射频板工程（RFB v1）。链接到 ../top/top.runs/impl_1/d_1_wrapper.ltx。启用调试探针时供 Vivado 对应信号。 |
| [`firmware/projects/qick_tprocv1_111_rfbv1_standard/proj.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_rfbv1_standard/proj.tcl) | 工程与约束 | ZCU111 tProc v1 射频板工程（RFB v1）。Vivado 2020.2 工程入口，载入 vect2bits_16.v 和双路 lo_spi_mux.vhd。 |
| [`firmware/projects/qick_tprocv1_111_rfbv1_standard/timing.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_rfbv1_standard/timing.xdc) | 工程与约束 | ZCU111 tProc v1 射频板工程（RFB v1）。分隔 AXI 和数据通路时钟，另处理本振复用信号的约束。 |

<a id="g62"></a>

### firmware/projects/qick_tprocv1_111_rfbv2_standard　·　7 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/projects/qick_tprocv1_111_rfbv2_standard/bd_2020-2.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_rfbv2_standard/bd_2020-2.tcl) | 工程与约束 | ZCU111 tProc v1 射频板工程（RFB v2）。Vivado 2020.2 的块设计脚本，实例化并连接 7 个 V6 发生器、2 个 readout_v2 及 4 个 AXI Quad SPI，配置地址与时钟。 |
| [`firmware/projects/qick_tprocv1_111_rfbv2_standard/ios.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_rfbv2_standard/ios.xdc) | 工程与约束 | ZCU111 tProc v1 射频板工程（RFB v2）。约束 PMOD、衰减器、串行接口与三路本振选择信号，注释行不生效。 |
| [`firmware/projects/qick_tprocv1_111_rfbv2_standard/out/qick_111_rfbv2.bit`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_rfbv2_standard/out/qick_111_rfbv2.bit) | 符号链接 | ZCU111 tProc v1 射频板工程（RFB v2）。链接到 ../top/top.runs/impl_1/d_1_wrapper.bit。实现后生成，加载可编程逻辑。 |
| [`firmware/projects/qick_tprocv1_111_rfbv2_standard/out/qick_111_rfbv2.hwh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_rfbv2_standard/out/qick_111_rfbv2.hwh) | 符号链接 | ZCU111 tProc v1 射频板工程（RFB v2）。链接到 ../top/top.gen/sources_1/bd/d_1/hw_handoff/d_1.hwh。与同次构建的位流配对，供软件解析 IP 和连线。 |
| [`firmware/projects/qick_tprocv1_111_rfbv2_standard/out/qick_111_rfbv2.ltx`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_rfbv2_standard/out/qick_111_rfbv2.ltx) | 符号链接 | ZCU111 tProc v1 射频板工程（RFB v2）。链接到 ../top/top.runs/impl_1/d_1_wrapper.ltx。启用调试探针时供 Vivado 对应信号。 |
| [`firmware/projects/qick_tprocv1_111_rfbv2_standard/proj.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_rfbv2_standard/proj.tcl) | 工程与约束 | ZCU111 tProc v1 射频板工程（RFB v2）。Vivado 2020.2 工程入口，载入 vect2bits_16.v 和三路 lo_spi_mux_v2.vhd。 |
| [`firmware/projects/qick_tprocv1_111_rfbv2_standard/timing.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_rfbv2_standard/timing.xdc) | 工程与约束 | ZCU111 tProc v1 射频板工程（RFB v2）。分隔 AXI、ADC0 倍频时钟、DAC0、DAC1 等时钟域。 |

<a id="g63"></a>

### firmware/projects/qick_tprocv1_111_standard　·　7 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/projects/qick_tprocv1_111_standard/bd_2023-1.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_standard/bd_2023-1.tcl) | 工程与约束 | ZCU111 tProc v1 标准版。Vivado 2023.1 的块设计脚本，实例化并连接 7 个 V6 发生器、2 个 readout_v2、MR 与 DDR 缓冲，配置地址与时钟。 |
| [`firmware/projects/qick_tprocv1_111_standard/ios.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_standard/ios.xdc) | 工程与约束 | ZCU111 tProc v1 标准版。约束 PMOD0、PMOD1 等外部信号，注释行不生效。 |
| [`firmware/projects/qick_tprocv1_111_standard/out/qick_111.bit`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_standard/out/qick_111.bit) | 符号链接 | ZCU111 tProc v1 标准版。链接到 ../top/top.runs/impl_1/d_1_wrapper.bit。实现后生成，加载可编程逻辑。 |
| [`firmware/projects/qick_tprocv1_111_standard/out/qick_111.hwh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_standard/out/qick_111.hwh) | 符号链接 | ZCU111 tProc v1 标准版。链接到 ../top/top.gen/sources_1/bd/d_1/hw_handoff/d_1.hwh。与同次构建的位流配对，供软件解析 IP 和连线。 |
| [`firmware/projects/qick_tprocv1_111_standard/out/qick_111.ltx`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_standard/out/qick_111.ltx) | 符号链接 | ZCU111 tProc v1 标准版。链接到 ../top/top.runs/impl_1/d_1_wrapper.ltx。启用调试探针时供 Vivado 对应信号。 |
| [`firmware/projects/qick_tprocv1_111_standard/proj.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_standard/proj.tcl) | 工程与约束 | ZCU111 tProc v1 标准版。Vivado 2023.1 工程入口，加入 vect2bits_16.v 拆分数字输出。 |
| [`firmware/projects/qick_tprocv1_111_standard/timing.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_111_standard/timing.xdc) | 工程与约束 | ZCU111 tProc v1 标准版。分隔 AXI、ADC0 倍频、DAC0 与 DDR4 时钟域。 |

<a id="g64"></a>

### firmware/projects/qick_tprocv1_216_standard　·　7 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/projects/qick_tprocv1_216_standard/bd_2023-1.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_216_standard/bd_2023-1.tcl) | 工程与约束 | ZCU216 tProc v1 标准版。Vivado 2023.1 的块设计脚本，实例化并连接 7 个 V6 发生器、2 个 readout_v2、MR 与 DDR 缓冲，配置地址与时钟。 |
| [`firmware/projects/qick_tprocv1_216_standard/ios.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_216_standard/ios.xdc) | 工程与约束 | ZCU216 tProc v1 标准版。约束 PMOD0、PMOD1 等外部信号，注释行不生效。 |
| [`firmware/projects/qick_tprocv1_216_standard/out/qick_216.bit`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_216_standard/out/qick_216.bit) | 符号链接 | ZCU216 tProc v1 标准版。链接到 ../top/top.runs/impl_1/d_1_wrapper.bit。实现后生成，加载可编程逻辑。 |
| [`firmware/projects/qick_tprocv1_216_standard/out/qick_216.hwh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_216_standard/out/qick_216.hwh) | 符号链接 | ZCU216 tProc v1 标准版。链接到 ../top/top.gen/sources_1/bd/d_1/hw_handoff/d_1.hwh。与同次构建的位流配对，供软件解析 IP 和连线。 |
| [`firmware/projects/qick_tprocv1_216_standard/out/qick_216.ltx`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_216_standard/out/qick_216.ltx) | 符号链接 | ZCU216 tProc v1 标准版。链接到 ../top/top.runs/impl_1/d_1_wrapper.ltx。启用调试探针时供 Vivado 对应信号。 |
| [`firmware/projects/qick_tprocv1_216_standard/proj.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_216_standard/proj.tcl) | 工程与约束 | ZCU216 tProc v1 标准版。Vivado 2023.1 工程入口，加入 vect2bits_16.v 拆分数字输出。 |
| [`firmware/projects/qick_tprocv1_216_standard/timing.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_216_standard/timing.xdc) | 工程与约束 | ZCU216 tProc v1 标准版。分隔 AXI、ADC2、DAC2 与 DDR4 时钟域。 |

<a id="g65"></a>

### firmware/projects/qick_tprocv1_2x4_standard　·　7 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/projects/qick_tprocv1_2x4_standard/bd_2023-1.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_2x4_standard/bd_2023-1.tcl) | 工程与约束 | RFSoC4x2 tProc v1 的 2x4 设计。Vivado 2023.1 的块设计脚本，实例化并连接 4 个 V6 发生器、2 个 readout_v2、MR 与 DDR 缓冲，配置地址与时钟。 |
| [`firmware/projects/qick_tprocv1_2x4_standard/ios.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_2x4_standard/ios.xdc) | 工程与约束 | RFSoC4x2 tProc v1 的 2x4 设计。约束 PMOD 及 PL 侧 DDR4 的管脚和时钟，注释行不生效。 |
| [`firmware/projects/qick_tprocv1_2x4_standard/out/qick_2x4.bit`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_2x4_standard/out/qick_2x4.bit) | 符号链接 | RFSoC4x2 tProc v1 的 2x4 设计。链接到 ../top/top.runs/impl_1/d_1_wrapper.bit。实现后生成，加载可编程逻辑。 |
| [`firmware/projects/qick_tprocv1_2x4_standard/out/qick_2x4.hwh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_2x4_standard/out/qick_2x4.hwh) | 符号链接 | RFSoC4x2 tProc v1 的 2x4 设计。链接到 ../top/top.gen/sources_1/bd/d_1/hw_handoff/d_1.hwh。与同次构建的位流配对，供软件解析 IP 和连线。 |
| [`firmware/projects/qick_tprocv1_2x4_standard/out/qick_2x4.ltx`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_2x4_standard/out/qick_2x4.ltx) | 符号链接 | RFSoC4x2 tProc v1 的 2x4 设计。链接到 ../top/top.runs/impl_1/d_1_wrapper.ltx。启用调试探针时供 Vivado 对应信号。 |
| [`firmware/projects/qick_tprocv1_2x4_standard/proj.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_2x4_standard/proj.tcl) | 工程与约束 | RFSoC4x2 tProc v1 的 2x4 设计。Vivado 2023.1 工程入口，导入 board_files 下的 RFSoC4x2 板定义及 vect2bits_16.v。 |
| [`firmware/projects/qick_tprocv1_2x4_standard/timing.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_2x4_standard/timing.xdc) | 工程与约束 | RFSoC4x2 tProc v1 的 2x4 设计。约束 AXI、tProc、ADC0 倍频、DAC0 和 DDR4 间的异步关系。 |

<a id="g66"></a>

### firmware/projects/qick_tprocv1_4x2_standard　·　7 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/projects/qick_tprocv1_4x2_standard/bd_2023-1.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_4x2_standard/bd_2023-1.tcl) | 工程与约束 | RFSoC4x2 tProc v1 的 4x2 设计。Vivado 2023.1 的块设计脚本，实例化并连接 2 个 V6 发生器、2 个 readout_v2、MR 与 DDR 缓冲，配置地址与时钟。 |
| [`firmware/projects/qick_tprocv1_4x2_standard/ios.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_4x2_standard/ios.xdc) | 工程与约束 | RFSoC4x2 tProc v1 的 4x2 设计。约束 PMOD 及 PL 侧 DDR4 的管脚和时钟，注释行不生效。 |
| [`firmware/projects/qick_tprocv1_4x2_standard/out/qick_4x2.bit`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_4x2_standard/out/qick_4x2.bit) | 符号链接 | RFSoC4x2 tProc v1 的 4x2 设计。链接到 ../top/top.runs/impl_1/d_1_wrapper.bit。实现后生成，加载可编程逻辑。 |
| [`firmware/projects/qick_tprocv1_4x2_standard/out/qick_4x2.hwh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_4x2_standard/out/qick_4x2.hwh) | 符号链接 | RFSoC4x2 tProc v1 的 4x2 设计。链接到 ../top/top.gen/sources_1/bd/d_1/hw_handoff/d_1.hwh。与同次构建的位流配对，供软件解析 IP 和连线。 |
| [`firmware/projects/qick_tprocv1_4x2_standard/out/qick_4x2.ltx`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_4x2_standard/out/qick_4x2.ltx) | 符号链接 | RFSoC4x2 tProc v1 的 4x2 设计。链接到 ../top/top.runs/impl_1/d_1_wrapper.ltx。启用调试探针时供 Vivado 对应信号。 |
| [`firmware/projects/qick_tprocv1_4x2_standard/proj.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_4x2_standard/proj.tcl) | 工程与约束 | RFSoC4x2 tProc v1 的 4x2 设计。Vivado 2023.1 工程入口，导入 board_files 下的 RFSoC4x2 板定义及 vect2bits_16.v。 |
| [`firmware/projects/qick_tprocv1_4x2_standard/timing.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv1_4x2_standard/timing.xdc) | 工程与约束 | RFSoC4x2 tProc v1 的 4x2 设计。约束 AXI、tProc、ADC0 倍频、DAC0 和 DDR4 间的异步关系。 |

<a id="g67"></a>

### firmware/projects/qick_tprocv2_111_standard　·　7 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/projects/qick_tprocv2_111_standard/bd_2023-1.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_111_standard/bd_2023-1.tcl) | 工程与约束 | ZCU111 tProc v2 标准版。Vivado 2023.1 的块设计脚本，实例化并连接 8 个 V6 发生器、4 个动态读出和 4 个平均缓冲，配置地址与时钟。 |
| [`firmware/projects/qick_tprocv2_111_standard/ios.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_111_standard/ios.xdc) | 工程与约束 | ZCU111 tProc v2 标准版。约束 PMOD0、PMOD1 等外部信号，注释行不生效。 |
| [`firmware/projects/qick_tprocv2_111_standard/out/qick_111.bit`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_111_standard/out/qick_111.bit) | 符号链接 | ZCU111 tProc v2 标准版。链接到 ../top/top.runs/impl_1/d_1_wrapper.bit。实现后生成，加载可编程逻辑。 |
| [`firmware/projects/qick_tprocv2_111_standard/out/qick_111.hwh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_111_standard/out/qick_111.hwh) | 符号链接 | ZCU111 tProc v2 标准版。链接到 ../top/top.gen/sources_1/bd/d_1/hw_handoff/d_1.hwh。与同次构建的位流配对，供软件解析 IP 和连线。 |
| [`firmware/projects/qick_tprocv2_111_standard/out/qick_111.ltx`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_111_standard/out/qick_111.ltx) | 符号链接 | ZCU111 tProc v2 标准版。链接到 ../top/top.runs/impl_1/d_1_wrapper.ltx。启用调试探针时供 Vivado 对应信号。 |
| [`firmware/projects/qick_tprocv2_111_standard/proj.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_111_standard/proj.tcl) | 工程与约束 | ZCU111 tProc v2 标准版。Vivado 2023.1 工程入口，绑定 ZCU111 板定义，导入 QICK IP 库。 |
| [`firmware/projects/qick_tprocv2_111_standard/timing.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_111_standard/timing.xdc) | 工程与约束 | ZCU111 tProc v2 标准版。区分 tProc 执行、定时、ADC0 倍频、AXI 与 DDR4 时钟域。 |

<a id="g68"></a>

### firmware/projects/qick_tprocv2_216_demo　·　7 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/projects/qick_tprocv2_216_demo/bd_2023-1.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_demo/bd_2023-1.tcl) | 工程与约束 | ZCU216 tProc v2 演示版。Vivado 2023.1 的块设计脚本，实例化并连接 2 个 V6、2 个 int4、mux8、mixmux8，多种读出和 7 个平均缓冲，配置地址与时钟。 |
| [`firmware/projects/qick_tprocv2_216_demo/ios.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_demo/ios.xdc) | 工程与约束 | ZCU216 tProc v2 演示版。约束 PMOD 及 CLK104 时钟 SPI 选择信号，注释行不生效。 |
| [`firmware/projects/qick_tprocv2_216_demo/out/qick_216.bit`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_demo/out/qick_216.bit) | 符号链接 | ZCU216 tProc v2 演示版。链接到 ../top/top.runs/impl_1/d_1_wrapper.bit。实现后生成，加载可编程逻辑。 |
| [`firmware/projects/qick_tprocv2_216_demo/out/qick_216.hwh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_demo/out/qick_216.hwh) | 符号链接 | ZCU216 tProc v2 演示版。链接到 ../top/top.gen/sources_1/bd/d_1/hw_handoff/d_1.hwh。与同次构建的位流配对，供软件解析 IP 和连线。 |
| [`firmware/projects/qick_tprocv2_216_demo/out/qick_216.ltx`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_demo/out/qick_216.ltx) | 符号链接 | ZCU216 tProc v2 演示版。链接到 ../top/top.runs/impl_1/d_1_wrapper.ltx。启用调试探针时供 Vivado 对应信号。 |
| [`firmware/projects/qick_tprocv2_216_demo/proj.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_demo/proj.tcl) | 工程与约束 | ZCU216 tProc v2 演示版。Vivado 2023.1 工程入口，绑定 ZCU216 板定义，导入演示用块设计。 |
| [`firmware/projects/qick_tprocv2_216_demo/timing.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_demo/timing.xdc) | 工程与约束 | ZCU216 tProc v2 演示版。分隔 ADC2、DAC2、DAC3、tProc 核心和 DDR4 时钟域。 |

<a id="g69"></a>

### firmware/projects/qick_tprocv2_216_rfbv2_standard　·　7 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/projects/qick_tprocv2_216_rfbv2_standard/bd_2023-1.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_rfbv2_standard/bd_2023-1.tcl) | 工程与约束 | ZCU216 tProc v2 射频板工程（RFB v2）。Vivado 2023.1 的块设计脚本，实例化并连接 4 个 V6、11 个 int4、1 个 mixmux8、3 个动态读出、PFB v4 及时间标记器，配置地址与时钟。 |
| [`firmware/projects/qick_tprocv2_216_rfbv2_standard/ios.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_rfbv2_standard/ios.xdc) | 工程与约束 | ZCU216 tProc v2 射频板工程（RFB v2）。约束 子卡选择、衰减器、串行接口及 CLK104 回读信号，注释行不生效。 |
| [`firmware/projects/qick_tprocv2_216_rfbv2_standard/out/qick_216_rfbv2.bit`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_rfbv2_standard/out/qick_216_rfbv2.bit) | 符号链接 | ZCU216 tProc v2 射频板工程（RFB v2）。链接到 ../top/top.runs/impl_1/d_1_wrapper.bit。实现后生成，加载可编程逻辑。 |
| [`firmware/projects/qick_tprocv2_216_rfbv2_standard/out/qick_216_rfbv2.hwh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_rfbv2_standard/out/qick_216_rfbv2.hwh) | 符号链接 | ZCU216 tProc v2 射频板工程（RFB v2）。链接到 ../top/top.gen/sources_1/bd/d_1/hw_handoff/d_1.hwh。与同次构建的位流配对，供软件解析 IP 和连线。 |
| [`firmware/projects/qick_tprocv2_216_rfbv2_standard/out/qick_216_rfbv2.ltx`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_rfbv2_standard/out/qick_216_rfbv2.ltx) | 符号链接 | ZCU216 tProc v2 射频板工程（RFB v2）。链接到 ../top/top.runs/impl_1/d_1_wrapper.ltx。启用调试探针时供 Vivado 对应信号。 |
| [`firmware/projects/qick_tprocv2_216_rfbv2_standard/proj.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_rfbv2_standard/proj.tcl) | 工程与约束 | ZCU216 tProc v2 射频板工程（RFB v2）。Vivado 2023.1 工程入口，绑定 ZCU216 板定义，装入射频子卡专用块设计和约束。 |
| [`firmware/projects/qick_tprocv2_216_rfbv2_standard/timing.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_rfbv2_standard/timing.xdc) | 工程与约束 | ZCU216 tProc v2 射频板工程（RFB v2）。约束 ADC2、DAC0、DAC2、tProc 核心及 DDR4 之间的异步关系。 |

<a id="g70"></a>

### firmware/projects/qick_tprocv2_216_standard　·　7 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/projects/qick_tprocv2_216_standard/bd_2023-1.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_standard/bd_2023-1.tcl) | 工程与约束 | ZCU216 tProc v2 标准版。Vivado 2023.1 的块设计脚本，实例化并连接 4 个 V6、11 个 int4、1 个 mixmux8、2 个动态读出、PFB v4 和 10 个平均缓冲，配置地址与时钟。 |
| [`firmware/projects/qick_tprocv2_216_standard/ios.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_standard/ios.xdc) | 工程与约束 | ZCU216 tProc v2 标准版。约束 PMOD 及 CLK104 时钟 SPI 选择信号，注释行不生效。 |
| [`firmware/projects/qick_tprocv2_216_standard/out/qick_216.bit`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_standard/out/qick_216.bit) | 符号链接 | ZCU216 tProc v2 标准版。链接到 ../top/top.runs/impl_1/d_1_wrapper.bit。实现后生成，加载可编程逻辑。 |
| [`firmware/projects/qick_tprocv2_216_standard/out/qick_216.hwh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_standard/out/qick_216.hwh) | 符号链接 | ZCU216 tProc v2 标准版。链接到 ../top/top.gen/sources_1/bd/d_1/hw_handoff/d_1.hwh。与同次构建的位流配对，供软件解析 IP 和连线。 |
| [`firmware/projects/qick_tprocv2_216_standard/out/qick_216.ltx`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_standard/out/qick_216.ltx) | 符号链接 | ZCU216 tProc v2 标准版。链接到 ../top/top.runs/impl_1/d_1_wrapper.ltx。启用调试探针时供 Vivado 对应信号。 |
| [`firmware/projects/qick_tprocv2_216_standard/proj.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_standard/proj.tcl) | 工程与约束 | ZCU216 tProc v2 标准版。Vivado 2023.1 工程入口，创建 XCZU49DR 工程，注册 IP，添加两个 XDC 并生成 d_1_wrapper。 |
| [`firmware/projects/qick_tprocv2_216_standard/timing.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_216_standard/timing.xdc) | 工程与约束 | ZCU216 tProc v2 标准版。区分核心、DAC2 定时、DAC0、ADC2 与 DDR4 等时钟域，指定触发和复位例外。 |

<a id="g71"></a>

### firmware/projects/qick_tprocv2_2x4_standard　·　12 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/projects/qick_tprocv2_2x4_standard/bd_2023-1.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_2x4_standard/bd_2023-1.tcl) | 工程与约束 | RFSoC4x2 tProc v2 的 2x4 设计。Vivado 2023.1 的块设计脚本，实例化并连接 4 个 V6 发生器、2 个动态读出、2 个平均缓冲，配置地址与时钟。 |
| [`firmware/projects/qick_tprocv2_2x4_standard/ios.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_2x4_standard/ios.xdc) | 工程与约束 | RFSoC4x2 tProc v2 的 2x4 设计。约束 PMOD 及 PL 侧 DDR4 的管脚和时钟，注释行不生效。 |
| [`firmware/projects/qick_tprocv2_2x4_standard/out/bd_2023-1.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_2x4_standard/out/bd_2023-1.tcl) | 符号链接 | RFSoC4x2 tProc v2 的 2x4 设计。链接到上一级的 bd_2023-1.tcl，便于集中访问工程输入。 |
| [`firmware/projects/qick_tprocv2_2x4_standard/out/ios.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_2x4_standard/out/ios.xdc) | 符号链接 | RFSoC4x2 tProc v2 的 2x4 设计。链接到上一级的 ios.xdc，便于集中访问工程输入。 |
| [`firmware/projects/qick_tprocv2_2x4_standard/out/proj.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_2x4_standard/out/proj.tcl) | 符号链接 | RFSoC4x2 tProc v2 的 2x4 设计。链接到上一级的 proj.tcl，便于集中访问工程输入。 |
| [`firmware/projects/qick_tprocv2_2x4_standard/out/qick_2x4.bit`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_2x4_standard/out/qick_2x4.bit) | 符号链接 | RFSoC4x2 tProc v2 的 2x4 设计。链接到 ../top/top.runs/impl_1/d_1_wrapper.bit。实现后生成，加载可编程逻辑。 |
| [`firmware/projects/qick_tprocv2_2x4_standard/out/qick_2x4.hwh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_2x4_standard/out/qick_2x4.hwh) | 符号链接 | RFSoC4x2 tProc v2 的 2x4 设计。链接到 ../top/top.gen/sources_1/bd/d_1/hw_handoff/d_1.hwh。与同次构建的位流配对，供软件解析 IP 和连线。 |
| [`firmware/projects/qick_tprocv2_2x4_standard/out/qick_2x4.ltx`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_2x4_standard/out/qick_2x4.ltx) | 符号链接 | RFSoC4x2 tProc v2 的 2x4 设计。链接到 ../top/top.runs/impl_1/d_1_wrapper.ltx。启用调试探针时供 Vivado 对应信号。 |
| [`firmware/projects/qick_tprocv2_2x4_standard/out/timing.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_2x4_standard/out/timing.xdc) | 符号链接 | RFSoC4x2 tProc v2 的 2x4 设计。链接到上一级的 timing.xdc，便于集中访问工程输入。 |
| [`firmware/projects/qick_tprocv2_2x4_standard/out/timing_summary_routed.rpt`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_2x4_standard/out/timing_summary_routed.rpt) | 符号链接 | RFSoC4x2 tProc v2 的 2x4 设计。链接到布线后的时序汇总报告，需先完成实现。 |
| [`firmware/projects/qick_tprocv2_2x4_standard/proj.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_2x4_standard/proj.tcl) | 工程与约束 | RFSoC4x2 tProc v2 的 2x4 设计。Vivado 2023.1 工程入口，从 board_files 引入 RFSoC4x2，载入 2x4 块设计。 |
| [`firmware/projects/qick_tprocv2_2x4_standard/timing.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_2x4_standard/timing.xdc) | 工程与约束 | RFSoC4x2 tProc v2 的 2x4 设计。分隔核心、定时、AXI、ADC0 倍频、DAC2 及 DDR4 时钟域。 |

<a id="g72"></a>

### firmware/projects/qick_tprocv2_4x2_standard　·　7 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/projects/qick_tprocv2_4x2_standard/bd_2023-1.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_4x2_standard/bd_2023-1.tcl) | 工程与约束 | RFSoC4x2 tProc v2 的 4x2 设计。Vivado 2023.1 的块设计脚本，实例化并连接 2 个 V6、3 个动态读出、2 个平均缓冲、1 个加权缓冲及时间标记器，配置地址与时钟。 |
| [`firmware/projects/qick_tprocv2_4x2_standard/ios.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_4x2_standard/ios.xdc) | 工程与约束 | RFSoC4x2 tProc v2 的 4x2 设计。约束 PMOD 及 PL 侧 DDR4 的管脚和时钟，注释行不生效。 |
| [`firmware/projects/qick_tprocv2_4x2_standard/out/qick_4x2.bit`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_4x2_standard/out/qick_4x2.bit) | 符号链接 | RFSoC4x2 tProc v2 的 4x2 设计。链接到 ../top/top.runs/impl_1/d_1_wrapper.bit。实现后生成，加载可编程逻辑。 |
| [`firmware/projects/qick_tprocv2_4x2_standard/out/qick_4x2.hwh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_4x2_standard/out/qick_4x2.hwh) | 符号链接 | RFSoC4x2 tProc v2 的 4x2 设计。链接到 ../top/top.gen/sources_1/bd/d_1/hw_handoff/d_1.hwh。与同次构建的位流配对，供软件解析 IP 和连线。 |
| [`firmware/projects/qick_tprocv2_4x2_standard/out/qick_4x2.ltx`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_4x2_standard/out/qick_4x2.ltx) | 符号链接 | RFSoC4x2 tProc v2 的 4x2 设计。链接到 ../top/top.runs/impl_1/d_1_wrapper.ltx。启用调试探针时供 Vivado 对应信号。 |
| [`firmware/projects/qick_tprocv2_4x2_standard/proj.tcl`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_4x2_standard/proj.tcl) | 工程与约束 | RFSoC4x2 tProc v2 的 4x2 设计。Vivado 2023.1 工程入口，从 board_files 引入 RFSoC4x2，载入 4x2 块设计。 |
| [`firmware/projects/qick_tprocv2_4x2_standard/timing.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/projects/qick_tprocv2_4x2_standard/timing.xdc) | 工程与约束 | RFSoC4x2 tProc v2 的 4x2 设计。分隔核心、定时、AXI、ADC0 倍频、DAC2 及 DDR4 时钟域。 |

<a id="g73"></a>

### firmware/testbench　·　57 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`firmware/testbench/qick_testbench/qick_testbench.xpr`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/qick_testbench.xpr) | 工程与约束 | Vivado 2023.1 仿真工程，指定 sim_1、tb_qick 顶层、RTL 仿真模型、所需 IP、波形窗口配置及源码。 |
| [`firmware/testbench/qick_testbench/soccfg.json`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/soccfg.json) | 配置与数据 | 供离线编译的 ZCU216 单发生器、单读出配置快照，记录实际程序所需的频率、数据宽度、端口和缓冲深度。软件版本标为 0.2.367。 |
| [`firmware/testbench/qick_testbench/src/tb/axi_mst_0/axi_mst_0.veo`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/axi_mst_0/axi_mst_0.veo) | IP 配置与模板 | AXI Verification IP 主机的 Verilog 例化模板，展示如何映射 AXI4-Lite 信号。 |
| [`firmware/testbench/qick_testbench/src/tb/axi_mst_0/axi_mst_0.vho`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/axi_mst_0/axi_mst_0.vho) | IP 配置与模板 | 同一 AXI 验证主机的 VHDL 组件声明和例化模板。 |
| [`firmware/testbench/qick_testbench/src/tb/axi_mst_0/axi_mst_0.xci`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/axi_mst_0/axi_mst_0.xci) | IP 配置与模板 | Vivado AXI VIP 1.1 的配置，指定 AXI4-Lite 主机的读写能力、协议和接口宽度。 |
| [`firmware/testbench/qick_testbench/src/tb/axi_mst_0/axi_mst_0.xml`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/axi_mst_0/axi_mst_0.xml) | IP 配置与模板 | axi_mst_0 的 IP 元数据，记录接口、端口和参数等工具可读信息。 |
| [`firmware/testbench/qick_testbench/src/tb/axi_mst_0/axi_mst_0_ooc.xdc`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/axi_mst_0/axi_mst_0_ooc.xdc) | 工程与约束 | AXI VIP 独立编译所用时钟约束，给 aclk 指定 10 ns 周期。 |
| [`firmware/testbench/qick_testbench/src/tb/model_DAC_ADC.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/model_DAC_ADC.sv) | HDL 源码 | 在仿真时刻记录 DAC 数据，按 ADC 时钟做零阶保持或两点线性估算，并限幅到输出位宽。 |
| [`firmware/testbench/qick_testbench/src/tb/qick_dut.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/qick_dut.sv) | HDL 源码 | 单路被测系统。实例化 tProc、跨时钟模块、指令转换、V6 信号源、动态读出和平均缓冲。m2 反馈有效位及数据未接回。 |
| [`firmware/testbench/qick_testbench/src/tb/tb_qick.sv`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/tb_qick.sv) | HDL 源码 | 仿真顶层。选择测试名和输出路径，生成时钟，连接 DUT 与收发模型，给数字回环加 250 ns 假定延迟。 |
| [`firmware/testbench/qick_testbench/src/tb/tb_qick_behav.wcfg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/tb_qick_behav.wcfg) | 配置与数据 | XSim 波形窗口布局，配置层次信号、显示和缩放。实际运行产生的波形数据另存为 .wdb。 |
| [`firmware/testbench/qick_testbench/src/tb/tb_qick_stimuli.svh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/tb_qick_stimuli.svh) | HDL 源码 | 创建 AXI VIP 主机、装载存储内容、复位和启动处理器、触发缓冲读回。按测试名调整时间、读取长度及背压。 |
| [`firmware/testbench/qick_testbench/src/tb/tb_qick_tasks.svh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/tb_qick_tasks.svh) | HDL 源码 | 定义总线读写、PMEM/WMEM/DMEM 初始化、I/Q 包络流装载、读出配置及模拟器控制等任务。 |
| [`firmware/testbench/qick_testbench/src/tb/test_basic_pulses/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_basic_pulses/README) | README | 用例说明。复现多脉冲演示，适合检查平顶、任意包络、恒幅和相位切换。 |
| [`firmware/testbench/qick_testbench/src/tb/test_basic_pulses/dmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_basic_pulses/dmem.mem) | 配置与数据 | 基础多脉冲。初始数据存储器。只列出一个 32 位零字，不代表整块 RAM 已清零。 |
| [`firmware/testbench/qick_testbench/src/tb/test_basic_pulses/pmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_basic_pulses/pmem.mem) | 配置与数据 | 基础多脉冲。供 $readmemh 装入指令 RAM 的 27 行十六进制程序。 |
| [`firmware/testbench/qick_testbench/src/tb/test_basic_pulses/sg_0.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_basic_pulses/sg_0.mem) | 配置与数据 | 基础多脉冲。通道 0 的 1920 对十进制 I,Q 样点，按顺序写入信号源包络存储器。 |
| [`firmware/testbench/qick_testbench/src/tb/test_basic_pulses/wmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_basic_pulses/wmem.mem) | 配置与数据 | 基础多脉冲。共 9 行波形参数字，字段顺序为配置、长度、增益、包络地址、相位、频率。 |
| [`firmware/testbench/qick_testbench/src/tb/test_fast_short_pulses/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_fast_short_pulses/README) | README | 用例说明。连续调度 20 个尽可能短的脉冲，供观察紧凑调度。 |
| [`firmware/testbench/qick_testbench/src/tb/test_fast_short_pulses/dmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_fast_short_pulses/dmem.mem) | 配置与数据 | 最短脉冲序列。初始数据存储器。只列出一个 32 位零字，不代表整块 RAM 已清零。 |
| [`firmware/testbench/qick_testbench/src/tb/test_fast_short_pulses/pmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_fast_short_pulses/pmem.mem) | 配置与数据 | 最短脉冲序列。供 $readmemh 装入指令 RAM 的 58 行十六进制程序。 |
| [`firmware/testbench/qick_testbench/src/tb/test_fast_short_pulses/sg_0.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_fast_short_pulses/sg_0.mem) | 配置与数据 | 最短脉冲序列。通道 0 的 1024 对十进制 I,Q 样点，按顺序写入信号源包络存储器。 |
| [`firmware/testbench/qick_testbench/src/tb/test_fast_short_pulses/wmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_fast_short_pulses/wmem.mem) | 配置与数据 | 最短脉冲序列。共 3 行波形参数字，字段顺序为配置、长度、增益、包络地址、相位、频率。 |
| [`firmware/testbench/qick_testbench/src/tb/test_issue359/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_issue359/README) | README | 用例说明。复现 #359。对应 notebook 编排 PA、PB、NOP 和寄存器读写。 |
| [`firmware/testbench/qick_testbench/src/tb/test_issue359/dmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_issue359/dmem.mem) | 配置与数据 | 问题 #359。初始数据存储器。只列出一个 32 位零字，不代表整块 RAM 已清零。 |
| [`firmware/testbench/qick_testbench/src/tb/test_issue359/pmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_issue359/pmem.mem) | 配置与数据 | 问题 #359。供 $readmemh 装入指令 RAM 的 19 行十六进制程序。 |
| [`firmware/testbench/qick_testbench/src/tb/test_issue359/sg_0.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_issue359/sg_0.mem) | 配置与数据 | 问题 #359。仅一行 0,0，给通道 0 的包络加载任务提供占位 I/Q 点。 |
| [`firmware/testbench/qick_testbench/src/tb/test_issue359/wmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_issue359/wmem.mem) | 配置与数据 | 问题 #359。波形描述文件仅有注释和字段名，未提供有效波形记录。 |
| [`firmware/testbench/qick_testbench/src/tb/test_issue361/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_issue361/README) | README | 用例说明。复现 #361。配合激励文件周期性改变读回 tready，观察缓冲输出的背压行为。 |
| [`firmware/testbench/qick_testbench/src/tb/test_issue361/dmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_issue361/dmem.mem) | 配置与数据 | 问题 #361。初始数据存储器。只列出一个 32 位零字，不代表整块 RAM 已清零。 |
| [`firmware/testbench/qick_testbench/src/tb/test_issue361/pmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_issue361/pmem.mem) | 配置与数据 | 问题 #361。供 $readmemh 装入指令 RAM 的 20 行十六进制程序。 |
| [`firmware/testbench/qick_testbench/src/tb/test_issue361/sg_0.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_issue361/sg_0.mem) | 配置与数据 | 问题 #361。通道 0 的 960 对十进制 I,Q 样点，按顺序写入信号源包络存储器。 |
| [`firmware/testbench/qick_testbench/src/tb/test_issue361/wmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_issue361/wmem.mem) | 配置与数据 | 问题 #361。共 2 行波形参数字，字段顺序为配置、长度、增益、包络地址、相位、频率。 |
| [`firmware/testbench/qick_testbench/src/tb/test_issue53/dmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_issue53/dmem.mem) | 配置与数据 | 问题 #53 的连续调度。初始数据存储器。只列出一个 32 位零字，不代表整块 RAM 已清零。 |
| [`firmware/testbench/qick_testbench/src/tb/test_issue53/pmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_issue53/pmem.mem) | 配置与数据 | 问题 #53 的连续调度。供 $readmemh 装入指令 RAM 的 108 行十六进制程序。 |
| [`firmware/testbench/qick_testbench/src/tb/test_issue53/sg_0.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_issue53/sg_0.mem) | 配置与数据 | 问题 #53 的连续调度。通道 0 的 320 对十进制 I,Q 样点，按顺序写入信号源包络存储器。 |
| [`firmware/testbench/qick_testbench/src/tb/test_issue53/wmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_issue53/wmem.mem) | 配置与数据 | 问题 #53 的连续调度。共 7 行波形参数字，字段顺序为配置、长度、增益、包络地址、相位、频率。 |
| [`firmware/testbench/qick_testbench/src/tb/test_many_envelopes/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_many_envelopes/README) | README | 用例说明。比较高斯、余弦、三角和 DRAG 等包络。 |
| [`firmware/testbench/qick_testbench/src/tb/test_many_envelopes/dmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_many_envelopes/dmem.mem) | 配置与数据 | 多包络。初始数据存储器。只列出一个 32 位零字，不代表整块 RAM 已清零。 |
| [`firmware/testbench/qick_testbench/src/tb/test_many_envelopes/pmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_many_envelopes/pmem.mem) | 配置与数据 | 多包络。供 $readmemh 装入指令 RAM 的 25 行十六进制程序。 |
| [`firmware/testbench/qick_testbench/src/tb/test_many_envelopes/sg_0.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_many_envelopes/sg_0.mem) | 配置与数据 | 多包络。通道 0 的 4800 对十进制 I,Q 样点，按顺序写入信号源包络存储器。 |
| [`firmware/testbench/qick_testbench/src/tb/test_many_envelopes/wmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_many_envelopes/wmem.mem) | 配置与数据 | 多包络。共 8 行波形参数字，字段顺序为配置、长度、增益、包络地址、相位、频率。 |
| [`firmware/testbench/qick_testbench/src/tb/test_qubit_emulator/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_qubit_emulator/README) | README | 用例说明。标记扫频测试意图，当前顶层的模拟器到 ADC 切换分支仍被注释。 |
| [`firmware/testbench/qick_testbench/src/tb/test_qubit_emulator/dmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_qubit_emulator/dmem.mem) | 配置与数据 | 量子位模拟器扫频。初始数据存储器。只列出一个 32 位零字，不代表整块 RAM 已清零。 |
| [`firmware/testbench/qick_testbench/src/tb/test_qubit_emulator/pmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_qubit_emulator/pmem.mem) | 配置与数据 | 量子位模拟器扫频。供 $readmemh 装入指令 RAM 的 33 行十六进制程序。 |
| [`firmware/testbench/qick_testbench/src/tb/test_qubit_emulator/sg_0.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_qubit_emulator/sg_0.mem) | 配置与数据 | 量子位模拟器扫频。通道 0 的 1920 对十进制 I,Q 样点，按顺序写入信号源包络存储器。 |
| [`firmware/testbench/qick_testbench/src/tb/test_qubit_emulator/wmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_qubit_emulator/wmem.mem) | 配置与数据 | 量子位模拟器扫频。共 2 行波形参数字，字段顺序为配置、长度、增益、包络地址、相位、频率。 |
| [`firmware/testbench/qick_testbench/src/tb/test_randomized_benchmarking/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_randomized_benchmarking/README) | README | 用例说明。随机基准测试的示例激励，可结合 RB_tProc_v2_experiment.ipynb 阅读。 |
| [`firmware/testbench/qick_testbench/src/tb/test_randomized_benchmarking/dmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_randomized_benchmarking/dmem.mem) | 配置与数据 | 随机基准测试。初始数据存储器。只列出一个 32 位零字，不代表整块 RAM 已清零。 |
| [`firmware/testbench/qick_testbench/src/tb/test_randomized_benchmarking/pmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_randomized_benchmarking/pmem.mem) | 配置与数据 | 随机基准测试。供 $readmemh 装入指令 RAM 的 211 行十六进制程序。 |
| [`firmware/testbench/qick_testbench/src/tb/test_randomized_benchmarking/sg_0.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_randomized_benchmarking/sg_0.mem) | 配置与数据 | 随机基准测试。通道 0 的 320 对十进制 I,Q 样点，按顺序写入信号源包络存储器。 |
| [`firmware/testbench/qick_testbench/src/tb/test_randomized_benchmarking/wmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_randomized_benchmarking/wmem.mem) | 配置与数据 | 随机基准测试。共 13 行波形参数字，字段顺序为配置、长度、增益、包络地址、相位、频率。 |
| [`firmware/testbench/qick_testbench/src/tb/test_tproc_basic/README`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_tproc_basic/README) | README | 用例说明。配合激励文件强制改变绝对时间及参考时间，观察边界附近的行为。 |
| [`firmware/testbench/qick_testbench/src/tb/test_tproc_basic/dmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_tproc_basic/dmem.mem) | 配置与数据 | tProc 基本功能。初始数据存储器。只列出一个 32 位零字，不代表整块 RAM 已清零。 |
| [`firmware/testbench/qick_testbench/src/tb/test_tproc_basic/pmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_tproc_basic/pmem.mem) | 配置与数据 | tProc 基本功能。供 $readmemh 装入指令 RAM 的 300 行十六进制程序。 |
| [`firmware/testbench/qick_testbench/src/tb/test_tproc_basic/sg_0.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_tproc_basic/sg_0.mem) | 配置与数据 | tProc 基本功能。仅一行 0,0，给通道 0 的包络加载任务提供占位 I/Q 点。 |
| [`firmware/testbench/qick_testbench/src/tb/test_tproc_basic/wmem.mem`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/firmware/testbench/qick_testbench/src/tb/test_tproc_basic/wmem.mem) | 配置与数据 | tProc 基本功能。波形描述文件仅有注释和字段名，未提供有效波形记录。 |

<a id="g74"></a>

### hardware　·　5 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`hardware/README.md`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/hardware/README.md) | README | ZCU111 原型 RF 前端资料说明，历史版本文字需和当前板卡、子卡资料分别核对。 |
| [`hardware/ZCU111_v1/RF Board Schematic V1.pdf`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/hardware/ZCU111_v1/RF%20Board%20Schematic%20V1.pdf) | 图片与附件 | ZCU111 第 1 版射频前端电路原理图，供核对模拟链路与芯片间接线。 |
| [`hardware/ZCU111_v2/README.md`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/hardware/ZCU111_v2/README.md) | README | 前端 V2 装配更改。记录 C518、R84 和 ADC 振荡吸波处理，是查看相应原理图的补充。 |
| [`hardware/ZCU111_v2/RF Board Schematic V2.pdf`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/hardware/ZCU111_v2/RF%20Board%20Schematic%20V2.pdf) | 图片与附件 | ZCU111 第 2 版射频前端电路原理图，供核对模拟链路与芯片间接线。结合本目录的装配修订阅读。 |
| [`hardware/ZCU111_v2/RF_Gen4.zip`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/hardware/ZCU111_v2/RF_Gen4.zip) | 图片与附件 | V2 目录的硬件制造资料归档，按目录说明识别，未逐项拆解归档。 |

<a id="g75"></a>

### pyro4　·　6 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`pyro4/00_nameserver.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/pyro4/00_nameserver.ipynb) | Notebook | 第一步，运行名称服务。为后续代理注册和查找提供约定的地址与名称空间。 含 3 个代码单元。 |
| [`pyro4/01_server.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/pyro4/01_server.ipynb) | Notebook | 第二步，在板上创建实际控制对象，向名称服务注册远端接口。 含 2 个代码单元。 |
| [`pyro4/02_client.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/pyro4/02_client.ipynb) | Notebook | 第三步，用代理取回硬件配置并在客户端调用，和本地使用 QickSoc 的方式对照。 含 5 个代码单元。 |
| [`pyro4/nameserver.sh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/pyro4/nameserver.sh) | 其他代码 | 通过 shell 启动 Pyro 名称服务的示例，只在受信任环境内查看配置。 |
| [`pyro4/pyro_service.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/pyro4/pyro_service.py) | Python | 自动启动名称服务和板上代理的示例。内含 4x2 镜像、rfsoc 名称及 8000 端口等特定设置。 |
| [`pyro4/qick_pyro.service`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/pyro4/qick_pyro.service) | 配置与数据 | systemd 常驻模板。检查用户、解释器、服务路径和重启策略后再按实验环境部署。 |

<a id="g76"></a>

### aws　·　7 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`aws/README.md`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/aws/README.md) | README | SideQICK 概览，解释云端队列、用户侧与板上客户端的分工及配置目录。 |
| [`aws/aws_demo.ipynb`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/aws/aws_demo.ipynb) | Notebook | 按步骤展示配置、设备和用户注册、工作负载提交及结果获取，需要已经部署的队列服务。 含 11 个代码单元。 |
| [`aws/config.template`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/aws/config.template) | 配置与数据 | 用户、设备与服务配置样板。填入部署所对应的标识后供客户端读取。 |
| [`aws/qick.service`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/aws/qick.service) | 配置与数据 | 板上设备客户端的 systemd 单元，给出服务安装与启动关系。 |
| [`aws/qick_client.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/aws/qick_client.py) | Python | QickClient 接受设备端任务，获取程序、运行测量并回传结果。重点读 start_workload、_run_workload。 |
| [`aws/start_qick_client.sh`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/aws/start_qick_client.sh) | 其他代码 | 载入系统环境，启动 qick_client.py 并记录进程号，配合服务管理。 |
| [`aws/user_client.py`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/aws/user_client.py) | Python | 用户与管理员接口。CognitoAuth 管认证，WorkloadManager 写入程序并读取结果，UserClient 访问队列服务。 |

<a id="g77"></a>

### graphics　·　6 项

| 仓库相对路径 | 类型 | 用途与阅读线索 |
|---|---|---|
| [`graphics/QCE2023_banner.svg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/graphics/QCE2023_banner.svg) | 图片与附件 | QCE 2023 使用的横幅矢量素材。 |
| [`graphics/QICK.jpg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/graphics/QICK.jpg) | 图片与附件 | 项目展示照片，供介绍整体硬件外观。 |
| [`graphics/ZCU216Board.jpg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/graphics/ZCU216Board.jpg) | 图片与附件 | ZCU216 板卡照片。精确通道映射需回查板卡配置。 |
| [`graphics/logoQICK.svg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/graphics/logoQICK.svg) | 图片与附件 | 首页引用的 QICK 矢量标志。 |
| [`graphics/qsystem-readout.png`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/graphics/qsystem-readout.png) | 图片与附件 | 量子系统读出示意图的位图版本。 |
| [`graphics/qsystem-readout.svg`](https://github.com/openquantumhardware/qick/blob/5fd628dc8e0ceb6bb03ade43b7024a10e3e6191d/graphics/qsystem-readout.svg) | 图片与附件 | 量子系统读出示意图的矢量版本，可放大核对示意连接。 |

[返回开篇](#ch01)　·　[返回逐文件目录](#ch14)
