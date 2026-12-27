---
title: 密度
---

大多数区间映射不保持勒贝格测度。逻辑斯蒂映射$4x(1 - x)$把更多的点送到靠近$0$和$1$的地方，而不是中间。能否找到一个密度$\rho$，使该映射保持测度$\rho \, dm$？追踪质量：一步之后，靠近$y$的质量来自$y$的原像。

设$I \subseteq \mathbb{R}$是开区间，有界或无界。本节中，$T : I \to I$是分段单调且分段光滑的可测映射。这意味着存在可数个互不相交的开区间$I_1, I_2, \dots$，它们除了一个零测集外填满$I$；并且在每个$I_j$上，映射$T$是$C^1$的，且$T' \ne 0$。映射$T$在零测集上的取值不起作用。如果公式在那里给出的值落在$I$之外，就把它改为$I$中的任意一点。

::: definition def:mps-transfer (转移算子)
$T$的**转移算子**$\mathcal{L}$把可测函数$g : I \to [0, \infty]$或可积函数$g$映为
$$ \mathcal{L} g(y) = \sum_{Tx = y} \frac{g(x)}{\lvert T'(x) \rvert} , $$ {#eq:mps-transfer}
其中$x$遍取$y$在$\bigcup_j I_j$中的原像。
:::

N6 用$\mathcal{L}$表示勒贝格可测集构成的 σ-代数。在 N16 中，它始终是转移算子。

该映射把$x$处的一个短区间拉伸到$\lvert T'(x) \rvert$倍，因此它的密度应除以这个倍数。

::: proposition prop:mps-transfer (转移算子与不变密度)
设$f, g, \rho$是定义在$I$上的可测函数，取值于$[0, \infty)$。

1. 我们有 $\int (f \circ T) \, g \, dm = \int f \, \mathcal{L} g \, dm$。因此 $\mathcal{L} g$是测度 $g \, dm$在 $T$下的像的密度。对于任意符号的可积函数 $g$，有 $\lVert \mathcal{L} g \rVert_1 \le \lVert g \rVert_1$。
2. 映射 $T$ 在 $\mathcal{L} \rho = \rho$ 几乎处处保持测度 $\rho \, dm$。
:::

::: proof
1. 映射 $T : I_j \to T(I_j)$是开区间的$C^1$微分同胚。由@thm:cvar-change-of-variables与$y = Tx$，
$$ \int_{I_j} f(Tx) \, g(x) \, dx = \int_{T(I_j)} f(y) \, \frac{g(x_j(y))}{\lvert T'(x_j(y)) \rvert} \, dy , $$
其中$x_j(y)$是$y$在$I_j$中的原像。把这些方程相加。所有项都$\ge 0$，因此由@thm:mct-monotone可知，右边的和式与积分可以交换次序。这就是公式。取$f = 1_E$时，它说明$\int_{T^{-1}E} g \, dm = \int_E \mathcal{L} g \, dm$。若$g$可积，则$\int \mathcal{L} \lvert g \rvert \, dm = \int \lvert g \rvert \, dm$为有限值。因此@eq:mps-transfer中的级数对几乎每个$y$绝对收敛，且$\lvert \mathcal{L} g \rvert \le \mathcal{L} \lvert g \rvert$。
2. 由第1部分可知，对每个博雷尔集$E \subseteq I$，$T$恰好保持$\rho \, dm$，当且仅当$\int_E \mathcal{L} \rho \, dm = \int_E \rho \, dm$成立。若$\mathcal{L} \rho = \rho$几乎处处成立，则该条件成立。反过来，设它对每个$E$都成立，并取$E = \{ y : \mathcal{L}\rho(y) > \rho(y), \ \rho(y) \le n, \ \lvert y \rvert \le n \}$。右边有限，因此$\int_E (\mathcal{L} \rho - \rho) \, dm = 0$，且$E$是零测集。把$<$换成$>$，同样成立。令$n$增大。
:::

测度$\rho \, dm$在第二部分可能为无穷。若$\int \rho \, dm = 1$，则得到一个系统。

::: example ex:mps-logistic (逻辑斯蒂映射的两种方法)
设$Tx = 4x(1 - x)$在$(0, 1)$上，且$0 < y < 1$。则$y$的原像为$x = \frac12 (1 \pm \sqrt{1 - y})$，并且在$\lvert T'(x) \rvert = 4 \lvert 1 - 2x \rvert = 4 \sqrt{1 - y}$和$x(1 - x) = \frac{y}{4}$两处都有该值成立。设$\rho(x) = \frac{1}{\pi \sqrt{x(1 - x)}}$。则$\rho(x) = \frac{2}{\pi \sqrt{y}}$在两个原像处都成立。因此$\mathcal{L}\rho(y) = 2 \cdot \frac{2}{\pi \sqrt y} \cdot \frac{1}{4 \sqrt{1 - y}} = \rho(y)$。

第二种方法解释了这个公式。帐篷映射 $x \mapsto 1 - \lvert 1 - 2x \rvert$ 保持 $m$，因为每个区间的原像由两个长度为一半的区间组成。由 @prop:orb-tent-logistic 可知函数 $\psi(x) = \sin^2(\pi x / 2)$ 满足 $\psi \circ \text{tent} = T \circ \psi$。因此 $T$ 保持 $\psi_* m$。$\psi_* m$ 的密度是 $\psi^{-1}(t) = \frac{2}{\pi} \arcsin \sqrt t$ 的导数，且其值为 $\rho(t)$。参见 @prop:erg-logistic-density。
:::

::: example ex:mps-gauss (高斯映射)
设$Gx = \frac1x - \lfloor \frac1x \rfloor$在$(0, 1)$上，其中$Gx = 0$可以换成任意其他值。在$(\frac{1}{n+1}, \frac1n)$上的分支给出，对$n = 1, 2, \dots$，$y$的原像为$x = \frac{1}{n + y}$，且$\lvert G'(x) \rvert = x^{-2} = (n + y)^2$。取$\rho(x) = \frac{1}{\log 2} \cdot \frac{1}{1 + x}$。则
$$ \mathcal{L} \rho(y) = \frac{1}{\log 2} \sum_{n \ge 1} \frac{1}{(n + y)^2} \cdot \frac{n + y}{n + y + 1} = \frac{1}{\log 2} \sum_{n \ge 1} \left( \frac{1}{n + y} - \frac{1}{n + y + 1} \right) = \frac{1}{\log 2} \cdot \frac{1}{1 + y} . $$
因此$\rho$是不变密度，且$\int_0^1 \rho \, dm = 1$。第六章利用这个密度来计算连分数的数字。
:::

::: example ex:mps-golden (黄金映射)
设$\varphi = \frac{1 + \sqrt 5}{2}$，因此$\varphi^2 = \varphi + 1$且$\frac{1}{\varphi} = \varphi - 1$。映射$Tx = \varphi x \bmod 1$把$(0, \frac1\varphi)$映到$(0, 1)$，把$(\frac1\varphi, 1)$映到$(0, \frac1\varphi)$。我们要找这样一个密度：在第一个区间上取值为$a$，在第二个区间上取值为$b$。若$y < \frac1\varphi$，则它在每个区间里都有一个原像；若$y > \frac1\varphi$，则它只在第一个区间里有一个原像。所以$\mathcal{L}\rho = \rho$即$\frac{a + b}{\varphi} = a$和$\frac{a}{\varphi} = b$。两式都给出$a = \varphi b$。总质量$\frac{a}{\varphi} + b \left( 1 - \frac1\varphi \right) = b \left( 1 + \frac{1}{\varphi^2} \right)$为$1$。由此得到
$$ a = \frac{5 + 3 \sqrt 5}{10} = 1.1708\ldots , \qquad b = \frac{5 + \sqrt 5}{10} = 0.7236\ldots . $$ {#eq:mps-golden}
第一个区间的测度为$\frac{a}{\varphi} = b = 0.7236\ldots$，而它的长度只有$\frac1\varphi = 0.6180\ldots$。
:::

@fig:mps-densities表明，轨道的直方图服从不变密度。对于遍历系统，第三章证明了这一点对几乎每条轨道都成立。本章把它用于逻辑斯蒂映射，第六章则证明高斯映射是遍历的。根据雷尼（Rényi）的一个定理@renyi1957，黄金映射是遍历的；这里不给出证明。直线上的布尔映射$Tx = x - \frac1x$保持勒贝格测度$m$，因为$\mathcal{L} 1 = 1$（@exr:mps-boole）。

::: figure fig:mps-densities {fig=n16-mps-densities width=1.0}
三条不变密度曲线，以及每种映射一条由$2 \cdot 10^5$个点组成的轨道的直方图。左：逻辑斯蒂映射。中：高斯映射。右：黄金映射。
:::

::: check chk:mps-density
1. 求$\mathcal{L}1$的二倍映射及$x \mapsto x^2$在$(0, 1)$上的值。
2. 证明 $\mathcal{L}\big( (f \circ T) \, g \big) = f \, \mathcal{L}g$。
3. 方程 $\mathcal{L}\rho = \rho$对每个映射都有解 $\rho = 0$。这说明了什么？
:::
