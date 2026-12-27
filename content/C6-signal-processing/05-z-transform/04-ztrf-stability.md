---
title: 无需求根的稳定性
---

递推式$y[n] = 1.2\, y[n-1] - 0.8\, y[n-2] + 0.3\, y[n-3] + x[n]$稳定吗？可以求三次方程的根。本节用三次相除给出答案。

## 单位圆内的极点

::: theorem thm:ztrf-stability (递推关系的稳定性) {lean="none: the stability criterion needs the impulse responses of thm:ztrf-rational and the absolute summability of polynomials times powers, which the Lean files do not state"}
设零初始条件下的递推式@eq:ztrf-recursion的传递函数为最简形式$H = B/A$。它稳定，当且仅当$H$的每个极点$p \ne 0$都满足$|p| < 1$。
:::

::: proof
设所有$|p_i| < 1$。由@thm:ztrf-rational[(a)]，$h[n]$是有限个项$n^l p_i^n$之和，只有有限个样本例外。每个和$\sum_n n^l |p_i|^n$都有限，因此$h \in \ell^1$，由@thm:ltis-stability知系统稳定。

现在设$h \in \ell^1$，并令$w = \frac1z$。则$\sum_{n \ge 0} h[n] w^n$在$|w| \le 1$上绝对收敛，其模至多为$\lVert h \rVert_1$。当$|w| < 1$且$A \ne 0$时，它等于$B/A$。若$p$是满足$|p| \ge 1$的极点，则在闭单位圆盘的$w_0 = \frac1p$处有$A = 0$和$B \ne 0$。因此当$w \to w_0$从圆盘内部趋近时，$B/A$无界，矛盾。
:::

过去必须为零：公式$\frac{1}{1 - 2/z}$也来自稳定信号，对$n < 0$有$-2^n$，但没有零初始条件的递推式能算出它。极点在$z$平面中计数，所以稳定意味着极点位于圆内。极点位于$0$时无害。

::: pitfall pit:ztrf-cancelled (一个消去的极点)
递推式$y[n] = 2y[n-1] + x[n] - 2x[n-1]$有$H(z) = \frac{1 - 2/z}{1 - 2/z} = 1$。作为系统，它原样输出输入，是稳定的。但假设舍入使$y[0]$带有误差$10^{-10}$。误差按$e[n] = 2e[n-1]$变化，经过 40 步后为$2^{40} \cdot 10^{-10} = 110$。所以要在约分之前，先检查程序原样的分母$A$。
:::

## 舒尔与科恩判别法

以下设$P(z) = z^N + c_1 z^{N-1} + \dots + c_N$是实系数或复系数多项式。对于递推关系，取$c_j = -a_j$。则$P(z) = z^N A(z)$，当且仅当$P$的所有根都在开单位圆盘内时，程序安全。

相差一个符号，$c_N$等于各根之积。若$|c_N| \ge 1$，则有根的模至少为$1$。若$|c_N| < 1$，尚无法判断，但可以降一次。工具是反多项式$P^*(z) = z^N\, \overline{P(1/\bar z)} = 1 + \bar c_1 z + \dots + \bar c_N z^N$。对于$|z| = 1$，有$1/\bar z = z$，所以$|P^*(z)| = |P(z)|$。令$\gamma = c_N = P(0)$。则$P - \gamma P^*$的常数项为$0$，因此可把它除以$z$。

::: theorem thm:ztrf-schur-cohn (Schur 与 Cohn 判别法 {lean="none: 本库仅有 (a), not the step and the test itself"}
设$P$是$N \ge 1$次首一多项式，系数为复数，且设$\gamma = P(0)$。

（a）若$|\gamma| \ge 1$，则$P$有一个根满足$|z| \ge 1$。

（b）如果 $|\gamma| < 1$，那么
$$ Q(z) = \frac{P(z) - \gamma P^*(z)}{(1 - |\gamma|^2)\, z} $$ {#eq:ztrf-schur-step}
是一个首一多项式，次数为$N - 1$。$P$的所有根位于开单位圆盘内，当且仅当$Q$的所有根也位于开单位圆盘内。

（c）从$P_N = P$开始。只要$\gamma_n = P_n(0)$具有$|\gamma_n| < 1$，就令$P_{n-1}$为$P_n$的$Q$。若$P$的所有根都位于开单位圆盘内，当且仅当这一过程达到$P_0 = 1$，即$|\gamma_n| < 1$对$n = N, N-1, \dots, 1$成立。
:::

::: proof
(a)$N$个根的乘积为$(-1)^N \gamma$。若它们全都模小于$1$，则其乘积也会如此。

（b）$P - \gamma P^*$中$z^N$的系数是$1 - \gamma \bar \gamma$，常数项是$0$。所以$Q$是$N - 1$次首一多项式。令$G = P - \gamma P^* = (1 - |\gamma|^2)\, z\, Q$。

设$P$的所有根都在开圆盘内。在单位圆上$P \ne 0$，并且
$$ |P(z) - G(z)| = |\gamma|\, |P^*(z)| = |\gamma|\, |P(z)| < |P(z)| . $$ {#eq:ztrf-rouche}
由 Rouché 定理（@thm:argp-rouche），$G$在开圆盘内的零点个数与$P$相同，即$N$个。其中一个是因子$z$在$0$处的零点。其余$N - 1$个恰好是$Q$的所有根。

现在设$Q$的所有根都在开圆盘内。则$G$在其中$N$个零点，圆周上没有零点。若圆周上有一点满足$P(z_0) = 0$，则$|P^*(z_0)| = |P(z_0)| = 0$且$G(z_0) = 0$，矛盾。所以在圆周上$P \ne 0$，@eq:ztrf-rouche在圆周上成立，由同一定理，$P$在开圆盘内有$N$个零点。

(c) 若该过程到达没有根的 $P_0 = 1$，则由 (b)，$P_1, P_2, \dots, P_N$ 的全部根都位于开圆盘内。若过程停在 $P_n$，且 $|\gamma_n| \ge 1$，则由 (a)，$P_n$ 有一个根位于开圆盘外。再由 (b)，$P_{n+1}, \dots, P_N$ 也有根位于开圆盘外。
:::

数$\gamma_N, \dots, \gamma_1$是 **Schur-Cohn 判别法** 的测试数。实系数时它们是实数。停止只说明有根在单位圆上或圆外，仅此而已。例如$z - 1$和$z - 2$都会立刻停止，$z^2 + \frac52 z + 1$在$\gamma_2 = 1$处停止，尽管它的根是$-\frac12$和$-2$。

::: example ex:ztrf-schur-cohn (三个系数)
对本章开头提到的递推关系，$c = (-1.2,\ 0.8,\ -0.3)$。第一个测试数是$\gamma_3 = -0.3$，且$1 - \gamma_3^2 = 0.91$。第@eq:ztrf-schur-step步把$c_1$换成$\frac{-1.2 + 0.3 \cdot 0.8}{0.91} = -1.05495$，把$c_2$换成$\frac{0.8 - 0.3 \cdot 1.2}{0.91} = 0.48352$。于是$\gamma_2 = 0.48352$，且$\gamma_1 = \frac{-1.05495\, (1 - \gamma_2)}{1 - \gamma_2^2} = \frac{-1.05495}{1.48352} = -0.71111$。三个数的模都小于$1$，所以该递推稳定。最大根的模是$0.67354$。现在把$0.3$改为$0.7$。测试数为$-0.7$、$-0.07843$和$-1.36170$，递推不稳定。
:::

::: algorithm alg:ztrf-schur-cohn (由系数判断稳定性)
1. 输入：$c_0 = 1, c_1, \dots, c_N$ 是 $P$ 的系数。
2. 依次取$n = N, N-1, \dots, 1$：
3. | 设 $\gamma = c_n$；若 $\lvert \gamma \rvert \ge 1$，返回 "不稳定"
4. | 将 $c_j$ 替换为 $(c_j - \gamma\, \bar c_{n-j}) / (1 - \lvert \gamma \rvert^2)$ 用于 $0 \le j \le n - 1$，全部一次性完成
5. 返回“稳定”
:::

```go file=examples/C6/ztransform/schurcohn.go region=schur-cohn
c = append([]complex128(nil), c...)
for n := len(c) - 1; n > 0; n-- {
    k := c[n]
    test = append(test, k)
    m := real(k)*real(k) + imag(k)*imag(k)
    if m >= 1 {
        return test, false
    }
    q := make([]complex128, n)
    for j := range q {
        q[j] = (c[j] - k*cmplx.Conj(c[n-j])) / complex(1-m, 0)
    }
    c = q
}
return test, true
```

检验需要约$\frac{N^2}{2}$次乘法和同样多的除法。对10 000个次数不超过8的随机多项式，该程序给出的结果与计算出的根相同。

当$N = 2$且系数为实数时，稳定的递推关系构成@fig:ztrf-triangle上的三角形$|a_2| < 1$、$|a_1| < 1 - a_2$（见@exr:ztrf-triangle）。

::: figure fig:ztrf-triangle {fig=c6-ztrf-triangle width=0.7}
稳定的递推关系$y[n] = a_1 y[n-1] + a_2 y[n-2] + x[n]$（灰色三角形，不含其边）。在虚线抛物线$a_1^2 + 4 a_2 = 0$下方，极点是一对共轭复数$re^{\pm i\theta}$，满足$r^2 = -a_2$；在上方，极点是实数。圆点：具有稳定递推的样本点。叉号：具有不稳定递推的样本点。
:::

::: check chk:ztrf-stability
1. $y[n] = -0.5\, y[n-2] + x[n]$是否稳定？求出极点，然后进行检验。
2. 进行$P(z) = z^3 - 0.9 z^2 + 0.5 z + 0.2$的检验。
3. 所有$a_j \ge 0$和$\sum_j a_j \ge 1$。证明该程序不稳定。查看$P(1)$。
:::
