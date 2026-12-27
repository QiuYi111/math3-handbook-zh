---
title: 内直积
---

直积是从外部构建的：我们取两个群，形成有序对。通常先给出一个群，然后问题是它是否能表示为两个子群的直积。在$\mathbb{Z}/6$中取$H = \{0, 2, 4\}$和$K = \{0, 3\}$。$\mathbb{Z}/6$中的每一个元素都以唯一方式表示为$h + k$的和：
$$ 0 = 0 + 0, \quad 1 = 4 + 3, \quad 2 = 2 + 0, \quad 3 = 0 + 3, \quad 4 = 4 + 0, \quad 5 = 2 + 3 . $$
因此，从内部看，$\mathbb{Z}/6$就像$H \times K \cong \mathbb{Z}/3 \times \mathbb{Z}/2$。本节找出这一结论成立的条件。

## 定义

::: definition def:sdp-internal-direct (内直积)
一个群$G$是两个子群$H$和$K$的**内直积**，当且仅当
1. $H$和$K$都是$G$的正规子群；
2. $H \cap K = \{e\}$，以及
3. $HK = G$，即$G$中的每一个元素都能写成乘积$hk$，其中$h \in H$、$k \in K$。
:::

由@def:sdp-direct-product得到的直积$G \times H$，是它的子群$G \times \{e\}$和$\{e\} \times H$的内直积。两者都正规，如@sec:sdp-external中所见；它们只在$(e, e)$处相交，并且$(g, e)(e, h) = (g, h)$。下面定理给出逆命题。

::: lemma lem:sdp-commute (只在单位元处相交的正规子群)
设$H$和$K$是$G$的正规子群，且$H \cap K = \{e\}$成立。则$hk = kh$对所有$h \in H$和$k \in K$成立。
:::

::: proof
考虑交换子$c = h k h^{-1} k^{-1}$。把它重新结合为$c = (h k h^{-1}) k^{-1}$。因为$K$正规，所以$h k h^{-1} \in K$，从而$c \in K$。再把它结合为$c = h (k h^{-1} k^{-1})$。因为$H$正规，所以$k h^{-1} k^{-1} \in H$，从而$c \in H$。于是$c \in H \cap K = \{e\}$，因而$hk = kh$。
:::

::: theorem thm:sdp-internal-direct (内直积与外直积)
设$G$是$H$与$K$的内直积。则映射
$$ f \colon H \times K \to G, \qquad f(h, k) = hk $$
是一个同构。$G$中的每个元素都能以唯一一种方式写成$hk$，其中$h \in H$、$k \in K$。
:::

::: proof
映射$f$是同态。由@lem:sdp-commute可知，可以将$k_1$移到$h_2$之后：
$$ f(h_1, k_1) f(h_2, k_2) = h_1 k_1 h_2 k_2 = h_1 h_2 k_1 k_2 = f(h_1 h_2, k_1 k_2) . $$
这个映射是满射，因为$HK = G$。它的核是所有满足$hk = e$的有序对组成的集合，也就是$h = k^{-1}$。这样的元素属于$H \cap K = \{e\}$，所以$h = k = e$，因此$f$是单射。双射同态就是同构。因子的唯一性正是$f$的单射性。
:::

对有限群来说，可以用计数代替第三个条件。若$H$和$K$正规，且$H \cap K = \{e\}$，则由乘积公式（@prop:cos-product-formula）得$|HK| = |H| \cdot |K|$。所以，$HK = G$恰好当$|H| \cdot |K| = |G|$时成立。

定义中的每个条件都是必要的。在$S_3$中，子群$A_3 = \langle (1\ 2\ 3) \rangle$和$K = \langle (1\ 2) \rangle$只在$\{e\}$处相交，且$|A_3| \cdot |K| = 6$，所以$A_3 K = S_3$。但$K$不是正规子群，$S_3$也不是阿贝尔群，所以它不同构于$\mathbb{Z}/3 \times \mathbb{Z}/2$。引言中@fig:sdp-opening的左图显示的是$\mathbb{Z}/3 \times \mathbb{Z}/2$，右图显示的是$S_3$。下一节会找到一个适合$S_3$的乘积。

## 例子

::: example ex:sdp-internal (内直积)
1. @def:grp-klein-four的克莱因四元群$V_4 = \{e, a, b, c\}$是阿贝尔群，所以每个子群都正规。子群$\langle a \rangle$和$\langle b \rangle$只在$\{e\}$处相交，它们的乘积有$2 \cdot 2 = 4$个元素。所以$V_4 \cong \mathbb{Z}/2 \times \mathbb{Z}/2$。数对$\langle a \rangle$、$\langle c \rangle$也成立，可见因子并不由这个群唯一确定。
2. 在$\mathbb{Z}/6$中，子群$\{0, 2, 4\} \cong \mathbb{Z}/3$和$\{0, 3\} \cong \mathbb{Z}/2$只在$\{0\}$处相交，并且$3 \cdot 2 = 6$。这又是$\mathbb{Z}/6 \cong \mathbb{Z}/3 \times \mathbb{Z}/2$，与@thm:sdp-crt中一样。
3. 循环群$\mathbb{Z}/4$不是两个真子群的内直积。它唯一的2阶子群是$\{0, 2\}$，而两个2阶子群只能在$\{0\}$处相交。
4. 设$G$是阶为$mn$的阿贝尔群，且$\gcd(m, n) = 1$。令$H = \{g : g^m = e\}$，$K = \{g : g^n = e\}$。则$G$是$H$与$K$的内直积（@exr:sdp-coprime-split）。第八章从这一分解入手。
:::

## 六边形

正六边形的二面体群$D_6$有12个元素：旋转$e, r, \dots, r^5$和反射$s, rs, \dots, r^5 s$（@thm:grp-dihedral-elements）。我们在其中找出两个正规子群。

半转$r^3$与每个元素都可交换。它与旋转都可交换，并且与$s r^3 = r^{-3} s = r^3 s$可交换，依据@prop:grp-dihedral-relations中的规则$s r^k = r^{-k} s$，因为$r^6 = e$。所以$K = \{e, r^3\}$是2阶正规子群。

设 $H = \{e, r^2, r^4, s, r^2 s, r^4 s\}$。本与小金分别旋转 $120$ 和 $240$ 度，并进行三次关于 $H$ 的反射，可将三角形的三个顶点 $p_1, p_3, p_5$ 映射到自身。因此，$H$ 是该三角形的群 $D_3$，且 $D_3 \cong S_3$ 通过其在三个顶点上的作用来描述该群。子群 $H$ 在 $D_6$ 中的指数为 2，所以它由 @prop:hom-index-two 知是正规子群。最后 $r^3 \notin H$，故 $H \cap K = \{e\}$，且 $|H| \cdot |K| = 12$。

::: proposition prop:sdp-hexagon (六边形的群)
$D_6 \cong S_3 \times \mathbb{Z}/2$。因子$S_3$是三角形$p_1 p_3 p_5$的群，因子$\mathbb{Z}/2$由半转生成。
:::

证明就是上面的计数，用到了@thm:sdp-internal-direct。同样的论证适用于奇数的$D_n$，其中$n = 2m$、$m$为奇数（@exr:sdp-dihedral-product）。对$D_4$则不成立。$D_4$中的每个4阶子群都包含半转$r^2$，而唯一的2阶正规子群是$\{e, r^2\}$。事实上，$D_4$根本不是两个真子群的直积（@chk:sdp-internal）。

::: check chk:sdp-internal
1. 在$\mathbb{Z}/12$中，证明$\langle 4 \rangle$和$\langle 3 \rangle$构成一个内直积。它是哪一组循环群的乘积？
2. 将$U(8) = \{1, 3, 5, 7\}$表示为两个阶为2的子群的内部直积。
3. 说明：对任意4阶群$H$和2阶群$K$，$D_4$都不与$H \times K$同构。
:::
