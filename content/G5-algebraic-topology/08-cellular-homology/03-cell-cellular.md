---
title: 细胞同调
---

设$X$是一个CW复形，其骨架为$X^0 \subseteq X^1 \subseteq \cdots$，并约定$X^{-1} = \varnothing$。令$J_k$为其$k$-胞腔的集合，对每个$\alpha \in J_k$，设$\Phi_\alpha \colon D^k \to X$和$\varphi_\alpha \colon S^{k-1} \to X^{k-1}$分别是@def:cw-characteristic-map的特征映射和附着映射。第7章中@thm:shom-simplicial-singular的证明用到了Δ复形骨架的配对$(X^k, X^{k-1})$。这些配对对每个CW复形同样适用，它们给出细胞链。

对每个$k \ge 1$，固定$H_k(D^k, S^{k-1})$的一个生成元$\iota_k$，此后不再改变。这个群是无限循环群，因为由点对序列可得$H_k(D^k, S^{k-1}) \cong \tilde{H}_{k-1}(S^{k-1})$，而$D^k$是可缩的。对于$k = 0$，令$\iota_0$为点$D^0$的类。

::: lemma lem:cell-skeleta (骨架的同调) {lean="none: the statement uses relative homology, which Mathlib does not have"}
设$X$是一个CW复形。

1. 群$H_k(X^k, X^{k-1})$是自由阿贝尔群，以$e_\alpha = \Phi_{\alpha *}(\iota_k)$（$\alpha \in J_k$）为基。当$n \neq k$时，$H_n(X^k, X^{k-1}) = 0$。
2. $H_n(X^k) = 0$对于$n > k$。
3. 对于$n < k$，包含映射$X^k \to X$诱导同构$H_n(X^k) \to H_n(X)$。
:::

::: proof
第1部分：设$k \ge 1$，因为$X^0$是离散集，而$k = 0$的情形由@thm:shom-h0给出。设$V$为$X^{k-1}$与像$\Phi_\alpha(\{ x : |x| \ge \frac{1}{2} \})$的并集。在每个胞腔内沿半径方向投影，可以把$V$形变收缩到$X^{k-1}$上；由@cor:htpy-quotient-homotopy可知它是连续的。集合$V$是闭集，而且它的内部包含$X^{k-1}$，所以$(X^k, X^{k-1})$是良对（@def:exc-good-pair）。对每个$\alpha \in J_k$，配对$(D^k_\alpha, S^{k-1}_\alpha)$的互不相交的并也是良对。

映射$\Phi_\alpha$给出从该不交并到$(X^k, X^{k-1})$的映射对$\Phi$。由@def:cw-complex，空间$X^k$具有来自$X^{k-1} \sqcup \bigsqcup_\alpha D^k_\alpha$的商拓扑。因此$X^k / X^{k-1}$是$\bigsqcup_\alpha D^k_\alpha$把所有边界球面缩为一点所得的商，且$\Phi$诱导了两个商之间的同胚。由@prop:exc-good-pair-quotient，$\Phi_*$在所有$H_n$上是同构。奇异单形的像是道路连通的，所以不交并的链群是各部分的链群的直和。于是$H_n(X^k, X^{k-1})$是$H_n(D^k, S^{k-1})$的直和的拷贝，由@thm:exc-spheres，当$n = k$时它是$\mathbb{Z} \iota_k$，当$n \neq k$时它是$0$。

第2部分：考虑配对
$$ H_n(X^{k-1}) \to H_n(X^k) \to H_n(X^k, X^{k-1}) . $$
对$n > k$，右边群由第1部分可知为$0$，所以左边映射是满射。由归纳法，$H_n(X^k)$是$H_n(X^0)$的像，而当$n > 0$时该像是$0$。

在第3部分中，数对$(X^{m+1}, X^m)$的序列给出
$$ H_{n+1}(X^{m+1}, X^m) \to H_n(X^m) \to H_n(X^{m+1}) \to H_n(X^{m+1}, X^m) . $$
当$m \ge k > n$时，由第1部分可知两端的外侧群都是$0$。所以对所有$m \ge k$，$H_n(X^k) \to H_n(X^m)$都是同构。若$X$具有有限维数$N$，则取$m = N$，得$X^N = X$。一般来说，$X$的一个奇异链是若干像为紧集的单形的有限和。由@thm:cw-compact-finite可知，每个紧集只与有限多个胞腔相交，所以这个链落在某个骨架$X^m$中。因此$X$的每个循环都落在某个$X^m$中，而$X^k$中在$X$内为边界的每个循环，都在某个$X^m$中为边界。所以$H_n(X^k) \to H_n(X)$既是满射又是单射。
:::

## 细胞链复形

配对$(X^k, X^{k-1})$的序列拼成了图@fig:cell-cellular-diagram。设$\partial_k \colon H_k(X^k, X^{k-1}) \to H_{k-1}(X^{k-1})$是配对$(X^k, X^{k-1})$的边界映射，$j_k \colon H_k(X^k) \to H_k(X^k, X^{k-1})$是由包含映射诱导的映射。令
$$ d_k = j_{k-1} \circ \partial_k \colon H_k(X^k, X^{k-1}) \to H_{k-1}(X^{k-1}, X^{k-2}) . $$ {#eq:cell-dk}
于是$d_{k-1} d_k = j_{k-2} \, (\partial_{k-1} \, j_{k-1}) \, \partial_k = 0$，因为$\partial_{k-1} \, j_{k-1}$是配对$(X^{k-1}, X^{k-2})$的序列中相邻两个映射的复合。

::: figure fig:cell-cellular-diagram {fig=g5-cell-cellular-diagram width=0.95}
定义细胞边界的图。横向那一行是细胞链复形，其中$d_{n+1} = j_n \partial_{n+1}$、$d_n = j_{n-1} \partial_n$。对角线的部分是配对$(X^{n+1}, X^n)$、$(X^n, X^{n-1})$和$(X^{n-1}, X^{n-2})$的序列的组成部分。群$H_n(X^{n-1})$和$H_{n-1}(X^{n-2})$是$0$，而$H_n(X^{n+1}) \cong H_n(X)$。
:::

::: definition def:cell-cellular-complex (细胞链复形) {lean="none: the definition uses relative homology, which Mathlib does not have"}
设$X$是一个CW复形。$X$的**胞腔链复形**是一个链复形，它的群是$C^{\mathrm{CW}}_k(X) = H_k(X^k, X^{k-1})$，边界映射是@eq:cell-dk的$d_k$，其中$d_0 = 0$。它的同调群$H^{\mathrm{CW}}_k(X)$称为$X$的**胞腔同调**。
:::

由@lem:cell-skeleta可知，$C^{\mathrm{CW}}_k(X)$是以$k$-胞腔为基的自由阿贝尔群。对有限复形来说，它是$\mathbb{Z}^{c_k}$，其中$c_k$是$k$-胞腔的个数。所以细胞同调可以像第6章那样，用整数矩阵来计算；不同的是，每个胞腔对应一行和一列，而不是每个单形。

::: theorem thm:cell-cellular-singular (细胞同调与奇异同调一致) {lean="none: the statement uses the cellular chain complex, which this library has not defined yet"}
对每个CW复形$X$和每个$n \ge 0$，都有$H^{\mathrm{CW}}_n(X) \cong H_n(X)$。
:::

::: proof
我们来看图@fig:cell-cellular-diagram。由@lem:cell-skeleta的第2部分，$H_n(X^{n-1}) = 0$，所以配对$(X^n, X^{n-1})$的序列表明$j_n$是单射。同理，$j_{n-1}$也是单射，因为$H_{n-1}(X^{n-2}) = 0$。

首先，$\ker d_n = \ker (j_{n-1} \partial_n) = \ker \partial_n$，因为$j_{n-1}$是单射。由在$H_n(X^n, X^{n-1})$处的精确性，得$\ker \partial_n = \operatorname{im} j_n$。由于$j_n$是单射，它将$H_n(X^n)$同构地映射到$\ker d_n$。

其次，$\operatorname{im} d_{n+1} = j_n(\operatorname{im} \partial_{n+1})$。所以$j_n$诱导同构
$$ H_n(X^n) / \operatorname{im} \partial_{n+1} \to \ker d_n / \operatorname{im} d_{n+1} = H^{\mathrm{CW}}_n(X) . $$
第三，配对$(X^{n+1}, X^n)$的序列为
$$ H_{n+1}(X^{n+1}, X^n) \xrightarrow{\partial_{n+1}} H_n(X^n) \to H_n(X^{n+1}) \to H_n(X^{n+1}, X^n) = 0 . $$
所以 $H_n(X^{n+1}) \cong H_n(X^n) / \operatorname{im} \partial_{n+1}$。最后，$H_n(X^{n+1}) \cong H_n(X)$由 @lem:cell-skeleta的第3部分得出。将四个同构结合起来得到 $H^{\mathrm{CW}}_n(X) \cong H_n(X)$。
:::

立刻可得两个事实。若$X$的维数为$N$，则对所有$n > N$都有$H_n(X) = 0$，因为$C^{\mathrm{CW}}_n(X) = 0$。又若$X$的$n$维胞腔恰有$c_n$个，则作为$\mathbb{Z}^{c_n}$的一个子群的商，$H_n(X)$至多由$c_n$个元素生成。若复形的任何两个胞腔都不在相邻的维数上，则它的所有细胞边界都是$0$。所以若所有胞腔的维数都是偶数，则$H_n(X)$是以$n$-胞腔为基的自由群。

## 胞腔边界的计算

$d_k$的定义用到了同调，但要进行计算，还需要一个用附着映射表示的公式。设$\beta \in J_{k-1}$，$S^{k-1}_\beta = D^{k-1} / S^{k-2}$，其中$H_{k-1}$的生成元是$\iota_{k-1}$在@prop:exc-good-pair-quotient下的像。令
$$ q_\beta \colon X^{k-1} \to X^{k-1} / (X^{k-1} \setminus e_\beta) \cong S^{k-1}_\beta $$
把开胞腔$e_\beta$以外的部分全部压缩成一个点。这个同胚来自$\Phi_\beta$，正如@lem:cell-skeleta的证明中那样。令$S^{k-1} = \partial D^k$取$\tilde{H}_{k-1}(S^{k-1})$的生成元$\partial \iota_k$。

::: theorem thm:cell-boundary-formula (细胞边界公式) {lean="none: the statement uses the cellular chain complex, which this library has not defined yet"}
设$X$为一个CW复形，且设$\alpha \in J_k$。

1. 当$k \ge 2$时，$d_k(e_\alpha) = \sum_{\beta \in J_{k-1}} d_{\alpha \beta} \, e_\beta$，其中$d_{\alpha \beta}$是映射$q_\beta \circ \varphi_\alpha \colon S^{k-1} \to S^{k-1}_\beta$的度。只有有限多个$d_{\alpha \beta}$不为零。
2. 当$k = 1$时，取$\iota_1$，使得$\partial \iota_1 = [1] - [-1]$在$\tilde{H}_0(S^0)$中。于是$d_1(e_\alpha) = \varphi_\alpha(1) - \varphi_\alpha(-1)$，即终点减去起点。
:::

::: proof
第1部分：考虑下图
$$ \begin{array}{ccccc} H_k(D^k, S^{k-1}) & \xrightarrow{\Phi_{\alpha *}} & H_k(X^k, X^{k-1}) & & \\ \downarrow \partial & & \downarrow \partial_k & & \\ \tilde{H}_{k-1}(S^{k-1}) & \xrightarrow{\varphi_{\alpha *}} & \tilde{H}_{k-1}(X^{k-1}) & \xrightarrow{q_*} & \tilde{H}_{k-1}(X^{k-1} / X^{k-2}) \end{array} $$
其中$q$是商映射。这个正方形是可交换的，因为$\Phi_\alpha$是配对映射，它在$S^{k-1}$上的限制是$\varphi_\alpha$。左端的映射是同构，因为$D^k$是可缩的。由@prop:exc-good-pair-quotient可知，$q_*$是$j_{k-1}$经过同构$H_{k-1}(X^{k-1}, X^{k-2}) \cong \tilde{H}_{k-1}(X^{k-1} / X^{k-2})$得到的。所以$d_k(e_\alpha)$对应于$q_* \varphi_{\alpha *}(\partial \iota_k)$。

映射$q_\beta$经由$X^{k-1} / X^{k-2}$分解，因为$X^{k-2}$位于$e_\beta$之外。设$\bar{q}_\beta \colon X^{k-1} / X^{k-2} \to S^{k-1}_\beta$为诱导映射。复合映射$\bar{q}_\beta \circ q \circ \Phi_\gamma$在$(D^{k-1}, S^{k-2})$上是常值的，当$\gamma \neq \beta$时；而当$\gamma = \beta$时，它是到$S^{k-1}_\beta$上的商映射。因此$\bar{q}_{\beta *}$将$e_\gamma$的类映到$0$，当$\gamma \neq \beta$时；而在$\gamma = \beta$时，映到生成元。它读出了$e_\beta$的系数。将它作用于$q_* \varphi_{\alpha *}(\partial \iota_k)$，得到$(q_\beta \circ \varphi_\alpha)_*(\partial \iota_k) = d_{\alpha \beta}$倍的生成元。像$\varphi_\alpha(S^{k-1})$是紧的，所以只与有限多个胞腔相交（@thm:cw-compact-finite）。对其余的$\beta$，$q_\beta \circ \varphi_\alpha$是常值的，且$d_{\alpha \beta} = 0$。

第二部分中，在$H_0(X^0)$中$\partial_1(e_\alpha) = \varphi_{\alpha *}([1] - [-1]) = [\varphi_\alpha(1)] - [\varphi_\alpha(-1)]$，而$j_0$是$H_0(X^0)$上的恒等映射。
:::

整数$d_{\alpha \beta}$常常用@lem:cell-local-sum来求。在开胞腔$e_\beta$中取一点$y$，使其在$\varphi_\alpha$下的原像有限。假设$q_\beta \circ \varphi_\alpha$将每个原像$x$的邻域$U$同胚地映到$y$的邻域$V$上。那么它把局部群$H_{k-1}(U, U \setminus x)$同构地映到$H_{k-1}(V, V \setminus y)$上，所以每个原像贡献$+1$或$-1$。对于沿一个字附着的$2$-胞腔，边$x$内一点的原像，正是该字读到$x$或$x^{-1}$的位置。每个$x$贡献$+1$，每个$x^{-1}$贡献$-1$；这就是@sec:cell-examples中的计数。

::: check chk:cell-cellular
1. 证明：若一个CW复形的所有胞腔维度都是奇数且至少为$3$，再加上一个$0$-胞腔，则它的所有胞腔边界都是$0$。
2. 有限图是维数为$1$的CW复形。利用@thm:cell-boundary-formula的第2部分，证明：当该图是单纯复形时，它的胞腔复形就是第6章的单纯复形。
3. 一个CW复形$X$有$c_0 = 1$、$c_1 = 3$、$c_2 = 3$，没有其他胞腔。$H_1(X)$和$H_2(X)$的秩最大可能是多少？
:::
