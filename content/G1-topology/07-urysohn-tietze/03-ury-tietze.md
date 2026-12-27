---
title: 蒂茨延拓定理
---

乌雷松引理延拓一种特殊的函数：在$A$上取$0$、在$B$上取$1$的函数，它定义在闭集$A \cup B$上。蒂茨定理延拓闭集上的每一个有界连续函数。对度量空间，这是@exr:mcont-tietze；而在正规空间中，一旦用乌雷松引理代替距离公式，同样的证明也适用。

这个集合必须是闭集。函数$\sin(1/x)$在$(0, 1]$上连续且有界，但它没有到$[0, 1]$的连续延拓，因为它在$0$附近的值没有极限。

::: example ex:ury-line (直线上的闭集)
设$A$是$\mathbb{R}$的闭集，且$f \colon A \to [-1, 1]$连续。$A$的补集是开集，所以它是互不相交的开区间的并，即$A$的间隙。在$A$上令$F = f$。在有界间隙$(a, b)$上，两端属于$A$，且$F$是从$f(a)$到$f(b)$的线性函数。在无界间隙上，$F$是常数，等于它那一端的值。于是$F$取值于$[-1, 1]$。它在间隙的每一点连续。在$A$的点处它也连续，因为间隙上靠近该点的$F$值介于该点附近$f$的值之间。@fig:ury-tietze-1d显示了一个有无穷多个间隙的例子。
:::

::: figure fig:ury-tietze-1d {fig=g1-ury-tietze-1d width=0.8}
闭集$A = \{ 0 \} \cup \{ 1/n : n \ge 1 \} \cup [\tfrac32, \tfrac52]$，$A$上的函数$f$满足$f(1/n) = (-1)^n/n$，以及它的延拓$F$，在每个间隙上都是线性的。这些间隙在$0$处堆积，但$[0, 1/n]$上的$F$值保持在$0$的$1/n$范围内，所以$F$在$0$处连续。
:::

在一般的正规空间中没有间隙，也没有线性函数。证明把$F$构造为乌雷松函数之和，每个函数的大小是前一个误差的三分之一。

::: theorem thm:ury-tietze (蒂茨延拓定理)
设$A$是正常空间$X$中的闭集，且$f \colon A \to [-1, 1]$为连续函数，则存在连续函数$F \colon X \to [-1, 1]$，使得$F = f$在$A$上成立。
:::

::: proof
第一步。设$u \colon A \to [-c, c]$连续，且$c > 0$。集合$A_- = \{ x \in A : u(x) \le -c/3 \}$和$A_+ = \{ x \in A : u(x) \ge c/3 \}$在$A$中是闭集，因而在$X$中也是闭集，因为$A$是闭集。它们互不相交。当两者都非空时，@thm:ury-urysohn给出一个连续函数$g \colon X \to [0, 1]$，在$A_-$上取$g = 0$，在$A_+$上取$g = 1$，我们令$v = \tfrac{c}{3} (2g - 1)$。当$A_-$为空时，令$v = c/3$；当$A_+$为空时，令$v = -c/3$；当两者都为空时，令$v = 0$。在每种情况下，$v \colon X \to [-c/3, c/3]$都是连续的，并且
$$ |u(x) - v(x)| \le \tfrac{2c}{3} \qquad \text{for } x \in A . $$
对于$x \in A_-$，$u(x)$和$v(x)$都在$[-c, -c/3]$内；对于$x \in A_+$，两者都在$[c/3, c]$内；对于$A$的其他点，$|u(x)| < c/3$和$|v(x)| \le c/3$。

现在把这一步用于$u = f$和$c = 1$，再用于误差$f - v_1$和$c = \tfrac23$，依此类推。得到连续函数$v_n \colon X \to \mathbb{R}$，满足
$$ |v_n| \le \tfrac13 \big( \tfrac23 \big)^{n-1} \quad \text{on } X, \qquad |f - S_n| \le \big( \tfrac23 \big)^n \quad \text{on } A, $$
其中$S_n = v_1 + \dots + v_n$。级数$\sum_n v_n$在每一点收敛，因为它的各项被一个几何级数控制。设$F$为其和。则$|F| \le \tfrac13 \sum_n (\tfrac23)^{n-1} = 1$，且在$A$上$F = f$，因为在那里$|f - S_n| \to 0$。在$N$项之后，余项在每个点$X$处给出$|F - S_N| \le (\tfrac23)^N$。

还需证明$F$在点$x$处连续。设$\varepsilon > 0$，并选取$N$满足$(\tfrac23)^N < \varepsilon/3$。函数$S_N$连续，因此存在一个开集$W \ni x$，使得对任意$y \in W$均有$|S_N(y) - S_N(x)| < \varepsilon/3$。对于这样的$y$，
$$ |F(y) - F(x)| \le |F(y) - S_N(y)| + |S_N(y) - S_N(x)| + |S_N(x) - F(x)| < \varepsilon . $$
:::

::: lean thm:ury-tietze
:::

@fig:ury-tietze-steps展示了定义在两个区间上的函数前三个部分和。每一步均使用乌尔索恩引理一次，针对误差较大的两个闭集。

::: figure fig:ury-tietze-steps {fig=g1-ury-tietze-steps width=0.95}
部分和$S_1$、$S_2$与$S_3$出自@thm:ury-tietze的证明，对应闭集$A = [0, \tfrac32] \cup [\tfrac52, 4]$上的$f(x) = \sin 2x$，以粗线绘制。这里每个$v_n$都来自度量空间上的乌尔索恩函数。在$A$上，$S_n$的误差至多为$(\tfrac23)^n$；在$A$之外，每个$S_n$都是整条直线上的连续函数。
:::

这个限制可以去掉。对于取值于$\mathbb{R}$的函数，我们使用$\mathbb{R}$到$(-1, 1)$的同胚，再把延拓函数的值从$\pm 1$推离。

::: theorem thm:ury-tietze-unbounded (实值函数的延拓)
设$A$是正规空间$X$中的闭集，且$f \colon A \to \mathbb{R}$连续。则存在连续函数$F \colon X \to \mathbb{R}$，使得在$A$上有$F = f$。若$f$的取值在$(-1, 1)$中，则可选取取值在$(-1, 1)$中的$F$。
:::

::: proof
我们先证明第二个结论。由@thm:ury-tietze，$f$有连续延拓$G \colon X \to [-1, 1]$。集合$D = G^{-1}(\{ -1, 1 \})$是闭集，且与$A$不相交，因为在$A$上$|G| = |f| < 1$成立。若$D$为空，取$F = G$。否则，@thm:ury-urysohn给出连续函数$\varphi \colon X \to [0, 1]$，在$A$上$\varphi = 1$成立，在$D$上$\varphi = 0$成立。令$F = \varphi G$。则在$A$上有$F = G = f$。在$D$中的点处，$F = 0$；在其他点处，$|F| \le |G| < 1$。

对于第一个结论，设$h \colon \mathbb{R} \to (-1, 1)$为同胚$h(t) = t/(1 + |t|)$。用第二个结论把$h \circ f$延拓为$F' \colon X \to (-1, 1)$，并令$F = h^{-1} \circ F'$。
:::

::: lean thm:ury-tietze-unbounded
:::

到$\mathbb{R}^n$的映射，或到立方体$[0, 1]^J$的映射，可由@thm:spq-product-universal逐个坐标地进行延拓。并非所有目标空间都可行。圆$S^1$作为平面中的闭集，它的恒等映射不能连续延拓为从闭圆盘到$S^1$的映射。这一事实的证明要用代数拓扑的工具。

::: check chk:ury-tietze
1. 设$A = \{ 0, 1 \} \subseteq \mathbb{R}$，其中$f(0) = 1$，$f(1) = -1$。给出$f$到$\mathbb{R} \to [-1, 1]$的一个延拓。
2. @thm:ury-tietze的证明在哪里用到了$A$是闭集这一条件？
3. 在证明中，部分和$S_N$在$A$上不必等于$f$。为什么在那里有$F$等于$f$？
:::
