---
title: HNN扩张
---

取一个空间 $X$，将圆柱的两端分别附着在两条曲线 $\gamma$ 和 $\delta$ 上（位于 $X$ 中的 @fig:bsth-hnn）。新形成的环路 $t$ 沿着圆柱运行，在新的空间 $t\gamma t^{-1}$ 中同伦于 $\delta$。

::: figure fig:bsth-hnn {fig=g17-bsth-hnn width=0.95}
左图：一个空间$X$，以及连接曲线$\gamma$和$\delta$的圆柱。右图：一个覆叠空间的一部分，其中的圆柱被展开。每个$X$的副本对应树的一个顶点，每个圆柱对应一条边。
:::

::: definition def:bsth-hnn (HNN扩张)
设$A$是一个群，$C, D \leq A$是子群，$\varphi \colon C \to D$是一个同构。$A$关于$\varphi$的**HNN扩张**是
$$ A *_\varphi = \langle A, t \mid t c t^{-1} = \varphi(c) \text{ for all } c \in C \rangle , $$
$A * \langle t \rangle$关于由元素$tct^{-1}\varphi(c)^{-1}$生成的正规闭包的商群。$A$是*基群*，$t$是*稳定字母*。
:::

当$A = \langle a \rangle \cong \mathbb{Z}$、$C = \langle a^m \rangle$、$D = \langle a^n \rangle$且$\varphi(a^m) = a^n$时，我们得到@def:wmet-bs中的群$BS(m, n)$。当$C = D = 1$时，我们得到$A * \mathbb{Z}$。当$C = D = A$时，我们得到$A$与$\mathbb{Z}$的半直积。

更一般地，对每个$i \in I$，设$\varphi_i \colon C_i \to D_i$是$A$的子群之间的同构。对每个$i$，我们添加一个稳定字母$t_i$，并对每个$c \in C_i$添加关系$t_ict_i^{-1} = \varphi_i(c)$。第6.4节需要用到这一点。

## Britton引理

新群$G$中的一个元素是一个词
$$ w = g_0 \, t_{i_1}^{\varepsilon_1} \, g_1 \, t_{i_2}^{\varepsilon_2} \cdots t_{i_n}^{\varepsilon_n} \, g_n , \qquad g_k \in A, \quad \varepsilon_k = \pm 1 . $$ {#eq:bsth-word}
在$w$中，一个*捏合*是形如$t_ict_i^{-1}$的一部分（其中$c \in C_i$），或形如$t_i^{-1}dt_i$的一部分（其中$d \in D_i$）。我们可以把它替换为$\varphi_i(c)$或$\varphi_i^{-1}(d)$。不含捏合的词称为*约化词*。

::: theorem thm:bsth-britton (Britton引理) {lean="none: Mathlib has HNNExtension.ReducedWord; the tie is not made yet"}
形如@eq:bsth-word且带有$n \geq 1$、在$G$中等于$1$的词含有捏合。如果两个约化词在$G$中相等，那么它们含有相同个数的稳定字母。映射$A \to G$是单射。
:::

::: proof
再次，$G$从右作用于正规形。

*正规形。* 对每个$i$，选取$A$中陪集$aC_i$的代表元$R_{C_i}$，以及陪集$aD_i$的代表元$R_{D_i}$，并让每个代表元集合都包含$1$。一个正规形是一个词
$$ x_1t_{i_1}^{\varepsilon_1}x_2t_{i_2}^{\varepsilon_2} \cdots x_nt_{i_n}^{\varepsilon_n} \alpha , \qquad \alpha \in A , $$
其中不含形如$t_i1t_i^{-1}$或$t_i^{-1}1t_i$的部分，并且当$t_{i_k}^{\varepsilon_k} = t_i$时$x_k \in R_{D_i}$，当$t_{i_k}^{\varepsilon_k} = t_i^{-1}$时$x_k \in R_{C_i}$。设$\Omega$为这些词的集合。

*动作*。元素$a \in A$将$\alpha$变为$\alpha a$。要乘以$t_i$，写出$\alpha = xd$与$x \in R_{D_i}$和$d \in D_i$。在$G$中我们有$xdt_i = xt_i\varphi_i^{-1}(d)$。因此我们将$\alpha$替换为$xt_i\varphi_i^{-1}(d)$，除非$x = 1$且$\alpha$前的字母是$t_i^{-1}$。在这种情况下，单词末尾是$x_nt_i^{-1}d$，我们将其替换为$x_n\varphi_i^{-1}(d)$。对于$t_i^{-1}$，我们用$\alpha = xc$、$x \in R_{C_i}$、$c \in C_i$和$\varphi_i$代替$\varphi_i^{-1}$，执行相同操作。

*逆映射。* 我们先施加$t_i$，再施加$t_i^{-1}$。在第一种情况下，词的末尾现在是$xt_i\varphi_i^{-1}(d)$。这是$t_i^{-1}$的例外情况，我们得到原来的$xd = \alpha$。在例外情况下，新的最后一项是$x_n\varphi_i^{-1}(d)$，其中$x_n \in R_{C_i}$。如果$x_n = 1$，那么它前面的字母不是$t_i$，因为原来的词是正规形。所以$t_i^{-1}$给出$x_nt_i^{-1}d$，即原来的词。另一种顺序的情况类似。因此$t_i$是双射。

*关系。* 设$c \in C_i$。先乘以$\varphi_i(c)$，再乘以$t_i$。项$\alpha = xd$变为$xd\varphi_i(c)$，其中$x$不变。所以结果与乘以$t_i$相同，只是用$\varphi_i^{-1}(d)c$代替了$\varphi_i^{-1}(d)$。这也是先乘以$t_i$、再乘以$c$的结果。因此$G$作用在$\Omega$上。

*结论。* 把一个正规形作用在空词$1 \in \Omega$上，得到它本身。所以不同的正规形是$G$中不同的元素，并且$A \to G$是单射。现在设$w$是一个约化词。从左到右，我们写出$g_0t_{i_1}^{\varepsilon_1} = x_1t_{i_1}^{\varepsilon_1}h$，把$g_1$替换为$hg_1$，依此类推。这里当$t_{i_1}^{\varepsilon_1} = t_i$时$h \in C_i$，当它是$t_i^{-1}$时$h \in D_i$。所以$hg_1$属于这个群当且仅当$g_1$属于这个群，并且不会出现捏合。因此$w$的正规形有$n$个稳定字母。当$n \geq 1$时，它不是$1$。
:::

第一个断言是**Britton引理**。它判定一个词是否等于$1$：只要还有捏合，就不断去掉。这需要对属于$C_i$和$D_i$的判定方法。

::: example ex:bsth-not-one (BS(2, 3) 中的一个词)
设$w = tat^{-1}\,a\,ta^{-1}t^{-1}\,a^{-1}$属于$BS(2, 3)$，其中$C = \langle a^2 \rangle$，$D = \langle a^3 \rangle$。若有捏合，就需要$a^{\pm 1} \in C$或$a \in D$。两者都不成立，所以$w$是约化的，且$w \neq 1$。
:::

现在我们可以完成第一章中的一个例子。

::: proposition prop:bsth-not-hopfian (BS(2, 3)不是Hopf群) {lean="none: no Mathlib theorem about these groups"}
映射$a \mapsto a^2$、$t \mapsto t$给出从$BS(2, 3)$到自身的满同态，但它不是单射。所以$BS(2, 3)$不是Hopf群，也不是剩余有限的。
:::

::: proof
这个关系仍然成立，因为$ta^4t^{-1} = a^6$。像包含$t$、$a^2$和$ta^2t^{-1} = a^3$，因此也包含$a$。@ex:bsth-not-one中的词$w = [tat^{-1}, a]$映到$[ta^2t^{-1}, a^2] = [a^3, a^2] = 1$，但$w \neq 1$。由@thm:wmet-malcev可知，有限生成且剩余有限的群是Hopf群。
:::

::: example ex:bsth-lamplighter (路灯群不是有限呈现的)
设$a_i = t^iat^{-i}$。群$L_2$有生成元$a, t$和关系式$a^2$与$[a_i, a_j]$（@def:wmet-lamplighter）。假设$L_2$是有限呈现的。由@prop:wmet-fp-generators可知，只需其中有限多个关系式就够了。因此存在$N \geq 1$，使得$L_2$是群$G_N$再添上关系式$a^2$以及每个满足$|i - j| \leq N$的$[a_i, a_j]$。

设$B$为群$(\mathbb{Z}/2)^{N+1}$，基为$a_0, \dots, a_N$，并对$i < N$设$\varphi(a_i) = a_{i+1}$。这是从$C = \langle a_0, \dots, a_{N-1} \rangle$到$D = \langle a_1, \dots, a_N \rangle$的同构。HNN扩张$B *_\varphi$是$G_N$，因为在其中$a_i = t^ia_0t^{-i}$对$i \leq N$成立。在$L_2$中，元素$a_{N+1} = ta_Nt^{-1}$与$a_0$可交换。但词$[a_{N+1}, a_0] = ta_Nt^{-1} \, a_0 \, ta_Nt^{-1} \, a_0$在$B *_\varphi$中是约化词，因为$a_N \notin C$且$a_0 \notin D$。所以它不是$1$，矛盾。
:::

## 该树

设$T$为顶点是$gA$的陪集、边是$gD$的陪集的图，其中$gD$从$gA$出发到达$gtA$。群$A *_\varphi$从左作用于$T$，商图是一个环。从$A$出发的边是陪集$aD$，满足$a \in A$。终止于$A$的边是陪集$at^{-1}D$，它们仅依赖于$aC$。形如@eq:bsth-word的词是该图中从$A$出发的路径，且该路径在一处“拐点”处折返。因此@thm:bsth-britton说明$T$是一棵树。@thm:bsth-graph-tree给出了所有群图的详细情况。

::: example ex:bsth-bs-tree (Baumslag-Solitar群的树)
$BS(m, n)$的树在每个顶点有$|n|$条出发边和$|m|$条终止边。@ex:bsth-not-one的词经过$BS(2, 3)$的树中的$4$条边，从不折返（@fig:bsth-britton）。

对于$BS(1, 2)$，价数为$3$，且每个顶点恰好有一条边终止。所以约化路径先向后走，再向前走，任意两个顶点的向后射线都会相交。它们都属于$T$的同一个端。该群固定这个端，但不固定任何顶点。
:::

::: figure fig:bsth-britton {fig=g17-bsth-britton width=0.95}
$BS(2, 3)$的树在顶点$A = \langle a \rangle$附近。每个顶点有三条箭头出发，两条箭头终止。粗路径属于词$tat^{-1}ata^{-1}t^{-1}a^{-1}$。
:::

::: example ex:bsth-surface-handle (一条不分离的曲线)
沿@fig:bsth-surface中的曲线$a$切开曲面$M_2$。关系$[a, b][c, d] = 1$说明$bab^{-1} = [c, d]a$。所以$\pi_1(M_2)$是自由群$F(a, c, d)$的HNN扩张，稳定字母为$b$，$C = \langle a \rangle$且$D = \langle [c, d]a \rangle$。切开后曲面的边界圆是$a$和$[c, d]a$。
:::

::: check chk:bsth-hnn
1. $t^{-1}a^2ta^{-1}$在$BS(2, 3)$中是约化词吗？它等于$1$吗？那$ta^2t^{-1}a^{-3}$呢？
2. 描述HNN扩张$\mathbb{Z}^2 = \langle a \rangle *_{\mathrm{id}}$的树，其中$C = D = \langle a \rangle$。
3. @ex:bsth-lamplighter中的群$G_N$的树有哪些价数？
:::
