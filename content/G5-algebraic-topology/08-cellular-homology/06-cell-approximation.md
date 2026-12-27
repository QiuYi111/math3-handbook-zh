---
title: 胞腔逼近
---

一个 CW 复合体之间的映射可能以任意方式穿过细胞。一个空间填充曲线将区间 $[0, 1]$，一个维度为 $1$的复合体，映射到一个正方形，这是一个 $2$-细胞。尊重骨架的映射更容易处理，且每一个映射都同伦于这样的映射。

::: definition def:cell-cellular-map (胞腔映射)
设$X$和$Y$是CW复形。映射$f \colon X \to Y$称为**胞腔映射**，若对每个$n \ge 0$都有$f(X^n) \subseteq Y^n$。
:::

包含映射$\mathbb{R}P^k \to \mathbb{R}P^n$是胞腔的，@sec:cell-computations的挤压映射$M_g \to M_h$也是胞腔的。取值为顶点的常值映射是胞腔的。若旋转$S^1$的角度不是$0$，则对只有一个顶点的结构，该旋转不是胞腔的，因为它把顶点移进了开$1$-胞腔。

胞腔映射$f$把每一对$(X^n, X^{n-1})$映入$(Y^n, Y^{n-1})$，从而诱导同态$f_n \colon C^{\mathrm{CW}}_n(X) \to C^{\mathrm{CW}}_n(Y)$。由于$\partial_n$和$j_{n-1}$对映射是自然的，这些同态与胞腔边界可交换。所以$(f_n)$是链映射，并诱导映射$H^{\mathrm{CW}}_n(X) \to H^{\mathrm{CW}}_n(Y)$。@thm:cell-cellular-singular的证明中的每个同构都来自映射对或边界映射。因此这些映射对应$f_* \colon H_n(X) \to H_n(Y)$。

例如，设$f \colon S^n \to S^n$对有一个顶点$v$和一个$n$-胞腔的结构是胞腔的。则$f_n \colon \mathbb{Z} \to \mathbb{Z}$是乘以$\deg f$。若在胞腔边界附近的每个$x$处有$f(x) = v$，则$f_n$可用开胞腔内的局部度数读出。

::: theorem thm:cell-approximation (胞腔逼近定理) {lean="none: the proof is long and is left to a later pass"}
设$f \colon X \to Y$是CW复形之间的映射。则$f$同伦于胞腔映射。若$f$在$X$的子复形$A$上已经是胞腔的，则可选取该同伦在$A$上恒为常值。
:::

这称为**胞腔逼近定理**，这里不证（@hatcher2002，定理4.8）。证明沿$X$的骨架进行。假设$f$在$X^{n-1}$上已是胞腔的，设$e$是$X$的一个$n$-胞腔。其闭包的像是紧的，所以只与$Y$的有限多个胞腔相交（@thm:cw-compact-finite）。取其中维数最大的$k$，并假设$k > n$。一个$n$维球无法以受控方式填满一个$k$维胞腔。在$f$上相对于边界球做同伦后，$e^k$中的某点$y$不在像中。这一步的证明使用单纯逼近，即第12章的内容。然后把$e^k \setminus y$径向形变到其边界，就把像移出了$e^k$。经过有限多步，$f$把闭胞腔映入$Y^n$。CW对的同伦延拓性质（@thm:cw-hep）把每个同伦延拓到整个$X$。

::: corollary cor:cell-spheres-homotopy (球面到高维球面的映射) {lean="none: the proof needs cellular approximation, which this library has not stated yet"}
设 $0 \le k < n$。每个映射 $f \colon S^k \to S^n$同伦于一个常值映射。
:::

::: proof
给$S^k$和$S^n$赋予只有一个顶点和一个最高维胞腔的结构。由@thm:cell-approximation，$f$同伦于一个胞腔映射$g$。于是$g(S^k) = g(X^k)$落在$S^n$的$k$-骨架中，也就是该顶点。所以$g$是常值映射。
:::

这基于@thm:cell-approximation，对此我们只做了陈述。第12.3节用单纯逼近直接证明了@cor:cell-spheres-homotopy。对于$k \ge 1$，若$f$漏掉了某个点，则直接证明很容易，因为$S^n$去掉一个点后可缩。困难在于$f$可能是满射，比如空间填充曲线。就同调次数来说，该推论对$k < n$并无新内容，因为$H_k(S^n) = 0$本来就成立。对于$k = 1$，它说明当$n \ge 2$时$S^n$是单连通的，而这一点第2章已在@prop:fgrp-sphere中证明。

细胞逼近也重新给出了@thm:cw-two-skeleton。设$X$是连通 CW 复形，顶点为$x_0$。以$x_0$为基点的环路是映射$S^1 \to X$，它在$S^1$的顶点上是细胞映射。因此它相对于顶点同伦于$X^1$中的环路，从而$\pi_1(X^2, x_0) \to \pi_1(X, x_0)$是满射。再证单射：设$\gamma_0$和$\gamma_1$是$X^2$中的环路，且在$X$中同伦。把同一步骤用于复形$X^2$内部，可将每个$\gamma_i$在$X^2$中相对于顶点变形为$X^1$中的环路。于是可取$\gamma_0$和$\gamma_1$都在$X^1$中。给正方形四个顶点、四条边和一个$2$维胞腔。从$\gamma_0$到$\gamma_1$在$X$中的同伦是正方形上的映射，它在边界上是细胞映射。由@thm:cell-approximation的第二部分，它相对于边界同伦于细胞映射，其像位于$X^2$中。因此$\gamma_0$和$\gamma_1$在$X^2$中同伦，而$\pi_1$上的映射是单射。同理，映射$S^k \to X$同伦于映入$X^k$的映射。若映射$S^k \to X^k$把基点送到某个顶点，且在$X$中零伦，则它在$X^{k+1}$中也零伦。

::: check chk:cell-approximation
1. 给$S^1$赋予只有一个顶点的结构。对哪些角$\theta$，旋转角$\theta$的旋转是细胞映射？对哪些整数$k$，$z \mapsto z^k$是细胞映射？
2. 设$f \colon \mathbb{R}P^2 \to \mathbb{R}P^2$是细胞映射。证明链映射$f_1$（定义在$C^{\mathrm{CW}}_1 = \mathbb{Z}$上）决定了$f_*$在$H_1$上的作用。
3. 使用@thm:cell-approximation证明每个映射$S^1 \to S^2$同伦于一个常值映射。
:::
