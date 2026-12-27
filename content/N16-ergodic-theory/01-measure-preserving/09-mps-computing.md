---
title: 系统中的计算
---

@ex:mps-tenth的程序需要精确分数。我们取一个固定的奇数分母$q$。由于$2 \cdot \frac aq \bmod 1 = \frac{2a \bmod q}{q}$，轨道始终停留在这个分母的分数之中，且每一步都是精确的。

::: algorithm alg:mps-exact-orbit (二倍映射的精确轨道)
输入：一个点$x \in [0, 1)$，一个长度$N$和一个大的奇数$q < 2^{63}$。

1. 设$a$为最接近$qx$的整数，对$q$取模。
2. 输出 $\frac aq$。将 $a$ 替换为 $2a$，若结果至少为 $q$，则减去 $q$。
3. 重复步骤2，直到得到$N$个点。
:::

```go file=examples/N16/systems/systems.go region=exact-orbit
// ExactOrbit returns n points of the orbit of a/q under x -> 2x mod 1.
// It returns the numerators. It needs a < q < 1<<63.
func ExactOrbit(a, q uint64, n int) []uint64 {
    orbit := make([]uint64, n)
    for i := range orbit {
        orbit[i] = a
        a *= 2
        if a >= q {
            a -= q
        }
    }
    return orbit
}
```

输出是距离$x$不超过$\frac{1}{2q}$的点的精确轨道。经过$n$步后，到$x$轨道的距离可以达到$\frac{2^n}{2q}$，因此在$q \approx 2^{62}$情况下，两个轨道大约在$60$步后分离。但对于$a \ne 0$，轨道不会终止于$0$。它是周期性的，其周期是$2$对$q$的阶，如果$a$与$q$互素。

取一个素数$q = 2p + 1$，使$p$也是素数。由@thm:fermat-little可知，阶整除$2p$，且当$q > 3$成立时，它不是$1$或$2$，因此至少为$p$。数$q = 2^{62} - 10565 = 4611686018427377339$就是这样的一个素数，其周期大于$2 \cdot 10^{18}$。对于$x = 0.1$，前$10^6$个点在$[0, 1)$的四个四分之一中的份额分别为$0.2504$、$0.2500$、$0.2500$和$0.2496$。

::: pitfall pit:mps-modulus (周期很短的大素数)
数$q = 2^{61} - 1$也是一个大的素数。但$2^{61} \equiv 1 \pmod q$，因此每个轨道的周期都整除$61$。
:::

## 乌拉姆的方法

我们希望求映射 $T$ 在 $[0, 1)$ 上的不变密度，但无法求解 $\mathcal{L}\rho = \rho$。将 $T$ 替换为在小区间上的马尔可夫链。**乌拉姆方法**将 $[0, 1)$ 划分为长度相等的 $n$ 个小区间 $I_1, \dots, I_n$，并按比例在区间之间转移质量。
$$ P_{ij} = \frac{m(I_i \cap T^{-1}I_j)}{m(I_i)} . $$ {#eq:mps-ulam}

::: algorithm alg:mps-ulam (乌拉姆的方法)
输入：映射$T$，单元数$n$，步数。

1. 计算 @eq:mps-ulam 的随机矩阵 $P$。
2. 从质量 $p = (\frac1n, \dots, \frac1n)$开始，在每一步中将 $p$替换为 $pP$。
3. 输出在$I_j$处取值为$n p_j$的密度。
:::

若$g$在每个单元上为常数，且质量为$p_i$，则$pP$给出$\mathcal{L}g$在各单元中的质量。因此，每一步先应用$\mathcal{L}$，然后对每个单元取平均值。对于$x \mapsto \beta x \bmod 1$，单元$I_i$变为$\beta$个单元的区间，且无需存储矩阵。

```go file=examples/N16/systems/systems.go region=ulam
// Ulam returns the density of Ulam's method for x -> beta*x mod 1 on n cells.
func Ulam(beta float64, n, steps int) []float64 {
    p := make([]float64, n)
    for i := range p {
        p[i] = 1 / float64(n)
    }
    for ; steps > 0; steps-- {
        next := make([]float64, n)
        for i, mass := range p {
            u, v := beta*float64(i), beta*float64(i+1)
            for j := math.Floor(u); j < v; j++ {
                part := math.Min(v, j+1) - math.Max(u, j)
                next[int(j)%n] += mass * part / beta
            }
        }
        p = next
    }
    for i := range p {
        p[i] *= float64(n)
    }
    return p
}
```

对于黄金映射，其精确密度是 @eq:mps-golden。经过 $200$ 步后，程序得到它在 $L^1$ 中的距离（@fig:mps-ulam）：

| 单元数 | 16 | 64 | 256 | 1024 |
| --- | --- | --- | --- | --- |
| 误差 | 0.0297 | 0.0247 | 0.0058 | 0.0013 |

::: figure fig:mps-ulam {fig=n16-mps-ulam width=1.0}
对黄金映射，取$16$、$64$和$256$个单元时乌拉姆方法的结果（实线）与精确密度（虚线）。最大误差出现在跳跃处$\frac1\varphi$及其所在单元的像处。
:::

误差变小，但并非以恒定速率，因为跳跃点$\frac1\varphi$每次都在其单元内的不同位置。李证明了该方法对具有$\lvert T' \rvert > 2$和一个不变密度的分段光滑映射收敛@li1976；@exr:mps-ulam-converges给出了证明。黄金映射的斜率是$1.618\ldots$，因此该定理目前不适用于它。

::: check chk:mps-computing
1. $\frac{1}{23}$的轨道是什么？它的周期是多少？这里 $23 = 2 \cdot 11 + 1$。
2. 对倍增映射和$n = 4$，计算矩阵$P$及@eq:mps-ulam。哪一个分布是不变的？
3. 为何精确轨道程序需要$q < 2^{63}$？
:::
