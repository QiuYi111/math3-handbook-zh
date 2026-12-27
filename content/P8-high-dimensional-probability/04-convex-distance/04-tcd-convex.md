---
title: 凸函数
---

设$K$是立方体$[0, 1]^n$中的凸集，设$x$是立方体中的一点。若$x$到$K$的欧几里得距离大，则凸距离也大，而凸距离可能大得多（@fig:tcd-convex）。

::: lemma lem:tcd-convex-set (到凸集的欧几里得距离) {lean="none: it uses the convex distance"}
设$K \subseteq [0, 1]^n$非空且凸，且设$x \in [0, 1]^n$。则$d(x, K) \le d_T(x, K)$成立，其中欧几里得距离为$d$。
:::

::: proof
设$v = \sum_j \lambda_j h(x, y_j)$是$V(x, K)$上的一个点，满足$y_j \in K$。点$z = \sum_j \lambda_j y_j$在$K$中。对于每个坐标$\lvert x_i - y_{j,i} \rvert \le \mathbf{1}_{x_i \ne y_{j,i}}$，因为两个数都在$[0, 1]$中。所以
$$ \lvert x_i - z_i \rvert \le \sum_j \lambda_j \lvert x_i - y_{j,i} \rvert \le \sum_j \lambda_j \mathbf{1}_{x_i \ne y_{j,i}} = v_i , $$
以及$d(x, K) \le \lvert x - z \rvert \le \lvert v \rvert$。对$v$取最小值（@prop:tcd-hull）。
:::

::: figure fig:tcd-convex {fig=p8-tcd-convex width=0.98 panels=2}
正方形中的凸集$K$与角点$x = (1, 1)$。左图：从$x$到$K$（线段）的欧几里得距离为$0.45$。右图：$K$中没有点的坐标为$1$，所以唯一的模式是$(1, 1)$，凸距离（箭头）为$\sqrt2$。
:::

::: theorem thm:tcd-convex (凸的利普希茨函数) {lean="none: rests on thm:tcd-talagrand"}
设$X_1, \ldots, X_n$是取值于$[0, 1]$的独立随机变量，设$f : [0, 1]^n \to \mathbb{R}$是凸函数，且关于欧几里得距离是$1$-利普希茨的，设$Mf$是$f(X)$的中位数。则对每个$t \ge 0$
$$ \mathbb{P}\big( \lvert f(X) - Mf \rvert \ge t \big) \le 4e^{-t^2/4} . $$ {#eq:tcd-convex}
:::

对$X_i$的分布没有假设。它们可以是离散的，也可以互不相同。

::: proof
设$a \in \mathbb{R}$和$t > 0$。令$A = \{ x : f(x) \le a \}$和$D = \{ x : f(x) \ge a + t \}$。我们证明
$$ \mathbb{P}\big( f(X) \le a \big) \, \mathbb{P}\big( f(X) \ge a + t \big) \le e^{-t^2/4} . $$ {#eq:tcd-two-levels}
当$A = \emptyset$时这是平凡的。设$A \ne \emptyset$。集合$A$是凸的，因为$f$是凸的，且两个集合都是闭集。对$x \in D$和$y \in A$，有$t \le f(x) - f(y) \le \lvert x - y \rvert$。因此由@lem:tcd-convex-set得$d_T(x, A) \ge d(x, A) \ge t$，再由@cor:tcd-borel得@eq:tcd-two-levels。

取$a = Mf$。第一个因子至少为$\frac12$，所以$\mathbb{P}(f(X) \ge Mf + t) \le 2e^{-t^2/4}$。再取$a = Mf - t$。第二个因子为$\mathbb{P}(f(X) \ge Mf) \ge \frac12$，所以$\mathbb{P}(f(X) \le Mf - t) \le 2e^{-t^2/4}$。两个界的和为@eq:tcd-convex。当$t = 0$时，该界大于$1$。
:::

若$X_i$的取值在长度为$\ell$的区间内，且$f$是凸函数、关于$L > 0$满足$L$-利普希茨条件，则同时缩放两者。此时界变为$4 \exp\big( -\frac{t^2}{4\ell^2L^2} \big)$。对随机符号，$\ell = 2$。@exr:tcd-mean把中位数替换为均值。

## 随机矩阵的范数

::: corollary cor:tcd-matrix-norm (具有有界元素的矩阵的范数) {lean="none: rests on thm:tcd-convex"}
设$R$为一个$m \times n$矩阵，其随机元素相互独立，均取自$[-1, 1]$，且$M$为其算子范数$\lVert R \rVert$的中位数。则对每个$t \ge 0$，
$$ \mathbb{P}\big( \big\lvert \lVert R \rVert - M \big\rvert \ge t \big) \le 4e^{-t^2/16} . $$ {#eq:tcd-matrix-norm}
:::

::: proof
由三角不等式，范数是$mn$个元素的凸函数。对于两个矩阵$R$和$R'$，有$\big\lvert \lVert R \rVert - \lVert R' \rVert \big\rvert \le \lVert R - R' \rVert$。这至多等于$R - R'$各元素平方和的平方根（@thm:norm-sigma），即欧氏距离。因此范数是$1$-利普希茨的，我们对$\ell = 2$和$L = 1$使用@thm:tcd-convex。
:::

该界既不包含$m$，也不包含$n$。范数本身会增长：对于随机符号，$\lVert R \rVert \ge \sqrt n$，因为每行长度为$\sqrt n$。

::: example ex:tcd-signs (开篇的例子)
对于$m = n = 200$和随机符号，当$t = 8.4$时，界@eq:tcd-matrix-norm低于$0.05$。@fig:tcd-norms中的标准差为$0.31$，因此这里的界远不紧。
:::

## 随机符号的向量和

设$v_1, \ldots, v_n$为赋范空间$E$中的向量，设$E^*$为有界线性泛函的空间。和$\sum \varepsilon_i v_i$的弱方差为
$$ \sigma^2 = \sup \Big\{ \sum_{i=1}^n \varphi(v_i)^2 : \varphi \in E^*, \ \lVert \varphi \rVert \le 1 \Big\} . $$ {#eq:tcd-weak-variance}
它是所有实变量$\varphi\big( \sum \varepsilon_i v_i \big)$满足$\lVert \varphi \rVert \le 1$时的方差的上确界。

::: corollary cor:tcd-banach (赋范空间中的随机和) {lean="none: rests on thm:tcd-convex"}
设$\varepsilon_1, \ldots, \varepsilon_n$为独立的随机符号，设$\sigma > 0$，且设$M$为$Z = \big\lVert \sum \varepsilon_i v_i \big\rVert$的中位数。则$\mathbb{P}(\lvert Z - M \rvert \ge t) \le 4e^{-t^2/(16\sigma^2)}$对每个$t \ge 0$成立。
:::

函数$x \mapsto \lVert \sum x_i v_i \rVert$是凸的，@exr:tcd-banach表明$\sigma$是它的最小利普希茨常数。对于随机符号矩阵，$v_i$是$mn$个矩阵，每个矩阵只有一个元素为$1$。此处$\sigma = 1$，因为范数是$1$-利普希茨的，且没有更小的常数：只有一个元素为$1$、其余元素为零的矩阵，其范数为$1$。但$M \ge \sqrt n$。

::: check chk:tcd-convex
1. 设$f$在$[0, 1]^n$上是凹的且为$1$-利普希茨。对$f$，@eq:tcd-convex成立吗？
2. 函数$f(x) = d(x, A)$在@sec:tcd-opening中是$1$-利普希茨的。为什么@thm:tcd-convex不适用？换成哪个集合代替$A$时它适用？
:::
