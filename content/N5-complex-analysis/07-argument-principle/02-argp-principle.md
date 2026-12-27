---
title: 辐角原理
---

$f'/f$ 的留数是零点的阶数，以及极点阶数的相反数。留数定理将它们相加。结果算出闭曲线内部的零点数减去极点数，而 @eq:argp-substitution 把这个计数转化为像曲线绕 $0$ 的绕数。

## 定理

::: theorem thm:argp-argument-principle (辐角原理) {lean="none: rests on thm:res-residue-theorem"}
设 $U$ 为开集，$f$ 在 $U$ 上亚纯，且在 $U$ 的每个连通分支上不恒为 $0$。设 $\Gamma$ 是 $U$ 中的环路，不经过 $f$ 的任何零点和极点，且对每个 $w \notin U$ 有 $n(\Gamma, w) = 0$。则 $f$ 只有有限个零点和极点 $c$ 满足 $n(\Gamma, c) \ne 0$，并且
$$ \frac{1}{2\pi i} \oint_\Gamma \frac{f'(z)}{f(z)} \, dz = \sum_{a} n(\Gamma, a) \, m_a - \sum_{b} n(\Gamma, b) \, m_b , $$ {#eq:argp-principle}
其中 $a$ 遍历 $f$ 的零点，$b$ 遍历其极点，$m_a$ 和 $m_b$ 分别是它们的阶数。
:::

::: proof
设$K$为迹$\Gamma^*$与点集$w \notin \Gamma^*$的并集，且满足$n(\Gamma, w) \ne 0$。索引在$\Gamma^*$（@thm:cint-index-integer）之外局部不变，因此$K$的补集是开集，而$K$是闭集。它有界，因为索引在无界连通分支上为$0$。所以$K$是紧集，且$K \subseteq U$由$\Gamma$的假设得出。

设$Z$为$f$的零点和极点集合。它在$U$中没有极限点，因此其在$K$中的部分是有限的：若存在无限多个点，则根据@thm:cpt-heine-borel，这些点将在$K$中有一个极限点。集合$Z \setminus K$在$U$中是闭集，所以$U' = U \setminus (Z \setminus K)$是开集。循环$\Gamma$位于$U'$内，且对每个$w \notin U'$，都有$n(\Gamma, w) = 0$，因为这样的$w$要么在$U$之外，要么在$K$之外。

在$U'$上，函数$f'/f$除了在有限点集$S = Z \cap K$外是全纯的。根据留数定理（@thm:res-residue-theorem），
$$ \frac{1}{2\pi i} \oint_\Gamma \frac{f'}{f} \, dz = \sum_{c \in S} n(\Gamma, c) \operatorname{Res}(f'/f, c) . $$
由@prop:argp-log-derivative-residues可知，零点处的残数为$m_c$，极点处的残数为$-m_c$。位于$K$外的$Z$中的点，其指数为$0$，所以加上这些点不改变结果，总和为@eq:argp-principle。
:::

我们称@thm:argp-argument-principle为**幅角原理**。在大多数应用中，$\Gamma$是一条闭曲线$\gamma$，它逆时针绕过有界区域$D$一圈，且$\bar D \subseteq U$。指数在$D$上为$1$，在$\bar D$外为$0$，所以
$$ \frac{1}{2\pi i} \oint_\gamma \frac{f'(z)}{f(z)} \, dz = Z_f - P_f , $$ {#eq:argp-inside}
其中$Z_f$和$P_f$分别是$f$在$D$内的零点数和极点数，每个按其阶数计数。对于全纯函数$f$，积分仅计算零点。

## 幅角的变化

由@eq:argp-substitution可知，$f'/f$沿$\gamma$的积分等于$dw/w$沿像曲线$f \circ \gamma$的积分。即$2\pi i$乘以$f \circ \gamma$关于$0$的指数（@def:cint-index）。所以
$$ Z_f - P_f = n(f \circ \gamma, 0) = \frac{1}{2\pi} \Delta_\gamma \arg f . $$ {#eq:argp-winding}
$\gamma$内零点个数减去极点个数，等于$t$遍历参数区间时$f(\gamma(t))$绕$0$转过的圈数。这解释了它的名称。@fig:argp-count画出一个三次函数，它在单位圆内有两个零点、圆外有一个零点，并画出单位圆的像。

::: figure fig:argp-count {fig=n5-argp-count width=1}
(a) $f(z) = (z - 1/2)(z + 2i/5)(z - 9/5)$的零点$1/2$、$-2i/5$和$9/5$；其中两个位于单位圆内。(b) $f$下单位圆的像，沿逆时针方向绕行。它两次穿过正实射线，每次都是从下方穿到上方，因此它绕$0$两圈。
:::

像第3章那样，可以从图中读出指数。从$0$引一条射线，像曲线与它只相交于有限个点，且不沿切线方向通过。逆时针方向穿过的交点记为$+1$，其余的交点记为$-1$。总和就是指数。在@fig:argp-count中，像曲线两次穿过正实半轴的方向都是逆时针，计数为$2$。

同样的论证适用于$f - w$，其中$w$是$f$在$\gamma^*$上不取的值。如果$f$在$U$上全纯，那么
$$ \frac{1}{2\pi i} \oint_\gamma \frac{f'(z)}{f(z) - w} \, dz = n(f \circ \gamma, w) $$ {#eq:argp-w-points}
等于$f(z) = w$在$D$中的解的个数，按重数计算。由@thm:cint-index-integer可知，当$w$在像曲线的补集的一个连通分支中移动时，这个数保持不变。

::: example ex:argp-opening-cubic (大圆上的三次函数)
设$p(z) = z^3 - z + 1/2$和$\gamma = C(0, 3/2)$，如章节开头所述。在圆上，$|z^3| = 27/8$和$|-z + 1/2| \le 2$。因此$p(z) = z^3 (1 + u(z))$与$|u(z)| \le 16/27 < 1$。$z^3$的辐角增加$6\pi$，而$1 + u(z)$的辐角回到初始值，因为$1 + u(z)$保持在圆盘$D(1, 1)$内，其中连续辐角位于$(-\pi/2, \pi/2)$。所以$\Delta_\gamma \arg p = 6\pi$，且$p$在$D(0, 3/2)$中有三个零点。
:::

这个例子中的论证，就是下节罗歇定理的证明。

::: pitfall
幅角原理按重数计算零点。函数$z^2$在$0$处有一个零点，但$\frac{1}{2\pi i} \oint_{C(0, 1)} \frac{2z}{z^2} \, dz = 2$。它还需要$f$在曲线上既没有零点也没有极点：若$f(z) = z - 1$在$C(0, 1)$上，积分不存在。
:::

::: check chk:argp-principle
1. 计算$\frac{1}{2\pi i} \oint_{C(0, 4)} \frac{f'}{f} \, dz$，其中$f(z) = \tan z$。
2. 设$p$为次数为$n$的多项式。证明对所有充分大的$R$，有$\frac{1}{2\pi i} \oint_{C(0, R)} \frac{p'}{p} \, dz = n$。
3. $C(0, 1)$在$f(z) = z^5 + 1/10$下的像绕$0$转了几圈？
:::
