---
title: 准素分解
---

## 准素理想

在$\mathbb{Z}$中，由因式分解$360 = 2^3 \cdot 3^2 \cdot 5$得到理想$(360)$是如下交集
$$ (360) = (8) \cap (9) \cap (5) , $$
因为一个数是$360$的倍数，当且仅当它是$8$、$9$和$5$的倍数。右边的理想是素理想的幂。在不是唯一分解整环的环中，元素的因式分解可能不存在，但这一交集以新的形式保留下来。这些部分就是准素理想。

::: definition def:noeth-primary (准素理想)
环$R$的理想$Q \neq R$称为**准素理想**，如果由$ab \in Q$和$a \notin Q$可推出：对某个$n \geq 1$，有$b^n \in Q$。
:::

::: lean def:noeth-primary
:::

素理想是准素的，取$n = 1$即可。换句话说，$Q$是准素的，当且仅当$Q \neq R$且$R/Q$的每个零因子都是幂零元。当对某个$a \notin Q$有$ab \in Q$时，$b$的类是$R/Q$的零因子；当$b^n \in Q$时，它是幂零元。

理想$I$的*根*是集合
$$ \sqrt{I} = \{ a \in R : a^n \in I \text{ for some } n \geq 1 \} . $$
它包含$I$。例如$\mathbb{Z}$中的$\sqrt{(12)} = (6)$，以及$F[x, y]$中的$\sqrt{(x^2, y)} = (x, y)$。

::: proposition prop:noeth-primary-radical (准素理想的根)
若$Q$是准素理想，则$\sqrt{Q}$是素理想，且它是包含$Q$的最小素理想。
:::

::: proof
设$P = \sqrt{Q}$。若$a^m \in Q$且$b^n \in Q$，则$(a + b)^{m+n}$的每一项$\binom{m+n}{k} a^k b^{m+n-k}$满足$k \geq m$或$m + n - k \geq n$，因此属于$Q$。由此$a + b \in P$，再由$(ra)^m = r^m a^m \in Q$得$ra \in P$。又有$-a \in P$，所以$P$是理想。它不等于$R$，因为$1 \notin Q$。设$ab \in P$且$a \notin P$。则对某个$n$，有$a^n b^n \in Q$，且$a^n \notin Q$。因为$Q$是准素的，所以对某个$k$，有$(b^n)^k \in Q$，且$b \in P$。因此$P$是素理想。若素理想$P'$包含$Q$，则它包含$P$：若$a^n \in Q \subseteq P'$，则$a \in P'$。
:::

::: lean prop:noeth-primary-radical
:::

若$\sqrt{Q} = P$，我们称$Q$是*$P$-准素的*。$\mathbb{Z}$中的准素理想正是开头的例子中出现的那些。

::: proposition prop:noeth-primary-z (整数的准素理想)
$\mathbb{Z}$的准素理想是$(0)$，以及满足$p$是素数且$k \geq 1$的理想$(p^k)$。$(p^k)$的根是$(p)$。
:::

::: proof
理想$(0)$是素理想。设$p$是素数且$k \geq 1$。若$a \in \mathbb{Z}$与$p$互素，则$a$的类是$\mathbb{Z}/p^k$中的单位。所以$\mathbb{Z}/p^k$的零因子是某个$p$的倍数的类，它的$k$次幂就是$0$。因此$(p^k)$是准素的，其根是$(p)$。若$n > 1$有两个不同的素因子，写成$n = p^k m$，其中$p \nmid m$且$m > 1$。则$p^k m \in (n)$，但$p^k \notin (n)$，且$m$的任何次幂都不在$(n)$中，因为$p$不整除它。所以$(n)$不是准素的。按定义，理想$(1)$不是准素的。
:::

@fig:noeth-primary-z以列的形式展示这些理想，每列对应一个素数，并通过从三列中各取一个理想来得到$(360)$。

::: figure fig:noeth-primary-z {fig=a4-noeth-primary-z width=0.75}
$\mathbb{Z}$的准素理想是$(p^k)$，其中$p = 2, 3, 5, 7$。每一列是链$(p) \supsetneq (p^2) \supsetneq (p^3) \supsetneq \cdots$，其中每个理想都以顶端的$(p)$为根。图中标出了理想$(8)$、$(9)$和$(5)$：它们的交集是$(360)$。
:::

## 准素理想不一定是素理想的幂

在$F[x, y]$中，理想$Q = (x^2, y)$是准素的。商环$F[x, y]/Q$是$F[x]/(x^2)$，其元素为$c + dx$，其中$c, d \in F$。若$c \neq 0$，则$c + dx$是单位，其逆元是$c^{-1} - c^{-2} d x$。所以每个零因子都满足$c = 0$，且$(dx)^2 = 0$。$Q$的根是极大理想$(x, y)$。但$Q$不是素理想的幂。满足$\sqrt{P^k} = (x, y)$的幂$P^k$在$P = (x, y)$处取值，并且
$$ (x, y)^2 = (x^2, xy, y^2) \subsetneq (x^2, y) \subsetneq (x, y) , $$
所以$Q$严格位于两个连续的幂之间。

::: pitfall pit:noeth-prime-power (素理想的幂不一定是准素理想。)
反之也不行。设$R = F[x, y, z]/(xy - z^2)$，令$P$是由$x$和$z$的类生成的素理想，其中$R/P \cong F[y]$。则$xy = z^2 \in P^2$。但$x \notin P^2$，且$y$的任何次幂都不在$P$中，所以$P^2$不是准素的。但极大理想的幂总是准素的，@exr:noeth-two-decompositions对$(x, y)^2$证明了这一点。
:::

## 拉斯克–诺特定理

::: theorem thm:noeth-lasker-noether (准素分解)
设$R$为诺特环。每个满足$I \neq R$的理想都是有限多个准素理想的交集：
$$ I = Q_1 \cap Q_2 \cap \cdots \cap Q_r . $$
:::

::: proof
若理想$K$和$L$满足$J = K \cap L$时总有$J = K$或$J = L$，则称理想$J \neq R$为*不可约的*。我们证明两个断言。

首先，每个满足$I \neq R$的理想都是有限多个不可约理想的交集。设$\mathcal{S}$是由不满足此性质的理想$I \neq R$组成的集合，并假设它非空。由@thm:noeth-equivalent，它有极大元$I$。则$I$不是不可约的，所以$I = K \cap L$，其中$K \neq I$且$L \neq I$。两者都严格包含$I$，且都不等于$R$，因为$I = K \cap R$会推出$I = K$。由极大性，$K$和$L$都不在$\mathcal{S}$中。因此它们各自是有限多个不可约理想的交集，于是$I$也是，矛盾。

其次，每个不可约理想$Q$都是准素的。$\bar R = R/Q$的理想与$R$中包含$Q$的理想一一对应，且@thm:rquo-correspondence的对应关系保持包含关系，所以也保持交运算。因此$\bar R$的零理想不可约，由@prop:noeth-quotient知$\bar R$是诺特环。下面证明$\bar R$的每个零因子$b$都是幂零元。设$ab = 0$且$a \neq 0$。零化子$\operatorname{Ann}(b^k) = \{ r : r b^k = 0 \}$是理想，它们构成一条升链。这条升链终止，所以对某个$n$有$\operatorname{Ann}(b^n) = \operatorname{Ann}(b^{n+1})$。设$y \in (a) \cap (b^n)$，即$y = ra = s b^n$。则$yb = rab = 0$，所以$s b^{n+1} = 0$，进而$s \in \operatorname{Ann}(b^{n+1}) = \operatorname{Ann}(b^n)$。所以$y = s b^n = 0$，且$(a) \cap (b^n) = 0$。由于$0$不可约且$(a) \neq 0$，得到$(b^n) = 0$。所以$b$幂零，因此$Q$是准素理想。
:::

::: lean thm:noeth-lasker-noether
:::

拉斯克于1905年为多项式环证明了这一定理 [@lasker1905]。诺特在1921年找到了适用于每个满足链条件的环的这一证明 [@noether1921]。

在$\mathbb{Z}$中，分解是生成元的因式分解，如同开头的例子。在$F[x, y]$中，它可以表达比因式分解更多的内容。理想$I = (x^2, xy)$是
$$ (x^2, xy) = (x) \cap (x^2, y) , $$
而@fig:noeth-primary-xy用阶梯检验了这一点。理想$(x)$是素理想，$(x^2, y)$是$(x, y)$-准素的。单项式属于这两个理想的交集，当且仅当它是$x^2$或$xy$的倍式。

::: figure fig:noeth-primary-xy {fig=a4-noeth-primary-xy width=0.9}
$(x^2, xy) = (x) \cap (x^2, y)$的分解在$F[x, y]$中，以$x^a y^b$作为点$(a, b)$。左图是$(x)$的单项式。中图是$(x^2, y)$的单项式。右图是$(x^2, xy)$的单项式，这些是同时位于两个阴影区域内的点。
:::

分解不唯一。由@exr:noeth-two-decompositions，同一个理想也可写成$(x) \cap (x^2, xy, y^2)$。两种分解的根都是$(x)$和$(x, y)$。A7证明：在一个长度最短的分解中，根只依赖于$I$，而准素理想则不一定。

代数簇能显示出这一点的一个侧面。由@prop:noeth-variety-operations，$V(x^2, xy) = V(x) \cup V(x^2, y)$，即$y$轴加上原点。原点在$y$轴上，所以代数簇看不出第二个理想。理想的分解记录了比其零点集更多的信息。

::: check chk:noeth-primary
1. $(12)$是$\mathbb{Z}$的准素理想吗？$(49)$呢？
2. 将$(72)$写成$\mathbb{Z}$的准素理想的交。
3. 求$(x^3, y^2)$在$F[x, y]$中的根，并判断该理想是否为准素理想。
:::
