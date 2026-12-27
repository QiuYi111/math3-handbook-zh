---
title: 特殊化
---

## 那些进入其他点的点

概形的点并不都同样大。在平面$\mathbb{A}^2_k$中，一般点$\eta$是稠密的。直线$\xi$的一般点$x = 0$的闭包是这条直线，而原点$o$是闭的（@fig:vlc-specialization）。我们说$\eta$特殊化到$\xi$，$\xi$特殊化到$o$。第3.3节引入了这些词，现在它们成为工具。

::: figure fig:vlc-specialization {fig=g13-vlc-specialization width=0.95}
一个特化链。平面的一般点$\eta$代表整个曲面，点$\xi$代表其中的一条曲线，而$o$是该曲线上一个闭点。下面，$k[x, y]$的素理想$(0) \subset (x) \subset (x, y)$。向右移动一步，意味着闭包变小，素理想变大。
:::

::: definition def:vlc-specialization (特化)
设$X$为一个概形，$x, y \in X$。若$x \in \overline{\{y\}}$，则称点$x$是$y$的**特化**，而$y$是$x$的*生成化*。集合$T$是$X$的*在特化下稳定的*子集，如果它包含其中每个点的所有特化。
:::

::: lean def:vlc-specialization
:::

在$\operatorname{Spec} A$中，素理想$\mathfrak{q}$是$\mathfrak{p}$的特化，当且仅当$\mathfrak{p} \subseteq \mathfrak{q}$。若$x$位于开集$U$内，则$x$的所有生成化都位于$U$内。连续映射$f$把$y$的特化映成$f(y)$的特化。

每一个闭集都在特化下稳定。其逆命题不成立。$\mathbb{A}^1_k$中所有闭点的集合在特化下稳定，但它不是闭集。它是所有闭点$x$上概形$\operatorname{Spec}\kappa(x)$的不相交并的像。这个并集不是拟紧的，下一节定理说明了这是原因。

::: theorem thm:vlc-closed-image (像与特化) {lean="none: the proof is long and is left to a later pass"}
设$f : X \to Y$是拟紧态射。

1. $\overline{f(X)}$的每一个点都是$f(X)$中某个点的特化。
2. 集合$f(X)$在$Y$中是闭集，当且仅当它在特化下稳定。
:::

::: proof
第二部分可由第一部分推出。对于第一部分，设$y \in \overline{f(X)}$，并设$V$是$Y$的一个仿射开集，且包含$y$。则$y$位于$f(X) \cap V$在$V$中的闭包中。因此我们可以把$Y$替换为$V$，把$X$替换为$f^{-1}(V)$，并假设$Y = \operatorname{Spec} A$，且$X$是拟紧的。于是$X$是仿射开集$U_i$的有限并。我们把$X$替换为这些$U_i$的不相交并。这不会改变像。有限个仿射概形的不相交并仍是仿射的，所以$X = \operatorname{Spec} B$。

令$I$为$A \to B$的核。如果$a \in A$在$f(X)$上为零，那么它在$B$中的像是幂零的，所以$a$的某个幂属于$I$。所以$\overline{f(X)} = V(I)$，而$y$的素理想$\mathfrak{p}$包含$I$。由@prop:prsp-minimal-exist应用于$A/I$，存在一个素理想$\mathfrak{q}$，满足$I \subseteq \mathfrak{q} \subseteq \mathfrak{p}$，并且它是包含$I$的素理想中极小的。我们证明$\mathfrak{q} \in f(X)$。环$A/I$是$B$的子环。在$\mathfrak{q}$处的局部化是正合的，所以$(A/I)_{\mathfrak{q}} \subseteq B_{\mathfrak{q}}$，且$B_{\mathfrak{q}} \ne 0$。$B_{\mathfrak{q}}$的一个素理想位于$(A/I)_{\mathfrak{q}}$的一个素理想之上，而这个环只有一个素理想。所以$B$有一个素理想位于$\mathfrak{q}$之上。
:::

在闭子集上取约化结构，该定理描述了闭映射。

::: corollary cor:vlc-closed-map (闭映射提升特化关系) {lean="none: the proof is long and is left to a later pass"}
设$f : X \to Y$是拟紧态射。下列条件等价。

1. 对$X$的每一个闭子集$Z$，$f(Z)$都是闭集。
2. 对每一个$x \in X$，以及$f(x)$的每一个特化$y'$，都存在$x$的一个特化$x'$，满足$f(x') = y'$。
:::

::: proof
设 1 成立。集合$f(\overline{\{x\}})$是闭集，并包含$f(x)$。因此它包含$y'$。现在设 2 成立，并设$Z$是一个闭子集，赋予约化结构（@prop:fpr-reduced）。闭浸入$Z \to X$是拟紧的，所以$Z \to Y$是拟紧的。由 2，$Z$的像在特化下稳定，因为$Z$包含其每个点的所有特化。由@thm:vlc-closed-image，它是闭集。
:::

## 每一个特化都来自一个赋值环

设$R$是一个赋值环，分式域为$K$。它是一个局部整环，因此$\operatorname{Spec} R$有一个一般点和一个闭点，且前者特化到后者。态射$\operatorname{Spec} R \to X$把它们映到$X$的两个点，后一个是前一个的特化。$X$中的每一个特化都以这种方式出现，而且我们可以指定域$K$。@fig:vlc-domination展示了我们所使用的环。

::: figure fig:vlc-domination {fig=g13-vlc-domination width=0.95}
左图：一个闭集$Z$，它的生成点$\eta$以及其上的一点$x$。右图：点$x$在$Z$处的局部环$A$嵌在域$\kappa(\eta)$中，而该域又包含于$K$中。赋值环$R$介于$A$与$K$之间。它的极大理想与$A$的交是$A$的极大理想。
:::

::: proposition prop:vlc-valuation (特化与赋值环) {lean="none: the proof is long and is left to a later pass"}
设$X$是一个概形，$\eta \in X$，并设$x$是$\eta$的一个特化。设$\sigma : \kappa(\eta) \to K$是到域$K$的同态。则存在域$K$的一个赋值环$R$以及一个态射$h : \operatorname{Spec} R \to X$，使得

1. 复合$\operatorname{Spec} K \to \operatorname{Spec} R \to X$是点对$(\eta, \sigma)$的态射；
2. $h$将$\operatorname{Spec} R$的闭点映射到$x$。
:::

::: proof
设$Z = \overline{\{\eta\}}$并赋予其约化结构。这是一个整概形，生成点为$\eta$，且$x \in Z$。局部环$A = \mathcal{O}_{Z,x}$是一个局部整环，分式域为$\kappa(\eta)$。于是$\sigma$把$A$嵌入$K$中。由@thm:dede-existence，存在$K$的一个赋值环$R$，它包含$\sigma(A)$并支配它。设$h$为复合
$$ \operatorname{Spec} R \to \operatorname{Spec}\mathcal{O}_{Z,x} \to Z \to X . $$ {#eq:vlc-valuation}
在$\operatorname{Spec} K$上，它由$A \subseteq \kappa(\eta) \to K$给出，并且这就是对$(\eta, \sigma)$。极大理想在$A$中的原像，是$A$的极大理想，其中该极大理想来自$R$。因此，闭点映到$\operatorname{Spec} A$的闭点，然后映到$x$。
:::

概形$X$在$\eta$处可以有幂零函数，而且$\eta$不必是$X$的某个分支的生成点。约化闭子概形$Z$消除了这两个困难。我们允许域$K$比$\kappa(\eta)$大，因为在判别准则中，$K$属于另一个概形的点。

::: example ex:vlc-rank-two (一个赋值环中的两步)
取$X = \mathbb{A}^2_k = \operatorname{Spec} k[x, y]$以及$K = k(x, y)$上关于@ex:dede-lex的赋值$v$。多项式的值是按字典序使$x^iy^j$出现在其中的最小对$(i, j)$。设$R$为赋值环。则$k[x, y] \subset R$，因为所有这些对都至少为$(0, 0)$。环$R$有素理想
$$ 0 \ \subset\ \mathfrak{p} = \{ \varphi : v(\varphi) = (i, j) \text{ with } i > 0 \text{, or } \varphi = 0 \} \ \subset\ \mathfrak{m} = \{ \varphi : v(\varphi) > (0, 0) \text{, or } \varphi = 0 \} . $$ {#eq:vlc-rank-two}
多项式属于$\mathfrak{p}$，当且仅当它的每一项都出现$x$；属于$\mathfrak{m}$，当且仅当它没有常数项。因此它与$k[x, y]$的交分别是$0$、$(x)$和$(x, y)$。态射$\operatorname{Spec} R \to \mathbb{A}^2_k$遍历@fig:vlc-specialization的整个链$\eta$、$\xi$、$o$。离散赋值环$\operatorname{Spec} R$只有两个点，因此它展示了一步。
:::

设$X$是局部诺特的，$x \ne \eta$，且设$K$是$\kappa(\eta)$的有限生成扩域。则$R$可以选取为离散赋值环。原因在于诺特局部整环的@thm:dede-existence的一个更精确形式 [@stacksproject2026, 标签 00PH]。我们不证明它，我们的证明也不用到它。

::: check chk:vlc-specialization
1. 列出$\operatorname{Spec}\mathbb{Z}$中所有使得$\mathfrak{q}$是$\mathfrak{p}$的特化的对$(\mathfrak{p}, \mathfrak{q})$。
2. $\operatorname{Spec}\mathbb{Z}_{(3)} \to \operatorname{Spec}\mathbb{Z}$的像在特化下稳定吗？它是闭集吗？
3. 态射$\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$是拟紧的。对验证@thm:vlc-closed-image的第1部分。
4. 设$X = \mathbb{A}^1_k = \operatorname{Spec} k[t]$，生成点为$\eta$。设$x$为点$0$，并设$\sigma$是$K = \kappa(\eta) = k(t)$的恒等映射。在@prop:vlc-valuation中得到的是哪个赋值环$R$？
:::
