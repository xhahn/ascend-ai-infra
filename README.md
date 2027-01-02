# 昇腾 A5 · AI Infra 学习手册

**[在线阅读](https://xhahn.github.io/ascend-ai-infra/)**　·　[问答助手能上线吗？](https://xhahn.github.io/ascend-ai-infra/#project)　·　[15 张分步图](https://xhahn.github.io/ascend-ai-infra/#tour)　·　[PDF 打印版](https://xhahn.github.io/ascend-ai-infra/Ascend-A5.pdf)　·　[完整离线包](https://xhahn.github.io/ascend-ai-infra/Ascend-A5-Complete.zip)

输入「春眠」，屏幕上依次出现「不」「觉」「晓」和句号。这时模型读过几个词元？句号已经显示，为什么缓存里还没有它？

从[第 00 章](https://xhahn.github.io/ascend-ai-infra/#c00)跟踪这条请求，在昇腾 950PR 和 950DT 上理解芯片、算子、训练和服务。全书 15 章，约 32 小时。首页可选六周计划、训练工程或推理工程，正文可切换精读和文档排版。

## 先做一个两分钟实验

1. [逐项算矩阵乘法](https://xhahn.github.io/ascend-ai-infra/#matrix)。选中左上角的 4，找出相乘的那一行和那一列。
2. [修改一个权重](https://xhahn.github.io/ascend-ai-infra/#matrix-lab)。把 W 的第 2 行第 1 列从 1 改为 2。为什么两个 4 分别变成 6 和 5？
3. 点「复原」，再把 W 的第 1 行第 1 列加 1。这次哪一个输出不变？用页面中的纯 Python 或 PyTorch 代码复算。

## 按问题找章节

| 想弄清楚的问题 | 章节 | 可以动手的地方 |
| --- | --- | --- |
| 模型怎样把文字变成计算，芯片在等什么 | 00–02 | [矩阵乘法](https://xhahn.github.io/ascend-ai-infra/#matrix) · [950PR 与 950DT](https://xhahn.github.io/ascend-ai-infra/#w-roof) |
| 数据放不下，怎样分块计算 | 03–04 | [读入、计算与写回](https://xhahn.github.io/ascend-ai-infra/#walk-pipeline) · [分块注意力](https://xhahn.github.io/ascend-ai-infra/#walk-softmax) |
| 多张卡怎样合作训练，断电后从哪里接着算 | 05–08 | [环形归约](https://xhahn.github.io/ascend-ai-infra/#w-ring) · [恢复训练](https://xhahn.github.io/ascend-ai-infra/#walk-recovery) |
| 长对话存在哪，怎样让更多人同时使用 | 09–11 | [缓存分页](https://xhahn.github.io/ascend-ai-infra/#walk-paging) · [调度](https://xhahn.github.io/ascend-ai-infra/#w-scheduler) · [投机解码](https://xhahn.github.io/ascend-ai-infra/#walk-speculate) |
| 模型更新后怎样重新提供服务，换成图片会怎样 | 12 | [权重与缓存](https://xhahn.github.io/ascend-ai-infra/#walk-versions) · [多模态](https://xhahn.github.io/ascend-ai-infra/#c12-h5) |
| 七张卡一起等待，该查谁，怎样验证改动 | 13–14 | [八卡时间线](https://xhahn.github.io/ascend-ai-infra/#walk-trace) · [超节点内的任务分配](https://xhahn.github.io/ascend-ai-infra/#w-rack) · [知识库问答](https://xhahn.github.io/ascend-ai-infra/#case-study) |

[全书目录](https://xhahn.github.io/ascend-ai-infra/#chapters)　·　[38 个参数实验](https://xhahn.github.io/ascend-ai-infra/#lab)　·　[术语索引](https://xhahn.github.io/ascend-ai-infra/#lookup)　·　[参考文档](https://xhahn.github.io/ascend-ai-infra/#bibliography)

## 项目实战

全站 97.2% 的请求按时完成。可以把更多流量交给新版问答助手吗？六项任务都可在浏览器中完成，使用教学数据。

| 任务 | 要做的判断 | 深入验证 |
| --- | --- | --- |
| [01　模型验证](https://xhahn.github.io/ascend-ai-infra/#project-1) | 算「眠」这一行时，模型有没有偷看后面的「不」？ | [自己补完一层解码器](https://xhahn.github.io/ascend-ai-infra/#block-lab) |
| [02　算子计时](https://xhahn.github.io/ascend-ai-infra/#project-2) | 每次快 40 微秒，能抵消启动多花的 2 秒吗？ | [检查七组原始计时或导入本机记录](https://xhahn.github.io/ascend-ai-infra/#time-review) |
| [03　训练扩展](https://xhahn.github.io/ascend-ai-infra/#project-3) | 32 卡扩到 64 卡，哪种情况下交付反而更晚？ | [对比两种扩展方式](https://xhahn.github.io/ascend-ai-infra/#w-scale) · [改变跨框通信次序](https://xhahn.github.io/ascend-ai-infra/#w-crossing) |
| [04　缓存预算](https://xhahn.github.io/ascend-ai-infra/#project-4) | 每人多预留一个位置，还能同时服务 58 人吗？ | [按页核对容量](https://xhahn.github.io/ascend-ai-infra/#w-kv) |
| [05　吞吐比较](https://xhahn.github.io/ascend-ai-infra/#project-5) | 每秒多生成 250 个 token，用户得到的达标回答更多吗？ | [切换两种统计口径](https://xhahn.github.io/ascend-ai-infra/#w-intervals) |
| [06　灰度回退](https://xhahn.github.io/ascend-ai-infra/#project-6) | 该继续试用、扩大流量还是切回旧版？ | [重放四个观察窗](https://xhahn.github.io/ascend-ai-infra/#rollback-lab) |

[评审记录与空白评审表](https://xhahn.github.io/ascend-ai-infra/#project-report)　·　[实验包和报告模板](https://xhahn.github.io/ascend-ai-infra/#lab)

## 学习记录

- 浏览器自动保存阅读位置、路线、答题、收藏和笔记。章末的「标记完成」单独统计。
- 共用电脑可在[学习记录](https://xhahn.github.io/ascend-ai-infra/#notes)切换或新建读者。同一个浏览器配置下可以相互切换，私密笔记建议使用独立的浏览器配置。
- 换设备、转到离线版或清除数据前，先点「备份进度 .json」。在新环境选择读者后点「从备份恢复」，只覆盖该读者的当前记录。不同网址之间不会自动同步。
- 原先使用[备用站](https://ascend-a5-ai-infra.nearoatmeal16.chatgpt.site/#notes)的读者，可以在那里导出备份。

## 选读与复现

**[学习资料研究](https://xhahn.github.io/ascend-ai-infra/#research)**　·　[八组优先读物](https://xhahn.github.io/ascend-ai-infra/#field-picks)　·　[九步大纲](https://xhahn.github.io/ascend-ai-infra/#field-outline)　·　[教程最佳实践](https://xhahn.github.io/ascend-ai-infra/#field-design)　·　[按需筛选 56 组资料](https://xhahn.github.io/ascend-ai-infra/#field-library)

[三视角审读与修订说明](REVIEW.md)　·　[学习研究 PDF](https://xhahn.github.io/ascend-ai-infra/AI-Infra-Research.pdf)　·　[Markdown](AI-Infra-Research.md)　·　[资料表 CSV](AI-Infra-Reading.csv)

完整包含单文件网页、236 页手册、64 页学习研究、六周大纲和实验代码。解压后打开 `Ascend-A5.html`，或进入 `Ascend-A5-Labs`，用 Python 3.9+ 运行 `python3 first_lab.py`。也可[单独下载网页](https://github.com/xhahn/ascend-ai-infra/raw/refs/heads/main/index.html)。

初始算例可用纸笔和浏览器复核。实验包通过 65 项单元测试，另有 CPU PyTorch、双进程 Gloo 和主机 C++ 验证。昇腾 950 规格用于推算理论上限，设备编译、HCCL 通信、服务性能需在配套环境实测。

第 09 章长度表改编自 Microsoft [Azure Public Dataset](https://github.com/Azure/AzurePublicDataset/blob/77ed9f007086c68a9780a2091a1259523fef508d/AzureLLMInferenceDataset2023.md)，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 使用。去掉时间列，保留 28,185 条请求的长度配对与行序。分组与同时驻留条件为教学设定。[数据来源与改动](https://xhahn.github.io/ascend-ai-infra/#field-sources)
