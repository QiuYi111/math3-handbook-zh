---
title: 卡塔兰数
---

我们回到开头提出的问题。二叉树是空的，或者是根节点加上一个有序对$(L, R)$，表示根节点的左子树和右子树。二叉树的节点包括根节点，以及$L$和$R$中的节点。@fig:gf-binary-trees展示了具有三个节点的五种二叉树。左子树和右子树在这里是不同的：仅有一个左孩子的根节点与仅有一个右孩子的根节点被视为两种不同的树。

::: definition def:catalan-number (卡塔兰数)
对于$n \ge 0$，**卡塔兰数**$C_n$是具有$n$个节点的二叉树的个数。
:::

::: lean def:catalan-number
:::

空树给出 $C_0 = 1$。一个包含 $n + 1$ 个节点的树是由一个根节点、一个左子树（含某些数量 $k$ 个节点）和一个右子树（含 $n - k$ 个节点）构成。根据对 $k$ 的求和法则以及乘法法则，
$$ C_{n+1} = \sum_{k=0}^{n} C_k C_{n-k} = C_0 C_n + C_1 C_{n-1} + \dots + C_n C_0 \qquad (n \ge 0) . $$ {#eq:gf-catalan-rule}
由该规则得$C_1 = 1$$C_2 = 2$$C_3 = 5$$C_4 = 14$$C_5 = 42$和$C_6 = 132$。@eq:gf-catalan-rule右边是序列与自身的卷积，因此@eq:gf-convolution将该规则转化为生成函数的方程。

::: proposition prop:gf-catalan-equation (卡塔兰级数的方程)
生成函数$C(x) = \sum_{n \ge 0} C_n x^n$满足
$$ C(x) = 1 + x \, C(x)^2 . $$ {#eq:gf-catalan-equation}
:::

::: proof
由@eq:gf-convolution可知，$C(x)^2$中$x^n$的系数为$\sum_{k=0}^n C_k C_{n-k} = C_{n+1}$。因此，$x C(x)^2$中$x^{n+1}$的系数为$C_{n+1}$（对每个$n \ge 0$成立），其常数项为0。加上1后，常数项为$C_0 = 1$。
:::

::: lean prop:gf-catalan-equation
:::

## 公式

用数值代替数列时，二次公式会解出@eq:gf-catalan-equation，结果为$C = \frac{1 - \sqrt{1 - 4x}}{2x}$。本章中没有数列的平方根，但公式背后的思路依然成立。二次公式源于配方法，下一个证明也是如此。

::: theorem thm:catalan-formula (卡塔兰公式)
对于每一个$n \ge 0$，
$$ C_n = \frac{1}{n + 1} \binom{2n}{n} = \frac{(2n)!}{n! \, (n + 1)!} . $$ {#eq:gf-catalan-formula}
:::

::: proof
设 $D(x) = 1 - 2x C(x) = \sum_{n \ge 0} d_n x^n$。则 $d_0 = 1$ 和 $d_n = -2 C_{n-1}$ 对于 $n \ge 1$ 成立。由 @eq:gf-catalan-equation、$x C(x)^2 = C(x) - 1$，所以
$$ D(x)^2 = 1 - 4x C(x) + 4x \cdot x C(x)^2 = 1 - 4x C(x) + 4x (C(x) - 1) = 1 - 4x . $$
求导得@prop:gf-derivative：$2 D(x) D'(x) = -4$。乘以$D(x)$并使用$D(x)^2 = 1 - 4x$：
$$ (1 - 4x) D'(x) = -2 D(x) . $$
比较$x^n$中$(n + 1) d_{n+1} - 4n \, d_n = -2 d_n$的系数，即
$$ (n + 1) \, d_{n+1} = (4n - 2) \, d_n \qquad (n \ge 0) . $$
对于$n \ge 1$代入$d_{n+1} = -2C_n$和$d_n = -2 C_{n-1}$，再除以$-2$：
$$ C_n = \frac{4n - 2}{n + 1} \, C_{n-1} \qquad (n \ge 1) . $$ {#eq:gf-catalan-ratio}
我们现在对@eq:gf-catalan-formula进行关于$n$的数学归纳法证明。当$n = 0$时，等式两边都等于1。设$n \ge 1$，并假设该公式对$n - 1$成立。则
$$ C_n = \frac{2(2n - 1)}{n + 1} \cdot \frac{(2n - 2)!}{(n - 1)! \, n!} = \frac{2n (2n - 1) (2n - 2)!}{n (n - 1)! \cdot (n + 1) n!} = \frac{(2n)!}{n! \, (n + 1)!} , $$
其中我们将分子和分母同时乘以$n$。
:::

::: lean thm:catalan-formula
:::

规则@eq:gf-catalan-ratio是计算$C_7 = \frac{26}{8} \cdot 132 = 429$和$C_8 = \frac{30}{9} \cdot 429 = 1430$的快速方法。它也展示了增长情况。因子$\frac{4n - 2}{n + 1}$小于4且趋近于4，因此$C_n$在每一步的增长因子接近4，略慢于$4^n$。精确估算得$C_n \approx 4^n / (n^{3/2} \sqrt{\pi})$。

## Dyck路径

卡塔兰数计数许多其他家族，而规则@eq:gf-catalan-rule是其共同特征。长度为$2n$的达伊克路径是在平面上从$(0, 0)$到$(2n, 0)$的路径，由步骤$U = (1, 1)$和$D = (1, -1)$构成，且始终不低于水平轴。我们将其表示为由字母$U$和$D$组成的单词。一个包含$n$个字母$U$和$n$个字母$D$的单词，当且仅当其前缀中每个部分的字母$U$数量不少于字母$D$的数量时，才是一个达伊克路径。图@fig:gf-dyck展示了长度为6的五个达伊克路径。

::: figure fig:gf-dyck {fig=d1-dyck-paths width=0.95}
长度为6的五条Dyck路径，每步为上或下，且始终不低于轴线。每条路径下方是其由字母$U$和$D$组成的词。
:::

::: proposition prop:gf-dyck-count (计算Dyck路径)
对于每一个$n \ge 0$，长度为$2n$的Dyck路径的数量是$C_n$。
:::

::: proof
设$c_n$为长度为$2n$的Dyck路径的条数；空路径有$c_0 = 1$。一条长度为$2n + 2$的路径$P$以$U$开始。设$(2k + 2, 0)$为起点之后$P$第一次回到轴上的点。那么$P = U P_1 D P_2$，其中$P_1$是第一步与这次回到轴上之间的部分，整体上移一个单位；$P_2$是其余部分。这里，$P_1$是长度为$2k$的Dyck路径，因为它在到达终点前不碰到轴；$P_2$是长度为$2(n - k)$的Dyck路径。反过来，任取$k$和$P_1$与$P_2$，就得到一条长度为$2n + 2$的路径$U P_1 D P_2$，它第一次回到轴上的位置是$(2k + 2, 0)$。所以$c_{n+1} = \sum_{k=0}^{n} c_k c_{n-k}$。这就是起点$c_0 = C_0$相同的递推法则@eq:gf-catalan-rule，所以由强归纳法，对每个$n$都有$c_n = C_n$。
:::

::: lean prop:gf-dyck-count
:::

格路路径提供了卡塔兰公式的一个第二证明，完全不需要生成函数。

::: proof (@thm:catalan-formula的第二种证明)
将每一步$U$变为向东的一步，将每一步$D$变为向北的一步。一个包含$n$个每种字母的词，变成从$(0, 0)$到$(n, n)$（@def:lattice-path）的格路。该词的前一部分包含$u$个字母$U$和$d$个字母$D$，终点为点$(u, d)$。因此，该词是Dyck路径当且仅当它的格路从未超过对角线$y = x$。通过@cor:bin-paths-below与$m = n$，共有$\binom{2n}{n} - \binom{2n}{n-1} = \frac{1}{n+1}\binom{2n}{n}$条这样的路径。由@prop:gf-dyck-count可知，这个数值为$C_n$。
:::

## 括号划分与三角剖分

@prop:gf-dyck-count的证明是将Dyck路径与二叉树对应起来。将空树映射到空字，将具有子树$L$和$R$的树映射到该字
$$ w(T) = U \, w(L) \, D \, w(R) . $$
由节点数进行归纳，$w$是将具有$n$个节点的二叉树与长度为$2n$的Dyck路径之间建立的一一对应；上述分解$U P_1 D P_2$正是其逆映射。同一类树中还隐藏着第三个家族。在具有$n$个节点的二叉树$T$的每一个空位上挂一个叶子。通过归纳法计算空位数：空树有1个空位，根节点会增加$L$和$R$的空位数。因此共有$n + 1$个叶子，我们从左到右将其命名为$a, b, c, \dots$。现在将树视为一个括号结构：叶子即为其名称，节点则是其左部$X$与右部$Y$的括号乘积$(X Y)$。@fig:gf-bijections展示了某棵树对应的三个对象。

::: figure fig:gf-bijections {fig=d1-catalan-bijections width=0.9}
一棵有三个节点的二叉树，其Dyck路径$UUDDUD$及其括号表示$((ab)(cd))$。四个小叶子$a$、$b$、$c$和$d$依次位于树的空位上，从左到右。
:::

所以$C_n$表示在包含$n + 1$个因子的乘积$a_0 a_1 \cdots a_n$中添加括号的方法数，使得每对括号内包含两个因子的乘积。对于$abcd$种情况，分别是$(((ab)c)d)$、$((a(bc))d)$、$((ab)(cd))$、$(a((bc)d))$和$(a(b(cd)))$。每一种括号结构都告诉计算机进行$n$次乘法的顺序。

::: proposition prop:gf-triangulations (多边形的三角剖分)
对于每一个$n \ge 1$，一个具有$n + 2$个顶点的凸多边形可以通过不相交的对角线恰好分成$C_n$种方式的三角形。
:::

::: proof
设$t_n$为凸多边形顶点$0, 1, \dots, n + 1$按顺序排列时的此类三角剖分数量，且对仅有两个顶点的多边形（即一条线段）定义$t_0 = 1$。在三角剖分中，从$0$到$n + 1$的边恰好属于一个三角形。该三角形的第三个顶点$k$是$1, \dots, n$中的一个。这个三角形将多边形分割成顶点为$0, \dots, k$的多边形和顶点为$k, \dots, n + 1$的多边形。这两个多边形分别有$k + 1$和$n - k + 2$个顶点，其余部分的三角剖分分别是各自多边形的一个三角剖分。因此$t_n = \sum_{k=1}^{n} t_{k-1} t_{n-k}$等于@eq:gf-catalan-rule，其下标递推一位。由于$t_0 = 1$，故$t_n = C_n$成立，由强数学归纳法可得。@fig:gf-triangulations展示了$n = 4$的情形。
:::

::: lean prop:gf-triangulations
:::

::: figure fig:gf-triangulations {fig=d1-triangulations width=0.95}
一个凸六边形的十四种三角剖分。每一种都有三条对角线和四个三角形。一个六边形有$n + 2 = 6$个顶点，和$C_4 = 14$个三角形。
:::

本节中的三个证明使用了相同的模式：在自然处将一个对象切割成两个同家族的较小对象。该模式始终给出规则 @eq:gf-catalan-rule，生成函数则完成其余部分。[@stanley2015] 列出了超过两百个卡特兰数所计数的家族。

::: check chk:gf-catalan
1. 由$C_8 = 1430$通过@eq:gf-catalan-ratio计算$C_9$。
2. 找出其Dyck路径为$UDUDUD$的二叉树。
3. 列出乘积 $abcd$ 的 5 种括号化方式，再找出其根节点仅有一个右孩子的二叉树的括号化方式，该右孩子节点也仅有一个右孩子。
:::
