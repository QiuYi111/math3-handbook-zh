---
title: 插值与离散变换
---

本节将本章与C1卷中的三角插值进行比较。

## 有限群上的同一公式 {#sec:psum-c1-link link=C1}

将周期为$2\pi$的函数在$N$个等距点上采样，得到$N$个数，将A2（@def:cip-dft）中的离散傅里叶变换除以$\sqrt N$，这些数就变成$N$个系数$\tilde c_k$。C1用它们构造出三角插值函数$p$，它是频率最高约为$\frac N2$（@def:tgi-interpolant）的若干波之和。它经过所有采样点（@thm:tgi-interpolant）。因此，$p$对于周期函数，正如第7.6节的级数$Sf$对于直线上的函数。

若$f(x) = \sum_k c_k e^{ikx}$，且$\sum_k |c_k| < \infty$，则@thm:tgi-aliasing给出
$$ \tilde c_k = \sum_{m \in \mathbb{Z}} c_{k + mN}, \qquad \lVert f - p \rVert_\infty \le 2 \sum_{|k| \ge N/2} |c_k| . $$
这些是@eq:psum-folding和@eq:psum-aliasing-bound，其中积分被和所替代：样本将频率对$N$取模，误差最多为带外部分的两倍。

有一个公式涵盖这两种情形：对子群求和，等于对在该子群上取常值的那些波求和。在$\mathbb{R}$上，子群是$\mathbb{Z}$，而在$\mathbb{Z}$上取$1$的波$e^{2\pi i \xi x}$正是满足$\xi \in \mathbb{Z}$的那些波。对C1来说，群是圆周，子群是$N$个采样点组成的集合，波是$e^{imNx}$。上面的情形$k = 0$此时是$\frac1N \sum_{j=0}^{N-1} f(\frac{2\pi j}{N}) = \sum_m c_{mN}$。在有限群上，这个公式无需任何分析。设$M = ND$，设$a$是$\mathbb{Z}/M$上的函数，并设$\hat a(k) = \sum_{x} a(x) e^{-2\pi i k x/M}$。$D$的倍数构成一个含有$N$个元素的子群，并且
$$ \sum_{j=0}^{N-1} a(jD) = \frac1D \sum_{l=0}^{D-1} \hat a(lN) . $$ {#eq:psum-finite}
确实，在右边，$a(x)$的系数是$\frac1D \sum_l e^{-2\pi i l x/D}$，当$D$整除$x$时为$1$，否则为$0$。第九章一般讨论有限阿贝尔群上的傅里叶变换。

按定义计算，$N$个样本的离散变换需要$N^2$次乘法；当$N = 1024$时，这是$1048576$次。快速傅里叶变换需要$\frac N2 \log_2 N = 5120$（@thm:tgi-fft-count）。第9.6节从群的角度再次统计了运算次数。

::: check chk:psum-link-c1
1. 在混叠公式中取$N = 4$和$f(x) = \cos 5x$，代入。哪些$\tilde c_k$不是$0$，哪个波是$p$？
2. 检验$M = 4$、$N = D = 2$和$a = (1, 2, 3, 4)$是否满足@eq:psum-finite。
:::
