---
title: 椭圆曲线的L函数
---

@eq:bsdm-np-over-p中的因子只用了好素数。L函数还需要在坏素数处有一个因子，并需要衡量每个坏素数有多坏的量——导子。

## 坏素数处的约化

设$E$由极小Weierstrass方程（@sec:tors-reduction）给出，$p$为满足$p \mid \Delta$的素数。约化三次曲线$\tilde{E}$有一个奇点：要么是有两条切线的结点，要么是只有一条切线的尖点，如第一章所述。共有三种情况。

- *分裂乘法约化*：结点，其两条切线定义在$\mathbb{F}_p$上。
- *非分裂乘法约化*：结点，其切线定义在$\mathbb{F}_{p^2}$上，但不定义在$\mathbb{F}_p$上。
- *加法约化*：尖点。

对极小方程和$p \mid \Delta$，约化为乘法约化当且仅当$p \nmid c_4$[@silverman2009，第七章]。在坏素数处仍记$a_p = p + 1 - \#\tilde{E}(\mathbb{F}_p)$，其中点数包括奇点和无穷远点。非奇异点构成一个群[@silverman2009，第三章]。在分裂情形下它同构于$\mathbb{F}_p^\times$，在非分裂情形下同构于$\mathbb{F}_{p^2}^\times$中范数为1的元素，在加法情形下同构于$\mathbb{F}_p$。这些群分别有$p - 1$、$p + 1$和$p$个元素。再加上奇点，得到
$$ a_p = 1 , \qquad a_p = -1 , \qquad a_p = 0 $$ {#eq:bsdm-bad-ap}
在三种情况下。

对37a和$p = 37$，用$v = 2y + 1$配方。方程变为$v^2 = 4x^3 - 4x + 1$，再模37
$$ 4x^3 - 4x + 1 \equiv 4(x - 5)^2(x + 10) , $$
如展开右边所示，因为$-300 \equiv -4$且$1000 \equiv 1$。所以奇点是$(x, v) = (5, 0)$。令$u = x - 5$，方程变为$v^2 = 4u^2(u + 15)$。在结点$v^2 \approx 60u^2$附近，所以切线为$v = \pm\sqrt{60}\,u$。现在$60 \equiv 23$，且$(23/37) = (37/23) = (14/23) = (2/23)(7/23) = 1 \cdot (-1) = -1$。切线不定义在$\mathbb{F}_{37}$上，约化为非分裂的，且$a_{37} = -1$。

对11a3和$p = 11$，同样的步骤给出$v^2 = 4x^3 - 4x^2 + 1 \equiv 4(x - 8)^2(x - 7)$，以及$v^2 = 4u^2(u + 1)$，其中$u = x - 8$。切线$v = \pm 2u$定义在$\mathbb{F}_{11}$上，所以约化是分裂的，且$a_{11} = 1$。

对$y^2 = x^3 - x$，有$\Delta = 64 = 2^6$。由于$v_2(\Delta) < 12$，该方程在2处是极小的。模2时奇点是$(1, 0)$；令$x = X + 1$，方程变为$y^2 = X^3 + 3X^2 + 2X \equiv X^3 + X^2$。在特征2下这是$(y + X)^2 = X^3$，它有尖点。所以2处的约化是加法约化。它在$\mathbb{F}_2$上的点是$(0, 0)$、$(1, 0)$和$O$，且$a_2 = 2 + 1 - 3 = 0$。

## 导子

::: definition def:bsdm-conductor (导子)
设 $E$ 是 $\mathbb{Q}$ 上的椭圆曲线，且取极小 Weierstrass 方程。对每个素数 $p$，若 $E$ 在 $p$ 处有好约化，令 $f_p = 0$；若为乘性约化，令 $f_p = 1$；若为加性约化且 $p \ge 5$，令 $f_p = 2$。对于在 $p = 2$ 或 $p = 3$ 处的加性约化，$f_p \ge 2$ 是由 Tate 算法给出的指数 [@cremona1997，第 3 章]。对 $E$ 定义**导子**：
$$ N = \prod_p p^{f_p} . $$
:::

使$N$可被整除的素数是坏素数。若曲线没有加法约化，即$N$无平方因子，则称曲线是*半稳定的*。我们只在一个例子中用到情形$p \in \{2, 3\}$。

对37a，$c_4 = 48$且$37 \nmid 48$，所以37处的约化是乘法约化，且$N = 37$。同样，11a3有$c_4 = 16$和$N = 11$，389a有$c_4 = 112$和$N = 389$，5077a有$c_4 = 336$和$N = 5077$。这四条曲线都是半稳定的。曲线$y^2 = x^3 - x$只在2处有加法约化，Tate算法给出$f_2 = 5$，所以它的导子是$N = 32$[@cremona1997]。下面的函数方程对每个导子做了数值检验。

## 局部因子

::: proposition prop:bsdm-local-factor (局部因子)
设$E$是$\mathbb{Q}$上的椭圆曲线，$p$是一个素数。令$a_1 = 1$。若$E$在$p$处有良好约化，对$k \ge 1$定义$a_{p^{k + 1}} = a_p a_{p^k} - p\,a_{p^{k - 1}}$；若有坏约化，定义$a_{p^k} = a_p^k$。那么，作为$T$的幂级数，
$$ \sum_{k \ge 0} a_{p^k} T^k = \frac{1}{1 - a_p T + pT^2} \quad (p \nmid N) , \qquad \sum_{k \ge 0} a_{p^k} T^k = \frac{1}{1 - a_p T} \quad (p \mid N) . $$ {#eq:bsdm-local-factor}
此外，在好素数处$|a_{p^k}| \le (k + 1)p^{k/2}$，在坏素数处$|a_{p^k}| \le 1$。
:::

::: proof
在好素数处，将级数乘以$1 - a_pT + pT^2$。常数项为1，$T$的系数为$a_p - a_p = 0$，对$k \ge 1$的$T^{k + 1}$的系数为$a_{p^{k + 1}} - a_p a_{p^k} + p\,a_{p^{k - 1}} = 0$。在坏素数处，级数是几何级数，由@eq:bsdm-bad-ap得到$|a_p| \le 1$。

在好素数处，令$u_k = a_{p^k}/p^{k/2}$、$c = a_p/(2\sqrt{p})$。则$u_0 = 1$、$u_1 = 2c$和$u_{k + 1} = 2c\,u_k - u_{k - 1}$。由哈塞界$|c| \le 1$，而$|c| = 1$将意味着$a_p^2 = 4p$，这是不可能的，因为$4p$不是平方数。所以$c = \cos\theta$，其中$0 < \theta < \pi$。数$\sin((k + 1)\theta)/\sin\theta$满足同样的递推，因为$\sin((k + 2)\theta) + \sin(k\theta) = 2\sin((k + 1)\theta)\cos\theta$，并且它们与$u_0$和$u_1$相符。因此$u_k = \sin((k + 1)\theta)/\sin\theta$。由$\sin((m + 1)\theta) = \sin(m\theta)\cos\theta + \cos(m\theta)\sin\theta$得$|\sin((m + 1)\theta)| \le |\sin(m\theta)| + |\sin\theta|$，再用归纳法得$|\sin((k + 1)\theta)| \le (k + 1)|\sin\theta|$。所以$|u_k| \le k + 1$。
:::

@exr:bsdm-local-factor-roots通过$1 - a_pT + pT^2$的根给出了该界的第二种证明。

## L函数

::: definition def:bsdm-l-function (椭圆曲线的L函数)
设$E$是$\mathbb{Q}$上的椭圆曲线，导子为$N$。对$n = \prod p^{k_p}$，令$a_n = \prod a_{p^{k_p}}$，其中$a_{p^k}$如@prop:bsdm-local-factor所述。$E$的**L函数**是
$$ L(E, s) = \sum_{n \ge 1} \frac{a_n}{n^s} = \prod_{p \nmid N} \frac{1}{1 - a_p p^{-s} + p^{1 - 2s}} \prod_{p \mid N} \frac{1}{1 - a_p p^{-s}} . $$ {#eq:bsdm-l-function}
:::

本章中$a_n$总是指$L(E, s)$的系数，而不是Weierstrass方程的系数。这些系数是乘性的：当$\gcd(m, n) = 1$时，$a_{mn} = a_m a_n$。对37a，前十个系数是$1, -2, -3, 2, -2, 6, -1, 0, 6, 4$，因为$a_4 = a_2^2 - 2 = 2$、$a_8 = a_2a_4 - 2a_2 = 0$和$a_9 = a_3^2 - 3 = 6$。取$T = p^{-s}$，@eq:bsdm-local-factor表明乘积在$p$处的因子是$a_{p^k}p^{-ks}$的和。在$s = 1$处，好素数处的因子是$p/N_p$，由@eq:bsdm-np-over-p可得。

::: proposition prop:bsdm-convergence (L函数的收敛性)
设$E$是$\mathbb{Q}$上的椭圆曲线。@eq:bsdm-l-function中的级数在$\operatorname{Re} s > 3/2$时绝对收敛，并在每个半平面$\operatorname{Re} s \ge \sigma_0 > 3/2$上一致收敛。其和$L(E, s)$在$\operatorname{Re} s > 3/2$上全纯，且在该区域内，它是当$X \to \infty$时关于素数$p \le X$的部分乘积的极限。
:::

::: proof
设$d(n)$为$n$的因数个数，于是$d(p^k) = k + 1$，且$d$是积性的。@prop:bsdm-local-factor在每个素数处给出$|a_{p^k}| \le d(p^k)p^{k/2}$，因此由积性得$|a_n| \le d(n)\sqrt{n}$。对实数$t > 1$，有$\zeta(t)^2 = \sum_{m, k} (mk)^{-t} = \sum_n d(n)n^{-t}$，因为每个$n$对每个因数$m$各出现一次。令$\operatorname{Re} s = \sigma \ge \sigma_0 > 3/2$。则$|a_n n^{-s}| \le d(n) n^{1/2 - \sigma_0}$，这些界之和为$\zeta(\sigma_0 - 1/2)^2 < \infty$。由 M 判别法，该级数在半平面上绝对且一致收敛。每一项都是整函数，故由 Weierstrass 关于一致极限的定理（如 N5 所述），和函数是全纯的。

考察乘积，固定素数$p$。当$|T| < p^{-1/2}$时，级数$\sum_k a_{p^k}T^k$绝对收敛，因为$(k + 1)p^{k/2}|T|^k$。它与$1 - a_pT + pT^2$的乘积，或与$1 - a_pT$的乘积，为 1，如@prop:bsdm-local-factor的证明所示。因此@eq:bsdm-l-function的每个因子都是绝对收敛的和$\sum_k a_{p^k}p^{-ks}$，因为$|p^{-s}| = p^{-\sigma} < p^{-1/2}$。对素数$p \le X$把这些和相乘并展开，如@thm:gz-euler-product的证明所示。每个素因子都不超过$X$的$n$恰好出现一次，系数为$a_n$，由乘性可得。因此部分乘积为$\sum_{n \in S_X} a_n n^{-s}$，其中$S_X$是这样的$n$组成的集合。它与$L(E, s)$之差$\sum_{n > X} |a_n| n^{-\sigma}$趋于 0。
:::

@exr:bsdm-convergence-product给出了乘积收敛的第二个证明。

在@fig:bsdm-euler-product中，乘积在$s = 2$处很快稳定。在$s = 1.5$处它们似乎仍然收敛，超出了@prop:bsdm-convergence覆盖的范围。在$s = 1$处它们是第12.1节的$1/P_E(X)$，除去坏因子，并趋向 0。

::: figure fig:bsdm-euler-product {fig=t4-bsdm-euler-product width=0.85}
37a 的$L(E, s)$在素数$p \le X$上的部分欧拉积，于$s = 2$、$s = 1.5$和$s = 1$处，相对于$\log_{10} X$，绘图时取$X = 10^{k/4}$从$10$到$10^5$。虚线表示$L(E, 2) = 0.3816$和$L(E, 1.5) = 0.1840$，由函数方程求得。在$s = 1$处，这些积趋向$L(E, 1) = 0$，在$X = 10^5$处达到$0.0106$。
:::

## 函数方程

要到达$s = 1$，需要一个伽马因子来补全$L(E, s)$，如同 N5 中对$\zeta$所做的那样。

::: theorem thm:bsdm-continuation (解析延拓与函数方程)
设$E$是$\mathbb{Q}$上的椭圆曲线，导数为$N$。函数
$$ \Lambda(E, s) = \Bigl(\frac{\sqrt{N}}{2\pi}\Bigr)^s \Gamma(s) L(E, s) , \qquad \operatorname{Re} s > 3/2 , $$
延拓为$s$的整函数。存在符号$w(E) \in \{1, -1\}$，使得
$$ \Lambda(E, s) = w(E)\,\Lambda(E, 2 - s) \quad \text{for all } s \in \mathbb{C} . $$ {#eq:bsdm-functional-equation}
:::

我们不证明这个定理。它由第12.5节的模性定理推出，第12.4节已有说明。符号$w(E)$是$E$的**根数**。由于$\Gamma(s)$没有零点，$L(E, s)$也是整函数。

该定理有一个等价形式，用 θ 级数表达。
$$ g(t) = \sum_{n \ge 1} a_n e^{-2\pi nt/\sqrt{N}} , \qquad t > 0 . $$
由于$|a_n| \le d(n)\sqrt{n} \le n^2$，级数收敛，且当$t \to \infty$时$g(t) = e^{-2\pi t/\sqrt{N}} + O(e^{-4\pi t/\sqrt{N}})$。当$\operatorname{Re} s > 3/2$时，伽马积分公式给出$\int_0^\infty e^{-ct}t^{s - 1}\,dt = \Gamma(s)c^{-s}$（对$c > 0$成立）。取$c = 2\pi n/\sqrt{N}$，并对$n$求和，
$$ \Lambda(E, s) = \int_0^\infty g(t)\,t^{s - 1}\,dt , $$ {#eq:bsdm-mellin}
其中求和与积分可以交换次序，因为$\sum_n |a_n|\Gamma(\sigma)(2\pi n/\sqrt{N})^{-\sigma}$有限。现在假设
$$ g(1/t) = w\,t^2 g(t) \quad \text{for all } t > 0 , $$ {#eq:bsdm-theta-identity}
取$w = \pm 1$。在@eq:bsdm-mellin的$(0, 1)$部分中令$t = 1/u$。则$\int_0^1 g(t)t^{s - 1}\,dt = \int_1^\infty g(1/u)u^{-s - 1}\,du = w\int_1^\infty g(u)u^{1 - s}\,du$，且
$$ \Lambda(E, s) = \int_1^\infty g(t)\bigl(t^{s - 1} + w\,t^{1 - s}\bigr)\,dt . $$ {#eq:bsdm-lambda-integral}
由于$g$指数衰减，该积分对每个$s$都收敛，并且是整函数。把$s$换成$2 - s$，积分乘以$w$，而@eq:bsdm-functional-equation。所以@eq:bsdm-theta-identity推出定理，其中$w(E) = w$。反之，由定理以及$\Lambda(E, s)$在竖直带上的有界性，由 Mellin 反演可得@eq:bsdm-theta-identity（见@diamond2005第5章）。

函数`Residual`测试`examples/T4/lseries`在$t = 1.2$处的@eq:bsdm-theta-identity。对于正确的导数和符号，$|g(1/t) - w\,t^2 g(t)|/|g(1/t)|$小于$10^{-10}$。对于$N/2$或$2N$，无论符号如何，它都大于$10^{-3}$。这与导数一致（排除了$N/2$和$2N$），并给出下面的根数。

| 曲线 | $N$ | $w(E)$ |
|---|---|---|
| 11a3, $y^2 + y = x^3 - x^2$ | 11 | $+1$ |
| $y^2 = x^3 - x$ | 32 | $+1$ |
| 37a, $y^2 + y = x^3 - x$ | 37 | $-1$ |
| 389a, $y^2 + y = x^3 + x^2 - 2x$ | 389 | $+1$ |
| 5077a, $y^2 + y = x^3 - 7x + 6$ | 5077 | $-1$ |

::: check chk:bsdm-l-function
1. 求 37a 的$a_{25}$和$a_{27}$。
2. $y^2 + y = x^3 - x^2$是否半稳定？$y^2 = x^3 - x$是否半稳定？
3. 为什么对每条曲线，当$t \to \infty$时$g(t)$的表现都像$e^{-2\pi t/\sqrt{N}}$那样？
:::
