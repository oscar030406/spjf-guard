[English](README.md) | **简体中文**

# 《预测驱动的非抢占调度与有界插队：逐任务的等待保证》的代码和数据

Yazhou Guo, Zexin Lin, Chengyang Huo, Yurong Song. Prediction-Driven Non-Preemptive Scheduling with
Bounded Overtaking: A Per-Job Wait Guarantee. *Mathematics* **2026**, 14(21), 4020。
论文：<https://doi.org/10.3390/math14214020>。存档：Zenodo 1.1.0-revision 版，
<https://doi.org/10.5281/zenodo.23643805>（全部版本：<https://doi.org/10.5281/zenodo.23035899>）。

本文是英文 [README](README.md) 的简要版。逐表逐图的来源、运行时间和可复现范围以英文版为准。

## 论文的结论

共享评测机每台一次跑一份提交，开始后不中断。先跑预测时间短的提交能缩短平均等待，但预测一旦出错，
某个任务可能被一次次挤到后面。论文给每个任务一条单独的保证：

- **一个恒等式。** 在 `k` 台不抢占、不空闲、时间上限为 `L` 的服务器上，一个任务比先来先服务多等的时间，
  等于插到它前面的净工作量除以 `k`，误差不超过 `(2 - 2/k) L`，这个误差界是紧的。
- **一个能套在任意调度器外面的守卫。** 它限制能插到每个任务前面的工作量。无论到达顺序和预测怎样，
  每个任务比先来先服务最多多等 `G` 秒，`G` 由运营者选。
- **在留出数据上的检验。** 方法冻结之后才打开三个学期的数据。在最高负载下，承诺 600 秒的守卫保住了
  最短任务优先在截止前 99 分位模拟等待上所得降幅的 0.894（按班级和学期重抽样的区间是 0.116–0.933）。
  负载超过满载后，收益变小。在第二个平台上，以目标负载的两倍运行时，承诺成立，但没有出现收益。

## 仓库里有什么

| 路径 | 内容 |
|---|---|
| `src/spjf_guard/` | 跑主实验的 Python 包：排队模拟器、数据读取、特征、运行时间预测、回放和制表 |
| `scripts/` | 流水线各步的命令 |
| `configs/` | 各项实验设置，`main.yaml` 是主实验 |
| `tests/` | 单元测试和性质测试 |
| `formal/` | 第 6 节主要结果的 Lean 4 证明 |
| `evidence/` | 主流水线以外的各项研究，一个研究一个文件夹 |
| `outputs/` | 论文报告的结果表 |
| `data/` | 只有 `data/README.md`：每个数据集的下载地址、存放路径和校验值 |
| `docs/` | 留出数据的运行步骤和读取记录，以及论文引用的设计决定 |
| `prechecks/` | 脚本从这里导入的两个模块 |
| `protocol_lock*.json` | 方法冻结时代码、配置和输入的哈希 |
| `GENERATED.md` | 每个生成文件的来源、生成命令和检查命令 |
| `MANIFEST.sha256` | 每个文件的 SHA-256 |

tag `v1.1.0-revision` 和 Zenodo 存档的文件相同。`main` 分支另外加了已发表论文的引用信息、中文 README，
以及核对论文数字的脚本的最终版。

## 数据

仓库不含原始数据集。它们都由第三方公开发布，不需要签访问协议：CodeBench、ACcoding、OULAD、
Azure Functions 2021、Intel Netbatch 2012、LPC-EGEE 2004 和 Mozilla Firefox CI。下载地址和许可见
英文 README 的 “Datasets” 一节，存放路径和校验值见 `data/README.md`。

## 快速开始

需要 Python 3.12 和 [uv](https://docs.astral.sh/uv/)。论文报告的运行在 Windows 11 x86-64 上完成。

1. 安装依赖：

   ```bash
   uv sync --extra dev
   export UV="env -u PYTHONHOME -u PYTHONPATH -u UV_INTERNAL__PYTHONHOME \
     NUMBA_NUM_THREADS=4 OMP_NUM_THREADS=4 uv run --no-sync"
   ```

2. 不下载数据，先检查安装：

   ```bash
   $UV python -m pytest -q -m "not slow and not crosscheck"
   ```

3. 按 `data/README.md` 下载数据并核对校验值。
4. 按英文 README 的 “Instructions to replicators” 逐步运行。整条开发流水线约需 41 小时和 30 GB 磁盘。
5. 检查 Lean 证明，这一步不需要数据：

   ```bash
   cd formal
   lake exe cache get
   lake build
   ```

## 许可和引用

代码用 MIT 许可（`LICENSE`）。各数据集沿用发布者的许可。引用时请引用论文和本存档，机器可读的格式见
`CITATION.cff`。
