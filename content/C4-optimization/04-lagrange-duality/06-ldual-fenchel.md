---
title: Fenchel 对偶
---

许多问题可以写成两个凸函数之和：一个对应数据，一个对应答案的结构。带惩罚项的最小二乘就是一个例子。W. Fenchel 在1949年给出了这类和的对偶形式，用共轭函数代替拉格朗日函数 [@fenchel1949]。它只是拉格朗日对偶的一种特例，证明只需一次代换。

## 定理

::: theorem thm:ldual-fenchel (Fenchel 对偶) {lean="none: the equality of the two values needs a separation argument that Mathlib does not have in this form"}
设$f \colon \mathbb{R}^n \to \mathbb{R}$和$g \colon \mathbb{R}^m \to \mathbb{R}$为凸函数，并设$A$为$m \times n$矩阵。令
$$ p^* = \inf_x \big( f(x) + g(Ax) \big) , \qquad d^* = \sup_y \big( -f^*(A^{\mathsf T} y) - g^*(-y) \big) . $$ {#eq:ldual-fenchel}
则$d^* \le p^*$。如果$p^*$有限，则$d^* = p^*$，且上确界可以取到。
:::

::: proof
*弱对偶性。* 对$f$和$g$分别用 Fenchel–Young 不等式@eq:cvxf-fenchel-young，
$$ f(x) + f^*(A^{\mathsf T} y) \ge \langle A^{\mathsf T} y, x \rangle = \langle y, Ax \rangle , \qquad g(Ax) + g^*(-y) \ge -\langle y, Ax \rangle . $$
将两个不等式相加。然后 $f(x) + g(Ax) \ge -f^*(A^{\mathsf T} y) - g^*(-y)$ 对所有 $x$ 和 $y$ 成立。

*强对偶性。* 给内点$Ax$起个名字：在$(x, z)$上最小化$f(x) + g(z)$，满足$Ax - z = 0$。这个问题的值为$p^*$。它的目标函数是凸的且取实值，约束只有方程，其各行$(A, -I)$线性无关。没有不等式约束，且点$(0, 0)$是可行的，因此@thm:ldual-strong-duality适用。它的拉格朗日函数是$f(x) + g(z) + \langle \nu, Ax - z \rangle$，下确界可拆成两部分：
$$ \inf_x \big( f(x) + \langle A^{\mathsf T} \nu, x \rangle \big) = -f^*(-A^{\mathsf T} \nu) , \qquad \inf_z \big( g(z) - \langle \nu, z \rangle \big) = -g^*(\nu) . $$
所以$q(\nu) = -f^*(-A^{\mathsf T} \nu) - g^*(\nu)$，这就是@eq:ldual-fenchel中取$y = -\nu$时的函数。定理给出$d^* = p^*$以及一个对偶最优$\nu^*$。
:::

问题 @eq:ldual-fenchel 的配对是 **Fenchel 对偶**。不等式 $d^* \le p^*$ 恒成立，但等号成立需要满足一个条件。对于取值为 $+\infty$ 的问题 $f$ 和 $g$，该条件是存在一点 $x$ 位于 $\operatorname{dom} f$ 的相对内部，且 $Ax$ 位于 $\operatorname{dom} g$ 的相对内部 [@rockafellar1970, 第31节]。因此，可以把约束写成 $f$ 和 $g$ 中的指示函数（@def:cvxf-indicator）。

弱对偶证明中两个不等式取等号的情况，给出了最优性条件。一对 $(x^*, y^*)$ 满足 $f(x^*) + g(Ax^*) = -f^*(A^{\mathsf T} y^*) - g^*(-y^*)$，当且仅当两个 Fenchel-Young 不等式都取等号；由 @prop:cvxf-fenchel-young-equality，这等价于
$$ A^{\mathsf T} y^* \in \partial f(x^*) , \qquad -y^* \in \partial g(A x^*) . $$ {#eq:ldual-fenchel-kkt}
这些就是变量为 $z$ 的问题的 KKT 条件。

@fig:ldual-fenchel 给出了 $n = m = 1$ 和 $A = 1$ 情形下的定理。原问题的值是 $-g$ 的图像到 $f$ 的图像的最小竖直距离。对于斜率 $y$，数 $-f^*(y)$ 是斜率为 $y$、位于 $f$ 下方的直线中最大的截距，而 $g^*(-y)$ 是斜率为 $y$、位于 $-g$ 上方的直线中最小的截距。因此，斜率 $y$ 处的对偶值，是把两个图像分开的两条平行线之间的竖直距离。对偶问题求的是竖直宽度最大的带状区域。

::: figure fig:ldual-fenchel {fig=c4-ldual-fenchel width=0.75}
$f(x) = x^2$ 和 $-g(x) = -\frac12 (x - 3)^2$ 的图像。它们之间的最小竖直距离是 $3$，在 $x = 1$ 处取得。斜率为 $y^* = 2$ 的两条虚线 $t = 2x - 1$ 和 $t = 2x - 4$ 分别在 $x = 1$ 处与图像相切，并位于两图像之间。它们的竖直距离也是 $3$。
:::

## 三个对偶问题

*范数逼近。* 对任意范数，在 $x$ 上最小化 $\lVert Ax - b \rVert$。取 $f = 0$ 和 $g(z) = \lVert z - b \rVert$。$f = 0$ 的共轭函数在 $0$ 处取 $0$，在其他处取 $+\infty$；当 $\lVert w \rVert_* \le 1$ 时它取 $g^*(w) = \langle b, w \rangle$，否则取 $+\infty$。因此，对偶问题是
$$ \text{maximize } \langle b, y \rangle \quad \text{subject to} \quad A^{\mathsf T} y = 0 , \quad \lVert y \rVert_* \le 1 . $$
对于欧几里得范数，当残差不为零时，条件 @eq:ldual-fenchel-kkt 给出 $y^* = (b - A x^*) / \lVert b - A x^* \rVert$，而 $A^{\mathsf T} y^* = 0$ 就是最小二乘的正规方程 $A^{\mathsf T} (b - A x^*) = 0$。

*lasso。* 在 $\tau > 0$ 下最小化 $\frac12 \lVert Ax - b \rVert^2 + \tau \lVert x \rVert_1$。1-范数项使 $x$ 的许多分量变为 $0$，统计学中因此使用它。取 $f(x) = \tau \lVert x \rVert_1$ 和 $g(z) = \frac12 \lVert z - b \rVert^2$。那么 $f^*$ 是 $\{ w : \lVert w \rVert_\infty \le \tau \}$ 的指示函数，且 $g^*(-y) = \frac12 \lVert y \rVert^2 - \langle b, y \rangle$。对偶问题是
$$ \text{maximize } \langle b, y \rangle - \tfrac12 \lVert y \rVert^2 \quad \text{subject to} \quad \lVert A^{\mathsf T} y \rVert_\infty \le \tau . $$ {#eq:ldual-lasso-dual}
目标函数是 $\frac12 \lVert b \rVert^2 - \frac12 \lVert y - b \rVert^2$，所以 $y^*$ 是 $b$ 到多面体上的投影。@eq:ldual-fenchel-kkt 的第二个条件给出 $y^* = b - A x^*$，即残差。第一个条件说明 $\lvert (A^{\mathsf T} y^*)_i \rvert \le \tau$，并且在 $x^*_i \ne 0$ 处取等号。特别地，$x^* = 0$ 是解，当且仅当 $y^* = b$ 对偶可行，也就是当 $\lVert A^{\mathsf T} b \rVert_\infty \le \tau$ 时。由此可以得到使 lasso 返回零向量的最小 $\tau$。第10章的近端方法用来解原问题，对偶间隙告诉它们何时停止。

*光滑对偶。* 如果 $f$ 是 $\mu$-强凸的，那么它的共轭函数可微，并且是 $\frac1\mu$-光滑的，如 @sec:cvxf-conjugate 所述。于是对偶函数 $-f^*(A^{\mathsf T} y) - g^*(-y)$ 有一部分是光滑的，并且 $f(x) - \langle A^{\mathsf T} y, x \rangle$ 的最小值点 $x(y) = \nabla f^*(A^{\mathsf T} y)$ 有公式可求。对于 $f(x) = \frac12 \lVert x \rVert^2$，这个公式是 $x(y) = A^{\mathsf T} y$。第10章在对偶问题上使用的梯度法就利用这一点。

::: check chk:ldual-fenchel
求“在 $x \in \mathbb{R}$ 上最小化 $\frac12 x^2 + \lvert x - 1 \rvert$”的 Fenchel 对偶问题，其中 $A = 1$。解这两个问题，并比较它们的值。
:::
