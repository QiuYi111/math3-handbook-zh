---
title: 伯努利多项式与偶次ζ函数值
---

帕塞瓦尔恒等式在第3.1节给出了$\zeta(2)$，并在@cor:ltwo-zeta-four中给出$\zeta(4)$。每一步都需要一个新的函数。一组多项式能通过一个点态傅里叶级数同时得到所有$\zeta(2k)$的值。

伯努利多项式由$B_0(x) = 1$定义，且对于$k \ge 1$，
$$ B_k'(x) = k B_{k-1}(x) , \qquad \int_0^1 B_k(x) \, dx = 0 . $$ {#eq:ltwo-bernoulli-polynomials}
导数将$B_k$确定到一个常数，而积分则确定这个常数。前四项是
$$ B_1(x) = x - \tfrac12 , \quad B_2(x) = x^2 - x + \tfrac16 , \quad B_3(x) = x^3 - \tfrac32 x^2 + \tfrac12 x , \quad B_4(x) = x^4 - 2x^3 + x^2 - \tfrac{1}{30} . $$
对于$k \ge 2$，$B_k(1) - B_k(0) = k \int_0^1 B_{k-1} = 0$。函数$z e^{xz} / (e^z - 1)$具有展开式$\sum_k B_k(x) z^k / k!$。它在$x$处的导数是自身乘以$z$，其在$[0, 1]$上的积分是$1$，因此其系数满足@eq:ltwo-bernoulli-polynomials。在$x = 0$处，它是@prop:laur-bernoulli的级数。所以$B_k(0)$是伯努利数$B_k$。

::: proposition prop:ltwo-bernoulli (伯努利多项式的傅里叶级数)
设 $k \ge 1$，设 $g_k$为$2\pi$-周期函数，且在$0 \le \theta < 2\pi$内满足$g_k(\theta) = B_k(\theta / 2\pi)$。则 $\hat g_k(0) = 0$且
$$ \hat g_k(n) = -\frac{k!}{(2\pi i n)^k} \qquad (n \ne 0) . $$
对于$k \ge 2$和$0 \le x \le 1$，级数
$$ B_k(x) = -\frac{k!}{(2\pi i)^k} \sum_{n \ne 0} \frac{e^{2\pi i n x}}{n^k} $$ {#eq:ltwo-bernoulli-series}
绝对且一致收敛。
:::

::: proof
代入$\theta = 2\pi x$得$\hat g_k(n) = \int_0^1 B_k(x) e^{-2\pi i n x} \, dx$，由$\hat g_k(0) = 0$得@eq:ltwo-bernoulli-polynomials。令$n \ne 0$，并分部积分：
$$ \hat g_k(n) = \Big[ \frac{B_k(x) e^{-2\pi i n x}}{-2\pi i n} \Big]_0^1 + \frac{k}{2\pi i n} \, \hat g_{k-1}(n) . $$
对于$k = 1$，括号是$\frac{-1}{2\pi i n}$和$\hat g_0(n) = 0$，所以$\hat g_1(n) = -\frac{1}{2\pi i n}$。对于$k \ge 2$，括号消失因为$B_k(1) = B_k(0)$，且$\hat g_k(n) = \frac{k}{2\pi i n} \hat g_{k-1}(n)$。归纳法得到该公式。对于$k \ge 2$，$g_k$是连续的且$\sum_n |\hat g_k(n)| < \infty$，所以@thm:fser-absolute-convergence给出@eq:ltwo-bernoulli-series。
:::

::: lean prop:ltwo-bernoulli
:::

将$x = 0$代入@eq:ltwo-bernoulli-series。对于奇数$k \ge 3$，项$n$与$-n$相消，因此得$B_k = 0$，如@prop:laur-bernoulli的第3部分所示。对于$k = 2m$、$(2\pi i n)^{2m} = (-1)^m (2\pi n)^{2m}$，项$\pm n$相等。所以
$$ B_{2m} = (-1)^{m+1} \frac{2 \, (2m)!}{(2\pi)^{2m}} \, \zeta(2m) , \qquad \zeta(2m) = (-1)^{m+1} \frac{2^{2m-1} \pi^{2m}}{(2m)!} \, B_{2m} . $$
这是@eq:gz-zeta-even，N5 曾由$\pi \cot \pi z$的部分分式得到。在该处，@prop:gz-zeta-bernoulli也给出了$\zeta(-n) = (-1)^n B_{n+1} / (n+1)$的值。这里，偶数值来自一个多项式的傅里叶级数。@fig:ltwo-bernoulli展示了函数$g_k$。当$k \ge 2$时，这些函数连续且系数很小，而$g_1$是一条带跳跃的锯齿形曲线。

::: figure fig:ltwo-bernoulli {fig=n8-ltwo-bernoulli width=0.8}
$2\pi$周期的伯努利函数$g_k$，在$[0, 2\pi)$上等于$B_k(\theta / 2\pi)$，在$k = 1, 2, 3, 4$上等于$[-2\pi, 2\pi]$。函数$g_1$在$2\pi$的倍数处跳跃$1$。其余函数连续，且$g_2(0) = \frac16$与$g_4(0) = -\frac{1}{30}$分别为$\frac{\zeta(2)}{\pi^2}$和$-\frac{3 \zeta(4)}{\pi^4}$。
:::

该公式变为精确的有理数运算，并在最后进行一次幂次为$\pi$的乘法。

::: algorithm alg:ltwo-zeta (伯努利数的偶数齐塔值)
1. 输入：$k \ge 1$
2. 由$B_0 = 1$和$\sum_{j=0}^{m} \binom{m+1}{j} B_j = 0$以精确分数计算$B_0, \dots, B_{2k}$，用于$m \ge 1$。
3. 返回 $(-1)^{k+1} 2^{2k-1} \pi^{2k} B_{2k} / (2k)!$
:::

```go file=examples/N8/parseval/parseval.go region=bernoulli
B := make([]*big.Rat, n+1)
B[0] = big.NewRat(1, 1)
for m := 1; m <= n; m++ {
    // binom(m+1, m) B_m = -sum_{j<m} binom(m+1, j) B_j, and binom(m+1, m) = m+1
    s := new(big.Rat)
    for j := 0; j < m; j++ {
        b := new(big.Rat).SetInt(new(big.Int).Binomial(int64(m+1), int64(j)))
        s.Add(s, b.Mul(b, B[j]))
    }
    B[m] = s.Quo(s.Neg(s), big.NewRat(int64(m+1), 1))
}
```

它返回$B_6 = \frac{1}{42}$和$B_8 = -\frac{1}{30}$，然后是$\zeta(2) = 1.6449341$、$\zeta(4) = 1.0823232$、$\zeta(6) = \frac{\pi^6}{945} = 1.0173431$和$\zeta(8) = \frac{\pi^8}{9450}$。直接和收敛得很慢。尾项$\frac{\pi^2}{6} - \sum_{n \le N} \frac{1}{n^2}$根据积分判别法（@eq:tech-tail-bounds）位于$\frac{1}{N+1}$与$\frac{1}{N}$之间。在$N = 10$处，它等于$0.0952$，如@fig:res-basel所示。N5 通过留数法得到$\zeta(2)$（@prop:res-basel），也得到了$\sum_n \frac{1}{1 + n^2} = \pi \coth \pi \approx 3.1533$（@eq:res-sum-b与$b = 1$）。第七章再次利用泊松求和公式求得该和。

::: check chk:ltwo-sums
1. 由$B_6 = \frac{1}{42}$计算$\zeta(6)$。
2. 为什么@eq:ltwo-bernoulli-series的证明需要$k \ge 2$？$g_1$的傅里叶级数在$x = 0$处给出什么结果？
3. 将$x = \frac12$和$k = 2$代入@eq:ltwo-bernoulli-series求得$\sum_{n \ge 1} \frac{(-1)^n}{n^2}$。
:::
