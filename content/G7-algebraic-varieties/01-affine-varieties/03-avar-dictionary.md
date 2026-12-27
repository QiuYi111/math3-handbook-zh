---
title: 词典
---

在平面中，我们已知三种不可约闭集：平面本身、不可约曲线和点。多项式环$k[x, y]$有三种素理想：$(0)$，形如$(f)$且$f$不可约的理想，以及极大理想$(x - a, y - b)$（A7，@ex:nlst-plane-primes）。@fig:avar-dictionary将这两组列表并列呈现。本节证明，对于每一个仿射代数簇，这两组列表始终对应一致。

::: figure fig:avar-dictionary {fig=g7-avar-dictionary width=0.95}
多项式环$k[x, y]$中的两个理想：左边是平面、曲线$y^2 = x^3 + x^2$以及它上面的点$(3, 6)$，右边用实点画出。从上到下，集合越来越小，理想越来越大。
:::

## 代数中的两个事实

点集的理想可能大于我们最初设定的理想：$V(x^2) = V(x)$在$\mathbb{A}^1$中。根式描述这种差异。由于$k$是代数闭的，强零点定理（A7，@thm:nlst-strong）说明，对于$k[x_1, \dots, x_n]$的每一个理想$J$，
$$ I(V(J)) = \operatorname{rad}(J) = \{ f : f^N \in J \text{ for some } N \geq 1 \} . $$ {#eq:avar-nullstellensatz}
所以如果$f$在$J$的每一个公共零点处为零，那么$f$的某次幂属于$J$。特别地，$V(J) = \emptyset$迫使$1 \in J$成立。

代数簇$X \subseteq \mathbb{A}^n$的坐标环是
$$ k[X] = k[x_1, \dots, x_n]/I(X) $$ {#eq:avar-coordinate-ring}
（A7，@def:nlst-coordinate-ring）。两个多项式属于同一类，当且仅当它们在$X$上取值相同。所以$k[X]$是由多项式给出的函数$X \to k$构成的环，它的每个元素在每个$p \in X$处都有值$f(p)$。我们称它的元素为$X$上的多项式函数。$x_1, \dots, x_n$的类就是坐标函数，我们仍记作$x_1, \dots, x_n$。若$f^N$在$X$上为$0$，则$f$在$X$上为$0$，所以$k[X]$是约化环。

对于节点三次曲线$C$，@sec:avar-opening由$k[C] = k[x, y]/(y^2 - x^3 - x^2) \cong k[t^2 - 1, t^3 - t]$通过@prop:avar-node-ring得到。

## 定理

我们可以讨论$X$内的零点集和理想，其中$k[X]$代替多项式环。对于$k[X]$的理想$J$和$Y$的子集$X$，定义
$$ V(J) = \{ p \in X : f(p) = 0 \text{ for all } f \in J \} , \qquad I_X(Y) = \{ f \in k[X] : f(q) = 0 \text{ for all } q \in Y \} . $$ {#eq:avar-relative}
对点$p \in X$，令$\mathfrak{m}_p = I_X(\{p\})$，即赋值映射$k[X] \to k$（$f \mapsto f(p)$）的核。由于$k[X]/\mathfrak{m}_p \cong k$是域，$\mathfrak{m}_p$是极大理想。

::: theorem thm:avar-dictionary (仿射代数簇的字典) {lean="none: this library has only the radical and the maximal ideals for the whole affine space, not the dictionary of a general affine variety"}
设$X \subseteq \mathbb{A}^n$是仿射代数簇。

1. 对$k[X]$的每一个理想$J$，都有$I_X(V(J)) = \operatorname{rad}(J)$。映射$J \mapsto V(J)$和$Y \mapsto I_X(Y)$是$k[X]$的根理想与$X$的闭子簇之间的双射，互为逆映射。两者都反转包含关系。
2. 闭子簇$Y$不可约，当且仅当$I_X(Y)$是素理想。
3. 映射$p \mapsto \mathfrak{m}_p$是从$X$的点到$k[X]$的最大理想的一一对应。
4. 对于闭子簇$Y$中的$X$，函数的限制得到$k[X]/I_X(Y) \cong k[Y]$。
:::

::: proof
令$P = k[x_1, \dots, x_n]$，设$\pi : P \to k[X]$是商映射。当$X = \mathbb{A}^n$时，第1至第3部分分别是A7、@thm:nlst-strong和@prop:nlst-varieties。我们把它们搬到$X$上。

1. 设$J$是$k[X]$的理想。理想$\pi^{-1}(J)$包含$I(X)$，且它与$J$有相同的零点。所以$V(J)$是闭的。由@eq:avar-nullstellensatz，多项式$F$在$V(J)$上为零，当且仅当对某个$N \geq 1$有$F^N \in \pi^{-1}(J)$，即当且仅当$\pi(F)^N \in J$。这就证明了$I_X(V(J)) = \operatorname{rad}(J)$。当$J$是根理想时，这就是$J$。每个$I_X(Y)$都是根理想，因为$f^N = 0$在$Y$上成立可推出$f = 0$在$Y$上成立。现在设$Y$是$X$的闭子集。则$I_X(Y) = \pi(I(Y))$在$X$中的零点与$I(Y)$相同，所以$V(I_X(Y)) = V(I(Y)) = Y$。因此这两个映射互为逆映射。理想越大，零点越少；集合越大，在其上为零的函数越少。

2. 由于$\pi^{-1}(I_X(Y)) = I(Y)$，映射$\pi$诱导同构$P/I(Y) \cong k[X]/I_X(Y)$。所以$I_X(Y)$是素理想，当且仅当$I(Y)$是素理想。由A7，@prop:nlst-varieties，这成立当且仅当$Y$不可约。

3. $\pi$的原像给出从$k[X]$的极大理想到$P$中包含$I(X)$的极大理想的双射。$P$的极大理想是形如$I(\{p\})$的理想，其中$p \in \mathbb{A}^n$，每个点对应一个。这样的理想包含$I(X)$，当且仅当$p \in V(I(X)) = X$；此时它就是$\pi^{-1}(\mathfrak{m}_p)$。

4. 在第二部分中，环$P/I(Y)$是$k[Y]$，同构的逆是函数的限制。
:::

该定理有简洁形式：

| $X$的几何 | $k[X]$的代数 |
| --- | --- |
| 一个点 $p$ | 一个极大理想 $\mathfrak{m}_p$ |
| 闭子簇 $Y$ | 根理想 $I_X(Y)$ |
| 不可约闭子簇 | 素理想 |
| $Y \cap Z$ | $\operatorname{rad}(I_X(Y) + I_X(Z))$ |
| $Y \cup Z$ | $I_X(Y) \cap I_X(Z)$ |
| $X$不可约 | $k[X]$是整环 |

$Y \cap Z$这一行成立，因为$V(I_X(Y) + I_X(Z)) = Y \cap Z$。这里需要取根式，如下一例所示。

::: example ex:avar-tangent-lost (字典遗忘的内容)
设$Y = V(y - x^2)$是抛物线，$Z = V(y)$是它在原点的切线。则$Y \cap Z = \{(0, 0)\}$。理想$I(Y) + I(Z) = (y - x^2, y) = (x^2, y)$不是根理想，它的根理想是$(x, y)$。直线$V(y - x)$与抛物线交于$(0, 0)$和$(1, 1)$。此时$(y - x^2, y - x) = (x^2 - x, y - x)$是根理想（@exr:avar-two-points）。

在两种情况下，$k[x, y]/(I(Y) + I(Z))$作为$k$上的向量空间维数都是$2$。所以理想仍算作两个公共点，而点集不算。第七章将把这种计数说清楚。
:::

## 平面上的曲线

当$X = \mathbb{A}^2$时，该定理把$k[x, y]$的素理想列表变成集合的列表。$\mathbb{A}^2$的每个不可约闭子集要么是平面，要么是曲线$V(f)$（其中$f$不可约），要么是一个点。

设$Z \neq V(f)$是不可约曲线$V(f)$的一个闭子集。存在一个$g \in I(Z)$，使得$f$不能整除，因此$Z \subseteq V(f, g)$是有限的，由@prop:avar-plane-closed可知。所以，不可约平面曲线具有余有限拓扑，如同仿射直线一样。

## 谱

A7为每个环$A$赋予了它的素理想构成的空间$\operatorname{Spec} A$。它的闭点是极大理想（A7，@sec:prsp-correspondence）。所以当$A = k[X]$时，闭点就是$X$的点。拓扑也一致。

::: proposition prop:avar-closed-points (代数簇作为谱的闭点) {lean="none: Mathlib has the closed points of PrimeSpectrum, but not the homeomorphism from an affine variety as a set of points onto them"}
设$X$是仿射代数簇。映射$\mu : X \to \operatorname{Spec} k[X]$（$p \mapsto \mathfrak{m}_p$）是从$X$到$\operatorname{Spec} k[X]$的闭点子空间的同胚。映射$Z \mapsto \mu^{-1}(Z)$是$\operatorname{Spec} k[X]$的闭子集与$X$的闭子集之间的一一对应。
:::

::: proof
由@thm:avar-dictionary可知，$\mu$是从$X$到最大理想集合$M$的双射，这些最大理想即为闭点。$\operatorname{Spec} k[X]$的闭子集是包含理想$J$的所有素理想组成的集合$\mathcal{V}(J)$。对于$p \in X$，
$$ \mu(p) \in \mathcal{V}(J) \iff J \subseteq \mathfrak{m}_p \iff f(p) = 0 \text{ for all } f \in J \iff p \in V(J) . $$ {#eq:avar-closed-match}
所以$\mu^{-1}(\mathcal{V}(J)) = V(J)$，且$\mu$连续。$X$的闭集$V(J)$的像是$\mathcal{V}(J) \cap M$，它在$M$中是闭的。因此$\mu : X \to M$是同胚。

由A7，@thm:prsp-correspondence，根理想$J$对应于集合$\mathcal{V}(J)$；由@thm:avar-dictionary，它们也对应于集合$V(J)$。因此$\mathcal{V}(J) \mapsto V(J)$是双射。
:::

谱中具有多于$X$的点：对于每个多于一个点的不可约闭子簇$Y$，都有一个点$I_X(Y)$。 $k[C]$的谱是曲线$C$与一个一般点。本书中，簇的点指其闭点。

::: check chk:avar-dictionary
1. 设 $X = V(y - x^2) \subseteq \mathbb{A}^2$ 和 $p = (1, 1)$。证明 $\mathfrak{m}_p \subseteq k[X]$ 由一个元素生成。
2. 理想$(x^2 + y^2)$是$\mathbb{C}[x, y]$的素理想吗？请用代数方法和簇的方法回答。
3. 直线$\mathbb{A}^1$的哪些闭子集属于$k[x]$的理想$(x^3 - x^2)$、$(0)$和$(1)$？这些理想中哪些是根理想？
:::
