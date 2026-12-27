---
title: CW复形的基本群
---

第三章证明了：图的基本群（@thm:svk-graph-free），附着圆盘的效果（@thm:svk-attach-cell），以及维数不小于$3$的胞腔不改变基本群这一事实（@prop:svk-higher-cells）。对CW复形而言，这三个结果合在一起：基本群只依赖$2$-骨架，而胞腔给出一个群表示——每一条不在极大树中的边对应一个生成元，每一个$2$-胞对应一个关系。

## 连通复形

::: lemma lem:cw-connected (连通复形) {lean="none: this library has not stated it yet"}
对于一个非空的CW复形$X$，下列条件等价。

1. $X$是连通的。
2. $X$是路径连通的。
3. $1$-骨架$X^1$是一个连通图。
:::

::: proof
路径连通空间是连通空间，所以 2 蕴含 1。

假设 3 成立。我们证明$X$中的每一点$x$都可由一条路径连接到某个$0$-胞，对包含$x$的开胞的维数$n$作归纳。$n = 0$时无需证明。$n \ge 1$时，写$x = \Phi_\alpha(y)$。$D^n$中的一条线段把$y$连到$S^{n-1}$上的一点$z$，所以$\Phi_\alpha$把这条线段映成从$x$到$\varphi_\alpha(z)$的一条路径。点$\varphi_\alpha(z)$位于维数更低的胞中。由于$X^1$连通，两个$0$-胞可由$X^1$中的一条路径相连。所以 3 蕴含 2。

假设 1 成立。图$X^1$是其各连通分支的不交并，这些分支是既开又闭的子图（@sec:svk-graphs）。对每个分支$c$，我们构造既开又闭的集合$X^n_c \subseteq X^n$，对应不同$c$的集合彼此不交，并集为$X^n$，且满足$X^n_c \cap X^{n-1} = X^{n-1}_c$。令$X^1_c = c$。对$n \ge 2$，球面$S^{n-1}$连通，所以每个附着映射$\varphi_\alpha$的像都落在某个既开又闭的集合$X^{n-1}_c$中。令$X^n_c$为$X^{n-1}_c$连同其中所附着的开$n$-胞。它在$X^{n-1}$中的原像是$X^{n-1}_c$，在每个球$D^n_\alpha$中的原像要么是整个球，要么是空集。于是由@lem:cw-attach的第 3 部分，$X^n_c$是闭集；它的补集，即其他集合的并$X^n_{c'}$，也是闭集。令$X_c$为集合$X^n_c$的并。由@def:cw-complex的条件 3，$X_c$及其补集在$X$中都是闭集。由于$X$连通，只有一个分支$c$，因此 3 成立。
:::

## 2-骨架

::: theorem thm:cw-two-skeleton (基本群只依赖 2-骨架) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
设$X$为连通CW复形，设$x_0$为一个$0$-胞。包含映射$X^2 \to X$诱导同构$\pi_1(X^2, x_0) \to \pi_1(X, x_0)$。
:::

::: proof
对$n \ge 2$，骨架$X^n$是CW复形，其$1$-骨架与$X$的相同，所以由@lem:cw-connected可知它是路径连通的。对$n \ge 3$，空间$X^n$由$X^{n-1}$附着维数不小于$n$的胞腔得到。由@prop:svk-higher-cells（对一族胞腔的情形），包含映射诱导同构$\pi_1(X^{n-1}, x_0) \to \pi_1(X^n, x_0)$。归纳可知，包含映射$X^2 \to X^n$对每个$n \ge 2$都诱导同构。

由@lem:cw-topology的第 1 部分，每个$X^n$都是$X$的子空间。因此，像落在$X^n$中的、映入$X$的映射，就是映入$X^n$的连续映射。设$\gamma$是$X$中以$x_0$为基点的闭路。它的像紧致，所以由@thm:cw-compact-finite可知它落在某个$X^n$中。它在$\pi_1(X^n)$中的类来自$\pi_1(X^2)$，所以定理中的映射是满射。设$\gamma$是$X^2$中的闭路，设$H \colon I \times I \to X$是从$\gamma$到常值闭路的固定端点同伦。$H$的像紧致，所以它落在某个$X^n$中。于是$[\gamma] = 1$在$\pi_1(X^n)$中成立，从而$[\gamma] = 1$在$\pi_1(X^2)$中成立。因此该映射是单射。
:::

闭路与同伦的紧致性是关键。对有限维复形$N$，归纳终止于$X^N = X$，无需用到紧集的论证。

## 由胞腔得到表示

设$X$为连通CW复形，设$T$是图$X^1$的极大树（@lem:svk-maximal-tree）。固定一个$0$-胞$x_0$。对顶点$v$，令$p_v$为$T$中从$x_0$到$v$的路径。对从$v$到$w$的边$e$，闭路$\gamma_e = p_v \cdot e \cdot \bar{p}_w$就是@thm:svk-graph-free中的闭路。对$2$-胞$\beta$，在$X^1$中选取从$x_0$到$\varphi_\beta(1)$的路径$h_\beta$。$h_\beta \cdot \varphi_\beta \cdot \bar{h}_\beta$在$\pi_1(X^1, x_0)$中的类是关于类$[\gamma_e]$的一个词$r_\beta$，这些类取自$T$之外的边$e$。

::: proposition prop:cw-presentation (由胞腔得到表示) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
用这种记号，$\pi_1(X, x_0)$有这样一个表示：$T$之外的每条边$e$对应一个生成元，每个$2$-胞$\beta$对应一个关系$r_\beta$。
:::

::: proof
由@thm:cw-two-skeleton，可以把$X$换成$X^2$。群$\pi_1(X^1, x_0)$以类$[\gamma_e]$（@thm:svk-graph-free）为自由基。空间$X^2$由$X^1$附着$2$-胞得到。由@thm:svk-attach-cell（对多个圆盘的情形），$\pi_1(X^2, x_0)$是这个自由群模去词$r_\beta$的正规闭包所得的商群。
:::

当附着映射沿边行进时，可以读出词$r_\beta$。设$\varphi_\beta$依次沿边$e_1^{\epsilon_1}, \ldots, e_k^{\epsilon_k}$行进一次，方向由$\epsilon_i = \pm 1$给出。设$v_0, v_1, \ldots, v_k = v_0$是它经过的顶点，满足$v_0 = \varphi_\beta(1)$，并取$h_\beta = p_{v_0}$。那么该闭路同伦于闭路$p_{v_{i-1}} \cdot e_i^{\epsilon_i} \cdot \bar{p}_{v_i}$的乘积，因为每个中间的$\bar{p}_{v_i} \cdot p_{v_i}$都消去。对$T$中的边$e_i$，这个因子是树中的闭路，而树可缩，所以该因子为$1$。对$T$之外的边，该因子为$[\gamma_{e_i}]^{\epsilon_i}$。所以关系$r_\beta$就是沿$\beta$的边界依次取上的边所成的词，并删去$T$中的边。

::: example ex:cw-presentations (射影空间)
对$n \ge 2$，空间$\mathbb{R}P^n$在每个维数上恰有一个胞腔（@prop:cw-projective）。它的$1$-骨架是一个圆，只有一个顶点和一条边$a$，树就是那个顶点。$2$-胞沿$a a$附着。所以$\pi_1(\mathbb{R}P^n) \cong \langle a \mid a^2 \rangle \cong \mathbb{Z}/2$，如@ex:svk-cyclic所示。对$\mathbb{R}P^\infty$同样成立。$\mathbb{C}P^n$的$1$-骨架是一个点，所以$\mathbb{C}P^n$是单连通的。有限的连通CW复形，其基本群有有限表示。由@thm:svk-every-group，每个群都是某个维数不超过$2$的CW复形的基本群。
:::

表示依赖于结构，但群本身不依赖。环面通过@fig:cw-skeleta中更精细的结构说明了这一点。

::: example ex:cw-torus-presentation (用四个正方形拼出的环面)
用$v_{ij}$（其中$i, j \in \{ 0, 1 \}$，按模$2$读取）给@fig:cw-skeleta的顶点编号。设$h_{ij}$是从$v_{ij}$到$v_{i+1, j}$的边，设$u_{ij}$是从$v_{ij}$到$v_{i, j+1}$的边。以$v_{ij}$为顶点的正方形$s_{ij}$沿$h_{ij} u_{i+1, j} h_{i, j+1}^{-1} u_{ij}^{-1}$附着。取由边$h_{00}$、$u_{00}$、$u_{10}$组成的树$T$。五个生成元是$h_{10}$、$h_{01}$、$h_{11}$、$u_{01}$和$u_{11}$。从四个词中删去$T$的边：
$$ s_{00} \colon h_{01}^{-1} , \qquad s_{10} \colon h_{10} h_{11}^{-1} , \qquad s_{01} \colon h_{01} u_{11} u_{01}^{-1} , \qquad s_{11} \colon h_{11} u_{01} h_{10}^{-1} u_{11}^{-1} . $$
前三个关系给出$h_{01} = 1$、$h_{11} = h_{10}$和$u_{11} = u_{01}$。利用$a = h_{10}$和$b = u_{01}$，最后一个关系变为$a b a^{-1} b^{-1}$。因此，该群为$\langle a, b \mid a b a^{-1} b^{-1} \rangle \cong \mathbb{Z}^2$，如@prop:svk-surfaces所示。
:::

## 图作为花束

维数不超过$1$的CW复形就是一个图。@thm:cw-hep的同伦扩张性质现在也适用于无限图。下一个命题还用到第三章已解决的@exr:svk-tree-contractible：每棵树都可缩。

::: proposition prop:cw-graph-bouquet (图在同伦意义下是花束) {lean="none: Mathlib has no bouquet of circles"}
设$X$是维数不超过$1$的连通CW复形，$T$是一棵极大树。则$X$同伦等价于由$T$之外的边所指标的一束圆周（@def:svk-bouquet）。
:::

::: proof
树$T$是子图，因而是子复形。由@exr:svk-tree-contractible，它可缩；当它是有限树时，也可由@lem:htpy-tree得到。由@prop:cw-quotient-contractible，商映射$X \to X/T$是同伦等价。该树包含所有顶点，所以$X/T$只有一个顶点，而$T$之外的每条边都变成过该顶点的一个圆周（@prop:spq-circle）。
:::

这就是@def:svk-bouquet之后的注记，现在给出了对所有边同时成立的同伦扩张性质的证明。对于有$V$个顶点、$E$条边的有限图，其花束有$E - V + 1$个圆周，如@cor:svk-graph-rank所示。$F_2$的Cayley图是一棵树，因此可缩，于是花束是一个点。

::: check chk:cw-fundamental-group
1. CW复形$X$有一个$0$-胞，三个$1$-胞$a$、$b$、$c$，以及两个沿$a b c$和$a c b$附着的$2$-胞。写出$\pi_1(X)$的一个表示。这个群是交换群吗？
2. 兰兰为什么可以依据$n \ge 2$、@thm:cw-two-skeleton以及@ex:cw-sphere-one-cell的结构说明$S^n$是单连通的？
3. 在@ex:cw-torus-presentation中，改用由边$h_{00}$、$h_{01}$和$u_{00}$组成的树。这时哪些边是生成元？
:::
