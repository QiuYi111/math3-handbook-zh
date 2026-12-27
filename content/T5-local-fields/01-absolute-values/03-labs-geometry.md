---
title: 圆盘与三角形
---

## 三角形

本节中$K$是一个非阿基米德赋值域。它的距离$\lvert x - y \rvert$是超度量。$K$中的三个点$x, y, z$构成一个三边分别为$\lvert x - y \rvert$、$\lvert y - z \rvert$和$\lvert x - z \rvert$的三角形。由@eq:padl-isosceles可知，在两个大小不同的项之和中，较大的项起决定作用。我们利用这一点来处理$x - z = (x - y) + (y - z)$。若两条边不同，则第三条边等于其中较大的一条。因此在每一个三角形中，两条最长的边相等，只有最短的一条边是自由的（@fig:labs-triangles）。

::: figure fig:labs-triangles {fig=t5-labs-triangles width=0.95}
三个三角形及其边长。左图：数字$0$、$4$和$6$在$2$进制距离下。中图：数字$0$、$1$和$2$在$3$进制距离下。右图：函数$0$、$1$和$1 + t$在$\mathbb{F}_3((t))$中的距离为$3^{-\operatorname{ord}_0(f - g)}$。
:::

::: example ex:labs-triangles (三个三角形)
@fig:labs-triangles中这些点之间的距离如下。

- 在$\mathbb{Q}$上赋予$\lvert x \rvert_2$，点$0$、$4$、$6$两两之差为$4$、$2$、$6$，大小为$\frac14$、$\frac12$、$\frac12$。
- 在$\mathbb{Q}$上赋予$\lvert x \rvert_3$，点$0$、$1$、$2$两两之差为$1$、$1$、$2$，三个大小都是$1$。
- 在$\mathbb{F}_3((t))$上赋予$c = 3$，点$0$、$1$、$1 + t$两两之差为$1$、$t$、$1 + t$，大小为$1$、$\frac13$、$1$。

在$2$进距离下，不存在三边相等的三角形。@sec:labs-valuation说明了原因。
:::

多个项的和遵循同样的规则。如果$x_1 + \dots + x_n$中有一项大于所有其他项，那么和的大小就等于这一项的大小。如果和为$0$，且并非所有项都是$0$，那么至少有两项达到最大大小。我们经常用到后一种形式。

## 圆盘

对$a \in K$和实数$r > 0$，我们记
$$ D(a, r) = \{x \in K : \lvert x - a \rvert \leq r\} , \qquad D^{-}(a, r) = \{x \in K : \lvert x - a \rvert < r\} . $$ {#eq:labs-discs}
第一个是*闭合圆盘*，第二个是*开圆盘*，半径为$r$。

::: proposition prop:labs-discs (非阿基米德域中的圆盘)
设$K$是一个非阿基米德赋值域。

1. 圆盘上的每一个点都是中心：如果$b \in D(a, r)$，则$D(b, r) = D(a, r)$。开圆盘也一样成立。
2. 两个圆盘，无论是开还是闭，要么互不相交，要么其中一个包含另一个。
3. 每一个圆盘，无论是开圆盘还是闭圆盘，都是$K$的一个开集和一个闭集。
4. 设$A$和$B$为不相交的圆盘。则$\lvert a - b \rvert$对所有$a \in A$和$b \in B$而言是相同的数。
:::

::: proof
1. 设 $\lvert b - a \rvert \leq r$。若 $\lvert x - a \rvert \leq r$，则 $\lvert x - b \rvert \leq \max(\lvert x - a \rvert, \lvert a - b \rvert) \leq r$。所以 $D(a, r) \subseteq D(b, r)$，且由对称性，这些圆盘相等。对于开圆盘，我们用 $<$代替 $\leq$。

2. 设$c$是两个圆盘的公共点。由第1部分可知，它是两个圆盘的圆心。因此，每个圆盘都是所有$x$的集合，其中$\lvert x - c \rvert$位于区间$[0, r]$或$[0, r)$内。对于这样的两个区间，其中一个包含另一个。

3. 设$A$为半径为$r$的圆盘。若$c \in A$，则由第1部分可知$D^{-}(c, r) \subseteq A$，因此$A$是开集。若$c \notin A$，则$D^{-}(c, r)$与$A$互不相交。否则二者有公共点$d$，由第1部分得$c \in D^{-}(c, r) = D^{-}(d, r) \subseteq A$。因此$A$的补集是开集，$A$是闭集。

4. 设$a, a' \in A$和$b \in B$，设$r$为$A$的半径。由于$a$同时是$A$和$b \notin A$的中心，在闭圆盘和开圆盘两种情形下都有$\lvert a - a' \rvert < \lvert a - b \rvert$。所以$\lvert a' - b \rvert = \lvert (a' - a) + (a - b) \rvert = \lvert a - b \rvert$。同样，我们也可以把$b$移到$B$中。
:::

::: lean prop:labs-discs
:::

名称中的“开”与“闭”说明我们取哪种不等式。在拓扑上，这两类圆盘既开又闭。由第4部分可知，@fig:labs-discs中的缝隙是真实的。

::: figure fig:labs-discs {fig=t5-labs-discs width=0.6}
$\mathbb{Z}_3$中的圆盘，半径分别为$1$、$\frac13$、$\frac19$和$\frac{1}{27}$。每个圆盘包含三个下一级半径的圆盘。最$27$小的圆盘画成点，数字表示模$9$的类。两个圆盘要么嵌套，要么不相交。
:::

这里有三个推论。

*没有连通的部分。* 设$a \neq b$为集合$M \subseteq K$中的两个点。圆盘$D^{-}(a, \lvert a - b \rvert)$包含$a$但不包含$b$，且既开又闭。因此$M$不连通。集合$K$中唯一的非空连通子集是单点集。

*Cauchy序列。* $K$中一个序列$(x_n)$是Cauchy序列，当且仅当$\lvert x_{n + 1} - x_n \rvert \to 0$时，因为
$$ \lvert x_{n + m} - x_n \rvert \leq \max_{0 \leq i < m} \lvert x_{n + i + 1} - x_{n + i} \rvert . $$ {#eq:labs-cauchy}
在$\mathbb{R}$中，$1 + \frac12 + \frac13 + \cdots$的部分和表明这还不够。因此，在一个完备的非阿基米德域中，级数$\sum x_n$收敛当且仅当$x_n \to 0$。

*误差不会累加。* 许多近似数相加所得的和，其精度和最不精确的那一项相当。

::: pitfall pit:labs-radius (圆盘不知道自己的中心或半径)
在$\mathbb{Q}_3$中，圆盘$D(0, 1)$、$D(7, 1)$和$D(0, 2)$是同一个集合$\mathbb{Z}_3$，$D^{-}(0, 3)$也是。所有非零大小都是$3$的幂，所以半径可以从$1$变到$3$以下的每个数。当我们谈论这种域中圆盘的半径时，指的是它的两个点之间的最大距离。对$\mathbb{Z}_3$来说，这是$1$。
:::

## 圆盘树

我们取$\mathbb{Z}_3$中半径为$1, \frac13, \frac19, \dots$的圆盘。以$a$为圆心、半径为$3^{-n}$的圆盘是类$a + 3^n\mathbb{Z}_3$。它按模$3^{n + 1}$分成三个类$a$、$a + 3^n$和$a + 2 \cdot 3^n$。所以每个节点的下方有三个节点（@fig:labs-tree）。

一个数$x \in \mathbb{Z}_3$属于每个半径下的一个圆盘。这些圆盘构成一条从顶部向下的路径，而$x$是所有这些圆盘唯一的公共点。数字$x$说明路径走三条分支中的哪一条。所以$\mathbb{Z}_3$的点就是无限路径（@thm:padl-expansion）。

::: figure fig:labs-tree {fig=t5-labs-tree width=0.95}
$\mathbb{Z}_3$中的圆盘，一直取到半径$\frac{1}{27}$。分支上的标签是数字，最后一步只写出粗线路径所在的数字。这条路径属于$x = \frac14$，它经过$1$模$3$、 $7$模$9$和$7$模$27$的类。
:::

::: example ex:labs-path ($\frac14$的路径)
我们需要$x = \frac14$模$3$、$9$和$27$的类。由$4 \cdot 1 \equiv 1 \pmod 3$和$4 \cdot 7 = 28 \equiv 1 \pmod{27}$可知$x \equiv 1 \pmod 3$和$x \equiv 7 \pmod{27}$。由于$7 = 1 + 2 \cdot 3 + 0 \cdot 9$，首位数字是$1, 2, 0$。下一个数字是$2$，因为$4 \cdot 61 = 244 = 3 \cdot 81 + 1$和$61 = 7 + 2 \cdot 27$。后面的所有数字都由
$$ \tfrac14 = 1 + 3 \cdot \frac{2}{1 - 9} = 1 + 2 \cdot 3 + 2 \cdot 3^3 + 2 \cdot 3^5 + \cdots . $$
:::

这棵树能显示距离。设$x \neq y$在$\mathbb{Z}_3$中。两条路径有最后一个公共节点，这个节点就是包含这两个数的最小圆盘。它的半径是$\lvert x - y \rvert$。三角形规则是关于三条路径的陈述。

::: example ex:labs-cluster (树中的四个数)
取$1$、$4$、$10$和$28$。它们的差值是$28 - 1 = 27$，然后是$10 - 1 = 9$和$28 - 10 = 18$，最后是$4 - 1 = 3$、$10 - 4 = 6$和$28 - 4 = 24$。它们的$3$进大小是$\frac{1}{27}$，然后是$\frac19$的两倍，再然后是$\frac13$的三倍。所以$1$和$28$彼此最接近。数$10$在半径$\frac19$处加入它们，$4$则在半径$\frac13$处把这三个数连在一起。
:::

对整个域$\mathbb{Q}_3$来说，树也向上延伸。圆盘$\mathbb{Z}_3$是$\frac13\mathbb{Z}_3$中三个圆盘之一，那个圆盘又是$\frac19\mathbb{Z}_3$中三个圆盘之一，依此类推。于是每个节点上方有一个相邻节点，下方有三个。

域$\mathbb{F}_3((t))$给出同样的树。它的圆盘是集合$f + t^n\mathbb{F}_3[[t]]$，其中$\mathbb{F}_3[[t]]$是幂级数环，而级数$a_0 + a_1t + a_2t^2 + \cdots$是数字为$a_0, a_1, a_2, \dots$的路径。所以这棵树无法区分$\mathbb{Q}_3$和$\mathbb{F}_3((t))$。区别在加法上：在$\mathbb{F}_3((t))$中，各位数字逐个按模$3$相加，而在$\mathbb{Q}_3$中会进位。取$c = 3$时，两者作为度量空间是等距的。

::: check chk:labs-geometry
1. $\mathbb{Q}_3$中的圆盘$D(1, \frac19)$、$D(10, \frac19)$、$D(4, \frac13)$和$D(5, \frac13)$中，哪些相等、嵌套或不相交？
2. $\mathbb{Q}_5$中两两距离都等于$1$的点，最多有多少个？
3. 设$x_1 + x_2 + x_3 = 0$为非阿基米德域中的元素，且$\lvert x_1 \rvert = 5$，$\lvert x_2 \rvert = 1$。求$\lvert x_3 \rvert$。
:::
