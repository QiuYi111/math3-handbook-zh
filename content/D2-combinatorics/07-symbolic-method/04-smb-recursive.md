---
title: 递归类
---

二叉树或者是空的，或者由一个根和两棵二叉树组成。这个类在自身的描述中出现在等号两边，词典把这一描述转化为生成函数满足的方程。本节针对平面树、Motzkin 路径与 Schröder 路径，以及 Schröder 的括号化，求解这类方程，并读出前几项系数。

## 类的方程

D1 中的二叉树满足$\mathcal{B} = \mathcal{E} + \mathcal{Z} \times \mathcal{B} \times \mathcal{B}$，以节点为原子，所以$B(x) = 1 + x B(x)^2$。这就是@prop:gf-catalan-equation，现在把它当作描述来读。平面树（@def:invol-plane-tree）由一个根和一串平面树组成，因此以顶点为原子时，
$$ \mathcal{P} = \mathcal{Z} \times \operatorname{SEQ}(\mathcal{P}) , \qquad P(x) = \frac{x}{1 - P(x)} . $$ {#eq:smb-plane-trees}
所以$P^2 - P + x = 0$，这个二次方程常数项为 0 的根是$P = (1 - \sqrt{1 - 4x})/2 = x C(x)$。具有$n$个顶点的平面树由$C_{n-1}$计数，正如第 1 章用$n - 1$条边得到的结果。

为何这样的方程只有一个解？为何这个解是该类的级数？在@eq:smb-plane-trees中，右边$x^n$的系数只依赖于$p_1, \dots, p_{n-1}$，因为因子$x$使每一项的次数增加一。因此方程依次求出$p_1, p_2, \dots$，并且恰好只有一个解满足$p_0 = 0$。该类满足这个方程，所以它的级数就是这个解。只要每个对象都由该类中更小的对象构成，这个结论都成立。二次方程有两个根，而这一论证选出正确的那个根，即常数项正确的幂级数。

## 莫茨基路径

长度为$n$的莫茨金路径使用步骤$U = (1, 1)$、$D = (1, -1)$和$H = (1, 0)$，从$(0, 0)$走到$(n, 0)$，并且不越过水平轴。**莫茨金数**$M_n$是长度为$n$的莫茨金路径的条数。@fig:smb-motzkin画出了长度为 4 的九条路径。

::: figure fig:smb-motzkin {fig=d2-smb-motzkin width=1.0}
长度为 4 的 9 条莫茨金路径。步骤$U$和$D$用同一种颜色着色，水平步$H$用另一种颜色着色。删除水平步后得到一条达克路径。在一种情况下是空路径，在六种情况下是半长为 1 的路径，最后两种情况给出半长为 2 的两条路径。
:::

::: proposition prop:smb-motzkin (莫茨金数) {lean="none: needs the class of Motzkin trees and the square root series"}
级数$M(x) = \sum_n M_n x^n$满足$M = 1 + x M + x^2 M^2$，所以
$$ M(x) = \frac{1 - x - \sqrt{1 - 2x - 3x^2}}{2x^2} , \qquad M_n = \sum_{k \ge 0} \binom{n}{2k} C_k . $$ {#eq:smb-motzkin}
前几个值是 $1, 1, 2, 4, 9, 21, 51, 127, 323, 835$。
:::

::: proof
一条莫茨金路径是空的，或者以$H$开头后接一条莫茨金路径，或者以$U$开头。在最后一种情况下，设$D$为首次回到轴的步骤。该路径是$U P_1 D P_2$，其中$P_1$是中间部分，整体上移一，$P_2$是其余部分。这两部分都是莫茨金路径，并且每一组$P_1$和$P_2$的选择都对应一条路径。所以
$$ \mathcal{M} = \mathcal{E} + \mathcal{Z} \times \mathcal{M} + \mathcal{Z} \times \mathcal{M} \times \mathcal{Z} \times \mathcal{M} , $$
以步骤为原子，并且$M = 1 + xM + x^2 M^2$。由上述论证，$x^2 M^2 - (1 - x) M + 1 = 0$中作为幂级数的根是@eq:smb-motzkin。

为了求和，删除莫茨金路径中的水平步。剩下的步骤$U$和$D$构成一条达克路径，因为删除水平步不会改变其他步骤的高度。含有$2k$个这样的步骤的路径，相当于从$n$个步骤中选出$2k$个位置，再选一条半长为$k$的达克路径。因此这样的路径有$\binom{n}{2k} C_k$条。
:::

同一个方程也计数一元-二元树，即每个顶点至多有两个孩子的平面树。这样的树$T$是一个带有零个、一个或两个子树的根，所以$T = x(1 + T + T^2)$，并且$T = x M(x)$。第 2 章用莫茨金数计算汉克尔行列式，第 11 章求出它们的增长速度，约为$3^n$乘以$n$的幂。

## 施罗德路径与括号化

大小为$n$的大施罗德路径使用步骤$U = (1, 1)$、$D = (1, -1)$和平步$F = (2, 0)$，从$(0, 0)$走到$(2n, 0)$，并且不走到轴下方。**大施罗德数**$r_n$是这类路径的条数。不含步骤$F$的施罗德路径是达克路径，所以$r_n \ge C_n$。@fig:smb-schroeder画出了大小为 3 的 22 条路径。

::: figure fig:smb-schroeder {fig=d2-smb-schroeder width=1.0}
大小为 3 的 22 条大施罗德路径，按平坦步数排序：5 条没有平坦步，这些是达克路径；10 条有 1 个平坦步；6 条有 2 个平坦步；1 条有 3 个平坦步。平坦步已着色。
:::

::: proposition prop:smb-schroeder (施罗德数) {lean="none: this library has only the equation of the series, not the paths and the trees"}
1. 级数$R(x) = \sum_n r_n x^n$满足$R = 1 + xR + xR^2$，因此
$$ R(x) = \frac{1 - x - \sqrt{1 - 6x + x^2}}{2x} , $$ {#eq:smb-schroeder}
其值为$1, 2, 6, 22, 90, 394, 1806$。
2. 设$s_n$为具有$n + 1$个叶子的平面树的棵数，其中每个非叶子顶点至少有两个孩子。则$r_n = 2 s_n$对$n \ge 1$成立。
:::

::: proof
1. 一条路径是空的，或者以$F$开头，或者像莫茨金路径那样具有形式$U P_1 D P_2$。这里一个步骤$F$和一对$U, D$的大小都是 1，所以$R = 1 + xR + xR^2$，而@eq:smb-schroeder是作为幂级数的根。

2. 设$\mathcal{S}$为这些树的类，以叶子为原子。一棵树是一个叶子，或者是一个根带一个有至少两棵树的序列，所以$\mathcal{S} = \mathcal{Z} + \operatorname{SEQ}_{\ge 2}(\mathcal{S})$并且
$$ S = x + \frac{S^2}{1 - S} , \qquad \text{that is,} \qquad 2S^2 - (1 + x) S + x = 0 . $$
这个方程恰好有一个常数项为 0 的解，如上所述。令$S = x(1 + R)/2$。则
$$ 2S^2 - (1 + x) S + x = \frac{x}{2} \bigl( x(1 + R)^2 - (1 + x)(1 + R) + 2 \bigr) = \frac{x}{2} \bigl( xR^2 + xR + 1 - R \bigr) = 0 $$
由第 1 部分可知。所以$S = x(1 + R)/2$。$x^{n+1}$的系数给出$s_n = r_n/2$，对$n \ge 1$成立。
:::

第 2 部分中的树是$n + 1$个字母的单词的括号化方式，其中一对括号可以括住两个或更多项。对于三个字母，它们是$abc$、$(ab)c$和$a(bc)$，所以$s_2 = 3$。E. Schröder 在 1870 年统计了它们，数$s_n$就是小施罗德数$1, 1, 3, 11, 45, 197, 903, 4279, 20793, 103049$。最后一个数对应十个字母，出现在普鲁塔克的一篇文字中，注释中有说明。

Go 包`examples/D2/symbolic`通过比较$x^n$的系数，从方程中计算出$M_n$和$r_n$。对于$R$，这给出$r_n = r_{n-1} + \sum_{k=0}^{n-1} r_k r_{n-1-k}$。它的测试对较小的$n$将所有路径逐一枚举，并与计算结果比较。

::: check chk:smb-recursive
1. 使用$M = 1 + xM + x^2 M^2$由$M_0, \dots, M_4$计算出$M_5$。
2. 用@eq:smb-motzkin中的和来检验$M_4 = 9$。
3. 列出四个字母的11种括号化方式 $abcd$。
:::
