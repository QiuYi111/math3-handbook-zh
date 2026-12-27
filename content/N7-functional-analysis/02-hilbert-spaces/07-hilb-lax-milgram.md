---
title: Lax-Milgram 定理
---

边值问题
$$ -u'' + u = f \quad \text{on } (0, 1) , \qquad u(0) = u(1) = 0 $$
对于$f = 1$，解为$u(x) = 1 - \cosh(x - \frac12) / \cosh \frac12$。事实上$u'' = -\cosh(x - \frac12)/\cosh \frac12$，所以$-u'' + u = 1$，并且$u(0) = u(1) = 0$。它的最大值是$u(\frac12) = 1 - 1/\cosh \frac12 \approx 0.11318$。对一般的$f \in L^2[0, 1]$，不存在这样的公式。本节证明该问题在弱意义下恰有一个解，并用伽辽金法求出它。

## 弱形式

假设$u$具有两个连续导数且满足该问题。将方程乘以$v \in H_0^1$并积分。由于$v(0) = v(1) = 0$，对$-\int u'' v$进行分部积分可得$\int u' v'$，并
$$ \int_0^1 (u' v' + u v) = \int_0^1 f v \qquad \text{for all } v \in H_0^1 . $$
这个问题形式只需对$u$求一次导数，见$L^2$。其左边是$u$与$v$的双线性型，右边是$v$的有界泛函。

::: definition def:hilb-coercive (有界且强制的双线性型)
设$H$为实希尔伯特空间，$a : H \times H \to \mathbb{R}$为双线性型。若存在常数$C$，对所有$u, v$都有$|a(u, v)| \le C \lVert u \rVert \lVert v \rVert$，则称双线性型$a$有界。有界双线性型$a$称为**强制双线性型**，若存在$\alpha > 0$，使得对所有$u \in H$都有$a(u, u) \ge \alpha \lVert u \rVert^2$。
:::

::: lean def:hilb-coercive
:::

形式不必对称。一个内积是具有$\alpha = C = 1$的对称强正定形式。

::: example ex:hilb-coercive-form ($H_0^1$上的一个强制型)
在$H_0^1$上定义$a(u, v) = \int_0^1 (u' v' + u v)$。则$a(u, u) = \lVert u \rVert^2 + \int u^2 \ge \lVert u \rVert^2$，所以$\alpha = 1$成立。由$L^2$中的柯西-施瓦茨不等式及@prop:hilb-h01的第2部分，
$$ \Big| \int_0^1 u v \Big| \le \Big( \int u^2 \Big)^{1/2} \Big( \int v^2 \Big)^{1/2} \le \frac16 \lVert u \rVert \lVert v \rVert , $$
所以$|a(u, v)| \le \frac76 \lVert u \rVert \lVert v \rVert$，且$C = \frac76$可行。方程$-u'' + u' + u = f$中的型$b(u, v) = a(u, v) + \int_0^1 u' v$不对称。它以相同的$\alpha$取强制值，因为$\int u' u = \frac12 (u(1)^2 - u(0)^2) = 0$。
:::

型可以有界而不强制。设$a(u, v) = \int_0^1 (u' v' - \pi^2 u v)$为$-u'' - \pi^2 u = f$的型。对$u = \sin \pi x$得到$a(u, u) = 0$，而$u$满足边界条件$u(0) = u(1) = 0$，解方程$-u'' - \pi^2 u = 0$，所以解不唯一。@exr:hilb-lax-milgram-second表明对每个$c < \pi^2$，$\int (u' v' - c u v)$都是强制的。

::: definition def:hilb-weak-solution (弱解)
设$f \in L^2[0, 1]$。方程$-u'' + u = f$在边界条件$u(0) = u(1) = 0$下的弱解是函数$u \in H_0^1$，满足$a(u, v) = \int_0^1 f v$对所有$v \in H_0^1$成立，其中$a$是@ex:hilb-coercive-form中的型。
:::

::: lean def:hilb-weak-solution
:::

具有二阶连续导数的解是弱解，由上面的分部积分可知。反之，设弱解$u$具有二阶连续导数，且$f$连续。反过来做分部积分。则$g = -u'' + u - f$连续且$\int g v = 0$对所有$v \in H_0^1$成立。若$g(x_0) > 0$，在$x_0$附近取小帐篷函数$v$可得$\int g v > 0$。所以$g = 0$，$u$是该问题的解。

## 定理

::: theorem thm:hilb-lax-milgram (Lax-Milgram 定理)
设$H$为实希尔伯特空间，$a$是$H$上的强制双线性型，常数为$C$和$\alpha$，$\ell$是$H$上的有界线性泛函。则存在唯一的$u \in H$，使得
$$ a(u, v) = \ell(v) \qquad \text{for all } v \in H , $$
且$\lVert u \rVert \le \lVert \ell \rVert / \alpha$。
:::

::: proof
由@thm:hilb-riesz-frechet可知，存在有界线性映射$A$，满足$a(u, v) = \langle A u, v \rangle$，以及一个向量$w$，满足$\ell(v) = \langle w, v \rangle$，因此该方程可写为$A u = w$。这里$\lVert A u \rVert^2 = a(u, A u) \le C \lVert u \rVert \lVert A u \rVert$，所以$\lVert A \rVert \le C$。对于$\rho > 0$和$v \in H$，
$$ \lVert v - \rho A v \rVert^2 = \lVert v \rVert^2 - 2 \rho \, a(v, v) + \rho^2 \lVert A v \rVert^2 \le (1 - 2 \rho \alpha + \rho^2 C^2) \lVert v \rVert^2 . $$
取$\rho = \alpha / C^2$和$T u = u - \rho (A u - w)$。取$v = u - u'$时，得$\lVert T u - T u' \rVert^2 \le (1 - \alpha^2 / C^2) \lVert u - u' \rVert^2$。由@thm:cmap-banach，$T$是压缩映射，恰有一个不动点，而$T$的不动点就是解。@exr:hilb-lax-milgram-proof给出了细节。关于界，有$\alpha \lVert u \rVert^2 \le a(u, u) = \ell(u) \le \lVert \ell \rVert \lVert u \rVert$。
:::

::: lean thm:hilb-lax-milgram
:::

这是**Lax-Milgram定理**[@laxmilgram1954]。对于对称的$a$，内积$a$的Riesz-Fréchet定理直接给出$u$。该定理用于非对称形式，例如@ex:hilb-coercive-form的形如$b$的形式。

::: example ex:hilb-lax-milgram-one ($f = 1$的解)
取 $a$ 的形式，即 @ex:hilb-coercive-form 在 $H_0^1$ 上的形式，以及由 @prop:hilb-h01 所限定的 $\ell(v) = \int_0^1 f v$ 与 $f \in L^2[0, 1]$。该定理对每个 $f$ 恰好给出一个弱解 $u$。

对于$f = 1$，开口函数$u = 1 - \cosh(x - \frac12)/\cosh \frac12$具有两个连续的导数，因此它是弱解。由$\alpha = 1$和$C = \frac76$可知压缩因子为$\sqrt{1 - 36/49} = \frac{\sqrt{13}}{7} \approx 0.515$。$\ell$的范数为$\frac{1}{\sqrt{12}} \approx 0.2887$，依据@sec:hilb-riesz。解的范数为
$$ \lVert u \rVert = \Big( \int_0^1 \frac{\sinh^2 (x - \frac12)}{\cosh^2 \frac12} \, dx \Big)^{1/2} = \Big( \frac{\sinh 1 - 1}{2 \cosh^2 \frac12} \Big)^{1/2} \approx 0.2625 , $$
这小于$\lVert \ell \rVert / \alpha \approx 0.2887$，正如定理所述。
:::

## 伽辽金法

该定理未给出$u$的公式。伽辽金方法将$H$替换为有限维子空间$V$，并在该子空间中求解相同的方程。

::: proposition prop:hilb-galerkin (伽辽金法)
设$H$、$a$和$\ell$如@thm:hilb-lax-milgram所述，解为$u$，且设$V \subseteq H$为有限维子空间。

1. 对于所有$v \in V$，恰好存在一个$u_V \in V$具有$a(u_V, v) = \ell(v)$。
2. 对所有$v \in V$，$a(u - u_V, v) = 0$。
3. $\lVert u - u_V \rVert \le \frac{C}{\alpha} \, \operatorname{dist}(u, V)$.
:::

::: proof
1. $V$是闭合的，因此是一个希尔伯特空间，且$a$和$\ell$在$V$上的限制满足该定理的条件。
2. 对$v \in V$，用$a(u, v) = \ell(v)$减去$a(u_V, v) = \ell(v)$。
3. 设$v \in V$。则$u_V - v \in V$，由第2部分得$a(u - u_V, u_V - v) = 0$。所以
$$ \alpha \lVert u - u_V \rVert^2 \le a(u - u_V, u - u_V) = a(u - u_V, u - v) \le C \lVert u - u_V \rVert \lVert u - v \rVert . $$
除以$\alpha \lVert u - u_V \rVert$，并对$v \in V$取下确界。
:::

::: lean prop:hilb-galerkin
:::

第三部分是Céa引理。对于对称的$a$，第二部分说明$u_V$是$u$关于内积$a$在$V$上的正交投影。

在$H_0^1$处取帽子。令$h = 1/(n + 1)$和$x_i = i h$。帽子$\varphi_i$在$1$处为$x_i$，在其他节点处为$0$，并在外部满足$(x_{i-1}, x_{i+1})$，且在节点之间呈线性关系。令$V_n$为$\varphi_1, \dots, \varphi_n$的张成，即以节点为拐点的折线。写出$u_n = \sum_j c_j \varphi_j$。则第一部分是线性方程组$\sum_j a(\varphi_j, \varphi_i) c_j = \ell(\varphi_i)$。关于@ex:hilb-coercive-form的形式，
$$ a(\varphi_i, \varphi_i) = \frac2h + \frac{2h}{3} , \qquad a(\varphi_i, \varphi_{i \pm 1}) = -\frac1h + \frac{h}{6} , $$
并且 $a(\varphi_i, \varphi_j) = 0$ 对于 $|i - j| \ge 2$。因此矩阵是三对角矩阵。值 $u_n(x_i)$ 是 $c_i$。

::: example ex:hilb-galerkin-one (一顶帽子和四顶帽子)
取$f = 1$和$n = 1$，则$h = \frac12$，且$\varphi_1$是顶点$1$在$\frac12$处的帐篷函数。于是$a(\varphi_1, \varphi_1) = 4 + \frac13 = \frac{13}{3}$且$\ell(\varphi_1) = \int_0^1 \varphi_1 = \frac12$，所以$c_1 = \frac{3}{26} \approx 0.11538$。真值是$u(\frac12) \approx 0.11318$。

有$n = 4$顶帽子，$h = \frac15$，系统给出节点值$0.073197$，$0.109073$，$0.109073$，$0.073197$。真实值$u(\frac15) \approx 0.072974$和$u(\frac25) \approx 0.108743$与它们的偏差小于$4 \cdot 10^{-4}$。@fig:hilb-galerkin展示了$u$，$u_1$和$u_4$。
:::

::: figure fig:hilb-galerkin {fig=n7-hilb-galerkin width=0.95}
左图：解$u$满足$-u'' + u = 1$和$u(0) = u(1) = 0$（黑色曲线），图中还有它的伽辽金解$u_1$（一个帽子函数）和$u_4$（四个帽子函数），它们都是折线。右图：误差$\lVert u - u_n \rVert$按$H_0^1$的范数度量，随步长$h = 1/(n + 1)$变化，对应$n = 1, 2, 4, 9, 19$。这些点非常接近直线$0.267 \, h$。
:::

图中的误差与$h$成正比。Céa引理解释了它们趋向于$0$的原因。设$I_n u \in V_n$为折线，其具有$I_n u(x_i) = u(x_i)$。在单元$(x_i, x_{i+1})$上，其斜率为$(u(x_{i+1}) - u(x_i)) / h$，即$u'$在该单元上的平均值。因此有$(I_n u)' = E_h u'$，其中$E_h g$取每个单元上$g$的平均值。由柯西-施瓦茨不等式可知，一个单元上$g$的平均值的平方不超过$|g|^2$的平均值，故有$\lVert E_h g \rVert_2 \le \lVert g \rVert_2$。对于连续函数$g$，设$\omega_g(h)$为满足$|s - t| \le h$的最大$|g(s) - g(t)|$。则在每一点处有$|g - E_h g| \le \omega_g(h)$，因此有$\lVert g - E_h g \rVert_2 \le \omega_g(h)$。从而
$$ \lVert u' - E_h u' \rVert_2 \le \lVert u' - g \rVert_2 + \lVert g - E_h g \rVert_2 + \lVert E_h (g - u') \rVert_2 \le 2 \lVert u' - g \rVert_2 + \omega_g(h) . $$
由@thm:lsp-dense可知，$\lVert u' - g \rVert_2$可被任意缩小，然后将$\omega_g(h) \to 0$化为$h \to 0$，因为$g$是均匀连续的。所以$\operatorname{dist}(u, V_n) \le \lVert u - I_n u \rVert = \lVert u' - E_h u' \rVert_2 \to 0$成立，且在$H_0^1$中由Céa引理得$u_n \to u$。由@prop:hilb-h01的第2部分可知，收敛性也是均匀的。

::: algorithm alg:hilb-galerkin (伽辽金法配合帽子函数)
1. 给定$n$和$f$；设$h = 1/(n + 1)$、$d = 2/h + 2h/3$和$e = -1/h + h/6$
2. 对于$i = 1, \dots, n$，设$b_i = h f(i h)$
3. 设$e_1' = e / d$和$c_1 = b_1 / d$
4. 对于$i = 2, \dots, n$
5. | 设$m = d - e \, e_{i-1}'$
6. | 设$e_i' = e / m$和$c_i = (b_i - e \, c_{i-1}) / m$
7. 对于$i = n - 1, \dots, 1$，设$c_i = c_i - e_i' c_{i+1}$
8. 返回 $c_1, \dots, c_n$，节点处 $u_n$ 的值
:::

第2步用$h f(x_i)$替代$\ell(\varphi_i) = \int f \varphi_i$，因为$\int \varphi_i = h$。第3至第7步是对三对角矩阵的高斯消元，需要$O(n)$次运算。

```go file=examples/N7/hilbert/hilbert.go region=galerkin
d, e := 2/h+2*h/3, -1/h+h/6 // the diagonal and the entries next to it
cp := make([]float64, n)    // the new upper entries
c := make([]float64, n)     // first the new right side, then the solution
for i := 0; i < n; i++ {
    b := h * f(float64(i+1)*h)
    if i == 0 {
        cp[i], c[i] = e/d, b/d
        continue
    }
    m := d - e*cp[i-1]
    cp[i], c[i] = e/m, (b-e*c[i-1])/m
}
for i := n - 2; i >= 0; i-- {
    c[i] -= cp[i] * c[i+1]
}
return c
```

::: check chk:hilb-lax-milgram
1. $a(u, v) = \int_0^1 (u' v' + 2 u' v + u v)$在$H_0^1$上是否是凸的？它是否是对称的？
2. 写出$-u'' = 1$和$u(0) = u(1) = 0$的弱形式。$\alpha$和$C$中哪些成立？弱解是什么？
3. 用一个帽子函数的伽辽金法求解$-u'' = 1$。将$c_1$与真实值$u(\frac12)$进行比较。
:::
