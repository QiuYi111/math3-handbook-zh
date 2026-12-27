---
title: 光滑且规则
---

## 正则概形

代数闭域上的簇在某点光滑，当且仅当它的切空间具有正确的维数（@def:tspc-smooth）。对于概形，有两种方式表述这一点。其中一种不涉及基。

::: definition def:smo-regular (正则概形)
一个局部诺特概形$X$在点$x$处是*正则的*，如果$\mathcal{O}_{X,x}$是正则局部环（@def:rlr-regular-local）。如果它在每一点处都是正则的，就称它为**正则概形**。
:::

::: lean def:smo-regular
:::

因此，$\operatorname{Spec} A$是正则的，当且仅当$A$是正则环（@def:rlr-regular-ring）。根据塞尔的一个定理，对诺特概形来说只需检查闭点就够了。A7陈述了这一定理但未给出证明（@sec:rlr-regular-rings），本书也不使用它。

概形$\operatorname{Spec}\mathbb{Z}$、$\mathbb{A}^n_{\mathbb{Z}}$和$\mathbb{A}^n_k$都是正则的（@prop:rlr-polynomial）。正则性是概形$X$的一个性质；光滑性则是态射$X \to S$的一个性质。在域上可以比较二者，即看数$\operatorname{rk}_x\Omega_{X/k} = \dim_{\kappa(x)}\Omega_{X/k} \otimes \kappa(x)$。

::: theorem thm:smo-regular (在域上，光滑与正则) {lean="none: the proof is long and is left to a later pass"}
设$X$是域$k$上局部有限型的概形，并设$x \in X$。

1. 则
$$ \dim\mathcal{O}_{X,x} + \operatorname{trdeg}_k\kappa(x) \le \operatorname{rk}_x\Omega_{X/k} . $$ {#eq:smo-jacobian-criterion}
等号成立当且仅当$X$在$k$上于$x$处光滑。此时两边都等于$x$处的相对维数。
2. 若$X$在$k$上于$x$处光滑，则$X$在$x$处正则。
3. 若$k$是完美域且$X$在$x$处正则，则$X$在$k$上于$x$处光滑。
:::

::: proof
我们可以取$X = \operatorname{Spec} P/J$，其中$P = k[x_1, \dots, x_n]$。设$\mathfrak{q} \supseteq J$是$x$在$P$中的素理想，并设$R = P_{\mathfrak{q}}$，其极大理想为$\mathfrak{m}$，剩余域为$\kappa = \kappa(x)$。环$R$是正则的（@prop:rlr-polynomial），其维数为$n - \operatorname{trdeg}_k\kappa$（@prop:mph-dimension）。对$f \in \mathfrak{m}$，设$D(f) \in \kappa^n$为$\partial f/\partial x_i$在$x$处的取值所构成的向量。由乘积法则可知，$D$在$\mathfrak{m}^2$上为$0$，且$D : \mathfrak{m}/\mathfrak{m}^2 \to \kappa^n$是$\kappa$-线性的。

*第一部分.* 设$\rho$为所有$D(f)$（其中$f \in J$）张成空间的维数。由@prop:smo-jacobian得$\operatorname{rk}_x\Omega_{X/k} = n - \rho$任意选取$f_1, \dots, f_\rho \in J$，使向量$D(f_i)$线性无关。那么$f_i$在$\mathfrak{m}/\mathfrak{m}^2$中的像也线性无关。由@prop:rlr-quotient知，环$R' = R/(f_1, \dots, f_\rho)$是维数为$n - \operatorname{trdeg}_k\kappa - \rho$的正则环。环$\mathcal{O}_{X,x} = R/JR$是$R'$的商环。这就证明了不等式。

假定等号成立。环 $R'$ 是整环（@thm:rlr-domain），而有限维局部整环的真商环维数更小。所以 $\mathcal{O}_{X,x} = R'$，即 $JR = (f_1, \dots, f_\rho)R$。由于 $J$ 是有限生成的，对某个 $h \in P \setminus \mathfrak{q}$ 取逆后，$J$ 与 $(f_1, \dots, f_\rho)$ 一致。因此在 $x$ 附近，概形 $X$ 是 $\operatorname{Spec} P/(f_1, \dots, f_\rho)$ 的一个开片，并且在 $x$ 处，某个 $\rho \times \rho$ 阶子式不为 $0$。由 @lem:smo-minor，$X$ 在 $x$ 处光滑，相对维数为 $n - \rho$。

反之，设$X$在$x$处光滑。那么我们可以取一个标准表示$J = (f_1, \dots, f_r)$，使某个$r \times r$阶余子式在$x$处不为$0$。因此$\rho = r$，元素$f_1, \dots, f_r$满足上面的选取条件，且$\mathcal{O}_{X,x} = R'$。故等号成立。

*第二部分.* 上一步中的$\mathcal{O}_{X,x} = R'$是正则的。

*第三部分.* 我们把@eq:smo-second用于$k \to \mathcal{O}_{X,x} \to \kappa$，记$\mathfrak{m}_x$为$\mathcal{O}_{X,x}$的极大理想。序列$\mathfrak{m}_x/\mathfrak{m}_x^2 \to \kappa \otimes \Omega_{X/k} \to \Omega_{\kappa/k} \to 0$正合。第一个空间的维数为$\dim\mathcal{O}_{X,x}$，因为$X$在$x$处正则。由@prop:smo-fields知，最后一个空间的维数为$\operatorname{trdeg}_k\kappa$，因为$k$是完美域。所以$\operatorname{rk}_x\Omega_{X/k} \le \dim\mathcal{O}_{X,x} + \operatorname{trdeg}_k\kappa$。结合第一部分即得等号成立，于是$X$在$x$处光滑。
:::

第一部分是任意域上任意点处的雅可比准则。设$k$是代数闭域，$X$是带有闭点$p$的代数簇。则$\kappa(p) = k$，且由把$M = \kappa(p)$、@thm:tspc-cotangent代入@eq:smo-universal得，$\Omega_{X/k} \otimes \kappa(p)$是$T_pX$的对偶。所以，$X$在$p$处按本章意义光滑，当且仅当$\dim T_pX = \dim\mathcal{O}_{X,p}$。这正是@def:tspc-smooth。

## 正则但不光滑

::: example ex:smo-regular-not-smooth ($\mathbb{F}_p(t)$上的两个概形)
设$k = \mathbb{F}_p(t)$。多项式$x^p - t$在$k$上不可约（A5，@ex:sepn-xp-t）。

1. 设$X = \operatorname{Spec} k[x]/(x^p - t)$。这是域$K = k(t^{1/p})$的谱，所以$X$是维数为$0$的正则概形。但$\Omega_{X/k} = K\,dx$的秩为$1$。所以$X$在$k$上不光滑。
2. 设$p$为奇素数，且$X = \operatorname{Spec} k[x, y]/(f)$，其中$f = y^2 - x^p + t$。这个关于$y$的多项式，用$k[x]$上的素元$x^p - t$及艾森斯坦判别法可知是不可约的，所以$X$是整环。多项式$f$的导数为$0$和$2y$。所以$X$在每个满足$y \neq 0$的点处都是光滑的，在它的泛点处也是光滑的，并且那里是正则的。对$y = 0$，我们有$x^p = t$。这是满足$\kappa(z) = k(t^{1/p})$的一个闭点$z$。在那里$\operatorname{rk}_z\Omega_{X/k} = 2$成立，且$X$的维数为$1$。所以$X$在$z$处不是光滑的。

    设$R$为平面在$z$处的局部环。它的极大理想$\mathfrak{m}$由$y$和$x^p - t$生成，并且$\dim R = 2$。所以这两个元素是$\mathfrak{m}/\mathfrak{m}^2$的一组基。我们有$f = y^2 - (x^p - t) \notin \mathfrak{m}^2$。由@cor:rlr-hypersurface可知，环$\mathcal{O}_{X,z} = R/(f)$是正则的。所以$X$在每一点处都是正则的。
:::

基域是原因。在$k' = k(s)$上以$s^p = t$为基时，第一个方案变为$(x - s)^p = 0$，第二个方案变为$y^2 = (x - s)^p$。第一个方案不是约化的，第二个方案在$(s, 0)$处有奇点。光滑在每一次基变更中保持不变（@prop:smo-permanence），而正则性则不会。@fig:smo-regular比较了四种情况。

::: figure fig:smo-regular {fig=g13-smo-regular width=0.95}
完美域上的四个方案，以及$\mathbb{F}_p(t)$上的四个方案，其中$p$为奇素数。各列分别说明：方案是否正则，是否光滑，以及它在底域的代数闭包上变成什么。
:::

改为在两个例子中都把$t$看作$\mathbb{F}_p$上的坐标。第一个例子给出坐标为$x$的直线，并且$t = x^p$。第二个例子中，方程$t = x^p - y^2$描述了坐标为$x$和$y$的仿射平面，该平面在$\mathbb{F}_p$上是光滑的。但投影到$t$-直线时，曲线$y = 0$上没有光滑的点，而这条曲线映射到$t$-直线上。在特征$0$下，从光滑簇出发的映射不会出现这种情况（G7，@thm:tspc-generic-smooth）。

::: check chk:smo-regular
1. $\operatorname{Spec}\mathbb{Z}[x]/(x^2 - 5)$在$2$上方的点处是正则的吗？它在该点处关于$\mathbb{Z}$是光滑的吗？
2. 设$X$关于$k$是光滑的。证明$X$是约化的；并且如果它连通且诺特，则$X$是整环。请使用@thm:rlr-domain。
3. 设$k = \mathbb{F}_2(t)$。曲线$y^2 = x^3 + tx$在哪些点处关于$k$不光滑？证明它在该处是正则的。
4. 证明@thm:smo-regular第3部分时，哪一步对$x^p = t$不成立？
:::
