---
title: 较新的结果
---

本节陈述结果而不给出证明。我们为每个结果注明其在2026年12月24日的发表状态。预印本中的结果是未经同行评审的声明，本书内容不依赖于这些结果。

## 完备的稳定超曲面

伯恩斯坦定理讨论的是图，而图是稳定的（@exr:scon-graphs-stable）。我们能把"图"换成"稳定"吗？设$M$为$\mathbb{R}^n$中一个完备、连通、带有单位法向量场的极小超曲面，不必是嵌入的。*完备*是指：$M$的每条测地线都可以无限延长。假设$M$满足稳定性不等式@eq:scon-stability。$M$一定是超平面吗？

- 当$n = 3$时，答案是肯定的。Do Carmo 和 Peng 以及 Fischer-Colbrie 和 Schoen 各自独立地证明了这一点[@docarmopeng1979; @fischercolbrieschoen1980]。
- 当$n = 4$时，Chodosh 和 Li 证明了答案是肯定的[@chodoshli2024]。他们给出了第二个证明[@chodoshli2023]，Catino、Mastrolia 和 Roncoroni 则利用度量的共形变换给出了一个证明[@catinomastroliaroncoroni2024]。
- 对于$n = 5$，答案是肯定的，由Chodosh、Li、Minter和Stryker在2026年发表的论文[@chodoshlimintstryker2026]中证明。
- 当$n = 6$时，Mazet 2024年5月的一篇预印本声称答案是肯定的[@mazet2024]。我们没有找到它发表在期刊上的记录。
- 当$n = 7$时，Hong、Li 和 Wang 2026年9月的一篇预印本（第4版日期为2026年12月24日）声称答案是肯定的[@hongliwang2026]。
- 当$n \ge 8$时，答案是否定的。@rem:scon-nonaffine的解给出了$n = 9$的反例，@fig:scon-foliation中的光滑曲面给出了$n = 8$的反例。它们是周长极小化问题的极小者的边界[@bombieri1969; @hardtsimon1985]，因此是稳定的。与直线作乘积，就得到对每个更大的$n$的反例。

困难在于面积。如果$M$落在半径为$R$的球内的部分，对所有$R$的面积至多为$C R^{n-1}$，那么 Schoen、Simon 和 Yau 的曲率估计就给出了$n \le 6$的答案[@schoensimonyau1975]。@exr:scon-ssy处理了一个简单情形。极小化问题与原子的比较可得到这样的面积界。而完备稳定超曲面没有这样的界。

## 奇点与微小变化

当$n = 8$时，极小化问题的极小者存在奇点，但很少见。Hardt 和 Simon 证明，对$\mathbb{R}^8$中的极小化问题的极小者，边界数据的微小改变可以消除奇点[@hardtsimon1985]。Smale 证明了维数为$8$的流形中同调类的相应结果，只需微调度量[@smale1993]。Chodosh、Mantoulidis 和 Schulze 把这两个结果推广到维数$9$和$10$，已于2026年发表[@chodoshmantoulidisschulze2026】。这些作者与 Wang 2025年6月的一篇预印本声称得到了维数$11$[@chodoshmantoulidisschulzewang2025]。据我们所知，截至2026年12月，在每一维上，微小改变能否消除奇点仍是公开问题。

## 奇点集的形状

@thm:scon-regularity把$\operatorname{sing} E$的维数界定为不超过$n - 8$。Simon 在1993年证明，某些类中的极小子流形的奇点集是可求长的[@simon1993]。Naber 和 Valtorta 证明，极小超曲面的奇点集是$(n-8)$-可求长的，并且其面积测度$\mathcal{H}^{n-8}$有界[@nabervaltorta2020】。可求长集的概念见第4章。

孤立奇点处的切锥仍可能含有一条奇点直线。Székelyhidi 构造了只有孤立奇点的极小超曲面，其切锥是乘积$C \times \mathbb{R}$与奇异锥$C$[@szekelyhidi2026]。因此，切锥并不反映奇点集的形状。

::: check chk:scon-recent
1. 为什么以$S^3 \times S^3$为底的锥不算完备超曲面的反例？
2. 如果已经知道$\mathbb{R}^8$中有一个完备的稳定极小超曲面，请给出$\mathbb{R}^{10}$中一个不是超平面的这种超曲面。
3. 本节中的哪些结果是预印本？
:::
