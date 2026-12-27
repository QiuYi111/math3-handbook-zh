---
title: 练习
---

::: exercise exr:sprs-two-entries {level=1}
求$x = (5, -1, 0, 3, 2)$含两个非零元素的最佳逼近及其误差。将该误差与@thm:sprs-stechkin的界比较。
:::

::: exercise exr:sprs-soft {level=1}
在水平$1$处对$c = (3, -0.5, -2, 1.2)$做软阈值。结果使$\frac12 \lVert u - c \rVert^2 + \lVert u \rVert_1$从$u = c$降到多少？
:::

::: exercise exr:sprs-three-vectors {level=1}
平面内三个单位向量，两两成$120$度角。求它们的互相干性和稀疏度。将相干性与@eq:sprs-welch比较，将稀疏度与@thm:sprs-uniqueness的第3部分比较。
:::

::: exercise exr:sprs-equality {level=2}
设$x$有$2k$个等于$a > 0$的条目，其余条目都是$0$。证明对这个$k$，@eq:sprs-stechkin取等号。对哪些其他$x$也取等号？
:::

::: exercise exr:sprs-vandermonde {level=2}
设$t_1, \dots, t_N$是互不相同的实数，且$N > 3$，令$A$是以$(1, t_j, t_j^2)$为列的矩阵。求$\operatorname{spark}(A)$。推广到每列有$m$个元素的情形。
:::

::: exercise exr:sprs-sum {level=2}
完成@thm:sprs-uncertainty的证明：由$pq \ge \frac1{\mu^2}$推出$p + q \ge \frac2\mu$。两个不等式何时同时取等号？
:::

::: exercise exr:sprs-two-steps {level=2}
设$A$的列为$(1,0,0)$、$(0,1,0)$、$(0,0,1)$和$\frac13(2,1,2)$，且设$y = (2, 1, 4)$。手工进行两步正交匹配追踪。残差是什么？
:::

::: exercise exr:sprs-lp {level=2}
将@eq:sprs-lp写成@def:lpsx-standard-form的标准形式。证明对每个解$(u, v)$，$x = u - v$都是基追踪的解，并且每个基追踪的解都来自一个这样的解。为什么存在至多有$m$个非零元素的解？
:::

::: exercise exr:sprs-risk-limit {level=2}
设$R(\theta) = \mathbb{E}(S_\lambda(\theta + w) - \theta)^2$，其中$w$是标准正态变量。证明当$\theta \to \infty$时$R(\theta) \to 1 + \lambda^2$成立。这说明关于界@eq:sprs-risk-large的什么结论？
:::

::: exercise exr:sprs-symmetry {level=2}
设$(D, X)$是@eq:sprs-learning的解，$D$的任意两列不相等也不互为相反数，且元素都是实数。证明至少存在$2^N N!$个解。当$N = 8$时，有多少个解？
:::

::: exercise exr:sprs-welch {level=3}
按@prop:sprs-welch中给出的思路证明它。证明等号成立当且仅当所有乘积$|\langle a_i, a_j \rangle|$（$i \ne j$）都相等，且$AA^* = \frac Nm I$成立。
:::

::: exercise exr:sprs-largest-noise {level=3}
设$w$是标准正态变量，且$t > 0$。通过将密度与$\frac st$乘以$s \ge t$的密度作比较，证明$\mathbb{P}(w > t) \le \frac{1}{t\sqrt{2\pi}} e^{-t^2/2}$。然后证明@prop:sprs-largest-noise。
:::

::: exercise exr:sprs-certificate {level=3}
证明@prop:sprs-dual-certificate。然后举例：对某个$j \notin S$，$|\langle a_j, \nu \rangle| = 1$成立，而基追踪有多个解。
:::

::: exercise exr:sprs-greedy-fails {level=3}
设$a_1 = (1, 0, 0)$、$a_2 = (0, 1, 0)$、$a_3 = \frac13(2, 2, 1)$、$a_4 = \frac13(1, -2, -2)$且$y = a_1 + a_2$。

1. 进行正交匹配追踪，直到残差为$0$。它返回哪个表示？
2. 求$x = (1, 1, 0, 0)$的一个对偶证书，并得出基追踪返回$x$的结论。
:::

::: exercise exr:sprs-exact-recovery {level=4 source=tropp2004}
设$A_S$的列线性无关，设$A_S^+ = (A_S^* A_S)^{-1} A_S^*$，并假设
$$ \max_{j \notin S} \lVert A_S^+ a_j \rVert_1 < 1 . $$

1. 证明正交匹配追踪在$|S|$步内找到满足支撑为$S$的每个$x$。
2. 证明这样的$x$是基追踪的唯一解。
3. 证明对每个满足$|S| < \frac12 (1 + \frac1\mu)$的$S$，该条件都成立。
:::

::: exercise exr:sprs-donoho-elad {level=4 source=donohoelad2003}
相干性只看最大的内积。对于内积为$g_{ij} = \langle a_i, a_j \rangle$的字典，设$M(k)$是$k$个数$|g_{ij}|$的最大和，其中固定一个$i$，而$j \ne i$各不相同。

1. 假设$M(k) + M(k-1) < 1$。证明每个满足$\lVert x \rVert_0 \le k$的$x$都是$y = Ax$的基追踪的唯一解。
2. 推导出@thm:sprs-basis-pursuit。
3. Donoho和Elad要求一行中各$k$个大小的和小于$\frac12$。证明这蕴含第1部分的条件。
:::

::: exercise exr:sprs-compute {level=2 compute=true}
对$k = 1, \dots, 30$重复@fig:sprs-recovery的实验。输出正交匹配追踪和基追踪恢复的比例。对哪些$k$，每个比例会降到二分之一以下？然后取大小为$1, \frac45, (\frac45)^2, \dots$的元素，进行比较。
:::

::: exercise exr:sprs-lean {level=2 lean=true}
在Lean中证明：对实数有$\big( \sum_{i=1}^n x_i \big)^2 \le n \sum_{i=1}^n x_i^2$。本章在哪里用了这个不等式？
:::

::: lean exr:sprs-lean
:::

## 讨论

- 向朋友解释：为什么一段拍手录音和一段长笛录音需要不同的基，以及同一个字典如何同时适用于两者。
- 与小组讨论：“几乎所有随机向量都被恢复”和“所有向量都被恢复”对方法的使用者分别意味着什么？对医学图像，你希望哪条陈述成立？
- 教别人看@fig:sprs-balls的图。什么时候有角的球不会提供入口$0$？
- 项目：拍摄一张灰度照片，计算二维哈尔小波系数，并保留其中最大的$1$、$5$和$10$百分比的系数。你最先在哪里看到误差？
