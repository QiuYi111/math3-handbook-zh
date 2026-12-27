---
title: 基本过程
---

第2.1节中的左和是阶梯过程的积分；该过程在每一步的值，在该步开始时已知。本节用此类过程对鞅$M \in \mathbb{H}^2$积分，并证明第2.3节推广所需的等距性。

::: definition def:itoi-elementary (初等过程)
**初等过程**是指形如下的过程：
$$ H_t = \sum_{k=0}^{n-1} \xi_k \mathbf{1}_{(t_k, t_{k+1}]}(t), $$ {#eq:itoi-elementary}
其中$0 \le t_0 < t_1 < \dots < t_n$，且每个$\xi_k$都是$\mathcal{F}_{t_k}$-可测的有界随机变量。对连续过程$M$，$H$关于$M$的积分是如下过程：
$$ (H \cdot M)_t = \sum_{k=0}^{n-1} \xi_k (M_{t \wedge t_{k+1}} - M_{t \wedge t_k}). $$ {#eq:itoi-elementary-integral}
:::

初等过程是循序过程：在$[0, t] \times \Omega$上，每个满足$t_k < t$的项，是$s$的Borel函数$\mathbf{1}_{(t_k \wedge t, t_{k+1} \wedge t]}$与$\mathcal{F}_t$-可测变量$\xi_k$的乘积，其余项为$0$。在划分中增加一个点，会把一项拆成两项，两项的$\xi_k$相同，这不改变@eq:itoi-elementary-integral。两个初等过程有公共划分，因此初等过程构成向量空间，且$H \cdot M$对$H$和$M$都是线性的。

::: proposition prop:itoi-elementary-isometry (初等过程的等距性)
设$M \in \mathbb{H}^2$，且$H$为初等过程。则$H \cdot M \in \mathbb{H}^2$，且对每个$N \in \mathbb{H}^2$有
$$ \langle H \cdot M, N \rangle_t = \int_0^t H_s \, d\langle M, N \rangle_s . $$ {#eq:itoi-elementary-covariation}
特别地，$\langle H \cdot M \rangle = \int_0^{\cdot} H_s^2 \, d\langle M \rangle_s$，且
$$ \mathbb{E} (H \cdot M)_\infty^2 = \mathbb{E} \int_0^\infty H_s^2 \, d\langle M \rangle_s . $$ {#eq:itoi-elementary-isometry}
:::

::: proof
由线性性，只需考虑单项$Y_t = \xi (M_{t \wedge b} - M_{t \wedge a})$，其中$a < b$，$\xi$有界且$\mathcal{F}_a$-可测；这足以说明第一个结论和@eq:itoi-elementary-covariation。

$Y$是鞅。设$s < t$。若$s \ge a$，则$\xi$是$\mathcal{F}_s$-可测的，$M_{t \wedge a} = M_{s \wedge a}$，且$\mathbb{E}[M_{t \wedge b} - M_{s \wedge b} \mid \mathcal{F}_s] = 0$，因为停过程$M^b$是鞅（@thm:ctm-optional-stopping）。所以$\mathbb{E}[Y_t - Y_s \mid \mathcal{F}_s] = 0$。若$s < a$，则$Y_s = 0$。对于$t \le a$，也有$Y_t = 0$；对于$t > a$，第一种情况取$s = a$可得$\mathbb{E}[Y_t \mid \mathcal{F}_a] = Y_a = 0$，所以$\mathbb{E}[Y_t \mid \mathcal{F}_s] = 0$。取$|\xi| \le C$时，有$Y_t^2 \le 2C^2 (M_{t \wedge b}^2 + M_{t \wedge a}^2)$；由条件期望的詹森不等式，$\mathbb{E} M_{t \wedge b}^2 \le \mathbb{E} M_\infty^2$。又因$Y_0 = 0$，所以$Y \in \mathbb{H}^2$。

*协变性。* 根据 @prop:qvs-covariation-properties，第 2 部分，$\langle Y, N \rangle_t$ 是在概率意义下，对 $[0, t]$ 的划分的和 $\sum_j (Y_{s_{j+1}} - Y_{s_j})(N_{s_{j+1}} - N_{s_j})$ 的极限，其中划分的网格趋于 $0$。取包含 $a \wedge t$ 和 $b \wedge t$ 的划分。$Y$ 的增量在 $[a \wedge t, b \wedge t]$ 外部为零，在内部等于 $\xi$ 乘以 $M$ 的增量，因此该和等于 $\xi$ 乘以 $M$ 与 $N$ 在 $[a \wedge t, b \wedge t]$ 上的乘积之和。该和趋于 $\xi (\langle M, N \rangle_{t \wedge b} - \langle M, N \rangle_{t \wedge a}) = \int_0^t \xi \mathbf{1}_{(a, b]}(s) \, d\langle M, N \rangle_s$。对 $H$ 的各项求和得到 @eq:itoi-elementary-covariation。

括号与等距性。取$N = M$，由@eq:itoi-elementary-covariation和协变的对称性得到$\langle M, H \cdot M \rangle = \int H \, d\langle M \rangle$。取$N = H \cdot M$得到$\langle H \cdot M \rangle = \int H \, d\langle M, H \cdot M \rangle = \int H^2 \, d\langle M \rangle$，因为测度$d \int_0^s H \, d\langle M \rangle$关于$d\langle M \rangle$的密度为$H$。最后，由@prop:qvs-h2-bracket得$\mathbb{E} (H \cdot M)_\infty^2 = \mathbb{E} \langle H \cdot M \rangle_\infty$，即@eq:itoi-elementary-isometry。
:::

对于$M = B$，等距性是直接计算。记$\Delta_k = B(t_{k+1}) - B(t_k)$，则
$$ \mathbb{E} \Bigl( \sum_k \xi_k \Delta_k \Bigr)^2 = \sum_k \mathbb{E} \xi_k^2 (t_{k+1} - t_k), $$ {#eq:itoi-elementary-brownian}
因为对$j < k$，变量$\xi_j \xi_k \Delta_j$是$\mathcal{F}_{t_k}$-可测的，且$\Delta_k$与$\mathcal{F}_{t_k}$独立，均值为$0$。证明利用了$\xi_k$在所在步的左端已知这一点。若高度预知未来，鞅性质就被破坏。对$(1/2, 1]$取$\xi = \operatorname{sgn}(B_1 - B_{1/2})$，积分为$|B_1 - B_{1/2}|$，均值不再是$0$，而是$1/\sqrt{\pi}$。

::: example ex:itoi-elementary (一种遵循符号的策略)
设 $H = \mathbf{1}_{(0, 1/2]} + \operatorname{sgn}(B_{1/2}) \mathbf{1}_{(1/2, 1]}$。则 $(H \cdot B)_1 = B_{1/2} + \operatorname{sgn}(B_{1/2})(B_1 - B_{1/2})$，且 @eq:itoi-elementary-brownian得 $\mathbb{E} (H \cdot B)_1^2 = 1/2 + 1/2 = 1$。事实上 $(H \cdot B)_1$是 $N(0, 1)$：给定 $\mathcal{F}_{1/2}$，第二项为 $\pm (B_1 - B_{1/2})$，对每种符号而言均为 $N(0, 1/2)$，且与 $\mathcal{F}_{1/2}$无关。由于 $|H| = 1$在 $(0, 1]$上成立，$H \cdot B$的括号在 $t$处为零，而第四章中的勒维特征表明 $H \cdot B$是 $[0, 1]$上的布朗运动。@fig:itoi-elementary展示了一条路径。
:::

::: figure fig:itoi-elementary {fig=p6-itoi-elementary width=0.95}
(a) 一条路径上的基本过程 $H = \mathbf{1}_{(0, 1/2]} + \operatorname{sgn}(B_{1/2}) \mathbf{1}_{(1/2, 1]}$ 和 $B_{1/2} < 0$。 (b) 路径 $B$ 以及积分 $H \cdot B$，它遵循 $B$ 到达 $1/2$，并在 $1/2$ 后到达水平面 $B_{1/2}$ 的镜像路径。
:::

::: check chk:itoi-elementary
1. 计算 $\mathbb{E} (H \cdot B)_3^2$ 对于 $H = 2 \cdot \mathbf{1}_{(0, 1]} - \mathbf{1}_{(1, 3]}$。
2. 设 $H = \xi \mathbf{1}_{(1, 2]}$，其中 $\xi$有界且 $\mathcal{F}_1$-可测。求 $\langle H \cdot B \rangle_t$关于 $t \ge 0$。
:::
