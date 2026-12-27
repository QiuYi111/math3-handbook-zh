---
title: N3 做了什么，还剩下什么
---

N3 已经接触过@sec:riem-limits的例子，并在区间上修正了积分。本节回顾它所做过的内容以及它未给出的内容。

## 覆盖有理数

从一个计算开始。对@fig:riem-rational-spikes的每个尖峰，取一个以$r_n$为中心、长度为$\varepsilon 2^{-n-1}$的开区间。取$\varepsilon = \frac1{10}$时，前五个区间的长度分别为
$$ 0.025, \quad 0.0125, \quad 0.00625, \quad 0.003125, \quad 0.0015625 , $$
无论取多少个，总和始终不超过$\frac{\varepsilon}{2} = 0.05$。由于$\varepsilon$是任意的，$[0, 1]$中的有理数在 N3 的意义下测度为零：对每个$\varepsilon > 0$，它们都包含在开区间并集$I_1, I_2, \dots$中，且$\sum_k |I_k| < \varepsilon$（@def:leb-measure-zero）。

同一个覆盖对每一份列表都适用。

::: proposition prop:riem-rationals-null (可数集的测度为零。)
每个可数集$A \subseteq \mathbb{R}$的测度都为零。特别地，全体有理数构成的集合$\mathbb{Q}$以及集合$\mathbb{Q} \cap [0, 1]$的测度都为零。
:::

::: proof
如果$A$是有限集或空集，就将其中的点列成$a_1, \dots, a_m$；否则列成$a_1, a_2, \dots$（@def:countable）。设$\varepsilon > 0$，并令$I_n$为以$a_n$为中心、长度为$\varepsilon 2^{-n-1}$的开区间。那么$A \subseteq \bigcup_n I_n$且$\sum_n |I_n| \le \varepsilon \sum_{n \ge 1} 2^{-n-1} = \frac{\varepsilon}{2} < \varepsilon$。集合$\mathbb{Q}$是可数的（@thm:rationals-countable），而作为其子集的$\mathbb{Q} \cap [0, 1]$也是可数的。
:::

@fig:riem-rational-spikes的列表$r_1, r_2, \dots$按分母排列$[0, 1]$中的有理数，程序`slices`按这个顺序生成该列表。

::: algorithm alg:riem-rationals (按分母排列单位区间上的有理数)
1. 给定最大分母$Q$
2. 列表以$0 = \frac01$和$1 = \frac11$开头
3. 对于$q = 2, \dots, Q$
4. | 对于 $p = 1, \dots, q - 1$
5. | | 若 $\gcd(p, q) = 1$，则将 $\frac{p}{q}$追加至列表
6. 返回列表
:::

```go file=examples/N6/slices/slices.go region=rationals
rs := []Frac{{0, 1}, {1, 1}}
for q := 2; q <= qmax; q++ {
    for p := 1; p < q; p++ {
        if gcd(p, q) == 1 {
            rs = append(rs, Frac{p, q})
        }
    }
}
return rs
```

该软件包的测试检查三点：$Q = 8$得到$23$个互不相同的有理数；由`Cover`算出的证明中覆盖的总长度小于$\varepsilon / 2$；并且每个$r_n$都落在它对应的区间内。

一个满足$a < b$的区间$[a, b]$的测度不为零（@thm:leb-interval-not-null），而不可数的康托集的测度为零（@ex:leb-cantor-null）：测度为零说的是集合的大小，而不是数数的多少。

## 勒贝格准则

N3 中第一个能解释这些例子的结果是勒贝格准则：定义在$[a, b]$上的有界函数黎曼可积，当且仅当它的间断点构成零测集（@thm:leb-criterion）。狄利克雷函数在$[0, 1]$上处处不连续；$\mathbf 1_S$以及沃尔泰拉的$V'$都在胖康托集$S$上不连续。托迈函数则恰好只在有理数点处不连续，而有理数集的测度为零（由@prop:riem-rationals-null），所以它是可积的。

这个准则也暗示了一种补救办法。如果函数在零测集上的取值不重要，那么只在零测集$\mathbb{Q} \cap [0, 1]$以外等于$0$的$D$，其积分应为$0$。

## 里斯积分

N3 接着构建了一个能让这种情况成立的积分。分段常数函数$\varphi$的积分是$\sum_i c_i (x_i - x_{i-1})$（@def:leb-step-function）。上函数是积分一致有界的递增分段常数函数列的几乎处处极限。如果一个函数是两个上函数之差，就称它是勒贝格可积的，并把这两个上函数积分之差作为它的积分（@def:leb-integrable，@def:leb-integral）。对黎曼可积函数，新积分与旧积分一致（@thm:leb-riemann-agree）。

用这个积分可以修复前面三个例子中的@sec:riem-limits。狄利克雷函数是$0$几乎处处成立的，因此可积，积分值为$0$。指示函数$\mathbf 1_S$对上极限函数$u = \lim (1 - \varphi_k)$是$1 - u$的，因此可积，积分值为$1 - \frac12 = \frac12$。N3 提出了单调收敛定理（@thm:leb-monotone-convergence，@thm:leb-dominated-convergence）和控制收敛定理（$L^1$）以及@thm:leb-l1-complete的完备性；第6章和第8章证明了这些结论。

## 还有哪些局限

里斯积分是从一个区间上的分段常数函数构建起来的，这给它带来了四方面的局限。

1. 集合的大小。N3 只能判断一个集合的测度是否为零。
2. 其他空间，例如球面，或抛硬币结果构成的空间。
3. 其他测度，例如计数测度，或递增函数的测度$dF$。
4. 一般理论：适用于任意测度的极限定理、富比尼定理和微分理论。

本章其余部分探讨$\mathbb{R}$上最自然的大小概念应该是什么，并发现它无法对所有集合都有定义。

::: check chk:riem-n3
1. 用总长度小于 $\frac1{100}$ 的开区间覆盖集合 $\{1, \frac12, \frac13, \dots\}$。
2. $[0, 1]$中具有有限小数展开的数所构成的集合，测度是否为零？
3. Thomae函数在无理数处是$0$。它在$[0, 1]$上的黎曼积分是多少，为什么？
:::
