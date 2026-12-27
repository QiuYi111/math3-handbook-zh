---
title: 练习
---

::: exercise exr:pol-fixed-points {level=1}
考虑有8颗珠子的项链。

1. 对每次转动$\rho^r$，其中$0 \le r < 8$，求出它在位置上的循环，以及它固定多少个二进制字。
2. 使用@thm:pol-burnside计算有8个珠子的二进制项链的数量，并用@eq:pol-necklaces验证答案。
3. 哪些转动能固定字$01010101$？对这个字验证@thm:pol-orbit-stabilizer。
:::

::: exercise exr:pol-necklaces-five {level=1 compute=true}
1. 数出用3种颜色的5颗珠子能串成多少条项链。
2. 有5颗珠子的项链，其中2颗红、2颗蓝、1颗绿。先用@thm:pol-polya计算，再用直接的方法计算。
3. 对$k = 3$和$n = 1, \dots, 7$，运行`examples/D2/polya`中的`Necklaces`和`BruteNecklaces`，并比较结果。
:::

::: exercise exr:pol-bracelets-four {level=1}
1. 数一数由4颗珠子、3种颜色组成的发圈有多少个，项链又有多少条。
2. 一个发圈由一对项链经反射连在一起得到。找出这样的项链对。
3. 证明：当$n \le 5$时，每条有$n$颗珠子的二进制项链都与自己的镜像相同。
:::

::: exercise exr:pol-tetrahedron {level=2}
正四面体的旋转构成其4个顶点上的置换群。

1. 证明这个群有12个旋转。它们是：恒等变换；绕经过一个顶点和对面中心的轴，转过三分之一圈的旋转，共8个；以及绕经过对棱中点的轴，转过半圈的旋转，共3个。
2. 求这个群在顶点上的循环指数，以及它在6条棱上的循环指数。
3. 用两种颜色给顶点和棱着色，分别数出有多少种着色方式，并求出顶点着色的模式生成函数。
:::

::: exercise exr:pol-square-edges {level=2}
群$D_4$作用在正方形的4条边和4个角上。

1. 分别求出这8个元素在边上的循环类型。
2. 证明边上的循环指数是@eq:pol-square，尽管两种反射的作用发生了互换。
3. 由此推出：用$k$种颜色给边着色，在$D_4$下计算方式数，结果和给顶点着色的方式数一样多。
:::

::: exercise exr:pol-graphs-four {level=2}
1. 由@prop:pol-pairs-cycle-index推导出@eq:pol-pairs-4。
2. 把$p_k = 1 + y^k$代入@eq:pol-pairs-4并展开，得到@fig:pol-graphs-4的模式生成函数。
3. 说明为什么$Z(S_4^{(2)})$不等于$Z(S_6)$，以及为什么把$Z(S_6)$代入$p_k = 1 + y^k$得到$1 + y + \dots + y^6$。
:::

::: exercise exr:pol-congruences {level=2}
1. 证明对所有$n, k \ge 1$，$n$整除$\sum_{d \mid n} \varphi(d) \, k^{n/d}$。
2. 证明$n$整除$\sum_{d \mid n} \mu(d) \, k^{n/d}$，其中用到第九章的莫比乌斯函数。
3. 设$p$为质数。利用第2部分及$n = p^2$，证明$k^{p^2} \equiv k^p \pmod{p^2}$。
4. 利用第1部分与$n = 6$验证$6$整除$k^6 + k^3 + 2 k^2 + 2 k$对所有$k$成立。
:::

::: exercise exr:pol-graph-counts {level=2 compute=true}
1. 对$n \le 12$运行`examples/D2/polya`中的`GraphCount`，并求出$g_n$与$2^{\binom{n}{2}}/n!$之比。
2. 对$n = 5$运行`BruteGraphs`，并把按边数统计的结果与`Pairs(5)`的`Inventory`比较。
3. 由值$g_1, \dots, g_5$利用@sec:pol-graphs的乘积公式求出$c_5 = 21$。
:::

::: exercise exr:pol-polya-second-proof {level=3}
本题另辟蹊径地证明了@thm:pol-polya。固定一组和为$n = \lvert X \rvert$的数$a_1, \dots, a_k \ge 0$，设$Y_a$为恰好有$a_i$个点染成颜色$i$的染色方案集合。

1. 证明$G$作用于$Y_a$。
2. 设$g \in G$的轮换类型为$m$。证明$Y_a$中被$g$固定的着色数，是$p_1^{m_1} \cdots p_n^{m_n}$中$y_1^{a_1} \cdots y_k^{a_k}$的系数，其中幂和由@eq:pol-power-sum给出。
3. 将@thm:pol-burnside应用于$Y_a$中的每一个$a$，推导出@thm:pol-polya。
:::

::: exercise exr:pol-pairs-five {level=3 compute=true}
1. 列出 $S_5$ 的 7 种循环类型，并在 10 组配对中找出每种的循环类型。
2. 写出 $Z(S_5^{(2)})$，并验证它等于 $g_5 = 34$。
3. 证明：对于$j = 0, \dots, 10$，有$j$条边的5个顶点的图共有$1, 1, 2, 4, 6, 6, 6, 4, 2, 1, 1$个，并用`Inventory(Pairs(5))`验证这些数值。
:::

::: exercise exr:pol-cube-colours {level=3}
1. 用3种颜色给正方体的各面着色，数出有多少种着色方式；再用4种颜色数一次。旋转后相同的算一种。
2. 证明拥有$k$种颜色的数是$(k^6 + 3 k^4 + 12 k^3 + 8 k^2)/24$，且该公式对每一个$k$都给出整数。
3. 用@thm:pol-polya计算把正方体的6个面染成6种不同颜色（每面一种）的着色方式，再用直接的方法计算。
4. 数出用4个黑色顶点和4个白色顶点给正方体的顶点着色的方式，并描述这些着色。
:::

::: exercise exr:pol-necklaces-ones {level=3}
1. 证明：具有$n$个珠子、其中$j$个为黑色的二进制项链的个数为
$$ \frac{1}{n} \sum_{d \mid \gcd(n, j)} \varphi(d) \binom{n/d}{j/d} . $$
2. 求$n = 6$和$j = 3$时的个数，并列出所有这些项链。
3. 证明：当$\gcd(n, j) = 1$时，该数为$\frac{1}{n} \binom{n}{j}$；并用不借助伯恩赛德引理的方法说明这一点。
4. 请将第3部分中的$n = 2j + 1$与第一章的循环引理以及卡塔兰数作比较。
:::

::: exercise exr:pol-alcohols {level=3}
1. 详细证明@eq:pol-radicals，其中包括大小为0的氢原子。
2. 由方程求出$r_1, \dots, r_6$。
3. 画出8个戊基自由基，并指出其中哪些自由基得到同一种烷烃。
4. 数出每个碳原子至多有2个碳邻居的自由基有多少个。它们分别是哪些？
:::

::: exercise exr:pol-frobenius {level=4 source=frobenius1887}
伯恩赛德1897年的著作将@thm:pol-burnside归于弗罗贝尼乌斯的这篇论文。作用在$X$上的置换群$G$若在$X$上只有一个轨道，则称为传递的。若它在不同点组成的有序对$(x, x')$上只有一个轨道，其中$g \cdot (x, x') = (g(x), g(x'))$，则称为2-传递的。

1. 证明：$G$在全部有序对$X \times X$上的轨道数，等于$\operatorname{fix}(g)^2$对$g \in G$的平均值。
2. 由此推出：当$\lvert X \rvert \ge 2$时，$\operatorname{fix}(g)^2$的平均值至少为2；并且当且仅当$G$是2-传递的，该平均值恰好为2。
3. 请对$S_n$验证第2部分，并通过计算平均值证明$C_n$在$n \ge 4$时不是2-传递的。
4. 证明：传递群$G$中随机元素的固定点数的方差，等于该群在不同点组成的有序对上的轨道数。
:::

::: exercise exr:pol-redfield {level=4 source=redfield1927}
J. H. 雷德菲尔德比波利亚早十年发现了波利亚定理，当时他写的是一篇关于两类群作用下分布分类的论文。设$G$和$H$是分别作用在集合$X$和$W$上的置换群，两个集合各有$n$个元素；并设$G \times H$通过$(g, h) \cdot f = h \circ f \circ g^{-1}$作用在双射$f : X \to W$上。

1. 证明这是一个作用；并证明双射$f$只有在$h \circ f = f \circ g$时才存在，而这只在$g$与$h$具有相同的循环类型$m$时才可能。再证明此时这样的双射有$z_m$个。
2. 推导雷德菲尔德公式：轨道数为$\sum_m z_m \, c_m(G) \, c_m(H)$，其中$c_m(G)$是$p_1^{m_1} \cdots p_n^{m_n}$在$Z(G)$中的系数。
3. 验证$G = H = C_3$时的公式，并列出所有轨道。
4. 设$H = S_{a_1} \times \dots \times S_{a_k}$置换$k$个大小为$a_i$的块的位置。证明该公式计数的是$X$的染色方案数：每种颜色$i$恰有$a_i$个点，并且把$G$作用下的结果视为相同。
:::

::: exercise exr:pol-polya-trees {level=4 source=polya1937}
波利亚1937年的论文还求出了有根树个数$h_n$的增长规律。设$\rho$为$H(x)$的收敛半径。

1. 证明$h_n \le C_{n-1}$（即卡塔兰数），并推出$\rho \ge 1/4$。
2. 每棵有$n$个顶点的有根树至多有$n!$种标号方式。利用凯莱对有标号有根树的计数$n^{n-1}$，证明了$\rho \le 1/e$。
3. 用第7章的递推式计算$n \le 40$时的$h_n$，并由比值$h_{n+1}/h_n$估计$1/\rho$。波利亚证明了$h_n \sim C \, \rho^{-n} n^{-3/2}$，其中$1/\rho = 2.9557\ldots$；请利用这一结论改进估计。
:::

::: exercise exr:pol-cayley-isomers {level=4 source=cayley1875}
开莱通过树的中心来计算烷烃的数目。树的中心是指这样的顶点组成的集合：它们到其他顶点的最大距离在所有这些顶点中最小。中心要么是一个顶点，要么是两个相邻的顶点。

1. 证明树的中心要么是一个顶点，要么是一条边。（去掉所有叶，再用数学归纳法。）
2. 说明如何从高度有界的自由基出发，计数有中心顶点的树和有中心边的树。
3. 对$n \le 13$运行`examples/D2/polya`中的`Alkanes`，并与凯莱的表格比较；凯莱的表中，$n = 12$和$n = 13$的总数分别为357和799。
4. 求$\mathrm{C}_8 \mathrm{H}_{18}$的同分异构体中，含有1个与4个碳原子相邻的碳原子的异构体个数。
:::
