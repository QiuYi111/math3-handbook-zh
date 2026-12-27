---
title: 映射到圆
---

本节证明：$H^1(X; \mathbb{Z})$是从 CW 复形$X$到$S^1$的映射的同伦类的集合构成的群。

## 一阶上同调群

::: proposition prop:coh-h1-hom (一阶上同调群) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
设$X$是一个有基点的道路连通空间，基点为$x_0$，并设$G$是一个阿贝尔群。那么
$$ H^1(X; G) \cong \operatorname{Hom}(H_1(X), G) \cong \operatorname{Hom}(\pi_1(X, x_0), G) . $$ {#eq:coh-h1}
上循环$\varphi$的类对应于这样的同态：它把$x_0$处一个回路$\gamma$的类送到$\varphi(\gamma)$，其中$\gamma$是一个奇异$1$-单形。
:::

::: proof
群 $H_0(X) \cong \mathbb{Z}$ 是自由群（@thm:shom-h0），所以 $\operatorname{Ext}(H_0(X), G) = 0$；由求值映射 $\operatorname{ev}$，@thm:coh-uct 给出第一个同构。由 @thm:shom-hurewicz 可知，把回路送到它作为$1$-链的类的映射是同态 $\pi_1(X, x_0) \to H_1(X)$，它是满射，核是换位子子群。从 $\pi_1(X, x_0)$ 到阿贝尔群 $G$ 的同态会消去每个换位子 $a b a^{-1} b^{-1}$，所以它以唯一的方式通过 $H_1(X)$ 分解。这就得到第二个同构。
:::

所以$H^1(X)$没有挠，因为从$\mathbb{Z}$出发的同态会消去每个有限阶元素。

## 映射到圆

圆周 $S^1$ 是一个群，也就是模为 $1$ 的复数。所以映射 $X \to S^1$ 在逐点乘法下构成群，它们的同伦类也构成群 $[X, S^1]$。对回路 $\lambda \colon [0, 1] \to S^1$，记它的度数为 $\deg \lambda$（@def:fgrp-loop-degree）。由 @thm:fgrp-circle 和 @thm:shom-hurewicz 可知，度数给出同构 $H_1(S^1) \cong \mathbb{Z}$。由 @prop:coh-h1-hom 可知，对每个回路 $\lambda$，都有一个类 $u \in H^1(S^1)$，满足 $\operatorname{ev}(u)([\lambda]) = \deg \lambda$。映射 $f \colon X \to S^1$ 给出类 $f^* u \in H^1(X)$，而 $\operatorname{ev}(f^* u)$ 把 $X$ 中回路 $\gamma$ 的类送到 $\deg (f \circ \gamma)$。

设$\exp \colon \mathbb{R} \to S^1$是覆盖映射$t \mapsto e^{2 \pi i t}$。若$\lambda = \exp \circ \tilde{\lambda}$和$\mu = \exp \circ \tilde{\mu}$为$\mathbb{R}$中的路径，则点态商$\lambda \mu^{-1}$是$\exp \circ (\tilde{\lambda} - \tilde{\mu})$。因此由@def:fgrp-loop-degree
$$ \deg (\lambda \mu^{-1}) = \deg \lambda - \deg \mu . $$ {#eq:coh-degree-product}
又由@thm:coh-cohomology-axioms的第 1 部分，$f^* u$只取决于$f$的同伦类。

::: theorem thm:coh-circle-maps (映射到圆) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
设$X$是一个道路连通的 CW 复形。映射
$$ \Theta \colon [X, S^1] \to H^1(X; \mathbb{Z}) , \qquad \Theta[f] = f^* u , $$ {#eq:coh-circle-maps}
是一个群同构。
:::

::: proof
由@eq:coh-degree-product可知，$\operatorname{ev}$将$\Theta[f g^{-1}]$和$\Theta[f] - \Theta[g]$映射到相同的同态。由@prop:coh-h1-hom知它们相等，因此$\Theta$是同态。

*单射。* 设$\Theta[f] = 0$。我们逐个骨架地构造映射$\tilde{f} \colon X \to \mathbb{R}$，满足$\exp \circ \tilde{f} = f$。$1$-骨架$X^1$是连通图（@lem:cw-connected），所以是道路连通且局部道路连通的。对于$X^1$中每个基于$0$-胞腔$x_0$的环路$\gamma$，$\deg (f \circ \gamma) = 0$。所以$f \circ \gamma$提升为$\mathbb{R}$中的闭环路，并且它是零伦的。由提升准则（@thm:covr-lifting-criterion），$f$在$X^1$上有提升$\tilde{f}$。令$n \ge 2$，并令$\tilde{f}$定义在$X^{n-1}$上。令$\Phi_\alpha \colon D^n \to X$是一个$n$-胞腔的特征映射，粘合映射为$\phi_\alpha$。圆盘是单连通的，所以$f \circ \Phi_\alpha$有提升$L$，它在$S^{n-1}$的一点处与$\tilde{f} \circ \phi_\alpha$一致（@cor:covr-simply-connected-lift）。在连通的球面$S^{n-1}$上，两个映射都提升$f \circ \phi_\alpha$，所以由提升的唯一性它们一致。因此$L$把$\tilde{f}$延拓到该胞腔上。由@lem:cw-topology，结果是连续的。对$0 \le s \le 1$的映射$F_s = \exp \circ ((1 - s) \tilde{f})$构成从$f$到常值映射$1$的同伦。所以$[f] = 0$。

*满射。* 设 $\alpha \in H^1(X)$，并设 $\psi \colon H_1(X) \to \mathbb{Z}$ 是同态 $\operatorname{ev}(\alpha)$。我们通过 $X$ 的骨架归纳地构造 $f$。

1. *第 $1$ 个骨架。* 第 $1$ 个骨架 $X^1$ 是一个连通图。在它里面选一棵极大树 $T$（@lem:svk-maximal-tree）。对不在 $T$ 中的每条边 $e$，设 $\gamma_e$ 是这样的回路：在 $T$ 中从 $x_0$ 走到 $e$ 的起点，沿 $e$ 走，再在 $T$ 中回到 $x_0$。这些回路构成自由群 $\pi_1(X^1, x_0)$ 的基（@thm:svk-graph-free），所以它们的类构成 $H_1(X^1)$ 的基。设 $f = 1$ 在 $T$ 上，并对边 $e$，设 $f$ 在边的参数 $t \in [0, 1]$ 中为 $t \mapsto e^{2 \pi i \psi(\gamma_e) t}$。那么对每条 $e$，$\deg (f \circ \gamma_e) = \psi(\gamma_e)$，其中 $\gamma_e$ 也表示它在 $H_1(X)$ 中的类。所以 $(f|_{X^1})^* u$ 是 $H_1(X^1)$ 上的同态 $\psi \circ i_*$，其中 $i \colon X^1 \to X$ 是包含映射。
2. *第 $2$ 个胞腔。* 设 $\phi \colon S^1 \to X^1$ 贴附一个 $2$-胞腔。它在 $X$ 中延拓过圆盘，所以 $i_* \phi_* = 0$ 在 $H_1$ 上成立（@cor:shom-contractible）。于是 $\deg (f \circ \phi) = \psi(i_* \phi_* [S^1]) = 0$，并且 $f \circ \phi \colon S^1 \to S^1$ 是零伦的（@prop:fgrp-circle-classes）。由 @prop:htpy-nullhomotopic-extends，$f$ 延拓过该胞腔。这就得到 $X^2$ 上的 $f$。
3. *高维胞腔。* 设 $\phi \colon S^{k-1} \to X^{k-1}$ 贴附一个 $k$-胞腔，其中 $k \ge 3$。球面 $S^{k-1}$ 是单连通的，所以 $f \circ \phi$ 提升到 $\mathbb{R}$（@cor:covr-simply-connected-lift），并且像单射部分那样是零伦的。所以 $f$ 延拓过该胞腔。

映射在 $X$ 上连续，当且仅当它在每个闭胞腔上连续（@lem:cw-topology），所以这些步骤给出映射 $f \colon X \to S^1$。因为 $H_1(X^1) \to H_1(X)$ 是满射（@thm:cw-two-skeleton 和 @thm:shom-hurewicz），$X$ 中每个 $1$-圈都同调于 $X^1$ 中的一个圈。在 $X^1$ 上，类 $f^* u$ 与 $\psi$ 一致，所以 $\operatorname{ev}(f^* u) = \psi$ 且 $\Theta[f] = \alpha$。
:::

对于基本群有限的道路连通 CW 复形 $X$，例如当 $n \ge 2$ 时的 $\mathbb{R}P^n$，或透镜空间，有 $H^1(X) = 0$，所以每个到圆周的映射都是零伦的。对于 $\mathbb{R}P^2$，这就是 @prop:covr-rp2-circle。对于有 $V$ 个顶点和 $E$ 条边的连通图 $X$，$[X, S^1] \cong \mathbb{Z}^{E - V + 1}$，即极大树外每条边有一个绕数（@exr:coh-circle-graphs）。

## 环面

环面$T = \mathbb{R}^2 / \mathbb{Z}^2$具有$H^1(T) \cong \mathbb{Z}^2$，其一组基与沿两个轴的环路$a$和$b$对偶（@prop:coh-free-case）。对于整数$p$和$q$，该映射
$$ f_{p, q}(x, y) = e^{2 \pi i (p x + q y)} $$ {#eq:coh-torus-map}
在$T$上是良定义的，因为当$(x, y)$变动$\mathbb{Z}^2$中的一个元素时，$p x + q y$改变一个整数。它沿$a$的环绕数是$p$，沿$b$的环绕数是$q$。所以$\Theta[f_{p, q}] = (p, q)$；并且由@thm:coh-circle-maps，每个映射$T \to S^1$都同伦于某个$f_{p, q}$。

$f^* u$在一个环上的值，等于它与$f$的一个水平集的有向交叉数，例如@fig:coh-circle-map中的$f = -1$。同样地，@fig:coh-klein的余循环$\varphi$对应于一个从克莱因瓶到圆的映射，该映射沿$a$（@thm:coh-circle-maps）绕行一次。

::: figure fig:coh-circle-map {fig=g5-coh-circle-map width=0.85}
从环面到圆的映射$f_{2, 1}$，画在正方形上，并将对边粘合而成。水平集$f_{2, 1} = -1$是若干条直线$2 x + y \in \frac{1}{2} + \mathbb{Z}$的集合。在环面上，它是一条闭合曲线。该曲线穿过边$a$两次，穿过边$b$一次，因此该映射的余循环在$a$处取值为$2$，在$b$处取值为$1$。
:::

::: check chk:coh-circle-maps
1. 为什么从$S^2$到$S^1$的每个映射都是零伦的？
2. 求环面上映射$f(x, y) = e^{2 \pi i (3 x - y)}$的类$\Theta[f]$。
3. 从$S^1 \vee S^1$到$S^1$的映射有多少个同伦类？它们怎样描述？
:::
