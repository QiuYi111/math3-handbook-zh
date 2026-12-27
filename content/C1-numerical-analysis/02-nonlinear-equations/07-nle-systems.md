---
title: 方程组
---

圆$x^2 + y^2 = 4$和抛物线$y = x^2 - 1$交于两点。要找到靠近$(1, 1)$的那个交点，必须解含两个未知数的两个方程，即$\mathbf{f}(\mathbf{x}) = \mathbf{0}$，其中
$$ \mathbf{f}(x, y) = \begin{pmatrix} x^2 + y^2 - 4 \\ x^2 - y - 1 \end{pmatrix} . $$
二分法在平面中没有对应形式，但不动点迭代法和牛顿法可以推广。

## $\mathbb{R}^n$中的不动点

::: proposition prop:nle-contraction-rn (范数下的压缩映射)
设$\lVert \cdot \rVert$是$\mathbb{R}^n$上的范数，$D \subseteq \mathbb{R}^n$是闭集，且$\mathbf{g} : D \to D$满足$\lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$，其中$L < 1$。那么$\mathbf{g}$在$D$中恰有一个不动点$\mathbf{p}$，并且对任意$\mathbf{x}_0 \in D$，点列$\mathbf{x}_{n + 1} = \mathbf{g}(\mathbf{x}_n)$满足$\lVert \mathbf{x}_n - \mathbf{p} \rVert \le L^n \lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert / (1 - L)$。
:::

::: proof
由归纳法得$\lVert \mathbf{x}_{k + 1} - \mathbf{x}_k \rVert \le L^k \lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert$。对几何级数求和，得到$\lVert \mathbf{x}_m - \mathbf{x}_n \rVert \le L^n \lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert / (1 - L)$，其中$m > n$。因此该点列是柯西列，且收敛到极限$\mathbf{p}$；由于$D$是闭集，该极限属于$D$。因为$\mathbf{g}$连续，所以$\mathbf{p} = \mathbf{g}(\mathbf{p})$。在$m \to \infty$中取极限即得上界。若有两个不动点，则它们满足$\lVert \mathbf{p} - \mathbf{q} \rVert \le L \lVert \mathbf{p} - \mathbf{q} \rVert$，因此二者相等。
:::

::: lean prop:nle-contraction-rn
:::

这就是$\mathbb{R}^n$上的@thm:cmap-banach，而且范数的选择很重要。由行$(0.5, 1)$和$(0, 0.5)$定义的映射$\mathbf{g}(\mathbf{x}) = A \mathbf{x}$满足$\lVert A \rVert_\infty = 1.5$。但在范数$\max(\lvert x_1 \rvert, 4 \lvert x_2 \rvert)$下，它是压缩映射，压缩常数为$L = 0.75$，因为$\lvert 0.5 x_1 + x_2 \rvert \le 0.5 \lVert \mathbf{x} \rVert + \lVert \mathbf{x} \rVert/4$。

## 方程组的牛顿法

在$\mathbf{x}_n$附近，有$\mathbf{f}(\mathbf{x}_n + \mathbf{s}) \approx \mathbf{f}(\mathbf{x}_n) + J_{\mathbf{f}}(\mathbf{x}_n) \mathbf{s}$，其中@def:jacobian-matrix表示雅可比矩阵。把右端设为$\mathbf{0}$，即可得到这一步。

::: definition def:nle-newton-system (方程组的牛顿法)
设$\mathbf{f} : D \to \mathbb{R}^n$在开集$D \subseteq \mathbb{R}^n$上可微。**方程组的牛顿法**求解线性方程组
$$ J_{\mathbf{f}}(\mathbf{x}_n) \, \mathbf{s}_n = -\mathbf{f}(\mathbf{x}_n) $$ {#eq:nle-newton-system}
并且取 $\mathbf{x}_{n + 1} = \mathbf{x}_n + \mathbf{s}_n$，只要 $J_{\mathbf{f}}(\mathbf{x}_n)$ 可逆。
:::

::: lean def:nle-newton-system
:::

每一步的成本为：计算一个$\mathbf{f}$值，计算一个含$n^2$个元素的雅可比矩阵，以及用高斯消元法求解一个线性方程组，约需$\tfrac23 n^3$次运算（第7章）。下面是 Go 程序，以步长的最大范数为检验标准：

```go file=examples/C1/roots/system.go region=newton-system
x := xs[n]
fx := F(x)
for i := range fx {
    fx[i] = -fx[i]
}
s := Solve(J(x), fx) // J(x) s = -F(x)
xn := make([]float64, len(x))
size := 0.0
for i := range x {
    xn[i] = x[i] + s[i]
    size = math.Max(size, math.Abs(s[i]))
}
xs = append(xs, xn)
if size <= tol {
    break
}
```

反例：先固定$y$求解$x$，再固定$x$求解$y$，这并非牛顿法。该方法忽略了未知量之间的耦合，在一般情况下仅线性收敛。

::: theorem thm:nle-newton-system (牛顿法在系统中的局部收敛性) {lean="none: the proof needs the mean value inequality for the Jacobian matrix and the Banach lemma on inverses at each step, and it is long"}
设$\mathbf{f}$在开凸集$D$上连续可微，且满足$\mathbf{f}(\mathbf{p}) = \mathbf{0}$。使用欧几里得范数及其矩阵范数。设$J = J_{\mathbf{f}}$在$D$上满足$\lVert J(\mathbf{p})^{-1} \rVert \le \beta$和$\lVert J(\mathbf{x}) - J(\mathbf{y}) \rVert \le \gamma \lVert \mathbf{x} - \mathbf{y} \rVert$。设以$\mathbf{p}$为中心、半径为$r < 1/(2 \beta \gamma)$的球$B$包含于$D$中。则从任意$\mathbf{x}_0 \in B$出发，牛顿法保持在$B$内，收敛至$\mathbf{p}$，且$\mathbf{e}_n = \mathbf{x}_n - \mathbf{p}$成立。
$$ \lVert \mathbf{e}_{n + 1} \rVert \le 2 \beta \gamma \lVert \mathbf{e}_n \rVert^2 . $$ {#eq:nle-newton-system-bound}
:::

::: proof
对任意$\mathbf{x} \in B$，令$E = J(\mathbf{p})^{-1} (J(\mathbf{p}) - J(\mathbf{x}))$。则$\lVert E \rVert \le \beta \gamma r < \tfrac12$且$J(\mathbf{x}) = J(\mathbf{p})(I - E)$。由@prop:man-neumann可知$J(\mathbf{x})$可逆，且$\lVert J(\mathbf{x})^{-1} \rVert \le \beta/(1 - \tfrac12) = 2\beta$。

设 $\mathbf{x}_n \in B$。由 @eq:nle-newton-system 和 $\mathbf{f}(\mathbf{p}) = \mathbf{0}$得，
$$ \mathbf{e}_{n + 1} = J(\mathbf{x}_n)^{-1} \bigl( \boldsymbol{\varphi}(\mathbf{p}) - \boldsymbol{\varphi}(\mathbf{x}_n) \bigr) , \qquad \boldsymbol{\varphi}(\mathbf{y}) = \mathbf{f}(\mathbf{y}) - J(\mathbf{x}_n) \mathbf{y} . $$
从$\mathbf{x}_n$到$\mathbf{p}$的线段上，函数$\boldsymbol{\varphi}$的导数$J(\mathbf{y}) - J(\mathbf{x}_n)$的范数至多为$\gamma \lVert \mathbf{e}_n \rVert$。由中值不等式（@thm:mean-value-inequality）得$\lVert \boldsymbol{\varphi}(\mathbf{p}) - \boldsymbol{\varphi}(\mathbf{x}_n) \rVert \le \gamma \lVert \mathbf{e}_n \rVert^2$，从而@eq:nle-newton-system-bound。再由$\lVert \mathbf{e}_{n + 1} \rVert \le 2 \beta \gamma r \lVert \mathbf{e}_n \rVert$及$2 \beta \gamma r < 1$，得$\mathbf{x}_{n + 1} \in B$，于是$\mathbf{e}_n \to \mathbf{0}$。
:::

对圆和抛物线，方程$J_{\mathbf{f}}(x, y)$有$(2x, 2y)$和$(2x, -1)$两行。由$(1, 1)$可知，第一步求解$2 s_1 + 2 s_2 = 2$、$2 s_1 - s_2 = 1$，得到$\mathbf{x}_1 = (5/3, 4/3)$。交点的坐标满足$y = (\sqrt{13} - 1)/2$和$x = \sqrt{y + 1}$。Go 示例打印$n$、$\mathbf{x}_n$以及最大范数下的误差：

```text
0 1 1 5.2e-01
1 1.6666666666666667 1.3333333333333333 1.5e-01
2 1.5242424242424242 1.3030303030303032 6.8e-03
3 1.5175048765213659 1.3027756557168322 1.5e-05
4 1.5174899136257489 1.3027756377319948 7.4e-11
5 1.5174899135519797 1.3027756377319946 0.0e+00
6 1.5174899135519797 1.3027756377319946 0.0e+00
```

商$\lVert \mathbf{e}_{n + 1} \rVert / \lVert \mathbf{e}_n \rVert^2$趋近于$0.33$。@fig:nle-system显示了这些点。

::: figure fig:nle-system {fig=c1-nle-system width=0.9}
牛顿法求解圆$x^2 + y^2 = 4$与抛物线$y = x^2 - 1$。左图：两条曲线约交于$(\pm 1.517, 1.303)$。右图：放大的方框，显示从$(1, 1)$到$(5/3, 4/3)$，再到$(1.524, 1.303)$，最后到达交点的各步。
:::

## 初始条件，以及更便宜的步骤

@thm:nle-newton-system所需的假设涉及未知的根。L. 坎托罗维奇（L. Kantorovich）证明了一个定理，只在初始点作假设 [@kantorovich1948；@ortega2000]。设$\lVert J(\mathbf{x}_0)^{-1} \rVert \le \beta$，第一步的长度为$\eta$，$J$的利普希茨常数为$\gamma$。若$h = \beta \gamma \eta \le \tfrac12$，且以$\mathbf{x}_0$为中心、半径为$(1 - \sqrt{1 - 2h})/(\beta \gamma)$的球包含于$D$中，则该球内含有一个根，且从$\mathbf{x}_0$出发的牛顿法收敛于该根。

当雅可比矩阵的计算代价很高时，弦法在每一步都使用$J(\mathbf{x}_0)$，因此只需做一次 LU 分解就可供所有步使用，且为线性收敛。有限差分可以代替导数。C. 布罗伊登（C. Broyden）的方法在每一步用一个秩为一的矩阵更新矩阵，且为超线性收敛 [@broyden1965; @kelley2003]。

::: pitfall pit:nle-inverse
不必计算$J_{\mathbf{f}}(\mathbf{x}_n)^{-1}$。求解@eq:nle-newton-system，其代价更低且更精确。若收敛为线性而应为二次，请先检查雅可比矩阵与有限差分结果是否一致。
:::

::: check chk:nle-systems
1. 为$\mathbf{f}(x, y) = (x y - 1, x - y)$写出$J_{\mathbf{f}}$，并从$(2, 1)$进行一步推导。
2. 为什么@thm:nle-newton-system需要$r < 1/(2 \beta \gamma)$而不仅仅需要$J_{\mathbf{f}}(\mathbf{p})$可逆？
3. 弦法的优点是什么？它又有什么缺点？
:::
