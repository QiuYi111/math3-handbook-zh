---
title: 长度有限的连通集
---

在维数$1$中，连通性是一个很强的条件。这里把非空紧连通集称为*连续统*。长度有限的连续统没有正长度的纯不可求长部分，它甚至是一条利普希茨曲线。然后我们用它来最小化长度。

::: lemma lem:rcfb-growth (连通集在每个球中都有长度)
设$E \subset \mathbb{R}^n$连通，设$x \in E$和$r > 0$，且假设$E \not\subset B(x, r)$。则$\mathcal{H}^1(E \cap \overline{B}(x, r)) \ge r$。若$E$也是紧致的，则$\mathcal{H}^1(E) \ge \operatorname{diam} E$。
:::

::: proof
函数$u(y) = |y - x|$的 Lipschitz 常数为$1$。由@cor:mcon-ivt，集合$u(E)$是一个区间，其中包含$0$和某个数$\ge r$。所以$[0, r] \subset u(E \cap \overline{B}(x, r))$，而由@prop:haus-lipschitz得到这一界。最后一条结论：选取$x, y \in E$，使$|x - y| = \operatorname{diam} E$，并取$r = |x - y|$。
:::

## 一条通过所有点的曲线

::: lemma lem:rcfb-first-path (第一条曲线)
设$E$是连续统，且$0 < L = \mathcal{H}^1(E) < \infty$。则存在从$[0, 1]$到$E$的满射$\gamma$，其 Lipschitz 常数为$8L$。
:::

::: proof
由@lem:rcfb-growth知$\operatorname{diam} E \le L < \infty$，且$E$不止含一个点。设$0 < \varepsilon < \operatorname{diam} E$。选取点$x_1, \dots, x_N \in E$，使任意两点之间的距离至少为$\varepsilon$，并尽量多取。则$E$中每个点到某个$x_i$的距离都小于$\varepsilon$。没有球$B(x_i, r)$在$r < \frac\varepsilon2$时包含$E$。由@lem:rcfb-growth知，对$r \to \frac\varepsilon2$，两两不交的球$B(x_i, \frac\varepsilon2)$每个都包含$E$的长度$\ge \frac\varepsilon2$。所以$N \le \frac{2L}{\varepsilon}$。

若$|x_i - x_j| < 2\varepsilon$，就在$x_i$与$x_j$之间连一条边。这个图是连通的。否则，把下标分成两个非空部分，两部分之间没有边。一部分中诸集合$E \cap B(x_i, \varepsilon)$的并，与另一部分中同样集合的并，这两部分在$E$中是开集，互不相交，并且覆盖$E$。这是不可能的。

取一棵生成树。沿该树的一条闭合路径使用每条$N - 1$边两次（@fig:rcfb-continua）。它的长度小于$2(N - 1) \cdot 2\varepsilon < 8L$。设$\gamma_\varepsilon \colon [0, 1] \to \mathbb{R}^n$为以恒定速度行走的该路径。由阿泽拉-阿斯科利定理（@thm:asc-arzela-ascoli），一列$\gamma_\varepsilon$中满足$\varepsilon \to 0$的路径在统一范数下收敛到一个映射$\gamma$，其常数为$8L$。$\gamma_\varepsilon([0, 1])$上的点到$E$的距离至多为$\varepsilon$，所以$\gamma([0, 1]) \subset E$。$E$上的每一点到$\gamma_\varepsilon([0, 1])$的距离小于$\varepsilon$。因此它位于紧集$\gamma([0, 1])$中。
:::

::: figure fig:rcfb-continua {fig=n20-rcfb-continua width=0.6}
一棵树，以及一条沿每条边各走两次（每侧一次）的闭路径。路径的长度等于树的两倍。最后加上的弧用虚线表示。它的一端在原来的部分里，路径沿它绕了一圈。
:::

::: lemma lem:rcfb-arcs (最短弧段)
设$E$是连续统，且$\mathcal{H}^1(E) < \infty$，设$x \ne y$是$E$中的点。在满足$\gamma(0) = x$和$\gamma(1) = y$的 Lipschitz 映射$\gamma \colon [0, 1] \to E$中，存在一个 Lipschitz 常数$\ell$最小的映射。它是单射，且对每个区间$I \subset [0, 1]$都有$\mathcal{H}^1(\gamma(I)) = \ell |I|$。
:::

::: proof
由@lem:rcfb-first-path知这样的映射存在：取曲线那里的一段。由@thm:asc-arzela-ascoli知，常数的最小值$\ell$由某个映射$\gamma$达到，且$\ell > 0$。假设对某个$s < t$有$\gamma(s) = \gamma(t)$。去掉区间$(s, t)$，把其余部分拉伸到$[0, 1]$。新映射的常数为$\ell (1 - t + s) < \ell$，矛盾。所以$\gamma$是单射。

曲线$\gamma$的长度至多为$\ell$。如果它更短，那么按弧长参数化后的常数会更小。所以它的长度是$\ell$。曲线$\gamma$在区间$I$上的长度至多为$\ell |I|$，且长度可加。所以对每个$I$都有等号。由@prop:arco-surfaces的第 1 部分，单射 Lipschitz 曲线的长度等于其像的$\mathcal{H}^1$测度。
:::

::: theorem thm:rcfb-continua (有限长的连续统)
设$E \subset \mathbb{R}^n$是非空紧连通集，且$L = \mathcal{H}^1(E) < \infty$。则存在从$[0, 1]$到$E$的满射$\gamma$，满足$\gamma(0) = \gamma(1)$，且 Lipschitz 常数至多为$2L$。特别地，$E$是可$1$求长的，且$E$中任意两个不同的点，都可由$E$中一条长度有限的单射曲线连接。
:::

::: proof
若$L = 0$，则$\operatorname{diam} E = 0$，且$\gamma$是常值。设$L > 0$。设$E_1$是$E$中两个不同点之间一条最短弧的像。我们逐条添加弧。假设$E_k \subset E$是有限条弧的并，且$E_k \ne E$。设$y_k$是$E$中到$E_k$距离最大的点$\delta_k$。取$E$中从$y_k$到$E_k$中某点的最短弧，并令它在$E_k$中遇到的第一个点$a_k$处停止。设$\Gamma_k$是从$y_k$到$a_k$的那一段，并设$E_{k+1} = E_k \cup \Gamma_k$。

弧$\Gamma_k$与$E_k$只相交于点$a_k$，所以$\mathcal{H}^1(E_{k+1}) = \mathcal{H}^1(E_k) + \mathcal{H}^1(\Gamma_k)$。并且$\mathcal{H}^1(\Gamma_k) \ge |y_k - a_k| \ge \delta_k$。所有这些长度之和至多为$L$。所以$\delta_k \to 0$，或对某个$k$有$E_k = E$。

存在从$[0, 1]$到$E_k$的满射$\gamma_k$，以等速沿长度$2 \mathcal{H}^1(E_k)$的闭路径行走。对$E_1$，沿弧走到底再返回。若给定$\gamma_k$，就在它到达$a_k$的时刻停下，沿$\Gamma_k$到$y_k$再返回，然后继续。这给长度增加$2 \mathcal{H}^1(\Gamma_k)$。再把参数改为弧长参数。

所有$\gamma_k$的常数至多为$2L$。若对某个$k$有$E_k = E$，则证毕。否则，某子列一致收敛到$E$中的闭路径$\gamma$，其常数至多为$2L$。每个$x \in E$到$\gamma_k([0, 1])$的距离至多为$\delta_k$，所以$x \in \gamma([0, 1])$。
:::

因子$2$是最优的。取一个星形，由$k$条长为$\frac1k$的线段组成，共用一个端点，使得$L = 1$。经过全部$k$个端点的路径，其两端之间至少需要长度$\frac2k$。所以它的长度和常数都至少为$2 - \frac2k$。

## 连续体的极限

极限的长度可以小于长度的极限：长度为$2$的锯齿路径收敛于长度为$1$的线段。当集合不连通时，极限也可以更大。集合$\{ \frac1j, \frac2j, \dots, 1 \}$的长度为$0$，在 Hausdorff 距离下收敛到$[0, 1]$（@def:cmap-hausdorff-distance）。对连续统，第二种情况不可能。

::: lemma lem:rcfb-blaschke (Blaschke 选择定理)
设$X$为一个紧度量空间。$X$中任意一个非空紧集序列，都存在一个子列，在豪斯多夫距离下收敛到一个非空紧集。若该序列中的所有集合都是连通的，则其极限也是连通的。
:::

::: proof
具有豪斯多夫距离的非空紧子集空间$\mathcal{K}(X)$是完备的（@thm:cmap-hausdorff-complete）。它是全有界的：设$N$是有限集，使得$X$的每个点到$N$的距离至多为$\varepsilon$。对于$K \in \mathcal{K}(X)$，由到$K$的距离至多为$\varepsilon$的$N$的所有点组成的集合，其与$K$的豪斯多夫距离至多为$\varepsilon$。因此，$N$的有限多个非空子集就够了。由@thm:cpt-sequential-equivalence可知，空间$\mathcal{K}(X)$是紧的。

设$K_j \to K$，其中$K_j$连通，并假设$K = A \cup B$，其中$A$和$B$是不相交的非空紧集。令$3\delta$为它们之间的距离。当$j$足够大时，集合$K_j$位于$A$和$B$的开$\delta$邻域的并集中。这两个邻域不相交，而$K_j$与二者都相交。这是不可能的。
:::

::: theorem thm:rcfb-golab (戈翁布定理)
设$E_j \subset \mathbb{R}^n$是非空紧连通集，它们在豪斯多夫距离下收敛于非空紧集$E$。则$E$是连通的，并且
$$ \mathcal{H}^1(E) \le \liminf_{j \to \infty} \mathcal{H}^1(E_j) . $$ {#eq:rcfb-golab}
:::

**戈翁布定理**的证明分为三步。第一步会损失一个因子$2$，而$E$的切线把它补回来。

::: proof
所有集合都位于同一个闭球内，因此由@lem:rcfb-blaschke，$E$是连通的。设$\ell$为下极限。我们可以假设$\ell < \infty$和$\operatorname{diam} E > 0$，并且沿某个子列，有$\mathcal{H}^1(E_j) \to \ell$。测度$\mu_j = \mathcal{H}^1 \llcorner E_j$是一致有界的。由@thm:hcov-weak-compactness，我们可以假设它们弱*收敛到Radon测度$\mu$。由@prop:hcov-weak-limits，$\mu(\mathbb{R}^n) \le \ell$，并且对所有闭球，$\mu(\overline{B}(x, r)) \ge \limsup_j \mu_j(\overline{B}(x, r))$。

*第一步：$\mathcal{H}^1(E) \le 2\ell$。* 设$x \in E$，$0 < s < r < \frac12 \operatorname{diam} E$。存在$x_j \in E_j$，使得$x_j \to x$。当$j$很大时，$E_j$的直径大于$2s$，所以$E_j \not\subset B(x_j, s)$，且$\overline{B}(x_j, s) \subset \overline{B}(x, r)$。由@lem:rcfb-growth，$\mu_j(\overline{B}(x, r)) \ge s$。因此$\mu(\overline{B}(x, r)) \ge s$，并且当$s \to r$时得到$\mu(\overline{B}(x, r)) \ge r$。所以在$E$上$\Theta^{*1}(\mu, x) \ge \frac12$，而由@thm:hcov-density-comparison得到$\frac12 \mathcal{H}^1(E) \le \mu(E) \le \ell$。

*第二步：细条带。* 现在$E$是有限长度的连通集。由@thm:rcfb-continua，它是$1$-可求长的，因此在几乎所有点处都有近似切线。设$x$是这样的点，设$T = T_xE$，设$e$为$T$的单位向量，并设$0 < \varepsilon < \frac14$。我们断言，对所有足够小的$r$
$$ E \cap \overline{B}(x, 2r) \subset \{ y : |P_{T^\perp}(y - x)| \le \varepsilon r \} . $$ {#eq:rcfb-strip}
假设存在$r_i \to 0$和位于条带之外的点$y_i \in E \cap \overline{B}(x, 2r_i)$。由@lem:rcfb-growth，球$\overline{B}(y_i, \frac12 \varepsilon r_i)$中$E$的长度至少为$\frac12 \varepsilon r_i$。这个球位于$x + r_i K$内，其中紧集$K = \{ w : |w| \le 3, \ |P_{T^\perp} w| \ge \frac\varepsilon2 \}$。但$K \cap T$是空的，所以由@prop:hcov-weak-limits，$r_i^{-1} \mathcal{H}^1(E \cap (x + r_i K)) \to 0$。矛盾。

此外，对所有足够小的$r$和所有满足$|i\varepsilon| \le 1 - \varepsilon$的整数$i$，集合$E$与开球$B(x + i\varepsilon r e, \varepsilon r)$相交。因为测度$\mathcal{H}^1 \llcorner \eta_{x,r}(E)$收敛到$\mathcal{H}^1 \llcorner T$，而$T$在每个球$B(i\varepsilon e, \varepsilon)$中都有正长度。

*第三步：集合$E_j$穿过球。* 固定这样的$r < \frac14 \operatorname{diam} E$。当$j$很大时，以下结论成立。集合$E_j$不包含在$\overline{B}(x, r)$中。它与有限多个球$B(x + i\varepsilon r e, \varepsilon r)$相交。并且每个$y \in E_j \cap \overline{B}(x, r)$都满足$|P_{T^\perp}(y - x)| \le 2\varepsilon r$，因为$E$中的一点到$y$的距离不超过$\varepsilon r$。

设$p(y) = (y - x) \cdot e$，设$A = p(E_j \cap \overline{B}(x, r))$（这是一个紧集），并设$\rho = \sqrt{1 - 4\varepsilon^2} \, r$。我们断言$(-\rho, \rho) \setminus A$是空集或区间。假设$s < a < t$，其中$a \in A$且$s, t \in (-\rho, \rho) \setminus A$。考虑集合
$$ S = \{ y \in E_j \cap \overline{B}(x, r) : s \le p(y) \le t \} = \{ y \in E_j \cap \overline{B}(x, r) : s < p(y) < t \} . $$
它是紧的且非空的。每个$y \in S$满足$|y - x|^2 < \rho^2 + 4\varepsilon^2 r^2 = r^2$。所以$S = \{ y \in E_j \cap B(x, r) : s < p(y) < t \}$在$E_j$中也是开集。由于$E_j$连通，$S = E_j$。但$E_j \not\subset \overline{B}(x, r)$，矛盾。

缺失区间的长度至多为$3\varepsilon r$。对于更长的区间$(a, b) \subset (-r, r)$，区间$(a + \varepsilon r, b - \varepsilon r)$比$\varepsilon r$长，并且包含某个满足$|i\varepsilon| \le 1 - \varepsilon$的$i\varepsilon r$。集合$E_j$在$B(x + i\varepsilon r e, \varepsilon r) \subset B(x, r)$中有一点，它在$p$下的像位于$(a, b)$中。

映射$p$的利普希茨常数为$1$。因此当$j$很大时，$\mu_j(\overline{B}(x, r)) \ge |A| \ge 2\rho - 3\varepsilon r$，并且
$$ \frac{\mu(\overline{B}(x, r))}{2r} \ge \sqrt{1 - 4\varepsilon^2} - \tfrac32 \varepsilon \qquad \text{for all small } r . $$
当$\varepsilon \to 0$时，对几乎每个$x \in E$得到$\Theta_*^1(\mu, x) \ge 1$。由@thm:hcov-density-comparison，$\mathcal{H}^1(E) \le \mu(E) \le \ell$。
:::

::: corollary cor:rcfb-steiner (最短网格)
设$p_1, \dots, p_k$是$\mathbb{R}^n$中的点。在所有包含这些点的紧连通集中，存在一个长度$\mathcal{H}^1$最小的。
:::

::: proof
从$p_1$到其余各点的线段构成这样的有限长度集，所以长度的下确界$\ell$是有限的。取集合$E_j$，使得$\mathcal{H}^1(E_j) \to \ell$且$\mathcal{H}^1(E_j) \le \ell + 1$。由@lem:rcfb-growth，所有$E_j$都位于$\overline{B}(p_1, \ell + 1)$内。由@lem:rcfb-blaschke，某个子列收敛到紧连通集$E$。它包含各点$p_i$，并且由@thm:rcfb-golab，$\mathcal{H}^1(E) \le \ell$。所以$E$是所求集合之一，且它的长度是最小的。
:::

::: example ex:rcfb-square-net (正方形的顶点)
单位正方形的三条边构成一个长度为$3$的网格。两条对角线的总长为$2\sqrt2 = 2.828\ldots$。更短的网格有两个连接点，分别在$\big( \frac{1}{2\sqrt3}, \frac12 \big)$和$\big( 1 - \frac{1}{2\sqrt3}, \frac12 \big)$。每个顶点到较近的连接点的距离为$\sqrt{\frac{1}{12} + \frac14} = \frac{1}{\sqrt3}$。两连接点之间的距离为$1 - \frac{1}{\sqrt3}$。所以总长度为
$$ \frac{4}{\sqrt3} + 1 - \frac{1}{\sqrt3} = 1 + \sqrt3 = 2.732\ldots $$
在每个连接点，三条线段以$120$度的角相交。推论说明存在最短网格。它并没有说明这个网格就是最短的，我们在此也不证明这一点。
:::

::: check chk:rcfb-continua
1. 哪个无限长的连续统不是任何连续映射下$[0, 1]$的像？
2. 在@thm:rcfb-golab的证明中，哪里用到了$E_j$是连通的这一条件？
3. 设$E_j$各自至多有两个连通分支。@eq:rcfb-golab是否仍然成立？
:::
