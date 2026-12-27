---
title: 本章小结
---

- Birkhoff 平均 $A_n \varphi(x)$ 是 $\varphi$ 在轨道前 $n$ 个点（@def:erg-birkhoff-average, @fig:erg-opening）上的平均值。将 $\varphi$ 替换为 $\varphi \circ f$，其变化至多为 $2\|\varphi\|/n$（@eq:erg-shift）。对于无理旋转，$e_k$ 的平均值被 $1/(n |\sin \pi k\alpha|)$（@eq:erg-rotation-sum）所限制。对于具有两个吸引不动点的映射，极限依赖于初始值（@fig:erg-two-integrals）。对于逻辑映射 $L$，平均值遵循密度 $1/(\pi\sqrt{x(1-x)})$（@fig:erg-histogram, @eq:erg-logistic-density）。补偿求和能保持长序列求和的精度（@alg:erg-average）。
- 不变积分是定义在$C(X)$上的正线性泛函，其在$1$处的值为$1$，且$f$不随@def:erg-invariant-integral而改变。周期轨道能产生它们（@prop:erg-periodic-integral），旋转的积分和二倍映射也能产生它们，此外，帐篷映射中$L$的密度也能产生它们（@prop:erg-logistic-density）。每个紧度量空间上的连续映射都具有这样的积分，它是平均值的极限（@thm:erg-krylov-bogolyubov）。
- 一个恰好具有一个不变积分的映射是唯一遍历的（@def:erg-uniquely-ergodic）。那么，每一个连续函数的平均值都一致收敛到它，反之亦然（@thm:erg-unique-uniform）。无理旋转通过三角多项式是唯一遍历的（@thm:erg-rotation）。该定理需要连续函数（@pit:erg-continuous）。
- 一个序列是等分布的，是指每个区间都得到相应比例的项（@def:erg-equidistributed，@fig:erg-rotation）。韦伊准则把这一点归结为指数和（@thm:erg-weyl），因此当$\alpha$是无理数时，$n\alpha$是等分布的。星差异度衡量有限项的误差（@eq:erg-discrepancy）。用排序可以算出它（@eq:erg-sorted，@alg:erg-discrepancy）；若有长度为$g$的间隙，它就至少为$g/2$。对于黄金分割数$\alpha$，$N D_N^*$始终小于$\frac12 \log N$；$n^2\alpha$和$\sqrt n$是等分布的，其差异度约为$1/\sqrt N$（@fig:erg-weyl）。
- $2^n$的前导数字服从本福特定律，因为$\log_{10} 2$是无理数（@def:erg-benford，@prop:erg-benford，@fig:erg-benford）。精确算术和对数给出的计数相同，直到$10^5$位（@alg:erg-benford）。旋转数为无理数的圆周同胚是唯一遍历的，即使它有游荡区间（@thm:erg-circle-homeo）。
- 一个点是复发的，当它位于其自身的$\omega$-极限集内（@def:erg-recurrent，@fig:erg-recurrence）。由Zorn引理可知存在极小集，且其中每一个轨道在其极小集中稠密（@def:erg-minimal-set，@prop:erg-minimal-exists）。因此，紧度量空间上的每一个映射都有一个复发点（@thm:erg-birkhoff-recurrence）。无理旋转是极小的，而有理旋转、移位映射以及具有旋转数$\frac13$的圆映射的极小集包含它们的周期轨（@prop:erg-minimal-rotation，@fig:erg-minimal）。Kac引理给出了马尔可夫链中平均返回时间$1/q_i$。
- 在测度论中，不变积分即为不变测度，Birkhoff 和 von Neumann 的遍历定理给出了平均值的几乎处处收敛与平均收敛。高斯映射保持密度 $1/((1 + x)\log 2)$，并给出连分数数字的频率（@fig:erg-gauss）。
