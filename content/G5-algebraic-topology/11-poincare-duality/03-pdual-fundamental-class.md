---
title: 基本类
---

定向是一族局部类，每点一个。在闭流形上，这个截面把它们拼成一个类$[M] \in H_n(M)$。所用工具是一个关于紧集的引理，用Mayer-Vietoris序列和归纳法证明。

## 相容族

设$A \subseteq M$，设$s$对每个$x \in A$指定一个元素$s(x) \in H_n(M \mid x; R)$。若每个$x \in A$都有一个球$B$和类$s_B \in H_n(M \mid B; R)$，使得对一切$y \in A \cap B$都有$(s_B)_y = s(y)$，则称$s$在$A$上相容。一个$R$-定向是$M$上取值都是生成元的相容族。

$A$上的两个相容族$s$和$t$在$A$的一个既开又闭的子集上相等。事实上，在$x$附近，它们都来自同一个球$B$上的类$s_B$和$t_B$。由@lem:pdual-convex可知，类$s_B - t_B$等于$0$当且仅当它在$x$处的像等于$0$。因此$s = t$在$A \cap B$的全部上成立，或者一处也不成立。在连通集$A$上，若两个相容族在一点处相等，则它们处处相等。

每个类$\alpha \in H_n(M \mid A; R)$在$A$上给出族$x \mapsto \alpha_x$，这个族是相容的。为此，设链$z$表示$\alpha$。边界$\partial z$是$M \setminus A$中的链。其单纯形的像之并$|\partial z|$是紧的，且不碰$A$。对$x \in A$，取关于$x$的球$B$，使它不碰$|\partial z|$。那么$z$是$(M, M \setminus B)$的相对闭链，其类$\beta$满足对$y \in A \cap B$有$\beta_y = \alpha_y$，因为二者都是链$z$在$H_n(M \mid y; R)$中的类。

## 两个闭集的Mayer-Vietoris序列

归纳法是对闭集的并进行的。它需要群$H_k(M \mid A)$的Mayer-Vietoris序列。

::: lemma lem:pdual-relative-mv (对偶的Mayer-Vietoris序列) {lean="none: the statement uses relative homology, which Mathlib does not have"}
设$A$和$B$是空间$X$中的闭集。存在一个长正合序列
$$ \begin{gathered} \cdots \to H_{k+1}(X \mid A \cap B) \to H_k(X \mid A \cup B) \xrightarrow{\Phi} H_k(X \mid A) \oplus H_k(X \mid B) \\ \xrightarrow{\Psi} H_k(X \mid A \cap B) \to H_{k-1}(X \mid A \cup B) \to \cdots \end{gathered} $$ {#eq:pdual-relative-mv}
其中$\Phi(\alpha) = (\alpha|_A, \alpha|_B)$和$\Psi(\beta, \gamma) = \beta|_{A \cap B} - \gamma|_{A \cap B}$，这些映射都是限制映射。系数在$R$中时也成立。在上同调中有长正合序列
$$ \cdots \to H^k(X \mid A \cap B; R) \to H^k(X \mid A; R) \oplus H^k(X \mid B; R) \to H^k(X \mid A \cup B; R) \xrightarrow{\delta} H^{k+1}(X \mid A \cap B; R) \to \cdots $$
其中余链上的映射为$\varphi \mapsto (\varphi, \varphi)$和$(\varphi, \psi) \mapsto \varphi - \psi$，这里$H^k(X \mid A; R) = H^k(X, X \setminus A; R)$。
:::

::: proof
设$U = X \setminus A$，$V = X \setminus B$。这些是开集，且$U \cup V = X \setminus (A \cap B)$，$U \cap V = X \setminus (A \cup B)$。序列
$$ 0 \to C_\bullet(X) / C_\bullet(U \cap V) \to C_\bullet(X) / C_\bullet(U) \oplus C_\bullet(X) / C_\bullet(V) \to C_\bullet(X) / (C_\bullet(U) + C_\bullet(V)) \to 0 , $$
在映射$x \mapsto (x, x)$和$(y, z) \mapsto y - z$下，序列是精确的。位于$U$和$V$中的链也位于$U \cap V$中，因为位于$U$和$V$中的单纯形也在$U \cap V$中。若$y - z = u + v$与$u$在$U$中，且$v$在$V$中，则$(y, z)$是$(y - u, z + v)$的类，其两个分量相等。由@prop:exc-small-chains及五项引理可知，右复形的上同调同构于$(X, U \cup V)$。@thm:exc-long-exact的长正合序列给出@eq:pdual-relative-mv。

三个商都是自由的，基分别是：不在$U \cap V$中的单纯形、不在$U$中也不在$V$中的单纯形、以及两者都不在的单纯形。所以序列在$\otimes R$之后仍正合；再由@lem:coh-dual的第2部分，在$\operatorname{Hom}(\cdot, R)$之后也仍正合。由@cor:coh-quasi-iso，右复形与$C_\bullet(X, U \cup V)$有相同的带系数同调和上同调。这就给出另外两个序列。
:::

## 紧集

::: lemma lem:pdual-compact (在紧集上的类) {lean="none: the statement uses relative homology, which Mathlib does not have"}
设$A$是$n$维流形$M$的一个紧致子集。

1. $H_k(M \mid A; R) = 0$对于$k > n$。
2. 一个类$\alpha \in H_n(M \mid A; R)$对所有$x \in A$有$\alpha_x = 0$，是$0$。
3. 每一个在$M$上的一致族$s$，都对应一个类$\alpha \in H_n(M \mid A; R)$，使得对所有$x \in A$都有$\alpha_x = s(x)$。由第2部分可知，该类是唯一的。
:::

::: proof
证明分为四个步骤。

1. *并集。* 设$A$和$B$为紧致的，且假设该引理对$A$、$B$和$A \cap B$成立。在@eq:pdual-relative-mv中，$A$、$B$和$A \cap B$的群在高于$n$的次数上消失，$A \cup B$也是如此。在次数$n$时，$H_{n+1}(M \mid A \cap B; R) = 0$，因此$\Phi$是单射的。若$\alpha_x = 0$对所有$x \in A \cup B$成立，则由第2部分可知$\alpha|_A = 0$和$\alpha|_B = 0$，所以$\alpha = 0$。对于第3部分，取$s$中的类$\alpha_A$和$\alpha_B$。$\Psi(\alpha_A, \alpha_B)$在$A \cap B$上的所有点处的像均为$s(x) - s(x) = 0$，因此$\Psi(\alpha_A, \alpha_B) = 0$。精确性给出$\alpha$与$\Phi(\alpha) = (\alpha_A, \alpha_B)$，进而得到$\alpha_x = s(x)$在$A \cup B$上成立。
2. *凸集。* 设$M = W$是$\mathbb{R}^n$的一个开子集，设$A = K$是紧致且凸的。由割补$H_k(W \mid K) \cong H_k(\mathbb{R}^n \mid K)$，且@lem:pdual-convex给出第1、2部分。对于第3部分，选取$y \in K$，并取$\alpha$与$\alpha_y = s(y)$。族$x \mapsto \alpha_x$和$s$在$y$处一致，而$K$是连通的，因此它们在整个$K$上一致。由步骤1及对$m$的归纳，该引理对所有$K_1 \cup \cdots \cup K_m$成立，其中每个$K_i$均为紧致且凸的。$K_1 \cup \cdots \cup K_{m-1}$与$K_m$的交集是若干个$m - 1$紧致凸集$K_i \cap K_m$的并集。
3. *R^n 中一个开集 W 的紧子集。* 设 $\alpha \in H_k(W \mid A; R)$与 $k > n$，或与 $k = n$及所有 $\alpha_x = 0$。用链 $z$表示 $\alpha$。用 $W$中的有限多个闭球 $D_1, \ldots, D_m$覆盖 $A$，这些球的中心为 $a_i \in A$且避开 $|\partial z|$，令 $K = D_1 \cup \cdots \cup D_m$。则 $z$定义了 $\alpha_K \in H_k(W \mid K; R)$，其满足 $\alpha_K|_A = \alpha$。若 $k > n$，则由步骤 2 得 $\alpha_K = 0$。若 $k = n$，则 $\alpha_K$在 $H_n(W \mid D_i; R)$中的像映射到 $\alpha_{a_i} = 0$，因此是 $0$由 @lem:pdual-convex。所以 $(\alpha_K)_y = 0$对所有 $y \in K$成立，且 $\alpha_K = 0$由步骤 2 得出。两种情形下均有 $\alpha = 0$。对于第 3 部分，用这样的 $K$覆盖 $A$，取步骤 2 中的类对应于 $K$，并将其限制在 $A$上。
4. *一般情形。* 每个$x \in A$都有一个坐标图$h \colon U \to \mathbb{R}^n$和关于$h(x)$在$h(U)$中的闭球。有限多个其内部覆盖$A$。因此$A = A_1 \cup \cdots \cup A_m$，其中每个$A_i$都是紧致的，并且位于某个坐标图$U_i$的定义域内。对于一个紧致的$C \subseteq U_i$，利用割补可得$H_k(U_i \mid C) \cong H_k(M \mid C)$，且与在点上的限制相容。因此步骤3对$C$成立。集合$(A_1 \cup \cdots \cup A_{i-1}) \cap A_i$是$U_i$的一个紧致子集，且对$i$进行归纳法完成证明。
:::

## 最高同调群

::: theorem thm:pdual-top-homology (闭流形的最高同调) {lean="none: the statement uses local homology, which Mathlib does not have"}
设$M$是一个闭的连通$n$维流形。

1. 如果$M$是可定向的，则映射$H_n(M) \to H_n(M \mid x)$对每个$x$都是同构，且$H_n(M) \cong \mathbb{Z}$。
2. 如果$M$不可定向，则$H_n(M) = 0$。
3. $H_n(M; \mathbb{Z}/2) \cong \mathbb{Z}/2$，以及 $H_k(M; R) = 0$ 对所有 $k > n$ 成立。
:::

::: proof
取 $A = M$ 于 @lem:pdual-compact，使 $H_k(M \mid M; R) = H_k(M; R)$。由第2、3部分可知，$\alpha \mapsto (x \mapsto \alpha_x)$ 是从 $H_n(M; R)$ 到 $M$ 上一致族的群的同构。第1部分给出高于 $n$ 的消失性。

设$s$为一个具有的相容族$R = \mathbb{Z}$。在每个满足$\mu_x$的点$s(x) = c \, \mu_x$附近，存在一个生成元和$c \ge 0$，且$c$在局部是常数，因此它在$M$上是常数。若$c > 0$成立，则$s / c$是一个定向。所以，若$M$不可定向，则$s = 0$。若$\mu$是一个定向，则$s / c$是$\mu$或$- \mu$（由@prop:pdual-orientation-cover的第3部分可知）。因此，这些族都是$\mu$的倍数，其在$x$处的取值决定了它们。当$R = \mathbb{Z}/2$时，一个相容族是局部常数的，因此它是$0$或是@prop:pdual-z2-orientable的族。
:::

由@prop:shom-rp2及@prop:cell-surfaces的第3部分，可知$H_2 = 0$对$\mathbb{R}P^2$、克莱因瓶以及每一个曲面$N_h$都成立。因此这些曲面不可定向。曲面$M_g$具有$H_2 \cong \mathbb{Z}$，所以它们是可定向的。

## 基本类

::: definition def:pdual-fundamental-class (基本类) {lean="none: the definition uses local homology, which Mathlib does not have"}
设$M$为一个带$R$-定向$\mu$的闭流形。$M$的**基本类**是唯一的类$[M] \in H_n(M; R)$，满足对所有$x \in M$有$[M]_x = \mu_x$。
:::

它存在且唯一，由@lem:pdual-compact与$A = M$得出。更一般地，对于任意定向流形中的紧致$A \subseteq M$，我们记$\mu_A$为$H_n(M \mid A; R)$中满足$(\mu_A)_x = \mu_x$于$A$的唯一类。对于$A \subseteq B$，类$\mu_B$限制为$\mu_A$。

::: theorem thm:pdual-fundamental-class (基本类) {lean="none: the statement uses the fundamental class, which this library has not defined yet"}
设$M$为一个闭流形。

1. 若$M$连通且可定向，则每种定向产生的基本类生成$H_n(M) \cong \mathbb{Z}$，这给出了两种定向到两个生成元之间的双射。
2. 每个闭流形都有一个基本类 $[M] \in H_n(M; \mathbb{Z}/2)$。如果 $M$ 连通，则它是 $H_n(M; \mathbb{Z}/2) \cong \mathbb{Z}/2$ 中的非零元素。
3. 若$M$以$M_1, \ldots, M_r$为分量方向，则$[M] = [M_1] + \cdots + [M_r]$，其类被推入$H_n(M)$。
:::

::: proof
1. $[M]$映射到生成元$\mu_x$，在同构$H_n(M) \to H_n(M \mid x)$下属于@thm:pdual-top-homology。反之，一个生成元$g$给出族$x \mapsto g_x$，其值均为生成元，因此构成具有$[M] = g$的定向。
2. 这是@thm:pdual-top-homology第3部分中的@prop:pdual-z2-orientable。
3. 这个和在每个点$x$处的像是$\mu_x$，因为其他分支的类都位于$M \setminus x$中。由唯一性得到等式。
:::

## 曲面

设$\mathcal{K}$按第11.1节的方式三角剖分一个闭连通曲面$M$。设三角形的定向使$\Sigma = \sum_t t$成为一个循环。设$x$是三角形$t$的一个内点。其余的三角形位于$M \setminus x$中，因此$\Sigma$在$H_2(M \mid x)$中的像是$t$的类。由@lem:exc-simplex-pair和切除，这个类是生成元。所以$[\Sigma] \ne 0$，于是由@thm:pdual-top-homology的第2部分，$M$是可定向的。由于$M$连通，该定理的证明写出$[\Sigma] = c \, \mu$，其中$\mu$是一个定向，$c \ge 0$是一个整数。$[\Sigma]$在$x$处的值是生成元，所以$c = 1$。因此$[\Sigma]$生成$H_2(M)$，并且对它所定义的定向有$[\Sigma] = [M]$。

反过来，设$M$有定向。由@thm:shom-simplicial-singular知，$[M]$是单纯循环$\sum_t c_t \, t$的类。在$t$的内点处，其像是$c_t$倍的生成元，故$c_t = \pm 1$。因此，$\mathcal{K}$的三角形可以按@prop:pdual-dual-surface的第3部分定向，当且仅当$M$可定向。对作为Δ复形的环面，这给出$[T] = [\sigma - \tau]$，见@prop:cup-torus；对$M_g$，这给出@prop:cell-surfaces的类$[X_w]$。没有定向时，每条边仍在两个三角形中，所以$\sum_t t$是模$2$的循环。它是$H_2(M; \mathbb{Z}/2)$中的基本类。

::: algorithm alg:pdual-orient (给曲面的三角形定向)
1. 输入：连通闭三角剖分曲面的三角形
2. 按顶点递增的顺序，给第一个三角形赋符号$+1$，并把它放入队列。
3. 从队列中取出一个三角形$t$；对$t$的每一条边$e$，设$u$是$e$处的另一个三角形，则$u$的符号必须使$[\partial u : e] = - [\partial t : e]$
4. 如果$u$还没有符号，就赋给它这个符号，并放入队列；如果它已有相反的符号，就返回“不可定向”。
5. 当队列为空时，返回符号 $\varepsilon_t$ 和循环 $\sum_t \varepsilon_t \, t$
:::

符号系统决定第一个三角形的符号，从而决定所有其他三角形，所以第4步中的冲突意味着不存在定向。软件包`duality`中的函数`FundamentalClass`运行这个算法，并检查结果是循环。对有$7$个顶点的环面，它给出每种符号各$7$个三角形。对有$6$个顶点的$\mathbb{R}P^2$，它遇到冲突。

::: check chk:pdual-fundamental-class
1. 为什么可定向流形的每个开子集都可定向，而满足$H_n(M) = 0$的闭流形不可定向？
2. 求四面体$[0, 1, 2, 3]$的边界对应的$[S^2]$，作为其四个三角形带符号的和。
3. $\mathbb{R}P^3$是否可定向？使用@prop:cell-rpn。
:::
