---
title: 不分裂的扩张
---

一个半直积有一个正规子群$N$和一个补子群$H \cong G/N$。每一个具有正规子群$N$的群都有商群$G/N$，但商群不一定能作为子群返回。在$\mathbb{Z}/4$中，子群$N = \{0, 2\}$的商群是$\mathbb{Z}/4 / N \cong \mathbb{Z}/2$。一个补子群将是阶为2的子群，且与$N$仅在$0$处相交。阶为2的唯一元素是$2$，它位于$N$中，因此不存在补子群。本节指出这一问题并给出主要例子。

## 扩张

::: definition def:sdp-split (扩张)
设$N$和$Q$为群。一个$N$由$Q$构成的**扩张**是群$G$，其具有一个正规子群$N'$，使得$N' \cong N$和$G/N' \cong Q$成立。当$N'$在$G$中有一个补子群时，该扩张称为**分裂扩张**。
:::

有些书籍将$N$和$Q$的顺序调换，并称$Q$由$N$扩张。根据@thm:sdp-internal-semidirect，$N$由$Q$的分裂扩张是$N \rtimes_\varphi Q$的半直积。反之，每一个$N \rtimes_\varphi Q$都是一个分裂扩张，依据@thm:sdp-semidirect-group。因此，分裂扩张由同态$\varphi \colon Q \to \operatorname{Aut}(N)$确定，而@sec:sdp-classify告诉我们当两个这样的扩张产生相同的群时的情形。

::: example ex:sdp-extensions (小群的扩张)
1. *$\mathbb{Z}/2$的扩展由$\mathbb{Z}/2$给出。* 阶为4的群含有一个阶为2的子群，该子群是正规的，因为所有阶为4的群都是阿贝尔群。因此，这些扩张是$\mathbb{Z}/4$和$V_4$。群$V_4 \cong \mathbb{Z}/2 \times \mathbb{Z}/2$分裂，而$\mathbb{Z}/4$不分裂。
2. *$\mathbb{Z}/4$的扩展由$\mathbb{Z}/2$构成。* 这些是具有阶为8且包含一个四阶循环子群的群，该子群是正常的，因为它指数为2。直接积$\mathbb{Z}/4 \times \mathbb{Z}/2$和$D_4 \cong \mathbb{Z}/4 \rtimes \mathbb{Z}/2$可分解。在$\mathbb{Z}/8$中，子群$\langle 2 \rangle$是四阶循环群，唯一的二阶元素是$4 \in \langle 2 \rangle$，因此$\mathbb{Z}/8$不能以它为基底进行分解。在四元数群$Q_8$（即@def:cos-quaternion）中，子群$\langle i \rangle$的阶为4，且$Q_8$也不能以它为基底进行分解，根据下述命题。
:::

第二个例子表明，即使扩展不分解，$N$和$Q$也无法确定该扩展。$\mathbb{Z}/8$和$Q_8$都是$\mathbb{Z}/4$由$\mathbb{Z}/2$构成的不分解扩展，其中只有第一个是阿贝尔的。

## 四元数群

::: proposition prop:sdp-q8-non-split (四元数群不分裂)
$Q_8$的每个不等于$\{1\}$的子群都包含$-1$。所以$Q_8$不是两个不同于$\{1\}$的子群的半直积$N \rtimes H$。
:::

::: proof
$Q_8$中唯一阶为2的元素是$-1$：元素$\pm i$、$\pm j$、$\pm k$的平方为$-1$，因此它们的阶为4。除$\{1\}$外，任何子群的阶均为偶数，由拉格朗日定理可知，它必含有一个阶为2的元素，由柯西定理（@thm:act-cauchy）可知，该元素是$-1$。$N$与$H$的半直积需要$N \cap H = \{1\}$。若$N \neq \{1\}$且$H \neq \{1\}$，则得$-1 \in N \cap H$，这不可能。
:::

@fig:sdp-q8-lattice将$Q_8$的子群与$D_4$的子群进行比较。在$D_4$中，子群$\langle r \rangle$和$\langle s \rangle$仅在$\{e\}$和$D_4 = \langle r \rangle \rtimes \langle s \rangle$处相交。在$Q_8$中，从$\{1\}$开始向上延伸的子群链都经过$\langle -1 \rangle$，因此不存在两个子群仅在$\{1\}$处相交的情况。

::: figure fig:sdp-q8-lattice {fig=a3-sdp-q8-lattice width=0.95}
$D_4$的子群、左子群，以及$Q_8$的右子群，每个子群与包含它的较大子群相连。在$D_4$中，彩色子群$\langle r \rangle$和$\langle s \rangle$仅在$\{e\}$处相交。在$Q_8$中，除$\{1\}$外，每个子群都位于$\langle -1 \rangle$之上。
:::

## 扩张问题

第九章说明，每一个有限群$G$都有一个子群链
$$ \{e\} = G_0 \trianglelefteq G_1 \trianglelefteq \dots \trianglelefteq G_r = G $$
其中每个$G_{i-1}$在$G_i$中是正规子群，且每个商群$G_i / G_{i-1}$都是单群。每个$G_i$都是由单群$G_{i-1}$扩张而得。因此，要了解所有有限群，原则上只需了解有限单群，并解决扩张问题：给定$N$和$Q$，求出$N$由$Q$扩张的所有情形。分裂扩张即为半直积，同态映射$Q \to \operatorname{Aut}(N)$描述了这些情形。不分裂的扩张，如$\mathbb{Z}/4$和$Q_8$，需要其他工具，例如群上同调，而本书未涉及这些内容。完整的问题目前仍无法解决：阶为16的群有14个，阶为256的群有56,092个。

对阶的一个条件保证分裂。

::: theorem thm:sdp-schur-zassenhaus (Schur-Zassenhaus 定理)
设$N$是有限群$G$的一个正规子群，且$\gcd(|N|, [G : N]) = 1$。则$N$在$G$中有一个补子群，因此$G \cong N \rtimes_\varphi G/N$对某个$\varphi$成立。
:::

本书不证明该定理。@exr:sdp-schur-zassenhaus-abelian在$N$为阿贝尔群时概述了证明过程。在上述例子中，条件不成立：$\{0, 2\}$在$\mathbb{Z}/4$中，$\langle -1 \rangle$在$Q_8$中的阶为2，指数为2或4。@prop:sdp-order-pq的证明通过一个赛尔子群找到了阶为$q$的正规子群的补群，这是该定理的一个具有简单证明的特例。同样的论证适用于指数为素数幂的正规赛尔子群（@exr:sdp-normal-sylow）。

::: example ex:sdp-order-12 (含阶为 3 的正规子群的阶 12 群)
设 $|G| = 12$，且 Sylow 3-子群 $N$为正规子群。Sylow 2-子群 $H$的阶为 4，与 $N$的交集为 $\{e\}$，因此它是补子群，正如定理所预测。所以 $G \cong \mathbb{Z}/3 \rtimes_\varphi H$与 $H \cong \mathbb{Z}/4$或 $H \cong V_4$，且 $\varphi \colon H \to \operatorname{Aut}(\mathbb{Z}/3) \cong \{\pm 1\}$。
1. 由于$\varphi$显然成立，故得$\mathbb{Z}/12$和$\mathbb{Z}/3 \times V_4 \cong \mathbb{Z}/6 \times \mathbb{Z}/2$。
2. 由$H = V_4$可知，存在三个非平凡同态$\varphi$，而$V_4$的自同构将它们进行置换，因此由@prop:sdp-isomorphic-twists可知，它们构成一个群。该群是$D_6 \cong S_3 \times \mathbb{Z}/2$（@prop:sdp-hexagon），因为$D_6$具有阶为3的正规子群$\langle r^2 \rangle$以及补子群$\{e, r^3, s, r^3 s\} \cong V_4$。
3. 借助 $H = \mathbb{Z}/4$ 和 $\varphi_1(x) = -x$，我们得到一个含有六个 4 阶元素的群（@exr:sdp-compute）。它不是 $D_6$，因为它没有 4 阶元素。
第五个阶为12的群，$A_4$，有四个3-Sylow子群，因此不在本列表中。
:::

::: check chk:sdp-extensions
1. 证明$\mathbb{Z}/9$在其阶为3的子群上不分解。
2. $S_4$是否在$V = \{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$上分裂？试一试$H = \{\sigma \in S_4 : \sigma(4) = 4\}$。
3. 施尔-扎森豪斯定理涵盖@ex:sdp-extensions中由$\mathbb{Z}/4$扩展$\mathbb{Z}/2$所得的四个扩张中的哪一个？
:::
