# softmax 读取器能检索多长的更新记录？

[English](README.md)

一条通知规则从发送电子邮件改为发送短信。新旧两条记录都还在文件里，它们与问题之间隔着许多无关的修改。如果模型只能通过带噪声的加权平均值读取文件，它能找到最后生效的规则吗？

[论文](paper.pdf) · [LaTeX 源文件](paper.tex) · [重新生成 PDF](BUILD.md) · [Lean 核验范围](PROOFS.md) · [校验和](SHA256SUMS)

已有研究给出了重复联想回忆、近因机制和对最近一次匹配的硬查找方法。这里我们研究在**注意力头的总调用次数相同**、得分跨度有界、每次返回的绝对误差限固定时，读取器能处理的历史长度的上下界。版本 1.0.1 使用 JMLR 预印本样式呈现全文，数学内容可搜索，参考文献附有链接。结果、实验记录和 Lean 证明均未改变。[初版](https://github.com/Myles-AI-Research/robust-latest-read/releases/tag/v1.0.0)和[纯文本](paper.txt)仍可获取。

| 读取器 | 调用 2H 次时能稳健处理的长度 | 每个头达到该结果的充分输出宽度 |
|---|---|---|
| 并行，包括随机化方案 | Θ(H) | 1 |
| 分两批，确定性 | Θ(H²) | 1 |
| 分两批，随机化 | Θ(H² log H) | O(log log H) |

表中假定记录是局部且不可变的，没有额外访问途径，得分跨度为 log(256n)，值在 [−1,1] 内，误差限固定且满足 0 < ε ≤ 1/8。随机化方案要求对每个固定输入，在**所有知晓随机种子的误差**下，成功概率至少为 2/3。双重对数这一改进体现在渐近阶上，常数较大。较简单的后缀构造使用 O(log H) 个坐标。宽度为一时，随机化方案的下界为 Ω(H² log H / log log H)。在此宽度下，该下界是否紧仍是本文未解决的问题。

**一项会改变结果的约束。** 对二元任务，若采用固定 r 维的点积键，在 r 固定时得到的阶为 Θ(H (log H)^((r−1)/2))。维度随规模增长的构造假定显式给出局部特征和路由。本文没有给出一般 Transformer 的下界。

**一个值得保留的反例。** 长度为 1,024 时，原来的并行压力测试得分为 352/1,024。采用相同的 32 个头、11 个坐标和 1/32 的误差半径，一种带符号循环码可以解决所有输入。改变训练数据的混合比例后，两个训练过的读取器的表现排名也发生了逆转，两者均调用八次。在文本日志中，两轮硬选择精确复现了预测出的最后一个匹配项，连错误也一并复现。

## 复现

快速核对时，请安装 NumPy 并运行 `python -B verify.py`。如果只需生成 PDF，请按 [BUILD.md](BUILD.md) 操作。下方的 PDF 选项要求 PATH 中有 Tectonic。如果本地缺少指定版本的官方样式文件，程序会自动获取。

如需运行全部实验，请在新环境中使用 CPython 3.13。记录的版本见 [requirements.txt](requirements.txt)。使用 PyTorch 2.8.0 的 CPU 版本即可。请在本目录中运行，并另设一个可写的目录用于缓存数据。

```sh
python -m pip install -r requirements.txt
python -B verify.py
python -B verify.py --pdf
python -B verify.py --train --text ../latest-read-data
```

安装后的第一条命令只需要 NumPy 和 Python。它会核对清单中所有 SHA-256 摘要，运行有理数检查、独立的直接归一化计算、数值探测和压力测试扫描，并读取实验日志。PDF 选项会在临时目录中重新生成并检查论文，报告文件字节是否一致。训练选项会在 CPU 上重跑三个训练程序，比对计时以外的全部结果。文本选项会获取两个公开数据集，核对其预先指定的哈希值，并运行两项文本测试。已有的缓存文件也会在使用前接受检查。数值结果可能受数值库和硬件影响。如有不一致，请对照原始日志。计时和 PDF 字节均可能有所不同。

### Lean

请使用已有的 Lake 项目，其中应已构建好 mathlib v4.33.1。以下是在装有 elan、Git 和 Python 的机器上的一种配置方法。检出的项目应与本目录分开。

```sh
git clone --depth 1 --branch v4.33.1 https://github.com/leanprover-community/mathlib4.git ../mathlib4
(cd ../mathlib4 && lake exe cache get)
python -B verify_lean.py ../mathlib4 --replay
```

核验程序会使用全新的临时输出目录，从给定项目中定位 Lean，编译 15 个源码模块，并用随附的内核工具重放新增声明。如果项目已提供指定版本的 mathlib，则无需另行检出项目或安装依赖。参见[实际日志](lean.log)和[证明清单](PROOFS.md)。完整的概率与几何论证中，有些部分只在论文中给出。

### 可以单独运行哪些程序？

| 文件 | 用途 |
|---|---|
| [check.py](check.py)、[audit.py](audit.py) | 有理数裕量、枢轴枚举、嵌套分桶、标量与秩二探测。第二个程序独立重建稠密归一化求和结果。 |
| [controls.py](controls.py)、[controls.log](controls.log) | 最初的定向噪声扫描和一个半精度溢出示例。 |
| [narrow.py](narrow.py)、[narrow.log](narrow.log) | 仅在对数空间中模拟理想的层级竞赛。一次试验中出现的尾部失败在概率界允许的范围内。 |
| [learn.py](learn.py)、[learn.jsonl](learn.jsonl)、[summary.py](summary.py) | 各方案共用经训练的匹配器，读取器固定，同时记录位置和载荷指标。运行 `python summary.py` 获取汇总结果，并逐行查看各个种子的结果。 |
| [network.py](network.py)、[network.jsonl](network.jsonl)、[dense.jsonl](dense.jsonl) | 成对的点积读取器，各含 10,340 个参数，以最终载荷为训练目标。运行 `python network_summary.py` 和 `python network_summary.py dense.jsonl`。计数依次对应并行、自适应、移除反馈、无噪声并行、无噪声自适应。计时数组依次记录投影、缓存读取和完整前向传播的耗时，每对中并行方案在前。 |
| [text.py](text.py)、[transfer.py](transfer.py) | BANKING77 模拟日志、LongMemEval 证据选择，以及按整个意图类别留出的测试。[文本结果](text.log)和[迁移结果](transfer.log)保留了失败行的标识符。 |
| [typeset.py](typeset.py)、[build.py](build.py)、[check_pdf.py](check_pdf.py) | 获取经过核验的上游样式文件，编译[英文稿件](paper.tex)并检查 PDF。参见[构建说明](BUILD.md)。 |

测试使用新生成的数值键，以及编排进日志的人类话语。LongMemEval 仅用于探测证据选择能力。stick 和 sieve 对照实现了得分层面的规则，没有复现训练过程或已发表的系统。与 NeurIPS 2026 论文 Sieve 的比较仅依据[官方条目与摘要](https://neurips.cc/virtual/2026/poster/148318)以及[早期稿件](https://openreview.net/pdf/7ef6640a658739a2b1e5f0e8f1e61ad6b730446f.pdf)中的材料。由于未能完整访问[最终的 OpenReview 记录](https://openreview.net/forum?id=yhRk81TgYO)，对研究优先权的判断受到限制。

## 致谢与复用

本工作在 AI 辅助下完成，包含自行实现的测试和证明。前人工作以及对 [Xie 等人](https://arxiv.org/abs/2612.12433)、[Tan 等人](https://arxiv.org/abs/2410.17980) 和 [Brösamle](https://arxiv.org/abs/2609.25802) 的讨论见论文。本工作未经过外部同行评审。

- 项目原创的 Python 和 Lean 源文件及可运行的命令片段采用 [MIT](LICENSE) 许可。AI4Math 稿件辅助工具 `build.py`、`check_pdf.py` 和空白模板另附 [MIT 声明](STYLE-LICENSE)。请保留版权及许可声明。
- 原创论文文字（包括 LaTeX 和纯文本源文件的内容）、表格、PDF 内容、文档和结果的原创呈现方式均采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。请署名 *How Many Updates Can a Softmax Reader Search?*、Latest-Read contributors、[版本 1.0.1](https://github.com/Myles-AI-Research/robust-latest-read/tree/v1.0.1)。请链接至所用来源和许可协议，保留相关声明，并标明所作修改。
- JMLR 官方样式文件从[指定来源](BUILD.md)单独获取，保留上游的相关声明。嵌入的字体子集保留各自的版权和条款，包括 [Latin Modern](https://ctan.org/pkg/lm)（GUST Font License）和 [AMS 字体](https://ctan.org/pkg/amsfonts)（SIL Open Font License）。[DejaVu 声明](FONT-LICENSE)适用于旧版 1.0.0 PDF。
- 软件依赖、编译器消息、文献资料、源数据集和第三方结果仍受各自条款约束。列入数值事实是为了便于核验。这里未分发第三方数据集、模型权重、论文、软件库或复制的证明库。使用相关内容前，请查看 [BANKING77](https://huggingface.co/datasets/PolyAI/banking77) 和 [LongMemEval](https://huggingface.co/datasets/xiaowu0162/longmemeval-cleaned) 的原始数据页面。代码分别将数据版本固定为 1846984189f2bc0ac51c6fc3a600fa9e1714e0c6 和 98d7416c24c778c2fee6e6f3006e7a073259d48f。
