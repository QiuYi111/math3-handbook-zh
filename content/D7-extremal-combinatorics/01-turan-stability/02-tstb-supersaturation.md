---
title: 多了一条边
---

在考察最大值以下之前，我们先看最大值以上。由@thm:tur-mantel，具有$\lfloor n^2/4 \rfloor + 1$条边的图含有一个三角形。它有一个三角形还是多个三角形？在$K_{\lfloor n/2 \rfloor, \lceil n/2 \rceil}$的较大部中添加一条边$xy$。那么$xy$与另一部的$\lfloor n/2 \rfloor$个顶点各构成一个三角形，且没有其他三角形。@fig:tstb-rademacher展示了$n = 10$的情形。

::: figure fig:tstb-rademacher {fig=d7-tstb-rademacher width=0.62}
图$T_2(10) = K_{5,5}$是塔尔图图，在下部多了一条边$xy$，共26条边。这条边及其两端与上方的5个顶点各构成一个三角形。这些三角形向上的十条边用深色画出。
:::

拉德马赫证明了：没有图能做得更好。

::: theorem thm:tstb-rademacher (拉德马赫定理)
设$n \ge 1$。任意一个有$n$个顶点和$\lfloor n^2/4 \rfloor + 1$条边的图至少包含$\lfloor n/2 \rfloor$个三角形。
:::

::: proof
计划：我们对$n$用归纳法，删去度数最小的顶点$v$。边数使得$v$的度数至多为$\lfloor n/2 \rfloor$。当$n$为奇数时，较小的图已有足够的三角形。当$n$为偶数时，还缺一个三角形，我们在$v$处找到它；否则图具有@fig:tstb-rademacher的形式。

对于$n \le 2$，没有边数这么多的图。对于$n = 3$，图是一个三角形。设$n \ge 4$，设$G$有$m = \lfloor n^2/4 \rfloor + 1$条边，并假设定理对$n - 1$成立。注意，有$n - 1$个顶点、边数多于$\lfloor (n-1)^2/4 \rfloor + 1$的图也至少有$\lfloor (n - 1)/2 \rfloor$个三角形，因为我们可以先删去一些边。设$v$是度数最小的顶点，其度数为$d(v)$。

*情形1：$n = 2k + 1$。* 这里$k \ge 2$且$m = k^2 + k + 1$。度数的平均值为
$$ \frac{2m}{n} = \frac{2k^2 + 2k + 2}{2k + 1} = k + \frac{k + 2}{2k + 1} < k + 1 , $$
所以$d(v) \le k$。图$G - v$有$2k$个顶点，至少有$k^2 + 1$条边，所以它至少有$k = \lfloor n/2 \rfloor$个三角形。

*情形2：$n = 2k$。* 这里$k \ge 2$且$m = k^2 + 1$。度数的平均值为$k + \frac{1}{k} < k + 1$，所以$d(v) \le k$。图$G - v$有$2k - 1$个顶点，且$\lfloor (2k-1)^2/4 \rfloor = k^2 - k$。

若$d(v) \le k - 1$，则$G - v$至少有$k^2 - k + 2$条边。它含有一个三角形，我们删去这个三角形的一条边。剩下的边至少有$k^2 - k + 1$条，所以剩下的三角形至少有$k - 1$个。加上被删除的三角形，至少有$k$个。

若$d(v) = k$，则$G - v$有$k^2 - k + 1$条边，至少有$k - 1$个三角形。若$v$的两个邻点相邻，则$v$位于一个三角形中，共有$k$个三角形。否则，$N(v)$是由$k$个顶点组成的独立集。每个$u \in N(v)$有$d(u) \ge d(v) = k$，且它的所有邻点都在集合$W$中，该集合由其余$k$个顶点组成。所以$u$与$W$中的所有顶点相邻。这给出$N(v)$与$W$之间的$k^2$条边。$G$的最后一条边必在$W$内部，且它与$N(v)$的$k$个顶点各构成一个三角形。
:::

所以，当在图的最大边数上加一条边时，三角形的个数从0跳到$\lfloor n/2 \rfloor$。

## 月-莫瑟不等式

对图$G$，设$k_s(G)$是含$s$个顶点的完全子图的个数。如果$G$固定，我们简记$k_s$。所以$k_1 = n$，$k_2 = m$，$k_3$是三角形的个数。如果$k_s$相对于$k_{s-1}$很大，那么$k_{s+1}$相对于$k_s$也很大。理由是对仅在一个顶点上不同的完全子图对进行双重计数，如@fig:tstb-moon-moser所示。

::: figure fig:tstb-moon-moser {fig=d7-tstb-moon-moser width=0.95}
对$s = 3$的双重计数。三角形$A = \{a_1, a_2, a_3\}$和它外面的一个顶点$w$。(a) 若$w$与$A$中的所有顶点都相邻，则$w$与$A$的每条边各构成一个三角形。(b) 若$w$只与$a_2$和$a_3$相邻，则它与一条边，即公共面$\{a_2, a_3\}$，构成一个三角形。(c) 若缺少两条边，则没有这样的三角形。
:::

::: theorem thm:tstb-moon-moser (月-莫瑟不等式)
设$s \ge 2$，并设$G$是有$n$个顶点且$k_s(G) > 0$的图。则
$$ \frac{k_{s+1}(G)}{k_s(G)} \ge \frac{1}{s^2 - 1} \left( \frac{s^2 k_s(G)}{k_{s-1}(G)} - n \right) . $$ {#eq:tstb-moon-moser}
:::

::: proof
计划：我们以两种方式计算具有恰好$s - 1$个公共顶点的、在$s$个顶点上的有序子图对$(A, B)$。首先按公共部分进行计数以得到下界，然后按$A$和新增顶点进行计数以得到上界。

因为$k_s > 0$，所以也有$k_{s-1} > 0$。对含$s - 1$个顶点的完全子图$C$，设$a(C)$是包含$C$的、含$s$个顶点的完全子图的个数。$A$和$B$的公共部分$C$确定$a(C)(a(C) - 1)$个有序对，所以有序对的个数为
$$ P = \sum_C a(C)^2 - \sum_C a(C) . $$
每个$A$包含集合$C$中的$s$个，所以$\sum_C a(C) = s k_s$。由柯西-施瓦茨不等式（@thm:cauchy-schwarz），$\sum_C a(C)^2 \ge (s k_s)^2 / k_{s-1}$。这给出
$$ P \ge \frac{s^2 k_s^2}{k_{s-1}} - s k_s . $$

对于上界，固定$A$。一个伙伴$B$有一个顶点$w$在$A$之外，且$w$与$A$的所有顶点相邻，至多有一个例外。若$w$与$A$的所有顶点都相邻，它给出$s$个伙伴。若它和一个顶点不相邻，其余都相邻，它给出一个伙伴。设$c(A)$是与$A$的所有顶点相邻的顶点数。其余$n - s - c(A)$个顶点每个至多给出一个伙伴，所以$A$至多有
$$ s\, c(A) + n - s - c(A) = (s - 1)\, c(A) + n - s $$
个伙伴。每个含$s + 1$个顶点的完全子图包含集合$A$中的$s + 1$个，所以$\sum_A c(A) = (s + 1) k_{s+1}$。我们得到
$$ P \le (s - 1)(s + 1) k_{s+1} + (n - s) k_s . $$
$P$的两个界合起来给出$(s^2 - 1) k_{s+1} \ge s^2 k_s^2 / k_{s-1} - n k_s$。两边除以$(s^2 - 1) k_s$。
:::

::: example ex:tstb-26-edges (10 个顶点和 26 条边)
设$G$有$n = 10$个顶点和$m = 26 = \lfloor 100/4 \rfloor + 1$条边。由@thm:tstb-rademacher，它至少有5个三角形。现在在$s = 2$、$k_1 = 10$和$k_2 = 26$下使用@eq:tstb-moon-moser：
$$ k_3 \ge \frac{26}{3} \left( \frac{4 \cdot 26}{10} - 10 \right) = \frac{26 \cdot 0.4}{3} = 3.46\ldots $$
三角形个数是整数，所以月与莫瑟不等式给出至少4个。这里它较弱。边数多时它很强：图$K_{10}$有$m = 45$，界为$\frac{45}{3}(18 - 10) = 120 = \binom{10}{3}$。
:::

## Turán数以上的许多完全子图

我们可以从$s = 2$开始反复使用这个不等式。如果把边数写成$m = (1 - \frac{1}{x}) \frac{n^2}{2}$，其中$x \ge 1$是实数，结果就容易写出来。对于整除$n$的整数$x$，这就是$T_x(n)$的边数。

::: corollary cor:tstb-many-cliques (由边数确定的完全子图)
设 $r \ge 1$，设 $G$是一个有 $n \ge 1$个顶点和 $m = \left( 1 - \frac{1}{x} \right) \frac{n^2}{2}$条边的图，其中 $x \ge r$是实数。则
$$ k_{r+1}(G) \ge \left( \frac{n}{x} \right)^{r+1} \frac{x(x-1) \cdots (x - r)}{(r+1)!} . $$
:::

::: proof
计划：月与莫瑟不等式把$k_s/k_{s-1}$的下界转化为$k_{s+1}/k_s$的下界。然后把各个下界相乘。

若$x = r$，右边为0。设$x > r$。我们对$s$用归纳法证明：对$2 \le s \le r + 1$，
$$ k_{s-1} > 0 \quad \text{and} \quad \frac{k_s}{k_{s-1}} \ge \frac{(x - s + 1)\, n}{s x} . $$ {#eq:tstb-ratio}
对于$s = 2$，左边是$m/n = \frac{(x - 1) n}{2x}$，所以取等号。假设@eq:tstb-ratio对某个$s \le r$成立。则$x > r \ge s$，所以右边为正，且$k_s > 0$。由@eq:tstb-moon-moser，
$$ \frac{k_{s+1}}{k_s} \ge \frac{n}{s^2 - 1} \left( \frac{s(x - s + 1)}{x} - 1 \right) = \frac{n}{s^2 - 1} \cdot \frac{(s - 1)(x - s)}{x} = \frac{(x - s)\, n}{(s + 1) x} . $$
这就是$s + 1$的@eq:tstb-ratio。把$s = 2, \dots, r + 1$的比与$k_1 = n = \frac{n}{x} \cdot x$的比相乘，就得到下界。
:::

设$r \ge 1$和$\varepsilon > 0$固定，并设$G$至少有$(1 - \frac{1}{r} + \varepsilon) \frac{n^2}{2}$条边。则$1/x \le 1/r - \varepsilon$，所以$x$超出$r$的量至少为一个只依赖于$r$和$\varepsilon$的量。由推论可知，$G$至少有$c\, n^{r+1}$个以$r + 1$个顶点为顶点的完全子图，其数目$c > 0$只依赖于$r$和$\varepsilon$。这是可能的最大阶，因为$n$个顶点只有$\binom{n}{r+1}$个$r + 1$元子集。这一效应称为**团的超饱和**：超出 Turán 数时，不只是出现一个$K_{r+1}$，而是出现所有可能者中一个正的比例。第 2 章对所有被禁止的图证明了同样的事实。

::: pitfall pit:tstb-one-more (一条边和一个正比例)
当$c\, n^{r+1}$个副本形成过饱和时，边数比界限多$\varepsilon n^2/2$条，而不是一条。再多一条边会产生$\lfloor n/2 \rfloor$个三角形，而不是$c\, n^3$个。@fig:tstb-rademacher中的图表明，边数只多一条时，不存在更好的界限。
:::

::: check chk:tstb-supersaturation
1. 这个图有 8 个顶点和 18 条边。@thm:tstb-rademacher和@eq:tstb-moon-moser分别对它的三角形给出了什么结论？
2. 证明：在$T_3(6)$的 Turán 图$s = 2$中，@eq:tstb-moon-moser取等号。
3. @cor:tstb-many-cliques对一个有$0.3\, n^2$条边的图的三角形给出了什么上界？
:::
