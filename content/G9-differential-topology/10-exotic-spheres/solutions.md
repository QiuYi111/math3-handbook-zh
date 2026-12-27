---
title: 答案与解法
---

## 自我检测

::: answer chk:exot-opening
1. 取$M$的一个图册，把每个坐标卡与$g^{-1}$复合。$S^7$上的坐标变换是$(x_2 g^{-1})(x_1 g^{-1})^{-1} = x_2 x_1^{-1}$。这正是$M$的坐标变换，所以它们是光滑的。
2. 没有一个会变。这三个数都由同调与上积决定。同胚的流形，这些值相同。
3. 我们沿边界的一个同胚把两块粘起来。$W$和$D^8$内部的点，都有在$\mathbb{R}^8$中开的邻域。在接缝处的点，是两个半空间沿其边界的同胚粘起来。把这个同胚作为乘积延拓到其中一个半空间上。于是这个点有一个邻域，同胚于$\mathbb{R}^8$中的一个开集。
:::

::: answer chk:exot-bundles
1. 粘合是$(u, v) \sim (u/|u|^2, \, vu/|u|)$。$vu$的共轭是$\bar{u}\bar{v}$。所以$(u, v) \mapsto (\bar{u}, \bar{v})$在两个图中都是从$M_{0,1}$到$M_{1,0}$的微分同胚，且$M_{1,0} \cong S^7$由@ex:exot-hopf给出。
2. 当$h + j = \pm 2$时。
3. $u \mapsto u^{h+j}$的次数是单位球面上的次数。两部分的交集是$|u| = 1$，在那里@eq:exot-gluing中的分母是$1$。
4. 这时$u^hvu^j = u^{h+j}v$，只有$h + j$会起作用。
:::

::: answer chk:exot-reeb
1. $u' = 2/4 = \frac12$和$v' = \mathbf{i}$，因为$u$是实数，与$v$可交换。所以$u'' = \frac12 \mathbf{i}^{-1} = -\frac12\mathbf{i}$。两个实部都是$0$，而且两个公式中都得到$f = 0$。
2. 对$h + j = 2$，我们得到$u'' = u^{h-1}v^{-1}u^{-h}$。它的实部是$\operatorname{Re}(v^{-1}u^{-1})$，这不是$\operatorname{Re}(v)/|u|$。$u$的幂不能抵消。这个方法必然失败，因为一个有两个临界点的 Morse 函数会使$M_{h,j}$成为球面，但$H_3 = \mathbb{Z}/2$。
3. 这是水平集$f = 0$。它还包含纤维$u'' = 0$。
:::

::: answer chk:exot-invariant
1. 对$M_{3,-2}$有$k = 5$和$\ell = 24 \equiv 3$。对$M_{4,-3}$有$k = 7$和$\ell = 48 \equiv 6$。两者都是奇异的。
2. 流形$N$必须是光滑的。只有对闭的光滑流形，才有切丛和带有整数$p_2[N]$的方程@eq:exot-signature-theorem。
3. $\sigma = -1$，$p_1^2 = -36$。所以$\ell = -72 + 1 = -71 \equiv -1 \equiv 6$模$7$。
4. 乘积$p_1 \smile p_1$属于$H^8(W)$；若$W$是带边的，这个群是$0$。要得到一个数，$p_1$必须恰好以唯一一种方式来自$H^4(W, \partial W)$。
:::

::: answer chk:exot-plumbing
1. 矩阵是$\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$，行列式为$3$。对偶序列表明$H_3(\partial W)$是余核，即$\mathbb{Z}/3$。
2. 沿环依次从方块到方块穿过各个丛的一条闭路不是可缩的。把每个丛压缩到其底空间的一个点，把每个方块压缩成一条边。这样得到从$W$到图的映射，它把这条回路送到那个环上。
3. $\varepsilon^4$的欧拉数是$0$。所以矩阵的对角元都是$0$。它是偶矩阵，符号差为$0$，所以第一条不成立；又$\ell(\partial W) = 0$，所以第四条也不成立。第二条仍然成立。第三条也成立，因为这个矩阵的行列式仍是$1$。
:::

::: answer chk:exot-group
1. $[\Sigma] = [-\Sigma] = -[\Sigma]$，所以$2[\Sigma] = 0$。于是在$\mathbb{Z}/7$中$2\ell(\Sigma) = 0$，从而$\ell(\Sigma) = 0$。
2. 这条弧在$W$中的余维至少为$3$。否则它的补集不一定单连通。球面$S^{n-1}$必须连通，而@exr:hcob-minus-disc需要$n \geq 3$。
3. $1 + 6 \equiv 0$模$7$。数$\ell$不能作出判断。由@eq:exot-mu-bundle，和满足$28\mu = 1 + 6 = 7 \neq 0$，所以它是奇异的。
4. 令$\Psi$延拓$\psi$。用$\Psi$把$\Sigma_{\varphi\psi}$的第一个圆盘映到$\Sigma_\varphi$的第一个圆盘，把第二个圆盘用恒等映射映到第二个圆盘。边界点$x$映到$\psi(x)$，它与$\varphi(\psi(x))$视为同一点。因此这两个映射衔接得上，于是@prop:tubn-isotopic-gluing的第2部分给出了一个微分同胚。
:::

::: answer chk:exot-table
1. $k = 3$: $2^4 (2^5 - 1) \cdot 2 = 16 \cdot 31 \cdot 2 = 992$.
2. 当$h = 1, 2, 3, 4$时，$h(h-1)/2$等于$0, 1, 3, 6$。只有$M_{1,0}$。
3. $28\mu = 7 \cdot 6/2 = 21 \neq 0$。所以它是奇异的，尽管$\ell$看不出来。
4. 这两个数是$3$和$1$。所以$[M_{3,-2}] = 3[M_{2,-1}]$。
:::

::: answer chk:exot-computing
1. $k = 9$，$p_1^2 = 324$，$\sigma = 1$。所以$\ell = 647 \equiv 3$模$7$，而$28\mu = 320/32 = 10$。的确$10 \equiv 3$模$7$。
2. $4k^2 - 4 = 4(k-1)(k+1)$，而$k - 1$和$k + 1$是两个相邻的偶数。其中一个是$4$的倍数。所以乘积是$32$的倍数。
3. 对$k = 2$和$k = 4$它是对的，此时分子是$1$。对$k = 3$他得到$16 \cdot 31 = 496$。少了分子$2$，所以阶数是$992$。
:::

::: answer chk:exot-g28-link
1. 由@thm:hcob-disc$P \cong D^8$可知，故$\Sigma \cong S^7$。在$W$内部进行手术不会改变签名。为此，将相同的$-W$分别胶接到$W$和新流形上。手术的迹是两个闭流形之间的同伦。但$\sigma(P) = 0$。
:::

## 练习题

::: solution exr:exot-zero-bundle
当$h = j = 0$时，粘合映射为$(u, v) \sim (u/|u|^2, v)$。所以$M_{0,0} = S^4 \times S^3$。所有群都是自由群，Künneth 定理给出：当$k = 0, 3, 4, 7$时$H_k = \mathbb{Z}$，对其他的$k$为$0$。由$\mathbb{Z}/0 = \mathbb{Z}$，这正是@eq:exot-homology，其中$h + j = 0$。恰好所有这些$M_{h,-h}$都出现同样的群。
:::

::: solution exr:exot-seven-values
以$k = 2h - 1$而言，数字$k^2 - 1$是$0, 8, 24, 48, 80, 120, 168$。模$7$而言，这是
$$ 0, \ 1, \ 3, \ 6, \ 3, \ 1, \ 0 . $$
所以$M_{h,1-h}$对$h = 2, 3, 4, 5, 6$是奇特的。对$h = 1$它则是$S^7$。对$h = 7$，数字$\ell$无解。在@sec:exot-table中我们看到$M_{7,-6}$也是奇特的。
:::

::: solution exr:exot-chain-determinant
设$d_m$为行列式。矩阵对角线上是$2$，旁边是$1$。沿最后一行展开：$d_m = 2d_{m-1} - d_{m-2}$，其中包含$d_0 = 1$和$d_1 = 2$。数列$m + 1$满足此关系。

如同证明@prop:exot-e8-plumbing时一样，$H^4(\partial W)$是$J$的余核，其矩阵为管道矩阵$A$。由对偶性$H_3(\partial W) \cong \mathbb{Z}^m / A\mathbb{Z}^m$，得到阶为$m + 1$的群。它是循环群。因为若$a_1, \dots, a_m$是基类，则各列给出$2a_1 + a_2 = 0$和$a_{i-1} + 2a_i + a_{i+1} = 0$。因此$a_1$生成全部元素。故$H_3(\partial W) \cong \mathbb{Z}/(m+1)$，且当$m \geq 1$时，边界永不为同调球面。
:::

::: solution exr:exot-standard-classes
$h(h-1)/2 \equiv 0$模$28$为零，意味着$56 = 8 \cdot 7$整除$h(h - 1)$。$h$和$h - 1$没有公因数。因此$8$整除其中一个，$7$整除其中一个。这就给出了模$56$的四种情况：

- $h \equiv 0$模$8$和模$7$：$h \equiv 0$；
- $h \equiv 1$模$8$和模$7$：$h \equiv 1$；
- $h \equiv 0$模$8$和$h \equiv 1$模$7$：$h \equiv 8$；
- $h \equiv 1$模$8$和$h \equiv 0$模$7$：$h \equiv 49$。

由@thm:exot-eells-kuiper可知，大于1的最小$h > 1$是$8$。因此$M_{8,-7}$与$S^7$微分同胚，尽管该丛不与$M_{1,0}$的丛同构：此处$p_1 = \pm 30\iota$。
:::

::: solution exr:exot-mirror-bundle
1. 共轭在顺序上具有乘法性，$\overline{xy} = \bar{y}\bar{x}$，但我们仅对$u$进行共轭。对于$u \neq 0$，有$\bar{u} = |u|^2u^{-1}$。因此$\bar{u}^{-h} = |u|^{-2h}u^h$，并
$$ \frac{\bar{u}^{-h} \, v \, \bar{u}^{-j}}{|u|^{-h-j}} = \frac{u^h v u^j}{|u|^{h+j}} = v' . $$
左边是图像在$M_{-h,-j}$中的第二个坐标。第一个坐标是$\bar{u}/|u|^2 = \overline{u'}$。因此该映射在第二张图中是$(u', v') \mapsto (\overline{u'}, v')$，且在那里光滑。它等于自身的逆。$\mathbb{R}^4$的共轭改变三个坐标的符号。所以映射$(u, v) \mapsto (\bar{u}, v)$反转第一张图的定向，因而也反转连通流形的定向。
2. $v' = u^hvu^j/|u|^{h+j}$的共轭是$\bar{u}^j\bar{v}\bar{u}^h/|u|^{h+j} = u^{-j}\bar{v}u^{-h}/|u|^{-h-j}$。因此目标是$M_{-j,-h}$，且该映射在第二张图中是$(u', v') \mapsto (u', \overline{v'})$。在$S^3$上，映射$v \mapsto \bar{v}$的度数为$-1$。所以定向再次反转。
3. 将两个映射复合。先做$M_{h,j} \to M_{-h,-j}$，再将第2部分中的数字$-h$和$-j$代入，得到$M_{-h,-j} \to M_{j,h}$。复合映射保持定向，且对$j = 1 - h$而言，这就是要证的结论。数字$k = h - j$变成$-k$，而$k^2 - 1$保持不变。这与@thm:exot-milnor-invariant的第1部分一致。
:::

::: solution exr:exot-euler-number
所有$c_i$都是实数，因此所有因式彼此可交换，并且与$u$可交换。

1. 该截面是$v' = u^h s(u) u^j/|u|^e = s(u)u^e/|u|^e$。对$u = u'/|u'|^2$，有$\bar{u} = (u')^{-1}$，所以$\bar{u} - c_i = (u')^{-1}(1 - c_iu')$，且$u^e = |u'|^{-2e}(u')^e$。我们还有$|u|^{-e} = |u'|^e$和$(1 + |u|^2)^{-e/2} = |u'|^e(1 + |u'|^2)^{-e/2}$。$u'$和$|u'|$的所有幂次都相消，且
$$ v' = \frac{(1 - c_1u') \cdots (1 - c_eu')}{(1 + |u'|^2)^{e/2}} . $$
这在所有$u'$处都是光滑的，而在$u' = 0$处它是$1$。
2. 在$\mathbb{H}$中，一个乘积是$0$的充要条件是其中一个因子是$0$。因此，零点是$u = c_1, \dots, c_e$。在$c_i$处的导数是$w \mapsto r\bar{w}$，其中$r \neq 0$是一个实数：所有$c_i - c_l$与$l \neq i$的乘积除以一个正数。作为$\mathbb{R}^4$的映射，其行列式是$-r^4 < 0$。因此，所有零点都是非退化的，符号为$-1$。由@eq:oint-euler-zeros可知，欧拉数是$-e$，如果$S^4$具有坐标$u$的定向，且纤维具有$v$的定向。映射$u \mapsto u/|u|^2$反转了$\mathbb{R}^4$的定向。因此，当由$S^4$的定向通过$u'$时，欧拉数是$+(h + j)$。
3. 对$e = -m < 0$，取$v = (u - c_1) \cdots (u - c_m)/(1 + |u|^2)^{m/2}$。同样的计算，用$u^{-1} = \overline{u'}$，得到$v' = (1 - c_1\overline{u'}) \cdots (1 - c_m\overline{u'})/(1 + |u'|^2)^{m/2}$。零点处的导数为$w \mapsto rw$，行列式为$r^4 > 0$。所以按$u$定向时，欧拉数为$m = -e$，与前面一样。对$e = 0$，截面为$v = 1$，$v' = 1$没有零点。
:::

::: solution exr:exot-tree-boundary
*各部分。* 设$S(E_i)$为第$i$个丛的单位球丛。它是两个$D^m \times S^{m-1}$的并，交集为$S^{m-1} \times S^{m-1}$。当$m \geq 3$时，这两部分都是单连通的，交集是路径连通的。因此$S(E_i)$是单连通的。设顶点有$d$条边，设$B_i$为$S(E_i)$去掉$d$个圆盘上的开部分。圆盘上的部分收缩到其中心上方的纤维。因此$B_i$同伦等价于$S(E_i)$去掉$d$条纤维。一条纤维的余维数为$m \geq 3$。由@prop:trnv-complement第2部分，$B_i$是单连通的。

*并集。* 边界$\partial W$是所有$B_i$的并。对每条边，两部分沿圆盘边界上方的集合粘合，该集合为$S^{m-1} \times S^{m-1}$。这个集合是路径连通的。按树的顺序逐个添加各部分。每个新部分与前面积之并恰好交于这样一个集合。由@thm:svk-van-kampen（带邻域）可知，每一步都得到单连通空间。

*$m = 2$的情形。* 各部分$D^2 \times S^1$不是单连通的。一条纤维的余维数仅为$2$。只有一个顶点且$TS^2$时，边界是与$S^2$相切的所有单位向量组成的集合。它是$SO(3)$，其基本群有两个元素（@thm:lgp-su2-so3）。
:::

::: solution exr:exot-times-line
$\Sigma$与$S^7$是同胚的，因此它们的乘积也是同胚的。设$F \colon \Sigma \times \mathbb{R} \to S^7 \times \mathbb{R}$是一个微分同胚。

*片段*。集合$\Sigma_0 = F(\Sigma \times 0)$是紧集。选取$a$，使其位于$S^7 \times (-a, a)$内。$\Sigma_0$的补集有两个连通分支$F(\Sigma \times (0, \infty))$和$F(\Sigma \times (-\infty, 0))$。连通集$S^7 \times [a, \infty)$和$S^7 \times (-\infty, -a]$不与$\Sigma_0$相交。因此，它们分别位于其中一个分支中。若二者均在同一个分支中，则另一者的闭包将是$S^7 \times [-a, a]$的一个闭子集且为紧集。但$\Sigma \times [0, \infty)$不是紧集。将$\mathbb{R}$中的符号取反得$S^7 \times [a, \infty) \subset F(\Sigma \times (0, \infty))$。设
$$ U = F(\Sigma \times [0, \infty)) , \qquad W = U \cap \bigl( S^7 \times (-\infty, a] \bigr) . $$
$W$是$S^7 \times [-a, a]$的一个闭子集。因此，它是一个带有边界$\Sigma_0 \sqcup (S^7 \times a)$的紧致流形。

*它是 h-配边。* $U$是$W$与$S^7 \times [a, \infty)$的并。将第二部分推到$S^7 \times a$上。因此$W$是$U$的变形收缩。包含映射$\Sigma_0 \to U$是同伦等价，$\Sigma_0 \to W$也是。故$W$是单连通的，且$H_*(W, \Sigma_0) = 0$。由@prop:hcob-homology-form，$W$是 h-配边。

*结尾。* 由@cor:hcob-diffeomorphic第1部分，$\Sigma \cong \Sigma_0 \cong S^7$。这是矛盾。
:::

::: solution exr:exot-codimension-one
从1到3。$S^n$是$S^{n+1}$的赤道。

*从3到2。* 设$\Sigma \subset S^{n+1}$为该子流形。解@exr:hcob-schoenflies的前两步只用了超曲面单连通这一点。因此$\Sigma$把$S^{n+1}$分成两部分，它们的闭包$P$和$P'$是紧的、单连通的，边界为$\Sigma$。第三步只用了超曲面与$S^n$同调这一点。所以$P$与一点同调。

*从2到1。* 设$\Sigma = \partial P$。则$P$的维数是$n + 1 \geq 6$，且$P$和$\partial P$是单连通的。由@thm:hcob-disc，$P \cong D^{n+1}$。所以$\Sigma \cong S^n$。

$\mathbb{R}^{n+1}$中的超曲面也是$S^{n+1} = \mathbb{R}^{n+1} \cup \{\infty\}$中的超曲面。所以没有怪异球面是超曲面。
:::

::: solution exr:exot-other-functions
1. 由@eq:exot-gluing与$h + j = -1$得$u' = u/|u|^2$和$v' = |u| \, u^hvu^j$。所以
$$ u'' = v'u' = \frac{u^h v u^{j+1}}{|u|} = \frac{u^h v u^{-h}}{|u|} . $$
因此$\operatorname{Re}(u'') = \operatorname{Re}(v)/|u|$和$|u''| = 1/|u|$。如@eq:exot-function-second中，$f = \operatorname{Re}(u'')/\sqrt{1 + |u''|^2}$。映射$(u', v') \mapsto (v'u', v')$是$\mathbb{H} \times S^3$的微分同胚，其逆为$(u'', v') \mapsto ((v')^{-1}u'', v')$。所以$f$在第二张图中光滑。由@eq:exot-no-critical，它在该处没有临界点。在第一张图中，函数与@thm:exot-topological-sphere中的相同。所以临界点是$(0, 1)$，值为$1$，指标为$7$；以及$(0, -1)$，值为$-1$，指标为$0$。
2. 由@eq:exot-gluing解出$u$和$v$。得到$u = u'/|u'|^2$，且
$$ v = |u|^{h+j}u^{-h}v'u^{-j} = \frac{(u')^{-h}v'(u')^{-j}}{|u'|^{-h-j}} . $$
如果交换这两个坐标卡的名称，$M_{h,j}$就变成$M_{-h,-j}$。当$h + j = 1$时，新的两个数之和为$-1$，而$g$是第1部分中的函数。它的临界点是$u' = 0$和$v' = \pm 1$。这两个临界点都非退化，指数分别为$7$和$0$。在$S^7 = M_{1,0}$上，函数是$\operatorname{Re}(a)$，而$f$是$\operatorname{Re}(b)$。
:::

::: solution exr:exot-e8-minors
1. 从有$q$个顶点的臂的端点出发，经过中间顶点，再沿着有2个顶点的臂走。这样得到一条有$q + 3$个顶点的链，其中中间顶点的编号是$q + 1$。单个顶点是最后一个顶点。根据@exr:exot-chain-determinant，前$q + 3$个余子式是$2, 3, \dots, q + 4$。对最后一个余子式，按最后一行展开；这一行在第$q + 1$列的元素是$1$，末尾的元素是$2$：
$$ \det A_q = 2(q + 4) - \det C . $$
这里$C$是去掉顶点$q + 1$后所得链的矩阵。它分成两条链，一条有$q$个顶点，另一条有$2$个顶点。所以$\det C = 3(q + 1)$，并且$\det A_q = 2q + 8 - 3q - 3 = 5 - q$。
2. 当$q = 4$时，余子式为$2, 3, 4, 5, 6, 7, 8, 1$。它们都是正数，因此根据主子式准则，该矩阵是正定矩阵，符号为$8$。
3. 当$q = 6$时共有十个顶点。余子式为$2, 3, \dots, 10, -1$。前九个余子式表明，该二次型在一个$9$维子空间上是正定的。行列式为负，所以存在一个负方向。符号为$9 - 1 = 8$。行列式为$-1$，所以@prop:exot-e8-plumbing的证明成立：边界$\Sigma$是一个同伦球面，并且$p_1 = 0$，$\ell = -8 \equiv 6$。另外还有$28\mu(\Sigma) = -4 \cdot 8/32 = -1$，即$\Sigma_E$的个数。根据@thm:exot-eells-kuiper，有$\Sigma \cong \Sigma_E$，且保持定向。
:::

::: solution exr:exot-seven-classes
1. 对$r = 0, 1, \dots, 6$，设$\Sigma_r$是$r$个$M_{2,-1}$的连通和，其中$\Sigma_0 = S^7$。根据@thm:exot-milnor-invariant，在$\mathbb{Z}/7$中有$\ell(\Sigma_r) = r$。因此这七个数互不相同，其中任意两个之间都不存在保持定向的微分同胚。
2. 取$\Sigma_0, \Sigma_1, \Sigma_2, \Sigma_3$。若存在从$\Sigma_r$到$\Sigma_s$的微分同胚，则可推出模$7$有$r \equiv s$或$r \equiv -s$。对$0$到$3$之间的不同$r$与$s$，这是不可能的，因为$0 < r + s < 7$。这四个流形都是同伦球面，所以根据@thm:hcob-poincare，它们都同胚于$S^7$。再通过同胚把它们的坐标卡搬到$S^7$上。
:::

::: solution exr:exot-minus-point
设$f \colon D^n \to \Sigma$是嵌入，且$f(\mathbf{0}) = p$。选取微分同胚$\alpha \colon (0, 1] \to (\frac12, 1]$，使得它在$1$附近是恒等映射。当$0 < \rho \leq 1$时，令映射$f(\rho u) \mapsto f(\alpha(\rho)u)$定义为该公式；在$f(D^n)$之外，令它是恒等映射。这就给出了从$\Sigma \setminus \{p\}$到$\Sigma \setminus f(\frac12D^n)$的微分同胚。第二个集合是紧流形$\Sigma \setminus f(\frac12 \operatorname{int} D^n)$的内部。由@thm:hcob-poincare的第1部分，这个流形与$D^n$微分同胚。微分同胚把内部映到内部。所以$\Sigma \setminus \{p\} \cong \operatorname{int} D^n \cong \mathbb{R}^n$。

奇异性只在于点$p$是如何添加上去的。点$p$附近的一张坐标卡说明了，哪些$\mathbb{R}^7$上的函数在无穷远处是光滑的。对于$S^7$，这些函数就是在$x/|x|^2$中光滑的函数。对于异种球面，这些函数是另外一些函数，而且$\mathbb{R}^7$上的任何微分同胚都无法把一种情况变成另一种。
:::

::: solution exr:exot-mapping-class
1. 由@prop:exot-twisted的第1部分，$\Sigma_\varphi$同胚于$S^7$，因此它是一个有定向的同伦球面。设$\varphi_0$与$\varphi_1$同痕。由@prop:tubn-isotopic-gluing的第1部分，存在从$\Sigma_{\varphi_0}$到$\Sigma_{\varphi_1}$的微分同胚，它在第一个圆盘上是恒等映射。因此它保持定向。
2. 设$r$是$D^7$的反射。设$f$是$r$之后，第二个圆盘在$\Sigma_\varphi$中的包含映射。第二个圆盘具有$-D^7$的定向，因此$f$保持定向。设$g$是$r$之后，第一个圆盘在$\Sigma_\psi$中的包含映射。它反转了定向。我们用$f$和$g$计算$\Sigma_\varphi \# \Sigma_\psi$。$\Sigma_\varphi$的第一个圆盘和$\Sigma_\psi$的第二个圆盘被留下。第一个圆盘的边界点$x$是第二个圆盘的点$\varphi(x)$（属于$\Sigma_\varphi$），即$f(r\varphi(x))$。粘合映射$g \circ f^{-1}$将其映射到$g(r\varphi(x))$，即第一个圆盘的点$\varphi(x)$（属于$\Sigma_\psi$）。这是第二个圆盘的点$\psi(\varphi(x))$。因此结果为$D^7 \cup_{\psi\varphi} (-D^7) = \Sigma_{\psi\varphi}$。由于$\Theta_7$是可交换的，$[\Sigma_{\psi\varphi}] = [\Sigma_\varphi] + [\Sigma_\psi]$表明该映射是同态。
3. 由@prop:exot-twisted的第3部分可知，它是满射。由本命题的第2部分和@thm:exot-group的第3部分可知，核正是所有能延拓成$D^7$的微分同胚的那些$\varphi$的类。因此，$\Theta_7$是所有保持定向的$S^6$的微分同胚，模去那些能延拓到$D^7$的微分同胚，所构成的群。
:::

::: solution exr:exot-brieskorn
这是布里斯基恩的一个定理@brieskorn1966。我们证明第一步，引用两个事实，然后进行计数。

*这个链环是一个流形。* 设$f = \sum z_i^{a_i}$。函数$f$的梯度各分量为$a_iz_i^{a_i - 1}$，所以$0$是$f$在原点以外的正则值。设$m$是$a_i$的最小公倍数。当$t > 0$时，映射$z_i \mapsto t^{m/a_i}z_i$把$f$乘以$t^m$。因此它把集合$f = 0$映到自身。随$t$增大，范数增大，且它的导数不为$0$。所以球面$|z| = 1$与$f = 0$横截相交，并且链环是$7$维闭流形。

*两个事实。* 对于较小的$\delta \neq 0$，集合$F = \{ f = \delta, |z| \leq 1 \}$是一个紧致、可平行化的3连通8维流形，它的边界微分同胚于该链环。布里斯基恩证明，对于这些指数，该链环是一个同伦球面。他还计算了符号差：在一个公共符号下为$\sigma(F) = n_+ - n_-$。这里$n_+$是所有满足$0 < i_l < a_l$的$(i_1, \dots, i_5)$的个数，其中和$s = \sum i_l/a_l$模$2$落在$0$与$1$之间；$n_-$是$s$模$2$落在$1$与$2$之间的个数。

*计数。* 设$a = (6r - 1, 3, 2, 2, 2)$。则$s = \frac32 + \frac{i}{3} + x$，其中$i \in \{1, 2\}$，$x = \frac{l}{6r - 1}$，且$0 < l < 6r - 1$。当$i = 1$时，数$s$模$2$落在$0$与$1$之间，当且仅当$x > \frac16$。也就是说$l \geq r$，这样的$l$共有$5r - 1$个。当$i = 2$时，条件是$x < \frac56$，由$x \mapsto 1 - x$同样得到$5r - 1$。所以$n_+ = 10r - 2$。共有$2(6r - 2)$项，且$n_- = 2r - 2$。因此$\sigma(F) = \pm 8r$。

*类。* $F$可平行化，所以$p_1 = 0$。由@eq:exot-eells-kuiper得$28\mu = \mp 4 \cdot 8r/32 = \mp r$。当$r = 1, \dots, 28$时，这些就是模$28$的全部数。@thm:exot-eells-kuiper表明，这些链环代表$\Theta_7$的全部元素。当$r = 28$时，得到标准球面。
:::

::: solution exr:exot-gromoll-meyer
这是格罗莫尔和迈耶的一个定理@gromollmeyer1974。我们说明商空间是流形，并描述其余部分。

*作用自由。* 设$A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$。则$q \cdot A = \begin{pmatrix} qa\bar{q} & qb \\ qc\bar{q} & qd \end{pmatrix}$。矩阵$A$的列向量长度为$1$，所以$b$和$d$不同时为$0$。若$q \cdot A = A$，则$qb = b$且$qd = d$，从而$q = 1$。群$S^3$是紧群。所以商空间$\Sigma$是$\dim Sp(2) - 3 = 10 - 3 = 7$维光滑流形。

*曲率。* $Sp(2)$是紧致群，带有双边不变的度量。对于正交的$X$和$Y$，其截面曲率为$\frac14|[X, Y]|^2 \geq 0$。群$S^3$通过等距变换作用。因此商空间具有一个度量，使得投影保持与轨道垂直的向量的长度。由O'Neill公式，商空间的曲率不小于上述对应平面的曲率。所以商空间处处曲率非负。

*哪一个流形？* 在论文$\Sigma$中，它被确定为其中一个米尔诺流形，该流形是关于$S^4$的束，其编号$\ell$并非$0$。接着@thm:exot-seven-spheres表明它是奇异的。这部分我们不证明。
:::

::: solution exr:exot-boundary-orders
我们调用`BoundaryOrders(25)`，因为$4 \cdot 25 - 1 = 99$。列表有$24$项。前九项在@sec:exot-computing的表中。其中另一些是：

| $k$ | 维数 | $bP_{4k}$的阶 | 位数 |
| --- | --- | --- | --- |
| 11 | 43 | 341653284209033216 | 18 |
| 12 | 47 | 8316321134799694594048 | 22 |
| 13 | 51 | 740764429532373450752 | 21 |
| 24 | 95 | 55552840215877228416487781563639526990270253279022678016 | 56 |
| 25 | 99 | 6275595633711632555934157060425864943527467403792351232 | 55 |

所以维数$99$时的阶有$55$位数字。阶并不随$k$增大：维数$95$时的阶更大。

*一个素数。* 把阶写成$2^{2k-2} \cdot (2^{2k-1} - 1) \cdot c$，其中$c$是分子。因子$2^{2k-1} - 1$是奇数，且大于$1$。所以阶是$2$的幂乘一个素数，当且仅当$2^{2k-1} - 1$是素数且$c$是$2$的幂。当$2k - 1 \leq 49$时，数$2^{2k-1} - 1$是素数当且仅当$2k - 1 = 3, 5, 7, 13, 17, 19, 31$，即$k = 2, 3, 4, 7, 9, 10, 16$。这些$k$对应的分子是
$$ 1, \ 2, \ 1, \ 2, \ 87734, \ 174611, \ 7709321041217 . $$
末尾三个不是$2$的幂。所以答案是$k = 2, 3, 4, 7$，阶为$4 \cdot 7$、$32 \cdot 31$、$64 \cdot 127$和$8192 \cdot 8191$。当程序把每个阶除以其$2$的幂，再用`ProbablyPrime`检验剩余部分时，得到同样的列表。对于合数，这个检验只在很小概率下可能出错。
:::

::: solution exr:exot-lean-values
数$(k^2 - 1) \bmod 7$只依赖于$k \bmod 7$。因此，这个无限集合就变成了七个余数组成的列表。策略`omega`证明其中之一会出现，而`simp`分别计算每种情况。

```lean
import Mathlib.LinearAlgebra.Matrix.Cartan.Basic
import Mathlib.Algebra.Ring.Parity
import Mathlib.Tactic

theorem milnor_values (k : ℤ) (_hk : Odd k) :
    (k ^ 2 - 1) % 7 = 0 ∨ (k ^ 2 - 1) % 7 = 1 ∨
      (k ^ 2 - 1) % 7 = 3 ∨ (k ^ 2 - 1) % 7 = 6 := by
  have h : k % 7 = 0 ∨ k % 7 = 1 ∨ k % 7 = 2 ∨ k % 7 = 3 ∨
      k % 7 = 4 ∨ k % 7 = 5 ∨ k % 7 = 6 := by omega
  rcases h with h | h | h | h | h | h | h <;>
    simp [pow_two, Int.sub_emod, Int.mul_emod, h]

theorem all_values : ∀ r ∈ ({0, 1, 3, 6} : Finset ℤ),
    ∃ k : ℤ, Odd k ∧ (k ^ 2 - 1) % 7 = r := by
  intro r hr
  simp only [Finset.mem_insert, Finset.mem_singleton] at hr
  rcases hr with rfl | rfl | rfl | rfl
  · exact ⟨1, ⟨0, by norm_num⟩, by norm_num⟩
  · exact ⟨3, ⟨1, by norm_num⟩, by norm_num⟩
  · exact ⟨5, ⟨2, by norm_num⟩, by norm_num⟩
  · exact ⟨7, ⟨3, by norm_num⟩, by norm_num⟩

theorem plumbing_does_not_close (p₂ : ℤ) : 45 * 8 ≠ 7 * p₂ := by
  omega

#check @CartanMatrix.E₈_det
```

假设$k$为奇数这一条件并未被使用，所以它的名字以符号`_`开头。这并非偶然：$k$和$k + 7$在模$7$下余数相同，并且其中一个是奇数。第二个定理说明，当$k = 1, 3, 5, 7$时，所有四个值都会出现。第三个结论说$p_2 = 45 \cdot 8/7$不是整数。这是管道构造的最后一步。

管道矩阵的行列式也在 Mathlib 中。命令`#check @CartanMatrix.E₈_det`打印出一个定理：$E_8$的嘉当矩阵的行列式是$1$。该矩阵对应每条边的是$-1$，代替了我们的$1$。用两种颜色给树的顶点染色，使每条边的两个端点颜色不同。把同一种颜色的所有行和列都改变符号。这样，每条边对应的元素只改变一次符号，对角元素不变，而行列式也不变。
:::
