---
title: 利奥维尔-阿诺德定理
---

现在我们将各部分结合起来。结果是 **Liouville-Arnold 定理** [@arnold1989, §49]。

## 定理

::: theorem thm:larn-liouville-arnold (Liouville-Arnold 定理)
设$(N, \omega)$为一个维数为$2n$的辛流形，设$F_1, \dots, F_n$为$H$的正则积分运动量，设$\mathcal{T}$为水平集$M_f$的一个紧致正则分量。

1. $\mathcal{T}$是嵌入子流形，在$H$的流动下不变，并与环面$T^n$微分同胚。
2. 在$\mathcal{T}$上存在模$2\pi$的角度$\varphi = (\varphi_1, \dots, \varphi_n)$，以及一个向量$\nu \in \mathbb{R}^n$，使得$\mathcal{T}$上的每个运动都是
$$ \varphi(t) = \varphi(0) + t\nu . $$ {#eq:larn-linear-motion}
3. 这些角度来自@eq:larn-stabilizer中格$\Gamma$的一个基和点$x_0$。换一个基和另一个点，得到的角度$\varphi' = A\varphi + c$满足$A \in \mathrm{GL}_n(\mathbb{Z})$，且$c$为常数，向量变为$\nu' = A\nu$。
:::

::: proof
由@lem:larn-regular-component和@prop:larn-commuting，$\mathcal{T}$是嵌入子流形，其上$n$个向量场完备、两两交换且每点线性无关。它连通且紧致，所以对@thm:larn-tori和$Y = \mathcal{T}$应用$d = n$的定理，得到微分同胚$\Psi \colon T^n \to \mathcal{T}$。从$\mathcal{T}$出发的运动是$M_f$中的连通曲线，因此它始终停留在分支$\mathcal{T}$中。

在$\mathcal{T}$上，有$X_H = \sum_ia_iX_{F_i}$，其中系数$a_i$为常数。由@prop:larn-action可知，经$x$的运动为$g^{ta}(x)$，其中$a = (a_1, \dots, a_n)$。将$a = \sum_j\frac{\nu_j}{2\pi}v_j$用基底$\Gamma$表示。然后$g^{ta}$给$\varphi_j$加上$t\nu_j$，依据是@eq:larn-psi。

若$v_j = \sum_iA_{ij}v'_i$，则$\sum_j\varphi_jv_j = \sum_i(\sum_jA_{ij}\varphi_j)v'_i$。因此对同一点$x_0$，有$\varphi' = A\varphi$；另一点的相应结果则多一个常数。对$t$求导，得$\nu' = A\nu$。
:::

定理中的这种环面称为$H$的**不变环面**。所有假设都是必要的。没有紧性时，若向量场完备，则得到$T^d \times \mathbb{R}^{n - d}$；若不完备，则得不到任何结论。没有正则性时，分支可能是一个点，例如在$H$的极小点处，也可能是一条分界轨道。

$\nu_j$是环面的频率。它们依赖于角度的选取。对于$\nu = (1, 0)$和$\varphi' = (\varphi_1 + \varphi_2, \varphi_2)$，它们不变；但对于$\varphi' = (\varphi_1, \varphi_1 + \varphi_2)$，它们变为$(1, 1)$。不依赖于选取的是所有数$\langle z, \nu\rangle = \sum_jz_j\nu_j$（其中$z \in \mathbb{Z}^n$）组成的集合。

## 准周期运动

::: definition def:larn-quasi-periodic (拟周期运动)
若运动$x(t)$能写成下面的形式，则称它是以$\nu_1, \dots, \nu_m$为频率的**拟周期运动**：
$$ x(t) = u(\nu_1t, \dots, \nu_mt) , \qquad t \in \mathbb{R} , $$ {#eq:larn-quasi-periodic}
其中$u$是环面$T^m$上的连续映射。若向量$\nu \in \mathbb{R}^n$对所有满足$z \ne 0$的$z \in \mathbb{Z}^n$都有$\langle z, \nu\rangle \ne 0$，则称它是非共振的；否则称它是共振的。
:::

::: lean def:larn-quasi-periodic
:::

因此，不变环面上的所有运动都是拟周期运动。在本书中，当$m = 1$时，周期运动属于这种特殊情形。

::: example ex:larn-two-oscillators (两个振子，两个比值)
设$n = 2$，取自@ex:larn-oscillators，其中$f_1, f_2 > 0$。由@ex:larn-action-oscillators可知，$\Gamma$有基底$v_1 = (2\pi/\nu_1, 0)$、$v_2 = (0, 2\pi/\nu_2)$。由$H = F_1 + F_2$得$a = (1, 1)$，因此频率为$\nu_1$和$\nu_2$。若$q^i$的振幅为$r_i$，则
$$ q^1 = r_1\sin(\nu_1t + c_1) , \qquad q^2 = r_2\sin(\nu_2t + c_2) . $$
对于$\nu = (1, 2)$，每个运动的周期都是$2\pi$，并且$\langle(2, -1), \nu\rangle = 0$。对于$\nu = (1, \sqrt2)$，该向量是非共振的，因为$\sqrt2$是无理数。运动永不重复。由@prop:vff-kronecker可知，其轨道在环面中稠密，所以$q^1$与$q^2$平面内的曲线在矩形$\lvert q^i\rvert \le r_i$中稠密。这就是@fig:larn-opening。
:::

对于$n = 2$且$\nu_1 \ne 0$，轨道是$\partial_1 + \alpha\,\partial_2$的轨道，其中$\alpha = \nu_2/\nu_1$。由@prop:vff-kronecker可知，$\alpha$为有理数时轨道闭合，$\alpha$为无理数时轨道稠密（@fig:larn-kronecker）。

::: figure fig:larn-kronecker {fig=c8-larn-kronecker width=0.95}
环面$T^2$上的一条轨道，画在角度的正方形$[0, 2\pi]^2$中。(a) $\nu = (3, 2)$：轨道在$\varphi_1$中走三圈、在$\varphi_2$中走两圈后闭合。(b) $\nu = (1, \sqrt2)$：先看$\varphi_1$中的前$18$圈。这条轨道永不闭合，并且它的点会接近环面上的每一个点。
:::

## 时间平均

运动在环面的某一部分中停留多久？对于非共振的$\nu$，答案是：停留时间与该部分的体积成正比。

::: proposition prop:larn-weyl (时间平均与空间平均)
设$\nu \in \mathbb{R}^n$非共振，且$u \colon T^n \to \mathbb{C}$连续。则
$$ \lim_{T \to \infty}\frac1T\int_0^Tu(\varphi + t\nu)\,dt = \frac1{(2\pi)^n}\int_{[0, 2\pi]^n}u\,d\varphi_1 \cdots d\varphi_n , $$ {#eq:larn-weyl}
其中$\varphi \in T^n$的选取是一致的。特别地，每条轨道$\{\varphi + t\nu \mid t \ge 0\}$在$T^n$中稠密。
:::

::: proof
用$A_T(u)$表示左边的时间平均，用$\bar u$表示右边的时间平均（即空间平均）。先设$u = e^{i\langle z, \varphi\rangle}$，其中$z \in \mathbb{Z}^n$。当$z = 0$时，两边都等于$1$。当$z \ne 0$时，有$\bar u = 0$；又因$\langle z, \nu\rangle \ne 0$，
$$ \lvert A_T(u)\rvert = \left\lvert\frac{e^{iT\langle z, \nu\rangle} - 1}{iT\langle z, \nu\rangle}\right\rvert \le \frac2{T\lvert\langle z, \nu\rangle\rvert} \to 0 . $$ {#eq:larn-weyl-rate}
两边关于$u$都是线性的，因此结论对所有这类函数的有限和成立。这些有限和构成紧环面上连续函数的复代数。该代数包含$1$，能分离点，并在共轭下封闭。由@thm:sw-complex可知，它在$C(T^n, \mathbb{C})$中稠密。给定$u$和$\varepsilon > 0$，选取一个有限和$w$，使处处有$\lvert u - w\rvert \le \varepsilon$。则有$\lvert A_T(u) - A_T(w)\rvert \le \varepsilon$和$\lvert\bar u - \bar w\rvert \le \varepsilon$。因此对所有充分大的$T$及所有$\varphi$，有$\lvert A_T(u) - \bar u\rvert \le 3\varepsilon$。

若轨道不与开集相交$V \ne \varnothing$，取一个连续$u \ge 0$，在外部$V$上满足$0$，且在其内部某处为正。其时间平均值为$0$对所有$T$成立，但$\bar u > 0$。这是一矛盾。
:::

::: lean prop:larn-weyl
:::

对于序列而非流，这类平均是韦伊等分布定理的主题[@weyl1916]。若$\langle z, \nu\rangle = 0$，其中$z \ne 0$，则函数$\langle z, \varphi\rangle$模$2\pi$在每条轨道上都是常数。因此没有轨道是稠密的，结论对$u = e^{i\langle z, \varphi\rangle}$不成立。证明没有给出对所有$u$一致成立的速度估计。当某个$\lvert\langle z, \nu\rangle\rvert$很小时，界@eq:larn-weyl-rate很差。这些小除数在@sec:kam-small-divisors中会再次出现，那里@def:kam-diophantine给出它们的下界。

::: check chk:larn-theorem
1. 三维环面有$\nu = (1, \sqrt2, 1 + \sqrt2)$。$\nu$是共振的吗？轨道是闭合的还是稠密的？
2. 求$A \in \mathrm{GL}_2(\mathbb{Z})$，使它将$\nu = (2, 3)$映射到$(1, 0)$。
3. 对于$\nu = (1, \sqrt2)$，求$\cos^2\varphi_1 \sin^2\varphi_2$沿任意轨道的时间平均。
:::
