---
title: 测试题答案
---

## 准备好了吗？

这些是本书开头@sec:p6-are-you-ready的答案。每个答案后的括号注明了先前卷册中讲授该技能的章节。如果某道题答错了，请阅读对应章节，然后重做这道题。

1. $\mathbb{E}[X \mid X + Y] = \frac{X + Y}{2}$。误差$X - \frac{X + Y}{2} = \frac{X - Y}{2}$的均方为$\frac12$。二元组$(X - Y, X + Y)$是高斯向量，协方差为 0，所以$X - Y$与$X + Y$独立，向$X + Y$的函数所作的投影就是向它们的线性张成所作的投影。（P3，第9.2节和第9.7节。）
2. 设$S$为该随机游走，$\tau$为停时。由于$S_n$是鞅且$\lvert S_{n \wedge \tau} \rvert \le 5$，可选停止定理给出$5p - 3(1 - p) = 0$，所以$p = \frac38$。由于$S_n^2 - n$是鞅，$\mathbb{E}[\tau] = \mathbb{E}[S_\tau^2] = 25 \cdot \frac38 + 9 \cdot \frac58 = 15$。（P3，第10.2节和第10.5节。）
3. $\mathbb{E}[\xi_{n+1}] = 1$，且$\xi_{n+1}$与$\xi_1, \ldots, \xi_n$独立，所以$\mathbb{E}[M_{n+1} \mid \mathcal{F}_n] = M_n$。几乎必然地，某个$\xi_k$为 0，此后对所有更晚的$n$，都有$M_n = 0$，所以$M_n \to 0$。由于对所有$n$都有$\mathbb{E}[M_n] = 1$，但极限的均值为 0，所以收敛不是在$L^1$中，且该鞅不是一致可积的。（P3，第11.3节和第11.4节。）
4. $\operatorname{Var}(B_1 + B_2) = 1 + 2 + 2 \cdot 1 = 5$。把$B_2 = B_1 + (B_2 - B_1)$写成独立的、方差为 1 的增量之和：$\mathbb{E}[B_2^2 \mid \mathcal{F}_1] = B_1^2 + 1$。同样的计算表明$B_t^2 - t$是鞅，所以$c = 1$。（P3，第13.2节和第13.6节。）
5. $\operatorname{Var}(X_t) = t(1 - t)$，且当$s \le t$时$\operatorname{Cov}(X_s, X_t) = s - st - st + st = s(1 - t)$。它是$[0, 1]$上从 0 到 0 的布朗桥。（P4，第9.5节。）
6. $\mathbb{E}\big[(B_t - B_s)^4\big] = 3(t - s)^2$。以指数$4$和$1 + 1$应用该定理，得到一个修正，它对任何小于$\frac14$的阶都是赫尔德连续的。$2m$阶矩为$c_m (t - s)^m$，这给出任何小于$\frac{m - 1}{2m}$的阶，从而给出任何小于$\frac12$的阶。（P4，第10.3节。）
7. $n$个平方式相互独立，均值为$\frac1n$，方差为$\frac{2}{n^2}$，所以$\mathbb{E}[Q_n] = 1$和$\operatorname{Var}(Q_n) = \frac2n$。由切比雪夫不等式，$\mathbb{P}(\lvert Q_{2^j} - 1 \rvert > \varepsilon) \le \frac{2}{2^j \varepsilon^2}$，它对$j$的和是有限的。博雷尔-坎泰利引理给出几乎必然极限。（P4，第11.8节。）
8. $\mathbb{P}(B_\tau = 2) = \frac13$由鞅$B_t$得出，$\mathbb{E}[\tau] = 1 \cdot 2 = 2$由鞅$B_t^2 - t$得出。连续鞅的可选停止定理适用于$\tau \wedge n$，再由有界收敛定理和单调收敛定理得到$n \to \infty$。（P4，第12.4节）
9. $\mathbb{P}\big(\max_{0 \le s \le 1} B_s \ge 1\big) = 2\,\mathbb{P}(B_1 \ge 1) = 2\big(1 - \Phi(1)\big) \approx 0.3173$。（P4，第12.6节。）
10. 函数$h(y) = 1/\lvert y \rvert$在$\mathbb{R}^3$中除 0 点外是调和的。在半径为 1 与$R$之间的壳层上，由 Dynkin 公式和$R \to \infty$得到概率$\frac{1}{\lvert x \rvert} = \frac12$。当$f(y) = \lvert y \rvert^2$时$\frac12 \Delta f = 3$，半径为 3 的球面的平均退出时间为$\frac{9 - 4}{3} = \frac53$。（P4，第12.7节）
11. 投影是$t - \frac16$，因为$t^2 - t + \frac16$同时与$1$和$t$正交。它的范数平方为$\frac{1}{180}$。（N7，第2.3节）
12. $g = \mathbf{1}_{[0, 1/2]}$，且$\varphi$的范数是$\lVert g \rVert = \frac{1}{\sqrt{2}}$。这就是里斯-弗雷歇定理。（N7，第2.4节）
13. $\langle 1, e_k \rangle = \frac{\sqrt{2}\,(1 - \cos k\pi)}{k\pi}$，当$k$为奇数时这是$\frac{2\sqrt{2}}{k\pi}$，当$k$为偶数时这是 0。帕塞瓦尔恒等式给出$1 = \sum_{k \text{ odd}} \frac{8}{k^2\pi^2}$，所以$\sum_{k \text{ odd}} \frac{1}{k^2} = \frac{\pi^2}{8}$。（N7，第2.5节和第2.6节）
14. 这个积分等于 $e^{\theta^2/2}$，即标准正态分布的矩母函数。当 $\lvert \theta \rvert \le a$ 时，被积函数对参数的导数是 $x e^{\theta x}\varphi(x)$。它的绝对值不超过 $\lvert x \rvert e^{a\lvert x \rvert}\varphi(x)$，而后者可积。因此可以用含参积分求导定理，得到 $\int x e^{\theta x}\varphi(x)\,dx = \theta e^{\theta^2/2}$。这个定理的依据是控制收敛定理。（见 N6 第 6.4 和 6.5 节。）
15. 一个子列几乎必然收敛到$f$，但整个序列不一定。由$[\frac{j}{2^k}, \frac{j+1}{2^k}]$的指示函数组成的打字机序列，当$k = 0, 1, \ldots$且$j = 0, \ldots, 2^k - 1$时，其$L^2$范数为$2^{-k/2} \to 0$，且每个$t$都落在无穷多个区间内，也落在无穷多个区间外。（N6，第8.5节）
