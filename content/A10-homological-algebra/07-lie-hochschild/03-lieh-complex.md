---
title: Chevalley-Eilenberg复形
---

## 不变量及其导出函子

设$\mathfrak{g}$为有限维的李代数$n$，设$M$为$\mathfrak{g}$-模。$M$的不变量是
$$ M^{\mathfrak{g}} = \{m \in M : xm = 0 \text{ for all } x \in \mathfrak{g}\} = \operatorname{Hom}_{U(\mathfrak{g})}(k, M) . $$ {#eq:lieh-invariants}
函子$M \mapsto M^{\mathfrak{g}}$是左精确的。

::: definition def:lieh-cohomology (李代数上同调) {lean="none: Mathlib has the Chevalley Eilenberg cochains in low degrees, but not Lie algebra cohomology in all degrees as Ext"}
**李代数上同调** 为 $\mathfrak{g}$ 以 $M$ 为值的是 $H^q(\mathfrak{g}, M) = \operatorname{Ext}^q_{U(\mathfrak{g})}(k, M)$ 对于 $q \geq 0$，即不变量的右导函子。
:::

要计算它，我们需要$k$在$U = U(\mathfrak{g})$上的投射解析。如果$\mathfrak{g}$是阿贝尔群，且具有基$x_1, \dots, x_n$，则$U = k[x_1, \dots, x_n]$，且Koszul复形$U \otimes \Lambda^\bullet(\mathfrak{g})$是一个自由解析（@thm:exto-koszul-regular）。对于一般的$\mathfrak{g}$，只需一个修正。设$V_q = U \otimes_k \Lambda^q(\mathfrak{g})$且
$$ \begin{aligned} d(u \otimes x_1 \wedge \dots \wedge x_q) = {} & \sum_{i} (-1)^{i+1} ux_i \otimes x_1 \wedge \dots \widehat{x_i} \dots \wedge x_q \\ & + \sum_{i<j} (-1)^{i+j} u \otimes [x_i, x_j] \wedge x_1 \wedge \dots \widehat{x_i} \dots \widehat{x_j} \dots \wedge x_q . \end{aligned} $$ {#eq:lieh-ce-d}
帽子表示该因子被省略。如果两个相邻项$x_i$和$x_{i+1}$相等，则右边的项为$0$或成对抵消，因此$d$在$\Lambda^q(\mathfrak{g})$上是良定义的。它是左$U$-模上的同态。@fig:lieh-complex展示了$n = 3$的项。

::: figure fig:lieh-complex {fig=a10-lieh-complex width=0.95}
兰兰所研究的李代数的基为$x, y, z$。每条箭头将外积中的一个因子移出，并放入$U$。虚线箭头是通过括号$[x, y] = z$进行的修正。其他括号为$0$。
:::

::: lemma lem:lieh-homotopy (两个算子) {lean="none: the statement uses Lie algebra cohomology as Ext over the enveloping algebra, which Mathlib does not have"}
对于$y \in \mathfrak{g}$，设$e_y(u \otimes \omega) = u \otimes y \wedge \omega$和$L_y(u \otimes \omega) = uy \otimes \omega - u \otimes \operatorname{ad}_y\omega$，其中$\operatorname{ad}_y(x_1 \wedge \dots \wedge x_q) = \sum_j x_1 \wedge \dots \wedge [y, x_j] \wedge \dots \wedge x_q$。则
$$ de_y + e_yd = L_y, \qquad dL_y = L_yd, \qquad d^2 = 0 . $$ {#eq:lieh-cartan}
:::

::: proof
在$d(u \otimes y \wedge \omega)$中，因子$y$排在最前。将它移至$U$的项是$uy \otimes \omega$。带有括号$[y, x_j]$的项符号为$(-1)^{1 + (j+1)} = (-1)^j$，它们相加得$-u \otimes \operatorname{ad}_y\omega$。其余各项中$y$保持不变，且每个指数比$d(u \otimes \omega)$大一。第一个和式的符号发生改变，但$(-1)^{i+j}$没有变化。在这些最后的项中，$[x_i, x_j]$位于$y$之前，将$y$移到前面得到$-1$，因此它们相加为$-e_yd(u \otimes \omega)$。这就是第一个方程。

直接计算，结合雅可比恒等式可得
$$ L_ye_z - e_zL_y = -e_{[y,z]}, \qquad L_yL_z - L_zL_y = -L_{[y,z]} . $$ {#eq:lieh-operators}
放入 $D = dL_y - L_yd$。它在 $0$ 上 $V_0$。由第一个方程和 @eq:lieh-operators
$$ \begin{aligned} De_z &= d(e_zL_y - e_{[y,z]}) - L_y(L_z - e_zd) \\ &= (L_z - e_zd)L_y - L_{[y,z]} + e_{[y,z]}d - L_yL_z + (e_zL_y - e_{[y,z]})d \\ &= (L_zL_y - L_yL_z - L_{[y,z]}) - e_z(dL_y - L_yd) = -e_zD . \end{aligned} $$
元素$e_z(u \otimes \omega)$张成$V_{q+1}$，因此对$q$作归纳即可知$D = 0$在所有$V_q$上成立。于是
$$ d^2e_y = d(L_y - e_yd) = L_yd - (L_y - e_yd)d = e_yd^2 , $$
且$d^2 = 0$由相同的归纳法得出，因为$d^2 = 0$在$V_0$中成立。
:::

::: theorem thm:lieh-resolution (Chevalley-Eilenberg 解析) {lean="none: the statement uses Lie algebra cohomology as Ext over the enveloping algebra, which Mathlib does not have"}
复形$0 \to V_n \xrightarrow{d} \cdots \xrightarrow{d} V_1 \xrightarrow{d} V_0 \xrightarrow{\varepsilon} k \to 0$正合。因此$V$是$k$的一个解析，由有限秩自由$U(\mathfrak{g})$-模构成。
:::

::: proof
设$F_pV$是子复形，它在度$q$时的项为$F_{p-q} \otimes \Lambda^q(\mathfrak{g})$，其中$F_p \subseteq U$如@eq:lieh-graded所示。在$F_pV/F_{p-1}V$中，@eq:lieh-ce-d的第二个和为$0$，因为它不提升$U$中的次数。由@eq:lieh-graded可知，复形$F_pV/F_{p-1}V$的直和是$k[x_1, \dots, x_n] \otimes \Lambda^\bullet(\mathfrak{g})$，其微分是$x_1, \dots, x_n$的Koszul复形的微分。这些变量构成正则序列，因此度$0$的同调为$k$（@thm:exto-koszul-regular），而该$k$来自$p = 0$。因此，对$p \geq 1$，$F_pV/F_{p-1}V$无环，且$F_0V = k$。由长正合列可知，$F_{p-1}V \to F_pV$对$p \geq 1$是拟同构。复形$V$是各个$F_pV$的并，因此由@prop:lexh-filtered可知，$k = F_0V \to V$是拟同构。故对$q > 0$，$H_q(V) = 0$。映射$k \to H_0(V) \xrightarrow{\varepsilon} k$是恒等映射，因此$\varepsilon$在$H_0(V)$上是同构。
:::

## 余链的公式

一个$U$-线性映射$V_q \to M$是线性映射$\Lambda^q(\mathfrak{g}) \to M$，即在$\mathfrak{g}$中取$q$个变量、取值于$M$的交错映射$f$。设$C^q(\mathfrak{g}, M)$是这些映射构成的空间。由@eq:lieh-ce-d，微分变为
$$ \begin{aligned} (df)(x_1, \dots, x_{q+1}) = {} & \sum_{i} (-1)^{i+1} x_i f(\dots \widehat{x_i} \dots) \\ & + \sum_{i<j} (-1)^{i+j} f([x_i, x_j], \dots \widehat{x_i} \dots \widehat{x_j} \dots) . \end{aligned} $$ {#eq:lieh-ce}
这是**Chevalley-Eilenberg 复形**$C^\bullet(\mathfrak{g}, M)$，其上同调是$H^\bullet(\mathfrak{g}, M)$。与群的情形类似，我们用不带符号的余链。由@eq:exto-epsilon中的映射$f \mapsto \varepsilon_qf$，可将它们与第五章的余链相比较。在低次情形下，对$m \in M$以及一个和两个变量的映射$f$：
$$ \begin{aligned} (dm)(x) &= xm, \\ (df)(x, y) &= x f(y) - y f(x) - f([x, y]), \\ (df)(x, y, z) &= x f(y, z) - y f(x, z) + z f(x, y) \\ &\quad - f([x, y], z) + f([x, z], y) - f([y, z], x) . \end{aligned} $$ {#eq:lieh-low}

::: corollary cor:lieh-vanishing (维数以上的消失) {lean="none: the statement uses Lie algebra cohomology as Ext over the enveloping algebra, which Mathlib does not have"}
$H^q(\mathfrak{g}, M) = 0$对于$q > \dim \mathfrak{g}$。如果$\dim M$是有限的，那么$\dim C^q(\mathfrak{g}, M) = \binom{n}{q}\dim M$。
:::

这是@thm:talg-exterior-basis。

::: example ex:lieh-affine (二维代数)
取$\mathfrak{b}$，满足$[x, y] = y$；设$k_\lambda$是维数为$1$的模，其中$x$的作用为$\lambda \in k$，$y$的作用为$0$。复形是$k \to k^2 \to k$。对$m \in k_\lambda$，有$(dm)(x) = \lambda m$和$(dm)(y) = 0$。对$f \in C^1$，有$(df)(x, y) = \lambda f(y) - f(y) = (\lambda - 1)f(y)$。因此$H^0, H^1, H^2$的维数在$\lambda = 0$时为$1, 1, 0$，在$\lambda = 1$时为$0, 1, 1$，对其余所有$\lambda$则为$0, 0, 0$。
:::

::: algorithm alg:lieh-ce (李代数的上同调)
输入：数$c_{ij}^l$，满足$[e_i, e_j] = \sum_l c_{ij}^le_l$；$e_1, \dots, e_n$在$M$上的矩阵；以及域$\mathbb{Q}$或$\mathbb{F}_p$。输出：对所有$q$的$\dim H^q(\mathfrak{g}, M)$。

1. 对每个$q$，给含$q$个元素的子集$S \subseteq \{1, \dots, n\}$编号。余链$f$就是它在$f(e_S) \in M$处取值的列表。
2. 对每个含$q + 1$个元素的$T$，按@eq:lieh-ce写出$(df)(e_T)$。在第二个和中，把$[e_i, e_j]$用基写出，并将每个外积排序。若其余部分中有$r$个元素小于新索引，则符号为$(-1)^r$。若其余部分包含该索引，则该项为$0$。
3. 设$r_q$为矩阵$d$在$C^q$上的秩，满足$r_{-1} = 0$。返回$\binom{n}{q}\dim M - r_q - r_{q-1}$。
:::

包`examples/A10/lieh`中的函数`Cochains`完成步骤1和2，`Betti`完成步骤3。

::: check chk:lieh-complex
1. 检查 $d^2(1 \otimes x \wedge y) = 0$ 在 $V_0$ 中。
2. 证明：对所有$f \in C^2(\mathfrak{sl}_2, k)$，$df = 0$。
3. 求维数为$n$的阿贝尔$\mathfrak{g}$的$\dim H^n(\mathfrak{g}, k)$。
:::
