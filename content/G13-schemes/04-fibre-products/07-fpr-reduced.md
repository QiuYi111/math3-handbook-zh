---
title: 约化结构与像
---

## 由理想得到的闭子概形

要定义概形$X$的一个闭子概形，需为每个仿射开集指定一个理想。这些理想必须在更小的集合上一致。

::: lemma lem:fpr-ideals (由理想得到的闭子概形) {lean="none: the proof is long and is left to a later pass"}
设$X$是一个概形。对每个仿射开集$U$，令$I_U$为$\mathcal{O}_X(U)$的一个理想，使得对每个$f \in \mathcal{O}_X(U)$都有$I_{U_f} = I_U\,\mathcal{O}_X(U)_f$。

1. 存在唯一的闭子概形$i : Z \to X$，使得对每个仿射开集$U$都有$i^{-1}(U) = \operatorname{Spec}\mathcal{O}_X(U)/I_U$。
2. 态射$g : T \to X$通过$Z$分解，当且仅当对某个仿射开覆盖的每个成员$U$，都有$g^\flat(I_U) = 0$在$\Gamma(g^{-1}(U), \mathcal{O}_T)$中成立。
:::

::: proof
1. 设$Z_U = \operatorname{Spec}\mathcal{O}_X(U)/I_U$为$U$的闭子概形。设$U$和$V$为仿射开集。由@prop:schm-basis的第 3 部分，集合$U \cap V$被开集$W$覆盖，这些开集既是$U$的基本开集，也是$V$的基本开集。由关于理想的假设，$W$在$Z_U$中的原像是$Z_W$，$W$在$Z_V$中的原像也是如此。由此得到$W$上两个原像之间的一个同构。同构在$W$上唯一，因为态射至多以一种方式经由闭浸入分解（@cor:fpr-closed-pieces）。于是这些同构在重叠部分一致，并粘合为$U \cap V$上$U \cap V$在$Z_U$与$Z_V$中原像之间的一个同构。由同样的唯一性，余循环条件成立。由@thm:schm-glue，各$Z_U$粘合成一个概形$Z$，并带有到$X$的态射$i$。如@eq:fpr-preimage所述，$i^{-1}(U) = Z_U$。因此$i$在每个$U$上都是闭浸入，从而是闭浸入。

   若$Z'$是另一个这样的闭子方案，则在每个$U$上，到$Z$的$U$上的同构恰有一个，且这些同构可以粘合。
2. 若$g = i \circ h$，则$g^\flat(I_U) = h^\flat(i^\flat(I_U)) = 0$。反之，对覆盖的每个成员设$g^\flat(I_U) = 0$。由@prop:aff-closed的第3部分，存在唯一的$h_U : g^{-1}(U) \to Z_U$满足$i \circ h_U = g$。这些$h_U$由唯一性在重叠处一致，且可以粘合。
:::

由@cor:fpr-closed-pieces，每个闭子方案都来自这样一个理想族。第八章把这个理想族放进一个理想层。并非每个理想层都给出闭子方案（@exr:fpr-dvr-ideal）。

## 约化结构

::: proposition prop:fpr-reduced (闭集上的约化结构) {lean="none: the proof is long and is left to a later pass"}
设$Z$是方案$X$的闭子集。恰有一个$X$的约化闭子方案，其底层集合是$Z$。在仿射开集$U$上，它的理想是
$$ I_U = \{ a \in \mathcal{O}_X(U) : a(x) = 0 \text{ for all } x \in Z \cap U \} . $$ {#eq:fpr-vanishing}
设$T$是约化方案，$g : T \to X$是具有$g(T) \subseteq Z$的态射。则$g$以唯一方式通过这个闭子方案分解。
:::

::: proof
*理想一致。* 设$f \in \mathcal{O}_X(U)$。$\mathcal{O}_X(U)_f$中的分式$a/f^n$在$Z \cap U_f$的所有点上为零，当且仅当$af$在$Z \cap U$的所有点上为零。这意味着$af \in I_U$。所以$I_{U_f} = I_U\,\mathcal{O}_X(U)_f$，由@lem:fpr-ideals得到一个闭子方案。

*集合与函数。* 设$U = \operatorname{Spec} A$。由@thm:prsp-correspondence，$I_U$是闭集$Z \cap U$的根理想。所以$V(I_U) = Z \cap U$，且$A/I_U$是约化环。

*唯一性。* 设$Z'$是具有相同点集的约化闭子方案。在$U$上它是$\operatorname{Spec} A/J$，其中$J$是根理想且$V(J) = Z \cap U$。根理想由其闭集决定，所以$J = I_U$。

*从约化方案出发的态射。* 设$a \in I_U$。$g^\flat(a)$在$g^{-1}(U)$上是一个函数，在每个点$t$处取值为$0$，因为$a(g(t)) = 0$（@prop:lrs-vanish）。在$g^{-1}(U)$的仿射开集上，这个函数属于所有素理想，所以是幂零的。方案$T$是约化的，所以$g^\flat(a) = 0$。现在使用@lem:fpr-ideals的第2部分。由@cor:fpr-closed-pieces，分解是唯一的。
:::

我们称它为$Z$上的**约化诱导结构**。对于$Z = X$，我们写作$X_{\mathrm{red}}$。这是这样的闭子方案：在仿射开集上，其理想由幂零函数组成，并且每个从约化方案出发的态射$T \to X$都通过$X_{\mathrm{red}}$。所以态射$u : X \to Y$给出态射$X_{\mathrm{red}} \to Y_{\mathrm{red}}$。

::: pitfall pit:fpr-reduced (需要约化的地方)
1. *方案$T$。* 设$X = \operatorname{Spec} k[\varepsilon]$。$X$的恒等映射的像包含在$X_{\mathrm{red}} = \operatorname{Spec} k$的集合中，但它不通过$X_{\mathrm{red}}$。函数$\varepsilon$会映到$0$。
2. *交点。* @ex:fpr-conic-lines中的二次曲线及其切线是约化的，但它们的交点不是。操作“取约化结构”会丢失重数$2$。
:::

现在我们可以比较浸入定义中的两种次序。设$i : Z \to U$是闭浸入，$Z$是约化的，且$U$是$X$中的开集。在$X$中给$i(Z)$的闭包$\overline{Z}$赋予约化结构。则$\overline{Z} \cap U$是$U$的约化闭子方案，其集合为$i(Z)$。所以它是$Z$，而$Z \to X$是开浸入$Z \to \overline{Z}$后接闭浸入。

## 一个态射的像

一个态射的像是集合。我们要找一个包含这个像且尽可能小的闭子方案。若对$X$的每个仿射开集$U$，$g^{-1}(U)$是拟紧的，我们称态射$g : T \to X$为*拟紧*。第五章研究这些态射。若$T$和$X$是仿射的，则$g^{-1}(U) = T \times_X U$由@lem:fpr-affine是仿射的，所以$g$是拟紧的。

::: proposition prop:fpr-image (概型像) {lean="none: the proof is long and is left to a later pass"}
设$g : T \to X$是拟紧态射。理想$I_U = \ker\big(\mathcal{O}_X(U) \to \Gamma(g^{-1}(U), \mathcal{O}_T)\big)$定义$X$的一个闭子方案$Z$。

1. 态射$g$通过$Z$分解。若$g$通过闭子方案$Z'$分解，则$Z \to X$通过$Z'$分解。
2. $Z$的底层集合是$g(T)$的闭包。
3. 若$T$是约化的，则$Z$是这个闭包上的约化结构。
:::

::: proof
*理想一致。* 设$U$是仿射的，$f \in \mathcal{O}_X(U)$和$T' = g^{-1}(U)$。函数$f$在$T'$上给出函数$f'$，且$g^{-1}(U_f) = T'_{f'}$。设$a/f^n$属于$U_f$的核。则$a$的拉回$a'$在$T'_{f'}$上是$0$。方案$T'$是拟紧的，所以由@lem:schm-qcqs的第1部分，对某个$m$，$f'^m a' = 0$在$T'$上成立。所以$f^ma \in I_U$且$a/f^n \in I_U\,\mathcal{O}_X(U)_f$。另一包含由$I_U$的定义显然成立。所以@lem:fpr-ideals适用。

1. 第一句是@lem:fpr-ideals的第2部分。设$g$通过$Z'$分解，其理想为$I'_U$。则$I'_U$在$\Gamma(g^{-1}(U), \mathcal{O}_T)$中映到$0$，所以$I'_U \subseteq I_U$。由同一引理，$Z \to X$通过$Z'$分解。
2. $Z$的集合是闭的并包含$g(T)$。设$x \in X$是$g(T)$的闭包外的一点。取$x$周围的一个仿射开集$U$，它不与$g(T)$相交。则$g^{-1}(U) = \varnothing$，其环为$0$。所以$I_U = \mathcal{O}_X(U)$，且$x \notin Z$。
3. 若$T$是约化的，则环$\Gamma(g^{-1}(U), \mathcal{O}_T)$是约化的。所以$\mathcal{O}_X(U)/I_U$作为它的子环也是约化的。利用@prop:fpr-reduced中的唯一性。
:::

闭子方案$Z$是$g$的**概型像**。对于$T = \operatorname{Spec} B$和$X = \operatorname{Spec} A$，它是$A \to B$的像的$\operatorname{Spec}$。

::: example ex:fpr-images (两个像)
设$k$是一个域。

1. 映射$\mathbb{A}^1_k \to \mathbb{A}^2_k$、$t \mapsto (t^2, t^3)$属于$k[x, y] \to k[t]$。核是$(y^2 - x^3)$，因为对这个多项式取模后，每个元素都是$a(x) + b(x)y$，且它将$t$的偶次幂和奇次幂映射到$a(t^2) + b(t^2)t^3$。因此，示性方案是尖点三次曲线。从直线到该曲线的映射是双射，但不是同构。在原点之外，$t = y/x$有逆映射，而在原点处，$k[t]/(t^2, t^3)$有一个素理想。
2. *两个点的极限。* 设$T$是闭子方案$x(x - t) = 0$，它是$\operatorname{Spec} k[t, t^{-1}, x]$中的点$0$和$t$在一条直线上的构成，其中$t \ne 0$成立。它在$\operatorname{Spec} k[t, x]$中的像为$\operatorname{Spec} k[t, x]/(x^2 - tx)$，因为$t$在此环中不是零因子。在$t = 0$处的纤维是$\operatorname{Spec} k[x]/(x^2)$。两个相交的点合并为一个具有重数$2$的点。
:::

如果$g$不是准紧的，则第2部分可能不成立。在@exr:fpr-thickenings中，$g$的像是一个直线上的闭点，但整个直线是$g$唯一能因式分解的闭子方案。

::: check chk:fpr-reduced
1. 设 $X = \operatorname{Spec}\mathbb{Z}/72$。求 $X_{\mathrm{red}}$ 以及 $X$ 的所有闭子方案。
2. 开浸入$D(f) \to \operatorname{Spec} A$的概型像是什么？当$A$是整环且$f \ne 0$时呢？当$f$是幂零时呢？
3. 对于一个域$k$上的方案$X$和一个域$k$上的域$K$，$(X_K)_{\mathrm{red}} = (X_{\mathrm{red}})_K$是否成立？
:::
