---
title: 练习
---

域$k$在任意特征下都是代数闭域，除非题目另有说明。

::: exercise exr:avar-plane-line {level=1}
求$V(xy, xz) \subseteq \mathbb{A}^3$的各分量、它们的理想，以及位于两个分量上的点。证明理想$(xy, xz)$是各分量理想之交。
:::

::: exercise exr:avar-two-points {level=1}
设 $X = \{(0, 0), (1, 1)\} \subseteq \mathbb{A}^2$。证明 $I(X) = (x - y, x^2 - x)$，并找出一个熟悉的环，它与 $k[X]$同构。
:::

::: exercise exr:avar-integers-closure {level=1}
设 $k = \mathbb{C}$。求下列各集合在指定空间中的闭包：$\mathbb{Z}$在$\mathbb{A}^1$中，$\{(n, n^2) : n \in \mathbb{Z}\}$在$\mathbb{A}^2$中，以及$\{(n, 2^n) : n \in \mathbb{N}\}$在$\mathbb{A}^2$中。
:::

::: exercise exr:avar-pullback-sum {level=1}
设$\varphi : \mathbb{A}^1 \to \mathbb{A}^2$为映射$t \mapsto (t^2, t^3)$。

1. 计算 $\varphi^*(x + y)$ 和 $\varphi^*(xy - x)$。
2. 利用第1部分求直线$x + y = 0$与尖点三次曲线$y^2 = x^3$的交点。
3. 求一个多项式 $g$，满足 $\varphi^*g = t^7$。
:::

::: exercise exr:avar-square-irreducible {level=2}
设$K$为任意域，$g \in K[x]$。

1. 证明$y^2 - g(x)$在$K[x, y]$中不可约，当且仅当$g$不是$K[x]$中的某个多项式的平方。
2. 推导出$y^2 - x^3 - x^2$、$y^2 - x^3$和$y^2 - x^3 + x^2$在任意域上都是不可约的。
3. 求$V(y^2 - (x^2 - 1)^2) \subseteq \mathbb{A}^2$的分量。单独处理特征$2$。
:::

::: exercise exr:avar-graph {level=2}
设$\varphi : X \to Y$是仿射代数簇的多项式映射，$\Gamma = \{(p, \varphi(p)) : p \in X\} \subseteq X \times Y$为其图像。

1. 证明 $\Gamma$ 在 $X \times Y$ 中是闭合的，并且与 $X$ 同构。
2. 设$k$的特征为$p > 0$，设$h : \mathbb{A}^1 \to \mathbb{A}^1$是具有$h(a)^p = a$的映射。证明$h$的图形在$\mathbb{A}^2$中是闭集，且$h$不是多项式映射。
:::

::: exercise exr:avar-pullback-onto {level=2}
证明@prop:avar-pullback-properties的第2部分。然后判断映射$t \mapsto (t^2, t^3, t^4)$和$t \mapsto (t^2, t^3, t^4 + t)$是否是从$\mathbb{A}^1$到$\mathbb{A}^3$的闭子簇的同构映射。
:::

::: exercise exr:avar-hyperbola-line {level=2}
设 $H = V(xy - 1) \subseteq \mathbb{A}^2$。

1. 求$k[H]$的所有单位。
2. 证明每个多项式映射$\mathbb{A}^1 \to H$都是常值映射。由此推出$H$和$\mathbb{A}^1$不同构。
3. 求从$H$到$H$的所有同构映射。
:::

::: exercise exr:avar-sl2 {level=2}
1. 证明 $xw - yz - 1$ 在 $k[x, y, z, w]$ 中不可约。推得 $\mathrm{SL}_2(k)$ 是 $\mathbb{A}^4$ 中一个不可约超曲面，并求出其理想。
2. 证明对于每一个$n \geq 1$，$\mathrm{SL}_n(k)$都是不可约的。（提示：将可逆矩阵的第一行除以行列式。）
:::

::: exercise exr:avar-diagonal {level=3}
把$\mathbb{A}^2 = \mathbb{A}^1 \times \mathbb{A}^1$赋予两条直线上扎里斯基拓扑的乘积拓扑。

1. 证明对角线$V(x - y)$在这个拓扑中不是闭集。
2. 证明这个拓扑中闭集是整个平面以及有限个竖直线、水平线和点的并集。
3. 对哪些多项式$f \in k[x, y]$，$V(f)$在该拓扑中是闭集？
:::

::: exercise exr:avar-product-ring {level=3}
1. 证明@prop:avar-product-ring的映射$\tau$是单射。（提示：把核中的一个元素写成$\sum_i f_i \otimes g_i$，其中$g_1, \dots, g_r$在$k$上线性无关。）
2. 推导出$I(X \times Y)$由$I(X)$和$I(Y)$生成。
3. 设$K = \mathbb{F}_p(s)$和$L = K[z]/(z^p - s)$。证明$L$是域，且$L \otimes_K L$中有不同于$0$的幂零元。为什么这不与第1部分矛盾？
:::

::: exercise exr:avar-connected {level=3}
设$X$为一个非空仿射簇。

1. 证明$X$连通当且仅当$0$和$1$是$k[X]$中唯一的幂等元。
2. 证明当$X$是两个不相交闭集$Y$和$Z$的并集时，成立$k[X] \cong k[Y] \times k[Z]$。
3. 在$k[X]$中找出一个不同于$0$和$1$的幂等元，用于$X = V(xy, x^2 - x) \subseteq \mathbb{A}^2$。
:::

::: exercise exr:avar-real-one-equation {level=3}
对于一个域$K$和一个集合$S \subseteq K[x_1, \dots, x_n]$，令$V_K(S)$为$S$在$K^n$中的公共零点集合。

1. 对每一个$S \subseteq \mathbb{R}[x_1, \dots, x_n]$，都存在一个多项式$f$，其具有$V_{\mathbb{R}}(S) = V_{\mathbb{R}}(f)$。
2. 设$K$是代数闭域以外的域。找出多项式$h \in K[u, v]$，使它在$K^2$中唯一的零点是$(0, 0)$。由此推出：把$\mathbb{R}$换成$K$后，第1部分仍成立。
3. 证明当$n \geq 2$时，对于每一个代数闭域，第1部分不成立。
:::

::: exercise exr:avar-space-curve {level=3}
1. 设$X$是$t \mapsto (t, t^2, t^3)$在$\mathbb{A}^3$中的像。证明$X$是闭集，并且$I(X) = (y - x^2, z - x^3)$。
2. 设$Y$是$t \mapsto (t^3, t^4, t^5)$的像。证明$Y = V(xz - y^2, \, x^3 - yz, \, z^2 - x^2y)$。
3. 证明$I(Y)$不能由两个元素生成。（提示：给$x$、$y$、$z$赋予权重$3$、$4$、$5$。找出$I(Y)$中权值最小的元素，并比较$I(Y)$与$\mathfrak{m}I(Y)$在$\mathfrak{m} = (x, y, z)$中的情况。）
:::

::: exercise exr:avar-commuting {level=4 source=motzkintaussky1955}
设$C_n \subseteq \mathbb{A}^{2n^2}$是满足$AB = BA$的$(A, B)$矩阵对（$n \times n$，元素在$k$中）构成的簇。证明$C_n$不可约。

一个矩阵$B$称为循环矩阵，如果存在一个向量$v$，使得$v, Bv, \dots, B^{n-1}v$是$k^n$的一个基。

1. 设$B$为循环的且$AB = BA$。证明$A$是$B$的多项式。
2. 证明包含配对$(A, B) \in C_n$且具有循环$B$的集合的闭包是不可约的。
3. 对于每一个矩阵$A$，都存在一个循环矩阵$R$，使得$AR = RA$。
4. 设 $(A, B) \in C_n$。观察配对 $(A, (1 - s)B + sR)$ 对于 $s \in k$，并完成证明。
:::

::: exercise exr:avar-ax {level=4 source=ax1969}
设$X \subseteq \mathbb{A}^n$为一个仿射簇，$\varphi : X \to X$为一个单射多项式映射。证明$\varphi$是满射的。（提示：从有限集到自身的映射具有这一性质。若$c \in X$不在像集中，可利用诺尔斯坦茨定理将此事实与单射性表示为多项式的恒等式。由A7知，若一个域是环上的有限生成，则该域是有限的，即@prop:nlst-z-residue。）每一个满射的多项式映射$\mathbb{A}^1 \to \mathbb{A}^1$都是单射的吗？
:::

::: exercise exr:avar-node-points {level=2 compute=true}
1. 用@alg:avar-points计算$y^2 = x^3 + x^2$在$\mathbb{F}_p$上的点数，其中$p \leq 31$取素数。解释这些数。
2. 取$p = 7$和$p = 11$，对每个$c \neq 0$计算$y^2 = x^3 + cx^2$在$\mathbb{F}_p$上的点数。找出点数的规律，并对所有奇素数证明。
:::

::: exercise exr:avar-lean {level=2 lean=true}
在 Mathlib 中，`MvPolynomial.zeroLocus k J`是理想`J`在$k^n$中的零点集合，`X 0`和`X 1`是`MvPolynomial (Fin 2) k`的变量。证明$V(xy) = V(x) \cup V(y)$。引理`MvPolynomial.zeroLocus_span`描述了由生成元给出的理想的所有零点。

```lean
import Mathlib

open MvPolynomial

example (k : Type*) [Field k] :
    zeroLocus k (Ideal.span {(X 0 * X 1 : MvPolynomial (Fin 2) k)}) =
      zeroLocus k (Ideal.span {(X 0 : MvPolynomial (Fin 2) k)}) ∪
      zeroLocus k (Ideal.span {(X 1 : MvPolynomial (Fin 2) k)}) := by
  sorry
```
:::

## 谈谈它

- 向朋友解释：为什么曲线的实图形会掩盖一些点。
- 讨论：一条直线上的两个非空开子集总是相交。哪些来自$\mathbb{R}^n$的习惯在此失效？
- 讲授主要思路：函数环怎样才能知道代数簇的形状？
- 项目：选择一条参数化的平面曲线。从方程和参数两个角度，计算其在$\mathbb{F}_7$上的点数，并解释每处差异。
