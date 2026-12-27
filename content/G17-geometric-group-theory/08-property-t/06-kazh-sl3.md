---
title: 群 SL(3, Z)
---

$SL(3, \mathbb{Z})$包含若干个$\mathbb{Z}^2$的副本，一个$SL(2, \mathbb{Z})$的副本作用在每个副本上。这两个群都没有性质 (T)。但合起来，它们迫使每个几乎不变向量都靠近一个$\mathbb{Z}^2$的不动向量。三个这样的副本就足以控制整个$SL(3, \mathbb{Z})$。

## 相对性质 (T)

::: definition def:kazh-relative (相对性质 (T))
设$N$是$G$的正规子群。若存在有限的$S \subseteq G$和$\varepsilon > 0$具有如下性质：每个有$(S, \varepsilon)$-不变向量的$G$的酉表示都有一个非零向量$\neq 0$，且该向量被$N$固定，则称对$(G, N)$具有**相对性质（T）**。这时称$(S, \varepsilon)$为$(G, N)$的一个*Kazhdan对*。
:::

当$N = G$时，这就是性质（T）。@lem:kazh-near在这里也成立，其中$P$是到$\mathcal{H}^N$上的投影；该空间由被$N$固定的向量组成，且第二个不等式中的系数为$g \in N$。证明相同，因为$\pi(g)\mathcal{H}^N = \mathcal{H}^{gNg^{-1}} = \mathcal{H}^N$。

群$SL(2, \mathbb{Z})$作用在$\mathbb{Z}^2$的列向量上。在$\mathbb{Z}^2 \rtimes SL(2, \mathbb{Z})$中，乘积为$(m, g)(m', g') = (m + gm', gg')$，且对$m \in \mathbb{Z}^2$有$gmg^{-1} = gm$。设$e_1 = \binom10$，$e_2 = \binom01$和
$$ u = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} , \qquad l = \begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix} . $$

::: theorem thm:kazh-relative (平面格点与 SL(2, Z))
设$S = \{ e_1, e_2, u, l \}$。则$(S, \frac15)$是$(\mathbb{Z}^2 \rtimes SL(2, \mathbb{Z}), \mathbb{Z}^2)$的一个Kazhdan对。因此，这个对具有相对性质（T）。
:::

这个对的性质是伯格的结果。我们沿用沙洛姆的证明，其中的数为$\frac1{10}$[@shalom1999，定理2.1]。

## 在环面上的测度

$\mathbb{Z}^2$的特征是映射$m \mapsto e(m \cdot \theta)$，其中$e(x) = e^{2\pi ix}$，$\theta$取遍环面$\mathbb{T}^2 = \mathbb{R}^2/\mathbb{Z}^2$中的元素。

::: lemma lem:kazh-measure (向量的测度)
设$\pi$是$\mathbb{Z}^2$在$\mathcal{H}$上的酉表示，设$P$是到其不变向量上的投影。对每个$v \in \mathcal{H}$，恰有一个$\mathbb{T}^2$上的有限Borel测度$\mu_v$，满足
$$ \langle \pi(m)v, v \rangle = \int_{\mathbb{T}^2} e(m \cdot \theta) \, d\mu_v(\theta) \qquad \text{for all } m \in \mathbb{Z}^2 . $$ {#eq:kazh-measure}

1. $\mu_v(\mathbb{T}^2) = \|v\|^2$和$\mu_v(\{ 0 \}) = \|Pv\|^2$。
2. 若$\|v\| = \|w\| = 1$，则对每个Borel集$E$，有$|\mu_v(E) - \mu_w(E)| \leq \|v - w\|$。
:::

::: proof
*测度。* 设$\mathcal{A}$是算子$\pi(m)$的线性组合在范数下的闭包。它是一个有单位元的交换C*-代数。每个特征$\chi$（即$\mathcal{A}$的特征）由两个数$\chi(\pi(e_1))$和$\chi(\pi(e_2))$完全确定。由于$\chi$保持伴随运算，这两个数的绝对值都是$1$（@thm:gelf-naimark）。于是得到从紧空间$\Delta(\mathcal{A})$（@thm:gelf-compact-space）到$\mathbb{T}^2$的单射连续映射，并且它是到某个闭集$X \subseteq \mathbb{T}^2$的同胚（@thm:tcpt-homeomorphism）。由@thm:gelf-naimark，$\mathbb{T}^2$上每个连续函数$f$限制到$X$后，都是某个算子$\pi(f) \in \mathcal{A}$的像。映射$f \mapsto \pi(f)$保持和、积与共轭，并满足$\|\pi(f)\| \leq \sup|f|$，还把$\theta \mapsto e(m \cdot \theta)$映为$\pi(m)$。

若$f \geq 0$，则$f = h^2$，其中$h$为实数，且$\langle \pi(f)v, v \rangle = \|\pi(h)v\|^2 \geq 0$。因此由@thm:rmk-riesz，存在测度$\mu_v$，满足
$$ \langle \pi(f)v, v \rangle = \int f \, d\mu_v \qquad \text{for all continuous } f \colon \mathbb{T}^2 \to \mathbb{C} . $$ {#eq:kazh-functional}
满足@eq:kazh-measure的测度只有一个，因为函数$e(m \cdot \theta)$的线性组合在$C(\mathbb{T}^2)$中稠密（@thm:sw-complex）。此外，连续函数的积分确定了$\mathbb{T}^2$上的一个有限Borel测度（@thm:rmk-regular）。

*第一部分。* 第一个公式是$m = 0$。设$f_n(\theta)$为$e(m \cdot \theta)$在盒子$\{ 0, \dots, n-1 \}^2$的$n^2$个点$m$上的平均。由几何级数公式，当$\theta \neq 0$时$f_n(\theta) \to 0$，且$f_n(0) = 1$。又有$|f_n| \leq 1$。设$v_n = \pi(f_n)v$为向量$\pi(m)v$在盒子上的平均。由@eq:kazh-functional和@thm:mct-dominated
$$ \|v_n - v_k\|^2 = \int |f_n - f_k|^2 \, d\mu_v \to 0 , \qquad \|v_n\|^2 = \int |f_n|^2 \, d\mu_v \to \mu_v(\{ 0 \}) . $$
所以$v_n$有极限$z$。把盒子平移$e_j$会改变其中$n$个点，因此$\|\pi(e_j)v_n - v_n\| \leq \frac2n\|v\|$，而$z$保持不变。投影$P$与所有$\pi(m)$可交换，因此$Pv_n = Pv$，且$z = Pz = Pv$。

*第二部分。* 设$f$连续且$0 \leq f \leq 1$，并设$B = \pi(f - \frac12)$。则$B$自伴，且$\|B\| \leq \frac12$。由于$\|v\| = \|w\|$，常数$\frac12$相消，于是
$$ \int f \, d\mu_v - \int f \, d\mu_w = \langle Bv, v \rangle - \langle Bw, w \rangle = \operatorname{Re}\langle B(v - w), v + w \rangle . $$
绝对值至多为$\frac12\|v - w\| \cdot \|v + w\| \leq \|v - w\|$。集合$E$的指示函数是这类函数$f$在$L^1(\mu_v + \mu_w)$中的极限（@thm:rmk-cc-dense，并在$0$和$1$处截断）。
:::

在（兰兰的）$\pi$表示中，对$\mathbb{Z}^2 \rtimes SL(2, \mathbb{Z})$有$g \in SL(2, \mathbb{Z})$
$$ \langle \pi(m)\pi(g)v, \pi(g)v \rangle = \langle \pi(g^{-1}m)v, v \rangle = \int e\big( m \cdot (g^{-1})^{\mathsf T}\theta \big) \, d\mu_v(\theta) , $$
且$(g^{-1})^{\mathsf T}\theta \in E$等价于$\theta \in g^{\mathsf T}E$。因此，群通过转置矩阵移动测度：
$$ \mu_{\pi(g)v}(E) = \mu_v(g^{\mathsf T}E) . $$ {#eq:kazh-transpose}
注意$u^{\mathsf T} = l$和$l^{\mathsf T} = u$。若$v$几乎不变，则在$u$和$l$下，$\mu_v$也几乎不变。但在$0$附近，这两个矩阵会把平面中的点拉得彼此分开。

::: proof
（见@thm:kazh-relative）假设一个表示有一个单位向量$v$，$S$中每个元素把它移动不到$\varepsilon = \frac15$，并且$\mathbb{Z}^2$不固定任何向量（除$\neq 0$外）。令$\mu = \mu_v$。则$\mu(\mathbb{T}^2) = 1$且$\mu(\{ 0 \}) = 0$。

*测度的主要部分集中在$0$附近。* 我们把$\mathbb{T}^2$中的点写成$\theta = (x, y)$，其中$x, y \in (-\frac12, \frac12]$。由@eq:kazh-functional，
$$ \int |e(x) - 1|^2 \, d\mu = \|\pi(e_1)v - v\|^2 < \varepsilon^2 . $$
这里，若$|x| \geq \frac14$则$|e(x) - 1|^2 = 4\sin^2\pi x \geq 2$。所以$\mu(|x| \geq \frac14) \leq \frac12\varepsilon^2$，对$y$也同样成立。设$Q$为正方形$|x|, |y| < \frac14$。其补集的测度至多为$\varepsilon^2$。

*四个扇区。* 我们把$0$以外的平面分成两个扇形区（@fig:kazh-torus）：
$$ \begin{aligned} W_+ &= \{ x > 0,\ y \geq 0 \} \cup \{ x < 0,\ y \leq 0 \} , \\ W_- &= \{ x \leq 0,\ y > 0 \} \cup \{ x \geq 0,\ y < 0 \} . \end{aligned} $$
设 $E_\pm = W_\pm \cap Q$。在 $Q$ 处，矩阵 $u$ 和 $l$ 及其逆矩阵的坐标绝对值小于 $\frac12$。因此，我们可以在平面上进行计算。对于 $(x, y) \in E_+$ 且满足 $x > 0$，$y \geq 0$，像 $u(x, y) = (x + y, y)$ 的第一个坐标大于第二个坐标，而 $l(x, y) = (x, x + y)$ 的第二个坐标至少等于第一个坐标。两者均位于 $W_+$ 内，而 $E_+$ 的另一半是 $-1$ 的像。所以 $uE_+$ 和 $lE_+$ 是 $W_+$ 中互不相交的子集。设 $r_\pm$ 为 $W_\pm$ 中位于 $Q$ 外部部分的测度。则
$$ \mu(uE_+) + \mu(lE_+) \leq \mu(E_+) + r_+ . $$
由@eq:kazh-transpose$\mu(uE_+) = \mu_{\pi(l)v}(E_+)$，再由@lem:kazh-measure可知，这至少为$\mu(E_+) - \varepsilon$。对$lE_+$也同样成立。合起来
$$ 2\mu(E_+) - 2\varepsilon \leq \mu(E_+) + r_+ , \qquad \text{so} \qquad \mu(E_+) \leq 2\varepsilon + r_+ . $$
在$E_-$上，我们使用$u^{-1}(x, y) = (x - y, y)$和$l^{-1}(x, y) = (x, y - x)$。对于$x \leq 0$，$y > 0$，第一个像满足$|x - y| \geq |y|$，第二个像满足$|y - x| > |x|$。因此，这两个像都是$W_-$中互不相交的子集，并且$\mu(E_-) \leq 2\varepsilon + r_-$。

*矛盾*。不含$0$的环面是$E_+$、$E_-$与$Q$的补集及$r_+ + r_- \leq \varepsilon^2$的并集，因此
$$ 1 = \mu(\mathbb{T}^2 \setminus \{ 0 \}) \leq (2\varepsilon + r_+) + (2\varepsilon + r_-) + \varepsilon^2 \leq 4\varepsilon + 2\varepsilon^2 . $$
但对$\varepsilon = \frac15$而言，右边是$0.88$。
:::

::: figure fig:kazh-torus {fig=g17-kazh-torus width=1.0}
左图：正方形$Q$中的两个双区域。中图：$E_+$在$u$和$l$下的像互不相交，且都在$W_+$中。右图：$E_-$在$u^{-1}$和$l^{-1}$下的像互不相交，且都在$W_-$中。虚线正方形的边长为$1$。
:::

@exr:kazh-explicit把数字$\frac15$改进为$\sin 15^\circ = 0.2588$。

## 三份

当$i \neq j$时，*初等矩阵*$e_{ij}$在对角线上和位置$(i, j)$处的元素为$1$，其余各处的元素为$0$。幂$e_{ij}^k$在该位置的元素为$k$。

每列$j$的两个矩阵$e_{ij}$与$i \neq j$生成一个群$N_j \cong \mathbb{Z}^2$。改变其他两个坐标的矩阵$SL(3, \mathbb{Z})$构成一个群$H_j \cong SL(2, \mathbb{Z})$。对于$j = 3$，乘积为
$$ \begin{pmatrix} g & m \\ 0 & 1 \end{pmatrix} \begin{pmatrix} g' & m' \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} gg' & m + gm' \\ 0 & 1 \end{pmatrix} . $$
所以$N_3H_3 \cong \mathbb{Z}^2 \rtimes SL(2, \mathbb{Z})$，并且$e_{13}, e_{23}, e_{12}, e_{21}$对应于$e_1, e_2, u, l$。换一种坐标顺序，列$1$和$2$也有同样的结果（@fig:kazh-matrices）。每个初等矩阵都属于某一个群$N_j$，这三个副本的生成元就是这六个初等矩阵。

::: figure fig:kazh-matrices {fig=g17-kazh-matrices width=0.95}
$SL(3, \mathbb{Z})$中的三个$\mathbb{Z}^2 \rtimes SL(2, \mathbb{Z})$。列$j$中深色部分属于$N_j$，浅色部分属于$H_j$。
:::

::: definition def:kazh-bounded-generation (有界生成)
如果一个群$G$有$G$的循环子群$C_1, \dots, C_k$（不必互不相同），使得$G = C_1C_2 \cdots C_k$成立，就说它具有**有界生成**。
:::

例如 $\mathbb{Z}^n$具有这一性质。自由群 $F_2$和 $SL(2, \mathbb{Z})$不具备这一性质[@bekka2008, 第4.1节]。对于更大的矩阵，有卡特和凯勒的一个定理，我们不加证明地陈述如下。

::: theorem thm:kazh-carter-keller (卡特和凯勒指出)
$SL(3, \mathbb{Z})$中的每个矩阵至多是$48$个初等矩阵幂$e_{ij}^k$的乘积。
:::

给出这个数目的证明见[@bekka2008, 定理4.1.3]。欧几里得算法给不出这个数，因为它的步数没有上界。

::: theorem thm:kazh-sl3 (SL(3, Z) 具有性质 (T))
设$S$为六个初等矩阵的集合。则$(S, \frac{1}{480})$是$SL(3, \mathbb{Z})$的一个凯泽安对。
:::

::: proof
设$\pi$是一个酉表示，并有单位向量$v$，使得每个$e_{ij}$对它的移动都小于$\frac{1}{480}$。选择$\delta < \frac{1}{96}$，使它们对$v$的移动都不超过$\delta \cdot \frac15$。把$\pi$限制到$N_jH_j$。由关于对$(N_jH_j, N_j)$的@thm:kazh-relative和@lem:kazh-near，$N_j$的每个元素对$v$的移动都不超过$2\delta$。所以对所有$i \neq j$和*所有*$k \in \mathbb{Z}$
$$ \| \pi(e_{ij}^k)v - v \| \leq 2\delta < \frac{1}{48} . $$
由于$\|\pi(gh)v - v\| \leq \|\pi(g)v - v\| + \|\pi(h)v - v\|$，每个$g \in SL(3, \mathbb{Z})$对$v$的移动都不超过$96\delta < 1$（@thm:kazh-carter-keller）。因此由@cor:kazh-bounded，$\pi$有非零的固定向量$\neq 0$。
:::

这是沙洛姆的方法。数字$\frac{1}{480} = 0.0021$与真实值相差很远：计算机证明对同样的六个矩阵给出了$0.3001$[@kalubanowak2018]。

::: check chk:kazh-sl3
1. 哪些测度$\mu_v$属于被$\mathbb{Z}^2$固定的向量$v$？又属于满足$\pi(m)v = e(m \cdot \theta_0)v$的特征向量吗？
2. 如果省略$l$，@thm:kazh-relative的证明会失败在哪里？
3. 将矩阵 $\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$表示为 $u$与 $l$的乘积。它将向量 $E_+$映射到哪个双区域？
:::
