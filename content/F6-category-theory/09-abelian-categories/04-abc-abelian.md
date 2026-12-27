---
title: 阿贝尔范畴
---

本节定义阿贝尔范畴：它是一个具有核与余核的加法范畴，其中每个单态射都是某个核，每个满态射都是某个余核。于是每个态射都通过其余像和像分解，而主定理说两者之间的映射是同构。这就是不含元素的第一个同构定理。自由阿贝尔群和拓扑阿贝尔群给出的是加法范畴，但不是阿贝尔范畴。

## 定义

在$\mathsf{Ab}$中，单射同态$m \colon A \to B$是商映射$B \to B / m(A)$的核，而满射同态$e \colon A \to C$是其核包含的余核。在$\mathsf{Grp}$中，第一个命题不成立：非正规子群的包含是单态，但它不是任何同态的核。

::: definition def:abc-abelian (阿贝尔范畴)
一个**阿贝尔范畴**是满足$\mathcal{A}$的加法范畴。

1. $\mathcal{A}$中的每一个态射都有核和余核。
2. 每个$\mathcal{A}$的单射都是其余核的核。
3. 每个$\mathcal{A}$的满射都是其核的上核。
:::

::: lean def:abc-abelian
:::

如果单射 $m$ 是某个态射 $g$ 的核，那么它也是其余核 $c$ 的核。确实 $g m = 0$，因此 $g = v c$，且每个满足 $c h = 0$ 的 $h$ 都满足 $g h = v c h = 0$，因此 $h$ 可以通过 $m$。所以条件 2 表示每个单射都是某个态射的核。条件 2 和条件 3 互为对偶，而阿贝尔范畴的反范畴也是阿贝尔的（@def:cat-opposite）。

在阿贝尔范畴中，既是单态射又是满态射的态射是同构。设$f \colon X \to Y$既是单态射又是满态射。其余核$c \colon Y \to C$满足$c f = 0 = 0 f$，所以$c = 0$。余核是满态射，而$1_C c = 0 = 0 c$，因此$1_C = 0$，$C$是零对象，且$c$是态射$Y \to 0$。由条件2，$f$是$Y \to 0$的核。恒等态射$1_Y$是$Y \to 0$的另一个核，所以$f = 1_Y u$对某个同构$u$成立，且$f$是同构。在$\mathsf{Ring}$中，包含映射$\mathbb{Z} \to \mathbb{Q}$既是单态射又是满态射，但不是同构，不过$\mathsf{Ring}$不是加法范畴。

## 余像和像

设$\mathcal{A}$是具有核与余核的加法范畴，设$f \colon X \to Y$的核为$k \colon \ker f \to X$，余核为$c \colon Y \to \operatorname{coker} f$。$f$的**余像**是$k$的余核$q \colon X \to \operatorname{coim} f$。$f$的像是$c$的核$i \colon \operatorname{im} f \to Y$。由于$f k = 0$，存在唯一的$f' \colon \operatorname{coim} f \to Y$满足$f = f' q$。于是$c f' q = c f = 0$，且$q$是满态射，所以$c f' = 0$。因此存在唯一的$\bar f \colon \operatorname{coim} f \to \operatorname{im} f$使$f' = i \bar f$，而
$$ f = i \, \bar f \, q . $$
@fig:abc-coimage-image展示了这种分解，以及有限循环群之间的一个映射。

::: figure fig:abc-coimage-image {fig=f6-abc-coimage-image width=0.95}
每个态射都通过其余像和像分解，而在阿贝尔范畴中，两者之间的映射是同构。左图：对于$f \colon A \to B$，余像是核$\ker f \to A$的余核，像则是余核$B \to \operatorname{coker} f$的核。虚线映射$\bar f \colon \operatorname{coim} f \to \operatorname{im} f$是使图交换的唯一映射。右图：映射$f \colon \mathbb{Z}/12 \to \mathbb{Z}/8$，其中$f(x) = 2x$。其核$\langle 4 \rangle = \{0, 4, 8\}$有$3$个元素，其余像和像$\langle 2 \rangle = \{0, 2, 4, 6\}$各有$4$个元素，其余核有$2$个元素。程序验证$f$是良定义的，列出这四个群，并验证$\bar f$把$\langle 4 \rangle$的$4$个陪集一对一地映到$\langle 2 \rangle$的$4$个元素上。
:::

::: theorem thm:abc-coimage-image (余像和像)
设$\mathcal{A}$是一个每个态射都有核和余核的加法范畴。则$\mathcal{A}$是阿贝尔范畴当且仅当对每个态射$f$，映射$\bar f \colon \operatorname{coim} f \to \operatorname{im} f$是同构。
:::

::: proof
设$\mathcal{A}$是阿贝尔范畴，并沿用上面的记号。先证$f' = i \bar f$是单态射。由@prop:abc-mono-kernel，只需证明每个满足$f' g = 0$的$g \colon W \to \operatorname{coim} f$都是$0$。设$e \colon \operatorname{coim} f \to E$是$g$的余核。由于$f' g = 0$，可得$f' = h e$，其中$h \colon E \to Y$为某态射。复合$e q$是满态射，所以由条件3，它是其核$m \colon M \to X$的余核。现在$f m = h e q m = 0$，所以$m = k u$，其中$u$为某态射，且$q m = q k u = 0$。于是$q$通过$m$的余核$e q$分解：$q = v e q$，其中$v \colon E \to \operatorname{coim} f$为某态射。由于$q$是满态射，$v e = 1$。于是$e v e = e$，而$e$是满态射，所以$e v = 1$。因此$e$是同构，而$e g = 0$给出$g = 0$。

对偶的论证表明$\bar f q$是满态射。由于$i \bar f$是单态射，$\bar f$是单态射；又由于$\bar f q$是满态射，$\bar f$是满态射。根据@def:abc-abelian后的注记，$\bar f$是同构。

反之，假设每个 $\bar f$ 都是同构，且设 $m \colon X \to Y$ 为单射。由 @prop:abc-mono-kernel 知其核为 $0 \to X$。恒等映射 $1_X$ 是 $0 \to X$ 的余核，因此我们可以取 $q = 1_X$。然后 $m = i \bar m$ 且 $\bar m$ 为同构。由于 $i$ 是 $m$ 的余核 $c$ 的核，因此 $m = i \bar m$ 也是其核。所以条件 2 成立，条件 3 是其对偶。
:::

::: lean thm:abc-coimage-image
:::

下面给出三个例子。

1. *模。* 范畴$\mathsf{Mod}_R$是阿贝尔范畴，$\mathsf{Ab}$和$\mathsf{Vect}_K$也是。$f$的余像是$M / \ker f$，像是子模$f(M)$，而$\bar f$是第一个同构定理中的同构（@thm:modh-isomorphism-theorems）。@exr:abc-prove-coimage检验了这些对应。
2. *有限阿贝尔群。* 有限阿贝尔群构成一个阿贝尔范畴。有限群之间的映射在$\mathsf{Ab}$中的核与余核都是有限的，所以这个满子范畴具有$\mathsf{Ab}$中的核与余核，且其中的映射$\bar f$就是$\mathsf{Ab}$中的映射。有限生成阿贝尔群和有限维向量空间也以同样的方式构成阿贝尔范畴。
3. *函子范畴。* 由下面的@prop:abc-functor-category可知，从小范畴到阿贝尔范畴的函子构成一个阿贝尔范畴。

## 不是阿贝尔的加法范畴

具有核与余核的加法范畴未必是阿贝尔范畴。@fig:abc-not-abelian在有限秩自由阿贝尔群中说明了原因。

::: figure fig:abc-not-abelian {fig=f6-abc-not-abelian width=0.9}
乘以$2$在$\mathbb{Z}$上的映射，在有限秩自由阿贝尔群范畴中是单态射也是满态射，但不是同构。左图：映射$2 \colon \mathbb{Z} \to \mathbb{Z}$的核为$0$。它在$\mathsf{Ab}$中的余核是$\mathbb{Z}/2$，不是自由群；它在自由群中的余核是$0$。右图：若$g, h \colon \mathbb{Z} \to \mathbb{Z}^n$满足$g \circ 2 = h \circ 2$，则$2(g(1) - h(1)) = 0$在$\mathbb{Z}^n$中成立，所以$g = h$。程序对$\mathbb{Z}$与$\mathbb{Z}^2$之间、元素在$-3$到$3$之间的所有映射，检验单态射与满态射的判定条件。它检验每个满足$q \circ 2 = 0$的映射$q$都是$0$，并且对每个整数$k$，$2k$都是偶数，从而$2k = 1$无解。
:::

::: proposition prop:abc-free-not-abelian (自由阿贝尔群不构成一个阿贝尔范畴)
满子范畴 $\mathcal{F}$ 由 $\mathsf{Ab}$ 中所有有限秩自由阿贝尔群组成，它是加法的，有核和余核，但它不是阿贝尔范畴。
:::

::: proof
范畴$\mathcal{F}$包含$0$，并在直和下封闭，因此它是加法的。设$f \colon \mathbb{Z}^k \to \mathbb{Z}^n$。它在$\mathsf{Ab}$中的核是$\mathbb{Z}^k$的子群，因此是有限秩自由群（@thm:snf-submodule-free）。它在$\mathcal{F}$中，所以是$\mathcal{F}$中的核。对余核，令$S$为所有满足$a y \in \operatorname{im} f$（其中$a \ne 0$为某个整数）的$y \in \mathbb{Z}^n$组成的集合。则$S$是子群，且$\mathbb{Z}^n / S$无挠，因此是自由群（@cor:snf-torsion-free）。设$h \colon \mathbb{Z}^n \to F$，其中$F$是自由群，且$h f = 0$。对满足$a y \in \operatorname{im} f$的$y \in S$，我们得到$a h(y) = 0$，因此$h(y) = 0$，因为$F$无挠。于是$h$在$S$上为零，并以唯一方式通过$\mathbb{Z}^n \to \mathbb{Z}^n / S$分解。因此该映射是$f$在$\mathcal{F}$中的余核。

现在令 $f = 2 \colon \mathbb{Z} \to \mathbb{Z}$。它的核是 $0$，所以由 @prop:abc-mono-kernel知 $f$ 是单态射。这里 $S = \mathbb{Z}$，所以它在$\mathcal{F}$中的余核是 $\mathbb{Z} \to 0$，由对偶命题知 $f$ 是满态射。但 $f$ 不是同构，因为 $1 \notin 2 \mathbb{Z}$。由@def:abc-abelian后的注记可知，$\mathcal{F}$不是阿贝尔范畴。
:::

::: lean prop:abc-free-not-abelian
:::

用@thm:abc-coimage-image的语言来说，映射$2$的余像是$\mathbb{Z} / 0 = \mathbb{Z}$，像是$\ker(\mathbb{Z} \to 0) = \mathbb{Z}$，而$\bar f = 2$不是同构。另外两个范畴在其他方面失效。

1. *拓扑阿贝尔群。* 它们构成有核和余核的加法范畴。$\mathbb{R}$上从离散拓扑到通常拓扑的恒等映射是连续的、单态射和满态射。它的余像是带离散拓扑的$\mathbb{R}$，像是带通常拓扑的$\mathbb{R}$，而$\bar f$不是同胚。
2. *群与有基集合。* $\mathsf{Grp}$和$\mathsf{Set}_\ast$有零对象、核和余核，但它们不是加法的。在$\mathsf{Grp}$中，非正规子群是单态射，但不是核。

## 函子范畴

::: proposition prop:abc-functor-category (函子范畴是阿贝尔的)
设$\mathcal{C}$是小范畴，$\mathcal{A}$是阿贝尔范畴。则函子范畴$[\mathcal{C}, \mathcal{A}]$是阿贝尔范畴。它的直和、零对象、双积、核和余核都在$\mathcal{C}$的每个对象$X$处计算，自然变换$\alpha$是单态射、满态射或同构，当且仅当每个$\alpha_X$是。
:::

::: proof
对于自然变换$\alpha, \beta \colon F \Rightarrow G$，族$(\alpha_X + \beta_X)_X$是自然的，因为由双线性性有$G(g) \circ (\alpha_X + \beta_X) = (\alpha_{X'} + \beta_{X'}) \circ F(g)$。所以$[\mathcal{C}, \mathcal{A}]$是预加性的。双积、核和余核是有限极限和余极限，由@thm:lim-pointwise及其对偶，它们在$[\mathcal{C}, \mathcal{A}]$中存在，并在每个$X$处计算。常值函子$0$是零对象。变换$\alpha$是单态射，当且仅当它的核是$0$（@prop:abc-mono-kernel），即每个$\ker \alpha_X$是$0$，也就是每个$\alpha_X$是单态射。若$\alpha$是单态射，则每个$\alpha_X$是其余核的核，所以$\alpha$是其余核的核，因为两者都在每个$X$处计算。满态射的情形对偶。若每个$\alpha_X$都是同构，则该变换是同构，其逆为$(\alpha_X^{-1})_X$。
:::

::: lean prop:abc-functor-category
:::

下面给出三个例子。

1. *表示。* 对于群$G$和域$K$，函子$\mathsf{B}G \to \mathsf{Vect}_K$就是$G$在向量空间上的表示，它们构成阿贝尔范畴。表示之间映射的核就是这个线性映射的核，并限制$G$的作用。
2. *映射链。* 对于偏序集 $\{0 < 1 < 2\}$，指向 $\mathsf{Ab}$的函子是阿贝尔群的图示 $A_0 \to A_1 \to A_2$。一个态射是三个映射构成的交换阶梯，其核是三个核所组成的图示。
3. *预层。* 对于空间$T$，$T$上的阿贝尔群预层是从开集偏序集的反范畴到$\mathsf{Ab}$的函子，它们构成阿贝尔范畴。第12章说明层也构成阿贝尔范畴，但它们的余核不在每个开集处计算。

::: check chk:abc-abelian
1. 对于$f \colon \mathbb{Z}/12 \to \mathbb{Z}/8$，在满足$f(x) = 2x$时，将$\bar f$写成陪集的映射。
2. 在$\mathsf{Ab}$中，包含映射$\mathbb{Z} \to \mathbb{Q}$是满射吗？求它的余像、像和余核。
3. 在有限秩自由阿贝尔群范畴中，求$\left(\begin{smallmatrix} 2 \\ 4 \end{smallmatrix}\right) \colon \mathbb{Z} \to \mathbb{Z}^2$的余核。
:::
