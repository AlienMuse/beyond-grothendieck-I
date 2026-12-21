<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25453319"><img src="assets/banner.png" alt="Beyond Grothendieck I：数学语言的生成——从结构到生成性。七格玻璃：PART I，LANGUAGE，L ⊔ H；THEOREM，EXTREMAL，P → 𝒫(H)；CANONICAL，MAXIMAL，d♯；CRITERION，INVARIANT，U_d = U♯；PREDICATES，MINIMAL，at most |P|；GENERATIVE，DEPTH，D_r(s) = log_2 |R_r(s)|；THE OBJECT，MODELS，P = P(c)" width="100%"></a>
</p>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25453319"><img src="https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25453319-1E5A88?style=flat" alt="DOI 10.5281/zenodo.25453319"></a>
  <a href="https://hexagonmath.org/abs/2612.05028"><img src="https://img.shields.io/badge/Hexagon-2612.05028-1E5A88?style=flat" alt="Hexagon 2612.05028"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/paper-CC%20BY%204.0-0A131E?style=flat" alt="Paper: CC BY 4.0"></a>
  <a href="LICENSE-CODE"><img src="https://img.shields.io/badge/code-Apache%202.0-0A131E?style=flat" alt="Code: Apache 2.0"></a>
  <img src="https://img.shields.io/badge/version-1.0.0-536372?style=flat" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/preprint-December%202026-536372?style=flat" alt="Preprint, December 2026">
  <img src="https://img.shields.io/badge/pages-64-536372?style=flat" alt="64 pages">
  <img src="https://img.shields.io/badge/series-Beyond%20Grothendieck%20I%20of%20III-1E5A88?style=flat" alt="Beyond Grothendieck I of III">
  <a href="https://orcid.org/0009-0000-8718-222X"><img src="https://img.shields.io/badge/ORCID-0009--0000--8718--222X-A6CE39?style=flat" alt="ORCID 0009-0000-8718-222X"></a>
  <a href="https://wisemotif.ai"><img src="https://img.shields.io/badge/WiseMotif.ai-AI--native%20research-0A131E?style=flat" alt="WiseMotif.ai"></a>
  <br>
  <a href="README.md">English</a> · <b>简体中文</b>
</p>

<p align="center">
  <b><a href="paper/Beyond-Grothendieck-I.pdf">阅读论文</a></b>（0.5 MiB，64 页） ·
  <a href="https://doi.org/10.5281/zenodo.25453319">Zenodo</a> ·
  <a href="SHA256SUMS">校验和</a>
</p>

<p align="center">
  三部曲：<a href="paper/Beyond-Grothendieck-I.pdf">第 I 部分——数学语言的生成</a> · <a href="https://github.com/AlienMuse/beyond-grothendieck-II">第 II 部分——数学能动性的几何</a> · <a href="https://github.com/AlienMuse/beyond-grothendieck-III">第 III 部分——共同世界的可能性</a>
</p>

# Beyond Grothendieck I

***Beyond Grothendieck I. The generation of mathematical language: from structure to generativity***

Vincent Liu · [WiseMotif.ai](https://wisemotif.ai) · 版本 1.0.0 · 2026 年 12 月 · doi:[10.5281/zenodo.25453319](https://doi.org/10.5281/zenodo.25453319)

WiseMotif.ai GAI-MUA 纲领的研究论文。

## 摘要

格罗滕迪克的结构方法改变了数学问题被提出的空间，却没有追问问题的语言本身是如何获得的。我们在有限蕴涵理论中孤立出这一问题的前一半。知道每个旧前提的全部推论，未必确定一个新引入谓词的全部推论。设 $P$ 为原理论的真交不可约模型之序， $H$ 为一个有限的新谓词集。极大保守扩张与递增映射 $P \to \mathcal{P}(H)$ 一一对应。每个保守扩张都有一个典范极大加强，并有一个充分必要条件判定该加强何时使每个旧前提的全部推论保持不变。我们随后追问：一个语言在获得哪些谓词之后，此后每一个极大添加都可以由合取定义。极小解恰好命名 $P$ 中那些不被任何旧合取所定义的主理想的补集。因此至多 $\lvert P\rvert$ 个新谓词就够用，而且极小解中的支撑在置换意义下唯一，即使缺失的支撑指数多。

## 本文是什么

本仓库收录三部曲 *Beyond Grothendieck* 1.0.0 版的其中一篇：第 I 部分《从结构到生成性》（*The generation of mathematical language: from structure to generativity*）。三篇是同一著作各自完整的卷册；每一部分只从前面的部分取用它点名的结果，并在首次需要处重新陈述。三篇合起来回答结构统一性留下的三个问题：语言如何获得一个新的原语；一次研究的代价是什么；以及当观察者的词汇在变化时，他们是否有资格谈论一个共同的世界。

**第 I 部分——数学语言的生成（即本篇）。** 格罗滕迪克的结构方法在词汇已经给定之后分类结构；它没有追问问题的语言本身是怎样获得的。第 I 部分在有限蕴涵理论中孤立出这一问题的前一半。知道每个旧前提的全部推论，未必决定一个新引入谓词的全部推论：开篇的例子说明了这一点。对模型族为 $\mathcal{F}$、新谓词集为有限集 $H$ 的蕴涵理论，真交不可约模型构成一个序 $P = P(c)$。通过 $H$ 的极大（极值）保守扩张与递增映射 $\lambda\colon P \to \mathcal{P}(H)$ 一一对应；扩张的模型是集合 $p \cup \lambda(p)$ 的交，其个数为 $j(P)^{\lvert H\rvert}$，其中 $j(P)$ 是 $P$ 的序理想数（定理 1.1，§3.5 证明）。每个保守扩张都有一个典范极大加强 $d^\sharp$，其隐藏部分的答案由包络 $U^\sharp(F) = \bigcap_{p \in P,\ F \subseteq p} U(p)$ 读出（空交为 $H$）；它在所有旧输入上的答案与原扩张一致，当且仅当 $U = U^\sharp$（§3.7）。条件成立时，加强仍可能删去模型；条件失败时，会出现仅以旧前提为前件、以新谓词为结论的新蕴涵。论文随后追问：一个语言必须获得哪些谓词，才能使此后每一个极大添加都可由合取定义。极小解恰好命名 $P$ 中那些不被任何旧合取所定义的主理想的补集；至多 $\lvert P\rvert$ 个新谓词就够，极小解中的支撑在置换意义下唯一，即使缺失的支撑指数多（定理 7.5）。生成深度 $D_r(s) = \log_2 \lvert \mathcal{R}_r(s)\rvert$ 计数从状态 $s$ 出发在至多 $r$ 步允许动作内可达的观察；表达亏格 $\Delta(c) = j(P) - \lvert\mathcal{F}\rvert$ 是新字母不能由旧字母合取表示的单字母极值扩张的个数。

**第 II 部分——数学能动性的几何（即本篇）。** 证明记录通向结论的一条路径；它不记录如果答案相反，这次调查本来要付出多少代价。第 II 部分为这份记录给出有限理论。有限蕴涵理论通过一个谓词所作的极大保守扩张，由真交不可约模型之序 $P$ 上的未知上集 $U \subseteq P$ 指定；在 $p \in P$ 处的点询问问的是 $p \in U$。在任意一致的答案记录之后（正答案 $Y$、负答案 $N$），尚存的可能是残差序 $R = P \setminus ({\uparrow}Y \cup {\downarrow}N)$ 的上集，这一双射还延拓为记录同时变化的立方复形的同构（定理 4.5）。因此进一步询问的最优最坏次数 $d(R)$ 只依赖 $R$，并满足精确递推 $d(R) = 1 + \min_{p \in R} \max\{d(R \setminus {\uparrow}p),\ d(R \setminus {\downarrow}p)\}$， $d(\varnothing) = 0$（定理 6.1）。为所提答案出具证书与识别它，代价可以很不一样：对所提答案 $U$，极小正点与极大负点决定证书 $L_U \cup H_U$（定理 6.3）。在 $r$ 条互不相交的四点链上共有 $5^r$ 个极大扩张；每个都允许至多 $2r$ 个答案的证书，而最坏情况下识别需要 $3r$ 次询问（§13）。没有极大性时，在 $n \ge 2$ 个字母的布尔基上，至少 $\binom{n+1}{\lceil n/2\rceil}$ 次干预可能是必要的；而对旧模型的格 $L$，即使已知每个旧前提的全部推论， $\lvert L\rvert - 1$ 次干预总是够用（§6；定理 12.5）。对有限确定性系统，论文刻画了保持一切未来观察的最粗状态划分，其证书是一个可区分词 $a_1 \cdots a_r$（定理 8.2、推论 8.3）。

**第 III 部分——共同世界的可能性（即本篇）。** 三位观察者可能各自核验了自己所能做的一切比较，却仍然不共享任何赋值；而且即使存在共同赋值，在下一个问题尚未知晓之前所作的抉择，也可能没有能回答它的延续。第 III 部分研究：当问题在变化时，观察者何时有资格谈论一个共同的世界。挑战 $e\colon s \to t$ 带有一个可容许延续的关系 $R_e$，并且是在当前赋值固定之后才选定的；算子 $\Phi(X)_s = \{g \in G_s : \forall e\colon s \to t\ \exists g' \in X_t,\ (g, g') \in R_e\}$。

重建算子 $C$ 把 $s$ 处观察的分量值域替换为实现这些值域的赋值， $C_s X_s = \bigcap_i p_{si}^{-1}(p_{si}(X_s))$。精确迭代与其重建版本从每个饱和输入出发每一步都一致，当且仅当 $\Phi$ 保持饱和族，等价地 $C\Phi C = \Phi C$（定理 1.1）；首个偏差可以出现在任意预先指定的步骤（定理 6.4）。论文刻画了观察的最小精确细化的存在性，而四点已经足以使其失败（定理 6.5）。对预先给定的断言，全体可容许设计所共有的断言，恰好是这些给定集合的交，以及被这些断言与其余每一点分离开的单点 $\{a\}$——即强制断言 $\mathcal{H}(\mathcal{B})$（定理 6.7）。对偶重类 $E_n^0 = \{x \in \mathbb{F}_2^n : \sum_i x_i = 0\}$，宽度三表示所需的最少辅助位数 $r_3(E_n^0)$ 在 $n \ge 6$ 时满足 $r_3(E_n^0) \ge \lceil n/2 \rceil$，其中 $r_3(E_6^0) = 3$、 $r_3(E_7^0) = 4$；而对三元仿射方程，最小值对每个 $n \ge 3$ 都等于 $n - 3$（§15，定理 15.6；§10，定理 10.3）。最后，对小范畴上的预层，一个新探针不增加超出给定探针族的区分力，当且仅当它是其中某个探针的回缩（定理 14.5）。

## 三部曲声称什么、不声称什么

三部分的数学结果都给出了完整证明。一部分结果还经证明助手或有限枚举核验，附录记录了核验了什么以及核验的边界。三部曲对自己的声称范围表述明确。

- **对象是有限的。** 三部分研究有限蕴涵理论及其闭包系统、有限序与上集格、有限安全博弈，以及有限范畴及其预层。第 I 部分附录 B 准确说明当字母表无限时哪些结论保留、哪些失效。
- **不证明任何算术猜想，也不声称基础地位。** 三部曲没有任何内容涉及算术猜想的真假；第 I 部分 §5 与第 II 部分 §1 讨论的形式化目标，是陈述之间数学比较的材料。本工作“不是概形或意象的竞争者，下文也不是两者的基础”（第 I 部分 §1）。
- **哲学句子的断言强度不超过为它引用的定理所允许的程度。** 三部曲坚持三档纪律：假设全部列出的定理；假设被点名的条件命题；或明确标注的猜想。第 III 部分以两个数学猜想收尾（猜想 15.1 与 15.7）；第 III 部分 §16 陈述了一个关于进一步可理解性的哲学猜想，它不用于任何证明，也不进入任何形式声明。哲学主张以所引用的定理为条件。
- **计算核验受定义域限制。** 枚举随论文发布，并连同其定义域一起陈述；正文说这些核验“不建立超出所述定义域的任何陈述”，而且除非与正文的对应关系完备，正文不把结果说成已形式化。
- **不引出任何物理主张。** 第 III 部分的隐藏坐标构造不提供额外维度的测量；也不声称更强的预言机能被物理地实现。

## 三部分的结构

<p align="center">
  <img src="assets/flow.png" alt="三栏，每部分一栏。第 I 部分 Language：问题 L ⊔ H，对象 P → 𝒫(H)，结果 d♯ 与 D_r(s)。第 II 部分 Agency：R ⊆ P，U ⊆ P，d(R)。第 III 部分 Common world：three reports，Φ 与 C，CΦC = ΦC。箭头：栏内 generates，I 到 II 为 prices，II 到 III 为 compares。第 I 部分一栏高亮" width="100%">
</p>

左图自左向右读：三栏对应三部分。每一栏中，问题产生回答它的对象（竖直箭头 *generates*）。第 II 部分为第 I 部分的实验定价（*prices*），第 III 部分比较词汇在变化的观察者（*compares*）。本篇所属的一栏以高亮显示。

- **第 I 部分——语言（Language）。** 旧理论 $L$ 被新谓词 $H$ 扩张；对象是真交不可约模型之序 $P$ 与递增映射 $\lambda\colon P \to \mathcal{P}(H)$；结果是极值扩张、典范极大加强 $d^\sharp$ 与生成深度。
- **第 II 部分——能动性（Agency）。** 调查者询问残差序 $R$；未知上集 $U \subseteq P$ 的证书是 $L_U \cup H_U$；结果是精确的极大极小递推 $d(R)$、 $5^r$ 个扩张上 $2r$ 证书对 $3r$ 询问，以及可区分词 $a_1 \cdots a_r$。
- **第 III 部分——共同世界（Common world）。** 观察者核验了自己所能做的一切比较，却仍然不共享任何赋值；挑战在赋值固定之后选定，重建 $C$ 由分量值域作用；结果是判据 $C\Phi C = \Phi C$、强制断言 $\mathcal{H}(\mathcal{B})$，以及 $n \ge 6$ 时的辅助位 $r_3(E_n^0) \ge \lceil n/2 \rceil$。

## 本部分的结构

第 I 部分共九节与四个附录。以下按节次顺序说明。

**问题（§1）。** 引言区分结构统一性留下的三个问题——新原语如何进入语言、一次调查的代价是什么、词汇在变化的调查如何比较——并把每个问题定位到一部分；§1.4 给出阅读顺序。它说明证明了什么、核验了什么、答案止于何处：“这不是概形或意象的竞争者，下文也不是两者的基础。”

**从结构到生成性（§2）。** 生成对象的相对本体论：呈现及其语义，生成对象的内容、工作与历史，以及它的同一性判据。

**可能扩张的几何（§3）。** 万能构造的数据；最小扩张与最大扩张的不存在（命题 3.3，Intervals）；不可缺少的模型与旧模型上的截面（命题 3.6，Realization）；极值扩张的分类（定理 3.7）：通过 $H$ 的极大保守扩张与递增映射 $P \to \mathcal{P}(H)$ 一一对应，其模型是集合 $p \cup \lambda(p)$ 的交；每个实验的公式；从旧输入看到的阻碍（定理 3.10，Visibility），给出典范极大加强 $d^\sharp$ 使每个旧前提的全部推论保持不变的充分必要条件 $U = U^\sharp$；以及阻碍消失之后仍然存在的隐藏分歧（命题 3.12，Rigidity）。

**语言变化之下的基础（§4）。** 基础靠沿翻译的传输而不是靠巧合来比较：骨架代表（定理 4.3），表达完备（定理 4.4）：公式何时可以翻译一个字母；自然选择的阻碍（命题 4.5）；导出计算与高阶相容性的检验；基础变化后什么得以保留。

**创造与检查数学的工具（§5）。** 从答案到可检查的论证；一个研究系统的七种功能及其不同的失效条件；两种证书形式的完备性（命题 5.1）；2026 年 12 月核验了什么：与外部 Lean 目标的数学比较（命题 5.2，continuation comparison；命题 5.3，two changes of quantifier），既不重复也不依赖它们的证明；Schanuel 的陈述与独立生成元的选择；张量例子作为单位的改变；把结果交还给下一次调查。

**数学理论的动力学（§6）。** 沿词汇的极值步骤的复合（定理 6.2）；呈现之并的规则（命题 6.4，自由融合）；同时实现（定理 6.6）；由概念形成检测分配性（定理 6.7）；重复与重建（定理 6.9）；歧义可以在何处产生（命题 6.11）。

**能动性与生成深度（§7）。** 调查者所欠的三个判断；相对深度 $D_r(s) = \log_2 \lvert \mathcal{R}_r(s)\rvert$，其中 $\mathcal{R}_r(s) = \{q(t) : s \xrightarrow{\le r} t\}$ 是从 $s$ 出发在至多 $r$ 步允许动作内可达的观察集合（命题 7.1，对观察的敏感性）；去除重复之后；表达亏格 $\Delta(c) = j(P) - \lvert\mathcal{F}\rvert$（定理 7.3）；最少新谓词数（定理 7.5）：极小解恰好命名 $P$ 中那些不被任何旧合取所定义的主理想的补集，至多 $\lvert P\rvert$ 个新谓词就够，且支撑在置换意义下唯一；一个代价公式（命题 7.6）；能动性作为对一次比较的责任。

**生成数学的研究纲领（§8）。** 新基础的标准；生成的语言：完全扩张是一个格（命题 8.1），测试上的自由有限并（定理 8.2），一个扩张检验（定理 8.3），以及在指定类上的函子性（定理 8.6）；提出改变的系统（命题 8.8，关系比较）；提出自身基础的系统。

**可能性的空间与统一性的生产（§9）。** 从测试恢复共同语言；两个片段与一组共同的测试；互补词汇（定理 9.2）；相对位置；最好与最坏的对齐；当识别本身是一次实验；关于统一性的形成法则的问题。

**附录。** A：一个隐藏谓词的完整纤维（定理 A.1，Two families；定理 A.3，Completion of partial intervention data）。B：无限字母表与分类的范围——完全交不可约模型 $P^\infty$；在条件 (B.1)（对每个闭集 $F$， $F = \bigcap_{p \in P^\infty,\ F \subseteq p} p$）下，极大保守扩张由递增映射 $P^\infty \to \mathcal{P}(H)$ 分类（定理 B.1）；有限特征给出分离（命题 B.2）；紧致性是一个精确判据（命题 B.4）；例 B.3 是一个有限特征下极大、但绝对意义下不极大的理论。C：有限普查及其核验，覆盖 61 个基。D：术语与缩写。

| 一览 | Beyond Grothendieck I |
|---|---|
| 篇幅 | 64 页，九节与四个附录 |
| 主题 | 有限蕴涵理论对新谓词的获取 |
| 中心对象 | 真交不可约模型之序 $P$，递增映射 $P \to \mathcal{P}(H)$，包络 $U^\sharp$ |
| 主要结果 | 极值保守扩张的分类（定理 1.1）、典范极大加强 $d^\sharp$、最少新谓词数（定理 7.5）、生成深度 |
| MSC&nbsp;2020 | 06A15, 03G10 (primary), 18A40, 68V15 (secondary) |
| 记录 | doi:[10.5281/zenodo.25453319](https://doi.org/10.5281/zenodo.25453319) |

## 横幅的图

横幅是发布版的设计，不是论文中的图：纲领的极光上是七格玻璃，每格只陈述本篇的一个对象或一条定理。中心：PART I · LANGUAGE， $L \sqcup H$。围绕中心，自顶部顺时针：THEOREM · EXTREMAL， $P \to \mathcal{P}(H)$；CANONICAL · MAXIMAL， $d^\sharp$；CRITERION · INVARIANT， $U_d = U^\sharp$；PREDICATES · MINIMAL，at most $\lvert P\rvert$；GENERATIVE · DEPTH， $D_r(s) = \log_2 \lvert R_r(s)\rvert$；THE OBJECT · MODELS， $P = P(c)$。左侧区块载有系列、标题、副题、作者、版本与 DOI。横幅不带有论文未作出的任何声称。

## 仓库内容

仓库的全部文件。Git 生成的目录、Python 缓存与封印文件本身不在表内。

| 路径 | 内容 |
|---|---|
| [`paper/Beyond-Grothendieck-I.pdf`](paper/Beyond-Grothendieck-I.pdf) | 论文，与 Zenodo 存档文件逐字节相同；64 页，0.5 MiB |
| `README.md, README.zh-CN.md` | 英文与中文 README，节数与链接数相同 |
| [`assets/banner.png`](assets/banner.png) | 横幅，7200 × 2700：纲领极光上的七格玻璃 |
| [`assets/flow.png`](assets/flow.png) | 三部曲的流程图，3200 × 1800，本篇所属的一栏高亮 |
| [`assets/social-preview.png`](assets/social-preview.png) | 社交预览图，1280 × 640 |
| [`CITATION.cff`](CITATION.cff) | 论文的引用记录 |
| [`LICENSE`](LICENSE) | 文本的许可，CC BY 4.0 |
| [`LICENSE-CODE`](LICENSE-CODE) | 本仓库代码 tools/verify_seal.py 的许可，Apache License 2.0 |
| [`NOTICE`](NOTICE) | 许可、署名与 AI 使用声明 |
| [`SHA256SUMS`](SHA256SUMS) | PDF 的 SHA-256 |
| [`SEAL-v1.0.0.sha256`](SEAL-v1.0.0.sha256) | 封印：仓库每个文件的 SHA-256 |
| [`tools/verify_seal.py`](tools/verify_seal.py) | 封印复核工具，Python 3 |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | 勘误与提问模板（英文） |

LaTeX 源码不在本仓库中；本仓库以在 Zenodo 存档的 PDF 形式分发文本。另外两篇论文在 [`beyond-grothendieck-II`](https://github.com/AlienMuse/beyond-grothendieck-II) 与 [`beyond-grothendieck-III`](https://github.com/AlienMuse/beyond-grothendieck-III) 仓库，各有自己的 README、横幅与流程图。

## 如何验证

论文：打开 [`paper/Beyond-Grothendieck-I.pdf`](paper/Beyond-Grothendieck-I.pdf)。它与 Zenodo 存档文件逐字节相同，其 SHA-256 列在 [`SHA256SUMS`](SHA256SUMS) 中：

```sh
sha256sum -c SHA256SUMS                                   # Linux 与 macOS
certutil -hashfile paper/Beyond-Grothendieck-I.pdf SHA256  # Windows
```

论文对全部陈述给出了完整证明。附录 C 报告了在 61 个基上的有限普查及其生成脚本；§1.4 与 §5 说明了哪些经外部系统核验、哪些没有，并且除非与正文的对应关系完备，正文不把结果说成已形式化。该普查受定义域限制：其核验不建立超出所述定义域的任何陈述。

发布版：仓库中每个文件的 SHA-256 列在 [`SEAL-v1.0.0.sha256`](SEAL-v1.0.0.sha256)。在仓库根目录用 Python 3 运行：

```sh
python tools/verify_seal.py
```

树与封印一致时输出 `seal check: PASS (15 files)`；缺失、被改或新增的文件都会被报告，退出码为 1。封印在仓库构建时写入，并在仓库交换之前再次复核；PDF 的 SHA-256 为 `16c2ad14a0192aeaf5250b2167e24322d5048b1c5c18127bc133ae42212ee816`。

## 引用

```bibtex
@misc{Liu2026BeyondGrothendieckI,
  author    = {Liu, Vincent},
  title     = {Beyond Grothendieck I. The generation of mathematical language: from structure to generativity},
  year      = {2026},
  version   = {1.0.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25453319},
  url       = {https://doi.org/10.5281/zenodo.25453319}
}
```

另外两部分各有自己的 DOI：第 II 部分 doi:[10.5281/zenodo.25453332](https://doi.org/10.5281/zenodo.25453332) · 第 III 部分 doi:[10.5281/zenodo.25453334](https://doi.org/10.5281/zenodo.25453334)。机器可读的记录是 [`CITATION.cff`](CITATION.cff)。

## 作者与 AI 的使用

WiseMotif.ai 是一家 AI 原生的公司，本文报告的研究全程在 AI 辅助下完成，包括用于推理与数学结构发现、搜索与形式验证的 GAI-MUA 引擎。思想、框架与理论出自作者，作者对工作负责；作品受版权保护。这是论文 Declarations 中所印的声明。

## 许可

论文文本以知识共享署名 4.0 国际许可协议（[`LICENSE`](LICENSE)）发布，如其版权页所印并列于 Zenodo；本仓库的代码 `tools/verify_seal.py` 以 Apache 许可证 2.0（[`LICENSE-CODE`](LICENSE-CODE)）发布。附录说明了各计算文件及其核验内容。

<p align="center">© 2026 Vincent Liu · <a href="https://wisemotif.ai">WiseMotif.ai</a> · Beyond Grothendieck，三部之第 I 部 · 版本 1.0.0 · doi:10.5281/zenodo.25453319</p>
