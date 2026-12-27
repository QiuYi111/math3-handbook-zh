---
title: 伯雷津-李-尤不等式
---

Weyl's law 描述了当 $\lambda_k$ 很大时的 $k$。每一个 $k$ 的上界来自于特征函数的傅里叶变换。设 $U \subset \mathbb{R}^n$ 是带有 $|U| < \infty$ 的开集，设 $\varphi_1, \varphi_2, \ldots$ 是 $-\Delta_U$ 的一组实特征函数的正交归一基，且在 $-\Delta_U \varphi_k = \lambda_k \varphi_k$ 上扩展，由 $0$、$\varphi_k \in H^1(\mathbb{R}^n)$ 和 $\lVert \nabla \varphi_k \rVert^2 = \lambda_k$ 构成。对于 $N \ge 1$，设 $F(\xi) = \sum_{k \le N} |\hat\varphi_k(\xi)|^2$。由于 $\hat\varphi_k(\xi) = \langle e_\xi, \varphi_k \rangle$ 在 $e_\xi(x) = e^{2\pi i x \cdot \xi}$ 上关于 $U$ 成立，贝塞尔不等式（@prop:hilb-bessel）给出 $0 \le F(\xi) \le \lVert e_\xi \rVert_{L^2(U)}^2 = |U|$。由普朗歇尔定理，
$$ \int F \, d\xi = N , \qquad \int 4\pi^2 |\xi|^2 F(\xi) \, d\xi = \sum_{k \le N} \lambda_k . $$ {#eq:trid-ly-moments}
$\int |\xi|^2 F$在$0 \le F \le |U|$和$\int F = N$的情况下可以多小？答案是将质量放在$|\xi|^2$最小的地方，就像水灌满浴缸一样。

::: lemma lem:trid-bathtub (浴缸引理)
设$m > 0$和$0 \le F \le m$在$\mathbb{R}^n$上满足$\int F = N$，且设$R$由$m \omega_n R^n = N$给出。则$\int |\xi|^2 F(\xi) \, d\xi \ge m \int_{|\xi| \le R} |\xi|^2 \, d\xi = \frac{n \omega_n m R^{n+2}}{n + 2}$。
:::

::: proof
设 $G = m \mathbf{1}_{|\xi| \le R}$，所以 $\int G = N$。对于 $|\xi| < R$，$F - G \le 0$ 和 $|\xi|^2 - R^2 < 0$；对于 $|\xi| > R$，两者均至少为 $0$。因此 $(|\xi|^2 - R^2)(F - G) \ge 0$ 处处成立，积分得 $\int |\xi|^2 (F - G) \ge R^2 \int (F - G) = 0$。该积分的值由极坐标得出，其中面积为 $n\omega_n$ 的单位球面。
:::

::: theorem thm:trid-li-yau (伯雷津-李-尤不等式)
对于每一个开集$U \subset \mathbb{R}^n$，具有$|U| < \infty$，以及每一个$N \ge 1$，
$$ \sum_{k \le N} \lambda_k \ge \frac{n}{n + 2} \, 4\pi^2 \, \omega_n^{-2/n} \, |U|^{-2/n} \, N^{1 + 2/n} . $$ {#eq:trid-li-yau}
:::

::: proof
将@lem:trid-bathtub应用于$F$并结合$m = |U|$，得$\omega_n |U| R^n = N$。由@eq:trid-ly-moments知$\sum_{k \le N} \lambda_k \ge 4\pi^2 \frac{n}{n + 2} N R^2$，即为@eq:trid-li-yau。
:::

这是**贝雷津-李-尤不等式**[@liyau1983]；贝雷津于1972年证明了其等价的对偶形式[@berezin1972]（@exr:trid-liyau1983）。该常数是精确的：由韦伊定律$\lambda_k \sim 4\pi^2 (k / (\omega_n |U|))^{2/n}$，相加可得@eq:trid-li-yau，其中$\sim$代替了$\ge$（@fig:trid-li-yau）。

::: figure fig:trid-li-yau {fig=n12-trid-li-yau width=0.95}
$\sum_{k \le N} \lambda_k$实线 against @eq:trid-li-yau虚线：(a) $2N^2/\pi$表示边长为 $\pi$的正方形，(b) $2N^2$表示单位圆盘。
:::

由于$\lambda_N$至少等于$\lambda_1, \ldots, \lambda_N$的平均值，因此@eq:trid-li-yau从下方以$\frac{n}{n + 2}$倍于韦伊定律的渐近值来界定$\lambda_N$。波利亚猜想可以去掉这个因子：
$$ \lambda_k \ge 4\pi^2 \Big( \frac{k}{\omega_n |U|} \Big)^{2/n} \qquad \text{for all } k \ge 1 . $$ {#eq:trid-polya}
他证明了结论对可平铺平面的区域成立@polya1961。2023年，该结论对球体得到证明@filonovlevitinpolterovichsher2023。截至2026年12月，一般情况下尚无经过同行评审的证明。Q. Tang与Z. Wang的一篇预印本（日期为2026年10月9日）声称，该结论对平面上所有有界单连通区域均成立@tangwang2026。撰写本章时，该预印本尚未经过同行评审，本章未使用该结果。对于单位圆盘，该结论的形式为$\lambda_k \ge 4k$（@fig:trid-polya）。

::: figure fig:trid-polya {fig=n12-trid-polya width=0.95}
（a）单位圆盘的特征值$\lambda_k$（圆点）与波利亚界$4k$（实线）以及来自@eq:trid-li-yau的界$2k$（虚线）的对比。（b）比值$\lambda_k / (4k)$始终大于$1$。
:::

::: check chk:trid-li-yau
1. 证明@thm:trid-li-yau时，哪里用到了$U$具有有限测度？
2. 对于边长为$\pi$的正方形，将$\lambda_1 = 2$与$N = 1$的界@eq:trid-li-yau进行比较。
:::
