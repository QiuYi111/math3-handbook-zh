---
title: 弱拓扑与弱*拓扑及巴拿赫-阿劳古定理
---

在$\ell^2$中，单位向量$e_1, e_2, \ldots$的范数为$1$，且对$n \ne m$有$\lVert e_n - e_m \rVert = \sqrt2$。所以$(e_n)$没有收敛的子列。但对每个固定的$y \in \ell^2$，数$\langle e_n, y \rangle = y_n$趋于$0$。@fig:wtop-opening展示了$y = (1, \frac12, \frac13, \ldots)$时的情形。固定泛函对$e_n$作测量，每次结果都趋于$0$，只有范数保持较大。本章把这一观察转化为一种拓扑。

::: figure fig:wtop-opening {fig=n7-wtop-opening width=0.95}
左边：$e_1$、$e_4$和$e_{16}$的第一个坐标，每项在稍后位置对应一个高度为$1$的单条柱状图。右边：$\langle e_n, y \rangle$与$y_k = 1/k$的配对，针对$n = 1, \dots, 20$。它们趋向于$0$，而每个$n$则呈现$\lVert e_n \rVert = 1$。
:::

一个有界序列于$\mathbb{R}^m$总有收敛的子列。在无限维赋范空间中这不再成立，因为闭单位球不紧。赋范空间$X$的弱拓扑比范数拓扑的开集少，因此紧集更多，收敛序列也更多。弱*拓扑在对偶空间$X^*$上也有同样效果。巴拿赫-阿劳古定理证明，$X^*$的闭单位球在弱*拓扑下紧。这种紧性给出了凸泛函的最小值、映射的不变测度，以及克赖因-米尔曼定理中的极点。

## 目标

学完本章后，你可以：

- 用第2章和第3章的对偶空间，判断一个序列是否弱收敛，并理解为什么弱收敛的序列不一定在范数下收敛；
- 描述弱拓扑的邻域，并证明闭凸集是弱闭的；
- 求$C(K)$的对偶空间中测度的弱*极限；
- 用蒂科诺夫定理证明巴拿赫-阿劳古定理，并在可分空间的对偶空间中取出弱*收敛的子列；
- 用闭单位球的弱紧性刻画自反空间，并用直接法求最小值；
- 求极点，证明克赖因-米尔曼定理，并用它说明一个空间与某个对偶空间不等距同构。

## 先决条件

你需要 G1 的初始拓扑和乘积拓扑（@def:tmap-initial, @def:spq-product）、网（@def:fil-net, @thm:fil-closure-nets）以及蒂科诺夫定理（@thm:tych-tychonoff）。你需要 N3 的结论：无限维空间的闭单位球不紧（@cor:nsp-compact-ball），以及斯通-魏尔斯特拉斯定理（@thm:sw-stone-weierstrass）。你需要 N6 的结论：用带号拉东测度刻画$C(K)$的对偶（@thm:rmk-dual）。你需要第4章的分离定理和二重对偶（@thm:hahn-separation-strict, @cor:hahn-closed-convex, @def:hahn-bidual），以及第6章的自反空间（@def:refl-reflexive）。

标量都是实数。本章中字母$K$表示紧空间，不是弦论中的算子。用$\overline{B}_X = \{ x \in X : \lVert x \rVert \le 1 \}$表示赋范空间$X$的闭单位球。
