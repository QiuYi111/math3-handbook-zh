---
title: 链接：étalé空间
---

F6 用每个层构造了一个底空间上的空间，即其 étalé 空间。本节说明解析延拓的曲面是这样一个空间的一部分。后续章节并不依赖此内容。

## 全纯芽的 étalé 空间 {#sec:brc-link-etale link=F6}

$\mathbb{C}$的开集上的全纯函数构成一个层$\mathcal{O}$。在$z_0$处的芽是关于$z - z_0$的幂级数，且收敛半径为正。其 étalé 空间$\operatorname{Et}(\mathcal{O})$是所有芽的集合，带有到$\mathbb{C}$的映射$\pi$以及拓扑@def:shv-etale。基本开集是某个函数$f$在圆盘$U$上的芽组成的集合，且$\pi$把该基本开集同胚地映到$U$上。

这个空间是豪斯多夫空间。位于不同点上方（就是投影到不同点）的两个芽由$\pi$分离。设$[f]_{z_0} \ne [g]_{z_0}$，其中$f$和$g$在以$z_0$为圆心的圆盘$U$上全纯。若$f$与$g$在$U$上方的基本集相交，则$f$与$g$将在$U$中某点附近相等。由恒等定理（@thm:cif-identity），它们将在$U$上相等，于是这两个芽相等。由于$\pi$是局部同胚，基本集上的坐标图$\pi$使$\operatorname{Et}(\mathcal{O})$的每个连通分支成为黎曼面。一个分支有可数基，这是庞加莱-沃尔泰拉定理，我们不加证明地使用。在该分支上，赋值映射$[f]_z \mapsto f(z)$是全纯的，因为在基本集上它等于$f \circ \pi$。

一条路径在$\operatorname{Et}(\mathcal{O})$上覆盖$\mathbb{C}$中的一条路径，且沿该路径的芽组成沿该路径的解析延拓（@def:gz-continuation-path）。反过来，沿路径的每个延拓都是芽的路径。所以，一个芽的连通分支就是它的全部延拓组成的集合，即魏尔斯特拉斯意义下该芽的黎曼面，其中$\pi$和赋值映射是两个函数$x$和$y$。

对于在$1$处的对数芽，它的全部延拓就是在$\mathbb{C} \setminus \{ 0 \}$中的圆盘上$\log$各分支的芽。赋值映射把这个分支双射到$\mathbb{C}$，此时$\pi$就是$\exp$。因此，这个分支就是平面，通过覆盖映射$\exp$覆盖$\mathbb{C} \setminus \{ 0 \}$，正如 F6 第 12.7 节所述。

对于@eq:brc-algebraic中那样的不可约$F(x, y)$，取一个根$y_j(x)$在点$x_0 \notin S$处的芽。在$\mathbb{C} \setminus S$上方，映射$[y_j]_x \mapsto (x, y_j(x))$把它的各个延拓与第 2.5 节的曲线$X_0$一一对应。由@thm:brc-algebraic-function中的连通性，全部$n$个根位于同一个分支（@fig:brc-etale）。该分支可能包含$S$中某些点上方的芽，那里根是全纯的，但它会漏掉$y$有极点或分支点的那些点。在那里，$y$不是$x$的全纯函数，所以那里没有$\mathcal{O}$的芽。étalé 空间给出$X$去掉有限多个点，第 2.5 节的坐标图$t$再把它们补上。

由@thm:shv-etale-equivalence，每个局部同胚都是其截面层的 étalé 空间。所以$X \setminus f^{-1}(B) \to Y \setminus B$对@prop:brc-covering-off-branch的覆盖就是其局部截面层的 étalé 空间，这些局部截面是$f$的局部逆。

::: figure fig:brc-etale {fig=g6-brc-etale width=0.8}
$\sqrt{z}$在圆$|z| = 1$上的芽。每个点上方有两个点，代表两个芽；弧线把互相沿圆延拓的芽连接起来。沿$0$绕一圈，每个芽变为另一个芽，所以两层在去心平面上构成一个分支。
:::
