# 昇腾 A5 · AI Infra 学习手册

**[在线阅读](https://xhahn.github.io/ascend-ai-infra/)**　·　[问答助手能上线吗？](https://xhahn.github.io/ascend-ai-infra/#project)　·　[15 张分步图](https://xhahn.github.io/ascend-ai-infra/#tour)　·　[PDF 打印版](https://xhahn.github.io/ascend-ai-infra/Ascend-A5.pdf)　·　[完整离线包](https://xhahn.github.io/ascend-ai-infra/Ascend-A5-Complete.zip)

在续写应用里输入「春眠」，屏幕上陆续出现「不」「觉」「晓」和句号。模型一共算了几轮？句号已经显示，为什么缓存里还没有它？一个人用起来很流畅，一千个人同时用又会发生什么？

这本手册从一条请求讲起，用昇腾 950PR 和 950DT 解释 AI 基础设施。第一遍只要浏览器和纸笔。可以逐步看图、改实验参数、做题，再回到公式、源码和设备操作。

## 第一次读，试试这三步

1. 打开[第 00 章](https://xhahn.github.io/ascend-ai-infra/#c00)。在[第一张图](https://xhahn.github.io/ascend-ai-infra/#walk-request)里点「下一步」，数清屏幕上的字和缓存里的位置。例子里每个汉字或标点都算一个 token。
2. 到[抽样实验](https://xhahn.github.io/ascend-ai-infra/#w-sampling)，把抽样位置固定在 75%，再把温度从 1 改为 0.5。看看选中的字为何变了。
3. 跳到[最后一张图](https://xhahn.github.io/ascend-ai-infra/#walk-latency)。三次输出间隔分别为 100、20、20 毫秒。如果要求每次间隔都在 80 毫秒以内，这条回答达标了吗？

## 改一个条件，看看原来的判断还成立吗

[阅读本次审读与修订说明](REVIEW.md)　·　[打开图解导览](https://xhahn.github.io/ascend-ai-infra/#tour)

- **第一次读。** [改一个矩阵格子](https://xhahn.github.io/ascend-ai-infra/#try-01)。原来两个字都得到 4，给权重的第一项加 1，为什么只有「春」变了？
- **追到算法。** [让「眠」错读未来](https://xhahn.github.io/ascend-ai-infra/#w-qkv)。把未来的值改成 [5, −1/2]，两个输出都一样了。沿着[分母](https://xhahn.github.io/ascend-ai-infra/#lse-check)和[梯度](https://xhahn.github.io/ascend-ai-infra/#qkv-backward)再检查一次。
- **落到设备和服务。** [比较 950PR 与 950DT](https://xhahn.github.io/ascend-ai-infra/#w-bound)，再看[每秒 45 条长文](https://xhahn.github.io/ascend-ai-infra/#w-capacity)。如果搬运不再是瓶颈，下一步该验证什么？

## 怎样挑一份真正有用的教材

**[学习资料研究](https://xhahn.github.io/ascend-ai-infra/#research)**　·　[八组优先读物](https://xhahn.github.io/ascend-ai-infra/#field-picks)　·　[九步大纲](https://xhahn.github.io/ascend-ai-infra/#field-outline)　·　[教程最佳实践](https://xhahn.github.io/ascend-ai-infra/#field-design)　·　[按需筛选 56 组资料](https://xhahn.github.io/ascend-ai-infra/#field-library)

先选一个需要作出的判断，再去读能提供证据的章节。资料卡标明原文、阅读位置、适用范围和练习。先独立试一次，再展开自检。研究也提供 [64 页 PDF](https://xhahn.github.io/ascend-ai-infra/AI-Infra-Research.pdf)、[Markdown](AI-Infra-Research.md) 和 [CSV 资料表](https://xhahn.github.io/ascend-ai-infra/AI-Infra-Reading.csv)。

| 只想先试一项 | 打开实验 | 要回答的问题 |
| --- | --- | --- |
| 算子正确性 | [故意漏掉掩码](https://xhahn.github.io/ascend-ai-infra/#check-lab) | 两种实现都能输出 5，怎样找出错的那个？ |
| 训练内存 | [比较两种流水排程](https://xhahn.github.io/ascend-ai-infra/#w-pipeline) | 四段八微批，总时长一样，为什么有一种少存四份激活？ |
| 推理容量 | [用两份公开长度计算](https://xhahn.github.io/ascend-ai-infra/#workload) · [导入本机 CSV](https://xhahn.github.io/ascend-ai-infra/#length-lab) | 明明平均还余 15 页，为什么有 17 组放不下？ |
| 性能诊断 | [调出两次故障的记录](https://xhahn.github.io/ascend-ai-infra/#diagnose-lab) | 同样的首个 token 延迟，下一步该查页池还是调度？ |
| 发版验收 | [零失败的统计范围](https://xhahn.github.io/ascend-ai-infra/#w-zero) | 100 条请求都没有失败，能否承诺长期失败率低于 1%？ |

## 做一份问答助手的上线评审

团队准备更换昇腾产品问答助手的模型。试用期间，全站 97.2% 的请求成功且按时完成。现在能把更多流量分给新版吗？

打开[项目实战](https://xhahn.github.io/ascend-ai-infra/#project)，先留下你的判断。看过解释，再换一个条件，试着让原来的结论发生变化。六个任务都可在浏览器完成，用的是教学数据。

| 任务 | 要做的判断 | 深入验证 |
| --- | --- | --- |
| [01　模型验证](https://xhahn.github.io/ascend-ai-infra/#project-1) | 算「眠」这一行时，模型有没有偷看后面的「不」？ | [自己补完一层解码器](https://xhahn.github.io/ascend-ai-infra/#block-lab) |
| [02　算子计时](https://xhahn.github.io/ascend-ai-infra/#project-2) | 每次快 40 微秒，能抵消启动多花的 2 秒吗？ | [检查七组原始计时或导入本机记录](https://xhahn.github.io/ascend-ai-infra/#time-review) |
| [03　训练扩展](https://xhahn.github.io/ascend-ai-infra/#project-3) | 32 卡扩到 64 卡，哪种情况下交付反而更晚？ | [对比两种扩展方式](https://xhahn.github.io/ascend-ai-infra/#w-scale) · [改变跨框通信次序](https://xhahn.github.io/ascend-ai-infra/#w-crossing) |
| [04　缓存预算](https://xhahn.github.io/ascend-ai-infra/#project-4) | 每人多预留一个位置，还能同时服务 58 人吗？ | [按页核对容量](https://xhahn.github.io/ascend-ai-infra/#w-kv) |
| [05　吞吐比较](https://xhahn.github.io/ascend-ai-infra/#project-5) | 每秒多生成 250 个 token，用户得到的达标回答更多吗？ | [切换两种统计口径](https://xhahn.github.io/ascend-ai-infra/#w-intervals) |
| [06　灰度回退](https://xhahn.github.io/ascend-ai-infra/#project-6) | 该继续试用、扩大流量还是切回旧版？ | [重放四个观察窗](https://xhahn.github.io/ascend-ai-infra/#rollback-lab) |

把计算过程、判断依据和下一步准备做的实验写在[评审记录](https://xhahn.github.io/ascend-ai-infra/#project-report)里，可导出为 Markdown。作答前导出能得到一份没有答案的练习单。想继续读某个问题，可按方向、设备条件和语言筛选 [19 项延伸阅读](https://xhahn.github.io/ascend-ai-infra/#reading-list)。

## 沿着问题找章节

| 想弄清楚的问题 | 章节 | 可以动手的地方 |
| --- | --- | --- |
| 模型怎样把文字变成计算，芯片在等什么 | 00–02 | [矩阵乘法](https://xhahn.github.io/ascend-ai-infra/#walk-matrix) · [950PR 与 950DT](https://xhahn.github.io/ascend-ai-infra/#w-roof) |
| 数据放不下，怎样分块计算 | 03–04 | [读入、计算与写回](https://xhahn.github.io/ascend-ai-infra/#walk-pipeline) · [分块注意力](https://xhahn.github.io/ascend-ai-infra/#walk-softmax) |
| 多张卡怎样合作训练，断电后从哪里接着算 | 05–08 | [环形归约](https://xhahn.github.io/ascend-ai-infra/#w-ring) · [恢复训练](https://xhahn.github.io/ascend-ai-infra/#walk-recovery) |
| 长对话存在哪，怎样让更多人同时使用 | 09–11 | [缓存分页](https://xhahn.github.io/ascend-ai-infra/#walk-paging) · [调度](https://xhahn.github.io/ascend-ai-infra/#w-scheduler) · [投机解码](https://xhahn.github.io/ascend-ai-infra/#walk-speculate) |
| 模型更新后怎样重新提供服务，换成图片会怎样 | 12 | [权重与缓存](https://xhahn.github.io/ascend-ai-infra/#walk-versions) · [多模态](https://xhahn.github.io/ascend-ai-infra/#c12-h5) |
| 七张卡一起等待，该查谁，怎样验证改动 | 13–14 | [八卡时间线](https://xhahn.github.io/ascend-ai-infra/#walk-trace) · [超节点内的任务分配](https://xhahn.github.io/ascend-ai-infra/#w-rack) · [知识库问答](https://xhahn.github.io/ascend-ai-infra/#case-study) |

全书共 15 章，有 70 步分解演示、15 个随图实验和 38 个参数实验。首页可选系统学习、训练工程或推理工程。六周计划约需 32 小时 25 分钟，含章末练习。项目实战、编程任务、回访练习和延伸阅读另计。想直接写代码，可以从[实验室](https://xhahn.github.io/ascend-ai-infra/#lab)下载实验包，解压后进入实验目录运行 `python3 first_lab.py`，只用 Python 标准库。

## 怎样保留进度

- 在线阅读无需登录。在章末选择「标记本章完成」。浏览器允许本地存储时，会保存路线、位置、答题、收藏、笔记和评审记录。
- 每章先做 A，隔几天再做 B。在[练习记录](https://xhahn.github.io/ascend-ai-infra/#mastery)查看独立答对、订正后答对和已读资料。阅读、做题和完成章节分开记录。
- 从上一版继续学习时，四道变式题因条件或判分调整，旧作答另行保留。矩阵乘计时 JSON 若缺少新版正确性抽检记录，请用新版实验脚本重新采集。
- 共用电脑时，打开[学习记录](https://xhahn.github.io/ascend-ai-infra/#notes)，选择「切换或新建读者」。同一浏览器用户下的本机读者可以互相切换。需要隐私时请使用独立的浏览器用户。
- 换设备、换网址、转到离线版或清理浏览器数据前，先用「备份进度 .json」。在新环境选择自己的读者后，用「从备份恢复」载入。恢复只替换当前读者的记录。备份里含有私人笔记，请妥善保存。
- 如果原来在[备用站](https://ascend-a5-ai-infra.nearoatmeal16.chatgpt.site/#notes)阅读，请在那里导出进度。不同网址之间不会自动同步。无痕窗口关闭后，记录可能丢失。

## 版本与验证

2027 年 1 月 · 图解与实验修订版。[手册原始资料](https://xhahn.github.io/ascend-ai-infra/#bibliography)包含 186 个页面，学习研究另核对了 120 个来源地址，二者有重合。研究覆盖公开课程、论文、测试代码、数据集和昇腾官方文档。硬件规格只用于推算理论上限。解压随书实验后已通过 65 项单元测试，并用 CPU PyTorch、双进程 Gloo 和 C++ 主机程序做过验证。设备编译、HCCL 通信、在线推理和性能采集仍需在配套的昇腾 950 环境实测。

第 09 章的长度表改编自 Microsoft [Azure Public Dataset](https://github.com/Azure/AzurePublicDataset/blob/77ed9f007086c68a9780a2091a1259523fef508d/AzureLLMInferenceDataset2023.md)，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 使用。去掉时间列，保留长度配对与行序，重新分组计算。28,185 条真实长度用于教学中的假想同时驻留实验，不能拿来推断线上并发或设备性能。作者与出处详见[数据说明](https://xhahn.github.io/ascend-ai-infra/#field-sources)。

完整包内含交互网页、238 页手册 PDF（附 15 道纸笔题）、64 页研究 PDF、六周大纲、研究全文与 CSV、实验代码、资料索引、三视角审读与复核记录。只需要网页时，可[单独保存 index.html](https://github.com/xhahn/ascend-ai-infra/raw/refs/heads/main/index.html)，然后用浏览器打开。
