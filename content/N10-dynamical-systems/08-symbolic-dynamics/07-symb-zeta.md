---
title: zeta 函数
---

具有 $f^n(x) = x$ 的点的 $N_n$ 构成一个序列，每个 $n$ 对应一个数值。Artin 和 Mazur 将这个序列打包成一个幂级数，就像黎曼ζ函数将素数打包一样。对于有限型子移位，该级数是某个多项式的倒数，因此有限多个数值决定了所有计数。

## 映射的齐特函数

::: definition def:symb-zeta (zeta 函数)
设$f$是一个映射，其有限个不动点为$x$，对每个$n \ge 1$有$f^n(x) = x$，这些不动点的个数记为$N_n$。映射$f$的**阿廷-马祖兹ζ函数**是幂级数
$$ \zeta_f(t) = \exp \Big( \sum_{n = 1}^{\infty} \frac{N_n}{n}\, t^n \Big) . $$ {#eq:symb-zeta}
:::

该级数是关于$t$的形式幂级数，在$0$附近当$N_n$以至多指数速度增长时收敛。对于在$N$个符号上的全移，$N_n = N^n$由@thm:symb-shift得出，且
$$ \zeta(t) = \exp \Big( \sum_{n \ge 1} \frac{(Nt)^n}{n} \Big) = \exp\big( -\log(1 - Nt) \big) = \frac{1}{1 - Nt} \qquad \Big( |t| < \frac1N \Big) . $$
用轨道代替点进行相同的计算会得到一个乘积。设 $O_d$ 为周期为 $d$ 的周期轨道的个数。由 @lem:orb-prime-period 知，一个具有 $f^n(x) = x$ 的点其基本周期 $d$ 整除 $n$，因此 $N_n = \sum_{d \mid n} d\, O_d$，即 @eq:orb-divisor-sum 由轨道计数得出。
$$ \sum_{n \ge 1} \frac{N_n}{n} t^n = \sum_{d \ge 1} O_d \sum_{k \ge 1} \frac{d\, t^{dk}}{dk} = - \sum_{d \ge 1} O_d \log(1 - t^d) , $$
于是
$$ \zeta_f(t) = \prod_{\gamma} \frac{1}{1 - t^{|\gamma|}} , $$ {#eq:symb-euler}
对$f$的周期轨道$\gamma$求乘积，其中$|\gamma|$是$\gamma$的点数。这类似于黎曼zeta函数的欧拉乘积（按素数求积），只是把素数换成周期轨道。

## 有限型移位空间

::: theorem thm:symb-zeta (鲍文与兰兰)
设$A$是一个由$0$和$1$构成的矩阵，其最大特征值为$\lambda$。$\Sigma_A$的移位算子的ζ函数是
$$ \zeta(t) = \frac{1}{\det(I - tA)} $$ {#eq:symb-zeta-det}
对于$|t| < 1/\lambda$，且作为形式幂级数。特别是，它是次数至多为$N$的多项式的逆。
:::

::: proof
设$\lambda_1, \ldots, \lambda_N$为$A$的复特征值及其重数。则$\operatorname{tr} A^n = \sum_k \lambda_k^n$，因为$A^n$的特征值是$\lambda_k^n$，以及$\det(I - tA) = \prod_k (1 - \lambda_k t)$。由@thm:symb-trace，对$|t| < 1/\lambda$，
$$ \sum_{n \ge 1} \frac{\operatorname{tr} A^n}{n} t^n = \sum_{k = 1}^{N} \sum_{n \ge 1} \frac{(\lambda_k t)^n}{n} = - \sum_{k = 1}^{N} \log(1 - \lambda_k t) , $$
使用主支的对数，因为 $|\lambda_k t| < 1$。取指数得到 $\prod_k (1 - \lambda_k t)^{-1} = 1/\det(I - tA)$。两个在关于 $0$ 的圆盘上一致的幂级数具有相同的系数，因此该恒等式也适用于形式级数。
:::

对于黄金均移，$\det(I - tA) = 1 - t - t^2$，和
$$ \zeta(t) = \frac{1}{1 - t - t^2} = 1 + t + 2t^2 + 3t^3 + 5t^4 + 8t^5 + \cdots , $$
以斐波那契数列为系数。由@eq:symb-euler可知，这些系数也计数了将$n$表示为周期轨道长度之和的方法，允许重复。黄金均移位有一个长度为$1$的轨道，一个长度为$2$的轨道，一个长度为$3$的轨道，且$3 = 1 + 1 + 1 = 1 + 2 = 3$有三种方式。对于矩阵$B$的@eq:symb-matrix-b，$\det(I - tB) = 1 - t - t^3$，以及$1/(1 - t - t^3)$的系数是$1, 1, 1, 2, 3, 4, 6, 9, \ldots$。@fig:symb-zeta将计数与迹进行比较。

::: figure fig:symb-zeta {fig=n10-symb-zeta panels=1 width=0.8}
$N_n$是@eq:symb-matrix-b的矩阵$B$的移位中满足$\sigma^n(s) = s$的点的个数，其中$n = 1, \ldots, 12$。柱形表示$\operatorname{tr} B^n = 1, 1, 4, 5, 6, 10, 15, 21, 31, 46, 67, 98$，空心点表示对全部$3^n$个词进行搜索得到的计数。它们在精确算术下满足$N_n = N_{n-1} + N_{n-3}$，且精确到$t^{12}$时$\exp(\sum N_n t^n/n) = 1/(1 - t - t^3)$成立。虚线是$\lambda^n$，其中$\lambda = 1.4656$。
:::

该定理利用$\det(I - tA)$的$N$个系数，通过对数导数给出数$N_n$：$\sum_{n \ge 1} N_n t^{n-1} = -\frac{d}{dt} \log \det(I - tA)$。包`shift`中的函数`Zeta`反着来：它用牛顿恒等式由前$N$个迹求出$\det(I - tA)$的系数，再把多项式作为幂级数求逆。

对于马尔可夫划分，子移位的齐次函数与映射的齐次函数在编码不是一一对应的小集合上有所不同。对于具有划分@eq:symb-tent-matrix、$\det(I - tM) = (1 - 2t)(1 + t)$的帐篷图，而帐篷图本身具有$N_n = 2^n$和$\zeta_T(t) = 1/(1 - 2t)$。因子$1/(1 + t)$是固定点$\frac23$的贡献，该固定点由长度为$2$的轨道$\{ \overline{23}, \overline{32} \}$编码，代替了长度为$1$的轨道。根据@eq:symb-euler，它将$1/(1 - t)$替换为$1/(1 - t^2)$，并替换$(1 - t)/(1 - t^2) = 1/(1 + t)$。

::: check chk:symb-zeta
1. 求移位算子$\Sigma_A$在$A = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$上的齐特函数，根据定义及@eq:symb-zeta-det。
2. 一张地图有 $\zeta_f(t) = 1/(1 - 3t)$。它有多少个周期为 $2$的素周期点？
3. 求$1/(1 - t - t^3)$的前三个系数，以及@eq:symb-euler所使用的$B$的移位轨道。
:::
