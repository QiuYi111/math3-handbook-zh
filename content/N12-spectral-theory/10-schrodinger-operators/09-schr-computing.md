---
title: 计算径向算子的特征值
---

由@thm:schr-hydrogen可知，$\tau_\ell$在$v(r) = -1/r$下的特征值为$-1/(4n^2)$，适用于$n \ge \ell + 1$。计算可验证这一点。将$(0, \infty)$截断为$(0, R)$，代入$u(0) = u(R) = 0$，并将$-u''$在$r_j = jh$处替换为差商$(2u_j - u_{j-1} - u_{j+1})/h^2$。这样得到一个对称三对角矩阵，其特征值可通过@sec:essp-computing的斯图姆计数法求得。

::: algorithm alg:schr-radial-eigen (氢原子的径向本征值)
1. 输入：$\ell \ge 0$，步长$h$，长度$R$，索引$k \ge 0$
2. 设$N = R/h - 1$、$r_j = jh$、$a_j = 2/h^2 + \ell(\ell + 1)/r_j^2 - 1/r_j$对$j = 1, \ldots, N$成立，并设$b = -1/h^2$
3. 求三对角矩阵的第$k$个特征值，该矩阵的主对角线元素为$a_j$，次对角线元素为$b$，由@alg:essp-box-eigenvalues给出
4. 用它来近似 $-1/(4(k + \ell + 1)^2)$
:::

```go file=examples/N12/schrodinger/schrodinger.go region=radial
for j := range d {
    r := float64(j+1) * h
    d[j] = 2/(h*h) + c/(r*r) - 1/r
}
```

利用$h = 0.01$和$R = 200$：

| $n$ | $-1/(4n^2)$ | $\ell = 0$ | $\ell = 1$ | $\ell = 2$ |
| --- | --- | --- | --- | --- |
| $1$ | $-0.2500000000$ | $-0.2499984375$ | | |
| $2$ | $-0.0625000000$ | $-0.0624999023$ | $-0.0625000326$ | |
| $3$ | $-0.0277777778$ | $-0.0277777585$ | $-0.0277777928$ | $-0.0277777791$ |
| $4$ | $-0.0156250000$ | $-0.0156249939$ | $-0.0156250077$ | $-0.0156250012$ |

水平$n$在列$\ell$中每$\ell < n$出现一次，正如定理所述，同一行中的数值彼此在$2 \cdot 10^{-7}$位一致，并与$-1/(4n^2)$在$2 \cdot 10^{-6}$位一致。对于$\ell = 0$，误差衰减如$h^2$，且符合$h^2/(64 n^4)$至三位（@fig:schr-computing）。当$n$较大时，特征函数大小为$r^n e^{-r/(2n)}$，在$r = 200$处并不小，而$R$处的壁面使特征值升高（@exr:schr-compute-radial）。

::: figure fig:schr-computing {fig=n12-schr-computing width=0.95}
有限差分特征值与步长$h$的误差，取$\ell = 0$、$R = 200$、$n = 1, 2, 3$，采用对数坐标，对应$h = 0.2, 0.1, 0.05, 0.025, 0.0125$。虚线表示$h^2/(64 n^4)$。
:::

@eq:schr-hermite中的埃尔米特函数涉及$2^n n!$和系数很大的多项式。用递推关系可以避免两者。因为在$\mathcal{S}(\mathbb{R})$上有$x = (a + a^*)/\sqrt 2$，所以@prop:schr-ladder给出$x \varphi_k = (\sqrt{k} \, \varphi_{k-1} + \sqrt{k + 1} \, \varphi_{k+1})/\sqrt 2$。

::: algorithm alg:schr-hermite (用递推关系计算埃尔米特函数)
1. $n \ge 0$ 和一个点 $x$
2. 设 $\varphi_0 = \pi^{-1/4} e^{-x^2/2}$
3. 对于$k = 0, \ldots, n - 1$，设$\varphi_{k+1} = (\sqrt 2 \, x \varphi_k - \sqrt k \, \varphi_{k-1}) / \sqrt{k + 1}$，其中$\varphi_{-1} = 0$
4. 返回 $\varphi_0(x), \ldots, \varphi_n(x)$
:::

```go file=examples/N12/schrodinger/schrodinger.go region=hermite
for k := 0; k < n; k++ {
    next := math.Sqrt2 * x * p[k]
    if k > 0 {
        next -= math.Sqrt(float64(k)) * p[k-1]
    }
    p[k+1] = next / math.Sqrt(float64(k+1))
}
```

该程序包用步长为$0.01$的黎曼和在$[-14, 14]$上对$\varphi_m \varphi_n$求和，并求得$m, n \le 30$的单位矩阵，误差在$10^{-12}$以内。求和结果如此精确，是因为被积函数光滑，且在两端的值很小。

::: check chk:schr-computing
1. 为何$R$必须像$n^2$增长，才能以固定精度计算水平$n$？
2. 用 @alg:schr-hermite 计算 $\varphi_1(1)$ 和 $\varphi_2(1)$，并与 @ex:schr-first-hermite 比较。
:::
