---
title: 幂零群
---

在四元数群$Q_8$中，中心是$Z = \{1, -1\}$，每个交换子都在$Z$中（@sec:hom-abelianization）。所以链
$$ Q_8 \supseteq \{1, -1\} \supseteq \{1\} $$
的商都是阿贝尔群，这和可解群一样，但还有更多性质。每一层都是中心的：某一层中的元素与所有元素都可交换，至多相差下一层中的一个元素。把$x$在左边或右边乘以$i$，得到的结果至多相差一个符号，而这个符号属于$Z$。有这种链的群离阿贝尔群很近，@fig:solv-central-q8展示了$Q_8$的这种链。

::: figure fig:solv-central-q8 {fig=a3-solv-central-q8 width=0.85}
$Q_8$的中心列。内圆盘是中心$Z = \{1, -1\}$，它也是换位子群。外环包含六个元素$\pm i, \pm j, \pm k$。商群$Q_8/Z$是克莱因四元群，两层都是中心的。
:::

## 中心列

设$H$和$K$是$G$的子群，用$[H, K]$表示由交换子$[h, k]$生成的子群，其中$h \in H$，$k \in K$。由于$[h, k]^{-1} = [k, h]$，我们有$[H, K] = [K, H]$，并且$[G, G] = G'$。

::: definition def:solv-central-series (中心列)
群$G$的一个中心列，是由$G$的正规子群组成的一条链
$$ G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = \{e\} $$
且对每个$i$，都有$[G, G_i] \subseteq G_{i+1}$。
:::

这个条件说明$G_i/G_{i+1}$位于$G/G_{i+1}$的中心。事实上，对于$x \in G$和$y \in G_i$，陪集$xG_{i+1}$和$yG_{i+1}$可交换，当且仅当$[x, y] \in G_{i+1}$。特别地，每个商$G_i/G_{i+1}$都是阿贝尔群。

::: definition def:solv-nilpotent (幂零群)
如果一个群$G$有中心列，就称它是**幂零群**。
:::

阿贝尔群$G$是幂零群，其中心列为$G \supseteq \{e\}$。上面的链表明$Q_8$是幂零群。对$D_4$也同样成立：它的中心和它的换位子群都是$\{e, r^2\}$，且$D_4 \supseteq \{e, r^2\} \supseteq \{e\}$是中心列。

::: proposition prop:solv-nilpotent-solvable (幂零群是可解群)
每个幂零群都是可解群。
:::

::: proof
中心列由$G$的正规子群组成，所以每个$G_{i+1}$都是$G_i$的正规子群，因此它是一个次正规列。如上所述，它的商都是阿贝尔群。
:::

逆命题不成立。$S_3$的中心是$\{e\}$，所以$S_3$的中心列中，没有一层能从$\{e\}$开始：最后一个非平凡项$G_{n-1}$会满足$[G, G_{n-1}] = \{e\}$，从而位于中心。因此$S_3$是可解群，但不是幂零群。

## 下中心列和上中心列

与可解群的情况一样，有两条列可以帮你找到答案。一条从$G$向下，另一条从$\{e\}$向上。

::: definition def:solv-lower-central (下中心列)
设$G$是一个群。令$\gamma_1(G) = G$，$\gamma_{i+1}(G) = [G, \gamma_i(G)]$。链$\gamma_1(G) \supseteq \gamma_2(G) \supseteq \dots$称为$G$的**下中心列**。
:::

我们用$\gamma_i$表示$\gamma_i(G)$。所以$\gamma_2 = G'$。每个$\gamma_i$都是$G$的正规子群，证明与@lem:solv-derived-normal相同：自同构把$[x, y]$与$y \in \gamma_i$映到$[\varphi(x), \varphi(y)]$与$\varphi(y) \in \gamma_i$。如果$x \in G$且$y \in \gamma_i$，那么交换子$[x, y] = (xyx^{-1})y^{-1}$属于$\gamma_i$，所以这条链不断下降。

::: definition def:solv-upper-central (上中心列)
设$G$是一个群。令$Z_0 = \{e\}$，并设
$$ Z_{i+1} = \{ x \in G : [x, y] \in Z_i \text{ for all } y \in G \}. $$
链$Z_0 \subseteq Z_1 \subseteq Z_2 \subseteq \dots$称为$G$的**上中心列**。
:::

所以$Z_1 = Z(G)$就是中心。一般地，$Z_{i+1}/Z_i$是$G/Z_i$的中心，因为$xZ_i$与每个$yZ_i$可交换，当且仅当对所有$y$都有$[x, y] \in Z_i$。由对应定理（@thm:hom-correspondence），$Z_{i+1}$是$G$的正规子群。下中心列是下降到【e】最快的途径，上中心列是上升到改变整个群最快的途径。

::: proposition prop:solv-lower-upper (两条列与任意中心列)
设$G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = \{e\}$是中心列。那么$\gamma_{i+1} \subseteq G_i$，$G_{n-i} \subseteq Z_i$，其中$0 \leq i \leq n$。此外，对每个$c \geq 0$，$\gamma_{c+1} = \{e\}$当且仅当$Z_c = G$。
:::

::: proof
首先，$\gamma_1 = G = G_0$。如果$\gamma_{i+1} \subseteq G_i$，那么$\gamma_{i+2} = [G, \gamma_{i+1}] \subseteq [G, G_i] \subseteq G_{i+1}$。这就用归纳法证明了第一个包含关系。

接下来，$G_n = \{e\} = Z_0$。假设$G_{n-i} \subseteq Z_i$，并设$x \in G_{n-i-1}$。对每个$y \in G$，有$[x, y] \in [G_{n-i-1}, G] \subseteq G_{n-i} \subseteq Z_i$。所以$x \in Z_{i+1}$，因此$G_{n-i-1} \subseteq Z_{i+1}$。

设$\gamma_{c+1} = \{e\}$。链$\gamma_1 \supseteq \dots \supseteq \gamma_{c+1}$是中心列，取$n = c$，因为$[G, \gamma_i] = \gamma_{i+1}$。在第二个包含关系中取$i = c$，得到$G = \gamma_1 \subseteq Z_c$。反过来，设$Z_c = G$。链$G = Z_c \supseteq Z_{c-1} \supseteq \dots \supseteq Z_0 = \{e\}$是中心列，因为由$Z_{i+1}$的定义有$[G, Z_{i+1}] \subseteq Z_i$。在第一个包含关系中取$i = c$，得到$\gamma_{c+1} \subseteq Z_0 = \{e\}$。
:::

所以，一个群是幂零群，当且仅当它的下中心列到达$\{e\}$，也当且仅当它的上中心列到达$G$。两者走的步数相同。

::: definition def:solv-class (幂零类)
**nilpotency class** 是一个 nilpotent 群 $G$的最小 $c \geq 0$使得 $\gamma_{c+1} = \{e\}$，或者等价地为 $Z_c = G$。
:::

平凡群的类是0，非平凡阿贝尔群的类是1。群$Q_8$和$D_4$的类是2。两个级数可以长度相同，但每一项都不同。@fig:solv-upper-lower比较了两个阶为16的群。在$D_8$中，也就是正八边形的对称群，它们使用相同的子群。在$\mathbb{Z}/2 \times D_4$中，中心$Z_1 = \mathbb{Z}/2 \times \{e, r^2\}$的阶是4，而$\gamma_2 = \{0\} \times \{e, r^2\}$的阶是2。

::: figure fig:solv-upper-lower {fig=a3-solv-upper-lower width=0.9}
两个阶为16的群的下中央列$\gamma_i$和上中央列$Z_i$中各群的阶。左图$D_8$：两条列都经过阶为16、4、2、1的相同子群。右图$\mathbb{Z}/2 \times D_4$：两条列长度都为2，但$\gamma_2$的阶为2，$Z_1$的阶为4。
:::

## 海森堡群

设$p$为素数。模$p$的海森堡群是由这些矩阵组成的群$H_p$，
$$ \begin{pmatrix} 1 & a & b \\ 0 & 1 & c \\ 0 & 0 & 1 \end{pmatrix}, \qquad a, b, c \in \mathbb{Z}/p, $$
在矩阵乘法下。用$(a, b, c)$表示这个矩阵。将两个这样的矩阵相乘，得到
$$ (a, b, c)(a', b', c') = (a + a', \; b + b' + ac', \; c + c'). $$ {#eq:solv-heisenberg}
所以$H_p$有$p^3$个元素。$x = (a, b, c)$和$y = (a', b', c')$的两个乘积$xy$和$yx$只在中间一项上相差$ac' - a'c$。元素$(0, b, 0)$与所有元素都可交换，乘以它们会使中间一项增加。因此
$$ [x, y] = (0, \; ac' - a'c, \; 0). $$
中心是$Z = \{(0, b, 0)\}$：满足$a \neq 0$的元素$(a, b, c)$不与$(0, 0, 1)$可交换，满足$c \neq 0$的元素不与$(1, 0, 0)$可交换。每个交换子都在$Z$中，且$[(1, 0, 0), (0, 0, 1)] = (0, 1, 0)$生成$Z$。所以$\gamma_2 = Z$，且$\gamma_3 = [H_p, Z] = \{e\}$。海森堡群对每个素数$p$都是类2的群。@fig:solv-heisenberg将$H_3$一层层画在它的中心之上。

::: figure fig:solv-heisenberg {fig=a3-solv-heisenberg width=0.85}
阶为27的海森堡群$H_3$。$3 \times 3$网格的格子$(a, c)$包含满足$b = 0, 1, 2$的三个元素$(a, b, c)$，它们构成中心的一个陪集。阴影格子是中心$Z = H_3'$，网格本身是商群$H_3/Z \cong (\mathbb{Z}/3)^2$。
:::

## 二面体群与 p-群

在$D_n$中，由$srs^{-1} = r^{-1}$，两种计算得到与旋转的交换子：
$$ [r^j, s] = r^j \, s r^{-j} s^{-1} = r^{2j}, \qquad [r^j s, r^t] = r^j s r^t s^{-1} r^{-j} r^{-t} = r^{-2t}, $$
而旋转彼此可交换。两个反射给出$[r^j s, r^t s] = (r^{j-t})^2 = r^{2(j-t)}$，因为$r^j s \, r^t s = r^{j-t}$，且每个反射都是自己的逆元。所以$\gamma_2 = \langle r^2 \rangle$，并由归纳法得$\gamma_{i+1} = \langle r^{2^i} \rangle$对$i \geq 1$成立：$G$中元素与$r^{2^{i-1}}$的幂的交换子是$r^{2^i}$的幂。

::: example ex:solv-dihedral (幂零二面体群)
设$n = 2^k$。于是$\gamma_{k+1} = \langle r^{2^k} \rangle = \{e\}$和$\gamma_k = \langle r^{2^{k-1}} \rangle \neq \{e\}$，所以$D_{2^k}$是类为$k$的幂零群。对$D_8$，这给出@fig:solv-upper-lower的阶$16, 4, 2, 1$。

现在设$n = 2^a m$，其中$m > 1$为奇数。在阶为$n$的循环群$\langle r \rangle$中，子群$\langle r^{2^i} \rangle$的阶为$n / \gcd(n, 2^i)$，至少为$m$。所以对所有的$i$，都有$\gamma_i \neq \{e\}$，因此$D_n$不是幂零群。$D_6$的下中央列是$D_6 \supseteq \langle r^2 \rangle$，其阶依次为$12, 3$，之后保持在阶3。所以$D_n$是幂零群当且仅当$n$是2的幂。
:::

群$D_{2^k}$都是2-群。每个素数幂阶的群都是幂零群，这可以用关于中心的简短论证证明。

::: proposition prop:solv-p-group-nilpotent (p-群是幂零群)
每一个有限$p$-群都是幂零的。
:::

::: proof
设$G$是一个阶为$p^n$的群。假设$Z_i \neq G$。则$G/Z_i$是一个含多个元素的$p$-群，因此其中心$Z_{i+1}/Z_i$非平凡（@prop:act-p-group-center），且$Z_{i+1} \supsetneq Z_i$。上中心列严格增长，直至达到$G$，而$G$是有限的，所以$Z_c = G$对某个$c$成立。
:::

这个证明也给出了类的界。设$|G| = p^n$且$n \geq 2$，并设$G$的类为$c \geq 2$。商群$G/Z_{c-1}$是$G/Z_{c-2}$对其中心的商群。如果它是循环群，那么$G/Z_{c-2}$就是阿贝尔群（@exr:hom-center-cyclic-quotient），而$Z_{c-1}$就会是$G$的全部。所以$G/Z_{c-1}$的阶至少为$p^2$，而它下面的$c - 1$步中，每一步的指数都至少为$p$。因此$c \leq n - 1$。

::: check chk:solv-nilpotent
1. 求$D_4$的下中央列和上中央列。
2. 对$S_4$求$\gamma_2$和$\gamma_3$。$S_4$是幂零群吗？
3. $D_{16}$的对称群是什么？
:::
