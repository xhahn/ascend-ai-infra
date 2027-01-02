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
  <a href="https://xhahn.github.io/ascend-ai-infra/"><strong>在线阅读</strong></a>&nbsp;·&nbsp;<a href="https://xhahn.github.io/ascend-ai-infra/#derivations">分步推导</a>&nbsp;·&nbsp;<a href="https://xhahn.github.io/ascend-ai-infra/#hardware-figures">硬件图解</a>&nbsp;·&nbsp;<a href="https://xhahn.github.io/ascend-ai-infra/#lab">交互实验</a>&nbsp;·&nbsp;<a href="https://xhahn.github.io/ascend-ai-infra/Ascend-A5.pdf">PDF</a>&nbsp;·&nbsp;<a href="https://xhahn.github.io/ascend-ai-infra/Ascend-A5-Complete.zip">离线包</a>
</p>

以昇腾 950PR 和 950DT 为例，从一次[矩阵乘法](https://xhahn.github.io/ascend-ai-infra/#matrix)学到多卡训练和推理服务。入门只需浏览器。

## 句号为什么没进缓存？

输入「春眠」，让模型再写四个词元（token）。这里每个字或标点算一个词元。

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

每读入一个词元，模型就把它的键（K）和值（V）存进缓存。读到「晓」后，模型生成句号，正好写满四个词元。**句号没有再作为输入送回模型**，所以缓存只写了五个位置。

[逐轮回放](https://xhahn.github.io/ascend-ai-infra/#walk-request) · [试试在「觉」处停止](https://xhahn.github.io/ascend-ai-infra/#try-00)

## 六周学习路线

全程约 32 小时。也可在[章节目录](https://xhahn.github.io/ascend-ai-infra/#chapters)选择「训练工程」或「推理工程」。

| 章节 | 每周实验 |
| :--: | :-- |
| [00‑02](https://xhahn.github.io/ascend-ai-infra/#c00) | **模型与芯片**　用 [Roofline 曲线](https://xhahn.github.io/ascend-ai-infra/#w-roof)比较两款 NPU 的理论性能上限 |
| [03‑04](https://xhahn.github.io/ascend-ai-infra/#c03) | **算子与访存**　[逐拍回放流水线](https://xhahn.github.io/ascend-ai-infra/#walk-pipeline)，看读入、计算和写回如何重叠 |
| [05‑07](https://xhahn.github.io/ascend-ai-infra/#c05) | **分布式训练**　[从 32 卡扩到 64 卡](https://xhahn.github.io/ascend-ai-infra/#w-scale)，检查训练用时是否减半 |
| [08‑10](https://xhahn.github.io/ascend-ai-infra/#c08) | **缓存与调度**　每条请求多预留一个缓存位置，[重算并发上限](https://xhahn.github.io/ascend-ai-infra/#w-kv) |
| [11‑12](https://xhahn.github.io/ascend-ai-infra/#c11) | **提速与后训练**　看[投机解码](https://xhahn.github.io/ascend-ai-infra/#walk-speculate)如何在拒绝草稿后重新采样 |
| [13‑14](https://xhahn.github.io/ascend-ai-infra/#c13) | **诊断与上线**　在[八卡时间线](https://xhahn.github.io/ascend-ai-infra/#walk-trace)上找出多花的 8 毫秒 |

**[结课项目](https://xhahn.github.io/ascend-ai-infra/#project)**　全站 97.2% 的请求按时完成，该给新版问答助手更多流量吗？核对六组教学数据，导出[上线评审记录](https://xhahn.github.io/ascend-ai-infra/#project-report)。

## 四张卡怎样求和？

把每卡输入调到 1 MiB，均分成四段，只跟着 A 段走。第 1 轮，r2 算出 2 + 3 = 5。第 2 轮，它把 5 发给 r3，r3 再加上自己的 4。保持这一轮不动，把布局从「同刀片」切到「跨柜」，数据要多经过哪些设备？

<p align="center">
  <a href="https://xhahn.github.io/ascend-ai-infra/#atlas-ring">
    <picture>
      <source media="(max-width: 620px)" srcset="./assets/atlas-ring-compact.png">
      <img src="./assets/atlas-ring.png" width="100%" alt="第 2 轮，r2 沿刀片内直连把 A 段发给 r3，接收端算出 5 + 4 = 9">
    </picture>
  </a>
</p>

[逐轮追踪 A 段](https://xhahn.github.io/ascend-ai-infra/#atlas-ring) · [切换 FlashAttention 数据路径](https://xhahn.github.io/ascend-ai-infra/#atlas-fa) · [比较跨框流量](https://xhahn.github.io/ascend-ai-infra/#atlas-cut)

## 本地运行

解压[离线包](https://xhahn.github.io/ascend-ai-infra/Ascend-A5-Complete.zip)，打开 `Ascend-A5.html` 即可阅读。用 Python 3.9+ 重放「春眠」示例只需标准库。

```bash
cd Ascend-A5/Ascend-A5-Labs
python3 first_lab.py
```

在第二行末尾加上 `--outputs 2` 再运行一次。读到「不」、输出「觉」时，缓存里应有 3 个位置。

| 改一个条件 | 在实验目录运行 | 观察结果 |
| --- | --- | --- |
| [降低采样温度](https://xhahn.github.io/ascend-ai-infra/#w-sampling) | `python3 first_lab.py --temperature 0.5` | 抽样点仍在 75%，「已」变成「不」 |
| [把输出块分给 36 个矩阵核](https://xhahn.github.io/ascend-ai-infra/#calc-reuse) | `python3 derivation_lab.py reuse --all` | 为什么最忙的核决定计算下界？ |
| [比较两种恢复方式](https://xhahn.github.io/ascend-ai-infra/#calc-resume) | `python3 derivation_lab.py resume --all` | 同样的权重，下一步为什么不同？ |

运行 `python3 derivation_lab.py` 可列出全部 20 道题。

有昇腾 NPU 的读者还可以实测 [Ascend C 向量加法](https://xhahn.github.io/ascend-ai-infra/#addlab)、[TorchNPU 矩阵乘法](https://xhahn.github.io/ascend-ai-infra/#npulab)和[双卡 HCCL 梯度同步](https://xhahn.github.io/ascend-ai-infra/#ddplab)。

<details>
<summary>保存进度与更换设备</summary>

阅读位置、答题和笔记保存在当前浏览器。共用设备时，可在[学习记录](https://xhahn.github.io/ascend-ai-infra/#notes)切换读者。换设备或转到离线版前，先点「备份进度 .json」，再到新环境选择「从备份恢复」。

</details>

## 资料与反馈

[56 组资料](https://xhahn.github.io/ascend-ai-infra/#field-library) · [研究报告](AI-Infra-Research.md) · [CSV](AI-Infra-Reading.csv) · [术语索引](https://xhahn.github.io/ascend-ai-infra/#lookup) · [推导与硬件复核](REVIEW.md)

发现算例有误或图解难懂？欢迎[提交 Issue](https://github.com/xhahn/ascend-ai-infra/issues/new) 并附上章节链接。

<details>
<summary>第 09 章数据来源与许可</summary>

请求长度表改编自 Microsoft [Azure Public Dataset](https://github.com/Azure/AzurePublicDataset/blob/77ed9f007086c68a9780a2091a1259523fef508d/AzureLLMInferenceDataset2023.md)，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 使用。移除时间列，保留 28,185 条请求的输入、输出长度配对及原始行序。分组与同时驻留条件为教学设定。[论文、署名与改动说明](https://xhahn.github.io/ascend-ai-infra/#field-sources)

</details>
