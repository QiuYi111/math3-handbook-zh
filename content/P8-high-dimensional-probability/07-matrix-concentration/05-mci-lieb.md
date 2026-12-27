---
title: 利布定理
---

要证明@eq:mci-wish，必须把$e^{X_1}$换成它的均值，同时其他项保持不变。写出$Y = e^{X_1}$，把其余部分合并为对称矩阵$H$。我们要得到$\mathbb{E} \operatorname{tr} e^{H + \log Y} \le \operatorname{tr} e^{H + \log \mathbb{E} Y}$。这就是函数$A \mapsto \operatorname{tr} e^{H + \log A}$的詹森不等式，因此需要该函数是凹函数。对于数，它是线性函数$e^H A$。对于矩阵，凹性是埃利奥特·利布的一个定理。

我们把该函数写成最大值。对正定矩阵$n \times n$$A$和$B$，设
$$ D(A \Vert B) = \operatorname{tr}\big( A \log A - A \log B - A + B \big) . $$ {#eq:mci-relative-entropy}
这是矩阵的相对熵。对于对角矩阵，若其对角元素是两个分布的概率，它就是第5章中的相对熵。

::: theorem thm:mci-joint-convexity (联合凸性) {lean="none: not in Mathlib"}
我们有$D(A \Vert B) \ge 0$，等号仅在$A = B$时成立。函数$D$在一对正定矩阵上是凸的。更一般地，设$(T, Y)$为取值为正定矩阵的随机对，其元素可积。则
$$ D(\mathbb{E} T \Vert \mathbb{E} Y) \le \mathbb{E} D(T \Vert Y) . $$ {#eq:mci-joint-convexity}
:::

思路是把$D$写成这样一些函数的最大值的积分：这些函数关于这一对矩阵是线性的。对于这样的函数，均值可以直接移入；而均值的最大值不超过最大值的均值。

::: proof
第一步：数字。对于$a, b > 0$
$$ a \log \frac ab - a + b = \int_0^\infty \frac{(a - b)^2}{b + sa} \cdot \frac{ds}{(1 + s)^2} . $$ {#eq:mci-scalar-entropy}
令$u = 1 + s$，$d = b - a$。则$b + sa = d + au$，且$\frac{d^2}{(d + au) u^2} = \frac{d}{u^2} - \frac au + \frac{a^2}{d + au}$。在$u \ge 1$上的积分为$d - a \big[ \log \frac{u}{d + au} \big]_1^\infty = d - a \log \frac ba$。

*第二步：矩阵。* 设$u_1, \ldots, u_n$为标准正交基，满足$A u_i = a_i u_i$，$v_1, \ldots, v_n$为另一个标准正交基，满足$B v_j = b_j v_j$。平方$\langle u_i, v_j \rangle^2$对$i$和对$j$求和都是$1$，且$\operatorname{tr}(A \log B) = \sum_{i,j} a_i \log(b_j) \langle u_i, v_j \rangle^2$。所以$D(A \Vert B) = \sum_{i,j} \langle u_i, v_j \rangle^2 \big( a_i \log \frac{a_i}{b_j} - a_i + b_j \big)$。由于$\langle u_i, (A - B) v_j \rangle = (a_i - b_j) \langle u_i, v_j \rangle$，第一步给出
$$ D(A \Vert B) = \int_0^\infty \sum_{i,j} \frac{\langle u_i, (A - B) v_j \rangle^2}{b_j + s a_i} \, \frac{ds}{(1 + s)^2} . $$ {#eq:mci-entropy-integral}
所以 $D(A \Vert B) \ge 0$。如果 $D(A \Vert B) = 0$，那么所有数 $\langle u_i, (A - B) v_j \rangle$ 都是 $0$，并且 $A = B$。

*第三步：最大值。* 对任意数$k$和$c > 0$，有$k^2/c = \max_y (2ky - cy^2)$。取实$n \times n$矩阵$R$，其坐标为$y_{ij} = \langle u_i, R v_j \rangle$。则$\sum_{i,j} a_i y_{ij}^2 = \operatorname{tr}(R^{\mathsf T} A R)$和$\sum_{i,j} b_j y_{ij}^2 = \operatorname{tr}(R B R^{\mathsf T})$。所以@eq:mci-entropy-integral中的和是
$$ q_s(A, B) = \max_R \, \ell_{s,R}(A, B) , \qquad \ell_{s,R}(A, B) = 2 \operatorname{tr}\big( R^{\mathsf T} (A - B) \big) - s \operatorname{tr}(R^{\mathsf T} A R) - \operatorname{tr}(R B R^{\mathsf T}) . $$
对于固定的$s$和$R$，函数$\ell_{s,R}$关于$(A, B)$是线性的。

*第4步：均值。* 矩阵$\mathbb{E} Y$是正定的，因为对$x \ne 0$有$\langle x, (\mathbb{E} Y) x \rangle = \mathbb{E} \langle x, Yx \rangle > 0$。对$\mathbb{E} T$也有同样的结论。由线性性，对每个$R$有$\ell_{s,R}(\mathbb{E} T, \mathbb{E} Y) = \mathbb{E} \, \ell_{s,R}(T, Y) \le \mathbb{E} \, q_s(T, Y)$。在左边对$R$取最大值，再对$s$积分。所有函数都至少为$0$，因此由单调收敛定理（@thm:fub-tonelli）得到@eq:mci-joint-convexity。函数$q_s(T, Y)$关于$s$和结果一起可测，因为对元素为有理数的$R$取上确界得到相同的值。取两个值的随机对，概率分别为$\theta$和$1 - \theta$，就得到凸性。
:::

::: lemma lem:mci-variational (变分公式) {lean="none: not in Mathlib"}
设$H$对称，且$A$正定。则
$$ \operatorname{tr} e^{H + \log A} = \max_T \big( \operatorname{tr}(TH) + \operatorname{tr} A - D(T \Vert A) \big) , $$ {#eq:mci-variational}
其中$T$取遍正定矩阵。最大值在$T = e^{H + \log A}$处取到，且不在其他$T$处取到。
:::

这是矩阵的@thm:lsi-variational，它由$D \ge 0$（@exr:mci-variational）推出。

::: theorem thm:mci-lieb (利布凹性定理) {lean="none: not in Mathlib"}
设$H$为对称$n \times n$矩阵。函数$f(A) = \operatorname{tr} e^{H + \log A}$在正定$n \times n$矩阵上是凹的。对于元素可积的随机正定矩阵$Y$，
$$ \mathbb{E} \operatorname{tr} e^{H + \log Y} \le \operatorname{tr} e^{H + \log \mathbb{E} Y} . $$ {#eq:mci-lieb}
:::

这就是我们需要的**利布凹性定理**的形式。

::: proof
和@thm:mci-joint-convexity的证明一样，$\mathbb{E} Y$是正定的。设$T = e^{H + \log Y}$是$A = Y$在@eq:mci-variational中取最大值时的点。由矩阵情形的@eq:mci-log-integral和控制收敛定理（@thm:mct-dominated），对数在正定矩阵上是连续的，所以$T$是随机矩阵。由@thm:mci-golden-thompson和@eq:mci-trace-norm得$\operatorname{tr} T \le \operatorname{tr}(e^H Y) \le \lVert e^H \rVert \operatorname{tr} Y$。所以$T$的元素可积，且
$$ \mathbb{E} f(Y) = \operatorname{tr}\big( (\mathbb{E} T) H \big) + \operatorname{tr} \mathbb{E} Y - \mathbb{E} D(T \Vert Y) \le \operatorname{tr}\big( (\mathbb{E} T) H \big) + \operatorname{tr} \mathbb{E} Y - D(\mathbb{E} T \Vert \mathbb{E} Y) \le f(\mathbb{E} Y) . $$
第一个不等式是@thm:mci-joint-convexity。第二个不等式是@eq:mci-variational，取$A = \mathbb{E} Y$，其中$\mathbb{E} T$是最大值中的一个矩阵。取两个值的矩阵$Y$给出凹性。
:::

@fig:mci-lieb展示了$f$在矩阵线段上的情形。

::: figure fig:mci-lieb {fig=p8-mci-lieb width=0.85}
图中实线是$f$在@thm:mci-lieb的$(1 - s) A_0 + s A_1$上的函数，虚线是其弦。这里$A_0 = \operatorname{diag}(4, \frac1{10})$，$A_1 = \operatorname{diag}(\frac1{10}, 4)$，$H$的行分别为$(0, 1)$和$(1, 0)$。纵轴从$4$开始。
:::

::: theorem thm:mci-master (主不等式) {lean="none: rests on Lieb's concavity theorem"}
设$X_1, \ldots, X_N$为独立的随机对称$n \times n$矩阵，且每个$e^{X_i}$的元素可积。则
$$ \mathbb{E} \operatorname{tr} \exp\Big( \sum_{i=1}^N X_i \Big) \le \operatorname{tr} \exp\Big( \sum_{i=1}^N \log \mathbb{E} e^{X_i} \Big) . $$ {#eq:mci-master}
:::

::: proof
令$L_i = \log \mathbb{E} e^{X_i}$，$H_k = \sum_{i < k} X_i + \sum_{i > k} L_i$。矩阵$H_k$和$X_k$相互独立。固定$H_k$的值，先对$X_k$取均值。托内利定理保证这可以做到。然后由@eq:mci-lieb，取$H = H_k$和$Y = e^{X_k}$，得到
$$ \mathbb{E} \operatorname{tr} e^{H_k + X_k} \le \mathbb{E} \operatorname{tr} e^{H_k + L_k} . $$
当$k = N$时，左边就是@eq:mci-master的左边。由于$H_k + L_k = H_{k-1} + X_{k-1}$，我们继续处理$k - 1$。做完第$k = 1$步后，不再有随机矩阵。
:::

这里各项没有界，而且同一个$X_i$内的元素可以以任意方式相互依赖。取@prop:mci-laplace，对任意$\lambda > 0$，只要$e^{\lambda X_i}$可积，定理给出
$$ \mathbb{P}\Big( \lambda_{\max}\Big( \sum_i X_i \Big) \ge t \Big) \le e^{-\lambda t} \operatorname{tr} \exp\Big( \sum_i \log \mathbb{E} e^{\lambda X_i} \Big) . $$ {#eq:mci-master-tail}

::: check chk:mci-lieb
1. 计算$n = 1$时的$D(A \Vert B)$，并在@eq:mci-variational处验证。
2. $f$在@thm:mci-lieb中对于$H = 0$是什么？
3. $A \mapsto \operatorname{tr} e^{H + A}$在对称矩阵上是凹的吗？取$n = 1$。
:::
