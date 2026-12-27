---
title: 一个集合上的随机矩阵
---

随机矩阵在多大程度上保持集合$T$中所有向量的长度？如果$m \times n$矩阵$A$的各行是各向同性的，那么$\mathbb{E} \lvert Ax \rvert^2 = m \lvert x \rvert^2$。因此我们研究以下过程
$$ R_x = \lvert Ax \rvert - \sqrt m \, \lvert x \rvert \qquad (x \in \mathbb{R}^n) . $$ {#eq:gnc-deviation-process}
它关于$x$既不是线性的，也不是中心化的。但它的增量是次高斯的，而这正是通用链式方法所需要的全部条件。该定理出自[@liaw2017]。

::: example ex:gnc-deviation (两组$\mathbb{R}^{100}$)
设$m = 400$，且设$A$的各元素独立服从标准高斯分布。在单位球面上，一个样本给出$\mathbb{E} \sup_x \lvert R_x \rvert \approx 9.9$，且$\mathbb{E} \sup_x \lvert \langle g, x \rangle \rvert = \mathbb{E} \lvert g \rvert = 9.98$。在集合$\{e_1, \ldots, e_n\}$上，两个均值分别为$1.9$和$2.7$。当元素服从$\pm 1$时，单位球面上的均值为$9.8$，坐标向量上的均值为$0$。
:::

@fig:gnc-deviation展示了该过程在一条曲线上、取两种行数时的情形。

::: figure fig:gnc-deviation {fig=p8-gnc-deviation width=1.0 panels=2}
过程$R_x$相对于角度$\theta$，在四个元素为$\pm 1$的随机矩阵下作用于圆$x = \cos(\theta) \, e_1 + \sin(\theta) \, e_2$。(a)$m = 20$行。(b)$m = 2{,}000$行。两幅子图中的曲线大小相同。它们在$\pi/2$的倍数处为$0$，因为此时$x$是一个坐标向量，至多相差一个符号。
:::

::: lemma lem:gnc-increments (偏差的增量) {lean="none: the sub-Gaussian norm is not in Mathlib"}
设 $A$ 是一个具有独立各向同性行 $A_1, \ldots, A_m$ 且对所有 $i$ 和 $x$ 满足 $\lVert \langle A_i, x \rangle \rVert_{\psi_2} \le K \lvert x \rvert$ 的 $m \times n$ 矩阵。则
$$ \lVert R_x - R_y \rVert_{\psi_2} \le 50 \, K^2 \, \lvert x - y \rvert \qquad (x, y \in \mathbb{R}^n) . $$ {#eq:gnc-increments}
:::

思路：对于两个单位向量，平方差 $\lvert Ax \rvert^2 - \lvert Ay \rvert^2$ 是一组均值为 $0$ 的独立变量之和，我们将其除以 $\lvert Ax \rvert + \lvert Ay \rvert$，其规模为 $\sqrt m$。

::: proof
由于对单位向量$x$有$\mathbb{E} \langle A_i, x \rangle^2 = 1$，由@prop:sgv-norm可得$K \ge 1$。由@thm:rvd-norm对独立变量$\langle A_i, x \rangle$成立，并由@thm:sgv-equivalence，得
$$ \mathbb{P}( \lvert R_x \rvert \ge t ) \le 2 \exp\Big( - \frac{t^2}{25 K^4} \Big) , \qquad \lVert R_x \rVert_{\psi_2} \le 5 \sqrt3 \, K^2 \qquad (\lvert x \rvert = 1) . $$ {#eq:gnc-one-vector}

*两个单位向量。* 设 $\lvert x \rvert = \lvert y \rvert = 1$, $\delta = \lvert x - y \rvert > 0$, $z = (x - y)/\delta$ 和 $v = x + y$。我们证明对每个 $s \ge 0$
$$ \mathbb{P}( \lvert R_x - R_y \rvert \ge s \delta ) \le 4 \exp\Big( - \frac{s^2}{400 K^4} \Big) . $$ {#eq:gnc-unit-tail}
首先令 $s \ge 2 \sqrt m$。由三角不等式得 $\lvert R_x - R_y \rvert = \big\lvert \lvert Ax \rvert - \lvert Ay \rvert \big\rvert \le \delta \lvert Az \rvert$。若 $\lvert Az \rvert \ge s$，则 $\lvert Az \rvert - \sqrt m \ge s/2$。由 @eq:gnc-one-vector可知，其概率至多为 $2 \exp(-s^2/(100 K^4))$。

现在设 $s < 2 \sqrt m$。由 @eq:gnc-one-vector可知，$\lvert Ax \rvert < \frac12 \sqrt m$的概率至多为 $2 \exp(-m/(100 K^4)) \le 2 \exp(-s^2/(400 K^4))$。若 $\lvert Ax \rvert \ge \frac12 \sqrt m$，则
$$ \lvert R_x - R_y \rvert = \frac{\big\lvert \lvert Ax \rvert^2 - \lvert Ay \rvert^2 \big\rvert}{\lvert Ax \rvert + \lvert Ay \rvert} \le \frac{2 \delta}{\sqrt m} \Big\lvert \sum_{i=1}^m \xi_i \Big\rvert , \qquad \xi_i = \langle A_i, z \rangle \langle A_i, v \rangle . $$
$\xi_i$是独立的，且$\mathbb{E} \xi_i = \langle z, v \rangle = ( \lvert x \rvert^2 - \lvert y \rvert^2 )/\delta = 0$。由于$\lvert v \rvert \le 2$，由@lem:sgv-product得$\lVert \xi_i \rVert_{\psi_1} \le 2K^2$。如果$\lvert R_x - R_y \rvert \ge s\delta$，则$\lvert \sum_i \xi_i \rvert \ge \frac12 s \sqrt m$。由@eq:sgv-bernstein-weights结合范数$2K^2$和权重$1$，这种情况的概率至多为
$$ 2 \exp\Big( - \min\Big( \frac{s^2 m / 4}{16 K^4 m} , \, \frac{s \sqrt m / 2}{4 K^2} \Big) \Big) \le 2 \exp\Big( - \frac{s^2}{64 K^4} \Big) , $$
因为$\sqrt m > s/2$且$K \ge 1$。这两个概率之和至多为@eq:gnc-unit-tail的右边。

对于$q \ge 0$，有$\min(1, 4e^{-q}) \le 2 e^{-q/2}$：数$4e^{-q}$是$2e^{-q/2}$的平方。所以由@eq:gnc-unit-tail可得尾概率$2 \exp(-s^2/(800 K^4))$，并由@thm:sgv-equivalence得
$$ \lVert R_x - R_y \rVert_{\psi_2} \le \sqrt{2400} \, K^2 \delta \le 49 \, K^2 \lvert x - y \rvert . $$ {#eq:gnc-unit-vectors}

*不同长度。* 若$y = 0$，则$R_y = 0$，且@eq:gnc-one-vector给出该结论，因为$R_{\lambda x} = \lambda R_x$对$\lambda \ge 0$成立。同理，我们现在可假设$1 = \lvert x \rvert \le \lvert y \rvert$。设$\hat y = y / \lvert y \rvert$和$\lambda = \lvert y \rvert - 1 \ge 0$。则$R_x - R_y = (R_x - R_{\hat y}) - \lambda R_{\hat y}$。展开平方可得$\lvert x - y \rvert^2 = \lambda^2 + \lvert y \rvert \, \lvert x - \hat y \rvert^2 \ge \lambda^2 + \lvert x - \hat y \rvert^2$。由@eq:gnc-unit-vectors、@eq:gnc-one-vector及柯西-施瓦茨不等式
$$ \lVert R_x - R_y \rVert_{\psi_2} \le 49 K^2 \lvert x - \hat y \rvert + 5 \sqrt3 \, K^2 \lambda \le \sqrt{49^2 + 75} \, K^2 \lvert x - y \rvert \le 50 K^2 \lvert x - y \rvert . $$
:::

::: theorem thm:gnc-deviation (矩阵偏差不等式) {lean="none: it rests on thm:gnc-majorizing"}
设$A$为@lem:gnc-increments中的矩阵，设$T \subseteq \mathbb{R}^n$有界且非空，设$g$为$\mathbb{R}^n$中的标准高斯向量。则
$$ \mathbb{E} \sup_{x \in T} \big\lvert \lvert Ax \rvert - \sqrt m \, \lvert x \rvert \big\rvert \le C K^2 \, \mathbb{E} \sup_{x \in T} \lvert \langle g, x \rangle \rvert . $$ {#eq:gnc-deviation}
这是**矩阵偏差不等式**。设$W$为右边的均值。对每个$u \ge 0$，除概率至多为$2e^{-u^2}$的情况外，
$$ \sup_{x \in T} \big\lvert \lvert Ax \rvert - \sqrt m \, \lvert x \rvert \big\rvert \le C K^2 \big( W + u \, r(T) \big) . $$ {#eq:gnc-deviation-tail}
此外 $\mathbb{E} \sup_{x \in T} \lvert R_x \rvert^2 \le C K^4 W^2$。
:::

::: proof
设$T_* = T \cup \{0\}$，距离为$d(x, y) = \lvert x - y \rvert$。$R$的路径连续，因此该过程是可分离的。由@lem:gnc-increments知，其增量具有常数$50 K^2$的亚高斯性质。由于$R_0 = 0$，有$\sup_{x \in T} \lvert R_x \rvert \le \sup_{x, y \in T_*} \lvert R_x - R_y \rvert$。

$\langle g, x \rangle$构成一个高斯过程，具有标准度量$\lvert x - y \rvert$。由@thm:gnc-majorizing
$$ c \, \gamma_2(T_*, d) \le \mathbb{E} \sup_{x \in T_*} \langle g, x \rangle \le \mathbb{E} \sup_{x \in T} \lvert \langle g, x \rangle \rvert = W . $$
所以@eq:gnc-upper-pairs得出第一个结论与$C = 350/c$。$T_*$的直径至多为$2 r(T)$。因此@cor:gnc-tail得出另外两个结论。
:::

右边是绝对值。这是必要的：一个点的集合$x$有$w(T) = 0$，但$R_x$不是$0$。一般地，$W \le 2 w(T) + \lvert x_0 \rvert$对每个$x_0 \in T$成立，因为$\sup_x \lvert \langle g, x - x_0 \rangle \rvert \le \sup_{x, y} \langle g, x - y \rangle$。

除概率至多$2e^{-u^2}$的情况外，@eq:gnc-deviation-tail对三个集合给出的结果与前面各章一致，仅相差常数。

- 对于$T = S^{n-1}$，$A$的所有奇异值均在$CK^2(\sqrt n + u)$的范围内接近$\sqrt m$。
- 对于$T = \{ (p - q)/\lvert p - q \rvert \}$，其中$p \ne q$有$N$个点，有$W \le C\sqrt{\log N}$。这给出亚高斯矩阵的@cor:cms-few-dimensions。
- 若$T \subseteq S^{n-1}$和$\sqrt m > CK^2(W + u)$，则无$x \in T$有$Ax = 0$（@exr:gnc-escape）。

## 协方差与有效秩

现在我们可以利用有效秩 $r(\Sigma) = \operatorname{tr} \Sigma / \lVert \Sigma \rVert$来证明第11.4节中的界限。集合 $T$是一个椭球。

::: theorem thm:gnc-effective-rank (有效秩的协方差) {lean="none: it rests on thm:gnc-deviation"}
设$X$是$\mathbb{R}^n$中的随机向量，满足$\Sigma = \mathbb{E} XX^{\mathsf T} \ne 0$且
$$ \lVert \langle X, x \rangle \rVert_{\psi_2} \le K \, \langle \Sigma x, x \rangle^{1/2} \qquad (x \in \mathbb{R}^n) , $$ {#eq:gnc-relative}
设$X_1, \ldots, X_N$为$X$和$\Sigma_N = \frac1N \sum_{i \le N} X_i X_i^{\mathsf T}$的独立副本。则
$$ \mathbb{E} \lVert \Sigma_N - \Sigma \rVert \le C K^4 \Big( \sqrt{\frac{r(\Sigma)}{N}} + \frac{r(\Sigma)}{N} \Big) \lVert \Sigma \rVert . $$ {#eq:gnc-effective-rank}
:::

::: proof
*各向同性行。* 设$p$为$\Sigma$的秩。写成$\Sigma = U \Lambda U^{\mathsf T}$，其中$\Lambda$是一个对角元素为正的$p \times p$对角矩阵，$U$是一个$n \times p$矩阵，满足$U^{\mathsf T} U = I$。对于$x \perp U\mathbb{R}^p$，有$\mathbb{E} \langle X, x \rangle^2 = 0$。所以 Almost：$X \in U \mathbb{R}^p$，且$X_i = U \Lambda^{1/2} Z_i$成立，其中$Z_i = \Lambda^{-1/2} U^{\mathsf T} X_i \in \mathbb{R}^p$。这里$\mathbb{E} Z_i Z_i^{\mathsf T} = I$。对于$z \in \mathbb{R}^p$，令$x = U \Lambda^{-1/2} z$。则$\langle Z_i, z \rangle = \langle X_i, x \rangle$且$\langle \Sigma x, x \rangle = \lvert z \rvert^2$。所以@eq:gnc-relative是@lem:gnc-increments对$N \times p$矩阵$A$的各行$Z_i$的条件。

*集合。* 对单位向量$x \in \mathbb{R}^n$令$z = \Lambda^{1/2} U^{\mathsf T} x$。则$\langle \Sigma_N x, x \rangle = \frac1N \lvert Az \rvert^2$且$\langle \Sigma x, x \rangle = \lvert z \rvert^2 \le \lVert \Sigma \rVert$。令$T$为这些$z$的集合，并令$D = \sup_{z \in T} \big\lvert \lvert Az \rvert - \sqrt N \lvert z \rvert \big\rvert$。由$\alpha^2 - \beta^2 = (\alpha - \beta)(\alpha - \beta + 2 \beta)$结合$\alpha = \lvert Az \rvert$与$\beta = \sqrt N \lvert z \rvert$得
$$ \lVert \Sigma_N - \Sigma \rVert = \sup_{\lvert x \rvert = 1} \big\lvert \langle (\Sigma_N - \Sigma) x, x \rangle \big\rvert \le \frac1N \big( D^2 + 2 \sqrt N \, \lVert \Sigma \rVert^{1/2} D \big) . $$

*宽度。* 写成$r = r(\Sigma)$，并设$g$为$\mathbb{R}^p$中的标准高斯向量。则$W = \mathbb{E} \lvert U \Lambda^{1/2} g \rvert \le ( \operatorname{tr} \Sigma )^{1/2} = ( r \, \lVert \Sigma \rVert )^{1/2}$。由@thm:gnc-deviation得$\mathbb{E} D^2 \le CK^4 r \lVert \Sigma \rVert$及$\mathbb{E} D \le C K^2 (r \lVert \Sigma \rVert)^{1/2}$。将此代入范数的界。两项至多分别为$CK^4 \frac rN \lVert \Sigma \rVert$和$CK^2 \sqrt{\frac rN} \, \lVert \Sigma \rVert$，且$K \ge 1$。
:::

::: check chk:gnc-deviation
1. @lem:gnc-increments 的证明中何时使用了 $x$ 和 $y$ 长度相同这一事实？
2. 将$\Sigma = I$代入@thm:gnc-effective-rank。$r(\Sigma)$是多少？需要多少个样本才能使误差至多为$\frac{1}{10}$？
:::
