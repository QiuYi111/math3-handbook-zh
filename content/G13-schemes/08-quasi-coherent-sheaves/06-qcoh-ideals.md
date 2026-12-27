---
title: 理想与代数
---

## 闭子方案就是理想层

::: definition def:qcoh-ideal (理想层) {lean="none: the definition is left to a later pass, with the results that use it"}
方案$X$上的**理想层**是$\mathcal{O}_X$的一个$\mathcal{O}_X$-子模$\mathcal{I}$。因此，对每个开集$U$，$\mathcal{I}(U)$是$\mathcal{O}_X(U)$的理想。
:::

设$i : Z \to X$为闭浸入。由定义，$i^\flat : \mathcal{O}_X \to i_\ast\mathcal{O}_Z$是满射（@def:fpr-immersions）。其核$\mathcal{I}_Z$是一个理想层，即在$Z$上消失的函数。我们得到精确序列
$$ 0 \to \mathcal{I}_Z \to \mathcal{O}_X \to i_\ast\mathcal{O}_Z \to 0 . $$ {#eq:qcoh-ideal-sequence}
如@fig:qcoh-ideal所示。核仅依赖于闭子方案，即依赖于闭浸入的类。

::: figure fig:qcoh-ideal {fig=g13-qcoh-ideal width=0.95}
闭子方案$Z$的精确序列，这里是平面$X$中的一条曲线。阴影部分或粗曲线表示这样的点：在这些点处茎不是$0$。对$\mathcal{I}_Z$和$\mathcal{O}_X$，它是整个平面。对$i_\ast\mathcal{O}_Z$，它是这条曲线。沿曲线，$\mathcal{I}_Z$的茎是$\mathcal{O}_{X,x}$的真理想；在其他点，它是$\mathcal{O}_{X,x}$的全部。
:::

::: theorem thm:qcoh-closed (闭子方案与理想) {lean="none: this library has only one direction of the bijection"}
设$X$为方案。映射$Z \mapsto \mathcal{I}_Z$是$X$的闭子方案与$X$上的准相干理想层之间的双射。集合$Z$由满足$\mathcal{I}_{Z, x} \ne \mathcal{O}_{X, x}$的点$x$组成。并且，作为子方案，$Z \subseteq Z'$当且仅当$\mathcal{I}_{Z'} \subseteq \mathcal{I}_Z$。
:::

::: proof
*$\mathcal{I}_Z$是准相干的。* 设$U$为仿射开集。由@cor:fpr-closed-pieces，$i^{-1}(U)$是$U$的闭子方案，其理想为$I_U$，是$\mathcal{O}_X(U)$的理想，且$\Gamma(U, i_\ast\mathcal{O}_Z) = \mathcal{O}_X(U)/I_U$。因此$\mathcal{I}_Z(U) = I_U$。对$f \in \mathcal{O}_X(U)$，$i^{-1}(U_f)$的理想是$I_U \cdot \mathcal{O}_X(U)_f = (I_U)_f$。这正是@thm:qcoh-affine第3部分的条件。

*该映射是双射。* 设$\mathcal{I}$为准相干理想层，并对仿射开集$U$设$I_U = \mathcal{I}(U)$。由@thm:qcoh-affine第3部分，$I_{U_f} = (I_U)_f$，且这是$\mathcal{O}_X(U)_f$的由$I_U$生成的理想。因此由@lem:fpr-ideals，存在唯一的闭子方案$Z$，使得对所有$U$有$Z \cap U = V(I_U)$。于是对所有仿射$U$有$\mathcal{I}_Z(U) = I_U = \mathcal{I}(U)$。这些集合构成一组基，所以$\mathcal{I}_Z = \mathcal{I}$。

*点与包含关系。* 点$x$位于$Z$当且仅当$i_\ast\mathcal{O}_Z = \mathcal{O}_X/\mathcal{I}_Z$在$x$处的茎不是$0$。在仿射开集上，最后一项是@thm:fpr-closed-affine的一部分；两个包含关系都可在仿射开集上检验。
:::

在@ex:qcoh-dvr中，$\mathcal{O}_X$的子模$(0, K)$是理想层，但不是准相干的。商层$\mathcal{O}_X/(0, K)$在闭点$s$处的茎是$A$，在$\eta$处的茎是$0$。但只有一个点$s$的闭子方案，其环$A/(\pi^n)$满足$n \ge 1$。所以$(0, K)$不给出闭子方案，如@exr:fpr-dvr-ideal所述。

::: example ex:qcoh-ideal-operations (闭子方案的运算)
设$Z$和$Z'$是$X$的闭子方案。

- 交集$Z \cap Z'$具有理想层$\mathcal{I}_Z + \mathcal{I}_{Z'}$（@def:fpr-intersection）。
- 层$\mathcal{I}_Z \cap \mathcal{I}_{Z'}$由@prop:qcoh-operations可知是准相干的。它的闭子方案的点集是$Z \cup Z'$。
- 设$U$是仿射的，并设$N_U$为$\mathcal{O}_X(U)$中幂零元构成的理想。若$a/f^n$在$\mathcal{O}_X(U)_f$中是幂零的，则对某个$m$，$f^m a$在$\mathcal{O}_X(U)$中是幂零的。因此理想$N_U$满足@lem:fpr-ideals的条件，并且它们来自一个闭子方案。它就是$X_{\mathrm{red}}$（@prop:fpr-reduced），而@thm:qcoh-closed给出它的理想层。
:::

在局部诺特方案上，每个准相干理想层都是相干的。因此闭子方案对应于代数$\mathcal{O}_X$的相干商层$\mathcal{O}_X/\mathcal{I}$。

## 仿射态射就是代数层

$\operatorname{Spec} A$上的仿射方案是一个$A$-代数。到方案$X$的仿射态射是什么？它是一个代数层。一个*准相干$\mathcal{O}_X$-代数*是一个交换环层$\mathcal{A}$，带有一个同态$\mathcal{O}_X \to \mathcal{A}$，使得$\mathcal{A}$成为准相干$\mathcal{O}_X$-模。

::: theorem thm:qcoh-relative-spec (相对谱) {lean="none: the proof needs the relative spectrum of a quasi-coherent sheaf of algebras, which this library has not stated yet"}
设$X$为一个方案，$\mathcal{A}$为一个准相干的$\mathcal{O}_X$-代数。

1. 存在一个仿射态射$\pi : \operatorname{Spec}_X \mathcal{A} \to X$，以及$\mathcal{O}_X$-代数的一个同构$\pi_\ast\mathcal{O} \cong \mathcal{A}$。对仿射开集$U \subseteq X$，方案$\pi^{-1}(U)$是$\operatorname{Spec}\mathcal{A}(U)$。
2. 对于每一个态射$t : T \to X$，存在一个在$T$中自然的双射，将$X$-态射$T \to \operatorname{Spec}_X\mathcal{A}$与$\mathcal{O}_X$-代数的同态$\mathcal{A} \to t_\ast\mathcal{O}_T$对应起来。
3. 每个仿射态射$f : Y \to X$都同构于$\operatorname{Spec}_X f_\ast\mathcal{O}_Y \to X$。
:::

::: proof
1. 设$U$为仿射开集，设$Y_U = \operatorname{Spec}\mathcal{A}(U)$，并带有态射$\pi_U : Y_U \to U$。设$V \subseteq U$是仿射开集。它在$V$上的限制是$V \to U$下的拉回，因此由@prop:qcoh-tilde-rules第3部分得$\mathcal{A}(V) = \mathcal{O}_X(V) \otimes_{\mathcal{O}_X(U)} \mathcal{A}(U)$。这意味着$Y_V = V \times_U Y_U$（@lem:fpr-affine）。所以$Y_V \to Y_U$是开浸入，其像为$\pi_U^{-1}(V)$（@lem:fpr-open）。

   设$U$和$U'$为仿射开集。对每个仿射$V \subseteq U \cap U'$，开子方案$\pi_U^{-1}(V)$和$\pi_{U'}^{-1}(V)$都等同于$Y_V$。对$V' \subseteq V$，这些等同相一致，因为$\mathcal{A}$的限制映射可复合。因此它们粘合成从$\pi_U^{-1}(U \cap U')$到$\pi_{U'}^{-1}(U \cap U')$的同构（@prop:lrs-glue-morphisms）。余循环条件成立，因为在每个仿射$V \subseteq U \cap U' \cap U''$上，三部分都等同于$Y_V$。由@thm:schm-glue，$Y_U$粘合成方案$Y$，$\pi_U$粘合成$\pi : Y \to X$，且$\pi^{-1}(U) = Y_U$。仿射开集$U$覆盖$X$，所以$\pi$是仿射的（@thm:mph-affine-local）。$\pi_\ast\mathcal{O}_Y$在$U$上的截面是$\mathcal{A}(U)$，且与限制相容。因此$\pi_\ast\mathcal{O}_Y \cong \mathcal{A}$（@exr:lrs-basis-morphisms），并且它保持乘法，因为在一组基上保持乘法。
2. 一个$X$-态射$h : T \to Y$是对所有仿射开集$U$给出的一族$U$-态射$h_U : t^{-1}(U) \to Y_U$，这些态射在$V \subseteq U$上一致。由@thm:aff-adjunction可知，$h_U$是$\mathcal{O}_X(U)$-代数同态$\mathcal{A}(U) \to \Gamma(t^{-1}(U), \mathcal{O}_T) = (t_\ast\mathcal{O}_T)(U)$。对$V \subseteq U$的条件说明这些映射与限制映射可交换。由@exr:lrs-basis-morphisms可知，这样的一族映射是一个层态射；而且它在基上保持乘积，因此它保持乘积。
3. 一个仿射态射是准紧致且准分离的，因此$\mathcal{A} = f_\ast\mathcal{O}_Y$是准相干的（@thm:qcoh-direct-image）。由第2部分，$\mathcal{A}$的恒等式给出一个$X$-态射$Y \to \operatorname{Spec}_X\mathcal{A}$。在仿射开集$U$上，它是标准态射$f^{-1}(U) \to \operatorname{Spec}\Gamma(f^{-1}(U), \mathcal{O}_Y)$。这是一个同构，因为$f^{-1}(U)$是仿射的。
:::

方案$\operatorname{Spec}_X \mathcal{A}$是$\mathcal{A}$的**相对谱**。当$X = \operatorname{Spec} A$时，它是$\operatorname{Spec}\Gamma(X, \mathcal{A})$。

::: example ex:qcoh-relative-spec (四个代数层)
- 多项式$\mathcal{A} = \mathcal{O}_X[x_1, \dots, x_n]$给出仿射空间$\mathbb{A}^n_X$。由第2部分，到$X$上方的态射$T \to \mathbb{A}^n_X$就是选取$T$上的$n$个函数。
- 对于准相干理想层$\mathcal{I}$，代数$\mathcal{O}_X/\mathcal{I}$给出@thm:qcoh-closed的闭子方案。
- 设$X$为整方案，$\nu : X' \to X$为其正规化（@thm:mph-normalization）。态射$\nu$是整的，因此是仿射的；由@thm:qcoh-direct-image知$\mathcal{A} = \nu_\ast\mathcal{O}_{X'}$是准相干的。对于非空仿射开集$U$，环$\mathcal{A}(U)$是$\mathcal{O}_X(U)$在函数域中的整闭包。
- 设$\mathcal{F}$为准相干层。模$\mathcal{O}_X \oplus \mathcal{F}$以乘法$(a, s)(b, t) = (ab, at + bs)$成为代数。它的谱与$X$有相同的点，且$\mathcal{F}$是一个层理想，其平方为零，即$0$。
:::

::: check chk:qcoh-ideals
1. 设$x$是$X = \mathbb{P}^1_k$的一个闭点，坐标为$(0 : 1)$。描述$\mathcal{I}_x$在两个标准仿射片上的限制。哪些限制是自由的？
2. 整方案$X$的哪些闭子方案$Z$使得$\mathcal{I}_Z$是层$0$？哪些使得它等于$\mathcal{O}_X$？
3. 设$\mathcal{A} = \mathcal{O}_X \times \mathcal{O}_X$。$\operatorname{Spec}_X\mathcal{A}$是什么？当$\mathcal{A} = 0$时，它又是什么？
4. 设$j : U \to X$是去心平面到平面的包含映射。计算$\operatorname{Spec}_X j_\ast\mathcal{O}_U$。为什么它不等于$U$？
:::
