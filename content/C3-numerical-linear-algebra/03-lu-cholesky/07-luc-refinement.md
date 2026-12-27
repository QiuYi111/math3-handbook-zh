---
title: 混合精度中的迭代修正
---

C1证明了当计算出的修正达到固定的相对精度时，迭代修正收敛（@thm:dls-refinement）。它还指出，因子可以采用比其余部分更低的精度。本节把这一说法变得严格。关键在于速度：因式分解需要$\frac{2}{3} n^{3}$次浮点运算，而修正的每一步只需$O(n^{2})$次。

单精度的单位舍入误差为$u_f = 2^{-24} \approx 6.0 \cdot 10^{-8}$（@sec:bks-precision）。在大多数处理器上，单精度LU大约快一倍，而专为半精度设计的硬件上，半精度还要更快。

## 方法

::: algorithm alg:luc-mixed-refinement (低精度因子的修正)
1. 在精度$u_f$下分解$P A = L U$
2. 在精度$u_f$下解$L U x_0 = P b$
3. 对于$k = 0, 1, 2, \dots$
4. | $r_k \leftarrow b - A x_k$在工作精度$u$
5. | 用精度 $u_f$ 解 $L U d_k = P r_k$
6. | $x_{k + 1} \leftarrow x_k + d_k$在工作精度$u$
:::

`lu`包中的函数`Refine`以$u_f$为单精度，以$u$为双精度。它将$A$舍入为单精度，采用部分主元法在单精度下对其进行因式分解，并保持$A$、$b$以及迭代结果为双精度。

## 收敛

C1中的定理假设更新是精确的。这里更新在工作精度下舍入，因此定理需要多出一项。

::: theorem thm:luc-mixed-refinement (使用不精确更新的细化)
设$A$可逆，$Ax = b$，并设$\lVert \cdot \rVert$为算子范数。假设每一步计算出的修正都满足$(A + E_k) d_k = r_k + f_k$，其中$r_k = b - A x_k$是精确残差，并假设计算出的更新为$x_{k + 1} = x_k + d_k + g_k$。假设对所有$k$，
$$ \lVert A^{-1} E_k \rVert \le \eta < \tfrac{1}{2} , \qquad \lVert A^{-1} f_k \rVert \le \varphi , \qquad \lVert g_k \rVert \le \psi . $$
则误差$e_k = x_k - x$满足
$$ \lVert e_{k + 1} \rVert \le \frac{\eta}{1 - \eta} \lVert e_k \rVert + \frac{\varphi}{1 - \eta} + \psi , \qquad \limsup_{k \to \infty} \lVert e_k \rVert \le \frac{\varphi + (1 - \eta) \psi}{1 - 2 \eta} . $$ {#eq:luc-mixed-refinement}
:::

::: proof
令$F = A^{-1} E_k$，于是$A + E_k = A (I + F)$且$\lVert F \rVert \le \eta < 1$。由 Neumann 级数，$I + F$可逆且$\lVert (I + F)^{-1} \rVert \le 1/(1 - \eta)$。@thm:dls-refinement的证明表明$e_k + d_k = (I + F)^{-1} A^{-1} (E_k e_k + f_k)$。由于$e_{k + 1} = e_k + d_k + g_k$，
$$ \lVert e_{k + 1} \rVert \le \frac{\eta \lVert e_k \rVert + \varphi}{1 - \eta} + \psi . $$
令$c = \eta/(1 - \eta)$，$\beta = \varphi/(1 - \eta) + \psi$。则因为$\eta < \frac{1}{2}$，$c < 1$成立，并且由归纳法，
$$ \lVert e_k \rVert \le c^{k} \lVert e_0 \rVert + \beta (1 + c + \dots + c^{k - 1}) . $$
第一项趋于0，而和趋于$\beta/(1 - c)$。由于$1 - c = (1 - 2\eta)/(1 - \eta)$，
$$ \frac{\beta}{1 - c} = \Bigl( \frac{\varphi}{1 - \eta} + \psi \Bigr) \frac{1 - \eta}{1 - 2 \eta} = \frac{\varphi + (1 - \eta) \psi}{1 - 2 \eta} . $$
:::

现在代入@alg:luc-mixed-refinement中的数值，在$\infty$-范数下。

- **求解。** 将$A$舍入到单精度时，每个元素的相对变化至多为$u_f$。根据精度$u_f$下的@thm:dls-wilkinson，用算出的因子做求解，对于矩阵$A + E_k$是精确的，其中$\lvert E_k \rvert \le u_f \lvert A \rvert + \gamma_{3n}^{f} P^{\mathsf T} \lvert \hat{L} \rvert \lvert \hat{U} \rvert$成立，而$\gamma^{f}$是把$u$换成$u_f$后@sec:bks-model的$\gamma$。把$r_k$舍入到单精度，每个元素的相对变化至多为$u_f$，并且可以按同样的方式并入$E_k$。因此$\eta \le c_n u_f \kappa_\infty(A)$成立，其中$c_n$随$n$和增长因子$\rho_n$增长。
- **残差。** 在双精度下，计算出的残差的误差为$\lvert f_k \rvert \le \gamma_{n + 1} (\lvert b \rvert + \lvert A \rvert \lvert x_k \rvert)$。由于$x_k$接近$x$且$\lvert b \rvert \le \lvert A \rvert \lvert x \rvert$，@def:cond-skeel的分量条件数给出$\varphi \approx 2 \gamma_{n + 1} \operatorname{cond}(A, x) \lVert x \rVert_\infty$。
- **更新。** 将和四舍五入得到 $\lvert g_k \rvert \le u \lvert x_{k + 1} \rvert$，因此 $\psi \approx u \lVert x \rVert_\infty$。

所以当$c_n u_f \kappa_\infty(A) < \frac{1}{2}$时该方法收敛；对适中的$n$，这要求$u_f \kappa(A)$远小于1。每一步把误差乘以至多约$c_n u_f \kappa(A)$。极限在相对意义下约为$2 \gamma_{n + 1} \operatorname{cond}(A, x) + u$。这正是双精度下后向稳定求解的精度，与$u_f$无关。低精度只决定误差下降的速度，以及误差是否会下降。

## 一个实验

测验`TestRefine`构建三个阶数为100的矩阵，形式如$A = H_1 \Sigma H_2$，包含两个随机的Householder反射$H_1$、$H_2$，以及从1递减到$10^{-2}$、$10^{-6}$和$10^{-10}$的奇异值，这些奇异值在对数尺度上均匀分布。因此$\kappa_2(A) = 10^{2}$、$10^{6}$和$10^{10}$，而$u_f \kappa_2(A)$约为$6 \cdot 10^{-6}$、$0.06$和600。解$x$的元素服从标准正态分布。图@fig:luc-refinement显示了相对误差$\lVert x_k - x \rVert_\infty / \lVert x \rVert_\infty$。

- 对于$\kappa = 10^{2}$，在第0步、第1步和第2步之后的误差分别是$9.2 \cdot 10^{-7}$、$1.6 \cdot 10^{-12}$和$9.7 \cdot 10^{-16}$，之后则保持在$6 \cdot 10^{-16}$与$1.1 \cdot 10^{-15}$之间。
- 对于$\kappa = 10^{6}$，误差是$1.1 \cdot 10^{-3}$、$2.0 \cdot 10^{-7}$和$3.8 \cdot 10^{-11}$，然后保持在$3 \cdot 10^{-12}$与$8 \cdot 10^{-12}$之间。
- 对于$\kappa = 10^{10}$，误差从第46步开始，因此单精度解没有正确数字。经过十步后，它仍为3.6。

在前两次运行中，每一步误差分别乘以约$2 \cdot 10^{-6}$和$2 \cdot 10^{-4}$。两者都小于$u_f \kappa_2(A)$，符合定理给出的界。双精度下用部分主元LU分解，对同样的方程组得到误差$1.7 \cdot 10^{-15}$和$6.7 \cdot 10^{-12}$，所以修正能达到双精度的精度，代价只是用单精度做一次因式分解。在第三次运行中，假设$\eta < \frac{1}{2}$不成立，定理不再给出保证。双精度LU分解在那里的误差为$1.5 \cdot 10^{-7}$。

::: figure fig:luc-refinement {fig=c3-luc-refinement width=0.85}
单精度LU因子、双精度残差的修正相对误差随步数$k$的变化。矩阵阶数为100，$\kappa_2 = 10^{2}$（斜体）、$10^{6}$（黑色）和$10^{10}$（灰色）；误差按10的幂为刻度。虚线是双精度的单位舍入误差$u$。
:::

对于超过$1/u_f$的矩阵，低精度因子有更好的用法。不用$L U$做求解，而是用GMRES解修正量方程，并以$L U$作预条件子。这样修正对更大的$\kappa(A)$仍收敛，Carson和Higham用三种精度证明了这一点[@carsonhigham2018]。第11章在分析完GMRES后会再讲。

::: check chk:luc-refinement
1. 在@thm:luc-mixed-refinement中，$\eta = \frac{1}{4}$、$\varphi = 10^{-15}$和$\psi = 10^{-16}$的误差极限是什么？
2. 使用半精度的 LU 分解，$u_f = 2^{-11} \approx 4.9 \cdot 10^{-4}$。大约在哪个$\kappa(A)$范围内，迭代修正可以预期收敛？
3. 为什么细化的极限不依赖于$u_f$？
:::
