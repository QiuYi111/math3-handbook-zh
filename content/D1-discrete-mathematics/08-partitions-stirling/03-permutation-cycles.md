---
title: 按循环计数排列
---

第2章把$\sigma$的排列$[n]$写成词$\sigma(1) \sigma(2) \cdots \sigma(n)$（@def:permutation）。取$\sigma = 4\,7\,1\,3\,8\,6\,2\,5$，它是$[8]$的排列，并沿着箭头$i \to \sigma(i)$走。从1我们走到4，再到3，然后回到1。从2我们走到7，再回到2。从5我们走到8再回来，6不动。所以$\sigma$沿着四个闭合循环移动元素，如@fig:ptn-cycles所示。本节证明有限集上的每个排列都把该集合分成这样的循环，并按循环个数对排列计数。

::: figure fig:ptn-cycles {fig=d1-permutation-cycles width=0.9}
左：排列$\sigma = 4\,7\,1\,3\,8\,6\,2\,5$的$[8]$，每个$i$下方标着$\sigma(i)$。右：箭头$i \to \sigma(i)$形成四个循环：$(1\,4\,3)$、$(2\,7)$、$(5\,8)$和不动点$(6)$。
:::

## 循环

设$\sigma$是有限集合$A$的一个排列，记$\sigma^i$为$\sigma$重复应用$i$次，其中$\sigma^0$是恒等映射。设$a \in A$。元素$a, \sigma(a), \sigma^2(a), \dots$都属于有限集合$A$，因此其中必有两个相等，设为$\sigma^i(a) = \sigma^j(a)$且$i < j$。由于$\sigma$是单射，可在左边消去$\sigma$共$i$次，得到$\sigma^{j-i}(a) = a$。因此存在最小的整数$\ell \ge 1$使得$\sigma^\ell(a) = a$。元素$a, \sigma(a), \dots, \sigma^{\ell-1}(a)$互不相同：若$\sigma^i(a) = \sigma^j(a)$且$0 \le i < j < \ell$，同样的消去过程得到$\sigma^{j-i}(a) = a$且$0 < j - i < \ell$，与$\ell$的选择矛盾。

::: definition def:cycle-decomposition (循环与循环分解)
设$\sigma$是有限集合$A$的一个排列，设$a \in A$，并设$\ell \ge 1$是最小的整数，满足$\sigma^\ell(a) = a$。$\sigma$经过$a$的循环是列表$(a \; \sigma(a) \; \cdots \; \sigma^{\ell-1}(a))$，其长度为$\ell$。长度为1的循环是$\sigma$的一个不动点。$\sigma$的**循环分解**是它不同的循环组成的列表，并排写出。
:::

::: lean def:cycle-decomposition
:::

$\sigma$在@fig:ptn-cycles下的循环分解是$(1\,4\,3)(2\,7)(5\,8)(6)$。经过4的循环是$(4\,3\,1)$，这是同一个循环从另一个起点写起。一个循环是另一个循环的旋转时，就视为同一个循环。要让每个$\sigma$都对应唯一一种写法，应让每个循环以其最小元素开头，并按第一个元素排列各循环。这就是标准形式，上面的例子就采用了这种写法。

::: theorem thm:cycle-decomposition-unique (循环分解是唯一的)
设$\sigma$是有限集合$A$的一个排列。

1. $\sigma$的各循环中的元素集合构成$A$的一个划分。在每个循环$(a_1 \; a_2 \; \cdots \; a_\ell)$上，排列$\sigma$把每个$a_i$映射到$a_{i+1}$，把$a_\ell$映射到$a_1$。
2. $\sigma$的循环分解唯一，只相差循环的次序和每个循环的旋转。
3. 反过来，给定$A$的一个划分，并在每个块上选定循环顺序，就恰好有一个$A$上的排列，它的循环正是这些块，顺序也正好是这样。
:::

::: proof
1. 当存在$i \ge 0$使$b = \sigma^i(a)$成立时，记$a \approx b$。由$i = 0$可知该关系是自反的；它也是传递的，因为$\sigma^j(\sigma^i(a)) = \sigma^{i+j}(a)$。它还是对称的：设$b = \sigma^i(a)$，并设$\ell$为经过$a$的循环的长度。选$m$使$m \ell \ge i$成立，则$\sigma^{m\ell - i}(b) = \sigma^{m\ell}(a) = a$。所以$\approx$是等价关系，$a$的等价类就是它所在循环的元素集合$\{a, \sigma(a), \dots, \sigma^{\ell-1}(a)\}$。由@thm:equivalence-partition可知，这些集合构成$A$的一个划分。$\sigma$在每个循环上的作用规则就是循环的定义。

2. 经过$a$的循环只由$\sigma$和$a$决定。经过同一类中另一个元素$b$的循环是$(b \; \sigma(b) \; \cdots)$，它是经过$a$的循环的一个旋转。因此，把每个循环视为不计旋转起点，这些循环的集合由$\sigma$唯一确定。

3. 给定带有循环顺序的块，设$\sigma(a)$是$a$所在块中的后继元素，其中第一个元素在最后一个元素之后。将$a$映射到其前驱的变换是逆变换，因此$\sigma$是一个置换，其循环正是给定的块及其顺序。任何具有这些循环的置换都会将每个$a$映射到其后继元素，由第1部分可知，因此它就是这个$\sigma$。
:::

::: lean thm:cycle-decomposition-unique
:::

一个排列由它的循环唯一确定，所以也可以用循环来表示排列。词$3\,1\,2$和循环$(1\,3\,2)$表示$[3]$的同一个排列。用循环表示后，有些事实很容易看出来。$\sigma$的逆把每个循环倒着写，所以对@fig:ptn-cycles的$\sigma$，有$\sigma^{-1} = (1\,3\,4)(2\,7)(5\,8)(6)$。幂$\sigma^m$是恒等排列，当且仅当$m$是每个循环长度的倍数；对我们的$\sigma$，最小的这样的$m$是6。

$\sigma$的循环长度之和为$n$。按降序排列，它们构成$n$（@def:integer-partition）的整数分拆，即$\sigma$的循环类型。@fig:ptn-cycles的$\sigma$具有循环类型$3 + 2 + 2 + 1$。

## 第一类斯特林数

::: definition def:stirling-first (第一类斯特林数（Stirling numbers of the first kind）)
设$n, k \ge 0$为整数。**第一类斯特林数**$c(n, k)$是$[n]$上恰有$k$个循环的排列的个数。
:::

::: lean def:stirling-first
:::

$[0]$上的空排列没有循环，所以$c(0, 0) = 1$；对$n \ge 1$，$c(n, 0) = 0$。恒等排列是唯一有$n$个循环的排列，所以$c(n, n) = 1$。每个排列都有若干个循环，因此求和规则和@thm:count-permutations给出
$$ \sum_{k=0}^{n} c(n, k) = n! . $$
其他书籍称$c(n, k)$为第一类无符号斯特林数，并用$(-1)^{n-k} c(n, k)$表示带符号的版本。我们仅使用无符号数。

::: theorem thm:stirling-first-recurrence ($c(n, k)$的递推关系)
对所有整数 $n, k \ge 1$，
$$ c(n, k) = (n - 1) \, c(n - 1, k) + c(n - 1, k - 1) . $$ {#eq:ptn-first-rule}
:::

::: proof
按包含$n$的循环，将$[n]$中含$k$个循环的排列分类。

若$n$是不动点，就删去循环$(n)$。剩下的排列是$[n - 1]$上的、$k - 1$个循环的排列，每个这样的排列都恰好出现一次。这给出$c(n - 1, k - 1)$个排列。

若$n$在一个长度至少为2的循环中，就从它的循环中删去$n$：原来在$n$前面的元素改为指向$n$后面的元素。结果$\tau$是$[n - 1]$上的一个排列，有$k$个循环。反过来，给定这样的一个$\tau$，把$n$插入任意$i \in [n - 1]$的后面，即令$\sigma(i) = n$和$\sigma(n) = \tau(i)$，就得到这一类的一个排列。对$i$有$n - 1$种选择，得到$n - 1$个不同的排列。这样的每个$\sigma$都恰好出现一次，来自它自己对应的$\tau$，即$n$前面是$i$的那个排列。这给出$(n - 1) \, c(n - 1, k)$个排列；再由求和规则把两种情况相加。
:::

::: lean thm:stirling-first-recurrence
:::

这条规则与@eq:ptn-second-rule有一处不同：权重是行号$n - 1$，而不是列号$k$。各行（$n \le 7$）为：

| $n$ | $c(n, 1)$ | $c(n, 2)$ | $c(n, 3)$ | $c(n, 4)$ | $c(n, 5)$ | $c(n, 6)$ | $c(n, 7)$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | | | | | | |
| 2 | 1 | 1 | | | | | |
| 3 | 2 | 3 | 1 | | | | |
| 4 | 6 | 11 | 6 | 1 | | | |
| 5 | 24 | 50 | 35 | 10 | 1 | | |
| 6 | 120 | 274 | 225 | 85 | 15 | 1 | |
| 7 | 720 | 1764 | 1624 | 735 | 175 | 21 | 1 |

第一列是$(n - 1)!$，即只有一个循环的排列的个数（@exr:ptn-one-cycle）。

## 上升阶乘

::: definition def:rising-factorial (上升阶乘)
对任意数$x$和整数$n \ge 0$，**上升阶乘**是$x^{\overline{n}} = x (x + 1) \cdots (x + n - 1)$，即从$x$开始每次加1的$n$个因子的乘积，其中$x^{\overline{0}} = 1$。
:::

::: lean def:rising-factorial
:::

::: proposition prop:ptn-rising-expansion (上升阶乘与循环)
对于每个整数 $n \ge 0$，
$$ x^{\overline{n}} = \sum_{k=0}^{n} c(n, k) \, x^k . $$ {#eq:ptn-rising}
:::

::: proof
对$n$进行归纳。对于$n = 0$，左右两边均为1。设$n \ge 1$，并假设$n - 1$成立。则
$$ x^{\overline{n}} = x^{\overline{n-1}} \, (x + n - 1) = \sum_{k} c(n - 1, k) \, x^{k+1} + (n - 1) \sum_{k} c(n - 1, k) \, x^k . $$
右边$x^k$的系数是$c(n - 1, k - 1) + (n - 1) \, c(n - 1, k)$；当$k \ge 1$时，由@eq:ptn-first-rule可知它等于$c(n, k)$。当$k = 0$时，它是$(n - 1) \, c(n - 1, 0) = 0 = c(n, 0)$。
:::

::: lean prop:ptn-rising-expansion
:::

例如，$x (x + 1) (x + 2) = x^3 + 3x^2 + 2x$给出了表中的第3行。取$x = 1$，由@eq:ptn-rising又得到和$\sum_k c(n, k) = n!$。

::: remark rem:ptn-two-kinds (两种类型加在一起)
在@eq:ptn-rising中把$x$换成$-x$。由于$(-x)^{\overline{n}} = (-1)^n x^{\underline{n}}$，得到$x^{\underline{n}} = \sum_k (-1)^{n-k} c(n, k) \, x^k$。所以带符号的第一类数把下降阶乘化为幂；由@prop:powers-by-falling-factorials可知，第二类数把幂化为下降阶乘。这两个三角形作为矩阵互为逆矩阵：$\sum_k S(n, k) \, (-1)^{k-m} c(k, m)$当$m = n$时为1，否则为0。
:::

::: check chk:ptn-cycles
1. 把$[5]$的排列$3\,1\,2\,5\,4$用循环的标准形式写出。
2. 用表中第4行的数据计算$c(5, 2)$。
3. 展开 $x^{\overline{4}}$，并与表格第4行比较。
:::
