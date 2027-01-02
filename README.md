<p align="center">
  <a href="https://xhahn.github.io/ascend-ai-infra/">
    <picture>
      <source media="(max-width: 900px) and (prefers-color-scheme: dark)" srcset="./assets/cover-dark-compact.jpg">
      <source media="(max-width: 900px)" srcset="./assets/cover-light-compact.jpg">
      <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-dark.jpg">
      <img src="./assets/cover-light.jpg" width="100%" alt="昇腾 A5 · AI Infra 学习手册｜950PR 与 950DT，6 周，15 章，38 项交互实验">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://xhahn.github.io/ascend-ai-infra/"><strong>在线阅读</strong></a>&nbsp;·&nbsp;<a href="https://xhahn.github.io/ascend-ai-infra/#hardware-figures">硬件图解</a>&nbsp;·&nbsp;<a href="https://xhahn.github.io/ascend-ai-infra/Ascend-A5.pdf" title="263 页，含推导索引">PDF</a>&nbsp;·&nbsp;<a href="https://xhahn.github.io/ascend-ai-infra/Ascend-A5-Complete.zip">离线包</a>
</p>

以昇腾 950PR 和 950DT 为例，从[一条请求](https://xhahn.github.io/ascend-ai-infra/#c00)学到多卡训练和推理服务。打开浏览器，就能[一步步算出 Q、K、V](https://xhahn.github.io/ascend-ai-infra/#attention-first)。

## 四卡求和要传几轮？

把四张卡上相同位置的数相加，再把结果交给每张卡。这是一次**全归约**（All-Reduce）。

四个进程 r0 到 r3 各管一张卡。每份输入均分成四段。沿橙线看 A 段的首项，初值依次为 1、2、3、4。

<p align="center">
  <a href="https://xhahn.github.io/ascend-ai-infra/#atlas-ring">
    <picture>
      <source media="(max-width: 920px) and (prefers-reduced-motion: reduce)" srcset="./assets/ring-steps-compact-still.webp">
      <source media="(prefers-reduced-motion: reduce)" srcset="./assets/ring-steps-still.webp">
      <source media="(max-width: 920px)" srcset="./assets/ring-steps-compact.webp">
      <img src="./assets/ring-steps.webp" width="100%" alt="环形全归约。A 段首项从 r1 出发，沿环相加得到 5、9、10，再从 r0 依次复制给 r1、r2、r3。">
    </picture>
  </a>
</p>

第 3 轮，r0 算出 **9 + 1 = 10**。后 3 轮只复制结果，r1、r2、r3 依次收到 10。其余三段也在同步传递。

**[换条路径试试](https://xhahn.github.io/ascend-ai-infra/#atlas-ring)**　把每卡输入设为 1 MiB，停在第 2 轮。从「同刀片」切到「跨柜」，数据要多经过哪些设备？

<details>
<summary>按硬件层级查看全部 8 幅交互图</summary>

- **芯片内**　[矩阵乘加](https://xhahn.github.io/ascend-ai-infra/#atlas-core) · [尾块写回](https://xhahn.github.io/ascend-ai-infra/#atlas-tail) · [FlashAttention 数据流](https://xhahn.github.io/ascend-ai-infra/#atlas-fa)
- **多卡协作**　[环形全归约](https://xhahn.github.io/ascend-ai-infra/#atlas-ring) · [并行分组](https://xhahn.github.io/ascend-ai-infra/#atlas-group) · [预填充与解码](https://xhahn.github.io/ascend-ai-infra/#atlas-pd)
- **超节点**　[从芯片到计算柜](https://xhahn.github.io/ascend-ai-infra/#atlas-scale) · [跨框流量](https://xhahn.github.io/ascend-ai-infra/#atlas-cut)

</details>

## 六周学习路线

每周约 5–6 小时。也可在[章节目录](https://xhahn.github.io/ascend-ai-infra/#chapters)按训练或推理方向选读，或直接试做 [20 道分步推导](https://xhahn.github.io/ascend-ai-infra/#derivations)。

| 章节 | 本周实验 |
| :--: | :-- |
| [00‑02](https://xhahn.github.io/ascend-ai-infra/#c00) | **模型与芯片**　用 [Roofline 曲线](https://xhahn.github.io/ascend-ai-infra/#w-roof)判断瓶颈是算力还是带宽 |
| [03‑04](https://xhahn.github.io/ascend-ai-infra/#c03) | **算子与访存**　[改变写回长度](https://xhahn.github.io/ascend-ai-infra/#atlas-tail)，看第 17 个数为何丢失 |
| [05‑07](https://xhahn.github.io/ascend-ai-infra/#c05) | **分布式训练**　[给 16 张卡分组](https://xhahn.github.io/ascend-ai-infra/#atlas-group)，找出两条跨机路径 |
| [08‑10](https://xhahn.github.io/ascend-ai-infra/#c08) | **缓存与调度**　每条请求多留一个位置，[重算并发上限](https://xhahn.github.io/ascend-ai-infra/#w-kv) |
| [11‑12](https://xhahn.github.io/ascend-ai-infra/#c11) | **提速与后训练**　[把验证时间改为 9 ms](https://xhahn.github.io/ascend-ai-infra/#calc-spec)，看投机解码能否提速 |
| [13‑14](https://xhahn.github.io/ascend-ai-infra/#c13) | **诊断与上线**　在[八卡时间线](https://xhahn.github.io/ascend-ai-infra/#walk-trace)上找出多花的 8 毫秒 |

**[结课项目](https://xhahn.github.io/ascend-ai-infra/#project)**　全站 97.2% 的请求按时完成，该给新版问答助手更多流量吗？核对六组数据，导出[上线评审记录](https://xhahn.github.io/ascend-ai-infra/#project-report)。

<details>
<summary>保存进度与更换设备</summary>

进度、答题记录和笔记保存在当前浏览器。共用电脑时，到[学习记录](https://xhahn.github.io/ascend-ai-infra/#notes)切换或新建读者。换设备或转到离线版前，先点「备份进度 .json」，再在新环境中选择「从备份恢复」。

</details>

## 离线阅读与实验

解压[离线包](https://xhahn.github.io/ascend-ai-infra/Ascend-A5-Complete.zip)，打开 `Ascend-A5.html` 即可阅读。下面两个例子只需 Python 3.9+ 标准库。

```bash
cd Ascend-A5/Ascend-A5-Labs
python3 labs.py ring
python3 first_lab.py
```

通信日志里的「块 0」对应 A 段。第 2 轮能找到 `r2→r3 块0=5`，最后各卡都得到 `[10, 50, 90, 130]`。

`first_lab.py` 重放「春眠」的四轮续写。每个字或标点算一个词元。**屏幕上有六个字符，为什么缓存里只有五个位置？**

<p align="center">
  <a href="https://xhahn.github.io/ascend-ai-infra/#walk-request">
    <picture>
      <source media="(max-width: 900px) and (prefers-reduced-motion: reduce)" srcset="./assets/request-still-compact.svg">
      <source media="(prefers-reduced-motion: reduce)" srcset="./assets/request-still.svg">
      <source media="(max-width: 900px)" srcset="./assets/request-compact.svg">
      <img src="./assets/request.svg" width="100%" alt="屏幕显示「春眠不觉晓。」共 6 个词元。模型只读入了前 5 个，KV 缓存里还没有句号。">
    </picture>
  </a>
</p>

模型读入「晓」，生成句号后就停了，没再读入句号。试着[在「觉」处停止](https://xhahn.github.io/ascend-ai-infra/#try-00)，用 `python3 first_lab.py --outputs 2` 核对缓存的位置数。

<details>
<summary>更多实验与昇腾真机验证</summary>

[实验室](https://xhahn.github.io/ascend-ai-infra/#lab)收录了 38 项参数实验。运行 `python3 derivation_lab.py` 可列出所有分步推导。

- `python3 block_lab.py qkv`　[逐列计算「眠」的注意力输出](https://xhahn.github.io/ascend-ai-infra/#qkv-mix)
- `python3 derivation_lab.py reuse --all`　[把输出块分给 36 个矩阵核](https://xhahn.github.io/ascend-ai-infra/#calc-reuse)
- `python3 derivation_lab.py resume --all`　[比较两种训练恢复方式](https://xhahn.github.io/ascend-ai-infra/#calc-resume)

有配套 NPU 环境时，可实测 [Ascend C 向量加法](https://xhahn.github.io/ascend-ai-infra/#addlab)、[TorchNPU 矩阵乘法](https://xhahn.github.io/ascend-ai-infra/#npulab)和[双卡 HCCL 梯度同步](https://xhahn.github.io/ascend-ai-infra/#ddplab)。

</details>

## 资料与反馈

[56 组学习资料](https://xhahn.github.io/ascend-ai-infra/#field-library) · [研究报告](AI-Infra-Research.md) · [CSV](AI-Infra-Reading.csv) · [术语索引](https://xhahn.github.io/ascend-ai-infra/#lookup) · [审读与硬件复核](REVIEW.md)

发现算例有误或图解难懂？欢迎[提交 Issue](https://github.com/xhahn/ascend-ai-infra/issues/new)，附上章节链接和当时的输入。

<details>
<summary>第 09 章数据来源与许可</summary>

请求长度表改编自 Microsoft [Azure Public Dataset](https://github.com/Azure/AzurePublicDataset/blob/77ed9f007086c68a9780a2091a1259523fef508d/AzureLLMInferenceDataset2023.md)，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 使用。移除时间列，保留 28,185 条请求的输入、输出长度配对及原始行序。分组与同时驻留条件为教学设定。[论文、署名与改动说明](https://xhahn.github.io/ascend-ai-infra/#field-sources)

</details>
