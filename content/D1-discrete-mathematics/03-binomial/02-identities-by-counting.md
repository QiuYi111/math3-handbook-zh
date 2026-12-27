---
title: 通过计数建立恒等式
---

帕斯卡三角形中有许多规律，@fig:pascal-identities标出了其中两条。每一行从左往右和从右往左读都一样。沿一条对角线求和，无论在哪里停下，和都等于停处下方并靠旁边一格的那个数。本节用计数法证明这两条规律，再证明一条，即范德蒙恒等式。

::: figure fig:pascal-identities {fig=d1-pascal-identities width=0.95}
帕斯卡三角形的第0行到第7行。（a）对称性：每一行从左右两边读都一样，所以各项关于虚线轴互为镜像。（b）曲棍球棒：对角线上的项$1, 3, 6, 10, 15$相加，等于对角线末端下方的数35，即$\binom{2}{2} + \binom{3}{2} + \dots + \binom{6}{2} = \binom{7}{3}$。
:::

## 对称性与吸收

::: proposition prop:bin-symmetry (对称)
对于$0 \le k \le n$，
$$ \binom{n}{k} = \binom{n}{n-k} . $$
:::

::: proof
设$A$是一个$n$元集。补集映射$S \mapsto A \setminus S$把一个$k$元子集映成一个$(n-k)$元子集。它自身的逆就是它自己，所以它是两类子集之间的双射。由@thm:choose-counts-subsets知，这两类分别有$\binom{n}{k}$个和$\binom{n}{n-k}$个成员。
:::

::: lean prop:bin-symmetry
:::

第二章以两种方式计算有主席的委员会，并得到$k \binom{n}{k} = n \binom{n-1}{k-1}$（@exr:sel-chair-identity）。这个恒等式称为吸收恒等式，因为因子$k$被吸收到系数中。它是下一节中如$\sum_k k \binom{n}{k}$这类求和的工具。

## 曲棍球棒

::: theorem thm:hockey-stick (曲棍球棒)
对整数$0 \le k \le n$，
$$ \sum_{j=k}^{n} \binom{j}{k} = \binom{k}{k} + \binom{k+1}{k} + \dots + \binom{n}{k} = \binom{n+1}{k+1} . $$
:::

::: proof
右边数的是$[n+1]$的$(k+1)$元子集$S$。按最大元素$m$给它们分类。因为$S$有$k + 1$个元素，所以$m$在$k + 1$和$n + 1$之间。当最大元素是$m$时，$S$中剩下的部分构成$[m - 1]$的一个$k$元子集；反过来，$[m-1]$的每个$k$元子集$T$都给出一个最大元素为$m$的集合$T \cup \{m\}$。所以最大元素为$m$的集合恰好有$\binom{m-1}{k}$个。由和法则得
$$ \binom{n+1}{k+1} = \sum_{m=k+1}^{n+1} \binom{m-1}{k} = \sum_{j=k}^{n} \binom{j}{k} . $$
:::

::: lean thm:hockey-stick
:::

这个名字来自@fig:pascal-identities(b)中各数的形状：一条沿对角线的长柄，末端是一把短刃。当$k = 1$时，定理给出$1 + 2 + \dots + n = \binom{n+1}{2} = n(n+1)/2$，这是F1第七章中已证过的和，现在有了新证明：$[n+1]$的2元子集中，最大元素为$m$的，较小元素有$m - 1$种选法。我们把@thm:hockey-stick的公式称为**曲棍球棒恒等式**。

::: example ex:bin-cannonballs (一堆炮弹)
一堆球中，第$m$层是一个由$\binom{m+1}{2}$个球排成的三角形，其中$m = 1, \dots, n$，一共有$n$层。由@thm:hockey-stick取$k = 2$，这堆球共有
$$ \binom{2}{2} + \binom{3}{2} + \dots + \binom{n+1}{2} = \binom{n+2}{3} = \frac{n(n+1)(n+2)}{6} $$
一个6层的球堆共有$\binom{8}{3} = 56$个球。
:::

和$1^2 + 2^2 + \dots + n^2$可用同样的方法求出。把$j^2 = 2\binom{j}{2} + \binom{j}{1}$写出，对每一部分应用曲棍球棒恒等式，和就是$2\binom{n+1}{3} + \binom{n+1}{2} = \frac{n(n+1)(2n+1)}{6}$。同样，每个幂$j^r$都可写成$\binom{j}{1}, \dots, \binom{j}{r}$的组合，再用曲棍球棒恒等式求和。这些组合的系数是第八章中的斯特林数。

## 范德蒙恒等式

::: theorem thm:vandermonde (范德蒙恒等式)
对于整数 $m, n, k \ge 0$，
$$ \sum_{j=0}^{k} \binom{m}{j} \binom{n}{k-j} = \binom{m+n}{k} . $$ {#eq:bin-vandermonde}
:::

::: proof
一个俱乐部有$m$名女性和$n$名男性，共$m + n$名成员。右边数的是$k$人委员会。按委员会中女性人数$j$，从0到$k$分类。有$j$名女性的委员会，相当于从女性中选$j$人，再从男性中选$(k-j)$人。两个选择相互独立，由乘法原理，这样的委员会有$\binom{m}{j}\binom{n}{k-j}$个。再用和法则把各类相加。当$j > m$或$k - j > n$时，该项为0，这是应该的：不存在这样的委员会。
:::

::: lean thm:vandermonde
:::

@fig:vandermonde展示了4名女性、3名男性、选3人委员会的情形。我们把@eq:bin-vandermonde称为**范德蒙恒等式**；@exr:bin-vandermonde-two-ways用代数方法给出了第二种证明。

::: figure fig:vandermonde {fig=d1-vandermonde width=0.95}
当$m = 4$、$n = 3$、$k = 3$时的范德蒙恒等式。（a）一个由4名女性和3名男性组成的俱乐部，其中标出了一个由2名女性和1名男性组成的委员会。（b）35个3人委员会按女性人数$j$分类：对于$j = 0, 1, 2, 3$，$\binom{4}{j}\binom{3}{3-j}$依次为$1, 12, 18, 4$。
:::

有两个特殊情况值得了解。取$n = 1$时，这个恒等式就是帕斯卡法则：$\binom{m}{k} + \binom{m}{k-1} = \binom{m+1}{k}$。取$m = n = k$，再用对称性$\binom{n}{n-j} = \binom{n}{j}$，就得到第$n$行各项平方的和：
$$ \sum_{j=0}^{n} \binom{n}{j}^2 = \binom{2n}{n} , $$ {#eq:bin-sum-squares}
因此$1 + 16 + 36 + 16 + 1 = 70 = \binom{8}{4}$。@exr:bin-sum-squares要求用格路给出直接证明。

::: example ex:bin-paths-midline (穿过一条直线的路径)
从$(0,0)$到$(m, n)$的每条格路，都恰好在一个点$(j, k - j)$穿过直线$x + y = k$，这个点在第$k$步之后到达。由@prop:sel-lattice-paths知，到达这个点有$\binom{k}{j}$种走法，继续走有$\binom{m+n-k}{m-j}$种走法。因此$\sum_j \binom{k}{j}\binom{m+n-k}{m-j} = \binom{m+n}{m}$，这又是范德蒙恒等式，只是换了字母。
:::

::: check chk:bin-counting
1. 用斜棍法计算 $\binom{3}{3} + \binom{4}{3} + \binom{5}{3} + \binom{6}{3}$，并通过相加验证。
2. 一家商店有5种茶和4种咖啡。要选3种不同的饮品，共有多少种选法？请按所选茶的数量，把答案写成一个和式。
3. 帕斯卡三角形中，由对称性可知哪一项等于$\binom{12}{9}$？
:::
