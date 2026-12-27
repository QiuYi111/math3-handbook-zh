---
title: 球面、环面与贝蒂数
---

第9章已表明，$S^2$的面积形式是闭的，但不是恰当的，因为它的积分是$4\pi$。所以$H^2(S^2) \ne 0$。现在Mayer-Vietoris序列通过对维数的归纳，给出了每个球面的完整答案。

## 球面

::: theorem thm:drc-spheres (球面的上同调) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
设$n \ge 1$。则当$k = 0$或$k = n$时，$H^k(S^n) \cong \mathbb{R}$；对所有其他$k$，$H^k(S^n) = 0$。$S^n$的体积形式的类张成$H^n(S^n)$。
:::

::: proof
情形$n = 1$是@prop:drc-circle。设$n \ge 2$，并假设对$S^{n-1}$成立。设$U = S^n \setminus \{N\}$和$V = S^n \setminus \{S\}$，即去掉南北极的球面。立体投影是$U$与$V$到$\mathbb{R}^n$的微分同胚，且将$U \cap V$映射到$\mathbb{R}^n \setminus \{0\}$。因此，$U$和$V$在度数$0$和$0$处关于（@thm:drc-poincare-lemma）具有上同调$\mathbb{R}$，且由@eq:drc-punctured得$H^k(U \cap V) \cong H^k(S^{n-1})$。
1. 对$k \ge 1$，序列$H^k(U) \oplus H^k(V) \to H^k(U \cap V) \to H^{k+1}(S^n) \to H^{k+1}(U) \oplus H^{k+1}(V)$中的部分@eq:drc-mayer-vietoris两端都是$0$。所以$\delta \colon H^k(S^{n-1}) \cong H^{k+1}(S^n)$。由归纳假设，这给出当$1 \le k \le n - 2$时$H^n(S^n) \cong \mathbb{R}$和$H^{k+1}(S^n) = 0$。
2. 在次数$0$处，序列为$0 \to H^0(S^n) \to \mathbb{R}^2 \to H^0(U \cap V) \to H^1(S^n) \to 0$。这里$U \cap V$连通，且$H^0(U \cap V) \cong \mathbb{R}$。映射$\beta^*(a, b) = b - a$是满射，所以$H^1(S^n) = 0$，且$H^0(S^n) \cong \mathbb{R}$。
3. 在次数高于$n$时，所有群都是$0$。体积形式的积分是正的，所以它不是恰当的（@prop:stk-exact-zero），它的类张成直线$H^n(S^n)$。
:::

@fig:drc-staircase画出了情形$n = 2$。由此立刻得到两个推论。第一，当$n \ge 2$时，由@eq:drc-punctured有$H^{n-1}(\mathbb{R}^n \setminus \{0\}) \cong \mathbb{R}$。第二，若$m \ne n$，则球面$S^m$和$S^n$不同伦等价，因为它们的de Rham上同调群不同。由@eq:drc-punctured，$\mathbb{R}^m \setminus \{0\}$和$\mathbb{R}^n \setminus \{0\}$也是如此。微分同胚的导数已经表明$\mathbb{R}^m$和$\mathbb{R}^n$不微分同胚，但同伦等价是更弱的关系。

## 环面

环面$T^2 = S^1 \times S^1$有角度坐标$\theta$和$\varphi$，它们只在相差$2\pi$的整数倍的意义下确定。形式$d\theta$和$d\varphi$是$T^2$上的闭$1$形式，$d\theta \wedge d\varphi$是$2$形式。设$a$为回路$t \mapsto (t, 0)$，$b$为回路$t \mapsto (0, t)$，其中$t \in [0, 2\pi]$；这是@fig:drc-opening中的两个回路。

::: proposition prop:drc-torus (环面) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
$H^0(T^2) \cong \mathbb{R}$。$H^1(T^2) \cong \mathbb{R}^2$，以$[d\theta], [d\varphi]$为基，闭$1$形式$\omega$的类是$\frac{1}{2\pi} \big( \int_a \omega \big) [d\theta] + \frac{1}{2\pi} \big( \int_b \omega \big) [d\varphi]$。$H^2(T^2) \cong \mathbb{R}$，由$[d\theta \wedge d\varphi]$张成。
:::

::: proof
1. 环面连通。设$\omega$是闭$1$形式，并设$\omega' = \omega - \frac{1}{2\pi} (\int_a \omega) d\theta - \frac{1}{2\pi} (\int_b \omega) d\varphi$。则$\omega'$是闭的，且$\int_a \omega' = \int_b \omega' = 0$。设$P \colon \mathbb{R}^2 \to T^2$是角度上的覆盖$P(s, t) = (s, t)$。由@thm:drc-poincare-lemma，$P^*\omega' = df$，其中$f$是$\mathbb{R}^2$上的函数，并且$f(s, t) = \int_\gamma \omega'$，其中$\gamma$是从$(0, 0)$到$(s, t)$的路径，依据@eq:drc-ray-primitive。
2. 函数$g(s, t) = f(s + 2\pi, t) - f(s, t)$满足$dg = 0$，所以它是常数。它在$(0, 0)$处的值是$\int_a \omega' = 0$。同样，$f(s, t + 2\pi) = f(s, t)$。所以$f$是$T^2$上函数$\bar{f}$的拉回，且$P^*(d\bar{f}) = P^*\omega'$。因为$P$是局部微分同胚，所以$d\bar{f} = \omega'$。这就证明了$[\omega]$的公式，因此$[d\theta]$和$[d\varphi]$张成$H^1(T^2)$。
3. 它们线性无关，因为$\int_a d\theta = 2\pi$、$\int_b d\theta = 0$、$\int_a d\varphi = 0$、$\int_b d\varphi = 2\pi$，而且闭形式沿回路的积分只取决于它的类。
4. 对于$H^2$，沿圆周$\theta = 0$和$\theta = \pi$剪开环面。设$U$和$V$分别为去掉第一个圆周和第二个圆周后的环面。它们各自都是柱面$(\text{interval}) \times S^1$，同伦等价于$S^1$，而$U \cap V$是两个这样的柱面。@eq:drc-mayer-vietoris的末端写作$H^1(U) \oplus H^1(V) \to H^1(U \cap V) \to H^2(T^2) \to 0$，即$\mathbb{R}^2 \to \mathbb{R}^2 \to H^2(T^2) \to 0$。每个$H^1$都由$d\varphi$的类张成，第一个映射$(a, b) \mapsto (b - a, b - a)$的秩为$1$。所以$H^2(T^2) \cong \mathbb{R}$。形式$d\theta \wedge d\varphi$的积分是$4\pi^2 \ne 0$，因此它的类张成这个空间。
:::

这里的环结构@eq:drc-wedge清楚可见：$[d\theta] \wedge [d\varphi]$张成$H^2(T^2)$，而$[d\theta] \wedge [d\theta] = 0$。@exr:drc-torus-mv用同一个覆盖算出$H^1(T^2)$。

一般来说，乘积情形也有同样的规律。如果$M$和$N$有有限好覆盖（@def:drc-good-cover，定义在@sec:drc-de-rham-theorem中），那么有Künneth公式
$$ H^k(M \times N) \cong \bigoplus_{i + j = k} H^i(M) \otimes H^j(N) $$ {#eq:drc-kunneth}
成立。其中$[\omega] \otimes [\eta] \mapsto [\pi_M^*\omega \wedge \pi_N^*\eta]$。这里我们不证明，见[@bott1982，第5节]。对环面$T^n = (S^1)^n$，它给出$\dim H^k(T^n) = \binom{n}{k}$，基为类$[d\theta^{i_1} \wedge \dots \wedge d\theta^{i_k}]$，其中$i_1 < \dots < i_k$。

## 贝蒂数

::: definition def:drc-betti-number (贝蒂数) {lean="none: the definition uses de Rham cohomology, which Mathlib does not have"}
设$M$是一个流形。如果$H^k(M)$是有限维的，**贝蒂数**$b_k(M) = \dim H^k(M)$。如果所有贝蒂数都有限，维数为$n$的流形$M$的**欧拉示性数**为
$$ \chi(M) = \sum_{k=0}^n (-1)^k b_k(M) . $$ {#eq:drc-euler-characteristic}
:::

目前已知：$b_0$计算连通分支的个数，$\chi(S^n) = 1 + (-1)^n$，而$\chi(T^2) = 1 - 2 + 1 = 0$。亏格为$g$的闭曲面$\Sigma_g$连通且可定向，@ex:drc-genus计算它的贝蒂数。

::: example ex:drc-genus (亏格为$g$的表面)
设$S$是紧致连通定向曲面，且$H^2(S) \cong \mathbb{R}$。设$D$是$S$中的开圆盘，$S^\circ$是$S$去掉$D$中一个较小的闭圆盘。则$S = S^\circ \cup D$，而$A = S^\circ \cap D$是圆环面，$H^1(A)$以$[\sigma]$为基，$\sigma = d\theta / 2\pi$。

1. 这三个集合都连通，所以在@eq:drc-mayer-vietoris中，第一个$\delta$是$0$。由于$H^1(D) = H^2(D) = H^2(A) = 0$，序列接着是$0 \to H^1(S) \to H^1(S^\circ) \to H^1(A) \xrightarrow{\delta} H^2(S) \to H^2(S^\circ) \to 0$。
2. 由@eq:drc-connecting可知，$\delta[\sigma]$是$d\rho \wedge \sigma$的类，其中$\rho$是半径的函数，在$A$上从$0$升到$1$。它的积分是$\pm 1$，所以$\delta \ne 0$（@prop:stk-exact-zero）。
3. 所以$\delta$是到$H^2(S)$上的同构。因此$H^1(S^\circ) \to H^1(A)$等于$0$，$H^1(S^\circ) \cong H^1(S)$，且$H^2(S^\circ) = 0$。

现在设$g \ge 1$。把$U = \Sigma_{g-1}^\circ$和$V = (T^2)^\circ$沿它们的圆环面粘合，使得$\Sigma_g = U \cup V$，$U \cap V = A$。同样，第一个$\delta$是$0$，序列为
$$ 0 \to H^1(\Sigma_g) \to H^1(U) \oplus H^1(V) \to H^1(A) \xrightarrow{\delta} H^2(\Sigma_g) \to H^2(U) \oplus H^2(V) . $$
对$\Sigma_{g-1}$应用第3步，并归纳假设$H^2 \cong \mathbb{R}$；对$T^2$（@prop:drc-torus）也应用第3步。于是第三个映射和最后一个群都是$0$。所以$b_1(\Sigma_g) = b_1(\Sigma_{g-1}) + 2$，且$H^2(\Sigma_g) \cong \mathbb{R}$。从$\Sigma_0 = S^2$（@thm:drc-spheres）开始归纳，得到$b_1(\Sigma_g) = 2g$，以及$b_2(\Sigma_g) = 1$和$\chi(\Sigma_g) = 2 - 2g$。
:::

这就是G3的值（@def:ggb-euler-characteristic）。@sec:drc-link-g3解释了两种定义为什么一致。@fig:drc-betti-table列出了本章计算的一部分贝蒂数。在紧致流形上，所有贝蒂数都有限（@sec:drc-de-rham-theorem）。

::: figure fig:drc-betti-table {fig=g4-drc-betti-table width=1.0}
六个紧致流形的贝蒂数$b_0, b_1, b_2, b_3$以条形图表示，每个图下方写着欧拉示性数：$S^1$，$S^2$，环面$T^2$，亏格为$2$的曲面$\Sigma_2$，射影平面$\mathbb{R}P^2$和$SO(3)$。群$SO(3)$同胚于$\mathbb{R}P^3$。可定向的流形，条形图关于中点对称，这正是庞加莱对偶所说的。$\mathbb{R}P^2$不可定向，它的条形图也不对称。
:::

::: check chk:drc-spheres-tori
1. 用@thm:drc-spheres求$\mathbb{R}^3$去掉原点后的de Rham群，以及闭球去掉球心后的de Rham群。
2. 用@eq:drc-kunneth求$\chi(T^3)$和$\chi(S^2 \times S^2)$。
3. 证明$\omega = \cos\theta \, d\theta + 3 \, d\varphi$在$T^2$上是闭形式，并在基$[d\theta], [d\varphi]$下写出它的类。
:::
