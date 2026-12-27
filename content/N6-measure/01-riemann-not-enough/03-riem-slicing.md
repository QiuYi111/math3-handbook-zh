---
title: 切片范围
---

兰兰的想法是不分割定义域，而是分割函数的值域，如@fig:riem-opening右图所示。我们先算一个简单的例子。

## 一个实例解析

设$f$是定义在$[0, 4]$上的分段常数函数，在区间$[0, 1)$、$[1, 2)$、$[2, 3)$、$[3, 4]$上分别取值$2$、$1$、$3$、$1$。沿这些区间从左到右求黎曼和，就是把这些“取值乘以区间长度”的乘积相加：
$$ 2 \cdot 1 + 1 \cdot 1 + 3 \cdot 1 + 1 \cdot 1 = 7 . $$
勒贝格则改为依次考虑各个取值。取值$1$在$\{f = 1\} = [1, 2) \cup [3, 4]$上取到，该集合的长度为$2$。取值$2$在$[0, 1)$上取到，取值$3$在$[2, 3)$上取到，这两段的长度都是$1$。所以
$$ 1 \cdot 2 + 2 \cdot 1 + 3 \cdot 1 = 7 . $$
两个和包含相同的乘积：黎曼和按位置分组，勒贝格和按取值分组。按取值分组需要知道像$\{f = 1\}$这样的集合的长度，而这样的集合不一定是区间。

## 勒贝格和

对其他函数，我们按取值的范围分组。用水平线$y_0 < y_1 < \dots < y_m$把值域分割开，要求$y_0 \le f < y_m$，并令
$$ E_k = \{ x : y_{k-1} \le f(x) < y_k \} , \qquad k = 1, \dots, m . $$ {#eq:riem-level-sets}
集合$E_k$两两不交，并且覆盖整个定义域。本章把单个点看成长度为$0$的区间；有限个区间的并集$E$的长度$|E|$，取为若干个两两不交、且并集等于$E$的区间长度之和。

::: definition def:riem-lebesgue-sum (勒贝格和)
设 $f$ 是定义在 $[a, b]$ 上的函数。选取分层的高度 $y_0 < y_1 < \dots < y_m$，使得 $y_0 \le f < y_m$，并要求 @eq:riem-level-sets 中的每个集合 $E_k$ 都是有限个区间的并。对于这组高度，$f$ 的下、上**勒贝格和**分别为
$$ \sum_{k=1}^{m} y_{k-1} \, |E_k| \qquad \text{and} \qquad \sum_{k=1}^{m} y_k \, |E_k| . $$
:::

两个和的差至多为$\max_k (y_k - y_{k-1}) \cdot (b - a)$，无论$f$如何振荡。代价是集合$E_k$必须具有长度。

::: proposition prop:riem-slicing-step (分割分段常数函数)
设$\varphi$是定义在$[a, b]$上的分段常数函数，设$y_0 < \dots < y_m$是满足$y_0 \le \varphi < y_m$的分层。则每个$E_k$都是有限个区间的并，并且
$$ \sum_{k=1}^{m} y_{k-1} \, |E_k| \;\le\; \int_a^b \varphi \;\le\; \sum_{k=1}^{m} y_k \, |E_k| . $$
如果$\varphi$的每个值都是分层中的一个值，则下勒贝格和等于$\int_a^b \varphi$。
:::

::: proof
设$\varphi = c_i$在划分的各区间$(x_{i-1}, x_i)$上成立，并设$I_k$是使$y_{k-1} \le c_i < y_k$成立的$i$组成的集合。那么$E_k$就是满足$i \in I_k$的区间与一些点$x_i$的并，因此$|E_k| = \sum_{i \in I_k} (x_i - x_{i-1})$。每个$i$都属于某个$I_k$，并且对$i \in I_k$有$y_{k-1} \le c_i < y_k$；对$i$求和便得到上、下两个界，当每个$c_i$都是分层值时，左边取等号。
:::

## 条形与薄片

@fig:riem-lebesgue-sum用两种方式展示了下勒贝格和：一是在集合$E_k$上高为$y_{k-1}$的条形，二是水平薄片，其中位于$y_{j-1}$与$y_j$之间的薄片覆盖集合$\{f \ge y_j\}$。

::: figure fig:riem-lebesgue-sum {fig=n6-riem-lebesgue-sum width=0.95}
@fig:riem-opening中的函数，分层为$y_k = k/10$。左图：在$E_k$上高为$y_{k-1}$的条形；在$E_7$上方的条形（共四个区间）用强调色标出。右图：在$\{f \ge y_j\}$上高为$y_j - y_{j-1}$的薄片；在$\{f \ge 0.7\}$上方的薄片用强调色标出。两者都得到$0.45$，比积分$\frac12$小，差值小于间距$0.1$。
:::

两幅图给出同一个数。设$y_0 = 0 \le f$。那么$y_{k-1} = \sum_{j=1}^{k-1} (y_j - y_{j-1})$，交换这两个有限和的求和顺序便得到
$$ \sum_{k=1}^{m} y_{k-1} \, |E_k| = \sum_{k=1}^{m} \sum_{j=1}^{k-1} (y_j - y_{j-1}) \, |E_k| = \sum_{j=1}^{m-1} (y_j - y_{j-1}) \, |\{ f \ge y_j \}| , $$ {#eq:riem-layer-cake}
因为满足$k > j$的集合$E_k$合在一起构成$\{f \ge y_j\}$。当分层越来越细时，右边趋于分层公式$\int f = \int_0^\infty |\{f > t\}| \, dt$；第 7 章对任意测度证明了这一公式。

程序`slices`在由$n$个格子组成的网格上测量集合$E_k$，如果$f$在格子中点处的值属于$[y_{k-1}, y_k)$，就把该格子归入$E_k$。

::: algorithm alg:riem-lebesgue-sum (在网格上的勒贝格和)
1. 给定$[a, b]$上的$f$，满足$y_0 \le f < y_m$的分层$y_0 < \dots < y_m$，以及格子数$n$
2. 令$h = (b - a)/n$，并对$k = 1, \dots, m$设$s_k = 0$
3. 对于$i = 0, \dots, n - 1$
4. | 找出使$y_{k-1} \le f(a + (i + \frac12) h) < y_k$成立的$k$，并令$s_k = s_k + h$
5. 返回 $\sum_{k=1}^{m} y_{k-1} s_k$
:::

第 2 至第 5 步就是下面几行，其中`level`用二分法求出$k$。

```go file=examples/N6/slices/slices.go region=lebesgue
size := make([]float64, m+1) // size[k] is the length of E_k
h := (b - a) / float64(n)
for i := 0; i < n; i++ {
    v := f(a + (float64(i)+0.5)*h)
    size[level(ys, v)] += h
}
sum := 0.0
for k := 1; k <= m; k++ {
    sum += ys[k-1] * size[k]
}
return sum
```

对于函数@fig:riem-lebesgue-sum，在$n = 20000$时它返回$0.45$（对应$m = 10$），测试验证它与$m = 10$、$100$和$1000$的黎曼和之差保持在$1/m$之内。

## 切片所需的集合

对于连续函数，集合$\{f > t\}$很简单。@fig:riem-slices展示了一个有四个波峰的函数对应的这些集合。

::: figure fig:riem-slices {fig=n6-riem-slices width=1.0}
一个在$[0, 2]$上的连续函数$g$，有四个波峰；集合$\{g > t\}$在$t = 0.3$、$0.5$和$0.7$时在轴上用粗线画出。它们是$3$、$4$和$2$个开区间的并，端点为空心，且在图像在每个端点处都穿过虚线$y = t$。
:::

::: proposition prop:riem-level-sets-open (连续函数的等值线)
设$f \colon \mathbb{R} \to \mathbb{R}$连续且$t \in \mathbb{R}$。则$\{f > t\}$是开集，并且是可数个互不相交的开区间的并集。
:::

::: proof
若$f(x) > t$，则由连续性，$f > t$在$x$附近成立，因此$\{f > t\}$是开集。$\mathbb{R}$的每一个开子集都是其连通分支（即互不相交的开区间）的并集（@exr:mtop-open-sets-of-r）。每个分支都包含一个有理数，且不同分支包含不同的有理数，因此共有可数个分支。
:::

对于一个连续的$f$，集合$\{f > t\}$显然有长度，等于其区间的长度之和（参见@exr:riem-lebesgue-sums-converge）。

极限会破坏这一点。如果$f_n$递增到$f$，那么$f(x) > t$当且仅当$f_n(x) > t$对某个$n$成立，所以
$$ \{ f > t \} = \bigcup_{n \ge 1} \{ f_n > t \} . $$ {#eq:riem-union-of-slices}
对于@sec:riem-limits的尖峰，$\{f_n > \frac12\} = \{r_1, \dots, r_n\}$是有限的，但$\{D > \frac12\} = \mathbb{Q} \cap [0, 1]$是稠密的且不包含任何区间，因此它不是有限个区间的并。为了对极限进行切片，我们需要为这样的集合定义一个长度，而@eq:riem-union-of-slices提示我们取集合$\{f_n > t\}$的长度的极限。下一节将这一思想转化为一系列要求。

::: check chk:riem-slicing
1. 计算本例的分段常数函数在水平$0, 2, 4$处的下勒贝格和与上勒贝格和。
2. 对于$[0, 1]$上的$f(x) = x$以及水平$0, \frac12, 1, \frac32$，求集合$E_k$、下勒贝格和以及@eq:riem-layer-cake的两边。
3. 对于连续函数$f$，$\{f \ge t\}$是开集吗？用$\{f < t\}$表示时，$\{f \ge t\}$是什么？
:::
