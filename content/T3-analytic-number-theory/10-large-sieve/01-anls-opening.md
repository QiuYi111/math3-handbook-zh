---
title: 同时许多求和
---

设$M$为整数，$N \ge 1$，并设对$M < n \le M + N$有复数$a_n$。在本章中
$$ S(\alpha) = \sum_{n = M + 1}^{M + N} a_n \, e(n\alpha) . $$ {#eq:anls-sum}
函数$S$的周期为1，因此$\alpha$是长度为1的圆上的一个点。

## 一个点，所有点，一些点

对于一个点，柯西-施瓦茨不等式（@thm:cauchy-schwarz）给出
$$ |S(\alpha)|^2 \le N \sum_n |a_n|^2 , $$ {#eq:anls-trivial}
当$a_n = e(-n\alpha)$时取等号。对于所有点的平均值，我们展开乘积。函数$e((n - m)\alpha)$在$[0, 1]$上的积分在$n = m$时为1，否则为0，所以
$$ \int_0^1 |S(\alpha)|^2 \, d\alpha = \sum_n |a_n|^2 . $$ {#eq:anls-parseval}
均值比最大值小一个因子$N$。现在取$R$个点$\alpha_1, \dots, \alpha_R$。我们寻找最小的数$\Delta$，使得
$$ \sum_{r = 1}^R |S(\alpha_r)|^2 \le \Delta \sum_{n = M + 1}^{M + N} |a_n|^2 \quad\text{for all } a_n . $$ {#eq:anls-ls}
这种形式的不等式称为**大筛不等式**。平凡界为 $\Delta \le RN$。

::: example
取$N = 4$，再取点$0$和$\frac12$。令$u = a_2 + a_4$和$v = a_1 + a_3$。则$S(0) = u + v$和$S(\frac12) = u - v$，并且
$$ |S(0)|^2 + |S(\tfrac12)|^2 = 2|u|^2 + 2|v|^2 \le 4 \sum_n |a_n|^2 . $$
最佳常数是4，平凡界是8。
:::

## 一百项和32个点

接下来的表格列出@fig:anls-opening的32个分数和五个序列的$N = 100$。最后一列是$\sum_r |S(\alpha_r)|^2$除以$\sum_n |a_n|^2$的商。

| $a_n$的系数 $1 \le n \le 100$ | $\sum_n \lvert a_n \rvert^2$ | 商 |
| --- | --- | --- |
| $a_n = 1$ | 100 | 100.40 |
| $a_n = \Lambda(n)$ | 321.49 | 82.68 |
| 当$n$为质数时$a_n = 1$，否则为0 | 25 | 78.32 |
| 当$n$为平方数时$a_n = 1$，否则为0 | 10 | 62.00 |
| 随机符号 $a_n = \pm 1$ | 100 | 33.92 |

商的平凡上界是 $32 \cdot 100 = 3200$。这些点的最佳常数是 137.05（第10.9节），第10.3节的定理给出的是 189。

下面说明为什么会有这个大小的界。含$N$项的和，在$\alpha$变动远小于$\frac1N$时变化很小。所以，在$\alpha_r$处取较大值时，$|S|^2$在以$\alpha_r$为中心、长度约为$\frac1N$的区间上也较大。如果这些区间互不相交，那么由@eq:anls-parseval可得关于$N$的$\Delta$的估计。如果各点之间的距离为$\delta < \frac1N$，那么只有长度不超过$\delta$的区间才互不相交，由此可得关于$\frac1\delta$的$\Delta$的估计。结论是：$\Delta = N + \frac1\delta$总是足够。

## 为何称其为筛子？

设$\mathcal Z$是区间$(M, M + N]$内的整数集合，并对$n \in \mathcal Z$令$a_n = 1$，否则令$a_n = 0$。则$S(0)$和$\sum |a_n|^2$都等于元素个数$Z$。若$\mathcal Z$中所有元素都是奇数，则$S(\frac12) = -Z$。同样，若集合漏掉模$p$的某个剩余类，则对某个与$p$互素的$a$，有$|S(\frac ap)| \ge \frac{Z}{p - 1}$。若许多素数都起作用，则@eq:anls-ls表明$Z^2$乘以某个大数至多为$\Delta Z$。所以$Z$很小。

林尼克于1941年发现了这一结果[@linnik1941]。他的筛法是*大筛*，因为它能筛掉每个素数模下的许多剩余类，例如其中一半。

::: check chk:anls-opening
1. 设 $N = 2$，取点 $0$ 和 $\frac12$。求最佳常数 $\Delta$。
2. 取$N$个点$\frac rN$，其中$1 \le r \le N$。证明$\sum_r |S(\frac rN)|^2 = N \sum_n |a_n|^2$。
:::
