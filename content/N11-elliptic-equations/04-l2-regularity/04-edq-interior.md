---
title: 内部正则性
---

## 两个导数

::: theorem thm:edq-interior (内部正则性)
设$L$具有有界系数且均匀椭圆，设$A$在$U$上为利普希茨连续，且设$f \in L^2(U)$。设$u \in H^1(U)$为$Lu = f$在$U$内的弱解。则对每个开集$V \Subset U$，有$u \in H^2(V)$，且
$$ \lVert u \rVert_{H^2(V)} \le C \big( \lVert f \rVert_{L^2(U)} + \lVert u \rVert_{L^2(U)} \big) . $$ {#eq:edq-interior}
常数$C$仅依赖于$U$、$V$、$a_0$，函数$A$的利普希茨常数以及系数的界。该方程几乎处处在$U$中成立：
$$ -\sum_{i,j} a_{ij} \, \partial_{ij} u - \sum_{i,j} (\partial_i a_{ij}) \, \partial_j u + b \cdot \nabla u + cu = f . $$ {#eq:edq-pointwise}
:::

::: proof
*低阶项。* 填入$g = f - b \cdot \nabla u - cu$。然后填入$g \in L^2(U)$，且$u$是$-\operatorname{div}(A \nabla u) = g$的弱解。选取开集$V \Subset W \Subset W' \Subset U$。在本证明中，$C$仅依赖于定理中列出的数据，且可在行与行之间变化。

*测试函数。* 设$\zeta \in C_c^\infty(W)$，满足$0 \le \zeta \le 1$且$\zeta = 1$在$V$上。固定$k$，令$|h| > 0$足够小，并令$w = D_k^h u$。用以下函数测试：
$$ v = -D_k^{-h} (\zeta^2 w) . $$
这是$H^1$的平移函数之和，这些函数在$W$中紧支，因此$v \in H_0^1(W)$。根据@lem:edq-rules中的规则2和规则3，
$$ \int A \nabla u \cdot \nabla v \, dx = -\int A \nabla u \cdot D_k^{-h} \nabla (\zeta^2 w) \, dx = \int D_k^h (A \nabla u) \cdot \nabla (\zeta^2 w) \, dx . $$
依规则1，$D_k^h (A \nabla u) = A^h \nabla w + (D_k^h A) \nabla u$。这里$A^h$满足@eq:ewk-elliptic，且具有相同的常数，以及$|D_k^h A| \le K$，其中$K$是$A$的利普希茨常数。因此弱方程为
$$ \int \zeta^2 A^h \nabla w \cdot \nabla w \, dx = -\int 2 \zeta w \, A^h \nabla w \cdot \nabla \zeta \, dx - \int (D_k^h A) \nabla u \cdot \nabla (\zeta^2 w) \, dx + \int g v \, dx . $$ {#eq:edq-main}

*界。* 设$E = \int \zeta^2 |\nabla w|^2 \, dx$，并设$F = \int_W (|\nabla u|^2 + g^2) \, dx$。左边至少为$a_0 E$。由@eq:edq-easy，$\zeta w$和$w \nabla \zeta$的范数至多为$C \lVert \nabla u \rVert_{L^2(W)}$。因此右边的第一项至多为$C \sqrt{E} \sqrt{F}$。由于$\nabla (\zeta^2 w) = \zeta^2 \nabla w + 2 \zeta w \nabla \zeta$的范数至多为$\sqrt E + C \sqrt F$，第二项至多为$C \sqrt F (\sqrt E + \sqrt F)$。再次由@eq:edq-easy，
$$ \lVert v \rVert \le \lVert \partial_k (\zeta^2 w) \rVert \le \sqrt E + C \sqrt F , $$
所以第三项有相同的上界。合起来$a_0 E \le C \sqrt F (\sqrt E + \sqrt F) \le \frac{a_0}{2} E + C F$，即$E \le C F$。

*极限。* 我们已证明 $\lVert D_k^h \nabla u \rVert_{L^2(V)}^2 \le E \le CF$ 对所有小的 $h$ 成立。由 @prop:edq-quotients 的第2部分在开集 $V$ 上可知，导数 $\partial_k \nabla u$ 属于 $L^2(V)$，且满足 $\lVert D^2 u \rVert_{L^2(V)}^2 \le CF$。

*梯度的范数。* 还需证明 $\lVert \nabla u \rVert_{L^2(W)} \le C ( \lVert f \rVert + \lVert u \rVert )$。将 $Lu = f$ 与 $\eta^2 u$ 做测试，其中 $\eta \in C_c^\infty(W')$ 和 $\eta = 1$ 在 $W$ 上成立。如同在 @prop:edq-caccioppoli 的证明中，右边所有含 $\nabla u$ 的项被吸收，同样有 $\int |b| \, |\nabla u| \, \eta^2 |u| \, dx \le \frac{a_0}{4} \int \eta^2 |\nabla u|^2 \, dx + C \lVert u \rVert^2$。

*方程。* 由乘积法则，场$A \nabla u$在$L^2(V)$中有弱导数。（用光滑函数逼近$\nabla u$。）因此，对$\varphi \in C_c^\infty(V)$，弱方程为$\int (-\operatorname{div}(A \nabla u) - g) \, \varphi \, dx = 0$，由此得到@eq:edq-pointwise。
:::

椭圆性给出了左边的界 $a_0 E$。对于波动方程，二次型 $\nabla w$没有符号，论证立刻终止。它必须终止，因为波动方程的解会永远携带角点。

## 重复这一步骤

::: theorem thm:edq-interior-smooth (高阶的内部正则性)
设$k \ge 0$为整数。设$a_{ij}$、$b_i$和$c$在$U$上属于类$C^{k+1}$，且对每个开集$V \Subset U$有$f \in H^k(V)$。设$u \in H^1(U)$为$Lu = f$在$U$中的弱解。则对每个开集$V \Subset U$有$u \in H^{k+2}(V)$。若系数及$f$属于$C^\infty(U)$，则$u \in C^\infty(U)$在某个零测集上的改变后成立。
:::

::: proof
*归纳法。* 当$k = 0$时，在集合$W \Subset U$上应用@thm:edq-interior；在$W$上，系数有界且满足利普希茨条件。设$k \ge 1$，并假设该命题对$k - 1$成立，对所有这类方程都成立。则$u \in H^{k+1}(V)$对每个$V \Subset U$成立。固定一个指标$l$，令$w = \partial_l u$。对$\varphi \in C_c^\infty(U)$，用$-\partial_l \varphi$测试方程，并分部积分：
$$ \int_U A \nabla w \cdot \nabla \varphi \, dx = \int_U g \varphi \, dx , \qquad g = \partial_l (f - b \cdot \nabla u - cu) + \operatorname{div} \big( (\partial_l A) \nabla u \big) . $$ {#eq:edq-differentiated}
这里 $\partial_l f \in H^{k-1}$。函数 $b \cdot \nabla u + cu$ 出现在 $H^k$ 中，因为 $u \in H^{k+1}$，$(\partial_l A) \nabla u$ 也是如此，因为 $\partial_l A$ 属于 $C^k$。所有这些在每个 $V \Subset U$ 上成立。因此 $g \in H^{k-1}(V)$，且 $w$ 是 $-\operatorname{div}(A \nabla w) = g$ 的弱解。根据 $k - 1$ 的陈述，有 $w \in H^{k+1}(V)$。这在每个 $l$ 上成立，因此有 $u \in H^{k+2}(V)$。

*平滑数据。* 现在 $u \in H^k(B)$ 对所有 $k$ 和每个球 $B \Subset U$ 成立。由 @thm:esm-embedding 的第3部分可知，$u$ 几乎处处等于属于 $C^m(\bar B)$ 的函数，对每个 $m$ 都成立。
:::

这是**内部正则性**：在$U$内部，只要系数允许，解比$f$多两个导数，以$L^2$为度量。这种归纳法也叫自举法（@fig:edq-bootstrap）。

::: figure fig:edq-bootstrap {fig=n11-edq-bootstrap width=0.95}
归纳步骤。（a）每次使用该定理都将$u$从$H^{k+1}$提升到$H^{k+2}$，只要$f$在$H^k$中且系数足够光滑。（b）对于方程$-\Delta u = \lambda u$，右边随解的增长而增长，因此每一步获得两个导数。
:::

该命题是局部的。对$\partial U$或边界值没有任何假设，且$f$的不良点仅在该点附近破坏$u$。

::: example ex:edq-eigenfunctions (特征函数在内部是光滑的)
设$U$为任意有界开集，其边界可以任意大致粗糙。设$u \in H_0^1(U)$为$-\Delta u = \lambda u$的弱解。此处$f = \lambda u$。由于$u \in H^1$，我们得到$u \in H^3(V)$，然后得到$u \in H^5(V)$，依此类推。因此$u \in C^\infty(U)$。N9需要一个额外变量以及韦伊引理才能完成这一步。该论证对所有具有光滑系数的算子均成立。
:::

对于拉普拉斯算子，韦伊引理（@thm:plp-weyl）指出：一个局部可积函数，若在分布意义下是调和的，则它是光滑的。@thm:edq-interior-smooth要求$u \in H^1(U)$，但允许变系数和右边项。

::: pitfall pit:edq-continuous-data (连续数据还不够。)
人们或许希望：如果$f$连续，那么$u$就属于类$C^2$。但事实并非如此。在平面上，存在一个连续的$f$，它是$-\Delta u = f$的一个弱解，其二阶导数$\partial_{12} u$无界。尺度$H^k$每次给出两个导数，尺度$C^k$则不能。第六章表明：霍尔德空间与$H^k$具有同样好的性质；第七章表明：当$1 < p < \infty$时，$L^p$也有同样的性质。
:::

::: check chk:edq-interior
1. 设 $f \in L^2(\mathbb{R}^3)$，设 $u$ 是 $-\Delta u = f$ 在 $\mathbb{R}^3$ 中的弱解。$u$ 连续吗？$f \in L^2(\mathbb{R}^4)$ 呢？
2. 证明@thm:edq-interior时，哪里用到了$A$是利普希茨连续的这一条件？
3. 在圆盘的左半部分取$f = 1$，在右半部分取$f = 0$。在圆盘内，方程$-\Delta u = f$的解在哪些$H^k$中有保证？它在哪里光滑？
4. 为什么$v = -D_k^{-h} (\zeta^2 D_k^h u)$比$v = -D_k^{-h} D_k^h u$更好？
:::
