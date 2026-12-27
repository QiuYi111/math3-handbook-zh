---
title: 排除周期轨道
---

当内部各平衡点的索引之和为$1$时，索引判据给不出结论。阻尼杜芬系统@eq:phpl-duffing在$(1, 0)$处有一个索引为$1$的焦点，因此索引判据允许存在围绕该焦点的闭轨，也允许存在同时围绕三个平衡点的闭轨。然而，@fig:phpl-duffing的相图显示并没有这样的闭轨，而摩擦正好说明了原因：每转一圈都会损失能量，所以解不可能回到出发点。本节把这一思想化为两个判据：一个用沿解递减的函数，另一个用格林定理。

## 梯度系统

设$V \colon W \to \mathbb{R}$属于$C^2$类。系统$\mathbf{x}' = -\nabla V(\mathbf{x})$称为梯度系统。它的解沿着$V$的图像向下流，穿过等值线，方向是$V$下降最快的方向。

::: proposition prop:phpl-gradient-no-cycle (梯度系统没有闭合轨道) {lean="none: this library has only that V does not increase along a solution, not the strict decrease and not that there is no closed orbit"}
设$V \colon W \to \mathbb{R}$属于$C^2$类。沿$\mathbf{x}' = -\nabla V(\mathbf{x})$的每个非平衡解，$V$都严格减小。因此该系统没有闭轨。
:::

::: proof
设$\mathbf{x}$为一个解。由链式法则
$$ \frac{d}{dt} V(\mathbf{x}(t)) = \nabla V(\mathbf{x}(t)) \cdot \mathbf{x}'(t) = - \lVert \mathbf{x}'(t) \rVert^2 . $$
若对某个$t_0$有$\mathbf{x}'(t_0) = \mathbf{0}$，则$\mathbf{x}(t_0)$是平衡点，且由唯一性，$\mathbf{x}$为常值。所以非平衡解的导数在每一时刻都为负，且$V(\mathbf{x}(t))$严格减小。若这样的解有周期$T > 0$，则$V(\mathbf{x}(T)) = V(\mathbf{x}(0))$，这与严格减小矛盾。
:::

要识别梯度系统，回顾N2中的结论：在星形开集上，属于$C^1$类的向量场是梯度场，当且仅当它的标量旋度为$0$（@prop:li-conservative-closed，@thm:poincare-lemma）。因此，当$W$是星形时，系统@eq:phpl-system是梯度系统，当且仅当$\partial f / \partial y = \partial g / \partial x$在$W$上成立。

::: example ex:phpl-gradient (梯度系统与保守系统)
系统$x' = -2x - 2xy$、$y' = -x^2 - 2y$在$\mathbb{R}^2$上有$\partial f / \partial y = -2x = \partial g / \partial x$。事实上它是$V(x, y) = x^2 y + x^2 + y^2$的$-\nabla V$，且由@prop:phpl-gradient-no-cycle可知它没有闭轨。它的平衡点是$V$的最小值点$(0, 0)$（一个稳定节点）和鞍点$(\pm \sqrt2, -1)$。单摆系统$x' = y$、$y' = -\sin x$不是梯度系统：这里$\partial f / \partial y = 1$，$\partial g / \partial x = -\cos x$。它的向量场与能量的等值线相切，而梯度场会以直角穿过等值线。而且它有许多闭轨。
:::

## 本迪克松-杜拉克判据

设$\Gamma$为一个闭合轨道，设$R$为$\Gamma$及其内部区域。在$\Gamma$上的每一点，场$\mathbf{f}$是某解的速度，因此与$\Gamma$相切，且其沿外法向量$\mathbf{n}$的分量为$0$。由通量形式的格林公式（@prop:green-flux-form）
$$ \iint_R \operatorname{div} \mathbf{f} \, dA = \int_\Gamma \mathbf{f} \cdot \mathbf{n} \, ds = 0 . $$ {#eq:phpl-flux-zero}
所以$\operatorname{div} \mathbf{f} = \partial f / \partial x + \partial g / \partial y$不可能在$R$上处处为正，也不可能处处为负。杜拉克注意到：把向量场乘以一个正函数，轨道不变，但散度会变。

::: definition def:phpl-dulac (杜拉克函数)
设$D \subseteq W$为开集。若属于$C^1$类的函数$B \colon D \to \mathbb{R}$是$\mathbf{f}$在$D$上的**杜拉克函数**，即满足
$$ \operatorname{div} (B \mathbf{f}) = \frac{\partial (B f)}{\partial x} + \frac{\partial (B g)}{\partial y} $$
在$D$的每一点处是$\ge 0$，或在$D$的每一点处是$\le 0$，且在$D$的任意非空开子集上不恒为$0$。
:::

::: lean def:phpl-dulac
:::

常数$B = 1$是$D$上的杜拉克函数，只要$\operatorname{div} \mathbf{f}$在该集合上保持同号。关于开子集的条件允许$\operatorname{div}(B \mathbf{f})$在一条曲线上或几个点处为零。

::: theorem thm:phpl-dulac (本迪克松-杜拉克判据)
设$D \subseteq W$为开集，且$D$中每条简单闭曲线的内部都含于$D$。设$B$是$\mathbf{f}$在$D$上的杜拉克函数。则@eq:phpl-system的闭轨都不在$D$内。
:::

::: proof
设闭轨$\Gamma$位于$D$内，并设$\mathbf{x}$是它上面以最小周期$T > 0$运行的解。在$[0, T]$上，该解是$C^1$类的简单闭曲线，且其切向$\mathbf{x}'(t) = \mathbf{f}(\mathbf{x}(t))$从不等于$\mathbf{0}$。设$U$为$\Gamma$的内部，且$R = \Gamma \cup U$。由对$D$的假设，$R \subseteq D$。向量场$\mathbf{F} = B \mathbf{f}$在开集$D$上属于$C^1$类，所以@prop:green-flux-form对它在$R$上适用。在$\Gamma$的每一点，$\mathbf{F}$是切向的倍数，所以$\mathbf{F} \cdot \mathbf{n} = 0$，并且
$$ \iint_R \operatorname{div} (B \mathbf{f}) \, dA = 0 . $$
不妨设$\operatorname{div}(B \mathbf{f}) \ge 0$在$D$上成立；另一种情形只需把符号反过来。集合$U$是开的且非空，因此按定义存在点$\mathbf{p} \in U$，使$\delta = \operatorname{div}(B \mathbf{f})(\mathbf{p}) > 0$。散度是连续的，所以在$\mathbf{p}$附近的一个圆盘$K \subseteq U$上，散度大于$\delta / 2$。于是$R$上的积分至少为$\frac{\delta}{2} \operatorname{area}(K) > 0$，矛盾。
:::

对$D$的假设对每个星形开集都成立，所以对圆盘、半平面、带状区域和象限也成立。事实上，设$D$关于$\mathbf{c}$是星形的，并设$\mathbf{q} \notin D$。若有点$\mathbf{q} + s(\mathbf{q} - \mathbf{c})$满足$s \ge 0$而落在$D$中，那么它到$\mathbf{c}$的线段在$D$中，并经过$\mathbf{q}$。所以从$\mathbf{q}$出发、背离$\mathbf{c}$的半直线避开$D$，从而也避开$D$中的每条曲线。无界连通集若避开一条简单闭曲线，就落在它的外部。因此$\mathbf{q}$在$D$中每条简单闭曲线的外部。

::: example ex:phpl-dulac-duffing (摩擦排除了循环.)
对阻尼杜芬系统@eq:phpl-duffing，$\operatorname{div} \mathbf{f} = \frac{\partial y}{\partial x} + \frac{\partial}{\partial y}\big( x - x^3 - \tfrac14 y \big) = -\tfrac14$。所以$B = 1$是$\mathbb{R}^2$上的杜拉克函数，该系统完全没有闭轨。对$x'' + c x' + U'(x) = 0$也一样，只要$c \ne 0$非零、$U$属于$C^2$类，因为散度为$-c$。
:::

::: example ex:phpl-dulac-lv (洛特卡与沃尔特拉的脆弱循环.)
设 $a, b, c, d, e > 0$，且让猎物相互竞争：
$$ x' = x (a - e x - b y) , \qquad y' = y (-c + d x) . $$ {#eq:phpl-lv-logistic}
这里$\operatorname{div} \mathbf{f} = a - 2 e x - b y - c + d x$在$Q$中既有正值又有负值，而$B = 1$也帮不上忙。在开象限$Q$上取$B(x, y) = 1 / (x y)$。则$B \mathbf{f} = \big( (a - e x - b y) / y , \, (-c + d x) / x \big)$，并且
$$ \operatorname{div} (B \mathbf{f}) = -\frac{e}{y} + 0 < 0 \quad \text{on } Q . $$
象限是凸的，所以由@thm:phpl-dulac，$Q$中没有闭轨。这就是@pit:phpl-lv-fragile的断言。
:::

同一个函数$B = 1 / (x y)$对洛特卡–沃尔特拉系统@eq:phpl-lotka-volterra本身不提供信息，这就是$e = 0$的情形。这时$\operatorname{div}(B \mathbf{f}) = 0$在整个$Q$上成立，且该系统过$Q$中除$\mathbf{p}$以外的每一点都有闭轨。当$\operatorname{div}(B \mathbf{f}) = 0$在星形集上成立时，向量场$(-B g, B f)$的标量旋度为$0$，所以由@thm:poincare-lemma，它是某个函数$H$的梯度，而$H$是首次积分：$\frac{d}{dt} H(\mathbf{x}) = -B g f + B f g = 0$。当$B = 1/(xy)$时，这个$H$除符号外就是函数@eq:phpl-lv-integral。

对竞争模型@eq:phpl-competition，同一个$B = 1/(xy)$给出$Q$上的$\operatorname{div}(B \mathbf{f}) = -1/y - 1/x < 0$，于是$Q$中也没有闭轨。@ex:phpl-competition-no-cycle用索引发现了这一点。杜拉克判据不需要知道平衡点，并且对$x' = x(a_1 - b_1 x - c_1 y)$、$y' = y(a_2 - b_2 x - c_2 y)$只要$b_1, c_2 > 0$就成立，即使$Q$中的平衡点是索引为$1$的节点。

一般没有固定的办法找到杜拉克函数。对种群模型，若坐标轴是不变的，可试$B = x^p y^q$，并选指数使散度变简单。对方程$x'' + h(x, x') = 0$，先试$B = 1$，再试$B = e^{k x}$或$B = e^{k y}$。

## 判据在哪里失效

当散度变号时，@thm:phpl-dulac的判据仍然能说明闭轨不能在哪里。@fig:phpl-dulac给出了两种情形。

::: example ex:phpl-van-der-pol-strip (范德波尔系统的带状区域)
当$\mu > 0$时，范德波尔方程$x'' - \mu (1 - x^2) x' + x = 0$化成的系统是
$$ x' = y , \qquad y' = \mu (1 - x^2) y - x . $$ {#eq:phpl-van-der-pol}
它的散度为$\mu (1 - x^2)$，在带状区域$|x| < 1$上为正。该带是凸的，所以其中没有闭轨。唯一的平衡点是$(0, 0)$，迹为$\mu > 0$，行列式为$1$，是一个索引为$1$的不稳定节点或焦点。第12章证明了该系统有闭轨，并且指出它只有一个。由此例可知，该轨道必须离开这条带，正如@fig:phpl-dulac（a）中的强调曲线那样。
:::

::: figure fig:phpl-dulac {fig=n4-phpl-dulac panels=2 width=1.0}
当散度保持同号时。（a）当$\mu = 1$时，范德波尔系统@eq:phpl-van-der-pol：散度在阴影带$|x| < 1$上为正，闭合轨道（强调）离开该带。（b）系统@eq:phpl-ring：散度$2 - 4 r^2$在阴影环$r > 1/\sqrt2$上为负，但单位圆（强调）仍是其中的闭轨，因为这个环有洞。
:::

::: pitfall pit:phpl-dulac-holes (该区域不能有洞)
对$D$的假设不能去掉。在极坐标下，系统
$$ x' = x (1 - x^2 - y^2) - y , \qquad y' = y (1 - x^2 - y^2) + x $$ {#eq:phpl-ring}
是$r' = r(1 - r^2)$、$\theta' = 1$，所以单位圆是闭轨，逆时针运行。散度为$2 (1 - r^2) - 2 x^2 - 2 y^2 = 2 - 4 r^2$，在环$D = \{ r > 1/\sqrt2 \}$上为负，而单位圆位于$D$中。证明之所以失效，是因为圆的内部包含圆盘$r \le 1/\sqrt2$，它不属于$D$，而圆盘内散度为正。在环上，格林定理能给出的结论是：绕洞的闭轨至多有一个（@exr:phpl-dulac-annulus）。
:::

本章的三个判据都无法证明存在闭合轨道。这属于第12章的内容，其中系统@eq:phpl-ring就是第一个例子，它有一个圆形吸引轨，吸引除平衡点外的所有轨道。

::: check chk:phpl-dulac
1. $x' = y + x^3$、$y' = -x + y^3$是否有闭合轨道？
2. $x' = y$、$y' = x$是梯度系统吗？$x' = y$、$y' = -x$呢？
3. 为什么@thm:phpl-dulac与$B = 1/(xy)$不能用于排除@eq:phpl-lotka-volterra的闭合轨道？
:::
