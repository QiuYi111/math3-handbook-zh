---
title: 答案与解法
---

## 自我检测

::: answer chk:cos-subgroups
1. 不对。它含有$s$和$rs$，但不含它们的乘积$s \cdot rs = srs = r^{-1} = r^3$。
2. $\{0, 3, 6, 9\}$是一个子群：它是有限的，并且对模12的加法封闭，因此@prop:cos-finite-subgroup适用。$\{0, 3, 6\}$不是，因为$3 + 6 = 9$缺失。
3. 是的。上部元素$a$和$b$的两个矩阵，乘积是上部元素为$a + b$的矩阵。单位矩阵满足$a = 0$，上部元素为$a$的矩阵，其逆矩阵的上部元素为$-a$。
:::

::: answer chk:cos-cyclic
1. $\langle 6 \rangle = \{0, 6, 12, 3, 9\}$和$\langle 9 \rangle = \{0, 9, 3, 12, 6\}$。它们是同一个阶为5的子群，因为$\gcd(6, 15) = \gcd(9, 15) = 3$。
2. $1$、$3$、$5$和$7$，模8互素的剩余类（@cor:cos-generators）。
3. 是的。$2$模9的幂是$2, 4, 8, 7, 5, 1$，所以$2$的阶为6，并生成$U(9)$。
:::

::: answer chk:cos-cayley-graphs
1. $2$的箭头构成两个三角形$0 \to 2 \to 4 \to 0$和$1 \to 3 \to 5 \to 1$。$3$的线段连接$0$到$3$、$2$到$5$、$4$到$1$。这张图是一个棱柱，并且是连通的，因为$\{2, 3\}$生成$\mathbb{Z}/6$：$3 - 2 = 1$。
2. 这条路径经过$r$、$r^2$、$r^2 s$，最后到达$r^2 s r = r^2 r^{-1} s = rs$。
3. $ij = k$，$ji = -k$和$(ij)^2 = k^2 = -1$。
:::

::: answer chk:cos-cosets
1. 这些陪集是$\{a, a + 6\}$，其中$a = 0, 1, \dots, 5$。共有6个，所以指数是6。
2. $r\langle s \rangle = \{r, rs\}$和$\langle s \rangle r = \{r, sr\} = \{r, r^3 s\}$。它们不同。
3. 否。包含$1$的陪集是$1 + \langle 3 \rangle = \{1, 4\}$。
:::

::: answer chk:cos-lagrange
1. 没有阶为8的元素，因为8不能整除20。拉格朗日定理允许存在阶为10的子群，而$\mathbb{Z}/20$有这样一个子群：$\langle 2 \rangle$。
2. $\varphi(15) = 8$，所以$7^8 \equiv 1$，$7^{100} = (7^8)^{12} \cdot 7^4 \equiv 7^4$。因为$7^2 = 49 \equiv 4$，$4^2 = 16 \equiv 1$，答案是$1$。
3. 阶整除35，所以可能是1、5、7或35。条件排除了1、5和7，因此$g$的阶为35，该群是循环群。
:::

::: answer chk:cos-converse
1. 恒等变换，以及绕通过顶点4和对面中心的轴旋转120度和240度。它们给出$e$、$(1\ 2\ 3)$和$(1\ 3\ 2)$（旋转方向不计）。
2. 是的：$\{e\}$、$\langle s \rangle$、$\langle r \rangle$和$D_4$的阶分别是 1、2、4 和 8。
3. $6$、$5$和$30$，以及$30 = 6 \cdot 5$，正如塔法则所述。
:::

::: answer chk:cos-lattice
1. $\mathbb{Z}/8$的子群构成一条链$\{0\} < \langle 4 \rangle < \langle 2 \rangle < \mathbb{Z}/8$。$V_4$的格子在底部有$\{e\}$，中间有三个子群$\{e, a\}$、$\{e, b\}$、$\{e, c\}$，顶部有$V_4$。
2. $s \cdot r^2 s = s r^2 s = r^{-2} = r^2$，所以$\langle s \rangle$与$\langle r^2 s \rangle$的并是$\{e, r^2, s, r^2 s\}$。因为$s \cdot rs = r^3$，$\langle s \rangle$与$\langle rs \rangle$的并含有$r^3$和$s$，所以它就是整个$D_4$。
3. $|H| = 3$、$|K| = 2$和$H \cap K = \{0\}$，所以$|H + K| = 6$。事实上$H + K = \{0, 4, 8, 6, 10, 2\} = \langle 2 \rangle$。
:::

::: answer chk:cos-subspaces
1. 有五个：$\{0\}$，由$(1, 0)$、$(0, 1)$和$(1, 1)$张成的三条直线，以及整个群。它们都是子空间，在$\mathbb{Z}/p$上也是如此。
2. 它有$3^2 = 9$个元素和$27/9 = 3$个陪集。
3. $\mathbb{Q}$是$(\mathbb{R}, +)$的一个子群。它不是$\mathbb{R}$上的子空间，因为$\sqrt 2 \cdot 1$不是有理数。
:::

## 练习

::: solution exr:cos-subgroups-z8
由@thm:cos-cyclic-subgroups可知，每个因数对应一个子群。在$\mathbb{Z}/8$中：$\{0\}$、$\langle 4 \rangle = \{0, 4\}$、$\langle 2 \rangle = \{0, 2, 4, 6\}$和$\langle 1 \rangle$，构成一条四阶链。在$\mathbb{Z}/10$中：$\{0\}$、$\langle 5 \rangle = \{0, 5\}$、$\langle 2 \rangle = \{0, 2, 4, 6, 8\}$和$\langle 1 \rangle$。其格是一个菱形：$\langle 5 \rangle$和$\langle 2 \rangle$并排在$\{0\}$和$\mathbb{Z}/10$之间，就像因数2和5位于1和10之间。
:::

::: solution exr:cos-cosets-4z
1. $4\mathbb{Z}$、$1 + 4\mathbb{Z}$、$2 + 4\mathbb{Z}$和$3 + 4\mathbb{Z}$是模 4 的剩余类。指数为 4。
2. $\{0, 4, 8\}$、$\{1, 5, 9\}$、$\{2, 6, 10\}$和$\{3, 7, 11\}$。每个都有3个元素，和$\langle 4 \rangle$一样。
:::

::: solution exr:cos-orders-u12
$1$的阶为1。由于$5^2 = 25$、$7^2 = 49$和$11^2 = 121$在模12下是$1$，其余三个元素的阶为2。没有元素的阶为4，因此$U(12)$不是循环群。乘积为$5 \cdot 7 = 35 \equiv 11$、$5 \cdot 11 = 55 \equiv 7$和$7 \cdot 11 = 77 \equiv 5$。所以$5$、$7$、$11$中任意两个的乘积是第三个，这就是$V_4$（@def:grp-klein-four）与$a = 5$、$b = 7$、$c = 11$的运算表。
:::

::: solution exr:cos-which-subgroups
1. 是的，它是$\langle 4 \rangle$。
2. 是的，这个集合是有限的，且其中任意两个元素的乘积仍在集合内：$(1\ 2)(3\ 4)$是$(1\ 2)$与$(3\ 4)$的乘积，$(1\ 2)(3\ 4)$与$(1\ 2)$的乘积得到$(3\ 4)$。因此@prop:cos-finite-subgroup适用。
3. 不对。$(1\ 2)(1\ 3) = (1\ 3\ 2)$不在集合中。
4. 是的，两个这样的矩阵的乘积是具有正项的对角矩阵，且$\mathrm{diag}(a, b)$的逆是$\mathrm{diag}(1/a, 1/b)$。
5. 不对。因为$2 \cdot 2 = 4$，模为4，而$1$缺失。
:::

::: solution exr:cos-cyclic-order
1. $\langle 8 \rangle = \{0, 8, 4\}$的阶是$12/\gcd(12, 8) = 3$。
2. $(1\ 2\ 3)(4\ 5)$的阶是3和2的最小公倍数，即6。
3. 3模7的幂是$3, 2, 6, 4, 5, 1$，所以$\langle 3 \rangle = U(7)$的阶为6，且$U(7)$是循环群。
4. $r$的阶为6，由@prop:grp-order-of-power可知，$r^2$的阶为$6/\gcd(6, 2) = 3$：$\langle r^2 \rangle = \{e, r^2, r^4\}$。
:::

::: solution exr:cos-subgroups-z24
24的因数是1、2、3、4、6、8、12和24。阶为$d$的子群是$\langle 24/d \rangle$：

| 阶 | 1 | 2 | 3 | 4 | 6 | 8 | 12 | 24 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 生成元 | $0$ | $12$ | $8$ | $6$ | $4$ | $3$ | $2$ | $1$ |

对于24的因数$a$和$b$，$\langle b \rangle \subseteq \langle a \rangle$当且仅当$a \mid b$。因此$\langle 8 \rangle$属于$\langle 1 \rangle$、$\langle 2 \rangle$、$\langle 4 \rangle$和$\langle 8 \rangle$。$\langle 4 \rangle$内部的子群是$\langle 4 \rangle$、$\langle 8 \rangle$、$\langle 12 \rangle$和$\{0\}$。
:::

::: solution exr:cos-union
若$H \subseteq K$，则$H \cup K = K$是子群；若$K \subseteq H$，同样如此。假设二者都不成立，取$h \in H \setminus K$和$k \in K \setminus H$。若$hk \in H$，则$k = h^{-1}(hk) \in H$，这与假设矛盾。若$hk \in K$，则$h = (hk)k^{-1} \in K$，这也与假设矛盾。所以$hk \notin H \cup K$，且$H \cup K$对乘法不封闭。
:::

::: solution exr:cos-cayley-z2-z4
1. $(0, 1)$的箭头构成两个正方形：$(0, 0) \to (0, 1) \to (0, 2) \to (0, 3) \to (0, 0)$，以及第一个坐标为1的同样正方形。$(1, 0)$的线段连接$(0, b)$和$(1, b)$。这张图是一个四棱柱，画得像立方体。
2. $(0, 0)$的阶为1。$(1, 0)$、$(0, 2)$和$(1, 2)$的阶为2。四个形如$(a, b)$且$b$为奇数的元素，阶为4。没有元素的阶为8，因此$G$不是循环群。$G$是阿贝尔群，$D_4$不是，所以$G \not\cong D_4$。阶为2的元素个数也不同：这里3个，$D_4$中5个。
:::

::: solution exr:cos-product-formula-s3
1. $H \cap K = \{e\}$，所以$|HK| = 2 \cdot 3/1 = 6$，$HK = S_3$。这些乘积是$e$、$(1\ 2\ 3)$、$(1\ 3\ 2)$、$(1\ 2)$、$(1\ 2)(1\ 2\ 3) = (2\ 3)$和$(1\ 2)(1\ 3\ 2) = (1\ 3)$。
2. $HK = \{e, rs, s, s \cdot rs\} = \{e, s, rs, r^3\}$，因为$srs = r^{-1}$。$KH = \{e, s, rs, rs \cdot s\} = \{e, s, rs, r\}$。它们不同。两者都不是子群：$r^3 \cdot r^3 = r^2$不在$HK$中，$r \cdot r = r^2$不在$KH$中。由乘积公式可知，两者都有$2 \cdot 2/1 = 4$个元素。
:::

::: solution exr:cos-cosets-d4-right
$Hg = \{g, sg\}$。由$sr^k = r^{-k} s$，右陪集是$H = \{e, s\}$、$Hr = \{r, r^3 s\}$、$Hr^2 = \{r^2, r^2 s\}$和$Hr^3 = \{r^3, rs\}$。左陪集是$\{e, s\}$、$\{r, rs\}$、$\{r^2, r^2 s\}$和$\{r^3, r^3 s\}$。所以$H$和$Hr^2 = r^2 H$既是左陪集也是右陪集，其余两个右陪集不是左陪集。
:::

::: solution exr:cos-subgroups-s4
从生成元出发，像包的测试文件那样，用`cayley.Closure`建立运算表，并调用`subgroups.All`。按阶统计子群个数如下：

| 阶 | 1 | 2 | 3 | 4 | 6 | 8 | 12 | 24 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 子群 | 1 | 9 | 4 | 7 | 4 | 3 | 1 | 1 |

1. 共有30个。9个阶为2的子群由6个对换和3个两个不相交对换的乘积生成。4个阶为3的子群由3-循环生成，每个子群有两个。
2. 24的每一个因数都出现。4个阶为6的子群各固定四个点中的一个。3个阶为8的子群是$D_4$的副本，分别对应把1、2、3、4放在正方形四个顶点的三种方式。阶为12的那个是$A_4$。
3. 七者之中有三个是循环群，由六个4-循环生成，每个子群有两个。其余四个不是循环群：题目中的那个，以及三个形如$\{e, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$的。
:::

::: solution exr:cos-finite-order-test
1. 设$h \in H$的阶为$n$。则$e = h^n \in H$，且$h^{-1} = h^{n-1} \in H$，其中$h^0 = e$。所以$H$含有$e$及元素的逆元，由@prop:cos-subgroup-test可知它是子群。
2. $H = \{1, 2, 3, \dots\}$对加法封闭，但不是子群。其中每一个元素的阶都是无穷的。
:::

::: solution exr:cos-finitely-many-subgroups
首先假设$g$的阶是无限的。对于$k = 1, 2, 3, \dots$，子群$\langle g^k \rangle$互不相同。事实上，如果$0 < k < m$且$g^k \in \langle g^m \rangle$，那么对某个整数$j$有$g^k = g^{mj}$，且$k - mj \neq 0$，因为$m$不能整除$k$。这样$g$的阶就有限。所以这个群有无穷多个子群。接下来假设每个元素的阶都有限。那么$G$是有限集$\langle g \rangle$的并。如果这样的集合只有有限个，那么$G$就是有限的。在两种情况下，子群个数有限的群都是有限群。
:::

::: solution exr:cos-a4-second-proof
1. $A_4$包含$e$，三个阶为2的元素$(1\ 2)(3\ 4)$，$(1\ 3)(2\ 4)$，$(1\ 4)(2\ 3)$，以及八个阶为3的3-轮换。没有元素的阶为6。
2. 由@exr:grp-cayley-1854可知，$H \cong \mathbb{Z}/6$或$H \cong S_3$。第一种情形需要一个阶为6的元素，所以$H \cong S_3$，它有三个阶为2的元素。
3. $A_4$中阶为2的元素只有三个，它们都是两个对换的乘积，因此这三个元素都属于$H$。它们与$e$一起构成一个阶为4的子群$V$：任意两个这样的元素相乘都得到第三个。于是$V \le H$，由拉格朗日定理得$4 \mid 6$，但这不成立。
:::

::: solution exr:cos-even-order
将每个$g$与$g^{-1}$配对。配对$\{g, g^{-1}\}$与$g \ne g^{-1}$每组有两个元素，因此具有$g = g^{-1}$的元素个数与$|G|$具有相同的奇偶性，是偶数。这些元素是$e$以及阶为2的元素。由于$e$属于其中，至少还存在另一个，且它的阶为2。
:::

::: solution exr:cos-wilson
1. 若$x^2 \equiv 1 \pmod p$，则$p \mid (x - 1)(x + 1)$。由于$p$是质数，它整除$x - 1$或$x + 1$（@thm:euclid-lemma），所以$x \equiv 1$或$x \equiv -1 \equiv p - 1$。
2. $(p - 1)!$是$U(p)$中所有元素的乘积。除$1$和$p - 1$外，每个元素都与它的逆元配对，且逆元与它不同，每一对的乘积为$1$。因此$(p - 1)! \equiv 1 \cdot (p - 1) \equiv -1 \pmod p$。当$p = 2$时，两边都是$1$。
:::

::: solution exr:cos-q8-cosets
1. 这些子群是$\{1\}$，$\{1, -1\}$，$\langle i \rangle$，$\langle j \rangle$，$\langle k \rangle$和$Q_8$（@fig:cos-q8-lattice）。对于$\{1\}$和$Q_8$，结论显然成立。元素$-1$与每个元素都可交换，所以$g\{1, -1\} = \{g, -g\} = \{1, -1\}g$。其余三个子群的指数为2。对于这样的$H$和$g \in H$，有$gH = H = Hg$。对于$g \notin H$，两个左陪集是$H$和$gH$，因此$gH$是$H$的补集；同样地，$Hg$是$H$的补集。
2. 对于$D_4$中的$\langle s \rangle$，有$r\langle s \rangle = \{r, rs\}$，但$\langle s \rangle r = \{r, r^3 s\}$。
:::

::: solution exr:cos-finite-field-cyclic
1. 设$g$的阶为$d$。$\langle g \rangle$中的$d$个元素都满足$x^d = 1$。多项式$x^d - 1$至多有$d$个根，所以它的根恰好是$\langle g \rangle$中的元素。阶为$d$的每个元素都是根，因此属于$\langle g \rangle$。阶为$d$的循环群有$\varphi(d)$个阶为$d$的元素（@cor:cos-generators）。所以$\psi(d)$是$0$或$\varphi(d)$。
2. 由拉格朗日定理，每个元素的阶$d$都整除$n$。因此，对$n$的所有因数$d$求和$\psi(d)$，得到$n$。由@prop:cos-phi-sum可知，$\varphi(d)$的和也是$n$。由于对每个$d$都有$\psi(d) \le \varphi(d)$，所以对每个$d$，等号都成立。特别地$\psi(n) = \varphi(n) \geq 1$，所以$G$有一个阶为$n$的元素。
3. 2的幂模11依次为$2, 4, 8, 5, 10, 9, 7, 3, 6, 1$，模13依次为$2, 4, 8, 3, 6, 12, 11, 9, 5, 10, 7, 1$。所以$2$生成这两个群。
:::

::: solution exr:cos-lagrange-original
把函数$f(x_{\sigma(1)}, \dots, x_{\sigma(n)})$记作$\sigma f$。先把$x_i$替换为$x_{\sigma(i)}$，再$x_j$替换为$x_{\tau(j)}$，就能把$x_i$替换为$x_{\tau(\sigma(i))}$，所以$\tau(\sigma f) = (\tau\sigma) f$。

1. $e f = f$。如果$\sigma f = f$且$\tau f = f$，那么$(\tau\sigma) f = \tau(\sigma f) = \tau f = f$，且$\sigma^{-1} f = \sigma^{-1}(\sigma f) = e f = f$。
2. $\sigma f = \tau f$恰好成立当且仅当$(\tau^{-1}\sigma) f = f$，即当且仅当$\tau^{-1}\sigma \in H$，或$\sigma H = \tau H$。因此，不同的函数对应于$H$的左陪集，共有$[S_n : H] = n!/|H|$个这样的左陪集。
3. 这些函数是$x_1 x_2 + x_3 x_4$、$x_1 x_3 + x_2 x_4$和$x_1 x_4 + x_2 x_3$，分别对应把$\{1, 2, 3, 4\}$分成两对的三种方法。$H$包含保持划分$\{1, 2\}$、$\{3, 4\}$的排列：$e$，$(1\ 2)$，$(3\ 4)$，$(1\ 2)(3\ 4)$，$(1\ 3)(2\ 4)$，$(1\ 4)(2\ 3)$，$(1\ 3\ 2\ 4)$和$(1\ 4\ 2\ 3)$。因此$24/8 = 3$。
:::
