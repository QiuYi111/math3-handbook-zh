---
title: 用机器求极限
---

## 系数在域中的点

$\mathbb{P}^n$的判别法给出了一条程序可以遵循的规则。设$k((t))$为形式洛朗级数域，即$k[[t]]$的分式域。$\mathbb{P}^n(k((t)))$的一个点由$n + 1$级数给出。由@ex:vlc-projective-space，它在$t = 0$处的极限只需一次除法，然后我们令$t = 0$。对程序而言，这些元素是洛朗多项式，因此只有有限多项。

::: algorithm alg:vlc-limit (点在 t = 0 处的极限)
*输入：* $k$ 上的洛朗多项式 $f_0, \dots, f_n$，不全为 $0$。*输出：* $(f_0 : \dots : f_n)$ 在 $\mathbb{P}^n(k)$ 中于 $t = 0$ 处的极限。

1. 设 $m$ 为某个 $f_i$ 中系数非零的最低次幂。
2. 写出 $f_0, \dots, f_n$ 中 $t^m$ 的系数所组成的向量。
:::

*为何正确。* 向量$t^{-m}(f_0, \dots, f_n)$给出$k((t))$上的同一个点。它的元素属于$k[[t]]$，且其中至少有一个元素的常数项非零。因此它是幺模的，并给出$k[[t]]$上的提升。极限就是它在$t = 0$处的值。

```go file=examples/G13/limits/limits.go region=limit
// Limit returns the limit at t = 0 of the point (f[0] : ... : f[n]). Not all f[i] are 0.
func Limit(f []Laurent) []*big.Rat {
    m := math.MaxInt
    for _, g := range f {
        for e, c := range g {
            if c.Sign() != 0 {
                m = min(m, e)
            }
        }
    }
    p := make([]*big.Rat, len(f))
    for i, g := range f {
        p[i] = new(big.Rat)
        if c, ok := g[m]; ok {
            p[i].Set(c)
        }
    }
    return p
}
```

::: example ex:vlc-limit (平面中的一条曲线)
点 $(t : t^2 : t^3)$ 有 $m = 1$，极限为 $(1 : 0 : 0)$。我们可以手算看出这一点，因为 $(t : t^2 : t^3) = (1 : t : t^2)$。在 $t = \infty$ 处我们写成 $s = 1/t$。同一个点是 $(s^{-1} : s^{-2} : s^{-3})$，最低次幂为 $-3$，极限是 $(0 : 0 : 1)$。
:::

如果输入的一项是有无穷多项的级数，程序只需知道它的第一个非零项。但程序无法仅凭有限个系数为零就断定一个级数是 $0$。因此，要处理所有级数的程序，需要把阶的上界作为输入的一部分。

## 模所有素数的有理点

对于 $\mathbb{P}^n(\mathbb{Q})$ 中的点，取一个素数 $p$，其赋值记为 $v_p$，并用 $p$ 代替 $t$。

::: algorithm alg:vlc-reduce (有理点的模 p 约化)
*输入：* 有理数 $a_0, \dots, a_n$，不全为 $0$，以及一个素数 $p$。*输出：* $(a_0 : \dots : a_n)$ 在 $\mathbb{P}^n(\mathbb{F}_p)$ 中的约化。

1. 设 $m$ 是满足 $a_i \ne 0$ 的数 $v_p(a_i)$ 中最小的。
2. 若$a_i \ne 0$且$v_p(a_i) = m$，写成$a_i = p^m u/v$，其中整数$u$和$v$都与$p$互素。结果的第$i$项是$uv^{-1}$，它属于$\mathbb{F}_p$。
3. 其余各项均为$0$。
:::

*为何正确。* 向量 $p^{-m}(a_0, \dots, a_n)$ 在 $\mathbb{Z}_{(p)}$ 上是幺模的，因此给出提升。满足 $v_p(a_i) > m$ 的分量在模 $p$ 意义下为 $0$。

```go file=examples/G13/limits/limits.go region=reduce
// Reduce returns the reduction modulo the prime p of the point (a[0] : ... : a[n]). Not all a[i] are 0.
func Reduce(a []*big.Rat, p *big.Int) []*big.Int {
    m := math.MaxInt
    for _, x := range a {
        if x.Sign() != 0 {
            m = min(m, Order(x, p))
        }
    }
    r := make([]*big.Int, len(a))
    for i, x := range a {
        r[i] = new(big.Int)
        if x.Sign() != 0 && Order(x, p) == m {
            u, v := unit(x.Num(), p), unit(x.Denom(), p)
            r[i].Mul(u, v.ModInverse(v, p)).Mod(r[i], p)
        }
    }
    return r
}
```

::: example ex:vlc-reduce (一点，两种方法)
设 $P = (2/3 : 4/5)$。*用赋值。* 在 $2$ 处的分量为 $1$ 和 $2$。所以 $m = 1$，而 $P$ 模 $2$ 变为 $(1 : 0)$。在 $3$ 处的分量为 $-1$ 和 $0$，约化为 $(1 : 0)$。在 $5$ 处的分量为 $0$ 和 $-1$，约化为 $(0 : 1)$。在 $7$ 处两者都是 $0$。在 $\mathbb{F}_7$ 中有 $3^{-1} = 5$ 和 $5^{-1} = 3$，所以分量为 $10 = 3$ 和 $12 = 5$。

*通分。* 乘以 $15$，再除以 $2$。得到 $P = (5 : 6)$，然后把该向量对每个素数取模：

| $p$ | $2$ | $3$ | $5$ | $7$ | $11$ | $13$ |
|---|---|---|---|---|---|---|
| $(5 : 6)$ | $(1 : 0)$ | $(2 : 0)$ | $(0 : 1)$ | $(5 : 6)$ | $(5 : 6)$ | $(5 : 6)$ |
| $u = b/a$ | $0$ | $0$ | $\infty$ | $4$ | $10$ | $9$ |

模 $7$ 时，第一种方法给出 $5/3 = 5 \cdot 5 = 4$，数值相同。这些是 @fig:vlc-reduction 的标记点。
:::

第二种方法一次处理所有素数，因为 $\mathbb{Z}$ 是主理想整环。在含非主理想的戴德金整环中，可能不存在在所有素理想处都幺模的公共向量。第一种方法仍然可行，但一次只能处理一个素数，而 @prop:vlc-dedekind 说明这些结果可以拼合起来。

该软件包的测试在随机点上比较这些方法。它们还检验极限不依赖于坐标。设$M(t)$为$k[t]$上的矩阵，其值$M(0)$可逆，并设$f$为洛朗多项式向量。那么$M(t)f$的极限是$M(0)$乘以$f$的极限，因为$M(t)$是$\mathbb{P}^n$在$k[[t]]$上的自同构。

::: check chk:vlc-computing
1. 求$(t + t^2 : 3t : t^{4})$在$t = 0$处及在$t = \infty$处的极限。
2. 用两种方法计算将$(1/2 : 1/3 : 1/4)$对模$2$和模$3$的约化。
3. 给出一个$k[t]$上的矩阵$M(t)$，满足$\det M \ne 0$，以及一点$f$，使得$M(t)f$的极限不是$M(0)$乘以$f$的极限。
4. 设$A = \mathbb{Z}[\sqrt{-5}]$。证明$A^2$中给出点$(2 : 1 + \sqrt{-5})$的向量都不是幺模向量。
:::
