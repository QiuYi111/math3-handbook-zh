---
title: 正规矩阵与非正规矩阵
---

若$A^{*} A = A A^{*}$，则称矩阵是正规的；等价地，它有正交归一特征向量基。本节衡量一个矩阵偏离正规的程度。

## Bauer-Fike（鲍尔-菲克）定理

A2 证明了 Bauer–Fike 定理（@prop:man-bauer-fike）。如果$A = V \Lambda V^{-1}$，$A + E$的每个特征值$\mu$都满足
$$ \min_i \lvert \mu - \lambda_i \rvert \le \kappa(V) \lVert E \rVert . $$ {#eq:ept-bauer-fike}
对于正规矩阵，$V$可取为酉矩阵，且$A + E$的每个特征值都在$A$的某个特征值的$\lVert E \rVert$以内。这个界不能再改进，因为$E = \varepsilon I$会使每个特征值都移动$\varepsilon$。

在@fig:ept-bauer-fike中，当$V$的各列都是单位向量时，$A + E$的特征值与 1、2、3 的距离都不超过$0.165$，完全落在这些圆盘内。

::: figure fig:ept-bauer-fike {fig=c3-ept-bauer-fike width=0.9}
矩阵$A$的各行为$(1, 1, 0)$、$(0, 2, 1)$、$(0, 0, 3)$，且$\kappa(V) = 3.78$；黑点表示它的特征值。灰点是$A + E$的特征值，取自 200 个满足$\lVert E \rVert = 0.1$的随机复矩阵$E$，落在半径为$0.378$的 Bauer-Fike 圆盘内（虚线）。橙色小圈是对某个$E_0$所作的$V^{-1} (A + E_0) V$的 Gershgorin 圆盘，半径分别为$0.066$、$0.164$、$0.205$，每个圆盘各含$A + E_0$的一个特征值。
:::

对$V^{-1} (A + E) V = \Lambda + V^{-1} E V$应用 Gershgorin 定理（@thm:man-gershgorin），得到圆心靠近$\lambda_i$的圆盘。当这些圆盘互不相交时，每个圆盘恰好含一个特征值，因此特征值可以一一对应（@exr:ept-gershgorin）。

## 非正规程度

由舒尔定理（@thm:spec-schur），每个$A$都可分解为$A = Q (D + N) Q^{*}$，其中$Q$是酉矩阵，$D$是对角矩阵，$N$是严格上三角矩阵。$A$为正规矩阵当且仅当$N = 0$。

::: definition def:ept-departure (非正规程度)
$A$的**非正规程度**定义为$\operatorname{dep}(A) = \lVert N \rVert_F$，其中$A = Q (D + N) Q^{*}$是舒尔标准形。
:::

Frobenius范数是酉不变的，且$D$和$N$的非零元素位于不同位置，所以$\lVert A \rVert_F^{2} = \lVert D \rVert_F^{2} + \lVert N \rVert_F^{2}$。因此
$$ \operatorname{dep}(A)^{2} = \lVert A \rVert_F^{2} - \sum_{i = 1}^{n} \lvert \lambda_i \rvert^{2} , $$ {#eq:ept-dep}
这与Schur形式无关。对于行$(1, c)$和$(0, 2)$，它给出$\lvert c \rvert$，对于$J_n$，它给出$\sqrt{n - 1}$。

::: theorem thm:ept-henrici (亨里奇)
设$A = Q (D + N) Q^{*}$是舒尔标准形，设$\nu \ge \lVert N \rVert$例如$\nu = \operatorname{dep}(A)$，并令
$$ \theta = \lVert E \rVert \sum_{k = 0}^{n - 1} \nu^{k} . $$
$A + E$的每个特征值$\mu$都满足$\min_i \lvert \mu - \lambda_i \rvert \le \max(\theta, \theta^{1/n})$。若$A$是正规矩阵，则$\min_i \lvert \mu - \lambda_i \rvert \le \lVert E \rVert$。
:::

::: proof
设 $\delta = \min_i \lvert \mu - \lambda_i \rvert > 0$。由于 $\mu I - A - E = (\mu I - A) \bigl( I - (\mu I - A)^{-1} E \bigr)$是奇异的，故 $1 \le \lVert (\mu I - A)^{-1} \rVert \lVert E \rVert$。

写$D_\mu = \mu I - D$，写$\lVert D_\mu^{-1} \rVert = 1 / \delta$。然后写$\mu I - A = Q D_\mu (I - D_\mu^{-1} N) Q^{*}$，而$D_\mu^{-1} N$是幂零的，所以Neumann级数终止：
$$ (\mu I - A)^{-1} = Q \Bigl( \sum_{k = 0}^{n - 1} (D_\mu^{-1} N)^{k} \Bigr) D_\mu^{-1} Q^{*} . $$ {#eq:ept-henrici-series}
取范数得 $\lVert (\mu I - A)^{-1} \rVert \le \sum_{k = 0}^{n - 1} \nu^{k} / \delta^{k + 1}$，因此
$$ 1 \le \lVert E \rVert \sum_{k = 0}^{n - 1} \frac{\nu^{k}}{\delta^{k + 1}} . $$
若$\delta \ge 1$，每个$\delta^{k + 1} \ge \delta$，因此$1 \le \theta / \delta$和$\delta \le \theta$。若$\delta < 1$，每个$\delta^{k + 1} \ge \delta^{n}$，因此$\delta^{n} \le \theta$。若$A$是正常的，$N = 0$且@eq:ept-henrici-series中的和仅含一项$D_\mu^{-1}$。则$1 \le \lVert E \rVert / \delta$。
:::

对于正规矩阵，特征值的移动最多为$\lVert E \rVert$；但当矩阵严重偏离正规性时，移动量可达$\lVert E \rVert^{1/n}$的数量级。对于$J_{16}$，选取$\nu = \operatorname{dep}(J_{16}) = \sqrt{15}$可得@fig:ept-opening的扰动$\theta = 8.9 \cdot 10^{-8}$，以及界$\theta^{1/16} = 0.36$。选取$\nu = \lVert N \rVert = 1$则可得$\theta = 1.6 \cdot 10^{-15}$，以及@sec:ept-opening的界$0.119$，接近真实的$0.1$。

行向量为$(0, \eta)$和$(0, 0)$的矩阵是奇异的，因此巴乌-菲克定理无法适用。该矩阵偏离正规性的程度为$\eta$，证明给出了$\delta \le \lVert E \rVert + (\eta \lVert E \rVert)^{1/2}$（@exr:ept-henrici-2x2）。当$\eta$不超过$\lVert E \rVert$的数量级时，一个接近正规的矩阵其稳定性与正规矩阵相当。

::: check chk:ept-normality
1. 计算矩阵@fig:ept-bauer-fike的行$(1, 1, 0)$、$(0, 2, 1)$和$(0, 0, 3)$的$\operatorname{dep}(A)$。
2. 为什么$\operatorname{dep}(A) = 0$能说明$A$是正常的？
3. 对于$n = 2$、$\nu = 1$和$\lVert E \rVert = 10^{-8}$，@thm:ept-henrici给出了什么？
:::
