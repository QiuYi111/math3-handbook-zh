---
title: 影子追踪
---

计算机在每一步产生约$10^{-16}$的误差，因此在@fig:chao-sensitive时，$L$的计算轨道在大约$53$步之后就已经与起点对应的真实轨道毫无关系。像@fig:chao-henon-zoom这样的图来自数以百万计的步骤。它们为什么能显示真实的信息？答案是：计算轨道始终接近某条真实轨道，只是那条真实轨道的起点不同。

::: definition def:chao-pseudo-orbit (伪轨道与影子)
设$f$是度量空间上的映射，且$\delta > 0$。有限或无限序列$(y_k)$称为$\delta$-**伪轨道**，若对所有$k$都有$d(f(y_k), y_{k+1}) \le \delta$。若对所有$k$都有$d(f^k(x), y_k) \le \varepsilon$，则称点$x$为其$\varepsilon$-影子。若对每个$\varepsilon > 0$，存在$\delta > 0$，使得每条$\delta$-伪轨道都被某个点$\varepsilon$-影子，则称映射$f$具有**影子性质**。
:::

对于猫映射，这条影子轨道可以明确写出。设$\lambda = \frac{3 + \sqrt5}{2}$，并设$e_u$和$e_s$是@eq:sst-cat-matrix的对称矩阵$A$分别对应于特征值$\lambda$和$\lambda^{-1}$的单位特征向量。它们互相正交。

::: theorem thm:chao-shadowing (猫映射的影子性质)
设$f_A$为$T^2$上的猫映射，距离为@prop:sst-expansive，并设$\delta > 0$。每条$\delta$-伪轨道$(y_k)_{0 \le k \le N}$都被某个点$\sqrt3\,\delta$-影子。对由全体$k \in \mathbb{Z}$索引的伪轨道，结论同样成立；并且若$\sqrt3\,\delta \le \frac18$，则影子点是唯一的。
:::

::: proof
选取$\tilde y_0 \in \mathbb{R}^2$作为$y_0$的一个提升，然后依次以$\tilde y_{k+1} = A \tilde y_k + e_k$提升$\tilde y_{k+1}$，其中$|e_k| = d(f_A(y_k), y_{k+1}) \le \delta$成立。对于由$\mathbb{Z}$索引的伪轨道，同样方式从$\tilde y_0$开始逆向选取提升。对于有限情况，令$e_k = 0$在$k < 0$和$k \ge N$处成立，并将序列扩展为$\tilde y_{k+1} = A \tilde y_k$。我们寻找一个真实轨道$\tilde x_k = \tilde y_k + u_k$，满足$\tilde x_{k+1} = A \tilde x_k$，即
$$ u_{k+1} = A u_k - e_k . $$ {#eq:chao-shadow-u}
写出$u_k = u_k^u e_u + u_k^s e_s$，同样地写出$e_k$。然后@eq:chao-shadow-u分解为$u^u_{k+1} = \lambda u^u_k - e^u_k$和$u^s_{k+1} = \lambda^{-1} u^s_k - e^s_k$。不稳定部分从后期误差反向求解，稳定部分从早期误差正向求解：
$$ u^u_k = \sum_{j \ge 0} \lambda^{-(j+1)} e^u_{k+j} , \qquad u^s_k = -\sum_{j \ge 1} \lambda^{-(j-1)} e^s_{k-j} . $$ {#eq:chao-shadow-series}
两个级数都收敛，将它们代入可验证@eq:chao-shadow-u。由于$|e^u_k|, |e^s_k| \le \delta$，
$$ |u^u_k| \le \frac{\delta}{\lambda - 1} , \qquad |u^s_k| \le \frac{\lambda \delta}{\lambda - 1} , \qquad |u_k| \le \frac{\sqrt{1 + \lambda^2}}{\lambda - 1} \, \delta = \sqrt3 \, \delta , $$
因为$\lambda - 1 = \frac{1 + \sqrt5}{2}$和$1 + \lambda^2 = 3\lambda = 3 (\lambda - 1)^2$。点$x = \tilde x_0 + \mathbb{Z}^2$满足$f_A^k(x) = \tilde x_k + \mathbb{Z}^2$，所以$d(f_A^k(x), y_k) \le |u_k| \le \sqrt3\,\delta$。

如果$x$和$x'$都能影子同一由$\mathbb{Z}$索引的伪轨道，那么对所有$k \in \mathbb{Z}$都有$d(f_A^k(x), f_A^k(x')) \le 2\sqrt3\,\delta \le \frac14$。因此由@prop:sst-expansive得$x = x'$。
:::

级数@eq:chao-shadow-series给出了方程@eq:chao-shadow-u的唯一有界解。一般地，可以把该解看作有界序列空间上的压缩映射的不动点，这就是该证明能推广到其他映射的方式。@fig:chao-shadowing展示了一条带较大误差的伪轨道及其影子。

::: figure fig:chao-shadowing {fig=n10-chao-shadowing panels=2 width=1.0}
(a) 猫映射的一条$0.03$-伪轨道$y_0, \ldots, y_8$，从$(0.12, 0.31)$出发，误差随机选取（空心点），以及从@eq:chao-shadow-series出发、影子该伪轨道的真实轨道$x_k$（实心点），每对点相连。 (b) 距离$|x_k - y_k|$，上限为@thm:chao-shadowing给出的界$\sqrt3\,\delta$（虚线）和$\delta$（点线）。
:::

因此，猫映射的计算轨道即使有舍入误差$\delta = 10^{-16}$，对任意步数来说，都与某条真实轨道相距不超过$2 \cdot 10^{-16}$。Bowen 证明了每个双曲集都满足影子引理；双曲集即第九章中那些映射在两个互补方向上均匀拉伸和收缩的集合[@bowen1975]。此时常数$\sqrt3$变为一个依赖拉伸和收缩速率的常数。

::: pitfall pit:chao-shadow-typical
影子性质说明计算轨道靠近真实轨道，但并不说明该真实轨道是典型的。计算机只有有限多个数，所以每条计算轨道最终都是周期的；在网格$2^{-k}$上，猫映射只是置换这些点。洛伦兹吸引子和亨诺吸引子不是双曲集，对它们来说，影子性质即使在有限长度的轨道段上也只会在计算机辅助下得到证明。
:::

::: check chk:chao-shadowing
1. 验证级数 @eq:chao-shadow-series 是否满足 $u^u_{k+1} = \lambda u^u_k - e^u_k$ 和 $u^s_{k+1} = \lambda^{-1} u^s_k - e^s_k$。
2. 猫映射的一条$\delta$-伪轨道满足：对所有$k$都有$e_k = \delta e_u$。求影子轨道以及$|u_k|$。
3. 证明为何要逆时间方向处理不稳定部分？
:::
