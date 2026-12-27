---
title: 一个画廊
---

## 八种仿射方案

@fig:aff-gallery画出了八个谱，表格给出了它们的点。其中$R$是一个离散赋值环，其分式域为$K$，剩余域为$k_R$，例如$\mathbb{Z}_{(p)}$，而$k$是一个域。

::: figure fig:aff-gallery {fig=g13-aff-gallery width=0.95}
八个谱。实心点表示闭点，空心点表示非闭点。某点处的宽横线表示该点的茎中含有非零幂零元。在最后一幅图中，线条从一个点指向它的特化点：平面的通点、经过原点的无穷多条曲线中的三条，以及原点。
:::

| 环 | 点 | 剩余域 | 幂零函数 |
| --- | --- | --- | --- |
| $k$ | 一个 | $k$ | 只有 $0$ |
| $k[\varepsilon]$ | 一个 | $k$ | 所有的 $b\varepsilon$ |
| $R$ | 一个闭点，一个开点 | $k_R$ 和 $K$ | 只有 $0$ |
| $\mathbb{Z}$ | $(p)$ 和 $(0)$ | $\mathbb{F}_p$ 和 $\mathbb{Q}$ | 只有 $0$ |
| $\mathbb{Z}[i]$ | $(\pi)$ 和 $(0)$ | 有限域和 $\mathbb{Q}(i)$ | 只有 $0$ |
| $\mathbb{Z}/12$ | 两个，既开又闭 | $\mathbb{F}_2$ 和 $\mathbb{F}_3$ | $0$ 和 $6$ |
| $k[x] \times k$ | 一条直线和一个额外的点 | 直线上的点，以及 $k$ | 只有 $0$ |
| $k[x, y]_{(x, y)}$ | 原点、曲线、通点 | $k$、曲线的函数域、$k(x, y)$ | 只有 $0$ |

*一个离散赋值环。* 素理想是极大理想和$(0)$。开集是$\varnothing$、$\{\eta\}$和整个空间，对应的环是$0$、$K$和$R$。这个空间是一条光滑曲线的一小部分：一个点$s$和通点。

*整数与高斯整数。* 这两个环都是主理想整环，高斯素元$\pi$列于@thm:ufd-gaussian-primes中。非空开集至多排除有限个闭点。在$(p)$处，$\operatorname{Spec}\mathbb{Z}$的茎是$\mathbb{Z}_{(p)}$；在$(0)$处，是$\mathbb{Q}$。

*一个阿廷环。* 由@thm:rcrt-crt可知$\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$。谱是两个点，且每个点都是开集。它们对应的环是茎$\mathbb{Z}/4$和$\mathbb{Z}/3$（@prop:lclz-z12）。一般地，阿廷环是有限多个阿廷局部环的乘积（@thm:nart-structure）。因此其谱是有限集，带有离散拓扑，每个点都带有其局部环。

*一个乘积。* $k[x] \times k$中的元素$e = (1, 0)$是幂等元，因此该空间不连通（@prop:lrs-idempotents）。它是直线与点的不交并，正如你在@exr:aff-product中对任意两个环所证明的那样。对于无穷多个非空仿射方案，其不交并不是仿射的，因为它不是拟紧的。

*一个点附近的平面。* $A = k[x, y]_{(x, y)}$的素理想是$k[x, y]$中位于$(x, y)$内的素理想（@thm:lclz-prime-correspondence）。它们是$(0)$、满足$f$不可约且$f(0, 0) = 0$的素理想$(f)$，以及$(x, y)$。因此这个空间有一个闭点，每个非空闭集都包含它。经过原点的曲线在其中，但它们的其他闭点都不在其中。

## 一个不是仿射的开集

每个基本开集$D(f)$都是仿射方案。在$k$上的直线中，每个开集都是某个$D(f)$，因为所有理想都是主理想。现在设$U$为去掉原点的平面。它是$D(x)$与$D(y)$的并集，因为只有原点同时包含$x$和$y$（@fig:aff-punctured）。有理函数的极点沿着整条曲线分布，而一条曲线不能包含于原点。因此我们期望$U$上的所有函数都是多项式。

::: figure fig:aff-punctured {fig=g13-aff-punctured width=0.95}
平面去掉原点后可写成两个基本开集的并集。在$D(x)$上，函数的分母可能是$x$的幂；在$D(y)$上，是$y$的幂。并集上的函数同时属于两个环，因此它没有分母。
:::

::: proposition prop:aff-punctured (去心平面不是仿射的) {lean="none: the proof is long and is left to a later pass"}
设$k$为一个域，设$X = \operatorname{Spec} k[x, y]$，设$o$为点$(x, y)$，设$U = X \setminus \{o\}$配备层$\mathcal{O}_U = \mathcal{O}_X|_U$。

1. 这个限制$k[x, y] = \Gamma(X, \mathcal{O}_X) \to \Gamma(U, \mathcal{O}_U)$是同构。
2. $U$不是仿射方案。
:::

::: proof
包含$x$和$y$的素理想是极大理想$(x, y)$。因此闭集$\{o\}$是$V(x, y)$，且是$U = D(x) \cup D(y)$。

1. 由层条件，$U$上的一个函数就是一对函数：一个$D(x)$上的函数$g$和一个$D(y)$上的函数$h$，它们在$D(xy)$上的限制相同。$k[x, y]_{xy}$作为$k$上的模，有一组基，由满足$i, j \in \mathbb{Z}$的单项式$x^iy^j$组成。$k[x, y]_x$由满足$j \ge 0$的单项式张成，$k[x, y]_y$由满足$i \ge 0$的单项式张成。所以$g = h$在$k[x, y]_{xy}$中，属于由满足$i \ge 0$和$j \ge 0$的单项式张成的空间，而这个空间就是$k[x, y]$。因此，$U$上的每个函数都是某个多项式的限制。两个限制相同的多项式，在包含$k[x, y]$的$k[x, y]_{xy}$中相等，所以它们相等。

2. 假设$U$是一个仿射方案。包含映射$j : U \to X$是仿射方案之间的态射，在全局函数上它是第1部分中的限制，是一个同构。由@cor:aff-duality$j$是同构，因而对点构成双射。但$o$不在$U$中。这是矛盾。
:::

$U$的函数环是整个平面的环，$\operatorname{Spec}$这个元素把原点加回来：@cor:aff-canonical-map的典范映射$u_U$是包含映射$U \to X$。在G7中，同样的论证表明去心平面不是仿射簇（@prop:mrat-punctured）。在@exr:aff-punctured-ring中，你对任意环$A$做同样的事情。

在仿射方案上，没有公共零点的函数生成单位理想。在$U$中，函数$x$和$y$没有公共零点，但$1 = cx + dy$没有满足$c, d \in k[x, y]$的解。G14 通过上同调群来度量这种失败。

::: check chk:aff-gallery
1. 求$\operatorname{Spec}\mathbb{Z}/30$和$\operatorname{Spec} k[x]/(x^2(x - 1))$的点以及开集。非零幂零函数出现在何处？
2. 证明$\operatorname{Spec} k[x, y]$去掉闭集$V(xy)$后是仿射的，并求其环。
3. 如果你将@prop:aff-punctured中的部分对直线（即$D(x) \subseteq \operatorname{Spec} k[x]$）重复进行，会得到哪个环？
4. $D(2)$与$D(3)$的并集在$\operatorname{Spec}\mathbb{Z}[x]$中是否是一个仿射概形？
:::
