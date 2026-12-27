---
title: 练习
---

::: exercise exr:php-name-boxes {level=1}
对每个命题，说出其中的对象和盒子，并给出证明。（a）任意$n + 1$个整数中，有两个数之差是$n$的倍数。（b）任意五个格点中，有两个点的中点也是格点。（c）从$1, 2, \dots, 100$中任取51个数，其中有两个数没有大于1的公因数。
:::

::: exercise exr:php-egz-sharp {level=1}
（a）验证$0, 0, 1, 1$中的任意三个数之和都不能被3整除。（b）再给它们加入第五个整数$x$。对$x$模3的每个余数，找出这五个数中三个和为3的倍数的数。
:::

::: exercise exr:php-triangle-area {level=1}
五十一[个]点位于边长为1的正方形内，且其中没有三点共线。证明其中有三点构成面积不超过$\frac{1}{50}$的三角形。（正方形内的三角形，面积至多为正方形面积的一半。请用一条过三角形中间那个顶点的水平线也证明这一点。）
:::

::: exercise exr:php-nine-numbers {level=1}
（a）对@prop:php-equal-sums关于九个两位数的证明，数一数其中的对象和盒子，并解释证明为什么失效。（b）对于从$1, 2, \dots, 100$中选出的$k$个数，如@ex:pig-equal-sums中那样，求使同样的计数成立的最小$k$。
:::

::: exercise exr:php-schur-three {level=1}
一个社会中有来自三个国家的成员，编号为$1, 2, \dots, 16$。（a）按照@prop:php-society的证明做一遍，说明某个成员的编号是与他同国的两个成员的编号之和，或是某个成员编号的两倍。（b）用 D1 第14章的染色，三个类别为$\{1, 4, 10, 13\}$、$\{2, 3, 11, 12\}$和$\{5, 6, 7, 8, 9\}$，说明13个成员不够。
:::

::: exercise exr:php-cycle-small {level=1}
(a) 对于圆周上按顺序排列的整数 $1, 1, -1, 1, -1$，分别从五个起点出发计算部分和，并找出得到 @lem:php-cycle 的起点。(b) 对于圆周上和为 0 的整数，证明存在某个起点，使得从它出发的所有部分和都大于等于 0；并证明 $1, -1, 1, -1$ 有两个这样的起点。
:::

::: exercise exr:php-cycle-count {level=2}
使用@lem:php-cycle来计算长度为$n + 1$的项、长度为$+1$的项、长度为$n$的项以及长度为$-1$的项的序列，其部分和均为正数。证明这样的序列共有$\frac{1}{2n+1} \binom{2n+1}{n}$个，并列出它们（针对$n = 2$）。（首先证明这类序列的所有$2n + 1$次旋转都是互不相同的。）
:::

::: exercise exr:php-distinct-sums {level=2}
设 $n$ 个正整数的 $2^n$ 个子集具有 $2^n$ 个互不相同的和，其中空集的和记为 0。证明这些数中最大的至少为 $(2^n - 1)/n$。再次由此推出 @prop:php-equal-sums，并用第 1 节的八个数检验这个界。
:::

::: exercise exr:php-egz-six {level=2}
由 $n = 2$ 和 $n = 3$ 的情形证明 @thm:php-egz 中 $n = 6$ 的情形：任意 11 个整数中，有 6 个的和能被 6 整除。
:::

::: exercise exr:php-chess {level=2}
兰兰为参加一项锦标赛准备了11周。她每天至少比赛一场，每周最多比赛12场。证明在某连续几天内，她恰好比赛了21场。（设$a_i$为前$i$天的比赛场数，考察数值$a_i$和$a_i + 21$。）
:::

::: exercise exr:php-chain-space {level=2}
空间中的点具有不同的$x$坐标、不同的$y$坐标和不同的$z$坐标。证明：在任意$n^4 + 1$个这样的点中，存在$n + 1$个点，按$x$排序后，其$y$坐标要么递增要么递减，其$z$坐标也要么递增要么递减。
:::

::: exercise exr:php-subsetsum-run {level=2 compute=true}
将例子/D11/子集和的测试改为从$1, 2, \dots, 100$中抽取十个不同的数，如@ex:pig-equal-sums所示。证明给出的程序所检查的子集数量的上界是多少？运行5000组随机集合，并将观察到的最大数值与该上界进行比较。
:::

::: exercise exr:php-ellipse {level=2}
对于哪些$c > 0$，@thm:php-minkowski表明椭圆$x^2 + 5y^2 < c$除了原点外还包含一个格点？对于哪些$c$成立这一情况？比较两个答案。
:::

::: exercise exr:php-imo2001-p4 {level=3}
设$n$为大于1的奇整数，设$k_1, k_2, \dots, k_n$为给定的整数。对于每一个$n!$个排列$a = (a_1, a_2, \dots, a_n)$ of $1, 2, \dots, n$，令$S(a) = k_1 a_1 + k_2 a_2 + \dots + k_n a_n$。证明存在两个排列$b \ne c$，使得$n!$整除$S(b) - S(c)$。这是2001年国际数学奥林匹克第4题[@imo2001]。
:::

::: exercise exr:php-egz-product {level=3}
若@thm:php-egz对$m$及$n$成立，则它对$mn$也成立。
:::

::: exercise exr:php-blichfeldt-k {level=3}
设 $k \ge 1$ 是整数，$R$ 是面积大于 $k$ 的有界区域。证明 $R$ 包含 $k + 1$ 个不同的点，使得其中任意两点的差都是格点。
:::

::: exercise exr:php-tangent {level=3}
证明：在任何七个实数中，必有两个数，$x$和$y$，满足
$$ 0 \le \frac{x - y}{1 + xy} \le \frac{1}{\sqrt3} . $$
把每个数写成 $\tan t$ 加上 $-\frac\pi2 < t < \frac\pi2$。
:::

::: exercise exr:php-board-n {level=3}
$1, 2, \dots, n^2$ 写在 $n \times n$ 板上，$n \ge 2$。证明两个共用一条边的正方形上的数字相差至少 $n$，并且 $n$ 不能被 $n + 1$ 所替代。（将板上的数字按递增顺序逐个写入，直到某一行或某一列被填满时停止。）
:::

::: exercise exr:php-dirichlet-minkowski {level=3}
设$\alpha$为一个实数，$N \ge 1$为一个整数。将@thm:php-minkowski应用于所有满足$\lvert x \rvert < N + \frac12$和$\lvert \alpha x - y \rvert < \frac1N$的$(x, y)$的区域，求出整数$p$和$q$，使得$1 \le q \le N$和$\lvert q\alpha - p \rvert < \frac1N$成立。
:::

::: exercise exr:php-schur-factorial {level=3}
设$m_1 = 3$和$m_r = r(m_{r-1} - 1) + 2$对于$r \ge 2$，给出第5节中$R_r(3)$的界，证明$m_r = \lfloor e \cdot r! \rfloor + 1$。（令$u_r = m_r - 1$，并证明$u_r = r! \sum_{k=0}^{r} \frac{1}{k!}$。）
:::

::: exercise exr:php-egz-prime {level=4 source=egz1961}
证明@thm:php-egz对素数$n = p$成立。结合@exr:php-egz-product，这证明了该定理对每一个$n$都成立。
:::

## 谈谈它

- 鸽巢原理最难的一步是选择“盒子”。取本章的三个证明，和朋友讨论一下，你是如何从题目的陈述中找到这些“盒子”的。在哪些证明中，“盒子”是被隐藏的？
- @prop:php-equal-sums和@exr:php-distinct-sums从两个方向证明了同一个事实。讨论哪一个证明让你获得更多的理解，哪一个能生成一个程序。
- 教朋友证明@prop:php-society。以一个小型例子说明，使用三种颜色和17个顶点，画出前几个阶段，并让朋友在每一步找出下一组$S_i$。
- 一个小项目：编写一个程序，通过搜索用三种颜色给$1, \dots, N$着色，确保没有$x$、$y$、$x + y$为同一种颜色，并找出成功实现的最大$N$，将其与$S(3) = 13$以及证明中的上界16进行比较。
