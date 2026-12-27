---
title: 非谐振子
---

设$H_{osc}$为@ex:sadj-oscillator的振子。对于$\beta \ge 0$，设
$$ H(\beta) = H_{osc} \dotplus \beta x^4 , $$ {#eq:krel-anharmonic}
由@exr:qfrm-form-sum与形式$\lVert u' \rVert^2 + \lVert x u \rVert^2 + \beta \lVert x^2 u \rVert^2$作形式和。它自伴，且$H(\beta) \ge 1$。第八章表明$H(\beta)$有紧预解式，所以其最低特征值$E(\beta)$是孤立的。它是单重的，因为$-u'' + (x^2 + \beta x^4) u = E u$的两个$L^2$解有常数Wronskian行列式，且该行列式趋于$0$。

物理学家把$E(\beta)$的级数作为场论模型进行计算。但$x^4$对@sec:krel-analytic来说太大了。函数$u = (1 + x^2)^{-3/2}$满足$u'' \in L^2$和$x^2 u \in L^2$，所以$u \in D(H_{osc})$（取$\chi \in C_c^\infty(\mathbb{R})$，在$[-1, 1]$上$\chi = 1$：函数$\chi(x/k) u$属于$C_c^\infty(\mathbb{R})$，并在图范数下收敛到$u$），但$x^4 u \notin L^2$。所以$H_{osc} + \beta x^4$在$D(H_{osc})$上无定义：该族在$\beta = 0$处不是 (A) 型，@thm:krel-rellich在那里不适用。

另一个不妙之处是Dyson的论证。当$\beta < 0$时，势$x^2 + \beta x^4$趋于$-\infty$，形式无下界（@exr:krel-divergence）。因此不能指望$E(\beta)$在$0$附近的圆盘上解析。

## 这个级数

不过，瑞利-薛定谔系数仍可计算。第一个系数是$x^4$在高斯函数$g_0 = \pi^{-1/4} e^{-x^2/2}$下的期望值：
$$ E_1 = \langle g_0, x^4 g_0 \rangle = \frac{1}{\sqrt\pi} \int_{\mathbb{R}} x^4 e^{-x^2} \, dx = \frac34 . $$
Bender和Wu找到了所有系数的递推关系（@alg:krel-bender-wu），系数都是精确的有理数：
$$ E(\beta) \sim 1 + \frac34 \beta - \frac{21}{16} \beta^2 + \frac{333}{64} \beta^3 - \frac{30885}{1024} \beta^4 + \frac{916731}{4096} \beta^5 - \cdots . $$ {#eq:krel-anharmonic-series}
系数正负交替，且像阶乘一样增长。Bender和Wu发现[@benderwu1969]
$$ E_k \approx (-1)^{k+1} \sqrt{\frac{24}{\pi^3}} \, \Big( \frac32 \Big)^k \, \Gamma\big( k + \tfrac12 \big) \qquad (k \to \infty) , $$ {#eq:krel-bender-wu}
因此$|E_{k+1} / E_k| \approx \frac32 k$，级数的收敛半径为$0$。我们不加证明地陈述这一点；@exr:krel-divergence验证了这些比值。在$k = 30$处，$E_k$与右边之比约为$0.954$。

Simon证明了@eq:krel-anharmonic-series是*渐近级数*[@reedsimon1978，第XII章]：对每个$K$，存在$C_K$，使
$$ \Big| E(\beta) - \sum_{k=0}^{K} E_k \beta^k \Big| \le C_K \beta^{K+1} \qquad (0 \le \beta \le 1) . $$
对较小的$\beta$，项先减小后增大（@fig:krel-anharmonic）；最佳部分和在最小项附近截断，最小误差与最小项同量级。相邻两项之比约为$\frac32 k \beta$，所以最小项在$k = 2/(3\beta)$附近。当$\beta = 0.01$时，$8$阶部分和与$E(\beta)$的差已在$3 \cdot 10^{-12}$以内。当$\beta = 0.1$时，误差从不低于$9.8 \cdot 10^{-4}$，约为$6$阶时的值。当$\beta = 1$时，误差从$1$阶起增长（@sec:krel-computing）。对较大的$\beta$，使用Padé逼近，即泰勒级数与@eq:krel-anharmonic-series在给定阶数内一致的有理函数。对$E(\beta)$此级数，它们对每个$\beta > 0$都收敛@simon1991。

::: figure fig:krel-anharmonic {fig=n12-krel-anharmonic width=0.95}
(a) 由@sec:krel-computing的方法计算的@eq:krel-anharmonic的精确基态$E(\beta)$，以及$0 \le \beta \le 0.5$时@eq:krel-anharmonic-series的$1$到$4$阶部分和。越靠后的部分和越早离开$E(\beta)$。(b) 对$\beta = 0.01$和$\beta = 0.1$，误差$|E(\beta) - \sum_{k \le K} E_k \beta^k|$随$K$的变化（对数坐标）。当$\beta = 0.1$时，误差在$K = 6$处最小，然后增长。
:::

## 斯塔克效应

最坏的情形是恒定电场中的氢原子，$-\Delta - \frac{1}{|x|} + \beta x_3$。薛定谔在1926年给出其级数的前几项，与测得的谱线位移相符。但当$\beta \ne 0$时，势在某一方向上趋于$-\infty$，谱为整个$\mathbb{R}$，没有本征值[@reedsimon1978，第XII章]。级数是渐近的，但描述的是衰减态，而不是本征值。

::: check chk:krel-anharmonic
1. 已知$\langle g_0, x^2 g_0 \rangle = \frac12$和$\langle g_0, x^4 g_0 \rangle = \frac34$，计算$H(\beta)$在试探向量$g_0$下的能量，并与$1 + \frac34 \beta$比较。
2. 当$\beta = 0.1$时，用@eq:krel-anharmonic-series求出$1 \le k \le 5$中$|E_k| \beta^k$的最小者，并说明$k$较大时各项为何再次增长。
:::
