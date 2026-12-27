---
title: 质数与欧几里得引理
---

拿 12 个计数器，摆成一个长方形。可以有几种摆法：一排 12 个，两排 6 个，或三排 4 个。再拿 7 个计数器。只能摆成一排 7 个。有些数，比如 7，既不能摆成两排或更多排，也不能让每排有两个或更多计数器，这样的数叫作质数。

## 质数

::: definition def:prime (质数)
一个自然数$p$叫作**质数**，如果$p \geq 2$，且$p$的正因数只有 1 和$p$。一个不是质数的自然数$n \geq 2$叫作**合数**。
:::

所以，当且仅当存在自然数$a$和$b$，使得$n = ab$，且$1 < a < n$和$1 < b < n$时，$n \geq 2$是合数。如果$n$有一个不等于 1 和$n$的正因数$a$，那么$n = ab$，并且$b = n / a$也严格介于 1 和$n$之间。

::: example ex:pc-small-primes (小质数)
- 30 以下的质数是 2、3、5、7、11、13、17、19、23 和 29。
- 2 是唯一的偶数质数：每个大于 2 的偶数$n > 2$都有因数 2 与$1 < 2 < n$。
- $91 = 7 \cdot 13$是合数，尽管它乍看像质数。
- 1 既不是质数，也不是合数。定义要求$p \geq 2$。
:::

怎样检验一个数，比如 97，是不是质数？可以从 2 到 96 逐个试除。下一个命题说明，其实可以提前很多就停止。

::: proposition prop:pc-trial-division (试除法)
如果$n \geq 2$是合数，那么$n$有一个质因数$p$，满足$p^2 \leq n$。
:::

::: proof
把$n = ab$写成$1 < a \leq b < n$。那么$a^2 \leq ab = n$。数$a \geq 2$有一个质因数$p$（见@ex:ind-prime-divisor），且$p \leq a$，所以$p^2 \leq a^2 \leq n$。因为$p \mid a$和$a \mid n$，也有$p \mid n$。
:::

::: lean prop:pc-trial-division
:::

对于 97，满足$p^2 \leq 97$的质数是 2、3、5 和 7，因为$11^2 = 121$。它们都不整除 97，所以 97 是质数。对于 91，试除到第四次就找到了$7 \mid 91$。

## 埃拉托斯特尼筛法

要列出所有不超过$n$的质数，划去合数比逐个检验每个数更快。这就是**埃拉托斯特尼筛法**，本章开头见到过它。

::: algorithm alg:sieve (埃拉托斯特尼筛法)
1. 给定 $n \geq 2$
2. 写出这些数：$2, 3, \dots, n$，都不划去。
3. 对$p = 2, 3, \dots, n$依次进行：
4. | 若$p$未被划去，则$p$是质数；划去$p^2, p^2 + p, p^2 + 2p, \dots$中不超过$n$的数
5. 返回未被划去的数。
:::

为什么从$p^2$开始划？比它小的倍数$kp$满足$2 \leq k < p$，它有小于$p$的质因数，所以前一轮已经把它划掉了。同样，对于$p^2 > n$的轮次，什么也划不掉。当$n = 100$时，做完$p = 7$就结束了，如@fig:sieve-100所示。算法是正确的。一个数只有在形如倍数$kp$且$k \geq 2$时才会被划掉，所以它是合数。每个合数$n$都在其最小质因数那一轮被划掉。用 Go 语言写：

```go file=examples/F1/sieve/sieve.go region=sieve
// Primes returns the primes p with 2 <= p <= n, in increasing order.
func Primes(n int) []int {
    crossed := make([]bool, n+1)
    var primes []int
    for p := 2; p <= n; p++ {
        if crossed[p] {
            continue
        }
        primes = append(primes, p)
        for m := p * p; m <= n; m += p {
            crossed[m] = true
        }
    }
    return primes
}
```

同一个包通过试除法来分解一个数：

```go file=examples/F1/sieve/sieve.go region=factor
// Factor returns the prime factors of n >= 2, in increasing order and with
// repeats: Factor(360) is [2 2 2 3 3 5]. It tries the divisors d with
// d*d <= n, since a number with no such divisor is prime.
func Factor(n int) []int {
    var fs []int
    for d := 2; d*d <= n; d++ {
        for n%d == 0 {
            fs = append(fs, d)
            n /= d
        }
    }
    if n > 1 {
        fs = append(fs, n)
    }
    return fs
}
```

## 欧几里得引理

本章的其余内容都建立在质数的这个性质上。先看一个不是质数的数。6 整除$4 \cdot 9 = 36$，但 6 既不能整除 4，也不能整除 9：6 的因数 2 在 4 里面，因数 3 在 9 里面。质数不可能这样“分开”。

::: theorem thm:euclid-lemma (欧几里得引理)
设$p$为质数，设$a$和$b$为整数。若$p \mid ab$，则$p \mid a$或$p \mid b$。
:::

::: proof
假设$p \mid ab$且$p \nmid a$。数$\gcd(p, a)$是$p$的一个正因数，所以它是 1 或$p$。它不等于$p$，因为$p \nmid a$。所以$\gcd(p, a) = 1$，由@lem:div-coprime-divides可得$p \mid b$。
:::

这就是**欧几里得引理**，《几何原本》第七卷中的第 30 命题。证明很短，因为贝祖等式已在第 8 章完成了主要工作。来检验一下：$7 \mid 8 \cdot 35$，且 7 整除 35。引理说，两个因数中必有一个是 7 的倍数，确实如此。

欧几里得引理刻画了质数：一个不是质数的数$n \geq 2$不满足这个引理。把$n = ab$写成$1 < a, b < n$。那么$n \mid ab$，但$n \nmid a$和$n \nmid b$不成立，因为$0 < a, b < n$。这就是 6、4 和 9 这个例子的一般情形。

该引理可以推广到多于两个因数的乘积。

::: corollary cor:pc-euclid-many (质数与长乘积)
设$p$是质数。如果$p \mid a_1 a_2 \cdots a_k$，那么存在$i$，使得$p \mid a_i$。特别地，如果$p$整除质数的乘积$q_1 q_2 \cdots q_k$，那么存在$i$，使得$p = q_i$。
:::

::: proof
对$k$用数学归纳法。当$k = 1$时，无须证明。设$k \geq 1$，并假设$p \mid (a_1 \cdots a_k) a_{k+1}$。由@thm:euclid-lemma，有$p \mid a_1 \cdots a_k$或$p \mid a_{k+1}$。在第一种情形中，由归纳假设，存在$i \leq k$，满足$p \mid a_i$。对于第二部分，有$p \mid q_i$，其中$q_i$是质数，且$p \geq 2$，所以$p = q_i$。
:::

::: pitfall pit:pc-one-not-prime
不把 1 算作质数，这并不是随意的决定。如果 1 是质数，那么$6 = 2 \cdot 3 = 1 \cdot 2 \cdot 3 = 1 \cdot 1 \cdot 2 \cdot 3$就是三种不同的质因数分解，而@sec:unique-factorization的唯一性就会失效。另外，本书中的质数都是正数。数$-7$具有欧几里得引理的性质，但我们称它为质数的相反数。
:::

::: check chk:pc-primes
1. 51、53、57 和 59 中哪些是质数？
2. 要证明 199 是质数，你需要尝试哪些质数？
3. 找出整数$a$和$b$，满足$10 \mid ab$、$10 \nmid a$和$10 \nmid b$。为什么这不违背@thm:euclid-lemma？
4. 设$p$为质数。证明若$p \mid a^2$，则$p \mid a$。
:::
