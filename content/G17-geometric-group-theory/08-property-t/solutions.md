---
title: 答案与解法
---

## 自我检测

::: answer chk:kazh-opening
1. 最大的一个是$\|\pi(3)f_n - f_n\|^2 = \frac6n$。它小于$\frac{1}{100}$当且仅当$n > 600$。
2. 它将$v$移动$|i - 1||v| = \sqrt2\,|v|$。$4$的倍数固定$v$。
3. 平均值$\bar v$是有限和。对于无限群，一般不存在对所有元素的平均。
:::

::: answer chk:kazh-pairs
1. 在没有不动向量的表示中$\neq 0$，元素$1$的作用是$-1$。所以它把$v$移动$2\|v\|$，符合条件的是那些满足$\varepsilon \leq 2$的对。当$m = 2$时，这个数是$\sqrt{2m/(m - 1)}$。
2. 没有向量$v$被移动超过$2\|v\|$。因此当$\varepsilon > 2$时，每个非零向量$\neq 0$都是$(S, \varepsilon)$-不变的，并且在非零空间$\neq 0$上的每个表示都会有一个不动向量$\neq 0$。但在$\ell^2(G)$上由平移作用时，不动向量的正交补是一个没有不动向量的表示，而它不是$0$，因为$\delta_1$在$G \neq 1$下不固定。
3. 由@lem:kazh-near及$\varepsilon = 1$与$\delta = \frac{1}{10}$可得$\|v - Pv\| \leq \frac{1}{10}$。因此$\|Pv\|^2 = 1 - \|v - Pv\|^2 \geq \frac{99}{100}$，且$\|Pv\| \geq 0.994$。
:::

::: answer chk:kazh-first
1. 只有有限多个素数整除有限个矩阵及其逆矩阵各元素的分母。同样的素数足以构成所有乘积，因此带另一个素数$p$的矩阵$e_{12}(\frac1p)$不是它们的乘积。由@thm:kazh-generated可知，该群不具有性质（T）。
2. 它是$\mathbb{Z}/2 \times \mathbb{Z}/3$，有$6$个元素。
3. 它是有限的。作为多项式增长群的有限生成子群，它具有多项式增长，因此是可均的；又因为它是$G$的商群，所以具有性质（T）。
:::

::: answer chk:kazh-affine
1. $b(k) = kw$。点$x$被固定，如果对所有$k$都有$x + kw = x$，所以存在不动点当且仅当$w = 0$。于是所有点都被固定。
2. 中心是中点，且在那里$r = 1 = \varrho$。在$a$处有$r(a) = 2$，且$r(b) = 2$。该不等式表明$4 \leq 8 + 8 - 4 = 12$。
3. $\|u(x) - u(y)\|^2 = 2 - 2e^{-\ln 2} = 1$，所以距离是 $1$。对于 $\|x - y\| \to \infty$，内积 $e^{-\|x - y\|^2/2}$为正且趋近于 $0$。
:::

::: answer chk:kazh-zuk
1. $1 - (-1) = 2$不在$S$中，因此图有两个顶点且没有边。它不连通。
2. $2(2 - \frac{1}{\lambda_1}) = 1$给出$\lambda_1 = \frac23$。
3. 边是$\{ a^{-1}, a \}$、$\{ a^{-1}, b \}$和$\{ b^{-1}, a \}$。因此，该图是路径$b, a^{-1}, a, b^{-1}$带有$\lambda_1 = \frac12$。关系说明了$b = a^{-2}$，所以群是$\mathbb{Z}$。这是@ex:kazh-zuk-first的第二种情况。
:::

::: answer chk:kazh-sl3
1. 如果$\mathbb{Z}^2$固定$v$，则$\mu_v$在点$0$处具有质量$\|v\|^2$，其余地方无质量。对于特征向量，质量位于$\theta_0$。
2. 于是只比较$\mu(lE_+) = \mu_{\pi(u)v}(E_+)$与$\mu(E_+)$，不存在第二个不相交的像。不可能有证明：矩阵$u^k$和$\mathbb{Z}^2$构成无限可解群$G$。由@thm:kazh-amenable的证明，$\ell^2(G)$有几乎不变的向量。用$0$扩充后，它们对$\ell^2(\mathbb{Z}^2 \rtimes SL(2, \mathbb{Z}))$中的相同元素也是几乎不变的。但$\mathbb{Z}^2$是无限的，不固定任何非零函数$\neq 0$。
3. 这个矩阵是$ul$。它将$E_+$映射为$W_+$，因为$l$和$u$将$W_+$映射到自身。
:::

::: answer chk:kazh-expanders
1. $\cos\frac{2\pi}{n} > 0.99$表示$\frac{2\pi}{n} < 0.14154$，因此$n \geq 45$。
2. 至少 $\frac42 \cdot 0.1 \cdot 500 = 100$ 条边。
3. $\mathbb{Z}$没有凯泽丹对。在$\mathbb{Z}/n$上、和为$0$的函数没有非零不动向量$\neq 0$，但没有任何$\varepsilon > 0$对所有$n$都成立。
:::

::: answer chk:kazh-computer
1. $\Delta = 1 - s$和$\Delta^2 = 1 - 2s + s^2 = 2\Delta$。所以$\Delta^2 - \varepsilon\Delta = (2 - \varepsilon)\Delta = \frac{2 - \varepsilon}{2}\Delta^*\Delta$。这是$\varepsilon \leq 2$的平方和。对于$\varepsilon > 2$，在使$s \mapsto -1$的表示中它是负的。
2. 在每个$g$都作用为$1$的表示中，元素$b + R\Delta$是各$b_g$之和。若该和为负，则$b + R\Delta$不是平方和。它从不为正，因为它是各$\xi_i$的系数和的平方之和的相反数。因此仅当每个$\xi_i$的系数和都为$0$时，它才是$0$。
3. $R \leq 10^{-6} \cdot 4^2 \cdot 10^4 = 0.16$.
:::

## 练习题

::: solution exr:kazh-integers
设$M \geq 1$大于所有满足$k \in S$的$|k|$。由于$|e^{ix} - 1| \leq |x|$，每个$k \in S$至多移动$1$的距离$M|\theta|$。取$\theta = \min(1, \frac{\varepsilon}{2M})$。则$M|\theta| < \varepsilon$，所以$v = 1$是$(S, \varepsilon)$-不变的。由于$0 < \theta < 2\pi$，有$e^{i\theta} \neq 1$，而$1 \in \mathbb{Z}$只固定$0$。因此不存在$(S, \varepsilon)$能成为$\mathbb{Z}$的 Kazhdan 对。
:::

::: solution exr:kazh-free
*商。* 映射$F_2 \to \mathbb{Z}$连同$a \mapsto 1$和$b \mapsto 0$是满射。由@cor:kazh-abelian可知$F_2$不具有性质 (T)。

*树。* $F_2$从左作用于其凯莱图，该图是一棵树。从$x$到$xs$、标号为$s \in \{ a, b \}$的边映到从$gx$到$gxs$的边，所以方向保持不变，没有反转。只有$1$固定某个顶点。因此$F_2$不具有性质 FA，由@cor:kazh-fa可知它不具有性质 (T)。
:::

::: solution exr:kazh-complete
设$f$的和为$0$。则$(Af)(x) = \frac{1}{n - 1}\sum_{y \neq x} f(y) = -\frac{f(x)}{n - 1}$。因此$1 - A$的除单重特征值$0$外的所有特征值都是$1 + \frac{1}{n - 1} = \frac{n}{n - 1}$，这就是间隙。对所有$n$，该间隙大于$1$。但一个顶点处的边数$n - 1$没有上界，而在扩张族中，它是固定数$d$。
:::

::: solution exr:kazh-constant-one
$\varepsilon = \sqrt{2(2 - 1)} = \sqrt2$。在完全二分图中，$(Af)(x)$是另一侧上$f$的平均值。因此$A$的秩为$2$，并且它在每侧平均值为$0$的函数上取$0$。常数函数的$A$的特征值是$1$。在一侧取$1$、另一侧取$-1$的函数具有特征值$-1$。因此$1 - A$的特征值为$0$、$1$（重数为$2m - 2 \geq 2$）和$2$，并且$\lambda_1 = 1$。
:::

::: solution exr:kazh-generators
每一个$s \in S$都是$S'$的元素及其逆元的乘积。设$m \geq 1$为一个数，使得对每一个$s \in S$，至多需要$m$个因子。取$\varepsilon' = \frac{\varepsilon}{m}$。设$v$是表示$\pi$的一个$(S', \varepsilon')$-不变向量。一个逆元使$v$移动相同的长度：$\|\pi(t^{-1})v - v\| = \|v - \pi(t)v\|$。对于一个乘积$\|\pi(gh)v - v\| \leq \|\pi(g)v - v\| + \|\pi(h)v - v\|$。因此，每一个$s \in S$使$v$的移动小于$m\varepsilon'\|v\| = \varepsilon\|v\|$。故$\pi$有一个不动向量$\neq 0$。
:::

::: solution exr:kazh-plane
设矩阵$B$的每一行对应一个点，每一列对应一条直线，当点在直线上时，对应位置的元素为$1$。矩阵$BB^{\mathsf T}$中任意两个点对应的元素是经过这两个点的直线数目。因此有$BB^{\mathsf T} = qI + J$，其中矩阵$J$的所有元素均为$1$。其特征值为$q + (q^2 + q + 1) = (q + 1)^2$，对应常数向量，且特征值为$q$，重数为$q^2 + q$。

所有顶点都有$q + 1$个邻点，因此$A = \frac{1}{q + 1}\begin{pmatrix} 0 & B \\ B^{\mathsf T} & 0 \end{pmatrix}$。矩阵$B$是方阵且可逆。若$BB^{\mathsf T}x = \sigma^2x$且$\sigma > 0$、$x \neq 0$，则$\big( x, \pm\frac1\sigma B^{\mathsf T}x \big)$是块矩阵对应于$\pm\sigma$的特征向量。由特征向量组成的正交归一基$x$可以由此得到与图的顶点数一样多的线性无关向量。因此$A$的特征值是$\pm1$，各出现一次，还有$\pm\frac{\sqrt q}{q + 1}$。特征值$1$是单重的，所以图是连通的，并且
$$ \lambda_1 = 1 - \frac{\sqrt q}{q + 1} . $$
不等式$\frac{\sqrt q}{q + 1} < \frac12$等价于$(\sqrt q - 1)^2 > 0$，对所有$q \geq 2$成立。
:::

::: solution exr:kazh-index
由@thm:kazh-generated可知$G$是有限生成的，因此$H$也是（@thm:wmet-finite-index）。由@thm:kazh-delorme-guichardet可知，只需证明$H$具有性质 (FH)。设$\alpha$是$H$在实希尔伯特空间$\mathcal{H}$上的仿射等距作用。

设$\mathcal{K}$是所有映射$f \colon G \to \mathcal{H}$的集合，其中对所有$g \in G$和$h \in H$都有$f(gh) = \alpha(h)^{-1}f(g)$。取$g_1, \dots, g_n$使得$G = g_1H \sqcup \dots \sqcup g_nH$。映射$f \in \mathcal{K}$被值$f(g_1), \dots, f(g_n)$唯一确定，而这些值可以任意选取。因此$\mathcal{K}$是希尔伯特空间$\mathcal{H}^n$的一个副本。

$G$通过$(\gamma f)(x) = f(\gamma^{-1}x)$作用在$\mathcal{K}$上。在$\mathcal{H}^n$的坐标中，设$\gamma^{-1}g_i = g_jh$且$h \in H$。则$(\gamma f)(g_i) = f(g_jh) = \alpha(h)^{-1}f(g_j)$。映射$i \mapsto j$是一个置换。因此$\gamma$置换这$n$个坐标，并对每个坐标施加一个仿射等距。这是$G$在$\mathcal{H}^n$上的仿射等距作用。由于$G$具有性质 (FH)，某个$f \in \mathcal{K}$被$G$固定。则$f$是取值为$z$的常值映射，且对所有$h \in H$有$z = f(h) = \alpha(h)^{-1}f(1) = \alpha(h)^{-1}z$。因此$z$是$\alpha$的一个不动点。
:::

::: solution exr:kazh-one-end
设$G$是无限群且具有性质 (T)。它是有限生成的，因此由@thm:gend-number可知，它有 1 个、2 个或无穷多个端点。无限群没有$0$个端点。

假设$G$有两个端点。由@thm:gend-two可知，它有一个有限指数的子群，同构于$\mathbb{Z}$。由@exr:kazh-index可知，$\mathbb{Z}$具有性质(T)，矛盾。

假设$G$有无穷多个端点。由@thm:bsth-stallings可知，$G$是融合积$A *_C B$，其中$C \neq A$且$C \neq B$，或者是 HNN 扩张。在第一种情形下，@thm:bsth-fa表明$G$不具有性质 FA。HNN 扩张有到$\mathbb{Z}$的满同态，把稳定字母映到$1$，因此同一定理也适用。两种情形都与@cor:kazh-fa矛盾。
:::

::: solution exr:kazh-extension
由@thm:kazh-generated可知，这两个群都是有限生成的。$N$的生成元加上$G$中的一个元素（对应$G/N$的每个生成元）生成$G$。由@thm:kazh-delorme-guichardet可知，只需证明$G$具有性质 (FH)。

设$\alpha$是$G$在$\mathcal{H}$上的仿射等距作用，线性部分为$\pi$。群$N$具有性质 (FH)，因此$N$所固定的点的集合$\mathcal{F}$非空。设$z \in \mathcal{F}$。对$y \in \mathcal{H}$和$n \in N$，有$\alpha(n)y - \alpha(n)z = \pi(n)(y - z)$。所以$y \in \mathcal{F}$当且仅当$y - z$属于$\pi(N)$所固定的向量构成的闭子空间$\mathcal{H}^N$，并且$\mathcal{F} = z + \mathcal{H}^N$。

由于$N$是正规的，$G$把$\mathcal{F}$映到自身：对$y \in \mathcal{F}$，有$\alpha(n)\alpha(g)y = \alpha(g)\alpha(g^{-1}ng)y = \alpha(g)y$。子群$N$在$\mathcal{F}$上的作用是恒等作用，因此$G/N$作用在$\mathcal{F}$上。取$z$作为$\mathcal{F}$的原点。则$\mathcal{F}$是希尔伯特空间$\mathcal{H}^N$，而$G/N$通过$x \mapsto \pi(g)x + (\alpha(g)z - z)$作用在它上面，这是一个仿射等距作用。由$G/N$的性质 (FH)，它有不动点，而这也是$G$的不动点。
:::

::: solution exr:kazh-embedding
设$V$是顶点集，$\varphi \colon V \to \mathcal{H}$，且$m = \frac1n\sum_x \varphi(x)$。我们可以取$\mathcal{H}$的值的有限维张成，并取正交归一的坐标。对每个坐标，因而对$\varphi$本身，
$$ \lambda_1 \sum_x \|\varphi(x) - m\|^2 \leq \frac1d \sum_{\{x,y\}} \|\varphi(x) - \varphi(y)\|^2 , $$
右端是对各边求和。共有$\frac{dn}{2}$条边，每条边的长度在$\mathcal{H}$中至多为$b$。因此右端至多为$\frac{nb^2}{2}$。所以所有配对$(x, y) \in V \times V$上的平均值为
$$ \frac{1}{n^2} \sum_{x,y} \|\varphi(x) - \varphi(y)\|^2 = \frac2n \sum_x \|\varphi(x) - m\|^2 \leq \frac{b^2}{\lambda_1} . $$

在某个顶点距离不超过 $r$ 的范围内，顶点个数最多为 $1 + d + \dots + d^r < d^{r+1} \leq \frac n2$ 个。因此，对于至少一半的所有配对 $d(x, y) > r$，且对这些配对 $\|\varphi(x) - \varphi(y)\| \geq ar$ 成立。平均值至少为 $\frac12a^2r^2$。故得 $\frac12a^2r^2 \leq b^2/\lambda_1$，即不等式 $\frac ba \geq r\sqrt{\lambda_1/2}$。

在扩张族中，$\lambda_1 \geq c$且$d$固定。最大的$r$大约为$\log n/\log d$，所以比值$\frac ba$至少以常数乘以$\log n$的速度增长。没有哪个数对族中所有图都足够大。
:::

::: solution exr:kazh-free-pair
我们沿用@thm:kazh-relative的证明，其中$Q$是满足$|x|, |y| < \frac16$的点的集合。对$|x| \geq \frac16$，有$|e(x) - 1|^2 = 4\sin^2\pi x \geq 1$。因此$\mu(|x| \geq \frac16) \leq \varepsilon^2$，而$Q$的补集的测度至多为$2\varepsilon^2$。

$u^2(x, y) = (x + 2y, y)$和$l^2(x, y) = (x, 2x + y)$在$(x, y) \in Q$上的坐标绝对值小于$\frac36 = \frac12$，因此不会绕环面卷回。对$x > 0$、$y \geq 0$，第一个像的第一个坐标大于第二个坐标，而第二个像中恰好相反。所以$u^2E_+$和$l^2E_+$是$W_+$的不相交子集。对$x \leq 0$、$y > 0$，其逆映射下的像是$(x - 2y, y)$和$(x, y - 2x)$。它们位于$W_-$中，第一个满足$|x - 2y| > |y|$，第二个满足$|y - 2x| > |x|$。因此这些像也不相交。

$u^2$的转置矩阵是$l^2$，因此@eq:kazh-transpose和@lem:kazh-measure像之前一样给出$\mu(E_\pm) \leq 2\varepsilon + r_\pm$，现在还有$r_+ + r_- \leq 2\varepsilon^2$。合起来，
$$ 1 \leq 4\varepsilon + r_+ + r_- + 2\varepsilon^2 \leq 4\varepsilon + 4\varepsilon^2 . $$
对$\varepsilon = \frac15$，右端为$0.96$，矛盾。
:::

::: solution exr:kazh-explicit
*博雷尔集的投影。* 由极化，@lem:kazh-measure给出$\mathbb{T}^2$上的复测度$\mu_{v,w}$，满足$\langle \pi(m)v, w \rangle = \int e(m \cdot \theta) \, d\mu_{v,w}(\theta)$。它们是唯一的，因此$\mu_{v,w}$对$v$线性、对$w$共轭线性，而$\mu_{v,v} = \mu_v$的总质量为$\|v\|^2$。由此，$\mathbb{T}^2$上的每个有界博雷尔函数$f$都给出一个有界算子$E(f)$，满足$\langle E(f)v, w \rangle = \int f \, d\mu_{v,w}$，且$E(\bar f) = E(f)^*$。

我们有 $E(fh) = E(f)E(h)$，如果 $f$ 和 $h$ 是函数 $e(m \cdot \theta)$ 的组合。对于固定的 $h$，这说明测度 $h\mu_{v,w}$ 和 $\mu_{E(h)v,w}$ 对这些函数 $f$ 的积分相同。因此它们相等，且该公式对所有有界Borel函数 $f$ 成立。现在固定这样的 $f$。该公式说明 $f\mu_{v,w}$ 和 $\mu_{v,E(f)^*w}$ 在组合 $h$ 上一致，因此也相等，且该公式对所有 $f$ 和 $h$ 成立。

对于一个博雷尔集 $B$，令 $E(B)$ 为其指示函数的算子。则 $E(B)^2 = E(B) = E(B)^*$，因此 $E(B)$ 是一个正交投影，且 $\|E(B)v\|^2 = \mu_v(B)$。对于不相交的集合，投影的乘积为 $0$，所以向量在这些集合中的分量是正交的。由 @eq:kazh-transpose
$$ E(B)\pi(g) = \pi(g)E(g^{\mathsf T}B) , \qquad \text{so} \qquad \|E(B)\pi(g)v\| = \|E(g^{\mathsf T}B)v\| . $$

*不等式。* 设单位向量 $v$ 被 $e_1, e_2, u, l$ 移动的距离至多为 $\varepsilon < \frac12$，并设 $\mathbb{Z}^2$ 不固定任何向量 $\neq 0$。我们沿用文中的 $Q$ 和 $E_\pm = W_\pm \cap Q$。令 $p_\pm = \|E(E_\pm)v\|$。$Q$的补集的测度至多为 $\varepsilon^2$，所以
$$ p_+^2 + p_-^2 \geq 1 - \varepsilon^2 . $$
设 $w = \pi(l)v - v$，则 $\|w\| \leq \varepsilon$。由于 $l^{\mathsf T} = u$，上述公式代入 $B = E_+$ 和 $B = u^{-1}E_-$ 得到
$$ \begin{aligned} \|E(uE_+)v\| &= \|E(E_+)(v + w)\| \geq p_+ - \|E(E_+)w\| , \\ p_- = \|E(E_-)v\| &= \|E(u^{-1}E_-)(v + w)\| \leq \|E(u^{-1}E_-)v\| + \|E(u^{-1}E_-)w\| . \end{aligned} $$
集合$E_+ \subseteq W_+$和$u^{-1}E_- \subseteq W_-$互不相交，因此$w$中属于它们的部分是正交的，其长度的平方和至多为$\varepsilon^2$。由$\mathbb{R}^2$中的三角不等式
$$ \big( \|E(uE_+)v\|^2 + \|E(u^{-1}E_-)v\|^2 \big)^{1/2} \geq (p_+^2 + p_-^2)^{1/2} - \varepsilon \geq \sqrt{1 - \varepsilon^2} - \varepsilon > 0 . $$
同样的情形也适用于$lE_+$和$l^{-1}E_-$与$\pi(u)$。四个集合$uE_+$、$lE_+$、$u^{-1}E_-$、$l^{-1}E_-$互不相交。所以
$$ 1 \geq 2\big( \sqrt{1 - \varepsilon^2} - \varepsilon \big)^2 . $$

*角度。* 设 $\varepsilon = \sin\varphi$，其中 $0 \leq \varphi < 30^\circ$。则 $\sqrt{1 - \varepsilon^2} - \varepsilon = \cos\varphi - \sin\varphi = \sqrt2\cos(\varphi + 45^\circ)$。由不等式得 $\cos(\varphi + 45^\circ) \leq \frac12$，所以 $\varphi \geq 15^\circ$。

现在设 $v$ 是一个 $(S, \sin 15^\circ)$-不变的单位向量。$S$ 中有限多个元素把它移动的距离至多为某个 $\varepsilon < \sin 15^\circ$。所以 $\mathbb{Z}^2$ 固定一个向量 $\neq 0$。[@shalom1999] 中的数是 $\frac{1}{10}$。
:::

::: solution exr:kazh-frobenius
*最好的数。* $\Delta$ 在 $\mathbb{R}[G]$ 上作乘法的矩阵是对称的，并且与从另一侧的乘法可交换。如果 $\varepsilon$ 不超过它的最小正特征值 $\varepsilon_0$，则 $c = \Delta^2 - \varepsilon\Delta$ 的矩阵是半正定的。它的平方根是这个矩阵的多项式，所以是在 $\mathbb{R}[G]$ 中由元素 $q = q^*$ 作乘法，并且满足 $c = q^*q$。如果 $\varepsilon > \varepsilon_0$，则 $c$ 在该表示中有负特征值，所以它不是平方和。程序给出 $\varepsilon_0 = 1.835752$。

我们可以手动验证这一点。除了形如$a \mapsto 1$的表示外，还有$0$和$4 - 2 - 2\cos\frac{2\pi}{3} = 3$，以及两个维数为$3$的表示。存在一个$a$，其对角线元素为$\zeta, \zeta^2, \zeta^4$，对应于$\zeta = e^{2\pi i/7}$或其逆矩阵，而$t$则交换坐标。因此得到$t + t^{-1} = J - I$，以及$\Delta = 5 - (C + J)$，其中包含对角矩阵$C$，其元素为$2\cos\frac{2\pi j}{7}$，对应于$j = 1, 2, 4$。这些数是$h(y) = y^3 + y^2 - 2y - 1$的根。$C + J$的特征多项式为$h(y) - h'(y) = y^3 - 2y^2 - 4y + 1$，其最大根为$3.164248$，且$\varepsilon_0 = 5 - 3.164248$。

*证书。* 函数 `Certificate` 给出

| 分母 | $10^2$ | $10^3$ | $10^6$ |
|---|---|---|---|
| $\varepsilon'$ | 0.0864 | 1.6859 | 1.8348 |

这三种都是使用精确分数的证明。因此，即使只用两位小数也能证明性质 (T)，只是常数较差。有限群本来就有这个性质。对无限群，把同样的步骤与搜索程序结合也适用。
:::

::: solution exr:kazh-lean-gap
这个不等式等价于 $\sqrt2 < \frac32$，且这是因为 $(\frac32)^2 = \frac94 > 2$。

```lean
theorem seven_generators_gap : (1 : ℝ) / 2 < 1 - √2 / 3 := by
  have h : √2 < 3 / 2 := (Real.sqrt_lt' (by norm_num)).mpr (by norm_num)
  linarith
```
:::
