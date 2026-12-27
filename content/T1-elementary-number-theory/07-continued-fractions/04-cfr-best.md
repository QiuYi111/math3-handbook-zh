---
title: 最佳逼近
---

分母较小的分数能多好地逼近无理数$x$？对每个$q$，每个$x$都位于某个分数$p/q$的$1/(2q)$范围内。收敛分数要好得多，因为$|x - p_n/q_n| < 1/q_n^2$。本节说明它们是最好的分数。

## 收敛分数是最佳逼近

质量的度量是$|qx - p|$，即误差乘以分母。

::: definition def:cfr-best-approximation (最佳逼近)
设$x$为实数。分数$p/q$满足$q \geq 1$时，若对任意满足$1 \leq q' \leq q$的分数$p'/q' \neq p/q$，都有$|q' x - p'| > |qx - p|$，则称它是$x$的**最佳逼近**。
:::

::: theorem thm:cfr-best-approximation (收敛分数是最佳逼近)
设$x$为无理数，收敛分数为$p_n/q_n$，设$n \geq 0$。若$1 \leq q < q_{n+1}$且$p/q \neq p_n/q_n$，则$|qx - p| > |q_n x - p_n|$。所以每个满足$n \geq 1$的收敛分数$p_n/q_n$都是$x$的最佳逼近，对每个满足$q \leq q_n$的其他分数，也有$|x - p/q| > |x - p_n/q_n|$。
:::

::: proof
以$(p_n, q_n)$和$(p_{n+1}, q_{n+1})$为列的矩阵行列式为$\pm 1$，所以存在整数$u$和$v$，使$p = u p_n + v p_{n+1}$且$q = u q_n + v q_{n+1}$。若$v = 0$，则$p/q = p_n/q_n$，此情形已排除。若$u = 0$，则$q = v q_{n+1} \geq q_{n+1}$，此情形也已排除。否则$u$和$v$异号，因为$0 < q < q_{n+1}$。由@thm:cfr-error，$q_n x - p_n$和$q_{n+1} x - p_{n+1}$也异号。于是
$$
qx - p = u (q_n x - p_n) + v (q_{n+1} x - p_{n+1})
$$
同号，且 $|qx - p| \geq |q_n x - p_n| + |q_{n+1} x - p_{n+1}| > |q_n x - p_n|$。对于最后的结论，令 $n \geq 1$，所以 $q_n < q_{n+1}$，并除以 $q \leq q_n$。
:::

反过来也成立：$x$的每个最佳逼近都是收敛分数（@exr:cfr-best-converse）。@fig:cfr-lattice-sail给出了几何意义。数$|qx - p|/\sqrt{1 + x^2}$是格点$(q, p)$到直线$p = xq$的距离。所以最佳逼近就是那些比之前所有点都更靠近直线的格点。

::: figure fig:cfr-lattice-sail {fig=t1-cfr-lattice-sail width=0.6}
格点$(q, p)$与直线$p = \sqrt 2\, q$。直线下方各点（蓝色）的凸包，其顶点在$(1, 1)$、$(5, 7)$、$(29, 41), \dots$，即偶数收敛分数；直线上方各点（青色）的凸包，其顶点在$(2, 3)$、$(12, 17), \dots$，即奇数收敛分数。
:::

## 狄利克雷与勒让德

抽屉原理为每一个无理数提供良好的分数近似，而无需使用连分数。

::: proposition prop:cfr-dirichlet (狄利克雷逼近定理)
设$x$为无理数，且设$N \geq 1$。存在整数$p$和$q$，满足$1 \leq q \leq N$和$|qx - p| < 1/N$。因此，存在无穷多个分数$p/q$，其满足$|x - p/q| < 1/q^2$。
:::

::: proof
$N + 1$个数$kx - \lfloor kx \rfloor$（$k = 0, \dots, N$）位于$[0, 1)$中。把$[0, 1)$分成$N$个区间$[j/N, (j + 1)/N)$。由抽屉原理（@cor:card-pigeonhole），其中两个数（$k < l$）落在同一区间。于是$q = l - k$和$p = \lfloor lx \rfloor - \lfloor kx \rfloor$给出$|qx - p| < 1/N$，且$|x - p/q| < 1/(qN) \leq 1/q^2$。由于$x$是无理数，$|qx - p| > 0$。取$N > 1/|qx - p|$得到一个新分数，依此类推。
:::

由@thm:cfr-error，渐近分数给出同样的界。一个部分逆命题可以判断给定的分数是否为渐近分数。

::: theorem thm:cfr-legendre-criterion (勒让德准则)
设$x$为无理数。若$q \geq 1$且$|x - p/q| < 1/(2q^2)$，则$p/q$是$x$的收敛项。
:::

::: proof
不妨设$p/q$为最简形式，因为把$q$变小仍满足不等式。假设$p/q$不是收敛分数。由于$q_0 = 1 \leq q$且$q_n \to \infty$，存在$n \geq 0$使$q_n \leq q < q_{n+1}$。由@thm:cfr-best-approximation，$|q_n x - p_n| < |qx - p| < 1/(2q)$，所以$|x - p_n/q_n| < 1/(2 q q_n)$。由于$p/q \neq p_n/q_n$，整数$p q_n - p_n q$不为0，所以
$$
\frac{1}{q q_n} \leq \left| \frac{p}{q} - \frac{p_n}{q_n} \right| \leq \left| x - \frac{p}{q} \right| + \left| x - \frac{p_n}{q_n} \right| < \frac{1}{2q^2} + \frac{1}{2 q q_n} .
$$
这得到$1/(2 q q_n) < 1/(2q^2)$，所以$q < q_n$，矛盾。
:::

相邻两个收敛分数中，至少有一个满足$|x - p/q| < 1/(2q^2)$（@exr:cfr-two-consecutive）。所以该准则能捕捉到无穷多个收敛分数。霍尔维茨找到了最佳常数。

::: proposition prop:cfr-hurwitz (霍尔维茨定理)
每一个无理数$x$都有无穷多个分数$p/q$满足$|x - p/q| < 1/(\sqrt 5\, q^2)$。对于$x = \varphi$，常数$\sqrt 5$不能被更大的数值替代。
:::

这就是**霍尔维茨定理**，霍尔维茨于1891年用法里分数证明[@hurwitz1891]。一种证明表明，每三个相邻的收敛分数中有一个满足该界（@exr:cfr-hurwitz-proof）。对$\varphi$，收敛分数为$F_{n+2}/F_{n+1}$，而$F_{n+1}^2 |\varphi - F_{n+2}/F_{n+1}| \to 1/\sqrt 5$，所以任何更大的常数都不行。

## 数字$\pi$与日历

展开式$\pi = [3; 7, 15, 1, 292, 1, 1, 1, 2, \dots]$的连分数近似值为$3$、$\frac{22}{7}$、$\frac{333}{106}$、$\frac{355}{113}$、$\frac{103993}{33102}$、$\dots$。较大的部分商292使得$355/113$极为精确：$|\pi - 355/113| < 2.7 \cdot 10^{-7}$，而$1/113^2 \approx 7.8 \cdot 10^{-5}$。祖冲之在五世纪的中国给出了$22/7$作为$\pi$的近似值，给出了$355/113$作为准确值，并表明了$3.1415926 < \pi < 3.1415927$[@oconnor2003zc]。图@fig:cfr-best-pi展示了接近$\pi$的各个分数之间的比较。

::: figure fig:cfr-best-pi {fig=t1-cfr-best-pi width=0.95}
对于每一个$q \leq 120$，这是$\pi$到最近的分数$p/q$的距离（对数尺度）。青色点表示记录：它比所有分母更小的分数都更近。四个橙色点是连分数近似值$3$、$\frac{22}{7}$、$\frac{333}{106}$和$\frac{355}{113}$。
:::

图@fig:cfr-best-pi中的记录衡量的是$|x - p/q|$，而非$|qx - p|$，其中一些并不是连分数近似值。它们是一类中间分数$(p_{n-1} + t p_n)/(q_{n-1} + t q_n)$，满足$1 \leq t < a_{n+1}$，例如$311/99$。分母满足$q \leq N$的最近分数，总是分母满足$q_n \leq N$的最后一个连分数近似值，或某个这样的中间分数；算法会同时尝试这两种可能。

::: algorithm alg:cfr-best (分母有界的最接近分数)
1. 给定$x$和一个界$N \geq 1$
2. 计算$x$的连分数近似值$p_n/q_n$，直到$q_{n+1} > N$
3. 设 $t = \lfloor (N - q_{n-1})/q_n \rfloor$
4. 返回$p_n/q_n$和$(p_{n-1} + t p_n)/(q_{n-1} + t q_n)$中更接近$x$的那个
:::

```go file=examples/T1/contfrac/contfrac.go region=best
// Best returns the fraction p/q nearest to x among those with 1 <= q <= n.
// It walks the convergents until the next denominator exceeds n, then
// compares the last convergent with the best intermediate fraction
// (p_{k-1} + t p_k)/(q_{k-1} + t q_k).
func Best(x *big.Rat, n int64) *big.Rat {
    a := ExpandRat(x)
    N := big.NewInt(n)
    p0, q0 := big.NewInt(1), big.NewInt(0)
    p1, q1 := new(big.Int).Set(a[0]), big.NewInt(1)
    for _, an := range a[1:] {
        q2 := new(big.Int).Add(new(big.Int).Mul(an, q1), q0)
        if q2.Cmp(N) > 0 {
            break
        }
        p2 := new(big.Int).Add(new(big.Int).Mul(an, p1), p0)
        p0, q0, p1, q1 = p1, q1, p2, q2
    }
    best := new(big.Rat).SetFrac(p1, q1)
    t := new(big.Int).Quo(new(big.Int).Sub(N, q0), q1)
    if t.Sign() > 0 {
        pt := new(big.Int).Add(p0, new(big.Int).Mul(t, p1))
        qt := new(big.Int).Add(q0, new(big.Int).Mul(t, q1))
        cand := new(big.Rat).SetFrac(pt, qt)
        if dist(x, cand).Cmp(dist(x, best)) < 0 {
            best = cand
        }
    }
    return best
}
```

测试将`Best`与对所有不超过300的分母进行搜索的结果对照，涉及$\pi$、$\sqrt 2$、$e$和两个有理数。对于$\pi$，在$N = 100$时答案是$311/99$，在$113 \leq N \leq 16603$时答案是$355/113$。第一个更好的分数是$52163/16604$。

日历也面临同样的问题。一年约有 $365.2422$ 天，因此每年需要大约 $0.2422$ 个闰日。扩张 $0.2422 = [0; 4, 7, 1, 3, 4, 1, 1, 1, 2]$ 的连分数为 $\frac14, \frac{7}{29}, \frac{8}{33}, \frac{31}{128}, \dots$。儒略历每 4 年增加一个闰日。格里高利历在 400 年中剔除其中 3 个，得到 $97/400$，这不是一个连分数收敛值。@fig:cfr-calendar 比较了这两套规则。

::: figure fig:cfr-calendar {fig=t1-cfr-calendar width=0.95}
五个闰年规则：在$q$年中插入$p$个闰日，以及每个规则每$1/|p/q - 0.2422|$年就会差一天。连分数近似值$\frac14$、$\frac{7}{29}$、$\frac{8}{33}$和$\frac{31}{128}$为蓝色；格里高利规则$\frac{97}{400}$为橙色。
:::

::: check chk:cfr-best
1. $\frac{7}{5}$是$\sqrt 2$的最佳近似吗？$\frac{4}{3}$呢？
2. 检验$p/q = 22/7$和$x = \pi$是否满足勒让德判别法。
3. 对$x = \sqrt 2$和$N = 10$运行算法@alg:cfr-best。
:::
