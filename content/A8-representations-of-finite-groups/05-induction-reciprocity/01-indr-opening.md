---
title: 从子群到群
---

子群$H$与群$G$以及群$G$相互传递表示，方向为双向。从$G$到$H$的步骤很简单：保留$H$中元素的矩阵，忽略其余元素。从$H$到$G$的步骤则需要构造，如@fig:indr-opening所示，每条余类对应一条线，得到一个维度为$3$的空间。本节处理简单方向。其余章节处理另一方向。

全章中，$G$是有限群，$H$是它的子群，所有表示都在$\mathbb{C}$上定义，且维数有限。

## 限制

::: definition def:indr-restriction (限制)
设$\rho: G \to \mathrm{GL}(V)$为表示。**表示的$\rho$在$H$上的限制**是$H$在同一个空间$V$上的表示$\operatorname{Res}^G_H \rho = \rho|_H$。若$\rho$的特征标为$\chi$，则限制表示的特征标为限制特征标$\operatorname{Res}^G_H \chi = \chi|_H$。对$G$上的类函数$\varphi$，$\operatorname{Res}^G_H \varphi = \varphi|_H$的定义方式相同。
:::

::: lean def:indr-restriction
:::

用A6的语言说，$\operatorname{Res}^G_H V$是把标量限制到$\mathbb{C}[H]$上的$\mathbb{C}[G]$-模$V$，A6把它记作$\operatorname{Res} V$。当清楚时，记号中省略$G$和$H$。

限制保持次数，并将直和、对偶与张量积转化为$H$中的相同运算。因此，$\operatorname{Res}$将特征映射为特征，且在类函数上是可加和可乘的。若$K \le H \le G$，则$\operatorname{Res}^H_K \operatorname{Res}^G_H = \operatorname{Res}^G_K$。$G$的类函数在$H$上限制后仍为类函数，因为$H$中互为共轭的元素在$G$中也是共轭的。但逆命题不成立：$H$中的两个元素可能在$G$中共轭，却不在$H$中共轭。例如，$3$-循环$(1\ 2\ 3)$和$(1\ 3\ 2)$在$S_4$中是共轭的，但在$A_4$中不共轭，如第5.5节所示。

## 先不可约，再可约

不可约表示限制后可以是可约的。设$V$是三角形所在的平面，特征$\chi = 2, 0, -1$是$S_3$在$1$、$(1\ 2)$和$(1\ 2\ 3)$这三个类上的特征。它不可约，依据是@thm:chor-irreducibility，因为$\langle \chi, \chi \rangle = \frac{1}{6}(4 + 0 + 2) = 1$。

把$V$限制到$C_3 = \langle r \rangle$上，其中$r = (1\ 2\ 3)$。旋转$r$的特征值为$\omega$和$\omega^2$，其中$\omega = e^{2\pi i/3}$。设$\lambda$是$C_3$的线性特征，满足$\lambda(r) = \omega$。则$\operatorname{Res}\chi$在$1, r, r^2$处的值为$2, -1, -1$，而这也是$\lambda + \bar\lambda$的取值，因为$\omega + \omega^2 = -1$。所以$\operatorname{Res}^{S_3}_{C_3} V$是两条直线的直和，它们是$r$的特征直线。

将 $V$ 限制在 $C_2 = \langle (1\ 2) \rangle$ 上。反射 $(1\ 2)$ 的特征值为 $1$ 和 $-1$。因此 $\operatorname{Res}\chi = 1 + \varepsilon$，其中 $\varepsilon$ 是 $C_2$ 的非平凡特征。

在两种情况下，$\chi$的次数$2$都分给了次数为$1$的特征。阿贝尔群的所有不可约特征次数都是$1$（@thm:rgal-abelian-degree-one），所以任何表示限制到阿贝尔子群上，都是一些直线的和。5.5节把这个结论反过来用：限制到子群后，可以限制$G$的不可约特征的次数。

## 两个群上的内积

现在两组都带有类函数的内积。将群写成下标：$\langle \varphi, \psi \rangle_G$表示$G$上的类函数的内积，$\langle \varphi, \psi \rangle_H$表示$H$上的类函数的内积，均如@def:chor-inner-product所列。$H$的不可约特征$\psi$在$\operatorname{Res}\chi$中的重数由@cor:chor-multiplicity给出，等于$\langle \operatorname{Res}\chi, \psi \rangle_H$。在这个例子中，$\langle \operatorname{Res}\chi, \lambda \rangle_{C_3} = \frac{1}{3}(2 \cdot 1 + (-1)\bar\omega + (-1)\omega) = \frac{1}{3}(2 + 1) = 1$。

同样的公式也适用于限制的范数。对于一个不可约$\chi$，
$$ \langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_H = \frac{1}{|H|}\sum_{h \in H}|\chi(h)|^2 \le \frac{1}{|H|}\sum_{g \in G}|\chi(g)|^2 = [G : H]. $$
一个不可约特征在索引为$2$的子群上的限制，其范数为$1$或$2$。它可能是不可约的，也可能是两个不同的不可约特征之和。对于$S_3$和$C_3$所表示的平面，其范数为$2$。

::: check chk:indr-opening
1. 将字符$\chi_3 = 3, 1, -1, 0, -1$在$S_4$中限制于$S_3$，并取点$4$的稳定子。结果是什么？
2. 证明一个线性特征在子群上限制为一个线性特征。
3. 设$\chi$不可约，且设$[G : H] = 2$。证明当$\chi$在$H$外某元素处不等于$0$时，$\operatorname{Res}\chi$不可约。
:::
