---
title: 半范数与局部凸空间
---

第12.1节中的函数$p_k$具有范数的所有性质，只差一条：非零向量也可能取值为$0$。

::: definition def:lcvx-seminorm (半范数)
复（或实）向量空间$X$上的一个**半范数**是一个函数$p : X \to [0, \infty)$，满足
$$ p(x + y) \le p(x) + p(y) \quad \text{and} \quad p(\lambda x) = |\lambda| \, p(x) \qquad (x, y \in X , \ \lambda \in \mathbb{C}) . $$
若对每个$x \ne 0$都存在$p \in \mathcal{P}$使得$p(x) \ne 0$，则称$X$上的半范数族$\mathcal{P}$是分离的。
:::

::: lean def:lcvx-seminorm
:::

第4.2节在复Hahn-Banach定理中介绍了半范数。每个半范数都满足$p(0) = 0$和$|p(x) - p(y)| \le p(x - y)$，它的核$\{ x : p(x) = 0 \}$是一个子空间。有限多个半范数的最大值仍是半范数。

## 一个半范数族的拓扑

设$\mathcal{P}$是$X$上的半范数族。对$x \in X$、有限个$p_1, \dots, p_k \in \mathcal{P}$和$r > 0$，令
$$ U(x; p_1, \dots, p_k; r) = \{ y \in X : \max_{i \le k} p_i(y - x) < r \} . $$ {#eq:lcvx-basic}
称$G \subseteq X$为开集，如果每个$x \in G$都有一个集合@eq:lcvx-basic包含于$G$中。两个集合@eq:lcvx-basic在$x$处包含第三个集合，取两个列表的并集和较小的半径。对@eq:lcvx-basic中的点$y$，总有一个$U(y; p_1, \dots, p_k; r - s)$包含它，其中$s = \max_i p_i(y - x)$。因此，开集构成一个拓扑，且集合@eq:lcvx-basic都是开集。

@fig:lcvx-seminorms展示了$\mathbb{R}^2$上的两个半范数。对$p_1(x) = |x_1|$而言，集合$p_1 < 1$是一条带状区域，因为$p_1$在$x_2$轴上等于零。对$p_2(x) = \frac12 (|x_1| + |x_2|)$而言它是正方形，对$\max(p_1, p_2)$而言它是六边形。

::: figure fig:lcvx-seminorms {fig=n7-lcvx-seminorms width=0.95}
左：满足$|x_1| < 1$的带状区域。中：满足$\frac12 (|x_1| + |x_2|) < 1$的正方形区域。右：同时满足两个不等式的集合。每个集合都是凸集，并且关于$0$对称。
:::

::: definition def:lcvx-locally-convex (局部凸空间)
**拓扑向量空间**是带有豪斯多夫拓扑的复（或实）向量空间，其中加法$X \times X \to X$和数乘$\mathbb{C} \times X \to X$（或$\mathbb{R} \times X \to X$）是连续的。**局部凸空间**是带有分离半范数族$\mathcal{P}$的复（或实）向量空间$X$，其拓扑是由$\mathcal{P}$生成的拓扑。
:::

::: lean def:lcvx-locally-convex
:::

局部凸空间是拓扑向量空间。对$x \ne y$，选取满足$p(x - y) > 0$的$p \in \mathcal{P}$。则取$r = \frac12 p(x - y)$时，$U(x; p; r)$和$U(y; p; r)$不相交。运算连续，因为
$$ p((x + y) - (x_0 + y_0)) \le p(x - x_0) + p(y - y_0) , $$
$$ p(\lambda x - \lambda_0 x_0) \le |\lambda - \lambda_0| \, \big( p(x_0) + p(x - x_0) \big) + |\lambda_0| \, p(x - x_0) . $$
序列$x_j \to x$当且仅当对每个$p \in \mathcal{P}$都有$p(x_j - x) \to 0$。每个集合@eq:lcvx-basic都是凸集，“局部凸”由此得名。

::: example ex:lcvx-spaces (局部凸空间)
1. 赋范空间，对应半范数族$\{ \lVert \cdot \rVert \}$。
2. $C(\mathbb{R})$，配备第12.1节中的半范数$p_k$。其拓扑是G1中的紧收敛拓扑。
3. $C^\infty[0, 1]$，配备第12.1节中的范数$q_k$。
4. 所有实数列构成的空间$\mathbb{R}^{\mathbb{N}}$，取实标量，并配备$p_n(x) = |x_n|$。一个序列收敛当且仅当每个坐标都收敛，所以这是积拓扑。
5. 对赋范空间$X$，半范数$x \mapsto |f(x)|$（其中$f \in X^*$）给出弱拓扑（@def:wtop-weak），$X^*$上的半范数$f \mapsto |f(x)|$给出弱*拓扑（@def:wtop-weak-star）。
:::

## 连续线性映射

::: proposition prop:lcvx-continuity (由半范数定义的连续性)
设$X$和$Y$是局部凸空间，分别带有半范数族$\mathcal{P}$和$\mathcal{Q}$，并设$T : X \to Y$是线性映射。以下条件等价：

1. $T$是连续的。
2. $T$在$0$处连续。
3. 对每一个$q \in \mathcal{Q}$，都存在一个常数$C$和有限个$p_1, \dots, p_k \in \mathcal{P}$，使得
$$ q(T x) \le C \max_{i \le k} p_i(x) \qquad (x \in X) . $$ {#eq:lcvx-bound}
:::

::: proof
第1条推出第2条。假设第2条成立，令$q \in \mathcal{Q}$。$\{ y : q(y) < 1 \}$的原像包含一个集合$U(0; p_1, \dots, p_k; r)$。令$m = \max_i p_i(x)$。若$m > 0$，则取$t = r/(2 m)$时的$t x$属于该集合，因此$q(T x) < 1/t = 2 m / r$。若$m = 0$，则对每个$t > 0$都有$q(T x) < 1/t$，因此$q(T x) = 0$。这就是@eq:lcvx-bound，其中$C = 2/r$。

假设第3条成立，设$U(T x; q_1, \dots, q_l; r)$为一个基本集。对$q_1, \dots, q_l$把界限@eq:lcvx-bound写成同一个常数$C > 0$和同一个列表$p_1, \dots, p_k$的形式。若$\max_i p_i(y - x) < r/C$，则对每个$j$都有$q_j(T y - T x) < r$。所以$T$在$x$处连续。
:::

::: lean prop:lcvx-continuity
:::

因此，$X$上的线性泛函$f$连续，当且仅当存在某个$C$和$p_i \in \mathcal{P}$使$|f(x)| \le C \max_{i \le k} p_i(x)$成立。同样的论证表明，$X$上的半范数$q$连续，当且仅当$q \le C \max_{i \le k} p_i$成立。$X$上的连续线性泛函组成对偶$X'$。

## Hahn-Banach定理

第4.6节的证明在一处用到了范数：开凸集内的球界定了它的闵可夫斯基泛函。基本集也能起到同样的作用。

::: theorem thm:lcvx-hahn-banach (局部凸空间中的Hahn-Banach定理)
设$X$是具有族$\mathcal{P}$的局部凸空间。

1. 设$M$是$X$的子空间，$g$是$M$上的线性泛函，且对$x \in M$有$|g(x)| \le C \max_{i \le k} p_i(x)$，其中$p_1, \dots, p_k \in \mathcal{P}$。则$g$有一个延拓$f \in X'$，在$X$上具有相同的界。
2. 设$A$是$X$的非空闭凸子集，且$x_0 \notin A$。则存在$f \in X'$使得$\sup_{x \in A} \operatorname{Re} f(x) < \operatorname{Re} f(x_0)$。
3. 对每个$x \ne 0$，都存在$f \in X'$使得$f(x) \ne 0$。
:::

::: proof
第1部分。函数$C \max_i p_i$是$X$上的半范数。由@thm:hahn-complex，$g$有线性延拓$f$，在$X$上满足$|f| \le C \max_i p_i$，且由@prop:lcvx-continuity得$f \in X'$。

第2部分。先设$V$是开凸集，满足$0 \in V$和$x_0 \notin V$。@lem:hahn-point-open的证明对作为实空间的$X$仍适用，只需两处修改。$V$包含一个基本集$U(0; p_1, \dots, p_k; r)$以代替球，因此它的闵可夫斯基泛函满足$p_V \le \max_i p_i / r$。另外，$V = \{ p_V < 1 \}$成立，因为$V$是开集。该证明中的实泛函$F$满足$F \le p_V$，所以$|F| \le \max_i p_i / r$，并且对$x \in V$有$F(x) < F(x_0)$。于是$f(x) = F(x) - i F(i x)$属于$X'$，且$\operatorname{Re} f = F$。

现在设$A$是闭集，并平移使$0 \in A$。存在$p_1, \dots, p_k$和$\eta > 0$使得$U(x_0; p_1, \dots, p_k; \eta) \cap A = \emptyset$。令$W = U(0; p_1, \dots, p_k; \eta)$。则$V = A + W$是开凸集，包含$0$而不包含$x_0$。第一步给出$f$，对$a \in A$和$w \in W$有$\operatorname{Re} f(a) + \operatorname{Re} f(w) < \operatorname{Re} f(x_0)$。由于$f \ne 0$且$W$是吸收集，所以$s = \sup_W \operatorname{Re} f > 0$，并且$\sup_A \operatorname{Re} f \le \operatorname{Re} f(x_0) - s$。

第3部分。选取$p \in \mathcal{P}$使$p(x) > 0$，并对$M = \mathbb{C} x$和$g(t x) = t \, p(x)$应用第1部分，其中$|g(t x)| = p(t x)$。
:::

::: lean thm:lcvx-hahn-banach
:::

## 一个没有连续范数的空间

::: corollary cor:lcvx-no-norm (一个没有连续范数的空间)
$\mathbb{R}^{\mathbb{N}}$上的任何范数对积拓扑都不连续。因此，没有范数能给出积拓扑。
:::

::: proof
设$\lVert \cdot \rVert$是连续范数。由@prop:lcvx-continuity后的注记，存在$C$和$N$使$\lVert x \rVert \le C \max_{n \le N} |x_n|$成立。单位向量$e_{N + 1}$满足$\max_{n \le N} |(e_{N + 1})_n| = 0$，因此$\lVert e_{N + 1} \rVert = 0$，这与范数的性质矛盾。能给出该拓扑的范数对该拓扑连续，所以没有范数能给出它。
:::

::: lean cor:lcvx-no-norm
:::

同样的论证适用于$C(\mathbb{R})$，取一个在$[-k, k]$上为零的非零$g$。空间$C^\infty[0, 1]$有连续范数，即$q_k$，但仍没有范数能给出它的拓扑（@exr:lcvx-smooth-no-norm）。

::: check chk:lcvx-seminorms
1. $p(x) = |x_1 - x_2|$是否是$\mathbb{R}^2$上的半范数？描述集合$p < 1$。
2. 在$C(\mathbb{R})$上，证明$T g(x) = g(2 x)$连续，并给出界限@eq:lcvx-bound。
3. 在$C(\mathbb{R})$上，泛函$g \mapsto \int_0^5 g(x) \, dx$连续吗？给出$C$和相应的半范数。
:::
