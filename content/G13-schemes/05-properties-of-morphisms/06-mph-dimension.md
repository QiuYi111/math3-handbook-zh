---
title: 维度
---

## 闭集链

平面上有这样的链：点、曲线、平面。其步数为$2$。这在任意拓扑空间中都是如此。

::: definition def:mph-dimension (维度与余维数)
设$X$为概形。概形$X$的**维数**是满足存在$X$中不可约闭子集链$Z_0 \subsetneq Z_1 \subsetneq \dots \subsetneq Z_n$的整数$n$的上确界$\dim X$。我们约定$\dim\varnothing = -\infty$。

设$Z \subseteq X$为不可约闭子集。闭子集$Z$在$X$中的**余维数**是满足以下条件的整数$n$的上确界$\operatorname{codim}(Z, X)$：存在一条以$Z_0 = Z$为起点的链。
:::

::: lean def:mph-dimension
:::

::: proposition prop:mph-dimension-local (维数与局部环) {lean="none: the proof is long and is left to a later pass"}
设$X$为概形。

1. $\dim\operatorname{Spec} A = \dim A$，环的克鲁尔维数。
2. 如果$X = \bigcup_i U_i$是开覆盖，则$\dim X = \sup_i \dim U_i$。
3. 设$Z = \overline{\{x\}}$。则$\operatorname{codim}(Z, X) = \dim\mathcal{O}_{X,x}$。因此$\dim X = \sup_{x \in X}\dim\mathcal{O}_{X,x}$。
:::

::: proof
1. $\operatorname{Spec} A$的不可约闭子集是集合$V(\mathfrak{p})$（@thm:prsp-irreducible），而较大的素理想给出较小的集合。
2. 设$U$是$X$中的开集。映射$Z \mapsto Z \cap U$是$X$中与$U$相交的不可约闭子集到$U$的不可约闭子集的双射。逆映射取闭包。因此$\dim U \le \dim X$。若$Z_0 \subsetneq \dots \subsetneq Z_n$是$X$中的链，则存在某个$U_i$与$Z_0$相交，所有这些$Z_j \cap U_i$构成$U_i$中的链。
3. 由同一个双射，我们可以把$X$替换为包含$x$的仿射开集$\operatorname{Spec} A$。这时$x$是素理想$\mathfrak{p}$，上述位于$V(\mathfrak{p})$中的链就是终止于$\mathfrak{p}$的素理想链。它们的上确界是$\operatorname{ht}\mathfrak{p} = \dim A_{\mathfrak{p}}$（@prop:lclz-height）。$X$的维数是所有这些$Z_0$的上确界。
:::

所以 $\dim\operatorname{Spec}\mathbb{Z} = 1$ 和 $\dim\mathbb{A}^1_{\mathbb{Z}} = 2$（@prop:prsp-dim-zx）。幂零函数不改变维度：$\dim\operatorname{Spec} k[\varepsilon] = 0$。如果 $X \to Y$ 是有限且满射的，则 $\dim X = \dim Y$ 由 @cor:intx-dimension 得出。

::: pitfall pit:mph-dense-open (一个稠密的开集可以具有更小的维数。)
概形$\operatorname{Spec}\mathbb{Z}_{(p)}$的维数为$1$。它的一般点是维数为$0$的稠密开子集。下面的命题表明，对域上有限型概形不会发生这种情况。
:::

## 有限型场上的方案

::: proposition prop:mph-dimension (域上的维数) {lean="none: the proof is long and is left to a later pass"}
设$X$是定义在域$k$上的有限型不可约概形，并设$K$是$X_{\mathrm{red}}$的函数域。

1. 对于每个非空开集 $U$，我们有 $\dim U = \dim X = \operatorname{trdeg}_k K$。特别地，$\dim X$是有限的。
2. 每个点 $x \in X$
$$ \dim\mathcal{O}_{X,x} + \operatorname{trdeg}_k\kappa(x) = \dim X . $$ {#eq:mph-dimension}
特别地，对闭点$x$有$\dim\mathcal{O}_{X,x} = \dim X$。
3. 对每个不可约闭子集$Z$，我们有$\dim Z + \operatorname{codim}(Z, X) = \dim X$。
:::

::: proof
所有数字都只取决于空间或环模去幂零元后的结构，所以设$X$是约化概形。则$X$是整概形。

1. 设$U = \operatorname{Spec} A$为非空仿射开集。则$A$是仿射整环，其分式域为$K$（@prop:schm-function-field），且由@thm:nlst-dimension得$\dim A = \operatorname{trdeg}_k K$。所有非空仿射开集维数相同。现在使用@prop:mph-dimension-local的第2部分。
2. 设$x$为仿射开集$U$中过点$x$的$A$的素理想$\mathfrak{p}$。由@prop:nlst-catenary，我们有$\operatorname{ht}\mathfrak{p} + \dim A/\mathfrak{p} = \dim A$。这里$\operatorname{ht}\mathfrak{p} = \dim\mathcal{O}_{X,x}$，而$\dim A/\mathfrak{p}$是$A/\mathfrak{p}$的分式域$\kappa(x)$的超越次数。对于闭点，由@prop:mph-closed-points得$0$。
3. 设$x$为$Z$的通用点。具有约化结构的$Z$是一个函数域为$\kappa(x)$的整性方案。因此，由@prop:mph-dimension-local的第一部分及第三部分可知$\dim Z = \operatorname{trdeg}_k\kappa(x)$，其余部分由此得出。
:::

域$k$上有限型的一般概形$X$是诺特概形，所以它是有限个不可约分支$X_1, \dots, X_r$的并（@thm:prsp-components）。它的维数是其中最大的$\dim X_i$。对点$x$，我们记
$$ \dim_x X = \max\{ \dim X_i : x \in X_i \} . $$ {#eq:mph-local-dimension}
对于$\mathbb{A}^3_k$中的$x$轴、$y$轴和平面$z = 1$的并，这个数在原点处为$1$，在该平面上为$2$。由@eq:mph-dimension，我们有
$$ \dim_x X = \dim\mathcal{O}_{X,x} + \operatorname{trdeg}_k\kappa(x) , $$ {#eq:mph-dimension-at-point}
因为$\dim\mathcal{O}_{X,x}$是满足$x \in X_i$的各个数$\dim\mathcal{O}_{X_i,x}$中最大的一个。

第2部分需要域。概形$\operatorname{Spec}\mathbb{Z}_{(p)}[x]$的维数为$2$，且有一个局部环维数为$1$的闭点（@exr:mph-dimension-closed-point）。

## 纤维的维数

对于向量空间之间的线性映射，所有非空纤维的维数相同。对于态射，这一性质仅在某个开集上成立。

::: example ex:mph-blow-up (平面在原点的吹胀)
设$\beta : X \to \mathbb{A}^2_k$为平面在原点的吹胀。它由两个平面粘合而成。第一个平面的坐标为$x, t$，映射为$(x, t) \mapsto (x, xt)$，这是“开集”部分的映射。第二个平面的坐标为$s, y$，映射为$(s, y) \mapsto (sy, y)$。它们通过$s = 1/t$和$y = xt$沿$t \ne 0$和$s \ne 0$粘合。除原点外，任一点的纤维是一个点。原点上方的纤维是$t$直线与$s$直线的并，两者由$s = 1/t$粘合，因此它是$\mathbb{P}^1_k$。纤维的维数分别为$0$和$1$（@fig:mph-semicontinuity）。$X$中位于维数为$1$的纤维内的点构成闭集$\beta^{-1}(0)$。
:::

::: figure fig:mph-semicontinuity {fig=g13-mph-semicontinuity width=0.95}
平面在原点的吹胀。左图：曲面$X$与曲线$\beta^{-1}(0)$。经过原点的不同方向的直线被分开了。最上面和最下面的直线是同一条$X$直线。右图：平面，以及各点处纤维的维数：原点处为$1$，其余各点为$0$。
:::

::: theorem thm:mph-fibre-dimension (纤维的维数) {lean="none: the proof is long and is left to a later pass"}
设$X$和$Y$是域$k$上的有限型概形，$f : X \to Y$是$k$-态射。对$x \in X$，记$X_{f(x)}$为经过$x$的纤维，它是$\kappa(f(x))$上的有限型概形。

1. 设$X$和$Y$是整概形，设$f(X)$在$Y$中稠密，并设$e = \dim X - \dim Y$。那么对所有$x \in X$有$\dim_x X_{f(x)} \ge e$。存在非空开集$V \subseteq Y$，使得对所有$x \in f^{-1}(V)$有$\dim_x X_{f(x)} = e$。
2. 对所有的$X$、$Y$和$n$，集合$\{ x \in X : \dim_x X_{f(x)} \ge n \}$是$X$中的闭集。
:::

::: proof
1. *下界。* 设$x \in X$和$y = f(x)$。$X_y$在$x$处的局部环是$\mathcal{O}_{X,x}/\mathfrak{m}_y\mathcal{O}_{X,x}$。因此由@prop:kpit-fibre-dimension可得
$$ \dim\mathcal{O}_{X_y,x} \ge \dim\mathcal{O}_{X,x} - \dim\mathcal{O}_{Y,y} . $$ {#eq:mph-fibre-bound}
由@eq:mph-dimension可知，右边为$\dim X - \operatorname{trdeg}_k\kappa(x) - \dim Y + \operatorname{trdeg}_k\kappa(y)$。在塔结构$k \subseteq \kappa(y) \subseteq \kappa(x)$中，超越度数相加。因此右边为$e - \operatorname{trdeg}_{\kappa(y)}\kappa(x)$。现在对方案$X_y$在$\kappa(y)$上应用@eq:mph-dimension-at-point得$\dim_x X_y \ge e$。

   *开集上的上界。* 我们可以把$Y$换成非空仿射开集$\operatorname{Spec} A$。用有限多个非空仿射开集$U_i = \operatorname{Spec} B_i$覆盖$X$。因为$f(U_i)$稠密，$A \to B_i$是单射。由@lem:mph-generic-structure，存在非零元$a_i \in A$及代数无关元，使得$(B_i)_{a_i}$是$A_{a_i}[t_1, \dots, t_{e_i}]$上的有限模。域$B_i$的分式域是$K(X)$。所以$e_i$是$K(X)$在$K(Y)$上的超越次数，它等于$\dim X - \dim Y = e$。设$a$是各$a_i$的乘积，并令$y \in V = D(a)$。纤维$(U_i)_y$的环是$\kappa(y)[t_1, \dots, t_e]$的某个商上的有限模，所以由@cor:intx-dimension，它的维数至多为$e$。集合$(U_i)_y$覆盖$X_y$。所以对所有$x$在$y$上，有$\dim_x X_y \le \dim X_y \le e$。

2. 设$F_n(X/Y)$为定理中的集合。我们对$\dim Y$进行归纳，对所有$X$和$n$成立。对于$Y = \varnothing$，无需证明。数$\dim_x X_{f(x)}$仅依赖于空间，因此我们可以取简化结构。

   *不可约方案已足够。* 设 $X_1, \dots, X_r$ 为 $X$ 的不可约分量。纤维 $X_y$ 是闭子集 $(X_i)_y$ 的并。因此 $\dim_x X_y$ 是所有数 $\dim_x (X_i)_y$ 中满足 $x \in X_i$ 的最大值。故 $F_n(X/Y)$ 是 $F_n(X_i/Y)$ 的并，我们可以假设 $X$ 是不可约的。设 $Y'$ 为 $f(X)$ 的闭包，带有约化结构。则 $f$ 可以通过 $Y'$，且纤维保持不变。因此我们可以假设 $Y$ 是不可约的，且 $f(X)$ 是稠密的。

   *步骤。* 如果 $n \le e$，则由第1部分得 $F_n(X/Y) = X$。如果 $n > e$，取 $V$ 如第1部分所述。$F_n(X/Y)$的所有点都覆盖 $Y'' = Y \setminus V$。因此 $F_n(X/Y) = F_n(f^{-1}(Y'')/Y'')$。由 @prop:mph-dimension 的第3部分得 $\dim Y'' < \dim Y$。由归纳法可知该集合在 $f^{-1}(Y'')$ 中闭，而 $X$ 中也闭。
:::

我们说函数$x \mapsto \dim_x X_{f(x)}$是*上半连续*的：它可以在闭集上跃升。对于代数闭域上的簇，这成立@cor:vdim-semicontinuous。第2部分对每一个局部有限型的态射成立，无需假设域，也无需$Y$的有限性@grothendieck1966，定理13.1.3。我们不证明这一一般形式。第1部分需要域的条件：泛点$\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}_{(p)}$的包含映射是有限型的，且具有$e = -1$，其纤维的维数为$0$。

::: pitfall pit:mph-semicontinuity-target (跃迁发生在源端，而不是目标端。)
该定理涉及$X$的一个闭集。点集$y \in Y$满足$\dim X_y \ge n$的集合未必是闭集。令$X$为$D(t) \times_k \mathbb{A}^1_k$与一个点的不相交并集，其投影到$t$轴上将额外点映射至$0$。当$t \ne 0$时，纤维是一条直线；当$t = 0$时，纤维是一个点。若$f$是闭映射，则该集合是闭集，因为它是$F_n(X/Y)$的像。
:::

::: check chk:mph-dimension
1. 求$\operatorname{Spec}\mathbb{Z}[x, y]/(xy - 5)$的维数及其在$\operatorname{Spec}\mathbb{Z}$上的纤维的维数。
2. 设$X = \mathbb{A}^3_k$和$Z$为该直线上的两点。求$\operatorname{codim}(Z, X)$，并给出一条链来表示它。
3. 求$(x, y, z) \mapsto (xz, yz)$的所有纤维的维数。在使纤维维数在$(x, y, z)$处至少为$2$的位置在哪里？
4. 设$X$和$Y$是定义在$k$上的有限型方案，$f : X \to Y$是$k$-满射。证明$\dim X \ge \dim Y$。
:::
