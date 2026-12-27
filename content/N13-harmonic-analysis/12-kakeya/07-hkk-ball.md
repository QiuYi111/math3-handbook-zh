---
title: 球不是乘数
---

## 问题

在一维中，把频率截取到区间上的算子在$L^p$上有界（$1 < p < \infty$）。在$\mathbb{R}^n$中，对半空间和多边形也有同样的结论（@prop:hml-polygon）。球是边数越来越多的一列多边形的极限。它的指示函数也是乘子吗？6.9 节中的数已经增大了。

::: theorem thm:hkk-fefferman (费弗曼) {lean="none: new; Mathlib has no multipliers on Lp"}
设$n \ge 2$，$1 \le p \le \infty$，并设$B$是$\mathbb{R}^n$中的单位球。函数$1_B$是$L^p$乘子，当且仅当$p = 2$。
:::

这是**球乘子定理**[@fefferman1971]。根据@prop:hml-rules中的规则4，它对每个球都成立。证明分三步。一个位于$\mathbb{R}^n$中的球给出一个圆盘。大圆盘在边界上每一点附近看起来都像半平面，因此对圆盘的界，给出对所有方向的半平面统一的界。这棵树表明，不存在这样的界。

## 从球到半平面

::: lemma lem:hkk-slices (乘子的切片) {lean="none: new; Mathlib has no multipliers on Lp"}
设$n \ge 2$，$1 < p < \infty$，$m \in \mathcal{M}_p(\mathbb{R}^n)$。设$m$是有界的Borel函数，对几乎每个$\xi' \in \mathbb{R}^{n-1}$，函数在$(\xi', 0)$处连续。则$m_0(\xi') = m(\xi', 0)$属于$\mathcal{M}_p(\mathbb{R}^{n-1})$，且有$\lVert m_0 \rVert_{\mathcal{M}_p} \le \lVert m \rVert_{\mathcal{M}_p}$。
:::

证明（@exr:hkk-slices）用函数$f(x') \varphi(\varepsilon x_n)$来检验$m$。这些函数的频率接近超平面$\xi_n = 0$。函数$1_B$在单位球面外连续，它的切片是$\mathbb{R}^{n-1}$中单位球的指示函数。因此，若$1_B$对某个$n \ge 3$是乘子，则圆盘对同一个$p$也是乘子。

对单位向量$v \in \mathbb{R}^2$，设$P_v$是符号为$1_{\{\xi \cdot v > 0\}}$的算子，即截到半平面的算子。

::: lemma lem:hkk-meyer (Meyer（迈耶）) {lean="none: new; Mathlib has no multipliers on Lp"}
设$1 < p < \infty$，并设$N$是$\mathcal{M}_p(\mathbb{R}^2)$中单位圆盘指示函数的范数。设$N < \infty$。则对所有单位向量$v_1, \dots, v_J$和所有$f_1, \dots, f_J \in L^2 \cap L^p$，
$$ \Big\lVert \Big( \sum_j |P_{v_j} f_j|^2 \Big)^{1/2} \Big\rVert_p \le C_p N \, \Big\lVert \Big( \sum_j |f_j|^2 \Big)^{1/2} \Big\rVert_p , $$ {#eq:hkk-meyer}
其中常数$C_p$不依赖于$J$、$v_j$和$f_j$。
:::

@fig:hkk-meyer说明了这一思路。半径为$r$、中心为$r v_j$的圆盘都与原点相切。当$r \to \infty$时，它们扩大为半平面。但这些圆盘是同一个圆盘的平移；而符号平移后，函数只会乘上模为$1$的波。

::: figure fig:hkk-meyer {fig=n13-hkk-meyer width=0.85}
左：半径为$r = 1$、$2$和$4$、中心为$r v$的圆盘，以及极限$\xi \cdot v > 0$。右：对五个向量$v_j$，这些圆盘都是围绕$0$的同一个圆盘（虚线）的平移。
:::

::: proof
设$S_r$是符号为$1_{\{|\xi| < r\}}$的算子。由@prop:hml-rules中的规则4，它在$L^p$上的范数为$N$。由@prop:hlp-marcinkiewicz-zygmund，取$C_p = \frac{B_p}{A_p}$，有
$$ \Big\lVert \Big( \sum_j |S_r g_j|^2 \Big)^{1/2} \Big\rVert_p \le C_p N \, \Big\lVert \Big( \sum_j |g_j|^2 \Big)^{1/2} \Big\rVert_p . $$
取$g_j(x) = e^{-2\pi i r v_j \cdot x} f_j(x)$。则$|g_j| = |f_j|$，而$e^{2\pi i r v_j \cdot x} S_r g_j$是变换为$\hat f_j$的函数截到圆盘$|\xi - r v_j| < r$上得到的函数。这个圆盘是集合$|\xi|^2 < 2r \, \xi \cdot v_j$。当$r \to \infty$时，它的指示函数在每个$\xi$处趋于$1_{\{\xi \cdot v_j > 0\}}$。因此由Plancherel定理和控制收敛定理，$e^{2\pi i r v_j \cdot x} S_r g_j \to P_{v_j} f_j$在$L^2$中成立。对序列$r_i \to \infty$，这对所有$j$几乎处处成立。于是$|S_{r_i} g_j| \to |P_{v_j} f_j|$，由Fatou引理得@eq:hkk-meyer。
:::

## 一个半平面作用于一个三角形

算子$P_v$只沿方向$v$作用。在每条与$v$平行的直线上，它是在@ex:hht-half-line上的投影$P = \frac12(I + iH)$。因此，在$f$的支集之外，它等于$f$沿该直线的希尔伯特变换的一半，相差因子$i$。

::: example ex:hkk-half-plane (下一个三角形)
设$T_j$是树中以$V_j$为顶点的细三角形，且$R_j$是它关于$V_j$的反射。设$u$是从底边中点指向$V_j$的向量，$v_j = \frac{u}{|u|}$；并设$h$是沿底边一半的向量。则
$$ T_j = \{ V_j - tu + sh : 0 \le t \le 1, \ |s| \le t \} , \qquad R_j = \{ V_j + \tau u + sh : 0 \le \tau \le 1, \ |s| \le \tau \} . $$ {#eq:hkk-coordinates}
设$f_j = 1_{R_j}$，且设$x = V_j - tu + sh$是$T_j$中的点，满足$t > 0$和$|s| \le \frac t2$。过$x$、方向为$u$的直线与$R_j$相交于满足$|s| \le \tau \le 1$的点。直线上的希尔伯特变换不依赖于长度单位，因此
$$ |P_{v_j} f_j(x)| = \frac{1}{2\pi} \int_{|s|}^1 \frac{d\tau}{\tau + t} = \frac{1}{2\pi} \log \frac{1 + t}{|s| + t} \ge \frac{1}{2\pi} \log \frac{1 + t}{\frac32 t} \ge \frac{1}{2\pi} \log \frac43 > 0.045 . $$ {#eq:hkk-half-plane}
满足$|s| \le \frac t2$的点占$T_j$面积的一半（@fig:hkk-half-plane）。
:::

::: figure fig:hkk-half-plane {fig=n13-hkk-half-plane width=0.9}
左：细三角形、它的反射$R$，以及满足$|s| \le \frac t2$的半个三角形（深色）。右：沿直线$s = 0$、方向$u$的$|P_v 1_R|$；顶点处的位置在$|u|$和$0$的单位下分别为0。在左侧的三角形中，它至少为$\frac{1}{2\pi} \log 2 = 0.110$。
:::

所以$P_{v_j}$将函数$1_{R_j}$的一个固定部分移动到$T_j$。集合$R_j$互不相交，但$T_j$在一个小集合内重叠。

## 证明

::: proof (@thm:hkk-fefferman的证明)
当$p = 2$时，每个有界函数都是乘子。设$1_B$是某个$p \ne 2$的$L^p$乘子。由@prop:hml-rules的规则2和规则3，它是$p'$的乘子，并且对所有介于$p$和$p'$之间的指数都是乘子。所以我们可以假设$2 < p < \infty$。把@lem:hkk-slices应用$n - 2$次，就可以假设$n = 2$。设$N$是这个$p$下的范数。

设$T$是面积为$1$的三角形，且$\varepsilon > 0$。由@thm:hkk-perron，存在$T$的一棵由$T_1, \dots, T_J$组成的树，其并集$E$的面积小于$\varepsilon$。设$R_j$、$v_j$和$f_j = 1_{R_j}$如@ex:hkk-half-plane中所述。面积$|T_j|$之和为$1$。因此@eq:hkk-half-plane给出
$$ \int_E \sum_j |P_{v_j} f_j|^2 \, dx \ge \sum_j \int_{T_j} |P_{v_j} f_j|^2 \, dx \ge \sum_j (0.045)^2 \, \tfrac12 |T_j| = c_0 > 0 . $$ {#eq:hkk-lower-sum}
这里$c_0 = 0.001$就够了。对上界，我们在$E$上使用指数为$\frac p2 > 1$的Hölder不等式，然后应用@lem:hkk-meyer：
$$ \int_E \sum_j |P_{v_j} f_j|^2 \, dx \le |E|^{1 - 2/p} \, \Big\lVert \Big( \sum_j |P_{v_j} f_j|^2 \Big)^{1/2} \Big\rVert_p^2 \le \varepsilon^{1 - 2/p} \, (C_p N)^2 \, \Big\lVert \Big( \sum_j 1_{R_j} \Big)^{1/2} \Big\rVert_p^2 . $$ {#eq:hkk-upper-sum}
由@lem:hkk-reach可知，$R_j$互不相交，因此最后的范数是$1$。故对每个$\varepsilon > 0$有$c_0 \le \varepsilon^{1 - 2/p} (C_p N)^2$。这在小的$\varepsilon$时不成立。
:::

证明用了三个事实：半平面把质量移到下一个三角形；方向很多；以及$p > 2$会惩罚集中在小集合上的情形。多边形只有有限个方向，所以对它没有矛盾。但当边数增加时，正多边形的范数必定无界增长。否则，@prop:hml-rules的规则5就会给出圆盘。

::: example ex:hkk-slow-growth (需要许多方向)
证明$p = 4$需要多少个半平面？设$A$是对一棵有$2^k$个细三角形的树，用其方向$v_j$时替换@eq:hkk-meyer中$C_p N$的最佳常数。@exr:hkk-best-ratio的树取$|T| = 1$时满足$|E| \le \frac{2}{k+2}$。取@eq:hkk-lower-sum和@eq:hkk-upper-sum，我们得到
$$ A \ge \sqrt{c_0} \, \Big( \frac{k+2}{2} \Big)^{\frac12 - \frac1p} , \qquad c_0 = \tfrac12 (0.045)^2 . $$ {#eq:hkk-slow-growth}
对$p = 4$，幂次为$\frac14$。一个半平面已经需要$A \ge 1$，而右侧只有在$k$大于约$1.95$百万时才大于$1$。所以常数无界增长，但下界只按方向个数的对数的幂增长。对接近$2$的$p$，幂次接近$0$；对$p = 2$，则没有增长。
:::

这个定理在傅里叶级数中有一个推论。对环面$\mathbb{T}^2$上的$f$，按正方形$|k_i| \le N$取的的部分和，在$1 < p < \infty$时于$L^p$中收敛到$f$。而按圆盘$|k| \le N$取的部分和，对所有$f \in L^p$都成立，当且仅当$p = 2$（@exr:hkk-partial-sums）。更光滑的截断有帮助。Bochner平均和Riesz平均在球内的符号为$(1 - |\xi|^2)^a$，而@thm:hrs-bochner-riesz给出了它们的界。

::: check chk:hkk-ball
1. 为什么正方形的情形与@prop:hml-polygon不矛盾，从而不与@thm:hkk-fefferman矛盾？
2. 证明在哪里用到$p > 2$？为什么$p < 2$的情形也随之解决？
3. 计算$|P_{v_j} f_j|$在$T_j$底边中点处的值。
4. 对某个$p \ne 2$，$1_{\{1 \le |\xi| < 2\}}$是$L^p$上的乘子吗？
:::
