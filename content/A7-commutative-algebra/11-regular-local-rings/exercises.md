---
title: 练习
---

::: exercise exr:rlr-cusp {level=1}
设$A$是尖点$y^2 = x^3$在原点处的局部环。根据定义证明$\operatorname{edim} A = 2$和$\dim A = 1$。给出长度为$1$的素理想链。
:::

::: exercise exr:rlr-dvr-examples {level=1}
证明$\mathbb{Z}_{(p)}$和$k[[x]]$是维数为$1$的正则局部环。各给出两组不同的正则参数系。
:::

::: exercise exr:rlr-cone-vertex {level=1}
证明锥面$xz = y^2$在原点处的局部环的嵌入维数为$3$，维数为$2$。再计算它在点$(1, 1, 1)$处的这两个数。
:::

::: exercise exr:rlr-table {level=1}
对四个局部环计算$\dim A$和$\operatorname{edim} A$，并指出哪些是正则的：$\mathbb{Z}/8$；$k[x, y]/(xy)$在点$(0, 0)$和点$(1, 0)$处；$k[x, y]/(x^2, xy)$在点$(0, 0)$处。
:::

::: exercise exr:rlr-polynomial-local {level=2}
按@prop:rlr-polynomial-local的证明，设$\mathfrak{n}$是$\mathbb{Q}[x, y, z] \to \mathbb{R}$的核，其中$x \mapsto \sqrt 2$、$y \mapsto \sqrt 3$、$z \mapsto \sqrt 6$。

1. 求出$K_1$、$K_2$和$K_3$这三个域，以及$\mathfrak{n}$的生成元$h_1, h_2, h_3$。
2. 在一般证明中，设$K_{i-1}[x_i] \to K_i$是诱导映射。证明它的核由$x_i$的类在$K_{i-1}$上的最小多项式生成。
3. 推得$\dim_k P/\mathfrak{n}$等于这些最小多项式的次数之积。
:::

::: exercise exr:rlr-dimension-one {level=2}
设$A$是诺特局部环，其极大理想$(\pi)$是主理想。

1. 证明$A$中每个非零元素都可写成$u\pi^r$，其中$u$是单位，且$r \ge 0$。
2. 设$\pi^n = 0$且$\pi^{n-1} \ne 0$。列出$A$的所有理想，并证明$\dim A = 0$和$\ell(A) = n$。对每个$n \ge 1$给出一个例子。
3. 用@thm:rlr-domain和@thm:dede-dvr重新证明@prop:rlr-dimension-one。
:::

::: exercise exr:rlr-quotient {level=2}
设$A = k[x, y, z]_{(x, y, z)}$。

1. 用@prop:rlr-quotient判断$A/(x + yz, y)$、$A/(z - xy)$、$A/(xy, z)$和$A/(x - y^2, x + y^2)$中哪些是正则环，其中$2 \ne 0$在$k$中。
2. 设$B$是维数为$d$的正则局部环，$x_1, \dots, x_d$是一组正则参数。证明对每个$i$，$(x_1, \dots, x_i)$是高度为$i$的素理想。
3. 设$I$和$J$是$B$的理想，且$B/I$和$B/J$是维数分别为$a$和$b$的正规理想，并假设$I + J = \mathfrak{m}$。证明$a + b \le d$。
:::

::: exercise exr:rlr-node {level=2}
设$f = y^2 - x^2 - x^3$在代数闭域$k$上。求$f = 0$上所有雅可比矩阵秩为$0$的点。也考虑特征$2$和$3$的情形。再在特征$0$下求$(3, 6)$处的切线。
:::

::: exercise exr:rlr-twisted-cubic {level=2}
设$k$代数闭，且$X = \{(t, t^2, t^3)\} \subset k^3$。

1. 证明$I(X) = (y - x^2, z - x^3)$和$k[X] \cong k[t]$。不用导数，推出$X$在每一点都正则。
2. 多项式 $y - x^2$ 和 $(z - x^3)^2$ 有相同的零点集 $X$。在点 $X$ 处计算它们的雅可比矩阵的秩。为何这不与 @thm:rlr-jacobian 矛盾？
:::

::: exercise exr:rlr-sqrt3 {level=2}
设$A = \mathbb{Z}[\sqrt{-3}]$和$\mathfrak{p} = (2, 1 + \sqrt{-3})$。

1. 证明 $A/\mathfrak{p} \cong \mathbb{F}_2$ 和 $\mathfrak{p}^2 = 2\mathfrak{p}$。
2. 推导出$\mathfrak{p}/\mathfrak{p}^2$有$4$个元素，且$A_{\mathfrak{p}}$的维数为$1$，嵌入维数为$2$。
3. 对$\mathbb{Z}[\sqrt{-5}]$中的$\mathfrak{q} = (2, 1 + \sqrt{-5})$做同样的处理。证明$\mathfrak{q}^2 = (2)$，并证明在$\mathfrak{q}$处的局部化是正则的。
:::

::: exercise exr:rlr-domain {level=3}
由@thm:rlr-graded重新证明@thm:rlr-domain。设$A$是一个诺特局部环，且$G = \operatorname{gr}_{\mathfrak{m}}(A)$。

1. 证明每个非零的$a \in A$都有一个最大的$r$，满足$a \in \mathfrak{m}^r$。它的首项形式是$a$在$\mathfrak{m}^r/\mathfrak{m}^{r+1}$中的类。
2. 证明若$G$是整环，则$A$也是整环，并由此推导出该定理。
3. 用尖点例子说明：当$G$不是整环时，$A$仍可以是整环。
:::

::: exercise exr:rlr-graded {level=3}
设$(A, \mathfrak{m}, k)$是一个维数为$d \ge 1$、满足$\mathfrak{m} = (x_1, \dots, x_d)$的诺特局部环。本题给出带元素的@thm:rlr-graded。

1. 设$g$是关于$S = k[X_1, \dots, X_d]$的次数为$s \ge 1$、且$g \neq 0$的型。假设$\varphi(g) = 0$，证明@eq:rlr-too-small，并求其右边的首项。
2. 设$F \in A[X_1, \dots, X_d]$为次数是$s$的型，且$F(x_1, \dots, x_d) = 0$。证明$F$的所有系数都属于$\mathfrak{m}$。
3. 设$d = 2$。证明：若在$A$中有$ax_1 = bx_2$，则对某个$c \in A$，有$a = cx_2$和$b = cx_1$成立。
:::

::: exercise exr:rlr-completion {level=3}
设 $(A, \mathfrak{m}, k)$ 是一个维数为 $d$ 的正规局部环，它包含一个域 $K$，该域通过 $A \to k$ 映射同构于 $k$。设 $x_1, \dots, x_d$ 是一个正规参数系。

1. 证明$X_i \mapsto x_i$定义了一个同态$\psi : K[[X_1, \dots, X_d]] \to \hat A$。
2. 逐次按次数找出级数的项，证明$\psi$是满射。
3. 对$\hat A$用@thm:rlr-graded，证明$\psi$是单射。因此$A$嵌入一个形式幂级数环。
4. 在域$\mathbb{Q}$上，把原点处的圆$x^2 + (y - 1)^2 = 1$上的$y$表示成以$x$为变量的幂级数，展开到$3$阶。
:::

::: exercise exr:rlr-hypersurface {level=3}
设$k$代数闭，$f \in P = k[x_1, \dots, x_n]$不可约，且$X = V(f)$。

1. 证明$I(X) = (f)$和$\dim k[X] = n - 1$。由@cor:rlr-hypersurface和@eq:rlr-taylor证明@thm:rlr-jacobian对$X$成立。
2. 假设所有$\partial f/\partial x_j$在$X$上恒为零。证明它们作为多项式是$0$的。
3. 推出$\operatorname{char} k = p > 0$，且$f$是$p$次幂，这是不成立的。所以$X$有一个正则点。
:::

::: exercise exr:rlr-zariski {level=4 source=zariski1947}
在非完美域上，用导数检验失效时，局部环仍可以是正则的。设$\operatorname{char} k = p > 0$，且$t \in k$在$k$中没有$p$次方根。令$f = y^2 - x^p + t$属于$P = k[x, y]$，并令$\mathfrak{n} = (y, x^p - t)$。

1. 证明$\mathfrak{n}$是包含$f$的极大理想，且$(P/(f))_{\mathfrak{n}}$是一个离散赋值环，其一致化元为$y$。
2. 证明$\partial f/\partial x$和$\partial f/\partial y$属于$\mathfrak{n}$。所以雅可比矩阵在$P/\mathfrak{n}$上的秩为$0$。
3. 设$K$是$k$的代数闭包，$\tau \in K$满足$\tau^p = t$。证明$K[x, y]/(f)$在$(\tau, 0)$处的局部环不是正则的。
4. 设$k$为任意域，$\mathfrak{n}$是$k[x_1, \dots, x_n]$的极大理想，剩余域为$\kappa$，且$I = (f_1, \dots, f_m) \subseteq \mathfrak{n}$。设$r$是$(\partial f_i/\partial x_j)$在$\kappa$上的秩。证明$P/I$在$\mathfrak{n}$处的局部环$A$满足$\operatorname{edim} A \le n - r$。所以$r = n - \dim A$蕴含$A$是正则的。
:::

::: exercise exr:rlr-ufd {level=4 source=auslanderbuchsbaum1959}
Auslander 和 Buchsbaum 证明了每个正则局部环都是唯一分解整环。设$(A, \mathfrak{m}, k)$是维数为$d \ge 2$的正则局部环，$\mathfrak{p}$是高度为$1$的素理想。

1. 证明存在$x \in \mathfrak{m}$，它不在$\mathfrak{m}^2$中，也不在$\mathfrak{p}$中，且$B = A/(x)$是维数为$d - 1$的正则局部环。
2. 假设$\mathfrak{p}$在$B$中的像是一个主理想。证明$\mathfrak{p}$是主理想。
3. 设$d = 2$。证明$A$是唯一分解整环。
4. 在第3部分中，对$d = 3$，哪一步不成立？
:::

::: exercise exr:rlr-compute {level=2 compute=true}
在$\mathbb{Q}$上取曲线$y^2 = x^3 + x^2$、$y^2 = x^3$和$y^2 = x^3 - x$。

1. 列出每条曲线上的点$(a, b)$，使得$a$和$b$的分子与分母的绝对值都不超过$12$。在每个点上运行@alg:rlr-jacobian，找出奇异点。
2. 这次搜索只看到有限个有理点。手工证明：即使坐标取自$\mathbb{Q}$的代数闭包，这些曲线也没有其他奇点。
3. 第三条曲线在哪些特征下存在奇点？
:::

::: exercise exr:rlr-lean {level=2 lean=true}
Mathlib 将局部环的余切空间写作`CotangentSpace`。证明：它为零当且仅当这个诺特局部环是域。

```lean
import Mathlib

open IsLocalRing

example (R : Type*) [CommRing R] [IsLocalRing R] [IsNoetherianRing R] :
    Module.finrank (ResidueField R) (CotangentSpace R) = 0 ↔ IsField R := by
  sorry
```
:::
