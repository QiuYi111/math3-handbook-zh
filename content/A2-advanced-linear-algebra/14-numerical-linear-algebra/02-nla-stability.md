---
title: 后向稳定性
---

算法计算从数据到答案的映射$f$，例如$(A, b) \mapsto A^{-1} b$，并返回$\hat{y}$来代替$y = f(x)$。从$\hat{y}$到$y$的距离是前向误差。它通常难以直接估计，@fig:nla-backward-error展示了另一个要问的问题：对哪些数据，$\hat{y}$才是精确答案？

::: figure fig:nla-backward-error {fig=a2-nla-backward-error width=0.9}
精确映射$f$把$x$映到$y$，而算法返回$\hat{y}$。若$\hat{y} = f(\hat{x})$，则从$x$到$\hat{x}$的距离是后向误差，从$y$到$\hat{y}$的距离是前向误差。
:::

::: definition def:nla-backward-stable (后向稳定算法) {lean="none: the rounding model is an assumption about the hardware; the proofs of backward stability are in C3"}
求解$f$的算法是**后向稳定**的，如果对每个输入$x$，在@eq:nla-model下得到的输出$\hat{y}$都是某个$\hat{x}$的$f(\hat{x})$，并且满足$\lVert \hat{x} - x \rVert \le c \, u \lVert x \rVert$。这里$c$取决于问题的规模，但不取决于$x$或$u$。
:::

计算所用的数据很少是精确的。它们来自测量，或来自之前本身就有误差的计算。后向稳定的算法，在数据不确定的范围内给出问题的精确答案，再高的要求是做不到的。由@prop:nla-dot，只让$y$变化时，内积是后向稳定的，其中$c = \gamma_n / u \approx n$。于是前向误差由问题的条件数决定：只要$\kappa \, c \, u$很小，
$$ \text{relative forward error} \lesssim \kappa \times \text{relative backward error} . $$ {#eq:nla-rule}
对于线性系统，由@thm:man-perturbation可得此式，其中$E = \hat{A} - A$且$e = 0$。因此，正如@fig:man-error-bound所示，后向稳定的求解器会使`float64`的16位十进制数字大约损失$\log_{10} \kappa(A)$位，而这种损失来自问题本身，而不是求解器。

并非每一个精确算法都是向前稳定的。外积$x y^{\mathsf T}$在每个元素上的相对误差最多为$u$，但计算得到的矩阵通常秩为2（@exr:nla-outer-product），因此对任何向量来说都不是$\hat{x} \hat{y}^{\mathsf T}$的。

## Householder QR 与消元法

A1中的两种分解性质不同。Householder QR（@alg:householder-qr）用反射做乘法，而反射是正交的，正交映射不会在2-范数下放大误差。

::: proposition prop:nla-householder-stable (Householder QR 是后向稳定的) {lean="none: the rounding model is an assumption about the hardware; the proofs of backward stability are in C3"}
设$\hat{R}$是@alg:householder-qr在@eq:nla-model下为$m \times n$矩阵$A$计算出的三角因子。存在正交矩阵$Q$，使$A + \Delta A = Q \hat{R}$，且每一列满足$\lVert \Delta a_j \rVert_2 \le c_{mn} u \lVert a_j \rVert_2$，其中$c_{mn}$是$mn$的适度倍数。
:::

我们这里不证明，[@higham2002]第19章给出了证明。消去法不同，因为它的乘子可能很大。采用部分主元时，每个乘子的大小最多为1，但$U$的元素仍可能增长。消去法在$A$上的[增长因子]{.idx}为
$$ \rho_n = \frac{\max_{i, j} \lvert u_{ij} \rvert}{\max_{i, j} \lvert a_{ij} \rvert} , $$
其中分子中的最大值取遍消去法的所有中间矩阵。Wilkinson [@wilkinson1961] 的误差分析（见@higham2002第9章中的形式）表明，计算出的$\hat{L}$和$\hat{U}$按元素满足$\hat{L} \hat{U} = PA + \Delta A$，其中$\lvert \Delta A \rvert \le \gamma_n \lvert \hat{L} \rvert \lvert \hat{U} \rvert$。由$\lvert \hat{l}_{ij} \rvert \le 1$得$\lvert \Delta a_{ij} \rvert \le \gamma_n \, n \rho_n \max \lvert a_{ij} \rvert$。所以，当$\rho_n$很小时，带部分主元的消去法是后向稳定的。

::: proposition prop:nla-growth (增长因子) {lean="none: the proof follows the entries through each step of elimination with partial pivoting, and it is long"}
对可逆的$n \times n$矩阵做带部分主元的消去法，有$\rho_n \le 2^{n - 1}$。这个上界由矩阵$W_n$达到：它的对角线和最后一列都是1，对角线下方是$-1$，其余位置是0。
:::

::: proof
一步把$a_{ij}$替换为$a_{ij} - l_{ik} a_{kj}$，其中$\lvert l_{ik} \rvert \le 1$，所以最大的元素最多翻倍。共有$n - 1$步。对$W_n$，不交换行，因为所有候选主元的大小都是1；第$k$步使最后一列中第$k$行以下的部分翻倍。所以$U$的最后一列是$(1, 2, 4, \dots, 2^{n - 1})$。@fig:nla-growth-factor把这个界与随机矩阵的增长作了比较。
:::

::: figure fig:nla-growth-factor {fig=a2-nla-growth-factor width=0.95}
带部分主元的消去法对$n = 2, \dots, 40$的增长因子。Wilkinson 矩阵$W_n$（圆点）达到$2^{n - 1}$。对元素独立服从正态分布的随机矩阵（空心圆，每个$n$取25个矩阵的平均值），增长因子保持在10以下。
:::

对于$n = 60$，界$2^{59}$乘以$u$大于1，所以这个界说明不了任何问题。@fig:nla-growth-factor表明，实际遇到的矩阵表现要好得多。为什么大增长如此罕见，仍未完全理解；[@trefethenbau1997]第22讲讨论了这个问题。程序库采用部分主元法，因为它代价低，而且实际中很稳定。

::: check chk:nla-stability
1. 对$Ax = b$使用$\kappa(A) = 10^{8}$的求解器是向后稳定的，误差约为$c = 10$。在`float64`中运算，你能期望得到多少位正确数字？
2. 对$W_3$作部分主元消元，求$\rho_3$。
3. 为什么正交$Q$会得到$\lVert Q (v + e) - Qv \rVert_2 = \lVert e \rVert_2$？
:::
