---
title: 链复形
---

设$W$是紧致的$n$维流形，满足$\partial W = V \sqcup V'$，并且具有像@thm:hndl-rearrangement中那样按索引排序的分解。一个$(\lambda+1)$-柄穿过一个$\lambda$-柄多少次？它的附着球面$S_\beta$与腰带球面$B_\alpha$都在$N_\lambda$中，它们的维数$\lambda$和$n - \lambda - 1$之和等于$\dim N_\lambda$。所以我们带符号地数它们的交叉。

## 边界算子

任意给每个柄的核$D^\lambda$选一个定向，由此得到两个定向。附着球面是核的边界，取边界定向。腰带球面$B_\alpha$在$N_\lambda$中的法丛沿$B_\alpha = 0 \times S^{n-\lambda-1}$等于$T D^\lambda$，取核的定向。这样@def:oint-intersection-number的有向交数$S_\beta \cdot B_\alpha$就有定义了，而$W$不必可定向。

::: definition def:hndl-complex (柄链复形) {lean="none: Mathlib has no handle decompositions"}
**柄链复形**由群和映射构成
$$ C_\lambda = H_\lambda(W_{(\lambda)}, W_{(\lambda-1)}) , \qquad d \colon H_{\lambda+1}(W_{(\lambda+1)}, W_{(\lambda)}) \xrightarrow{\partial} H_\lambda(W_{(\lambda)}) \to H_\lambda(W_{(\lambda)}, W_{(\lambda-1)}) . $$ {#eq:hndl-complex}
:::

如同@def:cell-cellular-complex所示，我们得到$d \circ d = 0$，因为一个精确序列中的两个映射在此复合中依次出现。为了命名一组基，我们依次选取$\iota_\lambda$作为$H_\lambda(D^\lambda, S^{\lambda-1})$的生成元。设$\iota_0$为一点。若选取了$\iota_\lambda$，则选择$\iota_{\lambda+1}$使得$\partial \iota_{\lambda+1}$在$S^\lambda$的每一点处给出局部类，该类在定向球面$S^\lambda = \partial D^{\lambda+1}$的正坐标图中由$\iota_\lambda$给出。对于$\lambda = 0$，这意味着$\partial\iota_1 = [1] - [-1]$。柄$h_\alpha$的核心及其定向定义了一个类$e_\alpha \in C_\lambda$，即$\iota_\lambda$的像。我们记$[S_\beta] = \partial e_\beta$为附着球的类。

::: theorem thm:hndl-boundary-operator (边界算子) {lean="none: Mathlib has no handle decompositions"}
1. $C_\lambda$是具有基底$e_\alpha$的自由阿贝尔群，每个基底元素对应一个$\lambda$-柄。
2. 对每个$(\lambda+1)$-柄$h_\beta$
$$ d e_\beta = \sum_{\alpha} (S_\beta \cdot B_\alpha) \, e_\alpha , $$ {#eq:hndl-boundary-operator}
其中求和遍历所有$\lambda$-柄。
3. 对所有$k$成立$H_k(C) \cong H_k(W, V)$。对每个阿贝尔群$G$，复形$C \otimes G$具有同调$H_k(W, V; G)$。
:::

::: proof
*第 1 部分。* 由@lem:hndl-core，在形变的意义下，二元组$(W_{(\lambda)}, W_{(\lambda-1)})$同胚于$W_{(\lambda-1)}$，其中每个$\lambda$-柄对应一个$\lambda$-胞腔。@lem:cell-skeleta第 1 部分的证明只用到这一点，因此$H_k(W_{(\lambda)}, W_{(\lambda-1)})$在$k = \lambda$上的$e_\alpha$以及$k \neq \lambda$上的$0$上是自由的。

*第二部分.* 对于$\lambda$-柄$h_\alpha$设
$$ c_\alpha \colon W_{(\lambda)} \to D^\lambda / S^{\lambda-1} , \qquad c_\alpha(x, y) = x \ \text{ on } h_\alpha , $$ {#eq:hndl-collapse}
并令$c_\alpha$把其余各点都映到基点$S^{\lambda-1}/S^{\lambda-1}$。这个映射是连续的，因为$h_\alpha$中同时又属于另一部分的点满足$|x| = 1$。映射$c_\alpha$把$W_{(\lambda-1)}$映到基点，把$e_\alpha$映到$\iota_\lambda$的类，把其余$e_{\alpha'}$都映到$0$。按定义，$d e_\beta$是$[S_\beta]$的像。因此它在$e_\alpha$处的系数，等于$(c_\alpha|_{S_\beta})_* [S_\beta]$中$\iota_\lambda$的类处的系数。

设$\lambda \geq 1$。则$S_\beta$和$D^\lambda/S^{\lambda-1}$都是维数$\lambda$的球面，系数是$c_\alpha|_{S_\beta}$的次数。我们可以对$S_\beta$做一个小同痕，使它同$B_\alpha$横截相交。次数和交点数都不变。$S_\beta$上位于$0 \in D^\lambda$之上的点就是$S_\beta \cap B_\alpha$中的点。在这样的点$p$处，$x|_{S_\beta}$的导数是映射$T_pS_\beta \to T_pN_\lambda \to T_pN_\lambda/T_pB_\alpha = T_0D^\lambda$。由横截性，它是同构。该点在$S_\beta \cdot B_\alpha$中的符号为$+1$，当且仅当它保持定向。按生成元的选取，这时$c_\alpha|_{S_\beta}$在$p$处的局部度为$+1$；否则为$-1$。由@lem:cell-local-sum，次数是这些局部度之和，即$S_\beta \cdot B_\alpha$。

设$\lambda = 0$。则$B_\alpha$是球$h_\alpha$的整个边界球面，且$[S_\beta] = [\varphi(1, 0)] - [\varphi(-1, 0)]$。因此，若1-柄的末端位于该球，系数为$+1$；若它从该球出发，系数为$-1$；若它既从该球出发又在该球结束，或两点都不在，系数为$0$。这就是$S_\beta \cdot B_\alpha$，因为$S^0 = \partial D^1$中的点$\pm 1$的符号为$\pm 1$。这里$h_\alpha$的核心是一个点，其符号为$+$。改变符号$-$时，$e_\alpha$和$B_\alpha$的法空间定向同时改变，公式仍然成立。

*第三部分。* 集合$W_{(-1)} = V \times [0, 1]$收缩到$V$。由三元组$(W_{(\lambda)}, W_{(\lambda-1)}, V)$的序列以及第一部分的结果，用归纳法可得：当$k > \lambda$时，$H_k(W_{(\lambda)}, V) = 0$；当$k < \lambda$时，$H_k(W_{(\lambda)}, V) \cong H_k(W, V)$。@thm:cell-cellular-singular的证明只用到这些事实。阅读时把$(W_{(\lambda)}, V)$换成$X^\lambda$。在系数$G$下，这些群是$H_\lambda(W_{(\lambda)}, W_{(\lambda-1)}; G) = C_\lambda \otimes G$，同样的证明仍然适用。
:::

在维数$3$、且$\lambda = 1$时，可以把数$S_\beta \cdot B_\alpha$画成曲面的曲线交叉，如@fig:hndl-matrix所示。

::: figure fig:hndl-matrix {fig=g9-hndl-matrix width=0.95}
曲面$N_1$是一个带两条梁的球的边界，沿环带圆$B_1$和$B_2$剪开。结果是一个有四个孔的球面，每个环带圆对应两个孔，画成平面。标有相同数字的点要粘合。板的连接圆$S$与$B_1$相交三次，符号依次为$+$、$+$、$-$；与$B_2$相交一次，符号为$-$。所以这块板满足$d e = e_1 - e_2$。
:::

所以$d \colon C_{\lambda+1} \to C_\lambda$的矩阵$D_{\lambda+1}$每一行对应一个$\lambda$-柄，每一列对应一个$(\lambda+1)$-柄，矩阵元就是数$S_\beta \cdot B_\alpha$。重新给核心定向，会使相邻两个矩阵中一行和一列的符号改变。

::: example ex:hndl-projective-plane (射影平面)
$\mathbb{R}P^2$是一个圆盘、一条带半圈扭转的带子和一个盖子。带子的起点和终点都是同一个圆盘，所以$D_1 = (0)$。盖子的连接圆是莫比乌斯带的边缘。带子的带球由两个点$(0, 1)$和$(0, -1)$组成，法方向为$\partial/\partial x$。边缘沿$y = 1$边按$x$方向走，再沿圆盘走。由于半圈扭转，它来到它出发的端点$x = -1$。所以它也沿$y = -1$按$x$方向走。两点符号都是$+1$，且$D_2 = (2)$。我们得到$H_0 = \mathbb{Z}$、$H_1 = \mathbb{Z}/2$和$H_2 = 0$。模$2$时，两个矩阵都是$0$，与@ex:mrse-rpn一致。

对于不带扭转的带子，$y = -1$边上的边缘沿$x$的反方向。所以有两条边缘和两个盖子，满足$D_2 = \begin{pmatrix} 1 & -1 \end{pmatrix}$、$H_1 = 0$和$H_2 = \mathbb{Z}$，与球面的情形相同。
:::

::: example ex:hndl-lens-matrices (透镜空间)
设$V_1$为实心环面，即一个0-柄加一个1-柄。它的带圆是环面$\partial V_1$的一条子午线$B$。设$p \geq 1$，并设$S$为这个环面上的一条曲线：它沿实心环面绕$p$圈，绕子午线转$q$圈，且$q$与$p$互素。作为环面上的直线，它与$B$恰好相交$p$次，方向始终相同。沿$S$粘一个2-柄。所得结果的边界是环面沿$S$剪开，再用两个圆盘封上，这是一个球面。再用一个3-柄封口。2-柄和3-柄组成第二个实心环面，其子午线为$S$。所以由@ex:tubn-solid-tori，对$p = 1$，闭流形是$S^3$；对$p \geq 2$，是透镜空间$L(p, q)$。矩阵为
$$ D_1 = (0) , \qquad D_2 = (p) , \qquad D_3 = (0) . $$ {#eq:hndl-lens-matrices}
3-柄的球面$S_\beta$从板的两面经过，方向相反，所以$D_3 = 0$。因此同调为$\mathbb{Z}$、$\mathbb{Z}/p$、$0$、$\mathbb{Z}$。矩阵体现不出$q$。
:::

## 从图中看对偶

把分解上下翻过来（@prop:hndl-dual）。连接球面和带球互换角色。所以数$S_\beta \cdot B_\alpha$也是对偶矩阵的矩阵元，只需差一个符号，并把行和列交换。这就是庞加莱对偶性的原因，也由此给出证明。

::: theorem thm:hndl-duality (配边上的对偶) {lean="none: Mathlib has no Poincaré duality for manifolds"}
设$W$是紧$n$-流形，$\partial W = V \sqcup V'$。若$W$有定向，则
$$ H_k(W, V) \cong H^{n-k}(W, V') , \qquad H^k(W, V) \cong H_{n-k}(W, V') $$ {#eq:hndl-duality}
对所有$k$成立。没有定向时，在系数$\mathbb{Z}/2$下同样成立。
:::

::: proof
设$W$有定向。取相对于$V$的有序分解，它在基$e_\alpha$下的矩阵为$D_{\lambda+1}$。相对于$V'$的对偶分解，以各柄的余核为核。给每个余核定向，使核的定向后再接余核的定向，就是$W$在柄上的定向。设$C^*$为对偶分解的链复形，$e_\alpha^*$为其基。若$h_\alpha$的指标为$\lambda$，则$e_\alpha^*$属于$C^*_{n-\lambda}$。

*符号。* 设$p$是$S_\beta$与$B_\alpha$在$N_\lambda$中的交点。设$\mathbf{s}$是$T_pS_\beta$的一个正基，$\mathbf{b}$是$T_pB_\alpha$的一个正基，其中$B_\alpha$的定向取作余核的边界定向。设$\mathbf{u}$是指向上的向量，从$W_{(\lambda)}$指向$(\lambda+1)$-柄。该交点在$D_{\lambda+1}$中的符号为$\varepsilon$，在对偶矩阵中的符号为$\varepsilon^*$。

- 从下方看$h_\alpha$。沿核心，$\mathbf{s}$具有定向$\varepsilon$。余核的一个正基是$(\mathbf{u}, \mathbf{b})$，因为$\mathbf{u}$指向$h_\alpha$之外。所以$(\mathbf{s}, \mathbf{u}, \mathbf{b})$在$W$中的定向为$\varepsilon$。
- 从上方看$h_\beta$。它的核心在$p$处的外方向是$-\mathbf{u}$，所以$(-\mathbf{u}, \mathbf{s})$是核心的一个正基。沿$h_\beta$的余核，基$\mathbf{b}$的定向为$\varepsilon^*$。所以$(-\mathbf{u}, \mathbf{s}, \mathbf{b})$在$W$中的定向为$\varepsilon^*$。

把$\mathbf{u}$移过$\mathbf{s}$的$\lambda$个向量，得到因子$(-1)^\lambda$；$\mathbf{u}$再给出一个符号。所以
$$ \varepsilon^* = (-1)^{\lambda+1} \varepsilon , \qquad D^*_{n-\lambda} = (-1)^{\lambda+1} D_{\lambda+1}^{\mathsf{T}} , $$ {#eq:hndl-dual-matrix}
其中$D^*_{n-\lambda}$是$d^* \colon C^*_{n-\lambda} \to C^*_{n-\lambda-1}$的矩阵。

*同构。* 上链复形$\operatorname{Hom}(C, \mathbb{Z})$在次数$\lambda$处有对偶基$e_\alpha^\vee$，它从次数$\lambda$到$\lambda + 1$的映射$\delta$的矩阵为$D_{\lambda+1}^{\mathsf{T}}$。定义符号$\theta_0 = 1$和$\theta_{\lambda+1} = (-1)^{\lambda+1} \theta_\lambda$，并令
$$ T \colon \operatorname{Hom}(C_\lambda, \mathbb{Z}) \to C^*_{n-\lambda} , \qquad T(e_\alpha^\vee) = \theta_\lambda \, e_\alpha^* . $$
则由@eq:hndl-dual-matrix得$d^* T = T \delta$。所以$T$是复形的同构，且
$$ H^\lambda(\operatorname{Hom}(C, \mathbb{Z})) \cong H_{n-\lambda}(C^*) \cong H_{n-\lambda}(W, V') . $$
左边的群是$H^\lambda(W, V)$。由@thm:coh-uct可知，两者都是$\operatorname{Hom}(H, \mathbb{Z}) \oplus \operatorname{Ext}(H', \mathbb{Z})$，其中$H \cong H_\lambda(W, V)$和$H' \cong H_{\lambda-1}(W, V)$。这是@thm:hndl-boundary-operator第3部分的内容。这是@eq:hndl-duality与$k = \lambda$的第二个同构。第一个同构是第二个同构中将$V'$代入$V$的位置、将$n - k$代入$k$的位置。

模 $2$。相同的证明无需符号也无需定向。在 @thm:coh-uct 中，我们将 $\mathbb{Z}$ 替换为域 $\mathbb{Z}/2$：$\operatorname{Hom}(C \otimes \mathbb{Z}/2, \mathbb{Z}/2)$ 的上同调是 $C \otimes \mathbb{Z}/2$ 的同调的对偶空间，且 $H^\lambda(W, V; \mathbb{Z}/2)$ 也是如此。
:::

一个结论无需同调。取 $V = \emptyset$。由 @eq:hndl-euler知，对于具有 $c_\lambda$个柄、索引为 $\lambda$的分解及其对偶分解，
$$ \chi(W) = \sum_\lambda (-1)^\lambda c_\lambda , \qquad \chi(W) = \chi(\partial W) + \sum_\lambda (-1)^{n-\lambda} c_\lambda . $$ {#eq:hndl-euler-boundary}
所以对奇数$n$有$\chi(\partial W) = 2\chi(W)$。对偶数$n$，边界为奇数维，且由@prop:pdual-odd-euler得$\chi(\partial W) = 0$。因此，边界的欧拉示性数总是偶数；并且$\mathbb{R}P^2$和$\mathbb{C}P^2$都不是紧致流形的边界。

## 带边流形的形式

设$W$为一维数为$4k$、$k \geq 1$的紧致定向流形。一个闭合的$W$具有交积形式@def:pdual-intersection-form。即使$W$有边界，我们也需要这个形式。一个领圈给出紧致集合$K \subset \operatorname{int} W$，使得$W$去掉$K$是$\partial W$的一个开领圈。通过割补与同伦$H_m(\operatorname{int} W, \operatorname{int} W \setminus K) \cong H_m(W, \partial W)$，且上同调情形同样成立。因此，定向类$\mu_K$给出一个类$[W, \partial W] \in H_{4k}(W, \partial W)$。这些集合$K$在紧致集合中是最终的，所以$H^m_c(\operatorname{int} W) \cong H^m(W, \partial W)$，而@thm:pdual-duality说明
$$ D \colon H^m(W, \partial W) \to H_{4k-m}(W) , \qquad D(a) = a \frown [W, \partial W] , $$ {#eq:hndl-lefschetz}
对每个$m$都是同构。

::: definition def:hndl-form-boundary (带边界的交积形式与号数) {lean="none: Mathlib has no fundamental class of a manifold"}
设$W$为紧致定向的$4k$维流形，$k \geq 1$。它的*交积形式*是
$$ Q_W \colon H^{2k}(W, \partial W) \times H^{2k}(W, \partial W) \to \mathbb{Z} , \qquad Q_W(a, b) = \langle a \smile b, [W, \partial W] \rangle . $$ {#eq:hndl-form}
它的*根*是所有满足对一切$b$都有$Q_W(a, b) = 0$的$a$组成的集合。在$\mathbb{R}$上，该形式在模根商空间上诱导一个非退化对称形式，*号数*为$\sigma(W) = n_+ - n_-$，其中$(n_+, n_-)$是这个形式的号数（@def:form-signature）。
:::

::: proposition prop:hndl-radical (形式在什么情况下是非退化的？) {lean="none: Mathlib has no fundamental class of a manifold"}
设$j^* \colon H^{2k}(W, \partial W) \to H^{2k}(W)$为这对空间的映射，其中$W$是紧致定向的$4k$维流形，且$k \geq 1$。

1. $Q_W$是对称的，且$Q_W(a, b) = \langle j^*a, D(b) \rangle$。它的根由所有满足$j^*a$为挠元素的$a$组成。$Q_W$的秩等于$j^*$的秩。
2. 若$W$是闭流形，或若$\partial W$的每个连通分支都具有$S^{4k-1}$的同调，则$Q_W$在$H^{2k}(W, \partial W)$上模挠群是幺模的：它在某一基下的矩阵行列式为$\pm 1$。
:::

::: proof
*第一部分。* 两个类都是偶次，所以$a \smile b = b \smile a$（@thm:cup-commutative）。由@prop:pdual-cap-cup的第2部分，对这对空间有$\langle b \smile a, [W, \partial W] \rangle = \langle j^*a, b \frown [W, \partial W] \rangle$。由@eq:hndl-lefschetz，$D(b)$遍历$H_{2k}(W)$中的所有元素。所以$a$属于根，当且仅当$j^*a$在$H_{2k}(W)$上取值为$0$。由@thm:coh-uct，满足这一性质的类构成$\operatorname{Ext}(H_{2k-1}(W), \mathbb{Z})$，它是$H^{2k}(W)$的挠子群。形式的秩等于群的秩减去根的秩。

*第二部分。* 这对空间的精确序列包含
$$ H^{2k-1}(\partial W) \to H^{2k}(W, \partial W) \xrightarrow{j^*} H^{2k}(W) \to H^{2k}(\partial W) . $$
若$W$是闭流形，则两端群为$0$。否则它们是$0$，因为$0 < 2k - 1$和$2k < 4k - 1$。所以$j^*$是同构。模挠时，求值是从$H^{2k}(W)$到$\operatorname{Hom}(H_{2k}(W), \mathbb{Z})$的同构，且$D$是从$H^{2k}(W, \partial W)$到$H_{2k}(W)$的同构。所以$a \mapsto Q_W(a, \cdot)$是从模挠群到其对偶的同构，且矩阵在$\mathbb{Z}$上可逆。
:::

::: check chk:hndl-complex
1. 从一个圆盘、两条半扭转的带和一个盖子的数据计算克莱因瓶的同调。
2. 为何在@eq:hndl-boundary-operator中不需要考虑$W$的定向？
3. 从上方看时，哪个矩阵的元素为$S_\beta \cdot B_\alpha$？它对$n = 3$和$\lambda = 1$的符号分别是什么？
4. 一个紧致定向的4维流形$W$有一个0柄和一个2柄。$H_2(W)$和$H_1(W, \partial W)$是什么？
5. 一个紧致的5维流形的边界可以是$S^4 \sqcup \mathbb{C}P^2$吗？
:::
