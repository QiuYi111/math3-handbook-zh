---
title: 最长元素
---

根据长度公式，$W$中的任意一个元素都不比$N = \lvert\Phi^+\rvert$长。恰好有一个元素具有这个长度。

::: proposition prop:wgrp-longest (最长元素) {lean="none: the existence and uniqueness of the longest element need Weyl chambers, which Mathlib does not have"}

1. 恰好有一个$w_0 \in W$具有$w_0(\Phi^+) = \Phi^-$。
2. $\ell(w_0) = N$，且$W$中的每一个其他元素都更短。
3. $w_0^2 = e$，并且对每个$w \in W$都有$\ell(ww_0) = \ell(w_0w) = N - \ell(w)$。
:::

::: proof
1. 集合$-\Delta$是一个基，它的正根集合是$\Phi^-$。一个基与它的正根集合互相唯一确定（第7.5节）。所以$w(\Phi^+) = \Phi^-$成立，当且仅当$w\Delta = -\Delta$。由@thm:wgrp-regular，这样的$w$恰好有一个。

2. 由@prop:wgrp-length-inversions，$\ell(w)$是像为负的正根个数。它等于$N$，当且仅当所有正根的像都为负，所以只有当$w = w_0$时成立。

3. 元素$w_0^2$将$\Phi^+$映到$\Phi^+$，因此将$\Delta$映到$\Delta$。由@thm:wgrp-regular，它就是$e$。设$w \in W$。映射$\beta \mapsto -w_0\beta$是$\Phi^+$的一个置换。根$ww_0\beta = -w(-w_0\beta)$为负，当且仅当$w(-w_0\beta)$为正。所以$n(ww_0) = N - n(w)$。另一方面，$\ell(w_0w) = \ell(w^{-1}w_0) = N - \ell(w^{-1}) = N - \ell(w)$。
:::

::: definition def:wgrp-longest (最长元素)
关于$\Delta$的**Weyl群最长元**是@prop:wgrp-longest中的元素$w_0$。
:::

::: lean def:wgrp-longest
:::

它把基本室$C$送到对侧的房间$-C$。所以全部$N$面镜面都把$C$与$w_0C$隔开，而$w_0$的一个最短单词所描述的走廊穿过每面镜面一次。

## 它是$-1$吗？

映射$-1$把$\Phi^+$映到$\Phi^-$。所以当且仅当$-1 \in W$时，有$w_0 = -1$。如果不是这样，那么$-w_0$仍是一个置换简单根的线性映射。

::: example ex:wgrp-longest-plane ($A_2$，$B_2$和$G_2$)
在$A_2$中，有$N = 3$，而$w_0 = s_1s_2s_1$是反射，所以它不是$-1$。它交换$\varepsilon_1$和$\varepsilon_3$，所以$w_0(\alpha_1) = -\alpha_2$和$w_0(\alpha_2) = -\alpha_1$。在$B_2$中，旋转$s_1s_2$的角度为$90^\circ$，它的平方是$-1$，所以$w_0 = s_1s_2s_1s_2 = -1$。在$G_2$中，旋转$s_1s_2$按一个方向的转角为$60^\circ$，所以$w_0 = (s_1s_2)^3 = -1$。这些单词的长度为$N = 4$和$N = 6$。@fig:wgrp-longest展示了前两种情况。
:::

::: figure fig:wgrp-longest {fig=a9-wgrp-longest width=1}
最长元素。（a）在$A_2$中，它交换$\alpha_1$与$-\alpha_2$，以及$\alpha_2$与$-\alpha_1$。（b）在$B_2$中，它是$-1$。房间$C$和$w_0C$被涂上阴影。
:::

在经典类型中，问题由@prop:wgrp-classical决定。

- $A_n$：正根是满足$i < j$的$\varepsilon_i - \varepsilon_j$，因此$w_0$是反转次序的置换$i \mapsto n + 2 - i$。它将$\alpha_i$映到$-\alpha_{n+1-i}$，并且只有$n = 1$时它才为$-1$。
- $B_n$和$C_n$：所有符号的改变在$W$中，因此$w_0 = -1$。
- $D_n$：映射$-1$改变$n$次符号。因此当且仅当$n$为偶数时$w_0 = -1$。

对李代数来说，这一点有含义，第11章会解释：$-w_0$描述模与其对偶的关系。

## 按长度计数

表格列出了每种长度元素的个数。

| 类型 | $N$ | 长度为 $0, 1, \dots, N$的元素 |
| --- | --- | --- |
| $A_2$ | $3$ | $1, 2, 2, 1$ |
| $B_2$ | $4$ | $1, 2, 2, 2, 1$ |
| $G_2$ | $6$ | $1, 2, 2, 2, 2, 2, 1$ |
| $A_3$ | $6$ | $1, 3, 5, 6, 5, 3, 1$ |

前三行可以从腔室的图中读出：有两条路径绕过原点，它们在$w_0C$处相交。每一行两端相同，因为$w \mapsto ww_0$是$W$的一个双射，它将长度从$k$变为$N - k$。@exr:wgrp-a3-counts将最后一行视为多项式乘积的系数。

::: check chk:wgrp-longest
1. 写出$A_3$的$w_0$，记作列表$w(1)w(2)w(3)w(4)$，求它的长度，并给出一个最短词。
2. $B_3$、$D_4$和$A_n$的最长元素各有多长？
3. 设$w \in W$满足$\ell(w) = k$。若它是$w$的最短词，证明它可在右边延拓为$w_0$的最短词。
:::
