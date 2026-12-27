---
title: 正则值与边界
---

从现在起，所有映射都是光滑的，Sard 定理的 G4 形式就够用了（@thm:pou-sard）。

::: corollary cor:msrd-dense (正则值是稠密的) {lean="none: Mathlib has no regular values of maps between manifolds"}
设$N$为一个光滑流形，设$f_j \colon M_j \to N$（$j = 1, 2, \dots$）为可数多个从光滑流形到它的光滑映射。$N$中同时是所有这些$f_j$的正则值的点构成稠密集，其余点构成的集合测度为零。若其中一个映射$f \colon M \to N$是恰当映射，则它的正则值集合也是开集。
:::

::: proof
每个$f_j$的临界值的测度为零，所以它们的可数并的测度也为零。测度为零的集合，其补集是稠密集。设$f$是恰当映射。在$df_p$为满射的点附近，雅可比矩阵总有某个子式不为$0$，所以$df$保持满射。因此，临界点构成闭集。到流形的恰当映射是闭映射（@prop:tcpt-proper-closed），所以临界值构成闭集。
:::

如果$M$是紧致的，那么每个映射都是恰当的。如果$f$不是恰当的，那么正则值不一定构成开集：见@chk:msrd-boundary。

## 带边流形上的原像

设$X$是带边的光滑$m$维流形，$f \colon X \to N$是到无边$n$维流形的光滑映射。在边界点$f$附近，在一个坐标卡中，它就是$\mathbb{R}^m$的某个开集上的光滑映射到半空间$\mathbb{H}^m$（@def:smf-half-space）的限制。映射$\partial f$是$f$限制在$\partial X$上所得，这是$m - 1$维流形（@thm:smf-boundary-manifold；当$m = 1$时是离散集）。值$c$对$f$是正则的，如果对每个$p \in f^{-1}(c)$，$df_p$都是满射，对$p \in \partial X$也如此。

::: theorem thm:msrd-preimage-boundary (带边界的原像) {lean="none: Mathlib has no preimage theorem for regular values"}
设$c \in N$是$f$和$\partial f$的正则值。则$S = f^{-1}(c)$为空集或一个带边界的光滑流形，其维数为$m - n$。它是$X$的一个闭子集，且$\partial S = S \cap \partial X$。
:::

::: proof
集合$S$是闭集，因为$f$连续。若$n = 0$，则$S$是$X$的若干连通分支的并。设$n \geq 1$。在$X$的内部，命题就是@thm:sie-regular-level-set：在$S$的每一点附近，都可取$X$的坐标$x$，使得$S$由$x^1 = \dots = x^n = 0$给出。

设$p \in S \cap \partial X$。取$X$的坐标图，使$p \mapsto 0 \in \mathbb{H}^m$；再取$N$的坐标图，使$c \mapsto 0 \in \mathbb{R}^n$。在这些坐标图中，$f$是$\mathbb{R}^m$的开集$O \ni 0$上的光滑映射$F \colon O \to \mathbb{R}^n$限制到半空间上的限制。映射$\partial f$在$0$处的导数由$DF(0)$的前$m - 1$列组成。由于$c$是$\partial f$的正则值，该导数是满射。所以$n \leq m - 1$，并且在重排$x^1, \dots, x^{m-1}$后，前$n$列构成可逆矩阵。于是，映射
$$ \Phi(x) = \bigl( F^1(x), \dots, F^n(x), \, x^{n+1}, \dots, x^m \bigr) $$ {#eq:msrd-boundary-chart}
在$0$处有可逆的导数，所以它是$0$的某个邻域到开集上的微分同胚（@thm:inverse-function）。它不改变最后一个坐标$x^m$。因此，它把满足$x^m \geq 0$的点映到满足该条件的点，并给出$X$在$p$处的一个新坐标图。在这个坐标图中，$S$是集合
$$ y^1 = \dots = y^n = 0 , \qquad y^m \geq 0 . $$
坐标$(y^{n+1}, \dots, y^m)$是$S$到$\mathbb{H}^{m-n}$的开集上的坐标图。$S$的边界点就是满足$y^m = 0$的点，这些点属于$\partial X$。所有这些坐标图都是$X$的坐标图限制到坐标平面上，因此过渡映射是光滑的。作为$X$的子空间，$S$是豪斯多夫空间，并且满足第二可数公理。
:::

在边界点处，$\partial f$的正则性可以推出$f$的正则性。反过来不成立，所以需要对$\partial f$加条件。

::: example ex:msrd-touching (与边界相切的水平集)
设$X = \mathbb{H}^2$为半平面$y \geq 0$，且设$f(x, y) = y + x^2$。导数$(2x, 1)$永远不为$0$，因此$0$是$f$的正则值。但$\partial f(x) = x^2$，而$0$是$\partial f$的临界值。集合$f^{-1}(0)$是点$(0, 0)$，一个维数为$0$的流形。该定理会给出维数$1$。对于$f(x, y) = y - x^2$，$0$的原像是一条抛物线，没有边界点，尽管它在原点处与$\partial X$相交。
:::

由@cor:msrd-dense可知，将其应用于$f$在$X$内部及$\partial f$上时，几乎每一个$c \in N$都满足两个条件。第2至第4章均以这种方式使用该定理。

::: proposition prop:msrd-sublevel (下水平集) {lean="none: Mathlib has no preimage theorem for regular values"}
设$M$为一个无边界的光滑$n$维流形，且$n \geq 1$成立，设$c$是光滑函数$f \colon M \to \mathbb{R}$的正则值。则$M_c = \{ p \in M : f(p) \leq c \}$要么为空集，要么是一个带边界的光滑$n$维流形，且$\partial M_c = f^{-1}(c)$成立。
:::

::: proof
集合$f < c$在$M$中是开集，因此是一个$n$维流形。设$f(p) = c$。在$p$处的一个坐标图中，$f$的某个偏导数不为$0$，比如$\partial f/\partial x^n$。由反函数定理，函数$x^1, \dots, x^{n-1}, c - f$是$M$在$p$附近的坐标。在这些坐标中，$M_c$由最后一个坐标至少为$0$这一条件给出。因此，这些函数给出$M_c$到$\mathbb{H}^n$的一个开集上的坐标图，并把满足$f = c$的点映到$\partial\mathbb{H}^n$中。所有这些坐标图都是$M$的坐标图限制到$M_c$上，所以过渡映射是光滑的。作为$M$的子空间，$M_c$是豪斯多夫空间，并且满足第二可数公理。
:::

如果$M$本身的边界与$f^{-1}(c)$相交，那么可能会出现角点：取闭盘和函数$y$，其中$c = 0$。第六章和第七章避免这种情况：在边界每个连通分支上，$f$为常数。

::: check chk:msrd-boundary
1. 在$\mathbb{R}$上找一个光滑函数，使它的临界值在$\mathbb{R}$中稠密。为什么它的正则值集合不是开集？
2. 设$X$是闭单位圆盘，$f(x, y) = x$。对于哪些$c$，$f^{-1}(c)$是带边界$f^{-1}(c) \cap \partial X$的流形？
3. 设$f \colon M \to \mathbb{R}$为光滑映射，它还是恰当映射，并且$f \geq 0$。证明：对每个$c$，$M_c$都是紧致的。
:::
