# AI Infra 从入门到精深 · 哪些资料能教会人做工程判断？

2027 年 1 月　/　学习资料研究与昇腾 950 实践

[交互版](https://xhahn.github.io/ascend-ai-infra/#research)　[手册正文](https://xhahn.github.io/ascend-ai-infra/#c00)　[研究 PDF](https://xhahn.github.io/ascend-ai-infra/AI-Infra-Research.pdf)　[按条件找资料](https://xhahn.github.io/ascend-ai-infra/#field-library)

**选教材时，先看读完以后，读者能独立发现哪一种错误。**

同样是“学会 KV Cache”，一种结果是会背容量公式，另一种结果是能指出一个看似还剩 74 页的方案为什么实际缺 38 页。两者之间差了三步。把公式里的单位对应到请求，把请求放进真实的长度分布，再找一个会改变部署决定的反例。

给另一个人一份可以推翻的结论。例如，按公开代码补全长度的文件原序、每组 224 条、每页 128 个位置，39 组里有 17 组超过 3,760 页。要判断真实服务会不会排队，仍需接纳、释放、重计算与请求完成记录。

本研究核对了公开课程、工程文档、论文、作业代码与数据说明。随书复算在本地浏览器与 CPU 完成。没有在昇腾 950 实机跑分，也没有运行每一门课的完整集群实验。规格、工程案例、新编教学例与公开数据统计分开标注。

## 一、先读哪几组

不用把目录读完。选一组，带着一个需要作出的判断去读。

### 第一份可验证的实现 · 《动手学深度学习》与 CS336 Basics

先用一个数画反向路径，再沿测试接口逐层检查 Transformer。第一次失败发生在哪一层，比最终是否能生成文字更有用。

[A1](#ref-A1)　[A4](#ref-A4)

### 第一份定量预算 · How To Scale Your Model 与 950 白皮书

先写公式，最后填入 950PR 或 950DT 的同口径数字。用一个快得可疑的结果检验自己的假设。

[B1](#ref-B1)　[B2](#ref-B2)

### 第一份可信的时间记录 · PyTorch Benchmark 与 MindStudio

先用成组测量稳定短调用，再回到主机与设备时间线。记录同步点和原始样本，保留另一种解释。

[B4](#ref-B4)　[B5](#ref-B5)

### 第一次审算子 · Ascend C、FlashAttention 与 CS336 Systems

把尾块和掩码当作两种故障注入点。独立核对写入范围、输出、归一化量与梯度。

[C2](#ref-C2)　[C5](#ref-C5)

### 第一张并行布局图 · Sharded Matmuls、Ultra-Scale 与 HCCL

给每个切片标上形状和通信组。放进流水后再数同时存活的激活，回到 950 文档复核接口。

[D1](#ref-D1)　[D3](#ref-D3)　[D6](#ref-D6)

### 第一次恢复训练 · DataLoader、MindSpeed 与 DCP

记录预取到哪里、哪一步已经提交，再中断一次。以样本 ID 和下一步参数验证恢复。

[E1](#ref-E1)　[E4](#ref-E4)

### 第一次做容量规划 · PagedAttention、Splitwise 与 Azure 公开数据

先画单条请求的最后一页，再用两种公开长度检验预算。最后列出估算真实并发仍缺的字段。

[F1](#ref-F1)　[F2](#ref-F2)

### 第一次独立排障 · MindStudio 服务案例与 Google SRE

先写两种会导致同一现象的原因，选择能把它们分开的记录，再决定复测、灰度或回退。

[B7](#ref-B7)　[H3](#ref-H3)　[H7](#ref-H7)

## 二、这些资料为什么有用

### 把看不见的状态画出来

《动手学深度学习》用分离张量改变梯度路径。TinyTorch 让读者补一条局部求导规则，Needle 再要求收齐所有上游贡献。三份材料合起来，能解释为什么前向都等于 8，梯度却可能是 4 或 12。能把依赖画出来，才知道该在何处检查。

**检验方法**　删去图中的一条边。先预测哪项会变，再写一个断言。　[A1](#ref-A1)　[A3](#ref-A3)　[A4](#ref-A4)

### 用下界判断哪些解释还成立

Scaling Book 把形状翻译成运算量和字节数。白皮书提供特定型号的边界。MLSys·im 再问改变哪项资源最有效。三者连用，能在跑分前估量级，跑分后用同一个式子检查计时和假设。

**检验方法**　把时间缩短 10%，判断需要多高的带宽、算力或复用率。　[B1](#ref-B1)　[B2](#ref-B2)　[B3](#ref-B3)

### 让错误有机会暴露

FlashAttention 解释为什么可以只保存少量统计量。CS336 的作业测试把其中的对数归一化量也拿来比对。这样即使错误权重凑出了正确输出，仍有第二条验证路径。昇腾算子的尾块同样需要专门的边界输入。

**检验方法**　先展示一个错误程序为什么能过原测试，再加一条能拦住它的测试。　[C2](#ref-C2)　[C5](#ref-C5)　[C6](#ref-C6)

### 给相似症状设计鉴别实验

性能剖析工具能指出空档在哪里。慢进程论文进一步按长度与分段比较，服务案例则把等待和缓存、组批记录对齐。把这些方法放在一起，能区分“卡在等数据”和“同样多的输入需要更多计算”。

**检验方法**　列两种解释，写下同一个指标在两种解释下应怎样变化。　[B5](#ref-B5)　[E2](#ref-E2)　[H3](#ref-H3)　[H4](#ref-H4)

### 让真实分布挑战玩具模型

分页论文解释空间如何分配，公开轨迹保留每条输入和输出的配对。再读逐轮调度和分块预填充，就能说清只有长度为什么不足以预测等待。换一批数据，原来的容量余量可能消失。

**检验方法**　保留基线，换一个分布或一条调度规则，报告哪一个结论改变了。　[F1](#ref-F1)　[F2](#ref-F2)　[F4](#ref-F4)　[F5](#ref-F5)

### 用最终交付结果约束局部优化

Ultra-Scale 一起看吞吐与内存，RobustRL 按阶段定义可恢复状态，SRE 的灰度手册要求规定验收对象与停止条件。它们都要求说清工作是否真正完成。少算的 token、缩短的内核时间和用户少等的时间可能完全不同。

**检验方法**　给出一个局部指标变好、你仍会暂停上线的例子，再写明重新放量的条件。　[D6](#ref-D6)　[G5](#ref-G5)　[H2](#ref-H2)　[H7](#ref-H7)

## 三、六个可以重做的推演

以下推演由手册重构。公开样本注明来源，其余数字用于教学。

### 两个输出都等于 5，哪个实现错了？

**相同结果可能掩盖不同计算**

“眠”应当只看见前两个位置。假设三处未归一化的份数为 1、3、3，值为 2、6、5。遮住第三处时，(2 + 18) ÷ 4 = 5。忘记遮挡时，(2 + 18 + 15) ÷ 7 也等于 5。只看这一行的这个分量就会漏掉错误。

只把第三个值从 5 改成 8。正确实现仍给 5，错误实现给 44 ÷ 7。另一种检验是在相同分数下比较对数归一化量，正确值为 ln 4，漏遮时为 ln 7。它能在原来的特殊输入上直接区分两条路径。

再往前一步。若只遮住分子，改变第三个值也不会影响输出。这时应再截掉第三个位置，看 20 ÷ 7 是否回到 5。最有价值的测试是能排除一种具体错误的测试。

[回手册验证](https://xhahn.github.io/ascend-ai-infra/#check-lab)　[A1](#ref-A1)　[C5](#ref-C5)　[C6](#ref-C6)

### 测出 20 微秒，算得太快反而有问题？

**用物理约束反查计时**

假设 950PR 的这一档只用 Cube 做稠密 BF16 乘法。形状为 256 × 4096 乘 4096 × 4096。冷读一次输入和权重，写一次输出，三项共 36 MiB，即 37,748,736 字节。

带宽上限 1.6 TB/s，20 微秒最多通过 32,000,000 字节。若形状、精度和计时边界都正确，至少 5,748,736 字节没有经过假定的这条主存路径。可能是缓存复用，也可能漏计了准备阶段。只靠这个差额无法求出缓存命中率。

再把报告值换成 18 微秒。按每次乘加计两次，共 8,589,934,592 次运算。432 TFLOP/s 对应约 19.88 微秒的计算下界。此时即使所有权重都在片上，缓存也不足以解释结果。先检查实际工作量、计时与规格。

[回手册验证](https://xhahn.github.io/ascend-ai-infra/#reverse-roof)　[B1](#ref-B1)　[B2](#ref-B2)　[B3](#ref-B3)

### 两个副本都读了八个 token，工作量却不同

**从计数换到配对数**

每个副本都收到两篇独立文章。甲为 6 和 2 个位置，乙为 4 和 4。每篇不跨结尾预测，都是 8 个输入、6 个有效目标。只核对总长度和目标数，会判断负载相同。

若保留所有输入位置，段内因果注意力含自身，长为 n 的文章共有 n(n+1)/2 个有效配对。甲有 21 + 3 = 24 对，乙为 10 + 10 = 20 对。这个 20% 是配对数差异，不能直接写成步时差异。

这道题改编自慢进程论文分析长度分布的思路。要在设备上核实，先固定总形状、段内因果规则、输入准备与进程位置，只改变分段边界。再交换进程位置复测。检查具体内核有没有真的跳过不可见的块。

[回手册验证](https://xhahn.github.io/ascend-ai-infra/#packed-work)　[D6](#ref-D6)　[E2](#ref-E2)　[E3](#ref-E3)

### 平均还余 15 页，为什么 17 组超限？

**用真实长度检验平均数**

Azure 的两份长度样本共 28,185 条。假设输入和生成长度为 I 和 O，每条只算 I + O − 1 个已写位置，每 128 个位置一页，页尾不共享。以文件原顺序每 224 条构造一个同时驻留的压力样本，尾组单列。预算是 3,760 页。

代码补全 8,819 条得 39 个整组，余 83 条。每组均值 3,744.85 页，峰值 4,490，17 组超限。对话 19,366 条得 86 组，余 102 条，均值 2,499.71 页，最大 3,032，没有整组超限。

把代码样本的起点后移 112 条，原始第 561 至 784 条共有 471,766 个已写位置。合并取整得到 3,686 页，逐请求取整实际需 3,798 页。前者看似余 74 页，后者缺 38 页。原表缺少结束时间，此处没有测量真实服务的同时在途数。

[回手册验证](https://xhahn.github.io/ascend-ai-infra/#workload)　[F1](#ref-F1)　[F2](#ref-F2)　[H3](#ref-H3)

### 两次首个 token 都慢到 620 毫秒，先查哪里？

**一个症状需要两套能区分的证据**

假设在同一台 950DT 上做两次回放，首 token 延迟 p95 同为 620 毫秒，排队快照都是 4、18、37 条。先别加卡。缓存页不够会排队，主机调度慢也会排队。

甲的空闲页接近零，分配失败事件增加 24 次。乙还有七百多页，调度 p99 从 2 毫秒变成 42 毫秒。此时应分头追查页分配和组批。24 次事件不一定对应 24 个请求。也不能拿两个分布的 p95 和 p99 相减求某一条的等待。

对甲只调低在途上限，对乙只移除已查到的主机争用。重放一致的到达清单，从原定发起时刻检查达标数，防止等待被挪到入口。数字为教学构造，借鉴昇腾案例的诊断顺序。

[回手册验证](https://xhahn.github.io/ascend-ai-infra/#diagnose-lab)　[B7](#ref-B7)　[H3](#ref-H3)　[H4](#ref-H4)

### 优化后的两个进程，单项收益为何加不起来？

**每改一次都得重算关键路径**

假设八个进程齐了才一起传 6 毫秒。六个进程在 20 毫秒就绪，其余两个分别在 25、28 毫秒就绪。总时间 28 + 6 = 34 毫秒。

只让最晚的进程变成 20，整步还要 25 + 6 = 31 毫秒。只修另一个，仍是 34 毫秒。两者都修到 20，整步 26 毫秒。两次单改的收益为 3 和 0，合起来却省了 8。

较早进程的改进第一次没显示，是因为另一个依赖更晚。这也是为何要做基线、两个单改和组合共四组对照。若真实通信可以提前分桶并与计算重叠，要重画依赖。

[回手册验证](https://xhahn.github.io/ascend-ai-infra/#two-late)　[A6](#ref-A6)　[D4](#ref-D4)　[E2](#ref-E2)

## 四、从入门到精深的九步大纲

00 至 14 章是手册正文。下列九步按能力组织，可以重复使用同一章。首次学习可按手册的六周计划推进，进阶练习、延伸阅读与设备准备另计。

### 01　讲清一条请求

追踪输入、缓存、第一次与后续输出。

- 交付　画一张带时刻和位置数的请求图。
- 验收　让请求提前一轮结束。解释缓存写入数为何仍比屏幕上的 token 数少一。
- 手册　[第 00–01 章](https://xhahn.github.io/ascend-ai-infra/#walk-request)　[A1](#ref-A1)　[A7](#ref-A7)

### 02　算出一台设备的边界

张量形状、数据类型、片上存储与 Roofline。

- 交付　写出一次计算的运算量、字节数、两个时间下界和假设。
- 验收　用 18 与 20 微秒两份记录区分“缓存可能解释”和“计算都来不及”。
- 手册　[第 01–02 章](https://xhahn.github.io/ascend-ai-infra/#reverse-roof)　[B1](#ref-B1)　[B2](#ref-B2)　[B3](#ref-B3)

### 03　实现与验证最小模块

因果注意力、梯度、尾块、数值误差。

- 交付　写出最小实现、参考值和两个能让错误程序失败的输入。
- 验收　故意让错误实现也输出 5。你的第二道检查能否把它找出来？
- 手册　[第 01、03–04、06 章](https://xhahn.github.io/ascend-ai-infra/#check-lab)　[A4](#ref-A4)　[C2](#ref-C2)　[C5](#ref-C5)　[C6](#ref-C6)

### 04　建立可信的性能基准

同步、预热、稳态、原始分组与编译复用。

- 交付　保留测量顺序和边界，提交冷启动次数变化后的整份作业估计。
- 验收　同一组均值构造两种尾部。明确还需要哪条记录。
- 手册　[第 02–04 章](https://xhahn.github.io/ascend-ai-infra/#time-review)　[B4](#ref-B4)　[B5](#ref-B5)　[C7](#ref-C7)

### 05　把训练扩到多机

切分、通信组、灵衢、流水和专家路由。

- 交付　画一个多机布局，交付两条扩展曲线和跨框流量下界。
- 验收　总工作量不变，交换两个进程或改变切分。检查最晚完成的是谁。
- 手册　[第 05–07、13 章](https://xhahn.github.io/ascend-ai-infra/#cut-bound)　[D1](#ref-D1)　[D2](#ref-D2)　[D4](#ref-D4)　[D6](#ref-D6)　[D7](#ref-D7)

### 06　让进程故障后接着算

数据流、预取、分段、检查点与随机状态。

- 交付　比对连续运行和恢复后的第一批 ID、目标数、梯度、权重与进度。
- 验收　故意恢复到预取游标。展示错误对照怎样漏掉数据，再纠正。
- 手册　[第 08、13 章](https://xhahn.github.io/ascend-ai-infra/#input-lab)　[E1](#ref-E1)　[E2](#ref-E2)　[E3](#ref-E3)　[E4](#ref-E4)　[E6](#ref-E6)

### 07　用另一种负载挑战容量

分页、前缀、调度、量化与投机解码。

- 交付　列出每条请求的页数、整组分布、尾部风险和压测方案。
- 验收　换对话与代码长度，改变分组起点。说清缺少哪些数据就不能承诺并发。
- 手册　[第 09–11 章](https://xhahn.github.io/ascend-ai-infra/#workload)　[F1](#ref-F1)　[F2](#ref-F2)　[F3](#ref-F3)　[F4](#ref-F4)　[F7](#ref-F7)

### 08　管理模型以外的状态

后训练、生成池、工具、权重发布和恢复。

- 交付　给一次多轮调用标明版本、可恢复边界和等待依赖。
- 验收　让一条轨迹中断，说明哪些结果可复用，少做工作会不会更早完成。
- 手册　[第 12 章](https://xhahn.github.io/ascend-ai-infra/#rl-recovery)　[G2](#ref-G2)　[G3](#ref-G3)　[G5](#ref-G5)　[G6](#ref-G6)

### 09　用反例验收一次发布

追踪、归因、质量、成本、调度与灰度。

- 交付　列出两种可能原因、一次受控复测、放量条件和回退后的检查。
- 验收　换一个场景，让同一项优化变得不值得上线，说明决定发生变化的原因。
- 手册　[第 13–14 章](https://xhahn.github.io/ascend-ai-infra/#diagnose-lab)　[H1](#ref-H1)　[H2](#ref-H2)　[H3](#ref-H3)　[H4](#ref-H4)　[H7](#ref-H7)

## 五、编写教程的八条实践

**1　把问题写成一次选择**

谁要等什么结果？哪条约束不能变？先写出 A 与 B 的选择规则。质量、延迟、成本应各有可观测的判据。

**2　固定最小对照**

锁定输入、随机状态、硬件型号、软件版本和比较单位。先给能手算的输入、参考实现和一个预期失败样例。

**3　画状态与依赖**

标出每一步谁持有数据、读写多少、什么时候可以释放。把主机时间、设备时间和用户时间画在明确的边界内。

**4　算一次，再反推一次**

正向估算容量、带宽或延迟下界。再给一条可疑的测量，反推它至少要求多少带宽、复用或重叠。

**5　只改一项，主动让它失败**

先做有解答的例题，再回答无选项的变式。用边界输入、刻意漏掉的步骤和相反解释检查测试是否足够敏感。

**6　保存原始记录**

固定工作量，说明同步点、首轮、预热、重复次数与次序。比较前先核对输出、完成量和错误。保存明细，注明哪些数据没有采到。

**7　换负载并复核决定**

至少换一个分布、规模或故障条件，找出决策转折点。写明何时有效、什么证据会推翻结论、如何回退。

**8　隔一段时间再来一次**

撤去公式和选项，用新题检查记忆与迁移。先给提示，允许二次作答。独立答对、看过解法和完成阅读分开记录。

### 六项验收标准

**可解释**　读者能画清谁依赖谁，并用自己的话讲一次计算。

- 需要返工的迹象　用术语替代因果解释，无法指出具体张量、队列或时间段。

**可复算**　输入、分母、单位和边界齐全，另一人能得到同一结果。

- 需要返工的迹象　拿峰值当实测，混用 GB 和 GiB，漏掉取整或失败。

**可检错**　一个已知错误的变体会被某项检查拦下。

- 需要返工的迹象　只测一次成功样例，或者只比较最终文字。

**可归因**　至少列两种解释，提出能把它们分开的观测或实验。

- 需要返工的迹象　看见相关曲线就断言原因，同时修改多个变量。

**可迁移**　更换条件后给出新结论，注明还缺什么证据。

- 需要返工的迹象　把一个后端的实现、一个数据集的比例直接推广。

**可决策**　写出采用、补测或回退的理由与验收方式。

- 需要返工的迹象　只有平均吞吐，没有正确性、质量、成本和恢复门槛。

### 同一份上线评审，怎样看出能力差异

**1　只复述数字，容易放错版本**

“全站 97.2% 达标，高于 95%，可以增加流量。”缺少分母和分组。同一结果可以来自两个都过线的版本，也可以由大量旧版请求掩盖新版退化。请先要两份按版本拆开的记录。

**2　拆开分母，才能作出当前决定**

900 条旧版有 882 条达标，100 条新版只有 90 条达标。合计 972 条没算错。新版另有两条失败，排队 p95 为 220 毫秒，还答错一道关键题。旧版可接手时，应先停止新版接流并核验恢复。

**3　更换条件，检查能否独立迁移**

隔几天，把新版改为 100 条全部达标，失败数为零。读者能否区分“本次通过”和“足以承诺长期失败率”？即使每条都独立且真实失败率为 1%，100 条全成功的概率仍约 36.6%。

**4　把工程判断写成能复核的结论**

若预先固定 100 条且零失败，独立同分布假设下，95% 单侧失败率上限约为 2.95%。可以按演练规则继续小流量观察。要承诺长期目标，还需跨时段、分故障域抽样，并预先约定停止条件。

独立验收时，先把数字换掉，再让同伴只看记录复算。能发现合并错误、指出缺失数据、给出下一步动作，三项分开记。背出 97.2% 不计入。

[改样本量再试一次](https://xhahn.github.io/ascend-ai-infra/#w-zero)　[H2](#ref-H2)　[H7](#ref-H7)

[NIST · 二项比例置信区间](https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm)　[R · binom.test 精确检验](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/binom.test.html)

### 这次怎样改写手册

**1　保留同一系统，允许缩小问题**

沿用一条从「春眠」开始的请求和同一份模型预算。进入算子或梯度时，缩到能在纸上逐项检查的输入。回到全机时重新列出假设。

**2　把性能测量提前**

从第 02 章开始就区分下界、模型预测和实测。到算子阶段先检查输出，再比较首轮和稳态。进阶才要求对齐多卡与服务时间线。

**3　用昇腾承接可迁移的原理**

从通用课程借鉴求导、数据移动和调度方法。落实为 950PR、950DT 的规格档位、Ascend C 的搬运方向、HCCL 的通信组和 MindStudio 的采集范围。其他平台的线程组织、接口和性能比值需要重新核实。

**4　把“精深”放在判断改变的地方**

进阶练习保留原始记录，同时改变一个条件。把一次输出、均值、总长度或单项提速都相同的两份方案摆在一起，要求读者找到足以改变决定的那一条证据。

## 六、选材与证据

**1　从开发者的决定反查资料**

先列真实任务，再找可复核的依据。入门看能否画出状态变化，实践看能否独立复现，进阶看能否推翻原来的判断。检索覆盖中英文教材、课程作业、软件源码、厂商文档、数据集与系统会议论文，重点追踪到 2026 年的公开工作。

**2　把“值得读”落实到一节或一个测试**

每组都要回答四个问题。读到哪一段？它教会哪种方法？读者能交什么？什么情形会使结论失效？同一主题有很多复述时，优先保留原论文、能运行的作业、公开样本与明确标明适用范围的接口文档。

**3　按证据的用途配对**

原论文解释为什么做，测试暴露容易漏掉的条件，厂商文档确认具体型号和软件版本，测量才回答当前机器快不快。缺一环时明确标注。课程作业、论文实现与 950 设备实验各有边界。

**4　核对可追溯性，避免用数量代替质量**

选出 56 个问题，按八个方向排列。部分问题共用同一来源，也有问题需要多份材料对读。任务引用 116 个不同地址，另有两份教学研究、一份数据许可和一份统计复算文档，共 120 个地址。公开源码尽量固定到提交或版本，持续更新的网页仍可能变化。

### 什么时候该换一本书

**刚学框架，先补全模型还是先看编译器？**

先选《动手学深度学习》的分离计算，再补 CS336 的一小段接口。能指出哪条梯度路径丢失，再读编译器如何改写计算图。若两份实现的输出还没对齐，计时会把少做工作误当成提速。

**切换依据**　能在三个位置上复现错误，就先修模型。只有编译后才出错时转到 C7。　[A1](#ref-A1)　[A4](#ref-A4)　[C7](#ref-C7)

**看了速度排名，能给 950 选排程吗？**

先用 Ultra-Scale 追踪一个微批何时释放。再查 HCCL 的通信组与 950 的实际拓扑。前者能解释为什么少留激活，后者决定新次序是否多跨一次机框。设备数相同也可能有不同的慢路径。

**切换依据**　交两张图。一张标激活的生存期，另一张标每个通信组过哪条边。　[D2](#ref-D2)　[D3](#ref-D3)　[D6](#ref-D6)

**服务变慢，先照着论文拆开预填充和解码？**

先按 MindStudio 案例找等待落在哪一段。若主机线程已经排队，先做一次隔离争用的对照。若长提示拖住了解码，再读 Sarathi-Serve 的分块和 DistServe 的分池，比较新增的数据移动。

**切换依据**　只有新方案省下的等待能覆盖新增的传输与排队，才有理由进一步试。　[H3](#ref-H3)　[F4](#ref-F4)　[F5](#ref-F5)

### 关于学习效果，研究支持什么

**1　为什么在例题后换条件**

美国教育科学研究所 IES 的实践指南在表 2 中区分了证据强弱。交替阅读解例与独立解题、把图与文字对应、连接具体与抽象，均有中等证据。章节因此先给小输入，再撤去选项，让读者自己算第二组数。

**2　为什么分别记录“看过”和“能做”**

同一指南对用小测再次接触关键内容、要求深入解释给出较强支持。看过解析后立刻答对，仍可能是在复述。手册把章节完成、读过的资料和独立解题分开保存，留一题给日后回访。

**3　这能否证明工程能力会提升**

Freeman 等在 PNAS 汇总 225 项本科理工科研究，其中 158 项报告成绩，主动学习组平均高约 0.47 个标准差。结果支持让学生参与解题的方向。对象、教学安排和评价方式与工程师自学不同，不能把效应量当作本手册的收益。

[IES 教学实践指南 · 表 2](https://ies.ed.gov/ncee/WWC/Docs/PracticeGuide/20072004.pdf)　[Freeman 等 · PNAS 2014](https://pmc.ncbi.nlm.nih.gov/articles/PMC4060654/)

### 数据来源

数据由 Microsoft Azure Public Dataset 发布，按 CC BY 4.0 使用。出处为 Pratyush Patel、Esha Choukse、Chaojie Zhang、Aashaka Shah、Íñigo Goiri、Saeed Maleki、Ricardo Bianchini，Splitwise: Efficient Generative LLM Inference Using Phase Splitting，ISCA 2024。这里移除了调用时间，保留两列长度和行序，重新计算缓存页数并绘图。

[Code 与 Conversation 数据说明](https://github.com/Azure/AzurePublicDataset/blob/77ed9f007086c68a9780a2091a1259523fef508d/AzureLLMInferenceDataset2023.md)　[Splitwise · ISCA 2024](https://www.microsoft.com/en-us/research/publication/splitwise-efficient-generative-llm-inference-using-phase-splitting/)　[原库许可](https://github.com/Azure/AzurePublicDataset/blob/77ed9f007086c68a9780a2091a1259523fef508d/LICENSE)　[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

本研究核对了公开课程、工程文档、论文、作业代码与数据说明。随书复算在本地浏览器与 CPU 完成。没有在昇腾 950 实机跑分，也没有运行每一门课的完整集群实验。规格、工程案例、新编教学例与公开数据统计分开标注。

## 七、按条件选择阅读顺序

**1　手边只有半小时**

先读 B1 的两条时间下界和 B2 的规格表，回到第 02 章反推 20 微秒。若最大困难是理解“形状”，先做 A2 的三道小题。

**2　想从源码入手**

优先 A4 与 C5 的测试接口。对每个断言写一个会让它失败的输入，再读相应实现。仓库很大时，用一条失败的断言决定下一段读什么。

**3　负责实机优化**

把 B4、B5 与 C2 放在一起。先查当前版本支持什么，再验证输出，最后谈性能。静态论文图不能说明本次启动实际走了哪条路径。

**4　负责生产值班**

先选 H3，再读 F2、H1 和 H7。一个给诊断步骤，一个给输入分布，一个给测量口径，最后一个要求把发布和退回都写成可以执行的检查。

同一行的编号可以直接跳到资料卡。动手条件表示完成卡片中练习所需的最少工具。纸笔包含浏览器，Python 项目可能需要 CPU 版 PyTorch。标为设备的练习要在有权限、版本已配套的昇腾环境复测。

**只有浏览器和纸笔**　从一组输入出发，完成一次推导、一次预算和一次故障判断。F2 只用在线图解，另写程序复算为选做。

[A1](#ref-A1)　[B1](#ref-B1)　[C3](#ref-C3)　[F1](#ref-F1)　[F2](#ref-F2)　[H3](#ref-H3)

**想把代码写扎实**　从小张量开始，逐步增加梯度、分块、误差和形状变化。

[A2](#ref-A2)　[A3](#ref-A3)　[A4](#ref-A4)　[C2](#ref-C2)　[C5](#ref-C5)　[C6](#ref-C6)

**负责训练与集群**　先画拓扑和分片，再分析等候、输入供给与中断恢复。

[D1](#ref-D1)　[D2](#ref-D2)　[D4](#ref-D4)　[D6](#ref-D6)　[E2](#ref-E2)　[E3](#ref-E3)　[E4](#ref-E4)　[E7](#ref-E7)

**负责推理与发布**　让真实请求长度进入实验，再研究调度、交接和上线验收。

[F2](#ref-F2)　[F3](#ref-F3)　[F4](#ref-F4)　[F5](#ref-F5)　[H1](#ref-H1)　[H3](#ref-H3)　[H7](#ref-H7)

**已有经验，追踪新工作**　把论文的创新拆成一个能独立验证的假设，关注无法移植的条件。

[D7](#ref-D7)　[E3](#ref-E3)　[E6](#ref-E6)　[F6](#ref-F6)　[G2](#ref-G2)　[G4](#ref-G4)　[G5](#ref-G5)　[G6](#ref-G6)　[H5](#ref-H5)

## 八、56 个问题与原始出处

### A　模型与系统基础 · 追一次计算

从张量、梯度和排程开始，搭出可以逐层验证的语言模型。

<a id="ref-A1"></a>

#### A1　同一个数，为什么能得到两种梯度？

**《动手学深度学习》**　·　入门　·　纸笔　·　中文

- 读到哪里　1.5 自动微分，特别是分离计算与章末练习
- 为什么有用　把 u = x² 代入 z = u × x。分离 u 之前和之后，前向结果相同，反向可走的路径变了。这个例子让人看见计算图究竟记录了什么。
- 自己做一次　取 x = 2，画两张图。检查两次 z 都是 8，梯度分别是 12 和 4。再检查下一轮是否清空旧梯度。
- 适用边界　分离张量和冻结整个网络的参数有不同影响。这个例子也不能说明每层保存了多少激活。

<details><summary>自检依据</summary>

x = 2 时两张图都输出 8。完整图的梯度是 3x² = 12。若把 u 当常量，梯度仅为 u = 4。重新求导前先检查已有梯度会不会累加。

</details>

[自动微分](https://zh.d2l.ai/chapter_preliminaries/autograd.html)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#w-gradpaths)

<a id="ref-A2"></a>

#### A2　怎样证明一个张量表达式真的等价？

**Tensor Puzzles**　·　入门　·　Python　·　英文

- 读到哪里　第 3、6、14 题的循环定义与张量接口
- 为什么有用　先写清每个输出下标的含义，再求出一次处理所有下标的表达式。两种写法可用同一输入互相核对。
- 自己做一次　对 4 列输入分别构造上三角掩码和有效长度掩码。取三行有效长度 0、1、4，核对边界，再检查拼接后能看见的范围。
- 适用边界　限制可用操作是为了练习广播。短表达式不保证昇腾上只启动一个算子。

<details><summary>自检依据</summary>

列号 j 从 0 起。上三角含对角线时保留 j ≥ 行号的格。长度掩码保留 j < 有效长度的格，三行留 0、1、4 格。因果性另要求 j ≤ 行号，独立样本不跨段。全遮行要单独处理。

</details>

[Tensor Puzzles](https://github.com/srush/Tensor-Puzzles/blob/ad5069f7ef48523f733d445a7f94e93427d64f2d/README.md)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#w-mask)

<a id="ref-A3"></a>

#### A3　反向传播为什么要把多个贡献合在一起？

**TinyTorch × CMU Deep Learning Systems**　·　实践　·　Python　·　英文

- 读到哪里　Module 06 的反向接口，接着读 Needle 作业的 compute_gradient_of_variables
- 为什么有用　前者让人补齐算子的局部导数，后者把逆拓扑遍历和贡献归集留给读者。两项作业刚好将局部规则与整图调度分开。
- 自己做一次　让同一参数既参与乘法也参与加法，故意覆盖上一次贡献。用中心差分找到哪条路径丢了。
- 适用边界　CMU 课程评分有账号条件。可用手算、有限差分和随书测试自检，不能据此声称通过课程评分。

<details><summary>自检依据</summary>

令 z = w² + w。w = 2 时两条边各贡献 4 和 1，中心差分应接近 5。只剩 4 或 1 说明漏加了一条贡献。先画图，再查累加的位置。

</details>

[TinyTorch 06](https://mlsysbook.ai/tinytorch/modules/06_autograd.html)　[Needle 自动微分接口](https://github.com/dlsyscourse/hw1/blob/aef53fc0a64652fb280a392d9194ee70d14d093a/python/needle/autograd.py)　[课程作业说明](https://dlsyscourse.org/assignments/)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#autograd-lab)

<a id="ref-A4"></a>

#### A4　模型输出看起来合理，怎么找第一处偏差？

**Stanford CS336 · Basics**　·　实践　·　Python　·　英文

- 读到哪里　tests/test_model.py，从线性层、SwiGLU 到整块 Transformer
- 为什么有用　把一张计算图切成一组有明确输入输出的函数。每个接口有单独对照，避免只靠最后生成的文字猜错误位置。
- 自己做一次　按顺序补完随书 block_tasks.py。保留第一个失败输入、预期值和实得值，再记录整段计算与逐步生成的误差。
- 适用边界　课程的权重、快照和形状属于作业。随书微型解码器只复现测试思路，不能替代模型质量评估。

<details><summary>自检依据</summary>

若第一行能读到第二行，改坏未来的值就会改变早先的输出。先修因果边界，再补残差与逐步缓存。最终三行都应与从头计算一致，不能只验最后一行。

</details>

[模型测试源码](https://github.com/stanford-cs336/assignment1-basics/blob/a158843b20107949f1a8d7df1b05cd33b9166712/tests/test_model.py)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#block-lab)

<a id="ref-A5"></a>

#### A5　如何练习还没有见过的调度顺序？

**Operating Systems: Three Easy Pieces**　·　入门　·　纸笔　·　英文

- 读到哪里　CPU Scheduling 及配套作业仓库的模拟器使用说明
- 为什么有用　模拟器把出题和揭晓分开。同一个策略可换到达顺序或服务时间，迫使读者自己推演队列。
- 自己做一次　两条作业同时到达，需 8 和 2 毫秒。用先来先服务比较两种先后顺序，再到调度图里看改变预填充分块的效果。
- 适用边界　操作系统作业没有共享注意力缓存的假设。推理调度还要考虑每轮所做的工作和可用缓存。

<details><summary>自检依据</summary>

按先来先服务且不可抢占，长作业 8 ms、短作业 2 ms 同时到达。短作业排在前面时，平均完成时刻为 6 ms，反序是 9 ms。总用时都是 10 ms。

</details>

[OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/)　[作业与模拟器](https://github.com/remzi-arpacidusseau/ostep-homework/blob/afb36ca8ddbf81d847d18f6bd18a87f0a18667f2/README.md)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#w-scheduler)

<a id="ref-A6"></a>

#### A6　一个值得复查的实验最少要写清什么？

**Datawhale《模型之下》**　·　入门　·　纸笔　·　中文

- 读到哪里　Part 05 推理服务交付与端到端性能回归
- 为什么有用　先固定输入与判据，再跑基线、两项单改和两项全开。组合也要单独验收，避免把两个局部收益直接相加。
- 自己做一次　为 950 的算子融合和图回放列四格实验表。提前写明允许误差、输入形状、启动次数和整份作业用时。
- 适用边界　原项目的环境标识按其设备定义。这里借鉴对照设计。若目标后端不支持某组合，注明缺测。

<details><summary>自检依据</summary>

保留基线、只融合、只回放、两者都用的四行记录。若某组合不受支持，标明缺失。总时长含启动与所有迭代，两个单改的收益不能代替第四行。

</details>

[推理项目](https://datawhalechina.github.io/hugging-infra/05_Integrated_Projects_and_Decisions/01_Inference_Service/index.html)　[性能回归项目](https://datawhalechina.github.io/hugging-infra/05_Integrated_Projects_and_Decisions/03_Performance_Optimization_Delivery/index.html)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#time-review)

<a id="ref-A7"></a>

#### A7　没有设备，能不能先验证增量解码？

**Tiny-LLM · Learn LLM Serving**　·　实践　·　Python　·　英文

- 读到哪里　课程路线图、Week 2 Day 1 的 KV Cache 与测试命令
- 为什么有用　先建立能逐轮比较的参考，再替换某个模块。把语言模型依赖的时间顺序变成一组可检查的输入和输出。
- 自己做一次　在随书小模型的三行输入末尾再添第一行，分别按 1+3 和 2+2 个位置分段。比较逐行解码与整段计算的每个输出。
- 适用边界　原课程有 Mac、MLX 和原生扩展环境要求。手册的小输入可用标准库完成，不测该后端速度。

<details><summary>自检依据</summary>

取随书 X 的三行，末尾再添第一行。逐个位置调用 step，在第 1 或 2 个位置后暂停并保留 K、V。恢复后逐行对齐 whole 的同一行，最后两份缓存都长 4。

</details>

[Tiny-LLM 路线](https://skyzh.github.io/tiny-llm/)　[第 2 周 · KV Cache](https://skyzh.github.io/tiny-llm/week2-01-kv-cache.html)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#block-lab)

### B　硬件与测量 · 写出时间下界

把规格换成工作量，分清计时范围，解释可疑的性能数字。

<a id="ref-B1"></a>

#### B1　什么条件下能把算力用起来？

**How To Scale Your Model**　·　入门　·　纸笔　·　英文

- 读到哪里　Part 1 · Rooflines，接 Part 4 · Transformer Math
- 为什么有用　同一段程序既要做运算也要搬数据。先给两种工作各算一个最低用时，再判断能不能重叠。读者可以在写代码前预测数量级。
- 自己做一次　在 950PR 与 950DT 上分别画稠密 BF16 的转折点。把 4096 × 4096 权重的输入改为 256 行，看哪一边先受计算约束。
- 适用边界　书中的加速器示例有自己的内存与通信层次。取两项最大值只给理想重叠下的下界。

<details><summary>自检依据</summary>

该矩阵乘算术强度约 227.56 FLOP/B。按同章最高档，950PR 的转折点是 270，950DT 为 121.5。前者受主存、后者受计算约束。结论依赖冷读假设。

</details>

[Rooflines](https://jax-ml.github.io/scaling-book/roofline/)　[Transformer Math](https://jax-ml.github.io/scaling-book/transformers/)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#w-roof)

<a id="ref-B2"></a>

#### B2　一份硬件规格表里，哪些数字能同时用？

**昇腾 950 架构白皮书 × Ascend C**　·　入门　·　纸笔　·　中文

- 读到哪里　白皮书表 3-1、4-2 与 3510 架构的 AIC、AIV 和存储图
- 为什么有用　把芯片系列、具体规格、数据类型、运算单元和容量所属层级分开。先查表头与脚注，公式才有明确的分母。
- 自己做一次　沿用 B1 的 256 行 BF16 矩阵乘，列出 PR 与 DT 的算力、带宽上限和算术强度。再查单个 AIV 可见的 UB 容量。
- 适用边界　芯片系列包含不同规格。具体产品、系统预留和可分配空间须在目标设备复核。

<details><summary>自检依据</summary>

按 BF16 Cube 峰值和主存带宽上限，950PR 为 432 TFLOP/s、1.6 TB/s，950DT 为 486 TFLOP/s、4 TB/s。算术强度同为 227.56 FLOP/B。每个 AIV 的 UB 为 256 KiB，默认可用量按本章条件取 248 KiB。

</details>

[950 架构白皮书](https://public-download.obs.cn-east-2.myhuaweicloud.com/ascend/%E6%98%87%E8%85%BE950%20NPU%E6%9E%B6%E6%9E%84%E7%99%BD%E7%9A%AE%E4%B9%A6.pdf)　[3510 存储结构](https://raw.gitcode.com/cann/asc-devkit/raw/9.3.0/docs/zh/guide/programming_guide/advanced_programming/hardware_implementation/architecture_spec/npu_arch_3510.md)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#c02-h3)

<a id="ref-B3"></a>

#### B3　多给 10% 带宽，任务会快多少？

**MLSys·im**　·　进阶　·　纸笔　·　英文

- 读到哪里　Where to Invest 与 Calibration and Validation Scope
- 为什么有用　每次只改变一项资源，比较延迟的相对变化。作者另外列出校准、范围检查和公式核算，读者能判断一个模型究竟验证到了哪一步。
- 自己做一次　给访存占优的算例增加 10% 带宽。若字节数固定且仍受带宽限制，这一项时间下降约 9.09%。再设一半旧时间完全不受益。
- 适用边界　该教程还指出通用模型未计入 KV 读取。库中的校准结果不涵盖手册的全部 950 工作负载。

<details><summary>自检依据</summary>

单项耗时倍率为 1/1.1。只有一半原时间能受益时，总时间倍率为 0.5 + 0.5/1.1，约 0.9545。若已经碰到计算下界，这个理想收益还会缩小。

</details>

[灵敏度实验](https://mlsysbook.ai/mlsysim/tutorials/09_sensitivity.html)　[模型适用范围](https://mlsysbook.ai/mlsysim/empirical-calibration.html)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#c02-h4)

<a id="ref-B4"></a>

#### B4　同一份代码测两遍，结果为什么不同？

**PyTorch Benchmark × TinyTorch**　·　实践　·　Python　·　英文

- 读到哪里　Timer、blocked_autorange 和 TinyTorch 模块 19
- 为什么有用　前者比较线程数、同步和测量开销，后者追问基线、预热、重复和区间。单次测量由此变成可重放的比较协议。
- 自己做一次　给七组计时分别算典型组和总体平均。保留每组调用次数与首轮，再用 6 万次任务检查决策会不会反转。
- 适用边界　组均值的分位数无法恢复单次延迟的分位数。设备同步与计时接口需按实际后端核对。

<details><summary>自检依据</summary>

六万次调用，按组均值的中位数外推，B 快 0.4 秒。若各组按等频重现且单列首轮，B 慢约 0.946 秒。要在真实作业上保留调用顺序并多次复测。

</details>

[PyTorch Benchmark](https://docs.pytorch.org/tutorials/recipes/recipes/benchmark.html)　[TinyTorch 19](https://mlsysbook.ai/tinytorch/modules/19_benchmarking.html)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#time-review)

<a id="ref-B5"></a>

#### B5　一段空白时间里谁在等谁？

**PyTorch Profiler × MindStudio msProf**　·　实践　·　设备　·　双语

- 读到哪里　record_function、msProf 快速入门、free_analysis 的空闲分类
- 为什么有用　先给业务阶段命名，再对齐主机提交与设备执行。空档也可能是统计未覆盖的任务，不能看到空白就推断数据没到。
- 自己做一次　在一小段稳定迭代内标记数据准备、前向和同步边界。选一个最长空档，用提交时间、执行时间和相邻任务解释它。
- 适用边界　先用短窗口核对采集本身的开销。PyTorch 的其他后端示例只借用阶段标记思路，采集按 TorchNPU 与 CANN 配套版本操作。

<details><summary>自检依据</summary>

先看空档前最后一次提交、该流依赖完成时刻与下一次提交。若任务早已排队，主机供给不足就解释不了全部空档。补查事件依赖、其他流和采集缺口。

</details>

[PyTorch Profiler](https://docs.pytorch.org/tutorials/recipes/recipes/profiler_recipe.html)　[msProf 入门](https://www.hiascend.com/document/detail/zh/mindstudio/2620/msTT_msIT/msProf/docs/zh/quick_start/msprof_quick_start.md)　[空闲时间](https://www.hiascend.com/document/detail/zh/mindstudio/2620/msTT_msIT/msprof_analyze/docs/zh/advanced_features/free_analysis_instruct.md)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#c13-h3)

<a id="ref-B6"></a>

#### B6　两个吞吐数字有没有可比性？

**Machine Learning Systems · Benchmarking**　·　进阶　·　纸笔　·　英文

- 读到哪里　卷一 Benchmarking 的负载、目标与衡量指标，接 MLPerf 场景表
- 为什么有用　同一套硬件，训练可以比到达目标质量的时间，推理可以比约束延迟下的工作量。选错终点，得到的排名就会误导。
- 自己做一次　重写一条“吞吐提升 25%”的声明，补全负载、输出长度、成功条件、窗口、精度和重复次数。缺一项时指出不能判断什么。
- 适用边界　MLPerf 的场景和质量规则按版本、任务定义。教学压测不可标成官方认证结果。

<details><summary>自检依据</summary>

示例取同一模型、同精度，固定一批 1000 条、每条输出 100 个 token。单次从 100 秒到 80 秒，吞吐增 25%。若同一时限内成功的从 960 条降到 720 条，每秒达标从 9.6 降至 9。还需重复试验估计波动。

</details>

[Benchmarking](https://mlsysbook.ai/vol1/12_benchmarking/12_benchmarking.html)　[MLPerf 推理](https://mlcommons.org/benchmarks/inference-datacenter/)　[MLPerf 训练](https://mlcommons.org/benchmarks/training/)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#count-time)

<a id="ref-B7"></a>

#### B7　怎样选下一条最有用的证据？

**Google SRE × The USE Method**　·　进阶　·　纸笔　·　英文

- 读到哪里　Effective Troubleshooting 的假设检验与 USE 的资源检查表
- 为什么有用　先列两个都能解释现象的原因，再找它们预测不同的观测。逐资源区分忙碌时间、等候和错误，可以缩小排查范围。
- 自己做一次　首 token 延迟过高时，写出缓存紧张和主机下发延后各自预期的时间线，再挑一个能排除其中之一的对照。
- 适用边界　利用率均值会掩盖短时排队。高利用率与某个请求等待之间还需要时间和依赖证据。

<details><summary>自检依据</summary>

页池假设预测空闲页会接近零且伴随分配失败或重算。主机假设预测组批或下发变慢且页池有余。两者也可能同时发生，要在相同负载下只改一个条件。

</details>

[Effective Troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)　[The USE Method](https://www.brendangregg.com/usemethod.html)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#diagnose-lab)

### C　算子与编译 · 发现一处错写

从分块到融合、注意力与编译，给每项优化设正确性关卡。

<a id="ref-C1"></a>

#### C1　矩阵转置没少算，为什么能快？

**CS:APP Cache Lab × 矩阵乘法优化日志**　·　入门　·　纸笔　·　英文

- 读到哪里　Cache Lab 的模拟器与转置任务，接优化日志的分块版本
- 为什么有用　先量化未命中，再换遍历顺序。优化日志逐步保留每次改动，让人看到减少数据移动与加快算术的区别。
- 自己做一次　为 4 × 4 转置手画连续地址，比较逐行、逐列与 2 × 2 分块。换到 A5 时再标出由程序显式控制的搬运。
- 适用边界　Cache Lab 的缓存模型和日志中的线程组织用于训练推理方法。不能拿它们的命中率或加速比估算 950。

<details><summary>自检依据</summary>

按行存储的 4 × 4 方阵，同行相邻元素地址差 1 项，同列相邻差 4 项。分块能让同一缓存行里的写入在时间上更接近。未给缓存行大小和容量时，算不出固定命中率。

</details>

[CS:APP Labs](https://csapp.cs.cmu.edu/3e/labs.html)　[矩阵乘法优化日志](https://siboehm.com/articles/22/CUDA-MMM)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#c02-h1)

<a id="ref-C2"></a>

#### C2　分块程序为什么只会错最后几个数？

**Ascend C 9.3.0 · Host Tiling 与回写**　·　实践　·　Python　·　中文

- 读到哪里　Host 侧划分逻辑、向量加法样例、DataCopyPad 的 UB 到 GM 方向
- 为什么有用　把整次任务的元素数、分给每核的范围和一次搬运的字节分开。接口对不同方向的规定使越界可以在提交前被推演出来。
- 自己做一次　从 16、17、31 个 FP16 数开始，核对每段的起止位置、有效字节和对齐要求。运行 python3 labs.py tiles 检查分块。
- 适用边界　主机侧验证只能排除分配与边界模型的部分错误。对齐要求还要回到所用接口、版本与目标架构。

<details><summary>自检依据</summary>

16、17、31 个 FP16 分别占 32、34、62 B。按 32 B 向上对齐后单缓冲为 32、64、64 B。核内补齐的 0、30、2 B 都不得写过输出边界。

</details>

[Host Tiling](https://raw.gitcode.com/cann/asc-devkit/raw/9.3.0/docs/zh/guide/programming_guide/advanced_programming/aclnn_operator_development/design_and_implementation/host_tiling_implementation.md)　[Add 源码](https://raw.gitcode.com/cann/asc-devkit/raw/9.3.0/examples/01_simd_cpp_api/00_introduction/01_add/add/add.asc)　[DataCopyPad 回写](https://raw.gitcode.com/cann/asc-devkit/raw/9.3.0/docs/zh/api/SIMD-API/basic_api/memory_vector_compute/data_move/DataCopyPad_UBToGM.md)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#w-tile)

<a id="ref-C3"></a>

#### C3　Softmax 的逻辑读写量降到约四分之一，能快四倍吗？

**Triton Ascend · Fused Softmax**　·　实践　·　纸笔　·　双语

- 读到哪里　逐行 PyTorch 参考实现、Purpose of Kernel Fusion 和 Ascend C 队列
- 为什么有用　把每行求最大值、平移、取指数、求和、归一化逐项记账。原始实现读写 8MN + 4M 个元素，理想融合仅需 2MN 个。
- 自己做一次　算 M = 4、N = 128 时两份流量，解释为什么比值约 4.016。再把行加宽到片上放不下，指出哪一步要重新分块。
- 适用边界　这个比值衡量逻辑读写次数。缓存命中、归约、临时缓冲和溢出到全局内存都可能改变时间。

<details><summary>自检依据</summary>

4 × 128 时，分步读写 8 × 512 + 4 × 4 = 4112 项，理想融合 1024 项，比值 4.015625。宽行要合并各块最大值和分母，可能需要重读或暂存。

</details>

[融合 Softmax](https://triton-ascend.readthedocs.io/en/latest/examples/02_fused_softmax_example.html)　[TQue](https://raw.gitcode.com/cann/asc-devkit/raw/9.3.0/docs/zh/api/SIMD-API/basic_api/resource_management/TQue/TQue_intro.md)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#softmax-traffic)

<a id="ref-C4"></a>

#### C4　自动调优记录的最优配置对哪些输入有效？

**Triton Ascend · Vector Operator 与 Autotune**　·　进阶　·　设备　·　英文

- 读到哪里　尾块掩码、以元素数或矩阵形状为 key 的例子
- 为什么有用　相同实现可以有多种块大小和计算划分。调优的输入键决定哪些形状会共享选择，尾块仍要单独验算。
- 自己做一次　先锁定版本与可用硬件。对整块、只多一行、明显不同的形状都做输出对照。给调优时间与稳态时间分别记账。
- 适用边界　文档随工具版本更新。不能假定目标 950、特定数据类型或所有可选参数都已被当前发行版支持。

<details><summary>自检依据</summary>

每个形状至少记录首编译、候选搜索、稳态重复和正确性。把一份最优配置换到尾块形状，若误差异常或执行路径不同，就不能继续沿用原结论。

</details>

[向量算子](https://triton-ascend.readthedocs.io/en/latest/programming_guide/vector_operator.html)　[自动调优](https://triton-ascend.readthedocs.io/en/latest/autotune_guide.html)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#time-lab)

<a id="ref-C5"></a>

#### C5　分块注意力的最后一个输出对，能证明算法对吗？

**FlashAttention × CS336 Systems**　·　进阶　·　Python　·　英文

- 读到哪里　论文算法 1 与测试中的 _attention_and_lse、前向和反向对照
- 为什么有用　论文解释中间矩阵为什么可以不写回全局内存。测试在最终输出之外还核对对数归一化量与梯度，能发现被值向量巧合抵消的错误。
- 自己做一次　取未归一化权重 1、3、3 和值 2、6、5。比较第二行遮住和漏遮未来时的输出、归一化分母与梯度。再让最大分数出现在末块。
- 适用边界　作业里分后端测试。具体支持哪些掩码、布局和反向路径，须按实际昇腾算子核对。

<details><summary>自检依据</summary>

按 1、3、3 三份权重与值 2、6、5，第二行输出都是 5。对未来值求导，正确时为 0，漏遮时为 3/7。分母分别为 4 和 7，足以识别这次巧合。

</details>

[FlashAttention](https://arxiv.org/pdf/2205.14135)　[注意力测试](https://github.com/stanford-cs336/assignment2-systems/blob/ca8bc81a59b70516f7ebb2da4808daade877c736/tests/test_attention.py)　[测试接口](https://github.com/stanford-cs336/assignment2-systems/blob/ca8bc81a59b70516f7ebb2da4808daade877c736/tests/adapters.py)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#c04-h6)

<a id="ref-C6"></a>

#### C6　一个误差数字能代表所有元素吗？

**PyTorch 数值精度说明 × MindStudio 精度定位**　·　实践　·　Python　·　双语

- 读到哪里　Batched computations、assert_close 的逐项不等式与整网精度排查
- 为什么有用　先给单个元素定误差，再解释整体范数。整网定位要锁定输入、权重和第一处分叉，不能只盯最终损失曲线。
- 自己做一次　4096 个 1 里把最后一个改成 0。比较整体相对 L2、最大误差和逐项验算，并写出一个没有采到末项的抽样方案。
- 适用边界　不同计算次序可能产生合理差异。容差应按运算、精度、取值范围和任务预先约定。

<details><summary>自检依据</summary>

相对 L2 = 1/64，最大绝对误差为 1。只抽取前 32 项会全过。逐项严格比较能找到末项。推广到浮点算子时要预先定义绝对与相对容差。

</details>

[数值精度](https://docs.pytorch.org/docs/2.10/notes/numerical_accuracy.html)　[assert_close](https://docs.pytorch.org/docs/2.10/testing.html)　[训练精度指南](https://www.hiascend.com/document/detail/zh/mindstudio/2620/practicalcases/LargeModelTrainingAccuracy/docs/zh/best_practices/train_debug_guide.md)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#check-lab)

<a id="ref-C7"></a>

#### C7　同一份代码为什么会重新编译或退回其他路径？

**PyTorch 2.10 编译指南 × vLLM Ascend**　·　进阶　·　设备　·　英文

- 读到哪里　Common Graph Breaks、Dealing with Recompilations 及图模式兼容性说明
- 为什么有用　把数据依赖的中断、输入条件变化后的重编译和执行后端的回放能力拆开。配置、实际路径与观测到的时间分别保存。
- 自己做一次　在确认后端支持后，依次测 256、128、256 行，再用新内容的同形状输入。检查是否复用、有没有拿到旧输出。
- 适用边界　示例只给实验顺序。框架图、编译产物、设备图各有复用条件，不能靠第二次变快断言原因。

<details><summary>自检依据</summary>

第三次 256 行如果没有重新编译，检查缓存命中与实际执行路径。再换同形状的新数值，输出应随之改变且等于参考。这样才能排除复用上次输出缓冲的错误。

</details>

[图中断](https://docs.pytorch.org/docs/2.10/user_guide/torch_compiler/compile/programming_model.common_graph_breaks.html)　[重编译](https://docs.pytorch.org/docs/2.10/user_guide/torch_compiler/compile/programming_model.recompilation.html)　[昇腾图模式](https://docs.vllm.ai/projects/ascend/en/v0.30.0.post2/user_guide/feature_guide/graph_mode.html)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#graph)

### D　并行与互联 · 画出切分和通信

把逻辑切分放进 950 超节点，检查内存峰值和最慢的一条路径。

<a id="ref-D1"></a>

#### D1　矩阵切开以后，为什么有时拼接，有时相加？

**How To Scale Your Model · Sharded Matmuls**　·　入门　·　纸笔　·　英文

- 读到哪里　Part 3 中按收缩维与非收缩维划分的案例
- 为什么有用　把矩阵乘法写成下标求和。输出维切开，各自拿到不同结果。求和维切开，各自只得到部分和。集合通信由缺少的量决定。
- 自己做一次　用 2 × 4 与 4 × 2 的小矩阵试两种切分。先说明下一层要整份还是分片输出，再选择拼接或归约。
- 适用边界　数学依赖能说明需要传什么。框架仍可选择不同的通信算子、顺序和融合方式。

<details><summary>自检依据</summary>

沿输出列把右矩阵切成两份，得到两列结果，可按列拼回。沿收缩维切左右矩阵时，每份都产生 2 × 2 的部分和，必须逐项相加才能还原。

</details>

[Sharded Matmuls](https://jax-ml.github.io/scaling-book/sharding/)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#c07-h1)

<a id="ref-D2"></a>

#### D2　八卡机器、一个实例和一组通信进程是什么关系？

**《深入理解 AI Infra》× HCCL**　·　入门　·　纸笔　·　中文

- 读到哪里　第 6 章超节点的物理组织，接 950 的 rank table 配置
- 为什么有用　同一台机器可以切给不同实例，一个实例也能跨机。先把进程、设备、节点与模型副本一一列出，逻辑环才有物理含义。
- 自己做一次　在八节点、每节点八张 950DT 的教学布局中，标出一组张量并行和一组数据并行。只改次序，数甲到乙的单向字节。
- 适用边界　节点编号不会告诉你实际光链路、拥塞、分层算法或故障域。配置信息和设备观测要分别记录。

<details><summary>自检依据</summary>

示例每节点做 8 路张量并行，不同节点同一位置组成数据并行组。按图中消息量，改次序使甲到乙由 896 变成 3584 MiB，全网总发送仍为 7168 MiB。

</details>

[第 6 章 · 超节点](https://bojieli.github.io/ai-infra-book/manuscripts/06-%E8%B6%85%E8%8A%82%E7%82%B9.html)　[HCCL 进程配置](https://raw.gitcode.com/cann/hccl/raw/9.2.0/docs/zh/user_guide/cluster_info_config/rank_table_config_a5.md)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#w-crossing)

<a id="ref-D3"></a>

#### D3　同一个 AllReduce 一定沿一条环走吗？

**Machine Learning Systems × HCCL 支持表**　·　实践　·　纸笔　·　双语

- 读到哪里　卷二预览版 Collective Communication 与 950PR、DT 通信算子支持列表
- 为什么有用　先看集合操作改变了哪些张量，再看环、树等实现如何安排消息。操作的数学结果、调度算法和可用数据类型是三层条件。
- 自己做一次　用四个数画分段归约和全收集。写明每卡发送量、接收量和逻辑轮数，到支持表核对实际算子及版本。
- 适用边界　公式默认均匀分段、无填充。支持一种通信语义并不等于能指定任意算法。

<details><summary>自检依据</summary>

四卡环，每卡向量分四份。分段归约和全收集各 3 轮，每卡累计发送 6 个四分之一向量，接收量相同。实际 HCCL 可能选择其他算法。

</details>

[集合通信](https://mlsysbook.ai/vol2/05_collective_communication/05_collective_communication.html)　[HCCL 950 支持表](https://raw.gitcode.com/cann/hccl/raw/9.2.0/docs/zh/user_guide/comm_ops_support_list/comm_ops_support_950.md)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#w-ring)

<a id="ref-D4"></a>

#### D4　梯度准备好了，为什么不能各自按不同顺序发送？

**PyTorch · DDP 设计说明**　·　实践　·　Python　·　英文

- 读到哪里　Reducer 分桶、梯度就绪钩子和集体通信顺序
- 为什么有用　沿反向传播时间线标出每个桶最晚就绪的梯度，再核对各进程的发起顺序。分桶既影响重叠，也关系正确性。
- 自己做一次　让两个副本有效目标数不同。用随书双进程实验验证全局均值，随后交换输入，核对所有参数和动量。
- 适用边界　本机 Gloo 能检验结果与顺序，不能据此推断 HCCL 的排队和带宽。

<details><summary>自检依据</summary>

四个窗口的有效数应为 10、4、0、4。分母为零时所有进程都跳过更新，动量不变。交换进程的数据归属后，仍与按有效样本拼成的单机参考比较。

</details>

[DDP 设计](https://docs.pytorch.org/docs/2.10/notes/ddp.html)　[DDP 教程](https://docs.pytorch.org/tutorials/intermediate/ddp_tutorial.html)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#c06-h1)

<a id="ref-D5"></a>

#### D5　训练状态已经分片，峰值为什么还会越界？

**ZeRO × PyTorch FSDP2**　·　实践　·　纸笔　·　英文

- 读到哪里　ZeRO 第 5 节状态分片与 FSDP2 的参数聚合、再分片过程
- 为什么有用　先列长期驻留状态，再在时间轴上加上预取的下一层、当前层完整参数和未释放激活。静态除以卡数只完成了一半计算。
- 自己做一次　固定同一模型，给两种预取策略分别画峰值时刻。若下一层参数不能提前聚合，要用什么等待代价换内存？
- 适用边界　原文的节省比例依赖精度、优化器和分片策略。昇腾后端支持与工作区按发行组合另查。

<details><summary>自检依据</summary>

在同一时刻列出常驻分片、当前展开的参数、预取的下一份和仍存活的激活。关闭预取可减少重叠驻留，但下一层可能需要等待参数到达。别把各自峰值直接相加。

</details>

[ZeRO](https://arxiv.org/pdf/1910.02054)　[FSDP2](https://docs.pytorch.org/tutorials/intermediate/FSDP_tutorial.html)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#w-memory)

<a id="ref-D6"></a>

#### D6　流水线更紧凑，为什么还要数活着的激活？

**The Ultra-Scale Playbook**　·　进阶　·　纸笔　·　英文

- 读到哪里　Pipeline parallelism 的简单排程、1F1B 分解与微批对照
- 为什么有用　按微批追踪从前向结束到反向取用的间隔。把空闲、激活峰值和吞吐分开，能识别两个时长相同但内存要求不同的安排。
- 自己做一次　给四段流水线、八个微批、等长前反向，分别安排先全前向和 1F1B。数第一个阶段的峰值激活份数，并写明空档比例的分母。
- 适用边界　气泡比例的分母可取理想工作时间，也可取实际总时长。原集群跑分不代表昇腾超节点。

<details><summary>自检依据</summary>

四段八微批，先做完前向要存 8 份。非交错 1F1B 的首段预热 3 次，再前向一次才开始反向，峰值 4 份。忽略通信、重计算，前反向同长，空闲占总时长 6/22，相对忙碌时间则为 6/16。

</details>

[Ultra-Scale Playbook 原文](https://huggingface.co/spaces/nanotron/ultrascale-playbook/blob/main/ultra_blog.md)　[Megatron 论文](https://arxiv.org/pdf/2104.04473)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#w-pipeline)

<a id="ref-D7"></a>

#### D7　两条跨框路径为什么不能平均分流？

**ForestColl × HeteCCL · NSDI 2026**　·　进阶　·　纸笔　·　英文

- 读到哪里　前者第 4 节的全收集边界，后者第 3、4 节的路径与耗时平衡
- 为什么有用　一边推必须穿过边界的最少字节，一边推不同带宽的路径如何同时结束。用下界检查方案比背一张拓扑图更有用。
- 自己做一次　将 256 MiB 通过 16 和 48 GiB/s 两条独立单向路径发送。比较等分和按带宽分流，并写出共享上游时失效的假设。
- 适用边界　这里只算一次全收集的一道边界。没有证明全归约也全局最优，更没有假设 HCCL 会按该比例分配。

<details><summary>自检依据</summary>

均分时慢路要 7.8125 ms。按带宽分给两路 64 和 192 MiB 时，理想下界为 3.90625 ms。若上游总共只有 32 GiB/s，最快也要 7.8125 ms。

</details>

[ForestColl](https://www.usenix.org/conference/nsdi26/presentation/zhao-liangyu)　[HeteCCL](https://www.usenix.org/conference/nsdi26/presentation/hei)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#cut-bound)

### E　供数与恢复 · 接着上一批算

找出谁在等数据，验证中断前后是否处理了同一批样本。

<a id="ref-E1"></a>

#### E1　多预取几批能不能让慢磁盘跟上？

**tf.data 性能指南 × PyTorch DataLoader**　·　入门　·　纸笔　·　双语

- 读到哪里　生产者和消费者重叠图、prefetch_factor 与多进程数据读取
- 为什么有用　把首批延迟和稳定出批间隔分开。用一段偶发变慢和一段持续变慢的读取，检验加缓存能解决哪一种。
- 自己做一次　在 950 的训练输入流水线上分别给准备、复制、计算标时间。算第二批什么时候开始计算，再估待取批次的主机内存。
- 适用边界　框架对预取数量的定义不同。安排了八个任务，不表示内存中已经有八批成品。

<details><summary>自检依据</summary>

首批 0–6 ms 准备、6–9 ms 复制、9–19 ms 计算。若能提前一批，第二批在 19 ms 开始计算。待取内存还要区分原始、变换后、固定内存副本。

</details>

[tf.data 性能指南](https://www.tensorflow.org/guide/data_performance)　[DataLoader](https://docs.pytorch.org/docs/2.10/data.html)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#input-lab)

<a id="ref-E2"></a>

#### E2　每卡 token 一样多，为什么还有慢进程？

**Understanding Stragglers · OSDI 2025**　·　进阶　·　纸笔　·　英文

- 读到哪里　第 5.3 节，图 8 至 11 的微批差异与长度平方和
- 为什么有用　保留相同总长度，继续检查内部长度分布。独立序列各有自己的因果三角形，分段可以改变有效配对总数。
- 自己做一次　两组独立文章分别长 [6, 2] 和 [4, 4]。比较目标数、有效配对数，再画一张实际分块可能跳过的区域图。
- 适用边界　有效配对数只反映算法工作。若内核仍计算被遮住的块，耗时未必按配对数变化。

<details><summary>自检依据</summary>

两种切法都是 8 个位置、6 个段内有效目标。配对数却为 24 和 20。若分块跨越段边界，存在部分遮挡时，整块未必可以跳过。

</details>

[Understanding Stragglers](https://www.usenix.org/conference/osdi25/presentation/lin-jinkun)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#packed-work)

<a id="ref-E3"></a>

#### E3　等待取批到底慢在读文件，还是变换数据？

**Teaching the Old Dog New Tricks · OSDI 2026**　·　进阶　·　设备　·　英文

- 读到哪里　第 4 节检查点加载、5.2 节表 5 与图 11、12
- 为什么有用　作者分开测量远程评估、恢复加载和训练时变换。一个优化在加载阶段节省的比例，必须放回完整时间线才能解释最终收益。
- 自己做一次　固定解码结果、随机变换与样本 ID，从设备张量、主机张量、内存原始字节、本地文件依次走到共享存储。记录最早退化的一级。
- 适用边界　原论文的存储系统、CPU 余量和训练硬件有特定环境。把计算移向存储侧还要验证是否让其他租户变慢。

<details><summary>自检依据</summary>

从主机张量退回内存字节才变慢，先查解码、变换与拼批。仅改共享存储才变慢，先查远端路径。两次差值衡量暴露在等待路径上的成本。

</details>

[训练数据管道](https://www.usenix.org/conference/osdi26/presentation/chen-luofan)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#input-lab)

<a id="ref-E4"></a>

#### E4　加载成功能证明训练接上了吗？

**MindSpeed LLM 26.2.0 × PyTorch 分布式检查点**　·　实践　·　Python　·　双语

- 读到哪里　Mcore 续训要求与 DCP 的保存和加载步骤
- 为什么有用　一次恢复涉及权重、优化器、样本顺序和执行进度。分别比较连续训练与中断恢复后紧接着的一步，可以尽早看见偏差。
- 自己做一次　让读取游标领先六批，复核恢复后首批样本、学习率、更新次数和下一步权重。再试空目标批次。
- 适用边界　微调与续训需要不同状态。Mcore 配置不能当作所有分布式保存格式的通用参数。

<details><summary>自检依据</summary>

已提交到第 100 批，读取已到 106。应从 101 继续。若从 107 才恢复就漏掉六批。随书模型使用固定学习率，另测动态学习率时还应比对调度步数。

</details>

[MindSpeed 续训](https://github.com/Ascend/MindSpeed-LLM/blob/26.2.0/docs/zh/pytorch/features/mcore/checkpoint_resume.md)　[DCP](https://docs.pytorch.org/tutorials/recipes/distributed_checkpoint_recipe.html)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#c08-h4)

<a id="ref-E5"></a>

#### E5　检查点写得越勤，损失越少吗？

**Machine Learning Systems × 异步 DCP**　·　实践　·　纸笔　·　英文

- 读到哪里　卷二预览版 Fault Tolerance 第 7.8.1 节及异步保存的内存要求
- 为什么有用　把保存本身的等待和故障后的重算放到同一时间单位，再把尚未写完的快照标出。返回控制权和形成可恢复副本之间有时间差。
- 自己做一次　固定训练预算，改变故障间隔和保存耗时。若上一次后台写入还没完成，画出此时可用的恢复点和缓冲区峰值。
- 适用边界　平均间隔模型对集中故障、抢占和拥塞不一定适用。异步写入也可能挤占主机内存与通道。

<details><summary>自检依据</summary>

若间隔为 τ 秒、同步写入 C 秒、平均故障间隔 F 秒，简单近似开销为 C/τ + τ/(2F)。异步快照未写完时只能回到上一个已提交版本，不能沿用这个损失假设。

</details>

[Fault Tolerance](https://mlsysbook.ai/vol2/07_fault_tolerance/07_fault_tolerance.html)　[异步检查点](https://docs.pytorch.org/tutorials/recipes/distributed_async_checkpoint_recipe.html)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#w-savecost)

<a id="ref-E6"></a>

#### E6　损失开始分叉，就可以判定坏卡吗？

**SDCs in the Wild · OSDI 2026 × MindStudio**　·　进阶　·　设备　·　双语

- 读到哪里　论文第 2、4、5 节的确定性重放、通信边界与硬件复核
- 为什么有用　先用已知健康环境建立自身的数值波动范围，再找第一次分歧、移动任务位置，区分数据依赖、数值顺序和设备相关性。
- 自己做一次　先用 FP32 比较 2²⁴、1、−2²⁴ 的两种求和顺序。再在设备上做同输入重复、换进程位置和换设备三组验证。
- 适用边界　普通浮点程序可能不能逐位重现。只有经过验证的确定性路径，才能把位级差异作为进一步排查信号。

<details><summary>自检依据</summary>

按最近偶数舍入，(2²⁴ + 1) − 2²⁴ 为 0，(2²⁴ − 2²⁴) + 1 为 1。只有排除顺序和随机性，再确认偏差跟随设备，才值得升级为硬件排查。

</details>

[SDCs in the Wild](https://www.usenix.org/conference/osdi26/presentation/zheng)　[数值精度](https://docs.pytorch.org/docs/2.10/notes/numerical_accuracy.html)　[训练精度指南](https://www.hiascend.com/document/detail/zh/mindstudio/2620/practicalcases/LargeModelTrainingAccuracy/docs/zh/best_practices/train_debug_guide.md)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#replay-check)

<a id="ref-E7"></a>

#### E7　集群里哪一类时间线能支持慢卡判断？

**MindCluster 26.2 × MindStudio**　·　进阶　·　设备　·　中文

- 读到哪里　性能劣化、慢节点与慢网络的条件表，接通信瓶颈分析和集群异常波动方法论
- 为什么有用　轻量打点先限定异常时间与范围，详细采集再查看哪一段工作迟到。工具的采集空白不应被读成业务没有活动。
- 自己做一次　为同一训练步列出各进程进入同步的时间、传输区间和退出时间。用匹配微批重新跑一次，看最晚进程是否改变。
- 适用边界　所引版本的动态轻量打点和全量打点互斥。MindSpeed 场景的 Step 标记限制必须另查，不要把缺字段填成零。

<details><summary>自检依据</summary>

若前七个进程早到并等待，最后进程本地计算恰好多 8 ms，先查最后一个。若所有进程就绪相近却一起传得更久，再查链路、消息量与拓扑。

</details>

[慢节点与慢网络](https://www.hiascend.com/document/detail/zh/mindcluster/2620/clustersched/dlug/docs/zh/scheduling/04_usage/04_fault_detection_and_diagnosis/02_fault_types/05_performance_degradation.md)　[通信瓶颈](https://www.hiascend.com/document/detail/zh/mindstudio/2620/msTT_msIT/msprof_analyze/docs/zh/advanced_features/communication_bottleneck_instruct.md)　[集群异常波动](https://www.hiascend.com/document/detail/zh/mindstudio/2620/practicalcases/GeneralPerformanceIssue/docs/zh/best_practices/general_performance_issue_troubleshooting_guide/solution_to_top4.md)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#experiment13)

### F　推理与缓存 · 换一批请求

从缓存分页到多实例调度，检查不同负载下的延迟与代价。

<a id="ref-F1"></a>

#### F1　缓存页里为什么会有用不上的位置？

**PagedAttention 原论文**　·　入门　·　纸笔　·　英文

- 读到哪里　第 3、4 节的内存浪费、块表与读写示意
- 为什么有用　把一段逻辑连续的序列画成可以落在不同物理页的块。分别数有效位置、尾页空位和空闲页，就能解释为何总空位足够仍需领新页。
- 自己做一次　让一条序列从 128 增至 129，另一条提前结束。手工更新块表和空闲表，每一步核对页的归属。
- 适用边界　这里研究按页分配的原理。引擎实际的页大小、注意力变体和分配策略需要单独核对。

<details><summary>自检依据</summary>

128 个位置占一页，第 129 个位置触发第二页。另一条结束后只能回收引用计数归零的页。每次操作都检查占用页和空闲页不重不漏。

</details>

[PagedAttention](https://arxiv.org/pdf/2309.06180)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#walk-paging)

<a id="ref-F2"></a>

#### F2　公开的请求长度能告诉我们多少容量风险？

**Azure Public Dataset × Splitwise**　·　实践　·　Python　·　英文

- 读到哪里　Azure LLM Inference Trace 2023 的字段说明与论文的负载构造
- 为什么有用　保留输入输出长度的配对和行序。先声明一种假想同时驻留的压力，再统计按请求取整的页数。读者可逐行复算每个超限组。
- 自己做一次　用 workload_lab.py 先测每组 224 条，再把起点后移半组。取出最早漏判的那组原始长度，用独立的循环再算一次。
- 适用边界　原表没有请求正文、结束时刻或服务实例。不能推断前缀命中、真实同时在途数、延迟或真实超限率。

<details><summary>自检依据</summary>

默认代码样本 17/39 组超限。跳过 112 条后是 18/38。第 3 组逐请求取整需 3798 页，先合并仅 3686 页。保留尾组，不要分错分母。

</details>

[Code 与 Conversation 数据说明](https://github.com/Azure/AzurePublicDataset/blob/77ed9f007086c68a9780a2091a1259523fef508d/AzureLLMInferenceDataset2023.md)　[Splitwise · ISCA 2024](https://www.microsoft.com/en-us/research/publication/splitwise-efficient-generative-llm-inference-using-phase-splitting/)　[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#workload)

<a id="ref-F3"></a>

#### F3　同一句话开头相同，为什么没省掉计算？

**vLLM 前缀缓存设计 × MindStudio**　·　实践　·　纸笔　·　双语

- 读到哪里　设计文档的块内容、前驱和额外条件，接 PrefixCache 未命中案例
- 为什么有用　先判断哪些完整块有资格复用，再看它们是否还在缓存、有没有被路由到可复用的实例。把理论相同与实际命中分开。
- 自己做一次　保持用户可见文本不变，分别改前置模板、适配器、模型版本与路由。逐项判断哪些证据足够确认复用。
- 适用边界　要遵守租户隔离、版本和位置语义。隐藏前缀、不同分词和多模态输入都可能使肉眼判断失效。

<details><summary>自检依据</summary>

可见文本相同仍要比对完整前缀 token、模型、适配器、位置语义、租户与所在实例。实际少算了多少位置，还要用命中和预填充执行记录验证。

</details>

[vLLM 前缀缓存](https://github.com/vllm-project/vllm/blob/v0.30.0/docs/design/prefix_caching.md)　[前缀未命中](https://www.hiascend.com/document/detail/zh/mindstudio/2620/msTT_msIT/msServiceProfiler/docs/zh/best_practices/prefix_cache_miss.md)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#c09-h6)

<a id="ref-F4"></a>

#### F4　让新请求随时加入，为什么老用户还是会停顿？

**Orca × Sarathi-Serve**　·　进阶　·　纸笔　·　英文

- 读到哪里　Orca 的逐轮调度，接 Sarathi-Serve 的分块预填充与混合批次
- 为什么有用　先把请求级调度缩到每一轮，再给这一轮的长输入设置预算。两步分别解决等待整个批次和某一轮被长输入占满的问题。
- 自己做一次　保留同一组到达时刻，在调度图里改变预填充块长。同时记录新请求的首 token 延迟与旧请求的最长一次停顿。
- 适用边界　分得越细，额外调度和重复读也可能越多。设备的每轮耗时曲线需按负载重测。

<details><summary>自检依据</summary>

按图中模型，块长 C = 4 时，旧请求一次间隔 3 ms，新请求用三轮共 9 ms。块长改到 12 后，分别是 7 和 7 ms。一个变快，另一个可能超标。

</details>

[Orca](https://www.usenix.org/conference/osdi22/presentation/yu)　[Sarathi-Serve](https://www.usenix.org/conference/osdi24/presentation/agrawal)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#w-scheduler)

<a id="ref-F5"></a>

#### F5　拆开预填充和解码，传输要省回多少等待才合算？

**DistServe × MindStudio**　·　进阶　·　纸笔　·　双语

- 读到哪里　论文的阶段干扰与放置方法，接 KVCache 传输影响模型性能案例
- 为什么有用　把两阶段的算力、并发、排队和交接路径分开画。允许先发首个 token，再问交接延长的是首 token 延迟还是后一个间隔。
- 自己做一次　按 50 GB/s 单向有效带宽搬 1 GiB。若不能重叠且计算不变，排队合计至少应减少约 21.47 毫秒才可能持平。
- 适用边界　这只给传输下界。分片重排、跨框共享、握手和两端流量不均都会改变实际交接。

<details><summary>自检依据</summary>

1 GiB = 1,073,741,824 B。除以 50 × 10⁹ B/s 得 21.47 ms。若队列只减少 18 ms，单看这两项就多等约 3.47 ms，尚未计算握手和重排。

</details>

[DistServe](https://www.usenix.org/conference/osdi24/presentation/zhong-yinmin)　[KV 传输](https://www.hiascend.com/document/detail/zh/mindstudio/2620/msTT_msIT/msServiceProfiler/docs/zh/best_practices/kvcache_transfer_performance.md)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#c10-h3)

<a id="ref-F6"></a>

#### F6　缓存从主机搬回来一定比重算快吗？

**Mooncake × Strata**　·　进阶　·　纸笔　·　英文

- 读到哪里　先读 Mooncake 的缓存池与负载轨迹，再看 Strata 的多级上下文缓存
- 为什么有用　把命中事件拆成查找、等候、搬运以及能避开的计算。对话和工具工作负载分开比较，才能解释同一命中率下不同的延迟。
- 自己做一次　假设命中可省 40 毫秒，取回用 18 毫秒且不重叠。再加 25 毫秒排队，写出哪种情况下改选重算。
- 适用边界　系统实现和实验网络各异。前缀相同、语义有效、能被授权读取，才进入搬运与重算比较。

<details><summary>自检依据</summary>

取回用 18 ms，命中开始时省 22 ms。再排队 25 ms 后总共 43 ms，比重算多 3 ms。比较时只算不能被其他工作覆盖的部分。

</details>

[Mooncake 论文](https://www.usenix.org/conference/fast25/presentation/qin)　[月之暗面公开负载](https://github.com/kvcache-ai/Mooncake/blob/4764cb8e3308a5d706e3c899b1ea7ef5c10890a0/FAST25-release/README.md)　[Strata](https://www.usenix.org/conference/osdi26/presentation/xie-zhiqiang)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#c09-h6)

<a id="ref-F7"></a>

#### F7　多猜几个 token 为什么有时更慢？

**Speculative Decoding × 推理成本模型**　·　进阶　·　Python　·　英文

- 读到哪里　Leviathan 等的算法 1 与期望加速分析，接 Scaling Book 的解码成本
- 为什么有用　正确性先检查接受概率与拒绝后的补抽分布。性能再看草稿成本、并行验证成本和一次能提交的有效长度。
- 自己做一次　用两个词构造草稿分布和目标分布。故意在拒绝时从目标分布重抽，比较偏差，再代入不同的验证开销。
- 适用边界　接受率不是加速比。原文分析的近似独立条件和草稿成本均需验证，采样配置也要保持一致。

<details><summary>自检依据</summary>

例如草稿为 (0.8, 0.2)，目标为 (0.5, 0.5)。先接受的质量为 (0.5, 0.2)，剩余 0.3 必须给第二项。从目标重抽会变成 (0.65, 0.35)。

</details>

[Speculative Decoding](https://proceedings.mlr.press/v202/leviathan23a.html)　[Inference](https://jax-ml.github.io/scaling-book/inference/)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#w-spec)

### G　模型与负载变化 · 追踪更多状态

量化、专家路由、强化学习和智能体都在改变要保存的状态。

<a id="ref-G1"></a>

#### G1　量化文件变小，系统就能上线吗？

**《模型之下》量化项目 × GPTQ**　·　实践　·　Python　·　双语

- 读到哪里　量化交付项目中的产物、质量评测和服务协议，GPTQ 摘要中的权重近似目标
- 为什么有用　把压缩算法与交付验收分开。先确认量化产物可读、转换正确，再谈同一服务请求上的质量、延迟和峰值内存。
- 自己做一次　为两行各 96 个数做一次存储审计，列出数值、尺度和填充。再写出两种能揭露离群值影响的输入。
- 适用边界　GPTQ 的权重量化方法与手册中的 MXFP4 布局是不同问题。容量比不能代替质量或 950 算子支持。

<details><summary>自检依据</summary>

两行 96 个数，FP4 数值共 96 B。每 32 个一组，每行三组尺度，按本章布局补成四组，共 8 B。总计 104 B，另计元数据和工作区。

</details>

[量化项目](https://datawhalechina.github.io/hugging-infra/05_Integrated_Projects_and_Decisions/04_Quantization_Delivery/index.html)　[GPTQ](https://arxiv.org/abs/2210.17323)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#w-mx)

<a id="ref-G2"></a>

#### G2　调换两个专家的位置，跨卡分派量会变吗？

**Tessera · OSDI 2026 × MindStudio EP 负载不均**　·　进阶　·　纸笔　·　双语

- 读到哪里　异构层的阶段切分与动态路由，接专家负载的分组定位
- 为什么有用　把“每层激活同样多专家”拆成每个进程收多少分配、发多少数据、能覆盖多少通信。瓶颈由最长依赖决定。
- 自己做一次　按图中倾斜路由，卡 0 到 3 各持有连续两个 token，每张卡放同编号专家。只调换 E0 和 E2 的位置，计算两次跨卡分派比例。
- 适用边界　论文讨论训练，官方案例是推理。工作分配的检查方法可迁移，具体调度实现和代价不能混用。

<details><summary>自检依据</summary>

原布局各卡收到 7、3、3、3 份，本地处理 2、1、0、1 份，跨卡 12/16。调换后各收 3、3、7、3 份，本地为 1、1、2、1 份，跨卡 11/16。最忙卡仍需处理 7 份。

</details>

[Tessera](https://www.usenix.org/conference/osdi26/presentation/hu-weifang)　[EP 负载](https://www.hiascend.com/document/detail/zh/mindstudio/2620/msTT_msIT/msServiceProfiler/docs/zh/best_practices/ep_load_imbalance.md)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#w-moe)

<a id="ref-G3"></a>

#### G3　强化学习里到底有几份模型在工作？

**HybridFlow × verl 昇腾教程**　·　实践　·　纸笔　·　双语

- 读到哪里　ActorRolloutRef 等角色的职责与昇腾安装、适配入口
- 为什么有用　先画逻辑角色和数据依赖，再决定哪些角色能共用进程或权重。训练参数更新、推理副本刷新和重新生成样本的时间由此可以分开。
- 自己做一次　给一次更新画出采样、评分、训练和权重发布四步。对每批轨迹标策略版本，指出最早什么时候可以释放旧权重。
- 适用边界　角色不等于必须独占一组设备。所需角色随算法变化，后端和并行组合须在实际版本确认。

<details><summary>自检依据</summary>

旧权重能否释放取决于最后一个读者是否结束、是否保留了可复核的旧概率、失败时能否恢复该版本。参考模型和旧采样策略用途不同，不能仅按进程数清点。

</details>

[角色与控制](https://verl.readthedocs.io/en/latest/hybrid_flow.html#codebase-walkthrough-ppo)　[HybridFlow](https://arxiv.org/abs/2409.19256)　[verl 昇腾教程](https://verl.readthedocs.io/en/latest/ascend_tutorial/index.html)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#c12-h3)

<a id="ref-G4"></a>

#### G4　坚持用最新权重，也有机会减少空转吗？

**Weave · OSDI 2026**　·　进阶　·　纸笔　·　英文

- 读到哪里　第 4 节交错执行与第 5 节权重同步
- 为什么有用　同一作业内，采样与更新可能严格串行。把两份独立作业放在同一张资源时间线上，会看到可以交错的空档。
- 自己做一次　两份独立作业各跑一轮，均需生成 60 秒、更新 40 秒，共用一个生成池和一个训练池。比较串行和交错的结束时间。
- 适用边界　不能替单个作业放松权重版本约束。切换、内存驻留和重分片都有成本，先检查谁被延后。

<details><summary>自检依据</summary>

若两份独立作业都只跑一轮、各需 60 秒生成和 40 秒更新，共用两个独立阶段，串行 200 秒。第二份可在第 60 秒生成，最早第 160 秒更新完。

</details>

[Weave](https://www.usenix.org/conference/osdi26/presentation/wu-tianyuan)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#rl-recovery)

<a id="ref-G5"></a>

#### G5　一次生成中断后，已经完成的回答还能用吗？

**RobustRL · OSDI 2026**　·　进阶　·　纸笔　·　英文

- 读到哪里　第 4 节角色诊断、第 5 节分阶段恢复
- 为什么有用　把一次训练拆成具有不同恢复条件的角色。工具还没返回、生成进程退出、权重只收到一半，需要的证据各不相同。
- 自己做一次　四条回答长 128、256、192、640 个 token，最后一条需重头再做。按四槽并行，列出复用的状态与去重键，算出少生成多少、少等多久。
- 适用边界　放在同一故障域的临时缓存不一定能恢复。策略、评分和外部工具结果不一致时要重新验证。

<details><summary>自检依据</summary>

按题号、轨迹号和策略版本去重，验证提示、概率与评分记录。若前三条可用，只需重生成 640 个 token，省下 576 个。四槽独立、每步同长时仍等 640 步。

</details>

[RobustRL](https://www.usenix.org/conference/osdi26/presentation/chen-zhenqian)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#rl-recovery)

<a id="ref-G6"></a>

#### G6　智能体一次对话为什么会产生多次模型调用？

**Azure GitHub Copilot Coding Agent Traces 2026**　·　进阶　·　纸笔　·　英文

- 读到哪里　公开数据的 session、turn、llm_calls、tool_batches 字段与论文说明
- 为什么有用　保留嵌套结构，才分得清请求数、模型调用数、工具批次和轮次。并行工具的时长相加可能超过用户真正等的时间。
- 自己做一次　两次模型调用各用 30 和 50 毫秒，中间并发两个耗时 40 和 90 毫秒的工具。分别画等待两者完成和先收到一个即可继续的依赖图。
- 适用边界　数据卡描述公开子集，论文分析范围更大。元数据不能验证工具语义、模型答案或任务成功率。

<details><summary>自检依据</summary>

两工具都要等，工具段 90 ms。任取一个即可且取消不阻塞，工具段 40 ms。加上模型的 30 和 50 ms，分别是 170 和 120 ms。

</details>

[编程智能体数据卡](https://github.com/Azure/AzurePublicDataset/blob/77ed9f007086c68a9780a2091a1259523fef508d/GitHubCopilotCodingAgentDataset2026.md)　[Agents in the Wild · arXiv 2608.00101](https://arxiv.org/pdf/2608.00101)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#agent-path)

<a id="ref-G7"></a>

#### G7　含图片的输入能否直接沿用文字长度预算？

**Azure LMM Inference Trace 2025**　·　实践　·　纸笔　·　英文

- 读到哪里　字段表中的 NumImages、ContextTokens、GeneratedTokens
- 为什么有用　先确认长度字段是否已经包含图像表示。分开估算图像处理、模型上下文和生成阶段，避免重复计算。
- 自己做一次　同一总上下文长度，比较纯文本与两张图像的请求。分别列出可用长度估算和必须测量的量。
- 适用边界　该样本的 ContextTokens 已含文字和图像。换模型时，分辨率、切块和视觉编码器都可能改变换算。

<details><summary>自检依据</summary>

同模型、相同展开后位置数且稠密自注意力布局相同，语言模型的每位置缓存估算可复用。图像解码、视觉编码与上传不在这个估算内，不能再重复加图像 token。

</details>

[多模态字段表](https://github.com/Azure/AzurePublicDataset/blob/77ed9f007086c68a9780a2091a1259523fef508d/AzureLMMInferenceDataset2025.md)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#c12-h5)

### H　服务与集群 · 做一次上线决定

对齐压测口径，分辨故障原因，写出观测、恢复和回退条件。

<a id="ref-H1"></a>

#### H1　固定并发和固定到达率能直接比较吗？

**vLLM 0.30.0 × vLLM Ascend 0.30.0.post2**　·　实践　·　设备　·　英文

- 读到哪里　bench serve 的 request-rate、burstiness、max-concurrency 与昇腾基准说明
- 为什么有用　一个开关改变新任务何时到来，另一个限制同时在途的数量。客户端也可能排队，必须同时记录计划到达和实际发送时间。
- 自己做一次　保持请求清单与长度不变，分别测固定到达率和固定在途上限。记录发送数、完成数、失败、TTFT 和逐次间隔。
- 适用边界　比较时要说明计时起点，检查客户端是否先饱和。两套测试各回答一个问题，不能拼成一条曲线。

<details><summary>自检依据</summary>

把原计划发送数、实际发送数、终态请求数和窗口末的积压对上。设置固定并发时，变慢会反过来降低实际发起率。只比完成的请求可能隐藏客户端等待。

</details>

[bench serve](https://docs.vllm.ai/en/v0.30.0/cli/bench/serve/)　[昇腾基准协议](https://docs.vllm.ai/projects/ascend/en/v0.30.0.post2/developer_guide/performance_and_debug/performance_benchmark.html)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#c14-h2)

<a id="ref-H2"></a>

#### H2　训练和推理都说 goodput，指标能通用吗？

**Pollux × MLPerf × SRE Workbook**　·　进阶　·　纸笔　·　英文

- 读到哪里　Pollux 关于统计效率的定义、MLPerf Inference 规则表与 SLO 中的好事件比例
- 为什么有用　训练还要看每份工作带来的学习进展。在线服务则要先定义客户认为合格的请求。只有把分子写成事件，两个词的差别才会显现。
- 自己做一次　用 100 秒到达窗口和 120 秒整批完成时间，分别算 720 条达标请求的吞吐。为训练作业另写达到目标质量所需时间。
- 适用边界　不同协议可能规定准确率、分位数或逐请求要求。手册逐条联合达标的口径不是 MLPerf 计分方式。

<details><summary>自检依据</summary>

若 100 秒内发起，720 条最终达标，按到达窗是 7.2 条/秒。整批到 120 秒才完成则是 6 条/秒。训练还有质量目标，单看单位时间 token 数无法替代。

</details>

[Pollux](https://www.usenix.org/conference/osdi21/presentation/qiao)　[推理规则](https://github.com/mlcommons/inference_policies/blob/d3eba2f21026d868ad65cdcad2bb81e4a17ce3d3/inference_rules.adoc)　[设定 SLO](https://sre.google/workbook/implementing-slos/)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#w-intervals)

<a id="ref-H3"></a>

#### H3　相同的慢请求，怎样区分容量与调度问题？

**MindStudio msServiceProfiler 实践案例**　·　进阶　·　纸笔　·　双语

- 读到哪里　请求等待、KVCache 容量瓶颈、scheduler 耗时过长三篇的定位过程与复测标准
- 为什么有用　先匹配负载窗口，再联合检查等待、可用页、重计算和调度耗时。指标相近时，改变一个条件比继续看同一张图更能区分原因。
- 自己做一次　在两份同样慢的记录中选下一项观测，先写出两种预测。用没有同时更换模型、流量和版本的对照来检验。
- 适用边界　公开案例中的字段、Hook 和阈值有版本条件。指标同向变化只能支持候选解释，不能单独证明因果。

<details><summary>自检依据</summary>

甲页池接近零且有分配失败，先改变在途限制。乙有余页，调度 p99 却升到 42 ms，先确认主机争用。两次都要保留入口等待及未完成请求。

</details>

[请求等待](https://www.hiascend.com/document/detail/zh/mindstudio/2620/msTT_msIT/msServiceProfiler/docs/zh/best_practices/request_wait_latency.md)　[缓存页不足](https://www.hiascend.com/document/detail/zh/mindstudio/2620/msTT_msIT/msServiceProfiler/docs/zh/best_practices/kv_block_shortage.md)　[调度耗时](https://www.hiascend.com/document/detail/zh/mindstudio/2620/msTT_msIT/msServiceProfiler/docs/zh/best_practices/scheduler_high_latency.md)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#diagnose-lab)

<a id="ref-H4"></a>

#### H4　为什么单条请求的停顿会消失在聚合统计里？

**StriaTrace · OSDI 2026 × 昇腾诊断指南**　·　进阶　·　设备　·　双语

- 读到哪里　论文的在线追踪设计，昇腾指南第 4 至 6、9 节与服务采集说明
- 为什么有用　先用聚合指标找到异常窗口，再看请求、批次和每轮执行的关系，最后检查遗漏与时钟。服务层定位缩小范围后，才进入设备时间线。
- 自己做一次　先找请求 D 最长的停顿，再用一次设备回放追踪相邻输出之间的调度、下发和执行。标明哪个区间有观测、哪个只能推断。
- 适用边界　请求路径上的时间段可能包含彼此。不能把父子时长都相加，也不能根据截断的请求标识判定漏执行。

<details><summary>自检依据</summary>

请求 D 的三个输出间隔是 100、20、20 ms。要拆开内部阶段，还需同一请求与批次的时间戳。只有客户端记录，不能判定是网络、组批还是内核慢。

</details>

[StriaTrace](https://www.usenix.org/conference/osdi26/presentation/wu-haonan)　[联合诊断指南](https://www.hiascend.com/document/detail/zh/mindstudio/2620/msTT_msIT/msServiceProfiler/docs/zh/best_practices/vllm_ascend_observability_analysis_guide.md)　[昇腾服务采集](https://docs.vllm.ai/projects/ascend/en/v0.30.0.post2/developer_guide/performance_and_debug/service_profiling_guide.html)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#diagnose-lab)

<a id="ref-H5"></a>

#### H5　明明有空卡，为什么作业排不进去？

**Heterogeneity at Hyperscale × Kueue × MindCluster**　·　实践　·　纸笔　·　双语

- 读到哪里　生产集群的资源碎片分析、拓扑约束与昇腾亲和性规则
- 为什么有用　先筛出满足内存、主机资源和设备条件的节点，再看能否满足同一拓扑域。总空闲数无法回答是否能放下一个完整通信组。
- 自己做一次　将 16 张空卡分别连续放在两台机器和分散放在八台机器，检验 TP8 × DP2 的硬性放置要求。再把硬要求换成偏好。
- 适用边界　所引调度系统各有资源命名与约束，不共享配置语法。能放下也不等于性能一定相同。

<details><summary>自检依据</summary>

规定每组 TP8 必须在同一节点内，两台各 8 张空卡可以满足，两两分散在八台则无法满足。放宽约束后仍需比较跨机流量，不能保证性能等价。

</details>

[Heterogeneity at Hyperscale](https://www.usenix.org/conference/osdi26/presentation/li-suyi)　[Kueue 拓扑调度](https://kueue.sigs.k8s.io/docs/concepts/topology_aware_scheduling/)　[处理器亲和性](https://www.hiascend.com/document/detail/zh/mindcluster/2620/clustersched/dlug/docs/zh/scheduling/04_usage/03_basic_scheduling/01_affinity_scheduling/03_ascend_ai_processor_based_affinity.md)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#w-rack)

<a id="ref-H6"></a>

#### H6　两个实例谁应接下一个请求？

**Simple Is Better · OSDI 2026**　·　实践　·　纸笔　·　英文

- 读到哪里　负载和新预填充 token 的联合调度动机，结合统一负载实验
- 为什么有用　优先送到可复用前缀的实例可少做计算，优先送到较空的实例可少排队。把两项写出来，才能发现单看命中率漏掉的代价。
- 自己做一次　假设甲少算 70 毫秒却多等 120 毫秒。给出路由决定，再把额外排队降到 20 毫秒。指出还缺哪些容量或传输信息。
- 适用边界　这里用时间相加作简化反例。论文的排序规则在特定环境比较过，不能当作任意两实例的最优公式。

<details><summary>自检依据</summary>

其他开销相同时，甲少算 70 ms、多等 120 ms，净慢 50 ms。若只多等 20 ms，甲反而净快 50 ms。缺少缓存传输或驱逐成本时先保留条件。

</details>

[Simple Is Better](https://www.usenix.org/conference/osdi26/presentation/zhang-dingyan)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#c09-h6)

<a id="ref-H7"></a>

#### H7　新版整体表现不错，为什么还得做回退演练？

**SRE Workbook × Site Reliability Engineering**　·　实践　·　纸笔　·　英文

- 读到哪里　Canarying Releases、Postmortem Culture 与 NIST 小样本区间
- 为什么有用　将新旧版本并排，先约定停止条件、负责人和回退后的检查项。复盘保留一个能重放的反例，下一次发布才有回归样本。
- 自己做一次　将达标率为 98% 的 900 条旧请求和 90% 的 100 条新请求合并、再拆开。回退后注入一条错误版本的缓存记录，写出恢复判据。
- 适用边界　流量比例变小能掩盖问题。零失败的样本也要计算上限，质量错误、版本混用等硬性风险另设停止条件。

<details><summary>自检依据</summary>

旧版 900 条中 98% 达标，新版 100 条中 90% 达标，合计 972/1000。整体超过 95% 仍可能掩盖新版退化。回退后再查执行版本、缓存版本与在途请求。

</details>

[灰度发布](https://sre.google/workbook/canarying-releases/)　[事故复盘](https://sre.google/sre-book/postmortem-culture/)　[NIST · 二项比例置信区间](https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm)　[回手册练习](https://xhahn.github.io/ascend-ai-infra/#rollback-lab)
