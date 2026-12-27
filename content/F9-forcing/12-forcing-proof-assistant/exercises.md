---
title: 练习
---

无需其他说明，$\mathbb{B}$是一个完备的布尔代数，具有$0 \ne 1$，而$\sigma$、$\tau$是@ex:fpax-membership的名称。

::: exercise exr:fpax-tree-three {level=1}
画出序数$3 = \{0, 1, 2\}$的树，其中每个集合的每个元素恰好有一条分支。它有多少个点？猜猜序数$n$的树的点数，并证明你的猜测。
:::

::: exercise exr:fpax-tree-one {level=1}
为集合$\{0\}$给出两棵根节点索引类型不同的树。根据定义证明它们作为集合是相等的。
:::

::: exercise exr:fpax-reflexive {level=1}
在代数 $\{0, a, b, 1\}$ 上考虑 $\rho = \{(\emptyset, a), (\check{1}, b)\}$。计算 $\lVert \emptyset \in \rho \rVert$ 和 $\lVert \check{1} \in \rho \rVert$。再根据定义计算 $\lVert \rho = \rho \rVert$。
:::

::: exercise exr:fpax-pairing-data {level=1}
用从内向外编号的数字写出配对公理。然后只用 $\forall$、$\neg$、$\leftrightarrow$ 和 $\vee$ 写出它，不用 $\exists$。它有多少个量词？
:::

::: exercise exr:fpax-tree-ext {level=2}
证明树的相等公理。若每棵树$z$属于$x$当且仅当它属于$y$，则$x$和$y$作为集合相等。
:::

::: exercise exr:fpax-three-atoms {level=2}
设$\mathbb{B}$为$\{1, 2, 3\}$的所有子集构成的代数。设$\sigma = \{(\emptyset, \{1\})\}$和$\tau = \{(\emptyset, \{1, 2\}), (\sigma, \{2, 3\})\}$。计算$\lVert \sigma \in \tau \rVert$和$\lVert \emptyset \in \tau \rVert$。在三个世界中分别验证结果。
:::

::: exercise exr:fpax-eight-names {level=2}
取第5.1节的八个名字，把条件换成$\{0, a, b, 1\}$中的元素：对$S \subseteq \{1, a, b\}$，令$\sigma_S = \{(\emptyset, s) : s \in S\}$，并令$\bar{S} = \bigvee S$。证明$\lVert \sigma_S = \sigma_T \rVert$是$(\bar{S} \Rightarrow \bar{T}) \wedge (\bar{T} \Rightarrow \bar{S})$。对这些名字检验@prop:fpax-bvm-equality的第1至第3部分。在$64$对中，有多少对的值是$1$？
:::

::: exercise exr:fpax-bounded {level=2}
证明@lem:fpax-bounded中的第二个公式。然后计算$\lVert \forall x \in \tau\ (x \in \sigma) \rVert$。
:::

::: exercise exr:fpax-supremum {level=2}
证明@prop:fpax-forcing-values。首先证明$S \subseteq \mathbb{B}$和$v, w \in \mathbb{B}$：

1. $e(p) \le \bigvee S$当且仅当：所有满足对某个$s \in S$有$e(q) \le s$的$q$组成的集合在$p$以下稠密；
2. $e(p) \le (v \Rightarrow w)$当且仅当每个满足$e(q) \le v$的$q \le p$都有$e(q) \le w$。
:::

::: exercise exr:fpax-union {level=2}
证明@thm:fpax-bvm-zfc中并集的名字是正确的。你用了完备布尔代数的哪条定律？
:::

::: exercise exr:fpax-maximum {level=2}
证明最大原理 @lem:fpax-maximum。把值 $\lVert \varphi(\tau) \rVert$ 列成表 $(v_\xi)_{\xi < \lambda}$，并考察 $a_\xi = v_\xi \wedge \neg \bigvee_{\eta < \xi} v_\eta$。
:::

::: exercise exr:fpax-con {level=2}
Lean 证明了 ZFC 是一致的，模型为`ZFSet.{0}`。这个模型在哪个宇宙中？为什么这不与@thm:inc-second矛盾？该定理对“在 Lean 内部证明 Lean 的一致性”意味着什么？
:::

::: exercise exr:fpax-atomic {level=3}
设$\mathbb{B}$为非空集合$I$的所有子集构成的代数。对$i \in I$和名称$\sigma$，令$\sigma_i = \{\pi_i : (\pi, A) \in \sigma,\ i \in A\}$。证明对每个公式$\varphi$：$i \in \lVert \varphi(\sigma) \rVert$当且仅当$\varphi(\sigma_i)$为真。CH 的值是什么？为什么这样的代数对证明独立性没有帮助？
:::

::: exercise exr:fpax-foundation {level=3}
证明基础公理的值为$1$。
:::

::: exercise exr:fpax-ultrafilter {level=3}
设$U$是$\mathbb{B}$上的超滤子。对名字，若$\lVert \sigma = \tau \rVert \in U$，令$\sigma \sim \tau$；若$\lVert \sigma \in \tau \rVert \in U$，令$\sigma \mathrel{E} \tau$。证明：一个句子在结构$(\mathbf{V}^{\mathbb{B}}, \sim, E)$中为真，当且仅当它的值属于$U$。你在哪里用了最大原理？$E$必须是良基的吗？
:::

::: exercise exr:fpax-replacement {level=4 source=werner1997}
本题是引导性讨论。设 $f$ 是把 $\mathcal{U}$ 上的集合映到 $\mathcal{U}$ 上的集合的函数，设 $x$ 是树 $(x_i)_{i : \alpha}$ 构成的集合。

1. 假设 $f$ 来自树上的一个保持相等性的函数 $F$。不用选择公理证明：$x$ 的像是 $\mathcal{U}$ 上的集合。
2. 假设该类型理论对索引类型属于 $\mathcal{U}$ 的族有选择公理。证明对*每个* $f$，$x$ 的像都是集合。
3. 如果没有选择公理，第2部分的论证停在哪里？
4. 找一个更弱的公理就够了。它必须能选择什么？
:::

::: exercise exr:fpax-table {level=2 compute=true}
取代数 $\{0, a, b, 1\}$。设 $N_1$ 是形如 $\{(\emptyset, v)\}$ 且满足 $v \in \mathbb{B}$ 的名字组成的集合，设 $N_2$ 是从 $N_1$ 到 $\mathbb{B}$ 的函数组成的集合，这些函数看作名字。所以 $N_2$ 有 $256$ 个名字。对 $N_2$ 中的所有数对计算 $\lVert \sigma = \tau \rVert$。每个值出现多少次？关系 $\lVert \sigma = \tau \rVert = 1$ 把 $N_2$ 分成多少类？解释这个数。
:::

::: exercise exr:fpax-delta-pairs {level=2 lean=true}
证明元素个数为二的不可数集合族的 Δ-系统引理，先在纸上证明，再在 Lean 中实现。不要用 `delta_system`。
:::

## 讨论

- *讲给朋友听。* 计算机检查证明时检查什么？哪些还需要人来读？
- 审稿人收到一篇80页的证明论文，以及一个能编译的 Lean 文件。审稿人应该怎么做？
- *教一教。* 取 $\mathbb{B} = \{0, a, b, 1\}$，再找一个分两组的班级。一组在世界 $a$ 中思考，另一组在世界 $b$ 中思考。给两组相同的名字，让他们比较各自的集合。
- 如果在证明助手中证明伊斯顿定理，你会选两条路中的哪一条？为什么？
