---
title: 练习
---

::: exercise exr:sdp-orders {level=1}
1. 求$(1, 1)$、$(2, 3)$和$(3, 2)$在$\mathbb{Z}/4 \times \mathbb{Z}/6$中的阶。元素的最大阶是多少？
2. $\mathbb{Z}/2 \times \mathbb{Z}/4$是循环群吗？$\mathbb{Z}/4 \times \mathbb{Z}/9$是循环群吗？
3. 在$S_3 \times \mathbb{Z}/2$中找出一个阶为6的元素。
:::

::: exercise exr:sdp-recognise {level=1}
判断$G$是否是$H$与$K$的内部直积。如果不是，请说明@def:sdp-internal-direct中的哪个条件不成立。

1. $G = \mathbb{Z}/10$, $H = \langle 2 \rangle$, $K = \langle 5 \rangle$.
2. $G = \mathbb{Z}/8$, $H = \langle 2 \rangle$, $K = \langle 4 \rangle$.
3. $G = S_3$, $H = A_3$, $K = \langle (1\ 2) \rangle$.
4. $G = V_4$是关于$\{1, 2, 3, 4\}$、 $H = \langle (1\ 2)(3\ 4) \rangle$、 $K = \langle (1\ 3)(2\ 4) \rangle$的置换群。
:::

::: exercise exr:sdp-small-semidirect {level=1}
在$U(5)$中，单位元$2$的阶为 4，因此$\varphi_h = \mu_{2^h}$是$\mathbb{Z}/4$在$\mathbb{Z}/5$上的作用。在$G = \mathbb{Z}/5 \rtimes_\varphi \mathbb{Z}/4$中：

1. 计算 $(1, 1)(2, 1)$ 和 $(2, 1)(1, 1)$；
2. 求$(0, 1)$和$(1, 1)$的阶。
3. 求$(1, 1)$的逆。
:::

::: exercise exr:sdp-split-or-not {level=1}
判断该扩张是否分裂；若分裂，给出一个补群。

1. $\mathbb{Z}/6$关于$\langle 2 \rangle$的商群。
2. $\mathbb{Z}/4 \times \mathbb{Z}/2$关于$\langle (1, 0) \rangle$的商群。
3. $\mathbb{Z}/4 \times \mathbb{Z}/2$关于$\langle (2, 0) \rangle$的商群。
4. $\mathbb{Z}/8$关于$\langle 4 \rangle$的商群。
:::

::: exercise exr:sdp-units-16 {level=2}
1. 证明$U(16) = \langle -1 \rangle \times \langle 5 \rangle$是内直积，因此$U(16) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$。
2. 利用@cor:sdp-units-crt证明$U(20) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$也成立。
3. 是否有$U(16) \cong U(15)$？
:::

::: exercise exr:sdp-dihedral-product {level=2}
设$n = 2m$，其中$m \geq 3$为奇数。在$D_n$中，令$H = \langle r^2, s \rangle$，$K = \{e, r^m\}$。

1. 证明$H$的阶为$2m$，且同构于$D_m$。
2. 证明$H$和$K$都是正规子群，且$H \cap K = \{e\}$。
3. 由此得出$D_n \cong D_m \times \mathbb{Z}/2$。当$m$为偶数时，该论证为何失效？
:::

::: exercise exr:sdp-compute {level=2 compute=true}
使用包`products`构造$G = \mathbb{Z}/3 \rtimes \mathbb{Z}/4$，其中$\mathbb{Z}/4$的生成元按$x \mapsto -x$作用于$\mathbb{Z}/3$。该作用是`Power(3, 4, 2)`。

1. 求$G$中每种阶的元素个数，以及中心的阶。
2. 利用这些计数结果说明 $G$ 不同构于 $\mathbb{Z}/12$、$\mathbb{Z}/6 \times \mathbb{Z}/2$、$D_6$ 或 $A_4$。
3. 手动证明$(0, 1)$的阶为4，且$(0, 2)$是中心元素。
:::

::: exercise exr:sdp-aut-v4 {level=2}
1. 证明：每个$V_4 = \{e, a, b, c\}$的自同构都置换$a$、$b$和$c$，且$a$、$b$和$c$的每个置换都给出一个自同构。由此得出$\operatorname{Aut}(V_4) \cong S_3$。
2. 使用@chk:sdp-extensions证明$S_4 \cong V_4 \rtimes_\varphi S_3$，其中$\varphi$是这个同构。
:::

::: exercise exr:sdp-wreath-action {level=2}
设$G$作用于集合$X$，并设$H \leq S_n$。对$(g, \sigma) \in G \wr H$和$X$的第$i$个副本中的点$x$，令
$$ (g, \sigma) \cdot (i, x) = (\sigma(i), \ g_{\sigma(i)} \cdot x) . $$
1. 证明这是$G \wr H$在集合$\{1, \dots, n\} \times X$上的作用。
2. 证明：当$G$在$X$上的作用为忠实时，该作用也是忠实的。
3. 由此得出$\mathbb{Z}/2 \wr S_n$嵌入$S_{2n}$，并与测试`TestHyperoctahedral`比较。
:::

::: exercise exr:sdp-normal-sylow {level=2}
设$P$是有限群$G$的一个正规Sylow$p$-子群，且满足$[G : P] = q^b$，其中$q \neq p$为素数。证明$G$的每一个Sylow$q$-子群都是$P$的一个补子群。将此结论应用于阶为$p^a q$的群，其中Sylow$p$-子群是正规的。
:::

::: exercise exr:sdp-cube-rotations {level=2}
设$R$是$B_3$中行列式为 1 的矩阵构成的子群，即立方体的旋转。

1. 证明$-I$在$B_3$的中心中，且$\det(-I) = -1$。
2. 证明$B_3$是$R$与$\{I, -I\}$的内直积。
3. 立方体的旋转群同构于$S_4$。因此可得$B_3 \cong S_4 \times \mathbb{Z}/2$。
:::

::: exercise exr:sdp-rubik-positions {level=2}
利用@sec:sdp-wreath中的结果$G = K$，判断从解状态的魔方能到达哪些位置。每种情况中，未特别命名的立方体均处于其初始位置且未旋转。

1. 一个角被$1$扭曲，另一个角被$2$扭曲。
2. 所有十二条边都被翻转了。
3. 两个角互换。
4. 两个角互换，两个边互换。
:::

::: exercise exr:sdp-coprime-split {level=3}
设$G$是阶为$mn$的阿贝尔群，具有$\gcd(m, n) = 1$。设$H = \{g \in G : g^m = e\}$和$K = \{g \in G : g^n = e\}$。

1. 证明$H$和$K$是子群，并且证明$H \cap K = \{e\}$。
2. 写出$1 = um + vn$，使用整数$u$和$v$。证明$g = g^{um} g^{vn}$利用$g^{um} \in K$和$g^{vn} \in H$，所以$G = HK$。
3. 利用柯西定理证明$|H| = m$和$|K| = n$。
:::

::: exercise exr:sdp-projection {level=3}
设 $G = N \rtimes_\varphi H$。证明下列条件等价。

1. 作用$\varphi$是平凡的：对每个$h$，$\varphi_h$都是恒等映射。
2. 子群$\{(e, h) : h \in H\}$在$G$中是正规的。
3. 映射$(n, h) \mapsto n$是从$G$到$N$的同态。

由此得出：$G$是其关于$N$的副本和$H$的副本的内直积，当且仅当$\varphi$是平凡的。
:::

::: exercise exr:sdp-eight-by-two {level=3}
对于$a \in U(8)$，令$G_a = \mathbb{Z}/8 \rtimes \mathbb{Z}/2$满足$(n, h)(n', h') = (n + a^h n', h + h')$。

1. 证明$(n, 1)^2 = ((1 + a) n, 0)$。
2. 对$a = 1, 3, 5, 7$，计算$G_a$中阶为 2 的元素个数。
3. 对$a = 1, 3, 5, 7$，求$G_a$的中心。
4. 由此得出这四个群两两不同构。
:::

::: exercise exr:sdp-many-factors {level=3}
设$H_1, \dots, H_k$是$G$的正规子群，满足$G = H_1 H_2 \cdots H_k$，并假设对每个$i$，
$$ H_i \cap H_1 \cdots H_{i-1} H_{i+1} \cdots H_k = \{e\} . $$
证明$(h_1, \dots, h_k) \mapsto h_1 h_2 \cdots h_k$是从$H_1 \times \dots \times H_k$到$G$的同构。在$V_4$中用例子说明：仅有$H_i \cap H_j = \{e\}$，对一切$i \neq j$，是不够的。
:::

::: exercise exr:sdp-sylow-symmetric {level=3}
在$S_9$中，令$a = (1\ 2\ 3)$，$b = (4\ 5\ 6)$，$c = (7\ 8\ 9)$和$d = (1\ 4\ 7)(2\ 5\ 8)(3\ 6\ 9)$，并令$P = \langle a, b, c, d \rangle$。

1. 证明$d a d^{-1} = b$和$d b d^{-1} = c$，以及$P \cong \mathbb{Z}/3 \wr \mathbb{Z}/3$。
2. 证明 $|P| = 81$，且 $P$ 是 $S_9$ 的一个 Sylow 3-子群。
3. 证明$ad$是一个 9-轮换。
4. 证明$P$的中心是$\langle abc \rangle$，其阶为3。
:::

::: exercise exr:sdp-order-eight {level=3}
设$G$是一个阶为8的群。证明$G$与$\mathbb{Z}/8$、$\mathbb{Z}/4 \times \mathbb{Z}/2$、$(\mathbb{Z}/2)^3$、$D_4$或$Q_8$之一同构，如下所示。

1. 如果$G$有一个阶为 8 的元素，则它是循环群。如果除$e$以外的每个元素的阶都为 2，证明$G$是阿贝尔群，且$G \cong (\mathbb{Z}/2)^3$。
2. 否则，设$a$的阶为 4，并设$b \notin \langle a \rangle$。证明$b a b^{-1} \in \{a, a^{-1}\}$，且$b^2 \in \{e, a^2\}$。
3. 在四种情形中分别确定$G$。在$b a b^{-1} = a$且$b^2 = a^2$的情形中，用$ab$替换$b$。
:::

::: exercise exr:sdp-schur-zassenhaus-abelian {level=4 source=rotman1995}
证明当$N$是阿贝尔群时的 Schur–Zassenhaus 定理。设$|N| = m$，$[G : N] = k$，且$\gcd(m, k) = 1$。横截集是一个集合$S$，它在$N$的每个陪集$Q$中恰好含有一个元素$s_Q$。对横截集$S$和$T$，令$d(S, T) = \prod_Q s_Q t_Q^{-1}$，这是$N$中的乘积。

1. 证明$d(S, T) \, d(T, U) = d(S, U)$，且对$n \in N$，$d(nS, S) = n^k$。
2. 当$d(S, T) = e$时，称$S$和$T$等价。利用$d(gS, gT) = g \, d(S, T) \, g^{-1}$证明$G$通过左乘作用在这些等价类上。
3. 利用$\gcd(m, k) = 1$证明$N$在这些等价类上的作用是自由且传递的。
4. 证明一个等价类的稳定化子是$N$的补群。
:::

::: exercise exr:sdp-order-twelve {level=4 source=dummitfoote2004}
证明阶为 12 的群在同构意义下恰有五个。

1. 如果 Sylow 3-子群是正规的，利用@ex:sdp-order-12证明在那里找到的四个群互不相同。
2. 如果它不正规，证明有四个 Sylow 3-子群，它们之外的元素构成一个正规的 Sylow 2-子群$V$，且$G \cong V \rtimes \mathbb{Z}/3$，其中作用不是平凡的，并且$V \cong V_4$。
3. 证明所有$\mathbb{Z}/3$在$V_4$上的非平凡作用都给出同构的群，且$A_4$是其中之一。
:::

::: exercise exr:sdp-sylow-iterated {level=4 source=kaloujnine1948}
设$p$是素数。令$P_1 = \langle (1\ 2\ \cdots\ p) \rangle \leq S_p$，并如@exr:sdp-wreath-action所述，让$P_k = P_{k-1} \wr \mathbb{Z}/p$作用于$p$个由$p^{k-1}$个点组成的块。

1. 证明$|P_k| = p^{1 + p + \dots + p^{k-1}}$。
2. 证明整除$(p^k)!$的$p$的最大幂为$p^{1 + p + \dots + p^{k-1}}$，并由此得出$P_k$是$S_{p^k}$的一个 Sylow $p$-子群。
3. 将$n = a_0 + a_1 p + \dots + a_r p^r$写成$p$进制。证明：对每个$i$，在互不相交的点集上取$a_i$个$P_i$的副本，其乘积是$S_n$的一个 Sylow $p$-子群。这里$P_0$是单点上的平凡群。
:::
