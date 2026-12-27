---
title: 中心化子与共轭类
---

哪些元素与给定的环面$S \subseteq G$可交换？它们构成中心化子$Z_G(S)$，是一个闭子群。在下一个证明中，把一个环面和一个元素合起来放进同一个极大环面。

::: theorem thm:mtor-centralizer (环面的中心化子) {lean="none: the proof needs the conjugacy of maximal tori, which this library has not stated yet"}
设$G$为紧致连通李群，并设$S \subseteq G$为环面。

1. 如果$x \in G$与$S$的每个元素可交换，那么$G$的某个极大环面包含$S$和$x$。
2. $Z_G(S)$是连通的。它是$G$的包含$S$的极大环面的并。
3. 如果$T$是极大环面，则$Z_G(T) = T$。所以$W$中只有单位元能逐个固定$T$的元素。
:::

::: proof
*第1部分。* 设$A$为由$S$和$x$生成的群的闭包。它是紧致阿贝尔李群，但未必连通。它的单位连通分支$A_0$是环面，且包含$S$。商群$A/A_0$是有限的，因为$A_0$的陪集是开集。$x^kA_0$的陪集的并是有限个闭集的并，所以是闭集。它包含$S$和$x$，所以它就是$A$。因此$A/A_0$是循环群，且$x$的类生成它。设$m$为其阶。所以$x^m \in A_0$。

设$t_0$是$A_0$的拓扑生成元。元素$t_0x^{-m}$在环面$A_0$中。由于$\exp$把$A_0$的李代数满射到$A_0$上，存在$a \in A_0$使$a^m = t_0x^{-m}$成立。令$y = xa$。则$y^m = x^ma^m = t_0$。设$B$为$y$的幂所成集合的闭包。它包含$t_0$的幂，所以包含$A_0$。特别地，$a \in B$，于是$x = ya^{-1} \in B$。由@thm:mtor-conjugacy，元素$y$属于$G$的某个极大环面。该环面是闭的，所以包含$B$，也随之包含$S$和$x$。

*第二部分.* 根据第一部分，每个$x \in Z_G(S)$位于一个包含$S$的最大圆圈子群中。包含$S$的最大圆圈子群是阿贝尔群，因此它位于$Z_G(S)$中。它连通且包含$e$。若干个有公共点的连通集的并集是连通的。

*第三部分.* 唯一包含 $T$的最大环面是 $T$。如果 $nT \in W$保持 $T$中的每一个元素，则 $n \in Z_G(T) = T$。
:::

对于$G$中的一个元素，其中心化子可以有多个连通分支。

::: example ex:mtor-centralizer-so3 (一个不连通的中心化子群)
设$s = \operatorname{diag}(-1, -1, 1) \in SO(3)$，即绕$z$轴旋转$180^\circ$。一个旋转与$s$可交换，当且仅当它保持$s$的特征子空间，即平面$z = 0$和$z$轴。所以$Z_G(s)$是群$N(T)$，由@ex:mtor-weyl-su2组成。它同构于$O(2)$，且有两个连通分支。在这个定理中，$S$是环面，而群$\{I, s\}$不是环面。
:::

## 环面中的共轭元

::: proposition prop:mtor-conjugate-in-t (极大环面内的共轭) {lean="none: the proof needs the conjugacy of maximal tori, which this library has not stated yet"}
设$s, t \in T$在$G$中共轭。则存在$w \in W$，使$t = ws$成立。
:::

::: proof
设$t = gsg^{-1}$。环面$T$包含$s$，所以$T \subseteq Z_G(s)$。对$u \in T$，元素$g^{-1}ug$与$g^{-1}tg = s$可交换。所以$g^{-1}Tg \subseteq Z_G(s)$也成立。设$K$是$Z_G(s)$的单位连通分支。它是紧致连通李群。两个环面都是连通的，所以都在$K$中。它们在$G$中是极大的，因此在$K$中也是极大的。由@thm:mtor-conjugacy，对群$K$，存在$h \in K$使得
$$ h(g^{-1}Tg)h^{-1} = T . $$ {#eq:mtor-two-tori}
令$n = gh^{-1}$。由@eq:mtor-two-tori得$nTn^{-1} = g(h^{-1}Th)g^{-1} = g(g^{-1}Tg)g^{-1} = T$，所以$n \in N(T)$。由于$h$与$s$可交换，有$nsn^{-1} = gsg^{-1} = t$。
:::

该证明对以集合$M \subseteq T$代替$s$的情形同样成立：若$gMg^{-1} \subseteq T$，则存在$n \in N(T)$，使$nmn^{-1} = gmg^{-1}$对所有$m \in M$成立。这里$K$是$Z_G(M)$的单位连通分支。

::: corollary cor:mtor-classes (共轭类的空间) {lean="none: the proof needs the conjugacy of maximal tori, which this library has not stated yet"}
每个共轭类$G$在$T$中对应一个$W$的轨道。将轨道$Wt$映射到类$t$的映射，是$T/W$到$G$的共轭类空间的一个同胚。
:::

::: proof
第一个命题是@thm:mtor-conjugacy加上@prop:mtor-conjugate-in-t。因此，这个映射是双射。两个空间都具有商拓扑。$T$在$G$中的包含映射是连续的，所以该映射是连续的。设$F \subseteq T$是闭集且在$W$下不变。与$F$相交的类的并集是紧集$G \times F$在$(g, t) \mapsto gtg^{-1}$下的像。因此它是紧的，并且在$G$中是闭集。故该映射将闭集映为闭集，其逆映射也是连续的。
:::

一个在$G$上、在共轭类上为常数的函数，等同于一个在$T$上、$W$保持的函数。对于$SO(3)$，空间$T/W$是角度的线段$0 \le \theta \le \pi$。其左端是中心元$e$。其右端是旋转$180^\circ$的共轭类，这些旋转不是中心元。

::: example ex:mtor-su3-triangle ($SU(3)$的三角形)
设 $t = \operatorname{diag}(e^{i\theta_1}, e^{i\theta_2}, e^{i\theta_3}) \in SU(3)$。威耳群置换三个分量。我们断言，每一类恰好有一个由角度描述的形式。
$$ \theta_1 \ge \theta_2 \ge \theta_3 \ge \theta_1 - 2\pi , \qquad \theta_1 + \theta_2 + \theta_3 = 0 . $$ {#eq:mtor-alcove}
把所有满足$e^{i\theta}$是$t$中元素的实数$\theta$写成一个不增序列$(\theta_i)_{i \in \mathbb{Z}}$，每个数按该元素出现的次数出现。那么$\theta_{i+3} = \theta_i - 2\pi$。满足这些不等式的三元组是这个序列中连续的三项。向右移一位，$\theta_i$就被替换为$\theta_i - 2\pi$，所以总和减少$2\pi$。总和是$2\pi$的倍数，因为$\det t = 1$。所以这些三元组中恰好有一个的总和为$0$。

条件@eq:mtor-alcove描述了平面上的一个三角形$\theta_1 + \theta_2 + \theta_3 = 0$。在顶点处，三个不等式中有两个成立为等式。这些顶点是
$$ (0, 0, 0) , \qquad \big( \tfrac{2\pi}3, \tfrac{2\pi}3, -\tfrac{4\pi}3 \big) , \qquad \big( \tfrac{4\pi}3, -\tfrac{2\pi}3, -\tfrac{2\pi}3 \big) . $$ {#eq:mtor-corners}
他们属于$\omega = e^{2\pi i/3}$，$I$，$\omega I$和$\omega^2I$。因此对于$SU(3)$，角上的元素是中心的元素（@fig:mtor-su3）。$SO(3)$的例子表明，这并非对所有群都成立。
:::

::: figure fig:mtor-su3 {fig=g12-mtor-su3 width=0.95}
$T/W$是平面中角之和为$0$的$SU(3)$所构成的空间。除去边界，六边形对$T$的每个元素都有一个点。它由阴影三角形的六个像组成，每个$W$的元素对应一个。右边是三角形及其三个顶点。中间的点是$\operatorname{diag}(\omega, 1, \omega^2)$的类，在边上两个特征值相等。
:::

::: check chk:mtor-centralizers
1. 求 torus $S = \{ \operatorname{diag}(z, z, 1) \}$ 在 $U(3)$ 中的中心化子。
2. 三角形@eq:mtor-alcove中，哪些元素属于$SU(3)$类，且迹为$0$的点是？
3. $\operatorname{diag}(i, 1)$与$\operatorname{diag}(1, i)$在$U(2)$中是否共轭？在一个是环面的群$G = T$中，两个元素在什么情况下是共轭的？
:::
