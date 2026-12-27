---
title: CAT(0) 空间
---

::: definition def:catz-space (CAT(0) 空间)
测地空间 $X$ 中的一个三角形是细的，如果对所有边上的点 $u, v$ 及其比较点 $\bar u, \bar v$ 都有 $d(u, v) \leq |\bar u - \bar v|$。**CAT(0) 空间**是每个三角形都是细的测地空间。
:::

这个名字源于格罗莫夫。这些字母代表 Cartan、Alexandrov 和 Toponogov，而 $0$ 是平面的曲率。细不等于窄（@def:hypg-slim）：不存在常数 $\delta$，任意大小的平坦三角形都是允许的。检验这个定义时，一个顶点和一个中点就够了（@fig:catz-cn）。

::: figure fig:catz-cn {fig=g17-catz-cn width=0.95}
$\mathbb{H}^2$的圆盘模型中的一个三角形及其比较三角形。左边的中线$[p, m]$比右边的短。CN 不等式把它的平方与各边的平方相比较。
:::

::: proposition prop:catz-cn (CN 不等式)
对于测地空间$X$，这些陈述是等价的。

1. $X$是一个CAT(0)空间。
2. 对于每一个$p \in X$和每一条测地线$c \colon [0, L] \to X$，函数$s \mapsto d(p, c(s))^2 - s^2$是凸的。
3. 对所有 $p, x, y \in X$ 和每条测地线 $[x, y]$ 的中点 $m$ 都有
$$ d(p, m)^2 \leq \tfrac12 d(p, x)^2 + \tfrac12 d(p, y)^2 - \tfrac14 d(x, y)^2 . $$ {#eq:catz-cn}
:::

::: proof
对于$s = (1 - t)a + tb$我们有$s^2 = (1 - t)a^2 + tb^2 - t(1 - t)(a - b)^2$。因此第2条陈述说明，对于每一点$z$位于测地线$[x, y]$的分数$t$处
$$ d(p, z)^2 \leq (1 - t)\, d(p, x)^2 + t\, d(p, y)^2 - t(1 - t)\, d(x, y)^2 . $$ {#eq:catz-fraction}
由@eq:catz-stewart可知右边为$|\bar p - \bar z|^2$。因此，1 推出 2，而 2 推出 3（取$t = \frac12$）。

*3 推出 *2。* 由 *3 知，函数$f(s) = d(p, c(s))^2 - s^2$满足$f(\frac{a+b}{2}) \leq \frac12 f(a) + \frac12 f(b)$。对$k$归纳，可得对所有分数$t = \frac{j}{2^k}$∈$[0, 1]$，有$f((1 - t)a + tb) \leq (1 - t)f(a) + tf(b)$。由于$f$连续，此式对所有$t \in [0, 1]$成立。

*2 推出 *1。设$u$和$v$是三角形$p, x, y$两边上的点。若两点在同一边上，则$d(u, v) = |\bar u - \bar v|$。因此设$u \in [p, x]$和$v \in [p, y]$，其中$u$是$t$的分点。首先，对顶点$x$和边$[p, y]$用@eq:catz-fraction，得$d(x, v) \leq |\bar x - \bar v|$。接着，对点$v$和测地线$[p, x]$用@eq:catz-fraction，得
$$ d(u, v)^2 \leq (1 - t)\, d(v, p)^2 + t\, d(v, x)^2 - t(1 - t)\, d(p, x)^2 . $$
若用$|\bar v - \bar x|$代替$d(v, x)$，右边不会变小；由@eq:catz-stewart可知它变成为$|\bar u - \bar v|^2$。
:::

不等式@eq:catz-cn是 Bruhat–Tits 的**CN 不等式**。在平面上它是等式。只需对所有$x, y$找到一个中点$m$，使它对所有$p$满足该不等式即可：若$m'$是另一中点，则由$p = m'$得$d(m', m)^2 \leq 0$，故$m' = m$。

下面这个推论很常用。设$p, q, r, s \in X$，并设$m$是$[p, r]$的中点。则$d(q, s)^2 \leq (d(q, m) + d(m, s))^2 \leq 2d(q, m)^2 + 2d(m, s)^2$，且对$q$和$s$分别应用 CN 不等式，得到
$$ d(p, r)^2 + d(q, s)^2 \leq d(p, q)^2 + d(q, r)^2 + d(r, s)^2 + d(s, p)^2 . $$ {#eq:catz-four-points}
在平面中，平行四边形取等号。

::: proposition prop:catz-geodesics (CAT(0) 空间中的测地线)
设$X$是 CAT(0) 空间。

1. $x, y$中的任意两点只由一条测地线$[x, y]$连接。
2. 设$z$和$z'$分别是$[x, y]$和$[x', y']$上参数为$t$的点。则
$$ d(z, z') \leq (1 - t)\, d(x, x') + t\, d(y, y') . $$ {#eq:catz-convex}
3. 因此$z$连续依赖于$x$、$y$和$t$；球是凸的；且$X$可缩。
4. 设$I$是区间，$c \colon I \to X$是局部测地线：每个$s \in I$在$I$中都有一个邻域，使$c$在该邻域上保持距离。则$c$保持所有距离。
:::

::: proof
1. 设$c$和$c'$是从$x$到$y$的测地线。顶点为$p = c'(s)$、边为$c$的三角形，其比较三角形是一条线段。在该比较三角形中，$p$和$c(s)$对应同一个比较点，因此$c'(s) = c(s)$。
2. 当$x = x'$时，这两点位于三角形$x, y, y'$的两条边上。它们对应比较点之间的距离为$t\,d(y, y')$。一般情形可由对角线（@exr:catz-convex-distance）推出。
3. 第一个结论由@eq:catz-convex得出。当$x' = y' = p$时，不等式给出$d(z, p) \leq \max(d(x, p), d(y, p))$，因此$B(p, r)$是凸的。固定$o \in X$，把$(x, t)$映到$[o, x]$上参数为$t$的点。这是从常值映射到恒等映射的同伦。
4. 与3462｜设$I = [0, L]$，这已足够。设$b$是使$c$在$[0, b]$上保持距离的最大数。假设$b < L$。由$b > 0$得$c$在$[b - \epsilon, b + \epsilon]$上保持距离，其中$\epsilon > 0$满足$\epsilon < b$和$b + \epsilon \leq L$。由@prop:catz-cn知函数$f(s) = d(c(0), c(s))^2 - s^2$在该区间上为凸。对$s \leq b$有$0$，故对$s > b$有$f(s) \geq 0$。由此得$d(c(0), c(b + \epsilon)) \geq b + \epsilon$。当$0 \leq s \leq s' \leq b + \epsilon$时，由$c$是局部测地线可知，$c$的三段各自两端之间的距离至多为$s$、$s' - s$和$b + \epsilon - s'$。这三段距离之和至少为$b + \epsilon$，所以三者都取等号，于是$d(c(s), c(s')) = s' - s$。这与$b$的选取矛盾。
:::

集合$C \subseteq X$称为凸集，如果对所有$x, y \in C$都有$[x, y] \subseteq C$。由第 2 部分可知，对于参数区间相同的任意两条测地线，函数$s \mapsto d(c(s), c'(s))$是凸的。

::: proposition prop:catz-examples (例子)
以下空间都是 CAT(0) 空间。

1. 带有内积的实向量空间，因此包括$E^n$，以及所有实希尔伯特空间。
2. 边长为$1$的树，即使有无数条边交于同一个顶点。
3. 双曲平面$\mathbb{H}^2$。
4. 两个 CAT(0) 空间的乘积$X \times Y$，其距离为$d((x, y), (x', y'))^2 = d(x, x')^2 + d(y, y')^2$。
:::

::: proof
1. 线段是测地线；对每个内积空间，@eq:catz-stewart都成立，证明相同。其特殊情形$t = \frac12$就是@eq:catz-cn，并在中点$m = \frac{x + y}{2}$处取等号。
2. 两点$x, y$之间只有一条不拐弯的路径，它就是测地线。设$o$是从$p$到$x$的路径与从$p$到$y$的路径的最后一个公共点。令$a = d(p, o)$、$b = d(x, o)$、$c = d(y, o)$，并设$b \geq c$。设$m$为$[x, y]$的中点，它在$[x, o]$上，且到$o$的距离为$\frac{b - c}{2}$。因此$d(p, m) = a + \frac{b - c}{2}$，且
$$ \tfrac12(a + b)^2 + \tfrac12(a + c)^2 - \tfrac14(b + c)^2 - \bigl( a + \tfrac{b - c}{2} \bigr)^2 = 2ac \geq 0 . $$
3. 设$\mathbb{H}^2$中的一个三角形三边为$a, b, c$，边$c$所对的角为$\gamma$。我们断言$c^2 \geq a^2 + b^2 - 2ab\cos\gamma$。函数$\varphi(w) = \cosh\sqrt w = \sum_{k \geq 0} \frac{w^k}{(2k)!}$在$w \geq 0$上是递增且凸的。因此$h(s) = \varphi(a^2 + b^2 - 2abs)$在$s \in [-1, 1]$上是凸的，且两端处的函数值如$h(\pm 1) = \cosh(a \mp b) = \cosh a \cosh b \mp \sinh a \sinh b$。凸函数在其弦的下方。由$s = \cos\gamma$和@eq:qiso-cosine，
$$ \varphi(a^2 + b^2 - 2ab\cos\gamma) \leq \cosh a \cosh b - \cos\gamma \sinh a \sinh b = \cosh c = \varphi(c^2) , $$
由于$\varphi$递增，结论成立。现设$m$为$[x, y]$的中点，设$\gamma$为$[m, p]$与$[m, x]$之间的夹角。$[m, p]$与$[m, y]$之间的夹角为$\pi - \gamma$。将三角形$p, m, x$与$p, m, y$的两个结论相加，含$\cos\gamma$的项相互抵消，得到@eq:catz-cn。
4. 两条测地线，长度分别为$a$和$b$，以恒定速度$\frac{a}{L}$和$\frac{b}{L}$运行$L = \sqrt{a^2 + b^2} > 0$时间，形成一条长度为$X \times Y$的测地线。因此，$[y, y']$中$[x, x']$与$n$的中点$m$构成一个中点$(m, n)$。$X$与$Y$的CN不等式的和等于$(m, n)$的CN不等式。
:::

因此，两棵树的乘积，以及一棵树与一条直线的乘积，都是 CAT(0)。圆周、球面和最大范数平面不是 CAT(0)，因为其中有些点之间有多条测地线相连。

::: check chk:catz-definition
1. 树中哪些点$p, x, y$使@eq:catz-cn取等号？
2. 设$x, y$是 CAT(0) 空间中的点，满足$d(x, y) = 2$，并设$d(p, x) \leq 1.1$和$d(p, y) \leq 1.1$。$p$到$[x, y]$的中点的距离最大能有多大？
:::
