---
title: 勒夫谢茨数
---

第12.1节的例子表明，每个映射对应一个数。本节将定义这个数，证明它仅依赖于同伦类，并从胞腔出发计算它。

## 定义

以$\mathbb{Q}$为系数的同调与第9.2节相同。若$X$是有限CW复形，则每个$H_k(X; \mathbb{Q})$都是有限维向量空间，且当$k > \dim X$时，它为$0$。由@thm:coh-uct-homology和$\operatorname{Tor}(A, \mathbb{Q}) = 0$，它为$H_k(X) \otimes \mathbb{Q}$，其维数是贝蒂数$b_k(X)$（@def:shom-betti）。有限CW复形$Y$的收缩核$X$也成立。事实上，由$r i = \mathrm{id}$可知，对包含映射$i$和收缩映射$r$，$H_k(X)$是$H_k(Y)$的直和项。

::: definition def:lef-number (莱夫谢茨数)
设$X$是一个空间，其同调群$H_k(X; \mathbb{Q})$为有限维，且当$k$充分大时为零。映射$f \colon X \to X$的**莱夫谢茨数**是
$$ L(f) = \sum_{k \ge 0} (-1)^k \operatorname{tr} \big( f_* \colon H_k(X; \mathbb{Q}) \to H_k(X; \mathbb{Q}) \big) . $$ {#eq:lef-number}
:::

设$F_k = H_k(X) / T_k$为扭子群$T_k$，是一个秩为$b_k$的自由群。映射$f_*$将$T_k$映射到$T_k$，因此诱导出$F_k$上的一个映射，其在$F_k$的一个基下的矩阵是整数矩阵。该基也是$H_k(X) \otimes \mathbb{Q}$的一个基，其中$f_*$具有相同的矩阵。所以$L(f)$是$f_*$在$H_k(X)$的自由部分上的迹的交错和，且是一个整数。

::: proposition prop:lef-homotopy-invariance (莱夫谢茨数的法则) {lean="none: this library has not stated it yet"}
设$X$和$Y$如@def:lef-number所述。

1. 如果 $f \simeq g \colon X \to X$，那么 $L(f) = L(g)$。
2. $L(\mathrm{id}_X) = \sum_k (-1)^k b_k(X)$，对有限CW复形$X$，这就是$\chi(X)$。
3. 若$X$是路径连通的，且$f$同伦于常值映射，则$L(f) = 1$。
4. 对于映射$h \colon X \to Y$和$g \colon Y \to X$，$L(g h) = L(h g)$。
:::

::: proof
第一部分成立，因为$f_* = g_*$（@thm:shom-homotopy-invariance），同样的证明对$\mathbb{Q}$系数也成立。在第二部分中，每一项迹都是$\operatorname{tr} \mathrm{id} = b_k$，而@eq:cell-euler-betti给出$\chi(X)$。在第三部分中，常值映射$c$经由一个点分解，因此对$k > 0$，有$c_* = 0$在$H_k$上成立。在由一点的类张成的$H_0(X; \mathbb{Q}) \cong \mathbb{Q}$上，$c_*$是恒等映射。所以$L(c) = 1$，由第一部分得$L(f) = 1$。第四部分是第12.1节的规则1，$\operatorname{tr}(g_* h_*) = \operatorname{tr}(h_* g_*)$在每一维都成立。
:::

对于第12.1节的映射，$L(f_d) = 1 - d$、$L(\rho) = 2$、$L(a) = 0$和$L(\tau) = 0$。对于映射$f \colon S^n \to S^n$，若$n \ge 1$，则
$$ L(f) = 1 + (-1)^n \deg f . $$ {#eq:lef-sphere}
对于克莱因瓶$K$，由@prop:shom-klein得$H_1(K; \mathbb{Q}) \cong \mathbb{Q}$和$H_2(K; \mathbb{Q}) = 0$。所以$L(f) = 1 - t$，其中$f$将$H_1(K; \mathbb{Q})$乘以$t$，且$L(\mathrm{id}_K) = 0 = \chi(K)$。

## 霍普夫迹公式

这个定义使用同调。链群通常更简单，因为映射在链群上的作用由具体的矩阵给出。下一个引理是线性代数的内容。

::: lemma lem:lef-chain-trace (链复形上的迹) {lean="none: this library has not stated it yet"}
设$C$是定义在$\mathbb{Q}$上的向量空间链复形，对所有$k$有$\dim C_k < \infty$，且对$k < 0$和$k > N$有$C_k = 0$。设$\varphi \colon C \to C$是链映射，$\varphi_*$是其在$H_k(C)$上诱导的映射。则
$$ \sum_{k=0}^{N} (-1)^k \operatorname{tr} \varphi_k = \sum_{k=0}^{N} (-1)^k \operatorname{tr} \varphi_* |_{H_k(C)} . $$ {#eq:lef-chain-trace}
:::

::: proof
设$Z_k = \ker \partial_k$和$B_k = \operatorname{im} \partial_{k+1}$，所以$B_k \subseteq Z_k \subseteq C_k$和$H_k(C) = Z_k / B_k$。由于$\partial \varphi = \varphi \partial$，映射$\varphi_k$将$Z_k$映射到$Z_k$，并将$B_k$映射到$B_k$。根据第12.1节的规则2，应用于$Z_k \subseteq C_k$和$B_k \subseteq Z_k$，
$$ \operatorname{tr} \varphi_k = \operatorname{tr} \varphi_k |_{B_k} + \operatorname{tr} \varphi_* |_{H_k(C)} + \operatorname{tr} \bar{\varphi}_k , $$
其中$\bar{\varphi}_k$是$C_k / Z_k$上诱导的映射。边界$\partial_k$诱导同构$C_k / Z_k \to B_{k-1}$，且$\partial_k \varphi_k = \varphi_{k-1} \partial_k$。因此$\bar{\varphi}_k$和$\varphi_{k-1}|_{B_{k-1}}$共轭，迹相同。记$\beta_k = \operatorname{tr} \varphi_k |_{B_k}$，其中$\beta_{-1} = \beta_N = 0$。则$\operatorname{tr} \varphi_k = \operatorname{tr} \varphi_* |_{H_k(C)} + \beta_k + \beta_{k-1}$。在交错和中，每个$\beta_k$以符号$(-1)^k$和$(-1)^{k+1}$各出现一次，因此相互抵消。
:::

设$X$是有限CW复形，$f \colon X \to X$是胞腔映射。由@def:cell-cellular-map，$f$诱导胞腔链复形$C^{\mathrm{CW}}(X)$的链映射$f_k$，其在同调上的映射在@thm:cell-cellular-singular的同构下就是$f_*$。为每个胞腔选取定向，使得$C^{\mathrm{CW}}_k(X) = \mathbb{Z}^{c_k}$，且$f_k$是整数矩阵。

::: theorem thm:lef-hopf-trace (霍普夫迹公式) {lean="none: the statement uses the cellular chain complex, which this library has not defined yet"}
设$X$是$N$维的有限CW复形，$f \colon X \to X$是胞腔映射。则
$$ L(f) = \sum_{k=0}^{N} (-1)^k \operatorname{tr} \big( f_k \colon C^{\mathrm{CW}}_k(X) \to C^{\mathrm{CW}}_k(X) \big) . $$ {#eq:lef-hopf-trace}
:::

::: proof
设$C = C^{\mathrm{CW}}(X) \otimes \mathbb{Q}$，链映射为$f_k \otimes 1$。它的矩阵就是$f_k$的矩阵，所以@eq:lef-chain-trace的左边等于@eq:lef-hopf-trace的右边。复形$C^{\mathrm{CW}}(X)$是自由的，所以@thm:coh-uct-homology自然地给出$H_k(C) \cong H_k^{\mathrm{CW}}(X) \otimes \mathbb{Q}$，因为Tor项为零。结合@thm:cell-cellular-singular，这就是$H_k(X) \otimes \mathbb{Q} \cong H_k(X; \mathbb{Q})$，且映射对应于$f_*$。因此@eq:lef-chain-trace的右边是$L(f)$。
:::

在$f_k$的矩阵中，胞腔$e$对应的对角元是$f$将$e$映射到自身的次数。因此$L(f)$只看到被$f$映射到自身的胞腔。下面的计算可以看作一个过程。

::: algorithm alg:lef-number (胞腔映射的莱夫谢茨数)
1. 输入：有限自由群链复形的边界矩阵$D_1, \ldots, D_N$，以及链映射$F$的整数矩阵$F_0, \ldots, F_N$
2. 检验 $D_k F_k = F_{k-1} D_k$ 是否符合 $1 \le k \le N$，若有一个不成立，则停止。
3. 返回 $\sum_{k=0}^{N} (-1)^k \operatorname{tr} F_k$
:::

`examples/G5/lefschetz/lefschetz.go`的函数`Number`按@alg:lef-number计算。函数`HomologyTraces`从有理同调的基出发，算出同一个和。在$S^2$的胞腔复形上，它有一个$0$维胞腔和一个$2$维胞腔，恒等映射的矩阵为$(1)$和$(1)$，而`Number`返回$2$。

::: example ex:lef-rp2-cells (映射的射影平面)
给$\mathbb{R}P^2$取胞腔$e_0$、$e_1$、$e_2$，其中$d_1 = 0$和$d_2 = 2$（@prop:cell-rpn）。胞腔映射$f$满足$f_0 = (1)$、$f_1 = (m)$和$f_2 = (n)$，其中$m$和$n$为整数。关系$d_2 f_2 = f_1 d_2$变为$2 n = 2 m$，所以$m = n$。于是由@eq:lef-hopf-trace得$L(f) = 1 - m + m = 1$，因为$H_k(\mathbb{R}P^2; \mathbb{Q})$当$k = 0$时为$\mathbb{Q}$，否则为$0$。
:::

::: check chk:lef-number
1. 计算$L(f)$，其中$f \colon S^1 \vee S^1 \to S^1 \vee S^1$将闭路$a$映到$a b$，将闭路$b$映到$b$，且基点不动。
2. 证明：对$S^1$的每个映射$f$，由@eq:lef-sphere得$L(f) = 1 - \deg f$。
3. 证明对可缩空间$X$的所有映射，$L(f)$都相同。
:::
