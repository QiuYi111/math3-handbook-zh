---
title: 有限群上的不确定性
---

在有限群上，函数的自然大小是它不为$0$的点的个数。对$f : \mathbb{Z}/N\mathbb{Z} \to \mathbb{C}$，令$\operatorname{supp} f = \{ j : f(j) \ne 0 \}$。我们使用@def:fagr-fourier的变换，
$$ \hat f(k) = \frac1N \sum_{j=0}^{N-1} f(j) \, e^{-2\pi i jk/N} , \qquad f(j) = \sum_{k=0}^{N-1} \hat f(k) \, e^{2\pi i jk/N} . $$ {#eq:uncp-dft}
变换前的常数因子不会改变其支持域，因此本节结果对每种归一化都成立。

::: theorem thm:uncp-donoho-stark (Donoho-Stark 不等式) {lean="none: Mathlib has no Donoho-Stark inequality"}
设 $f : \mathbb{Z}/N\mathbb{Z} \to \mathbb{C}$ 与 $f \ne 0$。则
$$ |\operatorname{supp} f| \cdot |\operatorname{supp} \hat f| \ge N . $$ {#eq:uncp-donoho-stark}
:::

::: proof
由@eq:uncp-dft中的三角不等式得，
$$ \max |f| \le |\operatorname{supp} \hat f| \, \max |\hat f| , \qquad \max |\hat f| \le \frac1N |\operatorname{supp} f| \, \max |f| . $$
将第二个界限代入第一个，并除以$\max |f| > 0$。
:::

::: proposition prop:uncp-subgroups (子群带来相等) {lean="none: a computation of supports on a cyclic group; Mathlib has no supports of transforms on finite groups"}
设$d$是$N$的因数，设$H = \{0, d, 2d, \dots, N - d\}$，再设$a, m \in \mathbb{Z}/N\mathbb{Z}$。函数$f(j) = e^{2\pi i jm/N} \, \mathbf{1}_H(j - a)$的$|\operatorname{supp} f| = \frac Nd$，且$|\operatorname{supp} \hat f| = d$。
:::

::: proof
当$a = m = 0$时，$\hat f(k) = \frac1N \sum_{l=0}^{N/d - 1} e^{-2\pi i lk/(N/d)}$。当$\frac Nd$整除$k$时，这个几何级数等于$\frac Nd$，否则等于$0$。因此，$\hat f$在$d$的$\frac Nd$的倍数上等于$\frac1d$。平移$f$会把$\hat f$乘以一个模为$1$的函数，而因子$e^{2\pi i jm/N}$把$\hat f$平移$m$。两者都不改变支撑集的大小。
:::

@fig:uncp-finite展示了$\mathbb{Z}/12\mathbb{Z}$上的三个函数。对子群$\{0, 3, 6, 9\}$，乘积为$4 \cdot 3 = 12$。对$\{0, 1\}$，乘积为$2 \cdot 11 = 22$，因为只有$k = 6$时$1 + e^{-2\pi i k/12} = 0$成立。对$\{0, 1, 2\}$，乘积为$3 \cdot 10 = 30$，零点为$k = 4$和$k = 8$。

::: figure fig:uncp-finite {fig=n8-uncp-finite width=0.95}
$f$（上行）和$\hat f$（下行）在$\mathbb{Z}/12\mathbb{Z}$上的支撑点，对应于$\{0, 3, 6, 9\}$、$\{0, 1\}$和$\{0, 1, 2\}$的指示器。实心点为支撑点。乘积分别为$12$、$22$和$30$。
:::

如果$N = p$是质数，那么子群只有$\{0\}$和整个群，而且还有更强的结论。陶哲轩在2005年证明：$\mathbb{Z}/p\mathbb{Z}$上每个$f \ne 0$都满足$|\operatorname{supp} f| + |\operatorname{supp} \hat f| \ge p + 1$[@tao2005]。证明用到切博塔廖夫关于矩阵$(e^{2\pi i jk/p})$的余子式的定理，这里不给出。对合数$N$，结论不成立：在$\mathbb{Z}/12\mathbb{Z}$上，上面的子群有$4 + 3 = 7 < 13$。

## 恢复稀疏信号

假设已知$\hat f$，但丢失了$m$个频率，并且$f$至多有$n$个非零值，位置未知。如果$2nm < N$，那么$f$是唯一确定的。设$f_1$和$f_2$都符合，并令$u = f_1 - f_2$。则$|\operatorname{supp} u| \le 2n$且$|\operatorname{supp} \hat u| \le m$。所以如果$u \ne 0$，就会得到$2nm \ge N$。多诺霍和斯塔克用这一点解释了：为什么只有少数尖峰的信号能从残缺数据中恢复[@donohostark1989]。这个论证说明$f$唯一，但没有给出快速找到它的方法。

::: algorithm alg:uncp-supports ($\mathbb{Z}/N\mathbb{Z}$的支撑点)
1. 值 $f(0), \dots, f(N - 1)$ 和一个容差 $\tau > 0$
2. 计算 $\hat f(k)$ 由 $k = 0, \dots, N - 1$ 通过 @eq:uncp-dft
3. 返回集合 $\{ j : |f(j)| > \tau \}$ 和 $\{ k : |\hat f(k)| > \tau \}$
:::

```go file=examples/N8/uncertainty/uncertainty.go region=supports
n := len(f)
for k := range f {
    var c complex128
    for j, y := range f {
        c += y * cmplx.Exp(complex(0, -2*math.Pi*float64(j*k%n)/float64(n)))
    }
    if cmplx.Abs(f[k]) > tau {
        s = append(s, k)
    }
    if cmplx.Abs(c)/float64(n) > tau {
        t = append(t, k)
    }
}
return s, t
```

舍入误差会把$0$变成很小的非零数，所以需要容差。取$\tau = 10^{-9}$时，程序找出@fig:uncp-finite的支撑集。当$N = 7$时，它遍历$2^7 - 1$个非空集合的指示函数。两个支撑大小之和的最小值是$8 = p + 1$。

::: check chk:uncp-finite
1. 哪些$f$在$\mathbb{Z}/N\mathbb{Z}$中具有$|\operatorname{supp} f| = 1$？$\operatorname{supp} \hat f$是什么？
2. 一个定义在$\mathbb{Z}/12\mathbb{Z}$上的函数，其支撑集的大小可以是$3$和$3$吗？
3. 一个长度为 $1000$ 的信号最多有 $10$ 个非零值。可能丢失多少个频率？
:::
