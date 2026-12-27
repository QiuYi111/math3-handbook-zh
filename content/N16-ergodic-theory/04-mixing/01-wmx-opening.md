---
title: 咖啡中的牛奶
---

设$A$为牛奶初始所在的集合，设$B$为固定位置处的一勺。在时刻$n$，$A$中位于$B$内的点构成集合$A \cap T^{-n}B$。如果该集合占这一勺的比例为$\mu(A)$，即$\mu(A \cap T^{-n}B) \approx \mu(A)\mu(B)$，就称牛奶被充分搅匀了。我们对环面上的两个映射、对$A = B = [0, \frac12) \times [0, 1)$计算左边，因此目标值是$\frac14$。

::: example ex:wmx-translation (平移将一个集合整体移动)
设$R(x, y) = (x + \alpha, y + \beta)$是$\mathbb{T}^2$上的平移。集合$R^{-n}A$是$A$的第一坐标平移$-n\alpha$后的结果。设$\lVert t \rVert_{\mathbb{Z}}$是$t$到最近整数的距离。两个半圆相对旋转$t$时，重叠长度为$\frac12 - \lVert t \rVert_{\mathbb{Z}}$，所以
$$ m(A \cap R^{-n}A) = \tfrac12 - \lVert n\alpha \rVert_{\mathbb{Z}} . $$ {#eq:wmx-translation}
对于无理数$\alpha$，数$n\alpha \bmod 1$在$[0, 1)$（@thm:orb-irrational-rotation）中是稠密的。因此，重叠部分不断接近$\frac12$，又不断接近$0$，且没有极限。
:::

::: example ex:wmx-cat (猫映射扩展一个集合)
设$T$为猫映射，其矩阵$M$的行为$(2, 1)$和$(1, 1)$。我们断言
$$ m(A \cap T^{-n}A) = \tfrac14 \qquad \text{for each } n \ge 1 . $$ {#eq:wmx-cat}
函数 $1_A$ 与 $y$ 无关。因此它的傅里叶级数只包含波 $e_{(l, 0)}$ 且满足 $l \in \mathbb{Z}$，$e_{(0, 0)}$ 的系数为 $\frac12$。由 @eq:mps-wave-toral 知，函数 $1_A \circ T^n$ 只包含波 $e_k$ 且满足 $k = M^n (l, 0)$，因为 $M$ 是对称的。设 $F_0 = 0, F_1 = 1, F_2 = 1, \dots$ 为斐波那契数列。归纳可得 $M^n$ 的行满足 $(F_{2n+1}, F_{2n})$ 和 $(F_{2n}, F_{2n-1})$，因此有 $M^n (l, 0) = (l F_{2n+1}, l F_{2n})$。对于 $n \ge 1$ 和 $l \ne 0$，其第二坐标不等于 $0$。因此 $1_A$ 和 $1_A \circ T^n$ 只有常数波是共同的，且由 @thm:hilb-parseval 知，它们乘积的积分是 $\frac12 \cdot \frac12$。
:::

对于其他集合，例如圆盘，重叠并不精确，但趋近于测度的乘积（@sec:wmx-mixing）。

假设$1, \alpha, \beta$在$\mathbb{Q}$上线性无关。则平移$R$是遍历的，理由与圆周情形相同：$e_k \circ R = e^{2 \pi i (k_1 \alpha + k_2 \beta)} e_k$，且因子等于$1$仅当$k = 0$。猫映射也是遍历的，我们将在@sec:wmx-averages中证明。所以遍历性分不清搅匀杯中液体和转动杯子的区别。

@fig:wmx-correlations展示了三个系统的重叠情况。第一个系统永远无法稳定，第二个系统收敛得很快。第三个系统来自@sec:wmx-chacon，大多数时间接近乘积，只有极少数时刻会远离乘积，且这种偏离将永远持续。

::: figure fig:wmx-correlations {fig=n16-wmx-correlations width=0.95}
$A \cap T^{-n}A$与$n$的测度。左图：圆的旋转和$A = [0, \frac12)$。中图：@ex:mps-markov与$A = [0]$的马尔可夫移位。右图：查孔映射及一个测度为$\frac23$的集合$A$。虚线为$\mu(A)^2$。
:::

::: check chk:wmx-opening
1. 计算 $m(A \cap R_\alpha^{-n}A)$ 对 $A = [0, \frac12)$、$\alpha = \frac13$ 和 $n = 1, 2, 3$ 的值。
2. 设$T$为猫映射，$B = [0, 1) \times [0, \frac12)$。求每个$n \ge 0$的$m(A \cap T^{-n}B)$，其中$A$如上所述。
:::
