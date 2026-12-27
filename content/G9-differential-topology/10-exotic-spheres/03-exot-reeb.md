---
title: 一个具有两个极值点的函数
---

满足$h + j = 1$的$M_{h,j}$是$7$维的同伦球面。因此@thm:hcob-poincare说明它与$S^7$同胚。那个证明需要上一章的全部内容。米尔诺的证明更短，并且说明的更多：他写出了一个函数。

## 函数

在$S^7 \subset \mathbb{H}^2$上，一个恰当的莫尔斯函数是某个坐标的实部，即$(a, b) \mapsto \operatorname{Re}(b)$。在@ex:exot-hopf的坐标下，它是$\operatorname{Re}(v)/\sqrt{1 + |u|^2}$。我们在所有满足$h + j = 1$的$M_{h,j}$上使用同一个公式：
$$ f(u, v) = \frac{\operatorname{Re}(v)}{\sqrt{1 + |u|^2}} . $$ {#eq:exot-function}
这个公式适用于第一个坐标图。问题是$f$能否延拓到$u' = 0$上的纤维，以及它在那里有什么表现。在坐标$(u', v')$下，答案很难看出，因为$\operatorname{Re}(v)$依赖于$u'$、$v'$以及$u'$的幂。正确的做法是把$u'$换成
$$ u'' = u'(v')^{-1} . $$ {#eq:exot-second-coordinate}
映射$(u', v') \mapsto (u'', v')$是$\mathbb{H} \times S^3$的微分同胚，它的逆是$(u'', v') \mapsto (u''v', v')$。因此$(u'', v')$是第二半上的坐标。

::: theorem thm:exot-topological-sphere (米尔诺的丛是拓扑球面) {lean="none: Mathlib has no theorem of Reeb and no bundles over the 4-sphere"}
设 $h + j = \pm 1$。则 $M_{h,j}$存在一个莫尔斯函数，恰好有两个临界点，且 $M_{h,j}$同胚于 $S^7$。
:::

::: proof
由@exr:exot-mirror-bundle可知，流形$M_{h,j}$和$M_{-h,-j}$微分同胚。因此设$h + j = 1$。

*第二个坐标图。* 设$u \neq 0$。由@eq:exot-gluing得$v' = u^hvu^{1-h}/|u|$，所以$(v')^{-1} = |u|\, u^{h-1}v^{-1}u^{-h}$。取$u' = u/|u|^2$，得到
$$ u'' = \frac{u}{|u|^2} \cdot |u| \, u^{h-1}v^{-1}u^{-h} = \frac{u^h v^{-1} u^{-h}}{|u|} . $$ {#eq:exot-overlap}
这里$h + j = 1$是必要的：左边的幂是$h$，右边的幂是$-h$，所以这是共轭。共轭不改变实部，并且$\operatorname{Re}(v^{-1}) = \operatorname{Re}(\bar{v}) = \operatorname{Re}(v)$。所以
$$ \operatorname{Re}(u'') = \frac{\operatorname{Re}(v)}{|u|} , \qquad |u''| = \frac{1}{|u|} , \qquad \frac{\operatorname{Re}(u'')}{\sqrt{1 + |u''|^2}} = \frac{\operatorname{Re}(v)}{\sqrt{|u|^2 + 1}} = f . $$ {#eq:exot-function-second}
最后一个等式的左边对所有$(u'', v')$都是光滑的。因此$f$是$M_{h,j}$上的光滑函数。

*第二个坐标图中没有临界点。* 固定$v'$和$u''$的虚部，让$u''$的实部$t$变化。取$c^2 = 1 + |\operatorname{Im} u''|^2$，我们有
$$ \frac{\partial}{\partial t} \, \frac{t}{\sqrt{c^2 + t^2}} = \frac{c^2}{(c^2 + t^2)^{3/2}} > 0 . $$ {#eq:exot-no-critical}
因此在这个坐标图的每一点都有$df \neq 0$。

*第一个图表中的临界点。* 固定 $u$。然后 $f$是 $\operatorname{Re}(v)$在 $S^3$上的正倍数。它的唯一临界点是 $v = 1$和 $v = -1$。对于固定的 $v = \pm 1$，函数 $\pm (1 + |u|^2)^{-1/2}$的唯一临界点是 $u = 0$。因此 $df = 0$恰好出现在 $(0, 1)$和 $(0, -1)$处。

*它们是非退化的。* 在$(0, 1)$附近，令$v = \sqrt{1 - |w|^2} + w$，其中$w$是一个小的虚四元数。那么$(u, w) \in \mathbb{R}^4 \times \mathbb{R}^3$是坐标，并且
$$ f = \sqrt{\frac{1 - |w|^2}{1 + |u|^2}} = 1 - \tfrac12 |w|^2 - \tfrac12 |u|^2 + \text{terms of order at least } 4 . $$ {#eq:exot-hessian}
所以$(0, 1)$是非退化的，指数为$7$。同样，在$(0, -1)$附近有$f = -1 + \frac12|w|^2 + \frac12|u|^2 + \dots$，指数为$0$。

现在@thm:mrse-reeb说明$M_{h,j}$与$S^7$是同胚的。
:::

@fig:exot-levels展示了$f$的两个公式。在第一个坐标图中，水平集围绕两个临界点闭合。在第二个坐标图中，$f$没有临界点，并且在整个纤维$u'' = 0$上恒为$0$。

::: figure fig:exot-levels {fig=g9-exot-levels width=1.0}
$f$在两个坐标图中的水平集$0, \pm 0.2, \pm 0.4, \pm 0.6, \pm 0.8$。(a) 在第一个坐标图中，$f$只依赖于$|u|$和$\operatorname{Re}(v)$。两个临界点在$u = 0$和$v = \pm 1$处。(b) 在第二个坐标图中，$f$只依赖于$u''$的实部和虚部的范数，并且处处向右增大。
:::

## 函数所看不到的部分

再看一遍@eq:exot-function。其中没有出现$h$和$j$这两个数，它们在@eq:exot-function-second中也不出现。这两个数隐藏在两个坐标图的粘合中。因此，对所有奇数$k$，函数$f$的等值面、临界点和海森矩阵都相同。

::: example ex:exot-two-discs (差别在哪里)
沿水平$f = 0$切开$M_{h,j}$。由@thm:mrse-regular-interval和莫尔斯引理，两块$f \leq 0$和$f \geq 0$都微分同胚于$D^7$。这个水平本身是一个6维球面。因此$M_{h,j}$由两个标准圆盘和一个$S^6$的粘合微分同胚$\varphi_{h}$组成。对$h = 0$和$h = 1$，我们得到$S^7$。对$h$的其他取值，映射$\varphi_h$包含全部信息。如果$M_{h,j}$是异种的，那么$\varphi_h$不能延拓为$D^7$的微分同胚。在@prop:exot-twisted中，我们证明这一点及其逆命题。
:::

所以满足$h + j = 1$的所有$M_{h,j}$都彼此同胚。缺的是一个能看出$k$的数。

::: check chk:exot-reeb
1. 设$h + j = 1$和$u = 2$，$v = \mathbf{i}$。计算$u'$、$v'$、$u''$以及$f$的两个公式。
2. 为什么不能对$h + j = 2$使用公式@eq:exot-function？在第二个坐标图中出了什么问题？
3. $f$的哪个等值面包含第一个坐标图中的整个集合$\operatorname{Re}(v) = 0$？
:::
