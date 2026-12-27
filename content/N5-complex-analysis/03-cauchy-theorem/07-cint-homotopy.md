---
title: 同伦
---

许多区域不是星形的，例如环域，或沿螺线切开的圆盘。对这样的区域，恰当的问题是：闭合曲线能否在区域内移动，直到缩成一个点？全纯函数在这种移动下积分不变。

## 同伦曲线

我们考虑$[0, 1]$上的所有闭合曲线，先作线性变量替换。

::: definition def:cint-homotopy (同伦的闭合曲线)
设$U \subseteq \mathbb{C}$为开集，设$\gamma_0, \gamma_1 \colon [0, 1] \to U$为连续的闭合曲线。从$\gamma_0$到$\gamma_1$在$U$中的**闭合曲线同伦**是一个连续映射$H \colon [0, 1] \times [0, 1] \to U$，满足
$$ H(s, 0) = \gamma_0(s) , \qquad H(s, 1) = \gamma_1(s) , \qquad H(0, t) = H(1, t) $$
对所有$s, t \in [0, 1]$成立。如果这样的映射存在，则称$\gamma_0$与$\gamma_1$在$U$中同伦。若闭合曲线在$U$中与常值曲线同伦，则称它在$U$中零同伦。
:::

::: lean def:cint-homotopy
:::

对每个$t$，曲线$\gamma_t(s) = H(s, t)$都是闭合的。当$t$从$0$变到$1$时，这些曲线在$U$内从$\gamma_0$移动到$\gamma_1$。它们只需连续，因此下面的证明把它们替换为多边形。

同伦是$U$中闭合曲线上的等价关系。映射$H(s, t) = \gamma_0(s)$给出自反性；$H(s, 1 - t)$则把$\gamma_1$变回$\gamma_0$。对于从$\gamma_1$到$\gamma_2$的同伦$K$，当$t \le \frac12$时取$H(s, 2t)$，当$t \ge \frac12$时取$K(s, 2t - 1)$。

::: example ex:cint-straight-homotopy (直线同伦)
设$\gamma_0$和$\gamma_1$是$U$中的闭合曲线，并设对每个$s$，$U$都包含线段$[\gamma_0(s), \gamma_1(s)]$。则
$$ H(s, t) = (1 - t) \, \gamma_0(s) + t \, \gamma_1(s) $$ {#eq:cint-straight-homotopy}
是在$U$中的一个同伦。例如，设$U = \mathbb{C} \setminus \{0\}$，设$\gamma_0$为椭圆$a \cos 2\pi s + i b \sin 2\pi s$，其中$a, b > 0$，并设$\gamma_1 = C(0, 1)$。点$H(s, t)$的实部为$((1 - t) a + t) \cos 2\pi s$，虚部为$((1 - t) b + t) \sin 2\pi s$。cosine（余弦）和 sine（正弦）前面的两个系数都为正，所以$H(s, t) \ne 0$。
:::

@fig:cint-homotopy展示了一个直线同伦。

::: figure fig:cint-homotopy {fig=n5-cint-homotopy width=0.5}
$\mathbb{C} \setminus \{0\}$中从曲线$\gamma_0(s) = (1 + 0.4 \cos 6\pi s) e^{2\pi i s}$到圆$\gamma_1 = C(0, 0.6)$的一个同伦。对$t = 0.25$、$0.5$和$0.75$，曲线$\gamma_t$位于二者之间；细线段是$s$的$12$个取值下的路径$t \mapsto H(s, t)$。所有曲线与点$0$的距离都不小于$0.6$。
:::

## 同伦曲线的积分相同

::: theorem thm:cint-homotopy (同伦情形的柯西定理) {lean="none: Mathlib has no homotopy form of the theorem of Cauchy"}
设$U$为开集，$f$在$U$上全纯。设$\gamma_0$和$\gamma_1$为在$U$中同伦的闭合分段光滑曲线。则
$$ \oint_{\gamma_0} f(z) \, dz = \oint_{\gamma_1} f(z) \, dz . $$ {#eq:cint-homotopy}
:::

::: proof
设$H$是$U$中从$\gamma_0$到$\gamma_1$的同伦。由@thm:mcont-compact-image，它的像$K$是紧的。若$U \ne \mathbb{C}$，则$z$到$\mathbb{C} \setminus U$的距离是$K$上的连续正值函数。由@thm:mcont-extreme-value，它有正的最小值$\delta$，于是对每个$z \in K$都有$D(z, \delta) \subseteq U$。若$U = \mathbb{C}$，取$\delta = 1$。

由@thm:mcont-heine-cantor，映射$H$在紧致正方形上一致连续。因此存在整数$n$，使得只要$|s - s'| \le \frac1n$且$|t - t'| \le \frac1n$，就有$|H(s, t) - H(s', t')| < \delta$。设
$$ z_{j, k} = H \big( \tfrac{j}{n}, \tfrac{k}{n} \big) , \qquad D_{j, k} = D(z_{j, k}, \delta) \qquad (0 \le j, k \le n) . $$
映射$H$将小正方形$[\frac{j}{n}, \frac{j + 1}{n}] \times [\frac{k}{n}, \frac{k + 1}{n}]$映射到圆盘$D_{j, k}$，该圆盘位于$U$内。每个这样的圆盘$f$都有一个原函数，由@thm:cint-cauchy-disc给出。

对每个$k$，设$P_k$为闭多边形$[z_{0, k}, z_{1, k}, \dots, z_{n, k}]$。由于$z_{n, k} = H(1, \frac{k}{n}) = H(0, \frac{k}{n}) = z_{0, k}$，它是闭的。设$\sigma_{j, k}$为闭多边形
$$ \sigma_{j, k} = [z_{j, k}, \, z_{j + 1, k}, \, z_{j + 1, k + 1}, \, z_{j, k + 1}, \, z_{j, k}] \qquad (0 \le j, k < n) . $$
它的四个顶点都落在凸圆盘$D_{j, k}$内，所以整个多边形也落在其中，且$\oint_{\sigma_{j, k}} f = 0$成立。对固定的$k$，把$j = 0, \dots, n - 1$中这些积分相加。$\sigma_{j, k}$的边$[z_{j + 1, k}, z_{j + 1, k + 1}]$在$\sigma_{j + 1, k}$中方向相反出现，两个积分相消。首末两条竖直边是$[z_{0, k + 1}, z_{0, k}]$和$[z_{n, k}, z_{n, k + 1}]$，由于$z_{n, \cdot} = z_{0, \cdot}$，它们互为反向。剩下的就是下边，它们组成$P_k$，以及上边，它们组成反向的$P_{k + 1}$。所以
$$ 0 = \sum_{j = 0}^{n - 1} \oint_{\sigma_{j, k}} f = \oint_{P_k} f - \oint_{P_{k + 1}} f . $$

剩下要比较$\gamma_0$与$P_0$。设$\gamma_0^j$为$\gamma_0$在$[\frac{j}{n}, \frac{j + 1}{n}]$上的部分。它位于$D_{j, 0}$中，线段$[z_{j, 0}, z_{j + 1, 0}]$也位于其中。$f$在这个圆盘上的原函数由@thm:cint-primitive-integral给出$\int_{\gamma_0^j} f = \int_{[z_{j, 0}, z_{j + 1, 0}]} f$。对$j$求和得$\oint_{\gamma_0} f = \oint_{P_0} f$。同样有$\oint_{\gamma_1} f = \oint_{P_n} f$。从$P_0$到$P_n$的这串相等积分给出@eq:cint-homotopy。
:::

由同伦定理，@ex:cint-estimate得证。由@eq:cint-straight-homotopy，半径满足$R_1, R_2 > 1$的两个圆$C(0, R_1)$和$C(0, R_2)$在区域$|z| > 1$中同伦。所以$1/(z^2 + 1)$在这些圆上的积分相同，且等于$0$。

## 单连通区域

::: definition def:cint-simply-connected (单连通区域)
一个区域$U$是**单连通区域**，如果$U$中的每一条闭合曲线在$U$中是收缩为一点的。
:::

::: lean def:cint-simply-connected
:::

每个星形区域都是单连通的。若$U$关于$c$是星形的，且$\gamma$是$U$中的闭合曲线，则$H(s, t) = (1 - t) \gamma(s) + t c$位于从$\gamma(s)$到$c$的线段上，因而在$U$中。这涵盖了圆盘、半平面、凸区域以及带割线的平面$\mathbb{C} \setminus (-\infty, 0]$。连续映射（及其连续逆映射）把单连通区域映为单连通区域：把同伦与该映射复合即可。

::: theorem thm:cint-simply-connected (单连通区域的柯西定理) {lean="none: rests on thm:cint-homotopy"}
设$U$为单连通区域，$f$在$U$上全纯。则对$U$内的任意闭合分段光滑曲线$\gamma$，有$\oint_\gamma f(z) \, dz = 0$，且$f$在$U$上存在原函数。
:::

::: proof
曲线$\gamma$在$U$中同伦于一条常数曲线，其积分值为$0$。由@thm:cint-homotopy可知，$\oint_\gamma f = 0$。然后@thm:cint-primitive-exists给出了原函数。
:::

有洞的区域不是单连通的。@fig:cint-hole展示了圆环$A = \{ 1 < |z| < 2 \}$以及其中的圆$C(0, \frac32)$。函数$1/z$在$A$上全纯，沿该圆的积分是$2\pi i \ne 0$。如果该圆在$A$中是零同伦的，@thm:cint-homotopy将给出$0$。所以$A$不是单连通的。同样的论证适用于去心圆盘和$\mathbb{C} \setminus \{0\}$。

::: figure fig:cint-hole {fig=n5-cint-hole width=0.42}
圆环$1 < |z| < 2$与圆$C(0, 1.5)$。$1/z$沿圆的积分是$2\pi i$，所以该圆在圆环中不是零同伦的。虚线圆是向中心直线同伦的曲线$s \mapsto 1.5 (1 - t) e^{2\pi i s}$，对应的参数为$t = \frac13$和$t = \frac23$。当$t \ge \frac13$时，它们离开圆环。
:::

::: corollary cor:cint-log-simply-connected (对数与根式)
设$U$为单连通区域，$f$在$U$上全纯且没有零点。则在$U$上存在全纯函数$g$，使$e^{g} = f$。对每个整数$m \ge 2$，在$U$上存在全纯函数$h$，使$h^m = f$。
:::

::: proof
第四章证明了全纯函数的导数仍是全纯的（@thm:cif-derivative-formula），且该证明不依赖于此推论。因此$f'/f$在$U$上是全纯的，由@thm:cint-simply-connected可知它有一个原函数$G$。然后
$$ \big( f e^{-G} \big)' = f' e^{-G} - f G' e^{-G} = \big( f' - f \cdot \tfrac{f'}{f} \big) e^{-G} = 0 . $$
在区域上导数为$0$的函数是常数（@thm:hol-zero-derivative），所以$f e^{-G} = c$，其中$c \ne 0$。指数函数取遍除$0$以外的所有值（第二章），所以对某个$b$有$c = e^b$。于是$g = G + b$满足$e^g = f$。令$h = e^{g/m}$。则$h^m = e^{g} = f$。
:::

::: lean cor:cint-log-simply-connected
:::

$f$的对数$g$在相差一个常数$2\pi i k$的意义下唯一，因为区域上$e^{g_1 - g_2} = 1$迫使$g_1 - g_2$是取值于$2\pi i \mathbb{Z}$的连续函数（@prop:mcon-constant）。在$\mathbb{C} \setminus \{0\}$上，函数$z$没有对数（@prop:cps-no-global-log），这是$\mathbb{C} \setminus \{0\}$不是单连通的又一个证明。

拓扑学把闭合曲线的同伦类称为基本群的元素；若一个区域的基本群只有一个元素，则称该区域单连通。第10章表明，对平面上的区域而言，单连通等价于每个全纯函数都有原函数。它还等价于：没有闭合曲线关于区域外一点有非零的绕数。

::: check chk:cint-homotopy
1. 写出$\mathbb{C}$中从$C(0, 1)$到$C(3, 1)$的一个同伦。它能避开点$0$吗？
2. 带割线的圆环$\{ 1 < |z| < 2 \} \setminus [-2, -1]$是单连通的吗？给出理由。
3. $\mathbb{C} \setminus \{0\}$是单连通的吗？
:::
