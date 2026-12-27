---
title: 点与拓扑
---

## 点及其所在领域

回顾A7：$\operatorname{Spec} A$中的点是$A$的素理想（@def:prsp-spectrum）。谈到一个点时，我们常用$x$表示它，用$\mathfrak{p}_x$表示对应的素理想。闭集是包含某个理想$I$的素理想构成的集合$V(I)$，以及集合
$$ D(f) = \{ x \in \operatorname{Spec} A : f \notin \mathfrak{p}_x \} , \qquad f \in A , $$
构成拓扑的一个基，为$D(f) \cap D(g) = D(fg)$。每个$D(f)$都是准紧的（@exr:prsp-basic-open）。零环没有素理想，因此其谱是空集。

素理想$\mathfrak{p}_x$有剩余域（@def:lclz-residue-field）。在本书中，它属于该点。

::: definition def:aff-residue-field (剩余域与取值)
设$x$是$\operatorname{Spec} A$中的一点，对应的素理想为$\mathfrak{p} = \mathfrak{p}_x$。点$x$的**剩余域**是域
$$ \kappa(x) = A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}} , $$
它也是$A/\mathfrak{p}$的分式域。元素$f \in A$在$x$处的*取值*$f(x) \in \kappa(x)$，是$f$在$A \to A/\mathfrak{p} \to \kappa(x)$下的像。
:::

::: lean def:aff-residue-field
:::

$A \to \kappa(x)$的核是$\mathfrak{p}_x$。所以$f(x) = 0$当且仅当$f \in \mathfrak{p}_x$。如同A7，$V(I)$是$I$中各元素的公共零点构成的集合，而$D(f)$是$f$不为零的点的集合。分数$a/s \in A_{\mathfrak{p}}$在$x$处也有值，即商$a(x)/s(x)$，因为$s(x) \ne 0$。若$\mathfrak{p}$是极大理想，则$A/\mathfrak{p}$本身已是域，且它就是$\kappa(x)$。极大理想是闭点，因为$x$的闭包是$V(\mathfrak{p}_x)$（@ex:prsp-closure-point）。

::: example ex:aff-z12 ($\mathbb{Z}/12$的谱)
$\mathbb{Z}/12$的素理想是$(2)$和$(3)$。两者都是极大理想，剩余域分别为$\mathbb{F}_2$和$\mathbb{F}_3$。因此$\operatorname{Spec}\mathbb{Z}/12$有两个闭点。$n$的类在第一个点上的值是$n$模$2$，在第二个点上的值是$n$模$3$。共有六对值，但有十二个元素。元素$6$在两个点上的值都是$0$，而在$\mathbb{Z}/12$中为$6 \ne 0$。这是可能的，因为$6^2 = 36 = 0$。由@thm:prsp-nilradical可知，环中的一个元素在所有点上的值都为$0$，当且仅当它是幂零元。
:::

## 一个域上的仿射线

设$k$是一个域。环$k[x]$是主理想整环。所以它的素理想是$(0)$以及由首一不可约多项式$f$生成的理想$(f)$。第二类是闭点，其剩余域是$k[x]/(f)$，是$k$的次数为$\deg f$的扩张。对应素理想$(0)$的点$\eta$是泛点。它的闭包是整个直线，其剩余域是$k(x)$。多项式在$\eta$处的值就是该多项式本身，视为$k(x)$中的元素。

若$k$是代数闭域，则首一不可约多项式是形如$x - a$的多项式，其中$a \in k$。所以闭点是$k$中的元素，所有闭点的剩余域都是$k$，而$f$在$(x - a)$处的值是$f(a)$。除点$\eta$外，这就是G7中的仿射线。

在$\mathbb{R}$上，闭点有两种。理想$(x - a)$有剩余域$\mathbb{R}$，其中$a \in \mathbb{R}$。理想$(x^2 + bx + c)$有剩余域$\mathbb{R}[x]/(x^2 + bx + c) \cong \mathbb{C}$，其中$b^2 < 4c$。这样的多项式在$\mathbb{C} \setminus \mathbb{R}$中有两个根$z$和$\bar z$。所以$\operatorname{Spec}\mathbb{R}[x]$的闭点是复共轭在$\mathbb{C}$上的轨道（@exr:prsp-real-line），我们可以把它们画成一个闭半平面。这是@fig:aff-line的右半部分。

::: figure fig:aff-line {fig=g13-aff-line width=0.95}
左图：$\operatorname{Spec}\mathbb{C}[x]$的闭点是复数。右图：$\operatorname{Spec}\mathbb{R}[x]$的闭点是边界上的实数，以及半平面内部的共轭数对。左边的点$1 + i$和$1 - i$在右边位于同一点$(x^2 - 2x + 2)$之上。空心点是泛点。
:::

图中隐藏了两件事。泛点在图中没有位置。它位于每个非空开集中。另外，拓扑也不是纸面上的拓扑。除整个空间外，闭集只能是有限个闭点的集合。所以单位圆盘内的闭点在$\operatorname{Spec}\mathbb{C}[x]$中是稠密的，且任意两个非空开集都不相交。

## 整数上的仿射直线

空间$\operatorname{Spec}\mathbb{Z}[x]$是**整数上的仿射线**。由@exr:prsp-dim-zx可知，它有四种点。下表中，$p$是素数，$f \in \mathbb{Z}[x]$是次数为正的本原不可约多项式，$g \in \mathbb{Z}[x]$是首一的，且模$p$的约化$\bar g$不可约。

| 素理想 | 剩余域 | 点的闭包 |
| --- | --- | --- |
| $(0)$ | $\mathbb{Q}(x)$ | 全空间 |
| $(p)$ | $\mathbb{F}_p(x)$ | $p$上的纤维，是$\operatorname{Spec}\mathbb{F}_p[x]$的一个拷贝 |
| $(f)$ | $\mathbb{Q}[x]/(f)$ | 曲线 $V(f)$ |
| $(p, g)$ | $\mathbb{F}_p[x]/(\bar g)$ | 一个点 |

包含映射$\mathbb{Z} \to \mathbb{Z}[x]$给出映射$\operatorname{Spec}\mathbb{Z}[x] \to \operatorname{Spec}\mathbb{Z}$，它把素理想$P$映到$P \cap \mathbb{Z}$。在点$(p)$上方的素理想是包含$p$的素理想。它们是$\mathbb{F}_p$上的仿射线的点。在点$(0)$上方的素理想有$(0)$和$(f)$，它们构成$\mathbb{Q}$上的仿射线。所以$\mathbb{Z}$上的仿射线是所有素域上的仿射线构成的族。多项式$F \in \mathbb{Z}[x]$是这个族上的函数，若$F$是本原的且次数为正，则它的零点构成一条曲线，这条曲线与除有限个以外的所有纤维相交。@fig:aff-zx展示了曲线$x^2 + 1 = 0$和函数$2x - 1$。

::: figure fig:aff-zx {fig=g13-aff-zx width=0.95}
空间$\operatorname{Spec}\mathbb{Z}[x]$及其在$2$、$3$、$5$和$7$上的纤维。这些点由一个程序算出。点$(p, x - r)$在其纤维中的高度为$r/p$。曲线上的点：即$V(x^2 + 1)$中的点。在$2$上方有一个点，计两次。在$3$和$7$上方各有一个点，其剩余域的次数为$2$，画成空心。在$5$上方有两个点。方框：函数$2x - 1$的零点。在$2$上方没有零点。纤维之间，曲线只是示意。在$3$和$7$处相交的点不是奇点。
:::

::: example ex:aff-gauss-points ($x^2 + 1 = 0$在$2$、$3$和$5$上的点)
$V(x^2 + 1)$在$p$上方的点$(p, g)$，由$x^2 + 1$在$\mathbb{F}_p[x]$中的不可约因式$\bar g$给出。

1. $p = 2$：这里$x^2 + 1 = (x + 1)^2$。唯一的点是$(2, x + 1)$，剩余域是$\mathbb{F}_2$。
2. $p = 3$：$\mathbb{F}_3$中的平方是$0$和$1$，所以$-1 = 2$不是平方，而$x^2 + 1$不可约。唯一的点是$(3, x^2 + 1)$。它的剩余域有$9$个元素。
3. $p = 5$：$2^2 = 4 = -1$，所以$x^2 + 1 = (x - 2)(x - 3)$。这两个点是$(5, x - 2)$和$(5, x - 3)$，剩余域是$\mathbb{F}_5$。

这条曲线还有一个点，即素理想$(x^2 + 1)$本身。它投影到$(0)$上，其剩余域为$\mathbb{Q}(i)$。所有这些点共同构成闭集$V(x^2 + 1)$，它是$\operatorname{Spec}\mathbb{Z}[x]/(x^2 + 1) = \operatorname{Spec}\mathbb{Z}[i]$的一个副本，即由@sec:aff-fibres对所有$p$计数得到的仿射空间。此处查@prop:prsp-functorial核对。
:::

::: example ex:aff-half (函数 $2x - 1$)
我们寻找使$F = 2x - 1$取值$0$的闭点。在点$(p, x - r)$处，其值为$2r - 1 \in \mathbb{F}_p$。对于奇素数$p$，它恰好在唯一的同余类$r$处为$0$，该同余类是$2$的逆元，即$r = (p + 1)/2$。所以零点为$(3, x - 2)$、$(5, x - 3)$、$(7, x - 4)$等，每个奇素数对应一个。在$\mathbb{F}_p[x]$中，多项式$2x - 1$的次数为$1$。因此不存在满足$\deg g \ge 2$的点$(p, g)$是零点。

对于$p = 2$的多项式是$-1 = 1$。所以在$2$处的纤维上，该函数在每一点的值都是$1$，那里没有零点。这条曲线是数$1/2$的图像，其极点位于$2$。
:::

::: pitfall pit:aff-fibre-dot (一条曲线在纤维中的点，可能比图上显示的多。)
点$V(x^2 + 1)$位于$3$上方，在$\mathbb{F}_3$中没有坐标，因此高度为$0$、$1$、$2$的图形中无法容纳该点。如果你只在$\mathbb{F}_p$中寻找根，就会遗漏所有次数至少为$2$的点。纤维上的点是不可约因式，而不是根。
:::

::: check chk:aff-points
1. 求$\operatorname{Spec}\mathbb{Q}[x]$中使$x^4 - 4$为零的点，以及它们的剩余域。
2. 在$\operatorname{Spec}\mathbb{Z}/12$的哪些点上，$10$的类为零？$\mathbb{Z}/12$中的哪些元素在所有点上与$10$的值相同？
3. 设$k$是代数闭域。在$\operatorname{Spec} k[x]$的泛点处，$x^2 + 1$的值是多少？它是否对某个元素$k$为零？
4. 求$V(3x - 1) \subseteq \operatorname{Spec}\mathbb{Z}[x]$中位于$2$、$3$和$5$之上的点。
:::
