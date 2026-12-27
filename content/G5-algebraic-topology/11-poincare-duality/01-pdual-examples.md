---
title: 对偶细胞
---

本节证明三角剖分曲面（带庞加莱对偶胞）的对偶性。证明很短，并说明了第9章中转置边界矩阵为何出现。这一证明在高维的情形有缺口，由此引出后面各节的奇异方法。

## 曲面的对偶胞

设$\mathcal{K}$为一个有限单纯复形（@def:shom-simplicial-complex），其多面体是一个闭曲面$M$。我们假设每条边恰好属于两个三角形，且在每个顶点$v$处的三角形构成一个圈，其中两个相邻的三角形共享一条在$v$处的边。第5章和第6章中的所有三角剖分都具有这两个性质。记$b(s)$为单纯形$s$的重心。$\mathcal{K}$（@def:exc-subdivision）的重心剖分包含单纯形$[b(s_0), \ldots, b(s_m)]$，满足$s_0 \subsetneq s_1 \subsetneq \cdots \subsetneq s_m$。

::: definition def:pdual-dual-cells (对偶细胞) {lean="none: the definition uses the barycentric subdivision of a simplicial complex, which Mathlib does not have"}
$\mathcal{K}$中单纯形$s$的对偶胞$s^\vee$是重心剖分中满足$s_0 = s$的单纯形$[b(s_0), \ldots, b(s_m)]$的并。这些胞$s^\vee$构成$M$的**对偶胞分解**。
:::

在曲面上有三种情形。

- 三角形$t$的对偶细胞是点$b(t)$。
- 一条边$e$的对偶胞是经过$b(t)$到$b(e)$再到$b(t')$的路径，其中$t$和$t'$是位于$e$处的两个三角形。该路径在$e$处穿过一次，且在中点处穿过。
- 顶点$v$的对偶胞是小三角形$[b(v), b(e), b(t)]$的并，其中$v \in e \subset t$。它是一个围绕$v$的多边形，每个在$v$处的三角形对应一个顶点$b(t)$，每条在$v$处的边对应一条边。

因此，有$d$条边的顶点给出有$d$条边的多边形。在@fig:pdual-opening的环面上，每个顶点有$6$条边，顶点的对偶胞是六边形。

::: proposition prop:pdual-dual-surface (三角化曲面的对偶性) {lean="none: the statement uses dual cells, which this library has not defined yet"}
设$\mathcal{K}$按上面的方式三角剖分闭曲面$M$，有$V$个顶点、$E$条边和$F$个三角形。

1. 对偶胞是$M$上的CW结构的胞，包含$F$个维数为$0$的胞，$E$个维数为$1$的胞，以及$V$个维数为$2$的胞。
2. 系数取$\mathbb{Z}/2$时，对偶结构的细胞链复形是$\mathcal{K}$的单纯余链复形，次数相反：$s^\vee \mapsto s^*$把$C_{2-k}$映到$C^k$上，把边界映到余边界上。
3. 假设三角形可以定向，使每条边处的两个三角形在该边上诱导相反的定向。那么同样的结论在$\mathbb{Z}$上也成立，矩阵为
$$ \partial^\vee_1 = \partial_2^T , \qquad \partial^\vee_2 = - \partial_1^T . $$ {#eq:pdual-dual-matrices}

所以$H_{2-k}(M; \mathbb{Z}/2) \cong H^k(M; \mathbb{Z}/2)$对每个这样的$M$都成立，并且情形3中$H_{2-k}(M) \cong H^k(M)$成立。
:::

::: proof
1. $s^\vee$的内部是$s^\vee$中除去含$s$的边和三角形的胞后剩下的部分。它是一个点、一条开弧或一个开圆盘。每个单纯形$[b(s_0), \ldots, b(s_m)]$都位于$s_0^\vee$中，其内部点只位于$s_0^\vee$的内部。因此，对偶胞的内部划分$M$。 $e^\vee$的边界是$\{ b(t), b(t') \}$，$v^\vee$的边界是$v$处的边$e$的胞$e^\vee$的并。因此，对偶胞构成一个CW结构。
2. 细胞$e^\vee$在两个三角形在$e$处的点$b(t)$和$b(t')$结束。多边形$v^\vee$沿着每条边$e^\vee$运行一次，且经过$v \in e$。因此，细胞边界在$(t^\vee, e^\vee)$处有入口$\pm 1$当且仅当$e \subset t$，在$(e^\vee, v^\vee)$处有入口$v \in e$当且仅当@def:cell-degree。模$2$而言，这些就是$\partial_2^T$和$\partial_1^T$的入口，它们是通过@eq:coh-coboundary和@alg:coh-coboundary得到的余边界矩阵。
3. 以三角形为基础定向$e^\vee$：一个三角形使$e$取符号$-1$，另一个使$+1$。于是$\partial e^\vee = \sum_t [\partial t : e] \, t^\vee$，所以$\partial^\vee_1 = \partial_2^T$。按$v$处三角形的定向来定向每个多边形$v^\vee$。在原点画出$v$，把$v$处的三角形画成逆时针方向，并画一条边$e$，从正实轴上的点$a$到$v$。使$e$取符号$+1$的三角形沿$e$从$a$到$v$，所以它位于轴的下方。于是$e^\vee$向下穿过轴，这正是绕$v$的顺时针方向。所以$e^\vee$以符号$- [\partial e : v]$进入$\partial v^\vee$，并且$\partial^\vee_2 = - \partial_1^T$。于是映射$v^\vee \mapsto - v^*$、$e^\vee \mapsto e^*$和$t^\vee \mapsto t^*$构成链复形的同构。

两个CW结构都通过@thm:cell-cellular-singular计算$H_\bullet(M)$，单纯余链通过@prop:coh-cellular计算$H^\bullet(M)$。这就给出最后一个结论。
:::

第3部分的条件说明，对某种符号选择，$\sum_t t$是一个循环。第11.3节表明，这是$M$的一个定向，且该循环是基本类。用形式为@eq:coh-uct-z的万有系数定理，得到$H^k(M) \cong \mathbb{Z}^{b_k} \oplus T_{k-1}$。因此，第3部分给出$b_0 = b_2$以及一个自由群$H_1(M)$，因为$T_0 = 0$。

## 电脑生成的对偶细胞

Go包`duality`构建一个三角形的列表的对偶复形。

::: algorithm alg:pdual-dual-complex (曲面的对偶复形)
1. 输入：$\mathcal{K}$的三角形，为顶点编号$0, \ldots, V - 1$的三元组
2. 列出所有边，并验证每条边恰好属于两个三角形，且每个顶点处的三角形构成一个环。
3. 设定一个三角形的方向，并将该方向传递给每个邻接三角形，使得共享边的符号相反；若出现矛盾，则在模 $2$ 意义下处理。
4. 给每条边$e$赋对偶边，从符号为$-1$的三角形指向符号为$+1$的三角形，使$\partial^\vee_1 = \partial_2^T$
5. 对于每个顶点$v$，沿其三角形的循环走一遍，依次得到$v^\vee$的边，从而得到$\partial^\vee_2 = - \partial_1^T$
6. 检查$\partial^\vee_1 \partial^\vee_2 = 0$，并用Smith标准形（@thm:shom-snf-homology）计算对偶复形的同调
7. 返回胞数、两个矩阵和多边形
:::

对于@fig:pdual-opening的环面，程序找到$14$、$21$和$7$个对偶胞、$7$个六边形，以及同调$\mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$。对于亏格为$2$的曲面，即两个这样的环面的连通和，有$11$个顶点、$39$条边和$26$个三角形，程序找到$26$、$39$和$11$个胞，以及同调$\mathbb{Z}, \mathbb{Z}^4, \mathbb{Z}$。对于有$6$个顶点的$\mathbb{R}P^2$，步骤3遇到冲突。模$2$时，对偶有$10$个顶点、$15$条边和$6$个五边形，且$H_1 \cong \mathbb{Z}/2$。

## 贝蒂数的对称性

@prop:pdual-dual-surface的第3部分给出了torus和表面$M_g$的$b_k = b_{2-k}$。相同的对称性也适用于其他闭的定向流形，如@fig:pdual-betti所示。实射影空间$\mathbb{R}P^3$具有$H_\bullet = \mathbb{Z}, \mathbb{Z}/2, 0, \mathbb{Z}$，由@prop:cell-rpn得出，因此其贝蒂数为$1, 0, 0, 1$。空间$\mathbb{C}P^2$具有$1, 0, 1, 0, 1$，由@prop:cell-cpn得到。

::: figure fig:pdual-betti {fig=g5-pdual-betti width=0.85}
一些闭流形的贝蒂数$b_0, \ldots, b_n$以杆的形式表示。对于$S^2$，环面，$M_2$，$\mathbb{R}P^3$和$\mathbb{C}P^2$，它们从两端看都相同。对于$\mathbb{R}P^2$，整数贝蒂数$1, 0, 0$不对称，但其在$1, 1, 1$上的维数$\mathbb{Z}/2$是对称的。
:::

射影平面不成立，因为其三角形无法像第3部分那样定向。在$\mathbb{Z}/2$上没有这样的条件，且$H_\bullet(\mathbb{R}P^2; \mathbb{Z}/2)$的维数为$1, 1, 1$（@prop:coh-rpn）。

## 庞加莱的想法及其不足

在维度$n$中，一个$k$-单纯形的对偶胞的维度是$n - k$。因此，对偶结构的$C_{n-k}$是$C^k(\mathcal{K})$，庞加莱期望边界矩阵是转置矩阵，加上符号@poincare1899b。这得到$b_k = b_{n-k}$。

缺口在第 1 部分。单形$s$的对偶胞腔是以$s$的链环的某个细分上的锥，其中链环是由与$s$不相交、且与它张成一个单形的那些单形之并。当链环是球面时（例如曲面的情形），它是一个胞腔。在更高维中，一个单形的链环具有球面的同调，但不一定是球面，而且有些流形没有三角剖分。以下各节避开三角剖分，改用奇异同调。

::: check chk:pdual-examples
1. 四面体的边界是一个球面，有$4$个顶点、$6$条棱和$4$个三角形。描述它的对偶胞，并说出以这些对偶胞为表面的立体叫什么。
2. 三角剖分曲面的一个顶点落在$5$条边上。它的对偶胞有多少条边？有多少个三角形与它相接？
3. 为什么@prop:pdual-dual-surface的第2部分不需要三角形的定向？
:::
