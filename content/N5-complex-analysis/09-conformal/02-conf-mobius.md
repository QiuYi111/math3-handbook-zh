---
title: 莫比乌斯变换
---

本节的映射是两个一次多项式的商。它们在整个扩充复平面$\hat{\mathbb{C}} = \mathbb{C} \cup \{\infty\}$上定义，每个映射都是$\hat{\mathbb{C}}$到自身的双射。

::: definition def:conf-mobius (莫比乌斯变换)
设 $a, b, c, d \in \mathbb{C}$ 且 $ad - bc \ne 0$。具有这些系数的**莫比乌斯变换**是映射 $T \colon \hat{\mathbb{C}} \to \hat{\mathbb{C}}$，满足
$$ T(z) = \frac{az + b}{cz + d} . $$ {#eq:conf-mobius}
若$c \ne 0$，则取$T(-d/c) = \infty$和$T(\infty) = \frac{a}{c}$。若$c = 0$，则取$T(\infty) = \infty$。我们用$T_M$表示具有矩阵$M = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$的映射。
:::

::: lean def:conf-mobius
:::

条件$ad - bc \ne 0$表示$M$的行列式不为$0$。它排除了常值映射：若$ad = bc$，则分子与分母成比例。在$\infty$和$-d/c$处的取值是$T(z)$的极限，因此$T$在$\hat{\mathbb{C}}$上连续，使用第一章的圆周距离。当$cz + d \ne 0$时，
$$ T'(z) = \frac{a (cz + d) - c (az + b)}{(cz + d)^2} = \frac{ad - bc}{(cz + d)^2} \ne 0 , $$ {#eq:conf-mobius-derivative}
所以$T$在$\mathbb{C}$上除奇点外是共形的。

## 矩阵

点 $z \in \mathbb{C}$ 对应于向量 $\binom{z}{1}$（属于 $\mathbb{C}^2$）及其所有非零倍数，而 $\infty$ 对应于 $\binom{1}{0}$ 的所有倍数。每个非零向量 $\binom{z_1}{z_2}$ 都代表 $\hat{\mathbb{C}}$（商空间 $\frac{z_1}{z_2}$）中的一个点，与 $\frac{z_1}{0} = \infty$ 相关。用这种语言，莫比乌斯变换是一个矩阵乘积：因为
$$ M \binom{z}{1} = \binom{az + b}{cz + d} , $$
向量$M \binom{z}{1}$代表$T_M(z)$，$M \binom{1}{0} = \binom{a}{c}$代表$T_M(\infty)$。

::: theorem thm:conf-mobius-group (莫比乌斯变换与矩阵)
设$M$和$N$为可逆的$2 \times 2$复矩阵。

1. $T_M \circ T_N = T_{MN}$，以及$T_I$是恒等式。
2. $T_M$是$\hat{\mathbb{C}}$的一个双射，其反函数为$T_{M^{-1}}$。$\frac{az + b}{cz + d}$的反函数是$\frac{dw - b}{-cw + a}$。
3. $T_M = T_N$ 当且仅当 $N = \lambda M$ 对某个数 $\lambda \ne 0$ 成立。

所以，莫比乌斯变换在复合和取逆下是封闭的。每个变换都有一个行列式为$1$的矩阵，并且这个矩阵在相差一个符号的意义下是唯一的。
:::

::: proof
1. 如果向量$v$代表$z$，那么$N v$代表$T_N(z)$，且$M(Nv) = (MN) v$代表$T_M(T_N(z))$。
2. 由第1部分可知，$T_M \circ T_{M^{-1}} = T_{M^{-1}} \circ T_M = T_I$。矩阵$\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$是$M^{-1}$的倍数，因此由第3部分可知，它给出相同的映射。
3. 若$N = \lambda M$，则向量$Nv$与$Mv$成比例。反之，设$T_M = T_N$。则$P = M^{-1} N$有$T_P = T_I$。映射$T_P$固定$0$、$\infty$和$1$，所以$P \binom01$是$\binom01$的倍数，$P \binom10$是$\binom10$的倍数，且$P$为对角阵，$P = \operatorname{diag}(\lambda, \mu)$。则$T_P(1) = \frac{\lambda}{\mu} = 1$，故$P = \lambda I$与$N = \lambda M$。若$\det M = 1$，则$\lambda M$的行列式为$1$当且仅当$\lambda^2 = 1$。
:::

::: lean thm:conf-mobius-group
:::

用代数的语言说，莫比乌斯变换在复合运算下构成一个群，这个群就是可逆矩阵模去非零数量矩阵所得的群。本章的程序把一个莫比乌斯变换存成一个$2 \times 2$复矩阵，用矩阵乘法复合变换，并用第2部分中的矩阵求逆变换。

## 四类因子

每个莫比乌斯变换都是四类简单映射的复合：平移$z \mapsto z + b$、缩放$z \mapsto r z$（其中$r > 0$）、旋转$z \mapsto e^{i\theta} z$和反演$z \mapsto \frac{1}{z}$。若$c = 0$，则$T(z) = \frac{a}{d} z + \frac{b}{d}$是一次旋转，后面再接一次缩放和一次平移。若$c \ne 0$，作除法得
$$ \frac{az + b}{cz + d} = \frac{a}{c} - \frac{ad - bc}{c^2} \cdot \frac{1}{z + d/c} , $$ {#eq:conf-mobius-factors}
所以$T$依次是平移$\frac{d}{c}$、反演、乘以$-\frac{ad - bc}{c^2}$、再平移$\frac{a}{c}$。

## 圆与直线

在$\hat{\mathbb{C}}$中，“圆”指的是$\mathbb{C}$中的圆，或$\mathbb{C}$中的直线再加上点$\infty$。由@thm:hol-stereographic-circles可知，这些就是黎曼球面上圆的像。$\hat{\mathbb{C}}$中的每个圆都是形如某方程$z \in \mathbb{C}$的解集；当$A = 0$时，再加上点$\infty$。
$$ A z \bar z + \bar\beta z + \beta \bar z + D = 0 , \qquad A, D \in \mathbb{R}, \quad \beta \in \mathbb{C}, \quad |\beta|^2 > AD . $$ {#eq:conf-circle}
当$A \ne 0$时，这是以$-\beta/A$为圆心、以$\sqrt{|\beta|^2 - AD}/|A|$为半径的圆；当$A = 0$时，它是一条直线。这就是@eq:hol-circle-equation的复数形式。

::: theorem thm:conf-circles (圆映射成圆) {lean="none: needs the circles of the extended plane and a split of a map into simple maps; the proof is long"}
莫比乌斯变换将$\hat{\mathbb{C}}$中的每一个圆映射到$\hat{\mathbb{C}}$中的一个圆。
:::

::: proof
由@eq:conf-mobius-factors可知，只需检验这四类因子。平移、缩放和旋转把圆映成圆，把直线映成直线。对于反演，把$z = \frac{1}{w}$代入@eq:conf-circle，再乘以$w \bar w$。得到
$$ D w \bar w + \beta w + \bar\beta \bar w + A = 0 , $$
一个形式相同的方程，其中$A$与$D$互换，$\beta$换成$\bar\beta$，条件$|\beta|^2 > AD$不变。点$z = 0$和$z = \infty$分别变为$w = \infty$和$w = 0$。当$D = 0$或$A = 0$时，它们位于第一个圆上；其像点出于同样的原因位于第二个圆上。
:::

所以，莫比乌斯变换把经过其极点$-d/c$的圆映成直线，把其他圆映成圆。@fig:conf-mobius-grid显示了一个正方形网格的像：每条网格线都映成经过$T(\infty)$的圆弧。

::: figure fig:conf-mobius-grid {fig=n5-conf-mobius-grid width=0.66 panels=2}
(a) 正方形$[-1, 1]^2$中，由直线$x = k/4$和$y = k/4$（其中$-4 \le k \le 4$）构成的网格。(b) 它在$T(z) = \frac{z + 1}{z - 2}$作用下的像。每条网格线都延伸成经过$\infty$的直线，所以它的像是经过$T(\infty) = 1$的圆弧。直线$y = 0$经过极点$2$，它的像是实轴上的一段。水平线和垂直线的像相交成直角。
:::

::: check chk:conf-mobius
1. 求$z \mapsto \frac{z + 1}{z}$与$z \mapsto 2z - 1$复合的矩阵，按两种顺序计算。
2. 求$T(z) = \frac{2z + i}{z - i}$的逆。
3. 求圆 $|z - 1| = 1$ 在 $z \mapsto \frac{1}{z}$ 作用下的像。
:::
