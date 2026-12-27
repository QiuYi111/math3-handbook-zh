---
title: 映射的哈特曼-格罗布曼定理
---

在鞍点附近，映射的轨道会偏离其线性部分的轨道，如@fig:hgr-opening所示，但整体模式不变。本节证明，存在一个同胚把一种模式映到另一种模式。证明采用 Pugh 的简短论证 [@pugh1969]。它处理定义在整个$\mathbb{R}^n$上、与线性映射相差一个有界小项的映射，并把共轭作为压缩映射的不动点求出。

::: theorem thm:hgr-hartman-grobman (映射的 Hartman-Grobman 定理)
设$f$是从$\mathbb{R}^n$的一个开集到$\mathbb{R}^n$的$C^1$映射，且具有双曲不动点$p$，令$A = Df(p)$。存在$p$的开邻域$U$和$0$的开邻域$V$，以及一个同胚$h \colon U \to V$，满足$h(p) = 0$且
$$ h(f(x)) = A \, h(x) \qquad \text{for all } x \in U \text{ with } f(x) \in U . $$ {#eq:hgr-conjugacy}
:::

证明分四步。第一步，把$f$截断，使它在整个$\mathbb{R}^n$上成为$A$的小扰动。第二步，写出$h = I + u$，把@eq:hgr-conjugacy化为 Banach 空间中关于$u$的不动点方程。第三步，用压缩映射原理求解。第四步，由解的唯一性证明$h$是同胚。

## 第一步：截断

把$p$移到$0$，写成$f(x) = Ax + F(x)$，其中$F(0) = 0$，$DF(0) = 0$。取函数$\chi$定义在$[0, \infty)$上，满足当$s \le 1$时$\chi(s) = 1$，当$s \ge 2$时$\chi(s) = 0$，两者之间取$\chi(s) = 1 - 3(s - 1)^2 + 2(s - 1)^3$。它是$C^1$的，且$|\chi'| \le \frac32$。

::: proposition prop:hgr-cutoff (截断)
对每个$\delta > 0$，存在$r > 0$具有如下性质。设$\tilde F(x) = \chi(\lVert x \rVert_2 / r) F(x)$，在半径为$2r$的球外延拓为$0$。则在半径为$r$的球上$\tilde F = F$，$\tilde F(0) = 0$，并且$\tilde F$在$\mathbb{R}^n$上有界，其 Lipschitz 常数为$\delta$。
:::

::: proof
这里使用欧几里得范数$\lVert \cdot \rVert_2$。令$\eta(r) = \sup \{ \lVert DF(x) \rVert : \lVert x \rVert_2 \le 2r \}$；由于$DF$连续且$DF(0) = 0$，当$r \to 0$时它趋于$0$。在半径为$2r$的球上，中值不等式给出$\lVert F(x) \rVert_2 \le \eta(r) \lVert x \rVert_2 \le 2r \, \eta(r)$。由乘积法则，对$0 < \lVert x \rVert_2 < 2r$有
$$ \lVert D\tilde F(x) \rVert \le \frac{|\chi'|}{r} \lVert F(x) \rVert_2 + \chi \, \lVert DF(x) \rVert \le \frac{3}{2r} \cdot 2r \, \eta(r) + \eta(r) = 4 \eta(r) , $$
而在外部$D\tilde F = 0$。所以$\tilde F$是$C^1$的，且处处有$\lVert D\tilde F \rVert \le 4 \eta(r)$，中值不等式给出 Lipschitz 常数$4 \eta(r)$。选取$r$使$4 \eta(r) \le \delta$。估计$\lVert \tilde F \rVert_2 \le 2r \eta(r)$处处成立。
:::

映射$\tilde f = A + \tilde F$在$0$附近与$f$一致，在远处与$A$一致（@fig:hgr-cutoff）。换用不同范数，Lipschitz 常数至多相差一个固定倍数，所以可以要求在$A$的适配范数下 Lipschitz 常数为$\delta$。

::: figure fig:hgr-cutoff {fig=n10-hgr-cutoff panels=2 width=1.0}
(a) 截断函数$\chi$。(b) 映射$f(x, y) = (x/2, 2y + x^2)$的$f(x, 0) = (x/2, x^2)$的第二个坐标，以及取$r = 0.5$时的截断映射$\tilde f$的第二个坐标；后者在$|x| \le 0.5$上与$f$一致，在$|x| \ge 1$上与线性部分一致。
:::

## 第二步：共轭所满足的方程

从现在起，$A$是双曲的，$\lVert \cdot \rVert$是@thm:hgr-adapted-norm中取常数$\lambda < 1$的适配范数，$x_s$和$x_u$分别是$x$在$E^s$和$E^u$中的分量。设$C_b$是满足$\lVert u \rVert_\infty = \sup_x \lVert u(x) \rVert$的有界连续映射$u \colon \mathbb{R}^n \to \mathbb{R}^n$构成的空间。对每个坐标应用@thm:nsp-ck-banach可知，它是一个 Banach 空间。

::: lemma lem:hgr-perturbation-homeomorphism (小扰动是同胚)
设$F \colon \mathbb{R}^n \to \mathbb{R}^n$具有Lipschitz常数$\delta$，且满足$\delta \lVert A^{-1} \rVert < 1$。则$f = A + F$是$\mathbb{R}^n$上的同胚。
:::

::: proof
方程$f(x) = z$即$x = A^{-1}(z - F(x))$。右端在$x$中是压缩映射，压缩常数为$\lVert A^{-1} \rVert \delta < 1$，所以由@thm:cmap-banach可知它恰有一个解$x = f^{-1}(z)$。若$x = f^{-1}(z)$，$x' = f^{-1}(z')$，则$\lVert x - x' \rVert \le \lVert A^{-1} \rVert (\lVert z - z' \rVert + \delta \lVert x - x' \rVert)$，所以$f^{-1}$是 Lipschitz 映射，常数为$\lVert A^{-1} \rVert / (1 - \lVert A^{-1} \rVert \delta)$。
:::

证明的核心是一个关于$A$的两个扰动同时成立的命题。

::: lemma lem:hgr-unique (扰动的共轭关系)
存在$\delta_0 > 0$具有如下性质。设$F$和$G$是$\mathbb{R}^n$上的有界连续映射，在适配范数下的 Lipschitz 常数不超过$\delta \le \delta_0$，且$f = A + F$，$g = A + G$。则恰有一个$u \in C_b$，使得$h = I + u$满足
$$ h \circ f = g \circ h . $$ {#eq:hgr-two-maps}
:::

::: proof
取$\delta_0 > 0$使$\delta_0 \lVert A^{-1} \rVert < 1$，$\lambda + \delta_0 < 1$。由@lem:hgr-perturbation-homeomorphism知$f$是同胚。令$h = I + u$，则@eq:hgr-two-maps的两边分别是$Ax + F(x) + u(f(x))$和$Ax + Au(x) + G(x + u(x))$，所以该方程即
$$ A \, u(x) = u(f(x)) + F(x) - G(x + u(x)) . $$
记$\Phi(u)(x) = F(x) - G(x + u(x))$，它是一个有界连续映射，并把方程按$E^s$和$E^u$中的分量拆开。在$E^u$上用$A^{-1}$；在$E^s$上把$x$换成$f^{-1}(x)$。方程变为$u = T(u)$，其中
$$ T(u)_s = A \, u_s \circ f^{-1} - \Phi(u)_s \circ f^{-1}, \qquad T(u)_u = A^{-1} \big( u_u \circ f + \Phi(u)_u \big) . $$ {#eq:hgr-operator}
两部分都有界且连续，所以$T$把$C_b$映到自身。对$u, v \in C_b$中的$\lVert \Phi(u)(x) - \Phi(v)(x) \rVert \le \delta \lVert u(x) - v(x) \rVert$，投影算子的范数至多为$1$。于是由@eq:hgr-adapted得
$$ \lVert T(u)_s - T(v)_s \rVert_\infty \le (\lambda + \delta) \lVert u - v \rVert_\infty , \qquad \lVert T(u)_u - T(v)_u \rVert_\infty \le \lambda (1 + \delta) \lVert u - v \rVert_\infty . $$
两个常数都小于$1$。所以$T$是$C_b$上的压缩映射，由@thm:cmap-banach恰有一个不动点。
:::

## 第三步：共轭是同胚

::: proof (@thm:hgr-hartman-grobman的证明)
设$\delta \le \delta_0$，令$\tilde f = A + \tilde F$为@prop:hgr-cutoff的截断，在以$0$为中心的球$W$上$\tilde f = f$。由@lem:hgr-unique连同$(F, G) = (\tilde F, 0)$可知，存在$h_1 = I + u_1$使$h_1 \circ \tilde f = A \circ h_1$。由$(F, G) = (0, \tilde F)$可知，存在$h_2 = I + u_2$使$h_2 \circ A = \tilde f \circ h_2$。于是
$$ (h_1 \circ h_2) \circ A = h_1 \circ \tilde f \circ h_2 = A \circ (h_1 \circ h_2) , $$
且$h_1 \circ h_2 = I + u_2 + u_1 \circ h_2$是恒等映射加一个有界连续映射。恒等映射也满足这个方程，所以@lem:hgr-unique中$F = G = 0$情形下的唯一性给出$h_1 \circ h_2 = I$。同理$h_2 \circ h_1 \circ \tilde f = h_2 \circ A \circ h_1 = \tilde f \circ h_2 \circ h_1$，而$F = G = \tilde F$情形下的唯一性给出$h_2 \circ h_1 = I$。因此$h = h_1$是$\mathbb{R}^n$的同胚，其逆为$h_2$。

点$h(0)$满足$A h(0) = h(\tilde f(0)) = h(0)$；$A$没有特征值$1$，所以$h(0) = 0$。令$U = W$，$V = h(W)$。对$x \in U$，有$f(x) = \tilde f(x)$，所以$h(f(x)) = A h(x)$。
:::

该定理说明，在双曲不动点附近，映射经过连续的坐标变换后，成为其线性部分的一个副本。因此，$f$在$p$附近的轨道就像@prop:hgr-splitting所说的$A$的轨道一样。其轨道保持在$p$附近并趋近于它的点组成像集$h^{-1}(E^s \cap V)$，它是一个拓扑流形，其维数与$E^s$的维数相同。第3章表明它是光滑的。

## 计算共轭

对于$G = 0$，方程在$u$中是线性的：$\Phi(u) = F$与$u$无关。迭代项$T^k(0)$是两个级数的部分和。展开@eq:hgr-operator可得
$$ u_u(x) = \sum_{k \ge 0} A^{-(k+1)} F_u\big(f^k(x)\big), \qquad u_s(x) = -\sum_{k \ge 1} A^{k-1} F_s\big(f^{-k}(x)\big) . $$ {#eq:hgr-series}
$h$的不稳定部分沿$x$的正向轨道计算，稳定部分沿反向轨道计算，各带几何权重。

::: algorithm alg:hgr-conjugacy (平面鞍点的共轭)
1. 输入：乘数$|\lambda_s| < 1 < |\lambda_u|$，一个有界映射$F$，其利普希茨常数很小，因此$f(z) = (\lambda_s z_0, \lambda_u z_1) + F(z)$；一个点$z$；项数$n$
2. $u_1 \leftarrow 0$, $w \leftarrow z$, $q \leftarrow 1/\lambda_u$；重复 $n$ 次：$u_1 \leftarrow u_1 + q F_1(w)$, $w \leftarrow f(w)$, $q \leftarrow q / \lambda_u$
3. $u_0 \leftarrow 0$，$w \leftarrow z$，$q \leftarrow 1$；重复$n$次：$w \leftarrow f^{-1}(w)$，由对@lem:hgr-perturbation-homeomorphism作迭代$w \leftarrow A^{-1}(z' - F(w))$得到；$u_0 \leftarrow u_0 - q F_0(w)$，$q \leftarrow q \lambda_s$
4. 返回$h(z) = (z_0 + u_0, z_1 + u_1)$，误差为$h(f(z)) = A h(z)$作为校验。
:::

```go file=examples/N10/linearize/linearize.go region=conjugacy
var u0, u1 float64
w, q := z, 1/m.Lu
for k := 0; k < n; k++ { // forward orbit: unstable part
    u1 += m.F(w)[1] * q
    w, q = m.Map(w), q/m.Lu
}
w, p := z, 1.0
for k := 1; k <= n; k++ { // backward orbit: stable part
    w = m.Inverse(w)
    u0 -= p * m.F(w)[0]
    p *= m.Ls
}
return Vec{z[0] + u0, z[1] + u1}
```

截断误差的量级为$|\lambda_u|^{-n}$和$|\lambda_s|^n$。对于映射$f(x, y) = (x/2, 2y + x^2)$，级数可手动求和。仅$F$的第二分量非零，且$f^k(x, y)$的第一分量为$x/2^k$，所以
$$ u_u(x, y) = \sum_{k \ge 0} \frac{(x/2^k)^2}{2^{k+1}} = \frac{x^2}{2} \sum_{k \ge 0} 8^{-k} = \frac{4x^2}{7} , $$
并且$h(x, y) = (x, y + \frac47 x^2)$。事实上$h(f(x, y)) = (x/2, 2y + x^2 + \frac17 x^2) = (x/2, 2(y + \frac47 x^2))$。函数$F$在此处无界，但级数仍收敛，软件包`linearize`会检查这种情况，验证到$10^{-12}$的精度。@fig:hgr-conjugacy-grid展示了鞍点与有界扰动的共轭关系。

::: figure fig:hgr-conjugacy-grid {fig=n10-hgr-conjugacy-grid panels=2 width=1.0}
@alg:hgr-conjugacy在$f(x, y) = (x/2, 3y) + 0.2 \, \chi(\lVert z \rVert_2) (y^2, x^2)$上的共轭关系。（a）方形网格。（b）在$h$作用下的图像。当轨道经过半径为$2$的圆盘（虚线所示）时，直线发生弯曲，在此圆盘之外，$f$为线性。$h(f(z)) = A h(z)$在网格上的误差小于$10^{-12}$。
:::

::: check chk:hgr-theorem
1. 在@lem:hgr-unique中，为什么$T$要有定义，$f$就必须是同胚？
2. 对于$f(x, y) = (x/2 + y^2, 2y)$，将级数@eq:hgr-series相加以得到$h$。
3. 设 $A = \operatorname{diag}(\frac12, 2)$ 和 $F = 0$。满足 $u \in C_b$ 的方程 $h \circ A = A \circ h$ 的解是 $h = I + u$？
:::
