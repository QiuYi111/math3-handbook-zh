---
title: 随机变量的σ-代数
---

掷两个骰子，设$i$和$j$为两个点数。朋友只告诉你$X = \operatorname{sign}(i - j)$：第一个骰子大时为$1$，第二个大时为$-1$，相等时为$0$。由这一个数，你能判断哪些事件？“相等”能判断，“第一个不低于第二个”也能判断。但“第一个骰子点数为$6$”不能判断，因为$X = 1$对$(6, 1)$和$(5, 1)$都成立。

::: example ex:pspace-dice-partition (变量能决定的事件)
$36$个结果分成三格，即$X$的水平集，如@fig:pspace-partition(a)所示：
$$ A_1 = \{ X = 1 \}, \quad A_0 = \{ X = 0 \}, \quad A_{-1} = \{ X = -1 \} , $$
三格分别有$15$、$6$、$15$个结果。当且仅当$A$是若干格的并时，你能由$X$的值确定事件$A$。这样的并共有$2^3 = 8$个，从$\emptyset$到$\Omega$。它们就是集合$B \subseteq \{-1, 0, 1\}$的原像$\{ X \in B \}$，构成一个σ-代数。

现在考虑 $Y = |X|$，除非骰子点数相同，否则为 $1$。它的格子是 $A_0$ 和 $A_1 \cup A_{-1}$，如图 @fig:pspace-partition(b) 所示。其四个事件都是 $X$ 的八个事件之一。你可以由 $X$ 计算出 $Y$，并由 $g(x) = |x|$ 计算出 $Y = g(X)$。你无法由 $Y$ 计算出 $X$。
:::

::: figure fig:pspace-partition {fig=p3-pspace-partition width=1.0 panels=2}
两个骰子与一个变量决定的事件。(a) 变量$X = \operatorname{sign}(i - j)$，第一个骰子横向、第二个竖向，把$36$个结果分成三格，$\sigma(X)$有$8$个格之并。(b) 变量$|X|$合并两格，$\sigma(|X|)$有$4$个事件，都在$\sigma(X)$中。
:::

## 由随机元生成的σ-代数

::: definition def:pspace-generated (随机元的σ-代数)
设$X$是$(E, \mathcal{E})$上的随机元，所在概率空间为$(\Omega, \mathcal{F}, \mathbb{P})$。集合族
$$ \sigma(X) = \{ X^{-1}(B) : B \in \mathcal{E} \} $$ {#eq:pspace-sigma-x}
称为由随机变量$X$（或随机元$X$）**生成的σ-代数**。对随机元族$(X_i)_{i \in I}$，$\sigma(X_i : i \in I)$是由各$\sigma(X_i)$的并生成的σ-代数。
:::

集合族$\sigma(X)$是σ-代数，因为原像保持补集和可数并。它在$\mathcal{F}$中，因为$X$是随机元。子σ-代数$\mathcal{G} \subseteq \mathcal{F}$使$X$可测，当且仅当它包含所有集$X^{-1}(B)$。所以$\sigma(X)$是$\Omega$上使$X$可测的最小σ-代数。同样，$\sigma(X_i : i \in I)$是使每个$X_i$可测的最小σ-代数。对有限个随机变量，由@ex:pspace-coordinates，$\sigma(X_1, \ldots, X_n)$是随机向量$X = (X_1, \ldots, X_n)$的σ-代数$\sigma(X)$。

$\sigma(X)$中的事件就是$X$能决定的事件。若$A \in \sigma(X)$且$X(\omega) = X(\omega')$，则$\omega$和$\omega'$要么都在$A$中，要么都不在，因为对某个$B$有$A = \{ X \in B \}$。当$X$只取可数多个值时，逆命题也成立：不分割$X$任何水平集的集合是水平集的可数并，因而属于$\sigma(X)$。第九章把子σ-代数看作观察者掌握的信息，$\sigma(X)$就是$X$的取值所含的信息。

::: example ex:pspace-digits-information (前几次抛掷中的信息)
在二进制数字模型中，$\sigma(d_1, \ldots, d_n)$是以@eq:pspace-dyadic的$2^n$个区间为格的σ-代数。它的事件是这些区间的并，共有$2^{2^n}$个。随着$n$增大，每步格都一分为二，σ-代数也随之增大：
$$ \sigma(d_1) \subseteq \sigma(d_1, d_2) \subseteq \sigma(d_1, d_2, d_3) \subseteq \cdots . $$
这样的递增σ-代数序列称为滤，是第十章的内容。所有数字一起生成$[0, 1)$的Borel集：每个二进制区间都在$\sigma(d_1, d_2, \ldots)$中，而二进制区间生成Borel集，因为每个开集都是它们的可数并。整个抛掷序列能决定每个Borel集，但任何有限部分都不能决定事件@eq:pspace-frequency-event。
:::

## Doob-Dynkin引理

在@ex:pspace-dice-partition中，变量$Y$在$X$的每一格上取常值，因而它是$X$的函数。**Doob-Dynkin引理**指出这在一般情况下也成立。@fig:pspace-doob-dynkin示意了这一点。

::: figure fig:pspace-doob-dynkin {fig=p3-pspace-doob-dynkin width=0.9}
关于$\sigma(X)$可测的变量$Y$在$X$的每一格上取常值，因此它是$X$的取值的函数：$Y = g(X)$。这里$X$取@fig:pspace-partition的三个值，由$g(-1) = g(1) = 1$、$g(0) = 0$得$Y = |X|$。
:::

::: theorem thm:pspace-doob-dynkin (Doob-Dynkin引理)
设$X$是$(E, \mathcal{E})$中的随机元，$Y$是同一空间上的随机变量。则$Y$关于$\sigma(X)$可测，当且仅当$Y = g(X)$，其中$g \colon E \to \mathbb{R}$是可测函数。
:::

::: proof
如果 $Y = g(X)$，那么 $\{ Y \in B \} = \{ X \in g^{-1}(B) \}$，且 $g^{-1}(B) \in \mathcal{E}$，所以 $Y$是 $\sigma(X)$-可测的。

反过来，设$Y$关于$\sigma(X)$可测。分三步证明，与N6中积分的构造相同。

*指示函数。* 若$Y = \mathbf{1}_A$，且$A \in \sigma(X)$，则对某个$B \in \mathcal{E}$有$A = X^{-1}(B)$，且$Y = \mathbf{1}_B(X)$。

*简单变量。* 若$Y = \sum_{i=1}^m c_i \mathbf{1}_{A_i}$，且$A_i \in \sigma(X)$，则$A_i = X^{-1}(B_i)$，且$Y = g(X)$，其中$g = \sum_i c_i \mathbf{1}_{B_i}$。

*极限。* 一般地，设 $h_n(y) = \max(-n, \min(n, 2^{-n} \lfloor 2^n y \rfloor))$。每个 $h_n$ 都是取有限个值的 Borel 函数，且对每个实数 $y$ 有 $h_n(y) \to y$。由第二步，变量 $Y_n = h_n(Y)$ 是简单的且 $\sigma(X)$-可测，因此 $Y_n = g_n(X)$，其中 $g_n$ 可测。设 $L$ 为使得 $g_n(e)$ 在 $\mathbb{R}$ 中收敛的 $e \in E$ 的集合。由 @ex:pspace-limits 的论证，该集合属于 $\mathcal{E}$。在 $L$ 上令 $g = \lim_n g_n$，在 $L$ 上令 $g = 0$。则 $g$ 可测。对每个 $\omega$，序列 $g_n(X(\omega)) = Y_n(\omega)$ 收敛到 $Y(\omega)$，所以 $X(\omega) \in L$ 且 $g(X(\omega)) = Y(\omega)$。
:::

证明从未用到概率 $\mathbb{P}$，对取值于 $\mathbb{R}^n$ 的 $Y$ 也一样成立，逐个坐标来看（@exr:pspace-doob-dynkin-vector）。函数 $g$ 不唯一，因为它在 $X$ 的值域之外的值可以任意取。@exr:pspace-lean 在 Lean 中验证了该引理。

::: example ex:pspace-sum-max (一对数值决定了什么)
设 $X_1$ 和 $X_2$ 是两个骰子的点数，$S = X_1 + X_2$ 与 $M = \max(X_1, X_2)$ 同理。$M$ 是 $S$ 的函数吗？不是：当 $S = 7$ 时（例如 $(1, 6)$，此时 $M = 6$），而 $(3, 4)$ 时（例如 $M = 4$）。所以 $M$ 不是 $\sigma(S)$-可测的，由引理，不存在 $g$ 使 $M = g(S)$ 成立。无序对 $(X_1, X_2)$ 是 $(S, M)$ 的函数吗？是：$S - M$ 就是较小的点数。所以 $\sigma(S, M) = \sigma(\min(X_1, X_2), \max(X_1, X_2))$。这个 σ-代数有 $21$ 个单元，即无序的点数对。它比 $\sigma(X_1, X_2)$ 小，后者有 $36$ 个单元。
:::

::: pitfall pit:pspace-sigma-values (σ-代数只看单元，不看数值)
σ-代数 $\sigma(X)$ 只依赖单元 $\{ X = x \}$ 以及它们的分组方式，而不依赖具体数值。如果 $\varphi$ 是 $\mathbb{R}$ 的 Borel 双射，且逆映射也是 Borel 的，则 $\sigma(\varphi(X)) = \sigma(X)$。因此 $\sigma(X) = \sigma(X^3) = \sigma(e^X)$。而 $\sigma(X^2)$ 可能更小，因为 $X^2$ 把 $x$ 与 $-x$ 的单元合并了，正如 $|X|$ 在 @fig:pspace-partition 中的情形。不要把“$\sigma(Y) \subseteq \sigma(X)$”读作“$Y$ 比 $X$ 小”。它的意思是：$Y$ 是 $X$ 的函数。
:::

::: check chk:pspace-generated
1. 设 $X$ 为三次抛掷中出现正面的次数。$\sigma(X)$ 有多少个单元、多少个事件？
2. 在二进制数字的模型中，把事件 $\{ d_2 = 1 \}$ 写成 $\sigma(d_1, d_2)$ 的单元的并集。
3. 设$X$在$(-1, 1)$上服从均匀分布。$X$是$X^2$的函数吗？$X^2$是$X$的函数吗？
:::
