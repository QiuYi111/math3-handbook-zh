---
title: 计算方差的两种方法
---

四个数$10^8 + 4$、$10^8 + 7$、$10^8 + 13$和$10^8 + 16$的平均值为$m = 10^8 + 10$，偏差分别为$-6$、$-3$、$3$和$6$。因此它们的样本方差是$s^2 = (36 + 9 + 9 + 36)/3 = 30$。两个教科书公式可得到这个值：
$$ s^2 = \frac{1}{n - 1} \sum_{i = 1}^{n} (x_i - m)^2 = \frac{1}{n - 1} \Bigl( \sum_{i = 1}^{n} x_i^2 - n m^2 \Bigr) . $$ {#eq:bks-variance}
第一个公式需要两次遍历数据，一次用于$m$，一次用于计算偏差。第二个公式只需一次遍历，因为它可以同时累加$x_i$和$x_i^2$。在双精度下，两次遍历得到的结果是30。一次遍历得到$29.333\ldots$，当将数据平移至$10^9$后，得到$-170.67$，这是一个负方差。C1 在@sec:flp-cancellation中遇到这个例子，并归因于灾难性抵消：$\sum x_i^2$和$n m^2$在前15位数字上完全一致。

公式不变，但算法不同了。本章讨论的正是这一差异。它追问：算法会产生哪些误差？如何衡量这些误差？数据能在多大程度上解释这些误差？第二个公式的结果不是任何接近$x$的数据的方差，因为没有数据的方差是负的。如果一个结果恰好是给定数据附近某组数据的精确计算结果，就称它是“向后稳定”的。这一概念是数值线性代数的主要工具。在严格意义上，第一个公式不是向后稳定的，但对这些数据来说，它的相对误差很小[@chan1983]。

## 第三个算法

如果一个程序只能从数据流中看一遍数据，就不能用两次遍历。B. Welford 找到了一个单次遍历的更新方法，其相对误差约为$u$乘以下面的@eq:bks-variance-kappa（见@welford1962）。设$m_k$为$x_1, \dots, x_k$和$S_k = \sum_{i \le k} (x_i - m_k)^2$的平均值，于是$s^2 = S_n/(n - 1)$。

::: proposition prop:bks-welford (Welford的更新方法)
设 $m_1 = x_1$ 和 $S_1 = 0$。对于 $k = 2, \dots, n$，设 $d_k = x_k - m_{k - 1}$。则
$$ m_k = m_{k - 1} + \frac{d_k}{k} , \qquad S_k = S_{k - 1} + d_k (x_k - m_k) = S_{k - 1} + \frac{k - 1}{k} d_k^2 . $$ {#eq:bks-welford}
:::

::: proof
$m_k$的公式由$k m_k = (k - 1) m_{k - 1} + x_k$推出。接着$x_k - m_k = d_k - d_k/k = \frac{k - 1}{k} d_k$，这给出了$S_k$的第二种形式。对于任意数$a$和任意$k$个数，其平均值为$m_k$，有$\sum_{i \le k} (x_i - a)^2 = S_k + k (m_k - a)^2$，因为交叉项$2 (m_k - a) \sum_{i \le k} (x_i - m_k)$为0。取$a = m_{k - 1}$。左边是$S_{k - 1} + d_k^2$，因为前$k - 1$项的平均值为$m_{k - 1}$。所以$S_k = S_{k - 1} + d_k^2 - k (d_k/k)^2 = S_{k - 1} + \frac{k - 1}{k} d_k^2$。
:::

该更新使用偏差$d_k$，当数据接近其均值时，这些偏差很小。它不会产生大的数值$x_i^2$。三种算法包含在包`fpa`中，其测试`TestVariance`重现了上述数值：一次遍历得到30、$29.333\ldots$和$-170.67$，两次遍历得到30，Welford更新也得到30。

::: algorithm alg:bks-variance (Welford 的方差更新方法)
1. $m \leftarrow 0$, $S \leftarrow 0$
2. 对于$k = 1, \dots, n$
3. | $d \leftarrow x_k - m$
4. | $m \leftarrow m + d/k$
5. | $S \leftarrow S + d (x_k - m)$
6. 返回 $m$ 和 $s^2 = S/(n - 1)$
:::

```go file=examples/C3/fpa/fpa.go region=welford
m, s := 0.0, 0.0 // the mean and the sum of squared deviations so far
for k, xk := range x {
    d := xk - m
    m += d / float64(k+1)
    s += float64(d * (xk - m))
}
return m, s / float64(len(x)-1)
```

## 方差的条件

这个问题本身有多难？谭泰、高尔伯和莱夫奎用条件数来衡量它。
$$ \kappa = \frac{\lVert x \rVert_2}{\sqrt{S_n}} = \sqrt{1 + \frac{n m^2}{S_n}} , $$ {#eq:bks-variance-kappa}
[@chan1983]。由于$\partial S_n / \partial x_i = 2 (x_i - m)$，Cauchy-Schwarz 不等式表明：数据的相对变化为$\varepsilon$时，$S_n$的相对变化至多为$2 \kappa \varepsilon$（一阶近似）。当均值比离散程度大得多时，这个量就很大。对于上面四个数，$\kappa \approx 2 \cdot 10^7$。同几位作者还给三种算法的相对误差定了上界，上限的倍数因子随$n$增长：单次遍历约为$\kappa^2 u$，Welford 更新法为$\kappa u$，两次遍历为$u + \kappa^2 u^2$[@chan1983]。@fig:bks-variance对它们进行了比较。

::: figure fig:bks-variance {fig=c3-bks-variance width=0.95}
1000个形如$c + z_i$的数的计算方差的相对误差，其中$z_i$是固定的随机数，平移量$c$从1增大到$10^9$。条件数$\kappa$从约5增大到约$3.5 \cdot 10^9$。单次遍历沿着虚线$\kappa^2 u$变化，从$c = 10^7$起丢失全部有效数字。Welford 更新法始终靠近虚线$\kappa u$，两次遍历则停在$u$附近，直到$c = 10^7$。
:::

@fig:bks-variance展示了这些增长率。单次遍历的误差界是条件数所允许的误差界的平方。因此，单次遍历丢失的位数是后向误差小的算法的两倍。Welford 更新法丢失的位数与条件数所提示的一样多，不会更多。两次遍历丢失的位数更少，因为第一次遍历几乎以满精度算出了$m$，第二次则只需处理这些很小的偏差。

本章的其余部分会把这些说法讲得更精确。@sec:bks-model固定算术模型和硬件的格式。@sec:bks-products给出内积和矩阵乘积的误差界。@sec:bks-stability定义前向稳定性、后向稳定性和混合稳定性，@sec:bks-backward-error计算$Ax = b$的近似解的后向误差。最后两节讨论三角方程组和低精度。

::: check chk:bks-opening
1. 用手算对数字$4$、$7$、$13$和$16$应用 Welford 更新法，并检验$S_4 = 90$。
2. 对数字$10^8 + 4$、$10^8 + 7$、$10^8 + 13$和$10^8 + 16$计算@eq:bks-variance-kappa中的$\kappa$。
3. 为何将所有数据同时加上同一个数不会改变$s^2$，却会改变$\kappa$？
:::
