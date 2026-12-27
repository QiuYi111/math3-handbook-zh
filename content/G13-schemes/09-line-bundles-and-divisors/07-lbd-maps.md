---
title: 映射到射影空间
---

## 线丛中取值的坐标

设$A$为环，$X$为$A$上的概形。没有公共零点的函数向量$(a_0, \dots, a_n)$给出到$\mathbb{P}^n_A$的态射（@lem:schm-vector-map）。态射的齐次坐标不必是函数，它们是线丛的截面，其中两个截面的商是函数。

设$\mathcal{L}$在$X$上可逆，且截面$s_0, \dots, s_n$生成它。如同第8章，$X_{s_i}$是使$s_i$生成茎的点构成的开集。所以集合$X_{s_i}$覆盖$X$。两个族$(\mathcal{L}, s_0, \dots, s_n)$和$(\mathcal{L}', s_0', \dots, s_n')$若存在同构$\mathcal{L} \to \mathcal{L}'$，使得对所有$i$都有$s_i \mapsto s_i'$，则称它们是*同构*的。在$X_{s_i}$上，我们用$s_j/s_i$表示满足$s_j = as_i$的函数$a$。

::: theorem thm:lbd-maps (映射到射影空间) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
设$X$是$A$上的概形，且$n \geq 0$。规则
$$ \varphi \mapsto (\varphi^\ast\mathcal{O}(1), \varphi^\ast x_0, \dots, \varphi^\ast x_n) $$ {#eq:lbd-maps}
是一个双射，从$A$-态射$\varphi : X \to \mathbb{P}^n_A$映到$X$上可逆层$(\mathcal{L}, s_0, \dots, s_n)$连同生成它的$n + 1$个截面的同构类。对$s_i = \varphi^\ast x_i$我们记$\varphi^{-1}(U_i) = X_{s_i}$，此时$\varphi$由$x_j/x_i \mapsto s_j/s_i$给出。
:::

::: proof
*从态射到族。*$\mathcal{O}(1)$的截面$x_i$在$U_i$上是基。所以$x_i$生成$\mathcal{O}(1)$，它们的拉回生成$\varphi^\ast\mathcal{O}(1)$。在$\varphi^{-1}(U_i)$上，截面$s_i$是基。设$x \in X$是满足$\varphi(x) \in U_j$和$\varphi(x) \notin U_i$的点。函数$x_i/x_j$在$\varphi(x)$处不是单位，所以$s_i/s_j$在$x$处也不是单位。因此$x \notin X_{s_i}$，且$\varphi^{-1}(U_i) = X_{s_i}$。由$x_j = (x_j/x_i)x_i$得到$\varphi^\sharp(x_j/x_i) = s_j/s_i$。

*这一族决定态射。* 由最后一个公式，它决定了开集$X_{s_i}$和态射$X_{s_i} \to U_i = \operatorname{Spec} A[x_0/x_i, \dots, x_n/x_i]$。同构的族具有相同的集合和相同的商。

*每个族都能实现。* 设$(\mathcal{L}, s_0, \dots, s_n)$已给定。由@thm:aff-adjunction可知，存在$A$上的态射$\varphi_i : X_{s_i} \to U_i$，满足$x_j/x_i \mapsto s_j/s_i$。在$X_{s_i} \cap X_{s_j}$上，函数$s_j/s_i$是单位，所以$\varphi_i$和$\varphi_j$将该集合映入$U_i \cap U_j$。它们在此处一致，因为对所有$l$有$s_l/s_i = (s_l/s_j)(s_j/s_i)$。由@prop:lrs-glue-morphisms可知，它们粘合为$\varphi : X \to \mathbb{P}^n_A$。$X_{s_i}$上的基$\varphi^\ast x_i$和$s_i$给出$X_{s_i}$上的同构$\varphi^\ast\mathcal{O}(1) \to \mathcal{L}$，使得$\varphi^\ast x_i \mapsto s_i$。它们将$\varphi^\ast x_j = (s_j/s_i)\varphi^\ast x_i$映到$s_j$。所以它们在交集上一致，合成一个族的同构。
:::

我们记作$\varphi = (s_0 : \dots : s_n)$。对于$\mathcal{L} = \mathcal{O}_X$，这就是第三章的态射$[a]$。

::: example ex:lbd-not-vector (第三章的修订)
在局部环上，每个到$\mathbb{P}^n$的态射都由一个向量（@thm:schm-local-points）给出，因为每个线丛在局部环上都是自由的。在$B = \mathbb{Z}[\sqrt{-5}]$上这不成立。$\widetilde{P}$的截面$2$和$w = 1 + \sqrt{-5}$生成它，并给出一个态射$\operatorname{Spec} B \to \mathbb{P}^1_{\mathbb{Z}}$。在$D(2)$和$D(3)$上，它是@exr:schm-class-group中的态射。如果它对某个向量$a$是$[a]$，那么由定理可得$\widetilde{P} \cong \mathcal{O}$，这是错的。所以，$\mathbb{P}^n$中取值于$B$的点就是模去单位的单模向量，也就是满足$\mathcal{L} = \widetilde{P}$的族。
:::

::: example ex:lbd-twisted-cubic (扭曲三次曲线)
$\mathcal{O}(3)$中的截面$x_0^3, x_0^2x_1, x_0x_1^2, x_1^3$在$\mathbb{P}^1_A$上生成它，因为$x_0^3$是$U_0$上的基，$x_1^3$是$U_1$上的基。它们给出态射$\varphi : \mathbb{P}^1_A \to \mathbb{P}^3_A$，满足$\varphi^\ast\mathcal{O}(1) = \mathcal{O}(3)$。在$U_0$上，用$t = x_1/x_0$，它是$t \mapsto (t, t^2, t^3)$，同态$A[y_1, y_2, y_3] \to A[t]$是满射。对$U_1$同理。在由$\mathbb{P}^3_A$定义的开集$y_1 \neq 0$上，原像是$U_0 \cap U_1$。到$A[t, t^{-1}]$的同态是满射，因为$y_0/y_1 \mapsto t^{-1}$和$y_2/y_1 \mapsto t$。对$y_2 \neq 0$，同样使用$y_1/y_2$和$y_3/y_2$。所以$\varphi$是闭浸入，即基$A$上的扭曲三次曲线。

同样的方法配合次数$2$得到一个二次曲线（@fig:lbd-sections）。

如果去掉$x_0x_1^2$，其余三个部分仍生成$\mathcal{O}(3)$。到$\mathbb{P}^2_A$的态射在$x_1 = 0$附近是$t \mapsto (t, t^3)$，在$x_0 = 0$附近是$s \mapsto (s^3, s^2)$且具有$s = x_0/x_1$。其像具有尖点。如果改为去掉$x_0^3$，则三个部分在$x_1 = 0$处消失，由此族得不到从该族出发的态射。
:::

::: figure fig:lbd-sections {fig=g13-lbd-sections width=0.95}
直线上的三个截面$s_0, s_1, s_2$、$\mathcal{O}(2)$，以及到平面的态射$(s_0 : s_1 : s_2)$。左侧是这些截面的零点，每个截面有两个。右侧是像，即一条圆锥曲线。它与直线$y_i = 0$相交于$s_i$的零点所对应的两个像点。直线上的任何一点都不是这三个截面的共同零点，因为平面上不存在同时在三条直线上的点。
:::

## 自同构

::: corollary cor:lbd-automorphisms (射影空间的自同构) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
设$k$是一个域，且$n \geq 1$。每个$\mathbb{P}^n_k$在$k$上的自同构都形如$(x_0 : \dots : x_n) \mapsto (\sum_j g_{0j}x_j : \dots : \sum_j g_{nj}x_j)$，其中$g$是$k$上的可逆矩阵，且$g$在相差$k^\times$中一个因子的意义下唯一。因此，自同构群是$\operatorname{GL}_{n + 1}(k)/k^\times = \mathrm{PGL}_{n + 1}(k)$。
:::

::: proof
设$\varphi$是一个自同构。则$\varphi^\ast$是$\operatorname{Pic}(\mathbb{P}^n_k) = \mathbb{Z}$的一个自同构。所以$\varphi^\ast\mathcal{O}(1)$是$\mathcal{O}(1)$或$\mathcal{O}(-1)$。同构的拉回保持整体截面空间的维数。对$\mathcal{O}(1)$它给出$n + 1 > 0$，对$\mathcal{O}(-1)$它给出$0$（@thm:qcoh-sections）。因此$\varphi^\ast\mathcal{O}(1) \cong \mathcal{O}(1)$。固定一个同构。$\varphi^\ast x_i$的像是线性形式$\sum_j g_{ij}x_j$，它们构成线性形式空间的一组基。所以$g$可逆。另一个同构与$\mathcal{O}(1)$的自同构只差一个自同构。后者是一个整体单位，属于$k^\times$。根据定理，$\varphi$由$g$给出，且它在相差一个因子的意义下决定$g$。

反之，对于可逆的$g$，形式$\sum_j g_{ij}x_j$生成$\mathcal{O}(1)$，因为$x_j$是它们的线性组合。$g^{-1}$的态射是$g$的态射的逆。$g$与$h$的态射的复合等于矩阵乘积的态射。
:::

## 线性系统

::: definition def:lbd-linear-system (线性系统) {lean="none: the definition uses invertible sheaves, which this library has not stated yet"}
设$X$是域$k$上的一个概形。**概形$X$上的线性系**是一对$(\mathcal{L}, V)$，其中包含一个可逆层和一个有限维的$k$-子空间$V \subseteq \Gamma(X, \mathcal{L})$。若不存在$s \in V$能生成$\mathcal{L}_x$，则点$x$称为*基点*。
:::

若$V \ne 0$没有基点，则$V$的一组基$s_0, \dots, s_n$给出一个态射$X \to \mathbb{P}^n_k$。换一组基会使该态射相差$\mathbb{P}^n_k$的一个自同构。若有基点，则在基点所成闭集的补集上得到一个态射。

设$X$是$k$上的整、恰当、几何连通且几何约化的概形。则$\Gamma(X, \mathcal{O}_X) = k$（@prop:vlc-constants）。设$D$是$X$上的卡特利尔除子。对$g \in \Gamma(X, \mathcal{O}_X(D))$，$g \neq 0$，除子$D + \operatorname{div} g$是有效除子，并且它是$g$作为截面时的零点概形。两个截面给出同一个除子，当且仅当它们相差一个常数。因此，与$D$线性等价的有效除子对应于向量空间$\Gamma(X, \mathcal{O}_X(D))$中的直线。对于$\mathbb{P}^n_k$上的$dH$，这些是次数为$d$的超曲面，其中形如某些因子的因子按重数计算。

::: example ex:lbd-projection (从一点的投影)
在$\mathbb{P}^2_k$上取$\mathcal{L} = \mathcal{O}(1)$和以$x_1, x_2$为基的空间$V$。唯一的基点是$(1 : 0 : 0)$。在它之外，我们得到到$\mathbb{P}^1_k$的态射$(x_1 : x_2)$，即从该基点出发的投影。它的纤维是经过该点的直线，去掉该点本身。它不能延拓到整个平面：经过$(1 : 0 : 0)$的直线有不同的像。在@sec:lbd-blow-up中，我们用一条直线替换该点，此时它就能延拓了。
:::

::: check chk:lbd-maps
1. $\mathcal{O}(2)$的截面$x_0^2, x_0x_1, x_1^2$给出的是哪个态射$\mathbb{P}^1_k \to \mathbb{P}^2_k$？把直线$y_0 = y_2$的拉回作为除子求出来。
2. 求$\mathbb{P}^n_A$的恒等映射的一个族$(\mathcal{L}, s_0, \dots, s_n)$，以及取值为$(1 : 0 : \dots : 0)$的常值映射的一个族。
3. $\operatorname{Spec}\mathbb{Z}$上$\mathcal{O}$的两个截面$f, g$给出到$\mathbb{P}^1_{\mathbb{Z}}$的一个态射。整数$f$和$g$需满足什么条件？$(f, g)$和$(f', g')$何时给出相同的态射？
4. 求经过$(1 : 0 : 0)$、$(0 : 1 : 0)$和$(0 : 0 : 1)$的圆锥曲线所成线性系的基点，并求它的一组基。
:::
