---
title: 对同态积分
---

设$G$和$H$是李群，设$\varphi \colon \mathfrak{g} \to \mathfrak{h}$是它们李代数的同态。我们要找一个同态$F \colon G \to H$，满足$dF_e = \varphi$。思路是寻找$F$的图像。同态的像是$G \times H$的子群，而第4.2节说明如何由子代数构造子群。@fig:lcor-graph给出了两个例子。

::: figure fig:lcor-graph {fig=g12-lcor-graph width=1.0}
$\mathbb{R} \times U(1)$和$U(1) \times U(1)$中的图像，以整圈为单位用角度画出。(a) 映射$t \mapsto e^{2\pi ict}$（$c = 3/2$）的图像是一个子群$K$，它在每个$t \in \mathbb{R}$上方恰好有一个点。(b) 在圆上，同一个子代数给出一条闭曲线，它在每个$e^{2\pi it}$上方有两个点。所以它不是从圆出发的映射的图像。
:::

::: theorem thm:lcor-integrate (同态的积分) {lean="none: the proof needs the Frobenius theorem on integral manifolds, which Mathlib does not have"}
设$G$是单连通李群，$H$是李群，李代数分别为$\mathfrak{g}$和$\mathfrak{h}$。对每个李代数同态$\varphi \colon \mathfrak{g} \to \mathfrak{h}$，恰有一个李群同态$F \colon G \to H$，满足$dF_e = \varphi$。
:::

从$\varphi$得到$F$这一步，就是**李代数同态的积分**。我们说$\varphi$积分成$F$，并说$F$是$\varphi$的积分。

::: proof
群$G$是连通的，所以$F$至多只有一个（@thm:lgp-homomorphism）。

$G \times H$的李代数是$\mathfrak{g} \oplus \mathfrak{h}$，括号为@eq:gliea-product。图像$\mathfrak{k} = \{ (X, \varphi(X)) : X \in \mathfrak{g} \}$是子代数，因为
$$ [(X, \varphi(X)), (Y, \varphi(Y))] = ([X, Y], [\varphi(X), \varphi(Y)]) = ([X, Y], \varphi([X, Y])) . $$
设$K$是$G \times H$中以李代数$\mathfrak{k}$为代数的连通李子群（@thm:lcor-subgroup）。两个投影分别限制为李群同态$\pi_G \colon K \to G$和$\pi_H \colon K \to H$，因为$K$的包含映射是光滑的。$\pi_G$的微分是$(X, \varphi(X)) \mapsto X$，它从$\mathfrak{k}$到$\mathfrak{g}$是双射。因为$K$连通而$G$单连通，所以$\pi_G$是同构（@lem:lcor-covering-hom）。令$F = \pi_H \circ \pi_G^{-1}$。这是李群同态，它的微分是$X \mapsto (X, \varphi(X)) \mapsto \varphi(X)$。
:::

@fig:lcor-graph展示了需要$G$单连通的那一步。覆盖$\pi_G$总是存在，但在圆上它可能有多层。

::: corollary cor:lcor-simply-connected-iso (代数相同的单连通群) {lean="none: the proof needs the Frobenius theorem on integral manifolds, which Mathlib does not have"}
设$G$和$H$是单连通李群。每个同构$\varphi \colon \mathfrak{g} \to \mathfrak{h}$都积分成同构$F \colon G \to H$。
:::

::: proof
设$\varphi$积分成$F$，$\varphi^{-1}$积分成$F' \colon H \to G$。则$F' \circ F$的微分是$\varphi^{-1} \circ \varphi = \mathrm{id}$，所以由唯一性可知它是$G$的恒等映射。同理，$F \circ F'$是$H$的恒等映射。
:::

::: example ex:lcor-integrate (两个例子)
1\\. 设$\lambda \colon \mathfrak{g} \to \mathbb{R}$是线性的，且$0$对所有括号成立。若$G$是单连通的，则恰有一个同态$F \colon G \to \mathbb{R}$，微分为$\lambda$。群$SO(2)$说明，对其他群这一点可能不成立：从紧群到$\mathbb{R}$的同态，其像都是紧子群，而$\{0\}$是唯一的一个。

2\\. 由@thm:sltw-classification可知，代数$\mathfrak{sl}(2, \mathbb{C})$在每个维数$m + 1 \ge 1$上都有不可约表示。群$SL(2, \mathbb{C})$是单连通的：由@thm:gsub-polar可知它与$SU(2) \times \mathbb{R}^3$微分同胚。所以其中每一个都是$SL(2, \mathbb{C})$的某个表示的微分。第4.8节还会再讨论它们。
:::

## 不单连通的群

设$G$连通，万有覆叠群为$p \colon \widetilde G \to G$。我们用$dp$把$\widetilde G$的李代数与$\mathfrak{g}$等同起来。于是每个$\varphi \colon \mathfrak{g} \to \mathfrak{h}$都积分成同态$\widetilde F \colon \widetilde G \to H$，问题在于$\widetilde F$是否来自$G$。

::: corollary cor:lcor-descend (同态何时能下降到群上) {lean="none: the proof needs the Frobenius theorem on integral manifolds, which Mathlib does not have"}
设$G$是连通李群，$H$是李群，$\varphi \colon \mathfrak{g} \to \mathfrak{h}$是李代数同态。设$\widetilde F \colon \widetilde G \to H$是它的积分。恰在$\widetilde F(z) = e$对$\ker p \cong \pi_1(G, e)$的每组生成元中的每个$z$都成立时，存在同态$F \colon G \to H$满足$dF_e = \varphi$。这时$F$唯一，且$F \circ p = \widetilde F$。
:::

::: proof
若$F$存在，则$F \circ p$的微分也是$\varphi$，所以$F \circ p = \widetilde F$，且$\widetilde F$在$\ker p$上是$e$。反之，设$\widetilde F$在$\ker p$的生成元上是$e$。那么它在$\ker p$上是$e$，并且$F(p(x)) = \widetilde F(x)$在$p(\widetilde G) = G$上定义了一个同态。它是光滑的，因为在每一点附近，它是$p$的局部逆后接$\widetilde F$。$F \circ p$的微分给出$dF_e = \varphi$。唯一性见@thm:lgp-homomorphism。
:::

要用这个推论，我们需要知道提升的环终止时$\widetilde F$的值。不用$\widetilde G$也能求出它。设$\gamma \colon [0, 1] \to G$是光滑路径，满足$\gamma(0) = e$，设$\tilde\gamma$是从$\tilde e$出发的提升。则$h(t) = \widetilde F(\tilde\gamma(t))$是下列方程的解：
$$ h^{-1}h' = \varphi(\gamma^{-1}\gamma') , \qquad h(0) = e . $$ {#eq:lcor-development}
确实，同态把曲线的左速度映到其像的左速度，而$\tilde\gamma$和$\gamma$在$\mathfrak{g}$中有相同的左速度。由@lem:gexp-left-velocity可知解只有一个。因此，$\varphi$积分成$G$当且仅当@eq:lcor-development对$\pi_1(G, e)$的一组生成元中的每个环都有闭合解。

::: example ex:lcor-descend-so3 (两个关于$SO(3)$的测试)
由@thm:gsub-pi1-classical，群$\pi_1(SO(3))$有两个元素，而转一整圈的闭路$\gamma(t) = R(\mathbf{n}, 2\pi t)$是生成元。它的左速度是常数$2\pi\hat{\mathbf{n}}$，其中$\hat{\mathbf{n}}$是$v \mapsto \mathbf{n} \times v$的矩阵。因此，@eq:lcor-development的解是$h(t) = \exp(2\pi t\varphi(\hat{\mathbf{n}}))$，而$\varphi$能积分得到$SO(3)$，当且仅当$\exp(2\pi\varphi(\hat{\mathbf{n}})) = e$。

1．设$\varphi = (d\rho_1)^{-1}$。由@thm:lgp-su2-so3，它把$\hat{\mathbf{n}}$映到$\mathbf{n}/2$，且$\exp(\pi\mathbf{n}) = \cos\pi + \sin\pi \, \mathbf{n} = -1$。所以$\varphi$不能积分。这又是@ex:lcor-no-inverse。

2．设$\varphi \colon \mathfrak{so}(3) \to \mathfrak{gl}(V)$是复空间$V$上的表示，且空间维数有限。当$\mathbf{n} = \mathbf{e}_3$时，算子$\varphi(\hat{\mathbf{e}}_3)$可对角化，特征值为$-is$，其中$2s$是整数：在$\mathfrak{sl}(2, \mathbb{C})$中，元素$2i\varphi(\hat{\mathbf{e}}_3)$起的作用如同@cor:ssla-integer-eigenvalues中的$h$。所以，$\varphi$能积分得到$SO(3)$，当且仅当所有$s$都是整数。
:::

::: pitfall pit:lcor-connected (关于$G$的两个假设)
@thm:lcor-integrate要求$G$是连通的，且$G$中的闭路可以收缩。没有第二个条件，$F$可能不存在。没有第一个条件，$F$可能不唯一。从$O(3)$到$\{1, -1\}$的两个同态$A \mapsto 1$和$A \mapsto \det A$具有相同的微分$0$。
:::

::: check chk:lcor-integrate
1. 设$G$是单连通的，$H$是阿贝尔的且连通的。设$\mathfrak{g} = [\mathfrak{g}, \mathfrak{g}]$。求所有同态$G \to H$。
2. 如果$G$是环面，为什么在@thm:lcor-integrate的证明中，群$K$在$G \times H$中不总是闭的？
3. 对于哪些$c$，$i\mathbb{R}$上的线性映射$\varphi(ix) = icx$能积分成一个同态$U(1) \to U(1)$？使用@eq:lcor-development与闭路$\gamma(t) = e^{2\pi it}$。
:::
