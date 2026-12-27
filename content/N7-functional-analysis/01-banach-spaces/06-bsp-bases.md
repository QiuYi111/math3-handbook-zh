---
title: 可分性与基
---

一个度量空间若具有可数稠密子集（@def:mtop-separable），则称为可分的。本书中大多数空间都是可分的，此时一个可数的简单元素族可以近似每一个元素。

- $\ell^p$对$p < \infty$成立，$c_0$也成立。给定$x$和$\varepsilon > 0$，取$N$，使其尾部满足$\sum_{k > N} |x_k|^p < \varepsilon^p$，或者对$c_0$中的$k > N$满足$|x_k| < \varepsilon$。然后把$x_1, \dots, x_N$换成附近的有理数。因此，$c_{00}$中有理数项序列是稠密的。
- $C[0, 1]$，其中具有有理系数的多项式是稠密的（@cor:sw-separable）。
- $L^p(\mathbb{R}^n)$对$p < \infty$成立。阶梯函数是稠密的（@thm:lsp-dense），并且每个阶梯函数都接近一个阶梯函数：后者在角点坐标为有理数的盒子上取有理值。

## 一个不可分的空间

N3 证明了$\ell^\infty$不可分（@thm:mtop-linf-not-separable）。两个不同的 0-1 序列之间的距离为$1$，而这样的序列有不可数多个。@fig:bsp-nonseparable画出了其中八个，用它们的前三项表示。

::: figure fig:bsp-nonseparable {fig=n7-bsp-nonseparable width=0.45}
立方体$[0, 1]^3$有八个顶点，顶点用三位数字$0$或$1$标注。[corner / A corner gives] 一个顶点给出一个 0-1 序列的前三项。任意两个顶点在最大范数下的距离都是$1$，沿棱边和沿从$000$到$111$的虚线对角线都如此。
:::

::: proposition prop:bsp-ellinfty-nonseparable (两个不可分的空间)
$\ell^\infty$和$L^\infty[0, 1]$这两个空间不是可分的。
:::

::: proof
$\ell^\infty$的情况是@thm:mtop-linf-not-separable。在$L^\infty[0, 1]$中，取函数$f_t = \mathbf{1}_{[0, t]}$作为$0 < t \le 1$。对于$s < t$，在正测度区间$(s, t]$上，$|f_t - f_s| = 1$，因此$\lVert f_t - f_s \rVert_\infty = 1$。所以以$f_t$为中心、半径为$\frac12$的开球彼此不相交。一个稠密集在这些不可数多个开球中各有一个点，因此它不是可数集。
:::

::: lean prop:bsp-ellinfty-nonseparable
:::

## Schauder 基

::: definition def:bsp-schauder-basis (Schauder 基)
巴拿赫空间$X$中的序列$(e_n)_{n \ge 1}$称为**Schauder基**（绍德尔基），如果每个$x \in X$都有且仅有一个展开$x = \sum_{n = 1}^\infty a_n e_n$，其中$a_n$是实数，且级数按范数收敛。
:::

::: lean def:bsp-schauder-basis
:::

项的顺序很重要，因为级数不一定绝对收敛。单位向量$e_n$是$\ell^p$的 Schauder 基，其中$p < \infty$，它也是$c_0$的 Schauder 基。部分和$\sum_{n \le N} x_n e_n$与$x$之差是$x$的尾部，而尾部趋于$0$。系数是唯一的，因为按范数收敛的和$\sum a_n e_n$的第$k$项是$a_k$。在$\ell^\infty$中，单位向量不是一组基：它们的任何有限线性组合到$\mathbf{1} = (1, 1, \ldots)$的距离都至少为$1$。

空间$c$具有Schauder基$\mathbf{1}, e_1, e_2, \ldots$（@exr:bsp-basis-c）。

## Faber-Schauder 系统

$C[0, 1]$的一组基由帽子函数构成。对$j \ge 0$和$0 \le k < 2^j$，第$j$层、第$k$个位置的帽子函数$h_{j,k}$是这样一个函数：在$[k 2^{-j}, (k + 1) 2^{-j}]$外取值为$0$，在该区间中点取值为$1$，并在每个半区间上线性。**Faber-Schauder 系统**是序列
$$ 1, \; x, \; h_{0,0}, \; h_{1,0}, \; h_{1,1}, \; h_{2,0}, \dots, h_{2,3}, \; h_{3,0}, \dots $$
每一层按顺序排列，层内按位置排列。图@fig:bsp-faber-schauder展示了它的前七个帽子函数。

::: figure fig:bsp-faber-schauder {fig=n7-bsp-faber-schauder width=0.95}
Faber-Schauder 系统中第$0$、$1$和$2$层的帽子函数：在$[0, 1]$上有 1 个，在两个半区间上各有 1 个，在四个四分之一区间上各有 1 个。每个帽子函数在其区间中点处的高度为$1$。
:::

函数$f \in C[0, 1]$的系数来自它在二进点$m/2^n$处的值。设$L_n f$是经过点$(m/2^n, f(m/2^n))$（其中$m = 0, \dots, 2^n$）的折线，即$f$在$n$层的插值。则$L_0 f = f(0) + (f(1) - f(0)) x$。差$L_{j+1} f - L_j f$是一条在点$m/2^j$处为零的折线，因此是第$j$层若干帽子函数之和。它在某个帽子函数中点处的值给出该帽子函数的系数
$$ a_{j,k} = f\big((2k + 1) 2^{-j-1}\big) - \tfrac12 \big( f(k 2^{-j}) + f((k + 1) 2^{-j}) \big) , $$
和 $L_n f = f(0) + (f(1) - f(0)) x + \sum_{j < n} \sum_k a_{j,k} h_{j,k}$。

::: example ex:bsp-faber-square (抛物线)
对于$f(x) = x^2$和在$[l, r]$上满足$r - l = 2^{-j}$的帽子函数，其系数为$\big(\frac{l + r}{2}\big)^2 - \frac{l^2 + r^2}{2} = -\frac{(r - l)^2}{4} = -4^{-j-1}$。在宽度为$2^{-n}$的单元$[l, r]$上，$L_n f(x) - f(x) = (x - l)(r - x)$，因此$\lVert L_n f - f \rVert_\infty = 4^{-n-1}$。每增加一层，误差就除以$4$。图@fig:bsp-interpolants展示了$L_1 f$、$L_2 f$和间隙。
:::

::: figure fig:bsp-interpolants {fig=n7-bsp-interpolants width=0.95}
左：$f(x) = x^2$及其折线$L_1 f$和$L_2 f$，它们在二进点处与$f$一致。右：$n = 1, \dots, 4$的间隙$L_n f - f$。每条曲线的拱形数量是上一行的两倍，高度是上一行的四分之一：$\frac1{16}$、$\frac1{64}$、$\frac1{256}$和$\frac1{1024}$。
:::

::: theorem thm:bsp-faber-schauder (Faber-Schauder 基)
Faber-Schauder 系统是$C[0, 1]$的 Schauder 基。$f$的系数是$f(0)$、$f(1) - f(0)$和数$a_{j,k}$。
:::

::: proof
1. $f$的级数中，含至少一个帽子函数的部分和止于某个帽子函数$h_{n,k}$。它等于$L_n f$加上帽子函数$h_{n,0}, \dots, h_{n,k}$及其系数之和，所以它是经过$f$在$[0, (k + 1) 2^{-n}]$中二进点$m 2^{-n-1}$处以及$[0, 1]$其余部分二进点$m 2^{-n}$处的点的折线。相邻点之间的距离至多为$2^{-n}$。
2. 设$g$是经过$f$中各点的折线，节点间距至多为$\eta$。在段$[u, v]$上，值$g(x)$介于$f(u)$和$f(v)$之间，因此$|g(x) - f(x)| \le \max(|f(u) - f(x)|, |f(v) - f(x)|)$。由一致连续性，当$\eta$时，它对$x$一致地趋于$0$。步长为 1 时，部分和在$C[0, 1]$中收敛到$f$。
3. 为了证明唯一性，设级数 $b_0 + b_1 x + \sum b_{j,k} h_{j,k}$ 按这组函数的排列顺序一致收敛到 $0$。所有帽函数在 $0$ 和 $1$ 处都为零，所以 $b_0 = 0$ 且 $b_0 + b_1 = 0$。在帽函数 $h_{j,k}$ 的中点 $t = (2k + 1) 2^{-j-1}$ 处，排在它后面的帽函数也全都为零。具体来说，若 $k' > k$，则帽函数 $h_{j,k'}$ 在区间 $[k' 2^{-j}, (k' + 1) 2^{-j}]$ 外等于 $0$，而这个区间不含 $t$。对于层数 $j' > j$ 的帽函数，它在 $t$ 处的值是 $0$，因为 $t$ 是 $2^{-j'}$ 的整数倍。所以级数在 $t$ 处的值就是 $b_{j,k}$ 加上排在它前面的各项。按排列顺序归纳下去，每个系数都等于 $0$。将这个结论用于 $f$ 的两个展开式之差，就得到了唯一性。
:::

::: lean thm:bsp-faber-schauder
:::

该算法由$f(m/2^n)$处的$2^n + 1$个值计算层数低于$n$的系数。

::: algorithm alg:bsp-faber (Faber-Schauder 系数)
1. 给定$[0, 1]$上的$f$，以及层$n$
2. 设$a_0 = f(0)$和$a_1 = f(1) - f(0)$
3. 对于$j = 0, \dots, n - 1$
4. | 让 $w = 2^{-j}$
5. | 对于 $k = 0, \dots, 2^j - 1$
6. | | 设 $a_{j,k} = f(kw + w/2) - \frac12 (f(kw) + f(kw + w))$
7. 返回 $a_0$、$a_1$ 和 $a_{j,k}$
:::

```go file=examples/N7/normspace/normspace.go region=faber
a0, a1 = f(0), f(1)-f(0)
c = make([][]float64, n)
for j := 0; j < n; j++ {
    w := math.Ldexp(1, -j) // the width of a hat of level j
    c[j] = make([]float64, 1<<j)
    for k := range c[j] {
        l := float64(k) * w
        c[j][k] = f(l+w/2) - (f(l)+f(l+w))/2
    }
}
return a0, a1, c
```

这些测试检验：由这些系数组成的级数等于$L_n f$；$x^2$在第$j$层的每个系数都是$-4^{-j-1}$；并且$\lVert L_n x^2 - x^2 \rVert_\infty = 4^{-n-1}$。

## 基蕴含可分性

::: theorem thm:bsp-basis-separable (基使空间可分)
具有Schauder基的巴拿赫空间是可分的。
:::

::: proof
设$(e_n)$是$X$的一组 Schauder 基。由有理数$q_n$构成的有限和$\sum_{n \le N} q_n e_n$组成可数集$D$。给定$x = \sum a_n e_n$和$\varepsilon > 0$，取$N$满足$\lVert x - \sum_{n \le N} a_n e_n \rVert < \varepsilon/2$。再取有理数$q_n$，使其满足$n \le N$中的$|a_n - q_n| \, \lVert e_n \rVert < \varepsilon/(2N)$。由三角不等式得$\lVert x - \sum_{n \le N} q_n e_n \rVert < \varepsilon$，所以$D$是稠密的。
:::

::: lean thm:bsp-basis-separable
:::

所以$\ell^\infty$和$L^\infty[0, 1]$没有 Schauder 基。Banach 在其 1932 年的书中问：每个可分的 Banach 空间是否都有 Schauder 基[@banach1932]？Enflo 在 1973 年给出了否定的回答[@enflo1973]。他构造了一个可分 Banach 空间，它不具有下面这个较弱的性质。Banach 空间$X$如果对每个紧集$K \subseteq X$和每个$\varepsilon > 0$都满足以下条件，则称它具有**近似性质**：存在$X$上的有界算子$T$，其值域为有限维，且对每个$x \in K$都有$\lVert T x - x \rVert < \varepsilon$。具有 Schauder 基的空间具有近似性质。证明用第 5 章的开映射定理和一致有界原理对部分和映射进行估计；这里只陈述结论。

::: check chk:bsp-bases
1. 求$f(x) = |2x - 1|$的Faber-Schauder系数。
2. 证明：只有一个 1 的序列（即仅含有限个 1 的 0-1 序列）构成一个可数集。为什么这不与@prop:bsp-ellinfty-nonseparable矛盾？
3. $(e_1, e_1 + e_2, e_1 + e_2 + e_3, \ldots)$是$c_0$的Schauder基吗？
:::
