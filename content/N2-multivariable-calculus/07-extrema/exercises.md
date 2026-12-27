---
title: 练习
---

::: exercise exr:ext-critical-practice {level=1}
求每个函数的临界点，并判断每个临界点是局部极小点、局部极大点还是鞍点。

1. $f(x, y) = x^2 + xy + y^2 - 3y$.
2. $f(x, y) = x^3 + y^3 - 3xy$.
3. $f(x, y) = x^3 - 12x + y^2 + 4y$.
:::

::: exercise exr:ext-definiteness-practice {level=1}
判断每一个对称矩阵是正定、负定、不定还是半定的。

1. $\begin{bmatrix} 3 & 1 \\ 1 & 2 \end{bmatrix}$
2. $\begin{bmatrix} -1 & 2 \\ 2 & -5 \end{bmatrix}$
3. $\begin{bmatrix} 1 & 3 \\ 3 & 4 \end{bmatrix}$
4. $\begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix}$
:::

::: exercise exr:ext-compact-practice {level=1}
1. 在闭圆盘$x^2 + y^2 \le 4$上，求$f(x, y) = x^2 + y^2 - 2x$的最大值和最小值，以及$f$取到这些值的点。
2. 在闭单位圆盘上对$f(x, y) = x + 2y$做同样的计算。
:::

::: exercise exr:ext-convex-practice {level=1}
下列函数中，哪些在$\mathbb{R}^2$上是凸的？哪些是严格凸的？

1. $x^2 + xy + y^2$.
2. $e^{x + y}$.
3. $x^2 - y^2$.
4. $\sqrt{x^2 + y^2}$.
:::

::: exercise exr:ext-descent-practice {level=1}
设 $f(x, y) = x^2 + 3y^2$。

1. 用固定步长$t = 0.1$从$(1, 1)$进行两次梯度下降。
2. 对于哪些固定的步长 $t > 0$，该方法能从任意初值收敛到 $(0, 0)$？
3. 按@eq:ext-descent-rate，哪种固定步长最佳？此时因子是多少？
:::

::: exercise exr:ext-triangle {level=2}
设$T$为顶点是$(0, 0)$、$(6, 0)$和$(0, 6)$的闭三角形，并设$f(x, y) = xy(4 - x - y)$。求$f$在$T$上的最大值和最小值，以及$f$取到这两个值的点。
:::

::: exercise exr:ext-two-by-two-from-general {level=2}
本题通过特征值，从@thm:second-derivative-test-rn导出@prop:two-by-two-test，代替了@prop:ext-two-by-two-forms的配方法。

1. 设 $H = \begin{bmatrix} a & b \\ b & c \end{bmatrix}$ 的特征值为 $\lambda_1$ 和 $\lambda_2$。证明 $\lambda_1 \lambda_2 = ac - b^2$ 和 $\lambda_1 + \lambda_2 = a + c$。
2. 设 $D = ac - b^2 > 0$。证明 $a$ 和 $c$ 同号，且两个特征值均有此符号。
3. 推导@prop:two-by-two-test的第1至第3部分。
:::

::: exercise exr:ext-degenerate {level=2}
每个函数在原点处都有一个临界点，且$D = 0$。分别判断每种情况中原点是严格局部极小点、非严格的局部极小点，还是鞍点。

1. $x^2 y^2$.
2. $x^4 + y^4 - 4x^2$.
3. $(x + y)^2 + y^4$.
4. $x^3 + y^3$.
:::

::: exercise exr:ext-descent-quadratic {level=2}
设$A$为对称正定$n \times n$矩阵，设$\mathbf{b} \in \mathbb{R}^n$，且设$f(\mathbf{x}) = \tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x} - \mathbf{b}^{\mathsf T}\mathbf{x}$，最小点为$\mathbf{x}^* = A^{-1}\mathbf{b}$。

1. 证明固定步长$t$的梯度下降满足$\mathbf{x}_{k+1} - \mathbf{x}^* = (I - tA)(\mathbf{x}_k - \mathbf{x}^*)$。
2. 推导出该方法从任意初值开始都收敛当且仅当$0 < t < 2/\lambda_{\max}$。
3. 设 $A = \operatorname{diag}(2, 8)$。求收敛步长的范围、最佳步长及其倍数。有多少步可将误差除以 $10^{6}$？
:::

::: exercise exr:ext-hessian-necessary {level=2}
设$U \subseteq \mathbb{R}^n$为开集，设$f \colon U \to \mathbb{R}$属于$C^2$类，且$f$在$\mathbf{a}$处有局部极小值。

1. 证明$\nabla f(\mathbf{a}) = \mathbf{0}$，并说明$H_f(\mathbf{a})$是半正定的。使用$\varphi(t) = f(\mathbf{a} + t\mathbf{h})$。
2. 用$x^2 + y^3$证明逆命题不成立：Hessian矩阵半正定的临界点未必是局部极小点。
:::

::: exercise exr:ext-distance-lines {level=2}
设$L_1$是$\mathbb{R}^3$中过点$t(1, 1, 0)$的直线，$L_2$是过点$(1, 0, 0) + s(0, 1, 1)$的直线，其中$s, t \in \mathbb{R}$。

1. 求$L_1$上一点与$L_2$上一点之间的最小距离。做法是：把距离的平方看作$(s, t)$的函数，再求其最小值。
2. 证明：连接两个最近点的线段与两条直线都垂直。
3. 请说明临界点是全局最小值的理由，不使用二阶导数检验。
:::

::: exercise exr:ext-second-test-full {level=3}
本题用拉格朗日余项形式（@eq:hder-taylor-lagrange）代替皮亚诺余项形式，再次证明@thm:second-derivative-test-rn的第1部分和第3部分。设$f$、$\mathbf{a}$、$H = H_f(\mathbf{a})$如同定理中所述。对矩阵$B$，记$\lVert B \rVert_F = \big(\sum_{i,j} b_{ij}^2\big)^{1/2}$。

1. 证明对每个$n \times n$矩阵$B$，均有$|\mathbf{h}^{\mathsf T} B \mathbf{h}| \le \lVert B \rVert_F \lVert \mathbf{h} \rVert^2$。利用@prop:operator-norm-bound及柯西-施瓦茨不等式。
2. 设$H$是正定矩阵，$m$如@lem:ext-definite-bound所示。证明存在$\delta > 0$，使得对所有$\mathbf{h}$和所有$\mathbf{c} \in B(\mathbf{a}, \delta)$，都有$\mathbf{h}^{\mathsf T} H_f(\mathbf{c}) \mathbf{h} \ge \tfrac{m}{2} \lVert \mathbf{h} \rVert^2$。
3. 由此推出：对$\lVert \mathbf{h} \rVert < \delta$，$f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) \ge \tfrac{m}{4} \lVert \mathbf{h} \rVert^2$。
4. 设$H$是不定矩阵，且$\mathbf{u}^{\mathsf T} H \mathbf{u} > 0$。用同样的方法，不用 N1 中的检验，证明对所有小的$t \ne 0$，都有$f(\mathbf{a} + t\mathbf{u}) > f(\mathbf{a})$。
5. 第2部分对整个球$B(\mathbf{a}, \delta)$上的 Hessian 矩阵说了什么？由此得出$f$在此球上是严格凸的。
:::

::: exercise exr:ext-least-squares-line {level=3}
设四个点$(t_i, y_i)$分别为$(0, 1)$、$(1, 2)$、$(2, 2)$和$(3, 4)$。

1. 设 $E(c, d) = \sum_{i=1}^{4} (c + dt_i - y_i)^2$。写出方程 $\partial E/\partial c = 0$ 和 $\partial E/\partial d = 0$，并证明它们是矩阵 $A$ 的行 $(1, t_i)$ 对应的 A1 的正规方程 $A^{\mathsf T}A\mathbf{x} = A^{\mathsf T}\mathbf{y}$。
2. 解这两个方程，并求$E$的最小值。
3. 用@prop:two-by-two-test，证明临界点是严格局部极小值点，并说明它为什么也是全局最小值点。
4. 与 A1 中回归线的公式（@prop:regression-line）对照，检验这个结果。
:::

::: exercise exr:ext-one-critical-point {level=3}
设$f(x, y) = x^2 + y^2(1 + x)^3$定义在$\mathbb{R}^2$上。

1. 证明$f$的唯一临界点是原点，且它是一个严格局部极小值点。
2. 证明原点不是全局最小值。
3. 设$g \colon \mathbb{R} \to \mathbb{R}$可导，且只有一个临界点$c$，$g$在该点处取得严格局部极小值。证明对所有$x \ne c$，都有$g(x) > g(c)$。因此，在一元情形中，不可能出现第1部分和第2部分中的情形。
:::

::: exercise exr:ext-strongly-convex {level=3}
设$f \colon \mathbb{R}^n \to \mathbb{R}$属于类$C^2$，且$m > 0$在$\mathbf{h}^{\mathsf T} H_f(\mathbf{x}) \mathbf{h} \ge m \lVert \mathbf{h} \rVert^2$下对所有$\mathbf{x}$和$\mathbf{h}$成立。

1. 证明：对所有$\mathbf{x}$和$\mathbf{y}$，$f(\mathbf{y}) \ge f(\mathbf{x}) + \nabla f(\mathbf{x}) \cdot (\mathbf{y} - \mathbf{x}) + \tfrac{m}{2} \lVert \mathbf{y} - \mathbf{x} \rVert^2$。
2. 证明$f$是强制的，并且恰有一个最小值点$\mathbf{x}^*$。
3. 证明：对每个$\mathbf{x}$，都有$\lVert \mathbf{x} - \mathbf{x}^* \rVert \le \lVert \nabla f(\mathbf{x}) \rVert / m$。因此，梯度小意味着$\mathbf{x}$靠近最小值点。
4. 函数$x^4 + y^4$是严格凸的。证明它不具有这样的$m$，并且第3部分中的界在原点附近对它不成立。
:::

::: exercise exr:ext-mountain-pass {level=4 source=courant1950}
设$f \colon \mathbb{R}^n \to \mathbb{R}$是$C^1$类函数，且是强制的，在两点$\mathbf{p} \ne \mathbf{q}$处各有严格局部极小值。把$f$看作地面的高度。从一个山谷走到另一个山谷，必须翻过一道山脊，而穿越山脊的最低处就是山口。本题证明$f$还有第三个临界点，其高度就是山口的高度。设$\Gamma$为所有满足$\boldsymbol{\gamma} \colon [0, 1] \to \mathbb{R}^n$且满足$\boldsymbol{\gamma}(0) = \mathbf{p}$和$\boldsymbol{\gamma}(1) = \mathbf{q}$的连续路径组成的集合，并令
$$ c = \inf_{\boldsymbol{\gamma} \in \Gamma} \ \max_{0 \le s \le 1} f\big(\boldsymbol{\gamma}(s)\big) . $$

1. 选取$r > 0$，使得对$0 < \lVert \mathbf{x} - \mathbf{p} \rVert \le r$，有$r < \lVert \mathbf{q} - \mathbf{p} \rVert$和$f(\mathbf{x}) > f(\mathbf{p})$。证明$\Gamma$中的每条路径都与球面$\lVert \mathbf{x} - \mathbf{p} \rVert = r$相交。由此推出$c > \max\big(f(\mathbf{p}), f(\mathbf{q})\big)$。
2. 证明集合$K = \{\mathbf{x} : f(\mathbf{x}) \le c + 1\}$是紧集，且每条满足$\max f \circ \boldsymbol{\gamma} \le c + 1$的路径都位于$K$内。
3. 假设$f$没有函数值为$c$的临界点。证明存在$\varepsilon > 0$和$\alpha > 0$，使得只要$|f(\mathbf{x}) - c| \le \varepsilon$成立，就有$\lVert \nabla f(\mathbf{x}) \rVert \ge \alpha$。使用@thm:bolzano-weierstrass-rn。
4. 在同一假设下，用映射$\mathbf{x} \mapsto \mathbf{x} - \tau \rho(\mathbf{x}) \nabla f(\mathbf{x})$形变一条满足$\max f \circ \boldsymbol{\gamma} < c + \eta$的路径。其中$\rho$是取值于$[0, 1]$的连续函数，在$f \ge c - \varepsilon/2$处等于1，在$f \le c - \varepsilon$处等于0，且$\tau, \eta > 0$很小。证明新路径位于$\Gamma$中，并且满足$\max f < c$。这与$c$的定义矛盾，所以$f$有一个函数值为$c$的临界点，且它不同于$\mathbf{p}$和$\mathbf{q}$。
5. 求$f(x, y) = (x^2 - 1)^2 + y^2$的三个临界点、值$c$，以及第三个点的类型。
:::

## 讨论一下

- $\mathbb{R}^n$中的费马法则源自沿每一轴的一元费马法则。二阶导数检验需要同时考虑所有方向。证明中究竟在何处使用了多个方向？
- 皮亚诺的例子在每条过原点的直线上都有严格最小值，但整体上没有最小值。在多变量情形中，如果每次只检查一条直线，这个例子让你对如何检验一个命题有些什么体会？
- 在紧集上，可以通过比较函数值来找出极值，无需使用二阶导数检验。在什么情况下仍需对临界点进行分类？
- 梯度下降法仅使用梯度。为何在狭窄山谷中进展缓慢？什么额外信息能帮助它直接到达底部？
