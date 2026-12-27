---
title: 图的覆盖
---

A3为自由群的每个子群画了一个施雷尔图，并说它是圆束的覆盖空间。本节证明这一论断。然后，分类给出Nielsen–Schreier定理、一个判定元素是否属于子群的检验、子群的计数以及辫群。

## 施雷尔图是覆盖空间

设$S = \{ a_1, \dots, a_k \}$，设$X_k = \bigvee_S S^1$是$k$个圆@def:svk-bouquet的圆束，顶点为$x_0$。我们把$\pi_1(X_k, x_0)$等同于自由群$F_k = F(S)$。字母$a_i$是绕圆$a_i$一圈的闭路的类，单词$w$是闭路$\varphi_w$的类，如@sec:svk-cells所述。对$k = 2$，我们用$a$和$b$表示两个字母，$X_2$是八字形。

设$H$是$F_k$的子群。它的施雷尔图$\Sigma_H$对每个右陪集$H g$有一个顶点，并有一条标记为$a_i$的箭头，从$H g$指向$H g a_i$，如@sec:pres-nielsen-schreier所示。把它看作拓扑图（@def:svk-graph），令$p \colon \Sigma_H \to X_k$把每个顶点送到$x_0$，把每条标记为$a_i$的箭头沿其方向绕圆$a_i$一周。

::: proposition prop:covr-schreier (作为覆盖空间的施雷尔图) {lean="none: Mathlib has no Schreier graph"}
映射$p \colon \Sigma_H \to X_k$是覆盖映射，$\Sigma_H$连通，并且
$$ p_* \pi_1(\Sigma_H, H) = H . $$ {#eq:covr-schreier-subgroup}
$X_k$的每个路径连通覆盖空间都同构于某个施雷尔图$\Sigma_H$，它的片数是$H$的指数。
:::

::: proof
地图$p$是连续的，因为它在每条闭合边上的连续性成立。设$U$为$x_0$的开星：即在圆周上距离$x_0$小于$\frac12$的所有点。在$\Sigma_H$的每个顶点处，恰好有一个标记为每种标签的箭头起始，也恰好有一个箭头终止，正如A3所指出的那样，因为右乘以$a_i$是陪集的一个双射。因此，$p$将每个顶点的开星同胚地映射到$U$。前像$p^{-1}(U)$是这些开星的不交并。对于位于圆圈$a_i$内部的一点，若避开$x_0$的开弧被均匀覆盖，每个标记为$a_i$的箭头内包含一个开弧作为片。因此，$p$是一个覆叠映射。

环$\varphi_w$从顶点$H$的提升沿着$w$的字母所命名的箭头走：遇到$a_i$向前走，遇到$a_i^{-1}$向后走。这是A3中从$H$出发的路线$w$，它终止于顶点$H w$。因此该图是连通的，而提升是环当且仅当$H w = H$，也就是当$w \in H$时。由@prop:covr-injective，这就证明了@eq:covr-schreier-subgroup。花束是图，因此是道路连通的、局部道路连通的，并且是半局部单连通的。因此由@prop:covr-isomorphic，以子群$H$为子群的连通覆盖空间同构于$\Sigma_H$，而由@prop:covr-sheets，它的叶数是$H$的指数。
:::

把$n$叶覆盖图$1, \dots, n$的顶点编号，以$1$为基点。对每个标签$a_i$，标记为$a_i$的箭头定义一个置换$\sigma_i$，它把每条箭头的起点送到终点。反过来，由上面的证明，$k$个置换定义了一个覆盖图。它连通当且仅当$\sigma_1, \dots, \sigma_k$生成一个传递群，而重新编号会把所有$\sigma_i$同时共轭一个置换。

::: corollary cor:covr-permutations (花束的有限覆盖空间) {lean="none: the proof needs the classification of covering spaces, which Mathlib does not have"}
考虑$\{ 1, \dots, n \}$的$(\sigma_1, \dots, \sigma_k)$个置换组成的传递生成组，其中$k$是置换的个数。在把全部$\sigma_i$同时共轭一个置换的意义下，它们同构于一回事地对应于$X_k$的连通$n$叶覆盖空间。指数为$n$的$F_k$的子群对应于同样的一些$k$元组，允许的共轭置换要固定$1$。覆盖空间是正规的，当且仅当与所有$\sigma_i$都交换的置换构成传递群。
:::

最后一句成立，因为覆盖图的甲板变换就是与每个$\sigma_i$都交换的顶点置换，按箭头逐条延拓。

::: example ex:covr-figure-eight-covers (8字形的覆盖空间)
8字形的一个连通$2$叶覆盖空间是一对$(\sigma, \tau)$，即$\{ 1, 2 \}$的置换对，并且两者不同时为恒等排列。共有三种：$\sigma = (1\ 2)$且$\tau = 1$，或$\sigma = 1$且$\tau = (1\ 2)$，或$\sigma = \tau = (1\ 2)$。它们分别对应指数为$2$的子群$\langle a^2, b, a b a^{-1} \rangle$、$\langle a, b^2, b a b^{-1} \rangle$和$\langle a^2, a b, b^2 \rangle$，这些子群是映射$F_2 \to \mathbb{Z}/2$的核，这些映射分别统计字母$a$的个数、字母$b$的个数或全部字母的个数，模$2$。这三个覆盖空间都是正规的。

A3 中的对$\sigma = (1\ 2)$、$\tau = (2\ 3)$给出@fig:pres-schreier-graph的$3$叶覆盖空间。其子群是$1$的稳定子群，在$a^2$、$b$、$a b^2 a^{-1}$和$a b a b^{-1} a^{-1}$上自由。只有恒等元与$(1\ 2)$和$(2\ 3)$都可交换，因为它们生成$S_3$，而后者的中心是平凡的。因此覆叠群是平凡的，该覆盖空间不是正规覆盖。在同构意义下，有七个连通的$3$叶覆盖空间（@exr:covr-seven-covers）。@fig:covr-figure-eight-covers画出了这个例子的十个覆盖空间中的六个。
:::

::: figure fig:covr-figure-eight-covers {fig=g5-covr-figure-eight-covers width=1.0}
8字形的连通覆盖空间，标签为$a$的箭头画成实线，标签为$b$的箭头画成虚线。上行：三个$2$叶覆盖空间，对应$((1\ 2), 1)$、$(1, (1\ 2))$和$((1\ 2), (1\ 2))$。下行：七个$3$叶覆盖空间中的三个，对应$((1\ 2), (2\ 3))$、$((1\ 2\ 3), 1)$和$((1\ 2\ 3), (1\ 2))$。顶点$1$被涂满。
:::

## 尼尔森-施雷尔定理

::: corollary cor:covr-nielsen-schreier (自由群的子群)
自由群$F(S)$的每个子群$H$都是自由的。如果$S$有$k$个元素，$H$的指数为$n$，那么$H$是秩为$n (k - 1) + 1$的自由群。
:::

::: proof
设$X = \bigvee_S S^1$，于是$\pi_1(X, x_0) = F(S)$。花束是图，所以它是道路连通的、局部道路连通的，并且是半局部单连通的。由@thm:covr-classification，存在道路连通的覆盖空间$p \colon (X_H, \tilde{x}_H) \to (X, x_0)$，使得$p_* \pi_1(X_H, \tilde{x}_H) = H$。@prop:covr-schreier的证明对任何集合$S$都成立，所以$X_H$是$H$的施赖尔图，是一个连通图。由@thm:svk-graph-free，它是自由图群，并且$p_*$把它同构地映到$H$上（@prop:covr-injective）。如果$|S| = k$且指数为$n$，那么$X_H$有$n$个顶点和$n k$条边，因为每个顶点都发出每种标签的一条箭头。由@cor:svk-graph-rank，它的秩为$n k - n + 1 = n (k - 1) + 1$的自由群。
:::

这是A3的@thm:pres-nielsen-schreier，现在也适用于无限指数的子群。例如，$F_2$的交换子群的覆盖空间是平面上的整数格点图。它的无穷多条边位于极大树之外，所以这个子群是无限秩的自由群。

## 折叠

设$H = \langle w_1, \dots, w_m \rangle$是$F_k$的子群，由有限个约化词给出。词$w$是否属于$H$？$H$的指数是否有限？Stallings 用有限图回答了这两个问题[@stallings1983]。标记图是指箭头带有$S$中字母的图。如果没有两条同标签的箭头从同一个顶点出发，也没有两条同标签的箭头指向同一个顶点，就称它是折叠的。在折叠图中，一个词和一个顶点至多确定一条路线，而且所需箭头缺失时路线可能中途停下。

::: algorithm alg:covr-fold (Stallings折叠)
输入：$S^{\pm 1}$中的约化词$w_1, \dots, w_m$。输出：一个折叠的标记图$\Gamma_H$，带基点$v_0$。

1. 从花瓣图开始：一个基点$v_0$，对每个$w_j$构造一条从$v_0$出发的闭路线，长度为$|w_j|$，读出$w_j$，并在其中加入新的顶点。
2. 当两条标签相同的箭头从同一个顶点出发，或指向同一个顶点时，把它们粘成一条箭头，并把它们的另一端粘成一个顶点。
3. 返回该图和$v_0$。
:::

每一步都使箭头数减少一，所以算法在少于$|w_1| + \dots + |w_m|$次折叠后停止。`examples/G5/covers/covers.go`中的函数`Fold`用并查集保存顶点，得到同一个图。

::: proposition prop:covr-folding (折叠图所决定的内容) {lean="none: Mathlib has no folded graph"}
设$\Gamma_H$是@alg:covr-fold的输出，有$V$个顶点。

1. 约化词$w$属于$H$当且仅当$w$在$\Gamma_H$中读出从$v_0$出发的闭路线。
2. $H$的指数有限，当且仅当$\Gamma_H$的每个顶点对每种标签都出发且终止一条箭头。这时$\Gamma_H$是$H$的施赖尔图，指数为$V$。
:::

::: proof
对于带基点$v_0$的标记图$\Gamma$，设$L(\Gamma)$是由$v_0$出发的闭路线在$F_k$中读出的元素组成的集合。在花瓣图中，$L$是$H$，因为从$v_0$出发的闭路线依次绕过各个花瓣，向前或向后。折叠不改变$L$。$\Gamma$中的闭路线给出折叠图中读出同一个词的闭路线。反过来，设折叠把从同一个顶点出发、标签为$x$的箭头$e_1$和$e_2$粘合，并把它们的终点$u_1$和$u_2$粘合。折叠图中的闭路线来自$\Gamma$中的一条路线，这条路线可能从$u_1$跳到$u_2$，或反向跳回。把每次这样的跳跃换成沿$e_1$走回、再沿$e_2$走去的路线。它读出$x^{-1} x$，所以新闭路线读出的词约化到同一个元素。两条箭头终点相同的情形也一样。

1. 所以$L(\Gamma_H) = H$。如果$w$读出闭路线，那么$w \in H$。设$w \in H$。那么有某个词$u$约化到$w$，且读出从$v_0$出发的闭路线。如果$u$含字母$x$后接$x^{-1}$，路线就沿一条箭头走，再沿同标签的箭头走回同一顶点。由于$\Gamma_H$是折叠的，这是同一条箭头，所以可以删去这两步。对$x^{-1} x$也一样。于是$u$的每次自由约化都缩短闭路线，最后约化词$w$读出闭路线。
2. 若每个顶点开始并结束每种标记的一条箭头，则根据@prop:covr-schreier的证明，$\Gamma_H$是覆盖图。其在$v_0$处的子群是集合$L(\Gamma_H) = H$，因此由@prop:covr-schreier知它是$\Sigma_H$，有$V$片。假设某个顶点$v$缺少一条箭头，例如没有标记为$x$的箭头从$v$出发。若某条箭头缺失且终点为$v$的情况，则与$x^{-1}$相同。从$v_0$走到$v$，去掉其回头部分，令$u$为其字。该字是简化的，因为在折叠图中，一个字母后紧跟其逆元会引发回头。将$u = u' x^e$写成$e \ge 0$尽可能大，令$v'$为$u'$路径的终点。字$u'$不以$x$结尾。它也不以$x^{-1}$结尾。对于$e \ge 1$，此性质成立，因为$u$是简化的。对于$e = 0$，若沿标记为$x$的箭头向后一步至$v$，则需要存在从$v$出发的标记为$x$的箭头。因此对于$d \ge 1$，字$u' x^d u'^{-1}$是简化的。由$v'$可知，标记为$x$的箭头构成一条路径$v' = y_0, y_1, \dots, y_e = v$，终止于$v$。若对某些$d$有$y_d = v'$且$1 \le d \le e$，则该路径将周期为$d$重复，永不终止，故$y_d \ne v'$。现在令$d \ge 1$。若$d > e$，则从$v_0$出发的$u' x^d$路径终止于$v$。若$d \le e$，则终止于$y_d$。那么从$y_d$出发的$u'^{-1}$路径不可能终止于$v_0$，因为从$v_0$出发的$u'$路径终止于$v'$而非$y_d$。因此$u' x^d u'^{-1}$不表示一个闭合路径，由第1部分知它不在$H$中。因此余类$H u' x^j$、$j \ge 0$互不相同，索引为无穷大。
:::

::: example ex:covr-folding (指数为二的子群)
在$F_2$中取$H = \langle a^2, b, a b a^{-1} \rangle$。花瓣图的基点是$0$，对应$a^2$的花瓣$0 \to 1 \to 0$的两条箭头都标为$a$，$0$处还有一个标为$b$的环。它还有一个对应$a b a^{-1}$的花瓣$0 \to 2 \to 3 \to 0$，所以有三条标为$a$的箭头从$0$出发（@fig:covr-folding）。第一次折叠把从$0$到$1$和从$0$到$2$的标为$a$的两条箭头粘合，所以$2 = 1$。第二次折叠把从$0$到$3$的标为$a$的箭头与从$0$到$1$的箭头粘合，所以$3 = 1$。现在从$2$到$3$的标为$b$的箭头是$1$处的环，已经没有折叠可做了。

每个顶点都引出一条和结束一条每种标签的箭头，因此$H$的指数为$2$。它是@ex:covr-figure-eight-covers的第一个子群：$a$的字母个数为偶数的词。词$a^2$读出闭路径$0 \to 1 \to 0$，因此$a^2 \in H$。词$a b$读出路径$0 \to 1 \to 1$，它不闭合，因此$a b \notin H$。由@cor:covr-nielsen-schreier可知，$H$是秩为$2 (2 - 1) + 1 = 3$的自由群。
:::

::: figure fig:covr-folding {fig=g5-covr-folding width=1.0}
对$H = \langle a^2, b, a b a^{-1} \rangle$做 Stallings 折叠，标为$a$的箭头画实线，标为$b$的箭头画虚线。（a）花瓣图，基点$0$涂黑，有三条标为$a$的箭头从$0$出发。（b）第一次折叠后，$2 = 1$。（c）第二次折叠后，$3 = 1$：图八的$2$重覆盖空间，对应子群$H$。
:::

## 计数子群

设$s_n$为$F_2$中指数为$n$的子群个数，设$t_n$为$\{ 1, \dots, n \}$上生成传递群的排列对$(\sigma, \tau)$的个数。Hall 于 1949 年用递推公式[@hall1949]计算出了$s_n$。

::: proposition prop:covr-hall-count (Hall 的计数) {lean="none: the proof needs the classification of covering spaces, which Mathlib does not have"}
对于$n \ge 1$，$t_n = (n - 1)! \, s_n$，且
$$ s_n = n \cdot n! - \sum_{j = 1}^{n - 1} (n - j)! \, s_j . $$ {#eq:covr-hall}
所以$s_1, \dots, s_5$是$1$、$3$、$13$、$71$和$461$。
:::

::: proof
由@cor:covr-permutations可知，指数为$n$的子群与传递对在固定$1$的排列共轭下对应。若排列$\rho$固定$1$并与传递对可交换，则它是恒等排列。确实，每个点都等于某个由$\sigma$和$\tau$构成的词$g$作用在$1 \cdot g$上，于是$\rho$固定它。所以固定$1$的$(n - 1)!$个排列自由作用于传递对，每个轨道有$(n - 1)!$个元素，且$t_n = (n - 1)! \, s_n$。

现在按$1$在其生成的群作用下的轨道，来数全部$(n!)^2$个点对$(\sigma, \tau)$。设这条轨道有$j$个点。轨道其余各点有$\binom{n - 1}{j - 1}$种选法，轨道上的传递点对有$t_j$个，其余各点上的点对有$((n - j)!)^2$个。所以
$$ (n!)^2 = \sum_{j = 1}^{n} \binom{n - 1}{j - 1} t_j \, ((n - j)!)^2 . $$
除以$(n - 1)!$，并代入$t_j = (j - 1)! \, s_j$。$j$项变为$(n - j)! \, s_j$，左边变为$n \cdot n!$。$j = n$项为$s_n$，从而得到@eq:covr-hall。例如$s_3 = 18 - 2! \cdot 1 - 1! \cdot 3 = 13$。
:::

连通$n$重覆盖空间的同构类个数$c_n$，等于指数为$n$的子群的共轭类个数。当$n = 1, \dots, 5$时依次为$1$、$3$、$7$、$26$和$97$。`examples/G5/covers/covers.go`中的函数`HallCounts`按@eq:covr-hall计算$s_n$，函数`CoverClasses`通过枚举传递对计算$c_n$。

::: algorithm alg:covr-hall (Hall 的递推)
输入：$N \ge 1$。输出：$s_1, \dots, s_N$。

1. 对$n = 1, \dots, N$：令$s_n = n \cdot n! - \sum_{j = 1}^{n - 1} (n - j)! \, s_j$。
2. 返回 $s_1, \dots, s_N$。
:::

::: algorithm alg:covr-transitive (覆叠空间的同构类)
输入：$n \ge 1$。输出：$t_n$和$c_n$。

1. 对$\{ 1, \dots, n \}$的每一对排列$(\sigma, \tau)$，检验$1$在$\sigma$和$\tau$作用下的轨道是否有$n$个点。数一数满足条件的对有多少个，得到$t_n$。
2. 对每个传递对，对所有$\rho$计算它的共轭$(\rho^{-1} \sigma \rho, \rho^{-1} \tau \rho)$，只保留按固定顺序在所有共轭中最小的对。数一数保留的对有多少个，得到$c_n$。
:::

该测试`TestHall`检验@alg:covr-hall与@alg:covr-transitive的第一步在$t_n = (n - 1)! \, s_n$下是否一致，适用于$n \le 5$。

## 辫群

设$n \ge 2$，并设$\mathrm{Conf}_n$为$n$个互异复数构成的$(z_1, \dots, z_n)$元组的集合，它是$\mathbb{C}^n$的开子集。对称群$S_n$通过置换各分量作用于它。由于各分量互异，该作用是自由的，且$\mathrm{Conf}_n$是 Hausdorff 空间，因此它是由@lem:covr-finite-free给出的覆叠空间作用。轨道空间$\mathrm{UConf}_n = \mathrm{Conf}_n / S_n$是平面上$n$点集的集合。辫群定义为
$$ B_n = \pi_1(\mathrm{UConf}_n) , $$ {#eq:covr-braid-group}
纯辫群为$P_n = \pi_1(\mathrm{Conf}_n)$。$\mathrm{UConf}_n$中的环使平面上$n$个点运动，并使这些点构成的集合回到自身。在$\mathbb{C} \times I$中画出运动的图：$n$个点画出$n$条永不相交的线，就像 A3 中的辫子。

::: proposition prop:covr-braids (辫子与排列) {lean="none: Mathlib has no braid group"}
覆叠映射$q \colon \mathrm{Conf}_n \to \mathrm{UConf}_n$是正规覆叠，有$n!$层，存在满同态$B_n \to S_n$，其核为$q_* P_n \cong P_n$。
:::

::: proof
空间$\mathrm{Conf}_n$是路径连通的：其中任意两点都可由一条路径相连，这条路径每次只把一个分量绕过其他分量。它是$\mathbb{C}^n$的开子集，因而局部路径连通。由@thm:covr-orbit可知，$q$是正规覆叠，覆叠群为$S_n$，且$S_n \cong B_n / q_* P_n$。由@prop:covr-injective可知，映射$q_*$是单射。
:::

该同态把辫子映为其各条线的排列。当$n = 2$时，映射$(z_1, z_2) \mapsto (z_1 + z_2, (z_1 - z_2)^2)$得到$\mathrm{UConf}_2 \cong \mathbb{C} \times (\mathbb{C} \setminus \{ 0 \})$，因此$B_2 \cong \mathbb{Z}$且$q_* P_2 = 2 \mathbb{Z}$。当$n = 3$时，A3 的阿廷表示@eq:pres-braid-group成立，但其证明需要更多工具[@artin1925]。

::: check chk:covr-graphs
1. 画出图八对应$\sigma = (1\ 2\ 3)$和$\tau = (1\ 2)$的覆盖图，并从顶点$1$出发找出词$a b a$对应的路径。$a b a$在$1$处的子群中吗？
2. 折叠$H = \langle a b, b a \rangle$的花瓣图。$a^2$在$H$中吗？$H$的指数有限吗？
3. 用@eq:covr-hall计算$t_4$，即四个点上的传递排列对的个数。
:::
