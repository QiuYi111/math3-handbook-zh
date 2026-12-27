---
title: 簇的维数
---

## 不可约集合的链

在$n$维向量空间中，最长的子空间链为点、直线、平面等，共有$n$个严格包含的步骤。对簇，我们用不可约闭集代替子空间（@fig:vdim-chain）。

::: definition def:vdim-dimension (变种的维数)
设$X$是一个非空簇，可以是仿射簇、射影簇或拟射影簇。**簇的维数**$X$是使存在如下链的最大数$r$：
$$ Z_0 \subsetneq Z_1 \subsetneq \dots \subsetneq Z_r $$ {#eq:vdim-chain}
此链由$X$的不可约闭子集组成。我们记作$\dim X = r$，并规定$\dim \emptyset = -1$。若$X$的所有不可约分量都有相同的维数$r$，则称$X$具有**纯维数**$r$。
:::

::: lean def:vdim-dimension
:::

纯维数为$1$的簇称为*曲线*，纯维数为$2$的簇称为*曲面*。对不可约簇$X$的闭子集$Y$，数$\dim X - \dim Y$称为$Y$在$X$中的*余维数*。

::: figure fig:vdim-chain {fig=g7-vdim-chain width=0.75}
$\mathbb{A}^3$中一条长度为$3$的链：曲线上的一个点，曲面上的这条曲线，空间中的这个曲面。这四个集合都是不可约的。
:::

我们还不知道链的长度是否有上界，也不知道不可再细化的链是否就是最长链。先看两个事实。

- $X$中的不可约闭集必包含在$X$的某一个不可约分量中。因此，$\dim X$是各分量维数中的最大值。
- 维数为$0$的不可约变种是一个点，因为点是闭集。所以$\dim X = 0$表示$X$是有限且非空的。

在$\mathbb{A}^1$中，真闭集是单个点和有限集。所以$\dim \mathbb{A}^1 = 1$。对于平面，可以用@prop:avar-plane-closed。变量更多时，就需要代数工具。

## 超越次数

若$X$是仿射簇，则$X$的不可约闭子集与$k[X]$的素理想一一对应，且顺序相反（@thm:avar-dictionary）。因此，$\dim X$就是环$k[X]$的克鲁尔维数。

::: theorem thm:vdim-trdeg (维数与函数域) {lean="none: Mathlib has the Krull dimension and the transcendence degree, but no function field of a quasi-projective variety that would connect them, and no catenary property of these chains"}
设$X$是一个不可约的准射影簇。

1. $X$的维数等于其函数域的超越次数：$\dim X = \operatorname{trdeg}_k k(X)$。
2. $X$的每条不可约闭子集链@eq:vdim-chain，如果不能再添加集合，其长度就是$\dim X$。
3. $X$的非空开子集与$X$具有相同的维数。双有理的不可约簇具有相同的维数。
:::

::: proof
*仿射簇情形。* 设$X$为仿射簇。则$k[X]$是$k$上的有限生成整环，其分式域为$k(X)$。它的所有极大素理想链的长度都是$\operatorname{trdeg}_k k(X)$（A7，@thm:nlst-dimension）。这就证明了1和2。

*从$X$到仿射开集。* 设$U \subseteq X$是开集。若$Z \subseteq X$是闭的、不可约的，且与$U$相交，则$Z \cap U$不可约，并在$Z$中稠密。因此，$Z$是$Z \cap U$在$X$中的闭包。反之，不可约闭子集$W$在$U$中的闭包$\overline{W}$也是不可约的，且$\overline{W} \cap U = W$。因此，$Z \mapsto Z \cap U$是一个双射，
$$ \{ Z \subseteq X \text{ irreducible, closed}, \ Z \cap U \ne \emptyset \} \longrightarrow \{ W \subseteq U \text{ irreducible, closed} \} , $$ {#eq:vdim-open-chains}
并且它在两个方向上都保持包含关系。

*一般情形。* 考虑一条链 @eq:vdim-chain 在 $X$ 中，选取一个仿射开集 $U$，使其包含 $Z_0$ 的一个点（@prop:mrat-affine-basis）。所有 $Z_i$ 都相交于 $U$，因此 $Z_i \cap U$ 构成 $U$ 中一条长度相同的链。若无法在第一条链上添加元素，则也无法在第二条链上添加元素。由仿射情形可知，长度至多为 $\operatorname{trdeg}_k k(U)$，当且仅当无法添加元素时取等。现在 $k(U) = k(X)$（@prop:mrat-function-field）。这证明了1和2。第3部分由1推出，因为开子集与birational变种具有相同的函数域（@cor:mrat-birational）。
:::

超越次数是代数无关函数的最大个数。因此，维数是可以自由变动的坐标个数。

::: example ex:vdim-first-dimensions (最初的例子)
1. 我们有 $k(\mathbb{A}^n) = k(\mathbb{P}^n) = k(x_1, \dots, x_n)$，所以 $\mathbb{A}^n$ 和 $\mathbb{P}^n$ 的维数都是 $n$。若线性子空间 $\mathbb{P}(W)$ 满足 $\dim W = d + 1$，则它与 $\mathbb{P}^d$ 同构，维数为 $d$。
2. 扭曲三次曲线同构于$\mathbb{P}^1$（@prop:mrat-veronese），因此它是一条曲线。
3. 群$\mathrm{GL}_n(k)$是$\mathbb{A}^{n^2}$的一个非空开子集，因此它的维数是$n^2$。
4. 簇$V(xz, yz)$有维数为$2$和$1$的两个分支。因此它的维数是$2$，且它不是纯维的。其开子集$z \ne 0$的维数是$1$。
:::

第四部分是一个提醒。如果$X$可约，那么开子集$U \subseteq X$的维数与$X$相同，当且仅当它与最高维的分支相交。无论哪种情况，都有$\dim U \le \dim X$，这由@eq:vdim-open-chains得出。对于射影闭包，不存在这种问题。$\overline{X}$的分支是仿射簇$X$各分支的闭包（@exr:pvar-closure-irreducible），因此$\dim \overline{X} = \dim X$。

若$X$不可约且$Y \subsetneq X$是闭集，则$\dim Y < \dim X$（@exr:vdim-proper-subset）。我们经常用到这一点：同维的闭子集就是整个空间。

## 乘积与锥

::: proposition prop:vdim-product (乘积的维数) {lean="none: Mathlib has no product of quasi-projective varieties with its Zariski topology, so the dimension of a product has no statement there"}
设$X$和$Y$是非空的准射影簇。则$\dim(X \times Y) = \dim X + \dim Y$。若$X$和$Y$都不可约，则$X \times Y$不可约。
:::

::: proof
设$X$和$Y$不可约，设$W, W' \subseteq X \times Y$是非空开集。则存在仿射开集$U, U' \subseteq X$和$V, V' \subseteq Y$，使得$W$与$U \times V$相交，且$W'$与$U' \times V'$相交。集合$P = (U \cap U') \times (V \cap V')$非空，且在$U \times V$和$U' \times V'$中都是开集。由@thm:avar-product可知，这两个集合都不可约。因此，$W \cap P$和$W' \cap P$是不可约集$P$的非空开子集，且它们相交。所以$X \times Y$不可约。维数的公式是@exr:vdim-product。
:::

::: lemma lem:vdim-cone (锥的维数）{lean="none: Mathlib 没有把 P^n 上 Zariski 拓扑的 Krull 维数与 k^(n + 1 中仿射锥的维数作比较)"}
设$X \subseteq \mathbb{P}^n$是射影簇，$C(X) \subseteq \mathbb{A}^{n + 1}$是它的仿射锥，即$\{ 0 \}$与过$X$中各点的直线的并集。则$\dim C(X) = \dim X + 1$。
:::

::: proof
若$X = \emptyset$，则锥是$\{ 0 \}$，且两边都等于$0$。设$X \ne \emptyset$。$C(X)$的分支是$X$各分支上的锥，因为射影簇不可约当且仅当它的锥不可约（@exr:pvar-irreducible-cone）。所以可以假设$X$不可约。选取坐标，使$X$有一个点满足$x_0 \ne 0$，并令$X_0$为这些点的集合，视为$\mathbb{A}^n$的子集。映射
$$ X_0 \times (\mathbb{A}^1 \setminus \{ 0 \}) \to C(X) , \qquad (a, \lambda) \mapsto (\lambda, \lambda a_1, \dots, \lambda a_n) $$
是从$C(X)$的非空开子集$x_0 \ne 0$到其本身的同构。因此由@thm:vdim-trdeg和@prop:vdim-product得$\dim C(X) = \dim X_0 + 1 = \dim X + 1$。
:::

::: check chk:vdim-definition
1. 在锥$V(xz - y^2) \subseteq \mathbb{A}^3$中写一条长度为$2$的不可约闭集链。它能被加细吗？
2. $V(xy, xz) \subseteq \mathbb{A}^3$的维数和它的开子集$x \ne 0$的维数分别是多少？
3. 设 $f_1, \dots, f_m \in k[x_1, \dots, x_n]$。证明 $(f_1, \dots, f_m) : \mathbb{A}^n \to \mathbb{A}^m$ 的像的闭包的维数为 $\operatorname{trdeg}_k k(f_1, \dots, f_m)$。
:::
