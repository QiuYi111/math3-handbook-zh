---
title: 练习
---

::: exercise exr:tria-rotate {level=1}
用TR2把特殊三角形$(u, v, w)$向右转五次。写出带所有符号的三角形。
:::

::: exercise exr:tria-iso {level=1}
设$u\colon X \to Y$是同构。证明$X \xrightarrow{u} Y \to 0 \to X[1]$是特殊三角形。
:::

::: exercise exr:tria-k0-shift {level=1}
在$K_0(\mathcal{T})$中证明$[X[n]] = (-1)^n[X]$和$[X \oplus Y] = [X] + [Y]$。证明$K_0(\mathcal{T})$中的每一个元素都是$[X]$，对应某个对象$X$。
:::

::: exercise exr:tria-sum {level=1}
证明两个特殊三角形的直和仍是特殊三角形。$0\colon X' \to X$的第三个对象是什么？
:::

::: exercise exr:tria-composites {level=2}
证明 @prop:tria-composites。（提示：与 $1_X$中的三角形比较。）
:::

::: exercise exr:tria-mono-splits {level=2}
证明 @prop:tria-mono-splits。
:::

::: exercise exr:tria-two-of-three {level=2}
设$(a, b, c)$是特殊三角形的态射。证明：若其中两个是同构，则第三个也是同构。三元组$X \cong X'$、$Y \cong Y'$、$Z \cong Z'$都是同构，是否足以使两个特殊三角形同构？
:::

::: exercise exr:tria-split {level=2}
设$(u, v, 0)$是特殊三角形。证明它与$X \to X \oplus Z \to Z \xrightarrow{0} X[1]$在包含和投影下同构。
:::

::: exercise exr:tria-graded {level=2}
设$\mathcal{T}$是$\mathbb{Z}$-分次向量空间的范畴，带有$V[1]^i = V^{i+1}$。证明：处处正合的三角形使$\mathcal{T}$成为三角范畴，且$\mathcal{T}$等价于$\mathsf{K}(\mathsf{Vect}_k)$。
:::

::: exercise exr:tria-kernel {level=2}
设$H$是$\mathcal{T}$上的同调函子。证明：对所有$n$都满足$H(X[n]) = 0$的对象$X$构成厚子范畴。何时$S_{\mathcal{N}}$中的态射？
:::

::: exercise exr:tria-semisimple {level=3}
设$\mathcal{T}$是可三角化的阿贝尔范畴。证明$\mathcal{T}$中的每个短正合序列都分裂。由此推出$\mathsf{K}(\mathsf{Ab})$不是阿贝尔范畴。
:::

::: exercise exr:tria-cone-not-functor {level=3}
证明@prop:tria-cone-not-functor。（提示：对带有$C = C(u)$的三角形$(u, v, w)$，从$C[-1] \to 0$到$u$和从$u$到$0 \to C$的方块给出$C$的两个自同态$c$和$e$，它们满足$wc = w$、$ev = v$和$ec = 0$。）
:::

::: exercise exr:tria-nine {level=3}
设$bu = u'a$是$\mathcal{T}$中的交换方块。证明它是某个三行三列图的角点，其中所有行和列都是好三角形，且除最后一个方块外，所有方块都可交换；最后一个方块在符号$-1$下可交换。（提示：对$bu = u'a$使用三个八面体。）
:::

::: exercise exr:tria-idempotent {level=3}
设$\mathcal{T}$有可数余积，且$e\colon X \to X$满足$e^2 = e$。证明存在$X \cong X_1 \oplus X_2$，使得$e$是到$X_1$的投影。（提示：取$e$和$1 - e$的望远镜。）
:::

::: exercise exr:tria-no-model {level=4 source=muroschwedestrickland2007}
设$\mathcal{T}$为$\mathbb{Z}/4$上有限生成自由模的范畴，其中$X[1] = X$。所引论文表明，$\mathcal{T}$恰有一个三角结构使$\mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4$成为好三角形。验证这个三角形满足TR2。证明在任意范畴$\mathsf{K}(\mathcal{A})$中，态射$2$在$2\colon X \to X$的锥上是$0$。由此推出$\mathcal{T}$不等价于范畴$\mathsf{K}(\mathcal{A})$的某个三角子范畴。
:::

::: exercise exr:tria-k-theory {level=4 source=schlichting2002}
群 $K_0$仅依赖于三角范畴。所引用的论文探讨的是，这是否也适用于K-理论的高阶群 $R = \mathbb{Z}/p^2$ 和 $R = \mathbb{F}_p[x]/(x^2)$。对于 $\mathcal{T}_R$，令其对象为有限生成的 $R$-模，态射为 $R$-线性映射，模去那些通过自由模的映射。证明两个范畴 $\mathcal{T}_R$ 均等价于 $\mathbb{F}_p$ 上的有限维向量空间。$\mathcal{T}_R$ 忽略了 $R$ 的哪些不变量？
:::

::: exercise exr:tria-search {level=2 compute=true}
取$\mathbb{F}_2$-向量空间的随机复形：只在度数$0$和$1$非零，各项维数至多为$2$，并取随机的$u$和$v$。用@alg:tria-octahedron检验$(f, g, h)$是否给出上同调中的正合序列。在上同调中，$h$不是$0$的情形有多常见？
:::

::: exercise exr:tria-lean {level=1 lean=true}
用Lean和Mathlib证明：好三角形的前两个态射的复合是$0$。对`Pretriangulated.distinguishedTriangles`陈述这个命题。
:::

::: lean exr:tria-lean
:::
