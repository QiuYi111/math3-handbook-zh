---
title: 函数的值
---

## 函数可逆的地方

本节中，$f$ 和 $g$ 是局部环空间 $X$ 上的函数，$\varphi$ 是空间之间的态射。剩余域 $\kappa(x)$ 可以随点而不同，所以 $f$ 不是映射到某一个域的映射。但 $f(x) = 0$ 在每个点上是否有意义，这个问题仍然成立。

::: proposition prop:lrs-invertible (函数可逆的集合)
设$X$为局部环空间，且$f \in \Gamma(X, \mathcal{O}_X)$。定义$X_f = \{ x \in X : f(x) \ne 0 \}$。

1. $x \in X_f$ 恰好当芽 $f_x$ 是 $\mathcal{O}_{X,x}$ 的单位。
2. $X_f$ 是开集，且 $f|_{X_f}$ 是 $\mathcal{O}_X(X_f)$ 的单位。开集 $U$ 包含于 $X_f$，当且仅当 $f|_U$ 是 $\mathcal{O}_X(U)$ 的单位。
3. 对 $f, g \in \Gamma(X, \mathcal{O}_X)$，有 $X_{fg} = X_f \cap X_g$。
4. 对局部环空间的态射 $\varphi : Y \to X$，有 $\varphi^{-1}(X_f) = Y_{\varphi^\flat(f)}$。
:::

::: proof
1. 在局部环中，最大理想外的元素都是单位。
2. 设 $x \in X_f$。存在开集 $W$ 包含 $x$，以及 $g \in \mathcal{O}_X(W)$，使得 $f_x g_x = 1$；并且把 $W$ 缩小后，在 $W$ 上有 $f|_W \, g = 1$。于是对一切 $y \in W$，$f_y$ 是单位，故 $W \subseteq X_f$，而 $X_f$ 是开集。$f$ 在开集上的逆是唯一的。因此这些集合上的逆 $W$ 粘合成 $f$ 在 $X_f$ 上的逆。若 $U \subseteq X_f$，则限制到 $U$ 是单位。若 $f|_U$ 是单位，则它的所有芽都是单位，且 $U \subseteq X_f$。
3. 一个乘积在$\kappa(x)$中非零，当且仅当两个因数都非零。
4. 由@prop:lrs-vanish可知，$f(\varphi(y)) \ne 0$当且仅当$\varphi^\flat(f)(y) \ne 0$。
:::

::: lean prop:lrs-invertible
:::

没有零点的函数是可逆的。

若$f(x) \ne 0$则$f_x \ne 0$，故$X_f \subseteq \operatorname{supp} f$。两个集合可能不同。对于定义在$\mathbb{R}$上的函数$\max(0, x)$，集合$X_f$是开半直线$x > 0$，支撑集为闭半直线$x \ge 0$。比较@fig:lrs-value中的两个函数。

::: figure fig:lrs-value {fig=g13-lrs-value width=0.95}
左图：连续函数$f$在一条直线上有三个零点，图中还标出它在两个点处的取值，以及使$1/f$存在的开集$X_f$。空心点不在$X_f$中。右图：双重数上的函数$\varepsilon$。它的值是$0$，所以$X_\varepsilon$是空集，但它的支集就是这个点。箭头表示导数，而函数值看不出导数。
:::

::: example ex:lrs-values (不同域中的值)
1. *两个具有不同域的点的情形。* 取 $X = \{s, \eta\}$，配以 $R = \mathbb{Z}_{(3)}$ 和 $K = \mathbb{Q}$。函数 $5/2$ 在 $\eta$ 处的值为 $5/2 \in \mathbb{Q}$，在 $s$ 处的值为 $1 \in \mathbb{F}_3$，因为 $5 = 2$ 在 $\mathbb{F}_3$ 中成立。函数 $f = 6$ 在 $\eta$ 处的值为 $6 \ne 0$，在 $s$ 处的值为 $0$。所以 $X_f = \{\eta\}$，且逆 $1/6$ 是 $\{\eta\}$ 上的函数。
2. *幂零函数。* 若对某个 $n$ 有 $f^n = 0$，则对每个域 $\kappa(x)$，有 $f(x)^n = 0$，所以 $f$ 的所有值都是 $0$，且 $X_f = \varnothing$。
3. *所有值都是 $0$ 却不幂零的函数。* 在带环 $\mathbb{Z}_{(3)}$ 的单点空间中，函数 $3$ 的值为 $0$，且它的任何次幂都不是 $0$。对于仿射概形，第二章证明：所有值都是 $0$ 的函数恰好就是幂零函数。
:::

## 幂等元与连通空间

有两个点的有限集具有环$k \times k$，其幂等元为$e = (1, 0)$，它有$e^2 = e$。它在一片开集上是$1$，在另一片开集上是$0$。在局部环空间中，每一个幂等元都具有这种形式。

::: proposition prop:lrs-idempotents (幂等元是开集也是闭集) {lean="none: the proof is long and is left to a later pass"}
设$X$为局部环空间。映射$e \mapsto X_e$将$\Gamma(X, \mathcal{O}_X)$中的幂等元一一对应到$X$中既是开集又是闭集的子集。逆映射将$U$送至在$U$上为$1$、在$X \setminus U$上为$0$的函数。

所以$X$是连通且非空，当且仅当$\Gamma(X, \mathcal{O}_X)$恰好有两个幂等元$0$和$1$，满足$0 \ne 1$。
:::

::: proof
*局部环的幂等元。* 设$A$为局部环，$e \in A$满足$e^2 = e$。则$e(1 - e) = 0$。和$e + (1 - e) = 1$是单位，因此$e$与$1 - e$并非同时属于$\mathfrak{m}_A$。若$e$是单位，则$1 - e = 0$。若$1 - e$是单位，则$e = 0$。所以$0$与$1$是$A$中唯一的幂等元，且它们互不相同。

*从 $e$ 到开闭集。* 设 $e \in \Gamma(X, \mathcal{O}_X)$ 是幂等元。每个芽 $e_x$ 都是局部环中的幂等元，所以它是 $0$ 或 $1$。因此有 $X_e = \{ x : e_x = 1 \}$ 和 $X_{1 - e} = \{ x : e_x = 0 \}$。这两个集合不相交，并集是 $X$，且由 @prop:lrs-invertible 可知两者都是开集。所以 $X_e$ 是开闭集。$e$ 在 $X_e$ 上的所有芽都是 $1$，所以在那里 $e = 1$；同样地，在补集上 $e = 0$。因此 $X_e$ 决定了 $e$。

*从开闭集到 $e$。* 若 $U$ 是开闭集，则 $U$ 和 $X \setminus U$ 是 $X$ 的开覆盖，且交集为空。因此恰有一个函数 $e$，在 $U$ 上为 $1$，在 $X \setminus U$ 上为 $0$。它是幂等的，且 $X_e = U$，因为在每个茎中 $1 \ne 0$。

*连通空间。* 幂等元 $0$ 和 $1$ 对应于 $\varnothing$ 和 $X$。一个空间连通，当且仅当它是仅有的开闭子集（@prop:tcon-clopen）；而这些子集互不相同，当且仅当 $X$ 非空。
:::

::: example ex:lrs-idempotents (抛物线再次出现)
我们来看 @ex:lrs-parabola 中的环。

1. 在$k[x]/(x^2 - 1)$中（其中$1 + 1 \ne 0$），$(1 + x)/2$所在的类是幂等元，因为它的平方是$(1 + 2x + x^2)/4 = (2 + 2x)/4$。它在$x = 1$处的取值是$1$，在$x = -1$处的取值是$0$。
2. 环 $k[\varepsilon]$ 是局部环，所以它只有幂等元 $0$ 和 $1$。
3. 环 $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$ 是域，所以它是单点环，其中 $\kappa(x) = \mathbb{C}$。域有两个幂等元 $0$ 和 $1$。
:::

在 @prop:lrs-idempotents 中需要用到局部环：带环 $k \times k$ 的单点带环空间是连通的，而它的环有四个幂等元。

::: check chk:lrs-values
1. 在$X = \{s, \eta\}$上，以$R = \mathbb{Z}_{(5)}$和$K = \mathbb{Q}$为条件，求出$f = 7/4$和$g = 10$在两个点处的值，以及集合$X_f$和$X_g$。
2. 设 $X$ 是只有一个点的局部环空间。哪些子集 $X_f$ 可以出现，又分别对哪些 $f$ 出现？
3. 对 $X = \mathbb{R} \setminus \{0, 1\}$，$\Gamma(X, \mathcal{C}_X)$ 有多少个幂等元？
4. 为什么对幂等元 $e$ 有 $\operatorname{supp} e = X_e$？
:::
