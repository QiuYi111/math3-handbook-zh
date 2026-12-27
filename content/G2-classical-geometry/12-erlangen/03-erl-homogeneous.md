---
title: 齐次空间
---

在克莱因几何中，群是主要对象，点集可以由此重建。一个点由固定该点的子群来确定。

::: definition def:erl-homogeneous-space (齐次空间)
群$G$的一个**齐性空间**是带有$G$的传递作用的一个集合$X$。对$G$的子群$H$，群按$g \cdot (g' H) = (g g') H$作用于$H$的左陪集组成的集合$G / H$。
:::

::: lean def:erl-homogeneous-space
:::

所以，克莱因几何就是给图形起了名字的齐性空间。

::: theorem thm:erl-homogeneous (齐性空间就是陪集组成的集合)
设$G$传递作用于$X$，设$x$属于$X$，并设$H = G_x$是它的稳定子（@def:act-stabilizer）。

1. 映射 $\varphi : G / H \to X$、$\varphi(g H) = g \cdot x$ 是双射，且 $\varphi(g' \cdot g H) = g' \cdot \varphi(g H)$ 对所有 $g$ 和 $g'$ 成立。
2. 对$G$中的每个$g$，$g \cdot x$的稳定子是$g H g^{-1}$。
3. 对$G$的每个子群$K$，$G$在$G / K$上的作用是传递的，且陪集$K$的稳定子是$K$。
:::

::: proof
1. 由@thm:act-orbit-stabilizer可知，$\varphi$良定义且是$x$轨道上的双射，该轨道为$X$，因为作用是传递的。此外，$\varphi(g' g H) = (g' g) \cdot x = g' \cdot (g \cdot x)$。
2. 一个元素$k$固定$g \cdot x$当且仅当$g^{-1} k g$固定$x$，也就是说，当$k$属于$g H g^{-1}$时。
3. 陪集 $g K$ 是 $g \cdot K$，所以 $K$ 的轨道是整个 $G / K$。此外，$g K = K$ 当且仅当 $g$ 属于 $K$。
:::

::: lean thm:erl-homogeneous
:::

由第2部分，所有点的稳定子群都共轭，所以一个子群$H$就能描述全部。对本卷的三个度量平面，我们取基点$o$：$\mathbb{R}^2$的原点，以及$S^2$和$\mathbf{H}^2$中的点$e_3 = (0, 0, 1)$。

::: example ex:erl-three-quotients (三个平面表示成商空间)
1. 由@prop:ipl-semidirect可知，$0$在$\mathrm{E}(2)$中的稳定子为$\mathrm{O}(2)$，因此$\mathrm{E}^2 = \mathrm{E}(2) / \mathrm{O}(2)$。
2. $\mathrm{O}(3)$中满足$A e_3 = e_3$的矩阵$A$保持平面$e_3^{\perp}$，所以它是$\operatorname{diag}(Q, 1)$，其中$Q$属于$\mathrm{O}(2)$。由@thm:sph-isometries得$S^2 = \mathrm{O}(3) / \mathrm{O}(2)$。
3. 由@lem:hyb-transitive得$\mathbf{H}^2 = \mathrm{O}^+(2,1) / \mathrm{O}(2)$，其中块矩阵相同，为$\operatorname{diag}(Q, 1)$。
:::

三个稳定子都是同一个群$\mathrm{O}(2)$，在基点处的方向上以同样的方式作用。区别在于移动里面的运动：平面中的平移彼此可交换，而球面上绕两个轴的旋转不可交换。@fig:erl-homogeneous展示了稳定子的作用。

::: figure fig:erl-homogeneous {fig=g2-erl-homogeneous width=1.0}
基点$o$在$\mathrm{E}^2$中的稳定子$\mathrm{O}(2)$，在$S^2$上和$\mathbf{H}^2$中（画在克莱因模型中）。它沿与$o$距离为$d(o, y) = 0.8$的点构成的圆移动点$y$，并且除$o$外不固定任何点。
:::

## 点对的不变量与四点的不变量

度量几何把距离作为点对的不变量。

::: proposition prop:erl-invariants-pairs (点对的不变量与四点的不变量) {lean="none: the proof is long and is left to a later pass"}
1. 在几何$\mathrm{E}^2$、$S^2$、$\mathbf{H}^2$中，点对$(x, y)$和$(x', y')$全等，当且仅当$d(x, y) = d(x', y')$。
2. 在$\mathbb{RP}^2$中取$\mathrm{PGL}_3(\mathbb{R})$，任意两个点对都全等。四条互异点的列表$(A, B, C, D)$和$(A', B', C', D')$（每条的四个点都在一条直线上）全等，当且仅当$(A, B; C, D) = (A', B'; C', D')$。
:::

::: proof
1. 等距变换保持距离，所以全等的点对距离相同。反之，设$d(x, y) = d(x', y') = r$。由传递性，把$x$和$x'$移到基点$o$，并把$y$和$y'$的像仍记作$y$和$y'$。与$o$距离为$r$的点，在$\mathrm{E}^2$中构成圆$|u| = r$，在$S^2$上构成圆$x_3 = \cos r$，在$\mathbf{H}^2$上构成圆$x_3 = \cosh r$。在每种情形下，稳定子$\operatorname{diag}(Q, 1)$旋转前两个坐标，所以它在这个圆上传递作用，并把$y$映到$y'$。
2. 一对不同的点$P$，$Q$构成一个框架$P, Q, R, S$（@def:pmap-frame），同样地，$P', Q'$也构成一个框架。由@thm:pmap-frame可知，射影映射把第一个框架映到第二个框架。直线上四个点的交叉比在射影映射下保持不变（@thm:pmap-cross-ratio-invariant）。反之，设交叉比相等。选取向量，使$A = [a]$，$B = [b]$，$C = [a + b]$；这是可行的，因为$C$位于$AB$上，且不同于$A$和$B$；同样地，对第二列点选取$a'$，$b'$。选取$e$，使其不在$a$和$b$的张成空间中；选取$e'$，使其不在$a'$和$b'$的张成空间中。由$a \mapsto a'$，$b \mapsto b'$，$e \mapsto e'$确定的线性映射给出一个射影映射$f$，满足$f(A) = A'$，$f(B) = B'$和$f(C) = C'$。于是$(A', B'; C', f(D)) = (A, B; C, D) = (A', B'; C', D')$。由@lem:pmap-cross-ratio-coordinates可知，交叉比$(c - a)(d - b) / ((c - b)(d - a))$是$d$中形如$(\alpha d + \beta) / (\gamma d + \delta)$的分式，每个值至多取到一次。因此$f(D) = D'$。
:::

所以，交叉比在射影几何中所起的作用，就如同距离在度量几何中所起的作用。下一节将这一说法转化为一种构造：由交叉比定义出一种距离。

::: check chk:erl-homogeneous
1. 点$(1, 2)$在$\mathrm{E}(2)$中的稳定子是什么？把它写成$g\,\mathrm{O}(2)\,g^{-1}$。
2. 在$\mathrm{E}^2$中，两个边长相等的三角形全等吗？距离为$5$的一对点与距离为$3$的一对点全等吗？
3. 为什么@prop:erl-invariants-pairs的第二部分需要$C \ne A$和$C \ne B$？
:::
