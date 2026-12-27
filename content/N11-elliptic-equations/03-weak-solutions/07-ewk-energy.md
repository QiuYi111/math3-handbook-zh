---
title: 能量与变系数
---

## 最小能量

对于对称情形$A$，弱解仍然是能量最小的函数，如同狄利克雷原理（@thm:pne-weak）所述。

::: proposition prop:ewk-minimum (能量的最小值)
设$U$有界，$A$对称，$b = 0$，$c \ge 0$。设$\ell \in H^{-1}(U)$，$g \in H^1(U)$，并设$u$是$Lu = \ell$在$u - g \in H_0^1(U)$下的弱解。对满足$v - g \in H_0^1(U)$的$v \in H^1(U)$，令
$$ J(v) = \frac12 a(v, v) - \ell(v - g) . $$ {#eq:ewk-energy-functional}
然后 $J(v) = J(u) + \frac12 a(v - u, v - u)$。所以 $u$是$J$的唯一最小值。
:::

::: proof
设$w = v - u \in H_0^1(U)$。因为$a$是对称的，$\frac12 a(u + w, u + w) = \frac12 a(u, u) + a(u, w) + \frac12 a(w, w)$。这里$a(u, w) = \ell(w)$，$\ell(v - g) = \ell(u - g) + \ell(w)$。两式相减。当$w \ne 0$时，由@eq:ewk-poincare，最后一项为正。
:::

如果$A$不对称，或者$b \ne 0$，一般就不存在这样的能量：在$\frac12 a(v, v) - \ell(v)$的极小点处，只出现$a$的对称部分。所以 Lax–Milgram 定理比直接法给出的结论更多；而直接法在另一方面更强：它适用于非二次型的能量（@prop:wtop-direct-method及 N17）。

## 当系数收敛时

我们无法精确测量$A$。在$A$中的微小误差会导致$u$中也有微小误差吗？

::: proposition prop:ewk-stability (稳定性)
设$U$有界，$\ell \in H^{-1}(U)$。设$A_k$满足@eq:ewk-elliptic，且对每个$k$都具有相同的$a_0$和$a_1$，并设$A_k \to A$几乎处处成立。设$u_k, u \in H_0^1(U)$是$-\operatorname{div}(A_k \nabla u_k) = \ell$和$-\operatorname{div}(A \nabla u) = \ell$的弱解。那么在$H^1(U)$中有$u_k \to u$。
:::

::: proof
极限$A$也满足@eq:ewk-elliptic。对于$v \in H_0^1(U)$，$\int_U A_k \nabla u_k \cdot \nabla v \, dx$和$\int_U A \nabla u \cdot \nabla v \, dx$都是$\ell(v)$。所以
$$ \int_U A_k \nabla (u_k - u) \cdot \nabla v \, dx = \int_U (A - A_k) \nabla u \cdot \nabla v \, dx . $$
取 $v = u_k - u$。可知 $a_0 \lVert \nabla (u_k - u) \rVert \le \lVert (A - A_k) \nabla u \rVert$。右端由占优收敛定理趋于 $0$，其上界为 $2a_1 |\nabla u|$。使用 @eq:ewk-poincare。
:::

这是供后续章节使用的工具。有界可测矩阵$A$是光滑矩阵$A_k = A * \rho_{1/k}$几乎处处收敛的极限，这些光滑矩阵具有相同的界，且$A = a_0 I$在$U$之外成立。因此，对光滑系数成立的估计，若其常数仅依赖于$a_0$和$a_1$，则可以推广到所有系数。

## 当系数振荡时

较弱的收敛性$A_k$并不足够。最好的例子是具有薄层的材料。

::: proposition prop:ewk-harmonic-mean (薄层)
设$A \colon \mathbb{R} \to [a_0, a_1]$可测，周期为$1$，并设$\frac{1}{A_h} = \int_0^1 \frac{dy}{A(y)}$。对$f \in L^2(0, 1)$和$\varepsilon > 0$，设$u_\varepsilon \in H_0^1(0, 1)$为如下问题的弱解：
$$ -\big( A(\tfrac x\varepsilon) \, u_\varepsilon' \big)' = f . $$ {#eq:ewk-thin-layers}
当$\varepsilon \to 0$时，$u_\varepsilon$在$H^1(0, 1)$中一致收敛于$-A_h u'' = f$的解$u \in H_0^1(0, 1)$，并且也弱收敛于该解。通量$A(\frac x\varepsilon) \, u_\varepsilon'$一致收敛于$A_h u'$。
:::

::: proof
*平均性质。* 设$B(y) = \frac{1}{A(y)}$，且$m = \int_0^1 B \, dy = \frac{1}{A_h}$。我们断言：对$g \in L^1(0, 1)$，
$$ \int_0^x g(t) \, B(\tfrac t\varepsilon) \, dt \to m \int_0^x g(t) \, dt \qquad \text{uniformly in } x \in [0, 1] . $$ {#eq:ewk-average}
设$g$为一个区间的指示函数。长度为$s$的区间由若干个长度为$\varepsilon$的完整周期和一段短于$\varepsilon$的余段组成。因此，$B(\frac t\varepsilon)$在该区间上的积分与$ms$相差至多$\frac{\varepsilon}{a_0}$。这证明了对于阶梯函数的结论成立。由于$0 < B \le \frac{1}{a_0}$，且阶梯函数在$L^1(0, 1)$中是稠密的，故该结论对所有$g$成立。

*求解。* 设$F(x) = \int_0^x f \, dt$。方程@eq:ewk-thin-layers表明，存在常数$c_\varepsilon$使$A(\frac x\varepsilon) \, u_\varepsilon' = c_\varepsilon - F$成立。所以
$$ u_\varepsilon(x) = \int_0^x (c_\varepsilon - F(t)) \, B(\tfrac t\varepsilon) \, dt , $$
由$u_\varepsilon(1) = 0$可得$c_\varepsilon$。对$g = F$和$g = 1$应用@eq:ewk-average，得$c_\varepsilon \to c = \int_0^1 F \, dt$，且$u_\varepsilon \to u$一致成立，其中$u(x) = m \int_0^x (c - F) \, dt$。这个$u$满足$u(0) = u(1) = 0$和$A_h u' = c - F$，因此$-A_h u'' = f$。通量为$c_\varepsilon - F$，它一致收敛于$c - F = A_h u'$。

*弱收敛。* 导数$u_\varepsilon'$在$L^2(0, 1)$中有界，并且对检验函数$\varphi$有$\int_0^1 u_\varepsilon' \varphi \, dx = -\int_0^1 u_\varepsilon \varphi' \, dx \to \int_0^1 u' \varphi \, dx$。检验函数在$L^2(0, 1)$中稠密，所以$u_\varepsilon' \rightharpoonup u'$。
:::

数$A_h$是$A$的调和平均数。@eq:ewk-average的证明对$B$替换为$A$也成立，因此系数$A(\frac x\varepsilon)$弱收敛于算术平均数，解对此无感知。

::: example ex:ewk-means (两个平均数)
在每个周期的一半上取$A = 1$，在另一半上取$A = 4$。则$\frac{1}{A_h} = \frac12 (1 + \frac14) = \frac58$，所以$A_h = 1.6$。这是@ex:ewk-wall中的通量。算术平均数是$2.5$。当$f = 1$时，极限为$u = \frac{x(1 - x)}{3.2}$，最大值为$0.078$。算术平均数会给出$0.05$（@fig:ewk-homogenization）。由这样的层组成的块体沿层方向传导时，传导系数为$1.6$；沿层方向，函数$u = x_2$满足方程，其通量的平均值为$2.5$。因此，当$A = k_i I$时，由这两种材料构成的精细混合体会表现得像一种材料，在这种材料中，$A$不是$I$的倍数。
:::

::: figure fig:ewk-homogenization {fig=n11-ewk-homogenization width=0.95}
@eq:ewk-thin-layers在$f = 1$时的解，以及@ex:ewk-means的层（$\varepsilon = \frac14, \frac18, \frac1{16}$）及其极限，均以洋红色表示。（a）函数图像。虚线对应算术平均值。（b）$\varepsilon = \frac18$及其极限的导数。它们在中部之外相距甚远，但它们的平均值却接近。
:::

::: check chk:ewk-energy
1. 设$A$对称，且$g = 0$、$b = 0$、$c \ge 0$，并设$u$为弱解。用$a(u, u)$表示$J(u)$。它的符号是什么？
2. 在@prop:ewk-stability中，令$A_k = A + \delta_k I$，其中$\delta_k > 0$和$\delta_k \to 0$。用$|\delta_k| \lVert \nabla u \rVert$来估算$\lVert \nabla(u_k - u) \rVert$。
3. 证明$A_h$不超过算术平均数。在什么情况下它们相等？
:::
