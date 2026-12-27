---
title: 阶为12
---

有四个阶为12的群是熟悉的。它们是循环群$\mathbb{Z}/12$、直积$\mathbb{Z}/2 \times \mathbb{Z}/6$、正六边形的对称群$D_6$，以及正四面体的旋转群，第二章已把它认作$A_4$（@sec:cos-converse）。第五个群不那么熟悉。第七章把它构造为半直积$\mathbb{Z}/3 \rtimes \mathbb{Z}/4$（@ex:sdp-order-12）。@fig:cls-profiles-twelve表明这五个群的特征谱两两不同。

::: figure fig:cls-profiles-twelve {fig=a3-cls-profiles-twelve width=0.75}
五个阶为12的群的特征谱。每行是一个群，每列是一个阶$d$；圆盘表示阶为$d$的元素的个数，面积与个数成正比。蓝色的行表示阿贝尔群。只有$\mathrm{Dic}_3$有阶为4的元素而不是循环群。
:::

## 二循环群

::: definition def:cls-dicyclic (二循环群)
**二循环群** $\mathrm{Dic}_3$是半直积$\mathbb{Z}/3 \rtimes_\varphi \mathbb{Z}/4$，其中$\varphi_1(x) = -x$。在它里面，$b = (1, 0)$的阶为3，$y = (0, 1)$的阶为4，且$y b y^{-1} = b^{-1}$。每个元素都可写成$b^i y^j$，其中$0 \leq i < 3$且$0 \leq j < 4$。
:::

元素$y^2$作用于$\langle b \rangle$的方式为$\varphi_2 = \varphi_1^2$，这是恒等变换。因此$y^2$与$b$可交换，且与$y$可交换，它位于中心。它是唯一阶为2的元素：一个阶为4的元素$b^i y^j$满足$j$为奇数，一个阶为6的元素满足$j = 2$和$i \neq 0$。因此$\mathrm{Dic}_3$的类型为$1{:}1 \ 2{:}1 \ 3{:}2 \ 4{:}6 \ 6{:}2$。中心是$\{e, y^2\}$，商群是一个阶为6的非交换群，故为$S_3$。

@fig:cls-dicyclic画出了$\mathrm{Dic}_3$关于生成元$b$和$y$的凯莱图。$\langle b \rangle$的四个陪集都是三角形。右乘$b$时，陪集$\langle b \rangle$和$\langle b \rangle y^2$的三角形朝一个方向转，另外两个三角形朝相反方向转，因为$b^i y b = b^{i - 1} y$。

::: figure fig:cls-dicyclic {fig=a3-cls-dicyclic width=0.6}
$\mathrm{Dic}_3$关于生成元$b$（蓝色箭头）和$y$（橙色箭头）的凯莱图。四个各含三个点的组是陪集$\langle b \rangle y^j$。橙色箭头绕成三个环，沿每个环走四步回到原处，因为$y^4 = e$。
:::

元素$a = b y^2$的阶为6，它与$x = y$满足$x^2 = y^2 = a^3$和$x a x^{-1} = a^{-1}$。因此按冯·迪克定理，$\mathrm{Dic}_3$是$\langle a, x \mid a^6, \ x^2 = a^3, \ x a x^{-1} = a^{-1} \rangle$的商群。把$a^4$、$x^2 = a^2$换作$a^6$、$x^2 = a^3$，同样的关系给出$Q_8$（@exr:pres-quaternion）。对每个$n \geq 2$，关系$a^{2n}$、$x^2 = a^n$和$x a x^{-1} = a^{-1}$定义了一个阶为$4n$的群，即二循环群$\mathrm{Dic}_n$，且$\mathrm{Dic}_2 = Q_8$。

## 分类

我们需要一个关于$S_4$的事实。

::: lemma lem:cls-s4-twelve (S4 中阶为 12 的子群)
$S_4$中唯一的阶为12的子群是$A_4$。
:::

::: proof
设$H \leq S_4$，且$|H| = 12$。它的指数为2，所以它包含$S_4$中每个元素的平方（@lem:cos-index-two-squares）。3-轮换$c$的阶为3，所以$c = c^4 = (c^2)^2$是一个平方。$(1\ 2\ 3\ 4)$的平方是$(1\ 3)(2\ 4)$，同样地$(1\ 2)(3\ 4)$和$(1\ 4)(2\ 3)$是4-轮换的平方。因此$H$包含$e$，即八个3-轮换和三个不相交对换的乘积。这些是12个偶元素，所以$H = A_4$。
:::

::: theorem thm:cls-order-twelve (阶为12的群)
每个阶为12的群都同构于下列群中恰好一个：
$$ \mathbb{Z}/12, \qquad \mathbb{Z}/2 \times \mathbb{Z}/6, \qquad A_4, \qquad D_6, \qquad \mathrm{Dic}_3 . $$
:::

::: proof
@fig:cls-profiles-twelve中的特征谱两两不同，所以这五个群中没有两个同构。设$|G| = 12 = 2^2 \cdot 3$。由@thm:syl-third知，Sylow 3-子群的个数$n_3$整除4且模3余1，所以$n_3 = 1$或$n_3 = 4$。

*情形$n_3 = 1$.* Sylow 3-子群$N$是正规的，阶为4的Sylow 2-子群$H$与它的交是$\{e\}$，所以$H$是补群，且$G \cong \mathbb{Z}/3 \rtimes_\varphi H$（@thm:sdp-internal-semidirect）。由@prop:cls-p-squared，$H$是$\mathbb{Z}/4$或$\mathbb{Z}/2 \times \mathbb{Z}/2$，且$\varphi$是从$H$到$\operatorname{Aut}(\mathbb{Z}/3) = \{x \mapsto x, \ x \mapsto -x\}$的同态。@ex:sdp-order-12逐一讨论了各种选择。当$H = \mathbb{Z}/4$时，平凡同态$\varphi$给出$\mathbb{Z}/12$，而$\varphi_1(x) = -x$给出$\mathrm{Dic}_3$。当$H = \mathbb{Z}/2 \times \mathbb{Z}/2$时，平凡同态$\varphi$给出$\mathbb{Z}/3 \times \mathbb{Z}/2 \times \mathbb{Z}/2 \cong \mathbb{Z}/2 \times \mathbb{Z}/6$，其余三个选择都给出$D_6$。

*情形 $n_3 = 4$。* 设 $P_1, \dots, P_4$ 为 Sylow 3-子群。$G$ 通过共轭作用在它们之上，这给出了同态 $\psi : G \to S_4$。由 @thm:syl-second，该作用有一个轨道，因此 $P_1$ 的稳定子 $N_G(P_1)$ 的指数为 4，并且它的阶为 3。它包含 $P_1$，所以它等于 $P_1$，对每个 $P_i$ 也是如此。$\psi$ 的核固定每个 $P_i$，所以它位于 $P_1 \cap P_2$ 中，即 $\{e\}$，因为两个不同的 3 阶子群只在 $e$ 中相交。所以 $\psi$ 是单射，且 $G$ 同构于它的像，即 $S_4$ 中一个 12 阶子群。由 @lem:cls-s4-twelve，该像为 $A_4$。
:::

第二种情况给出了关于$A_4$更多的信息。它的四个Sylow 3-子群共含八个阶为3的元素，其余四个元素组成唯一的Sylow 2-子群$\{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$。在@fig:cls-tetrahedron-a4的四面体中，Sylow 3-子群是绕四条轴的旋转，这些轴分别经过一个顶点和对面面的中心。阶为2的元素是绕三条轴的半周旋转，这些轴经过相对棱的中点。

::: figure fig:cls-tetrahedron-a4 {fig=a3-cls-tetrahedron-a4 width=0.9}
$A_4$作为正四面体的旋转群。(a) 经过一个顶点和对面面中心的轴；转角$120^\circ$和$240^\circ$的阶为3，四条这样的轴给出八个元素。(b) 经过两条相对棱中点的轴；半周旋转的阶为2，三条这样的轴给出三个元素。
:::

所以，五个阶为12的群按$n_3$分成两组。其中四个群的Sylow 3-子群是正规的，它们由这个子群和一个阶为4的群构成。在$A_4$中，正规的是Sylow 2-子群，且$A_4 \cong (\mathbb{Z}/2 \times \mathbb{Z}/2) \rtimes \mathbb{Z}/3$，其中一个3-轮换置换三个阶为2的元素。

::: check chk:cls-order-twelve
1. 在$D_6$中找出一个阶为6的元素，并证明$D_6$没有阶为4的元素。
2. 设$G = \mathbb{Z}/3 \rtimes \mathbb{Z}/4$如@def:cls-dicyclic所示。计算$(b y)^2$及$b y$的阶。
3. 阶为12的五个群中，哪些有正规的Sylow 2-子群？
:::
