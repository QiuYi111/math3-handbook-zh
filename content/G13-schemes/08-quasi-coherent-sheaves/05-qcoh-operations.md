---
title: 什么保持准相干
---

## 单个方案上的运算

::: proposition prop:qcoh-operations (与准相干层有关的运算) {lean="none: the proof is long and is left to a later pass"}
设$X$是一个概形。

1. 准相干层态射的核、像和余核都是准相干层。直和与两个准相干层的张量积也是准相干层。
2. 准相干层$\mathcal{F}$的两个准相干子模之和，以及它们的交集，都是准相干子模。
3. 如果$f : X \to Y$是概形间的态射，且$\mathcal{G}$在$Y$上是准相干的，那么$f^\ast\mathcal{G}$是准相干的。
:::

::: proof
对于第3部分，$f^\ast$保持余核、直和以及结构层（@prop:qcoh-pullback-rules）。因此，它把@eq:qcoh-presentation变成$f^{-1}(U)$上的同类序列。对于第1部分，我们可以限制到仿射开集$U = \operatorname{Spec} A$。在那里，这些层对应于$A$-模，而态射来自线性映射$u : M \to N$（@prop:qcoh-tilde-functor）。由@prop:qcoh-tilde-rules可知，核是$\ker u$对应的层；其他构造同理。对于第2部分，$\mathcal{F}' + \mathcal{F}''$是$\mathcal{F}' \oplus \mathcal{F}'' \to \mathcal{F}$的像，$\mathcal{F}' \cap \mathcal{F}''$是$\mathcal{F}' \to \mathcal{F}/\mathcal{F}''$的核。
:::

层$\mathcal{H}om(\mathcal{F}, \mathcal{G})$需要对$\mathcal{F}$加一个条件（@exr:qcoh-hom）。

## 直接像

对于直接像，我们需要计算那些非仿射开集上的截面。

::: theorem thm:qcoh-direct-image (直接像) {lean="none: the proof is long and is left to a later pass"}
设$f : X \to Y$是拟紧且拟分离的态射，$\mathcal{F}$是$X$上的准相干层。那么$f_\ast\mathcal{F}$是准相干的。对于$Y$的仿射开集$V$，层$(f_\ast\mathcal{F})|_V$对应于$\mathcal{O}_Y(V)$-模$\Gamma(f^{-1}(V), \mathcal{F})$。
:::

::: proof
由@thm:qcoh-affine的第3部分，我们需要对每个仿射开集$V = \operatorname{Spec} A$和$a \in A$证明该映射
$$ \Gamma(f^{-1}(V), \mathcal{F})_a \to \Gamma(f^{-1}(V_a), \mathcal{F}) $$ {#eq:qcoh-direct-image}
是双射。我们把$Y$换成$V$，把$X$换成$f^{-1}(V)$。那么$X$是拟紧且拟分离的概形（@def:mph-quasi-compact），并且$f^{-1}(V_a) = X_b$，其中$b = f^\flat(a)$。

用有限多个仿射开集$U_i$覆盖$X$。每个$U_i \cap U_j$都是拟紧开集，因此是有限多个仿射开集$U_{ijl}$的并。$\mathcal{F}$在$X$上的截面，是在各$U_i$上的一族截面，它们在所有$U_{ijl}$上一致。因此，序列
$$ 0 \to \Gamma(X, \mathcal{F}) \to \prod_i \Gamma(U_i, \mathcal{F}) \to \prod_{i, j, l} \Gamma(U_{ijl}, \mathcal{F}) $$ {#eq:qcoh-cover-sequence}
是正合的，其中最后一个映射取差值。在$a$处局部化保持序列正合，并且与这些乘积可交换，因为这些乘积是有限的。集合$X_b$、$X_b \cap U_i = (U_i)_b$和$X_b \cap U_{ijl} = (U_{ijl})_b$给出另一个同类正合序列。典范映射从第一个序列指向第二个序列。在$U_i$和$U_{ijl}$上，这些映射由@thm:qcoh-affine可知是双射，因为这些集合是仿射的。因此，核上的映射$\Gamma(X, \mathcal{F})_a \to \Gamma(X_b, \mathcal{F})$也是双射。
:::

拟紧性给出第一个有限乘积，拟分离性给出第二个乘积。无限乘积与局部化不可交换，@exr:qcoh-infinite-union利用这一点构造了一个反例。对于$\mathcal{F} = \mathcal{O}_X$，该定理包含@lem:schm-qcqs。

::: example ex:qcoh-gaussian (秩为2的直接像)
设$f : \operatorname{Spec}\mathbb{Z}[i] \to \operatorname{Spec}\mathbb{Z}$。由@prop:qcoh-tilde-rules的第3部分，直接像$f_\ast\mathcal{O}$是$\mathbb{Z}[i] = \mathbb{Z} \oplus \mathbb{Z}i$对应的层。它是秩为$2$的自由层，尽管$\mathcal{O}$的秩为$1$。素数$p$处的这两个维数取决于$p$上方的点：当$p = 5$时，环$\mathbb{Z}[i] \otimes \mathbb{F}_p$是$\mathbb{F}_5 \times \mathbb{F}_5$；当$p = 3$时，该环是域$\mathbb{F}_9$；当$p = 2$时，该环是$\mathbb{F}_2[\varepsilon]$。@fig:qcoh-direct-image对直线的二重覆盖也说明了同样的情况。

现在设$x$是$\operatorname{Spec}\mathbb{Z}[i]$中理想为$(2 + i)$的点。摩天楼层$\kappa(x)$的直接像是位于$(5)$的摩天楼层$\mathbb{F}_5$。
:::

::: figure fig:qcoh-direct-image {fig=g13-qcoh-direct-image width=0.95}
直线上二重覆盖$X$上的秩为$1$的层，以及它的直接像。短线段是该层在$y$上方两点$x_1$和$x_2$处的纤维。直接像在$y$处的纤维是它们的直和，即一个平面。在分支点处，即$b$上方，$X$中只有一个点，其纤维仍是一个平面。
:::

## 相干层

::: definition def:qcoh-finite-type (有限型层) {lean="none: the definition is left to a later pass, with the results that use it"}
$\mathcal{O}_X$-模$\mathcal{F}$称为*有限型的*，如果每个点都有一个开邻域$U$，使得存在满态射$\mathcal{O}_U^n \to \mathcal{F}|_U$，其中$n$是有限数。如果每个点都有一个$U$，且存在正合序列$\mathcal{O}_U^m \to \mathcal{O}_U^n \to \mathcal{F}|_U \to 0$，其中$m$和$n$都是有限数，则称它为*有限表示的*。
:::

::: proposition prop:qcoh-finite-type (仿射集上的有限型) {lean="none: the statement uses sheaves of finite type, which this library has not stated yet"}
概形$X$上的准相干层$\mathcal{F}$是有限型的，当且仅当对每个仿射开集$U$，$\mathcal{O}_X(U)$-模$\Gamma(U, \mathcal{F})$都是有限生成的。
:::

::: proof
若这些模是有限生成的，则由@prop:qcoh-tilde-rules可知$\mathcal{F}$是有限型的。反之，我们使用@lem:mph-communication，条件是“$\Gamma(U, \mathcal{F})$是有限生成的”。*向下*：若$M$在$A$上有限生成，则$M_f$在$A_f$上有限生成。*向上*：设$f_1, \dots, f_n$生成$A$的单位理想，且各$M_{f_i}$都是有限生成的。取所有$M_{f_i}$的有限多个生成元，把每个生成元写成分子形式；这些分子生成一个子模$N$，它包含于$M$中，并且对所有$i$都有$(M/N)_{f_i} = 0$。由@thm:aff-exact，$M/N$嵌入到这些模的乘积中，因此$M = N$。

现在设$\mathcal{F}$是有限型的。每个点都有一个仿射邻域$U$，其上存在满态射$\mathcal{O}_U^n \to \mathcal{F}|_U$。由@cor:qcoh-sections-exact可知，它诱导的$U$上的截面映射是满射。因此集合$U$满足该条件，并且它们覆盖$X$。
:::

::: definition def:qcoh-coherent (相干层) {lean="none: the definition is left to a later pass, with the results that use it"}
设$X$是局部诺特概形。$X$上的**相干层**是有限型的准相干层。
:::

因此，在局部诺特概形上，相干层在仿射开集上由有限生成模给出。诺特环上有限生成模的子模是有限生成的。因此，相干层的准相干子模、商层、核、余核以及有限直和都是相干的。张量积也是如此，而且相干层都是有限表示的。把相干层拉回到局部诺特概形上仍是相干的，因为生成元会映为生成元。

::: pitfall pit:qcoh-coherent
我们只在局部诺特概形上使用“相干”这个词。在其他环空间上，层称为相干的，是指它是有限型的，并且在每个开集$U$上，每个态射$\mathcal{O}_U^n \to \mathcal{F}|_U$的核都是有限型的。在非局部诺特的概形上，这两个条件不同，$\mathcal{O}_X$本身就可能不满足第二个条件。

相干层的直接像未必是相干层。对于$\mathbb{A}^1_k \to \operatorname{Spec} k$，$\mathcal{O}$的直接像是向量空间$k[t]$。对于有限态射，由有限的定义可知它也是相干的。对局部诺特概形之间的每个适当态射，它也是相干的[@grothendieck1961, 定理3.2.1]。我们不证明这一点。
:::

## 带极点的截面

@lem:qcoh-affine-extension有适用于非仿射概形的形式。在$\mathbb{P}^n$上函数不够用，所以我们用局部自由层的截面代替函数$f$。

设$\mathcal{L}$在概形$X$上是秩为$1$的局部自由层，且$f \in \Gamma(X, \mathcal{L})$。令$X_f$为这样的点$x$的集合：在这些点处，芽$f_x$生成$\mathcal{L}_x$。若$\mathcal{L}|_U = \mathcal{O}_U e$且$f = f_0 e$，则$X_f \cap U = U_{f_0}$。因此$X_f$是开集。我们记$\mathcal{L}^n$为$n$个$\mathcal{L}$的张量积，记$f^n \in \Gamma(X, \mathcal{L}^n)$为$n$个因子$f$的乘积。

::: lemma lem:qcoh-extend (截面的延拓) {lean="none: the proof is long and is left to a later pass"}
设$X$是概形，$\mathcal{L}$在$X$上是秩为$1$的局部自由层，$f \in \Gamma(X, \mathcal{L})$，且$\mathcal{F}$在$X$上是准相干的。

1. 设$X$是拟紧的，且$s \in \Gamma(X, \mathcal{F})$满足$s|_{X_f} = 0$。那么存在某个$n$，使得$s \otimes f^n = 0$在$\Gamma(X, \mathcal{F} \otimes \mathcal{L}^n)$中。
2. 设$X$是拟紧且拟分离的，且$t \in \Gamma(X_f, \mathcal{F})$。那么存在某个$n$，使得截面$t \otimes f^n$是$\mathcal{F} \otimes \mathcal{L}^n$在$X$上的某个截面的限制。
:::

::: proof
用有限多个仿射开集$U_i$覆盖$X$，使得$\mathcal{L}|_{U_i}$有基$e_i$。在$U_i$上写$f = f_i e_i$。那么$X_f \cap U_i = (U_i)_{f_i}$，并且$\mathcal{F} \otimes \mathcal{L}^n$在$U_i$上的每个截面都可写成$m \otimes e_i^n$，其中$m \in \Gamma(U_i, \mathcal{F})$。

1. 由@lem:qcoh-affine-extension可知，存在一个$n$，使得对所有$i$都有$f_i^n s|_{U_i} = 0$。因此在每个$U_i$上，$s \otimes f^n = f_i^n s \otimes e_i^n = 0$。
2. 由同一引理可知，存在一个$n$和$m_i \in \Gamma(U_i, \mathcal{F})$，在$X_f \cap U_i$上满足$m_i = f_i^n t$。截面$s_i = m_i \otimes e_i^n$在$X_f \cap U_i$上等于$t \otimes f^n$。因此$s_i - s_j$是$\mathcal{F} \otimes \mathcal{L}^n$在$U_i \cap U_j$上的一个截面，并且它在$X_f \cap U_i \cap U_j$上为$0$。开集$U_i \cap U_j$是拟紧的。对该概形应用第1部分，存在某个$r$，使得$(s_i - s_j) \otimes f^r = 0$；我们对所有配对取同一个$r$。因此，这些$s_i \otimes f^r$粘合成$\mathcal{F} \otimes \mathcal{L}^{n + r}$的一个截面，它延拓了$t \otimes f^{n + r}$。
:::

## 在更大的概形上的相干层

在仿射方案上，每个模都是其有限生成子模的并。对于方案，我们假设诺特条件。

::: proposition prop:qcoh-extend-coherent (相干层的延拓) {lean="none: the statement uses coherent sheaves, which this library has not stated yet"}
设$X$为诺特方案，$U$为其一个开子方案。

1. 设$\mathcal{G}$在$X$上是准相干的，$\mathcal{E} \subseteq \mathcal{G}|_U$是一个相干子模。则存在一个相干子模$\mathcal{F} \subseteq \mathcal{G}$，使得$\mathcal{F}|_U = \mathcal{E}$成立。
2. $X$上的每个准相干层都是其相干子模的并。
3. 对$U$上的每个相干层$\mathcal{E}$，存在$X$上的相干层$\mathcal{F}$，使得$\mathcal{F}|_U \cong \mathcal{E}$成立。
:::

::: proof
设$j : U \to X$为包含映射。$X$的所有开子集都是准紧致的，因此$j$是准紧致且准分离的。由@thm:qcoh-direct-image，准相干层的$j_\ast$是准相干的。

1. *$X$仿射。* 设$\mathcal{H}$是$\mathcal{G} \to j_\ast(\mathcal{G}|_U)/j_\ast\mathcal{E}$的核。它是准相干的，且$\mathcal{H}|_U = \mathcal{E}$。因此$\mathcal{H}$是模$H$在环$A = \mathcal{O}_X(X)$上的层。用有限多个集合$D(g_i)$覆盖$U$。模$\Gamma(D(g_i), \mathcal{E}) = H_{g_i}$在$A_{g_i}$上是有限生成的。对所有$i$，有限多个生成元的分子合起来生成一个子模$H' \subseteq H$，使得对所有$i$有$H'_{g_i} = H_{g_i}$。层$\mathcal{F}$是$H'$的层，并且是相干的，且$\mathcal{F}|_U = \mathcal{E}$。

   *一般情形。* 设$X = U_1 \cup \dots \cup U_m$，其中每个$U_i$都是仿射的。我们用$m$步把$\mathcal{E}$从$W_0 = U$延拓到$W_i = W_{i - 1} \cup U_i$。取已找到的$\mathcal{E}_{i - 1} \subseteq \mathcal{G}|_{W_{i - 1}}$。由仿射情形，$\mathcal{G}|_{U_i}$中存在一个相干子模，它在$U_i \cap W_{i - 1}$上与$\mathcal{E}_{i - 1}$一致。这两个子模粘合成$\mathcal{G}|_{W_i}$的一个相干子模$\mathcal{E}_i$。
2. 设$s$是$\mathcal{G}$在仿射开集$U$上的一个截面。子模$\mathcal{O}_U s$为$\mathcal{G}|_U$的相干子模。由第1部分可知，它是$\mathcal{G}$的一个相干子模的限制。因此，$s$是某个相干子模的截面。
3. 对$\mathcal{G} = j_\ast\mathcal{E}$应用第1部分，其中$\mathcal{G}|_U = \mathcal{E}$。
:::

::: check chk:qcoh-operations
1. 设$X$是准紧致且准分离的，且$f \in \Gamma(X, \mathcal{O}_X)$。由@thm:qcoh-direct-image和@lem:qcoh-extend分别推出$\Gamma(X, \mathcal{F})_f \cong \Gamma(X_f, \mathcal{F})$。
2. $\mathbb{Q}$是$\operatorname{Spec}\mathbb{Z}$上的相干层吗？它在$\operatorname{Spec}\mathbb{Q}$上是相干层吗？
3. 设$f : \operatorname{Spec} k \to \mathbb{A}^1_k$为原点。描述原点理想层的$f_\ast\mathcal{O}$和$f^\ast$。
4. $\operatorname{Spec}\mathbb{Z}$上$\mathbb{Q}$的层有哪些相干子模？证明$\mathbb{Q}$是它们的并。
:::
