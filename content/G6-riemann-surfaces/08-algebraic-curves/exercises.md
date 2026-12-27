---
title: 练习
---

::: exercise exr:acrv-p1-field {level=1}
1. 设$f = z^2 + z^{-2}$在$\mathbb{P}^1$上。求$[\mathbb{C}(z) : \mathbb{C}(f)]$以及$z$中关于$\mathbb{C}(f)$的方程。
2. 求域$\mathbb{C}(z)$关于$\mathbb{C}$的所有自同构。
:::

::: exercise exr:acrv-degree-two {level=1}
设$X$为紧致曲面$y^2 = x^5 - 1$。

1. 找出一个在$X$上、次数为$2$、唯一极点为$(1, 0)$的函数。
2. 设$p, q \in X$互不相同。何时存在次数为$2$、极点为$p$和$q$的函数？
3. 是否存在次数为$1$的函数，或者次数为$3$的函数？
:::

::: exercise exr:acrv-quintic {level=1}
设$C$为次数是$5$的光滑射影平面曲线，并考虑一条直线的除子$H$。

1. 求$C$和$l(2H)$的亏格。
2. 证明：$C$上每个有效典范除子都由一条二次曲线截出。使用@prop:rroc-plane-differentials。
:::

::: exercise exr:acrv-genus-table {level=1}
对次数$d$和数列$\delta$应用@alg:acrv-genus：$(5; 4)$，$(4; 1, 1)$，$(6;)$，$(3; 1)$，$(4; 3, 1)$。最后一个输出是什么意思？
:::

::: exercise exr:acrv-two-functions {level=2}
设$f$和$w$是紧黎曼曲面$X$上的亚纯函数。不借助@thm:acrv-finite-extension，证明存在非零的$R \in \mathbb{C}[x, y]$使$R(f, w) = 0$：取一个次数为$d \geq 1$的有效除子$D$，满足$f, w \in L(D)$，并计数满足$0 \leq i, j \leq 2d - 1$的单项式$f^i w^j$。
:::

::: exercise exr:acrv-base-points {level=2}
设$X$的亏格为$g$。

1. 证明：若$\deg D \geq 2g$，则$|D|$无基点。因此，次数为$2g + 1$的除子没有基点。
2. 对$g \geq 1$，给出一个次数为$2g - 1$且带基点的除子。
:::

::: exercise exr:acrv-not-plane {level=2}
1. 对于哪些$g \leq 10$存在亏格为$g$的光滑射影平面曲线？
2. 设$d \geq 4$。证明次数为$d$的光滑射影平面曲线不是超椭圆的。
:::

::: exercise exr:acrv-cusp {level=2}
设$C$为$y^2 z^3 = x^5$在$\mathbb{P}^2$中的曲线。

1. 证明$s \mapsto (s^2 : s^5 : 1)$可延拓为从$\mathbb{P}^1$到$C$上的单射。所以$\mathbb{P}^1$是正规化。
2. 找出奇点及其数目$\delta$。
3. 与@eq:acrv-delta-genus比较。
:::

::: exercise exr:acrv-two-branches {level=2}
设归一化的两个点位于$q$上方。在合适的仿射坐标$a, b$中，以$q$为中心，设这两点邻域的像分别为图像$b = \beta_1(a)$和$b = \beta_2(a)$，其中$\beta_1 - \beta_2$在$0$处有$m \geq 1$阶零点。

1. 证明 $\delta_q = m$。
2. 求曲线$y^2 = x^4 - 1$的闭包上点$(0 : 1 : 0)$处的$\delta$，并与@prop:brc-hyperelliptic-genus中的亏格比较。
:::

::: exercise exr:acrv-origin {level=2}
设$C$为一个光滑的平面三次曲线。对于$P, Q \in C$，设$P \ast Q$为过$P$和$Q$的直线上的第三点（若$P = Q$，则为切线）。设$O \in C$为任意一点。

1. 证明$P + Q = O \ast (P \ast Q)$是$A$从$\mathbb{C}/\Lambda$传到$C$的加法，其中$A$以$O$为基点。
2. 证明：过两个不同拐点的直线与$C$交于第三个拐点，且这个拐点与前两个都不同。
:::

::: exercise exr:acrv-prove-extension {level=3}
另寻一种方法由@lem:acrv-symmetric和@lem:acrv-values推导出@thm:acrv-finite-extension。

1. 设$w$在过$t_1 \in \mathbb{C}$的纤维上取$n$个不同的有限值。证明$w$的方程@eq:acrv-characteristic在$\mathbb{C}(f)$上不可约，且$\mathbb{C}(f, w)$在$\mathbb{C}(f)$上、$n$为其次数。
2. 设 $h \in \mathcal{M}(X)$。证明在某纤维上，$w + c h$对所有但有限多个 $c \in \mathbb{C}$取$n$个不同的有限值，并且$\mathbb{C}(f, w, h)$是$\mathbb{C}(f)$的有限扩张。
3. 以这个扩张的原始元作结：你可利用它由$w + c h$对所有但有限多个$c \in \mathbb{C}$生成。
:::

::: exercise exr:acrv-prove-embedding {level=3}
直接证明@thm:acrv-very-ample。设$\deg D \geq 2g + 1$。

1. 由@thm:rroc-riemann-roch计算$l(D - p)$和$l(D - p - q)$。
2. 证明$\varphi_D$是单射，并且它的导数处处不为$0$。
:::

::: exercise exr:acrv-prove-canonical {level=3}
设$X$的亏格为$g \geq 2$。用微分证明@thm:acrv-canonical：假设所有在$p$处有零点的$\omega \in \Omega(X)$也都在$q$处有零点（若$p = q$，则在$p$处为二重零点），并找出一个次数为$2$的函数。然后证明逆命题。
:::

::: exercise exr:acrv-genus-three-quartic {level=3}
设$X$的亏格为$3$，并设它不是超椭圆的。设$\omega_1, \omega_2, \omega_3$为$\Omega(X)$的一组基，其中令$x = \omega_1/\omega_3$，令$y = \omega_2/\omega_3$。这是用计数证明@prop:acrv-genus-three。

1. 证明：在$x, y, 1$中次数为$4$的$15$个单项式，当$K = \operatorname{div} \omega_3$时都属于$L(4K)$；并且它们满足一个关于$F$的、次数为$4$的线性关系$F(x, y, 1) = 0$。
2. 证明：次数小于$4$的非零齐次多项式不在$(x, y, 1)$处为零。利用一般直线与典范曲线相交于$4$个不同点这一事实。
3. 由此推出$F$不可约，且典范曲线是$F = 0$。
:::

::: exercise exr:acrv-noether {level=4 source=noether1880}
设$X$是亏格为$g \geq 3$的非超椭圆曲面。诺特定理说：对每个$k \geq 1$，$k$个全纯微分的乘积张成$k$阶全纯微分构成的空间$L(kK) \, \omega^k$，其中$K = \operatorname{div} \omega$。

1. 验证$g = 3$、$k = 2$的情况。
2. 设$g = 4$。证明典范曲线$C \subset \mathbb{P}^3$的次数为$6$，它位于一个不可约二次曲面$Q = 0$上，并且某个三次齐次多项式在$C$上为零，但它不是$Q$的倍数。
3. 利用诺特定理，对每个$g \geq 3$，求通过典范曲线的独立二次曲面的个数。
:::

::: exercise exr:acrv-chow {level=4 source=chow1949}
称闭集$A \subseteq \mathbb{P}^n$是解析的，如果$A$的每一点都有一个邻域，在其中$A$是有限个全纯函数的公共零点集。

1. 证明$n = 1$情形的周炜良定理：$A$是有限集（可能为空），或者$\mathbb{P}^1$。
2. 设$A \subset \mathbb{P}^n$是紧黎曼曲面经嵌入所得的像。本章中哪个结果是$A$情形的周炜良定理？
3. 证明：在$\mathbb{C}^2$中，没有非零多项式在图$w = e^z$上恒为零。点集$(z : e^z : 1)$作为$\mathbb{P}^2$的子集，违反了周炜良定理的哪个条件？
:::

::: exercise exr:acrv-compute {level=2 compute=true}
使用`curves`包中的函数`Relations`。

1. 当$\wp$和$\wp'$满足$G_4 = \frac{1}{15}$和$G_6 = 0$时，取$N = 6$。当$x$和$y$位于$y^2 = x^5 - 1$上时，取$N = 10$。与正文比较。
2. 对$x$和$y$，取$N = 12$。有多少个单项式？有多少个独立的关系？解释第二个数。
3. 求第一部分数字中$\wp$与$\wp''$之间的关系。
:::

::: exercise exr:acrv-lean {level=2 lean=true}
在 Lean 中证明光滑平面四次曲线的亏格计算，并证明闭包$y^2 = x^5 - 1$的亏格计算。

```lean
import Mathlib.Tactic.NormNum

example : (4 - 1) * (4 - 2) / 2 = 3 ∧ (5 - 1) * (5 - 2) / 2 - 4 = 2 := by
  sorry
```
:::
