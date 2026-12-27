---
title: 麦克凯公式
---

弗罗贝尼乌斯互易性将诱导特征的范数变为$\langle \psi, \operatorname{Res}\operatorname{Ind}\psi \rangle_H$。因此我们需要计算诱导特征在子群上的限制。本节计算任意两个子群$H$和$K$的$\operatorname{Res}_K \operatorname{Ind}_H \psi$，其中每一项对应一个双余集$KsH$。

## 共轭表示

一个元素$s \in G$将$H$移到子群$sHs^{-1}$，并将其伴随的$H$的表示一起移动。

::: definition def:mck-conjugate (共轭表示)
设$\sigma: H \to \mathrm{GL}(W)$为一个表示，且设$s \in G$。**共轭表示**${}^s\sigma$是$sHs^{-1}$在相同空间$W$上的表示，由
$$ {}^s\sigma(x) = \sigma(s^{-1}xs) \qquad (x \in sHs^{-1}). $$
我们用 ${}^sW$ 表示 $W$ 的这个操作。对于在 $H$ 上的类函数 $\psi$，其共轭 ${}^s\psi$ 是在 $sHs^{-1}$ 上的类函数 $x \mapsto \psi(s^{-1}xs)$。
:::

::: lean def:mck-conjugate
:::

映射$x \mapsto s^{-1}xs$是$sHs^{-1}$到$H$的同构，且${}^s\sigma$是$\sigma$与它的复合。因此，${}^sW$不可约当且仅当$W$不可约，且${}^s\psi$是${}^sW$的特征。规则${}^{st}\psi = {}^s({}^t\psi)$成立，因为$(st)^{-1}x(st) = t^{-1}(s^{-1}xs)t$。对于$h \in H$、${}^h\psi = \psi$，由于$\psi$是类函数。当$H$是正规的时，$sHs^{-1} = H$成立，所以${}^s\psi$仍是$H$上的类函数，且$G$作用于$H$的特征上。

## 公式

设$S$为双左陪集$K \backslash G / H$的一组代表元。对$s \in S$定义
$$ K_s = K \cap sHs^{-1}, $$
$K$的一个子群。共轭${}^s\psi$定义在$sHs^{-1}$上，因此限制于$K_s$。@fig:mck-formula展示了所涉及的群。

::: figure fig:mck-formula {fig=a8-mck-formula width=0.85}
麦克凯公式中的子群。群$K_s = K \cap sHs^{-1}$包含于$K$，且包含于$sHs^{-1}$的共轭$H$中。公式的路径由$H$经与$s$的共轭作用到达$sHs^{-1}$，再通过限制下降到$K_s$，然后通过诱导上升到$K$。
:::

::: theorem thm:mck-formula (麦克凯公式) {lean="none: the proof needs the decomposition of a restricted induced representation over the double cosets, which Mathlib does not have, and is left to a later pass"}
设$W$是$H$的表示，其特征标为$\psi$。则
$$ \operatorname{Res}^G_K\operatorname{Ind}_H^G W \cong \bigoplus_{s \in S}\operatorname{Ind}_{K_s}^K\operatorname{Res}^{sHs^{-1}}_{K_s}{}^sW. $$
对每个类函数 $\psi$ 在 $H$ 上，
$$ \operatorname{Res}^G_K\operatorname{Ind}_H^G\psi = \sum_{s \in S}\operatorname{Ind}_{K_s}^K\operatorname{Res}_{K_s}{}^s\psi. $$
:::

右边不依赖于$S$的选择，因为左边也不依赖。我们称这为**Mackey公式**。我们将其证明两次：一次针对类函数，使用Frobenius公式；另一次针对模。

::: proof
首先，我们将诱导的类函数表示为若干共轭类的和。在@def:indr-induced-character中，$x$与$xh$项在$h \in H$处相等，因为$\psi$是定义在$H$上的类函数。所以
$$ \operatorname{Ind}_H^G\psi(g) = \sum_{xH \in G/H,\ gxH = xH}\psi(x^{-1}gx), \qquad (\ast) $$
因为$gxH = xH$当且仅当$x^{-1}gx \in H$。

设 $k \in K$。集合 $xH$ 在 $G/H$ 中的陪集划分成双陪集 $KsH$，因此和 $(\ast)$ 按每个 $s \in S$ 分成若干部分。位于 $KsH$ 内部的陪集是陪集 $k'sH$ 且满足 $k' \in K$ 的那些。其中两个陪集相等，即 $k'sH = k''sH$，当且仅当 $k''^{-1}k' \in sHs^{-1}$，也就是当且仅当 $k''^{-1}k' \in K_s$。所以 $k'K_s \mapsto k'sH$ 是从 $K/K_s$ 到 $KsH$ 中陪集的双射。

对于$x = k's$，条件$gxH = xH$结合$g = k$表示$s^{-1}k'^{-1}kk's \in H$。由于$k'^{-1}kk' \in K$，这意味着$k'^{-1}kk' \in K_s$。该项则为$\psi(s^{-1}(k'^{-1}kk')s) = {}^s\psi(k'^{-1}kk')$。所以$(\ast)$中关于$s$的部分是
$$ \sum_{k'K_s \in K/K_s,\ k'^{-1}kk' \in K_s}{}^s\psi(k'^{-1}kk'), $$
并且由$(\ast)$对$K_s \le K$，得$\operatorname{Ind}_{K_s}^K\operatorname{Res}_{K_s}{}^s\psi(k)$。对$s \in S$求和得到类函数的公式。
:::

::: proof
现在讨论模。由A6，@def:hadj-induced-module，$V = \operatorname{Ind}_H^G W = \bigoplus_{xH \in G/H} x \otimes W$和$g(x \otimes w) = gx \otimes w$。对于$s \in S$，令$V_s$为空间$x \otimes W$与$xH \subseteq KsH$的和。则$V = \bigoplus_{s \in S}V_s$。元素$k \in K$将$x \otimes W$映射到$kx \otimes W$，且$kxH \subseteq KsH$。因此每个$V_s$都是$K$-子模，且$\operatorname{Res}_K V = \bigoplus_s V_s$。

固定 $s$，并设 $W_s = s \otimes W \subseteq V_s$。对于 $k \in K_s$，写出 $k = shs^{-1}$ 与 $h \in H$。然后
$$ k(s \otimes w) = sh \otimes w = s \otimes hw = s \otimes \sigma(s^{-1}ks)w. $$
所以 $W_s$ 是一个 $K_s$-子模，且 $w \mapsto s \otimes w$ 是从 $\operatorname{Res}_{K_s}{}^sW$ 到 $W_s$ 的同构映射。该映射
$$ \Phi: \mathbb{C}[K] \otimes_{\mathbb{C}[K_s]} W_s \to V_s, \qquad k \otimes u \mapsto ku, $$
是良定义且$K$-线性的，因为$kk_0 \otimes u$和$k \otimes k_0u$对每个$k_0 \in K_s$都有相同的像。它的像包含每个$k's \otimes W$，其中$k' \in K$，所以$\Phi$是满射。两边的维数都是$[K : K_s]\dim W$，这一点由上文对陪集的计算可知。因此$\Phi$是同构，且$V_s \cong \operatorname{Ind}_{K_s}^K\operatorname{Res}_{K_s}{}^sW$。
:::

第一个证明不需要用到模。第二个证明给出了更多信息：它在$\operatorname{Ind}W$中找到了这些直和项，每个双陪集对应一个块$V_s$。

## 交织数

互反性把这个公式变成了关于内积的公式。

::: corollary cor:mck-intertwining (交织数) {lean="none: the proof needs the decomposition of a restricted induced representation over the double cosets, which Mathlib does not have, and is left to a later pass"}
设$\psi$是定义在$H$上的类函数，$\varphi$是定义在$K$上的类函数。则
$$ \langle \operatorname{Ind}_H^G\psi, \operatorname{Ind}_K^G\varphi \rangle_G = \sum_{s \in S}\langle \operatorname{Res}_{K_s}{}^s\psi, \operatorname{Res}_{K_s}\varphi \rangle_{K_s}. $$
:::

::: proof
由@thm:indr-frobenius-reciprocity，左边等于$K$，这里取$\langle \operatorname{Res}_K\operatorname{Ind}_H\psi, \varphi \rangle_K$。用@thm:mck-formula将它展开，并对每一项应用$K_s \le K$的互反性。
:::

当$\psi = 1$且$\varphi = 1$时，每一项都是$1$。所以$\langle \operatorname{Ind}_H^G 1, \operatorname{Ind}_K^G 1 \rangle = |K \backslash G/H|$，即双陪集的个数。当$H = K$时，这是第5章中$G$在$G/H$上的秩。

## 再看杨子群

取$G = S_4$和$H = K = Y = \langle (1\ 2), (3\ 4) \rangle$，并取第6.1节中的代表元$1$、$(2\ 3)$和$(1\ 3)(2\ 4)$。元素$(1\ 3)(2\ 4)$正规化$Y$，所以$K_s = Y$对$s = 1$和$s = (1\ 3)(2\ 4)$都成立。对$s = (2\ 3)$，有$K_s = 1$。取$\psi = 1$，公式给出
$$ \operatorname{Res}_Y\operatorname{Ind}_Y^{S_4}1 = 1 + \operatorname{Ind}_1^Y 1 + 1 = 1 + \chi_{\mathrm{reg}} + 1, $$
次数为$1 + 4 + 1 = 6$。它在$1$、$(1\ 2)$、$(3\ 4)$和$(1\ 2)(3\ 4)$处的值分别是$6, 2, 2, 2$。

$Y$的左陪集就是这$6$个对$\{i, j\}$，所以$\pi = \operatorname{Ind}_Y^{S_4}1$是对集上的置换特征。在$1$、$(1\ 2)$、$(1\ 2)(3\ 4)$、$(1\ 2\ 3)$和$(1\ 2\ 3\ 4)$这些共轭类上，它的值是$\pi = 6, 2, 2, 0, 0$。它限制到$Y$上，与公式一致。由@cor:mck-intertwining，$\langle \pi, \pi \rangle = 3$，而且确实是$\pi = 1 + \chi_2 + \chi_3$，这里采用了第5章的记号。对程序包`examples/A8/mackey`的检验在$S_4$上验证了公式，对杨子群$S_2 \times S_2$和$S_3 \times S_1$都分别用平凡特征标和符号特征标进行了验证。

::: check chk:mck-formula
1. 设$H = 1$。麦凯公式对$\operatorname{Res}_K\chi_{\mathrm{reg}}$说明了什么？
2. 设$K = H$在$G$中是正规的。证明$\operatorname{Res}_H\operatorname{Ind}_H\psi = \sum_{s \in G/H}{}^s\psi$。
3. 使用@cor:mck-intertwining计算$\langle \operatorname{Ind}_Y^{S_4}1, \operatorname{Ind}_{S_3}^{S_4}1 \rangle$，其中$S_3$固定点$4$。
:::
