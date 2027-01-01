# 昇腾 A5 · AI Infra 学习手册

**[在线阅读](https://xhahn.github.io/ascend-ai-infra/)**　·　[15 张分步图](https://xhahn.github.io/ascend-ai-infra/#tour)　·　[PDF 打印版](https://xhahn.github.io/ascend-ai-infra/Ascend-A5.pdf)　·　[完整离线包](https://xhahn.github.io/ascend-ai-infra/Ascend-A5-Complete.zip)

在续写应用里输入「春眠」，屏幕上陆续出现「不」「觉」「晓」和句号。模型一共算了几轮？句号已经显示，为什么缓存里还没有它？一个人用起来很流畅，一千个人同时用又会发生什么？

这本手册从一条请求讲起，用昇腾 950PR 和 950DT 解释 AI 基础设施。第一遍只要浏览器和纸笔。可以逐步看图、改实验参数、做题，再回到公式、源码和设备操作。

## 第一次读，试试这三步

1. 打开[第 00 章](https://xhahn.github.io/ascend-ai-infra/#c00)。在[第一张图](https://xhahn.github.io/ascend-ai-infra/#walk-request)里点「下一步」，数清屏幕上的字和缓存里的位置。例子里每个汉字或标点都算一个 token。
2. 到[抽样实验](https://xhahn.github.io/ascend-ai-infra/#w-sampling)，把抽样位置固定在 75%，再把温度从 1 改为 0.5。看看选中的字为何变了。
3. 跳到[最后一张图](https://xhahn.github.io/ascend-ai-infra/#walk-latency)。三次输出间隔分别为 100、20、20 毫秒。如果要求每次间隔都在 80 毫秒以内，这条回答达标了吗？

## 沿着问题找章节

| 想弄清楚的问题 | 章节 | 可以动手的地方 |
| --- | --- | --- |
| 模型怎样把文字变成计算，芯片在等什么 | 00–02 | [矩阵乘法](https://xhahn.github.io/ascend-ai-infra/#walk-matrix) · [950PR 与 950DT](https://xhahn.github.io/ascend-ai-infra/#w-roof) |
| 数据放不下，怎样分块计算 | 03–04 | [读入、计算与写回](https://xhahn.github.io/ascend-ai-infra/#walk-pipeline) · [分块注意力](https://xhahn.github.io/ascend-ai-infra/#walk-softmax) |
| 多张卡怎样合作训练，断电后从哪里接着算 | 05–08 | [环形归约](https://xhahn.github.io/ascend-ai-infra/#w-ring) · [恢复训练](https://xhahn.github.io/ascend-ai-infra/#walk-recovery) |
| 长对话存在哪，怎样让更多人同时使用 | 09–11 | [缓存分页](https://xhahn.github.io/ascend-ai-infra/#walk-paging) · [调度](https://xhahn.github.io/ascend-ai-infra/#w-scheduler) · [投机解码](https://xhahn.github.io/ascend-ai-infra/#walk-speculate) |
| 模型更新后怎样重新提供服务，换成图片会怎样 | 12 | [权重与缓存](https://xhahn.github.io/ascend-ai-infra/#walk-versions) · [多模态](https://xhahn.github.io/ascend-ai-infra/#c12-h5) |
| 七张卡一起等待，该查谁，怎样验证改动 | 13–14 | [八卡时间线](https://xhahn.github.io/ascend-ai-infra/#walk-trace) · [超节点内的任务分配](https://xhahn.github.io/ascend-ai-infra/#w-rack) · [知识库问答](https://xhahn.github.io/ascend-ai-infra/#case-study) |

全书共 15 章，有 70 步分解演示和 24 个参数实验。首页可选系统学习、训练工程或推理工程。按六周计划学完全书约需 32 小时，含练习。想直接写代码，可以从[实验室](https://xhahn.github.io/ascend-ai-infra/#lab)下载实验包，解压后进入实验目录运行 `python3 first_lab.py`，只用 Python 标准库。

## 怎样保留进度

- 在线阅读无需登录。在章末选择「标记本章完成」。浏览器允许本地存储时，会保存路线、位置、答题、收藏和笔记。
- 共用电脑时，打开[学习记录](https://xhahn.github.io/ascend-ai-infra/#notes)，选择「切换或新建读者」。同一浏览器用户下的本机读者可以互相切换。需要隐私时请使用独立的浏览器用户。
- 换设备、换网址、转到离线版或清理浏览器数据前，先用「备份进度 .json」。在新环境选择自己的读者后，用「从备份恢复」载入。恢复只替换当前读者的记录。备份里含有私人笔记，请妥善保存。
- 如果原来在[备用站](https://ascend-a5-ai-infra.nearoatmeal16.chatgpt.site/#notes)阅读，请在那里导出进度。不同网址之间不会自动同步。无痕窗口关闭后，记录可能丢失。

## 版本与验证

2027 年 1 月版。[按章节查资料](https://xhahn.github.io/ascend-ai-infra/#bibliography)可以找到架构白皮书、软件文档、开源项目和论文。硬件规格用于推算理论上限，例题的时间和请求数据用于演算。随书程序已做离线和 CPU 对照测试，昇腾 950 真机编译、性能和组网需在对应环境复测。

完整包内含交互网页、171 页 PDF、六周大纲、实验代码、资料索引和复核记录。只需要网页时，可[单独保存 index.html](https://github.com/xhahn/ascend-ai-infra/raw/refs/heads/main/index.html)，然后用浏览器打开。
