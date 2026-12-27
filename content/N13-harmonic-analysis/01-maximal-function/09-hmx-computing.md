---
title: 计算
---

数字表$a_0, \dots, a_{N-1}$（$a_j \ge 0$）表示阶梯函数$f$，在$[j, j + 1)$上取$a_j$，在$[0, N)$外取$0$。我们用精确公式计算$M_d f$和集合$\{M_+ f > \alpha\}$，耗时正比于$N$。

## 二进制最大函数

设$N = 2^m$。$[0, N)$中长度至少为$1$的二进区间构成一棵有$2N - 1$个节点的二叉树：根是$[0, N)$，叶是$N$个阶梯。定义要求在每个叶处取该叶及其上方$m$个节点的平均值的最大值。两个叶共享大部分节点。因此我们沿树上行一次算平均值，再下行一次算最大值。

::: algorithm alg:hmx-dyadic (表的二进极大函数)
1. 输入：数字$a_0, \dots, a_{N-1} \ge 0$，$N = 2^m$
2. 设$t_{N + j} = a_j$对于$j = 0, \dots, N - 1$
3. 对于$i = N - 1, \dots, 1$，设$t_i = \frac12 (t_{2i} + t_{2i+1})$
4. 对于$i = 2, \dots, 2N - 1$，设$t_i = \max(t_i, t_{\lfloor i/2 \rfloor})$
5. 返回$t_N, \dots, t_{2N-1}$，即$M_d f$在各阶梯上的值
:::

节点$i$有子节点$2i$和$2i + 1$，父节点$\lfloor i/2 \rfloor$。第3步后，$t_i$是节点$i$上的平均。第4步后，它是该节点及其上方所有节点的最大平均，因为父节点先于子节点。比$[0, N)$大的区间没有更大的平均，比$1$短的区间取其所在阶梯的平均，因此不改变结果。

```go file=examples/N13/maximal/maximal.go region=dyadic
n := len(a)
t := make([]float64, 2*n)
copy(t[n:], a)
for i := n - 1; i >= 1; i-- {
    t[i] = (t[2*i] + t[2*i+1]) / 2
}
for i := 2; i < 2*n; i++ {
    t[i] = math.Max(t[i], t[i/2])
}
return t[n:]
```

对表$0, 0, 1, 4, 0, 0, 3, 0$，每对的平均为$0, \frac52, 0, \frac32$，两半的平均为$\frac54$和$\frac34$，整个的平均为$1$。结果为$\frac54, \frac54, \frac52, 4, 1, 1, 3, \frac32$。在高度$2$，集合$\{M_d f > 2\}$是长度为$3$的$[2, 4) \cup [6, 7)$，其上的积分为$\int f = 8$。弱界给出$2 \cdot 3 \le 8$。

## 阴影中的集合

对于$\{M_+ f > \alpha\}$，我们使用@lem:hmx-rising-sun的函数$F(x) = \int_0^x f \, dy - \alpha x$。它在每一步上都是线性的，斜率为$a_j - \alpha$。我们从右向左进行，保留已通过部分的$F$的最大值$T$。若该步中某个更晚的点更高，或者满足$F(x) < T$，则$[j, j + 1)$上的一个点处于阴影中。

::: algorithm alg:hmx-rising-sun (表格的集合$\{M_+ f > \alpha\}$)
1. 输入：数字$a_0, \dots, a_{N-1} \ge 0$和$\alpha > 0$
2. 令$F_0 = 0$，并对$j = 0, \dots, N - 1$令$F_{j+1} = F_j + a_j - \alpha$，且令$T = F_N$
3. 对$j = N - 1, \dots, 0$：若$a_j > \alpha$或$F_j < T$，则令$s = 0$，否则令$s = \min\big( 1, \frac{F_j - T}{\alpha - a_j} \big)$。本步中集合的部分为$(j + s, j + 1)$，直到点$j$。然后将$T$替换为$\max(T, F_j)$
4. 在$0$左边的集合部分是$(-\frac{T}{\alpha}, 0)$
:::

在第3步中，斜率$a_j - \alpha \le 0$表示$F$从$F_j$起在阶梯上下降，并在长度$\frac{F_j - T}{\alpha - a_j}$之后低于$T$。当$F_j = T$或$a_j = \alpha$时，商取为$1$，因为此时$F$在阶梯上为常数。在$N$右侧，函数$F$下降，因此那里没有点处于阴影中。在$0$左侧，有$F(x) = -\alpha x$，它在$x > -\frac{T}{\alpha}$时低于$T$。

对于同一张表格和$\alpha = 2$，程序包中的函数`RisingSun`找出@fig:hmx-rising-sun的两个阴影。测试在随机表格上检查等式@eq:hmx-rising-sun，精确到$12$位数字。$M_-$的集合来自按逆序排列的表格。由@eq:hmx-uncentred-line，两个集合的并集是$\{\widetilde{M}f > \alpha\}$。

中心函数没有这样的等式关系，我们逐点计算其值。在$(x - r, x + r)$上的平均值，在$r$介于两个半径之间时，当$x - r$或$x + r$为整数时是单调的。因此，$Mf(x)$是至多$N + 2$个平均值中的最大值。@exr:hmx-compute利用了这一点。

::: check chk:hmx-computing
1. 对表格$2, 0, 0, 6$应用@alg:hmx-dyadic。
2. 对表格$3$应用@alg:hmx-rising-sun，其中$N = 1$且$\alpha = 1$。检查等式。
3. 对于$N = 2^m$，@alg:hmx-dyadic需要多少次加法和比较？
:::
