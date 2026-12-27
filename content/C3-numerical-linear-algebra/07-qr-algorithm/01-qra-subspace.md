---
title: 从幂迭代到 QR 算法
---

**QR 算法**计算稠密矩阵的所有特征值。求一般矩阵的特征值时，每个程序库都调用它。本节基于 A1 的幂法及 C1 中的分析来构建该算法。

## 幂迭代与逆迭代

A1 的幂法（@alg:power-method）反复用 $A$ 乘向量并缩放。若 $\lvert \lambda_1 \rvert > \lvert \lambda_2 \rvert$，则与主特征向量的夹角每步缩小因子 $\lvert \lambda_2 / \lambda_1 \rvert$，正如 C1 所证（@thm:evc-power-rate）。

逆迭代对 $(A - \sigma I)^{-1}$ 运行幂法。其速度是 $\lvert \lambda_j - \sigma \rvert / \lvert \lambda_k - \sigma \rvert$，其中 $\lambda_j$ 是最接近 $\sigma$ 的特征值，$\lambda_k$ 是第二近的特征值（@prop:evc-inverse-rate）。靠近特征值的位移会使这个比值变小；每步都改进的位移会使比值趋于零。

## 同时迭代法

同时迭代法一次对 $p$ 个向量运行幂法（@def:evc-simultaneous）。它用 $A$ 乘以具有标准正交列的 $n \times p$ 矩阵 $\hat Q_{k - 1}$，再对乘积作分解：
$$ Z_k = A \hat Q_{k - 1} , \qquad Z_k = \hat Q_k \hat R_k . $$ {#eq:qra-simultaneous}
由于 $\hat R_k$ 是上三角矩阵，$\hat Q_k$ 的前 $j$ 列张成 $A^{k}$ 作用于 $\hat Q_0$ 前 $j$ 列张成空间的结果。QR 分解只改变基，不改变这个子空间。所以每一组开头若干列都在子空间上运行幂法。

按绝对值大小排列特征值：$\lvert \lambda_1 \rvert \ge \lvert \lambda_2 \rvert \ge \dots \ge \lvert \lambda_n \rvert$。若 $\lvert \lambda_j \rvert > \lvert \lambda_{j + 1} \rvert$，则前 $j$ 列张成的空间收敛到 $\lambda_1, \dots, \lambda_j$ 的不变子空间。其夹角每步缩小因子 $\lvert \lambda_{j + 1} / \lambda_j \rvert$ [@golubvanloan2013，第 7.3 节]。该速度属于子空间，不属于某一个向量。

@fig:qra-subspace 显示两个速度。$q_1$ 和 $q_2$ 张成的平面以速率 $\lambda_3 / \lambda_2 = 0.25$ 趋向 $e_1$ 和 $e_2$ 张成的平面。在该平面内，$q_1$ 以速率 $\lambda_2 / \lambda_1 = 2/3$ 转向 $e_1$，与幂法一样。

::: figure fig:qra-subspace {fig=c3-qra-subspace width=0.9}
同时迭代，取 $A = \operatorname{diag}(3, 2, 0.5)$ 和两个初始向量（灰色）。虚线路径跟随 $k = 1, 2, 3$ 时的向量端点。它们所在的平面趋近于 $e_1$ 和 $e_2$ 张成的平面（灰色正方形）。两平面夹角的正弦为 0.817、0.329、0.086 和 0.022，每次缩小因子 $0.5 / 2 = 0.25$。第一个向量以较慢的速率 $2 / 3$ 转向 $e_1$。
:::

## QR 算法

取 $p = n$ 和 $\hat Q_0 = I$。QR 算法令 $A_0 = A$，并令 $k = 1, 2, \dots$，
$$ A_{k - 1} = Q_k R_k , \qquad A_k = R_k Q_k . $$ {#eq:qra-unshifted}
由于 $R_k = Q_k^{\mathsf T} A_{k - 1}$，每个 $A_k = Q_k^{\mathsf T} A_{k - 1} Q_k$ 都与 $A$ 正交相似。对可逆的 $A$，若每个 $R_k$ 的对角线元素为正，C1 证明了 $A^{k} = \bar Q_k \bar R_k$ 和 $A_k = \bar Q_k^{\mathsf T} A \bar Q_k$，其中 $\bar Q_k = Q_1 \cdots Q_k$（@thm:evc-qr-simultaneous）。所以 $\bar Q_k$ 是同时迭代中的矩阵 $\hat Q_k$，而 $A_k$ 是把 $A$ 按列写出。

设 $\bar Q_k$ 的前 $j$ 列接近一个不变子空间。则 $A$ 将它们几乎映射到自身的张成空间中，而 $A_k$ 中第 $j + 1, \dots, n$ 行、第 $1, \dots, j$ 列的块很小。当特征值的模互不相等时，每个这样的块都趋于零。于是 $A_k$ 趋于一个上三角矩阵，其对角线元素为特征值，这就是 $A$ 的 Schur 形式。

相同的因式分解也用于逆迭代。由$A^{k} = \bar Q_k \bar R_k$可得$(A^{\mathsf T})^{-k} = \bar Q_k \bar R_k^{-\mathsf T}$。矩阵$\bar R_k^{-\mathsf T}$是下三角矩阵，因此$\bar Q_k$的最后列是$(A^{\mathsf T})^{-k} e_n$的倍数。$A_k$的最后一行由此来自以$A^{\mathsf T}$进行的逆迭代，其对角线之前的元素以速率$\lvert \lambda_n / \lambda_{n - 1} \rvert$衰减。

## 平移

速率$\lvert \lambda_{j + 1} / \lambda_j \rvert$可能接近 1。移位步长为 $s_k$ 时，对 $A_{k - 1} - s_k I = Q_k R_k$ 作因式分解，并令
$$ A_k = R_k Q_k + s_k I = Q_k^{\mathsf T} A_{k - 1} Q_k . $$ {#eq:qra-shifted}
将上述论证应用于$A - s I$，最后一行就进行移位逆迭代，移位为$s$。于是项$a_{n, n - 1}$每次乘以因子$\lvert \lambda_n - s \rvert / \lvert \lambda_{n - 1} - s \rvert$缩小，其中$\lambda_n$现在是离$s$最近的特征值。

@fig:qra-opening展示了六阶离散拉普拉斯矩阵的效果。它的对角线上是 2，旁边是$-1$，特征值为$2 - 2 \cos(j \pi / 7)$。不做平移时，$\lvert a_{65} \rvert$按两个最小特征值之比$0.198 / 0.753 = 0.263$衰减。经过 12 步后，它降到$1.1 \cdot 10^{-7}$。

瑞利移位$s = a_{66}$是$e_6$的瑞利商。在这里它失效了：移位停留在 2，即谱的中心，而$\lvert a_{65} \rvert$停滞在 0.45。威尔金森移位用四步就依次给出 0.50、$2.6 \cdot 10^{-2}$、$3.7 \cdot 10^{-6}$ 和$4.6 \cdot 10^{-17}$。精心选择的移位，四步就胜过没有移位的十二步。

本章的三个要点如下。在赫申伯格矩阵上，这一步骤计算成本很低（@sec:qra-hessenberg、@sec:qra-step）。移位使其快速收敛（@sec:qra-shifts）。同时使用两个移位可保持实矩阵的实性（@sec:qra-francis）。后两节从结果中读取特征值和特征向量，并处理对称情况。

::: check chk:qra-subspace
1. 对$\operatorname{diag}(3, 2, 0.5)$加上微小的非对角元素，运行不带移位的 QR 算法。元素$(3, 2)$和元素$(2, 1)$每步分别缩小多少倍？
2. 为什么@eq:qra-shifted中的$A_k$与$A$相似？又是哪个正交矩阵把$A_k$与$A$联系起来？
3. 验证$(2 - 2 \cos(\pi / 7)) / (2 - 2 \cos(2 \pi / 7)) = 0.263$。
:::
