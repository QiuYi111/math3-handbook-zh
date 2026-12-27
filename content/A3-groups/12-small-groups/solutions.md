---
title: 答案与解法
---

## 自我检测

::: answer chk:cls-tools
1. 在$\mathbb{Z}/6$中，$0$的阶为1，$3$的阶为2，$2$和$4$的阶为3，$1$和$5$的阶为6。其类型是$1{:}1 \ 2{:}1 \ 3{:}2 \ 6{:}2$。在$S_3$中，三个对换的阶为2，两个3循环的阶为3，因此其类型是$1{:}1 \ 2{:}3 \ 3{:}2$。
2. 除$0$外，其他元素的阶都是2，因此类型是$1{:}1 \ 2{:}7$。
3. 对于$8 = 2^3$有$p(3) = 3$个群：$\mathbb{Z}/8$、$\mathbb{Z}/4 \times \mathbb{Z}/2$和$(\mathbb{Z}/2)^3$。对于$12 = 2^2 \cdot 3$有$p(2) \cdot p(1) = 2$个群：$\mathbb{Z}/4 \times \mathbb{Z}/3 \cong \mathbb{Z}/12$和$\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/3 \cong \mathbb{Z}/2 \times \mathbb{Z}/6$。
:::

::: answer chk:cls-prime-squares
1. 在$\mathbb{Z}/25$中，四个倍元$5, 10, 15, 20$的阶为5，其余20个元素（除$0$外）的阶为25。其谱为$1{:}1 \ 5{:}4 \ 25{:}20$。在$\mathbb{Z}/5 \times \mathbb{Z}/5$中，除$0$外的所有元素的阶均为5，因此其谱为$1{:}1 \ 5{:}24$。
2. $U(10) = \{1, 3, 7, 9\}$，且$3^2 = 9$，$3^4 = 81 = 1$，所以$3$的阶为4，并且$U(10) \cong \mathbb{Z}/4$。在$U(12) = \{1, 5, 7, 11\}$中，平方$25$、$49$和$121$都等于$1$，所以$U(12) \cong \mathbb{Z}/2 \times \mathbb{Z}/2$。
3. 阶为$p$的元素有$p^2 - 1$个，每个阶为$p$的子群都包含其中$p - 1$个。两个不同的阶为$p$的子群只交于单位元$0$。所以这样的子群共有$(p^2 - 1)/(p - 1) = p + 1$个。
:::

::: answer chk:cls-pq
1. $21 = 3 \cdot 7$中$3 \mid 6$，$39 = 3 \cdot 13$中$3 \mid 12$，$55 = 5 \cdot 11$中$5 \mid 10$，所以这些阶都有一个非阿贝尔群。对于$15$、$33$和$35$，有$3 \nmid 4$、$3 \nmid 10$和$5 \nmid 6$，因此这些阶的群都是循环群。
2. $s r s^{-1} = r^{-1} = r^4$，所以 $k = -1$，或 $k = 4$。
3. $U(11)$是阶为10的循环群。阶为2的元素是$10 = -1$。阶为5的元素是$3, 4, 5, 9$：例如$3^5 = 243 = 22 \cdot 11 + 1$。
:::

::: answer chk:cls-order-eight
1. 单位元的阶为1，半转和四个反射的阶为2，旋转$90^\circ$和$270^\circ$的四分之一转的阶为4。类型是$1{:}1 \ 2{:}5 \ 4{:}2$。
2. $(i j)^2 = k^2 = -1$. $i j i^{-1} = k (-i) = -k i = -j$. $k j = -i$.
3. $U(24) = \{1, 5, 7, 11, 13, 17, 19, 23\}$。每个元素的平方模24都等于$1$：$25 = 24 + 1$，$49 = 2 \cdot 24 + 1$，$121 = 5 \cdot 24 + 1$，$169 = 7 \cdot 24 + 1$，$289 = 12 \cdot 24 + 1$，$361 = 15 \cdot 24 + 1$和$529 = 22 \cdot 24 + 1$。所以类型是$1{:}1 \ 2{:}7$，并且$U(24) \cong (\mathbb{Z}/2)^3$。
:::

::: answer chk:cls-order-twelve
1. 旋转$r$转过$60^\circ$，它的阶为6。各旋转的阶为$1, 6, 3, 2, 3, 6$，六个反射的阶都是2。所以没有元素的阶为4。
2. $(b y)^2 = b (y b y^{-1}) y^2 = b b^{-1} y^2 = y^2$。因为$y^2$的阶为2，所以$b y$的阶为4。
3. 在$\mathbb{Z}/12$和$\mathbb{Z}/2 \times \mathbb{Z}/6$中，每个子群都是正规子群。在$A_4$中，西罗2-子群是正规的，正如@sec:cls-order-twelve所示。在$D_6$中，有三个西罗2-子群$\{e, r^3, s r^i, s r^{i+3}\}$，其中$i = 0, 1, 2$。在$\mathrm{Dic}_3$中，$b y b^{-1} = b^2 y$不在$\langle y \rangle$中。所以答案是$\mathbb{Z}/12$、$\mathbb{Z}/2 \times \mathbb{Z}/6$和$A_4$。
:::

::: answer chk:cls-table
1. $D_5$，类型为$1{:}1 \ 2{:}5 \ 5{:}4$。
2. 在阶为12的群中，只有$\mathbb{Z}/12$和$\mathrm{Dic}_3$有一个阶为2的元素，只有$\mathbb{Z}/12$有一个阶为12的元素。因此该群是$\mathrm{Dic}_3$。
3. $D_3$，$D_5$，$D_7$和$A_4$。
:::

::: answer chk:cls-beyond
1. 对于$32 = 2^5$有$p(5) = 7$个阿贝尔群。对于$24 = 2^3 \cdot 3$有$p(3) \cdot p(1) = 3$个。
2. $y x y^{-1} = x^{-1}$，以及 $x^{-1} \neq x$，因为 $x$的阶为4。所以 $y x \neq x y$。
3. 由二项式定理，$(1 + p)^k = 1 + k p + \binom{k}{2} p^2 + \dots \equiv 1 + k p \pmod{p^2}$。它模$p^2$等于$1$，当且仅当$p \mid k$，所以$1 + p$的阶为$p$。
:::

## 练习题

::: solution exr:cls-name-units
1. 在$U(7)$中，$6$的阶为2，$2$和$4$的阶为3，$3$和$5$的阶为6。在$U(9) = \{1, 2, 4, 5, 7, 8\}$中，$8$的阶为2，$4$和$7$的阶为3，$2$和$5$的阶为6。两者的类型都是$1{:}1 \ 2{:}1 \ 3{:}2 \ 6{:}2$，所以它们都是$\mathbb{Z}/6$。
2. 在$U(15)$中，元素$4, 11, 14$的阶为2，$2, 7, 8, 13$的阶为4。在$U(16)$中，元素$7, 9, 15$的阶为2，$3, 5, 11, 13$的阶为4。两者的类型都是$1{:}1 \ 2{:}3 \ 4{:}4$，所以它们都是$\mathbb{Z}/4 \times \mathbb{Z}/2$。
:::

::: solution exr:cls-name-shapes
1. 这些旋转是恒等变换和绕三条轴（过相对面的中心）的半转。半转的阶为2，所以该群是$\mathbb{Z}/2 \times \mathbb{Z}/2$。
2. 设$r = (1\ 2\ 3\ 4)$，$s = (1\ 3)$。则$s r s^{-1} = (3\ 2\ 1\ 4) = r^{-1}$，且$s \notin \langle r \rangle$。因此该群是$\{r^i s^j\}$，阶为8，并且不是阿贝尔群。它有阶为2的元素$s$和$r^2$，所以它不是$Q_8$，而是$D_4$，这一点由@thm:cls-order-eight可知。
3. 可逆矩阵的第一列是除$0$外的3个向量之一，第二列是第一列张开空间之外的2个向量之一。所以该群有6个元素。矩阵$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$和$\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$不交换，所以由@prop:cls-2p可知，该群是$D_3 \cong S_3$。
:::

::: solution exr:cls-profiles-ten
$D_5$的类型是$1{:}1 \ 2{:}5 \ 5{:}4$，$\mathbb{Z}/10$的类型是$1{:}1 \ 2{:}1 \ 5{:}4 \ 10{:}4$。在$\mathbb{Z}/2 \times \mathbb{Z}/5$中，$(a, b)$的阶是$a$和$b$的阶的最小公倍数。所以$(1, 0)$的阶为2，四个满足$b \neq 0$的$(0, b)$的阶为5，四个满足$b \neq 0$的$(1, b)$的阶为10。它的类型与$\mathbb{Z}/10$相同，且$(1, 1)$生成该群，所以$\mathbb{Z}/2 \times \mathbb{Z}/5 \cong \mathbb{Z}/10$。
:::

::: solution exr:cls-count-orders
由@prop:cls-2p，阶为22和26的群各有2个，分别是$\mathbb{Z}/2p$和$D_p$。由@prop:cls-p-squared，阶为25的群有2个，分别是$\mathbb{Z}/25$和$\mathbb{Z}/5 \times \mathbb{Z}/5$。由@thm:cls-pq的第1部分，因为$3 \nmid 10$且$5 \nmid 6$，阶为33和35的群各只有1个。由第2部分，因为$3 \mid 12$，阶为39的群有2个。
:::

::: solution exr:cls-order-nine
除$e$外，每个元素的阶都是3，所以$H = \langle a \rangle$的阶为3，指数为3。素数3是整除9的最小素数，因此由@cor:act-smallest-prime-index知，$H$是正规子群。对于$b \in G$，映射$c_b(h) = b h b^{-1}$是$H$的自同构。因为$b^3 = e$，我们得到$c_b^3 = c_{b^3} = \mathrm{id}$，所以$c_b$的阶整除3。$H \cong \mathbb{Z}/3$的自同构把生成元映为生成元，因此$\operatorname{Aut}(H)$有两个元素$x \mapsto x$和$x \mapsto -x$（@prop:hom-aut-cyclic）。$c_b$的阶同时整除2和3，所以$c_b$是恒等映射，从而$b a = a b$。由于$a$和$b$是任意的，$G$是阿贝尔群。
:::

::: solution exr:cls-order-21
在$G$中，乘法是$(a, i)(c, j) = (a + 2^i c, \ i + j)$。

1. $2^3 = 8 = 1$在$U(7)$和$2 \neq 1$中，所以$2$的阶为3，且$j \mapsto (x \mapsto 2^j x)$是从$\mathbb{Z}/3$到$\operatorname{Aut}(\mathbb{Z}/7)$的同态。$G$不是阿贝尔群，因为$(0, 1)(1, 0) = (2, 1)$和$(1, 0)(0, 1) = (1, 1)$。
2. 设 $k = 2^j$。则 $(a, j)^3 = ((1 + k + k^2) a, \ 3j) = ((1 + k + k^2) a, 0)$。若 $j \neq 0$，则 $k \neq 1$ 和 $(k - 1)(1 + k + k^2) = k^3 - 1 = 0$ 在 $\mathbb{Z}/7$ 中，所以 $1 + k + k^2 = 0$，且 $(a, j)$ 的阶为 3。六个元素 $(a, 0)$ 满足 $a \neq 0$，其阶为 7。轮廓为 $1{:}1 \ 3{:}14 \ 7{:}6$。
3. 在$G'$中，乘积为$(a, i)(c, j) = (a + 4^i c, \ i + j)$。设$f(a, j) = (a, 2j)$。则$f(a, i) f(c, j) = (a + 2^{2i} c, \ 2i + 2j) = f(a + 4^i c, \ i + j)$，所以$f$是同态。它是双射，因为$2$对模3可逆。因此$G' \cong G$。
:::

::: solution exr:cls-tell-twelve
$D_6$有7个阶为2的元素（半转和六个反射），2个阶为3的元素，以及中心$\{e, r^3\}$。$A_4$有3个阶为2的元素，8个阶为3的元素，以及中心$\{e\}$。$\mathrm{Dic}_3$有1个阶为2的元素，2个阶为3的元素，以及中心$\{e, y^2\}$。阶为2的元素个数可区分这三个群。阶为3的元素个数和中心仅能将$A_4$与其他两个区分开。
:::

::: solution exr:cls-two-p
阶为2的元素生成一个阶为2的子群，这是一个Sylow 2-子群，且每个这样的子群中恰好包含一个阶为2的元素。因此，阶为2的元素个数是$n_2$。由@thm:syl-third知，$n_2$整除$p$，所以$n_2 = 1$或$n_2 = p$。

设$t$是唯一的2阶元素。对每个$g$，元素$g t g^{-1}$的阶为2，所以它是$t$，并且$t$在中心里。由@thm:act-cauchy存在一个阶为$p$的元素$r$。于是$(r t)^j = r^j t^j$，而它仅当$p \mid j$且$2 \mid j$时才等于$e$。所以$r t$的阶为$2p$，且$G$是循环群。
:::

::: solution exr:cls-matrices
1. $A$是$90^\circ$的转动，$B$是关于第一轴的反射。$B A B^{-1} = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} = A^{-1}$，因此该群是$\{A^i B^j\}$，共有8个元素，即正方形的对称操作。它是$D_4$，其轮廓为$1{:}1 \ 2{:}5 \ 4{:}2$：$A^2$、$B$、$AB$、$A^2 B$和$A^3 B$的阶为2，而$A$和$A^3$的阶为4。
2. $I^2 = J^2 = -1$，$I J = \begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix}$与$(I J)^2 = -1$，以及$J I J^{-1} = I^{-1}$。因此该群是$\{\pm 1, \pm I, \pm J, \pm I J\}$，包含一个阶为2的元素$-1$和六个阶为4的元素。其谱型为$1{:}1 \ 2{:}1 \ 4{:}6$，该群是$Q_8$。
:::

::: solution exr:cls-compute
循环遍历`All()`会输出28行。每个轮廓、中心及子群数量均与表格一致，例如`Dic_3`对应`1:1 2:1 3:2 4:6 6:2`，中心为2，有8个子群。该包的测试`TestPairwise`在相同阶的配对上运行`Isomorphism`，并发现无同构关系。在第3部分中，将$U(21)$的12个元素列出为$0, \dots, 11$，并通过模21乘法填写表格。`Isomorphism`发现映射到$\mathbb{Z}/2 \times \mathbb{Z}/6$，但无法映射到$\mathbb{Z}/12$。这与$U(21) \cong U(3) \times U(7) \cong \mathbb{Z}/2 \times \mathbb{Z}/6$以及轮廓$1{:}1 \ 2{:}3 \ 3{:}2 \ 6{:}6$相符。
:::

::: solution exr:cls-pq-choice
$U(q)$是阶为$q - 1$的循环群，由@prop:fab-field-cyclic可知，它恰好有一个阶为$p$的子群（@thm:cos-cyclic-subgroups）。该子群是$\langle b \rangle$，且包含$c$，所以$c = b^j$与$1 \leq j < p$。设$G_b$和$G_c$为两个群。定义$f : G_c \to G_b$由$f(a, s) = (a, j s)$给出。在$G_c$中，$(a, s)(a', t) = (a + c^s a', \ s + t)$。然后
$$ f(a, s) f(a', t) = (a + b^{j s} a', \ j s + j t) = (a + c^s a', \ j (s + t)) = f((a, s)(a', t)) . $$
所以$f$是一个同态，且是双射，因为$j$在模$p$下可逆。
:::

::: solution exr:cls-abelian-p-cubed
在$\mathbb{Z}/p^3$中，$p x = 0$的解是$p$的$p^2$倍数。在$\mathbb{Z}/p^2 \times \mathbb{Z}/p$中，它们是成对的$(u, v)$，其中$u$是$p$的倍数，共得到$p \cdot p = p^2$个元素。在$(\mathbb{Z}/p)^3$中，每个元素都是解，因此共有$p^3$个。一个同构将$p x = 0$的解映射到解，所以这三个群两两不相等。由@thm:fab-structure可知，阶为$p^3$的阿贝尔群是若干阶为素数幂的循环群的乘积。这些群的阶是$p$的幂，其乘积为$p^3$，因此指数构成其中一个划分$3$、$2 + 1$或$1 + 1 + 1$，从而得到这三个群。
:::

::: solution exr:cls-dic3-order
关系$x a x^{-1} = a^{-1}$得出$x a^m = a^{-m} x$，因此可以将每个$x$移到一个词中每个$a$的右边。也$x^4 = a^6 = e$，所以$x^{-1} = x^3$，且$x^2 = a^3$将$x$的每一项幂化为$a^{3m} x^n$并带有$n \leq 1$。然后$a^6 = e$将$a$的幂化简。因此每个元素都与$a^m x^n$和$0 \leq m < 6$、$n \leq 1$相关，并且$|G| \leq 12$。由@sec:cls-order-twelve可知，冯·迪克定理给出从$G$到$\mathrm{Dic}_3$的同态，具有$a \mapsto b y^2$和$x \mapsto y$。其像包含$y$和$b = (b y^2) y^{-2}$，因此是满射，且$|G| \geq 12$。所以$|G| = 12$，该同态是同构。
:::

::: solution exr:cls-twelve-no-six
1. 每个四阶Sylow 3-子群包含两个阶为3的元素，其中两个这样的子群仅在$e$处相交。因此，这些子群中共有8个阶为3的元素，且每一个阶为3的元素都生成一个Sylow 3-子群。
2. 一个Sylow 2-子群有4个元素，其中没有元素的阶为3。因此，它由所有阶不为3的元素组成。每个Sylow 2-子群都是这个集合，所以$n_2 = 1$，且它是正规的。
3. 设$g$的阶为6，$P = \langle g^2 \rangle$的阶为3。元素$g$与$g^2$可交换，因此$\langle g \rangle \subseteq N_G(P)$，且$|N_G(P)| \geq 6$。但$|N_G(P)| = 12 / n_3 = 3$由@thm:syl-third得出。这是一矛盾。
:::

::: solution exr:cls-abelianization
对于阿贝尔群 $\mathbb{Z}/12$ 和 $\mathbb{Z}/2 \times \mathbb{Z}/6$，$G' = \{e\}$ 和 $G/G' = G$。

对于$A_4$，商群由$V = \{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$的阶为3，因此是阿贝尔群，且$A_4' \subseteq V$由@prop:hom-abelianization得出。$A_4'$是正规子群且不是$\{e\}$。由$(1\ 2\ 3)$进行共轭会将$V$中三个阶为2的元素循环置换，因此阶为2的子群都不是正规子群。所以$A_4' = V$和$A_4 / A_4' \cong \mathbb{Z}/3$。

对于$D_6$，$s r s^{-1} r^{-1} = r^{-2}$，所以$\langle r^2 \rangle \subseteq D_6'$。在$D_6 / \langle r^2 \rangle$中，$r$和$s$的像的阶为2且互相交换，因为$s r s^{-1} = r^{-1} = r \cdot r^{-2}$。所以商群是阿贝尔群，$D_6' = \langle r^2 \rangle$的阶为3，且$D_6 / D_6' \cong \mathbb{Z}/2 \times \mathbb{Z}/2$。

对于$\mathrm{Dic}_3$，$y b y^{-1} b^{-1} = b^{-2} = b$，所以$\langle b \rangle \subseteq \mathrm{Dic}_3'$。由$\langle b \rangle$商得$\langle y \rangle$的像，即为$\mathbb{Z}/4$且是阿贝尔群。因此$\mathrm{Dic}_3' = \langle b \rangle$和$\mathrm{Dic}_3 / \mathrm{Dic}_3' \cong \mathbb{Z}/4$。

商群$\mathbb{Z}/3$、$\mathbb{Z}/2 \times \mathbb{Z}/2$和$\mathbb{Z}/4$两两不相等同构，因此它们可以区分$A_4$、$D_6$和$\mathrm{Dic}_3$。
:::

::: solution exr:cls-sixteen-compute
这些是：

| 组群 | 简介 | 中心 | 子群 |
| --- | --- | --- | --- |
| $\mathbb{Z}/16$ | $1{:}1 \ 2{:}1 \ 4{:}2 \ 8{:}4 \ 16{:}8$ | 16 | 5 |
| $\mathbb{Z}/8 \times \mathbb{Z}/2$ | $1{:}1 \ 2{:}3 \ 4{:}4 \ 8{:}8$ | 16 | 11 |
| $\mathbb{Z}/4 \times \mathbb{Z}/4$ | $1{:}1 \ 2{:}3 \ 4{:}12$ | 16 | 15 |
| $\mathbb{Z}/4 \times (\mathbb{Z}/2)^2$ | $1{:}1 \ 2{:}7 \ 4{:}8$ | 16 | 27 |
| $(\mathbb{Z}/2)^4$ | $1{:}1 \ 2{:}15$ | 16 | 67 |
| $D_4 \times \mathbb{Z}/2$ | $1{:}1 \ 2{:}11 \ 4{:}4$ | 4 | 35 |
| $Q_8 \times \mathbb{Z}/2$ | $1{:}1 \ 2{:}3 \ 4{:}12$ | 4 | 19 |
| `Twist(8, 2, 3)` | $1{:}1 \ 2{:}5 \ 4{:}6 \ 8{:}4$ | 2 | 15 |
| `Twist(8, 2, 5)` | $1{:}1 \ 2{:}3 \ 4{:}4 \ 8{:}8$ | 4 | 11 |
| `Twist(8, 2, 7)` $= D_8$ | $1{:}1 \ 2{:}9 \ 4{:}2 \ 8{:}4$ | 2 | 19 |
| `Twist(4, 4, 3)` | $1{:}1 \ 2{:}3 \ 4{:}12$ | 4 | 15 |

1. 有八个不同的类型。$\mathbb{Z}/8 \times \mathbb{Z}/2$和`Twist(8, 2, 5)`共有一个。$\mathbb{Z}/4 \times \mathbb{Z}/4$、$Q_8 \times \mathbb{Z}/2$和`Twist(4, 4, 3)`共有一个。
2. 在第一组中，中心分别有16个和4个元素。在三元组中，$\mathbb{Z}/4 \times \mathbb{Z}/4$的中心有16个元素，另两个的中心有4个元素，而$Q_8 \times \mathbb{Z}/2$有19个子群，`Twist(4, 4, 3)`有15个子群。因此，这十一组群两两不相等。还有三个群完成顺序为16的十四组群。
:::

::: solution exr:cls-p-cubed
1. 由$Z(G) \neq \{e\}$、@prop:act-p-group-center和$Z(G) \neq G$。若$|Z(G)| = p^2$，则$G/Z(G)$的阶为$p$，因此它是循环群，且由@exr:hom-center-cyclic-quotient知$G$是阿贝尔群。所以$|Z(G)| = p$。然后$G/Z(G)$的阶为$p^2$，且不是循环群，因此由@prop:cls-p-squared知它是$\mathbb{Z}/p \times \mathbb{Z}/p$。
2. $G/Z(G)$是阿贝尔群，因此$[x, y]$映射到单位元且属于$Z(G)$。令$c = [y, x]$，于是有$y x y^{-1} = c x$和$y^n x = c^n x y^n$。由归纳法可知$(x y)^{n+1} = x^n y^n c^{n(n-1)/2} x y = x^{n+1} y^{n+1} c^{n(n+1)/2}$。对于$n = p$，有$c^p = e$，且$p$整除$p(p - 1)/2$，因为$p - 1$是偶数。所以$(x y)^p = x^p y^p$。由于$G/Z(G)$的指数为$p$，故$x^p \in Z(G)$，因此$x \mapsto x^p$是到$Z(G)$的同态。
3. 设 $z = [x, y]$。若 $z = e$，则 $x$ 和 $y$ 可交换，且 $G$ 由 $x$、$y$ 和 $Z(G)$ 生成，是阿贝尔群。因此 $z \neq e$ 与 $Z(G) = \langle z \rangle$。则 $\langle x, y \rangle$ 包含 $Z(G)$，且映射到 $G/Z(G)$，故其为 $G$。关系 $x^p = y^p = z^p = e$、$z = x y x^{-1} y^{-1}$ 和 $z$ 使你能将任意字写成 $x^a y^b z^c$，所以所给群至多有 $p^3$ 个元素。在 $U_3(\mathbb{F}_p)$ 中，矩阵 $X$ 满足 $a = 1$，矩阵 $Y$ 满足 $b = 1$，其交换子为 $Z$ 且等于 $c = 1$，且它们满足相同的关係（@exr:act-heisenberg）。根据冯·迪克定理，所给群映射到 $G$ 和 $U_3(\mathbb{F}_p)$，两者阶均为 $p^3$。因此两个映射均为同构，且 $G \cong U_3(\mathbb{F}_p)$。
4. 存在$a$满足$a^p \neq e$，而$a$的阶是$p^2$，因为$G$不是循环群。$N = \langle a \rangle$的指数是$p$，所以它是正规子群。$x \mapsto x^p$的像包含$a^p \neq e$，因此它是$Z(G) = \langle a^p \rangle$，其核$K$的阶是$p^2$。$K \cap N = \langle a^p \rangle$的阶是$p$，所以存在$b \in K$满足$b \notin N$，且$b$的阶是$p$。于是$N \cap \langle b \rangle = \{e\}$和$G = N \rtimes \langle b \rangle$（@thm:sdp-internal-semidirect）。由于$[b, a] \in Z(G) = \langle a^p \rangle$，有$b a b^{-1} = a^{1 + jp}$，且$j \not\equiv 0 \pmod p$，因为$G$不是阿贝尔群。选取$m$满足$m j \equiv 1 \pmod p$。则$b^m a b^{-m} = a^{(1 + jp)^m} = a^{1 + p}$，如同@chk:cls-beyond所示，且$b^m$也属于$K$而不属于$N$。所以$G \cong \mathbb{Z}/p^2 \rtimes_\varphi \mathbb{Z}/p$，其中$\varphi_1(x) = (1 + p) x$。
5. 在第三部分的群中，除$e$外，每个元素的阶都是$p$。第四部分的群含有阶为$p^2$的元素$a$。
:::

::: solution exr:cls-abelian-counts
1. $1024 = 2^{10}$得到$p(10) = 42$。$1728 = 2^6 \cdot 3^3$得到$p(6) \cdot p(3) = 11 \cdot 3 = 33$。$2000 = 2^4 \cdot 5^3$得到$p(4) \cdot p(3) = 5 \cdot 3 = 15$。
2. 分解$n = p_1^{e_1} \cdots p_r^{e_r}$，并乘以$p(e_1) \cdots p(e_r)$。阿贝尔群最多的阶是 1024，共 42 个。其次是 1728，有 33 个；512、1152 和 1536 各有 30 个。当每个$e_i = 1$都成立时，计数为 1，也就是当$n$无平方因子时；这在 1215 个阶$n \leq 2000$中发生，其中计入$n = 1$。
3. 这个比例大约是$42 / (4.9 \cdot 10^{10}) \approx 8.6 \cdot 10^{-10}$，少于十亿分之一。
:::
