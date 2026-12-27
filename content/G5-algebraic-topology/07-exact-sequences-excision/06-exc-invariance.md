---
title: 局部同调与域不变性
---

割补定理说，当我们切去一个深深位于$A$内部的集合时，对$(X, A)$的同调不变。取$A = X \setminus \{ x \}$时，群$H_n(X, A)$只看$x$附近的空间。它们能区分流形的内点与边界点，并给出经典定理：关于$S^n$中球面的乔丹定理和布劳威尔定理。

## 局部同调

::: definition def:exc-local-homology (局部同调) {lean="none: the definition uses relative homology, which Mathlib does not have"}
设$X$是空间，$x \in X$。$X$在$x$处的**局部同调群**是群$H_n(X, X \setminus \{ x \})$，记作$H_n(X, X - x)$。
:::

设$X$是豪斯多夫空间，从而$\{ x \}$是闭集，又设$U$是包含$x$的开集。那么$Z = X \setminus U$是闭集，且位于开集$X - x$内。所以割补定理（@thm:exc-excision）给出
$$ H_n(U, U - x) \cong H_n(X, X - x) . $$ {#eq:exc-local-excision}
同胚$f \colon X \to Y$将对$(X, X - x)$映到$(Y, Y - f(x))$上，所以它给出局部同调群的同构。取@eq:exc-local-excision时，对$x$与$f(x)$的开邻域之间的同胚也成立。平面中的两种情形见@fig:exc-local-homology。

::: figure fig:exc-local-homology {fig=g5-exc-local-homology width=0.85}
平面中的局部同调。(a) 在$\mathbb{R}^2$的点$x$处，去掉$x$的小圆盘可缩到绕$x$的一个圆上，所以$H_2(\mathbb{R}^2, \mathbb{R}^2 - x) \cong \tilde{H}_1(S^1) \cong \mathbb{Z}$。(b) 在半平面$\mathbb{H}^2$的边界线上的点$p$处，去掉$p$的小半圆盘可缩到一个半圆，而半圆可缩。所以$p$处的所有局部同调群都是$0$。
:::

设$\mathbb{H}^n = \{ y \in \mathbb{R}^n : y_n \ge 0 \}$为闭半空间，其边界超平面为$y_n = 0$。

::: proposition prop:exc-manifold-local (流形的局部同调) {lean="none: the statement uses relative homology, which Mathlib does not have"}
设$X$为豪斯多夫空间，$x \in X$和$n \ge 1$。

1. 若$x$有一个开邻域同胚于$\mathbb{R}^n$，则当$k = n$时$H_k(X, X - x)$为$\mathbb{Z}$，当$k \ne n$时为$0$。
2. 若$x$有开邻域$U$，且同胚$h$把它映到$\mathbb{H}^n$的开子集上，而$h(x)$位于超平面$y_n = 0$上，则对所有$k$有$H_k(X, X - x) = 0$。
:::

::: proof
1. 由@eq:exc-local-excision可令$X = \mathbb{R}^n$且$x = 0$。在二元组（@prop:exc-pair-sequence）的约化序列中，
$$ \tilde{H}_k(\mathbb{R}^n) \to H_k(\mathbb{R}^n, \mathbb{R}^n - 0) \xrightarrow{\partial} \tilde{H}_{k-1}(\mathbb{R}^n - 0) \to \tilde{H}_{k-1}(\mathbb{R}^n) , $$
两端的群为$0$，因为$\mathbb{R}^n$可缩。所以$\partial$是同构。$\mathbb{R}^n - 0$同伦等价于$S^{n-1}$（@prop:htpy-punctured-space），而@thm:exc-spheres给出这些群。
2. 设$p = h(x)$，并设$\varepsilon > 0$足够小，使半球$B = \{ y \in \mathbb{H}^n : |y - p| < \varepsilon \}$位于$h(U)$内。用@eq:exc-local-excision两次得$H_k(X, X - x) \cong H_k(B, B - p)$。集合$B$是凸的，所以可缩。集合$B - p$关于$q = p + \frac{\varepsilon}{2} e_n$是星形的。从$y \in B - p$到$q$的线段位于$B$中，除$y$外的点最后一个坐标为正，所以不属于$p$。因此$B - p$可缩，该二元组的约化序列给出$H_k(B, B - p) = 0$。
:::

一个带边界的$n$维流形是豪斯多夫空间$M$，其中每个点都有一个开邻域同胚于$\mathbb{H}^n$的开子集。若某个这样的同胚把该点映到满足$y_n > 0$的点，则该点是内点；若把该点映到满足$y_n = 0$的点，则该点是边界点。G4第1.7节用下面的推论定义边界。

::: corollary cor:exc-boundary (边界是良定义的) {lean="none: the proof needs local homology, which Mathlib does not have"}
设 $M$ 是一个带边 $n$-流形，$n \ge 1$。$M$ 中不存在一个点既是内点又是边界点。带边流形的同胚把边界点映到边界点上。
:::

::: proof
在内点处，像点附近的小开球位于$\{ y_n > 0 \}$内，也位于坐标卡的开像内。所以该点有同胚于$\mathbb{R}^n$的邻域，由@prop:exc-manifold-local的第1部分，它的群$H_n(M, M - x)$为$\mathbb{Z}$。在边界点处，由第2部分，所有局部同调群都是$0$。同胚保持局部同调，所以第二个结论成立。
:::

局部同调也能看到图的顶点。设$G$为一个图，$v$为一个顶点，它有$k \ge 1$条边，且这些边均不是环。顶点$v$的一个小开星$U$是基于$k$个点的锥，因此它是可收缩的，而$U - v$是由$k$个互不相交的开弧构成。$(G, G - v)$的约化序列得到$H_1(G, G - v) \cong \tilde{H}_0(U - v) \cong \mathbb{Z}^{k-1}$。一条边内部的点具有$H_1 \cong \mathbb{Z}$，如同$k = 2$的情况。因此，图的同胚将具有$k \ne 2$条边的顶点映射到具有相同数量边的顶点。

## 球面内的球面与圆盘

::: proposition prop:exc-complements (一个圆盘或一个球的余部) {lean="none: the proof needs the Mayer-Vietoris sequence, which Mathlib does not have"}
设 $n \ge 1$。

1. 对于每一个嵌入 $h \colon I^k \to S^n$，集合 $S^n \setminus h(I^k)$ 对所有 $i$ 都有 $\tilde{H}_i = 0$。
2. 对于每一个满足 $k < n$ 的嵌入 $h \colon S^k \to S^n$，群 $\tilde{H}_i(S^n \setminus h(S^k))$ 在 $i = n - k - 1$ 时为 $\mathbb{Z}$，在所有其他 $i$ 时为 $0$。
:::

::: proof
紧集的像是紧集，因此在$S^n$中是闭集，所以所有补集在$S^n$中都是开集。它们非空，因为$I^k$和$S^k$均不与$S^n$同胚：$I^k$是可收缩的，而$S^n$不是（@thm:exc-spheres）。

1. 对$k$用数学归纳法。当$k = 0$时，集合$S^n$去掉一个点后，由球极投影同胚于$\mathbb{R}^n$，因此是可收缩的。设$k \ge 1$，并设$\tilde{H}_i(S^n \setminus h(I^k))$的一个类$\alpha \ne 0$非零。令$A$与$B$分别为$h(I^{k-1} \times [0, \frac{1}{2}])$与$h(I^{k-1} \times [\frac{1}{2}, 1])$的补集。则$A \cap B$是$h(I^k)$的补集。并集$A \cup B$是圆盘$h(I^{k-1} \times \{ \frac{1}{2} \})$的补集，所以由归纳假设，其约化同调群为$0$。由@thm:exc-mayer-vietoris的约化形式，$\Phi$是同构，所以$\alpha$在$\tilde{H}_i(A)$与$\tilde{H}_i(B)$中至少一个里非零。对半区间重复此步骤。我们得到区间$J_1 \supset J_2 \supset \cdots$，长度为$2^{-m}$，使得$\alpha$在$h(I^{k-1} \times J_m)$的补集的同调中不为$0$。令$\{ t \}$为这些区间的交集。由归纳假设，$\alpha$在$h(I^{k-1} \times \{ t \})$的补集的同调中为$0$。于是$\alpha$的一个闭链$z$是那里的链$c$的边界。像$C$（即$c$的像）是紧集。紧集$h(I^{k-1} \times J_m)$递减，其交集与$C$不相交。所以其中一个与$C$不相交，从而$\alpha$在其补集的同调中为$0$。这与假设矛盾。
2. 对$k$用数学归纳法。当$k = 0$时，集合$S^n$去掉两个点后，同胚于$\mathbb{R}^n$去掉一个点，后者同伦等价于$S^{n-1}$。设$k \ge 1$，把$S^k$写成两个闭半球面$D_+$与$D_-$的并集，这两个圆盘相交于$S^{k-1}$。令$A = S^n \setminus h(D_+)$和$B = S^n \setminus h(D_-)$。则$A \cap B = S^n \setminus h(S^k)$和$A \cup B = S^n \setminus h(S^{k-1})$。由第1部分，$A$和$B$没有约化同调。另外，$A \cap B$非空，因为由@thm:exc-spheres可知$S^k$不同胚于$S^n$。所以约化序列给出$\tilde{H}_i(A \cap B) \cong \tilde{H}_{i+1}(A \cup B)$，再由归纳法得到这些群。
:::

当$k = 1$且$n = 3$时，每个结在$S^3$中的补集，其同调是一个圆周的同调，即$\tilde{H}_1 \cong \mathbb{Z}$。所以同调无法区分不同的结。第三章的基本群能区分某些结，例如三叶结（trefoil）与平凡结（unknot）（@exr:exc-knot-complement）。

## 若尔当–布劳威尔定理

::: theorem thm:exc-jordan-brouwer (若尔当–布劳威尔分离定理) {lean="none: the proof needs the Mayer-Vietoris sequence, which Mathlib does not have"}
设$n \ge 1$，并设$h \colon S^{n-1} \to S^n$为嵌入，其像为$C$。则$S^n \setminus C$恰好有两个路径连通分支。它们都是开集，且$C$是每个分支的边界。
:::

::: proof
由@prop:exc-complements的第2部分取$k = n - 1$，得$\tilde{H}_0(S^n \setminus C) \cong \mathbb{Z}$。所以$H_0 \cong \mathbb{Z}^2$，且存在两个路径连通分支$W_1$和$W_2$（@thm:shom-h0）。集合$S^n \setminus C$在$S^n$中是开集，每个点都有一个小球包含其中，而该小球是路径连通的。所以$W_1$和$W_2$都是开集。$W_1$的闭包不与开集$W_2$相交，所以$W_1$的边界落在$C$中。反过来，设$x = h(s) \in C$，并设$N$是$x$的开邻域。选取$s$周围的一个小闭圆盘$D \subseteq S^{n-1}$，使$h(D) \subseteq N$。球面的其余部分，即$S^{n-1} \setminus D$的闭包，是一个闭圆盘。由@prop:exc-complements的第1部分，它的像不分离$S^n$。取一条从$W_1$中的点到$W_2$中的点、且不经过该像的路径$\gamma$。它必与$C$相交，它首次到达$C$时（$t$）给出$\gamma(t) \in h(D) \subseteq N$。对于$t$附近的$s < t$，$\gamma(s)$同时落在$N$和$W_1$中。所以$x$在$W_1$的闭包中，因而在它的边界上。对$W_2$同样成立。
:::

如果$C$不包含$S^n$中的某个点，那么去掉这个点就得到$\mathbb{R}^n$。所以每个余维为1的嵌入球面$C \subseteq \mathbb{R}^n$（所在空间维数为$n - 1$）在其补集中产生两个分支。其中一个包含大球的外部，另一个是有界的（@fig:exc-jordan）。当$n = 2$时，这就是 Jordan 曲线定理[@jordan1887；@veblen1905]。Alexander 用@prop:exc-complements的方法对同调作了证明，从而对所有维数证明了这个定理[@alexander1922]。当$n = 3$时，这两部分不必是球：Alexander 角球的外部不是单连通的。

::: figure fig:exc-jordan {fig=g5-exc-jordan width=0.75}
当$n = 2$时的 Jordan–Brouwer 定理。平面上的一条无自交闭曲线$C$，即球面去掉一个点的空间。它的补集分为两部分：有界的内部$W_1$和外部$W_2$。$C$的每个点都是$W_1$的点的极限，也是$W_2$的点的极限。
:::

## 域不变性

::: theorem thm:exc-invariance-domain (域不变性) {lean="none: Mathlib has no theorem of invariance of domain"}
设$U \subseteq \mathbb{R}^n$为开集，且$f \colon U \to \mathbb{R}^n$连续且单射。则$f(U)$为开集，且$f$是$U$到$f(U)$的同胚。
:::

这是 Brouwer 的**区域不变性**[@brouwer1912]。G4 第2.6节把它用于流形的坐标图。

::: proof
把$\mathbb{R}^n$看作$S^n$去掉一个点。设$x \in U$，设$D \subseteq U$是$x$周围的一个闭球，设$S$是它的边界球面。由@thm:tcpt-homeomorphism，$f$限制到$D$和$S$上都是嵌入。由@thm:exc-jordan-brouwer，$S^n \setminus f(S)$有两个路径连通分支。它是$S^n \setminus f(D)$与$f(D \setminus S)$的不相交并集。第一个集合由@prop:exc-complements的第1部分知是路径连通的，因为$D$同胚于$I^n$。第二个集合是一个开球的像，所以也是路径连通的。这两个集合各自落在一个分支里，而合起来填满两个分支。所以$f(D \setminus S)$是一个路径连通分支，由@thm:exc-jordan-brouwer知它是开集。它包含$f(x)$，且落在$f(U)$中。所以$f(U)$在$\mathbb{R}^n$中是开集。对$U$的每个开子集作同样的论证，可知$f$把开集映成开集。所以$f$的逆是连续的。
:::

维数必须相同。从开区间$(0, 2 \pi)$到$\mathbb{R}^2$的映射$t \mapsto (\cos t, \sin t)$连续且单射，但它的像不是开集。区域不变性再次给出@cor:exc-invariance-dimension。设$g \colon \mathbb{R}^n \to \mathbb{R}^m$是同胚，且$m < n$。则$g$再接着把$\mathbb{R}^m$包含进$\mathbb{R}^n$的映射，是连续单射，但其像落在一个超平面内，不是开集。

::: check chk:exc-invariance
1. $\mathbb{R}$在一点处的局部同调群是什么？闭半直线$[0, \infty)$在$0$处的局部同调群又是什么？
2. $S^4$中去掉一个嵌入的圆圈的同调是什么？
3. 连续单射映射$\mathbb{R}^2 \to \mathbb{R}^2$的像能否是闭半平面$\mathbb{H}^2$？
:::
