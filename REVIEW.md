# 指着结果说出原因

昇腾 A5 · AI Infra 学习手册　｜　2027 年 1 月修订说明

「春」和「眠」在矩阵图里都得到了 4。如果只改权重列的第一项，它们还会相等吗？能在点开结果前作出预测，再解释为什么其中一项不动，就学到了可以带去下一章的东西。

## 连读修订　图前先给条件，图后只解答新问题

三位 AI 审读助手各自通读了 00 至 14 章。一位专查概念第一次出现的地方，一位只沿默认展开的正文读，另一位对照手机和桌面，把每张图停在第一帧。最后分别沿训练和推理两条路线复读，检查跳过某章后还能否独立推下去。

**哪些重复有用？** 同一句「春眠」保留下来。第 00 章问[读过几个位置](https://xhahn.github.io/ascend-ai-infra/#walk-request)，第 01 章算[每个位置多少字节](https://xhahn.github.io/ascend-ai-infra/#c01-h2)，第 09 章按[整页分配](https://xhahn.github.io/ascend-ai-infra/#walk-paging)。后面再用同一次停顿解释[平均间隔](https://xhahn.github.io/ascend-ai-infra/#c10-h1)、[时间线](https://xhahn.github.io/ascend-ai-infra/#c13-h5)和[服务达标](https://xhahn.github.io/ascend-ai-infra/#c14-h3)。每次只把上一次的结论带回来。

**哪些地方让读者停一下？** 先从词表编号查行，再用同一行分别算 Q、K、V。点积怎样变成 1 份和 3 份，保留在[注意力主例](https://xhahn.github.io/ascend-ai-infra/#qkv-mix)。多条梯度路径则放到[可展开的推导](https://xhahn.github.io/ascend-ai-infra/#qkv-backward)，学完第 06 章的反向传播再回看。第 11 章把「每轮平均产出多少个词元」和「验证花多久才合算」分成两道题。

**哪些图该合并？** 第 02 章的部分和与第 03 章的尾块，各用一个位置切换算式与硬件图。第 07 章按同一套进程号换分组。第 13 章保留平面的空卡图，数一数空位更快。换成沿环统计跨框流量时，再把两个机框立起来。

### [八幅硬件图解](https://xhahn.github.io/ascend-ai-infra/#hardware-figures)

| 章 | 动手改一个条件 | 看哪里 |
|:--:|---|---|
| 00 | [从封装到计算柜](https://xhahn.github.io/ascend-ai-infra/#atlas-scale)，逐层向外数 | 一块刀片上的 4 个 2P 模组与 8 颗 950DT 怎样对应？ |
| 02 | [把 70 直接交给向量核](https://xhahn.github.io/ascend-ai-infra/#atlas-core) | 点积的前半段 17 留在哪里？最后省去哪两次主存搬运？ |
| 03 | [写 32 B 或 64 B](https://xhahn.github.io/ascend-ai-infra/#atlas-tail) | 为什么片上已经算出 117，全局内存里还可能是 65504？ |
| 04 | [只让 E 经过 GM](https://xhahn.github.io/ascend-ai-infra/#atlas-fa) | 三次交接的哪一次改变了？最终还能得到 [5, −0.5] 吗？ |
| 05 | [保持第 2 轮，换到跨柜](https://xhahn.github.io/ascend-ai-infra/#atlas-ring) | r2 发给 r3 的值、源端发送量、经过的交换设备，哪一项会变？ |
| 07 | [选 rank 6，重新分组](https://xhahn.github.io/ascend-ai-infra/#atlas-group) | 梯度同步的伙伴从 14 变成 2。哪两条层内通信边开始跨机？ |
| 10 | [把解码端换成设备 7](https://xhahn.github.io/ascend-ai-infra/#atlas-pd) | 箭头的起点是整组预填充设备。其余解码设备能否接别的请求？ |
| 13 | [固定节点，改变环的顺序](https://xhahn.github.io/ascend-ai-infra/#atlas-cut) | 全组仍发送 7,168 MiB，为什么甲到乙能从 896 增至 3,584 MiB？ |

板卡、路径与逐轮播放的构图参考 [Ascend Lab 3D](https://mengchengtang.github.io/ascend-lab-3d/#950-256/comm/allreduce/node?src=R03N01P01)。本书自行绘制模型，按教学数据生成各帧。硬件层次与链路口径见[华为 Atlas 950 SuperPoD 液冷超节点技术白皮书 05 版](https://e.huawei.com/cn/documents/products/computing/6ad5e7d9453242be9b58fb7a2ee6ae44)第 2.3、8.2 节。核间交接对照 [PTO 的 A5 FlashAttention 实现](https://github.com/hw-native-sys/pto-isa/blob/e53aad0ec7ebb6a12b2c8ae19d40be8c1aca52c0/kernels/manual/a5/flash_atten/fa_performance_kernel.cpp#L30-L81)。图中位置按数据流布置，播放速度供观察。真机耗时要用目标设备的执行记录核对。

## 工程复核　2027 年 1 月 2 日

四个 AI 助手分别核查昇腾硬件、数学推导、系统性能和中英文术语。对照原文后，用独立算式复核了 20 道推导的 55 组条件。以下算例和图解已在浏览器与 CPU 上验证。手册中的算力、带宽上限来自规格，时延推导使用教学模型，本轮未在 NPU 上实测。

### 先把采样温度调到 0.5

[第 01 章](https://xhahn.github.io/ascend-ai-infra/#w-sampling)从同一组原始分数 ln 6、ln 3、0 出发。`temperature`（采样温度 T）控制抽样的随机性。T 大于 0 时，先把分数除以 T，再做 softmax。

| T | 取指数后的份数 | 「不」的概率 | 在 75% 处选中 |
| --- | --- | --- | --- |
| 1 | 6、3、1 | 6/10 = 60% | 已 |
| 0.5 | 36、9、1 | 36/46 ≈ 78.26% | 不 |

[MindIE 3.2.0 的 `/v1/completions`](https://www.hiascend.com/document/detail/zh/mindie/320/mindiellm/llmdev/mindie_llm0029.html) 约定 `temperature=0` 表示贪心选择，这条路径直接取最高分。其他接口要核对各自的取值说明。

[第 12 章](https://xhahn.github.io/ascend-ai-infra/#policy-logprobs)复用这个例子。`logprobs` 可能来自原始分布，也可能来自采样分布。如果两次沿用同一策略，却误将 36/46 除以 6/10，概率比就从 1 变成了 1.304。核对 [vLLM 0.30.0 的采样顺序](https://github.com/vllm-project/vllm/blob/v0.30.0/vllm/v1/sample/sampler.py#L64-L105)时，应先看返回模式和训练算法各自需要哪一种概率。

### 估算昇腾 950 的性能，先核对三组数字

| 看到的数字 | 如何复核 | 依据 |
| --- | --- | --- |
| [950DT 最高档的 486 与 547 TFLOP/s](https://xhahn.github.io/ascend-ai-infra/#a5-peaks) | 两者都可以指 BF16。486 是 Cube 峰值，547 是 Cube 和 Vector 的合计峰值。这里用前者估计矩阵乘。[MFU 算例](https://xhahn.github.io/ascend-ai-infra/#calc-mfu)的有效 token 数已是八颗合计，只有分母还要乘 8。 | [昇腾 950 NPU 架构白皮书，表 3-1](https://public-download.obs.cn-east-2.myhuaweicloud.com/ascend/%E6%98%87%E8%85%BE950%20NPU%E6%9E%B6%E6%9E%84%E7%99%BD%E7%9A%AE%E4%B9%A6.pdf) |
| [17.675 与 19.884 μs](https://xhahn.github.io/ascend-ai-infra/#calc-reuse) | 前者假设整片算力可以充分利用。若 36 个等速矩阵核分 64 个输出块，每块由一个核算完，最忙的核至少要算 2 块。此时计算下界又高于权重读两次的搬运下界 17.826 μs。测量时要看分核耗时和主存流量。 | [CANN 3510 架构](https://gitcode.com/cann/asc-devkit/blob/9.3.0/docs/zh/guide/programming_guide/advanced_programming/hardware_implementation/architecture_spec/npu_arch_3510.md)、[msOpProf 数据字段](https://www.hiascend.com/document/detail/zh/mindstudio/2620/msOT/Operatordevelopmenttools/docs/zh/user_guide/msopprof_performance_data.md) |
| [23.76245 究竟是什么单位](https://xhahn.github.io/ascend-ai-infra/#hccl-bandwidth) | CANN 社区版 9.3.0-beta.2 的 HCCL Test 样表中，67,108,864 B ÷ 2630.20 μs 约为 25.51474 GB/s，也就是 23.76245 GiB/s。样表的 14 行都符合后者，表头写作 GB/s。实际日志要从字节数和耗时复算。 | [HCCL Test 结果说明](https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/930beta2/devaids/hccltool/docs/zh/user_guide/hccl_test/execution.md) |

### 反例也要能验算

- [旋转位置编码](https://xhahn.github.io/ascend-ai-infra/#calc-rope)同时移动 Q、K 时，动画中的箭头和弧线共同旋转。这个例子的夹角在中间帧也保持 90°。
- [尾块写回](https://xhahn.github.io/ascend-ai-infra/#calc-tail)中，目标只有 34 B。写 32 B 会漏掉最后一个数，计划写 64 B 会越界。演示在越界前停止，不给出虚构的写后结果。可对照 [DataCopyPad 的 UB 到 GM 路径](https://raw.gitcode.com/cann/asc-devkit/raw/9.3.0/docs/zh/api/SIMD-API/basic_api/memory_vector_compute/data_move/DataCopyPad_UBToGM.md)。
- [服务评估](https://xhahn.github.io/ascend-ai-infra/#goodput)按发起窗口统计。两次输出的到达时刻为 78.3 和 128.3 毫秒时，间隔恰好是 50 毫秒，满足“不超过 50 毫秒”。网页与 Python 按解析后时间戳的十进制值比较，另测刚好高于和低于上限的输入。

[随书术语索引](https://xhahn.github.io/ascend-ai-infra/#lookup)解释了全局内存、两种 UB、词元、首 token 延迟和对数概率。硬件和工具名称可查[昇腾术语表](https://www.hiascend.com/document/detail/zh/Glossary/gls/gls_0001.html)，具体接口以对应发行版为准。

在离线包的 `Ascend-A5/Ascend-A5-Labs` 目录运行以下命令，只需 Python 3.9 或以上版本。

```sh
python3 first_lab.py --temperature 0.5
python3 update_lab.py policy
python3 derivation_lab.py reuse --all
python3 derivation_lab.py tail --all
python3 -m unittest test_derivation test_labs test_rollout
```

## 逐章试读与推导索引

第 1 章里，「眠」算出 [5, −0.5] 后，这两个数去了哪里？这个问题暴露了全书中三种相似的跳步。**数值缺来源，换了计量范围，或者省掉了两步之间仍然保留的状态。** 三位 AI 审读者各按初学者的视角顺读五章，组装后交换章节，重新核算并切换条件。

下面每行列出一处卡点。可以先想好结果，再点进[分步推导](https://xhahn.github.io/ascend-ai-infra/#derivations)验证。纸版附录 E 列出页码和实验脚本的例名。

| 章 | 初读时容易卡住的地方 | 动手验证 |
|:--:|---|---|
| 00 | 训练已经有答案，为什么不会偷看？ | 让模型[把「不」猜成「已」](https://xhahn.github.io/ascend-ai-infra/#calc-shift)。比较同一个位置的训练输入和推理输入。 |
| 01 | 从注意力的一行输出，怎样走到下一层、下一个字？ | 先算[两次残差](https://xhahn.github.io/ascend-ai-infra/#calc-ffn)。再用两个独立小例子看[位置如何改变点积](https://xhahn.github.io/ascend-ai-infra/#calc-rope)和[三个词表分数怎样变成概率](https://xhahn.github.io/ascend-ai-infra/#calc-logits)。 |
| 02 | 一次矩阵乘为什么既搬 128 MiB，又只搬 36 MiB？ | [分开数核内输入与主存读写](https://xhahn.github.io/ascend-ai-infra/#calc-reuse)。让权重多读一次，再比较整片均摊和按块分核的下界。 |
| 03 | 补齐到 64 B，为什么不能照这个长度写回？ | 比较[写回 32、34、64 B](https://xhahn.github.io/ascend-ai-infra/#calc-tail)。哪次会让末格从 65504 变成 117？哪次必须在写回前停止？ |
| 04 | 漏遮一个位置，为什么输出首项仍然相同？梯度从哪几路传回？ | 先由 [LSE 还原「眠」的权重](https://xhahn.github.io/ascend-ai-infra/#calc-lse)，再[分别固定两条路径](https://xhahn.github.io/ascend-ai-infra/#calc-backgrad)，用中心差分核对手算梯度。 |
| 05 | 两条路并行，为何一半一半分反而慢？ | [比较三种分流条件](https://xhahn.github.io/ascend-ai-infra/#calc-routes)。把带宽比 1∶3 变成数据量比，再加回上游共用的出口。 |
| 06 | AdamW 为什么要存两个历史量？ | [把梯度从 −4 改为 −2](https://xhahn.github.io/ascend-ai-infra/#calc-adam)。第一次的权重几乎一样，留到第二步的两个数却不同。 |
| 07 | 查询没离开本卡，怎样合并另一张卡的注意力？ | [交换接收顺序，再单独漏遮「觉」](https://xhahn.github.io/ascend-ai-infra/#calc-cp)。查全局位置、各块最大分数和两笔加权和。 |
| 08 | 恢复了同一份权重，又读到同一批样本，更新方向怎么反了？ | [只清空两个矩](https://xhahn.github.io/ascend-ai-infra/#calc-resume)。两次都按第 2 步校正，比较梯度项的符号。 |
| 09 | 两张块表都合法，为什么回读到了别人的字？ | [向未满的共享页追加两个不同后缀](https://xhahn.github.io/ascend-ai-infra/#calc-cow)，追踪偏移 3 的两次写入。 |
| 10 | 两段耗时分别排序，丢掉了什么？平均带宽够用，队列为何仍会增长？ | [交换两条请求的计算时间](https://xhahn.github.io/ascend-ai-infra/#calc-rank95)。再把相同的 40 条请求[集中在前半秒](https://xhahn.github.io/ascend-ai-infra/#calc-queue)。 |
| 11 | 单个权重的误差怎样传到输出？草稿通过率高就一定更快吗？ | [把还原值代回点积](https://xhahn.github.io/ascend-ai-infra/#calc-quant)。再按[第一次拒绝的位置](https://xhahn.github.io/ascend-ai-infra/#calc-spec)数交付量，与验证成本一起算。 |
| 12 | GRPO 用同一概率比，为什么有时会选未经裁剪的那一项？ | [保持比率 1.4，反转优势的符号](https://xhahn.github.io/ascend-ai-infra/#calc-grpo)。先乘后比较，保留负号。 |
| 13 | 估算 MFU 时，八颗芯片到底乘在哪里？ | [拆开前向、输入梯度和权重梯度](https://xhahn.github.io/ascend-ai-infra/#calc-mfu)。分别改变有效位置和用时，观察分子分母。 |
| 14 | 每份有 55 个槽位，为什么不能据此承诺每秒完成 45 条？ | [分别试 8、13、14 份副本](https://xhahn.github.io/ascend-ai-infra/#calc-bound)。先查提示 KV 的读取量，再查每条完整请求所需的乘加量。 |

**有些地方只需补一行。** 第 06 章把词表梯度乘回输入，第 08 章写出有效目标的分母，第 14 章区分批量轮次与单序列解码次数。原有的分块选择和容量滑块已经能验证相应结论，继续沿用。

在实验目录运行 `python3 derivation_lab.py` 可列出 20 个例名。运行 `python3 derivation_lab.py resume --all` 对照两种恢复方式，另加 `--json` 可检查未舍入的数值。

## 哪些意见改变了这本书

| 视角 | 实际遇到的困难 | 编辑决定 | 读者可以怎样检验 |
|---|---|---|---|
| 初学者 | 看到一行一列高亮，仍说不清哪一行代表「眠」，换一个数会影响哪里。点进推导后又要找刚才那一步。 | 把字、位置、输入行、乘法和结果放在一起。允许改变原表中的格子，离开图解去查正文后可回到原位。 | [矩阵实验](https://xhahn.github.io/ascend-ai-infra/#try-01)。先预测改一个输入与改一个权重各会影响哪些格子，再用键盘或手指逐格核对。 |
| 资深工程师 | 输出接近、带宽有余、末窗全部成功，都可能掩盖足以改变结论的错误。 | 先给出会被旧检查放过的输入，再让读者选新证据。把计算下界、带宽下界和实机验收分开。 | 试试[片上内存](https://xhahn.github.io/ascend-ai-infra/#w-ubplan)、[长文容量](https://xhahn.github.io/ascend-ai-infra/#w-capacity)和[回退演练](https://xhahn.github.io/ascend-ai-infra/#rollback-lab)，说明哪项证据仍然缺失。 |
| 教材作者 | 前后例子换了条件却沿用同一道题，可能把推理正确的读者判错。新章还得重新熟悉另一组数字。 | 回访同一个请求和同一行输出。题干单列假设，先预测，再看提示，最后换条件验证。 | 在[单缓冲](https://xhahn.github.io/ascend-ai-infra/#try-03)和[投机解码](https://xhahn.github.io/ascend-ai-infra/#try-11)里随意换条件，然后按照题干独立回答。 |

## 第一条线　一个结果为什么会掩盖两个错误

### 转一次视角，从矩阵格子走到掩码

矩阵图的两行是 [1, 2, 0]、[0, 1, 1]，都与列 [2, 1, 3] 相乘。把 2 增加到 3，第一行结果加 1，第二行没有变化。哪一行能感受到这次修改，取决于它对应的输入是否为零。

试读时还有一步容易跳过。知道一行怎样乘权重表，离知道「春」为什么占四分之一，还差两次计算。

1. [分别算 Q、K、V](https://xhahn.github.io/ascend-ai-infra/#attention-first)。把输入简化为两列，「眠」的 [0, 1] 从三张表分别取出第二行。
2. [算出「眠」的输出](https://xhahn.github.io/ascend-ai-infra/#qkv-mix)。用「眠」的 Q 和两个 K 打分，得到 0 和 ln 3。取指数后是 1 份和 3 份。「春」的 V 第一项由 2 改成 10，比例仍是四分之一，所以输出第一项只增加 2。

再到[掩码实验](https://xhahn.github.io/ascend-ai-infra/#w-qkv)检查未来位置「不」会不会影响当前结果。每次只改它投影后的值 V，查询和键保持不变。表中的分母用原始指数和表示。

| 计算方式 | 「不」的 V | 输出第一项 | 输出第二项 | 分母 |
|---|---|---:|---:|---:|
| 只读到「眠」 | 任意 | 5 | −1/2 | 4 |
| 错读未来 | [8, 0] | 44/7 | −2/7 | 7 |
| 错读未来 | [5, 0] | 5 | −2/7 | 7 |
| 错读未来 | [5, −1/2] | 5 | −1/2 | 7 |

**第一项一样时，第二项还可能暴露错误。两项都一样时，怎么办？** 最后一行恰好把原来的加权平均值再加了一份权重。分子和分母同步变化，平均值不动。这时可以把 V 换回 [8, 0]，也可以在实现能提供相同定义的归一化信息时，比较[指数和的对数](https://xhahn.github.io/ascend-ai-infra/#lse-check)。用同一输入验证两个不同实现，还要避免它们共享同一段错误的掩码代码。

### 再转一次，从前向走到梯度

回到正确掩码，令第一项输出为 y，损失为 (y − 4)² / 2。把一个分数提高一点，同时影响分子和分母。两项相减，得到 pⱼ(vⱼ − y)。这里求的是 y 对分数的导数，求损失导数还要乘 y − 4。

[第 04 章](https://xhahn.github.io/ascend-ai-infra/#qkv-backward)追到「眠」的第二个输入。它沿 Q 和 K 各收到 0.75 × ln 3，沿 V 收到 4.5，合计约 6.1479。在实验目录运行 `python3 block_lab.py paths`，用有限差分核对。[第 07 章](https://xhahn.github.io/ascend-ai-infra/#tp-backward)接着问，两个设备对同一输入的梯度要怎样合并？再把条件换成各卡持有不同数目的有效样本，检查损失平均的分母。

## 第二条线　把昇腾的规格变成可以推翻的判断

**同样减少一半搬运时间，两款芯片的收益相同吗？** 在[第 02 章](https://xhahn.github.io/ascend-ai-infra/#w-bound)取 256 行。取 BF16 Cube 最高档，假设只做必要读写且计算和搬运充分重叠，950PR 的计算、搬运下界分别约为 19.88 和 23.59 微秒。搬运时间减半，较大值降至 19.88 微秒。950DT 两项约为 17.67 和 9.44 微秒，较大值仍为 17.67 微秒。接下来值得采集的证据，是实际搬运字节、计算效率与重叠情况。

- **先看放不放得下。** [第 04 章](https://xhahn.github.io/ascend-ai-infra/#w-ubplan)的示例工作集占一个 AIV 的 225 KiB。再留 32 KiB 缓冲就要 257 KiB，超过给定预算 248 KiB。即使账面容量足够，还需核对临时空间、对齐和实际调度。
- **再看并行后有没有更快。** [第 13 章](https://xhahn.github.io/ascend-ai-infra/#whole-step)把第 07 章的梯度桶数、跨域流量和共享出口放到同一个时间单位，检验原先预计的 900 毫秒是否还可能成立。
- **最后判断能接多少请求。** [第 14 章](https://xhahn.github.io/ascend-ai-infra/#w-capacity)设每秒 45 条、每条输入 8192 个 token、输出 512 个，均摊到 8 份副本。每份仅解码冷读提示 KV 约需 3.086 TB/s，低于例中 950DT 的 4 TB/s。单看预填充的计算需求却已超过峰值。按书中完整计算量和冷读两项下界取大，至少要 16 份 950PR 或 14 份 950DT。这个数只用来排除明显不可行的配置。队列、并发驻留、长尾、额外算子与实际利用率都可能继续增加资源需求。

## 第三条线　用第二轮审读专找会被判错的正确答案

| 待复验的问题 | 决定与理由 |
|---|---|
| [五块数据到底要几拍](https://xhahn.github.io/ascend-ai-infra/#try-03) | 读、算、写各一拍，读写允许并行，单缓冲要等本块计算结束才能覆盖输入。五次开读在第 1、3、5、7、9 拍，第 11 拍写完。双缓冲为 7 拍，完全串行为 15 拍。题干现在写明采用哪一种。 |
| [抽样结果有一项对，算法对吗](https://xhahn.github.io/ascend-ai-infra/#try-11) | 拒绝后只补缺额与直接按目标概率重抽，两种方法最终都给 B 约 50%。继续比较 A 和 C 才能看出差异。这样无论图里选哪种方法，下面的问题都能独立成立。 |
| [为什么重算结果指向旧缓存](https://xhahn.github.io/ascend-ai-infra/#try-12) | 重新绘制两张卡的依赖。现在分开检查设备重算值、独立基准和旧缓存。读者可以只换一张卡，观察哪条证据先失效。 |
| [新请求都成功，可以宣布回退完成吗](https://xhahn.github.io/ascend-ai-infra/#rollback-lab) | 让第二窗的一条旧请求到第 300 秒才结束。第 210 秒开始复验时它仍未结束，末窗表现再好也不能确认已清空。若流式回答先露出产品错误再超时，仍需保留已观察到的错误并隔离。 |

## 哪些做法保留，哪些刻意收住

- **保留分层。** 初读者可以只数位置、乘一行、找一次等待。想看硬件细节时再展开 3510 工作集和多卡推导。性能分析从第一章就能练，完整的多卡时间线放在并行与通信之后。
- **有变化才让图动。** 数据移动、缓冲复用、缓存回退适合逐步看。对比两组数、检查一个等式时，保留可停读、可放大的表格。15 个随图实验都能换条件，纸质版附录 D 另给 15 道纸笔题。
- **分开记录看过和做过。** 不强制通关。旧版四道改题的作答单独保留，避免把旧答案计为做对新题。浏览器保存进度，换设备或站点需导出和恢复 JSON。实验的临时参数刷新后回到起始值。

## 阅读与实验界面

2027 年 1 月 2 日更新。[首页](https://xhahn.github.io/ascend-ai-infra/)按周或工程方向列出章节。精读模式把补充解释放在页边，小屏可点上标查看。文档模式保留目录，切换排版时尽量保持当前段落的位置。

- [矩阵乘法](https://xhahn.github.io/ascend-ai-infra/#matrix)可切换平面与立体。点一个输出格查看对应的行、列和三次乘法，再到[权重实验](https://xhahn.github.io/ascend-ai-infra/#matrix-lab)对照代码。
- [Roofline](https://xhahn.github.io/ascend-ai-infra/#w-roof)将芯片与行数配对，直接比较转折点两侧。[KV 分页](https://xhahn.github.io/ascend-ai-infra/#w-kv)从 8192 切换到 8193，[零失败试算](https://xhahn.github.io/ascend-ai-infra/#w-zero)从 298 切换到 299。
- [学习记录](https://xhahn.github.io/ascend-ai-infra/#notes)按实际作答显示统计。没有记录时可下载笔记模板。有内容后，笔记导出会略过空章。JSON 备份保留完整进度。

## 怎么复核

[完整离线包](https://xhahn.github.io/ascend-ai-infra/Ascend-A5-Complete.zip)中的《复核记录》列出数值、交互、打印和实验包检查。实验目录的 README.md 区分标准库、CPU、主机 C++ 与设备验证。旧矩阵计时文件若缺少正确性抽检和权重覆盖记录，需要用新版脚本重新采集。此轮没有在昇腾 950 设备上进行性能测量。
