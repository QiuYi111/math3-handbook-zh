---
title: 练习
---

::: exercise exr:ginc-is-sigma-one {level=1}
下列哪些公式是$\Sigma_1$公式，哪些在$\mathfrak{N}$中等价于某个$\Sigma_1$公式？

1. $\exists z \, (x \cdot z = y)$.
2. $\forall z < y \, \exists u \, (u + z = y)$.
3. $\neg \exists u \, (u \cdot u = x)$.
4. $\forall z \, \exists u \, (z < u \wedge x < u)$.
:::

::: exercise exr:ginc-composite {level=1}
写出一个有界的公式$\gamma(x)$，以定义$\mathfrak{N}$中的合数。解释为什么$\mathsf{Q} \vdash \gamma(\overline{91})$和$\mathsf{Q} \vdash \neg \gamma(\overline{13})$。
:::

::: exercise exr:ginc-two-plus-two {level=1}
由@def:pa-robinson中的公理Q4和Q5证明$\bar{2} + \bar{2} = \bar{4}$，并注明每一步所使用的公理名称。
:::

::: exercise exr:ginc-search {level=1}
`Search`依次试代码$z = 0, 1, 2, \dots$，并把$z$读作配对$(x, y)$，其中$\pi(x, y) = z$（@alg:rgm-pair）。对$\exists x \, \exists y \, (x + y = \bar{3} \wedge x \cdot y = \bar{2})$，它最先找到哪一对？在哪个代码处找到？
:::

::: exercise exr:ginc-factorial {level=2}
用F2中针对$\beta$函数的公式$B(c, d, i, w)$，写出表示阶乘的图$y = x!$的$\Sigma_1$公式。不要通过寄存器程序来做。
:::

::: exercise exr:ginc-q-theorems-ce {level=2}
证明$\mathsf{Q}$中的定理构成一个可枚举集，但不是可判定的。$\mathsf{Q}$所反驳的句子集合是可枚举的吗？它是可判定的吗？
:::

::: exercise exr:ginc-pi-one {level=2}
证明$\mathsf{Q}$无法推出真实的$\Pi_1$句$\forall x \, (\bar{0} + x = x)$。取一个模型$\mathbb{N}$，其中加入两个新元素$a$和$b$，并手动定义$S$、$+$和$\cdot$在这些元素上的值。
:::

::: exercise exr:ginc-presburger-fails {level=2}
普雷斯伯格算术（Presburger arithmetic）$\mathsf{Pr}$，其语言为$(\mathbb{N}, 0, S, +, <)$，是可判定的（@thm:pa-presburger-complete）。@thm:ginc-undecidable的证明在哪里对它失效？它有哪些集合没有定义？
:::

::: exercise exr:ginc-self-inconsistent {level=2}
设$T$为$\mathsf{PA} + \neg \mathrm{Con}_{\mathsf{PA}}$。证明$T$是一致的，且$T \vdash \neg \mathrm{Con}_T$成立，并且$T$没有标准模型。
:::

::: exercise exr:ginc-lob-cases {level=2}
设$T$如@thm:ginc-lob所述且一致。对于句子$\bar{0} = \bar{0}$、$\bot$和$\mathrm{Con}_T$，$T$能证明$\Box \varphi \to \varphi$的是哪一个？
:::

::: exercise exr:ginc-graph-sigma-one {level=3}
证明：部分函数$f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$可计算，当且仅当它的图是$\Sigma_1$的。再证明：全函数$f$可计算，当且仅当它的图可判定。
:::

::: exercise exr:ginc-represented-computable {level=3}
证明@thm:ginc-representability的逆命题：在$\mathsf{Q}$中可表示的每一个全函数$f \colon \mathbb{N} \to \mathbb{N}$都是可计算的。
:::

::: exercise exr:ginc-productive {level=3}
设$T \supseteq \mathsf{Q}$的公理可枚举，且定理都为真，并设$W_i = \{ e : T \vdash \neg \kappa(\bar{e}) \}$。证明$\neg \kappa(\bar{i})$为真，且在$T$中不可证。所以，@prop:ginc-th-n-not-ce中为真而不可证的句子可以从$T$计算出来。
:::

::: exercise exr:ginc-lob-from-second {level=3}
由第二定理推导洛布定理。假设$T \vdash \Box \varphi \to \varphi$和$T \nvdash \varphi$，并将第二定理应用于$T + \neg \varphi$。利用$\mathsf{PA}$证明了$\mathrm{Con}_{T + \neg \varphi} \leftrightarrow \neg \Box \varphi$，即形式化的演绎定理。
:::

::: exercise exr:ginc-godel1931 {level=4 source=godel1931}
哥德尔假设了 $\omega$-一致性：不存在一个 $\varphi(x)$ 同时具有 $T \vdash \exists x \, \varphi(x)$ 和 $T \vdash \neg \varphi(\bar{n})$，对每一个 $n$ 成立。设 $T \supseteq \mathsf{Q}$ 的公理是可判定的，且设 $T \vdash G \leftrightarrow \neg \Box G$。证明当没有错误的 $\Sigma_1$ 句子是 $T$ 的定理时，$T \nvdash \neg G$ 成立，这是一个较弱的假设。证明 @exr:ginc-self-inconsistent 的理论是一致的，且不是 $\omega$-一致的。
:::

::: exercise exr:ginc-tennenbaum1959 {level=4 source=tennenbaum1959}
坦嫩鲍姆定理谈的是$+$和$\cdot$，不是序。在$\mathbb{N}$上构造一个可计算的线性序，其类型是$\mathsf{PA}$的一个可数非标准模型的类型：$\mathbb{N}$后接$\mathbb{Q}$个$\mathbb{Z}$（@thm:pa-order-type）。
:::

::: exercise exr:ginc-compute {level=2 compute=true}
使用 Go 包 `examples/F5/arith`。

1. 对`examples/F5/regm`的程序`Add`、`Mult`和`Monus`分别以加法、乘法、截断减法运行`Formula`，参数为$k = 2$。用`Count`统计$B$中原子公式的个数，并用`IsSigmaOne`检验每个公式是否为$\Sigma_1$。
2. 在输入 $(2, 1)$ 上，使用 `Witness` 构造见证值。报告 $t$ 以及 $d$ 和 $c$ 的位数。
3. 用`Check`检验：对所有满足$x + y \leq 3$的输入，每个公式在正确的输出上成立，在错误的输出上不成立。
:::

::: exercise exr:ginc-lean-beta {level=2 lean=true}
在 Lean 中使用 Mathlib，由`Nat.beta_unbeta_coe`证明`Nat.beta (Nat.unbeta [2, 7, 1]) 1 = 7`。`Nat.unbeta`执行了@alg:ginc-witness中的哪一步？
:::

::: lean exr:ginc-lean-beta
:::
