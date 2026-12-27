---
title: 用机器计算极限
---

## 极限的理想

@cor:flm-limit-ideal把平坦极限变为饱和，格罗布纳基用来计算它。

::: algorithm alg:flm-limit (平坦极限与它的希尔伯特函数)
*输入：*多项式$F_1, \dots, F_r \in k[t, x_0, \dots, x_n]$，关于$x_0, \dots, x_n$齐次，它们定义$t \neq 0$上的平坦族，以及一个界$d$。*输出：*$t = 0$处平坦极限的理想$J_0$的生成元，以及一般纤维和$J_0$的Hilbert函数，直到次数$d$。

1. 加入变量$u$，并以$u$为最高变量计算$(F_1, \dots, F_r, 1 - ut)$的格罗布纳基。保留不含$u$的元素。
2. 将$t = 0$放入这些元素中。得不到$0$的结果会生成$J_0$。
3. 计算$J_0$的格罗布纳基，对每个$m \le d$，统计次数为$m$且其首项不可整除的单项式个数。
4. 对$F_1, \dots, F_r$在域$k(t)$上进行运算。
:::

*为何正确。* 设$I = (F_1, \dots, F_r)$。环$k[t, u, x_0, \dots, x_n]/(1 - ut)$是$k[t, 1/t, x_0, \dots, x_n]$。所以不含$u$的多项式属于$(I, 1 - ut)$当且仅当它属于$I k[t, 1/t, x_0, \dots, x_n]$，即属于$(I : t^\infty)$。由@thm:grob-elimination，第1步找到这个理想的生成元。所以第2步由@cor:flm-limit-ideal保证。由@prop:grob-macaulay，这些计数就是希尔伯特函数。由@eq:flm-limit-hilbert，第3步和第4步在每个次数上的计数必须相等。

在`examples/G13/flat/`中，第1步和第2步就是函数中$k = \mathbb{Q}$的情形。它用到第7章的饱和`Quotient`。

```go file=examples/G13/flat/flat.go region=limit
// Limit returns generators of the ideal of the flat limit at t = 0. The polynomials fs in t, x_1, ..., x_n are forms in
// the x_i. The limit is given by forms in x_1, ..., x_n.
func Limit(n int, fs []groebner.Poly) []groebner.Poly {
    var out []groebner.Poly
    for _, f := range proj.Quotient(n+1, fs, 0) { // the ideal of all F with t^N F in (fs)
        var g groebner.Poly
        for _, s := range f {
            if s.E[0] == 0 { // the terms without t
                g = append(g, groebner.Term{C: s.C, E: s.E[1:]})
            }
        }
        if len(g) > 0 {
            out = append(out, g)
        }
    }
    return out
}
```

对扭曲三次曲线，输入是$z^2 - t^2w(x + w)$，$xz - tyw$，$yz - tx(x + w)$。饱和求出三次形式$y^2w - x^2(x + w)$，如果直接令$t = 0$，就会丢掉它。程序返回理想@eq:flm-cubic-limit以及次数$0$到$6$上的值$1, 4, 7, 10, 13, 16, 19$，对两个纤维都如此。这就是$3m + 1$。对两条直线，这些值是$1, 4, 6, 8, 10, 12, 14$，所以当$m \ge 1$时$2m + 2$。

## 有限域上的固定向量

设 $q = p^n$。$\mathbb{F}_q$关于$\mathbb{F}_p$的伽罗瓦群由$\sigma(c) = c^p$生成。因此，对$\mathbb{F}_q^d$的半线性作用由一个映射$\Phi(v) = M\sigma(v)$给出，该映射对应一个$d \times d$矩阵$M$，其中$\sigma$作用于每个坐标。条件$\Phi^n = \operatorname{id}$是
$$ M \cdot \sigma(M) \cdot \sigma^2(M) \cdots \sigma^{n - 1}(M) = 1 . $$ {#eq:flm-norm}

::: algorithm alg:flm-descend (半线性映射的不动向量)
*输入：*$\mathbb{F}_q$上的矩阵$M$，满足@eq:flm-norm。*输出：*满足$M\sigma(v) = v$的向量$v$在$\mathbb{F}_p$上的一组基。

1. 选取$a_1, \dots, a_n$作为$\mathbb{F}_q$相对于$\mathbb{F}_p$的基，设$e_1, \dots, e_d$为$\mathbb{F}_q^d$的标准基。
2. 将向量$M\sigma(a_ie_j) - a_ie_j$表示为基$a_le_m$下的坐标。它们是某个定义在$\mathbb{F}_p$上的$nd \times nd$矩阵的列向量。
3. 用消元法求这个矩阵的核。
:::

*为何正确。* 映射$\Phi - \operatorname{id}$在$\mathbb{F}_p$上是线性的，其核是固定向量的集合。由@thm:flm-galois可知，核在$\mathbb{F}_p$上的维数为$d$，其基是$\mathbb{F}_q^d$在$\mathbb{F}_q$上的一个基。测试使用随机可逆矩阵$g$在$\mathbb{F}_4$、$\mathbb{F}_8$、$\mathbb{F}_9$和$\mathbb{F}_{25}$、$M = g\sigma(g)^{-1}$上进行，每次均得到$d$。

@eq:flm-norm是必要条件。对于$\mathbb{F}_9$上的$d = 1$和$M = (c)$，向量$v \neq 0$在$cv^2 = 1$时固定。这只有在$\mathbb{F}_9^\times$中的四个平方数$c$上才有解。正如@eq:flm-norm所述，它们就是满足$c \cdot c^3 = 1$的元素。

::: check chk:flm-computing
1. 手工完成$\mathbb{P}^1$中的点$(t : 1)$以及$F = tx_0 - t^2x_1$的步骤1和步骤2。
2. 为什么方程必须是齐次的？取仿射直线中的$F_1 = tx - 1$，把它齐次化。
3. 利用$\omega^2 + \omega + 1 = 0$，求$q = 4$、$d = 1$和$M = (\omega)$的不动向量的一组基。
4. 假设对某些$m$，步骤3和步骤4的计数不同。这能说明程序或其输入有什么问题？
:::
