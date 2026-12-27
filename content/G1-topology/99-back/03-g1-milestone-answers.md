---
title: 里程碑自测题答案
---

这些是@sec:g1-milestone-check的答案。每个答案后括号内注明需重新阅读的章节。另一个正确的证明也是对的。

## 空间、映射与构造

1. 是的。$\mathcal{T}$中的集合构成一条链，所以它们的并和交仍是其中之一，且$\emptyset$和$X$都属于$\mathcal{T}$。闭集是$X$、$\{ b, c \}$、$\{ c \}$和$\emptyset$的补集。$\{ b \}$的闭包是包含$b$的最小闭集，即$\{ b, c \}$。$\{ a, c \}$的内部是包含于它的最大开集，即$\{ a \}$。（@sec:tsp-axioms和@sec:tsp-closed。）
2. 区间$[x, x + 1)$覆盖$\mathbb{R}$。$[a, b)$与$[c, d)$的交集为空或为区间$[\max(a, c), \min(b, d))$，所以满足基的判定准则。每个开区间$(a, b)$都是区间$[x, b)$的并，其中$a < x < b$，所以索根弗雷拓扑更细。映射$x \mapsto -x$不连续：开集$[0, 1)$的原像是$(-1, 0]$，而没有任何区间$[0, \varepsilon)$包含于$(-1, 0]$。（@sec:tsp-bases和@sec:tmap-continuity。）
3. 映射$f$连续且满射，且$f(s) = f(t)$与$s \ne t$仅当$\{ s, t \} = \{ 0, 1 \}$时成立。空间$[0, 1]$紧致，$S^1$是豪斯多夫空间，所以$f$是闭映射，因而是商映射。由商空间的普遍性质，$f$给出从$[0, 1]/{\sim}$到$S^1$的连续双射。该商空间紧致，所以这个双射是同胚。（@sec:spq-quotients和@sec:tcpt-hausdorff。）
4. 在积拓扑中，是的：序列收敛当且仅当每个坐标都收敛，而每个坐标$1/n$趋于$0$。在盒拓扑中，不是：盒$\prod_k (-1/k, 1/k)$是$0$的邻域，而$x_n$不在其中，因为它的第$n$个坐标是$1/n$。（@sec:spq-products和@sec:tych-statement。）

## 空间的性质

5. 设$h \colon [0, 1) \to (0, 1)$是同胚。它限制为从$(0, 1)$到$(0, 1) \setminus \{ h(0) \}$的同胚。第一个空间连通。第二个空间是两个不相交的非空开区间的并，因此不连通。矛盾。（@sec:tcon-connected和@sec:tcon-invariants。）
6. 设$f \colon X \to Y$是这样的双射，且$F \subseteq X$是闭集。则$F$紧致，$f(F)$紧致，而豪斯多夫空间中的紧致子集是闭集。所以$f$是闭映射，它的逆映射连续。从$[0, 1]$（通常拓扑）到$[0, 1]$（不可分拓扑）的恒等映射是连续双射，但不是同胚。（@sec:tcpt-hausdorff。）
7. 它是$\mathbb{N} \cup \{ \infty \}$，其中含$\infty$的开集是补集为有限集的集合。映射$n \mapsto 1/n$、映射$\infty \mapsto 0$是同胚，映入$\{ 1/n : n \ge 1 \} \cup \{ 0 \}$。对于$\mathbb{Q}$，$\infty$的邻域形如$\mathbb{Q}^* \setminus K$，其中$K$紧致。与它不相交的$0$的邻域$U$包含于$K$。$\mathbb{Q}$的紧致子集没有内点，所以这样的$U$不存在，$0$与$\infty$没有不相交的邻域。（@sec:tcpt-local。）
8. 平面可分，因为$\mathbb{Q}^2$稠密；它的反对角线$\{ (x, -x) \}$是闭集，其子空间拓扑是离散的，有$\mathfrak{c}$个点。琼斯引理说，在可分的正规空间中，这样的集合少于$\mathfrak{c}$个点。所以平面不是正规的，两个正规空间的乘积不一定正规。（@sec:sax-normal和@sec:sax-products。）
9. 在正规空间中，对不相交的闭集$A$和$B$，存在连续映射$f \colon X \to [0, 1]$，使得在$A$上$f = 0$，在$B$上$f = 1$。集合$f^{-1}([0, 1/3])$和$f^{-1}([2/3, 1])$是闭的且不相交。它们包含开集$f^{-1}([0, 1/3))$和$f^{-1}((2/3, 1])$，后者又分别包含$A$和$B$。（@sec:ury-lemma。）

## 收敛与里程碑

10. 可数序数的序列$(\alpha_n)$有一个可数的上确界$\alpha < \omega_1$。于是$(\alpha, \omega_1]$是$\omega_1$的邻域，其中不含该序列的任何项。$[0, \omega_1)$的序使它成为有向集，而网$x_\alpha = \alpha$收敛于$\omega_1$：每个邻域都包含一个区间$(\beta, \omega_1]$，且对一切$\alpha > \beta$都有$x_\alpha$属于其中。（@sec:fil-sequences和@sec:fil-nets。）
11. 一个空间紧致，当且仅当它上面的每个超滤子都收敛。设$\mathcal{U}$是$\prod_i X_i$上的超滤子，且每个$X_i$紧致。每个像$p_i(\mathcal{U})$是$X_i$上的超滤子，所以收敛于某个$x_i$。乘积上的滤子收敛于$x$，当且仅当它的每个像都收敛于$x_i$。所以$\mathcal{U}$收敛于$x = (x_i)$，从而乘积紧致。证明用到了超滤子的像以及乘积中的收敛。（@sec:fil-ultrafilters、@sec:tych-statement和@sec:tych-proof。）
12. 问题11的判定准则用到了超滤引理：每个滤子都包含在一个超滤子中，这可由佐恩引理推出。证明中还为每个因子选取一个极限$x_i$。凯利定理说，吉洪诺夫定理蕴含选择公理。对紧豪斯多夫空间，极限唯一，所以证明无需选取极限，这种情形等价于超滤引理，而超滤引理弱于选择公理。（@sec:tych-choice。）

## 映射的度量与映射空间

13. 可分可度量空间是第二可数的。索根弗雷直线可分但不是第二可数的，因此不可度量化。所以在乌雷松度量化定理中，即使对正则空间，假设“第二可数”也不能换成“第一可数且可分”。（@sec:metz-question、@sec:metz-urysohn和@sec:sax-countability。）
14. 无理数是开集$\mathbb{R} \setminus \{ q \}$与$q \in \mathbb{Q}$的交集；它是完备空间$\mathbb{R}$中的$G_\delta$集，因此是完全可度量化的。若$\mathbb{Q} = \bigcap_n U_n$且$U_n$都是开集，则每个$U_n$都是稠密的。这些集合与稠密开集$\mathbb{R} \setminus \{ q \}$一起构成可数个稠密开集的族，但其交集为空，这与贝尔定理矛盾。（@sec:cplt-gdelta和@sec:cplt-baire。）
15. 对于$f, g \in C(X, \mathbb{R}^n)$，映射$H(x, t) = (1 - t) f(x) + t g(x)$是同伦，因此$t \mapsto H_t$是从$f$到$g$的路径。是的：这个族一致有界于$1$，且$|\sin(y + c) - \sin(x + c)| \le |y - x|$成立，因此它是等度连续的；阿斯科利定理给出它有一个紧的闭包。（@sec:fsp-evaluation和@sec:fsp-ascoli。）
