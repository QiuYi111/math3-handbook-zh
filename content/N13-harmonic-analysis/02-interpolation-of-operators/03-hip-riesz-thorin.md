---
title: 里斯—托林定理
---

$\lVert Tf \rVert_q$的界就是对满足$\lVert h \rVert_{q'} \le 1$的数$\int (Tf) h \, d\nu$的界。由下一个引理，取简单函数$h$就足够了。

::: lemma lem:hip-converse (赫尔德不等式的逆) {lean="none: Mathlib has isGreatest_Lp for finite sums, but not this statement for measures"}
设$\nu$是$\sigma$-有限的，且$1 \le q \le \infty$。设$g$在$Y$上可测，并且在每个有限测度集上可积，再设对所有$h \in S(\nu)$都有$\big| \int g h \, d\nu \big| \le K \lVert h \rVert_{q'}$。则$\lVert g \rVert_q \le K$。
:::

::: proof
设$Y_1 \subseteq Y_2 \subseteq \cdots$为有限测度的集合，其并集为$Y$。一个有界可测函数$h$，在$Y_n$外恒为零，是vanish在那里的一组简单函数的均匀极限。因此，该有界性也适用于$h$。

设 $E_n = Y_n \cap \{ |g| \le n \}$ 和 $g_n = g 1_{E_n}$。写 $\operatorname{sgn} w = w / |w|$ 表示 $w \ne 0$ 和 $\operatorname{sgn} 0 = 0$ 时的符号函数。若 $q < \infty$，则取 $h = \overline{\operatorname{sgn} g_n} \, |g_n|^{q-1}$。于是 $\int g h = \lVert g_n \rVert_q^q$。若 $q > 1$，则 $\lVert h \rVert_{q'} = \lVert g_n \rVert_q^{q-1}$；若 $q = 1$，则 $\lVert h \rVert_\infty \le 1$。因此 $\lVert g_n \rVert_q \le K$，由单调收敛定理得 $\lVert g \rVert_q \le K$。

设 $q = \infty$。若 $\{ |g| > K \}$ 具有正测度，则存在 $\delta > 0$、$n$ 和集合 $B \subseteq E_n$，满足 $0 < \nu(B) < \infty$，且在 $B$ 上有 $|g| \ge K + \delta$。取 $h = \overline{\operatorname{sgn} g} \, 1_B$，就会得到 $\int g h \ge (K + \delta) \nu(B) = (K + \delta) \lVert h \rVert_1$，矛盾。
:::

::: theorem thm:hip-riesz-thorin (Riesz-Thorin 定理) {lean="none: new; Mathlib has the three lines theorem but no interpolation of operators"}
设$\nu$为$\sigma$-有限，且设$1 \le p_0, p_1, q_0, q_1 \le \infty$。设$T$是从复值函数空间$L^{p_0}(\mu) + L^{p_1}(\mu)$到$Y$上可测函数空间的线性映射，满足
$$ \lVert Tf \rVert_{q_0} \le M_0 \lVert f \rVert_{p_0} \quad (f \in L^{p_0}) , \qquad \lVert Tf \rVert_{q_1} \le M_1 \lVert f \rVert_{p_1} \quad (f \in L^{p_1}) . $$
设 $0 < \theta < 1$，且设 $p$ 和 $q$ 如 @eq:hip-theta 所述。则 $L^p(\mu) \subseteq L^{p_0}(\mu) + L^{p_1}(\mu)$，且
$$ \lVert Tf \rVert_q \le M_0^{1 - \theta} M_1^{\theta} \, \lVert f \rVert_p \qquad (f \in L^p(\mu)) . $$ {#eq:hip-riesz-thorin}
:::

证明让$f$沿一条解析路径移动。函数$|f|^{p/p_0}$属于$L^{p_0}$，而$|f|^{p/p_1}$属于$L^{p_1}$。因此，我们沿带状区域把$|f|$的指数从$\frac{p}{p_0}$变到$\frac{p}{p_1}$，并保持$f$的辐角不变。在一条垂直线上，只有$|f|^{P(z)}$的辐角发生变化。此处的标量必须是复数。

::: proof
*$p_0 = p_1$的情形。* 那么 $p = p_0$，且对 $f \in L^p$，$Tf$ 同时属于 $L^{q_0}$ 和 $L^{q_1}$。由 @eq:hip-log-convex，得 $\lVert Tf \rVert_q \le \lVert Tf \rVert_{q_0}^{1-\theta} \lVert Tf \rVert_{q_1}^{\theta}$，它不超过 @eq:hip-riesz-thorin 的右端。从现在起 $p_0 \ne p_1$，因此 $1 < p < \infty$。

*简单函数。* 设$f \in S(\mu)$，其中$\lVert f \rVert_p = 1$，且$h \in S(\nu)$，其中$\lVert h \rVert_{q'} = 1$。写出
$$ f = \sum_k |a_k| e^{i \alpha_k} 1_{A_k} , \qquad h = \sum_l |b_l| e^{i \beta_l} 1_{B_l} , $$
有限和，其中非零数为 $a_k, b_l$，集合 $A_k$ 两两不相交，集合 $B_l$ 也两两不相交，且都具有有限测度。对 $z \in S$，令
$$ P(z) = p \Big( \frac{1 - z}{p_0} + \frac{z}{p_1} \Big) , \qquad Q(z) = q' \Big( \frac{1 - z}{q_0'} + \frac{z}{q_1'} \Big) , $$
若 $q' = \infty$，则 $Q(z) = 1$。于是 $P(\theta) = Q(\theta) = 1$，因为 @eq:hip-theta 推出 $\frac{1}{q'}$ 也有同样的关系。设
$$ f_z = \sum_k |a_k|^{P(z)} e^{i \alpha_k} 1_{A_k} , \qquad h_z = \sum_l |b_l|^{Q(z)} e^{i \beta_l} 1_{B_l} , \qquad F(z) = \int_Y (T f_z) \, h_z \, d\nu . $$
因为$T$是线性的，
$$ F(z) = \sum_{k, l} |a_k|^{P(z)} |b_l|^{Q(z)} e^{i (\alpha_k + \beta_l)} \int_{B_l} T 1_{A_k} \, d\nu . $$
这些积分是有限的，因为$T 1_{A_k} \in L^{q_0}(\nu)$和$\nu(B_l) < \infty$。所以$F$是有限项之和，各项为$c \, e^{\lambda z}$，具有实数$\lambda$。它是整函数，在$S$上有界。

*两边的情况。* 设 $z = iy$。若 $p_0 < \infty$，则 $\operatorname{Re} P(iy) = \frac{p}{p_0}$，因此得 $|f_{iy}|^{p_0} = |f|^p$和$\lVert f_{iy} \rVert_{p_0} = 1$。若 $p_0 = \infty$，则 $\operatorname{Re} P(iy) = 0$，因此得 $|f_{iy}| \le 1$。同样地，$\lVert h_{iy} \rVert_{q_0'} \le 1$成立。（若 $q' = \infty$，则 $q_0 = q_1 = 1$和$h_z = h$。）霍尔德不等式及对 $T$的第一个上界给出 $|F(iy)| \le \lVert T f_{iy} \rVert_{q_0} \lVert h_{iy} \rVert_{q_0'} \le M_0$。在 $z = 1 + iy$处进行同样的计算得到 $|F(1 + iy)| \le M_1$。由 @thm:hip-three-lines知 $\big| \int_Y (Tf) h \, d\nu \big| = |F(\theta)| \le M_0^{1 - \theta} M_1^{\theta}$。这适用于所有范数为 $1$的 $h \in S(\nu)$，属于 $L^{q'}$，且 $Tf$在有限测度集上可积。因此 @lem:hip-converse给出 @eq:hip-riesz-thorin对 $f \in S(\mu)$成立。

*全体$L^p$。* 可设$p_0 < p < p_1$；否则交换两个端点，并把$\theta$换成$1 - \theta$。设$f \in L^p(\mu)$，令$E = \{ |f| > 1 \}$，并写成$f = g + h$，其中$g = f 1_E$，$h = f - g$。则$|g|^{p_0} \le |f|^p$；当$p_1 < \infty$时，$|h|^{p_1} \le |f|^p$；并且$|h| \le 1$。因此$g \in L^{p_0}$和$h \in L^{p_1}$，这就证明了包含关系。

选取简单函数 $s_n$，使 $|s_n| \le |f|$ 处处成立，且 $s_n \to f$；在 $|f| \le 1$ 的集合上，二者一致成立。由于 $s_n$ 是简单函数且属于 $L^p$，所以它也属于 $S(\mu)$。令 $g_n = s_n 1_E$ 和 $h_n = s_n - g_n$。则 $|g_n - g|^{p_0} \le 2^{p_0} |f|^p$，因此由控制收敛定理，$g_n \to g$ 在 $L^{p_0}$ 中成立。同理，$h_n \to h$ 在 $L^{p_1}$ 中成立；当 $p_1 = \infty$ 时，由一致收敛得到。因此 $T g_n \to T g$ 在 $L^{q_0}$ 中成立，$T h_n \to T h$ 在 $L^{q_1}$ 中成立。两种情形下都有子列几乎处处收敛，所以 $T s_n \to T f$ 沿该子列几乎处处成立。由 Fatou 引理（当 $q = \infty$ 时可直接得到），
$$ \lVert T f \rVert_q \le \liminf_n \lVert T s_n \rVert_q \le M_0^{1-\theta} M_1^{\theta} \liminf_n \lVert s_n \rVert_p \le M_0^{1-\theta} M_1^{\theta} \lVert f \rVert_p . $$
:::

根据**Riesz-Thorin 定理**，线性算子作用在$S(\mu)$上的类型图，若$\nu$是$\sigma$-有限的，则是凸集；在类型图上，范数的对数是凸函数。

::: remark rem:hip-extension (作用于简单函数的算子)
若$T$只在$S(\mu)$上有定义，且这两个界在该空间上成立，则证明给出@eq:hip-riesz-thorin，在$S(\mu)$上成立。当$p < \infty$时，该空间在$L^p(\mu)$中稠密，所以$T$恰有一个延拓，成为有界算子$L^p(\mu) \to L^q(\nu)$。另一个这样的延拓若定义在$L^r(\mu)$上且满足$r < \infty$，则二者在$L^p \cap L^r$上相同；这是因为$s_n$在最后一步的函数在两种范数下都收敛到$f$。
:::

## Hausdorff-Young 不等式

这里补上 N8 在@thm:plch-hausdorff-young处省略的证明。我们用$\mathcal{F} f = \hat f$表示 N8 中的变换。

::: corollary cor:hip-hausdorff-young (Hausdorff-Young 不等式) {lean="none: Mathlib has the transform on L1 and on L2, but not this inequality"}
设$1 \le p \le 2$和$f \in L^p(\mathbb{R}^n)$。则$\lVert \mathcal{F} f \rVert_{p'} \le \lVert f \rVert_p$。
:::

::: proof
变换$\mathcal{F}$在$L^1(\mathbb{R}^n) + L^2(\mathbb{R}^n)$上是线性的，具有$\lVert \mathcal{F} f \rVert_\infty \le \lVert f \rVert_1$和$\lVert \mathcal{F} f \rVert_2 = \lVert f \rVert_2$。对于$1 < p < 2$，我们应用@thm:hip-riesz-thorin，使用$p_0 = 1$、$q_0 = \infty$、$p_1 = q_1 = 2$、$M_0 = M_1 = 1$和$\theta = 2 - \frac2p$。然后得到$1 - \theta + \frac{\theta}{2} = \frac1p$和$\frac{\theta}{2} = 1 - \frac1p = \frac{1}{p'}$。
:::

同样的证明给出傅里叶级数的 $\lVert \hat f \rVert_{\ell^{p'}} \le \lVert f \rVert_{L^p(\mathbb{T})}$，且当 $f = 1$ 时取等号。在 $\mathbb{R}^n$ 上，常数 $1$ 不是最佳常数。

::: example ex:hip-gaussian (高斯分布)
设$f(x) = e^{-\pi |x|^2}$在$\mathbb{R}^n$上。则$\hat f = f$（@thm:ftr-gaussian），且$\lVert f \rVert_p = p^{-n/(2p)}$。所以
$$ \frac{\lVert \hat f \rVert_{p'}}{\lVert f \rVert_p} = \bigg( \frac{p^{1/p}}{(p')^{1/p'}} \bigg)^{n/2} . $$
当 $n = 1$ 时，这是 $p = \frac43$ 时的 $0.9367$，以及 $p = \frac32$ 时的 $0.9532$。开头的分块给出了 $p = \frac43$ 时的 $0.9036$。Beckner 证明上述比值就是 $\mathcal{F}$ 从 $L^p$ 到 $L^{p'}$ 的范数 [@beckner1975]；见 @exr:hip-beckner。
:::

## 只有实标量不够

设$T$将实值函数映射到实值函数，且已知其对实值函数的两个界限。对于$f = u + iv$，有$\lVert Tf \rVert_{q_j} \le \lVert Tu \rVert_{q_j} + \lVert Tv \rVert_{q_j} \le 2 M_j \lVert f \rVert_{p_j}$，因此该定理成立并带有额外因子$2$。需要一个额外因子。

::: example ex:hip-real-complex (大小为 2 的矩阵)
设 $A = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$，因此 $Ax = (x_1 + x_2, x_1 - x_2)$。

*从$\ell^\infty$到$\ell^1$。* 对实数$|x_1 + x_2| + |x_1 - x_2| = 2 \max(|x_1|, |x_2|)$。因此，在实标量下范数是$2$。在复标量下，向量$(1, i)$给出$2 |1 + i| = 2 \sqrt2$。这就是范数，因为$|x_1 + x_2| + |x_1 - x_2| \le \sqrt2 \, (|x_1 + x_2|^2 + |x_1 - x_2|^2)^{1/2} = 2 \, (|x_1|^2 + |x_2|^2)^{1/2}$。

*从$\ell^2$到$\ell^2$*，两种情形下都有$\lVert Ax \rVert_2 = \sqrt2 \, \lVert x \rVert_2$。*从$\ell^1$到$\ell^\infty$*，范数是$1$，即各项模的最大值。

*从$\ell^4$到$\ell^{4/3}$。* 这是前两个数的中点。用复标量时，定理给出界$(2 \sqrt2)^{1/2} (\sqrt2)^{1/2} = 2$，向量$(1, i)$达到它。用实标量时，定理会给出$2^{1/2} (\sqrt2)^{1/2} = 2^{3/4} = 1.6818$。现在令$\varphi = \frac{1 + \sqrt5}{2}$，$x = (\varphi, 1)$。则$Ax = (\varphi^2, \varphi^{-1})$。由于$\varphi^4 + 1 = 3 \varphi^2$，
$$ \lVert x \rVert_4^4 = 3 \varphi^2 , \qquad \lVert Ax \rVert_{4/3}^{4/3} = \varphi^{8/3} + \varphi^{-4/3} = \varphi^{-4/3} (\varphi^4 + 1) = 3 \varphi^{2/3} , $$
并且 $\lVert Ax \rVert_{4/3} / \lVert x \rVert_4 = 3^{3/4} \varphi^{1/2} / (3^{1/4} \varphi^{1/2}) = \sqrt3 = 1.7321$。它大于 $1.6818$，而且是实标量下的范数（见下面第三个问题）。
:::

@fig:hip-real-complex 在整个从 $\ell^\infty \to \ell^1$ 到 $\ell^2 \to \ell^2$ 的线段上位于两种范数之下。

::: figure fig:hip-real-complex {fig=n13-hip-real-complex width=0.75}
矩阵从 $\ell^p$ 到 $\ell^{p'}$ 的范数，作为 $0 \le \frac1p \le \frac12$ 的函数，取对数尺度。用复标量时，范数是 $2^{3/2 - 2/p}$，是一条直线。用实标量时，它位于自身弦的上方。在 $\frac1p = \frac14$ 处，三个值依次为 $2$、$\sqrt3$ 和 $2^{3/4}$。
:::

::: check chk:hip-riesz-thorin
1. 一个线性算子将 $L^1$ 映射到 $L^2$，范数至多为 $8$，并将 $L^3$ 映射到 $L^6$，范数至多为 $1$。对于 $\theta = \frac13$ 有什么界成立？
2. 证明中在哪一步使用了$T$的线性性质？
3. 证明矩阵 @ex:hip-real-complex 在实标量下从 $\ell^4$ 到 $\ell^{4/3}$ 的范数是 $\sqrt3$。
:::
