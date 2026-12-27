---
title: 交替最小二乘法
---

软填充每一步都需要 SVD，而且要存储整个矩阵$Z$。一个电影服务有数百万用户，这样做负担太重。秩为$k$的矩阵可以写成$U V^{\mathsf T}$，因子只含$(m + n) k$个数。变分形式@eq:mcp-variational告诉我们该对它们施加什么惩罚。

## 目标函数

::: definition def:mcp-als (交替最小二乘法)
设$Y$、$\Omega$和$\lambda > 0$如@eq:mcp-objective中所述，并设$k \ge 1$。对$U \in \mathbb{R}^{m \times k}$和$V \in \mathbb{R}^{n \times k}$，令
$$ F(U, V) = \tfrac12 \lVert P_\Omega(Y - U V^{\mathsf T}) \rVert_F^2 + \tfrac{\lambda}{2} \big( \lVert U \rVert_F^2 + \lVert V \rVert_F^2 \big) . $$ {#eq:mcp-als}
**交替最小二乘法**（**ALS**）从$V_0$出发，反复进行：$U_{t+1}$使$F(\cdot, V_t)$最小，然后$V_{t+1}$使$F(U_{t+1}, \cdot)$最小。
:::

::: lean def:mcp-als
:::

固定$V$时，函数$F(U, V)$是$U$各行之和。令$\Omega_i = \{ j : (i, j) \in \Omega \}$，令$V_i$存放$V$中$j \in \Omega_i$的各行，令$y_i$存放$Y_{ij}$中$j \in \Omega_i$这些元素。

::: proposition prop:mcp-als-ridge (每一行是一个岭回归)
固定$V$时，$F(\cdot, V)$的最小值点唯一，它的第$i$行为
$$ u_i = (V_i^{\mathsf T} V_i + \lambda I)^{-1} V_i^{\mathsf T} y_i , $$
即$y_i$对$V_i$各行做岭回归，惩罚项为$\lambda$。固定$U$时，$V$的情况相同，只是把$Y$的行换成列。
:::

::: lean prop:mcp-als-ridge
:::

其证明见@exr:mcp-als-ridge。岭回归是 P2 中的@prop:ols-ridge-svd，本卷第4章将研究它。没有样本的行得到$u_i = 0$。

::: algorithm alg:mcp-als (交替最小二乘法)
输入：$Y$、$\Omega$的掩码、$k$、$\lambda > 0$、初始值$V_0 \in \mathbb{R}^{n \times k}$和步数$T$。
1. 重复$T$次：
2. 对每一行$i$：用 Cholesky 分解求解$(V_i^{\mathsf T} V_i + \lambda I) u_i = V_i^{\mathsf T} y_i$
3. 对每一列$j$：求解$(U_j^{\mathsf T} U_j + \lambda I) v_j = U_j^{\mathsf T} y^j$，其中$U_j$由$U$中满足$i$的各行组成，$y^j$是第$j$列的观测值，取自$(i, j) \in \Omega$
4. 返回$U$和$V$，以及估计$U V^{\mathsf T}$
:::

一步约需$|\Omega| k^2 + (m + n) k^3$次运算。各行彼此独立，所以工作可以分到多台机器上。包`complete`中的函数`ALS`按此算法实现，由`RidgeRows`完成第2步。

## 与核范数的关系

::: theorem thm:mcp-als-descent (ALS 使目标函数下降)
设$f$是参数同为$\lambda$的@eq:mcp-objective。则：

1. 对每个$t \ge 1$有$F(U_{t+1}, V_{t+1}) \le F(U_{t+1}, V_t) \le F(U_t, V_t)$，其中$U_t$和$V_t$是从$V_0$出发经过$t$轮后的因子，所以$F(U_t, V_t)$收敛；
2. 对所有$U$和$V$有$F(U, V) \ge f(U V^{\mathsf T}) \ge f^*$；
3. 如果$f$的最小值点$\hat Z$满足$\operatorname{rank} \hat Z \le k$，那么$F$的最小值为$f^*$，且@thm:mcp-variational中$\hat Z$的分解达到该值。
:::

::: proof
第一部分：每个半步在固定另一因子时使$F$最小，所以不会增大$F$，且$F \ge 0$。第二部分：@thm:mcp-variational的证明给出对所有$U$和$V$都有$\lVert U V^{\mathsf T} \rVert_* \le \frac12 (\lVert U \rVert_F^2 + \lVert V \rVert_F^2)$，所以$F(U, V) \ge f(U V^{\mathsf T})$。第三部分：由$\hat Z$的奇异值分解取$U = [U_z \Sigma^{1/2}, 0]$和$V = [V_z \Sigma^{1/2}, 0]$，@eq:mcp-variational中等号成立，所以$F(U, V) = f(\hat Z) = f^*$。
:::

::: lean thm:mcp-als-descent
:::

所以，只要$k$不小于解的秩，因子问题的目标函数最小值就与凸问题相同。但$F$不是凸的，ALS 可能停在不是最小值点的位置。Ge、Lee 和 Ma 研究了对称的$d \times d$矩阵$M = Z Z^{\mathsf T}$，其秩为$r$，条件数为$\kappa$，不相干性为$\mu$。他们用$U U^{\mathsf T}$拟合样本，其中$U$有$r$列，并对$U$中范数较大的行施加惩罚。每个元素以概率$p$独立被观测到，该概率的数量级为$\mu$、$r$、$\kappa$与$\log^2 d / d$的多项式。他们证明了此时每个局部最小值都是全局最小值，且概率很高 [@ge2016]。所以局部方法不会困在那里，尽管本章没有对$F$证明这一点。

@fig:mcp-als在$f = \frac12$和$\lambda_3 = 105.90$处对中心化数字运行 ALS，此时软填充给出秩为16的解，且$f^* = 406745.80$。20个初始值$V_0$取自随机种子1到20的标准正态数。取$k = 12$时，每次运行都停在差距$F - f^*$约为362.7处：因子列数太少，达不到秩为16的解。取$k = 16$时，100步后的差距约在$10^{-7}$与$2.9$之间，因为有些运行在平台期停留较久。取$k = 20$时，差距在$3.6 \times 10^{-3}$与$8.7 \times 10^{-3}$之间。

::: figure fig:mcp-als {fig=c5-mcp-als width=0.85}
在$f = \frac12$和$\lambda = 105.90$处对中心化后的数字，取$k = 12$、16和20列，各从20个随机起点出发，得到的交替最小二乘的间隙$F(U_t, V_t) - f^*$，纵轴为对数刻度。
:::

::: check chk:mcp-als
1. 当第$i$行没有样本、且$V$固定时，$u_i$的值是多少？
2. 请由@eq:mcp-variational证明$F(U, V) \ge f(U V^{\mathsf T})$。
3. 当$k = 16$时，数字的因子共有多少个数，相比之下有 115008 个条目？
:::
