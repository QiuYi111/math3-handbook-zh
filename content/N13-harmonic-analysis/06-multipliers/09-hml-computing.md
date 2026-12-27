---
title: 计算
---

计算机可以给出$\mathcal{M}_p$中范数的下界：每个函数$f$给出商$\lVert T_m f \rVert_p / \lVert f \rVert_p$。幂法（@alg:hip-norm）能找到商较大的函数。我们在环面的网格上运行它，网格有$M^n$个点$x = \frac jM$，其中$L^p$中的范数是网格上平均值的范数。设$D_p(y)$为函数$u = c \, |y|^{p-2} y$，其中$c > 0$且$\lVert u \rVert_{p'} = 1$，对$y \ne 0$成立。它在赫尔德不等式中取等号。

::: algorithm alg:hml-lower-bound (乘子范数的下界)
1. 输入：偶数$p \ge 2$，数$m(k)$，它们对所有$i$都等于$0$，除非$|k_i| \le N$；网格大小$M > pN$；网格上的起点$x$，满足$Tx \ne 0$；以及步数$s$
2. 设$T$是作用于网格上的算子，它将$x$的离散傅里叶变换乘以$m(k)$和$-\frac M2 \le k_i < \frac M2$；设$T^*$是相同算子，但乘以$\overline{m(k)}$。
3. 重复 $s$ 次：设定 $u = D_p(Tx)$，然后 $x = D_{p'}(T^* u)$
4. 设$D$为满足$pD < M$的最大整数，设$P = \sum_k c_k e_k$为$x$在$|k_i| \le D$上的离散变换的系数$c_k$。
5. 返回$\lVert TP \rVert_p / \lVert P \rVert_p$，在网格上计算得出
:::

```go file=examples/N13/multipliers/multipliers.go region=lower
y := g.Apply(m, x)
for s := 0; s < steps; s++ {
    u := Dual(y, p)
    x = Dual(g.Apply(adj, u), q)
    y = g.Apply(m, x)
}
```

这个数界住了什么？第3步中的商是网格上$T$的范数的下界，并且由@prop:hip-power它们从不下降。但网格上的范数不是环面上的范数，它可能更大。第4步和第5步弥补了这一点。

::: proposition prop:hml-lower-bound (结果是一个真正的下界) {lean="none: new; Mathlib has no multipliers on Lp"}
设$p$是偶整数，$P \ne 0$是频率为$|k_i| \le D$的三角多项式，其中$pD < M$和$N \le D$。那么$|P|^p$和$|\tilde T_m P|^p$在网格上的平均就是它们在$\mathbb{T}^n$上的积分。所以@alg:hml-lower-bound的结果至多为$\tilde T_m$在$L^p(\mathbb{T}^n)$上的范数。若$m(k)$是某个在$\mathbb{Z}^n$的各点连续的函数$m \in \mathcal{M}_p(\mathbb{R}^n)$的取值，则它至多为$\lVert m \rVert_{\mathcal{M}_p(\mathbb{R}^n)}$。
:::

::: proof
由于$p$是偶数，$|P|^p = (P \overline P)^{p/2}$是三角多项式，且其频率满足$|k_i| \le pD < M$。若所有$k_i$都能被$M$整除，则$e_k$在网格上的平均值为$1$；否则为$0$。在我们的范围内，只有$k = 0$能被$M$整除。因此，$|P|^p$在网格上的平均值等于它在$0$处的系数，也就是它的积分。$\tilde T_m P$也是如此。最后的结论是@thm:hml-transference。
:::

我们取$n = 2$、$p = 4$，以及正方形上的求和$|k_i| \le N$和圆上的求和$|k| \le N$。表格列出了经过$20$步后的结果，包含$M = 16N$和$D = 4N - 1$。

| $N$ | 最后商，正方形 | 结果，正方形 | 最后商，圆盘 | 结果，圆盘 |
| --- | --- | --- | --- | --- |
| $2$ | $1.2301$ | $1.2009$ | $1.2025$ | $1.1971$ |
| $4$ | $1.3198$ | $1.3062$ | $1.3409$ | $1.3336$ |
| $8$ | $1.4041$ | $1.3889$ | $1.4883$ | $1.4790$ |

步骤3的最后一个商只是网格上范数的一个下界。对于正方形，所有结果都比$N_4^2 = \cot^2 \frac\pi8 = 5.8284$低@cor:hml-square-sums。对于圆盘，令$m$为$|\xi|^2 < N^2 + \frac12$的指示函数，它在整数点连续。根据规则4，这个$m$在$\mathcal{M}_4(\mathbb{R}^2)$中的范数与$N$无关。因此，圆盘的所有结果都是同一个数的下界，即单位圆盘的范数。@fig:hml-lower-bound表明，它们仍以$N = 32$增长。在舍入误差范围内，表格仅说明这个数至少为$1.479$。费弗曼证明了它是无穷大[@fefferman1971]，第12章包含他的证明。

::: figure fig:hml-lower-bound {fig=n13-hml-lower-bound width=0.7}
@alg:hml-lower-bound在平面中$p = 4$的计算结果：分别取圆盘和正方形上的部分和，与$N$在对数尺度下对比。每当$N$加倍，圆盘上的数值大约上升相同的量。
:::

::: pitfall
一个增长的下界并不能证明范数是无穷大。该方法也可能在远低于范数的值处停止，因为商函数可能有多个局部极大值。对于上界，我们需要定理。
:::

::: check chk:hml-computing
1. 为什么$p$在@prop:hml-lower-bound中必须是偶数？$pD < M$用在了哪里？
2. 设 $p = 2$。幂法求出的是哪个数？从哪些起点出发会失败？
3. 在$n$维中，用快速傅里叶变换，一步需要多少次运算？
:::
