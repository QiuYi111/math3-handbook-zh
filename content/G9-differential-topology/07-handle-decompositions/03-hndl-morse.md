---
title: 从函数到柄，再回到函数
---

@thm:mrse-cell 在同伦意义下比较两个子水平集。借助 @lem:hndl-recognition，同样的图给出一个微分同胚。

## 一个临界点是一个柄

::: theorem thm:hndl-morse (越过临界水平) {lean="none: Mathlib has no Morse functions"}
设 $f$ 是 $n$ 维流形 $X$ 上的莫尔斯函数，具有类梯度向量场 $\xi$，并设 $a < c < b$。设 $f^{-1}([a, b])$ 是紧的，且 $f^{-1}(a)$ 不与 $\partial X$ 相交。集合 $f^{-1}([a, b])$ 可能包含 $\partial X$ 的一些连通分支：在这些分支上 $f = b$，且在它们附近 $f \leq b$；它不与 $\partial X$ 的其他连通分支相交。设 $f^{-1}([a, b])$ 中的所有临界点 $p_1, \dots, p_k$ 都落在水平集 $c$ 上。设 $\lambda_i$ 是 $p_i$ 的指数。

1. $X_b$微分同胚于$X_a$，带有索引为$\lambda_1, \dots, \lambda_k$的$k$个柄。这些柄同时附着于$f^{-1}(a)$上，附着区域互不相交。该微分同胚可以在$f^{-1}([a, b])$的一个给定邻域外选择为恒等映射。
2. 柄$h_i$的附着球面是下降圆盘的边界$S_-(p_i)$。腰圆映射到上升圆盘的边界$S_+(p_i)$。
:::

::: proof
*柄。* 在点 $p_i$ 处取互不相交的莫尔斯坐标卡，满足 $\xi = (-\mathbf{x}, \mathbf{y})$，并取 $\varepsilon > 0$，使得每个坐标卡包含球 $|\mathbf{x}|^2 + |\mathbf{y}|^2 \leq 3\varepsilon$，且 $a < c - \varepsilon$，$c + \varepsilon < b$。在 $p_i$ 的坐标卡中，令
$$ h_i(x, y) = (\mathbf{x}, \mathbf{y}) = \Bigl( \sqrt{\varepsilon \bigl( 1 + \tfrac12 |y|^2 \bigr)} \; x , \ \sqrt{\varepsilon/2} \; y \Bigr) . $$ {#eq:hndl-morse-model}
在$D^{\lambda_i} \times D^{n - \lambda_i}$上我们有$|\mathbf{x}|^2 + |\mathbf{y}|^2 \leq 2\varepsilon$，所以$h_i$是这个乘积邻域的嵌入。$f$的值是
$$ f(h_i(x, y)) = c - |\mathbf{x}|^2 + |\mathbf{y}|^2 = c - \varepsilon - \varepsilon \bigl( 1 + \tfrac12 |y|^2 \bigr) \bigl( |x|^2 - 1 \bigr) . $$ {#eq:hndl-morse-level}
所以 $f \leq c - \varepsilon$ 恰好当 $|x| \geq 1$ 时成立。这就是 @eq:hndl-inside 对 $W = X_{c - \varepsilon}$ 的条件。在柄中 $f \leq c + \varepsilon/2$，所以这些柄位于 $Y = X_{c + \varepsilon}$ 的内部。图 @fig:hndl-cross 展示了这一区域。

*向量场。* 集合 $K = \overline{Y \setminus Z}$ 包含在 $f^{-1}([c - \varepsilon, c + \varepsilon])$ 中，所以它是紧的。临界点是柄的内点，所以 $\xi f > 0$ 在 $K$ 的一个邻域上成立。我们取 $\eta = \xi$ 和 $g = f$。向量场 $\xi$ 指向 $W$ 外，也指向 $Y$ 外，因为 $f$ 增大。沿它 $|\mathbf{y}|^2$ 以速度 $2|\mathbf{y}|^2 > 0$ 增大，所以它指向柄外。由 @lem:hndl-recognition，$X_{c+\varepsilon}$ 是 $X_{c-\varepsilon}$ 加上柄 $h_1, \dots, h_k$。如果 $X$ 有边界，则它不与 $K$ 相交，因为 $a < c - \varepsilon$ 且 $c + \varepsilon < b$。所以我们在 $X \setminus \partial X$ 中或在稍大的流形中应用该引理。

*其他水平。* 由 @thm:mrse-regular-interval，$a$ 与 $c - \varepsilon$ 之间以及 $c + \varepsilon$ 与 $b$ 之间的部分是沿 $\xi$ 的流线的乘积。因此 $X_b \cong X_{c + \varepsilon}$，且存在从 $X_{c-\varepsilon}$ 到 $X_a$ 的微分同胚，它沿流线把 $f^{-1}(c - \varepsilon)$ 移到 $f^{-1}(a)$。我们把它用于 @lem:hndl-side 的第 3 部分。

*第二部分。* $h_i$ 的核心是 $\{ \mathbf{y} = \mathbf{0}, |\mathbf{x}|^2 \leq \varepsilon \}$。由 @prop:mrse-discs 的证明，这是 $D_-(p_i)$ 中高于水平 $c - \varepsilon$ 的部分，且过其边界的流线终止于 $S_-(p_i)$。余核 $\{ \mathbf{x} = \mathbf{0}, |\mathbf{y}|^2 \leq \varepsilon/2 \}$ 是 $D_+(p_i)$ 的一部分。@lem:hndl-recognition 的微分同胚沿流线移动它的边界，这些流线终止于 $S_+(p_i)$。
:::

::: figure fig:hndl-cross {fig=g9-hndl-cross width=0.9}
在临界点附近、位于$c - \varepsilon$和$c + \varepsilon$之间的区域，带有@eq:hndl-morse-model的柄体，以及$\xi$的流线。水平轴是$\mathbf{x}$，垂直轴是$\mathbf{y}$。流线从下方部分和柄体出发，填满该区域其余部分，直至高度$c + \varepsilon$。
:::

## 柄分解

::: definition def:hndl-decomposition (柄分解) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
设$W$为一个紧致流形，带有$\partial W = V \sqcup V'$，其中$V$和$V'$是若干连通分支的并集，可能为空。$W$相对于$V$的**柄分解**由若干流形构成
$$ V \times [0, 1] \cong W_0 \subset W_1 \subset \dots \subset W_m \cong W . $$
这里$W_j$通过在上边界$\partial_+W_{j-1} = \partial W_{j-1} \setminus V$上附加一个柄得到$W_{j-1}$，且微分同胚在$V = V \times 0$上为恒等映射。对于$V = \emptyset$，我们有$W_0 = \emptyset$，并称这是$W$的一个柄分解。
:::

::: corollary cor:hndl-existence (柄分解的存在性) {lean="none: Mathlib has no Morse functions"}
设$W$为紧致流形，且$\partial W = V \sqcup V'$如上所述。则$W$相对于$V$存在柄分解。对每个如@cor:mrse-cobordism所述的Morse函数$f \colon W \to [0, 1]$，都存在一个Morse函数，其每个指标为$\lambda$的临界点对应一个$\lambda$-柄，并按临界值的大小顺序排列。
:::

::: proof
由@cor:mrse-cobordism得到$f$。设$c_1 < \dots < c_m$为临界值，并在$(0, 1)$中选取正则值$a_0 < c_1 < a_1 < \dots < c_m < a_m$。由@thm:mrse-regular-interval得$W_{a_0} \cong V \times [0, a_0]$；由$W_{a_m} \cong W$得：可通过在$V$上为恒等映射的映射得到。由@thm:hndl-morse，$W_{a_j}$是$W_{a_{j-1}}$附加一个柄所得。
:::

逆命题也成立。

::: proposition prop:hndl-function (从柄到函数) {lean="none: Mathlib has no Morse functions"}
设$W$相对于$V$有柄分解，其柄为$h_1, \dots, h_m$，指标为$\lambda_1, \dots, \lambda_m$。则存在Morse函数$f \colon W \to [0, m + 1]$和$f$的类梯度向量场$\xi$，满足$f^{-1}(0) = V$和$f^{-1}(m + 1) = V'$，并具有以下性质：临界点为$p_1, \dots, p_m$，其函数值为$f(p_j) = j$，指标为$\lambda_j$。集合$\{ f \leq j + \tfrac12 \}$在微分同胚意义下等于$W_j$。由@thm:hndl-morse在$p_j$处给出的柄，其附着球面和标架与$h_j$相同。
:::

::: proof
*领域上的一个柄。* 设$N = \partial_+W_{j-1}$，设$\varphi \colon S^{\lambda-1} \times D^{n-\lambda} \to N$为$h = h_j$的附着映射，设$P = (N \times [-1, 0]) \cup_\varphi h$，沿$N \times 0$粘合。用$s$表示$[-1, 0]$中的坐标，并在@lem:hndl-side中使用领域$\kappa(q, s') = (q, -s')$。因此在附着区域附近，@eq:hndl-brick-coordinates的坐标是$s$和$t$，其中$s = 1 - |x|^2$和$t = |y|^2 - 1$在柄上。选取$N$上的光滑函数$\beta \geq 0$，满足$\beta(\varphi(u, y)) = |y|^2$，且在$C$另一侧的$C$附近满足$\beta = 1 + t$。设
$$ F_0 = -|x|^2 + |y|^2 \ \text{ on } h , \qquad F_0 = s - 1 + \beta \ \text{ on } N \times [-1, 0] . $$ {#eq:hndl-glued-function}
在$\varphi(S^{\lambda-1} \times D^{n-\lambda})$附近，两个公式都是$s + t$。因此$F_0$在$P$上除棱$C$外是光滑的。它唯一的临界点是$h$的中心，因为在$N \times [-1, 0]$上$\partial F_0/\partial s = 1$。它是非退化的，指标为$\lambda$。

*向量场。* 在$h$上令$\xi = (-x, y)$。则$\xi s = 2(1 - s)$，且$\xi t = 2(1 + t)$。在$N \times [-1, 0]$上令$\xi = 2(1 - s) \, \partial/\partial s + \zeta$，其中$\zeta$是附着区域上的向量场$y \, \partial/\partial y$，在附着区域之外是向量场$2(1+t) \, \partial/\partial t$乘以一个函数，该函数在$C$附近为$1$，且在$C$附近有支集。则$\zeta\beta \geq 0$，因此在$h$的中心之外$\xi F_0 > 0$。向量场$\xi$在$C$之外光滑。它在$C$之外的上边界处指向$P$外部，并沿$N \times \{-1\}$指向$P$内部。

*光滑边界。* 如同@lem:hndl-recognition证明中的第2步，$P$微分同胚于$P$的一部分$P_\delta$，该部分不与$C$相交，其上边界与$\xi$横截。该微分同胚在$P$的上边界之外为恒等映射。在$P_\delta$上，$F_0$和$\xi$都是光滑的。

*边界值取常数。* 设$(q, r)$，其中$-\varepsilon \leq r \leq 0$是$P_\delta$上边界附近的坐标，使得边界上$r = 0$，且$\xi = \partial/\partial r$。选取$M > \varepsilon + \max |F_0|$和光滑函数$\mu(r)$，满足$\mu' \geq 0$，且该函数在$-\varepsilon$附近为$0$，在$0$附近为$1$。在该处将$F_0$替换为
$$ F = (1 - \mu) F_0 + \mu \cdot (M + r) , \qquad \xi F = (1 - \mu) \, \xi F_0 + \mu + \mu' \cdot (M + r - F_0) > 0 . $$ {#eq:hndl-level-top}
靠近边界时$F = M + r$。用同样的方法在下边界附近构造$F = -M + r'$，其中$r' \geq 0$是沿$\xi$从下边界起算的时间。于是$F$是$P_\delta \cong P$上的Morse函数，只有一个临界点；$\xi$对它是类梯度的；$F$在两个边界上都是常数。该临界点的下降盘由核心以及从$\varphi(u, 0)$垂直向下的直线构成，因为那里$\zeta = 0$。因此其边界是附着球面。由@thm:hndl-morse给出的柄的标架由坐标卡中的坐标$\mathbf{y}$给出，如同$h$的情形。

*所有柄。* 从$W_{j-1}$上切去一个领域。则$W_j$由$W_{j-1}$与$P$的一个拷贝$P_j$沿$\partial_+W_{j-1}$粘合而成。在$P_j$上，将$F$与$\mathbb{R}$的一个递增微分同胚复合，使函数值从$j - \frac12$变到$j + \frac12$，临界值为$j$，且两端附近$F$都是一个常数加$r$。在$W_0 = V \times [0, 1]$上，取由第二坐标定义的从$0$到$\frac12$的函数，使它在顶端附近具有同样的形式，并在末端添加一个函数值从$m + \frac12$到$m + 1$的领域。我们用$\xi$的流线作为边界附近的领域。这样，函数和向量场就拼接成光滑的。
:::

::: example ex:hndl-spheres (球面与射影空间)
$S^n$上的高度函数有两个临界点，指标分别为$0$和$n$。因此$S^n$由一个0-柄和一个$n$-柄组成：两个球沿边界粘合。由@ex:mrse-rpn定义的函数在$\mathbb{R}P^2$上有一个指标为$0, 1, 2$的临界点，每个指标各一个。该1-柄必须是带半扭转的条带。带上平直条带的圆盘有两个边界圆周，一个盖子无法同时封住这两个圆周。这与第7.1节的表格一致。

由@ex:mrse-torus定义的环面上的函数，其临界点指标为$0, 1, 1, 2$。在$\mathbb{C}P^n$上存在指标为$0, 2, 4, \dots, 2n$的函数（@ex:mrse-cpn）。因此，在这种分解中，$\mathbb{C}P^n$没有奇数指标的柄。
:::

由@lem:hndl-core，每个柄都附着上一个胞腔。因此就同伦而言，$W$是在$V$上为每个$\lambda$-柄附着上一个$\lambda$-胞腔所得。特别地，
$$ \chi(W) = \chi(V) + \sum_{\lambda=0}^{n} (-1)^\lambda c_\lambda , $$ {#eq:hndl-euler}
其中$c_\lambda$是$\lambda$-柄的个数。

::: check chk:hndl-morse
1. 为什么需要带因子的@eq:hndl-morse-model中的因子$1 + \frac12|y|^2$，而不是乘积$\{ |\mathbf{x}|^2 \leq \varepsilon, |\mathbf{y}|^2 \leq \varepsilon/2 \}$？
2. $f$的局部极大值处对应的是哪个柄？水平集会怎样变化？
3. 一个配边没有柄。它是什么？
4. @cor:hndl-existence中各柄的顺序是否依赖于$f$？
:::
