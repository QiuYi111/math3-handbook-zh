---
title: 练习
---

::: exercise exr:ajac-torus-matrix {level=1}
1. 设 $\Lambda = \mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$带 $\operatorname{Im}(\omega_2/\omega_1) > 0$。求 $\mathbb{C}/\Lambda$的典范同调基、归一化微分及周期矩阵。
2. 设$a, b$是方形环面$\mathbb{C}/(\mathbb{Z} + i\mathbb{Z})$的典范基。求基$a' = a + b$、$b' = b$的周期矩阵。
:::

::: exercise exr:ajac-torus-intersection {level=1}
设$a, b$是方形环面的典范基。

1. 证明 $(pa + qb) \cdot (ra + sb) = ps - qr$。
2. 找出一个类 $d$，具有 $(3a + 5b) \cdot d = 1$。
3. 证明：当且仅当$\gcd(p, q) = 1$时，$pa + qb$是$H_1(X, \mathbb{Z})$的一组基中的元素。
:::

::: exercise exr:ajac-sphere {level=1}
1. 求$\operatorname{Jac} \mathbb{P}^1$以及$\mathbb{P}^1$的阿贝尔-雅可比映射。
2. 对$D = 2 \cdot [0] + [1] - 3 \cdot [i]$，写出@thm:ajac-abel所给的函数。
3. 证明@thm:ajac-embedding中的哪一步对$\mathbb{P}^1$不成立？
:::

::: exercise exr:ajac-bilinear-check {level=1}
在$\mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$上设$\theta = p \, dz + q \, d\bar z$和$\eta = r \, dz + s \, d\bar z$，其中常数为$p, q, r, s$。计算@eq:ajac-bilinear两边。
:::

::: exercise exr:ajac-symmetric {level=2}
设$\mathcal{A}$和$\mathcal{B}$为$\Omega(X)$的任一基的周期矩阵。

1. 证明$\mathcal{A}^{\mathsf T} \mathcal{B}$是对称的。推得$\mathcal{B} \mathcal{A}^{-1}$是对称的。
2. 证明$a'_k = b_k$、$b'_k = -a_k$构成典范同调基，并且其周期矩阵为$-Z^{-1}$。
:::

::: exercise exr:ajac-torus-inverse {level=2}
设$X$的亏格为$1$，设$\psi \colon \mathbb{C}/\Lambda \to X$与$\psi(0) = p_0$共生物理，且设$\omega$是具有$\psi^* \omega = dz$的微分。

1. 证明$\Lambda$是$\omega$的周期晶格，且阿贝尔-雅可比映射为$\psi^{-1}$。
2. 在$y^2 = 4x^3 - ax - b$（其根互异）上取$p_0 = \infty$，设$p, q, r$是直线$y = mx + c$与曲线的交点，按重数重复列出。证明$A(p) + A(q) + A(r) = 0$。
:::

::: exercise exr:ajac-sym-sphere {level=2}
1. 证明$\{ (a : b), (c : d) \} \mapsto (ac : ad + bc : bd)$是双全纯映射$\operatorname{Sym}^2 \mathbb{P}^1 \to \mathbb{P}^2$。
2. $\mathbb{P}^2$中哪条曲线是对角线的像？包含给定点的有序对，其像是哪个集合？
:::

::: exercise exr:ajac-theta-heat {level=2}
1. 证明：$\theta(z, \tau)$作为$\tau$的函数，对每个$z \in \mathbb{C}$都在上半平面上全纯。
2. 证明 $4 \pi i \, \partial \theta/\partial \tau = \partial^2 \theta/\partial z^2$。
:::

::: exercise exr:ajac-involution {level=2}
设$h$的次数为$2g + 2$，且根互异，$g \geq 1$。设$X$是紧致曲面$y^2 = h(x)$，它有覆盖$\infty$的两个点$\infty_1, \infty_2$，并带有对合$\sigma(x, y) = (x, -y)$。

1. 证明$A(p) + A(\sigma(p))$对所有$p \in X$都相同。
2. 以分支点为基点。证明$A$将$2g + 2$个分支点映射到不同的点$x$，且这些点满足$2x = 0$，其和为$0$。
:::

::: exercise exr:ajac-fibres {level=2}
设$X$为紧致曲面$y^2 = h(x)$，其中$h$的次数为$5$，且有互异的根，满足$p_0 = \infty$。

1. 证明 $A_2(p + q) = 0$ 当且仅当 $q = \sigma(p)$。
2. 证明$\operatorname{Jac} X$中每个$x \neq 0$都恰好是某个$D \in \operatorname{Sym}^2 X$的$A_2(D)$。若$x$的除子为$p + q$，求$-x$的除子。
:::

::: exercise exr:ajac-cut-open {level=3}
设$X$的一组典则同调基由闭曲线$a_1, \dots, b_g$组成。又设有边数为$4g$的凸多边形$P$，以及从$P$的某邻域到$X$的光滑映射$\kappa$，具有以下性质。$P$的内部在不计方向时，与其补集（即这些闭曲线的补集）微分同胚，并且保持定向。这些边按逆时针方向分别映到曲线$a_1, b_1, a_1^{-1}, b_1^{-1}, \dots, b_g^{-1}$。设$\theta$和$\eta$是$X$上的闭形式。

1. 证明$\kappa^* \theta = dF$在$P$上成立，并且$\int_X \theta \wedge \eta = \int_{\partial P} F \, \kappa^* \eta$成立。
2. 计算沿四条边$a_i, b_i, a_i^{-1}, b_i^{-1}$的积分，并推出@eq:ajac-bilinear。
:::

::: exercise exr:ajac-reciprocity {level=3}
考虑@exr:ajac-cut-open的情形，以及$\Omega(X)$的归一化基$\omega_1, \dots, \omega_g$。以下所有点和路径都位于$P$内部的像中。

1. 设$p \neq q$。证明：恰好存在一个第三类微分$\theta_{pq}$，它在$p$和$q$处有单极点，留数分别为$1$和$-1$，没有其他极点，并且沿每条曲线$a_i$的积分均为$0$。
2. 展示互易公式 $\int_{b_i} \theta_{pq} = 2 \pi i \int_q^p \omega_i$。
3. 设$D = \sum_k (p_k - q_k)$，其中$p_k \neq q_k$，且$A(D) = 0$。用一个全纯微分修正$\sum_k \theta_{p_k q_k}$，使其所有周期都属于$2 \pi i \mathbb{Z}$。由此推出@thm:ajac-abel中的充分性。
:::

::: exercise exr:ajac-necessity {level=3}
这是@thm:ajac-abel中必要性的第二个证明。设$f$是非常值亚纯函数，满足$\operatorname{div} f = \sum_k (p_k - q_k)$；设$\gamma_k$是从$q_k$到$p_k$的路径；设$\psi$为这些路径上@lem:ajac-weak-solution的函数构成的乘积。

1. 证明$u = f/\psi$可以延拓为无处为零的光滑函数，并且$du/u$是闭形式，其所有周期都属于$2 \pi i \mathbb{Z}$。
2. 证明 $\int_X \frac{du}{u} \wedge \omega = - 2 \pi i \sum_k \int_{\gamma_k} \omega$ 对于 $\omega \in \Omega(X)$。
3. 证明存在一个类 $c \in H_1(X, \mathbb{Z})$，对所有 $\omega \in \Omega(X)$ 满足 $\int_X \frac{du}{u} \wedge \omega = 2 \pi i \int_c \omega$。得出结论。
:::

::: exercise exr:ajac-inversion-two {level=3}
设$X$是@exr:ajac-fibres中由$H = A_2(\operatorname{Sym}^2 X)$给出的曲面。不用黎曼-罗赫定理，证明$H = \operatorname{Jac} X$。

1. 证明$H$包含一个非空开集，并且$-H = H$。
2. 设$p_1, \dots, p_4$是$x$取不同有限值的点。利用函数$y - u(x)$（其中$u$是多项式）证明$A(p_1) + \dots + A(p_4) \in H$。
3. 证明$H$是一个子群，并得出结论。
:::

::: exercise exr:ajac-jacobi {level=4 source=jacobi1835}
设$X$为紧致曲面$y^2 = h(x)$，其中$h$的次数为$5$，且有互异的根$\omega_1 = dx/y$和$\omega_2 = x \, dx/y$。

1. 设$v_1, v_2, v_3 \in \mathbb{C}$在$\mathbb{Q}$上线性无关。证明$\mathbb{C}$上以$v_1, v_2, v_3$为周期的亚纯函数必为常数。
2. 证明$dx/y$在$y^2 = x^5 - 1$上的周期在$\mathbb{C}$中是稠密的。
3. 设$U \subset \mathbb{C}^2$为满足$p_0 = \infty$且其在$\operatorname{Jac} X$中的类不属于$A(X)$的点的集合。对$(u, v) \in U$，令$p_1 + p_2$为满足$A(p_1) + A(p_2) = (u, v) \bmod \Lambda$的除子。证明$x(p_1) + x(p_2)$和$x(p_1) \, x(p_2)$是$U$上的全纯函数，且在$\Lambda$下不变。
:::

::: exercise exr:ajac-riemann-zeros {level=4 source=mumford1983}
考虑@exr:ajac-cut-open中的情形，其中$g \geq 1$并取归一化基。在$P$上令$\kappa^* \omega_j = dF_j$，并令$F = (F_1, \dots, F_g)$。对$e \in \mathbb{C}^g$，在$P$上令$\Theta(w) = \theta(F(w) - e, Z)$，并假设$\Theta$在$\partial P$上没有零点。

1. 比较$\Theta$和$d\Theta/\Theta$在$\partial P$的两个点处的值，这两个点被$\kappa$映射到同一个点。
2. 证明$\Theta$在$P$中恰好有$g$个零点，计重数。
3. 设$w_1, \dots, w_g$为零点。证明$\sum_k F(w_k) = e + \kappa_0 \bmod \Lambda$，其中$\kappa_0 \in \mathbb{C}^g$与$e$无关。
:::

::: exercise exr:ajac-compute {level=2 compute=true}
设$X$为曲面$y^2 = x^5 - x$，其根按顺序$-1, -i, 0, i, 1$排列。

1. 用`periodmatrix`包计算$Z$，检验它是对称的，并验证$\operatorname{Im} Z$是正定的，进而猜测其精确元素。
2. 对于$n = 8, 16, 24, 32$，误差如何依赖于节点数$n$？
3. 在$16$个点$z = \frac{1}{2}(p + Zq)$处计算$\theta(z, Z)$，使用$p, q \in \{0, 1\}^2$。其中有多少个值是$0$？
:::

::: exercise exr:ajac-lean {level=2 lean=true}
在@ex:ajac-cubic中，坐标$x = \wp(z)$和$y = \wp'(z)$满足三次曲线的方程。用`PeriodPair.deriv_weierstrassP`和`PeriodPair.derivWeierstrassP_sq`在Lean中证明这一点。

```lean
import Mathlib.Analysis.SpecialFunctions.Elliptic.Weierstrass

example (L : PeriodPair) (z : ℂ) (hz : z ∉ L.lattice) :
    deriv L.weierstrassP z ^ 2 =
      4 * L.weierstrassP z ^ 3 - L.g₂ * L.weierstrassP z - L.g₃ := by
  sorry
```
:::
