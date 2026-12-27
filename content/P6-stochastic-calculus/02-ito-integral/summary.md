---
title: 本章小结
---

- 在布朗路径上，左端、中点和右端的和分别趋于三个不同的极限，$(B_t^2 - t)/2$、$B_t^2/2$和$(B_t^2 + t)/2$，因为该路径具有二次变差$t$（@eq:itoi-three-limits、@ex:itoi-three-sums）。左端构成一个鞅。
- 基本过程是一个高度有界且$\mathcal{F}_{t_k}$-可测的阶梯过程，它的积分是一个有限和（@def:itoi-elementary）。对$M \in \mathbb{H}^2$，有$\langle H \cdot M \rangle = \int H^2 \, d\langle M \rangle$和$\mathbb{E} (H \cdot M)_\infty^2 = \mathbb{E} \int H^2 \, d\langle M \rangle$（@prop:itoi-elementary-isometry）。
- 基本过程在$L^2(M)$（@lem:itoi-dense）中稠密。根据里斯-费歇定理，对每个$H \in L^2(M)$，存在唯一的$H \cdot M \in \mathbb{H}^2$，使得对所有$N \in \mathbb{H}^2$都有$\langle H \cdot M, N \rangle = \int H \, d\langle M, N \rangle$（@thm:itoi-integral）。伊藤等距使$H \mapsto H \cdot M$成为从$L^2(M)$到$\mathbb{H}^2$的等距映射（@cor:itoi-isometry）。
- 积分是线性的，并满足$K \cdot (H \cdot M) = (KH) \cdot M$、$\langle H \cdot M, K \cdot N \rangle = \int HK \, d\langle M, N \rangle$和$(H \cdot M)^\tau = H \cdot M^\tau = (H \mathbf{1}_{[0, \tau]}) \cdot M$（@prop:itoi-stopping，@eq:itoi-associativity）。
- 通过局部化，积分可以推广到局部有界、循序可测的$H$，以及连续半鞅$X = X_0 + M + A$，写为$H \cdot M + H \cdot A$（@def:itoi-semimartingale-integral）。在紧区间上一致成立的、依概率的受控收敛定理成立（@thm:itoi-dominated），且连续适应被积函数的左端和收敛于积分（@prop:itoi-riemann）。因此$\int_0^t B \, dB = (B_t^2 - t)/2$，左端和的均方误差为$t^2/(2n)$（@eq:itoi-bdb，@ex:itoi-bdb）。
- 对每个连续半鞅$X$，有$X_t^2 = X_0^2 + 2 \int_0^t X_s \, dX_s + \langle X \rangle_t$；当$X = B$时，这就是$\int_0^t B \, dB = (B_t^2 - t)/2$（@eq:itoi-square，@eq:itoi-bdb）。
- 对于一个确定性函数$f \in L^2([0, \infty))$，维纳积分$\int f \, dB$服从正态分布，均值为$0$，方差为$\int f^2$（@prop:itoi-wiener-gaussian）。一个正交归一基可给出$B$的级数表示；哈尔基给出莱维多边形（@eq:itoi-haar-series）。
- 奥恩斯坦-乌伦贝克过程$e^{-t} x + \int_0^t e^{-(t - s)} \, dB_s$是高斯过程，均值为$e^{-t} x$，协方差为$e^{-|t - s|}(1 - e^{-2 \min(s, t)})/2$。取$x = 1$，在$t = 1$时，均值为$0.3679$，方差为$0.4323$（@ex:itoi-ou）。
- 斯特拉托诺维奇积分是$\int X \circ dY = \int X \, dY + \frac12 \langle X, Y \rangle$，它是用两端值平均作为取值的和的极限（@def:itoi-stratonovich，@prop:itoi-stratonovich-sums）。它给出$\int_0^t B \circ dB = B_t^2/2$（@eq:itoi-stratonovich-bb）。
- Wong-Zakai 定理：由 $B$ 的多边形驱动的方程收敛于具有 Stratonovich 积分的方程（@thm:itoi-wong-zakai）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $(H \cdot X)_t$ | $H$ 关于 $X$ 从$0$到$t$的伊藤积分，也写作$\int_0^t H_s \, dX_s$ | @sec:itoi-local |
| $L^2(M)$ | 满足$\mathbb{E} \int_0^\infty H_s^2 \, d\langle M \rangle_s < \infty$的循序可测过程$H$ | @sec:itoi-l2 |
| $X \circ dY$ | $X$关于$Y$的斯特拉托诺维奇微分，如$\int_0^t X_s \circ dY_s$所示 | @sec:itoi-stratonovich |
