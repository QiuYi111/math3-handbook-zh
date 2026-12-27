---
title: 勒贝格微分定理
---

由@eq:ldiff-average-error，当$|f(y) - f(x)|$在小球上的平均值趋于$0$时，平均值在$x$处收敛。这样的点有个名称。

::: definition def:ldiff-lebesgue-point (勒贝格点)
设$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$。若下列条件成立，则点$x$是$f$的**勒贝格点**：
$$ \lim_{r \to 0} \frac{1}{m(B(x, r))} \int_{B(x, r)} |f(y) - f(x)| \, dy = 0 . $$ {#eq:ldiff-lebesgue-point}
:::

由@eq:ldiff-average-error可知，$f$的每个连续点都是勒贝格点，且在勒贝格点处$A_r f(x) \to f(x)$。对于$f = \mathbf{1}_{[0, 1]}$，当$r \le 1$时，$|f(y) - f(0)|$在$B(0, r)$上的平均值为$\frac12$，所以$0$不是勒贝格点。

::: theorem thm:ldiff-lebesgue-differentiation (勒贝格微分定理)
设$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$。则$\mathbb{R}^n$中几乎每个点都是$f$的勒贝格点。特别地
$$ \lim_{r \to 0} \frac{1}{m(B(x, r))} \int_{B(x, r)} f \, dm = f(x) \qquad \text{for almost every } x . $$ {#eq:ldiff-differentiation}
:::

这就是**勒贝格微分定理**。证明思路见@fig:ldiff-proof。写$f = g + h$，其中$g$连续，$\lVert h \rVert_1$很小。函数$g$不会带来麻烦。函数$h$只可能在测度很小的集合上很大，极大不等式对其平均值也给出了同样的结论。

::: figure fig:ldiff-proof {fig=n6-ldiff-proof width=0.95}
左图：定义在$[0, 1]$上的八级阶梯函数$f$（墨色），以及连续函数$g$，满足$\lVert f - g \rVert_1 \approx 0.046$（强调色），它在跳跃点附近的短区间上是线性的。右图：$|h| = |f - g|$（墨色）与$Mh$（强调色）。满足$Mh > \alpha$且$\alpha = 0.2$的点构成粗线段，总长度约为$0.08$，低于上界$3 \lVert h \rVert_1 / \alpha = 0.69$。在这些线段之外，$f$的平均值接近$g$的平均值。
:::

::: proof
对$x \in \mathbb{R}^n$，令
$$ \Omega f(x) = \limsup_{r \to 0} \frac{1}{m(B(x, r))} \int_{B(x, r)} |f(y) - f(x)| \, dy , $$
于是，当$\Omega f(x) = 0$时，$x$是勒贝格点。对于$|x| < R$和$r < 1$，球$B(x, r)$位于$B(0, R + 1)$内，所以$\Omega f = \Omega (f \mathbf{1}_{B(0, R+1)})$在$B(0, R)$上成立。可数个零测集的并是零测集，因此只需对每个$f \mathbf{1}_{B(0, R+1)}$、在$R = 1, 2, \dots$属于$L^1(\mathbb{R}^n)$时证明该定理。所以设$f \in L^1(\mathbb{R}^n)$。

设$\varepsilon > 0$。由@thm:lsp-dense，存在紧支集的连续函数$g$，满足$\lVert f - g \rVert_1 < \varepsilon$。令$h = f - g$。由@eq:ldiff-average-error，$\Omega g = 0$处处成立。由于$|f(y) - f(x)| \le |g(y) - g(x)| + |h(y)| + |h(x)|$，
$$ \Omega f(x) \le \Omega g(x) + Mh(x) + |h(x)| = Mh(x) + |h(x)| . $$
设$\alpha > 0$。若$\Omega f(x) > 2\alpha$，则$Mh(x) > \alpha$或$|h(x)| > \alpha$。由@thm:ldiff-maximal-inequality和@prop:lint-markov，集合$\{ \Omega f > 2\alpha \}$包含于一个可测集，其测度至多为
$$ \frac{3^n}{\alpha} \lVert h \rVert_1 + \frac{1}{\alpha} \lVert h \rVert_1 < \frac{(3^n + 1) \varepsilon}{\alpha} . $$
这对每个$\varepsilon > 0$成立，所以$\{ \Omega f > 2\alpha \}$是零测集，且是勒贝格可测的。对$\alpha = 1, \frac12, \frac13, \dots$取这些集合的并，得到零测集$\{ \Omega f > 0 \}$。由@eq:ldiff-average-error，极限@eq:ldiff-differentiation在每个勒贝格点处成立。
:::

当$f$在零测集上改变时，平均值不变，但@eq:ldiff-lebesgue-point中的值$f(x)$会变。该定理还给出$|f| \le Mf$几乎处处成立。当$\mathbb{R}$时，它就是@rem:riem-milestone的陈述。

对于指示函数，该定理涉及集合的内容。

::: definition def:ldiff-density-point (密度点)
设$E \subseteq \mathbb{R}^n$可测。如果下列条件成立，则点$x$是$E$的**密度点**：
$$ \lim_{r \to 0} \frac{m(E \cap B(x, r))}{m(B(x, r))} = 1 . $$
:::

::: theorem thm:ldiff-density (勒贝格密度定理)
设$E \subseteq \mathbb{R}^n$可测。则$E$中几乎每个点都是$E$的密度点，且在几乎每个点$x \notin E$处，比值$m(E \cap B(x, r)) / m(B(x, r))$趋于$0$。
:::

::: proof
函数$\mathbf{1}_E$是局部可积的，且$A_r \mathbf{1}_E(x)$是比值。应用@thm:ldiff-lebesgue-differentiation。
:::

所以可测集不能均匀分布。没有可测集$E \subseteq \mathbb{R}$能对所有区间$I$满足$m(E \cap I) = \frac12 m(I)$（@exr:ldiff-half-density）。@ex:omeas-fat-cantor-intervals中的胖康托集不含任何区间，但它的几乎所有点都是密度点。在边界点处，比值可能趋于$0$与$1$之间的某个数，如@fig:ldiff-density所示。

::: figure fig:ldiff-density {fig=n6-ldiff-density width=0.95}
左图：一个等边三角形$E$，在其内部一点、一边上一点、一个顶点以及外部一点周围放置半径为$r = 0.15$的圆盘。右图：这四个点对应的比值$m(E \cap B(x, r)) / m(B(x, r))$与$r$的关系，每个点以对应颜色表示。当$r \to 0$趋近于$1$时，$\frac12$、$\frac16$和$0$。顶点处的角度为$\frac{\pi}{3}$，是整个角度的六分之一。
:::

::: check chk:ldiff-theorem
1. 求$f = \mathbf{1}_{[0, 1]}$在$\mathbb{R}$上的勒贝格点。
2. 设$f = \mathbf{1}_{\mathbb{Q}}$。$0$是$f$的勒贝格点吗？对于几乎处处等于$f$的函数$0$，哪些点是它的勒贝格点？
3. 证明中在哪里用到了$g$的连续性，又在哪里用到了$\lVert h \rVert_1$很小？
:::
