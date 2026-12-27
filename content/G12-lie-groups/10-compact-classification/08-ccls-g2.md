---
title: 八元数与群 G2
---

最小的例外群的维数是$14$。不用李代数也能构造它：它是$\mathbb{R}^8$上乘法运算的对称群。复数是一对实数，四元数是一对复数。我们再加倍一次。

::: definition def:ccls-octonions (八元数)
**八元数**是实向量空间 $\mathbb{O} = \mathbb{H} \times \mathbb{H}$，其乘积为
$$ (a, b)(c, d) = (ac - \bar db, \; da + b\bar c) . $$ {#eq:ccls-octonion-product}
$x = (a, b)$的共轭是$\bar x = (\bar a, -b)$，其模是$N(x) = |a|^2 + |b|^2$。
:::

::: lean def:ccls-octonions
:::

我们记$a$为$(a, 0)$，并记$\ell = (0, 1)$。那么$(a, b) = a + b\ell$，而@eq:ccls-octonion-product表明：对$a, b \in \mathbb{H}$，
$$ a(b\ell) = (ba)\ell , \qquad (a\ell)b = (a\bar b)\ell , \qquad (a\ell)(b\ell) = -\bar ba . $$ {#eq:ccls-octonion-rules}
设$e_1, e_2, e_3$为四元数$i, j, k$，并设$e_4 = \ell$、$e_5 = i\ell$、$e_6 = j\ell$、$e_7 = k\ell$。每个$e_i$的平方为$-1$，且不同的项互逆。其他乘积位于@fig:ccls-fano中。

::: figure fig:ccls-fano {fig=g12-ccls-fano width=0.6}
七个单位的乘积。七条线，其中一条画成圆，分别是三元组$(1,2,3)$、$(1,4,5)$、$(1,7,6)$、$(2,4,6)$、$(2,5,7)$、$(3,4,7)$和$(3,6,5)$。对于沿着箭头依次排列的两个点$i$、$j$，$e_ie_j$是该线的第三个单位。逆着箭头方向，它是该单位的相反数。
:::

::: pitfall pit:ccls-not-associative (乘积不满足结合律)
从图中可知，$(e_1e_2)e_4 = e_3e_4 = e_7$，但$e_1(e_2e_4) = e_1e_6 = -e_7$。所以括号很重要。
:::

有一条较弱的规则仍然成立。设$\langle\ , \ \rangle$为$\mathbb{O} = \mathbb{R}^8$上的标准内积，则$N(x) = \langle x, x\rangle$。若八元数与$1$正交，则称它为虚八元数，即$\bar x = -x$。

::: lemma lem:ccls-octonion-rules (八元数的运算法则) {lean="none: this library has stated only part 1, on the norm and the conjugate of a product"}
对所有 $x, y, z \in \mathbb{O}$：

1. $N(xy) = N(x)N(y)$ 和 $\overline{xy} = \bar y\bar x$；
2. $\langle xy, z\rangle = \langle y, \bar xz\rangle$，以及$\bar x(xy) = N(x)y = (yx)\bar x$；
3. 若$x$和$y$是虚八元数且互相正交，则$xy = -yx$是虚八元数，且与$x$和$y$都正交，并且$x(yz) = -y(xz)$。
:::

::: proof
*第一部分.* 对于$x = (a, b)$和$y = (c, d)$，$N(xy)$中的交叉项是$-2\operatorname{Re}(ac\,\bar bd)$和$2\operatorname{Re}(da\,c\bar b)$。把最后一个因子移到前面时，四元数乘积的实部不变。所以这两项抵消，剩下的是$(|a|^2 + |b|^2)(|c|^2 + |d|^2)$。并且$\bar y\bar x = (\bar c, -d)(\bar a, -b) = (\bar c\bar a - \bar bd, -b\bar c - da) = \overline{xy}$。

*第二部分.* 若把$N(xy) = N(x)N(y)$中的$x$和$y$换成和，并比较交叉项，可得$\langle xy, x'y'\rangle + \langle x'y, xy'\rangle = 2\langle x, x'\rangle\langle y, y'\rangle$。取$x' = 1$时，这成为$\langle xy, y'\rangle = \langle y, (2\langle x, 1\rangle - x)y'\rangle$，而$2\langle x, 1\rangle - x = \bar x$。取$x' = x$时，对一切$y'$都有$\langle\bar x(xy), y'\rangle = \langle xy, xy'\rangle = N(x)\langle y, y'\rangle$。另一个等式由取共轭得到。

*第三部分.* 若把$\bar x(xz) = N(x)z$中的$x$换成$x + y$，则交叉项给出
$$ \bar x(yz) + \bar y(xz) = 2\langle x, y\rangle z . $$ {#eq:ccls-polar}
对互相正交的虚八元数$x$和$y$，左边等于$x(yz) = -y(xz)$，而$z = 1$给出$xy = -yx$。由第2部分得$\langle xy, 1\rangle = \langle y, \bar x\rangle = 0$和$\langle xy, x\rangle = \langle y, N(x)\rangle = 0$；对$y$也同样成立，因为$xy = -yx$。
:::

## 对称性

$\mathbb{O}$的自同构是满足$g(xy) = g(x)g(y)$的双射实线性映射$g$。有多少个？若标准正交的虚八元数$u$、$v$、$w$还满足$w$与$uv$正交，则它们构成一个基本三元组。例如$(e_1, e_2, e_4)$就是一个基本三元组。

::: lemma lem:ccls-basic-triples (基本三元组) {lean="none: the proof is long and is left to a later pass"}
每一个基本三元组$(u, v, w)$恰好有一个自同构$g$作用于$\mathbb{O}$，满足$g(e_1) = u$、$g(e_2) = v$和$g(e_4) = w$。
:::

::: proof
$e_1, e_2, e_4$的乘积给出所有单位，所以至多有一个$g$。设$B$是$1, u, v, uv$的张成空间。由@lem:ccls-octonion-rules可得$u^2 = v^2 = (uv)^2 = -1$、$uv = -vu$、$u(uv) = -v$和$(uv)v = -u$。这些就是$i, j, k$的规则。因此存在从$\mathbb{H}$到$B$的同构$a \mapsto a'$，满足$i' = u$和$j' = v$。对于$b, c \in B$，有$\langle bw, c\rangle = \langle w, \bar bc\rangle = 0$，所以$Bw$与$B$正交。因此$g(a + b\ell) = a' + b'w$是双射线性映射。若把@eq:ccls-octonion-rules中的$\ell$换成$w$后仍成立，并且对$a, b \in B$也成立，那么它保持乘积。

首先，对$b \in B$有$wb = \bar bw$，因为$w$与$1$可交换，与$u, v, uv$反对易。对第一条规则，设$a$是虚八元数，因为实数$a$的情形已经成立。由引理的第3部分得$a(bw) = a(w\bar b) = -w(a\bar b) = -(b\bar a)w = (ba)w$。$bw$的共轭是$-bw$。因此取共轭把第一条规则变为$(bw)\bar a = (ba)w$，也就是第二条规则。对第三条规则，把@eq:ccls-polar用于$x = -aw$、$y = w$和$z = b$，得到$(aw)(wb) = -w((aw)b) - 2\operatorname{Re}(a)b$。由第二条规则得$(aw)b = (a\bar b)w = w(b\bar a)$和$w(w(b\bar a)) = -b\bar a$。所以$(aw)(wb) = b(\bar a - 2\operatorname{Re}a) = -ba$。把$\bar b$用于$b$，得到$(aw)(bw) = -\bar ba$。
:::

所以这个群与基本三元组的集合一一对应。维数可这样算：$u$位于球面$S^6$上，$v$位于球面$S^5$上，$w$位于球面$S^3$上。由此得到$6 + 5 + 3 = 14$。

::: theorem thm:ccls-g2 (群$G_2$) {lean="none: the statement uses the Lie group structure of the automorphism group of the octonions, which this library has not defined yet"}
群$\operatorname{Aut}(\mathbb{O})$是紧致、连通且单连通的李群，维数为$14$，中心平凡。它的根系是$G_2$型。它传递地作用在虚八元数的单位球面$S^6$上，固定$S^6$中一点的子群同构于$SU(3)$。
:::

::: proof
思路如下。先证明该群在$O(7)$中是闭的，再求出固定一点的子群，其余信息都从球面$S^6$读出。

*$O(7)$的闭子群。* 设$x = r + y$，其中$r$是实数，$y$是虚八元数。则$x^2 = r^2 - N(y) + 2ry$。所以$x$是虚八元数，当且仅当$x^2$是实数$\le 0$。自同构$g$固定$1$，因此保持虚八元数空间，并且在该空间上有$N(y) = -y^2$。所以$g$通过正交变换作用于$\mathbb{R}^7$。方程$g(xy) = g(x)g(y)$是闭条件。因此$G = \operatorname{Aut}(\mathbb{O})$是紧致李群（@thm:gsub-closed-subgroup）。每个单位向量$u \in S^6$都属于某个基本三元组，所以$G$传递地作用于$S^6$。

*固定$u$的子群$G_u$。* 设$E$是与$1$、$u$都正交的空间，维数为$6$。由@lem:ccls-octonion-rules，映射$x \mapsto ux$保持长度，把$E$映到自身，且其平方为$-1$。所以$E$是维数为$3$的复向量空间，其中$i$通过$u$作用。它有厄米标量积$h(x, y) = \langle x, y\rangle + i\langle x, uy\rangle$，对$x$是线性的。$G_u$中的元素保持$h$。我们断言它的行列式是$1$。对$v, w \in E$，令$v \times w$为$vw$在$E$上的正交投影。则$v \times w = -w \times v$，而$u(vw) = -v(uw)$表明这个乘积对$w$共轭线性，从而对$v$也共轭线性。所以$\omega(z, v, w) = h(z, v \times w)$对三个变量都是复线性的。当$v = w$时它等于$0$。当$z = v$时它也是$0$，因为$\langle v, vw\rangle = N(v)\langle 1, w\rangle = 0$和$\langle v, u(vw)\rangle = -N(v)\langle 1, uw\rangle = 0$。所以$\omega$是$E \cong \mathbb{C}^3$上次数为$3$的交替形式。它不恒为$0$：对基本三元组$(u, v, w)$，乘积$vw$属于$E$，且$\omega(vw, v, w) = N(vw) = 1$。元素$g \in G_u$保持$\omega$，并把它乘以$\det g$。因此$\det g = 1$，所以$G_u$是$SU(E)$的子群。

在$E$中，单位向量对$v, w$满足$h(v, w) = 0$当且仅当$(u, v, w)$是基本三元组。由@lem:ccls-basic-triples，$G_u$中恰有一个元素把一对这样的单位向量映到另一对。对$SU(E)$也一样，因为行列式决定了第三个向量的像。由于$G_u \subseteq SU(E)$，这两个群相等。

*拓扑结构。* 由@prop:gsub-orbit，$G/G_u$微分同胚于$S^6$。因此$\dim G = 8 + 6 = 14$。$G$的恒等分支在$S^6$上的轨道是开集，所以这个分支也传递地作用。由于$G_u$连通，$G$也连通。由@thm:gsub-exact-sequence，正合序列$\pi_1(SU(3)) \to \pi_1(G) \to \pi_1(S^6)$表明$\pi_1(G) = 0$。

*根。* 设$T$是$G_u \cong SU(3)$的极大环面，它在$E$上的权为$\theta_1, \theta_2, \theta_3$，其中$\theta_1 + \theta_2 + \theta_3 = 0$。在$\mathbb{R}^7$上，$T$只固定$u$的倍数。因此，与$T$可交换的$G$中元素把$u$映到$\pm u$。由于$Z_G(T)$连通（@thm:mtor-centralizer），它固定$u$。所以$Z_G(T)$是$T$在$SU(3)$中的中心化子，即$T$，而$T$是$G$的极大环面。秩为$2$，根有$14 - 2 = 12$个。由@cor:ccls-semisimple，$G$是半单的。由@thm:rsys-rank-two，秩为$2$且有$12$个根的根系只有$G_2$。由@prop:ccls-centers，中心平凡。
:::

根很容易写下来。其中六个是$SU(3)$的根$\theta_j - \theta_k$。其余的是$T$在$S^6$上、在$u$的切空间$E$上的权重，即$\pm\theta_1, \pm\theta_2, \pm\theta_3$（@fig:ccls-g2）。

::: figure fig:ccls-g2 {fig=g12-ccls-g2 width=1.0}
左：群的$G_2$的$12$个根。六个长根是固定$u$的子群$SU(3)$的根。六个短根是$S^6$的切空间上的权重。右：虚八元数上的七个权重$0, \pm\theta_j$。
:::

这无需塞雷定理即可证明：存在 $G_2$ 型的单复李代数，它就是 $\mathfrak{g}_{\mathbb{C}}$。 $\operatorname{Aut}(\mathbb{O})$ 的李代数 $\mathfrak{g}$ 由 $\mathbb{O}$ 的导出构成，即满足 $D(xy) = D(x)y + xD(y)$ 的线性映射 $D$。其他例外群也与八元数相关，但方式较间接[@baez2002]。

::: check chk:ccls-g2
1. 计算 $(e_2e_5)e_3$ 和 $e_2(e_5e_3)$。
2. 为什么 $\operatorname{Aut}(\mathbb{H}) \cong SO(3)$ 是连通的？基本三元组由什么取代？
3. 哪个$G_2$的子群同时固定$e_1$和$e_2$？
4. $G_u$ 的极大环面 $T$ 固定 $S^6$ 中的多少个元素？
:::
