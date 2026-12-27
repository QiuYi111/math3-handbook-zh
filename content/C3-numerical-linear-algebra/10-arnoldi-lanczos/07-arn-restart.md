---
title: 重启与内部特征值
---

该过程存储$k$个向量，并在正交化上花费$2 n k^{2}$次浮点运算。完全重正交化给 Lanczos 过程带来相同的存储需求，但两遍计算使其浮点运算次数加倍。对于$n = 10^{6}$，存储量把$k$限制在几百以内。如果届时所需的 Ritz 值仍未收敛，我们就必须重启。本节说明如何重启而不丢失基已经找到的信息，以及如何求得谱内部的特征值。

## 用多项式滤波器重启

若有$k$个想要的特征值，用$k$个向量组成的基重启，比只用一个 Ritz 向量重启更好。由@thm:arn-minimal可知，起始向量决定 Krylov 空间能找到什么。一个好的新起始向量是$\psi(A) v_1$，其中多项式$\psi$在不需要的谱部分上很小，在想要的谱部分上很大。于是起始向量在不需要的特征向量方向上的分量会变小。

Ritz 值本身就说明了不需要的部分在哪里。Sorensen [@sorensen1992] 发现，@thm:nla-qr-step中的移位 QR 步骤（即第 7 章 QR 算法的步骤）会把这样的滤波器作用到整个 Arnoldi 分解上，而无需再计算与$A$的乘积。

::: definition def:arn-implicit-restart (隐式重启)
设$A V_m = V_m H_m + f_m e_m^{\mathsf T}$是长度为$m = k + p$的 Arnoldi 分解，其中$V_m^{\mathsf T} V_m = I$、$V_m^{\mathsf T} f_m = 0$，且$H_m$是不可约上 Hessenberg 矩阵。选取移位$\mu_1, \dots, \mu_p$。对$j = 1, \dots, p$，作分解$H - \mu_j I = Q_j R_j$，从$H = H_m$开始，把$H$换成$Q_j^{\mathsf T} H Q_j$。令$Q = Q_1 \cdots Q_p$和$H^{+} = Q^{\mathsf T} H_m Q$。**隐式重启**保持了
$$ V_k^{+} = V_m Q \begin{bmatrix} I_k \\ 0 \end{bmatrix} , \qquad H_k^{+} = \text{the leading } k \times k \text{ block of } H^{+} , \qquad f_k^{+} = h^{+}_{k + 1, k} V_m Q e_{k + 1} + q_{mk} f_m , $$
其中$q_{mk}$是$Q$的$(m, k)$元素。然后从这个长度为$k$的分解出发，再运行$p$步 Arnoldi 过程。
:::

精确移位是$p$个不需要的 Ritz 值，也就是$H_m$中离想要的谱部分最远的那些特征值。这是常用的选择。

::: theorem thm:arn-implicit-restart (隐式重启)
在@def:arn-implicit-restart的设定下，设$\psi(t) = (t - \mu_1) \cdots (t - \mu_p)$。由于$H_m$未约化，$v_1, \dots, A^{m - 1} v_1$相互独立且$\psi(A) v_1 \ne 0$。则

1. $A V_k^{+} = V_k^{+} H_k^{+} + f_k^{+} e_k^{\mathsf T}$，结合$(V_k^{+})^{\mathsf T} V_k^{+} = I$和$(V_k^{+})^{\mathsf T} f_k^{+} = 0$，因此这是一个长度为$k$的Arnoldi分解；
2. $V_k^{+}$的第一列是$v_1^{+} = \pm \psi(A) v_1 / \lVert \psi(A) v_1 \rVert$。

所以，重启后的分解，就相当于从$\psi(A) v_1$出发运行$k$步 Arnoldi 过程所得到的结果。
:::

::: proof
每个$Q_j$都是上 Hessenberg 矩阵 QR 分解中的正交因子，因此由@thm:nla-qr-step可知，它是坐标$i$和$i + 1$中的平面旋转的乘积。所以$Q_j$是上 Hessenberg 矩阵，并且$Q_j^{\mathsf T} H Q_j$仍保持上 Hessenberg 形式。一个由$p$个上 Hessenberg 矩阵组成的乘积，其$(i, l)$元素在$i > l + p$时为零。因此$Q$的最后一行是$e_m^{\mathsf T} Q = (0, \dots, 0, q_{mk}, \dots, q_{mm})$，前面有$k - 1$个零。

把右边的分解式右乘$Q$，得到$A V_m Q = V_m Q H^{+} + f_m e_m^{\mathsf T} Q$。取它的前$k$列。因为$H^{+}$是上 Hessenberg 矩阵，所以$V_m Q H^{+}$的第$l \le k$列在$l = k$时是$V_k^{+} H_k^{+} e_l$，再加上$h^{+}_{k + 1, k} V_m Q e_{k + 1}$。根据$e_m^{\mathsf T} Q$中的零元素，$f_m e_m^{\mathsf T} Q$的前$k$列除第$k$列为$q_{mk} f_m$外，其余元素都为零。合在一起，这就是第 1 部分。$V_m Q$的各列是标准正交的，而且$f_m$与它们都正交。因此$V_k^{+}$的各列是标准正交的，而$f_k^{+}$与它们都正交。

对于第 2 部分，记$W_0 = V_m$、$W_j = W_{j - 1} Q_j$和$b_j = (Q_1 \cdots Q_j)^{\mathsf T} e_m$，于是$A W_j = W_j H^{(j)} + f_m b_j^{\mathsf T}$，其中$H^{(j)}$是经过$j$步后的矩阵。由带宽论证，当$j < m - 1$时，$b_j$的第一个元素为零，而且在接下来的$j \le p - 1 < m - 1$中也保持为零。于是
$$ (A - \mu_{j + 1} I) W_j = W_j Q_{j + 1} R_{j + 1} + f_m b_j^{\mathsf T} = W_{j + 1} R_{j + 1} + f_m b_j^{\mathsf T} . $$
第一列给出$(A - \mu_{j + 1} I) w_1^{(j)} = \rho_{j + 1} w_1^{(j + 1)}$，其中$\rho_{j + 1}$是$(1, 1)$的第$R_{j + 1}$项，$w_1^{(j)}$是$W_j$的第一列。由归纳法可知$\psi(A) v_1 = \rho_1 \cdots \rho_p \, v_1^{+}$。由于$\psi(A) v_1 \ne 0$，乘积$\rho_1 \cdots \rho_p$不为零，且$v_1^{+}$是单位向量。这是第二部分。
:::

在精确移位下，由@exr:arn-restart-exact-shift可知，$H_k^{+}$的特征值正是$H_m$的$k$个想要的 Ritz 值。

当$A$对称时，$H_m$就是三对角矩阵$T_m$，而移位 QR 步骤使它保持三对角。这就是@alg:arn-irlm的隐式重启 Lanczos 方法。函数`IRLM`使用完全重正交化，当$m = k + p$较小时代价很低。测试是对每个想要的 Ritz 对判断是否满足$\lVert f_m \rVert \lvert s_{mi} \rvert \le \mathrm{tol} \cdot \lvert \theta_i \rvert$，依据是@prop:arn-residual。

::: algorithm alg:arn-irlm (隐式重启 Lanczos 方法)
1. 运行$m = k + p$步 Lanczos 过程，并使用完全重正交化：$A V_m = V_m T_m + f e_m^{\mathsf T}$
2. 重复
3. | 求$T_m$的特征对$(\theta_i, s_i)$；如果最大的$k$个满足$\lVert f \rVert \lvert s_{mi} \rvert \le \mathrm{tol} \cdot \lvert \theta_i \rvert$，则停止
4. | $Q \leftarrow I$；对$j = 1, \dots, p$，其中$\mu_j$是第$j$小的 Ritz 值
5. | | 分解$T_m - \mu_j I = Q_j R_j$；$T_m \leftarrow Q_j^{\mathsf T} T_m Q_j$；$Q \leftarrow Q Q_j$
6. | $f \leftarrow t_{k + 1, k} V_m Q e_{k + 1} + q_{mk} f$；$V_k \leftarrow$$V_m Q$的前$k$列
7. | 用$p$步 Lanczos 过程把$V_k$、$T_k$和$f$扩展到长度$m$
:::

@fig:arn-restart在$A = \operatorname{diag}(1, \dots, 100)$上运行该方法，取$k = 5$和$p = 10$。代价是$15 + 16 \cdot 10 = 175$次与$A$的乘积，以及 16 个向量的存储。

::: figure fig:arn-restart {fig=c3-arn-restart width=0.9}
从全 1 向量出发，用隐式重启 Lanczos 方法求$A = \operatorname{diag}(1, \dots, 100)$的五个最大特征值，取$m = 15$和$p = 10$。 (a) 第一次重启时所用滤波器多项式$\lvert \psi(t) / \psi(100) \rvert$的对数坐标图。图中用点标出的根是$T_{15}$的十个最小 Ritz 值。程序检查它在$[1, 80]$上不超过$0.013$。 (b) 每次重启后五个想要的 Ritz 值的误差。经过 16 次重启，五个误差都降到$10^{-12}$以下，方法停止，代价为 175 次与$A$的乘积。
:::

隐式重启动是ARPACK@lehoucq1998的基础，该库支撑着多个系统中`eigs`函数的功能。Stewart的Krylov-Schur方法@stewart2002用$H_m$的Schur形式代替QR步骤，实现同样的滤波。这样，在基中保持已收敛的Ritz向量不变就更容易了。

## 通过移位求逆求内部特征值

Krylov方法首先通过@thm:arn-kaniel-paige求出谱两端的特征值。为了求出谱内某点$\sigma$附近的特征值，我们在$(A - \sigma I)^{-1}$上运行这一过程。它的特征值是$1 / (\lambda_i - \sigma)$，其中模最大的那些对应于最靠近$\sigma$的$\lambda_i$。这相当于逆迭代（@prop:evc-inverse-rate），只不过用一个Krylov空间代替了单个向量。我们用稀疏因式分解对$A - \sigma I$分解一次，并采用@sec:spm-nested-dissection的排序，之后每一步都用这些因子求解一个方程组。当$\sigma$位于谱内部时，$A - \sigma I$是不定的，所以因式分解需要选主元，不能用Cholesky分解。

::: check chk:arn-restart
1. 使用$m = 15$和$p = 10$的隐式重启动，从长度为15的因式分解开始。需要做多少个与$A$的乘积，才能回到长度15？
2. 为何在对称正定矩阵$A$的谱内使用$\sigma$进行移位反演时，需要采用带选主元的因式分解？
3. 为什么隐式重启动中的QR部分不需要计算与$A$的乘积？
:::
