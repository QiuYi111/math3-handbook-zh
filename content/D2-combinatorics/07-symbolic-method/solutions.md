---
title: 答案与解法
---

## 自测

::: answer chk:smb-classes
1. 大小为$n$的对象有$2^n$个，所以$A(x) = \sum_n 2^n x^n = 1/(1 - 2x)$。
2. $\mathcal{A} \times \mathcal{A}$的级数是$1/(1 - 2x)^2$，其系数为$(n + 1) 2^n$，所以大小为 5 的配对有$6 \cdot 32 = 192$个。
3. 不对。大小为 1 的词有无穷多个，所以大小为 1 的对象集合不是有限的。
:::

::: answer chk:smb-sequence
1. 由@eq:smb-compositions可知，级数是$1/(1 - x - x^3)$，系数为$1, 1, 1, 2, 3, 4, 6$，所以共有 6 个。它们是$3 + 3$，即$3 + 1 + 1 + 1$的 4 种顺序，以及$1 + 1 + 1 + 1 + 1 + 1$。
2. $\binom{6}{2} = 15$.
3. 这样的词是由$b$和$aa$这两种块组成的序列，所以这类对象是$\operatorname{SEQ}(\mathcal{Z} + \mathcal{Z}^2)$，其级数是$1/(1 - x - x^2)$。
:::

::: answer chk:smb-multiset
1. $\sigma(1), \dots, \sigma(5)$分别为$1, 3, 4, 7, 6$，所以$5 p(5) = 1 \cdot 5 + 3 \cdot 3 + 4 \cdot 2 + 7 \cdot 1 + 6 \cdot 1 = 35$，并且$p(5) = 7$。
2. $\operatorname{MSET}(\mathcal{B})$的级数是$1/(1 - x)^2$，所以它有 4 个大小为 3 的对象：$aaa$、$aab$、$abb$和$bbb$。$\operatorname{PSET}(\mathcal{B})$的级数是$(1 + x)^2$，没有大小为 3 的对象。
3. $\frac14 (2^4 + 2^2 + 2 \cdot 2) = 6$: 0000, 0001, 0011, 0101, 0111 和 1111。
:::

::: answer chk:smb-recursive
1. $M_5 = M_4 + \sum_{k=0}^{3} M_k M_{3-k} = 9 + (4 + 2 + 2 + 4) = 21$.
2. $\binom{4}{0} C_0 + \binom{4}{2} C_1 + \binom{4}{4} C_2 = 1 + 6 + 2 = 9$.
3. 不写最外层的括号：$abcd$；$(ab)cd$、$a(bc)d$和$ab(cd)$；$(abc)d$和$a(bcd)$；$((ab)c)d$、$(a(bc))d$、$a((bc)d)$、$a(b(cd))$和$(ab)(cd)$。
:::

::: answer chk:smb-parameters
1. 一个字母是$u x$、$x$或$x$，所以级数是$1/(1 - (2 + u) x)$。于是$A_u(x, 1) = x/(1 - 3x)^2$，其系数为$n 3^{n-1}$，均值为$n/3$。
2. $N(5, k) = 1, 10, 20, 10, 1$，和为$42 = C_5$。
3. $C(x, -1) = 1/(1 + x/(1 - x)) = 1 - x$。其$x^n$项系数等于部分数为偶数时$n$的组成数减去部分数为奇数时的组成数；当$n \ge 2$时，该系数为 0。
:::

::: answer chk:smb-trees
1. $c_4 = 1 + 2 \cdot 1 + 4 \cdot 4 = 19$，和 $4 h_5 = c_1 h_4 + c_2 h_3 + c_3 h_2 + c_4 h_1 = 4 + 6 + 7 + 19 = 36$。
2. 这些树是：路径，四叶星，以及一个度为 3 的顶点带一条更长分支的树。于是$f_5 = 9 - \frac12 (4 + 2 + 2 + 4) = 3$。
3. 一种：根有两个子节点，一个是叶子，另一个是两个顶点的路径。
:::

## 练习题

::: solution exr:smb-words-compositions
1. 这些部分是$\operatorname{SEQ}_{\ge 3}(\mathcal{Z})$，其级数是$x^3/(1 - x)$，所以所求级数是$1/(1 - x^3/(1 - x)) = (1 - x)/(1 - x - x^3)$。$n = 0, \dots, 10$时的计数为$1, 0, 0, 1, 1, 1, 2, 3, 4, 6, 9$。
2. $\binom{9}{3} = 84$.
3. 这类对象是$\mathcal{E} + (\mathcal{Z} + \mathcal{Z}) \times \operatorname{SEQ}(\mathcal{Z} + \mathcal{Z} + \mathcal{Z})$，其级数是$1 + 2x/(1 - 3x) = (1 - x)/(1 - 3x)$，所以长度为$n \ge 1$的词有$2 \cdot 3^{n-1}$个。
:::

::: solution exr:smb-motzkin-first
1. $HHH$，$HUD$，$UDH$和$UHD$。
2. $\binom{6}{0} C_0 + \binom{6}{2} C_1 + \binom{6}{4} C_2 + \binom{6}{6} C_3 = 1 + 15 + 30 + 5 = 51$.
3. 4 个顶点的路径；根有两个子节点，左子节点或右子节点有一个子节点；根有一个子节点，这个子节点有两个子节点。这些树共$4 = M_3$棵。
:::

::: solution exr:smb-parts-one-two
1. 这类对象是$\operatorname{SEQ}(\mathcal{Z} + u \mathcal{Z}^2)$，每个部分 2 都标记为$u$，所以级数是$1/(1 - x - u x^2)$。
2. 一个包含$k$个部分2的组合，有$n - 2k$个部分1，共$n - k$个部分，相当于在这些位置中选择$k$个2的位置。设$u = 1$得$\sum_k \binom{n-k}{k} = [x^n] \, 1/(1 - x - x^2) = F_{n+1}$。
:::

::: solution exr:smb-odd-parts
1. 设$G = 1/(1 - x - x^2) = \sum_n F_{n+1} x^n$。$(1 - x^2) G$中$x^n$的系数，当$n \ge 2$时为$F_{n+1} - F_{n-1} = F_n$，当$n = 1$时为$F_2 = F_1$。
2. $5$、$3 + 1 + 1$、$1 + 3 + 1$、$1 + 1 + 3$和$1 + 1 + 1 + 1 + 1$，共五个。
3. 把第一部分$2j + 1$换成$j$个部分 2；把后面每个部分$2j + 1$换成一个部分 1 和紧接着的$j$个部分 2。总和减 1。逆操作是：把$n - 1$的分拆在每个部分 1 之前切开。
:::

::: solution exr:smb-degree-023
1. 一棵树要么是根且没有子树，要么有 2 棵子树，要么有 3 棵子树，所以$\mathcal{T} = \mathcal{Z} \times (\mathcal{E} + \mathcal{T}^2 + \mathcal{T}^3)$。
2. $t_1, \dots, t_9 = 1, 0, 1, 1, 2, 5, 8, 21, 42$.
3. 有两棵树，根都有两个子节点：一个是叶子，另一个是根带三个叶子的树；这两个子节点的先后次序给出两棵树。有三棵树，根都有三个子节点：两个是叶子，另外一个是根带两个叶子的树；这个树有三个位置可选。
:::

::: solution exr:smb-narayana-bgf
1. 平面树要么是单个顶点，这是叶子，对应$xu$；要么是一个根带一个非空的子树序列，对应$x P/(1 - P)$。此时根不是叶子，叶子是各子树的叶子。
2. 这两个系数式是$u + 3u^2 + u^3$和$u + 6u^2 + 6u^3 + u^4$，分别是@eq:smb-narayana的第$N(3, k)$行和第$N(4, k)$行。
:::

::: solution exr:smb-mean-leaves
1. 因为$N(n, k) = N(n, n + 1 - k)$，叶子数$k$与$n + 1 - k$同分布，所以它们的均值相等，且两者之和为$n + 1$。
2. 求导得在$u = 1$处的$P_u = x + x P_u/(1 - P)^2$。因为$1 - P = x/P$且$P^2 = P - x$，它等于$P_u = x^2/(2x - P)$。又有$2x - P = \sqrt{1 - 4x} \, P$，所以$P_u = x(1 - P)/\sqrt{1 - 4x} = x \bigl( 1/\sqrt{1 - 4x} + 1 \bigr)/2$。其中$x^{n+1}$的系数是$\binom{2n}{n}/2$，除以$C_n$得$(n + 1)/2$。
:::

::: solution exr:smb-distinct-pset
1. 它们是奇数整数类的$\operatorname{PSET}$，级数为$\prod_{k \ge 0} (1 + x^{2k+1})$。
2. 对于$n = 0, \dots, 15$：$1, 1, 0, 1, 1, 1, 1, 1, 2, 2, 2, 2, 3, 3, 3, 4$。
3. 计数一致。自共轭划分的主对角线上的钩子长度互不相同，且都是奇数，这给出了一个双射。
:::

::: solution exr:smb-necklace-prime
1. 这个类群是$\operatorname{CYC}(q \mathcal{Z})$。$p$的因数是1和$p$，再加上$\varphi(1) = 1$和$\varphi(p) = p - 1$，因此总数是$\frac{1}{p} \bigl( q^p + (p - 1) q \bigr)$。
2. 这个数是整数，所以$p$整除$q^p - q$。
3. 一个词若等于它自身的某个旋转，它的周期就整除$p$，因此它是$q$个常词之一。其余$q^p - q$个词分成$p$个类，每类中的旋转互不相同。
:::

::: solution exr:smb-cyclic-compositions
1. 这个类群是$\operatorname{CYC}(\mathcal{I})$，并涉及$I(x) = x/(1 - x)$。在@eq:smb-cycle中，$\log \frac{1}{1 - I(x^d)}$在$x^{dm}$处的系数是$(2^{m} - 1)/m$，因为$1/(1 - I(x)) = (1 - x)/(1 - 2x)$和$\log \frac{1 - x}{1 - 2x} = \sum_m (2^m - 1) x^m/m$。把$d m = n$合并同类项，就得到该公式。
2. 对于4：$4$，$3 + 1$，$2 + 2$，$2 + 1 + 1$，$1 + 1 + 1 + 1$。对于5：$5$，$4 + 1$，$3 + 2$，$3 + 1 + 1$，$2 + 2 + 1$，$2 + 1 + 1 + 1$，$1 + 1 + 1 + 1 + 1$。对于$n \le 10$，计数依次为$1, 2, 3, 5, 7, 13, 19, 35, 59, 107$。
:::

::: hint exr:smb-powerset-proof
取有限乘积$\prod_{n \le N} (1 + x^n)^{b_n}$的对数，并展开$\log(1 + x^n)$。交换两个求和的顺序，得到$\sum_k (-1)^{k-1} B_N(x^k)/k$，次数不超过$N$的项与后面的$b_n$无关。
:::

::: hint exr:smb-parts-variance
$C_{uu}(x, 1) = 2x^2 (1 - x)/(1 - 2x)^3$，所以$\mathbb{E} \bigl( \chi (\chi - 1) \bigr) = (n - 1)(n + 2)/4$。不用级数，$n - 1$个间隙中的每一个都独立地以概率$1/2$被切开，各部分的数量比切口数多一。
:::

::: hint exr:smb-schroeder-paths
将平面旋转$45°$：步$(1, 0)$、$(0, 1)$和$(1, 1)$分别变为$U$、$D$和$F$。一条有$k$个上步的路径，有$n - k$个平步，共有$n + k$步。这些数值是$1, 2, 6, 22, 90, 394, 1806, 8558, 41586$。
:::

::: hint exr:smb-otter-small
$f_6 = 20 - \frac12 (30 - 2) = 6$和$f_7 = 48 - \frac12 \cdot 74 = 11$。烷烃中没有度数超过4的顶点，而带五片叶子的星形树是第一个不满足条件的树。
:::

::: hint exr:smb-motzkin-paper
点1不在任何弦上，或者它与一个点$k$相连，这条弦把其余的点分成内部的$k - 2$个点和外部的$n - k$个点。由此得到$M = 1 + xM + x^2 M^2$。对于路径，按顺序读取各点：自由点是$H$，一条弦的起点是$U$，终点是$D$。
:::

::: hint exr:smb-cayley-trees
有$n$个顶点的树有$n - 1$条边，因此凯利对有$r$条分支的树的计数是$h_{r+1}$。用@eq:smb-rooted-trees除以$x$。
:::

::: hint exr:smb-otter
对于一棵树，顶点种类数减去边的种类数，再加上对称边的数目，等于1；而且一棵树至多有一条对称边。对所有有$n$个顶点的树求和，顶点贡献$h_n$，边贡献无序根树对，即$\frac12 (H^2 + H(x^2))$，对称边贡献$H(x^2)$。
:::

::: hint exr:smb-flajolet
标记得到$x \, \frac{d}{dx} A(x)$，代入得到$A(B(x))$。有标记的平面树的生成函数是$x P'(x)$，所以这样的树共有$n C_{n-1}$棵，当$n = 3$时有六棵。
:::
