---
title: 加法范畴
---

本节为每个态射集合赋予阿贝尔群结构。具有这种结构的范畴是预加法范畴。在预加法范畴中，有限积也是余积，这个对象是双积。具有零对象和双积的预加法范畴是加法范畴，其中双积之间的态射是态射矩阵。

## 预加法范畴

阿贝尔群的两个同态$f, g \colon A \to B$有和$(f + g)(x) = f(x) + g(x)$，和仍是同态。有了这个和，$\operatorname{Hom}(A, B)$是阿贝尔群，其零元是零映射。复合对和分配：$h \circ (f + g) = h \circ f + h \circ g$和$(f + g) \circ k = f \circ k + g \circ k$。

::: definition def:abc-preadditive (预加法范畴)
一个**预加法范畴**是这样一个范畴$\mathcal{C}$，其中每个集合$\operatorname{Hom}(X, Y)$都带有阿贝尔群结构，且复合是双线性的：对所有态射$k \colon W \to X$、$f, g \colon X \to Y$和$h \colon Y \to Z$，
$$ h \circ (f + g) = h \circ f + h \circ g , \qquad (f + g) \circ k = f \circ k + g \circ k . $$
:::

::: lean def:abc-preadditive
:::

双线性给出 $h \circ 0 = 0$ 和 $0 \circ k = 0$，以及 $h \circ (-f) = -(h \circ f)$。以下是三个实例。

1. 范畴$\mathsf{Ab}$、$\mathsf{Mod}_R$和$\mathsf{Vect}_K$是预加法范畴，其加法是逐点相加同态。对交换环$R$，每个$\operatorname{Hom}(M, N)$甚至是$R$-模（@prop:modh-hom-module）。
2. 范畴$\mathrm{Mat}_K$是预加法的：$n \times m$矩阵在矩阵加法下构成阿贝尔群，且矩阵乘法是双线性的。
3. 一个环$R$是只有一个对象$\ast$的预加法范畴。态射$\ast \to \ast$就是$R$的元素，复合$a \circ b$是乘积$ab$，和是$R$中的和。只有一个对象的预加法范畴的公理就是环的公理。

预加法范畴不一定有零对象，单对象环$\mathbb{Z}$就是一例。若有零对象，其零态射就是各群$\operatorname{Hom}(X, Y)$的零元。对象$Z$是初始对象当且仅当它是终对象，此时它是零对象。事实上，$Z$是初始对象当且仅当每个群$\operatorname{Hom}(Z, Y)$只有一个元素。这当且仅当$1_Z = 0$成立，因为$f = f \circ 1_Z$且$f \circ 0 = 0$。同样的检验$1_Z = 0$当且仅当$Z$是终对象时成立。

## 双积

在$\mathsf{Ab}$中，直和$A \oplus B$具有投影$p_1(a, b) = a$和$p_2(a, b) = b$，以及注入$i_1(a) = (a, 0)$和$i_2(b) = (0, b)$。通过投影，它是积；通过注入，它是余积（@def:lim-product）。五个方程关联了四个映射。在一个预加法范畴$\mathcal{C}$中，对象$A$和$B$的**双积**是对象$A \oplus B$，带有映射$i_1 \colon A \to A \oplus B$、$i_2 \colon B \to A \oplus B$、$p_1 \colon A \oplus B \to A$和$p_2 \colon A \oplus B \to B$，使得
$$ p_1 i_1 = 1_A , \quad p_2 i_2 = 1_B , \quad p_2 i_1 = 0 , \quad p_1 i_2 = 0 , \quad i_1 p_1 + i_2 p_2 = 1_{A \oplus B} . $$
$n$个对象$A_1, \dots, A_n$的双积是一个对象，带有反向的态射$i_j \colon A_j \to A_1 \oplus \dots \oplus A_n$和$p_j$，且当$k = j$时$p_k i_j = 1$，当$k \ne j$时$p_k i_j = 0$，以及$\sum_j i_j p_j = 1$。对$n = 0$，最后一个方程即$1 = 0$，所以零个对象的双积是零对象。@fig:abc-biproduct展示了两个对象的双积的四个映射。

::: figure fig:abc-biproduct {fig=f6-abc-biproduct width=0.95}
两个对象的双积及其四个映射，以及$\mathsf{Ab}$中$\mathbb{Z} \oplus \mathbb{Z}$的同样四个映射。左图：对象$A$、$A \oplus B$和$B$，注入$i_1$、$i_2$和投影$p_1$、$p_2$。方程$p_1 \circ i_1 = 1$、$p_2 \circ i_2 = 1$、$p_2 \circ i_1 = 0$、$p_1 \circ i_2 = 0$和$i_1 \circ p_1 + i_2 \circ p_2 = 1$使$A \oplus B$既是积又是余积。右图：$\mathbb{Z} \oplus \mathbb{Z} = \mathbb{Z}^2$的四个映射，用整数矩阵表示。程序以整数矩阵的乘积来检验这五个方程。它还检验投影和注入在所有从$\mathbb{Z}$到$\mathbb{Z}$、元素取$-3$到$3$的映射上给出积和余积。
:::

::: theorem thm:abc-biproduct (双积是积与余积)
设$\mathcal{C}$为一个预加法范畴，$A$和$B$为对象。

1. 如果 $(A \oplus B, i_1, i_2, p_1, p_2)$ 是双积，那么 $(A \oplus B, p_1, p_2)$ 是积，$(A \oplus B, i_1, i_2)$ 是余积，它们都是 $A$ 和 $B$ 的。
2. 若$(P, p_1, p_2)$是$A$与$B$的乘积，设$i_1 \colon A \to P$和$i_2 \colon B \to P$为具有$p_1 i_1 = 1$、$p_2 i_1 = 0$、$p_1 i_2 = 0$和$p_2 i_2 = 1$的态射。则$(P, i_1, i_2, p_1, p_2)$是一个双积。对余积而言，也有类似的陈述。
:::

::: proof
第一部分，设$f_1 \colon X \to A$和$f_2 \colon X \to B$，令$u = i_1 f_1 + i_2 f_2$。则$p_1 u = p_1 i_1 f_1 + p_1 i_2 f_2 = f_1 + 0 = f_1$，同理$p_2 u = f_2$。若$v \colon X \to A \oplus B$也满足$p_1 v = f_1$和$p_2 v = f_2$，则
$$ v = (i_1 p_1 + i_2 p_2) v = i_1 f_1 + i_2 f_2 = u . $$
所以$A \oplus B$是积。预加法范畴和双积的公理把态射全部反向、并把$i_k$与$p_k$互换后不变。因此对偶论证把$u = g_1 p_1 + g_2 p_2$换成$g_1 \colon A \to Y$和$g_2 \colon B \to Y$，表明$A \oplus B$是余积。

第二部分，四个方程$p_k i_j$由$i_1$和$i_2$的选取成立。令$e = i_1 p_1 + i_2 p_2$。则$p_1 e = p_1 i_1 p_1 + p_1 i_2 p_2 = p_1$，同理$p_2 e = p_2$。恒等态射$1_P$也满足$p_1 1_P = p_1$和$p_2 1_P = p_2$。由积的泛性质的唯一性，$e = 1_P$。对偶论证证明余积的情形。
:::

::: lean thm:abc-biproduct
:::

所以在预加法范畴中，同一对象的有限积和有限余积是同一个对象。在$\mathsf{Ab}$中，积$A \times B$和直和$A \oplus B$一致，如 A3 所示。在$\mathsf{Grp}$中，积$G \times H$和自由积$G \ast H$不同，且@exr:abc-grp-not-additive表明$\mathsf{Grp}$没有预加法结构。@exr:abc-prove-biproduct不用对偶性写出了第一部分关于余积的那一半。

## 加法范畴与加法函子

::: definition def:abc-additive (加法范畴和加法函子)
**加法范畴**是具有零对象且每两个对象都有双积的预加法范畴。预加法范畴之间的函子$F \colon \mathcal{C} \to \mathcal{D}$是**加法函子**，如果对$\mathcal{C}$的所有态射$f, g \colon X \to Y$都有$F(f + g) = F(f) + F(g)$。
:::

::: lean def:abc-additive
:::

由对对象个数归纳可知，加法范畴对任意有限族对象都有双积。加法函子保持双积的五个方程，因为这些方程只用到复合、和、零态射和恒等态射。所以它把每个双积映为双积。它还把零态射映为零态射，因为$F(0) = F(0 + 0) = F(0) + F(0)$。下面是三个加法范畴的例子。

1. 范畴$\mathsf{Ab}$、$\mathsf{Mod}_R$和$\mathsf{Vect}_K$，以直和作为双积（@def:modh-direct-sum）。
2. 范畴$\mathrm{Mat}_K$。$m$和$n$的双积是$m + n$，其中$i_1$是$(m + n) \times m$矩阵$\left(\begin{smallmatrix} I_m \\ 0 \end{smallmatrix}\right)$，$p_1$是$m \times (m + n)$矩阵$\left(\begin{smallmatrix} I_m & 0 \end{smallmatrix}\right)$。
3. $\mathsf{Ab}$的满子范畴：有限秩自由阿贝尔群构成的满子范畴，以及有限阿贝尔群构成的满子范畴。它们都包含$0$，且对直和封闭。

三个加法函子的例子如下。

1. 对于预加法范畴 $\mathcal{C}$ 中的对象 $X$，同态函子 $\operatorname{Hom}(X, -)$ 是一个加法函子 $\mathcal{C} \to \mathsf{Ab}$，因为 $(f + g) \circ h = f \circ h + g \circ h$。$\operatorname{Hom}(-, X) \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Ab}$ 也是如此。
2. 对于阿贝尔群$B$，函子$- \otimes B \colon \mathsf{Ab} \to \mathsf{Ab}$是可加的，因为$(f + g) \otimes 1 = f \otimes 1 + g \otimes 1$。函子$A \mapsto A / 2A$是可加的，并且它同构于$- \otimes \mathbb{Z}/2$。
3. 遗忘函子 $\mathsf{Mod}_R \to \mathsf{Ab}$ 是可加的，因为它不改变同态的和。

从$\mathsf{Ab}$到$A \mapsto A \oplus A$的函子是加法函子，而忘掉群结构的函子$\mathsf{Ab} \to \mathsf{Set}$根本不是预加法范畴之间的函子。加法范畴之间保持双积的函子是加法函子，因为$f + g$是对角映射、矩阵$\left(\begin{smallmatrix} f & 0 \\ 0 & g \end{smallmatrix}\right)$和余对角线的复合$X \to X \oplus X \to Y \oplus Y \to Y$。

## 态射的矩阵

一个同态 $f \colon \mathbb{Z}^2 \to \mathbb{Z}^3$ 由一个 $3 \times 2$ 整数矩阵给出，且每个元素是一个同态 $\mathbb{Z} \to \mathbb{Z}$。@fig:abc-matrices 提取双积的注入和投影的元素。

::: figure fig:abc-matrices {fig=f6-abc-matrices width=0.95}
$\mathsf{Ab}$中的一个态射$f \colon \mathbb{Z}^2 \to \mathbb{Z}^3$是一个$3 \times 2$阶的态射矩阵，其元素为$\mathbb{Z} \to \mathbb{Z}$，复合就是矩阵的乘积。左图：元素$f_{ij} = p_i \circ f \circ i_j \colon \mathbb{Z} \to \mathbb{Z}$是单射$i_j$、映射$f$和投影$p_i$的复合。右图：对$f$与行$(1, 2)$、$(0, 3)$、$(4, -1)$，以及$g \colon \mathbb{Z}^3 \to \mathbb{Z}$与行$(1, -1, 2)$，复合$g \circ f$是行$(9, -3)$。程序对每个$f_{ij}$验证$p_i \circ f \circ i_j$，并对$\mathbb{Z}^2$中所有元素取自$-3$到$3$的$x$验证$g(f(x)) = 9 x_1 - 3 x_2$。
:::

::: proposition prop:abc-matrices (双积之间的态射是矩阵。)
设$\mathcal{C}$为加法范畴，$A = A_1 \oplus \dots \oplus A_n$和$B = B_1 \oplus \dots \oplus B_m$为双积。对$f \colon A \to B$定义$f_{ij} = p_i f i_j \colon A_j \to B_i$。那么
$$ f = \sum_{i = 1}^{m} \sum_{j = 1}^{n} i_i f_{ij} p_j , $$
于是$f \mapsto (f_{ij})$是从$\operatorname{Hom}(A, B)$到元素在$f_{ij} \in \operatorname{Hom}(A_j, B_i)$中的$m \times n$阶矩阵的双射。它把$f + g$映为$(f_{ij} + g_{ij})$。对$g \colon B \to C = C_1 \oplus \dots \oplus C_l$，复合的元素是$(g f)_{kj} = \sum_i g_{ki} f_{ij}$。
:::

::: proof
在$f$的两边同时插入$1_B = \sum_i i_i p_i$和$1_A = \sum_j i_j p_j$。双线性性给出$f = \sum_{i, j} i_i (p_i f i_j) p_j$，即显示的公式。因此，矩阵的元素决定了$f$。反之，对于任意矩阵$(h_{ij})$，映射$h = \sum_{i, j} i_i h_{ij} p_j$具有$p_k h i_l = h_{kl}$，因为$p_k i_i = 0$对$i \ne k$成立，且$p_j i_l = 0$对$j \ne l$成立。所以该映射是双射。和是逐项进行的，由双线性性得出。对于复合，
$$ (g f)_{kj} = p_k g f i_j = p_k g \Big( \sum_i i_i p_i \Big) f i_j = \sum_i g_{ki} f_{ij} . $$
:::

::: lean prop:abc-matrices
:::

在$\mathsf{Ab}$中取$A_j = B_i = \mathbb{Z}$，每个$f_{ij}$都是乘以一个整数，而@prop:abc-matrices给出$f$的整数矩阵（@prop:modh-free-matrices）。双积映射本身也是矩阵：$i_1 = \left(\begin{smallmatrix} 1 \\ 0 \end{smallmatrix}\right)$和$p_1 = \left(\begin{smallmatrix} 1 & 0 \end{smallmatrix}\right)$。对环$R$和模$M$，$M^n$的自同态是环$\operatorname{End}(M)$上的$n \times n$阶矩阵。对$M = R$，当映射从左边作用时，这个环是$R^{\mathrm{op}}$，A4中的矩阵就恢复出来了。

::: check chk:abc-additive
1. 在$\mathsf{Ab}$中，写出双积$\mathbb{Z}/2 \oplus \mathbb{Z}/3$的四个映射，并验证五个方程。
2. 设$f \colon A \oplus B \to A \oplus B$的矩阵为$\left(\begin{smallmatrix} 1 & h \\ 0 & 1 \end{smallmatrix}\right)$，且具有$h \colon B \to A$。求$f$的逆矩阵。
3. 环$\mathbb{Z}$作为只有一个对象的范畴，是一个加法范畴吗？
:::
