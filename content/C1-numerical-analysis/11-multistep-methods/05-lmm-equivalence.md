---
title: Dahlquist等价定理
---

我们现在对一种方法有两个条件：一致性，它使局部误差变小；零稳定性，它防止递推过程放大误差。本节证明，这两个条件正是收敛所需要的条件。

## 多步法的收敛性

多步法需要起始值$y_0, \dots, y_{k - 1}$，它们来自另一种方法。因此，收敛性必须允许这些起始值有误差，且当$h \to 0$时误差趋于 0。我们在$\mathbb{R}^{d}$上使用最大范数$\lvert \cdot \rvert$，并取$h$足够小，使隐式方法的方程有唯一解$h \lvert \beta_k \rvert L < 1$。

::: definition def:lmm-convergent (收敛多步法)
若对$[t_0, T]$上每个初值问题@eq:osm-ivp（其中$f$连续且关于$y$满足利普希茨条件），以及所有满足下式的起始值，@eq:lmm-method法都是收敛的：
$$ \max_{0 \le j < k} \lvert y(t_j) - y_j \rvert \to 0 \qquad (h \to 0) , $$
当$h \to 0$时，计算值满足$\max_{t_n \le T} \lvert y(t_n) - y_n \rvert \to 0$。
:::

::: lean def:lmm-convergent
:::

下一个定理是**达尔奎斯特等价定理**[@dahlquist1956]。@fig:lmm-equivalence展示了其证明的思路。

::: theorem thm:lmm-equivalence (Dahlquist等价定理) {lean="none: the proof is long: it needs the bounded powers of the companion matrix and a discrete Gronwall bound"}
一个线性多步法当且仅当它是一致的且零稳定的时，才是收敛的。
:::

::: figure fig:lmm-equivalence {fig=c1-lmm-equivalence width=0.85}
@thm:lmm-equivalence的证明结构。实线箭头表示充分性部分：该方法在$k$值上变为一步映射，伴随矩阵在适当范数下范数至多为1，离散Grönwall引理累加局部误差。虚线箭头表示必要性部分，每一部分均在单个简单方程上证明。
:::

## 必要性的证明

设该方法收敛。我们可以取$t_0 = 0$和$T = 1$。

*零稳定性。* 假设$\rho$有根$\zeta$满足$\lvert \zeta \rvert > 1$，或有重根满足$\lvert \zeta \rvert = 1$。第一种情况令$x_n = \zeta^{n}$，第二种情况令$x_n = n \zeta^{n}$。由@thm:lmm-difference-equation知$\sum_j \alpha_j x_{n + j} = 0$。考虑问题$y' = 0$，$y(0) = 0$在$\mathbb{R}^{2}$中，解为$y = 0$。把$\mathbb{R}^{2}$与$\mathbb{C}$视为同一对象。该方法系数为实数且$f = 0$，因此它对复数的作用与对$\mathbb{R}^{2}$中向量的作用相同，而$y_n = \sqrt{h} \, x_n$就是它从起始值$y_j = \sqrt{h} \, x_j$（$j < k$）算出的序列。这些值当$h \to 0$时趋于 0。令$h = 1/N$。在$t_N = 1$处，第一种情况有$\lvert y_N \rvert = \lvert \zeta \rvert^{N} / \sqrt{N}$，第二种情况有$\lvert y_N \rvert = \sqrt{N}$，两者都趋于无穷。这与收敛性矛盾。所以方法是零稳定的。

*一致性。* 取$y' = 0$、$y(0) = 1$和精确起始值$y_j = 1$。于是对每个$h$，方法给出$y_k = -\sum_{j < k} \alpha_j = 1 - \rho(1)$。由于当$h \to 0$时$y_k \to 1$，所以$\rho(1) = 0$。现在取$y' = 1$、$y(0) = 0$，解为$y = t$。由第一部分，1 是$\rho$的单根，因此$\rho'(1) \ne 0$。令$K = \sigma(1)/\rho'(1)$和$y_n = n h K$。则
$$ \sum_j \alpha_j (n + j) h K = h K \big( n \rho(1) + \rho'(1) \big) = h \sigma(1) = h \sum_j \beta_j \cdot 1 , $$
所以这些$y_n$是方法从初始值$y_j = jhK$计算出的值，且趋于0。在$t_N = 1$时，方法给出$y_N = K$，收敛时得到$K = 1$，即$\rho'(1) = \sigma(1)$。$\square$

## 充分性证明

设方法一致且零稳定，设$f$满足利普希茨条件，常数为$L$。令$e_n = y(t_n) - y_n$。真解满足该方法的方程，误差为$\tau_{n + k}$；计算值则精确满足方程。两者之差为
$$ \sum_{j = 0}^{k} \alpha_j e_{n + j} = h \sum_{j = 0}^{k} \beta_j \delta_{n + j} + \tau_{n + k} , \qquad \delta_m = f(t_m, y(t_m)) - f(t_m, y_m) , $$ {#eq:lmm-error-equation}
其中$\lvert \delta_m \rvert \le L \lvert e_m \rvert$。这是误差的线性差分方程，右端是小量。把$k$个误差叠成$E_n = (e_n, \dots, e_{n + k - 1})$，即$\mathbb{C}^{d}$中由$k$个块组成的向量。由于$\alpha_k = 1$，@eq:lmm-error-equation给出
$$ E_{n + 1} = \mathcal{A} E_n + (0, \dots, 0, \psi_n) , \qquad \psi_n = h \sum_{j = 0}^{k} \beta_j \delta_{n + j} + \tau_{n + k} , $$
其中$\mathcal{A}$把矩阵@eq:lmm-companion作用于各块：$\mathcal{A} E$的第$i$块为$\sum_l A_{il} E_l$。这种形式下，多步法是在$k$个值上的一步法，如第 10 章所述。

由@lem:lmm-companion-norm可知，存在一个$S$，具有$B = S^{-1} A S$和$\lVert B \rVert_\infty \le 1$。对于$E$中的块$E_1, \dots, E_k$，设$W_i = \sum_l (S^{-1})_{il} E_l$和$\lVert E \rVert = \max_i \lvert W_i \rvert$。这是一个范数，而$\mathcal{A} E$的块为$W$提供了新的块$\sum_l B_{il} W_l$。所以
$$ \lVert \mathcal{A} E \rVert = \max_i \Big\lvert \sum_l B_{il} W_l \Big\rvert \le \max_i \sum_l \lvert B_{il} \rvert \, \lVert E \rVert \le \lVert E \rVert . $$
范数等价于 $\max_i \lvert E_i \rvert$：存在 $c_1, c_2 > 0$，仅依赖于 $S$，满足 $c_1 \max_i \lvert E_i \rvert \le \lVert E \rVert \le c_2 \max_i \lvert E_i \rvert$。

设 $a_n = \lVert E_n \rVert$ 和 $b = \max_j \lvert \beta_j \rvert$。则 $a_{n + 1} \le a_n + c_2 \lvert \psi_n \rvert$。误差 $e_n, \dots, e_{n + k - 1}$ 是 $E_n$ 的块，而 $e_{n + k}$ 是 $E_{n + 1}$ 的块，所以
$$ \lvert \psi_n \rvert \le h b L \big( k a_n + a_{n + 1} \big)/c_1 + \lvert \tau_{n + k} \rvert . $$
由$\Lambda_0 = c_2 b L k / c_1$得$(1 - h \Lambda_0) a_{n + 1} \le (1 + h \Lambda_0) a_n + c_2 \lvert \tau_{n + k} \rvert$。对$h \Lambda_0 \le \frac{1}{2}$，$(1 + h \Lambda_0)/(1 - h \Lambda_0) \le 1 + 4 h \Lambda_0$且$1/(1 - h \Lambda_0) \le 2$，所以
$$ a_{n + 1} \le (1 + h \Lambda) a_n + 2 c_2 \max_m \lvert \tau_m \rvert , \qquad \Lambda = 4 \Lambda_0 . $$
离散格罗瓦尔引理@eq:osm-gronwall给出，对于$t_n \le T$，
$$ \lvert e_n \rvert \le \frac{a_n}{c_1} \le \frac{c_2}{c_1} e^{\Lambda (T - t_0)} \max_{j < k} \lvert e_j \rvert + \frac{2 c_2}{c_1 \Lambda} \big( e^{\Lambda (T - t_0)} - 1 \big) \max_m \frac{\lvert \tau_m \rvert}{h} . $$ {#eq:lmm-global-bound}
第一项由初始值的假设趋于 0。由@prop:lmm-consistency，$\lvert \tau_m \rvert / h \le c \, \omega(kh) \to 0$。因此该方法收敛。$\square$

## 收敛阶数

这个估计@eq:lmm-global-bound不止给出收敛性。若局部误差为$O(h^{p + 1})$，则它们在$(T - t_0)/h$步上累加为$O(h^{p})$。

::: theorem thm:lmm-order-convergence (收敛阶数) {lean="none: the proof is long: it needs the bounded powers of the companion matrix and a discrete Gronwall bound"}
设方法@eq:lmm-method是零稳定的，且阶数为$p \ge 1$，解$y$属于$C^{p + 1}[t_0, T]$，且初始值满足$\max_{j < k} \lvert y(t_j) - y_j \rvert \le C_0 h^{p}$。则存在$C$和$h_0 > 0$使得
$$ \max_{t_n \le T} \lvert y(t_n) - y_n \rvert \le C h^{p} \qquad (0 < h \le h_0) . $$
:::

::: proof
将$y(t_n + jh)$展开到$p$阶，将$y'(t_n + jh)$展开到$p - 1$阶，余项按泰勒定理写出。由$C_0 = \dots = C_p = 0$，余项之前各项相消，且$\lvert \tau_m \rvert \le C' h^{p + 1}$，其中$C'$是$\max \lvert y^{(p + 1)} \rvert$的常数倍。把它和$\max_j \lvert e_j \rvert \le C_0 h^{p}$代入@eq:lmm-global-bound。
:::

所以，阶为$p$的零稳定方法的全局误差为$O(h^{p})$，与一步法相同（@thm:osm-convergence），这解释了@fig:lmm-adams-errors中测得的斜率。因子$c_2/c_1$是$S$的条件数。当$A$的幂很大时它很大，如@fig:lmm-companion-powers中的 BDF6；这时起始误差和局部误差在稳定下来之前可能被放大。

::: pitfall pit:lmm-start-errors
定理要求起始误差为$O(h^{p})$。阶为$p$的方法若用较低精度的值启动，仍然收敛，但收敛阶只等于起始值的阶。在@fig:lmm-adams-errors中，起始值由同样步长的经典龙格-库塔法给出，其精度足以达到$p \le 4$。
:::

::: check chk:lmm-equivalence
1. 为何零稳定性必要性的证明使用$\sqrt{h} \, x_n$而非$x_n$作为初始值？
2. 在充分性证明中，零稳定性用于何处，一致性用于何处？
3. 一个三阶零稳定方法当$h = 0.02$时全局误差为$8 \cdot 10^{-6}$。估计$h = 0.01$时的误差。
:::
