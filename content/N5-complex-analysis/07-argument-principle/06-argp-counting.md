---
title: 计数与求零点
---

论证原理把零点个数转化成一个积分，或转化为沿曲线的幅角变化。这两种量都可以由$f$在曲线上的值计算得出。在被积函数中加上$z^p$后，同一个积分就能求出零点幂次的和，再由这些和求出零点本身。

## 零点的幂和

::: theorem thm:argp-power-sums (对零点的求和) {lean="none: rests on thm:argp-argument-principle"}
设$f$和$g$在开集$U$上全纯，设$\gamma$是绕有界区域$D$一周的闭曲线，且$\bar D \subseteq U$。假设$f$在$\gamma^*$上无零点，并设$z_1, \dots, z_N$是它在$D$内的零点，按重数计重。则
$$ \frac{1}{2\pi i} \oint_\gamma g(z) \, \frac{f'(z)}{f(z)} \, dz = \sum_{j = 1}^{N} g(z_j) . $$ {#eq:argp-sums}
特别是，幂和 $s_p = z_1^p + \dots + z_N^p$ 为 $s_p = \frac{1}{2\pi i} \oint_\gamma z^p f'(z)/f(z) \, dz$，且 $s_0 = N$。
:::

::: proof
在阶数为 $m$ 的零点 $a$ 附近，$f'/f = m/(z - a) + h(z)$ 以 $h$ 为全纯函数，由 @prop:argp-log-derivative-residues 的证明可知。因此有 $g f'/f = m g(a)/(z - a) + (\text{holomorphic})$ 和 $\operatorname{Res}(g f'/f, a) = m \, g(a)$。函数 $g f'/f$ 在 $D$ 的其他点处全纯，且留数定理（@thm:res-residue-theorem）给出 @eq:argp-sums。
:::

幂和确定了零点。设$P(z) = \prod_j (z - z_j) = z^N - e_1 z^{N - 1} + e_2 z^{N - 2} - \dots + (-1)^N e_N$，其中$e_k$是$k$个不同零点乘积的和。由@eq:argp-power-series知，$P'(z) = P(z) \sum_{p \ge 0} s_p z^{-p - 1}$对大的$|z|$成立。比较两边$z^{N - k - 1}$项的系数。由此得到牛顿恒等式。
$$ k \, e_k = \sum_{i = 1}^{k} (-1)^{i - 1} e_{k - i} \, s_i , \qquad e_0 = 1 , \quad k = 1, \dots, N . $$ {#eq:argp-newton}
它们依次给出$e_1 = s_1$，再给出$e_2 = (s_1^2 - s_2)/2$，依此类推。因此，多项式$P$与$f$在$D$内零点相同，它可以由$s_1, \dots, s_N$算出。

## 幂和法

在圆$C(c, r)$上，@eq:argp-sums的积分是周期积分，第四章的梯形法则用很少的点就能算出它们。取$z_k = c + r \omega^k$和$\omega = e^{2\pi i/N_q}$，有$dz = i (z - c) \, dt$，且
$$ s_p \approx \frac{1}{N_q} \sum_{k = 0}^{N_q - 1} z_k^p \, \frac{f'(z_k)}{f(z_k)} \, (z_k - c) . $$ {#eq:argp-trapezoid}

::: algorithm alg:argp-power-sums (用幂和求圆盘内的零点)
1. 给定$f$和$f'$、一个上面没有$f$的零点的圆$C(c, r)$，以及点数的个数$N_q$
2. 对于$k = 0, \dots, N_q - 1$，设$z_k = c + r e^{2\pi i k/N_q}$和$q_k = f'(z_k) (z_k - c)/(N_q f(z_k))$。
3. 对于$p = 0, 1, \dots, p_{\max}$，设$s_p = \sum_k z_k^p q_k$
4. 将$s_0$四舍五入到最接近的整数$N$，得到该数在圆盘中的零点个数。
5. 由@eq:argp-newton计算$e_1, \dots, e_N$
6. 求$z^N - e_1 z^{N - 1} + \dots + (-1)^N e_N$的零点
:::

Go函数通过一次遍历点来计算所有累加值。该包还将这些累加值转化为$P$的系数，方法是@eq:argp-newton。

```go file=examples/N5/zeros/zeros.go region=sums
s := make([]complex128, pmax+1)
for k := 0; k < n; k++ {
    w := cmplx.Rect(r, 2*math.Pi*float64(k)/float64(n))
    z := c + w
    fz := f(z)
    if fz == 0 {
        return nil, ErrZeroOnPath
    }
    q := df(z) / fz * w / complex(float64(n), 0)
    zp := complex(1, 0)
    for p := 0; p <= pmax; p++ {
        s[p] += zp * q
        zp *= z
    }
}
```

::: example ex:argp-power-sums ($e^z - 5z^2$的两个零点)
设 $f(z) = e^{z} - 5z^2$。在单位圆上 $|5z^2| = 5 > e \ge |e^{z}|$，所以 $f$在单位圆盘内有两个零点，由 @thm:argp-rouche可知。它们是实数：$-0.371418$和$0.605267$。第三个实数零点$4.7079$位于圆外。@alg:argp-power-sums在$C(0, 1)$上的表现导致了这些误差。

| $N_q$ | $s_0$的误差 | 零点$0.605267$的误差 |
|---|---|---|
| $8$ | $1.9 \cdot 10^{-2}$ | $7.5 \cdot 10^{-3}$ |
| $16$ | $3.2 \cdot 10^{-4}$ | $1.4 \cdot 10^{-4}$ |
| $32$ | $1.1 \cdot 10^{-7}$ | $4.4 \cdot 10^{-8}$ |
| $64$ | $1.1 \cdot 10^{-14}$ | $4.7 \cdot 10^{-15}$ |

误差呈$0.605^{N_q}$趋势。当$N_q = 64$时，该多项式为$z^2 - 0.233849 z - 0.224807$，所示所有数字均正确。
:::

这个收敛速度来自@prop:cif-trapezoid-error的混叠误差，如@exr:argp-delves-lyness所示。圆内位于$a$的零点会带来大小为$(|a|/r)^{N_q}$的误差，圆外的零点则带来大小为$(r/|a|)^{N_q}$的误差。因此圆周应与所有零点保持一定距离。

当$N$较大时，牛顿恒等式会失去准确性，因为具有给定零点的多项式是病态的。Delves 和 Lyness 提出了一种分批处理零点的方法。如果$s_0$较大，就将圆盘分割成更小的圆盘，并分别处理每个圆盘。

## 按辐角变化计数

计数$s_0$需要$f'$。沿曲线的幅角变化不会改变。由@eq:argp-winding可知，一个全纯函数$f$在闭合多边形内的零点个数等于$\frac{1}{2\pi}$倍的$f$沿该曲线的连续幅角变化。如同@alg:cint-index所述，从$z$到$z'$的短步上的变化即为主幅角$\operatorname{Arg}(f(z')/f(z))$，只要真实变化的绝对值小于$\pi$即可。

::: algorithm alg:argp-count (多边形内的零点通过辐角变化来求解)
1. 已知$f$，闭合多边形的顶点$v_0, \dots, v_{m-1}$，以及每条边的步数$n$。
2. 设 $s = 0$
3. 对于每条边，以及它的每一个$n$步$[z, z']$
4. | 若$f(z) = 0$或$f(z') = 0$，报错并停止
5. | 若$|\operatorname{Arg}(f(z')/f(z))| > \pi/4$，则将步长减半，并处理这两部分
6. | 否则将 $\operatorname{Arg}(f(z')/f(z))$ 加到 $s$
7. 返回最接近$s/2\pi$的整数
:::

```go file=examples/N5/zeros/zeros.go region=count
total := 0.0
for i, a := range vertices {
    b := vertices[(i+1)%len(vertices)]
    z0, f0 := a, f(a)
    for k := 1; k <= n; k++ {
        z1 := a + (b-a)*complex(float64(k)/float64(n), 0)
        f1 := f(z1)
        d, err := step(f, z0, z1, f0, f1, 0)
        if err != nil {
            return 0, err
        }
        total += d
        z0, f0 = z1, f1
    }
}
return int(math.Round(total / (2 * math.Pi))), nil
```

减半规则是一种启发式方法。仅凭一步两端的值，看不出$f$在中间转了多少圈。有上界时，这条规则是安全的。若对步上的所有$\zeta$都有$|f(\zeta) - f(z)| < |f(z)|$，则$f(\zeta)/f(z)$落在$D(1, 1)$内，主辐角就是真实的幅角变化。当$|f'| \le M$在多边形附近有界时，只要沿多边形的步长小于$\min |f|/M$，上述条件就成立。

对于$p(z) = z^5 + 3z + 1$和平方数$|\operatorname{Re} z|, |\operatorname{Im} z| < h$，Go函数返回$1$、$3$和$5$个$h = 0.5$、$1$与$1.5$的零点，最多有$74$个$p$的值。这与@fig:argp-annulus中的零点一致。

::: check chk:argp-counting
1. 计算 $\frac{1}{2\pi i} \oint_{C(0, 2)} z^2 \, \frac{f'(z)}{f(z)} \, dz$ 对于 $f(z) = z^3 - z$。
2. 三个零点的幂和为$s_1 = 0$、$s_2 = 2$和$s_3 = 0$。求以这些为零点的多项式。
3. 为什么$\frac{1}{2\pi i} \oint_{C(0, 3)} \frac{z f'(z)}{f(z)} \, dz = 0$等于$f(z) = \sin z$？
:::
