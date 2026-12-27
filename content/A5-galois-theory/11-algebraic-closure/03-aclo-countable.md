---
title: 可数的代数数与刘维尔定理
---

每个复数都是代数数吗？康托尔在 1874 年用计数回答了这个问题：代数数可以一一列出，实数却不能。早在三十年前，刘维尔就已找到一些不是代数数的具体数的例子。本节给出这两种论证。

## 计数代数数

::: definition def:aclo-transcendental (超越数)
一个复数是**超越数**，当它不是关于$\mathbb{Q}$的代数数，也就是说，它不是任何非零有理系数多项式方程的根。
:::

::: lean def:aclo-transcendental
:::

这是超越元在 $K = \mathbb{Q}$、$L = \mathbb{C}$ 时的情形（@def:fext-algebraic）。

::: proposition prop:aclo-countable (代数数是可数的)
域 $\overline{\mathbb{Q}}$ 是可数的。所以实超越数集不可数，特别地，它不是空集。
:::

::: proof
把分母通分后，每个代数数都是某个非零整系数多项式的根。集合 $\mathbb{Z}[x]$ 是可数的（@ex:card-polynomials）。次数为 $n$ 的非零多项式在 $\mathbb{C}$ 中至多有 $n$ 个根。所以 $\overline{\mathbb{Q}}$ 是可数多个有限集的并，由 @prop:card-countable-union 可知它是可数的。

集合 $\mathbb{R}$ 不可数（@ex:card-reals-uncountable），且它是 $\mathbb{R} \cap \overline{\mathbb{Q}}$ 与实超越数的并集。如果两者都可数，那么 $\mathbb{R}$ 就可数。所以实超越数构成不可数集。
:::

::: lean prop:aclo-countable
:::

这个证明没有给出具体的超越数，但可以把它改造成一种构造。整系数多项式的高度是其系数绝对值的最大值。按对应多项式的高度把实代数数列成一行，并构造一个实数，使它在第 $k$ 位小数与第 $k$ 个数不同，像康托尔对角线论证那样（@thm:cantor-diagonal）。下面的算法实现这个列表。

::: algorithm alg:aclo-enumerate (列出所有实代数数)
1. 对 $h = 1, 2, 3, \dots$：
2. | 对每个整系数多项式 $f$，其次数在 1 到 $h$ 之间，且每个系数在 $\{-h, \dots, h\}$ 中：
3. | | 用二分法在 $f'$ 的根之间求 $f$ 的实根
4. | 输出在阶段$h$找到、此前未输出的实根，按递增顺序排列
:::

每一个实代数数都是某个整系数多项式的根，该多项式在至少其次数和最大系数处出现在第$h$阶段。每个阶段都是有限的。第一阶段输出$-1, 0, 1$。第二阶段增加28个数，例如$\pm 1/2$、$\pm \sqrt 2$和黄金比例$(1 + \sqrt 5)/2$。包`transcend`使用`AlgebraicPoints`运行各个阶段。

```go file=examples/A5/transcend/transcend.go region=enumerate
// Polys returns the integer polynomials of degree 1 to d and height at most
// h whose leading coefficient is positive. A polynomial and its negative
// have the same roots, so this list has all the roots.
func Polys(d, h int) []Poly {
    var out []Poly
    for deg := 1; deg <= d; deg++ {
        f := make(Poly, deg+1)
        var fill func(i int)
        fill = func(i int) {
            if i == deg {
                for a := 1; a <= h; a++ {
                    f[deg] = a
                    out = append(out, append(Poly(nil), f...))
                }
                return
            }
            for a := -h; a <= h; a++ {
                f[i] = a
                fill(i + 1)
            }
        }
        fill(0)
    }
    return out
}

// RealRoots returns the real roots of f, each once and in increasing
// order. The roots of the derivative cut the line into intervals on which
// f is monotone, and each interval where f changes sign holds one root,
// found by bisection.
func RealRoots(f Poly) []float64 {
    c := make([]float64, f.Degree()+1)
    for i := range c {
        c[i] = float64(f[i])
    }
    return realRoots(c)
}

// AlgebraicPoints returns the distinct real roots of the polynomials of
// degree at most d and height at most h, in increasing order. These are the
// real roots of the integer polynomials of degree at most d and height at most h.
func AlgebraicPoints(d, h int) []float64 {
    var all []float64
    for _, f := range Polys(d, h) {
        all = append(all, RealRoots(f)...)
    }
    return dedup(all)
}
```

次数不超过 3、系数在 $\{-2, \dots, 2\}$ 中的多项式，一共有 187 个实根，就是 @fig:aclo-opening 中的点。

@fig:aclo-diagonal 对列表中 0 到 1 之间的前八个数作对角线构造。

::: figure fig:aclo-diagonal {fig=a5-aclo-diagonal width=0.95}
图中按 @alg:aclo-enumerate 给出的顺序，列出 0 到 1 之间的前八个代数数，以及它们的前八位小数。对角线上的数字用方框标出。下方一行的数，在对角数字 $a$ 满足 $a \leq 7$ 时把它换成 $a + 1$，满足 $a \geq 8$ 时把它换成 1。因此，它在第 $k$ 个数处，与第 $k$ 位小数不同，并且不出现数字 0 或 9。把这一构造沿整个列表进行下去，就得到一个 0 到 1 之间的数，它不在列表的任何位置，所以它是超越数。
:::

## 刘维尔定理

无理数 $\alpha$ 可以用分数 $p/q$ 任意逼近。问题是，分母为 $q$ 的分数能逼近到什么程度。对于 $\sqrt 2$，答案来自代数：$p^2 - 2q^2$ 是非零整数，所以它的绝对值至少为 1。

::: example ex:aclo-sqrt2 (分数能多好地逼近根号 2)
设 $p/q$ 是满足 $|\sqrt 2 - p/q| < 1$ 的分数。则
$$ \Big|\sqrt 2 - \frac pq\Big| = \frac{|2q^2 - p^2|}{q^2\,|\sqrt 2 + p/q|} \geq \frac{1}{q^2(2\sqrt 2 + 1)} \approx \frac{0.261}{q^2} . $$
最好的逼近分数是 $\sqrt 2$ 的连分数渐近分数 $1/1$、$3/2$、$7/5$、$17/12$、$41/29$、$99/70$。它们的 $q^2|\sqrt 2 - p/q|$ 值分别为 $0.414$、$0.343$、$0.355$、$0.353$、$0.3536$、$0.3535$。这些值趋于 $1/(2\sqrt 2) \approx 0.3536$，其中最小的是 $q = 2$ 时的 $6 - 4\sqrt 2 \approx 0.343$，它仍大于下界 $0.261$。
:::

刘维尔注意到，同样的论证对每个代数数都成立：对次数为 $d$ 的代数数，把 $q^2$ 换成 $q^d$ 即可。

::: theorem thm:aclo-liouville (刘维尔定理)
设$\alpha$是一个次数为$d \geq 1$的实代数数。则存在一个常数$c > 0$，使得
$$ \Big|\alpha - \frac pq\Big| \geq \frac{c}{q^d} $$
对所有整数 $p$、$q \geq 1$，其中 $p/q \neq \alpha$。
:::

::: proof
设 $f \in \mathbb{Z}[x]$ 是把 $\alpha$ 的最小多项式乘以各系数的公分母后得到的多项式。它的次数为 $d$，且在 $\mathbb{Q}$ 上不可约。当 $d = 1$ 时，它唯一的有理根是 $\alpha$；当 $d \geq 2$ 时，它没有有理根。

设$M$为$|f'|$在区间$[\alpha - 1, \alpha + 1]$上的最大值。它是正数，因为$f'$是非零多项式。令$c = \min(1, 1/M)$，并令$p/q \neq \alpha$满足$q \geq 1$。

若$|\alpha - p/q| \geq 1$，则$|\alpha - p/q| \geq 1 \geq c/q^d$。否则$p/q$位于区间内。于是$f(p/q) \neq 0$，且$q^d f(p/q)$是整数，因为每一项$a_i p^i q^{d-i}$都是整数。因此$|f(p/q)| \geq 1/q^d$。由中值定理，存在$\xi$位于$\alpha$和$p/q$之间，使得
$$ \frac{1}{q^d} \leq |f(p/q)| = |f(p/q) - f(\alpha)| = |f'(\xi)|\,\Big|\frac pq - \alpha\Big| \leq M\,\Big|\alpha - \frac pq\Big| . $$
所以 $|\alpha - p/q| \geq 1/(Mq^d) \geq c/q^d$。
:::

::: lean thm:aclo-liouville
:::

对于$\alpha = \sqrt 2$，该证明给出$c = 1/(2\sqrt 2 + 2) \approx 0.207$，而@ex:aclo-sqrt2给出$0.261$。重要的是指数$d$，而不是常数。

## 刘维尔数

::: definition def:aclo-liouville (刘维尔数)
一个实数$x$是**刘维尔数**，当且仅当对每一个$n \geq 1$，都存在整数$p$和$q \geq 2$，使得
$$ 0 < \Big|x - \frac pq\Big| < \frac{1}{q^n} . $$
:::

::: lean def:aclo-liouville
:::

::: corollary cor:aclo-liouville-transcendental (刘维尔数是超越数)
每个刘维尔数都是超越数。
:::

::: proof
假设$x$是刘维尔数，且次数为$d$的代数数。设$c$为@thm:aclo-liouville中的常数，选取$n > d$满足$2^{n-d} > 1/c$。取$p$和$q \geq 2$满足$0 < |x - p/q| < 1/q^n$。则$p/q \neq x$，且
$$ \frac{c}{q^d} \leq \Big|x - \frac pq\Big| < \frac{1}{q^n} = \frac{1}{q^d\,q^{n-d}} \leq \frac{1}{q^d\,2^{n-d}} < \frac{c}{q^d} . $$
这导致矛盾。
:::

::: lean cor:aclo-liouville-transcendental
:::

::: example ex:aclo-liouville-constant (刘维尔数)
设
$$ L = \sum_{k=1}^{\infty} 10^{-k!} = 0.110001000000000000000001000\dots $$
在 $1, 2, 6, 24, 120, \dots$ 位上为数字 1，其余位为 0。令 $p_n/q_n$ 为到 $k = n$ 的部分和，即 $q_n = 10^{n!}$。对于 $n = 3$，它是 $p_3/q_3 = 110001/10^6$。级数的其余部分从 $(n + 1)!$ 位开始，所以
$$ 0 < L - \frac{p_n}{q_n} < 2 \cdot 10^{-(n+1)!} = \frac{2}{q_n^{\,n+1}} . $$
给定$m$，取$n \geq m$。由于$q_n \geq 10$，得到$2/q_n^{n+1} < 1/q_n^n \leq 1/q_n^m$。所以$L$是刘维尔数，由@cor:aclo-liouville-transcendental可知它是超越数。
:::

数$q_n^d\,|L - p_n/q_n|$约为$10^{d \cdot n! - (n+1)!}$。当$n = 3$时，对$d = 2, 3, 4$的指数分别为$-12$、$-6$和$0$。对每个$d$，当$n$增大时，指数趋于$-\infty$，因此次数$d$是不可能的（@fig:aclo-liouville）。

::: algorithm alg:aclo-liouville (刘维尔数的部分和及其误差)
1. $q \gets 10^{n!}$，且$p \gets \sum_{k=1}^{n} 10^{n! - k!}$，因此$p/q = \sum_{k=1}^{n} 10^{-k!}$
2. 返回$p$、$q$和指数$d \cdot n! - (n+1)!$，该指数为$q^d|L - p/q|$以 10 为底的对数，精确到相差不到 2 倍
:::

```go file=examples/A5/transcend/transcend.go region=liouville
// LiouvillePartial returns p and q = 10^(n!) with p/q the sum of 10^(-k!)
// for k = 1 to n, the n-th partial sum of Liouville's number.
func LiouvillePartial(n int) (p, q *big.Int) {
    ten := big.NewInt(10)
    q = new(big.Int).Exp(ten, big.NewInt(int64(factorial(n))), nil)
    p = new(big.Int)
    for k := 1; k <= n; k++ {
        e := factorial(n) - factorial(k)
        p.Add(p, new(big.Int).Exp(ten, big.NewInt(int64(e)), nil))
    }
    return p, q
}

// LogScaledError returns log10 of q^d |x - p/q| for the n-th partial sum
// p/q of Liouville's number x. The tail x - p/q is the sum of 10^(-k!) for
// k > n; the terms after the first change the logarithm by less than
// 10^(-(n+2)! + (n+1)!), so the first term gives the value.
func LogScaledError(n, d int) float64 {
    return float64(d*factorial(n) - factorial(n+1))
}
```

::: figure fig:aclo-liouville {fig=a5-aclo-liouville width=0.9}
刘维尔数的部分和$p_n/q_n$，其中$n = 1, \dots, 4$。横轴是$\log_{10} q_n = n!$，纵轴是$-\log_{10}|L - p_n/q_n|$，约为$(n+1)!$。斜率为$d = 2, 3, 4$、向下平移常数$c$的$\log_{10}$倍的直线，是刘维尔定理允许的次数为$d$的代数数的界限。点到斜率为$d$的直线的高度$(n+1)! - d \cdot n!$趋于无穷，而$n = 4$对应的点位于这三条直线之上。
:::

::: pitfall pit:aclo-not-liouville (大多数超越数不是刘维尔数。)
利奥维尔定理给出的判别法只能证明少数数是超越数。刘维尔数不可数，但它们在实轴上测度为零，而超越数几乎填满整个实轴。数$e$和$\pi$不是刘维尔数，证明它们的超越性需要其他方法。
:::

## 数 e 和 π

Hermite于1873年证明了$e$是超越数[@hermite1873]，Lindemann于1882年证明了$\pi$是超越数[@lindemann1882]。这里不给出证明。S16利用第二个结果证明圆不能化方（@thm:cns-lindemann）。

::: proposition prop:aclo-hermite-lindemann (Hermite 与 Lindemann) {lean="none: the proofs of Hermite and Lindemann are quoted for their consequences, and they need analysis beyond this volume"}
数$e$和$\pi$是超越数。更一般地，如果$\alpha \neq 0$是代数数，则$e^\alpha$是超越数。
:::

第二个命题推出第一个：取$\alpha = 1$。对于$\pi$，取$\alpha = i\pi$：这时$e^{i\pi} = -1$是代数数，所以$i\pi$不是代数数；$\pi$也不是代数数，因为$i$是代数数。同样可知$\ln 2$是超越数，因为$e^{\ln 2} = 2$；由@exr:aclo-sin-one可知$\sin 1$是超越数。

::: check chk:aclo-countable
1. 在阶段 2 中，@alg:aclo-enumerate在 0 和 1 之间输出哪些数？对于每个数，给出一个次数至多为 2、系数属于$\{-2, \dots, 2\}$且以它为根的多项式。
2. 求@thm:aclo-liouville的证明中对应$\alpha = 1/2$的常数$c$，并验证$p/q = 1/3$时的不等式。
3. 写出$L$的前30位数字，并计算$n = 4$和$d = 4, 5$的指数$d \cdot n! - (n+1)!$。
:::
