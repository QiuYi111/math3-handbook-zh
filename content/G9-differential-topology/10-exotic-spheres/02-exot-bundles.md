---
title: 四维球面上的丛
---

形如$\{(e^{i\theta}z_1, e^{i\theta}z_2)\}$的大圆填满$S^3$，这些圆构成的空间是$S^2$。这就是霍普夫映射$S^3 \to S^2$。用四元数代替复数，我们得到一个映射$S^7 \to S^4$，它的纤维是 3 维球面。米尔诺的流形是具有相同纤维和相同底空间的其他丛。

## 四元数作为粘合映射

我们用$\mathbb{H}$表示@eq:lgp-hamilton的四元数，用$S^3$表示单位四元数群，用$\bar{x}$表示$x$的共轭。乘法是结合的，但不交换，且$|xy| = |x||y|$。对于$x \neq 0$，逆元是$x^{-1} = \bar{x}/|x|^2$。实部满足$\operatorname{Re}(xy) = \operatorname{Re}(yx)$。因此$\operatorname{Re}(xyx^{-1}) = \operatorname{Re}(y)$。

球面 $S^4$ 由两个 $\mathbb{H} = \mathbb{R}^4$ 的副本构成，坐标分别为 $u$ 和 $u'$。对于 $u \neq 0$，它们通过 $u' = u/|u|^2$ 进行粘合。对整数 $h$ 和 $j$，设
$$ (u, v) \sim (u', v') = \left( \frac{u}{|u|^2} , \ \frac{u^h v u^j}{|u|^{h+j}} \right) \qquad (u \neq 0) . $$ {#eq:exot-gluing}
$u$的幂出现在$v$的等式两边。这正是所有例子来源：顺序很重要。

::: definition def:exot-milnor-bundle (米尔诺的球丛) {lean="none: Mathlib has fibre bundles from cocycles but not these bundles over the 4-sphere"}
设$h$和$j$为整数。把两个$\mathbb{H} \times \mathbb{H}$的副本沿@eq:exot-gluing粘起来。所得的是一个秩为$4$的向量丛$E_{h,j} \to S^4$。它的*圆盘丛*$W_{h,j}$是所有满足$|v| \leq 1$的向量组成的集合。边界
$$ M_{h,j} = \partial W_{h,j} = \{ |v| = 1 \} $$ {#eq:exot-milnor-manifold}
是**米尔诺的球丛**，带有数字$h$和$j$。
:::

我们必须检查四件事。

*这是一个向量丛。* 对于$u \neq 0$，映射$v \mapsto u^hvu^j/|u|^{h+j}$是线性的、可逆的，并且光滑地依赖于$u$。只有两个坐标卡，所以余循环条件是空的，而@thm:vbd-cocycle给出该丛。特别地，$E_{h,j}$是豪斯多夫空间。

*范数定义良好。* 因为$|v'| = |v|$，函数$|v|^2$在$E_{h,j}$上是光滑的。数$1$是一个正则值。所以$W_{h,j}$是一个 8 维流形，边界为$M_{h,j}$。

它是紧致的。$W_{h,j}$是两个紧致集合$|u| \leq 1$和$|u'| \leq 1$的并集。

*它是可定向的。* 对于单位四元数$a$和$b$，映射$v \mapsto avb$是从$\mathbb{R}^4$到自身的映射，其行列式为$\pm 1$。这个符号是连通空间$S^3 \times S^3$上的连续函数，当$a = b = 1$时其值为$1$。因此，纤维在两个坐标图中的定向相同。底空间$S^4$可定向，所以流形$E_{h,j}$也可定向。

@fig:exot-bundle展示了$M_{h,j}$的两部分。在$h + j = 0$中，我们于第6.7节遇到了这个流形。在本章中，重要情形是$h + j = 1$。

::: figure fig:exot-bundle {fig=g9-exot-bundle width=1.0}
流形$M_{h,j}$由两部分$D^4 \times S^3$粘合而成。每个圆盘$D^4$都是$S^4$的一半。在公共边界上的点$u$处，第一半的纤维通过$v \mapsto u^hvu^j$粘到第二半的纤维上。图中底空间和纤维的维数都是$1$，而不是$4$和$3$。
:::

*定向。* 我们现在不固定$M_{h,j}$的一个定向。如果$M$是有向流形$W$的边界，则$M$具有边界定向，而$-W$具有边界$-M$。在@sec:exot-invariant中，我们通过$W_{h,j}$的符号来确定其定向。

## 名为霍普夫的例子

::: example ex:exot-hopf ($M_{1,0}$是$S^7$)
设$S^7$为所有满足$|a|^2 + |b|^2 = 1$的$(a, b) \in \mathbb{H}^2$组成的集合。当$b \neq 0$时，令$u = ab^{-1}$，$v = b/|b|$。当$a \neq 0$时，令$u' = \overline{ba^{-1}}$，$v' = a/|a|$。如果两者都不等于$0$，那么$u^{-1} = ba^{-1}$。所以
$$ u' = \overline{u^{-1}} = \frac{u}{|u|^2} , \qquad v' = \frac{a}{|a|} = \frac{ab^{-1}}{|ab^{-1}|} \cdot \frac{b}{|b|} = \frac{uv}{|u|} . $$
这就是$h = 1$和$j = 0$情形下的@eq:exot-gluing。因此我们有一个映射$S^7 \to M_{1,0}$。它是微分同胚，因为两部分都有光滑的逆映射：
$$ (u, v) \mapsto \frac{(uv, \, v)}{\sqrt{1 + |u|^2}} , \qquad (u', v') \mapsto \frac{(v', \, \overline{u'}v')}{\sqrt{1 + |u'|^2}} . $$ {#eq:exot-hopf-inverse}
映射$(a, b) \mapsto ab^{-1}$到$S^4 = \mathbb{H} \cup \{\infty\}$就是四元数的霍普夫映射。两个点具有相同的像，当且仅当它们相差一个右乘因子，即$(aq, bq)$，其中$q \in S^3$。因此每个纤维都是3维球面。

*向量丛。* 所有满足$\lambda \in \mathbb{H}$的$(a\lambda, b\lambda)$组成的集合是$\mathbb{H}^2$中的一条四元数直线。每条这样的直线都是实向量空间，维数为$4$，而$S^4$是所有这样的直线的空间。同样的公式，取$v = |(a, b)|\, b/|b|$和$v' = |(a, b)|\, a/|a|$，表明$E_{1,0}$是 tautological bundle（自然丛）：每一点上的纤维就是这条直线本身。
:::

## 同调

哪些流形$M_{h,j}$与$S^7$具有相同的同调？

::: lemma lem:exot-degree (乘积的度) {lean="none: Mathlib has no degree of maps between spheres"}
设$f, g \colon S^3 \to S^3$连续，且$fg$是单位四元数的乘积$u \mapsto f(u)g(u)$。则$\deg(fg) = \deg f + \deg g$。对每个整数$m$，映射$u \mapsto u^m$的度为$m$。
:::

::: proof
由@thm:cup-kunneth和@thm:coh-uct可知，群$H_3(S^3 \times S^3)$是$\mathbb{Z}^2$。到$S^3$的两个投影$\mathrm{pr}_1$和$\mathrm{pr}_2$给出了一个类的坐标。设$\alpha$和$\beta$分别是$S^3 \times 1$和$1 \times S^3$的类。则$\alpha$的坐标为$(1, 0)$，$\beta$的坐标为$(0, 1)$，因此它们构成一组基。映射$(f, g) \colon S^3 \to S^3 \times S^3$把$[S^3]$送到$\deg f \cdot \alpha + \deg g \cdot \beta$。乘法$S^3 \times S^3 \to S^3$在$S^3 \times 1$和$1 \times S^3$上都是恒等映射，所以它把$\alpha$和$\beta$分别送到$[S^3]$。乘积$fg$是两个映射的复合，这就证明了该公式。

恒等映射的度为$1$。由归纳法可知，当$m \geq 1$时，$u^m$的度为$m$。当$m = 0$时，该映射是常值映射。对于负指数，用$u^m \cdot u^{-m} = 1$。右边那个映射的度为$0$，所以$u^{-m}$的度为$-m$。
:::

::: proposition prop:exot-homology-sphere ($M_{h,j}$的同调) {lean="none: Mathlib has no computation of the homology of a sphere bundle"}
$M_{h,j}$是一个闭合的单连通7维流形，具有
$$ H_3(M_{h,j}) \cong \mathbb{Z}/(h + j) , \qquad H_4(M_{h,j}) \cong \begin{cases} \mathbb{Z} & \text{for } h + j = 0 , \\ 0 & \text{otherwise} , \end{cases} $$ {#eq:exot-homology}
$H_0 \cong H_7 \cong \mathbb{Z}$且没有其他上同调。因此$M_{h,j}$是一个同伦球体当且仅当$h + j = \pm 1$。
:::

::: proof
设$A$是$M = M_{h,j}$中满足$|u| \leq 1$的部分，$A'$是满足$|u'| \leq 1$的部分。两者都是$D^4 \times S^3$，而$A \cap A'$就是$S^3 \times S^3$，坐标为$(u, v)$。在稍大一些的开集上，这三者都是形变收缩核。

*基本群。* $A$和$A'$是单连通的，而$A \cap A'$是路径连通的。由@thm:svk-van-kampen可知$M$是单连通的。

*3次和4次。* 使用@thm:exc-mayer-vietoris中的序列。它包含
$$ 0 \to H_4(M) \to H_3(A \cap A') \xrightarrow{\ \Phi\ } H_3(A) \oplus H_3(A') \to H_3(M) \to 0 . $$
取如上所述的$H_3(S^3 \times S^3)$的一组基$\alpha$、$\beta$。坐标$v$给出$H_3(A) \cong \mathbb{Z}$，它把$\alpha$送到$0$，把$\beta$送到$1$。坐标$v' = u^hvu^j$给出$H_3(A') \cong \mathbb{Z}$。在$S^3 \times 1$上，它是映射$u \mapsto u^{h+j}$，由@lem:exot-degree可知它的度为$h + j$。在$1 \times S^3$上它是恒等映射。因此，至多相差一行的一个符号，
$$ \Phi = \begin{pmatrix} 0 & 1 \\ h + j & 1 \end{pmatrix} , \qquad \det \Phi = -(h + j) . $$ {#eq:exot-mv-matrix}
余核是$\mathbb{Z}/(h+j)$。当$h + j \neq 0$时，核是$0$；否则它由$\alpha$生成。

*其他等级。* $A \cap A'$在$0$的各个等级$1$、$2$、$4$和$5$中，而$A$和$A'$则在除$0$和$3$外的所有等级中。因此，$H_k(M) = 0$适用于$k = 1, 2, 5, 6$，且$H_7(M) \cong H_6(S^3 \times S^3) \cong \mathbb{Z}$。
:::

数$h + j$在相差一个符号的意义下是$E_{h,j}$的欧拉数。你在@exr:exot-euler-number中用只有一个孤立零点的截面来证明这一点。对于同调，我们不需要它。

从现在开始 $h + j = 1$，我们写作
$$ k = h - j = 2h - 1 , \qquad h = \frac{1 + k}{2} , \qquad j = \frac{1 - k}{2} . $$ {#eq:exot-k}
所以$k$是奇整数，并且每个奇整数都会出现。$h + j = -1$的情形不会产生新的流形，见@exr:exot-mirror-bundle。

::: check chk:exot-bundles
1. 写出$M_{0,1}$情形下的@eq:exot-gluing，并找出从$M_{0,1}$到$S^7$的一个微分同胚。
2. 对于哪些 $h$ 和 $j$，$H_3(M_{h,j})$ 是一个含有两个元素的群？
3. @prop:exot-homology-sphere的证明在哪里用到$u$和$v$的范数为$1$？
4. 假设四元数是可交换的。为什么每个$h + j$的值只会对应一个丛？
:::
