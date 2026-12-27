---
title: 单纯复形与Δ复形
---

为计算同调，我们把空间切分成单纯形：点、线段、三角形、四面体及其高维对应物。每个单纯形给顶点规定了顺序，这决定了边界的符号。本节对这样的切分构造链复形，并计算环面、射影平面和克莱因瓶的同调。

## 单纯形

::: definition def:shom-standard-simplex (标准单纯形)
维度为$n$的**标准单纯形**，指的是这样的集合：
$$ \Delta^n = \{ (t_0, \ldots, t_n) \in \mathbb{R}^{n+1} : t_i \ge 0 \text{ for all } i, \ t_0 + \cdots + t_n = 1 \} . $$
它的顶点是单位向量$e_0, \ldots, e_n$。对$0 \le i \le n$，面映射$\delta_i \colon \Delta^{n-1} \to \Delta^n$在位置$i$处插入一个$0$：
$$ \delta_i (t_0, \ldots, t_{n-1}) = (t_0, \ldots, t_{i-1}, 0, t_i, \ldots, t_{n-1}) . $$
:::

所以$\Delta^0$是一个点，$\Delta^1$是一条线段，$\Delta^2$是一个三角形，$\Delta^3$是一个四面体（@fig:shom-simplices）。单纯形$\Delta^n$是凸的，而且是紧的。面映射$\delta_i$是仿射映射，它把$\Delta^{n-1}$的顶点$e_0, \ldots, e_{n-1}$按原顺序映到$\Delta^n$中除$e_i$以外的顶点上。它的像是与$e_i$相对的边界面。

::: figure fig:shom-simplices {fig=g5-shom-simplices width=0.95}
单纯形$\Delta^0$、$\Delta^1$、$\Delta^2$和$\Delta^3$及其按顺序排列的顶点。每条边都从低顶点指向高顶点。$\Delta^3$中与$e_0$相对的面涂有阴影。
:::

面映射之间满足一个恒等式。对$i < j$，复合映射$\delta_j \circ \delta_i \colon \Delta^{n-2} \to \Delta^n$在位置$i$和$j$处都置零。复合映射$\delta_i \circ \delta_{j-1}$先在位置$j - 1$处置零，再在位置$i \le j - 1$处置零，于是把第一个零移到了位置$j$。所以
$$ \delta_j \circ \delta_i = \delta_i \circ \delta_{j-1} \qquad \text{for } i < j . $$ {#eq:shom-face-identity}

更一般地，设$v_0, \ldots, v_n$是$\mathbb{R}^m$中的点。我们用$[v_0, \ldots, v_n] \colon \Delta^n \to \mathbb{R}^m$记仿射映射$(t_0, \ldots, t_n) \mapsto t_0 v_0 + \cdots + t_n v_n$。那么有$[v_0, \ldots, v_n] \circ \delta_i = [v_0, \ldots, \hat{v}_i, \ldots, v_n]$，其中帽子表示略去$v_i$。

## 单纯复形

::: definition def:shom-simplicial-complex (单纯复形)
集合$V$上的一个**单纯复形**$\mathcal{K}$，是$V$的一族有限非空子集，称为它的单纯形。每个单点集$\{ v \}$都必须是单纯形，而且单纯形的每个非空子集也必须是单纯形。含有$n + 1$个元素的单纯形，其维数是$n$。如果$V$上有全序，就说这个复形是有序的。
:::

对于有限集$V = \{ 0, 1, \ldots, m \}$，其$\mathcal{K}$空间是各集合$\{ e_v : v \in s \}$的凸包的并集$|\mathcal{K}| \subseteq \mathbb{R}^{m+1}$，其中$s \in \mathcal{K}$取遍所有子集。例如，$\{ 0, 1, 2, 3 \}$中所有至多包含三个元素的非空子集构成一个单纯复形，其空间是四面体$\Delta^3$的边界，即一个球面。所有$14$三角形$\{ i, i+1, i+3 \}$与$\{ i, i+2, i+3 \}$模$7$@fig:cw-triangulation及其所有非空子集构成一个单纯复形，其空间是环面。一个其空间同胚于$X$的单纯复形称为$X$的三角剖分。

单纯复形是刚性的。不同的边有不同的端点对，所以有$V$个顶点的复形至多有$V(V-1)/2$条边。在环面的三角剖分中，每条边恰好属于两个三角形，所以$2E = 3F$。由$V - E + F = 0$（@prop:shom-euler）可得$E = 3V$，再由$3V \le V(V-1)/2$可得$V \ge 7$。下一个概念允许一个单纯形与自身粘合，并由此得到只有一个顶点的环面。

## 三角复形

::: definition def:shom-delta-complex (三角复形)
一个**三角复形**$X$是一组集合$X_0, X_1, X_2, \ldots$，带有映射$d_i \colon X_n \to X_{n-1}$，对应$n \ge 1$和$0 \le i \le n$，即面映射，使得
$$ d_i \circ d_j = d_{j-1} \circ d_i \qquad \text{for } i < j . $$ {#eq:shom-delta-identity}
$X_n$的元素是$n$-单形。$X$的空间$|X|$是各空间$X_n \times \Delta^n$的不交并的商，其中$X_n$取离散拓扑，商关系为：对所有$x \in X_n$和$t \in \Delta^{n-1}$，$(d_i x, t) \sim (x, \delta_i t)$。映射$\sigma_x \colon \Delta^n \to |X|$，$t \mapsto [x, t]$，是$x$的特征映射。
:::

空间$Y$上的Δ复形结构，是指一个Δ复形$X$连同同胚$|X| \cong Y$。若所有$X_n$都是有限集，且当$n$充分大时$X_n$为空集，则称该复形是有限的。这个关系把每个$n$-单纯形$x$的第$i$个面粘到单纯形$d_i x$上。恒等式@eq:shom-delta-identity与@eq:shom-face-identity一致，因此各面的粘合彼此相容：$\sigma_x \circ \delta_j \circ \delta_i = \sigma_x \circ \delta_i \circ \delta_{j-1}$是$d_i d_j x = d_{j-1} d_i x$的特征映射。

空间$|X|$是一个 CW 复形，每个$x \in X_n$对应一个$n$-胞腔。它的$n$-骨架由$(n-1)$-骨架在每个$x \in X_n$上黏贴一个$\Delta^n$的副本得到，黏贴沿$\sigma_x$限制到$\Delta^n$的边界。单形$\Delta^n$同胚于圆盘$D^n$，其边界在球面上，所以这是如@def:cw-complex中的胞腔黏贴。开胞腔是开单形的像，即所有$t_i > 0$的点。

一个有序单纯复形$\mathcal{K}$是一个Δ复形。设$X_n$为其中维度为$n$的单纯形的集合。将每个单纯形写成$[v_0, \ldots, v_n]$，其中$v_0 < \cdots < v_n$，并令$d_i$省略$v_i$。对于$i < j$，等式@eq:shom-delta-identity的两边都省略了$v_i$和$v_j$。空间$|X|$与$|\mathcal{K}|$通过映射$[x, t] \mapsto [v_0, \ldots, v_n](t)$同胚，其中$v_k$读作$e_{v_k}$。

圆有一个Δ复形结构：一个顶点$v$和一条边$e$，其中$d_0 e = d_1 e = v$。它的空间是$\Delta^1$把两个端点粘合起来，也就是$S^1$。单纯复形至少需要三个顶点才能表示圆。

## 单纯同调

设$X$是一个Δ复形。simplicial $n$-链群$C^\Delta_n(X)$是以$X_n$为基的自由阿贝尔群。它的元素是有限和$\sum_x m_x x$，其中$m_x$为整数。一个$n$-单纯形的边界是其各面的交错和，
$$ \partial x = \sum_{i=0}^{n} (-1)^i \, d_i x , $$ {#eq:shom-boundary}
于是$\partial$按线性性可推广到链上。对于边$e$，有$\partial e = d_0 e - d_1 e$，即终点减去起点。对于三角形$[v_0, v_1, v_2]$，有$[v_1, v_2] - [v_0, v_2] + [v_0, v_1]$。边$[v_0, v_2]$与三角形的绕行方向相反，所以带符号$-1$（@fig:shom-boundary）。

::: figure fig:shom-boundary {fig=g5-shom-boundary width=0.75}
$2$-单纯形$[v_0, v_1, v_2]$的边界。左边是带箭头的三角形。右边是它的边界$[v_1, v_2] - [v_0, v_2] + [v_0, v_1]$：边$[v_0, v_2]$带符号$-1$，三条边按这个符号恰好绕三角形一圈。这个$1$-链的边界是$(v_2 - v_1) - (v_2 - v_0) + (v_1 - v_0) = 0$。
:::

::: proposition prop:shom-dd (两次取边界得零)
设$X$是具有映射$d_i \colon X_n \to X_{n-1}$的集合族$X_n$，且满足条件@eq:shom-delta-identity，令$\partial$在以$X_n$为基的自由阿贝尔群上由@eq:shom-boundary定义。则$\partial \circ \partial = 0$。
:::

::: proof
对于$x \in X_n$，
$$ \partial \partial x = \sum_{j=0}^{n} \sum_{i=0}^{n-1} (-1)^{i+j} \, d_i d_j x . $$
将和拆分为含$i < j$的项与含$i \ge j$的项。对于$i < j$，@eq:shom-delta-identity给出$d_i d_j x = d_{j-1} d_i x$，这是索引对$(i', j') = (j - 1, i)$的项。该对具有$i' \ge j'$，其符号$(-1)^{i + j - 1}$与$(-1)^{i+j}$相反。映射$(i, j) \mapsto (j - 1, i)$是将具有$i < j$的对一一对应到具有$i' \ge j'$的对的双射，其逆映射为$(i', j') \mapsto (j', i' + 1)$。因此各项成对抵消，且$\partial \partial x = 0$。
:::

所以带有边界@eq:shom-boundary的群$C^\Delta_n(X)$构成@def:shom-chain-complex意义下的链复形。

::: definition def:shom-simplicial-homology (单纯同调)
Δ复形$X$的**单纯同调**就是它的链复形的同调：$H^\Delta_n(X) = H_n(C^\Delta(X))$。
:::

若$X$是有限的，则$C^\Delta_n(X) \cong \mathbb{Z}^{c_n}$，其中$c_n$是$n$-单纯形的个数，且@thm:shom-snf-homology可用来计算$H^\Delta_n(X)$。先验地说，这些群依赖于Δ复形，而不只依赖于它的空间。第6.7节说明，它们只依赖于空间。

::: example ex:shom-tetrahedron (四面体的边界)
设$X$为集合$\{ 0, 1, 2, 3 \}$的所有非空真子集的有序单纯复形。它有$4$个顶点、$6$条边和$4$个三角形，其空间是球面$S^2$。每两个顶点之间都有一条边，因此每个顶点$j$同调于顶点$0$，且$H^\Delta_0(X) \cong \mathbb{Z}$。

令$z$为$1$-闭链。对$1 \le i < j \le 3$，三角形$[0, i, j]$的边界为$[i, j] - [0, j] + [0, i]$。所以我们可以从$z$中减去这些边界的倍数，直到不再剩下满足$1 \le i < j$的边$[i, j]$。剩下的闭链$\sum_i m_i [0, i]$的边界为$\sum_i m_i \, i - (\sum_i m_i) \, 0$。它等于$0$仅当所有$m_i = 0$。所以每个闭链都是边界，且$H^\Delta_1(X) = 0$。

$2$-闭链$\sum m_s s$在其边界中的每条边上系数为$0$。每条边恰好位于两个三角形中，所以这由相邻三角形的系数确定每个三角形的系数，四个系数都由一个决定。该链
$$ [1, 2, 3] - [0, 2, 3] + [0, 1, 3] - [0, 1, 2] = \partial [0, 1, 2, 3] $$
是一个圈，并且生成全部圈。没有$3$-单纯形，所以$H^\Delta_2(X) \cong \mathbb{Z}$。
:::

## 三个曲面

下面每个曲面都是把一个正方形沿一条对角线切成两个三角形、再把边粘合而成。正方形的四个顶点是$(0, 0)$、$(1, 0)$、$(1, 1)$和$(0, 1)$。对角线$c$从$(0, 0)$连到$(1, 1)$。下三角形$\sigma$和上三角形$\tau$的顶点顺序与所有箭头方向一致。所以每个曲面都是某个Δ复形的空间，该复形有两个$2$-单纯形和三个$1$-单纯形$a$、$b$、$c$。在每种情形下，这两个三角形的两个词构成@def:cw-polygon-word意义下的一组词，因此由@prop:cw-word-surface可知该空间是闭曲面。

::: proposition prop:shom-torus (环面的同调) {lean="none: the proof needs the homology by the Smith normal form, which this library has not stated yet"}
对于@fig:shom-torus-delta中的Δ复形，环面有$H^\Delta_0 \cong \mathbb{Z}$、$H^\Delta_1 \cong \mathbb{Z}^2$、$H^\Delta_2 \cong \mathbb{Z}$，并且当$n \ge 3$时$H^\Delta_n = 0$。
:::

::: figure fig:shom-torus-delta {fig=g5-shom-torus-delta width=0.45}
环面作为Δ复形。边$a$和$b$按箭头方向粘合，因此四个角点成为同一个顶点$v$。对角线$c$把正方形分成下三角形$\sigma$和上三角形$\tau$。小数字表示每个三角形顶点的顺序。
:::

::: proof
边$a$从左到右沿底部和顶部延伸。边$b$从下往上沿左侧和右侧延伸。四个角被粘合到一个顶点$v$上，因此$\partial a = \partial b = \partial c = v - v = 0$。下方三角形是$\sigma = [(0, 0), (1, 0), (1, 1)]$，其面为$d_0 \sigma = b$、$d_1 \sigma = c$和$d_2 \sigma = a$。上方三角形是$\tau = [(0, 0), (0, 1), (1, 1)]$，其面为$d_0 \tau = a$、$d_1 \tau = c$和$d_2 \tau = b$。所以
$$ \partial \sigma = a + b - c , \qquad \partial \tau = a + b - c . $$
由于$\partial_1 = 0$，得到$H^\Delta_0 = \mathbb{Z} v$。次数为$1$的圈构成$\mathbb{Z}^3$，边界是$a + b - c$的倍数。向量$a$、$b$、$a + b - c$构成$\mathbb{Z}^3$的基，所以$H^\Delta_1 \cong \mathbb{Z}^2$，并以$a$和$b$的类为基。一个$2$-链$m \sigma + n \tau$的边界是$(m + n)(a + b - c)$，它等于$0$当且仅当$n = -m$。所以$H^\Delta_2 = \mathbb{Z} (\sigma - \tau) \cong \mathbb{Z}$。
:::

::: proposition prop:shom-rp2 (射影平面的同调) {lean="none: the proof needs the homology by the Smith normal form, which this library has not stated yet"}
对于@fig:shom-rp2-delta中的Δ复形，射影平面有$H^\Delta_0 \cong \mathbb{Z}$、$H^\Delta_1 \cong \mathbb{Z}/2$，并且当$n \ge 2$时$H^\Delta_n = 0$。
:::

::: figure fig:shom-rp2-delta {fig=g5-shom-rp2-delta width=0.45}
射影平面作为Δ复形。正方形的对边通过绕中心的反射粘合，因此角点组成两个顶点$v$：$(0, 0)$和$(1, 1)$；以及$w$：$(1, 0)$和$(0, 1)$。边$a$和$b$都从$v$连到$w$，对角线$c$从$v$连到$v$。
:::

::: proof
把正方形每个边界点$p$与点$(1, 1) - p$粘合，得到的是把圆盘边界上的对径点粘合起来的空间，即$\mathbb{R}P^2$。边$a$从$(0, 0)$连到$(1, 0)$，又从$(1, 1)$连到$(0, 1)$。边$b$从$(0, 0)$连到$(0, 1)$，又从$(1, 1)$连到$(1, 0)$。所以$\partial a = \partial b = w - v$，且$\partial c = 0$。两个三角形是$\sigma = [(0, 0), (1, 1), (1, 0)]$和$\tau = [(0, 0), (1, 1), (0, 1)]$，并且
$$ \partial \sigma = b - a + c , \qquad \partial \tau = a - b + c . $$
$\partial_1$的像是$\mathbb{Z} (w - v)$，所以$H^\Delta_0 \cong \mathbb{Z}^2 / \mathbb{Z} (w - v) \cong \mathbb{Z}$。$1$-闭链$x a + y b + z c$正是满足$x + y = 0$的那些。它们构成以$a - b$和$c$为基的自由群。在这个基下$\partial \sigma = -(a - b) + c$和$\partial \tau = (a - b) + c$。以$(-1, 1)$和$(1, 1)$为列的矩阵行列式为$-2$，其 Smith 标准形为$\operatorname{diag}(1, 2)$。所以$H^\Delta_1 \cong \mathbb{Z}/2$，由$c$的类生成。最后，$\partial (m \sigma + n \tau) = (n - m)(a - b) + (m + n) c$等于$0$仅对$m = n = 0$成立，所以$H^\Delta_2 = 0$。
:::

::: proposition prop:shom-klein (克莱因瓶的同调群) {lean="none: the proof needs the homology by the Smith normal form, which this library has not stated yet"}
克莱因瓶的德尔塔复形中，兰兰有$H^\Delta_0 \cong \mathbb{Z}$、$H^\Delta_1 \cong \mathbb{Z} \oplus \mathbb{Z}/2$和$H^\Delta_n = 0$对于$n \ge 2$，对于@fig:shom-klein-delta的德尔塔复形而言。
:::

::: figure fig:shom-klein-delta {fig=g5-shom-klein-delta width=0.45}
把克莱因瓶看作德尔塔复形。底面和顶面从左到右都带有边$a$。左侧有向上的边$b$，右侧有向下的边$b$，所以侧边的粘合带有扭转。所有角点合并为一个顶点$v$。
:::

::: proof
粘合关系是$(s, 0) \sim (s, 1)$和$(0, t) \sim (1, 1 - t)$。从$(0, 0)$出发沿边界逆时针读，得到单词$a b^{-1} a^{-1} b^{-1}$。如果把$b^{-1}$改名为$a$，把$a$改名为$b$，它就成为$b a b^{-1} a$，也就是$a b a b^{-1}$的一个循环移位。所以这个空间是$K$个@prop:svk-surfaces的克莱因瓶。所有角点都是一个顶点，所以$\partial_1 = 0$和$H^\Delta_0 \cong \mathbb{Z}$。这些三角形是$\sigma = [(0, 0), (1, 1), (1, 0)]$和$\tau = [(0, 0), (0, 1), (1, 1)]$，其中
$$ \partial \sigma = b - a + c , \qquad \partial \tau = a - c + b . $$
向量$e_1 = a + b - c$、$b$和$c$构成$\mathbb{Z}^3$的一组基，因为$a = e_1 - b + c$。在这组基下，$\partial \tau = e_1$和$\partial \sigma = 2b - e_1$。所以边界由$e_1$和$2b$生成，而$H^\Delta_1 \cong \mathbb{Z}/2 \oplus \mathbb{Z}$中，$b$的阶为$2$，$c$的阶为无穷。边界$\partial (m \sigma + n \tau) = (n - m) a + (m + n) b + (m - n) c$只在$m = n = 0$时等于$0$，所以$H^\Delta_2 = 0$。
:::

三个曲面在$H_2$和$H_1$的扭元上不同。环面有一个$2$-闭链：把它的三角形带符号相加，每条边上的系数互相抵消。另外两个曲面没有这样的闭链：对它们来说，这样相加后总有边留下系数$\pm 2$。这是它们单侧带的代数痕迹。$\mathbb{R}P^2$的扭元来自边$c$：这两个三角形的边界是$2c$，所以$2c$是边界，而$c$不是。

## 机器生成的边界矩阵

一个有限单纯复形由它的面（facets）给出，即不包含在更大单纯形中的单纯形。程序列出这些面和它们的子面，并构造边界矩阵。

::: algorithm alg:shom-boundary (由面得到边界矩阵)
1. 输入：一组面，每个面是由有序集合中的顶点组成的集合
2. 对每个面，把它所有的非空子集加入单纯形集合；把每个单纯形写成一个有序列表$[v_0, \ldots, v_n]$
3. 按维数对每一维的单纯形排序$n$并编号为$0, 1, \ldots, c_n - 1$
4. 对每个$n \ge 1$，从大小为$c_{n-1} \times c_n$的零矩阵$D_n$开始
5. 对每个$n$-单形$s$（编号为$k$），以及从$0$到$n$的每个$i$，求去掉$v_i$后的$s$的编号$j$。把$D_n$的$(j, k)$条目设为$(-1)^i$。
6. 返回$c_0, c_1, \ldots$和$D_1, D_2, \ldots$
:::

函数`Boundary`在`examples/G5/homology/homology.go`中实现@alg:shom-boundary，函数`Homology`实现@alg:shom-homology。对于@fig:cw-triangulation的$7$顶点环面，计数为$c = (7, 21, 14)$。秩为$r_1 = 6$和$r_2 = 13$，所有不变因子都是$1$。@fig:shom-snf展示了$D_1$及其史密斯标准形。所以$b_0 = 7 - 6 = 1$、$b_1 = 21 - 6 - 13 = 2$和$b_2 = 14 - 13 = 1$，与单顶点德尔塔复形（@prop:shom-torus）相同的群$\mathbb{Z}$、$\mathbb{Z}^2$、$\mathbb{Z}$。

::: figure fig:shom-snf {fig=g5-shom-snf width=0.95}
$7$顶点环面的边界矩阵$D_1$有$7$行（对应顶点）和$21$列（对应边），图中对比了@alg:shom-snf前后的形式。深色格是$+1$，浅色格是$-1$。$D_1$的每一列有一个$-1$和一个$+1$。它的史密斯标准形对角线上有六个$1$，所以$r_1 = 6$。
:::

包的测试也运行了$6$顶点的射影平面。它的十个三角形是$\{0,1,2\}$、$\{0,2,3\}$、$\{0,3,4\}$、$\{0,4,5\}$、$\{0,1,5\}$、$\{1,2,4\}$、$\{2,3,5\}$、$\{1,3,4\}$、$\{2,4,5\}$、$\{1,3,5\}$。计数为$(6, 15, 10)$，其中$r_1 = 5$和$r_2 = 10$。$D_2$的不变因子是九个$1$和一个$2$。所以$H_0 \cong \mathbb{Z}$、$H_1 \cong \mathbb{Z}/2$和$H_2 = 0$，与两个三角形的德尔塔复形相同。

::: check chk:shom-simplicial
1. 计算 $\partial [v_0, v_1, v_2, v_3]$，并手动验证其边界为 $0$。
2. 给$S^2$一个包含两个三角形的德尔塔复形结构。它需要多少个顶点和边？
3. 在@prop:shom-rp2中，证明$c$不是边界，而$2c$是边界。
:::
