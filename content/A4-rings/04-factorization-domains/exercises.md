---
title: 练习
---

::: exercise exr:ufd-associates-zi {level=1}
在$\mathbb{Z}[i]$中：

1. 列出$3 + 2i$和$4 - i$的四个关联式。
2. 决定$1 + 3i$、$-3 + i$、$3 - i$和$-1 - 3i$中哪些是$3 + i$的相伴元素；
3. 找出具有正实部且虚部非负的$-5 - 2i$的共轭。
:::

::: exercise exr:ufd-3-prime-zi {level=1}
$3$是$\mathbb{Z}[i]$中的素元吗？$5$是吗？使用$\mathbb{Z}[i]/(3)$在@ex:rquo-gaussian-mod-3中的九类，以及$5$的因子$2 + i$。
:::

::: exercise exr:ufd-gcd-algorithm {level=1}
运行 @alg:ufd-gaussian-gcd于 $a = 4 + 7i$ 和 $b = 2 - i$。写出每一项除法步骤，求出 $\gcd(a, b)$，并在 $\mathbb{Z}[i]$ 中利用 $sa + tb = \gcd(a, b)$ 求出 $s$ 和 $t$。
:::

::: exercise exr:ufd-sqrt-minus-two {level=2}
设 $R = \mathbb{Z}[\sqrt{-2}]$，其范数为 $N(a + b\sqrt{-2}) = a^2 + 2b^2$。

1. 证明对于$a$，$b \in R$带有$b \neq 0$，存在$q$，$r$带有$a = qb + r$和$N(r) \leq \tfrac34 N(b)$。因此$R$是欧几里得的。
2. 将$3$、$6$和$11$在$R$中分解为不可约因式。
3. 证明$\pm 1$是唯一的单位，且$1 + \sqrt{-2}$与$1 - \sqrt{-2}$不是互为相伴元。
:::

::: exercise exr:ufd-3-sqrt-minus-five {level=2}
在$\mathbb{Z}[\sqrt{-5}]$中，设$P$、$Q$和$Q'$为@sec:ufd-failure的理想。

1. 证明$3$不可约且不是素元。
2. 证明$P = \{a + b\sqrt{-5} : a \equiv b \pmod 2\}$和$Q = \{a + b\sqrt{-5} : a \equiv b \pmod 3\}$，并以相同方式求得$Q'$。由此推知商集分别有 2、3 和 3 个元素。
3. 证明 $QQ' = (3)$、$PQ = (1 + \sqrt{-5})$ 和 $PQ' = (1 - \sqrt{-5})$。
:::

::: exercise exr:ufd-associate-of-prime {level=2}
设$R$为一个区域，设$p \in R$，设$u$为一个单位。

1. 证明若$p$不可约，则$up$不可约；若$p$是素元，则$up$是素元。
2. 再用理想证明@prop:ufd-prime-irreducible：若$(p)$是非零素理想且$(p) \subseteq (a)$，则$(a) = (p)$或$(a) = R$。
:::

::: exercise exr:ufd-pid-prime-maximal {level=2}
设$R$为一个PID。证明$R$中的每一个非零素理想都是极大的，并且它是$(p)$中的一个不可约元$p$。找出一个不是PID但具有非零素理想且该素理想不是极大的整环。
:::

::: exercise exr:ufd-lcm {level=2}
设$R$为一个唯一分解整环，其中$a = u \prod p_j^{e_j}$和$b = v \prod p_j^{f_j}$如@sec:ufd-ufd所述，允许指数$0$。

1. 证明$d = \prod p_j^{\min(e_j, f_j)}$是$a$和$b$的最大公因数。
2. $a$与$b$的一个最小公倍数是能被每一个公倍数整除的公倍数。证明$m = \prod p_j^{\max(e_j, f_j)}$就是一个这样的数。
3. 证明 $dm \sim ab$。
:::

::: exercise exr:ufd-norm-prime {level=2}
设 $R = \mathbb{Z}[\sqrt{d}]$为一个无平方因子整数 $d < 0$，其范数为 $N(a + b\sqrt d) = a^2 - db^2$。

1. 证明：若一个元素的范数是$\mathbb{Z}$中的素数，则该元素不可约。
2. 以$\mathbb{Z}[i]$中的例子说明，不可约元的范数不必是素数。
3. 证明$\mathbb{Z}[\sqrt{-5}]$中范数为$4$、$6$或$9$的元素是不可约元。
:::

::: exercise exr:ufd-factor-length {level=3}
设 $R = \mathbb{Z}[\sqrt{-5}]$。

1. 证明$R$中的不可约元的范数至少为4。
2. 用范数的归纳法证明：每一个非零、非单位的$a$都是不可约元的乘积，且这样的乘积至多有$\log_4 N(a)$个因子。
3. 求$6$和$9$分解为不可约元的所有分解式，忽略顺序和单位。
:::

::: exercise exr:ufd-gaussian-primes-quotient {level=3}
设$\pi$为高斯素数。

1. 若$N(\pi) = p$为素数，证明映射$\mathbb{Z} \to \mathbb{Z}[i]/(\pi)$是满射，核为$p\mathbb{Z}$，因此$\mathbb{Z}[i]/(\pi) \cong \mathbb{F}_p$。
2. 若$\pi = q$，且$q \equiv 3 \pmod 4$，证明$\mathbb{Z}[i]/(q)$是含$q^2$个元素的域。
3. 由此得出：对每个高斯素数$\pi$，$\mathbb{Z}[i]/(\pi)$都是含$N(\pi)$个元素的域。
:::

::: exercise exr:ufd-zx-not-pid {level=3}
环$\mathbb{Z}[x]$是唯一分解整环（第五章）。

1. 证明$1$是$2$与$x$在$\mathbb{Z}[x]$中的最大公因数，且不存在$s$、$t$使$2s + xt = 1$成立。因此@prop:ufd-pid-bezout在唯一分解整环（UFD）中不成立。
2. 证明不可约元$x$生成的素理想不是极大理想。
3. 设$F$是一个域。在$F[x, y]$中证明$\gcd(x, y) = 1$，并证明$(x, y)$不是主理想。
:::

::: exercise exr:ufd-semigroup-ring {level=3}
设$R = \mathbb{Z}[x^2, x^3]$，即$\mathbb{Z}$上不含$x$项的多项式环。

1. 证明$R$的单位是$\pm 1$，且$x^2$与$x^3$在$R$中不可约。
2. 证明$x^6 = x^2 \cdot x^2 \cdot x^2 = x^3 \cdot x^3$是两种分解为不可约元的分解式，且两者的因子个数不同。
3. 证明$x^5$和$x^6$在$R$中没有最大公因式。
:::

::: exercise exr:ufd-eisenstein-integers {level=3}
设$\omega = (-1 + \sqrt{-3})/2$，$R = \mathbb{Z}[\omega] = \{a + b\omega : a, b \in \mathbb{Z}\}$，其中$N(a + b\omega) = a^2 - ab + b^2$。

1. 证明$R$是一个环，$N(\alpha) = \alpha\bar\alpha$，且单位元是$\pm 1$、$\pm\omega$、$\pm\omega^2$。
2. 证明每个复数到$R$中某一点的距离小于1。由此推得$R$对$N$是欧几里得的。
3. 证明$3 = -\omega^2 (1 - \omega)^2$，证明$2$在$R$中是素元，且证明$7 = (3 + \omega)(3 + \omega^2)$。
:::

::: exercise exr:ufd-sum-two-squares-n {level=3}
设$n \geq 1$为一个整数。

1. 证明$n$是两个平方数之和，当且仅当对某个$\alpha \in \mathbb{Z}[i]$有$n = N(\alpha)$。
2. 利用@thm:ufd-gaussian-primes证明：$n$是两个平方数之和，当且仅当每个满足$q \equiv 3 \pmod 4$的素数整除$n$的次数为偶数。
3. 将$65$用两种在顺序和符号上互不相同的方式写成两个平方数之和，并利用$65$在$\mathbb{Z}[i]$中的因子来解释这两种方式。
:::

::: exercise exr:ufd-kummer {level=4 source=kummer1847}
库默尔用判别法描述理想素因子：一个同余式，用来判断该理想素因子是否整除给定的数。在$R = \mathbb{Z}[\sqrt{-5}]$中沿用他的想法，其中$\alpha = a + b\sqrt{-5}$。

1. 称理想素$\mathfrak p$整除$\alpha$当$a \equiv b \pmod 2$成立；称$\mathfrak q$整除$\alpha$当$a \equiv b \pmod 3$成立；称$\mathfrak q'$整除$\alpha$当$a \equiv -b \pmod 3$成立。证明每个判别法都具有素性：若它对$\alpha\beta$成立，则它对$\alpha$或$\beta$成立。
2. 证明$R$中没有任何元素$\gamma$具有性质“$\gamma \mid \alpha$当且仅当$\mathfrak p$整除$\alpha$”。因此$\mathfrak p$是理想：它不是$R$中的元素。
3. 定义$\mathfrak p$在$\alpha$中的指数为使$\alpha \in P^k$成立的最大$k$，$\mathfrak q$与$\mathfrak q'$同理。求$2$、$3$、$1 + \sqrt{-5}$和$1 - \sqrt{-5}$中的指数，并证明$6$的两种分解都给出$\mathfrak p^2 \mathfrak q \mathfrak q'$。
4. 证明$P^2$、$Q^2$和$Q'^2$都是主理想。因此，每个理想素的平方都是$R$中的元素。
:::

::: exercise exr:ufd-motzkin {level=4 source=motzkin1949}
设$\theta = (1 + \sqrt{-19})/2$和$R = \mathbb{Z}[\theta]$，且$N(a + b\theta) = a^2 + ab + 5b^2$。依照莫茨金的论证，证明$R$不存在欧几里得函数。

1. 证明$N$是乘性的，$R$的单位是$\pm 1$，且没有任何元素的范数为$2$或$3$。
2. 假设$\delta$是$R$上的欧几里得函数。设$u$是范数值$\delta$最小的非零非单位元素。证明$R$中每个元素模$u$同余于$0$、$1$或$-1$。
3. 推得$u$整除$2$或$3$，然后推得$u$是$2$或$3$的相伴元。
4. 证明$R/(2)$有4个元素，$R/(3)$有9个元素，并得出结论。
:::

::: exercise exr:ufd-factor-compute {level=2 compute=true}
使用`gaussint`包中的@alg:ufd-gaussian-factor。

1. 分解 $2025 + 1000i$、$10^6 + i$ 和 $12345 + 6789i$，并用 `Product` 验证每个答案。
2. 对于$x = 10^3$、$10^4$、$10^5$和$10^6$，统计范数不超过$x$的高斯素数（标准形式）的个数。将这些个数与$x / \ln x$比较。
3. 对于每个小于$10^6$且满足$p \equiv 1 \pmod 4$的素数，用`TwoSquares`计算$a$和$b$，并验证$a^2 + b^2 = p$。这项验证需要多长时间？
:::

## 讨论

- 在$\mathbb{Z}$中，“素数”和“不可约数”意思相同，我们大多数人把不可约数的定义当作素数的定义。与朋友讨论：为什么素数的代数定义就是欧几里得引理。
- 主理想整环是唯一分解整环的证明从不做带余除法。向朋友解释：为什么存在性分解在主理想整环中需要链论证，而在$\mathbb{Z}$中只需要对数的绝对值作归纳。
- 拉梅的错误是把关于$\mathbb{Z}$的一个性质用在了该性质不成立的环中。谈谈其他情况：整数的熟悉规则在更大的环中失效。
- 一个小项目：画出范数不超过1000的高斯素数，并寻找规律。比较轴上的素数与位于直线 $b = \pm a$ 上的素数。
