---
title: $\mathbb{R}^n$ 中的牛顿法
---

逆函数定理的证明通过迭代来解 $\mathbf{f}(\mathbf{x}) = \mathbf{y}$，其中使用一个固定的矩阵 $D\mathbf{f}(\mathbf{a})^{-1}$。每一步至少把误差减半。牛顿法改用当前点处的雅可比矩阵，并且在解附近，每步正确数字的位数都会翻倍。在 N1 中你已经见过用于单个方程的方法（@alg:newton）。这里它用于求解含 $n$ 个方程、 $n$ 个未知数的方程组。

## 每一步

设$U \subseteq \mathbb{R}^n$为开集，设$\mathbf{F} \colon U \to \mathbb{R}^n$可导。我们希望找到一点$\mathbf{p}$，使得$\mathbf{F}(\mathbf{p}) = \mathbf{0}$成立。在猜测点$\mathbf{x}_k$附近，映射接近于它的仿射近似$\mathbf{F}(\mathbf{x}) \approx \mathbf{F}(\mathbf{x}_k) + D\mathbf{F}(\mathbf{x}_k)(\mathbf{x} - \mathbf{x}_k)$。牛顿法把仿射近似的零点作为下一个猜测值。若$D\mathbf{F}(\mathbf{x}_k)$可逆，则下一个猜测值为
$$ \mathbf{x}_{k+1} = \mathbf{x}_k - D\mathbf{F}(\mathbf{x}_k)^{-1}\mathbf{F}(\mathbf{x}_k) . $$ {#eq:inv-newton-step}
对于$n = 1$，这就是N1（@def:newton-iteration）中的迭代步$x - f(x)/f'(x)$。实际计算时，不必求出逆矩阵。只需用消元法解线性方程组$D\mathbf{F}(\mathbf{x}_k)\mathbf{s} = -\mathbf{F}(\mathbf{x}_k)$，求出步长$\mathbf{s}$，再令$\mathbf{x}_{k+1} = \mathbf{x}_k + \mathbf{s}$。用LU分解做消元（@alg:lu）约需$\tfrac23 n^3$次运算，只有求逆矩阵成本的三分之一。

::: algorithm alg:newton-rn (求解方程组的牛顿法)
1. 给定$\mathbf{F}$，它的雅可比矩阵$D\mathbf{F}$，起始点$\mathbf{x}_0$，容差$\varepsilon > 0$和最大步数$N$
2. 令$\mathbf{x} = \mathbf{x}_0$
3. 对$k = 1, \dots, N$
4. | 用带主元选取的LU分解求解$D\mathbf{F}(\mathbf{x})\mathbf{s} = -\mathbf{F}(\mathbf{x})$；如果$D\mathbf{F}(\mathbf{x})$奇异，则以失败停止
5. | 令$\mathbf{x} = \mathbf{x} + \mathbf{s}$
6. | 如果$\lVert \mathbf{s} \rVert \le \varepsilon$，则返回$\mathbf{x}$
7. 以失败停止：在$N$步内未收敛
:::

Go函数`Solve`实现了这个算法。它使用A1包的LU分解`lu`，并返回所有迭代值，可以看到收敛过程：

```go file=examples/N2/newtonrn/newtonrn.go region=newton
x := append([]float64(nil), x0...)
path := [][]float64{x}
for k := 0; k < maxIter; k++ {
    fx := f(x)
    for i := range fx {
        fx[i] = -fx[i]
    }
    perm, l, u, err := lu.FactorPivot(jac(x))
    if err != nil {
        return path, err // the Jacobian matrix is singular
    }
    s, err := lu.SolvePivot(perm, l, u, fx) // solve DF(x) s = -F(x)
    if err != nil {
        return path, err
    }
    next := make([]float64, len(x))
    for i := range x {
        next[i] = x[i] + s[i]
    }
    x = next
    path = append(path, x)
    if norm(s) <= tol {
        return path, nil
    }
}
return path, ErrNoConvergence
```

第6步的检验看的是步长的大小，而不是$\mathbf{F}(\mathbf{x})$。在解附近，步长$\mathbf{s}$是迭代前$\mathbf{x}$的误差的一个好估计，所以返回的点比距解$\varepsilon$还近，更接近$\mathbf{p}$。

## 一个例子

::: example ex:inv-newton-circle (一个圆和一条双曲线)
圆$x^2 + y^2 = 4$和双曲线$xy = 1$相交于四点。取$\mathbf{F}(x, y) = (x^2 + y^2 - 4, \ xy - 1)$，则
$$ D\mathbf{F}(x, y) = \begin{bmatrix} 2x & 2y \\ y & x \end{bmatrix} . $$
从$\mathbf{x}_0 = (2, 1)$开始。此时$\mathbf{F}(\mathbf{x}_0) = (1, 1)$，第一步求解
$$ \begin{bmatrix} 4 & 2 \\ 1 & 2 \end{bmatrix} \mathbf{s} = \begin{bmatrix} -1 \\ -1 \end{bmatrix}, \qquad \mathbf{s} = (0, -0.5), \qquad \mathbf{x}_1 = (2, 0.5) . $$
接下来$\mathbf{F}(\mathbf{x}_1) = (0.25, 0)$，第二步求解
$$ \begin{bmatrix} 4 & 1 \\ 0.5 & 2 \end{bmatrix} \mathbf{s} = \begin{bmatrix} -0.25 \\ 0 \end{bmatrix}, \qquad \mathbf{s} = \big(-\tfrac{1}{15}, \tfrac{1}{60}\big), \qquad \mathbf{x}_2 = \big(\tfrac{29}{15}, \tfrac{31}{60}\big) \approx (1.93333, 0.51667) . $$
起始点附近的解是$\mathbf{p} = (2\cos 15^\circ, 2\sin 15^\circ) = \big(\tfrac{\sqrt6 + \sqrt2}{2}, \tfrac{\sqrt6 - \sqrt2}{2}\big) \approx (1.9318517, 0.5176381)$。确实$x^2 + y^2 = 4$，且$xy = 4\cos 15^\circ \sin 15^\circ = 2\sin 30^\circ = 1$。误差$e_k = \lVert \mathbf{x}_k - \mathbf{p} \rVert$为

| $k$ | $e_k$ | $e_k / e_{k-1}^2$ |
|---|---|---|
| 0 | $4.872 \cdot 10^{-1}$ | |
| 1 | $7.039 \cdot 10^{-2}$ | 0.30 |
| 2 | $1.772 \cdot 10^{-3}$ | 0.36 |
| 3 | $1.502 \cdot 10^{-6}$ | 0.48 |
| 4 | $1.128 \cdot 10^{-12}$ | 0.50 |

每一步的正确数字位数大致翻倍，比值$e_k/e_{k-1}^2$稳定在$0.5$附近。Go测试会检验这些误差。@fig:inv-newton-rn-steps展示了从另外两个起点得到的迭代。另外三个解是$-\mathbf{p}$和$\pm(2\sin 15^\circ, 2\cos 15^\circ)$，只要起点靠近某个解，牛顿法就能找到它。
:::

::: figure fig:inv-newton-rn-steps {fig=n2-newton-rn-steps width=0.95}
牛顿法求解$x^2 + y^2 = 4$、$xy = 1$。（a）圆、双曲线（虚线），以及分别从$(1, 0)$和$(0.2, 1.2)$出发的迭代点，它们收敛到两个不同的解。（b）从起点$(2, 1)$出发的误差$e_k$，用对数刻度表示。曲线向下越来越陡：这就是二次收敛。
:::

## 二次收敛

表格表明，对于常数$K$，有$e_{k+1} \le K e_k^2$。下一个定理证明了这一点，前提是雅可比矩阵满足利普希茨条件。这是一个关于从解附近出发的定理：它假设解$\mathbf{p}$存在，并且起点在它附近。

::: theorem thm:newton-rn (牛顿法的二次收敛性)
设$U \subseteq \mathbb{R}^n$为开集，设$\mathbf{F} \colon U \to \mathbb{R}^n$可导，且$\mathbf{p} \in U$满足$\mathbf{F}(\mathbf{p}) = \mathbf{0}$。假设存在数$r > 0$、$\beta$和$\gamma$，使得闭球$\bar B = \bar B(\mathbf{p}, r)$包含于$U$，并且对所有满足$\mathbf{x}, \mathbf{y}$属于$\bar B$的点，有
$$ D\mathbf{F}(\mathbf{x}) \text{ is invertible with } \lVert D\mathbf{F}(\mathbf{x})^{-1} \rVert \le \beta, \qquad \lVert D\mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{y}) \rVert \le \gamma \lVert \mathbf{x} - \mathbf{y} \rVert . $$
令$K = \beta\gamma$。若$\lVert \mathbf{x}_0 - \mathbf{p} \rVert \le \rho$且$\rho = \min(r, 1/(2K))$，则牛顿迭代点@eq:inv-newton-step留在$\bar B(\mathbf{p}, \rho)$内，收敛到$\mathbf{p}$，并且
$$ \lVert \mathbf{x}_{k+1} - \mathbf{p} \rVert \le K \lVert \mathbf{x}_k - \mathbf{p} \rVert^2 \quad \text{for all } k \ge 0 . $$ {#eq:inv-newton-quadratic}
:::

::: proof
设$\mathbf{x}_k$在$\bar B(\mathbf{p}, \rho)$内，令$M = D\mathbf{F}(\mathbf{x}_k)$和$e_k = \lVert \mathbf{x}_k - \mathbf{p} \rVert$。由于$\mathbf{F}(\mathbf{p}) = \mathbf{0}$，
$$ \mathbf{x}_{k+1} - \mathbf{p} = \mathbf{x}_k - \mathbf{p} - M^{-1}\big(\mathbf{F}(\mathbf{x}_k) - \mathbf{F}(\mathbf{p})\big) = M^{-1}\Big( M(\mathbf{x}_k - \mathbf{p}) - \big(\mathbf{F}(\mathbf{x}_k) - \mathbf{F}(\mathbf{p})\big) \Big) . $$
为估计大括号一项，令$\mathbf{G}(\mathbf{x}) = \mathbf{F}(\mathbf{x}) - M\mathbf{x}$。大括号中的项为$-\big(\mathbf{G}(\mathbf{x}_k) - \mathbf{G}(\mathbf{p})\big)$。函数$\mathbf{G}$的雅可比矩阵为$D\mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{x}_k)$。在线段$[\mathbf{p}, \mathbf{x}_k]$（该线段位于球内）上，雅可比矩阵的范数至多为$\gamma \lVert \mathbf{x} - \mathbf{x}_k \rVert \le \gamma e_k$。由中值不等式（@thm:mean-value-inequality）可得$\lVert \mathbf{G}(\mathbf{x}_k) - \mathbf{G}(\mathbf{p}) \rVert \le \gamma e_k \cdot e_k$。所以
$$ e_{k+1} \le \lVert M^{-1} \rVert \, \gamma e_k^2 \le \beta\gamma e_k^2 = K e_k^2 . $$
由于$e_k \le \rho \le 1/(2K)$，这给出$e_{k+1} \le (K e_k) e_k \le \tfrac12 e_k$，所以$\mathbf{x}_{k+1}$也位于$\bar B(\mathbf{p}, \rho)$内。由归纳法，所有迭代点都位于这个球内，@eq:inv-newton-quadratic对所有$k$成立，且$e_k \le 2^{-k} e_0 \to 0$。
:::

::: lean thm:newton-rn
:::

若$\mathbf{F}$是$C^2$类函数，且$D\mathbf{F}(\mathbf{p})$可逆，则定理中的数$r$、$\beta$和$\gamma$存在。二阶导数在一个小的闭球上有界；对$D\mathbf{F}$的各元素应用中值不等式，就得到$\gamma$。界$\beta$来自@thm:inverse-function证明中第4步的论证：当$\lVert D\mathbf{F}(\mathbf{p})^{-1} \rVert \, \lVert D\mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{p}) \rVert \le \tfrac12$时，矩阵$D\mathbf{F}(\mathbf{x})$可逆，且$\lVert D\mathbf{F}(\mathbf{x})^{-1} \rVert \le 2 \lVert D\mathbf{F}(\mathbf{p})^{-1} \rVert$（@exr:inv-perturbation）。所以，只要起点足够接近一个雅可比矩阵可逆的解，牛顿法就二次收敛。在N1中，@thm:newton-quadratic说明了单个方程的同样结论。

该定理没有说明“足够近”到底要多近，因为它假设已经知道$\mathbf{p}$。在@exr:inv-kantorovich中，Kantorovich 定理只用到起点$\mathbf{x}_0$处的量，并证明解的存在性。

::: pitfall pit:inv-newton-singular
在雅可比矩阵奇异的地方，牛顿法会失效。对圆和双曲线，$\det D\mathbf{F}(x, y) = 2(x^2 - y^2)$，它在直线$y = \pm x$上等于零。从起点$(0, 0)$出发时，矩阵$D\mathbf{F}$为零，Go函数返回零主元错误。在这些直线附近，步长很长，可能跳到很远的地方。起点离所有解都很远时，迭代也可能进入循环，或者跳到定义域之外。
:::

## 吸引域

牛顿法从哪些初始点会收敛到给定解？这些初始点的集合称为该解的吸引域。即使在平面上，吸引域也可以有复杂的形状。考虑如下系统
$$ x^3 - 3xy^2 = 1, \qquad 3x^2 y - y^3 = 0 , $$
这表示对复数$z = x + iy$有$z^3 = 1$，因为$(x + iy)^3 = x^3 - 3xy^2 + i(3x^2y - y^3)$。它的解是三个单位立方根：$(1, 0)$和$\big(-\tfrac12, \pm\tfrac{\sqrt3}{2}\big)$。左端函数的雅可比矩阵为
$$ \begin{bmatrix} 3x^2 - 3y^2 & -6xy \\ 6xy & 3x^2 - 3y^2 \end{bmatrix} , $$
这是复数$3z^2 = 3(x^2 - y^2) + 6ixy$的乘法矩阵。所以牛顿步@eq:inv-newton-step就是除以$3z^2$，用复数写出来是$z \mapsto z - (z^3 - 1)/(3z^2)$。Go函数`Basin`从给定起点运行，并报告到达哪个根：

```go file=examples/N2/basins/basins.go region=basin
for k := 0; k <= maxIter; k++ {
    for i, r := range Roots {
        if cmplx.Abs(z-r) < tol {
            return i, k
        }
    }
    if z == 0 {
        return -1, k // DF(0) is the zero matrix
    }
    z = Step(z)
}
return -1, maxIter
```

@fig:inv-newton-basins展示了在$200 \times 200$个起点网格上的结果。每个根附近，它的吸引域都是一大片区域，正如@thm:newton-rn所预言的。各吸引域之间的图案在任何尺度上都有细节：可以证明，任一吸引域边界上的每个点，同时也是另外两个吸引域边界上的点。Cayley 在1879年提出如何描述这些吸引域，并指出三次方程的情形似乎很难[@cayley1879]。直到二十世纪，有理函数迭代理论的出现才给出了答案。

::: figure fig:inv-newton-basins {fig=n2-newton-basins width=0.6}
牛顿法用于$z^3 = 1$（写成两个实方程组成的方程组）时，在正方形$[-2, 2]^2$上的吸引域。每个起点的颜色表示牛顿法从该点到达的根。三个根已标出。吸引域关于原点旋转$120^\circ$对称，也关于$x$轴对称。
:::

::: check chk:inv-newton
1. 对系统$x^2 + y^2 = 4$、$xy = 1$，从$(1, 0)$出发做一次牛顿步，并在@fig:inv-newton-rn-steps中检验点$(2.5, 1)$。
2. 对于线性方程组$A\mathbf{x} = \mathbf{b}$，若$A$可逆，那么从任意起点出发，需要多少步牛顿迭代才能到达解？
:::
