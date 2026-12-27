---
title: 例子与失败
---

本节将@thm:lind-lindeberg-feller应用于@sec:lind-arrays的数组。

## 循环、记录与加权符号

::: example ex:lind-cycles-clt (循环与记录)
在循环数组中，每一项$(I_k - 1/k)/s_n$的绝对值不超过$1/s_n$，且$s_n \to \infty$。由@prop:lind-lyapunov-implies的第4部分和@thm:lind-lindeberg-feller，
$$ \frac{K_n - H_n}{s_n} \Rightarrow Z . $$
由于$H_n - \log n \to 0.5772$且$s_n / \sqrt{\log n} \to 1$，@prop:clt-affine也给出$(K_n - \log n)/\sqrt{\log n} \Rightarrow Z$。记录数$R_n$有相同的分布，因此这证明了@ex:clt-records的结论。收敛较慢。Go 程序计算了@alg:lind-cycles的分布到精确距离$d_n = \sup_x \lvert \mathbb{P}(K_n \le x) - \Phi((x - H_n)/s_n) \rvert$：

| $n$ | $10$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ |
| --- | --- | --- | --- | --- | --- |
| $d_n$ | $0.18195$ | $0.13141$ | $0.10574$ | $0.08946$ | $0.08000$ |
| $d_n s_n$ | $0.2137$ | $0.2477$ | $0.2556$ | $0.2553$ | $0.2586$ |

乘积$d_n s_n$趋近于$0.26$，因此$d_n$如同$1/\sqrt{\log n}$般下降。大部分距离来自$K_n$的分布函数的跃迁，该分布函数是具有扩散范围$s_n$的晶格变量。
:::

::: example ex:lind-weighted-signs (加权符号)
设$S_n = \sum_{k \le n} a_k \varepsilon_k$，其中符号公平，且$s_n^2 = \sum_{k \le n} a_k^2 > 0$。每一项$a_k \varepsilon_k / s_n$的大小固定为$\lvert a_k \rvert / s_n$，所以
$$ L_n(\varepsilon) = \frac{1}{s_n^2} \sum_{k \le n, \ \lvert a_k \rvert > \varepsilon s_n} a_k^2 . $$
若$\max_{k \le n} \lvert a_k \rvert / s_n \to 0$，则当$n$充分大时$L_n(\varepsilon) = 0$，且有$S_n / s_n \Rightarrow Z$。这涵盖了对每个$b \ge -\frac12$的$a_k = k^b$：此时$s_n^2 \to \infty$，而$\max_k a_k^2$在$b \le 0$时为$1$，在$b > 0$时为$n^{2b}$，与$s_n^2$相比很小。若该比值不趋于$0$，则费勒条件不成立，定理不给出任何结论。对$a_k = 2^k$，@exr:lind-binary-signs表明$S_n / s_n$趋于$[-\sqrt{3}, \sqrt{3}]$上的均匀分布。
:::

## 一个重项

在重数组中，第$n$行有$n$个公平符号乘以$1/(2\sqrt{n})$，再加一个公平符号$\eta$乘以$\sqrt{3}/2$。和的第一部分$T_n = \sum_{k \le n} \varepsilon_k / (2\sqrt{n})$由@thm:chf-clt趋于$N(0, \frac14)$，它与$\eta$独立。因此$S_n = T_n + (\sqrt{3}/2) \eta$趋于混合分布
$$ \frac12 N\Big(-\frac{\sqrt3}{2}, \frac14\Big) + \frac12 N\Big(\frac{\sqrt3}{2}, \frac14\Big) , $$
其均值为$0$，方差为$\frac14 + \frac34 = 1$，但不服从正态分布。该Go程序在步长为$0.01$的网格上计算精确距离：

| $n$ | $10$ | $100$ | $1000$ |
| --- | --- | --- | --- |
| 从$\Phi$的距离 | $0.1200$ | $0.0921$ | $0.0830$ |
| 到混合分布的距离 | $0.0601$ | $0.0183$ | $0.0059$ |

在更细的网格上，混合分布与$\Phi$的距离为$0.0782$。分布函数很好地掩盖了差异，但密度没有：混合分布在$0$处的密度为$0.1780$，而正态分布为$0.3989$。@fig:lind-failure同时展示了这两者。

::: figure fig:lind-failure {fig=p3-lind-failure width=1.0 panels=2}
只有一个重项的数组。(a) $S_{1000}$的分布函数（细线）、混合极限（粗线）和$\Phi$（虚线）。前两者几乎重合。(b) 混合分布的密度，在$\pm\sqrt{3}/2$附近有两个峰，与标准正态密度（虚线）对比，以及$S_{1000}$的$10^5$个模拟值的直方图。
:::

对这个数组，对每个$\varepsilon < \sqrt{3}/2$有$L_n(\varepsilon) \ge \frac34$，因为重项总超过$\varepsilon$。费勒条件也不成立。现在把$\eta \sqrt{3}/2$换成独立的$N(0, \frac34)$变量$W$。林德伯格和仍满足$L_n(\varepsilon) \ge \frac34 \mathbb{P}(\lvert W \rvert > \varepsilon)$（对小的$\varepsilon$），它不趋于$0$。但$S_n = T_n + W$趋于$N(0, \frac14) * N(0, \frac34) = N(0, 1)$。所以中心极限定理可以在林德伯格条件不成立时成立，而@thm:lind-lindeberg-feller的第2部分需要费勒条件。

## 稀有大数值

::: example ex:lind-rare (稀有值带来的方差)
设 $Y_k = \pm k$以概率 $1/(2k^2)$出现，其余情况为 $Y_k = 0$，且相互独立。每个 $Y_k$的方差为 $1$，因此 $s_n = \sqrt{n}$，份额 $1/n$满足费勒条件。如 @sec:lind-condition所计算，$L_n(\varepsilon) = 1 - \lfloor \varepsilon \sqrt{n} \rfloor / n \to 1$，且林德伯格条件不成立。因此根据 @thm:lind-lindeberg-feller的第2部分，$S_n / \sqrt{n}$不趋于 $N(0, 1)$。

事实上，$S_n / \sqrt{n} \to 0$几乎必然成立。由于$\sum_k \mathbb{P}(Y_k \ne 0) = \sum_k 1/k^2 < \infty$，博雷尔-坎托利定理的第一条（@thm:borel-cantelli-first）说明，几乎必然只有有限多个$Y_k$不满足$0$。在该事件上，当$n$足够大时，$S_n$为常数，且$S_n / \sqrt{n} \to 0$。
:::

$S_n$的方差是$n$，但它出现在概率很小的事件上，因此$s_n$在这里并非合适的尺度。当方差为无穷大时，根本不存在$s_n$，而@sec:lind-stable表明帕累托变量的和需要尺度$n^{1/\alpha}$，并收敛到稳定分布，而非正态分布。

::: check chk:lind-examples
1. 对于$a_k = 1/\sqrt{k}$，判断$S_n / s_n \Rightarrow Z$。
2. 在重数组中，计算极限时的$\mathbb{P}(S_n > 0)$，并将其与$\frac12$进行比较。为何这种比较无法用于检测故障？
3. 在@ex:lind-rare中，计算$\mathbb{P}(Y_k = 0 \text{ for all } k \ge 2)$。
:::
