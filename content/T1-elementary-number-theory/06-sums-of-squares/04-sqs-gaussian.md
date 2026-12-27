---
title: 高斯整数
---

恒等式$x^2 + y^2 = (x + yi)(x - yi)$把两个平方数之和变成乘积。高斯在1832年使用这个环来研究四次幂的剩余@irelandrosen1990。我们在形如$x + yi$的数构成的环中工作。

::: definition def:sqs-gaussian-integer (高斯整数)
高斯整数是形如$\alpha = a + bi$且$a, b \in \mathbb{Z}$的复数。它们组成的集合记作$\mathbb{Z}[i]$。
:::

每个$\alpha \in \mathbb{Z}[i]$都是**高斯整数**。高斯整数的和、差与积仍是高斯整数。整除的定义与$\mathbb{Z}$中相同：$\beta \mid \alpha$当且仅当存在$\kappa \in \mathbb{Z}[i]$，使得$\alpha = \kappa \beta$。

::: definition def:sqs-norm (范数)
$\alpha = a + bi$的范数是$N(\alpha) = \alpha \bar\alpha = a^2 + b^2$，其中$\bar\alpha = a - bi$。
:::

所以$N(\alpha) = |\alpha|^2$是**高斯整数$\alpha$的范数**。它是非负整数，只在$\alpha = 0$时为零，且$N(\alpha \beta) = N(\alpha) N(\beta)$，这又是@prop:sqs-brahmagupta。若$\beta \mid \alpha$，则在$\mathbb{Z}$中有$N(\beta) \mid N(\alpha)$。单位是1的因数。单位的范数整除1，所以单位是$\pm 1$和$\pm i$。两个高斯整数互为相伴数，如果一个等于另一个乘以一个单位。

::: definition def:sqs-gaussian-prime (高斯素数)
一个高斯整数$\pi$若不是0且不是单位，则称其为素数，当且仅当它的每一个因数要么是单位，要么是$\pi$的相伴数。
:::

这样的$\pi$是**高斯素数**。若$N(\pi)$是$\mathbb{Z}$中的素数，则$\pi$是高斯素数：它的因数范数为1或$N(\pi)$；范数为$N(\pi)$的因数$\beta$给出$\pi = \kappa \beta$，其中$N(\kappa) = 1$。所以$1 + i$、$2 + i$和$3 + 2i$是高斯素数，而$5 = (2 + i)(2 - i)$不是。

## 带余数的除法

::: proposition prop:sqs-gaussian-division (带余数的除法)
设$\alpha, \beta \in \mathbb{Z}[i]$，且$\beta \neq 0$。则存在$\kappa, \rho \in \mathbb{Z}[i]$，使得$\alpha = \kappa \beta + \rho$，且$N(\rho) \leq N(\beta)/2$。
:::

::: proof
把复数$\alpha / \beta = s + ti$写成$s, t$为有理数的形式。设$m$和$n$分别为最接近$s$和$t$的整数，所以$|s - m| \leq \frac12$且$|t - n| \leq \frac12$，并令$\kappa = m + ni$。则$\rho = \alpha - \kappa \beta$是高斯整数，且
$$
N(\rho) = |\alpha / \beta - \kappa|^2 \, N(\beta) = \bigl( (s - m)^2 + (t - n)^2 \bigr) N(\beta) \leq \tfrac12 N(\beta) .
$$
:::

商$\kappa$是距离$\alpha / \beta$最近的格点，如@fig:sqs-gaussian-division所示。

::: figure fig:sqs-gaussian-division {fig=t1-sqs-gaussian-division width=0.6}
$\alpha = 27 + 23i$除以$\beta = 8 + i$。商$\alpha / \beta = (239 + 157i)/65 \approx 3.68 + 2.42i$位于以$\kappa = 4 + 2i$为中心的单位正方形内。余数$\rho = \alpha - \kappa \beta = -3 + 3i$的范数为$18 \leq 65/2$。
:::

如同$\mathbb{Z}$中一样，反复做带余除法就得到欧几里得算法。余数的范数逐渐减小，所以算法会停止。

::: algorithm alg:sqs-gaussian-gcd (高斯整数中的欧几里得算法)
1. 给定 $\alpha, \beta \in \mathbb{Z}[i]$
2. 当 $\beta \neq 0$
3. | 取最接近$\alpha / \beta$的高斯整数$\kappa$
4. | 将$(\alpha, \beta)$替换为$(\beta, \alpha - \kappa \beta)$
5. 返回 $\alpha$
:::

结果$\gamma$是$\alpha$和$\beta$的一个最大公因数：它能整除两者，且每个公因数都能整除它。它在单位意义下是唯一的。逆向执行这些步骤可将$\gamma = \mu \alpha + \nu \beta$表示为$\mu, \nu \in \mathbb{Z}[i]$，这与在F1中的贝祖恒等式一致。F1的证明可以逐字套用。如果高斯素数$\pi$整除$\alpha \beta$但不整除$\alpha$，则$\gcd(\pi, \alpha) = 1$，因此$1 = \mu \pi + \nu \alpha$，且$\pi$整除$\beta = \mu \pi \beta + \nu \alpha \beta$。这是在$\mathbb{Z}[i]$中的欧几里得引理。每一个非零非单位均可表示为高斯素数的乘积，通过归纳法按范数进行证明。由欧几里得引理可知，该乘积在顺序和单位意义下是唯一的。所以$\mathbb{Z}[i]$具有唯一分解性。

## 高斯素数

::: theorem thm:sqs-gaussian-primes (高斯素数)
在相差一个单位的意义下，高斯素数是：

- $1 + i$，范数为2；
- 满足$q \equiv 3 \pmod 4$的素数$\mathbb{Z}$，范数为$q^2$；
- 对每个素数$p = a^2 + b^2 \equiv 1 \pmod 4$，$a + bi$和$a - bi$，范数为$p$；这两个数不是相伴数。
:::

::: proof
设$\pi$为高斯素数。它整除$\pi \bar\pi = N(\pi)$，即$\mathbb{Z}$中的若干素数之积，故由欧几里得引理，它整除其中一个，不妨设为$p$。于是$N(\pi) \mid N(p) = p^2$，所以$N(\pi)$是$p$或$p^2$。

若$N(\pi) = p$，则$\pi = a + bi$且$a^2 + b^2 = p$，所以$p = 2$，且$\pi$与$1 + i$是相伴数，或$p \equiv 1 \pmod 4$。若$N(\pi) = p^2$，则$p = \kappa \pi$且$N(\kappa) = 1$，所以$p$本身是高斯素数。这对$p = 2$和$p \equiv 1 \pmod 4$不成立，因为$p = (a + bi)(a - bi)$，而这两个因子的范数都是$p$。所以$p \equiv 3 \pmod 4$。

反过来，上面列出的每个范数为素数的数都是高斯素数。满足$q \equiv 3 \pmod 4$的素数也是：若因数$\beta$既不是单位也不是相伴数，则$N(\beta) = q$，但$q$不能写成两个平方数之和。最后，若$a - bi = \varepsilon (a + bi)$，其中$\varepsilon$是单位，检查四个单位得到$a = 0$、$b = 0$或$a = \pm b$，这对奇素数$a^2 + b^2$是不可能的。
:::

@fig:sqs-gaussian-plane展示了范数小于400的高斯素数。该图具有正方形的对称性，因为单位和共轭都把素数映为素数。

::: figure fig:sqs-gaussian-plane {fig=t1-sqs-gaussian-plane width=0.7}
范数$a^2 + b^2 < 400$的316个高斯素数$a + bi$。在坐标轴（橙色）上的是不超过19且满足$q \equiv 3 \pmod 4$的素数及其相伴数。其余素数的范数为$2$或$p \equiv 1 \pmod 4$。
:::

现在可以证明@prop:sqs-r2。写$n = 2^c \prod p_j^{e_j} \prod q_k^{f_k}$，且$p_j = \pi_j \bar\pi_j$。若$x + yi$的范数为$n$，它的素数分解具有形式
$$
x + yi = \varepsilon \, (1 + i)^c \prod_j \pi_j^{u_j} \bar\pi_j^{\,e_j - u_j} \prod_k q_k^{f_k / 2} ,
$$
因为范数相乘必须得到$n$。每个$q_k$的范数为$q_k^2$，所以所有$f_k$都必须是偶数。反过来，任选单位$\varepsilon$和$0 \leq u_j \leq e_j$，都给出一个点；由唯一分解，不同的选择给出不同的点。所以当所有$f_k$都是偶数时，$r_2(n) = 4 \prod (e_j + 1)$，否则为0。

## 快速求出 x 和 y

高斯最大公约数算法约用$\log p$步求出$p = x^2 + y^2$。

::: algorithm alg:sqs-two-squares (一个素数表示为两个平方数的和)
1. 给定一个素数 $p \equiv 1 \pmod 4$
2. 求满足$\left(\frac{c}{p}\right) = -1$的$c$，依次试$c = 2, 3, 4, \dots$
3. 设 $a = c^{(p-1)/4} \bmod p$
4. 设$x + yi$是$p$和$a + i$的最大公约数，由@alg:sqs-gaussian-gcd得到
5. 返回 $(|x|, |y|)$
:::

由欧拉准则，$a^2 = c^{(p-1)/2} \equiv -1 \pmod p$。所以$p \mid a^2 + 1 = (a + i)(a - i)$。由@thm:sqs-gaussian-primes，$p = \pi \bar\pi$且$N(\pi) = p$，且$\pi$整除$a + i$或$a - i$。在第二种情形下，$\bar\pi$整除$a + i$。无论哪种情形，最大公约数$\gamma$都有一个范数为$p$的因数。但$p \nmid a + i$，因为$(a + i)/p$的虚部是$1/p$。所以$\gamma$不是$p$的相伴数，且$N(\gamma) = p$。当$p = 13$及其$a = 5$时，做一次带余除法得$13 = 3 (5 + i) + (-2 - 3i)$，再做一次余数为0。所以$13 = 2^2 + 3^2$。Go 软件包`squares`采用这个算法。

```go file=examples/T1/squares/squares.go region=gcd
    for w != (Gauss{}) {
        k := Quo(z, w)            // the lattice point nearest to z/w
        z, w = w, z.Sub(k.Mul(w)) // the remainder has norm at most N(w)/2
    }
    return z
```

::: check chk:sqs-gaussian
1. 计算 $N(3 + 4i)$，并将 $3 + 4i$分解为高斯素数。
2. 2、3、7 和 13 中哪些是高斯素数？
3. 用$7 + 5i$除以$2 + i$求余数，如@prop:sqs-gaussian-division所示。
:::
