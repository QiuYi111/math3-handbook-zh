---
title: 层的粘贴
---

## 态射的粘贴

对于开集$U \subseteq X$，限制$\mathcal{F}|_U$是$U$上的层，它有相同的截面，对$W \subseteq U$有$\mathcal{F}|_U(W) = \mathcal{F}(W)$（@ex:shv-images）。

::: lemma lem:lrs-glue-maps (层态射的粘贴) {lean="none: the proof is long and is left to a later pass"}
设$X = \bigcup_i U_i$为一个开覆盖，设$\mathcal{F}$和$\mathcal{G}$为定义在$X$上的层。设$\varphi_i : \mathcal{F}|_{U_i} \to \mathcal{G}|_{U_i}$为在所有$U_i \cap U_j$上一致的态射。则存在唯一的态射$\varphi : \mathcal{F} \to \mathcal{G}$，使得对所有$i$有$\varphi|_{U_i} = \varphi_i$。若所有$\varphi_i$均为同构，则$\varphi$也是同构。
:::

::: proof
设 $s \in \mathcal{F}(W)$。各节 $\varphi_i(s|_{W \cap U_i})$在重叠区域上一致。因此存在唯一一个节 $\varphi_W(s) \in \mathcal{G}(W)$，它在所有部分上限制为整体，且没有其他选择可能。若两个节在覆盖上的限制相同，则它们相等，因此映射 $\varphi_W$与限制相容，对于群和环而言，它们是同态。若 $\varphi_i$是同构，则其逆映射可以拼接成 $\varphi$的逆。
:::

## 粘贴数据

设$X = \bigcup_{i \in I} U_i$为一个开覆盖。记$U_{ij} = U_i \cap U_j$和$U_{ijl} = U_i \cap U_j \cap U_l$。

::: definition def:lrs-gluing-data (层的粘贴数据) {lean="none: the definition is left to a later pass, with the results that use it"}
覆盖$(U_i)$上的**层的粘贴数据**是：对每个$i$，有$U_i$上的一个层$\mathcal{F}_i$，以及对每一对$(i, j)$有一个同构$\varphi_{ij} : \mathcal{F}_i|_{U_{ij}} \to \mathcal{F}_j|_{U_{ij}}$，使得
$$ \varphi_{il} = \varphi_{jl} \circ \varphi_{ij} \quad \text{on } U_{ijl} $$ {#eq:lrs-cocycle}
对所有$i, j, l \in I$（包括一些指标相等的情形）成立。这就是*协界条件*（@fig:lrs-cocycle）。
:::

对于$i = j = l$，该条件写成$\varphi_{ii} = \varphi_{ii} \circ \varphi_{ii}$。由于$\varphi_{ii}$是同构，所以它是恒等映射。对于$l = i$，该条件于是说$\varphi_{ji} = \varphi_{ij}^{-1}$。因此，对于由两个集合构成的覆盖，数据就是一个同构$\varphi_{12}$，没有条件。当$U_{ijl}$为空时，该条件成立。

::: figure fig:lrs-cocycle {fig=g13-lrs-cocycle width=0.95}
协界条件。左图：三个开集有一个三重交$U_{123}$。右图：在$U_{123}$上，从$\mathcal{F}_1$经由$\mathcal{F}_2$到$\mathcal{F}_3$的方式，必须与直接的方式给出相同结果。
:::

::: theorem thm:lrs-glue-sheaves (层的粘贴) {lean="none: the statement uses the gluing of sheaves, which this library has not stated yet"}
设$(\mathcal{F}_i, \varphi_{ij})$为覆盖$X = \bigcup_i U_i$上集合层、阿贝尔群层或环层的粘贴数据。

1. 存在$X$上的一个层$\mathcal{F}$，以及对所有$i, j$，在$U_{ij}$上满足$\psi_j = \varphi_{ij} \circ \psi_i$的同构$\psi_i : \mathcal{F}|_{U_i} \to \mathcal{F}_i$。
2. 若$(\mathcal{F}', \psi_i')$是另一组这样的配对，则存在唯一的同构$\theta : \mathcal{F} \to \mathcal{F}'$，使得对所有$i$，在$U_i$上有$\psi_i' \circ \theta = \psi_i$。
:::

::: proof
*构造。* 对于开集$W$，令
$$ \mathcal{F}(W) = \Bigl\{ (s_i) \in \prod_i \mathcal{F}_i(W \cap U_i) : \varphi_{ij}(s_i|_{W \cap U_{ij}}) = s_j|_{W \cap U_{ij}} \text{ for all } i, j \Bigr\} , $$ {#eq:lrs-glued}
每项有限制。对于群或环，这是乘积中的一个子群或子环。

*它是一个层。* 设$W = \bigcup_a W_a$，且$s^a = (s^a_i)_i \in \mathcal{F}(W_a)$在所有$W_a \cap W_b$上一致。对固定的$i$，存在唯一的$s_i \in \mathcal{F}_i(W \cap U_i)$，它限制为所有$s^a_i$，因为$\mathcal{F}_i$是层。两个截面$\varphi_{ij}(s_i)$和$s_j$在$W \cap U_{ij}$上，它们在集合$W_a \cap U_{ij}$上有相同的限制，所以它们相等。因此$(s_i)$属于$\mathcal{F}(W)$，且它是具有限制$s^a$的唯一元素。

*同构$\psi_i$。* 固定$i$，令$W \subseteq U_i$，并令$\psi_i$把$(s_j)_j$送到$s_i$。它是单射，因为$W \cap U_j = W \cap U_{ij}$，所以对每个$j$有$s_j = \varphi_{ij}(s_i|_{W \cap U_j})$。为说明它是满射，取$t \in \mathcal{F}_i(W)$，并定义$s_j = \varphi_{ij}(t|_{W \cap U_j})$对所有$j$成立。于是$s_i = t$，因为$\varphi_{ii}$是恒等映射。在$W \cap U_{jl}$上（它位于$U_{ijl}$中），由@eq:lrs-cocycle我们有
$$ \varphi_{jl}(s_j) = \varphi_{jl}(\varphi_{ij}(t)) = \varphi_{il}(t) = s_l . $$
所以$(s_j)$在$\mathcal{F}(W)$中，且$\psi_i$是同构。方程$\psi_j = \varphi_{ij} \circ \psi_i$是@eq:lrs-glued中的条件。

唯一性。在$U_i$上，态射$\theta$必须是$\theta_i = (\psi_i')^{-1} \circ \psi_i$。在$U_{ij}$上，我们有$\theta_j = (\varphi_{ij} \circ \psi_i')^{-1} \circ (\varphi_{ij} \circ \psi_i) = \theta_i$。由@lem:lrs-glue-maps可知，$\theta_i$恰好粘合为一个$\theta$，这是一个同构。
:::

没有上同调条件时，集合@eq:lrs-glued仍然是一个层，但映射$\psi_i$可能不是满射。在最简单的情形下，设$X$为一个点，$U_1 = U_2 = U_3 = X$和$\mathcal{F}_i = \mathbb{Z}$，其中$\varphi_{12} = \varphi_{23} = 1$和$\varphi_{13} = -1$。一个族具有$s_1 = s_2 = s_3$和$s_3 = -s_1$，因此只剩下$0$。

## 两个圆上的束

::: example ex:lrs-twisted (常值层及其扭形式)
用两个开弧$U_1$和$U_2$覆盖一个圆周$X$。它们的交集有两个连通分支$P$和$Q$。在每个弧上取常数层$\underline{\mathbb{Z}}$。在$P \cup Q$上的同构$\varphi_{12}$是在$P$上的一个符号和在$Q$上的一个符号，因为$P$和$Q$是连通的，而$1$和$-1$是群$\mathbb{Z}$的自同构。这两种情况见@fig:lrs-twisted。

1. 符号$+1$和$+1$给出圆上的常值层$\underline{\mathbb{Z}}$。整体截面是一对整数$(m, n)$，在$U_1$上为$m$，在$U_2$上为$n$，并满足$n = m$。所以$\Gamma(X, \underline{\mathbb{Z}}) \cong \mathbb{Z}$。
2. $+1$在$P$上的符号与$-1$在$Q$上的符号构成一个层$\mathcal{T}$。全局截面是一对$(m, n)$，其中$n = m$来自$P$，$n = -m$来自$Q$。因此$2m = 0$，而$\mathcal{T}$的唯一全局截面是$0$。

这两个层在$U_1$和$U_2$上同构，且它们的所有茎都是$\mathbb{Z}$。但它们不同构，因为它们的全局截面不同。这并不违背@thm:shv-stalks-iso：没有态射$\underline{\mathbb{Z}} \to \mathcal{T}$在所有茎上都是双射的。
:::

::: figure fig:lrs-twisted {fig=g13-lrs-twisted width=0.95}
两个层在圆周上的层片$-1$、$0$和$1$。左图：在$\underline{\mathbb{Z}}$中，每片绕一圈后闭合，是一个全局截面。右图：在$\mathcal{T}$中，片$1$延续为片$-1$，两片绕两圈后闭合。只有片$0$是全局截面。绿色曲线始终不与片$0$相交。交叉处只是曲线画在平面上造成的。
:::

## 一个截面的支撑

::: definition def:lrs-support (截面的支撑) {lean="none: the definition is left to a later pass, with the results that use it"}
设$\mathcal{F}$是阿贝尔群层，$s \in \mathcal{F}(U)$。截面$s$的**支撑**是集合$\operatorname{supp} s = \{ x \in U : s_x \ne 0 \}$。
:::

::: proposition prop:lrs-support (支撑是闭集) {lean="none: the proof is long and is left to a later pass"}
设$\mathcal{F}$是$X$上的阿贝尔群层，且$s \in \mathcal{F}(U)$。则$\operatorname{supp} s$是$U$中的闭集，且$U \setminus \operatorname{supp} s$是$U$中使$s$为$0$的最大开子集。特别地，$s = 0$当且仅当$\operatorname{supp} s = \varnothing$。
:::

::: proof
若$s_x = 0$，则由芽的定义，存在开集$W$满足$x \in W \subseteq U$，使得$s|_W = 0$。于是对一切$y \in W$都有$s_y = 0$，所以$U \setminus \operatorname{supp} s$是开集。在此开集上$s$的所有芽都是$0$，因此由@prop:shv-germs-equal知$s$在此处是$0$。若$s$在开集$V \subseteq U$上是$0$，则它在$V$各点的芽都是$0$，所以$V$不与支撑集相交。
:::

支撑集并不是函数非零值的集合。函数$x$在$\mathbb{R}$上在原点处是$0$的，但在它周围的任何区间上都不是$0$的。所以$\operatorname{supp} x = \mathbb{R}$。

::: check chk:lrs-gluing
1. 用三个弧覆盖圆周，使任意两个弧相交于一段弧，且没有点同时属于三个弧。对三个不同的下标，@eq:lrs-cocycle给出多少个条件？选择三个符号何时能得到与$\underline{\mathbb{Z}}$同构的层？
2. 在@ex:lrs-twisted中，将$\mathbb{Z}$替换为一个域$k$，并带有$1 + 1 \ne 0$。扭层的全局截面是什么？
3. 设$\mathcal{F}$是$\mathbb{R}$中点$0$处的摩天大楼层，取值为$\mathbb{Z}$，并设$s \in \mathcal{F}(\mathbb{R})$为$1$。那么$\operatorname{supp} s$是什么？
:::
