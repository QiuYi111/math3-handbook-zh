---
title: 开映射与闭映射
---

连续映射把开集的原像映成开集。把开集映成开集的映射构成另一类，而这一类并不相同。

::: definition def:tmap-open-map (开映射)
若对$X$的每个开集$U$，$f(U)$都是$Y$中的开集，则称映射$f \colon X \to Y$为**开映射**。
:::

::: lean def:tmap-open-map
:::

::: definition def:tmap-closed-map (闭映射)
一个映射$f \colon X \to Y$是**闭映射**，如果$X$中的每个闭集$F$都满足$f(F)$在$Y$中是闭集。
:::

::: lean def:tmap-closed-map
:::

映射保持并集，即$f(\bigcup_i U_i) = \bigcup_i f(U_i)$，因此，如果对于$X$的一个基中的每个$B$，$f(B)$是开的，那么$f$就是开的。映射不保持交集或补集，这就是开映射与闭映射不同的原因；而对于原像，这两种概念是一致的。

::: proposition prop:tmap-open-bijection (开双射)
对于一个连续双射 $f \colon X \to Y$，以下条件等价：$f$是同胚；$f$是开映射；$f$是闭映射。
:::

::: proof
逆映射$g = f^{-1}$满足：对每个$U \subseteq X$，都有$g^{-1}(U) = f(U)$。因此，$g$连续，当且仅当对每个开集$U$，$f(U)$都是开集，也就是当且仅当$f$是开集。由@thm:tmap-equivalent-forms的(2)，$g$连续，当且仅当对每个闭集$F$，$f(F)$都是闭集，也就是当且仅当$f$是闭集。
:::

::: lean prop:tmap-open-bijection
:::

::: example ex:tmap-projection (平面的投影)
令$p(x, y) = x$是从$\mathbb{R}^2$到$\mathbb{R}$的映射。开矩形$(a, b) \times (c, d)$构成$\mathbb{R}^2$的一个基，且$p$将每个这样的开矩形映射到开区间$(a, b)$。因此$p$是开映射。双曲线$H = \{ (x, y) : xy = 1 \}$是闭集，因为它是连续映射$xy$下闭集$\{ 1 \}$的原像。其像$p(H) = \mathbb{R} \setminus \{ 0 \}$不是闭集，如@fig:tmap-projection所示。所以$p$不是闭映射。
:::

::: figure fig:tmap-projection {fig=g1-tmap-projection width=0.45}
双曲线$xy = 1$在平面中是闭集，它投影到$x$轴上的像是$\mathbb{R} \setminus \{ 0 \}$，而该集合不是闭集。点$0$是像的极限点，但不在像中。
:::

这三个性质相互独立。映射$x \mapsto x^2$在$\mathbb{R}$上是连续且闭的（@exr:tmap-open-closed-examples），但不是开映射，因为它将$\mathbb{R}$映射到$[0, \infty)$上。$[0, 1]$在$\mathbb{R}$中的包含映射是连续且闭的，但不是开映射。从$\mathbb{R}$（具有通常拓扑）到$\mathbb{R}$（具有离散拓扑）的恒等映射是开映射也是闭映射，因为目标空间中的每个集合都是开集也是闭集。但它不连续，因为$\{ 0 \}$在目标空间中是开集，在定义域中却不是开集。

::: check chk:tmap-open-closed
1. 证明指数映射$\mathbb{R} \to \mathbb{R}$是开映射但不是闭映射。
2. 设$f \colon X \to Y$为任意映射，设$Y$具有离散拓扑。证明$f$是开映射也是闭映射。
3. 证明两个开映射的复合是开映射。
:::
