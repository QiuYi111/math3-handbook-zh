---
title: 粘着胞腔
---

环面是八字形粘上一个圆盘，其群是$a$和$b$上的自由群，并添加关系$a b a^{-1} b^{-1}$。本节证明，粘上一个圆盘总是添加其边界词所给的关系，而更高维的胞腔不改变群。由此每个群都是某个空间的群。

## 一个圆盘

设$X$为道路连通空间，$\varphi \colon S^1 \to X$为一个映射。沿$\varphi$粘上一个圆盘所得的粘合空间为（@def:spq-adjunction）。
$$ Y = X \cup_\varphi D^2 , $$
$X \sqcup D^2$的商空间，其中每个$z \in S^1$都粘到$\varphi(z)$上。G1指出，$X$是$Y$的子空间。我们把沿$\varphi$**粘上一个胞腔**得到的结果$Y$称为附着一个胞腔的结果，并把开圆盘的像称为开胞腔$e$。设$x_0 = \varphi(1)$，令$[\varphi] \in \pi_1(X, x_0)$为回路$s \mapsto \varphi(e^{2 \pi i s})$的类。@fig:svk-attach-disc把一个圆盘粘到“8”字形上。

::: figure fig:svk-attach-disc {fig=g5-svk-attach-disc width=0.9}
把圆盘粘到“8”字形上。（a）圆盘的边界圆周被分成四段弧，分别记作$a$、$b$、$a^{-1}$和$b^{-1}$。（b）粘合映射把这四段弧分别沿回路$a$、$b$、$a$反向绕一圈，以及$b$反向绕一圈。（c）结果是环面。这个圆盘消去了类$[a][b][a]^{-1}[b]^{-1}$。
:::

::: theorem thm:svk-attach-cell (粘上一个圆盘) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
包含映射$X \to Y$诱导出一个满同态$\pi_1(X, x_0) \to \pi_1(Y, x_0)$，它的核是$[\varphi]$的正规闭包。因此$\pi_1(Y, x_0) \cong \pi_1(X, x_0) / \langle\langle [\varphi] \rangle\rangle$。
:::

::: proof
设$c$为圆盘中心的像，并设$U = Y \setminus \{ c \}$和$V = e$。它们在$X \sqcup D^2$中的原像分别是$X \sqcup (D^2 \setminus \{ 0 \})$和开圆盘，所以二者都是开集。集合$V$是一个开圆盘，因此是可缩的。径向同伦$(z, t) \mapsto (1 - t) z + t z / |z|$把$D^2 \setminus \{ 0 \}$变到$S^1$，并在$X$上保持不变，因此与粘合相容。$U$的原像是开的，并且是饱和的，所以商映射限制为到$U$上的商映射，如@ex:htpy-punctured-torus所示。由@cor:htpy-quotient-homotopy，这个同伦给出$U$到$X$的变形收缩。因此由包含映射得到$\pi_1(U, x_0) \cong \pi_1(X, x_0)$。交集$U \cap V$是去掉圆心的开圆盘，它道路连通，其群是$\mathbb{Z}$，由绕圆心一圈的圆生成（@prop:htpy-punctured-space，@thm:fgrp-circle）。

@thm:svk-van-kampen的基点必须位于$U \cap V$中，因此取$y_0$，即$\frac12 \in D^2$的像。设$\lambda$是以$y_0$为基点的回路，它是半径为$\frac12$的圆的像。设$\delta$是从$\frac12$到$1$的线段的像，它是$U$中从$y_0$到$x_0$的一条路径。把半径为$\frac12$的圆推到半径为$1$，是$U$中从$\lambda$到回路$\varphi$的一个同伦，其基点沿$\delta$移动。对映射$S^1 \to U$的这个同伦应用@thm:fgrp-homotopy-invariance的第1部分，得到$[\lambda] = [\delta \cdot \varphi \cdot \bar{\delta}]$在$\pi_1(U, y_0)$中。

现在把@thm:svk-van-kampen应用于$y_0$处的$U$和$V$。由于$\pi_1(V)$是平凡群，融合积就是$\pi_1(U, y_0)$模掉$\pi_1(U \cap V)$的像的正规闭包，而这个正规闭包由$[\lambda]$生成。因此$\pi_1(Y, y_0) \cong \pi_1(U, y_0) / \langle\langle [\lambda] \rangle\rangle$。沿$\delta$（@thm:fgrp-basepoint）改变基点是同构，对$U$和$Y$都如此，并且它把$[\lambda]$送到$[\varphi]$。所以$\pi_1(Y, x_0) \cong \pi_1(U, x_0) / \langle\langle [\varphi] \rangle\rangle$，且$\pi_1(U, x_0) \cong \pi_1(X, x_0)$。
:::

该定理也适用于多个圆盘同时的情形。设$\varphi_\beta \colon S^1 \to X$为$\beta \in B$，且设$Y$是$X$，在每个$\varphi_\beta$处附着一个圆盘。选取一条路径$h_\beta$在$X$中，从$x_0$到$\varphi_\beta(1)$。则$\pi_1(Y, x_0)$是$\pi_1(X, x_0)$对$[h_\beta \cdot \varphi_\beta \cdot \bar{h}_\beta]$类的正规闭包的商。另一条路径$h_\beta$会改变该类的共轭，因此正规闭包保持不变。在证明中，设$V_\beta$为$Y$减去除圆盘$\beta$外所有圆盘的中心。集合$V_\beta$是开集且路径连通，并包含$X$。每个集合可收缩至$X$，其中附着圆盘$\beta$，如上所述，因此其群是$\pi_1(X) / \langle\langle [h_\beta \cdot \varphi_\beta \cdot \bar{h}_\beta] \rangle\rangle$。任意两个或三个集合在$Y$减去所有中心处相交，该区域可收缩至$X$。现在@thm:svk-van-kampen在这些商的自由积中，将每个元素$\pi_1(X)$的像进行识别。结果是$\pi_1(X)$对所有类的商。

## 多边形上的词

@fig:svk-attach-disc中的圆盘是沿一个词粘上的。设$w = x_1^{\varepsilon_1} \cdots x_k^{\varepsilon_k}$是字母集$S$上的一个词，其中$\varepsilon_i = \pm 1$，并设$\bigvee_S S^1$是每个字母对应一个圆的束。把$S^1$分成$k$段等长的弧。*这个词的回路*是映射$\varphi_w \colon S^1 \to \bigvee_S S^1$：它沿圆$x_i$把第$i$段弧绕一圈；若$\varepsilon_i = 1$就正向绕，若$\varepsilon_i = -1$就反向绕。它在$\pi_1 = F(S)$中的类就是$w$的约化形式（@prop:svk-wedge）。

按阅读顺序，用$w$中的字母标记多边形的$k$条边。粘合后得到一个空间：同名的边粘在一起，并使箭头方向一致；字母$x^{-1}$表示箭头与阅读方向相反。这就是G1中正方形（@fig:spq-gluing-words）的粘合方式。

::: lemma lem:svk-polygon (多边形是粘上一个圆盘的束) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
设$S$中每个字母都在$w$中出现，并假设粘合把多边形$P$的所有顶点归为同一类。那么粘合后的多边形$P/{\sim}$同胚于$\bigvee_S S^1 \cup_{\varphi_w} D^2$。
:::

::: proof
把$P$与$D^2$对应起来，使顶点位于$k$段弧的端点。映射$\varphi_w$把两个边界点映到同一点，当且仅当$\sim$把它们粘合。这里用到了关于顶点的假设：所有顶点都被映到楔的公共点。映射$\varphi_w$是从紧致空间到豪斯多夫空间的连续满射，所以是闭映射，从而是商映射（@prop:spq-closed-surjection）。现在把$P \sqcup \bigvee_S S^1$映到$P/{\sim}$：在$P$上使用商映射，在楔上使用由$\varphi_w$和@thm:spq-quotient-universal在边界上给出的映射。这个映射在邻接空间的等价类上是常值的，所以给出从$\bigvee_S S^1 \cup_{\varphi_w} D^2$到$P/{\sim}$的连续映射。反过来，从$P$到邻接空间的映射在$\sim$的等价类上是常值的，所以给出一个反向的连续映射。这两个映射互为逆映射。
:::

::: example ex:svk-torus-cell (再次来看环面)
带有词$a b a^{-1} b^{-1}$的正方形把四个角粘成一个点，这一点第一章已经验证过。由@lem:svk-polygon，环面就是“8”字形沿$a b a^{-1} b^{-1}$的回路粘上一个圆盘，如@fig:svk-attach-disc所示。由@thm:svk-attach-cell和@ex:svk-figure-eight，
$$ \pi_1(T^2) \cong \langle a, b \mid a b a^{-1} b^{-1} \rangle \cong \mathbb{Z}^2 , $$
这与第二章的产品公式（@prop:fgrp-product，@prop:pres-z2）一致。
:::

## 高维单元

::: proposition prop:svk-higher-cells (三维及更高维的细胞) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
设$n \ge 3$，设$\varphi \colon S^{n-1} \to X$是到道路连通空间的映射，并设$Y = X \cup_\varphi D^n$和$x_0 = \varphi(1, 0, \dots, 0)$。那么包含映射诱导出同构$\pi_1(X, x_0) \cong \pi_1(Y, x_0)$。对于任意一族维数至少为$3$的胞腔，结论同样成立。
:::

::: proof
按@thm:svk-attach-cell的证明，取$U$、$V$、$y_0$和$\delta$。现在$V$是开球，而$U \cap V$是去掉圆心的开球，它与$S^{n-1}$同伦等价。当$n \ge 3$时，球面$S^{n-1}$是单连通的（@prop:fgrp-sphere）。所以$\pi_1(V)$和$\pi_1(U \cap V)$都是平凡群，由@thm:svk-van-kampen得到$\pi_1(Y, y_0) \cong \pi_1(U, y_0)$。沿$\delta$改变基点，并使用$U$到$X$的收缩。对一族的情形，使用上面的集合$V_\beta$。
:::

当$n = 2$时，交集的基本群是$\mathbb{Z}$，关系正是由此而来。所以由胞腔构成的空间的基本群，只依赖于维数为$0$、$1$和$2$的胞腔。第五章构造了这类空间，即CW复形，并用到这一事实。

## 每一个群都是一个基本群

::: theorem thm:svk-every-group (每一个群都是一个基本群) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
对每个群$G$，都有一个空间$X_G$，它由若干个圆构成的束粘上圆盘得到，满足$\pi_1(X_G) \cong G$。如果$G$有有限表示，那么$X_G$只有有限个圆和圆盘。
:::

::: proof
由@prop:pres-every-group，$G$有表示$\langle S \mid R \rangle$。当$G$有有限表示时取$R$为有限集，并从$R$中去掉空词，使对每个$r \in R$都有$r \neq 1$。设$X_G$是束$\bigvee_S S^1$，对每个词$r \in R$沿它的回路$\varphi_r$粘上一个圆盘。这个束的群是$F(S)$（@prop:svk-wedge），而$[\varphi_r]$是$r$的约化形式。对多圆盘情形应用@thm:svk-attach-cell，取常值路径$h_r$，得到$\pi_1(X_G) \cong F(S) / \langle\langle R \rangle\rangle = G$。
:::

::: example ex:svk-cyclic (循环群)
将一个圆盘沿循环$z \mapsto z^n$附着到圆上，得到循环$a^n$的结。结果具有群$\langle a \mid a^n \rangle \cong \mathbb{Z}/n$。对于$n = 1$它是圆盘，对于$n = 2$它是射影平面，如G1所示。@exr:svk-pseudo-projective观察$n \ge 3$。
:::

@thm:svk-every-group的证明是从一个表示构造空间。同一个群的不同表示会得到不同的空间。例如，$\langle a \mid \varnothing \rangle$和$\langle a, b \mid b \rangle$都表示$\mathbb{Z}$，它们分别给出圆，以及在第二个圆上粘一个圆盘的圆；这两个空间同伦等价。两个有限表示是否给出同一个群，可能是不可判定的。A3将在@sec:pres-word-problem中讨论这一问题。

::: check chk:svk-cells
1. 求由两个圆构成的束沿$a^2 b^3$的回路粘上一个圆盘所得空间的群，以及它的阿贝尔化。
2. 球面$S^2$可以看作一点上沿常数回路粘上一个圆盘，由@thm:svk-attach-cell可知它得到什么群？
3. 设 $Y = S^1 \cup_\varphi D^3$ 对于某个映射 $\varphi \colon S^2 \to S^1$ 成立。$\pi_1(Y)$ 是什么？
:::
