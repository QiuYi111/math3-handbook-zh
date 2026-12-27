---
title: 庞加莱对偶
---

本节证明对偶定理。对于闭定向流形，该映射为$a \mapsto a \frown [M]$。证明过程经过非紧致的子集，因此需要带紧支的上同调，而这需要直接极限。

## 直接极限

设$I$为一个有向集。

::: definition def:pdual-direct-limit (直接极限)
$I$上的阿贝尔群**有向系统**是一族群$G_i$及同态$f_{ij} \colon G_i \to G_j$（$i \le j$），满足$f_{ii} = \mathrm{id}$和$f_{jk} f_{ij} = f_{ik}$。其**直接极限**$\varinjlim G_i$是$\bigoplus_i G_i$对由元素$a - f_{ij}(a)$生成的子群作商所得的商群。记$g_i \colon G_i \to \varinjlim G_i$为诱导映射。
:::

::: lemma lem:pdual-direct-limit (直接极限) {lean="none: this library has not stated it yet"}
1. $\varinjlim G_i$的每个元素都是某个$i$上$a \in G_i$的像$g_i(a)$；并且$g_i(a) = 0$当且仅当存在某个$j \ge i$使$f_{ij}(a) = 0$。
2. 使映射与$f_{ij}$相容的精确序列$A_i \to B_i \to C_i$的直接极限是精确的。同构序列的直接极限是同构。
3. 设$u \colon J \to I$是有向集之间的保序映射，其像是共尾的：每个$i$都在某个$u(j)$之下。则诱导映射$\varinjlim_J G_{u(j)} \to \varinjlim_I G_i$是同构。
4. 设$X$是开集$U_1 \subseteq U_2 \subseteq \cdots$的并集。则$\varinjlim H_k(U_m; R) \to H_k(X; R)$是同构。
:::

::: proof
1. 和中只涉及有限多个下标。取$j$大于所有这些下标。每个$a \in G_i$与$f_{ij}(a)$同类，所以该元素与$G_j$中某个元素同类。现在设$g_i(a) = 0$。则$a$是若干元素$b - f_{kl}(b)$的有限和。取$j$大于$i$以及此和中所有下标，并把映射$\sum_m f_{mj}$作用在两边。每个$b - f_{kl}(b)$都映到$f_{kj}(b) - f_{lj} f_{kl}(b) = 0$，所以$f_{ij}(a) = 0$。
2. 设$g_i(b)$映到$0$。由第1部分，$b$在$C_i$中的像映到某个$C_j$中的$0$。所以$f_{ij}(b)$在$C_j$中映到$0$，且它来自$A_j$。第二个结论同样由第1部分推出。
3. 每个$a \in G_i$与$f_{i, u(j)}(a)$同类，因此该映射是满射。若$a \in G_{u(j)}$映到$0$，则对某个$i$有$f_{u(j), i}(a) = 0$。取$j' \ge j$使$u(j') \ge i$。于是$a$在$G_{u(j')}$中映到$0$。
4. 一条$X$和一条有给定边界的链都只用有限多个单形。它们的像是紧的，且$U_m$递增，所以它们落在某个$U_m$中。因此由第1部分，该映射既是满射又是单射。
:::

## 紧支集上同调

设$M$为一个$n$维流形。其紧致子集按包含关系排序，构成一个有向集，因为两个紧致集合的并仍是紧致的。对于$K \subseteq L$，包含关系$(M, M \setminus L) \to (M, M \setminus K)$给出限制$H^k(M \mid K; R) \to H^k(M \mid L; R)$。

::: definition def:pdual-compact-supports (紧支集上同调) {lean="none: the definition uses singular cohomology, which Mathlib does not have"}
$M$的**紧支集上同调**是
$$ H^k_c(M; R) = \varinjlim_K H^k(M \mid K; R) , $$
紧集$K \subseteq M$上的直接极限。
:::

若$M$是紧的，则$M$是最大的紧集，由@lem:pdual-direct-limit的第3部分得$H^k_c(M; R) = H^k(M; R)$。对$M = \mathbb{R}^n$，以$0$为中心的闭球$\bar{D}_r$是共尾的。由@lem:pdual-convex，$H_\bullet(\mathbb{R}^n \mid \bar{D}_r)$在次数$n$为$\mathbb{Z}$，其余次数为$0$；由@thm:coh-uct，把$\mathbb{Z}$换成$R$后，$H^\bullet(\mathbb{R}^n \mid \bar{D}_r; R)$也相同。这些限制映射都是同构，所以
$$ H^n_c(\mathbb{R}^n; R) \cong R , \qquad H^k_c(\mathbb{R}^n; R) = 0 \quad (k \ne n) . $$ {#eq:pdual-hc-rn}
所以$H^\bullet_c$不是同伦不变量：$\mathbb{R}^n$和一个点不同。

对开集$U \subseteq V$和紧集$K \subseteq U$，切除给出$H^k(V \mid K; R) \cong H^k(U \mid K; R)$。此同构的逆再与$g_K$复合，诱导出扩张映射$H^k_c(U; R) \to H^k_c(V; R)$。若$V$是开集$U_1 \subseteq U_2 \subseteq \cdots$的并，则这些映射给出同构$\varinjlim H^k_c(U_m; R) \cong H^k_c(V; R)$。事实上，每个紧集$K \subseteq V$都包含于某个$U_m$，而@lem:pdual-direct-limit的第1部分以第4部分中的同样方式适用。

## 对偶映射

设$M$为$R$-定向的，具有11.3节中的类$\mu_K \in H_n(M \mid K; R)$。由@eq:pdual-cap-relative，$a \mapsto a \frown \mu_K$把$H^k(M \mid K; R)$映到$H_{n-k}(M; R)$。对$K \subseteq L$，令$a'$为$a$在$L$上的限制。类$\mu_L$限制为$\mu_K$，故由自然性（@prop:pdual-cap-cup），对恒等映射$(M, M \setminus L) \to (M, M \setminus K)$，有$a' \frown \mu_L = a \frown \mu_K$。

::: definition def:pdual-duality-map (对偶映射) {lean="none: the definition uses cohomology with compact supports, which Mathlib does not have"}
$R$-定向的$n$-流形$M$的**庞加莱对偶映射**是同态
$$ D_M \colon H^k_c(M; R) \to H_{n-k}(M; R) , \qquad D_M(g_K(a)) = a \frown \mu_K . $$ {#eq:pdual-duality-map}
:::

对带限制定向的开集$U \subseteq M$，类$\mu_K$（来自$U$）在切除下映到类$\mu_K$（来自$M$）。所以由自然性，$D_M$与扩张映射的复合等于包含映射之前的$D_U$。

::: theorem thm:pdual-duality (庞加莱对偶) {lean="none: the statement uses cohomology with compact supports, which Mathlib does not have"}
设$M$为$R$-定向的$n$-流形。则对每个$k$，$D_M \colon H^k_c(M; R) \to H_{n-k}(M; R)$是同构。
:::

证明将$M$由凸形部分构造出来。它有四个步骤。

1. $\mathbb{R}^n$中的*凸开集*，直接计算可得。
2. 凸开集的*有限并*，用@lem:pdual-mv作归纳。
3. $\mathbb{R}^n$的*开集*，写成有限并的直接极限。
4. *所有流形*，写成坐标邻域的并，再次使用@lem:pdual-mv和直接极限。

下一节证明@lem:pdual-mv，再下一节完成这四个步骤。

## 迈尔-维托里斯步骤

::: lemma lem:pdual-mv (对偶性与迈尔-维托里斯序列) {lean="none: the statement uses cohomology with compact supports, which Mathlib does not have"}
设$M = U \cup V$，且$U$和$V$是开集。有正合列
$$ \cdots \to H^k_c(U \cap V) \to H^k_c(U) \oplus H^k_c(V) \to H^k_c(M) \to H^{k+1}_c(U \cap V) \to \cdots , $$ {#eq:pdual-hc-mv}
系数在$R$中。映射$D_{U \cap V}$、$(D_U, - D_V)$和$D_M$把它映到@thm:exc-mayer-vietoris在次数$n - k$的迈尔-维托里斯序列，各方块在差一个符号的意义下交换。因此，若$D_U$、$D_V$和$D_{U \cap V}$在所有次数都是同构，则$D_M$也是。
:::

::: proof
1. *分割紧集。* 紧集$C \subseteq M$的每一点都有一个紧邻域，包含在$U$或$V$中，其中有限多个覆盖$C$。令$K$为$C$与在$U$中的那些邻域之并的交，$L$为在$V$中同样定义的交。则$C = K \cup L$，其中$K \subseteq U$和$L \subseteq V$是紧的。于是，在紧集对$(K, L)$（$K \subseteq U$，$L \subseteq V$）上，集合$K \cup L$在$M$中共尾，集合$K \cap L$在$U \cap V$中共尾。
2. *一个紧集对。* 取$M$中$K$和$L$的同调列@lem:pdual-relative-mv，用切除把$H^k(M \mid K \cap L)$、$H^k(M \mid K)$、$H^k(M \mid L)$分别换成$H^k(U \cap V \mid K \cap L)$、$H^k(U \mid K)$、$H^k(V \mid L)$。用分别与$\mu_{K \cap L}$、$(\mu_K, - \mu_L)$、$\mu_{K \cup L}$作帽积（@fig:pdual-mv-induction），把它映到同调序列。前两个方块由自然性交换，因为每个类$\mu$都限制为较小的类。第3步表明第三个方块在差符号$(-1)^{k+1}$的意义下交换。
3. *连接映射。* 设$\varphi$是$k$-上循环，在$M \setminus (K \cup L)$中的链上为零。设$\varphi_K$在与$K$相交的单形上与$\varphi$一致，在其他单形上为零，并令$\varphi_L = \varphi_K - \varphi$。则$\varphi_L$在$M \setminus L$中的链上为零，$\delta \varphi_K = \delta \varphi_L$在$M \setminus K$和$M \setminus L$中的链上为零。所以$\delta [\varphi] = [\delta \varphi_K]$。细分（@prop:exc-small-chains）后，可用$z = z_1 + z_2 + z_3$表示$\mu_{K \cup L}$，使$z_1$在$U \setminus L$中，$z_2$在$U \cap V$中，$z_3$在$V \setminus K$中。这三个开集覆盖$M$。于是
$$ \varphi \frown z = x - y , \qquad x = \varphi_K \frown (z_1 + z_2) , \quad y = \varphi_L \frown (z_2 + z_3) , $$
因为$\varphi_K \frown z_3 = 0$且$\varphi_L \frown z_1 = 0$。这里$x$是$U$中的链，$y$是$V$中的链，所以$\partial [\varphi \frown z] = [\partial x]$。链$\partial(z_1 + z_2) = \partial z - \partial z_3$位于$M \setminus K$中，且$\delta \varphi_K \frown z_1 = 0$，所以由@eq:pdual-cap-boundary得
$$ \partial x = (-1)^{k+1} \, \delta \varphi_K \frown z_2 . $$
链$z_2$位于$U \cap V$中，其边界在$K \cap L$之外，$z - z_2$位于$M \setminus (K \cap L)$中。所以$z_2$在$H_n(U \cap V \mid K \cap L)$中表示$\mu_{K \cap L}$，且$\partial D [\varphi] = (-1)^{k+1} D \delta [\varphi]$。
4. *取极限。* 当$(K, L)$扩大时，第2步的序列与帽积相容。由@lem:pdual-direct-limit的第2、3部分和第1步，它们的极限是正合列@eq:pdual-hc-mv，映到同调序列。在适当的次数改变$D$的符号，使方块交换，再应用五项引理（@prop:exc-five-lemma）。
:::

::: figure fig:pdual-mv-induction {fig=g5-pdual-mv-induction width=0.85}
迈尔-维托里斯步骤。流形是开集$U$和$V$的并，其中含紧集$K \subseteq U$和$L \subseteq V$。在$K \cup L$上的基本类分解成$U \setminus L$、$U \cap V$和$V \setminus K$中的部分。中间部分是在$K \cap L$上的类。
:::

## 证明

::: proof (@thm:pdual-duality的证明)
固定$M$的方向，并为每个开子集赋予限制方向。

1. *凸开集。* 设$U \subseteq \mathbb{R}^n$为开集且凸。紧集$K \subseteq U$的凸包是紧集且位于$U$内，因此紧凸集$C$是共终的。至于@eq:pdual-hc-rn，$H^k(U \mid C; R)$对$k \ne n$是$0$，且$H^n(U \mid C; R) \cong R$由积分生成元$g$的取值决定。由于$U$是合同的，$H_{n-k}(U; R)$对$k \ne n$是$0$，对$k = n$是$R$，由上同调的扩充可知。类$\mu_C$对$R$的单位$u$是$u \, g$。若$\varphi(g) = 1$，则$\varepsilon(\varphi \frown \mu_C) = u$由@eq:pdual-cap-top得出。因此$D_U$将生成元映射到生成元。
2. *有限个并集。* 设 $U = U_1 \cup \cdots \cup U_m$，其中每个 $U_i$在 $\mathbb{R}^n$中是开集且凸集。用归纳法对 $m$ 和 @lem:pdual-mv 进行归纳，其中 $U_1 \cup \cdots \cup U_{m-1}$ 和 $U_m$。它们的交集是 $m - 1$ 个凸开集 $U_i \cap U_m$（@fig:pdual-convex-union）的并集。
3. *$\mathbb{R}^n$的开集。* 一个开集$U \subseteq \mathbb{R}^n$是可数多个开球$B_1, B_2, \ldots$的并集，这些开球位于$U$中，球心坐标和半径都是有理数。设$W_m = B_1 \cup \cdots \cup B_m$。则由第2步可知，$D_{W_m}$是同构。$U$的$H^k_c$和$H_{n-k}$都是关于$W_m$的正向极限，且映射$D$与极限映射可交换。因此，由@lem:pdual-direct-limit的第2部分可知，$D_U$是同构。
4. *所有流形。* 由@def:ury-manifold可知，$M$具有可数基。位于坐标域内的基本集合覆盖$M$，因此$M$是可数多个坐标域$U_1, U_2, \ldots$的并集。$U_i$的每个开子集都同胚于$\mathbb{R}^n$的一个开集，因此步骤3适用于它。设$W_m = U_1 \cup \cdots \cup U_m$。由归纳法，结合@lem:pdual-mv与$W_{m-1}$，以及$U_m$和$W_{m-1} \cap U_m$，每个$D_{W_m}$都是同构。如同步骤3那样对$m$取极限，完成证明。
:::

::: figure fig:pdual-convex-union {fig=g5-pdual-convex-union width=0.75}
证明的第二步。平面上三个凸的开集 $U_1$、$U_2$、$U_3$。$U_1 \cup U_2$与$U_3$的交集是两个凸集 $U_1 \cap U_3$与$U_2 \cap U_3$的并集，因此归纳法适用于该交集。
:::

## 闭流形

::: theorem thm:pdual-closed (闭流形的庞加莱对偶) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
设$M$是一个闭的$R$-定向的$n$-流形，其基本类为$[M]$。则
$$ D \colon H^k(M; R) \to H_{n-k}(M; R) , \qquad D(a) = a \frown [M] , $$ {#eq:pdual-closed}
对每个$k$都是同构。结合$R = \mathbb{Z}/2$，这对每一个闭流形都成立。
:::

::: proof
$M$是最大的紧集，因此$H^k_c(M; R) = H^k(M; R)$和$\mu_M = [M]$。应用@thm:pdual-duality。最后一条结论来自@prop:pdual-z2-orientable。
:::

这是庞加莱于1895年提出的定理。在环面中，$D$将$\alpha$映射到$[b]$，将$\beta$映射到$- [a]$，并将次数为$2$的类映射到一个点，如第11.4节所计算。非紧致情形则更进一步。若$M$是连通的、定向的且非紧致，则每个紧致的$K$都避开$M$的一个点，因此$H^0(M \mid K) = 0$。于是$H_n(M) \cong H^0_c(M) = 0$由@thm:pdual-duality得出。@exr:pdual-noncompact证明了$H_n(M) = 0$无需定向。

::: check chk:pdual-duality
1. 求所有$k$对应的$H^k_c(\mathbb{R}; \mathbb{Z})$，并检验$M = \mathbb{R}$的@thm:pdual-duality。
2. 设$M$为一个闭的可定向$3$维流形，具有$H_1(M) \cong \mathbb{Z}$。求$H^2(M)$和$H_2(M)$。
3. $H^k_c(M) = H^k(M)$为何在$M = \mathbb{R}^n$中对$k = n$失效？
:::
