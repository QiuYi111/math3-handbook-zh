---
title: 近极小化者与障碍物
---

肥皂膜的面积并非在所有曲面中最小，而是在体积相同的曲面中最小。绕圆盘的绳子在一切不进入圆盘的曲线中长度最短。这两种情况下，并非所有竞争图形都被允许。但在小球内，约束付出的代价很小。

::: definition def:mnsr-almost (近极小化者) {lean="none: Mathlib has no sets of finite perimeter"}
设$\Lambda \ge 0$和$0 < r_0 \le \infty$。在$U$中具有局部有限周长的集合$E$称为$U$中的**近极小化者**，常数为$\Lambda$和$r_0$，如果
$$ P(E; B(x, r)) \le P(F; B(x, r)) + \Lambda |E \Delta F| $$ {#eq:mnsr-almost}
对每个满足$r < r_0$的球$B(x, r) \Subset U$，以及每个满足$\overline{E \Delta F}$为$B(x, r)$的紧子集的可测集$F$都成立。
:::

极小化者满足$\Lambda = 0$。项$\Lambda |E \Delta F|$至多为$\Lambda \omega_n r^n$，周长的量级为$r^{n-1}$。若$E$的常数为$\Lambda$和$r_0$，则$E_{x,\rho}$的常数为$\rho \Lambda$和$\frac{r_0}{\rho}$。当$\rho \to 0$时，爆破图形越来越接近极小化者。界$r_0$是定义的一部分，因为我们通常只能在小球内通过对集合的改动用修正手段来满足约束。

::: proposition prop:mnsr-volume (体积约束下的情形) {lean="none: Mathlib has no sets of finite perimeter"}
设$A \subset \mathbb{R}^n$有界、开且连通，设$E \subset A$满足$0 < |E| < |A|$和$P(E; A) < \infty$。假设对所有满足$|F| = |E|$的可测集$F \subset A$，都有$P(E; A) \le P(F; A)$。则$E$是$A$中的近极小化者，对应某个$\Lambda$和某个$r_0 > 0$。
:::

::: proof
*两个位置用于维修。* 若$P(E; A) = 0$，则由@thm:fper-relative可知，$|E \cap B|$对每个球$B \subset A$是$0$或$|B|$。这不可能，因为$A$是连通的。测度$|D1_E|$没有原子，因为点的$\mathcal{H}^{n-1}$为$0$。所以它的支撑集包含两个不同的点。在它们周围我们选取闭球$B_1, B_2 \subset A$，其距离为$2 r_0 > 0$，并选取场$T_i \in C_c^\infty(A; \mathbb{R}^n)$，其支撑位于$B_i$和$\int_E \operatorname{div} T_i \, dy = 1$的内部。

*修补。* 当$|t|$足够小时，映射$\varphi_t(y) = y + t T_i(y)$是$B_i$上的微分同胚，且体积的变化
$$ g_i(t) = |\varphi_t(E \cap B_i)| - |E \cap B_i| = \int_{E \cap B_i} \big( \det(I + t \, DT_i) - 1 \big) \, dy $$ {#eq:mnsr-repair}
是多项式，满足$g_i(0) = 0$和$g_i'(0) = 1$。因此存在$t_0 > 0$，使得对$i = 1, 2$，每个满足$|a| \le \frac{t_0}{2}$的数$a$都可写成$a = g_i(t)$的形式，其中$|t| \le 2|a|$。由变量替换公式和@thm:fper-approximation可得常数$C$，使得对$|t| \le t_0$，有$P(\varphi_t(E); B_i) \le (1 + C|t|) \, P(E; B_i)$。

*比较。* 设$B = B(x, r) \Subset A$与$r < r_0$，设$F$如@def:mnsr-almost所述。球$B$的直径小于$2r_0$，因此它不同时满足$B_1$和$B_2$。设$B_i$为一个不与之相交的球。若$|E \Delta F| \le \frac{t_0}{2}$，取$t$与$g_i(t) = |E| - |F|$，并将$F \cap B_i = E \cap B_i$替换为$\varphi_t(E \cap B_i)$。新集合的体积为$|E|$。所以
$$ P(E; A) \le P(F; A) + C |t| \, P(E; A) , \qquad |t| \le 2 |E \Delta F| . $$
若$|E \Delta F| > \frac{t_0}{2}$，则$P(E; A) \le \frac{2}{t_0} P(E; A) \, |E \Delta F|$。在两种情况下，当$\Lambda = \big( 2C + \frac{2}{t_0} \big) P(E; A)$时@eq:mnsr-almost都成立，因为$E$与$F$在$B$的一个紧子集之外重合。
:::

::: proposition prop:mnsr-obstacle (障碍物) {lean="none: Mathlib has no sets of finite perimeter"}
设$O$是$U$中常数为$\Lambda$和$r_0$的近极小化者。设$E \supset O$在$U$中具有局部有限周长，并假设对所有满足$F \supset O$的竞争集$F$，@eq:mnsr-minimizer都成立。则$E$是$U$中具有相同常数的近极小化者。
:::

::: proof
设$B$和$F$如@def:mnsr-almost所述，且满足$P(F; B) < \infty$。由于$O \subset E$，故有$(F \cup O) \Delta E \subset F \Delta E$，所以$F \cup O$是允许的竞争集。又因$O \setminus (F \cap O) \subset E \setminus F$，所以$F \cap O$是$O$的竞争集。由@prop:fper-union，
$$ P(E; B) \le P(F \cup O; B) \le P(F; B) + P(O; B) - P(F \cap O; B) \le P(F; B) + \Lambda |E \setminus F| . $$
:::

::: example ex:mnsr-string (绕过圆盘的绳子)
半径为$\rho$的圆盘是平面上的近极小化者，其中$\Lambda = \frac2\rho$（@exr:mnsr-ball-almost）。设单位圆盘为障碍物，从$(-2, 0)$到$(2, 0)$拉一根绕过它的绳子。这根绳子由两段长为$\sqrt3$的线段和一段圆心角为$60°$的圆弧组成，长度为$2\sqrt3 + \frac\pi3 = 4.51130$。在点$(\pm\frac12, \frac{\sqrt3}{2})$处，曲率从$0$跳到$1$。所以边界属于$C^1$类，具有利普希茨法向量，但不属于$C^2$类。*近极小化者不如极小化者光滑。*
:::

## 两个不加证明的定理

我们按Cicalese和Leonardi [@cicaleseleonardi2012]的形式陈述近极小化者的正则性定理，他们参考了Tamanini [@tamanini1982]。设$0 < \gamma < 1$，并设$E \subset \mathbb{R}^n$满足
$$ P(E; B(x, r)) \le P(F; B(x, r)) + \Lambda' r^{n-1+2\gamma} $$ {#eq:mnsr-tamanini}
对所有$x \in \mathbb{R}^n$、$0 < r < r_0$以及如@def:mnsr-almost所述的$F$都成立。*那么$\partial^*E$是$C^{1,\gamma}$类超曲面，且$\partial E \setminus \partial^*E$的维数至多为$n - 8$。* 当$n < 8$时没有奇点。$\mathbb{R}^n$中的近极小化者满足@eq:mnsr-tamanini，其中$\gamma = \frac12$、$\Lambda' = \Lambda \omega_n$。数$8$就是第12章对极小化者求出的那个数。证明的思路与本章相同，但边界不是驻定的，所以用过剩量的衰减来代替@thm:vrfd-allard。关于体积约束，另见[@gonzalezmassaritamanini1983]。

我们所有的结果都是在内部取得的。边界上的情形如何？设$\Gamma$是$\mathbb{R}^n$中一个无边界的、维度为$n - 2$的光滑紧致定向子流形，且$T$是具有$\partial T = \Gamma$的最小质量整数电流，如第8章所述。*哈德特与西蒙证明了$T$在$\Gamma$上没有奇点* [@hardtsimon1979]。$\Gamma$上的正则点分为两类。在一类*单侧*点处，$T$接近该点时是一个光滑超曲面，其边界为$\Gamma$。在另一类*双侧*点处，$\Gamma$位于一个光滑超曲面内部，该超曲面在两侧具有不同的重数。对于平面内两个同心圆且同向的情况，$T$是两个圆盘之和，内圆上的密度为$\frac32$。关于高维情形的综述及结果见[@delellisdephilippishirschmassaccesi2023]。

::: check chk:mnsr-almost
1. 设$E$是一个几乎极小化子。它的补集也是吗？
2. 为什么@prop:mnsr-volume的证明需要两个球$B_1$和$B_2$？
3. 平面中几乎极小化子的边界能有角点吗？
:::
