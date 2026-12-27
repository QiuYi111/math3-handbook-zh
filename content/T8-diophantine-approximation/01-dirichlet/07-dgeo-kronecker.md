---
title: 克罗内克定理
---

现在设$\beta \in \mathbb{R}^n$为一个目标点。能否找到整数$q$，使得每个$q\alpha_i$都接近模$1$下的$\beta_i$？某种关系会阻止这种情况：如果$\alpha_2 = 2\alpha_1$，那么在模$1$下满足$\beta_2 \neq 2\beta_1$的点就无法达到。克罗内克定理说，关系是唯一的障碍。

::: theorem thm:dgeo-kronecker (克罗内克逼近定理) {lean="none: Mathlib has the theorem only for one number"}
设$\alpha \in \mathbb{R}^n$，并设$1, \alpha_1, \dots, \alpha_n$在$\mathbb{Q}$上线性无关。对每个$\beta \in \mathbb{R}^n$、每个$\varepsilon > 0$和每个$Q_0$，存在整数$q > Q_0$，使得对$i = 1, \dots, n$有$\lVert q\alpha_i - \beta_i \rVert < \varepsilon$。
:::

这是**克罗内克逼近定理**[@kronecker1884]。证明需要一个引理：如果存在$n$个线性无关的短格点向量，则空间中的每个点都接近某个格点。

::: lemma lem:dgeo-round (取整到格点) {lean="none: Mathlib has no successive minima of a lattice"}
设$K$为凸体，$\Lambda$为$\mathbb{R}^n$中的格。对每个$z \in \mathbb{R}^n$，存在$v \in \Lambda$满足$|z - v|_K \leq \frac12(\lambda_1 + \dots + \lambda_n) \leq \frac n2\lambda_n$。
:::

::: proof
设$v_1, \dots, v_n$取得最小值，并写$z = \sum t_iv_i$，其中$t_i$为实数。设$k_i$是最接近$t_i$的整数，并设$v = \sum k_iv_i$。由三角不等式得$|z - v|_K \leq \sum|t_i - k_i|\lambda_i \leq \frac12\sum\lambda_i$。
:::

证明的大纲：由于独立性，对偶格在长盒中没有短向量。因此，该格自身的最后一个最小值很小。然后，引理将一个格点置于$\mathbb{R}^{n+1}$所选点附近。

::: proof (@thm:dgeo-kronecker的)
设$N = n + 1$，$\Lambda$和$\Lambda^*$为@eq:dgeo-two-lattices的格。设$\eta = \frac\varepsilon2$。对$T \geq 1$，设$K_T$为盒子$|x_0| \leq T$，$|x_i| \leq \eta$，其中$i = 1, \dots, n$。

*第一步：$\lambda_1(K_T^*, \Lambda^*) \to \infty$对于$T \to \infty$.* 设$R > 0$。区域$RK_T^*$位于盒子$|y_0| \leq \frac RT$内，$|y_i| \leq \frac R\eta$。设$(r - a \cdot \alpha, a) \neq 0$为$\Lambda^*$中此盒子内的一个点。若$a = 0$，则$1 \leq |r| \leq \frac RT$，这与$T > R$矛盾。若$a \neq 0$，则$a$是有限多个向量之一。对每一个向量$\lVert a \cdot \alpha \rVert > 0$由线性无关性得出。设$\mu > 0$为这些数中的最小值。则$\mu \leq \frac RT$，这与$T > \frac R\mu$矛盾。因此，对所有足够大的$T$，这样的点不存在。

*步骤2.* 由@thm:dgeo-dual-minima，得$\lambda_N(K_T, \Lambda) \leq c(N)/\lambda_1(K_T^*, \Lambda^*)$。由步骤1可知其趋于$0$。选取$T > Q_0$，满足$\frac N2\lambda_N(K_T, \Lambda) \leq 1$。

*第3步.* 将@lem:dgeo-round应用于点$z = (2T, \beta)$。存在$q \in \mathbb{Z}$和$p \in \mathbb{Z}^n$，具有$(2T, \beta) - (q, q\alpha - p) \in K_T$。因此得$|2T - q| \leq T$，即得$q \geq T > Q_0$。且$|\beta - q\alpha + p|_\infty \leq \eta < \varepsilon$。
:::

证明在已知$\lVert a \cdot \alpha \rVert$的下界时，能给出$q$的一个上界。对于极坏逼近的$\alpha$，其结果是$q \leq C\varepsilon^{-n}$（@exr:dgeo-quantitative）。若没有这样的下界，则证明无法给出$q$的任何上界。还有两个著名的证明。一个表明单位圆上倍数的闭包是一个子群。另一个利用数$e^{2\pi i q(a \cdot \alpha)}$的和，说明倍数是均匀分布的。

::: example ex:dgeo-half (中间的目标)
设$\alpha = (\sqrt2, \sqrt3)$和$\beta = (\frac12, \frac12)$。数字$1, \sqrt2, \sqrt3$是独立的（@exr:dgeo-independent）。多重$q = 88$的误差较大$0.0795\ldots$，而$q = 752$具有$0.0114\ldots$。对于$q = 8970$来说是$0.00434\ldots$，因为$8970\sqrt2 = 12685.4956\ldots$和$8970\sqrt3 = 15536.4957\ldots$。
:::

## 关系中

::: corollary cor:dgeo-kronecker-relations (被接近的点) {lean="none: Mathlib has no Kronecker theorem for several numbers"}
设 $\alpha, \beta \in \mathbb{R}^n$。下列条件等价。

1. 对于每一个$\varepsilon > 0$，都存在一个整数$q \geq 1$，使得$\lVert q\alpha_i - \beta_i \rVert < \varepsilon$对所有$i$成立。
2. 对于每一个$a \in \mathbb{Z}^n$带有$a \cdot \alpha \in \mathbb{Z}$，我们有$a \cdot \beta \in \mathbb{Z}$。
:::

::: proof
从1到2。如果$a \cdot \alpha \in \mathbb{Z}$且$q\alpha - p$接近$\beta$，那么整数$a \cdot (q\alpha - p)$接近$a \cdot \beta$。所以$a \cdot \beta$是整数的极限，且它是一个整数。

*从2到1。* 设$A_0 = \{ a \in \mathbb{Z}^n : a \cdot \alpha \in \mathbb{Z} \}$。由A4，@prop:snf-stacked存在$\mathbb{Z}^n$的一个基$b_1, \dots, b_n$和整数$d_1, \dots, d_s \geq 1$，使得$d_1b_1, \dots, d_sb_s$是$A_0$的一个基。以$b_1, \dots, b_n$为行的矩阵$U$的行列式为$\pm1$，因此它将$\mathbb{Z}^n$映到自身。我们可以用$U\alpha$和$U\beta$替换$\alpha$和$\beta$。因此不妨假设$b_i$是第$i$个单位向量。现在$d_i\alpha_i \in \mathbb{Z}$且$d_i\beta_i \in \mathbb{Z}$（$i \leq s$）。数$1, \alpha_{s+1}, \dots, \alpha_n$在$\mathbb{Q}$上线性无关，因为一个线性关系会给出$A_0$中位于前$s$个单位向量张成的空间之外的元素。

*前$s$个坐标。* 设$\alpha' = (\alpha_1, \dots, \alpha_s)$和$\Gamma = \mathbb{Z}^s + \mathbb{Z}\alpha'$。这个格包含在由所有满足$d_ix_i \in \mathbb{Z}$（对所有$i$）的$x \in \mathbb{R}^s$构成的格$M$中。一个$a \in \mathbb{Z}^s$满足$a \cdot \alpha' \in \mathbb{Z}$，当且仅当对所有$i$，$d_i$都整除$a_i$。因此$\Gamma^* = M^*$。由@eq:dgeo-dual-lattice，$\Gamma$与$M$的余体积相同，所以$\Gamma = M$。因此$(\beta_1, \dots, \beta_s) \in \Gamma$，并且存在整数$q_0$，使得对所有$i \leq s$都有$q_0\alpha_i - \beta_i \in \mathbb{Z}$。

*其他坐标。* 设 $D = d_1 \cdots d_s$。数 $1, D\alpha_{s+1}, \dots, D\alpha_n$相互独立。由 @thm:dgeo-kronecker可知，存在一个整数 $k$，其值可以任意大，使得对所有 $i > s$都有 $\lVert kD\alpha_i - (\beta_i - q_0\alpha_i) \rVert < \varepsilon$。设 $q = q_0 + kD \geq 1$。对于 $i \leq s$，我们仍然有 $q\alpha_i - \beta_i \in \mathbb{Z}$，因为 $D\alpha_i \in \mathbb{Z}$。
:::

$(\sqrt2, 1 - \sqrt2)$的倍数在@fig:dgeo-kronecker中位于同一条线上。

::: figure fig:dgeo-kronecker {fig=t8-dgeo-kronecker width=0.98}
一个点模$1$的前$100$个倍数（大点）和前$700$个倍数（小点）。左图：$(\sqrt2, \sqrt3)$，没有关系。右图：$(\sqrt2, 1 - \sqrt2)$。在那里，坐标之和是整数。
:::

## 幂的首位数字

数$2^k$以数字$2026$开头，当且仅当$k\log_{10}2$的小数部分$x$是$\log_{10}2.026 \leq x < \log_{10}2.027$。数$\log_{10}2$是无理数。因此，由$n = 1$时的定理，这样的$k$有无穷多个。第一个是$2^{589} = 20261306\ldots$。对于数字$2027$，第一个是$2^{6997} = 20271209\ldots$。

::: pitfall pit:dgeo-digits (两个不独立的幂)
数$\log_{10}2$和$\log_{10}5$都是无理数，但它们的和是$1$。如果$2^k$以$2026$开头，那么$5^k$以$493$开头，因为$\frac{10}{2.027} = 4.933\ldots$和$\frac{10}{2.026} = 4.935\ldots$。对于$2^k$和$3^k$，不存在关系（@exr:dgeo-digits）。
:::

::: check chk:dgeo-kronecker
1. 对于哪些$\beta \in \mathbb{R}$，$\alpha = \frac34$的倍数在模$1$下接近$\beta$？
2. 设$\alpha = (\sqrt2, 2\sqrt2)$。哪些点$\beta$会被趋近？
3. 定理的证明在哪里用到了$1, \alpha_1, \dots, \alpha_n$的线性无关性，而不只是$\alpha_1, \dots, \alpha_n$的？
:::
