---
title: 曲面与纽结
---

本卷的六个空间现在都可以研究了。本节计算由单词定义的闭曲面的群，用它们的阿贝尔化把它们区分开，然后转向空间中的两条曲线：一个圆和一个三叶结。

## 曲面单词

边界上写有单词的多边形按 G1 的方式粘合（@fig:spq-gluing-words）。我们从标记顶点出发，逆时针绕行一周，读这些边，并把字母相同的边按箭头方向对齐后粘合。当所有顶点归为同一类时，@lem:svk-polygon使粘合后的多边形成为一个带一个圆盘的 bouquet，而@thm:svk-attach-cell给出它的群：每个字母对应一个生成元，再加一个关系，就是那个单词本身。@fig:svk-surface-words中的单词列表就是第 8 章所用的列表。

::: figure fig:svk-surface-words {fig=g5-svk-surface-words width=1}
四个带单词的多边形，从标记顶点出发逆时针读取。(a) 环面，$a b a^{-1} b^{-1}$。(b) 射影平面，带 $a a$的圆盘：每个边界点与它的对径点粘合。(c) 克莱因瓶，$a b a b^{-1}$。(d) 亏格为$2$的曲面，带 $a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$ 的八边形。在每个多边形中，所有顶点都粘合为一个点。
:::

::: proposition prop:svk-surfaces (曲面的群) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
以下多边形将所有顶点粘合为一个点，所得空间的基群如下所示。

1. 环面 $T^2$，带 $a b a^{-1} b^{-1}$ 的正方形：$\langle a, b \mid a b a^{-1} b^{-1} \rangle \cong \mathbb{Z}^2$。
2. 射影平面 $\mathbb{R}P^2$，带 $a a$的圆盘：$\langle a \mid a^2 \rangle \cong \mathbb{Z}/2$。
3. 克莱因瓶 $K$，带 $a b a b^{-1}$ 的正方形：$\langle a, b \mid a b a b^{-1} \rangle$。
4. 亏格为$g \ge 1$的曲面 $M_g$，由 $4g$ 条边和单词 $a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$ 构成的多边形：具有 $2g$ 个生成元 $a_1, b_1, \dots, a_g, b_g$ 和一个关系 $[a_1, b_1] \cdots [a_g, b_g]$ 的群，其中 $[a, b] = a b a^{-1} b^{-1}$。
5. 对应$h \ge 1$的曲面 $N_h$，由 $2h$ 条边和单词 $a_1 a_1 a_2 a_2 \cdots a_h a_h$ 构成的多边形：$\langle a_1, \dots, a_h \mid a_1^2 a_2^2 \cdots a_h^2 \rangle$。
:::

::: proof
由@lem:svk-polygon和@thm:svk-attach-cell，结合 bouquet 的群 $F(S)$（@prop:svk-wedge），只需验证所有顶点属于同一类。按读取顺序把顶点编号为$v_0, v_1, \dots$。字母为$x$的边从$v_{i-1}$指向$v_i$，字母为$x^{-1}$的边箭头从$v_i$指向$v_{i-1}$。字母相同的两条边粘合时，它们的起点与起点粘合，终点与终点粘合。

对于顶点$v_0, \dots, v_4$上的块$a b a^{-1} b^{-1}$，边$a$把$v_0$与$v_3$粘合起来，把$v_1$与$v_2$粘合起来；边$b$把$v_1$与$v_4$粘合起来，把$v_2$与$v_3$粘合起来。所以五个顶点都在同一个类中。$M_g$的各个块共用它们的端点，所以$M_g$的所有顶点都在同一个类中，于是$M_1 = T^2$属于情形 1。对于$v_0, v_1, v_2$上的块$a a$，两条边把$v_0$与$v_1$粘合起来，把$v_1$与$v_2$粘合起来，这就解决了情形 5。情形 2 是$N_1$，即带有两条边$a a$的圆盘。这里，第二条边是第一条边在$z \mapsto -z$下的像，所以边界上每个点$z$都与$-z$粘合起来，这就是 G1 和第 1 章中的射影平面。对于$v_0, \dots, v_4 = v_0$上的$a b a b^{-1}$，边$a$把$v_0$与$v_2$粘合起来，把$v_1$与$v_3$粘合起来；边$b$把$v_1$与$v_4 = v_0$粘合起来，把$v_2$与$v_3$粘合起来。所以四个角都在同一个类中。情形 1 中$\mathbb{Z}^2$的群是@ex:svk-torus-cell。
:::

单词 $a b a b^{-1}$ 是 G1 中的单词 $a b a^{-1} b$ 从另一个角读起的形式，只是交换了$a$和$b$的名称，所以两者都给出克莱因瓶。情形 2 回答了 G2 的问题：射影平面的群是$\mathbb{Z}/2$。沿$\mathbb{R}P^2$中的一条线走一圈的回路不能缩为一点，但沿它走两圈的回路可以缩为一点。曲面 $N_h$ 也包括克莱因瓶：@exr:svk-klein-mobius表明$N_2$（单词 $a a b b$）与$K$有相同的群，而第 5 章表明$N_2$与$K$同胚。该章还证明，每个闭曲面都是$S^2$、$M_g$或$N_h$之一。

球面是带单词 $a a^{-1}$ 的圆盘。它的两个顶点没有粘合在一起，因此@lem:svk-polygon不适用。粘合后的边界是一条弧，弧是可缩的，所以群是平凡群（@prop:fgrp-sphere）。

## 关于射影平面平方的警告

G1 和第 1 章也给出$\mathbb{R}P^2$是带单词$a b a b$的正方形。人们容易直接读出$\langle a, b \mid a b a b \rangle$，但那个群是错的。令$c = a b$。则群为$\langle a, c \mid c^2 \rangle \cong \mathbb{Z} \ast \mathbb{Z}/2$，它是无限群。错误在于@lem:svk-polygon要求所有顶点属于同一类，而带$a b a b$的正方形有两个类，正如第 1 章所发现的。边$a$把左下角$v_0$与右上角$v_2$粘合，边$b$把$v_1$与$v_3$粘合。

@lem:svk-polygon的证明仍然成立，只需把 bouquet 换成粘合后的边界。这里粘合后的边界是一个图，有两个顶点$[v_0] = \{ v_0, v_2 \}$和$[v_1] = \{ v_1, v_3 \}$，一条从$[v_0]$到$[v_1]$的边 $a$，以及一条从$[v_1]$到$[v_0]$的边 $b$。它是一个圆。取边 $a$ 作为极大树。由@thm:svk-graph-free可知，它的群是$\mathbb{Z}$，由$c = [a \cdot b]$生成。圆盘沿$a b a b$的回路粘上，该回路是$c^2$。所以@thm:svk-attach-cell给出$\langle c \mid c^2 \rangle \cong \mathbb{Z}/2$，符合预期。一般地，在读单词之前，先把粘合后边界的极大树收缩掉。

## 区分这些曲面

@prop:svk-surfaces的群由群表示给出，而一般很难判断两个表示是否给出同一个群。它们的阿贝尔化容易比较。对于单词 $r$ 和字母 $s$，指数和 $e_s(r)$ 是$s$在$r$中指数的总和。所以$e_a(a b a b^{-1}) = 2$，$e_b(a b a b^{-1}) = 0$。

::: lemma lem:svk-abelianize (一个呈现的阿贝尔化) {lean="none: Mathlib has presented groups and the abelianization, but not the abelianization of a presentation"}
设 $G = \langle S \mid R \rangle$。则阿贝尔化 $G / G'$同构于 $\mathbb{Z}^S / L$，其中$L$是由$r \in R$对应的向量 $(e_s(r))_{s \in S}$生成的子群。
:::

::: proof
两个群都是阿贝尔群，我们证明：它们到任意阿贝尔群$A$的同态可以一一对应，且这种对应保持复合。同态$G/G' \to A$就是同态$G \to A$（@prop:hom-abelianization）。由 von Dyck 定理（@thm:pres-dyck），它是映射$f \colon S \to A$，使它到$F(S)$的扩张把每个$r \in R$都映为零。由于$A$是阿贝尔群，这个扩张以加法记法把$r$送到$\sum_s e_s(r) f(s)$。同态$\mathbb{Z}^S / L \to A$也是映射$f \colon S \to A$，满足对每个$r \in R$都有$\sum_s e_s(r) f(s) = 0$。让$A$依次取这两个群。由恒等映射得到的两个映射互为逆同构，因为它们固定字母所在的类。
:::

对于有限的$S$和$R$，把指数和写成矩阵，每条关系一行，每个字母一列。由@thm:fab-smith可知，存在可逆整数矩阵把它化为 Smith 标准形，对角线上为$d_1 \mid d_2 \mid \dots \mid d_\ell$，$d_i > 0$。则阿贝尔化为$\mathbb{Z}^{|S| - \ell} \oplus \mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_\ell$，其中形如$\mathbb{Z}/1$的项被消去，如@ex:fab-structure所示。

::: algorithm alg:svk-abelianize (有限表示的阿贝尔化)
1. 输入：一个有限表示 $\langle s_1, \dots, s_n \mid r_1, \dots, r_m \rangle$
2. 构建一个$m \times n$矩阵，其中第$i$行第$j$列的元素为$e_{s_j}(r_i)$。
3. 通过在$\mathbb{Z}$上做行、列变换，把矩阵化为 Smith 标准形
4. 设$d_1, \dots, d_\ell$为非零对角元素
5. 返回秩 $n - \ell$ 和挠系数 $d_i$，其中 $d_i > 1$
:::

函数`Abelianize`（位于`examples/G5/freegroup/freegroup.go`）按该算法进行。它把关系式作为字符串输入，小写字母表示生成元，大写字母表示其逆元，因此`abaB`等于$a b a b^{-1}$。它的测试检查下一推论中的四个群。克莱因瓶给出秩$1$和挠$2$，环面给出秩$2$，亏格为$2$的曲面给出秩$4$，群$\langle x, y \mid x^2 y^{-3} \rangle$给出秩$1$。

::: corollary cor:svk-abelianization-distinguishes (这些曲面不同) {lean="none: the proof needs the groups of the surfaces, which this library has not stated yet"}
$S^2$、$M_g$和$N_h$的群的阿贝尔化分别为
$$ 0, \qquad \mathbb{Z}^{2g}, \qquad \mathbb{Z}^{h-1} \oplus \mathbb{Z}/2 . $$
所以空间$S^2$、$M_g$（$g \ge 1$）和$N_h$（$h \ge 1$）中任意两个都不同伦等价，也没有任意两个同胚。特别地，$T^2$、$\mathbb{R}P^2$、$K$和$S^2$互不相同。
:::

::: proof
对于$M_g$，每个字母只出现一次，所以指数矩阵的是零行，$\ell = 0$，秩为$2g$。对于$N_h$，矩阵是行$(2, 2, \dots, 2)$。把其他列都减去第一列，得到$(2, 0, \dots, 0)$，所以$\ell = 1$，$d_1 = 2$，秩为$h - 1$。由@thm:fab-structure可知，秩和$d_i$在群的同构意义下决定群，并且由群决定，所以所列的群两两不同构。曲面$K$的矩阵为$(2, 0)$，与$N_2$有相同的阿贝尔化。同构的群有同构的阿贝尔化。同伦等价诱导群的同构（@thm:fgrp-homotopy-invariance），而同胚是同伦等价。
:::

阿贝尔化看不出一场。当$g \ge 2$时，$M_g$的群不是阿贝尔群，因为它满射到$F_2$（@exr:svk-genus-onto-free），但它的阿贝尔化是。下一个例子给出一个阿贝尔化为$\mathbb{Z}$但本身不是$\mathbb{Z}$的群：@fig:svk-trefoil中三叶结的群。

## 空间中的两条曲线

::: figure fig:svk-trefoil {fig=g5-svk-trefoil width=0.95}
环面上的三叶结。(a) 从上方看的环面，三叶结画在它上面。这个结绕轴转两圈，绕核心圆 $C_2$ 转三圈，核心圆用虚线画出。阴影圆环是绕$C_2$的实心环面 $T_2$，而$S^3$的其余部分，连同通过$\infty$闭合的轴 $C_1$，是另一个实心环面$T_1$。(b) 把环面画成正方形：结$k$是斜率为$3/2$的线，虚线$k'$在它旁边走，并且不碰到它。
:::

把$S^3$看作$\mathbb{C}^2$中的单位球，即满足$|z|^2 + |w|^2 = 1$的点$(z, w)$。设$p_\infty = (0, i)$。从$p_\infty$出发的球极投影，
$$ \sigma(x_1, x_2, x_3, x_4) = \frac{(x_1, x_2, x_3)}{1 - x_4}, \qquad z = x_1 + i x_2, \quad w = x_3 + i x_4 , $$
是从$S^3 \setminus \{ p_\infty \}$到$\mathbb{R}^3$的同胚。证明与@prop:tmap-stereographic相同，其逆映射为$y \mapsto (2y, |y|^2 - 1) / (|y|^2 + 1)$。圆$C_1 = \{ z = 0 \}$和$C_2 = \{ w = 0 \}$把$S^3$分成两个实心环面：$T_1 = \{ |z| \le |w| \}$围绕$C_1$，$T_2 = \{ |z| \ge |w| \}$围绕$C_2$。它们在环面$T = \{ |z| = |w| = 1/\sqrt{2} \}$处相交。映射$\sigma$把$C_2$送到平面$x_3 = 0$中的单位圆上，并把经过$p_\infty$的$C_1$送到$x_3$轴。

去掉一个点不改变这些补集的群。设$O$是$S^3$中的道路连通开集，且$p \in O$。在$O$中，围绕$p$的小开球$B$同胚于$\mathbb{R}^3$中的一个开球。因此$B \setminus \{ p \}$道路连通，同伦等价于$S^2$，并且是单连通的（@prop:htpy-punctured-space，@prop:fgrp-sphere）。集合$O \setminus \{ p \}$也道路连通。在$O$中取一条连接$O \setminus \{ p \}$中两点的路径。该路径与$p$相交的时刻构成一个紧集，它被$B$的原像的有限多个分支覆盖。在每个这样的分支中，取一个闭区间，使它包含这些时刻，且两端都映到$B \setminus \{ p \}$。在这个区间上，把原路径换成$B \setminus \{ p \}$中端点相同的一条路径。现在以$B \setminus \{ p \}$为基点，对$O \setminus \{ p \}$和$B$应用@thm:svk-van-kampen。因为$\pi_1(B)$和$\pi_1(B \setminus \{ p \})$都平凡，所以$\pi_1(O \setminus \{ p \}) \cong \pi_1(O)$。

::: proposition prop:svk-circle-complement (圆的补集) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
$\mathbb{R}^3$中一个圆的补集的群为$\mathbb{Z}$。
:::

::: proof
兰兰将$\mathbb{R}^3$移动到$\sigma(C_2)$，因此补集与$S^3 \setminus (C_2 \cup \{ p_\infty \})$位似。根据上述说明，其同调群为$S^3 \setminus C_2$，由具有$w \neq 0$的点构成。同伦$H_t(z, w) = ((1 - t) z, w) / |((1 - t) z, w)|$保持$w \neq 0$，固定$C_1$，并终止于$C_1$。因此它是$S^3 \setminus C_2$到圆$C_1$的变形收缩，其群为$\mathbb{Z}$（@thm:fgrp-circle）。
:::

生成元是一个绕圆一周的小圈，像手指上的一枚戒指。@exr:svk-two-lines去掉的是两条直线，而不是一个圆。现在设$k$是$T$上的曲线$\theta \mapsto (e^{2 i \theta}, e^{3 i \theta}) / \sqrt{2}$。它在$\mathbb{R}^3$中的像$\sigma(k)$是@fig:svk-trefoil中的三叶结。

::: proposition prop:svk-trefoil (三叶结的群) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
三叶结$k$在$S^3$中的补集，与$\sigma(k)$在$\mathbb{R}^3$中的补集，具有相同的群$\langle x, y \mid x^2 = y^3 \rangle$。
:::

::: proof
点$p_\infty$不在$k$上，所以根据上述说明，这两个补集有相同的群。记$\rho = |z|^2$，则$T$是集合$\rho = \frac12$。对于满足$z \neq 0$和$w \neq 0$的点，令$\operatorname{pr}(z, w) = (z / |z|, w / |w|) / \sqrt{2}$是它到$T$的投影；这个投影保持$z$和$w$的角度。令
$$ W = \{ |\rho - \tfrac12| < \tfrac14, \ \operatorname{pr}(z, w) \notin k \}, \quad U = \{ \rho < \tfrac12 \} \cup W, \quad V = \{ \rho > \tfrac12 \} \cup W . $$
这些集合是开集，$U \cup V = S^3 \setminus k$和$U \cap V = W$。

前一证明中的同伦$H_t$把$z$收缩，同时保持$z$和$w$的角度不变。$W$中满足$\rho > \frac12$的点在其投影处穿过$T$，而该投影不在$k$上，所以$H_t$把$U$映到$U$内。因此它是$U$到$C_1$的形变收缩。同样，收缩$w$把$V$形变收缩到$C_2$上。沿投影把$\rho$移到$\frac12$，把$W$形变收缩到$T \setminus k$上。在$z$和$w$的角度$(\theta_1, \theta_2)$中，环面$T$是$\mathbb{R}^2 / (2 \pi \mathbb{Z})^2$。线性映射$(u, v) \mapsto (2u + v, 3u + 2v)$的矩阵为$\left(\begin{smallmatrix} 2 & 1 \\ 3 & 2 \end{smallmatrix}\right)$，行列式为$1$；它给出$T$的一个同胚，把直线$v = 0$送到$k$。所以$T \setminus k$是一个开环带，其核心为$k'$，即直线$v = \pi$的像：曲线$\theta \mapsto (-e^{2 i \theta}, e^{3 i \theta}) / \sqrt{2}$。因此$U$、$V$和$W$道路连通，其群为$\mathbb{Z}$，由圆$x = C_1$、圆$y = C_2$和回路$k'$生成。

取$k'$上的基点为基点。$U$的收缩把$k'$送到回路$\theta \mapsto (0, e^{3 i \theta})$，它绕$C_1$三圈。所以沿基点轨迹改变基点后，$k'$等于$\pi_1(U)$中的$x^3$。同样，$k'$等于$\pi_1(V)$中的$y^2$。由@thm:svk-van-kampen和@prop:svk-amalgam-presentation可知，该群为$\langle x, y \mid x^3 = y^2 \rangle$。交换名称$x$和$y$。
:::

由@ex:svk-amalgam-23可知，该群满射到$S_3$，所以它不是阿贝尔群，特别地，它不是$\mathbb{Z}$。因此，$\mathbb{R}^3$没有同胚能把三叶结变成圆：三叶结是打结的。它的阿贝尔化是$\mathbb{Z}$，因为指数矩阵$(2, -3)$的 Smith 标准形为$(1, 0)$。所以仅凭阿贝尔化无法看出这个结。

::: check chk:svk-surfaces
1. 词为$a b c a^{-1} b^{-1} c^{-1}$的六边形的所有顶点是否都落在同一个等价类中？求粘合后六边形的群及其阿贝尔化。
2. @prop:svk-surfaces的列表中的哪个曲面的阿贝尔化是$\mathbb{Z}^3 \oplus \mathbb{Z}/2$？
3. 为什么投影$\operatorname{pr}$不能将点$W$映射到$k$？
:::
