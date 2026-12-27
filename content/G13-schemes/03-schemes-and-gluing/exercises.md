---
title: 练习
---

::: exercise exr:schm-closed-points-p1 {level=1}
找出$\mathbb{P}^1$在$\mathbb{F}_2$上的所有闭点$x$，满足$[\kappa(x) : \mathbb{F}_2] \le 3$。有多少个态射$\operatorname{Spec}\mathbb{F}_8 \to \mathbb{P}^1_{\mathbb{F}_2}$？它们分别打到哪些点？
:::

::: exercise exr:schm-z9 {level=1}
列出$\mathbb{P}^1_{\mathbb{Z}}(\mathbb{Z}/9)$中的点。其中有多少个点约化到$\mathbb{F}_3$上的同一点？
:::

::: exercise exr:schm-disjoint {level=1}
设$X$和$Y$是概形。

1. 求不交并$X \sqcup Y$上的整体函数。
2. 证明：$X \sqcup Y$是仿射的，当且仅当$X$和$Y$都是仿射的。
:::

::: exercise exr:schm-axes {level=1}
对域$k$，求$\operatorname{Spec} k[x, y]/(xy)$的各个不可约分支的一般点以及这些点处的局部环。对$\operatorname{Spec}\mathbb{Z}[x]/(6x)$做同样的事。
:::

::: exercise exr:schm-sections-meet {level=2}
1. $\mathbb{P}^1_{\mathbb{Z}}$的截面$1$和$7$在哪里相交？
2. 证明：$\mathbb{P}^1_{\mathbb{Z}}$的截面不能同时避开$0$、$1$和$\infty$这三个截面。
3. 找出所有$t \in \mathbb{Q}$，使得在某个素数$p \ne 2$处，其截面与$0$、$1$和$\infty$都不相交。
:::

::: exercise exr:schm-open-noetherian {level=2}
证明：诺特概形的每个开子概形都是诺特的。给出一个拟紧概形，它有一个开子概形不是拟紧的。
:::

::: exercise exr:schm-quasi-compact {level=2}
证明：概形是拟紧的，当且仅当它是有限个仿射开集的并。由此推出：若$X$是拟紧概形且$f \in \Gamma(X, \mathcal{O}_X)$，则$X_f$是拟紧的。
:::

::: exercise exr:schm-local-maps {level=2}
1. 设$R$是局部环，$X$是概形。证明：态射$\operatorname{Spec} R \to X$与由一点$x \in X$和局部同态$\varphi : \mathcal{O}_{X,x} \to R$组成的对$(x, \varphi)$一一对应。
2. 设$X$是域$k$上有两个原点的直线。求一个态射$\operatorname{Spec}(k \times k) \to X$，其像不包含在任何仿射开集中。
:::

::: exercise exr:schm-noetherian-qs {level=2}
证明：每个局部诺特概形都是拟分离的。诺特概形的两个仿射开集的交总是仿射的吗？
:::

::: exercise exr:schm-two-origins-plane {level=3}
设$S$是某个域上关于$n \ge 2$个变量（或无穷多个变量$x_1, x_2, \dots$）的多项式环，设$o$是由所有变量生成的理想所对应的点。设$X$是把$\operatorname{Spec} S$的两个副本沿$\operatorname{Spec} S \setminus \{o\}$用恒等映射粘合而成的。

1. 证明：变量有限时，$X$是拟分离的。
2. 证明：变量无限时，$X$不是拟分离的。
3. 证明：两种情况下，对此$X$及所有$f$，@eq:schm-qcqs都是同构。因此，@lem:schm-qcqs中的条件是充分的，但不是必要的。
:::

::: exercise exr:schm-stalks {level=3}
1. 证明：概形是约化的，当且仅当其所有茎都是约化的。
2. 给出一个不是整概形的概形，且它的茎都只是域。
3. 设$X$是非空连通诺特概形，其所有茎都是整环。证明$X$是整概形。
:::

::: exercise exr:schm-no-qc {level=3}
设$k$是一个域。

1. 设$X = \bigsqcup_{n \ge 1} \operatorname{Spec} k[t]/(t^n)$，$f = (t, t, \dots)$。证明@lem:schm-qcqs的第1部分对$X$和$f$不成立。
2. 设 $X = \bigsqcup_{n \ge 1} \operatorname{Spec} k[t]$ 和 $f = (t, t, \dots)$。证明引理的第2部分不成立，而第1部分成立。
:::

::: exercise exr:schm-class-group {level=3}
设$B = \mathbb{Z}[\sqrt{-5}]$，$w = 1 + \sqrt{-5}$和$\bar{w} = 1 - \sqrt{-5}$，所以$w\bar{w} = 6$。

1. 证明：$D(2)$上的向量$(2, w)$和$D(3)$上的向量$(\bar{w}, 3)$给出一个态射$h : \operatorname{Spec} B \to \mathbb{P}^1_{\mathbb{Z}}$。
2. 证明：$h$不具有形如$[a]$的形式，其中$a \in B^2$是单模向量。利用理想$(2, w)$不是主理想这一事实（@prop:dede-class-z-sqrt-5）。
:::

::: exercise exr:schm-finite-not-affine {level=3}
设$R_1$和$R_2$是离散赋值环，具有相同的分式域$K$。沿开点$\operatorname{Spec} K$，用$K$上的恒等映射粘合$\operatorname{Spec} R_1$和$\operatorname{Spec} R_2$。所得概形$X$有三个点。证明：$X$是仿射的，当且仅当$R_1 \ne R_2$。提示：对$R_1 \ne R_2$，找出一个函数，它在一个闭点处取值为$0$，在另一个闭点处取值为$1$。
:::

::: exercise exr:schm-origins-automorphisms {level=3}
设$X$是域$k$上有两个原点的直线。证明：$X$的自同构中，函数拉回是$k$-线性的那些构成群$k^\times \times \mathbb{Z}/2$。
:::

::: exercise exr:schm-no-closed-point {level=4 source=schwede2005}
1. 证明：每一个非空准紧方案都有一个闭点。
2. 设$k$是域，$K = k(x_1, x_2, \dots)$，令$G$是只有有限个非零项的整数序列组成的群。按字典序排列$G$：若$\alpha$的第一个非零项为正，则$\alpha > 0$。构造一个赋值$v : K^\times \to G$，使得$v(x_i)$是第$i$个单位向量。
3. 设$V$为$v$的赋值环，$\mathfrak{m}$为其极大理想。证明方案$\operatorname{Spec} V \setminus \{\mathfrak{m}\}$非空且无闭点。
:::

::: exercise exr:schm-count {level=2 compute=true}
1. 用@alg:schm-points数出$\mathbb{P}^1$和$\mathbb{P}^2$对所有$m \le 100$在$\mathbb{Z}/m$上的点数，并与@prop:schm-counts比较。
2. 对哪个$m \le 100$，$\mathbb{P}^1$在$\mathbb{Z}/m$上的点数最多？
3. 求所有$m$，使得$\mathbb{P}^1$在$\mathbb{Z}/m$上恰好有$12$个点。为什么只需搜索到$m = 11$？
:::

::: exercise exr:schm-lean {level=2 lean=true}
设$U$是概形$X$的仿射开集，且作为集合有$U = X$。在Lean中证明$X$是仿射概形。
:::

::: lean exr:schm-lean
:::

## 讨论

1. 流形是由$\mathbb{R}^n$的开集粘合而成的，它的所有坐标图看起来都一样。对概形来说，什么代替了坐标图的维数？哪些关于坐标图的事实不再成立？
2. 概形的点、取值于域的点以及取值于所有环的点，是对“什么是点？”的三种回答。每种点在什么时候需要用到？
3. 为什么在@thm:schm-local-points中要求是局部环？讨论$v_{ij}$在重叠部分上测量了什么。

项目：将两条仿射直线在$\mathbb{Z}$上沿$D(t^2 - t)$和$D(u^2 - u)$尽可能多地用不同方式粘合。求出每种结果的整体函数，并判断哪些结果同构。
