---
title: 由旧丛构造新丛
---

线性代数用旧的向量空间构造新的向量空间：直和、对偶空间、张量积和线性映射空间。这些运算同样适用于向量丛。我们对每个纤维和过渡函数分别应用这些运算，再由@thm:vbd-cocycle给出光滑结构。

## 子丛

从一幅图开始。在$S^2$上，平凡丛$S^2 \times \mathbb{R}^3$在每一点$p$处的纤维都是$\mathbb{R}^3$。切平面$T_pS^2 = p^\perp$是这条纤维中的一个平面，法线$\mathbb{R}p$是其中的一条直线。这两族子空间都随$p$光滑变化。

向量丛$E \to M$（秩为$k$）的子丛是一个子集$D \subseteq E$，使得每个$D_p = D \cap E_p$都是维数为$m$的线性子空间。我们还要求$M$的每一点都有一个邻域$U$，在其内$U$上存在光滑截面$s_1, \dots, s_m$，它们在每个$p \in U$处构成$D_p$的一组基。子丛本身就是一个秩为$m$的向量丛。为看出这一点，用$E$的局部标架中的固定向量，把$s_1(p_0), \dots, s_m(p_0)$扩充为$E_{p_0}$的一组基。扩充后的这一族在$p_0$附近仍是一组基，因为一个在$p_0$处不为零的行列式在附近也不为零。由@thm:vbd-frame-trivial，它给出$E$的一个局部平凡化，把$D$映到$U \times (\mathbb{R}^m \times \{0\})$。于是$TS^2$是$S^2 \times \mathbb{R}^3$的子丛，线丛$\{ (p, cp) \}$也是。

在这个例子中，$T_pS^2$的补集是它在$\mathbb{R}^3$中的正交补。每个向量丛都有内积，使这一点成立。$E$上的丛度量就是在每个纤维$E_p$上给定一个内积，使得对所有光滑截面$s$和$t$，$\langle s, t \rangle$都是光滑函数。为构造丛度量，在覆盖$(U_\alpha)$上取局部平凡化$\Phi_\alpha$，以及满足$\operatorname{supp}\psi_\alpha \subseteq U_\alpha$的光滑单位分解$(\psi_\alpha)$（@thm:pou-partition-exists）。令
$$ \langle v, w \rangle = \sum_\alpha \psi_\alpha(p) \, \mathrm{pr}_2\Phi_\alpha(v) \cdot \mathrm{pr}_2\Phi_\alpha(w) , \qquad v, w \in E_p , $$ {#eq:vbd-bundle-metric}
这里用$\mathbb{R}^k$的点积。每一项都是对称双线性型，且都不取负值，至少有一项是正定的，因此它们的和是一个内积。若$D$是子丛，就像上面那样在$p_0$附近选取$E$的一个局部标架，使它的前$m$个截面张成$D$，并对它作格拉姆-施密特正交化。结果得到一个局部标架，它的后$k - m$个截面张成正交补$D^\perp$。因此$D^\perp$是子丛，并且$E \cong D \oplus D^\perp$按下一定义的意义成立。

## 惠特尼和

::: definition def:vbd-whitney-sum (惠特尼和)
设$E$和$F$是$M$上的向量丛，秩分别为$k$和$l$。它们的**惠特尼和**$E \oplus F$是这样一个丛：它在$p$处的纤维是$E_p \oplus F_p$。若$E$和$F$在同一个覆盖上的过渡函数为$g_{\alpha\beta}$和$h_{\alpha\beta}$，则$E \oplus F$是一个秩为$k + l$的丛，其过渡函数为
$$ \begin{pmatrix} g_{\alpha\beta} & 0 \\ 0 & h_{\alpha\beta} \end{pmatrix} . $$ {#eq:vbd-sum-transition}
:::

::: lean def:vbd-whitney-sum
:::

块矩阵满足@eq:vbd-cocycle，因为每个块都满足，所以@thm:vbd-cocycle适用。我们总能为两个丛使用同一个覆盖：取两个覆盖的交集$U_\alpha \cap V_\beta$。平凡化$\Phi_\alpha \oplus \Psi_\alpha$把$E_p \oplus F_p$等同于$\mathbb{R}^k \times \mathbb{R}^l$，它们的过渡函数是@eq:vbd-sum-transition。

::: example ex:vbd-sum-tangent-normal (切丛加子法丛)
设$\nu$是$S^2 \times \mathbb{R}^3$中的线子丛$\{ (p, cp) : p \in S^2, c \in \mathbb{R} \}$。每个纤维$\mathbb{R}^3$是正交直和$T_pS^2 \oplus \mathbb{R}p$。所以$S^2 \times \mathbb{R}^3$是$TS^2$和$\nu$的惠特尼和。线丛$\nu$是平凡的，其全局标架为$p \mapsto (p, p)$。
:::

一个非平凡丛在加上一个平凡丛后可以变为平凡丛。

::: proposition prop:vbd-ts2-sum (二维球面的切丛加上一个线丛) {lean="none: this library has not stated it yet"}
这个映射
$$ TS^2 \oplus \varepsilon^1 \to S^2 \times \mathbb{R}^3 , \qquad (p, v, c) \mapsto (p, \, v + cp) $$ {#eq:vbd-ts2-sum}
是一个向量丛的同构。因此$TS^2 \oplus \varepsilon^1$是平凡的，但$TS^2$不是。
:::

::: proof
该映射是光滑的，并且在每条纤维上是线性的。在过$p$的纤维上，它把$T_pS^2 \oplus \mathbb{R}$映到$\mathbb{R}^3$。它是单射：若$v + cp = 0$且$v \perp p$，则$c = \langle v + cp, p \rangle = 0$且$v = 0$。两个空间的维数都是$3$，所以它是一个同构，再由@lem:vbd-fibrewise-iso完成证明。第二个结论是@thm:vbd-ts2-nontrivial。
:::

@fig:vbd-whitney-sum展示了几个点上的这个同构。若一个丛$E$在某个$m$上满足$E \oplus \varepsilon^m$是平凡的，就称它为稳定平凡的。因此，一个丛的秩和它的稳定类不能决定它在同构意义下的类型。同样的映射表明，对每个$n$，$TS^n \oplus \varepsilon^1$都是平凡的（@exr:vbd-tsn-sum）。

::: figure fig:vbd-whitney-sum {fig=g4-vbd-whitney-sum width=1.0}
同构@eq:vbd-ts2-sum。(a) 在$S^2$的六个点$p$处，画出$\varepsilon^1$的一个切向量$v$（蓝色）和法向量$cp$（橙色）。(b) 它们的和$v + cp$是$\mathbb{R}^3$中的一个向量，从原点画出。$\mathbb{R}^3$中的每个向量都恰好来自一对$(v, c)$。
:::

## 对偶丛、张量积和 Hom

设$E$和$F$在同一个覆盖上的过渡函数为$g_{\alpha\beta}$和$h_{\alpha\beta}$。在纤维$E_p^*$中，平凡化$\Phi_\alpha$给出对偶基。用矩阵$g$作基变换，对偶坐标按$(g^{-1})^{\mathsf T}$变换，这与对偶空间的情形相同。因此：

1. 对偶丛$E^*$的纤维为$E_p^*$，转移函数为$(g_{\alpha\beta}^{-1})^{\mathsf T}$。
2. 张量积$E \otimes F$的纤维是$E_p \otimes F_p$，即两个纤维的张量积；过渡函数$g_{\alpha\beta} \otimes h_{\alpha\beta}$是克罗内克积。
3. 丛$\mathrm{Hom}(E, F)$的纤维是$\mathrm{Hom}(E_p, F_p)$，其过渡函数将$l \times k$矩阵$A$映为$h_{\alpha\beta} A g_{\alpha\beta}^{-1}$。

每个这样的族都是余循环，因为运算保持乘积：$(g g')^{-1 \mathsf T} = g^{-1 \mathsf T} g'^{-1 \mathsf T}$和$(g \otimes h)(g' \otimes h') = gg' \otimes hh'$。余切丛是切丛的对偶：$T^*M = (TM)^*$。利用$TM$的过渡函数@eq:tgt-change-components，规则$(g^{-1})^{\mathsf T}$给出余向量分量的变换。通常的同构$V^* \otimes W \to \mathrm{Hom}(V, W)$，$\lambda \otimes w \mapsto \lambda(\cdot) w$，不依赖于基，因此给出同构$E^* \otimes F \cong \mathrm{Hom}(E, F)$。$\mathrm{Hom}(E, F)$的截面是恒等映射之上的丛同态$E \to F$。

对于线丛，过渡函数是非零数，且彼此可交换。于是$L \otimes L'$的过渡函数为$g_{\alpha\beta} h_{\alpha\beta}$，$L^*$的过渡函数为$1/g_{\alpha\beta}$。对于莫比乌斯带，$g_{12} = \pm 1$，因此$E_1 \otimes E_1$的过渡函数为$1$，且是平凡的（@exr:vbd-line-bundles）。

## 拉回

光滑映射$f \colon N \to M$让我们把$M$上的丛拉回到$N$上。$q \in N$处的纤维就是$E$在$f(q)$处的纤维。

::: definition def:vbd-pullback (拉回丛)
设$\pi \colon E \to M$为秩为$k$的向量丛，$f \colon N \to M$是光滑映射。**拉回丛**是
$$ f^*E = \{ (q, v) \in N \times E : f(q) = \pi(v) \} , \qquad (q, v) \mapsto q , $$ {#eq:vbd-pullback}
其纤维为$(f^*E)_q = \{ q \} \times E_{f(q)}$。若$E$在覆盖$(U_\alpha)$上的过渡函数为$g_{\alpha\beta}$，则$f^*E$在覆盖$(f^{-1}(U_\alpha))$上的过渡函数为$g_{\alpha\beta} \circ f$。
:::

::: lean def:vbd-pullback
:::

局部平凡化是$f^{-1}(U_\alpha)$上的$(q, v) \mapsto (q, \mathrm{pr}_2 \Phi_\alpha(v))$，其过渡函数为$g_{\alpha\beta}(f(q))$。它们构成余循环，因此由@thm:vbd-cocycle给出光滑结构。映射$(q, v) \mapsto v$是$f$之上的丛同态$f^*E \to E$，且在每条纤维上都是同构。

::: example ex:vbd-pullback-examples (三个拉回)
1. 如果$f$是取值为$p_0$的常值映射，则$f^*E = N \times E_{p_0}$是平凡的。
2. 若$S \subseteq M$是子流形且$\iota$为其包含映射，则$\iota^*E$是$E|_S = \pi^{-1}(S)$的限制。例如，$TM|_S$在$p \in S$处的纤维为$T_pM$，其中包含$T_pS$。
3. 设$f \colon S^1 \to S^1$为$f(z) = z^2$。则$f^*E_1$是平凡的：在上层绕圆一周，在下层绕两周，两次翻转相互抵消（@exr:vbd-pullback-double）。
:::

对于两个映射$g \colon P \to N$和$f \colon N \to M$，有$(f \circ g)^*E \cong g^*(f^*E)$，因为它们在$x$处的纤维都是$E_{f(g(x))}$。拉回也保持上述构造：$f^*(E \oplus F) \cong f^*E \oplus f^*F$，对偶与张量积也是如此。

::: check chk:vbd-constructions
1. 当秩分别为$k$和$l$时，$E \oplus F$、$E^*$、$E \otimes F$和$\mathrm{Hom}(E, F)$的秩各是多少？
2. 利用@prop:vbd-mobius的余循环，写出$E_1 \oplus E_0$在下弧$B$上的过渡函数。
3. 求$T_pS^2 \oplus \mathbb{R}$中的向量$(v, c)$，使得@eq:vbd-ts2-sum将其映为$(p, (1, 2, 2))$，其中$p = (0, 0, 1)$。
:::
