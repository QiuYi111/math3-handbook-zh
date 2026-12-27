---
title: 群与室
---

现在我们可以解释为什么$W$的元素个数等于室的个数。

## 自由且传递的

根据第7.6节，每一次反射$s_\alpha$将室映射到室，并将基映射到基。因此，每一次$w \in W$也具有同样的性质。对于$v \in E$，我们有$(v, w\alpha) = (w^{-1}v, \alpha)$，所以
$$ C(w\Delta) = wC(\Delta) . $$ {#eq:wgrp-equivariant}
因此，@prop:rsys-chambers-bases的一一对应与$W$相容。

::: theorem thm:wgrp-regular (在室与基上的作用) {lean="none: needs Weyl chambers, which Mathlib does not have"}
$W$自由且传递地作用在$\Phi$的韦尔室集合上，也自由且传递地作用在基的集合上。换言之，对任意两个室$C'$和$C''$，恰有一个$w \in W$满足$wC' = C''$，对基也是如此。因此室的个数是$\lvert W\rvert$。
:::

::: proof
由@eq:wgrp-equivariant可知，只需考虑室。

*传递性。* 设$C = C(\Delta)$和$\gamma \in C$，并设$\gamma'$是室$C'$中的一点。由于$W$有限，我们可以选取$w \in W$，使$(w\gamma', \gamma)$尽可能大。对每个$i$，这给出
$$ (w\gamma', \gamma) \geq (s_iw\gamma', \gamma) = (w\gamma', \gamma) - \langle w\gamma', \alpha_i\rangle(\alpha_i, \gamma) . $$ {#eq:wgrp-largest}
这里$(\alpha_i, \gamma) > 0$，所以$\langle w\gamma', \alpha_i\rangle \geq 0$。向量$w\gamma'$是正则的，即它不在任何镜面上。因此对所有$i$有$\langle w\gamma', \alpha_i\rangle > 0$。所以$w\gamma' \in C$，且$wC' = C$。若还有$w''C'' = C$，则$w''^{-1}w$把$C'$映到$C''$。

*自由性。* 先设$wC = C$。由@eq:wgrp-equivariant和@prop:rsys-chambers-bases得$w\Delta = \Delta$。因此对每个$i$，$w\alpha_i$为正，且由@prop:wgrp-length-inversions知对每个$i$都有$\ell(ws_i) > \ell(w)$。但若$w \neq e$，$w$的最短词以字母$s_i$结尾，于是$\ell(ws_i) < \ell(w)$。所以$w = e$。现在对任意室$C'$设$wC' = C'$。存在$u \in W$使$C' = uC$，于是$u^{-1}wu$把$C$映到$C$。所以$u^{-1}wu = e$，从而$w = e$。

若$wC' = w'C'$，则$w^{-1}w'$固定$C'$，因此$w = w'$。于是$w \mapsto wC$是从$W$到室集合的双射。
:::

所以$A_3$有$24$个室，$B_n$有$2^nn!$个。该定理还表明，$\Phi$的所有基都相似。对任意两个基，$W$中有一个映射把一个映到另一个，并保持长度和角度。

## 室的标签

固定$C$后，每个房间都有一个名字：带有这个房间$wC$的元素$w$。@fig:wgrp-opening和@fig:wgrp-b2-chambers给出了$A_2$和$B_2$的名字，@fig:wgrp-g2-chambers则用文字给出$G_2$的名字。

::: figure fig:wgrp-b2-chambers {fig=a9-wgrp-b2-chambers width=0.6}
八个房间组成$B_2$，对应$\alpha_1 = \varepsilon_1 - \varepsilon_2$和$\alpha_2 = \varepsilon_2$。房间$wC$标有$w$，且$C$被涂上阴影。与$C$相对的房间有最长的单词。
:::

::: figure fig:wgrp-g2-chambers {fig=a9-wgrp-g2-chambers width=0.62}
十二个房间组成$G_2$。像$121$这样的标签表示$s_1s_2s_1$。从$C$出发绕原点走的两条路径在对侧房间相遇，在那里$121212$和$212121$是同一个元素。
:::

若两个腔室恰好被一个镜面隔开，则称它们为邻居。根据第8.3节，镜面$\alpha_i$是唯一分隔$C$与$s_iC$的镜面。我们应用$w$。则镜面$w\alpha_i$是唯一分隔$wC$与$ws_iC$的镜面。因此$wC$和$ws_iC$是邻居，从一个到另一个的步骤在右侧乘以$s_i$。这与反射$s_i$在平面上的作用不同，后者将$wC$映射到$s_iwC$，并在左侧乘以因子。

因此，一个单词$(i_1, \dots, i_k)$描述了一条从$C$到$wC$的房间路径，称为走廊：
$$ C, \quad s_{i_1}C, \quad s_{i_1}s_{i_2}C, \quad \dots, \quad s_{i_1}s_{i_2}\cdots s_{i_k}C = wC . $$ {#eq:wgrp-gallery}
我们沿路径从左到右读这个单词。在第$a$步，路径穿过根$s_{i_1}\cdots s_{i_{a-1}}(\alpha_{i_a})$的镜面。

有多少面镜面把$C$与$wC$隔开？设$\gamma \in C$和$\beta \in \Phi^+$。那么$(w\gamma, \beta) = (\gamma, w^{-1}\beta)$为负，当且仅当$\beta \in \operatorname{Inv}(w^{-1})$。所以这个数目是$n(w^{-1}) = \ell(w^{-1}) = \ell(w)$。

特别地，$C$和$uC$是邻居，当且仅当$\ell(u) = 1$，也就是$u$是简单反射时。我们将$w$作用上去。$wC$的邻居恰好是$\ell$个房间$ws_1C, \dots, ws_\ell C$，每个简单根对应一个。

现在取$w$的一个单词。从$C$到$wC$的每条路径都必须穿过这些镜面。如果这个单词是最短的，那么只有$\ell(w)$步。所以这条走廊穿过每一面这样的镜面一次，并且不穿过其他镜面（@fig:wgrp-gallery）。

::: figure fig:wgrp-gallery {fig=a9-wgrp-gallery width=1}
$A_2$中从$C$到$s_1s_2C$的两条走廊。（a）最短的单词$s_1s_2$穿过两面镜面，每面各一次。（b）单词$s_2s_1s_2s_1$的乘积相同，但有四次穿过。它在第一步和最后一步穿过$\alpha_2$的镜面（画得较粗）。这两个位置正是@ex:wgrp-shorten省略的两个字母。
:::

## 每个轨道的一个点

现在让$W$作用在整个$E$上。闭基本室是集合
$$ \overline{C} = \{v \in E : (v, \alpha_i) \geq 0 \text{ for } 1 \leq i \leq \ell\} . $$ {#eq:wgrp-closed-chamber}

::: proposition prop:wgrp-fundamental-domain (闭室与轨道) {lean="none: needs Weyl chambers, which Mathlib does not have"}
$W$在$E$中的每个轨道与$\overline{C}$恰好相交于一点。
:::

::: proof
至少有一个点。设$v \in E$和$\gamma \in C$。选取$w \in W$，使$(wv, \gamma)$尽可能大。如同@eq:wgrp-largest，对所有$i$都有$\langle wv, \alpha_i\rangle \geq 0$。因此$wv \in \overline{C}$。

至多有一个点。我们多证一点。设$v, v' \in \overline{C}$和$wv = v'$。我们断言$v = v'$，并且$w$是若干个固定$v$的简单反射的乘积。我们对$\ell(w)$归纳。若$\ell(w) = 0$，则$w = e$是空乘积，且$v = v'$。设$\ell(w) > 0$，令$s_i$是$w$的一个最短单词的最后一个字母。则$\ell(ws_i) < \ell(w)$，所以$w\alpha_i$为负。由于$v \in \overline{C}$且$v' \in \overline{C}$，
$$ 0 \leq (v, \alpha_i) = (wv, w\alpha_i) = (v', w\alpha_i) \leq 0 . $$ {#eq:wgrp-squeeze}
所以$(v, \alpha_i) = 0$和$s_iv = v$。因此$(ws_i)v = v'$，并且$ws_i$比$w$短。由归纳假设$v = v'$，并且$ws_i$是若干个固定$v$的简单反射的乘积。所以$w = (ws_i)s_i$也是这样的乘积。
:::

::: proposition prop:wgrp-stabilizer (稳定子) {lean="none: needs Weyl chambers and the generation by simple reflections; Mathlib has neither"}
设$v \in \overline{C}$。$v$在$W$中的稳定子是：由满足$(v, \alpha_i) = 0$的简单反射$s_i$生成的子群。
:::

::: proof
这些$s_i$固定$v$。反过来，若$wv = v$，则在最后证明中的断言里取$v' = v$，可知$w$是若干个固定$v$的简单反射的乘积。一个简单反射$s_i$固定$v$，当且仅当$(v, \alpha_i) = 0$。
:::

::: example ex:wgrp-sorting (排序)
对于$A_n$，闭基本室由满足$v_1 \geq v_2 \geq \dots \geq v_{n+1}$的向量组成，而$W$置换坐标。因此，$v$的轨道在$\overline{C}$中的点是排序后的向量。它是唯一的；但当$v$的坐标相等时，能把$v$排好序的置换不唯一。$v = (3, 3, 1, -7)$的稳定子是$\{e, (1\ 2)\}$，它由固定$v$的那一个相邻元素互换生成。该轨道有$24/2 = 12$个点。
:::

实际中怎样找到$\overline{C}$中的点？找一个满足$(v, \alpha_i) < 0$的简单根，把$v$换成$s_iv$。重复，直到没有这样的根。对$\gamma \in C$，每一步都使$(v, \gamma)$变大，而轨道是有限的，所以这个过程会停止。

::: example ex:wgrp-descent (进入$B_3$的闭基本室)
这里 $s_1$ 和 $s_2$ 交换相邻坐标，$s_3$ 改变最后一个坐标的符号。我们从 $v = (1, -3, 2)$ 开始，按顺序使用 $s_2, s_1, s_3, s_2, s_1$：
$$ (1, -3, 2) \to (1, 2, -3) \to (2, 1, -3) \to (2, 1, 3) \to (2, 3, 1) \to (3, 2, 1) . $$
第一次反射最先作用，所以它是单词的最后一个字母：$wv = (3, 2, 1)$与$w = s_1s_2s_3s_1s_2$。

我们不用这个词也能求出$\ell(w)$。点$wv$在$C$中。因此，对于正根$\beta$，根$w\beta$为负，当且仅当$(wv, w\beta) = (v, \beta)$为负。所以$\operatorname{Inv}(w)$由与$(1, -3, 2)$内积为负的正根组成。它们是$\varepsilon_1 - \varepsilon_3$、$\varepsilon_2 - \varepsilon_3$、$\varepsilon_2$、$\varepsilon_1 + \varepsilon_2$和$\varepsilon_2 + \varepsilon_3$。因此$\ell(w) = 5$，而我们的单词是最短的。
:::

若$v \in C$，则没有简单反射固定$v$。所以稳定子是$\{e\}$，由轨道-稳定子定理（@thm:act-orbit-stabilizer），轨道有$\lvert W\rvert$个点。对所有$j$都满足$\langle v, \alpha_j\rangle = 1$的向量就是这种情形。对于镜面上的点，轨道更小，如@ex:wgrp-orbit-a2。

@fig:wgrp-permutohedron是@fig:wgrp-length-a3在空间中的图，它有相同的$24$个顶点和$36$条边。在第11章中，满足$\langle v, \alpha_i\rangle$为整数的$\overline{C}$中的点将用来标记模。

::: figure fig:wgrp-permutohedron {fig=a9-wgrp-permutohedron width=0.6}
$\gamma = (2, 1, 0)$在$W(A_3)$下的轨道，用$D_3$的坐标表示，其中$\alpha_1 = \varepsilon_2 - \varepsilon_3$、$\alpha_2 = \varepsilon_1 - \varepsilon_2$、$\alpha_3 = \varepsilon_2 + \varepsilon_3$。这$24$个点是一个截角八面体的顶点，它有$8$个六边形和$6$个正方形。它的边连接$w\gamma$和$ws_i\gamma$。$\gamma$处的三条边用彩色画出，背面的边用虚线。
:::

::: check chk:wgrp-chambers
1. 在@fig:wgrp-b2-chambers中找出房间$s_1s_2C$的两个邻居。哪个房间是$s_1(s_1s_2C)$？
2. 求$(-1, 4, -2)$的轨道中属于$B_3$的闭基本室的点。
3. 求$(2, 0, 0)$在$W(B_3)$中的稳定子、它的阶以及轨道的大小。
:::
