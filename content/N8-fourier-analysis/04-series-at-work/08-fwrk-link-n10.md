---
title: 链接：N10中的魏尔定理
---

本节将第4.4节与N10的遍历性证明进行比较。此后的内容并不依赖于此。

## 等分布与旋转 {#sec:fwrk-n10-link link=N10}

当序列$[0, 1)$中的每一项所占比例恰等于区间长度时，N10 称该序列为等分布（@def:erg-equidistributed）。这就是把@def:fwrk-uniform-distribution的模$1$均匀分布应用于小数部分。N10 用同样的三个条件陈述韦伊准则（@thm:erg-weyl）。其中（1）推出（2）、（2）推出（3）的证明与@thm:fwrk-weyl-criterion相同。由（3）推出（2）这一步用到三角多项式的稠密性，N10 中用 Stone-Weierstrass 定理，这里用费耶尔定理。

对于倍数 $n\alpha$，N10 以同样的方式（@eq:erg-rotation-sum）界定了几何和 @eq:fwrk-geometric。它还将 $n\alpha$ 视为 $0$ 在模 $1$ 下经 $R_\alpha(x) = x + \alpha$ 旋转的轨道，当 $\alpha$ 为无理数时，该轨道仅有唯一的不变积分（@thm:erg-rotation）。这种唯一的遍历性还意味着：对于每个周期为 $1$ 的连续函数 $\varphi$，平均值 $\frac1N \sum_{n} \varphi(x + n\alpha)$ 在起点 $x$ 上一致收敛于 $\int_0^1 \varphi$。

N10 也通过星差异度 $D_N^*$（@alg:erg-discrepancy）来衡量计数值趋近于极限的速度。对于 $n\sqrt2$、$n = 1, \dots, 1000$，其为 $0.0016944$。条件（3）中所涉及的求和项控制了这一特性。Erdős 和 Turán 的不等式以这些求和项在 $1 \le k \le K$上的加权和加上一个阶为 $1/K$的项来界定 $D_N^*$[@kuipers1974，第2章]。因此，几何级数 @eq:fwrk-geometric给出了速率，该速率取决于 $\alpha$被分数逼近的程度。
