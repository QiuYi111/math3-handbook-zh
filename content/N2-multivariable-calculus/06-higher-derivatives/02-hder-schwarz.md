---
title: 施瓦茨定理
---

为什么$f_{xy}$和$f_{yx}$应该相等？两者都衡量沿一个方向的斜率如何随沿另一方向的移动而变化。同一个量同时包含两者。固定一点$(a, b)$和小的数$h, k \ne 0$，并令
$$ S(h, k) = f(a + h, b + k) - f(a + h, b) - f(a, b + k) + f(a, b) . $$ {#eq:hder-double-difference}
它是在矩形的四个顶点处$f$的值之和，各项依次带符号$+$和$-$，如@fig:hder-mixed-partials所示。

::: figure fig:hder-mixed-partials {fig=n2-mixed-partials width=0.55}
二阶差分 $S(h, k)$。角点 $(a + h, b + k)$ 和 $(a, b)$ 处的函数 $f$ 值带符号 $+$，另两个角点处的值带符号 $-$。按列分组，得到$y$的差分的$x$的差分；按行分组，得到$x$的差分的$y$的差分。
:::

按列分组四项。取 $g(x) = f(x, b + k) - f(x, b)$，得到 $S(h, k) = g(a + h) - g(a)$，即$y$的差分的$x$的差分。再按行分组。取 $q(y) = f(a + h, y) - f(a, y)$，得到 $S(h, k) = q(b + k) - q(b)$，即$x$的差分的$y$的差分。除以 $hk$ 后，若极限存在，第一种形式趋于 $f_{xy}$，第二种趋于 $f_{yx}$。该定理说明何时极限存在。

::: theorem thm:schwarz (施瓦茨定理) {lean="none: this library has it only for a function whose derivative is differentiable at the point, which is a stronger condition"}
设$U \subseteq \mathbb{R}^2$为开集，设$f \colon U \to \mathbb{R}$，且设$(a, b) \in U$。假设$f_x$、$f_y$、$f_{xy}$和$f_{yx}$在$U$上存在，且$f_{xy}$与$f_{yx}$在$(a, b)$处连续。则
$$ f_{xy}(a, b) = f_{yx}(a, b) . $$
:::

::: proof
取$r > 0$，使正方形 $[a - r, a + r] \times [b - r, b + r]$ 包含在 $U$ 中，并令 $0 < |h|, |k| < r$。

取第一种分组，即 $S(h, k) = g(a + h) - g(a)$，其中 $g(x) = f(x, b + k) - f(x, b)$。函数 $g$ 在 $a$ 与 $a + h$ 之间可导，且 $g'(x) = f_x(x, b + k) - f_x(x, b)$。由中值定理（@thm:mean-value），存在介于 $a$ 与 $a + h$ 之间的$\xi$，使得
$$ S(h, k) = h \, \big( f_x(\xi, b + k) - f_x(\xi, b) \big) . $$
函数 $y \mapsto f_x(\xi, y)$ 的导数为 $f_{xy}(\xi, y)$。再次应用中值定理，存在介于 $b$ 与 $b + k$ 之间的$\eta$，使得
$$ S(h, k) = hk \, f_{xy}(\xi, \eta) . $$
按第二种分组，同样可得到矩形中的点 $(\xi', \eta')$，满足 $S(h, k) = hk \, f_{yx}(\xi', \eta')$。所以
$$ f_{xy}(\xi, \eta) = f_{yx}(\xi', \eta') . $$
现在令 $h = k \to 0$。两个点都趋于 $(a, b)$，因为它们都在以 $(a, b)$ 和 $(a + h, b + k)$ 为顶点的矩形内。由于 $f_{xy}$ 和 $f_{yx}$ 在 $(a, b)$ 处连续，左边趋于 $f_{xy}(a, b)$，右边趋于 $f_{yx}(a, b)$。所以两个极限相等。
:::

在$n$元情形中，有两个坐标分别充当$x$和$y$，其余坐标保持不变。因此，只要两个混合偏导数在 $\mathbf{a}$ 处都连续，该定理就给出 $\partial_j \partial_i f(\mathbf{a}) = \partial_i \partial_j f(\mathbf{a})$。

::: proposition prop:hessian-symmetric (Hessian 矩阵是对称的)
设$U \subseteq \mathbb{R}^n$为开集，$f \colon U \to \mathbb{R}$在$U$上有连续的二阶偏导数。则对每个 $\mathbf{a} \in U$，$H_f(\mathbf{a})$是对称矩阵。
:::

::: proof
第$(i, j)$项是$\partial_j \partial_i f(\mathbf{a})$，第$(j, i)$项是$\partial_i \partial_j f(\mathbf{a})$。把其他坐标固定在 $\mathbf{a}$ 处，由 $f$ 得到只含 $x_i$ 和 $x_j$ 的函数，再对它应用 @thm:schwarz。
:::

::: lean prop:hessian-symmetric
:::

连续性不能省去。下一个例子出自佩亚诺。

::: example ex:hder-peano-counterexample (不同的混合偏导数)
设
$$ f(x, y) = \frac{xy(x^2 - y^2)}{x^2 + y^2} \quad \text{for } (x, y) \ne (0, 0), \qquad f(0, 0) = 0 . $$
对于$(x, y) \ne (0, 0)$，商法则给出
$$ f_x(x, y) = \frac{y(x^4 + 4x^2 y^2 - y^4)}{(x^2 + y^2)^2} , \qquad f_y(x, y) = \frac{x(x^4 - 4x^2 y^2 - y^4)}{(x^2 + y^2)^2} . $$
在原点，$f(x, 0) = 0$且$f(0, y) = 0$，因此 $f_x(0, 0) = f_y(0, 0) = 0$。于是公式给出：对所有 $y$，$f_x(0, y) = -y$；对所有 $x$，$f_y(x, 0) = x$。所以
$$ f_{xy}(0, 0) = \frac{d}{dy} (-y) = -1 , \qquad f_{yx}(0, 0) = \frac{d}{dx} \, x = 1 . $$
该函数属于$C^1$类：由于 $|x^4 + 4x^2y^2 - y^4| \le 3(x^2 + y^2)^2$，我们有 $|f_x(x, y)| \le 3|y|$；同理 $|f_y(x, y)| \le 3|x|$。因此两个偏导数在原点处都连续。在原点以外，经过更长的计算可得
$$ f_{xy}(x, y) = f_{yx}(x, y) = \frac{(x^2 - y^2)(x^4 + 10x^2y^2 + y^4)}{(x^2 + y^2)^3} . $$
它在 $x$ 轴上为 $1$，在 $y$ 轴上为 $-1$，所以在原点处没有极限。@thm:schwarz不适用，其结论失效。@fig:hder-schwarz-counterexample展示了图像和两条斜率。
:::

::: figure fig:hder-schwarz-counterexample {fig=n2-schwarz-counterexample width=0.95}
佩亚诺的例子。(a) $f(x, y) = xy(x^2 - y^2)/(x^2 + y^2)$ 在以原点为中心的正方形区域上的图像；它在原点处一阶平坦。(b) 混合偏导数背后的两个函数：$f_x(0, y) = -y$的斜率为$-1$，因此 $f_{xy}(0, 0) = -1$；而$f_y(x, 0) = x$的斜率为$1$，因此 $f_{yx}(0, 0) = 1$。
:::

::: check chk:hder-schwarz
1. 计算 $S(h, k)$ 在 $f(x, y) = xy$ 中于 $(0, 0)$ 的值，并除以 $hk$。
2. 在@ex:hder-peano-counterexample中，从偏导数的定义出发，检查公式$f_x(0, y) = -y$，不使用$f_x$的一般公式。
:::
