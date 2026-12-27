---
title: 固定点与欧拉示性数
---

对于同伦于恒等映射的映射，Lefschetz数就是欧拉示性数。因此该定理化为关于$\chi$的陈述：关于移动每个点的映射，关于流，以及关于群的自由作用。

## 同伦于恒等映射的映射

设$X$是有限单纯复形的形变收缩核，令$\chi(X) = \sum_k (-1)^k b_k(X)$。由@eq:cell-euler-betti，当$X$是有限 CW 复形时，这就是@def:cell-euler的欧拉示性数。

::: theorem thm:lef-euler (同伦于恒等映射的映射) {lean="none: the proof needs the Lefschetz fixed point theorem, which Mathlib does not have"}
设$X$是有限单纯复形的形变收缩核，且$f \colon X \to X$同伦于恒等映射。若$\chi(X) \neq 0$，则$f$有不动点。特别地，若闭流形$M$上有一个同伦于恒等映射且无不动点的映射，则$\chi(M) = 0$。
:::

::: proof
由@prop:lef-homotopy-invariance的第1、2部分得$L(f) = L(\mathrm{id}) = \chi(X)$。应用@thm:lef-lefschetz。闭流形是紧致的，所以由第12.4节引用的事实，它是有限单纯复形的形变收缩核。
:::

环面有$\chi = 0$，而第12.1节中的平移移动每个点。球面$S^{2n}$有$\chi = 2$，所以每个同伦于恒等映射的映射都有不动点。闭的可定向曲面$M_g$在$g \ge 2$时有$\chi = 2 - 2g < 0$，所以同样成立。关于闭连通光滑流形，霍普夫证明了反过来也成立：若$\chi(M) = 0$，则存在无零点的切向量场[@hopf1927]。沿它把每个点短距离移动，就得到同伦于恒等映射且无不动点的映射。

## 流

空间$X$上的流是一个映射$\varphi \colon X \times \mathbb{R} \to X$，记作$\varphi_t(x)$，满足$\varphi_0 = \mathrm{id}$和$\varphi_{s + t} = \varphi_s \circ \varphi_t$。点$x$称为静止点，若对一切$t$有$\varphi_t(x) = x$成立。紧致流形上自治微分方程的解给出一个流，其静止点就是向量场的零点。

::: corollary cor:lef-flow (流与欧拉示性数) {lean="none: the proof needs the Lefschetz fixed point theorem, which Mathlib does not have"}
设$X$是有限单纯复形的形变收缩核，且$\chi(X) \neq 0$。那么$X$上的每个流都有静止点。
:::

::: proof
每个$\varphi_t$都由$s \mapsto \varphi_{s t}$同伦于$\varphi_0 = \mathrm{id}$。由@thm:lef-euler可知，$\varphi_{1/2^k}$的不动点集合$F_k$非空。它是闭集，因为到豪斯多夫空间的两个映射相等的点集是闭集。$\varphi_{1/2^{k+1}}$的不动点也被$\varphi_{1/2^k} = \varphi_{1/2^{k+1}} \circ \varphi_{1/2^{k+1}}$固定，所以$F_{k+1} \subseteq F_k$。空间$X$是紧致的，故存在一点$x$属于所有$F_k$。于是对每个二进有理数$t = m / 2^k$，当$m \in \mathbb{Z}$时，$\varphi_t(x) = x$成立。二进有理数在$\mathbb{R}$中稠密，且$t \mapsto \varphi_t(x)$连续，所以对一切$t$都有$\varphi_t(x) = x$。
:::

所以环面上的流可以没有静止点，如@fig:lef-flow的流$\varphi_t(x) = x + t c$所示，而$S^2$或$M_2$上的流不可能。对于$S^{2n}$，这又是毛球定理，只是用流代替了向量场。在$S^{2n}$上没有零点的向量场$v$也会给出$f(x) = (x + v(x)) / |x + v(x)|$，由$(x + s v(x)) / |x + s v(x)|$它同伦于恒等映射。$f$的不动点会要求$v(x)$与$x$平行，所以$v(x) = 0$。于是$L(f) = \chi(S^{2n}) = 2$与@thm:lef-lefschetz矛盾。

::: figure fig:lef-flow {fig=g5-lef-flow width=0.85}
(a) 环面$\mathbb{R}^2 / \mathbb{Z}^2$上的流$\varphi_t(x) = x + t c$，其中$c = (1, \sqrt{2})$画在单位正方形上。每条轨道都是一条斜率为$\sqrt{2}$的直线，且没有不动点。(b) $S^2$上由向量场$v(x) = (-x_2, x_1, 0)$给出的流，它绕竖直轴旋转。两极是不动点，正如@cor:lef-flow对$\chi(S^2) = 2$所要求的那样。
:::

## 有限群的自由作用

称群$G$在$X$上自由作用，如果对一切$x$和一切$g \neq 1$都有$g x \neq x$。那么每个满足$g \neq 1$的映射$x \mapsto g x$都没有不动点。若$G$是有限的，且$X$是豪斯多夫空间，则商映射$X \to X / G$是覆叠映射（@lem:covr-finite-free）。

::: proposition prop:lef-free-action (自由作用) {lean="none: the proof needs the Lefschetz fixed point theorem, which Mathlib does not have"}
设有限群$G$自由作用于有限单纯复形的收缩核$X$。

1. 对于每一个$g \neq 1$，映射$x \mapsto g x$具有$L(g) = 0$。
2. 设$X$是连通的有限CW复形。假设每个$g \in G$把每个胞腔映到某个胞腔上，且没有$g \neq 1$把某个胞腔映到自身。那么$X / G$是有限CW复形，其胞腔就是$X$的胞腔的像，并且$\chi(X) = |G| \, \chi(X / G)$。
3. 若$X = S^{2n}$与$n \ge 1$成立，则$|G| \le 2$。因此，阶至少为$3$的群在$S^{2n}$上无自由作用。
:::

::: proof
第1部分即@thm:lef-lefschetz。在第2部分中，$G$置换$X$的$n$维胞腔，且每条轨道的胞腔数为$|G|$，因为每个胞腔都不被$g \neq 1$固定。已知这些轨道构成$X / G$上一个CW结构的胞腔。因此$X / G$的$n$维胞腔有$c_n / |G|$个，其中$c_n$是$X$中$n$维胞腔的个数，于是公式成立。这与$X \to X / G$层覆叠$|G|$的@prop:cell-covering-euler一致。对于第3部分，每个$g$以$S^{2n}$的同胚方式作用，其度为$\pm 1$。由第1部分和@eq:lef-sphere，对$g \neq 1$有$0 = L(g) = 1 + \deg g$，因此$\deg g = -1$。从$G$到$\{ \pm 1 \}$的映射$g \mapsto \deg g$由@thm:cell-degree-properties可知是同态，其核为$\{ 1 \}$。所以$|G| \le 2$。
:::

对径映射给出$\mathbb{Z}/2$在$S^{2n}$上的自由作用，商空间为$\mathbb{R}P^{2n}$。取每维两个胞腔、且对径映射交换它们的CW结构，第2部分即为$2 = 2 \cdot 1$。对奇数维球面，该界不成立：$\mathbb{Z}/m$在$S^3 \subseteq \mathbb{C}^2$上由$(z_1, z_2) \mapsto (\zeta z_1, \zeta z_2)$自由作用，其中$\zeta = e^{2 \pi i / m}$，商空间是透镜空间（@eq:covr-lens-action）。此时每个$g$的度为$1$，且$L(g) = 1 - 1 = 0$。

::: check chk:lef-euler
1. 哪些闭的可定向曲面有处处没有不动点的流？
2. 证明$\mathbb{Z}/2 \times \mathbb{Z}/2$在$S^2$上没有自由作用。
3. 设$\mathbb{Z}/3$自由作用于连通的有限CW复形$X$，且每个元素都把每个胞腔映到某个胞腔上。证明$3$整除$\chi(X)$。
:::
