---
title: 大O、大Ω 和 大Θ 记号
---

假设一个算法需要 $T(n) = 3n^2 + 5n + 7$ 步。在更快的机器上，每一步会更短，另一个编译器可能会将 3 变成 2。对于大的 $n$，关键的是 $3n^2$：当 $n = 1000$ 为 3 000 000 时，$5n + 7$ 为 5007。在每台机器上保持不变的是，$T(n)$ 的增长方式类似于 $n^2$。

## 大O

本节中$f$和$g$是实数列，$f(n)$和$g(n)$是自然数$n$。它们在少数几个小$n$处可能未定义或为负数，例如$\log_2 n$在$n = 0$处，因为只有大的$n$才重要。

::: definition def:big-o (大O)
如果存在一个实数$C > 0$和一个自然数$n_0$，使下式成立，我们就写$f(n) = O(g(n))$，并说$f$是$g$的**大O**。
$$ |f(n)| \le C \, |g(n)| \qquad \text{for all } n \ge n_0 . $$ {#eq:asy-big-o}
:::

::: lean def:big-o
:::

@fig:big-o-definition画出了这一关系。常数$C$可以吸收不同机器之间的差异，而$n_0$让我们可以忽略较小的输入。

::: figure fig:big-o-definition {fig=d1-big-o-definition width=0.9}
$f(n) = O(g(n))$的含义。数列$f$（圆点）在$n$较小时，可能位于$g$上方，甚至位于$C g$上方。从$n_0$起，它始终位于$C g$（虚线）下方。
:::

要证明$f(n) = O(g(n))$，你只需找到一对$C$、$n_0$即可。任意一对都行，不必是最佳的一对。

::: example ex:asy-quadratic (一个二次多项式)
设 $T(n) = 3n^2 + 5n + 7$。对于 $n \ge 1$，我们有 $n \le n^2$ 和 $1 \le n^2$，所以
$$ T(n) \le 3n^2 + 5n^2 + 7n^2 = 15 n^2 . $$
所以$T(n) = O(n^2)$，其中$C = 15$，$n_0 = 1$。常数越小，需要的$n_0$就越大。例如，当$n^2 \ge 5n + 7$时$T(n) \le 4n^2$成立，这在$n \ge 7$时成立（$49 \ge 42$），在$n = 6$时不成立（$36 < 37$）。所以$C = 4$和$n_0 = 7$也可以。
:::

要证明$f(n) = O(g(n))$是错误的，你需要说明没有任何一对成立。

::: example ex:asy-not-big-o (正方形不是 O(n))
假设$n^2 \le C n$对所有$n \ge n_0$成立。两边除以$n$，可得$n \le C$对所有$n \ge n_0$成立。这在$n = \max(n_0, \lceil C \rceil + 1)$时不成立。所以$n^2$不是$O(n)$。
:::

在$f(n) = O(g(n))$中写符号$=$是一种习惯，它不是等式。我们可以写$n = O(n^2)$和$n^2 = O(n^2)$，但不能写$n = n^2$。把$O(g(n))$读作“当$n$很大时，某个函数至多是常数倍的$|g(n)|$”，把符号$=$读作“是”。这种写法只能从左往右读，不写$O(n) = n$。在本书中，$O$总是指$n \to \infty$。

## 大 Ω 和大 Θ

大O给出上界。另外两个符号给出下界，并把上下界合在一起。

::: definition def:big-omega (大 Ω)
如果存在一个实数$c > 0$和一个自然数$n_0$，使$|f(n)| \ge c \, |g(n)|$对所有$n \ge n_0$成立，我们就写$f(n) = \Omega(g(n))$，并说$f$是$g$的**大 Ω**。
:::

::: lean def:big-omega
:::

::: definition def:big-theta (大 Θ)
如果$f(n) = O(g(n))$且$f(n) = \Omega(g(n))$，我们就写$f(n) = \Theta(g(n))$，并说$f$是$g$的**大 Θ**。也就是说，存在$c > 0$、$C > 0$和$n_0$满足
$$ c \, |g(n)| \le |f(n)| \le C \, |g(n)| \qquad \text{for all } n \ge n_0 . $$
:::

::: lean def:big-theta
:::

所以$f(n) = \Omega(g(n))$当且仅当$g(n) = O(f(n))$：取$C = 1/c$。而$f(n) = \Theta(g(n))$说明$f$和$g$的增长率相同，至多相差一个常数因子。在@ex:asy-quadratic中，$T(n) \ge 3n^2$对所有$n$成立，因此$T(n) = \Theta(n^2)$。

::: pitfall pit:asy-big-o-is-not-theta (O 只是一个上界)
“插入排序需要 $O(n^2)$ 步”这一说法是正确的，同样，“二分搜索需要 $O(n^2)$ 步”也是正确的。但第二个说法较弱，因为二分搜索实际上需要 $O(\log n)$ 步。当你想要说明一种成本恰好增长得像 $g$ 时，应写为 $\Theta(g)$。
:::

## 规则

几条规则在无需常数的情况下可得出大多数结果。

::: theorem thm:big-o-rules (O 的规则)
设$f_1(n) = O(g_1(n))$和$f_2(n) = O(g_2(n))$，设$a$为一个实数。

1. $a f_1(n) = O(g_1(n))$.
2. $f_1(n) + f_2(n) = O(|g_1(n)| + |g_2(n)|)$。如果$|g_1(n)| \le |g_2(n)|$对所有很大的$n$成立，那么$f_1(n) + f_2(n) = O(g_2(n))$。
3. $f_1(n) f_2(n) = O(g_1(n) g_2(n))$.
4. 如果 $g_1(n) = O(h(n))$，那么 $f_1(n) = O(h(n))$。
5. 如果$|u(k)| \le C v(k)$对所有$k \ge 1$成立（其中$C$是常数），那么$\sum_{k=1}^{n} u(k) = O\bigl( \sum_{k=1}^{n} v(k) \bigr)$。
:::

::: proof
证明留待@exr:asy-big-o-rules。
:::

::: lean thm:big-o-rules
:::

规则2指出，在一个和式中，最大的项占主导。规则5允许你逐项对循环项进行界限估计，但请注意，常数$C$必须对所有$k$相同。

::: corollary cor:asy-polynomial (多项式)
设$p(n) = a_d n^d + a_{d-1} n^{d-1} + \dots + a_0$是实系数多项式，且$a_d > 0$，那么$p(n) = \Theta(n^d)$。
:::

::: proof
由规则1，并且当$n \ge 1$时$n^k \le n^d$成立，每一项都满足$a_k n^k = O(n^d)$。由规则2，得$p(n) = O(n^d)$。为证下界，令$A = |a_0| + \dots + |a_{d-1}|$。对于$n \ge 1$，当$k < d$时，有$|a_k n^k| \le |a_k| n^{d-1}$，所以
$$ p(n) \ge a_d n^d - A n^{d-1} = n^{d-1} (a_d n - A) \ge \tfrac{a_d}{2} n^d $$
只要$n \ge 2A / a_d$成立即可。
:::

::: lean cor:asy-polynomial
:::

## 求和

循环会累加成本，因此我们常常需要求和的生长情况。

::: proposition prop:asy-power-sum (幂的和)
对每一个自然数 $d$，
$$ \sum_{k=1}^{n} k^d = \Theta(n^{d+1}) . $$
:::

::: proof
这$n$项中，每一项都不超过$n^d$，所以总和不超过$n^{d+1}$。为证下界，只保留满足$k \ge n/2$的那些项。这样的项至少有$n/2$个，并且每一项都至少是$(n/2)^d$。所以总和至少是$(n/2)^{d+1} = 2^{-d-1} n^{d+1}$。
:::

::: lean prop:asy-power-sum
:::

这种证下界的技巧是保留后半部分的项，它对许多求和都有效。精确值$\sum k = n(n+1)/2$和$\sum k^2 = n(n+1)(2n+1)/6$与前面的命题一致。

::: example ex:asy-all-pairs (双重循环)
一个程序比较$n$个元素中的每一对$i < j$：

```text
for i = 0, ..., n-1:
    for j = i+1, ..., n-1:
        compare item i with item j
```

内层循环运行$n - 1 - i$次，因此比较次数为$\sum_{i=0}^{n-1} (n - 1 - i) = \binom{n}{2} = \Theta(n^2)$。规则5无需计算即可给出上界：内层循环最多进行$n$次遍历，对应每种$i$的$n$个取值。
:::

::: check chk:asy-big-o
1. 求常数$C$和$n_0$，使得当$n \ge n_0$时$2n^3 + 10 n^2 \le C n^3$成立。再求另一组满足$C < 3$的常数。
2. $2^{n+1} = O(2^n)$？$2^{2n} = O(2^n)$？
3. 证明 $f(n) = \Theta(g(n))$ 与 $g(n) = \Theta(f(n))$ 相同。
:::
