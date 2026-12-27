---
title: 真理与层级
---

F2 证明了真语句的代码集合 $\mathrm{Tr}$ 不能在 $\mathfrak{N}$ 中定义（@thm:inc-tarski）。层级给出了第二种证明。

设 $n \ge 1$。一个 $\Sigma_n$ 句是指这样一句话：在某个有界公式之前有 $n$ 个交替的无界量词块，第一个是 $\exists$。设
$$ \mathrm{Tr}_{\Sigma_n} = \{ \ulcorner \sigma \urcorner : \sigma \text{ is a } \Sigma_n \text{ sentence and } \mathfrak{N} \models \sigma \} $$
用@def:inc-godel-number的哥德尔编号。

::: proposition prop:ahier-truth (分层真理) {lean="none: the statement uses a numbering of the sentences of arithmetic, which Mathlib does not have"}
1. 对每个 $n \ge 1$，$\mathrm{Tr}_{\Sigma_n}$ 是 $\Sigma_n$-完全的。
2. 一个集合是算术的，当且仅当它可在 $\mathfrak{N}$ 中定义（@def:dfn-definable）。
3. $\mathrm{Tr}$不是算术的。
:::

::: proof
1. $x$ 是否为一个 $\Sigma_n$ 句的代码，是可判定的。设 $\mathrm{Sat}(\sigma, a_1, \dots, a_n)$ 表示：$\sigma$ 的有界部分为真，条件是第 $i$ 个量词块的变量取由 $a_i$ 编码的序列中的项（@thm:rgm-sequence-coding）。这可由 @alg:pa-delta-zero 判定，并且
$$ x \in \mathrm{Tr}_{\Sigma_n} \iff x \text{ codes a } \Sigma_n \text{ sentence } \sigma \wedge \exists a_1 \, \forall a_2 \cdots \mathsf{Q} a_n \, \mathrm{Sat}(\sigma, a_1, \dots, a_n), $$
由 @thm:ahier-closure 可知这是 $\Sigma_n$。现在令 $B$ 为 $\Sigma_n$，按 @prop:ahier-contraction 第2部分中的方式用公式 $\beta(x)$ 定义。那么 $x \in B \iff \ulcorner \beta(\bar{x}) \urcorner \in \mathrm{Tr}_{\Sigma_n}$，且 $x \mapsto \ulcorner \beta(\bar{x}) \urcorner$ 是可计算的。
2. 由 @prop:ahier-contraction 的第2部分，$\Sigma_n$ 集合是可定义的。反过来，一个定义公式在逻辑上等价于一个前束公式（@thm:fol-prenex），其部分是量词自由的，并带有 $m$ 个量词块。由 @prop:ahier-contraction 的第2部分，它定义一个 $\Sigma_m$ 或 $\Pi_m$ 集合，因而是一个 $\Sigma_{m + 1}$ 集合。
3. 由第2部分，这就是 @thm:inc-tarski。一个不用对角引理的证明：假设 $\mathrm{Tr}$ 是 $\Sigma_n$。把每个 $\Sigma_{n + 1}$ 句的代码映射到它自身、其他数映射到 $\ulcorner 0 = S(0) \urcorner$ 的映射，把 $\mathrm{Tr}_{\Sigma_{n + 1}}$ 归约到 $\mathrm{Tr}$。所以由 @thm:ahier-closure 得 $\mathrm{Tr}_{\Sigma_{n + 1}}$ 是 $\Sigma_n$。由第1部分，$\emptyset^{(n + 1)}$ 也如此，于是它是 $\Pi_{n + 1}$，与 @thm:ahier-proper 矛盾。
:::

@fig:ahier-truth对一些真命题进行分类。

::: figure fig:ahier-truth {fig=f5-ahier-truth width=1.0}
按级别归类的真句子由@alg:ahier-classify给出。每个$\mathrm{Tr}_{\Sigma_n}$都是算术集合。集合$\mathrm{Tr}$与每一级都有交，却不在任何一级中。
:::

## 理论与层级

每个理论$T \supseteq \mathsf{Q}$都证明真$\Sigma_1$句子（@thm:ginc-sigma-one-complete）；各理论在$\Pi_1$和$\Pi_2$句子上有所不同。$\mathsf{PA}$证明真$\Pi_1$句$\forall x \, (\bar{0} + x = x)$，而$\mathsf{Q}$不能（@exr:ginc-pi-one）。阿克曼函数是全函数（@def:prec-ackermann）这件事等价于一个真$\Pi_2$句子，这通过一个表示其图像的$\Sigma_1$公式（@thm:ginc-ce-sigma-one）得到。对于自然的这类公式，$\mathsf{PA}$用嵌套归纳法加以证明。

::: check chk:ahier-truth
1. $\mathrm{Tr}_{\Sigma_1}$是递归可枚举的吗？它的补集是递归可枚举的吗？
2. 为什么证明中的映射$x \mapsto \ulcorner \beta(\bar{x}) \urcorner$是单射的？
3. $\{ \ulcorner \sigma \urcorner : \sigma \text{ a true } \Pi_2 \text{ sentence} \}$是算术的吗？
:::
