---
title: 这种形式的 Cohen 定理
---

取空间$2^{\omega_2 \times \omega}$中的一个点$x$。它是一个有$\omega_2$行$\omega$列的 0-1 表格。令$U_{\alpha, n}$为所有在第$\alpha$行第$n$列处为$1$的表格组成的集合。现在把一组表格读作一个真值。命题“数$n$在实数$\alpha$中”的值是集合$U_{\alpha, n}$。实数$\alpha$和$\beta$何时相等？其值是两行处处一致的表格组成的开集。非空开集包含由有限个条目确定的全部表格，因此不可能做到。其值为$0$。我们有$\omega_2$个实数的名字，任意两个都不同，其值为$1$。

这是 Cohen 证明的前一半。在后一半中，基数必须保持为基数，如第 6.3 节所述。

## 代数及其反链

设 $X = 2^{\omega_2 \times \omega}$，配备乘积拓扑（@def:tych-cantor-cube），并设 $\mathbb{B} = \operatorname{RO}(X)$。对于条件 $p \in \operatorname{Fn}(\omega_2 \times \omega, 2)$，定义 $[p] = \{x \in X : p \subseteq x\}$。这些集合是开集也是闭集，非空，并构成该拓扑的一个基。我们在 $\mathbf{V}$中工作，$\omega_1$和$\omega_2$分别是 $\mathbf{V}$的基数。

一个完备布尔代数具有ccc，当且仅当每个非零元素构成的、两两交集存在的集合$0$是可数的。这即是偏序集$\mathbb{B}^+$（@def:cnch-ccc）的ccc。

::: lemma lem:fpax-ccc (这个代数具有ccc)
代数 $\mathbb{B} = \operatorname{RO}(2^{\omega_2 \times \omega})$具有ccc属性。
:::

::: proof
设$A \subseteq \mathbb{B}$是若干个非空正则开集的集合，它们两两交为空。对每个$U \in A$，选取一个条件$p_U$，满足$[p_U] \subseteq U$。对于$U \ne V$，有$[p_U] \cap [p_V] = \emptyset$。因此不存在函数同时满足这两个条件，且$p_U \perp p_V$。故$U \mapsto p_U$是一一对应的，其像集是$\operatorname{Fn}(\omega_2 \times \omega, 2)$的一个反链。它可数性由@prop:cnch-ccc保证，这是Δ-系统引理的推论。
:::

## 基数保持值 1

下一个引理是值在$\mathbb{B}$中的@lem:cnch-approximation。它的证明更短，因为没有滤子。

::: lemma lem:fpax-ccc-values (可能的取值很少)
设$\mathbb{B}$是一个具有ccc性质的完备布尔代数。设$A$和$B$为集合，设$f$是$\mathbb{B}$名，且$c \le \lVert f \text{ is a function from } \check{A} \text{ to } \check{B} \rVert$。那么对每个$a \in A$，集合$F(a) = \{b \in B : c \wedge \lVert f(\check{a}) = \check{b} \rVert \ne 0\}$是可数的。
:::

::: proof
对于$b \in F(a)$设$u_b = c \wedge \lVert f(\check{a}) = \check{b} \rVert$。设$b \ne b'$。一个函数在某一点只有一个值，因此$u_b \wedge u_{b'} \le \lVert \check{b} = \check{b}' \rVert = 0$由@thm:fpax-boolean-soundness和@lem:fpax-check得出。所以$u_b$均非零且两两不相交。由ccc可知，它们只有可数多个。
:::

::: proposition prop:fpax-cardinals (值为1的基数)
设$\mathbb{B}$是一个具有ccc性质的完备布尔代数，设$\kappa$是一个无限基数。则$\lVert \check{\kappa} \text{ is a cardinal} \rVert = 1$。句子“$\check{\omega}_1$是第一个不可数基数”和“$\check{\omega}_2$是第二个不可数基数”的值为$1$。
:::

::: proof
*第一个断言。* “$x$ 是一个序数” 和 “$x = \omega$” 是 $\Delta_0$。因此，根据 @lem:fpax-check，该断言对 $\kappa = \omega$ 成立，对 $\kappa > \omega$ 来说，名称 $\check{\kappa}$ 是一个序数，其值为 $1$。假设它是一个基数，且其值小于 $1$。那么“某个 $\delta \in \check{\kappa}$ 映射到 $\check{\kappa}$” 的值不同于 $0$。这个值是 $\check{\delta}$ 与 $\delta < \kappa$ 的合取，以及所有名称 $g$ 的合取。因此存在一个 $\delta < \kappa$ 和一个名称 $g$，使得 $c = \lVert g \text{ is a function from } \check{\delta} \text{ onto } \check{\kappa} \rVert$ 不等于 $0$。取 @lem:fpax-ccc-values 的可数集合 $F(a) \subseteq \kappa$ 作为 $a \in \delta$。它们的并集至多有 $|\delta| \cdot \aleph_0 < \kappa$ 个元素（@thm:crd-union-bound）。因此存在一个 $\gamma < \kappa$ 不在其中。由于 $g$ 是满射，故 $c \le \lVert \exists x \in \check{\delta}\ g(x) = \check{\gamma} \rVert = \bigvee_{a \in \delta} \lVert g(\check{a}) = \check{\gamma} \rVert$。但对每个 $a$，有 $c \wedge \lVert g(\check{a}) = \check{\gamma} \rVert = 0$，因为 $\gamma \notin F(a)$。根据合取法则，$c = 0$。这导致矛盾。

*第二个断言。* 设 $0 < \alpha < \omega_1$。在 $\mathbf{V}$ 中存在一个从 $\omega$ 到 $\alpha$ 的函数 $h$。“$h$ 是从 $\omega$ 映射到 $\alpha$ 的函数”是 $\Delta_0$，所以 $\check{h}$ 是从 $\check{\omega}$ 映射到 $\check{\alpha}$ 且取值为 $1$ 的函数。因此，以值 $1$ 为基准，每个小于 $\check{\omega}_1$ 的序数都是可数的，而 $\check{\omega}_1$ 是一个不可数的基数。同样地，每个满足 $0 < \alpha < \omega_2$ 的序数 $\alpha$ 都是 $\omega_1$ 的像，因此在 $\check{\omega}_1$ 和 $\check{\omega}_2$ 之间没有基数。
:::

在第6.3节中，函数$F$出现在$M$中，并且那里计算了并集。这里一切都在$\mathbf{V}$中，而“在$M[G]$中”变成了“取值为$c$”。

## CH 的值为 0

::: theorem thm:fpax-cohen (Cohen 的布尔值定理)
设 $\mathbb{B} = \operatorname{RO}(2^{\omega_2 \times \omega})$。在 $\mathbf{V}^{\mathbb{B}}$ 中，句子 $2^{\aleph_0} \ge \aleph_2$ 的值为 $1$，CH 的值为 $0$。
:::

::: proof
*实数的名称。* 集合$U_{\alpha, n}$是开集也是闭集，因此属于$\mathbb{B}$。对于$\alpha < \omega_2$，令$c_\alpha = \{(\check{n}, U_{\alpha, n}) : n < \omega\}$。由@lem:fpax-check可知，$\lVert \check{n} \in c_\alpha \rVert = \bigvee_m U_{\alpha, m} \wedge \lVert \check{n} = \check{m} \rVert = U_{\alpha, n}$。此外，$\lVert c_\alpha \subseteq \check{\omega} \rVert = 1$。

*不同行。* 设 $\alpha \ne \beta$ 和 $u = \lVert c_\alpha = c_\beta \rVert$。对每个 $n$，第5部分的 @prop:fpax-bvm-equality 给出 $u \wedge U_{\alpha, n} \le U_{\beta, n}$ 和 $u \wedge U_{\beta, n} \le U_{\alpha, n}$。因此，每个表 $x \in u$ 满足 $x(\alpha, n) = x(\beta, n)$，对所有 $n$ 成立。假设 $u \ne \emptyset$。则 $[p] \subseteq u$ 对某个条件 $p$ 成立。由于 $p$ 是有限的，存在一个 $n$，使得 $(\alpha, n)$ 和 $(\beta, n)$ 不在 $\operatorname{dom}(p)$ 中。因此，某个 $x \in [p]$ 具有 $x(\alpha, n) = 0$ 和 $x(\beta, n) = 1$，矛盾。故 $u = 0$。

*一个函数。* 设 $C = \{(\operatorname{op}(\check{\alpha}, c_\alpha), 1) : \alpha < \omega_2\}$。如同选择公理的证明一样，$C$是定义在$\check{\omega}_2$上的函数，其值为$1$。它的值都是$\check{\omega}$的子集。它与值$1$是一一对应的，因为$\lVert c_\alpha = c_\beta \rVert = 0$对$\alpha \ne \beta$成立。

*结尾。* 由@prop:fpax-cardinals可知，以$1$的值计，$\check{\omega}_2$是第二个不可数基数。所以“存在一个从第二个不可数基数到$\mathcal{P}(\omega)$的单射”的值为$1$。这个句子是$2^{\aleph_0} \ge \aleph_2$，配合 ZFC 公理可推出$\neg$CH。由@thm:fpax-bvm-zfc和@thm:fpax-boolean-soundness可知，$\lVert \neg \mathrm{CH} \rVert = 1$。因此$\lVert \mathrm{CH} \rVert = 0$。
:::

::: corollary cor:fpax-cohen (CH 无法被证明)
若ZFC一致，则ZFC不能证明连续统假设。
:::

::: proof
@thm:fpax-cohen的证明是ZFC中的证明，$0 \ne 1$在$\mathbb{B}$中。使用@cor:fpax-independence。
:::

这是@thm:cnch-independence的一半。消失的有三样：$M$、$G$，以及强迫在$M$中可定义这一点。保留下来的有三样：Δ-系统引理、可能值的计数，以及只涉及有限多个位置的条件。这些就是 Cohen 定理的数学内容，而@fig:fpax-cohen-map展示了它们如何配合。

::: figure fig:fpax-cohen-map {fig=f9-fpax-cohen-map width=0.95}
证明中所用引理及其所在章节。左侧列是关于基数的推导链，从Δ-系统引理开始。 “公理” 和 “一致性” 框代表逻辑部分，对所有句子都相同。
:::

## Lean 3 项目的架构图

汉和范多伦[@han2020]在Lean 3中形式化了这一证明。我们于2026年12月25日阅读了他们项目Flypitch[@flypitch2024]的公开仓库。其文件夹`src`包含31个文件，共22,499行。下表列出了属于本章各步骤的文件名。

| 文件 | 行数 | 内容 | 本卷中的位置 |
|---|---|---|---|
| `fol`，`zfc`，`zfc_expanded` | 3779 | 公式、推导、公理 | 第12章第3节 |
| `pSet_ordinal` | 1391 | 树形表示序数 | 第12章第2节 |
| `bfol` | 1238 | 布尔值可靠性 | @thm:fpax-boolean-soundness |
| `bvm`，`bvm_extras`，`bvm_extras2` | 6015 | 名字、它们的值、公理 | 第12.4节和第12.5节 |
| `regular_open_algebra`, `cantor_space` | 1168 | 代数及其ccc | @lem:fpax-ccc |
| `set_theory` | 713 | Δ-系统引理 | @lem:cnch-delta-system |
| `forcing` | 567 | $\omega_2$ 不同的实数，$\neg$CH | @thm:fpax-cohen |
| `collapse`，`forcing_CH` | 1561 | 第二个代数，用于 CH | 第6.6节 |
| `summary` | 96 | 最终陈述 | @def:fpax-independence-statement |

定理文件是其中较小的文件之一。大部分工作集中在名称模型上：例如“$x$是一个函数”这类语句的值，涉及超过6000行代码。

对于另一半，“ZFC 无法证明 $\neg$CH”，该项目并未使用 $\mathbf{L}$。它引入了一个新的代数，即从 $\omega_1$ 到 $\mathcal{P}(\omega)$ 的可数部分函数，证明了 CH 的值为 $1$。第6.6节也用一个模型 $M[G]$ 做了同样的事情。

::: check chk:fpax-cohen
1. 在@thm:fpax-cohen的证明中，对于空间$2^{\omega_2 \times 5}$（有 5 列），论证会在哪里停下？
2. “$\check{0} \in c_\alpha$或$\check{0} \in c_\beta$”的值是多少？其中是否有包含$x(\alpha, 0) = 0$的表格？
3. 假设$2^{\aleph_0} = \aleph_5$在$\mathbf{V}$中。我们对$2^{\aleph_0}$在$\mathbf{V}^{\mathbb{B}}$中知道什么？
4. 本节中哪个引理对偏序集$\operatorname{Fn}(\omega, \omega_1)$不成立，以及其完备化中“$\check{\omega}_1$是可数的”取何值？
:::
