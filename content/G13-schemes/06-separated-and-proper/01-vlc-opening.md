---
title: 极限
---

## 一个运动点是一个态射

设$k$为一个域。在仿射线上运动的点是时间$t$的函数，例如$t \mapsto t^2$或$t \mapsto 1/t$。我们只关心接近$0$的时刻。因此我们取多项式商构成的函数，并允许在$0$处有极点。这些构成了域$K = k(t)$的元素。在$0$处无极点的函数构成环$R = k[t]_{(t)}$。这是一个离散赋值环，其分式域为$K$。

坐标为$\varphi \in K$的动点是同态$k[x] \to K$，$x \mapsto \varphi$。用概形的语言来说，它是态射$a : \operatorname{Spec} K \to \mathbb{A}^1_k$。概形$\operatorname{Spec} R$有两个点。一般点携带$\operatorname{Spec} K$，闭点是时间$t = 0$。因此$\operatorname{Spec} R$是$\operatorname{Spec} K$与时间$0$的组合。

这给出了问题的精确形式。设$X$为一个$k$-方案，$a : \operatorname{Spec} K \to X$是一个$k$-态射。是否存在一个$k$-态射$c : \operatorname{Spec} R \to X$，其与$\operatorname{Spec} K \to \operatorname{Spec} R$的复合等于$a$？如果存在这样的态射，则称闭点的像为$a$的一个*极限*。此定义中不涉及距离。关于“接近$0$”的唯一信息是环$R$，即哪些函数具有极点。

## 二、零和一

::: example ex:vlc-three-schemes (四种方案中有一种动作)
设点$a$的坐标为$t$。

1. *仿射直线*。一个态射$\operatorname{Spec} R \to \mathbb{A}^1_k$是$R$中的一个元素。由于$t \in R$，存在一个扩张$c$，它在$t = 0$处的值是原点。坐标为$1/t$的点在$\mathbb{A}^1_k$中没有极限，因为$1/t \notin R$。
2. *没有原点的直线。* 它是 $\operatorname{Spec} k[x, x^{-1}]$。从 $\operatorname{Spec} R$ 到的态射是 $R$ 的单位。元素 $t$ 不是单位，因此 $a$ 没有极限。
3. *具有两个原点的直线。* 它由两部分组成 $U_1$ 和 $U_2$，这两部分都同构于仿射线（@ex:schm-two-origins）。从局部环的谱到仿射部分的态射 $c$，其像位于其中一个仿射部分中（@eq:schm-local-in-affine）。在每一部分中，由第1节可知存在一个 $a$ 的延拓。在 $U_1$ 中，极限是第一个原点 $o_1$；在 $U_2$ 中，极限是第二个原点 $o_2$。因此 $a$ 有两个极限。
4. *射影直线。* 由@thm:schm-local-points，态射$\operatorname{Spec} R \to \mathbb{P}^1$是$R$中一对元素$(b_0, b_1)$，其中一个是单位，相差$R$中的单位。移动$(1 : t)$与$(1 : 1/t)$都由这样的对给出，因为$(1 : 1/t) = (t : 1)$。在$t = 0$处我们读出极限$(1 : 0)$与$(0 : 1)$。
:::

在第4部分中，极限是唯一的。设$(b_0, b_1)$和$(\lambda b_0, \lambda b_1)$为两个这样的单点对，且满足$\lambda \in K^\times$。第一个对具有一个单位$b_i$，所以$\lambda = \lambda b_i/b_i$位于$R$内。由对称性可知，$1/\lambda$位于$R$内。因此，$\lambda$是$R$的一个单位，这两个对在$t = 0$处有相同的值。

::: pitfall pit:vlc-limit-topology
这种意义下的极限不是扎里斯基拓扑中的极限。在$\mathbb{A}^1_{\mathbb{C}}$的扎里斯基拓扑中，序列$1, 2, 3, \dots$收敛于每一个点。这里所说的“极限”属于从$\operatorname{Spec} K$到环$R$的态射，而不是点列的极限。
:::

## 同样的问题适用于数字。

将$k[t]_{(t)}$替换为$\mathbb{Z}_{(p)}$，对于素数$p$而言。这是不含$p$于分母的分数环。它的分式域是$\mathbb{Q}$，其剩余域是$\mathbb{F}_p$。有理点$\operatorname{Spec}\mathbb{Q} \to \mathbb{A}^1_{\mathbb{Z}}$是一个有理数。“在时刻$0$的值”现在是它对$p$的模余数。

数字$3/5$模$2$、$3$、$7$的余数不为零，模$5$的余数为零。在射影直线上，它是点$(5 : 3)$。模$5$时，它是$(0 : 1)$，即无穷远点。在第3章的第一幅图（@fig:schm-opening）中，你见过这条路径遍历所有素数。在@sec:schm-projective-points的结尾，$\mathbb{P}^n$中一个点的路径遍历了整个$\operatorname{Spec}\mathbb{Z}$。我们现在要研究的正是这个性质。

## 两个问题

对于态射$X \to S$和环$R$这样的环，有两个问题。

- 一个运动的点是否*至多有一个*极限？如果$X$中的点被加倍，答案是否定的。这就引出了分离态射（@sec:vlc-separated到@sec:vlc-valuative-separated）。
- 一个运动的点是否*至少有一个*极限？如果$X$中的点缺失，答案是否定的。这就引出了真态射（@sec:vlc-proper到@sec:vlc-curves）。

离散赋值环不足以处理所有概形。一般而言，我们需要环$R$及其分式域$K$，使得对每个$\varphi \in K^\times$，$\varphi$和$1/\varphi$中有一个属于$R$。这样的环称为赋值环（@def:dede-valuation-ring）。对赋值环，每个$\varphi$在闭点处有值，或者$1/\varphi$在该点处的值为$0$。

::: check chk:vlc-opening
1. $\mathbb{A}^1_k$上的运动$t^2 + 1$、$(t + 1)/t$和$t/(t + t^2)$中哪些有极限？求出它。
2. 设$X$是不含原点的平面。运动$(t, t^2)$在$X$中是否有极限？运动$(t, 1 + t)$呢？
3. 将$\mathbb{A}^1_k$的两个副本沿$\mathbb{A}^1_k \setminus \{0\}$按$u = 1/t$粘合。你得到的是什么概形？为什么运动$t$在那里只有一个极限，而有三个原点的直线拥有同样的部分？
4. 对于哪些素数$p$，$7/12$在$\mathbb{A}^1_{\mathbb{Z}}$中有极限？求$p = 5$的极限。
:::
