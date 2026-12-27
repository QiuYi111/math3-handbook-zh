---
title: 在某集合上恒为零的函数
---

设$f$是平面上的$C^k$类函数，在集合$A$上等于零。在$A$的点附近，$f$能有多小？取$f(x, y) = y$，并令$A$为直线$y = 0$。那么$f$与到$A$的距离一样大；但如果沿$A$移动，那么$f$是$0$。另一方面，取$A = C \times C$，其中$C$是@fig:msrd-opening中的康托尔集。在这个集合上等于零的函数，其两个偏导数在该集合上都等于$0$，因为$A$的每个点都是$A$中沿两个方向的点的极限。重复这一过程，$f$及其直到$k$阶的所有导数都在$A$上等于零。

一般来说，一个集合是混合的。本节的引理由A. P. 摩尔提出，将两类点区分开来[@morse1939]。我们沿用诺顿给出的证明形式[@norton1986]。

## 引理

设$B \subseteq \mathbb{R}^d$是正半径的紧球，$U \subseteq \mathbb{R}^m$是开集。$B$到$U$的$C^1$嵌入是映射$\psi \colon B \to U$，它可延拓为$B$的邻域上$C^1$类的单射映射，且其导数都是单射。

::: lemma lem:msrd-flat (莫尔斯分解引理) {lean="none: Mathlib has no decomposition lemma of this kind"}
设$m, k \geq 0$为整数，设$U \subseteq \mathbb{R}^m$为开集，设$A \subseteq U$为任意子集。则存在可数集$A_0$以及至多可数个集合$A_1, A_2, \dots$，满足$A = A_0 \cup A_1 \cup A_2 \cup \cdots$。对每个$i \geq 1$，存在一个$C^1$嵌入$\psi_i \colon B_i \to U$，把维数为$m_i$的紧致球$B_i$嵌入$1 \leq m_i \leq m$，满足$A_i \subseteq \psi_i(B_i)$。这些集合具有如下性质。设$f \colon U \to \mathbb{R}$属于类$C^k$且在$A$上满足$f = 0$。则对每个$i$和每个$\varepsilon > 0$，存在一个$\delta > 0$，使得
$$ |f(\psi_i(x))| \leq \varepsilon |x - y|^k \qquad \text{for all } x, y \in B_i \text{ with } \psi_i(y) \in A_i \text{ and } |x - y| < \delta . $$ {#eq:msrd-flat}
:::

这是**莫尔斯分解引理**。各部分依赖于$A$和$k$，但不依赖于$f$。在@fig:msrd-flat中，一个部分位于一条曲线上。

::: figure fig:msrd-flat {fig=g9-msrd-flat width=0.95}
(a) 集合$A$，其中有一部分位于曲线$\psi(B)$上。(b) 函数$f$，在曲线$A$上满足$f = 0$。在部分的每个点$y$附近，图像保持在$-\varepsilon|x - y|^k$和$\varepsilon|x - y|^k$之间。
:::

::: proof
证明每次去掉一个维度或一个导数。在$A$的某些点上，在$A$上为零的函数，其导数不等于$0$。在这些点处，$A$位于某个图像中，我们失去一个维度。在其他点处，所有一阶导数都为零，我们失去一个导数。

设$P(m, k)$表示关于数$m$和$k$、并且对所有$U$和$A$都成立的命题。当$k = 0$时，我们把$|x - y|^0$理解为$1$。

*情形$m = 0$。* 此时$U$至多有一个点，且$A_0 = A$。

*情形$k = 0$，$m \geq 1$。* 开集$U$是可数个紧致球$B_i \subseteq U$的并。设$\psi_i$为包含映射，$A_i = A \cap B_i$。连续函数$f$在$B_i$上一致连续，且对$y \in A_i$有$f(y) = 0$成立。这就是@eq:msrd-flat。

*递推步骤。* 设$m, k \geq 1$，并假设$P(m-1, k)$和$P(m, k-1)$成立。设$\mathcal{F}$为$U$上属于类$C^k$且在$A$上恒为零的函数组成的集合。设$A'$为由点$p \in A$组成的集合，其中存在$g \in \mathcal{F}$，使得$dg_p \neq 0$成立，并令$A'' = A \setminus A'$。我们对两者都进行分解。

*$A'$中的点。* 设$p \in A'$，取$g \in \mathcal{F}$使得$dg_p \neq 0$成立。$A$中的所有点都是$g$的零点。若$m = 1$，则$g$在$p$附近是单射，因此$p$是$A$的孤立点。$A$的孤立点集合是可数的，因为$\mathbb{R}$是第二可数的，我们把这些点放入$A_0$。设$m \geq 2$。由隐函数定理（@thm:implicit-function），存在$p$在$U$中的邻域$V$、开集$W \subseteq \mathbb{R}^{m-1}$以及类$C^k$的函数$h \colon W \to \mathbb{R}$，使得以下成立。对坐标作置换后，$g$在$V$中的零点是满足$w \in W$的点$(w, h(w))$。因此$\varphi(w) = (w, h(w))$是从$W \to U$到$C^k$类的单射映射，其导数也是单射，并且$A \cap V \subseteq \varphi(W)$成立。$\mathbb{R}^m$的每个子集都是林德勒夫空间。因此这些集合$V$中可数个就能覆盖$A'$，只须分解一个集合$A \cap V$即可。

现在对$W$和集合$E = \varphi^{-1}(A)$应用$P(m-1, k)$。由此得到一个可数集$E_0$、部分$E_i$以及$C^1$的嵌入$\chi_i \colon B_i \to W$。我们取$\varphi(E_0)$为可数集，取部分$\varphi(E_i) \subseteq A$和映射$\psi_i = \varphi \circ \chi_i$。映射$\chi_i$可以延拓到$B_i$的一个邻域上，且更小的邻域会映入$W$。因此$\psi_i$是一个$C^1$嵌入。

设$f \in \mathcal{F}$。则$f \circ \varphi$在$W$上属于类$C^k$，且在$E$上恒为零。因此@eq:msrd-flat对$f \circ \varphi$、$\chi_i$和$E_i$成立。我们有$(f \circ \varphi)(\chi_i(x)) = f(\psi_i(x))$。由于$\varphi$是单射，$\chi_i(y) \in E_i$与$\psi_i(y) \in \varphi(E_i)$等价。因此这是关于$f$、$\psi_i$以及部分$\varphi(E_i)$的估计@eq:msrd-flat。

*$A''$中的点。* 对$U$和集合$A''$应用$P(m, k-1)$。由此得到一个可数集，以及带有$C^1$嵌入$\psi_i \colon B_i \to U$的部分$D_i \subseteq A''$。我们证明这些部分对指数$k$也满足@eq:msrd-flat。设$f \in \mathcal{F}$。由$A''$的定义，偏导数$\partial_1 f, \dots, \partial_m f$在$A''$上恒为零。它们属于类$C^{k-1}$。设$\varepsilon > 0$。对每个$i$，存在$\delta > 0$，使得
$$ |\partial_j f(\psi_i(z))| \leq \varepsilon |z - y|^{k-1} \qquad \text{for } z, y \in B_i, \ \psi_i(y) \in D_i, \ |z - y| < \delta \text{ and all } j . $$ {#eq:msrd-flat-gradient}
设$x, y \in B_i$，且$\psi_i(y) \in D_i$和$|x - y| < \delta$成立。球$B_i$是凸的，因此满足$0 \leq t \leq 1$的点$z_t = y + t(x - y)$都在$B_i$内，且$|z_t - y| = t|x - y|$成立。函数$F(t) = f(\psi_i(z_t))$属于类$C^1$。设$\Lambda$为$\psi_i$的导数在$B_i$上的范数的最大值。由链式法则和@eq:msrd-flat-gradient可得
$$ |F'(t)| \leq \sqrt{m} \, \varepsilon |z_t - y|^{k-1} \cdot \Lambda |x - y| \leq \sqrt{m} \, \Lambda \varepsilon |x - y|^k . $$ {#eq:msrd-flat-integral}
由$F(0) = f(\psi_i(y)) = 0$，从$0$到$1$积分得$|f(\psi_i(x))| \leq \sqrt{m} \, \Lambda \varepsilon |x - y|^k$。因子$\sqrt{m} \, \Lambda$只依赖于$m$和$i$，而$\varepsilon$是任意的。这就是@eq:msrd-flat。

对$m$归纳，并对每个$m$关于$k$归纳，该引理成立。
:::

::: pitfall pit:msrd-c1-parameter (这些嵌入只是 C¹ 类的。)
对$f \circ \psi_i$使用泰勒公式不能证明@eq:msrd-flat。映射$\psi_i$是若干图形的复合，其光滑程度从$C^k$一路降到$C^1$。因此$f \circ \psi_i$一般只属于类$C^1$。证明每次只处理一个导数，并且每次只用一次链式法则。
:::

::: example ex:msrd-flat-mixture (一把梳子)
设$A = C \times \mathbb{R}$，其中$C$是一个康托尔集。在$A$上恒为零的类$C^1$函数$f$，在$A$上满足$\partial_y f = 0$，因为$A$由竖直直线组成。它也在$A$上满足$\partial_x f = 0$，因为$C$没有孤立点。所以$A' = \varnothing$，而这些部分是平面上的圆盘。每条直线本来都可以作为一个自然的部分，但直线有不可数多条。
:::

::: check chk:msrd-flat
1. 设$A$为$\mathbb{R}^2$中两条坐标轴的并，且$k = 1$。求$A'$和$A''$。
2. 设$m = 1$和$k = 2$。描述$A = K$和$A = \mathbb{Z}$的部分。
3. 证明中哪里用到了球$B_i$是凸的？
:::
