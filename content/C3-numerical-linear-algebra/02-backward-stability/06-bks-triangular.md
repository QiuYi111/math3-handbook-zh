---
title: 三角方程组
---

回代是每种直接求解法的最后一步：LU、Cholesky 和 QR 都以一个或两个三角方程组结束。C1 证明了前向代入在最强意义下是向后稳定的（@thm:dls-triangular-backward）：计算所得$\hat{x}$满足
$$ (T + \Delta T) \hat{x} = b , \qquad \lvert \Delta T \rvert \le \gamma_n \lvert T \rvert , $$ {#eq:bks-triangular-backward}
其中$T$为下三角矩阵；回代也同样成立。用@sec:bks-backward-error的语言表示，即$\omega_{\lvert T \rvert, 0}(\hat{x}) \le \gamma_n$。变化$\Delta T$是逐元素相对的，而$b$完全不变。

## 前向误差

按分量的后向误差要用第1章的按分量条件数（@def:cond-skeel）。当$\Delta b = 0$时，@eq:cond-componentwise-bound中的因子2消失。

::: proposition prop:bks-triangular-componentwise (代入法的前向误差) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
设$T$是可逆的$n$阶三角矩阵，$\hat{x}$是用代入法在标准模型下解$Tx = b$所得的解。若$\gamma_n \operatorname{cond}(T) < 1$，则
$$ \frac{\lVert x - \hat{x} \rVert_\infty}{\lVert x \rVert_\infty} \le \frac{\gamma_n \operatorname{cond}(T, x)}{1 - \gamma_n \operatorname{cond}(T)} . $$ {#eq:bks-triangular-forward}
:::

::: proof
由@eq:bks-triangular-backward得$T \hat{x} = b - \Delta T \hat{x} = T x - \Delta T \hat{x}$，所以$x - \hat{x} = T^{-1} \Delta T \, \hat{x}$。逐元素取绝对值，并利用$\lvert \hat{x} \rvert \le \lvert x \rvert + \lvert x - \hat{x} \rvert$：
$$ \lvert x - \hat{x} \rvert \le \gamma_n \lvert T^{-1} \rvert \, \lvert T \rvert \, \lvert x \rvert + \gamma_n \lvert T^{-1} \rvert \, \lvert T \rvert \, \lvert x - \hat{x} \rvert . $$
取$\infty$-范数，它是单调的。由此得$\lVert x - \hat{x} \rVert_\infty \le \gamma_n \operatorname{cond}(T, x) \lVert x \rVert_\infty + \gamma_n \operatorname{cond}(T) \lVert x - \hat{x} \rVert_\infty$。解出$\lVert x - \hat{x} \rVert_\infty$。
:::

## 比$\kappa$预测的更精确

上界@eq:bks-triangular-forward中含有$\operatorname{cond}(T, x)$，它可能远小于$\kappa_\infty(T)$。这时代入法比范数规则$\kappa_\infty(T) u$预测的精确得多。N. Higham 表明这在实际中经常发生[@higham2002，第8章]。这对某些带选主元分解的三角因子成立，例如列主元 QR 分解中的$R$，或完全主元 Cholesky 分解的因子。对它们，即使$\kappa(T)$很大，$\operatorname{cond}(T, x)$也常常很小。

测试`TestTriangular`用元素独立服从正态分布的下三角矩阵演示这一效应。这些矩阵病态，其条件数随$n$迅速增长。对每个$n$，测试在 512 位算术下求逆，计算$\kappa_\infty(L)$、$\operatorname{cond}(L)$和$\operatorname{cond}(L, x)$，以及双精度下前向代入的相对误差。

| $n$ | $\kappa_\infty(L)$ | $\operatorname{cond}(L)$ | $\operatorname{cond}(L, x)$ | 误差 |
| --- | --- | --- | --- | --- |
| 10 | $1.77 \cdot 10^3$ | 413 | 13.8 | $2.46u$ |
| 20 | $5.19 \cdot 10^{11}$ | $6.92 \cdot 10^9$ | 36.7 | $2.86u$ |
| 40 | $1.81 \cdot 10^{12}$ | $6.58 \cdot 10^{10}$ | 214 | $24.9u$ |
| 60 | $6.89 \cdot 10^{19}$ | $2.50 \cdot 10^{18}$ | 133 | $13.2u$ |

对$n = 60$，范数规则预测一位正确数字都没有，因为$\kappa_\infty(L) u \approx 7600$。然而误差为$13.2u$，约为$\operatorname{cond}(L, x) u$的$10^{-1}$倍。对$n \le 40$，上界@eq:bks-triangular-forward适用，测试对此进行了检验。对$n = 60$，它不适用，因为$\gamma_{60} \operatorname{cond}(L) \approx 1.7 \cdot 10^4$。本次测试中，其分子$\gamma_n \operatorname{cond}(L, x) \approx 8 \cdot 10^3 u$仍是误差的一个上界估计。

这一教训不限于三角方程组。范数条件数描述数据的最坏变化。代入法从不造成这种变化，因为它的后向误差是按分量的。因此它适用的条件数是按分量的条件数。

::: check chk:bks-triangular
1. 设$T$的两行为$(1, 0)$和$(10^6, 1)$。对$x = (1, -10^6)$计算$\kappa_\infty(T)$、$\operatorname{cond}(T)$和$\operatorname{cond}(T, x)$。
2. 为什么@eq:bks-triangular-forward没有因子2，而@eq:cond-componentwise-bound有？
3. 表中对哪些$n$，@prop:bks-triangular-componentwise能给出上界？该上界是否满足？
:::
