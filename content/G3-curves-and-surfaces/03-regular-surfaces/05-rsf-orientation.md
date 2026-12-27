---
title: 定向
---

由@eq:rsf-unit-normal可知，正则曲面在每一点处都有两个单位法向量。定向就是从中选定一个，并让它在曲面上连续变化。在 N2 中，曲面的定向指的是在其光滑点处连续的指定一个单位法向量（@def:orientation-surface）。这里我们针对正则曲面来定义定向，并把它与图册中的坐标图联系起来。

## 单位法向量场

::: definition def:rsf-unit-normal-field (单位法向量场)
设$S$是一个正则曲面，$A$是$S$的一个开集。在$A$上的**单位法向量场**是一个连续映射$\mathbf{N} \colon A \to \mathbb{R}^3$，使得对每个$\mathbf{p} \in A$，$\mathbf{N}(\mathbf{p})$都是与$T_{\mathbf{p}}S$正交的单位向量。
:::

::: lean def:rsf-unit-normal-field
:::

::: definition def:rsf-orientable (可定向曲面)
一个正则曲面$S$有**可定向性**，是指在全部$S$上存在一个单位法向量场。选取这样的一个场，就是给$S$选定一个[定向]{.idx}；带有定向的曲面称为[有向曲面]{.idx}。
:::

::: lean def:rsf-orientable
:::

每张坐标图$\mathbf{x} \colon U \to S$都在$\mathbf{x}(U)$上给出一个单位法向量场，
$$ \mathbf{N}_{\mathbf{x}} = \frac{\mathbf{x}_u \times \mathbf{x}_v}{\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert} \circ \mathbf{x}^{-1} , $$ {#eq:rsf-chart-normal}
这是光滑的，因为$\mathbf{x}^{-1}$是光滑映射$\mathbf{G}$在@lem:rsf-smooth-inverse上的限制。因此，每个曲面在其每一点附近都是可定向的，问题在于局部法向量是否能拼合在一起。若$\mathbf{N}$是$\mathbf{x}(U)$上的单位法向量场，且$U$是路径连通的，则函数$\mathbf{N} \cdot \mathbf{N}_{\mathbf{x}}$的值仅取$\pm 1$两个值。由@prop:path-connected-ivt可知该函数为常数，因此在$\mathbf{x}(U)$上恒为$\mathbf{N} = \mathbf{N}_{\mathbf{x}}$或$\mathbf{N} = -\mathbf{N}_{\mathbf{x}}$。特别地，每个单位法向量场都是光滑的。

::: theorem thm:rsf-orientable-atlas (定向与坐标图册)
一个正则曲面$S$可定向，当且仅当它有一个坐标图册，其中任意两张坐标图之间的参数变换在其有定义的地方，雅可比行列式都为正。
:::

::: proof
假设坐标图册具有这一性质。在$\mathbf{x}(U)$上令$\mathbf{N} = \mathbf{N}_{\mathbf{x}}$。如果$\mathbf{p}$也在$\mathbf{y}(V)$中，则由@eq:rsf-change-normal可得$\mathbf{y}_{\bar u} \times \mathbf{y}_{\bar v} = \det(D\mathbf{h})\,\mathbf{x}_u \times \mathbf{x}_v$，且$\det(D\mathbf{h}) > 0$，因此$\mathbf{N}_{\mathbf{y}}(\mathbf{p}) = \mathbf{N}_{\mathbf{x}}(\mathbf{p})$。所以$\mathbf{N}$在$S$上有良好定义，并且它连续，因为在每一点附近它都等于该坐标图的法向量。

反过来，设$\mathbf{N}$是$S$上的单位法向量场。取所有定义域$U$为开圆盘的坐标图$\mathbf{x} \colon U \to S$。这些坐标图覆盖$S$，因为把坐标图限制在一个小圆盘上仍是坐标图。圆盘是路径连通的，所以$\mathbf{N} = \pm\mathbf{N}_{\mathbf{x}}$在$\mathbf{x}(U)$上成立。若符号为$-$，就把$\mathbf{x}(u, v)$换成在有反射的圆盘上的$\mathbf{x}(v, u)$。这会改变$\mathbf{x}_u \times \mathbf{x}_v$的符号。现在对图册中每张坐标图都有$\mathbf{N}_{\mathbf{x}} = \mathbf{N}$，而@eq:rsf-change-normal表明，对每次参数变换都有$\det(D\mathbf{h}) > 0$。
:::

只有一张坐标图的曲面可定向，例如一个函数的图像。有两张坐标图、且它们公共部分路径连通的曲面也可定向。这两张坐标图之间参数变换的雅可比行列式连续且不为$0$，所以它恒保持同一符号；在其中一张坐标图中交换$u$与$v$，就可使它为正。@ex:rsf-sphere-orientation展示了球面的这种情况。每个等值面也都可定向。

::: proposition prop:rsf-level-orientable (等值面可定向)
设$S = F^{-1}(c)$，且$c$是光滑函数$F$在$\mathbb{R}^3$的一个开集上的正则值。则$\mathbf{N} = \nabla F / \lVert \nabla F \rVert$是$S$上的单位法向量场，因此$S$是可定向的。
:::

::: proof
映射$\mathbf{N}$是连续的，因为$\nabla F$在$S$上连续且不为零。由@cor:rsf-level-tangent知，$\mathbf{N}(\mathbf{p})$与$T_{\mathbf{p}}S$正交。
:::

::: lean prop:rsf-level-orientable
:::

::: example ex:rsf-sphere-orientation (球面的两种定向)
对于$F = x^2 + y^2 + z^2$，由@prop:rsf-level-orientable得到的场是$\mathbf{N}(\mathbf{p}) = \mathbf{p}$，即[外法向量]{.idx}。从北极出发的立体投影坐标图@eq:rsf-stereo-inverse，其坐标图法向量为$-\mathbf{p}$，而从南极出发的坐标图法向量为$+\mathbf{p}$。由这两张坐标图组成的图册不具有@thm:rsf-orientable-atlas中的性质。它的参数变换$\mathbf{h}(\bar u, \bar v) = (\bar u, \bar v)/(\bar u^2 + \bar v^2)$是单位圆内的反演，其雅可比行列式为$-1/(\bar u^2 + \bar v^2)^2 < 0$。若在第二张坐标图中把$\bar v$改为$-\bar v$，行列式就变为正。
:::

## 莫比乌斯带

设$\mathbf{r}$为@eq:surf-mobius给出的映射，它对所有实数$u$及$|v| < \tfrac{1}{2}$有定义，再设$M$是它的像，即去掉边缘后的开莫比乌斯带。@fig:rsf-orientation把它与球面作比较。该映射满足$\mathbf{r}(u + 2\pi, v) = \mathbf{r}(u, -v)$。它的限制
$$ \mathbf{x} = \mathbf{r}\big|_{(0, 2\pi) \times (-\frac12, \frac12)} , \qquad \mathbf{y} = \mathbf{r}\big|_{(-\pi, \pi) \times (-\frac12, \frac12)} $$
是单射且正则的，它们是$M$的坐标图。它们共同覆盖$M$。

公共部分$\mathbf{x}(U) \cap \mathbf{y}(V)$分成两片。在$0 < u < \pi$的那一片上，参数变换是恒等变换，行列式为$+1$。在$\pi < u < 2\pi$的那一片上，在坐标图$\mathbf{x}$中的点$\mathbf{r}(u, v)$在坐标图$\mathbf{y}$中是$\mathbf{r}(u - 2\pi, -v)$。所以这个变换是$(u, v) \mapsto (u - 2\pi, -v)$，行列式为$-1$。如果在一张坐标图中改变$v$的符号，这两个行列式就互换，问题依然存在。这正是@prop:mobius-not-orientable沿中心圆找到的@eq:rsf-change-normal符号。该命题表明$M$没有单位法向量场，所以由@thm:rsf-orientable-atlas可知，$M$的任何图册都无法做得更好。

::: figure fig:rsf-orientation {fig=g3-rsf-orientation width=1.0}
左：球面上的向外单位法向量场。右：莫比乌斯带及其沿中心圆的坐标图法向量。绕行一圈后，法向量回到起点，但方向相反。
:::

开莫比乌斯带不是$\mathbb{R}^3$中的闭集，也不紧致。这是必要的。$\mathbb{R}^3$中每个紧致正则曲面都可定向@samelson1969。因此，像射影平面或克莱因瓶这样不可定向的紧致曲面，不是$\mathbb{R}^3$中的正则曲面。它可以浸入$\mathbb{R}^3$，但此时会自交。

::: check chk:rsf-orientation
1. 在圆柱面$x^2 + y^2 = 1$上给出一个单位法向量场。
2. 证明坐标图$\mathbf{x}(u, v) = (u, v, f(u, v))$给出朝上的法向量。
3. 为何@thm:rsf-orientable-atlas的证明使用圆盘上的坐标图，而非所有开集上的坐标图？
:::
