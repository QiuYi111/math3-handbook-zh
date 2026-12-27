---
title: 切除
---

相对同调看不出子空间内部深处发生了什么。一个完全位于$A$内部的集合可以从$X$和$A$中切除，而不改变$H_n(X, A)$。这是从部件计算同调的工具。其证明把奇异单形切成小块，这是7.1节的第一个缺口。

## 定理

::: theorem thm:exc-excision (切除) {lean="none: the statement uses relative homology, which Mathlib does not have"}
设$Z \subseteq A \subseteq X$，且$Z$的闭包位于$A$的内部。则包含映射$(X \setminus Z, A \setminus Z) \to (X, A)$诱导出同构$H_n(X \setminus Z, A \setminus Z) \to H_n(X, A)$，对所有$n$成立。等价地，若$A, B \subseteq X$，且$A$和$B$的内部覆盖$X$，则包含映射$(B, A \cap B) \to (X, A)$在所有$H_n$上诱导出同构。
:::

这是**切除定理**（@fig:exc-excision）。两种形式在取$B = X \setminus Z$时相同。$X \setminus Z$的内部是$Z$的闭包的补集，因此$A$和$B$的内部覆盖$X$，当且仅当$Z$的闭包位于$A$的内部。另外$A \cap B = A \setminus Z$。证明在本小节关于小链的讨论末尾。

::: figure fig:exc-excision {fig=g5-exc-excision width=0.7}
切除。空间$X$是大区域，子空间$A$是阴影区域，$Z$是其中颜色较深的部分。$Z$的闭包位于$A$的内部，因此可以从$X$和$A$中切除$Z$，而不改变相对同调。
:::

## 重心细分

一个$\mathbb{R}^N$中的*单纯形*$[v_0, \dots, v_n]$是$n + 1$个仿射无关点的凸包。它的*重心*是$b = \frac{1}{n + 1} (v_0 + \dots + v_n)$，它的面是由顶点集的非空子集张成的单纯形。

::: definition def:exc-subdivision (重心细分) {lean="none: Mathlib has no barycentric subdivision of singular chains"}
单纯形$\Delta = [v_0, \dots, v_n]$的**重心细分**是由所有单纯形$[b(F_0), b(F_1), \dots, b(F_k)]$组成的集合，其中$F_0 \subsetneq F_1 \subsetneq \dots \subsetneq F_k$是$\Delta$的一条面链，$b(F)$是$F$的重心。单纯复形的重心细分是它各个单纯形的重心细分的并集。
:::

$\Delta$的细分中的$n$维单纯形是满足$F_n = \Delta$且$F_i$的维数为$i$的链，因此共有$(n + 1)!$个，对应顶点的每一种排列顺序。它们覆盖$\Delta$，并且其中任意两个都在一个公共面上相交。三角形的细分有$7$个顶点、$12$条边和$6$个三角形，第二次细分有$25$个顶点、$60$条边和$36$个三角形（@fig:exc-subdivision）。$\Delta$的重心是每个$n$维单纯形的顶点$b(\Delta)$。这样一个单纯形的其他顶点张成某个面的细分中的一个$(n - 1)$维单纯形。所以$\Delta$的细分是以$b$为顶点的锥，其底是边界的细分。

::: figure fig:exc-subdivision {fig=g5-exc-subdivision width=0.95}
三角形在第$1$、$2$和$3$层的重心细分。第$1$层有$7$个顶点、$12$条边和$6$个三角形，第$2$层有$25$个顶点、$60$条边和$36$个三角形，第$3$层有$121$个顶点、$336$条边和$216$个三角形。这些计数都满足$V - E + F = 1$。三角形变得越来越细，但每个的直径至多是前一个的$\frac{2}{3}$。
:::

::: lemma lem:exc-diameter (小单纯形) {lean="none: the statement uses barycentric subdivision, which Mathlib does not have"}
$\Delta$的$n$维单纯形经重心细分后，每个小单纯形的直径至多是$\Delta$的直径的$\frac{n}{n + 1}$倍。
:::

::: proof
对任意点$x$，从$x$到单纯形中一点的距离是凸函数，因此它在顶点处取到最大值。所以单纯形的直径是它任意两个顶点之间的最大距离。细分中一个单纯形的两个顶点是重心$b(F)$和$b(G)$，其中$F \subseteq G$，且$b(F)$落在$G$中。所以对$G$的某个顶点$v$，有$|b(G) - b(F)| \le |b(G) - v|$。如果$G$的$m + 1$个顶点是$w_0 = v, w_1, \dots, w_m$，那么
$$ |b(G) - v| = \Big| \frac{1}{m + 1} \sum_{i = 1}^{m} (w_i - v) \Big| \le \frac{m}{m + 1} \operatorname{diam} G \le \frac{n}{n + 1} \operatorname{diam} \Delta . $$
:::

经过$m$次细分后，单纯形的直径至多为$(\frac{n}{n + 1})^m \operatorname{diam} \Delta$，它趋于$0$。

## 短链

设$\mathcal{U}$是$X$的若干子空间构成的族，其内部覆盖$X$。设$C_n^{\mathcal{U}}(X)$是$C_n(X)$中由像落在$\mathcal{U}$中的奇异单纯形张成的子群。边界使这些链保持较小，因此构成一个子复形，其同调为$H_n^{\mathcal{U}}(X)$。细分将一个单纯形割分为若干小单纯形（@fig:exc-small-simplices）。

::: proposition prop:exc-small-chains (短链足够) {lean="none: the proof needs barycentric subdivision, which Mathlib does not have"}
包含映射$\iota \colon C_\bullet^{\mathcal{U}}(X) \to C_\bullet(X)$诱导同构$H_n^{\mathcal{U}}(X) \to H_n(X)$。存在链映射$\rho \colon C_\bullet(X) \to C_\bullet^{\mathcal{U}}(X)$和映射$D \colon C_n(X) \to C_{n+1}(X)$，满足$\rho \iota = \mathrm{id}$和$\partial D + D \partial = \mathrm{id} - \iota \rho$。$\rho$和$D$都把$X$的每个子空间中的链映入该子空间中的链。
:::

::: proof
该计划有三步：细分线性单纯形，把这种细分推广到奇异单纯形，再细分每个单纯形直到其分片足够小。

1. 设$Y \subseteq \mathbb{R}^N$是凸的。如果奇异单纯形$\lambda \colon \Delta^n \to Y$满足$\lambda(\sum t_i e_i) = \sum t_i w_i$，其中$w_i$是点，则称它是*线性*的，并记作$\lambda = [w_0, \dots, w_n]$。线性链构成一个子复形；我们在$-1$次处用$\mathbb{Z}$对它增广，它以满足$[\varnothing]$的$\partial [w_0] = [\varnothing]$为生成元。对$b \in Y$，锥$b [w_0, \dots, w_n] = [b, w_0, \dots, w_n]$经线性延拓到$b [\varnothing] = [b]$上，满足$\partial (b \alpha) = \alpha - b \, \partial \alpha$。设$b_\lambda$是$\Delta^n$重心的像。对$n$作归纳，在$\operatorname{Sd}$和$T$上定义线性链上的映射：
$$ \operatorname{Sd} [\varnothing] = [\varnothing], \quad \operatorname{Sd} \lambda = b_\lambda (\operatorname{Sd} \partial \lambda), \qquad T [\varnothing] = 0, \quad T \lambda = b_\lambda (\lambda - T \partial \lambda) . $$
对于$\Delta^n$上的恒等映射，$\operatorname{Sd}$给出了重心细分的$n$维单纯形及其符号。由归纳法得$\partial \operatorname{Sd} \lambda = \operatorname{Sd} \partial \lambda - b_\lambda (\operatorname{Sd} \partial \partial \lambda) = \operatorname{Sd} \partial \lambda$。又由归纳法得$\partial (\lambda - T \partial \lambda) = \operatorname{Sd} \partial \lambda$，所以$\partial T \lambda = \lambda - T \partial \lambda - \operatorname{Sd} \lambda$。因此$\partial T + T \partial = \mathrm{id} - \operatorname{Sd}$。
2. 对奇异单纯形$\sigma \colon \Delta^n \to X$，令$\operatorname{Sd} \sigma = \sigma_\# \operatorname{Sd}(\mathrm{id}_{\Delta^n})$和$T \sigma = \sigma_\# T(\mathrm{id}_{\Delta^n})$。线性映射把重心映成重心，所以这些公式在线性单纯形上与第1步一致，并且对每个映射$f$都与$f_\#$可交换。因此在$C_\bullet(X)$上，$\partial \operatorname{Sd} = \operatorname{Sd} \partial$和$\partial T + T \partial = \mathrm{id} - \operatorname{Sd}$成立。$\operatorname{Sd}^m \sigma$和$T \sigma$中的单纯形的像落在$\sigma$中。令$D_m = \sum_{0 \le i < m} T \operatorname{Sd}^i$。则$\partial D_m + D_m \partial = \sum_{i < m} (\operatorname{Sd}^i - \operatorname{Sd}^{i+1}) = \mathrm{id} - \operatorname{Sd}^m$。
3. 令$\sigma \colon \Delta^n \to X$。集合$\sigma^{-1}(\operatorname{int} U)$和$U \in \mathcal{U}$是$\Delta^n$的开覆盖，它有勒贝格数（@thm:cpt-lebesgue-number）。由@lem:exc-diameter，存在最小的$m(\sigma)$，使得$\sigma$把$\Delta^n$第$m(\sigma)$层细分中的每个单纯形映入$\mathcal{U}$的某个集合中。于是当$m \ge m(\sigma)$时，$\operatorname{Sd}^m \sigma$属于$C^{\mathcal{U}}_n(X)$。某个面的细分是整体细分的一个面，所以对$\sigma$的每个面$\tau$，有$m(\tau) \le m(\sigma)$。令$D \sigma = D_{m(\sigma)} \sigma$和$\rho = \mathrm{id} - \partial D - D \partial$。则$\rho$是链映射，并且
$$ \rho \sigma = \operatorname{Sd}^{m(\sigma)} \sigma + D_{m(\sigma)} \partial \sigma - D \partial \sigma . $$
对$\partial \sigma$中的每个面$\tau$，项$D_{m(\sigma)} \tau - D_{m(\tau)} \tau$是$T \operatorname{Sd}^i \tau$与$m(\tau) \le i < m(\sigma)$的和。这些项很小，因为$\operatorname{Sd}^i \tau$很小，且$T$保持像不变。所以$\rho \sigma$很小。如果$\sigma$很小，那么对其各个面有$m(\sigma) = 0$和$m(\tau) = 0$，所以$\rho \sigma = \sigma$。

所以$\rho \iota = \mathrm{id}$，并且$\iota \rho$与$\mathrm{id}$链同伦。由@prop:shom-chain-homotopy，$\iota_*$和$\rho_*$是互逆的同构。由$\sigma$构造的所有链，其单纯形都落在$\sigma$的像内，由此得到最后的结论。
:::

::: figure fig:exc-small-simplices {fig=g5-exc-small-simplices width=0.9}
小链。 (a) 一个奇异$2$-单纯形，其像同时与开覆盖中的两个集合$U$和$V$相交。 (b) 经过两次重心细分后，每个小三角形位于$U$或$V$之中。链$\operatorname{Sd}^2 \sigma$是这些小三角形带有符号的和。
:::

::: proof
由@thm:exc-excision。使用第二种形式，并令$\mathcal{U} = \{ A, B \}$。则$C^{\mathcal{U}}_n(X) = C_n(A) + C_n(B)$。包含映射诱导同构
$$ C_n(B) / C_n(A \cap B) \to (C_n(A) + C_n(B)) / C_n(A) , $$
因为这两个群都是在位于$B$但不位于$A$的单纯形上自由生成的。所以$H_n(B, A \cap B)$是$C^{\mathcal{U}}_\bullet(X) / C_\bullet(A)$的同调。还需验证从$C^{\mathcal{U}}_\bullet(X) / C_\bullet(A)$到$C_\bullet(X) / C_\bullet(A)$的包含映射诱导同构。这个包含映射把短正合列$0 \to C_\bullet(A) \to C^{\mathcal{U}}_\bullet(X) \to C^{\mathcal{U}}_\bullet(X) / C_\bullet(A) \to 0$映到配对$(X, A)$的序列。由@thm:exc-long-exact的第2部分，我们得到长正合列的映射。在$H_n(A)$上它是恒等映射，在$H^{\mathcal{U}}_n(X)$上由@prop:exc-small-chains知它是同构。其余部分由五项引理（@prop:exc-five-lemma）给出。
:::

## 好对

::: definition def:exc-good-pair (好对)
一对$(X, A)$称为**良对**，如果$A$是$X$的一个非空闭子空间，并且是某个闭集$V$的变形退化，而该闭集的内部包含$A$。
:::

例如，$(D^n, S^{n-1})$是好对，其中$V = \{ x : \frac{1}{2} \le |x| \le 1 \}$。点$x$如果有一个同胚于闭圆盘的闭邻域，就给出一个好对$(X, \{ x \})$。

::: proposition prop:exc-good-pair-quotient (好对与商空间) {lean="none: the statement uses relative homology, which Mathlib does not have"}
对于好对$(X, A)$，商映射$q \colon (X, A) \to (X / A, A / A)$对所有$n$诱导同构$H_n(X, A) \to H_n(X / A, A / A) \cong \tilde{H}_n(X / A)$。
:::

::: proof
记$Y$在$q(Y)$下的像为$\bar{Y}$，于是$\bar{A}$是一个点。由包含映射和$q$诱导的映射构成一个交换图：
$$ \begin{array}{ccccc} H_n(X, A) & \to & H_n(X, V) & \leftarrow & H_n(X \setminus A, V \setminus A) \\ \downarrow & & \downarrow & & \downarrow \\ H_n(\bar{X}, \bar{A}) & \to & H_n(\bar{X}, \bar{V}) & \leftarrow & H_n(\bar{X} \setminus \bar{A}, \bar{V} \setminus \bar{A}) \end{array} $$
包含映射$A \to V$是同伦等价，所以由第7.2节情形2得$H_n(V, A) = 0$。于是三元组$(X, V, A)$的序列表明左上角的映射是同构。集合$V$是闭的且饱和的，所以$q$限制为商映射$V \to \bar{V}$。$V$的形变收缩固定$A$，所以由@cor:htpy-quotient-homotopy它传递到$\bar{V}$上，左下角的映射也是同构。右边两个映射由割补定理分别是$A$和$\bar{A}$上的同构。最后，$q$是从开饱和集$X \setminus A$到$\bar{X} \setminus \bar{A}$的同胚，所以右竖映射是同构。因此左竖映射也是同构。最后，由第7.2节情形1得$H_n(\bar{X}, \bar{A}) \cong \tilde{H}_n(\bar{X})$。
:::

## 单纯同调与奇异同调

第6.7节说明了单纯同调与奇异同调在@thm:shom-simplicial-singular中一致。证明的第一步是考察单纯形与其边界构成的偶。令$\mathrm{id}_k$为$\Delta^k$上的恒等映射，它是一个奇异$k$维单纯形。它是$(\Delta^k, \partial \Delta^k)$的相对循环。

::: lemma lem:exc-simplex-pair (一个单纯形及其边界) {lean="none: the statement uses relative homology, which Mathlib does not have"}
群$H_n(\Delta^k, \partial \Delta^k)$是无限循环群，当$n = k$时由$[\mathrm{id}_k]$生成，当$n \ne k$时为$0$。
:::

::: proof
对$k$进行归纳证明。当$k = 0$时，该对是点与空集，因此它是@thm:shom-point。当$k = 1$时，该对是$(I, \partial I)$，即@prop:exc-pair-sequence之后列表中的第3种情况。设$k \ge 2$。设$F$为$\Delta^k$中与$e_0$相对的面，并设$\Lambda$为其余各面的并集。集合$\Delta^k$与$\Lambda$关于$e_0$是星形的，因此它们可缩，且$H_n(\Delta^k, \Lambda) = 0$。于是三元组$(\Delta^k, \partial \Delta^k, \Lambda)$的序列给出同构$\partial \colon H_n(\Delta^k, \partial \Delta^k) \to H_{n-1}(\partial \Delta^k, \Lambda)$。

包含映射$(F, \partial F) \to (\partial \Delta^k, \Lambda)$是良对之间的映射，以$F$的重心为投影中心的径向投影是形变收缩。它诱导出同胚$F / \partial F \to \partial \Delta^k / \Lambda$，这是从紧空间到豪斯多夫空间的连续双射。因此，由@prop:exc-good-pair-quotient可知，它在同调上诱导同构。最后，通过一个线性映射，$(F, \partial F)$同胚于$(\Delta^{k-1}, \partial \Delta^{k-1})$，由此得到这些群。

对于生成元，$\partial \, \mathrm{id}_k$是$\Delta^k$各面的带符号和，除$F$外都落在$\Lambda$中。因此，$\partial [\mathrm{id}_k]$是$F$的类，它是$[\mathrm{id}_{k-1}]$的像。
:::

现在证明@thm:shom-simplicial-singular。设$X$是一个Δ复形，设$X^k$是$|X|$中所有维数不超过$k$的单纯形的并集。它是CW复形$|X|$的$k$骨架，也是由维数不超过$k$的单纯形构成的Δ复形的空间。

::: proof (@thm:shom-simplicial-singular的证明)
首先，$(X^k, X^{k-1})$是$k \ge 1$的良对。从$X^k$中去掉每个$k$维单纯形重心处的一个小开球。以重心为中心的径向投影将剩余部分形变收缩到$X^{k-1}$上。由@cor:htpy-quotient-homotopy可知它是连续的，因为它在每个单纯形的边界上不变。特征映射给出从对的不交并$(\Delta^k_x, \partial \Delta^k_x)$到$(X^k, X^{k-1})$的配对映射$\Phi$，每个$x \in X_k$对应一个。

两个商空间都是$\Delta^k_x$的不交并，且所有边界都被压成一个点。因此，由@prop:exc-good-pair-quotient可知$\Phi_*$是同构。由于$\Delta^n$是连通的，一个不交并的奇异链是各部分的奇异链的直和。由@lem:exc-simplex-pair可知，当$n = k$时，$H_n(X^k, X^{k-1})$以类$[\sigma_x]$为自由基，其中$x \in X_k$；当$n \ne k$时，它为$0$。该对的单纯链复形在$k$次以$X_k$为自由基，在其他次数为$0$。因此，$\theta_*$把基映到基，并且它在这对对空间上是同构。

其次，对$k$进行归纳，可知$\theta_*$在每个$X^k$上是同构。在$X^0$上，它是一个离散点集，两种同调在$0$次都以这些点为自由基，在其他次数为$0$（@thm:shom-h0，@thm:shom-point）。映射$\theta$与包含映射和商映射都相容。由@thm:exc-long-exact的第2部分，它把配对$(X^k, X^{k-1})$的单纯同调序列映到奇异同调序列。在
$$ H_{n+1}(X^k, X^{k-1}) \to H_n(X^{k-1}) \to H_n(X^k) \to H_n(X^k, X^{k-1}) \to H_{n-1}(X^{k-1}) , $$
四个外层映射是同构，因此中间的映射也是同构，由@prop:exc-five-lemma可知。

第三，设$X$具有任意维数。当$k > n + 1$时，配对$(X^k, X^{k-1})$的序列表明，在两个理论中$H_n(X^{n+1}) \to H_n(X^k)$都是同构。奇异链是像为紧集的单纯形的有限和，因此由@thm:cw-compact-finite可知它落在某个骨架$X^k$中。所以$H_n(|X|)$的每个类都来自某个$H_n(X^k)$，而$X^{n+1}$中的圈若在$|X|$中是边界，则在某个$X^k$中是边界。因此$H_n(X^{n+1}) \to H_n(|X|)$是同构。对单纯链同样成立，且$\theta_*$与这些映射相容。
:::

设$A$是Δ复形$X$的子复形，它是一族子集$A_n \subseteq X_n$，使得面映射把它们彼此映到彼此中。其空间$|A|$是$|X|$的闭子空间，是若干闭胞腔的并。为$A$的单纯链构成$X$的单纯链的子复形，而商给出该对的单纯同调$H^\Delta_n(X, A)$。

::: proposition prop:exc-simplicial-singular (对的比较) {lean="none: the statement uses relative homology, which Mathlib does not have"}
设$A$是Δ复形$X$的一个子复形。则$\theta$诱导出对所有$n$的同构$H^\Delta_n(X, A) \to H_n(|X|, |A|)$。这些同构与配对序列中的各映射相容。
:::

::: proof
映射$\theta$把$A$的单纯链映到$|A|$的奇异链。因此它把该对的单纯链短正合序列映到奇异链短正合序列，并由@thm:exc-long-exact的第2部分把长正合序列映到长正合序列。在每一组五项中，$A$和$X$上的同调映射由@thm:shom-simplicial-singular可知是同构。因此由@prop:exc-five-lemma可知，中间项$H_n(X, A)$上的映射是同构。
:::

所以，有限Δ复形的贝蒂数由第6章中的边界矩阵算出，等于其奇异同调群的秩。它们只依赖于空间，而不依赖于Δ复形。

::: check chk:exc-excision
1. 设$X = S^1$，$A$为闭上半圆，$Z$为北极点。@thm:exc-excision是否成立？$(X \setminus Z, A \setminus Z)$是什么？
2. 一个四面体的重心细分中有多少个维度为$3$的单纯形？
3. $(\mathbb{R}, \mathbb{Q})$是良对吗？
:::
