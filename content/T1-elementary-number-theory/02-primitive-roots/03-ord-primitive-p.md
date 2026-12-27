---
title: 模素数的原根
---

一种幂次能生成所有单位的单位是最有用的类型。本节说明每一个素数都具有这样的单位，并给出一个快速检验方法以及一个查找该单位的程序。

::: definition def:ord-primitive-root (原根)
设$n \geq 2$。满足$\gcd(g, n) = 1$的整数$g$若满足$\operatorname{ord}_n(g) = \varphi(n)$，则称为模$n$的**原根**。
:::

如果$g$是模$n$的原根，则$\varphi(n)$次幂$1, g, \dots, g^{\varphi(n)-1}$是不同的单位，依据@prop:ord-divides。单位共有$\varphi(n)$个，因此每个单位都是$g$的幂。模11时，2是原根，3不是。

::: theorem thm:ord-primitive-p (模素数的原根)
每一个素数$p$都有一个原根。模$p$的原根恰有$\varphi(p - 1)$个，它们都在$1, \dots, p - 1$中。如果$g$是其中一个，那么其余的原根就是$g^k$，其中$1 \leq k < p - 1$，且$\gcd(k, p - 1) = 1$。
:::

::: proof
取 $d = p - 1$ 于 @prop:ord-count-of-order-d：有 $\varphi(p - 1) \geq 1$ 个顺序为 $p - 1$ 的单位。每个单位是幂 $g^k$，带有 $0 \leq k < p - 1$，且由 @prop:ord-order-of-power 知，其顺序为 $p - 1$ 当且仅当 $\gcd(k, p - 1) = 1$。
:::

模 11 有$\varphi(10) = 4$个原根：$2$、$2^3 = 8$、$2^7 \equiv 7$和$2^9 \equiv 6$。模 13 有$\varphi(12) = 4$个原根：2、6、7 和 11。这个证明没有告诉我们怎样找到一个原根。它只统计原根的个数，而统计结果说明原根很常见。原根在所有单位中所占的比例为$\varphi(p - 1)/(p - 1)$；当$p - 1$的质因数只有 2 和 3 时，这个比例至少是四分之一。

## 原根的检验方法

要逐一计算$g$的所有幂来检验它是不是原根，需要进行$p - 2$次乘法。其实只需计算少数几个幂就够了。

::: proposition prop:ord-test (原根的检验方法)
设$n \geq 2$，且$\gcd(g, n) = 1$。那么$g$是模$n$的原根，当且仅当
$$
g^{\varphi(n)/q} \not\equiv 1 \pmod n
$$
对每个整除$\varphi(n)$的素数$q$。
:::

::: proof
设$d = \operatorname{ord}_n(g)$，它是$\varphi(n)$的一个因数。如果$d = \varphi(n)$，那么$d$不整除$\varphi(n)/q$，所以由@prop:ord-divides知$g^{\varphi(n)/q} \not\equiv 1$。如果$d < \varphi(n)$，那么$\varphi(n)/d > 1$有一个质因数$q$。这个$q$整除$\varphi(n)$，而$d$整除$\varphi(n)/q$，所以$g^{\varphi(n)/q} \equiv 1$。
:::

::: example ex:ord-test-41 (模 41 的最小原根)
这里$p - 1 = 40 = 2^3 \cdot 5$，所以我们检验指数$40/2 = 20$和$40/5 = 8$。因为$2^{10} = 1024 = 25 \cdot 41 - 1$，所以$2^{20} \equiv 1$，2 不是原根。因为$3^4 = 81 \equiv -1$，所以$3^8 \equiv 1$，3 不是原根。平方数$4 = 2^2$也不是原根，因为$4^{20} = 2^{40}$。对 5，$5^4 = 625 \equiv 10$且$5^{20} = (5^4)^5 \equiv 10^5 \equiv 1$，所以 5 不是原根。对 6，$6^2 \equiv -5$、$6^4 \equiv 25$、$6^8 \equiv 625 \equiv 10$且$6^{20} = (6^4)^5 \equiv 25^5 \equiv -1$。所以 6 是模 41 的最小原根。
:::

这个测试需要$\varphi(n)$的质因数。对于有数百位数字的质数$p$，分解$p - 1$可能很困难。因此，需要原根的程序通常选择$p$作为质数$q$的$p - 1 = 2q$。那么$g$恰好是原根当且仅当$g^2 \not\equiv 1$和$g^q \not\equiv 1$。

## 两种算法

同样的思路可以计算任意单位的阶。从$k = \varphi(n)$开始。只要$q \mid k$且$a^{k/q} \equiv 1$，就把$k$除以$q$，每个整除$\varphi(n)$的素数$q$都要这样做。

::: algorithm alg:ord-order (由 φ(n) 的因数求阶)
1. 已知$n \geq 2$、一个单位$a$，以及整除$\varphi(n)$的素数$q_1, \dots, q_r$
2. 设 $k = \varphi(n)$
3. 对于$i = 1$到$r$
4. | 当$q_i \mid k$且$a^{k/q_i} \equiv 1 \pmod n$时
5. | | 将$k$替换为$k/q_i$
6. 返回 $k$，即 $\operatorname{ord}_n(a)$
:::

每一步都满足$a^k \equiv 1$，因此阶整除$k$。当for循环$q_i$结束时，$k$中$q_i$的指数等于其在阶中的指数，后续步骤不会改变它。因此结果就是阶。包`modarith`中的Go函数`Order`遵循该算法，使用$\varphi(n)$及其质因数，通过试除法获得。

```go file=examples/T1/modarith/order.go region=order
    k := Phi(n) // a^k ≡ 1 by Euler's theorem
    qs, _ := Factor(k)
    for _, q := range qs {
        for k%q == 0 && PowMod(a, k/q, n) == 1 {
            k /= q // a^(k/q) ≡ 1 too, so the order divides k/q
        }
    }
    return k, true
```

要找模 $p$的最小原根，尝试 $g = 2, 3, \dots$并进行 @prop:ord-test的检验。

::: algorithm alg:ord-primitive-root (模p的最小原根)
1. 给定一个奇素数 $p$ 和整除 $p - 1$ 的素数 $q_1, \dots, q_r$
2. 对于$g = 2, 3, \dots$
3. | 若对每个$i = 1, \dots, r$都有$g^{(p-1)/q_i} \not\equiv 1 \pmod p$，则返回$g$
:::

```go file=examples/T1/modarith/order.go region=primroot
    qs, _ := Factor(p - 1)
    for g := uint64(2); ; g++ {
        ok := true
        for _, q := range qs {
            if PowMod(g, (p-1)/q, p) == 1 {
                ok = false // the order of g divides (p-1)/q
                break
            }
        }
        if ok {
            return g
        }
    }
```

由@thm:ord-primitive-p知，循环一定会结束。小于 100 的素数的最小原根如下：

$$
\begin{array}{c|ccccccccccccc} p & 3 & 5 & 7 & 11 & 13 & 17 & 19 & 23 & 29 & 31 & 37 & 41 & 43 \\ g & 2 & 2 & 3 & 2 & 2 & 3 & 2 & 5 & 2 & 3 & 2 & 6 & 3 \\ \hline p & 47 & 53 & 59 & 61 & 67 & 71 & 73 & 79 & 83 & 89 & 97 & & \\ g & 5 & 2 & 2 & 2 & 2 & 7 & 5 & 3 & 2 & 3 & 5 & & \end{array}
$$

图@fig:ord-least-root画出了小于 1000 的每个素数的最小原根。这个值通常很小；在这个范围内，最大值是 21，出现在$p = 409$。目前还不知道它的公式。截至 2026 年 12 月，也没有经过同行评审的证明说明：对所有奇素数$p$，它都小于$\log p$的某个固定次幂。

::: figure fig:ord-least-root {fig=t1-ord-least-root width=0.95}
每个素数$p < 1000$的最小原根$g(p)$。大多数值是 2、3、5 或 6。最大的是$g(409) = 21$（橙色）。
:::

::: check chk:ord-primitive-p
1. 求出模 7 的所有原根。
2. 使用@prop:ord-test证明 2 是模 29 的一个原根。
3. 已知 3 是模 17 的一个原根，列出所有模 17 的原根。
:::
