---
title: 两个基底的不确定性
---

尖峰和正弦是$\mathbb{C}^m$的两个标准正交基。Donoho–Stark 不等式（@thm:uncp-donoho-stark）说明：非零向量不可能在两个基下都稀疏。证明只用到这两个基的一个事实：每个尖峰与每个正弦的内积都很小。所以它对任何互相干性小的两个基都成立。

设$u_1, \dots, u_m$和$v_1, \dots, v_m$是$\mathbb{K}^m$的正交归一基，设$(U \ V)$是所有$2m$向量的字典。其相干性为$\mu = \max_{i,j} |\langle u_i, v_j \rangle|$。由于$\sum_j |\langle u_i, v_j \rangle|^2 = \lVert u_i \rVert^2 = 1$，其中一个$m$项至少为$\frac1m$。所以
$$ \frac{1}{\sqrt m} \le \mu \le 1 . $$ {#eq:sprs-two-bases-mu}

::: theorem thm:sprs-uncertainty (两个基底的不确定性) {lean="none: the uncertainty principle for two bases needs a Cauchy-Schwarz bound on the coefficients in both bases with the coherence, which has no short proof from Mathlib"}
设$y \in \mathbb{K}^m$，$y \ne 0$在基$(u_i)$下有$p$个非零系数，在基$(v_j)$下有$q$个非零系数。则
$$ p \, q \ge \frac{1}{\mu^2} \quad \text{and} \quad p + q \ge \frac2\mu . $$ {#eq:sprs-uncertainty}
因此$\operatorname{spark}(U \ V) \ge \frac2\mu$，且唯一的最稀疏表示的非零项少于$\frac1\mu$个。
:::

::: proof
设$\alpha_i = \langle u_i, y \rangle$，且$\beta_j = \langle v_j, y \rangle$，所以$y = \sum_j \beta_j v_j$。对每一个$i$，对$q$个非零项应用柯西-施瓦茨不等式，得
$$ |\alpha_i| = \Big| \sum_j \beta_j \langle u_i, v_j \rangle \Big| \le \mu \sum_j |\beta_j| \le \mu \sqrt q \, \Big( \sum_j |\beta_j|^2 \Big)^{1/2} = \mu \sqrt q \, \lVert y \rVert . $$ {#eq:sprs-uncertainty-step}
对满足$\alpha_i \ne 0$的$p$个指标，将其平方相加，结果得$\lVert y \rVert^2 \le p \, \mu^2 q \, \lVert y \rVert^2$，因此$pq \ge \mu^{-2}$。$p + q$的界由此可得（@exr:sprs-sum）。

现在设$(\alpha, \beta) \ne 0$属于$(U \ V)$的零空间，因此$U\alpha = -V\beta$。把该向量记为$y$。若$y = 0$，则因$U$和$V$的列向量线性无关，有$\alpha = 0$且$\beta = 0$。因此$y \ne 0$，由@eq:sprs-uncertainty得$\lVert \alpha \rVert_0 + \lVert \beta \rVert_0 \ge \frac2\mu$。这就是关于spark（线性相关的最小列数）的界，而@thm:sprs-uniqueness的第1部分给出最后的结论。
:::

对一般字典，@thm:sprs-uniqueness在$\frac12(1 + \frac1\mu)$以下保证唯一性。对两个基，这一界大约大一倍：在$\mathbb{R}^{64}$中取尖峰和余弦项，$\frac1\mu = 5.66$可允许$5$个非零项，而一般情形只允许$3$个。

::: example ex:sprs-comb (梳状向量在两个基中都是稀疏的)
取$\mathbb{C}^m$中的尖峰和正弦向量$w_k(n) = \frac{1}{\sqrt m} e^{2\pi i kn/m}$。所有乘积$\langle e_n, w_k \rangle$的大小都是$\frac{1}{\sqrt m}$，因此$\mu = \frac{1}{\sqrt m}$，这是@eq:sprs-two-bases-mu允许的最小值。于是@eq:sprs-uncertainty给出$pq \ge m$，这又是Donoho-Stark不等式。

设$m = 64$，再设$y$是一个梳状向量：它在$8$个位置取值为$y(n) = \frac{1}{\sqrt 8}$，其余位置取值为$8$和$0$。它的系数为
$$ \langle w_k, y \rangle = \frac{1}{8 \sqrt8} \sum_{l=0}^{7} e^{-2\pi i kl/8} , $$
若$8$整除$k$，该系数为$\frac{1}{\sqrt8}$，否则为$0$。因此这个梳状向量在两个基中的系数相同（@fig:sprs-comb）。这里$p = q = 8$，$pq = 64$，$p + q = 16 = \frac2\mu$。两个界都能取等。

这个梳状向量还有两个不同的表示，每个都有$8 = \frac1\mu$个非零项，一个用尖峰，一个用正弦向量。因此“少于$\frac1\mu$”这一条件不能放宽为“至多$\frac1\mu$”。
:::

::: figure fig:sprs-comb {fig=c6-sprs-comb width=0.95}
$\mathbb{C}^{64}$中一个有$8$个齿的梳状向量（左），以及它在正弦基下的系数（右）。
:::

这些梳状向量来自$\mathbb{Z}/m\mathbb{Z}$的子群；当$m$为素数时，除平凡子群外没有别的子群（@prop:uncp-subgroups）。

::: check chk:sprs-uncertainty
1. 当两个基共享一个向量时，@thm:sprs-uncertainty说明什么？
2. $\mathbb{C}^{100}$中的一个向量是$4$个正弦向量之和。它的样本至少有多少个非零？
3. 哪一步证明使用了$(v_j)$是正交归一的这一性质？
:::
