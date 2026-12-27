---
title: 锐利的割分
---

在直线上，我们也可以实现无重叠的频域划分。对于一个区间$I \subset \mathbb{R}$，令$S_I$为符号为$1_I$的算子。对于$I$，其端点为$a < b$，调制$M_a f(x) = e^{2\pi i a x} f(x)$和希尔伯特变换给出的结果与@eq:hht-modulation中相同。
$$ S_I = \frac i2 \big( M_a H M_{-a} - M_b H M_{-b} \big) . $$ {#eq:hlp-interval}
由@thm:hht-riesz，右边是$L^p(\mathbb{R})$上对$1 < p < \infty$的有界算子，它在那里定义了$S_I$。对一组区间，我们需要对整个列表统一的一个界。因子$M_a$既不改变$|f|$，也不改变$|Hf|$，所以所有区间都给出同一个算子$H$。

::: lemma lem:hlp-intervals (区间列表) {lean="none: new; Mathlib has no bound for the Hilbert transform on Lp"}
设 $1 < p < \infty$。存在 $C_p$，使得对所有有界区间 $I_1, \dots, I_N$ 和所有 $f_1, \dots, f_N \in L^p(\mathbb{R})$
$$ \Big\lVert \Big( \sum_{j=1}^N |S_{I_j} f_j|^2 \Big)^{1/2} \Big\rVert_p \le C_p \Big\lVert \Big( \sum_{j=1}^N |f_j|^2 \Big)^{1/2} \Big\rVert_p . $$ {#eq:hlp-intervals}
:::

::: proof
设$a_j < b_j$是$I_j$的端点。由@eq:hlp-interval，有$|S_{I_j} f_j| \le \frac12 |H M_{-a_j} f_j| + \frac12 |H M_{-b_j} f_j|$。对列表$(M_{-a_j} f_j)_j$应用@prop:hlp-marcinkiewicz-zygmund（取$T = H$），再对列表$(M_{-b_j} f_j)_j$也应用一次。两种情形下，@eq:hlp-marcinkiewicz-zygmund的右边都是@eq:hlp-intervals的右边。所以只需$C_p = \frac{B_p}{A_p} N_p$，其中使用$H$的范数$N_p$。
:::

::: theorem thm:hlp-sharp (锐利的分片) {lean="none: new; Mathlib has no bound for the Hilbert transform on Lp"}
设$1 < p < \infty$。对$j \in \mathbb{Z}$，令$D_j$为$L^p(\mathbb{R})$上符号为$1_{\{2^j \le |\xi| < 2^{j+1}\}}$的算子。存在$c_p, C_p > 0$，使得
$$ c_p \lVert f \rVert_p \le \Big\lVert \Big( \sum_{j \in \mathbb{Z}} |D_j f|^2 \Big)^{1/2} \Big\rVert_p \le C_p \lVert f \rVert_p \qquad (f \in L^p(\mathbb{R})) . $$ {#eq:hlp-sharp}
:::

算子$D_j$只看得到$\Delta_j f$和$\Delta_{j+1} f$，因此锐利的割分作用于一个大小已知的列表。

::: proof
*上界.* 当$2^j \le |\xi| < 2^{j+1}$时，由@eq:hlp-telescope，$\Delta_j$和$\Delta_{j+1}$的符号之和为$1$。所以对$f \in L^2 \cap L^p$，有$D_j f = D_j (\Delta_j f + \Delta_{j+1} f)$；对$f \in L^p$也成立，因为这些算子都在$L^p$上有界。算子$D_j$是两个区间对应的$S_I$之和。当$|j| \le J$时，由@lem:hlp-intervals得到
$$ \Big\lVert \Big( \sum_{|j| \le J} |D_j f|^2 \Big)^{1/2} \Big\rVert_p \le 2 C_p \Big\lVert \Big( \sum_{|j| \le J} |\Delta_j f + \Delta_{j+1} f|^2 \Big)^{1/2} \Big\rVert_p \le 4 C_p \lVert Sf \rVert_p , $$
右边由@thm:hlp-littlewood-paley控制。令$J \to \infty$。

*下界.* 设$D f$是@eq:hlp-sharp中的平方根。设$f \in L^2 \cap L^p$，并设$h$是简单函数，在一个有限测度集之外为$0$。各符号的支集互不相交，并且覆盖所有$\xi \ne 0$，所以由普朗歇尔定理得
$$ \int f \, \overline{h} \, dx = \sum_j \int D_j f \, \overline{D_j h} \, dx , \qquad \Big| \int f \, \overline{h} \, dx \Big| \le \int Df \, Dh \, dx \le \lVert Df \rVert_p \, C_{p'} \lVert h \rVert_{p'} . $$
由@lem:hip-converse得$\lVert f \rVert_p \le C_{p'} \lVert Df \rVert_p$。对$f \in L^p$，取$f_i \in L^2 \cap L^p$，满足在$L^p$中$f_i \to f$。则
$$ \lVert f_i \rVert_p \le C_{p'} \lVert Df_i \rVert_p \le C_{p'} \lVert Df \rVert_p + C_{p'} C_p \lVert f_i - f \rVert_p , $$
因为 $Df_i \le Df + D(f_i - f)$。对于 $i \to \infty$，该结论成立。
:::

当$p = 1$时，上界不成立；单个分片$D_0 f$的范数可以是无穷大（@exr:hlp-sharp-endpoint）。在$\mathbb{R}^n$中，当$n \ge 2$时，符号为$1_{\{1 \le |\xi| < 2\}}$的算子只在$p = 2$时于$L^p$上有界（第12章）。

::: remark rem:hlp-rubio (任意区间)
设$I_1, I_2, \dots$为任意一组互不相交的$\mathbb{R}$，且设$2 \le p < \infty$。Rubio de Francia 定理指出
$$ \Big\lVert \Big( \sum_j |S_{I_j} f|^2 \Big)^{1/2} \Big\rVert_p \le C_p \lVert f \rVert_p \qquad (f \in L^p(\mathbb{R})) $$ {#eq:hlp-rubio}
其中常数与区间无关 [@rubiodefrancia1985]。当$p = 2$时，这就是普朗歇尔定理。@exr:hlp-arbitrary-intervals对区间$[j, j + 1)$证明了它，并表明它对$1 < p < 2$不成立。
:::

::: check chk:hlp-sharp
1. 当$I = [a, \infty)$时，把$S_I$写成$H$的形式，并在符号上检验该公式。
2. 为什么@eq:hlp-rubio对$p = 2$一般没有下界？什么时候它有下界？
3. 在@thm:hlp-sharp的证明中，当各部分取符号$1_{[j, j+1)}$时，哪一步失效了？
:::
