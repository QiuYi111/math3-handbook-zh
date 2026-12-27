---
title: 亚调和函数
---

一个单变量实函数若其图像位于每条弦的下方，则称为凸函数。这些弦是方程$u'' = 0$的解的图像。在二维情况下，调和函数取代了线性函数，而圆盘取代了区间。

## 定义

设$X$是黎曼曲面。$X$中的一个*闭坐标圆盘*是一个集合$B$，使得定义在$B$的某个邻域上的坐标卡$z$把它映到闭圆盘$\{ |z| \leq \rho \}$上。我们用$\operatorname{int} B$表示$\{ |z| < \rho \}$，用$\partial B$表示圆周$\{ |z| = \rho \}$。设$u$是$\partial B$上的连续实函数。由@thm:harm-dirichlet-disc，$B$上恰有一个连续函数，它在$\operatorname{int} B$上调和，并且在$\partial B$上等于$u$。我们称之为$u_B$。在中心处，
$$ u_B(0) = \frac{1}{2 \pi} \int_0^{2 \pi} u(\rho e^{it}) \, dt , $$ {#eq:unfm-mean}
其中$u(\rho e^{it})$是点$z = \rho e^{it}$处的值。

::: definition def:unfm-subharmonic (在黎曼面上的亚调和函数)
设$W \subseteq X$为开集。在黎曼面上的**亚调和函数**是连续函数$u \colon W \to \mathbb{R}$，满足在每个闭坐标圆盘$B \subset W$上都有$u \leq u_B$≥$B$。
:::

::: lean def:unfm-subharmonic
:::

一个调和函数$u$满足$u_B = u$，因此它是亚调和的；一个函数$u$是调和的，当且仅当$u$和$-u$都是亚调和的。该定义未提及特定坐标图。下一个结果表明，每一点只需一个坐标图即可检验它。

::: proposition prop:unfm-maximum (局部检验与最大值原理) {lean="none: the proof compares the function with Poisson integrals on each disc by a maximum principle, a long argument that is not in Mathlib"}
设$u$是定义在开集$W \subseteq X$上的连续实值函数。假设对每个$p \in W$，存在一个坐标图$z$，满足$z(p) = 0$，且对所有足够小的$\rho > 0$
$$ u(p) \leq \frac{1}{2 \pi} \int_0^{2 \pi} u(\rho e^{it}) \, dt . $$ {#eq:unfm-local-test}

1. 若$W$连通且$u$在$W$上取得最大值，则$u$为常数。
2. 函数$u$是亚调和的。反之，每个在$W$上的亚调和函数满足@eq:unfm-local-test。
3. 设$W$的闭包是紧致的，满足$W \neq X$，且$h$在$W$上是调和的。若对每个$y \in \partial W$都有$\limsup_{x \to y} (u(x) - h(x)) \leq 0$，则$u \leq h$在$W$上成立。
:::

::: proof
1. 设$m$为最大值。集合$\{ u = m \}$在$W$中是闭集。设$p$为其一点。在@eq:unfm-local-test中，右边至多为$m$，若$u < m$在圆上某处成立，则小于$m$。因此$u = m$在所有以$p$为中心的小圆上成立，且$\{ u = m \}$是开集。由于$W$是连通的，故$u = m$在$W$上成立。
2. 设$B \subset W$为一个闭坐标盘，$v = u - u_B$在$B$上。调和函数$u_B$在每一坐标图（@thm:harm-mean-value）中具有平均值性质。因此，$v$在$\operatorname{int} B$上满足@eq:unfm-local-test，并在$\partial B$上满足$v = 0$。假设$v$在$B$上取得最大值$m > 0$。该最大值在$\operatorname{int} B$处取到，故由第1部分可知，在$\operatorname{int} B$上有$v = m$。由连续性可知在$\partial B$上也有$v = m$，产生矛盾。所以$u \leq u_B$成立。其逆命题为@eq:unfm-mean。
3. 设 $v = u - h$，且假设 $m = \sup_W v > 0$。取 $x_n \in W$ 与 $v(x_n) \to m$。$W$ 的闭包是紧致的，因此可假设 $x_n \to x$。由假设 $x \notin \partial W$，得 $x \in W$，且 $m = v(x)$ 取得最大值。由第1部分知，$v = m$ 在 $W$ 的包含 $x$ 的连通分支 $W'$ 上成立。由于 $X$ 是连通的且 $W' \neq X$，存在一点 $y \in \partial W'$，且 $y \in \partial W$。在 $y$ 处，假设不成立。
:::

我们称第三部分为“比较原理”。对于一个调和函数$u$，我们可以将第一部分应用于$-u$，因此在连通区域$W$上取得最小值的调和函数是常数。

在紧致曲面上，每个连续函数都有最大值，因此该曲面上的每个亚调和函数都是常数。

## 由旧的亚调和函数构造新的亚调和函数

::: proposition prop:unfm-max-subharmonic (最大值与求和)
设$u$和$v$在$W$上为亚调和函数，设$h$在$W$上为调和函数，且设$c \geq 0$。则$\max(u, v)$、$u + v$、$c u$和$u + h$在$W$上为亚调和函数。
:::

::: proof
我们使用局部检验。设$p \in W$与$\max(u, v)(p) = u(p)$成立，即。则$u(p)$不超过$u$在一个小圆上的平均值，而这个平均值又不超过$\max(u, v)$的平均值。其他情况由平均值的线性性质得出。
:::

::: lean prop:unfm-max-subharmonic
:::

所以$\max(x, -x) = |x|$在$\mathbb{C}$上是亚调和的，$\max(0, \log(R/|z|))$在$\mathbb{C} \setminus \{ 0 \}$上也是亚调和的。两个亚调和函数的最小值不一定仍是亚调和的：$\min(x, -x) = - |x|$在$0$处取值为$0$，但在经过$0$的每条圆周上具有负的平均值。

::: proposition prop:unfm-poisson-modification (泊松修正) {lean="none: the proof needs that the Poisson integral of continuous boundary values is harmonic and continuous up to the circle, which Mathlib does not have"}
设$u$在$W$上为亚调和函数，$B \subset W$为闭的坐标圆盘。将$u_B$在$W$上由$u_B = u$方式延拓至$B$之外。则$u_B$在$W$上为亚调和函数，在$\operatorname{int} B$上为调和函数，且$u_B \geq u$。若$v$也在$W$和$u \leq v$上为亚调和函数，则$u_B \leq v_B$。
:::

::: proof
函数$u_B$是连续的，因为两个定义在$\partial B$上一致。由@def:unfm-subharmonic得$u \leq u_B$。在$\operatorname{int} B$点处，@eq:unfm-local-test对$u_B$成立且取等号。在点$p \in W \setminus \operatorname{int} B$处，$u_B(p) = u(p)$至多等于一个小圆上$u$的平均值，因此至多等于$u_B$的平均值。所以$u_B$是亚调和函数，依据@prop:unfm-maximum。函数$u_B - v_B$在$\operatorname{int} B$上是调和的，且在$\partial B$上不超过$0$。由比较原理可知，它在$B$上不超过$0$。
:::

函数$u_B$是$u$在$B$中的泊松修正。@fig:unfm-poisson展示了它在$u = |x|$和单位圆盘中的情形。

::: figure fig:unfm-poisson {fig=g6-unfm-poisson width=0.95}
$u = |x|$在圆盘$B = \{ |z| \leq 1 \}$中的泊松修正。(a) 实轴上的取值：$u$在$B$内为虚线，$u_B$是实线曲线。(b) $u_B$的等值线。在$B$之外，它们是$u$的竖直线。
:::

::: example ex:unfm-abs-x ($|x|$的修改)
在单位圆上 $|x| = |\cos \theta|$。这个函数的傅里叶级数为 $\frac{2}{\pi} + \frac{4}{\pi} \sum_{k \geq 1} \frac{(-1)^{k + 1}}{4 k^2 - 1} \cos 2 k \theta$。所以
$$ u_B(r e^{i \theta}) = \frac{2}{\pi} + \frac{4}{\pi} \sum_{k \geq 1} \frac{(-1)^{k + 1}}{4 k^2 - 1} \, r^{2k} \cos 2 k \theta . $$
在中心$u = 0$和$u_B = \frac{2}{\pi} \approx 0.637$。该修改去除了$|x|$内部$B$的边，并在圆上形成了一条新边。
:::

::: check chk:unfm-subharmonic
1. 证明$u = |z|^2$在$\mathbb{C}$上是亚调和的，并求出$B = \{ |z| \leq \rho \}$的$u_B$。
2. 设$f$在$X$上是全纯的。证明$|f|$是亚调和的。
3. 兰兰在证明@prop:unfm-maximum的第3部分时，如何使用了$W \neq X$？
:::
