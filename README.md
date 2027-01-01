# 昇腾 A5 · AI Infra 进阶手册

**[打开交互手册](https://ascend-a5-ai-infra.nearoatmeal16.chatgpt.site/)**　·　[实验室](https://ascend-a5-ai-infra.nearoatmeal16.chatgpt.site/#lab)　·　[学习记录](https://ascend-a5-ai-infra.nearoatmeal16.chatgpt.site/#notes)　·　[下载离线版](https://github.com/xhahn/ascend-ai-infra/raw/refs/heads/main/index.html)

从一层 Transformer 的计算与访存，推到多卡训练、在线推理和集群容量。全书以 **Ascend 950PR 与 950DT** 为主，适合熟悉 Python、矩阵乘和反向传播的工程师。

15 章、21 个交互实验、3 条学习路线。在线阅读无需登录。想离线用，下载根目录的 `index.html`，用浏览器打开即可。图表、题目、实验包和资料索引都已内嵌。

## 花 15 分钟做一次预测

打开 [Roofline 实验](https://ascend-a5-ai-infra.nearoatmeal16.chatgpt.site/#w-roof)，固定同一个 BF16 矩阵乘，把 M 设为 256。先猜 950PR 和 950DT 各受什么限制，再切换芯片看结果。接着试试 129、130、311 和 312，观察转折发生在哪里。图里的规格上限只用于建模，实际耗时需在目标设备上测量。

## 按工作方向选择路线

| 路线 | 建议次序 | 完成后可以做什么 |
| --- | --- | --- |
| 系统研修 | 00–14，约 32 小时 | 从模型预算出发，写一份有精度门槛和回退条件的容量报告 |
| 训练工程 | 00–02、05–08、12–13 | 画出通信组，估算训练峰值，检查恢复后一批数据是否正确 |
| 推理工程 | 00–04、09–11、13–14 | 估算 KV 容量，解释调度取舍，按请求日志复算达标吞吐 |

也可以直接试 [环形归约回放](https://ascend-a5-ai-infra.nearoatmeal16.chatgpt.site/#w-ring) 或 [分块预填充](https://ascend-a5-ai-infra.nearoatmeal16.chatgpt.site/#w-scheduler)。

## 如何保留学习进度

- 在章末选择「标记本章完成」。未完成的章节可以从首页接着上次的小节阅读。浏览器允许本地存储时，路线、进度、收藏、答题和笔记会自动保存。
- 共用电脑时，在「学习记录」中选择「切换或新建读者」，为每人取一个昵称。同一个浏览器用户可以切换查看其他本机读者的记录。需要隐私时请使用独立的浏览器用户。
- **换设备、换网址或清理浏览器数据前**，先选「备份进度 .json」。在新环境选择自己的读者，用「从备份恢复」载入。恢复只替换当前读者的记录。无痕窗口关闭后记录可能丢失。
- 「导出笔记 .md」适合阅读和复盘。需要恢复进度请用 JSON 备份。备份可能包含私人笔记，请妥善保管。

