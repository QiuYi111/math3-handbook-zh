---
title: 有限变差过程
---

本章及全书中的$(\Omega, \mathcal{F}, \mathbb{P})$是一个概率空间，配备一个满足通常条件（@def:ctm-usual-conditions）的滤子$(\mathcal{F}_t)_{t \ge 0}$。适应指适应于该滤子。当每条路径都连续时，称过程为连续过程。两个过程若不可区分，则视为相等；随机变量之间的相等关系在几乎必然意义下成立。

::: definition def:qvs-finite-variation (有限变差过程)
一个**有限变差过程**是连续适应过程$A$，使得对每个$t$，每条路径$s \mapsto A_s(\omega)$在$[0, t]$上有有界变差（@def:bv-bounded-variation）。它的变差过程是$V_t = V_0^t(A)$，即该路径在$[0, t]$上的总变差（@def:bv-variation）。
:::

变差过程是连续的，因为路径是连续的（@prop:bv-variation-continuous）。它是适应的，因为由@prop:bv-mesh-limit，$V_t$是沿$[0, t]$的$n$等份划分的求和$V(A, \pi_n)$的极限，而每个求和都是$\mathcal{F}_t$-可测的。由 Jordan 分解（@thm:bv-jordan），
$$ A_t - A_0 = A^+_t - A^-_t , \qquad A^\pm_t = \tfrac12 \big( V_t \pm (A_t - A_0) \big) , $$ {#eq:qvs-jordan}
其中$A^+$和$A^-$是连续适应的递增过程，在时刻$0$取值为$0$，且$A^+ + A^- = V$。连续适应的递增过程是有限变差的，且$V_t = A_t - A_0$。

例如，$A_t = \int_0^t B_s \, ds$是有限变差的。其路径具有连续导数$B_t$，所以在$[0, t]$上的变差为$V_t = \int_0^t \lvert B_s \rvert \, ds$，由@prop:bv-lipschitz得出。@fig:qvs-fv-path展示了两者的情况。

::: figure fig:qvs-fv-path {fig=p6-qvs-fv-path width=0.95 panels=2}
(a) 一个布朗路径 $B$ 在 $[0, 1]$ 上。 (b) 过程 $A_t = \int_0^t B_s \, ds$（实线）及其变差过程 $V_t = \int_0^t \lvert B_s \rvert \, ds$（虚线）。$A$ 在 $B > 0$ 处上升，在 $B < 0$ 处下降，而 $V$ 始终以速率 $\lvert B_t \rvert$ 上升。
:::

连续递增过程的每条路径在$[0, \infty)$上定义一个 Lebesgue-Stieltjes 测度（N6，第 3 章），它在$(s, t]$上的质量为$A_t - A_s$，且没有原子。由@eq:qvs-jordan，有限变差的一条路径在每个区间$[0, t]$上定义一个带符号测度$dA = dA^+ - dA^-$。

::: proposition prop:qvs-stieltjes-pathwise (逐条路径的积分)
设$A$为具有有限变差的过程，其变差过程为$V$，设$H$为路径是博雷尔函数的过程，且对所有$t$满足$\int_0^t \lvert H_s \rvert \, dV_s < \infty$。定义
$$ (H \cdot A)_t = \int_0^t H_s \, dA_s = \int_0^t H_s \, dA^+_s - \int_0^t H_s \, dA^-_s , $$ {#eq:qvs-stieltjes}
逐条路径。然后：

1. $\lvert (H \cdot A)_t \rvert \le \int_0^t \lvert H_s \rvert \, dV_s$;
2. $H \cdot A$的每条路径都连续，且在每个$[0, t]$上有有界变差，其中$V_0^t(H \cdot A) \le \int_0^t \lvert H_s \rvert \, dV_s$；
3. 若$H$的每条路径都连续，则对$[0, t]$的网格趋于$0$的任意划分，以及任意$\xi_k \in [t_{k-1}, t_k]$，$(H \cdot A)_t$是求和$\sum_k H_{\xi_k} (A_{t_k} - A_{t_{k-1}})$的极限。所以它是@def:bv-rs-integral的 Riemann-Stieltjes 积分。
:::

::: proof
固定$\omega$。第 1 部分成立，因为$\lvert \int H \, dA^+ - \int H \, dA^- \rvert \le \int \lvert H \rvert \, d(A^+ + A^-)$且$A^+ + A^- = V$。对第 2 部分，测度$dA^\pm$没有原子，所以当$s \to t$时$\int_0^s H \, dA^\pm \to \int_0^t H \, dA^\pm$，由控制收敛定理。沿$[0, t]$的一个划分，对每一段用第 1 部分得$\sum_k \lvert (H \cdot A)_{t_k} - (H \cdot A)_{t_{k-1}} \rvert \le \sum_k \int_{t_{k-1}}^{t_k} \lvert H_s \rvert \, dV_s = \int_0^t \lvert H_s \rvert \, dV_s$。对第 3 部分，沿$\pi$取点$\xi_k$的求和，对$(t_{k-1}, t_k]$上的阶梯函数$H^\pi_s = H_{\xi_k}$，等于$\int_0^t H^\pi \, dA$。$H$的路径在$[0, t]$上一致连续，所以不论点$\xi_k$如何取，当$\lvert \pi \rvert \to 0$时$\sup_s \lvert H^\pi_s - H_s \rvert \to 0$，再由第 1 部分得$\lvert \int_0^t (H^\pi - H) \, dA \rvert \le V_t \sup_s \lvert H^\pi_s - H_s \rvert \to 0$。
:::

$H \cdot A$是适应的吗？这需要的条件比$H$适应更强，因为$(H \cdot A)_t$同时依赖于所有满足$s \le t$的$H_s$。

::: definition def:qvs-progressive (循序可测过程)
过程$H$称为**循序可测过程**，如果对每个$t$，映射$(s, \omega) \mapsto H_s(\omega)$关于$\mathcal{B}([0, t]) \otimes \mathcal{F}_t$可测，其中定义域是$[0, t] \times \Omega$。
:::

循序可测过程是适应的，它的路径是 Borel 函数，因为关于乘积 σ-代数可测的函数的截面都可测。

::: proposition prop:qvs-continuous-progressive (连续过程是循序可测的)
1. 一个连续的适应过程是渐进的。
2. 设$A$是有限变差过程，变差过程为$V$；设$H$是循序可测过程，且对所有$t$$\int_0^t \lvert H_s \rvert \, dV_s < \infty$。则$H \cdot A$是有限变差过程。
:::

::: proof
第一部分是@exr:qvs-progressive。对于第2部分，@prop:qvs-stieltjes-pathwise给出连续性和有限变差，因此只需证明$(H \cdot A)_t$是$\mathcal{F}_t$-可测的。固定$t$，令$\mathcal{D}$为集合$D \in \mathcal{B}([0, t]) \otimes \mathcal{F}_t$的族，其中$\int_0^t \mathbf{1}_D(s, \cdot) \, dA^+_s$是$\mathcal{F}_t$-可测的。当$D = (a, b] \times F$且$F \in \mathcal{F}_t$时，积分是$\mathbf{1}_F \, (A^+_b - A^+_a)$；当$D = \{0\} \times F$时，积分是$0$。这些集合构成一个π-系，它生成$\mathcal{B}([0, t]) \otimes \mathcal{F}_t$。由单调收敛定理，$\mathcal{D}$对递增并集封闭；又对真差封闭，所以它是λ-系。由@thm:salg-pi-lambda，$\mathcal{D}$就是整个乘积σ-代数。由线性性和单调收敛定理，对任意可测的$H \ge 0$，$\int_0^t H_s \, dA^+_s$是$\mathcal{F}_t$-可测的；对$A^-$也同理。把$H = H^+ - H^-$拆开，即得结论。
:::

::: check chk:qvs-finite-variation
1. $t^2 + B_t$、$\max_{s \le t} B_s$和$\int_0^t B_s^2 \, ds$中哪些是有限变差的过程？
2. 对于$A_t = \int_0^t B_s \, ds$，求$\mathbb{E}[V_1]$。
:::
