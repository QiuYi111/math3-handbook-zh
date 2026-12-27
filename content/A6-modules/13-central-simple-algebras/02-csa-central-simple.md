---
title: 中心单代数
---

四元数代数与矩阵环$M_n(k)$有两个共同性质：它们都是单的，且它们的中心（@def:rng-center）都是$k$。

## 定义

::: definition def:csa-central-simple (中心单代数)
一个代数$A$关于$k$是**中心单代数**关于$k$，当且仅当$A$在$k$上具有有限维数，$A$是一个单环（@def:artw-simple-ring），且$A$的中心是$k = k \cdot 1$。一个关于$k$的**除法代数**是有限维的关于$k$的除法环。它被称为中心的，当且仅当它的中心是$k$。
:::

::: lean def:csa-central-simple
:::

所以由@thm:artw-matrix-simple和@exr:artw-center-mnd，$M_n(k)$是$k$上的中心单代数。由@prop:csa-quaternion-simple，每个四元数代数$(a, b)_k$都是中心单的。域$\mathbb{C}$是单环，但它的中心是$\mathbb{C}$，所以它不是$\mathbb{R}$上的中心单代数。代数$k \times k$的中心是$k \times k$，且它不是单的。

设$A$是$k$上的中心单代数。因为它的左理想是子空间，所以它是左阿廷环；因此由@thm:artw-wedderburn，$A \cong M_n(D)$，其中$D$是除环。由@exr:artw-center-mnd，$M_n(D)$的中心是$D$的中心。该同构是$k$-线性的，所以$k \subseteq Z(D)$且$Z(D) \cong Z(A) = k$。因此$D$是$k$上的中心除代数，并且
$$ \dim_k A = n^2 \dim_k D . $$ {#eq:csa-dim-mnd}
反过来，对于每一个中心除环$D$，环$M_n(D)$是$k$上的中心单环。整数$n$和$D$的类由@thm:artw-wedderburn唯一确定，我们称$D$为$A$的除环。每个左$A$-模都是列模$D^n$（@thm:ssm-ring-modules）的复本的直和。因此，两个有限维的左$A$-模在$k$上同构当且仅当它们有相同的维度。

## 张量积

两个代数的张量积是一个代数，由@thm:tnsm-algebra给出。在本章中，$\otimes$表示$\otimes_k$。@thm:tnsm-algebra的第3部分为交换代数构建了从$A \otimes B$出发的映射。当两个像互相交换时，该证明成立。

::: lemma lem:csa-commuting (交换像)
设$A$、$B$和$C$为代数，设$f : A \to C$和$g : B \to C$为代数的同态，且对所有$a \in A$和$b \in B$有$f(a)g(b) = g(b)f(a)$。存在唯一的代数同态$h : A \otimes B \to C$，满足$h(a \otimes b) = f(a)g(b)$。
:::

::: proof
映射$(a, b) \mapsto f(a)g(b)$是双线性的，所以由@thm:tnsm-universal得到线性映射$h$。又$h(1 \otimes 1) = 1$，且
$$ h(a \otimes b)\, h(a' \otimes b') = f(a)g(b)f(a')g(b') = f(a)f(a')g(b)g(b') = h(aa' \otimes bb') . $$
$h(xy) = h(x)h(y)$两边关于$x$和$y$都是双线性的，且纯张量张成$A \otimes B$。因此$h$是同态。它唯一，因为其在纯张量上的取值已确定。
:::

::: lean lem:csa-commuting
:::

在下一个定理中，$B$可以是无限维的，例如域$K \supseteq k$。

::: theorem thm:csa-tensor (与中心单代数的张量积) {lean="none: the ideals and the center of the tensor product need a shortest sum argument on tensors, a long argument that is not in Lean yet"}
设$A$是$k$上的中心单代数，设$B$是$k$上的代数。

1. $A \otimes B$的每个双边理想$J$都形如$A \otimes I$，其中$I = \{ b \in B : 1 \otimes b \in J \}$是$B$的双边理想。
2. $A \otimes B$的中心是$1 \otimes Z(B)$，其中$Z(B)$是$B$的中心。

所以当$A \otimes B$是简单的，当$B$是简单的；它在$B$是中心简单的条件下是中心简单的。
:::

::: proof
我们使用@thm:tnsm-free中的一个事实：如果$b_1, \dots, b_r \in B$线性无关且$\sum_t a_t \otimes b_t = 0$，则所有$a_t = 0$。

**第1部分.** 集合$I$是双边理想，因为$1 \otimes bb'c = (1 \otimes b)(1 \otimes b')(1 \otimes c)$。由$a \otimes b = (a \otimes 1)(1 \otimes b)$，有$A \otimes I \subseteq J$。取子空间$W$，使$B = I \oplus W$。则由@prop:tnsm-direct-sums，$A \otimes B = (A \otimes I) \oplus (A \otimes W)$。设$J \neq A \otimes I$。取$J$中不在$A \otimes I$里的元素，减去它在$A \otimes I$中的部分，得到$0 \neq x \in J \cap (A \otimes W)$。

取这样的$x = \sum_{t=1}^r a_t \otimes w_t$，使$w_t \in W$和$r$尽可能小。那么$w_t$线性无关，且$a_1 \neq 0$。由于$A$是单的，理想$A a_1 A$是$A$，所以$1 = \sum_s c_s a_1 d_s$对某个$c_s, d_s \in A$成立。令$x' = \sum_s (c_s \otimes 1)\, x\, (d_s \otimes 1) = \sum_t a'_t \otimes w_t$。则$x' \in J \cap (A \otimes W)$，且$a'_1 = 1$，所以$x' \neq 0$。

对$c \in A$，元素$(c \otimes 1)x' - x'(c \otimes 1) = \sum_{t \geq 2} (ca'_t - a'_t c) \otimes w_t$属于$J \cap (A \otimes W)$，且项数少于$r$。因此它是$0$，且每个$a'_t$与每个$c$可交换。由于$A$的中心是$k$，所以每个$a'_t = \lambda_t \in k$。于是$x' = 1 \otimes w$对某个$w = \sum_t \lambda_t w_t \neq 0$成立。从而$w \in I \cap W = 0$，矛盾。

**第2部分。** 设$z$是中心元素，并把$z = \sum_t a_t \otimes b_t$写成$b_t$线性无关的形式。对$c \in A$，$0 = (c \otimes 1)z - z(c \otimes 1) = \sum_t (ca_t - a_tc) \otimes b_t$，所以每个$a_t \in k$都如第1部分那样。于是$z = 1 \otimes b$对某个$b \in B$成立。对$b' \in B$，$1 \otimes (bb' - b'b) = 0$，所以$bb' = b'b$且$b \in Z(B)$。反过来，$1 \otimes Z(B)$是中心元素。

若$B$是单的，第1部分就只剩下理想$0$和$A \otimes B$。若还有$Z(B) = k$，第2部分给出中心$k$。
:::

第1部分中关于$A$的中心的假设是必需的。$\mathbb{R}$-代数$\mathbb{C}$是单的，但$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} \cong \mathbb{C} \times \mathbb{C}$由@prop:tnsm-cc得到，而这个环不是单的。证明在步骤$a'_t \in k$处中断。漏了漏

设$K \supseteq k$是域，并设$A_K = A \otimes K$。域$K$作用在右因子上，所以$A_K$是$K$上的代数，且$A$关于$k$的一组基也是$A_K$关于$K$的一组基（@thm:tnsm-free）。由@thm:csa-tensor知，$A_K$是单代数，中心为$1 \otimes K$。所以$A_K$是$K$上的中心单代数，且$\dim_K A_K = \dim_k A$。例如，$(a, b)_k \otimes K \cong (a, b)_K$由@lem:csa-quaternion-maps在$K$上得到，且$i \mapsto i \otimes 1$，$j \mapsto j \otimes 1$：该映射是单射，因为$(a, b)_K$是单的，且两边维数都是$4$。

## 反代数

反环$A^{\mathrm{op}}$（@def:lmod-opposite-ring）是关于$k$的代数，标量作用相同。它的双边理想和中心都与$A$相同，所以当$A$是中心单代数时，$A^{\mathrm{op}}$也是中心单代数。

::: proposition prop:csa-opposite (中心单代数及其反代数) {lean="none: the proof rests on the simplicity of a tensor product with a central simple algebra, which is not in Lean yet"}
设$A$是$k$上的中心单代数，且$\dim_k A = N$。映射$A \otimes A^{\mathrm{op}} \to \operatorname{End}_k(A)$，$a \otimes b \mapsto (x \mapsto axb)$，是代数同构。所以$A \otimes A^{\mathrm{op}} \cong M_N(k)$。
:::

::: proof
设$f(a)$是映射$x \mapsto ax$，$g(b)$是映射$x \mapsto xb$。则$f$是同态$A \to \operatorname{End}_k(A)$。映射$g$是同态$A^{\mathrm{op}} \to \operatorname{End}_k(A)$，因为$g(b)g(b')$把$x$映到$xb'b$，即$g(b'b)$，而$b'b$是$b$与$b'$在$A^{\mathrm{op}}$中的乘积。另外$f(a)g(b) = g(b)f(a)$，因为$(ax)b = a(xb)$。所以@lem:csa-commuting给出映射$h$。由@thm:csa-tensor知，它的定义域是单的，而$\ker h$是不含$1$的理想，所以$h$是单射。两边维数都是$N^2$。
:::

## 维数是一个平方数

::: proposition prop:csa-dimension-square (维数是一个平方数) {lean="none: the proof needs the base change of a central simple algebra to an algebraic closure, a long argument that is not in Lean yet"}
设$A$是$k$上的中心单代数。则$\dim_k A = n^2$对整数$n \geq 1$成立。若$\bar k$是$k$的代数闭包，则$A \otimes \bar k \cong M_n(\bar k)$。
:::

::: proof
由@thm:aclo-existence知，代数闭包$\bar k$存在。代数$A_{\bar k}$是$\bar k$上的中心单代数，且$\dim_{\bar k} A_{\bar k} = \dim_k A$。它形如$M_n(D)$，其中$D$是除环，所以由@thm:artw-matrix-simple知它是半单的。由@cor:artw-closed知，$A_{\bar k} \cong M_{n_1}(\bar k) \times \dots \times M_{n_r}(\bar k)$。若干$r \geq 2$环的乘积有理想$M_{n_1}(\bar k) \times 0 \times \dots \times 0$，所以$r = 1$$\dim_k A = n_1^2$且
:::

整数$n = \sqrt{\dim_k A}$是$A$的次数。四元数代数的次数是$2$。由@eq:csa-dim-mnd知，中心除代数$D$的维数也是平方数$d^2$，且$A = M_n(D)$的次数是$nd$。--

::: check chk:csa-central-simple
1. 上三角 $2 \times 2$ 矩阵的代数是否是 $k$ 上的中心单代数？
2. $(a, b)_k \otimes (c, d)_k$的维数是多少？它是否是中心单的？
3. 为什么$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{H}$是简单的？
:::
