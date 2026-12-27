---
title: 高阶混合
---

Sz‌emerédi 定理要求在同一个集合中找出点$x, T^n x, T^{2n} x, \dots$，即同时取多个时刻。在弱混合系统中，我们求出这类乘积的平均值。所用的工具通过差来控制一个向量序列的平均值。

::: lemma lem:wmx-van-der-corput (范德科普特)
设$H$是希尔伯特空间，$(u_n)_{n \ge 0}$是$H$中的序列，满足$\lVert u_n \rVert \le C$。对$h \ge 0$，令$\gamma_h$为$\big\lvert \frac1N \sum_{n<N} \langle u_{n+h}, u_n \rangle \big\rvert$当$N \to \infty$时的上极限。若当$L \to \infty$时$\frac1L \sum_{h<L} \gamma_h \to 0$，则当$N \to \infty$时$\big\lVert \frac1N \sum_{n<N} u_n \big\rVert \to 0$。
:::

这就是**范德科普特差引理**。

::: proof
固定$L \ge 1$，并令$v_n = \frac1L \sum_{h<L} u_{n+h}$。若把$u_n$的任意$N$个连续项之和移动$h$位，变化至多为$2hC$。因此$\frac1N \sum_{n<N} u_n$与$\frac1N \sum_{n<N} v_n$之差至多为$2LC / N$。由范数平方的凸性，
$$ \Big\lVert \frac1N \sum_{n<N} v_n \Big\rVert^2 \le \frac1N \sum_{n<N} \lVert v_n \rVert^2 = \frac{1}{L^2} \sum_{h, h' < L} \frac1N \sum_{n<N} \langle u_{n+h}, u_{n+h'} \rangle . $$
设$h \ge h'$。除去至多为$2 h' C^2 / N$的误差，内层平均值是$\frac1N \sum_{n<N} \langle u_{n+h-h'}, u_n \rangle$，其模的上极限为$\gamma_{h-h'}$。当$h < h'$时，取复共轭。对每个$h'$，差$\lvert h - h' \rvert = j$至多出现两次，因此
$$ \limsup_{N \to \infty} \Big\lVert \frac1N \sum_{n<N} u_n \Big\rVert^2 \le \frac{1}{L^2} \sum_{h, h' < L} \gamma_{\lvert h - h' \rvert} \le \frac{2}{L} \sum_{j<L} \gamma_j . $$ {#eq:wmx-vdc}
左边与$L$无关。令$L \to \infty$。
:::

::: theorem thm:wmx-multiple (若干次幂的平均值)
设$T$是弱混合的，无论是否可逆；设$k \ge 1$，设$f_1, \dots, f_k$是有界可测函数。则在$L^2(\mu)$中
$$ \frac1N \sum_{n=0}^{N-1} (f_1 \circ T^n)(f_2 \circ T^{2n}) \cdots (f_k \circ T^{kn}) \to \int f_1 \, d\mu \int f_2 \, d\mu \cdots \int f_k \, d\mu . $$ {#eq:wmx-multiple}
:::

::: proof
我们对 $k$ 进行归纳。$k = 1$ 的情形是 @thm:bkh-von-neumann，因为 $T$ 是遍历的。设 $k \ge 2$。

*约化。* 设 $a_j = \int f_j \, d\mu$ 和 $g_j = f_j - a_j$。逐一替换各因子，得到
$$ \prod_{j=1}^{k} f_j \circ T^{jn} - \prod_{j=1}^{k} a_j = \sum_{i=1}^{k} \Big( \prod_{j<i} a_j \Big) \, (g_i \circ T^{in}) \prod_{j>i} f_j \circ T^{jn} . $$
右边每一项都是同样形式的乘积，其第$i$个因子的积分是$0$。因此，只需证明：若对某个$i$有$\int f_i \, d\mu = 0$，则@eq:wmx-multiple中的平均趋于$0$。

*差值。* 设 $u_n = \prod_j f_j \circ T^{jn}$。这些函数都以 $\prod_j \lVert f_j \rVert_\infty$ 为界。对 $h \ge 0$，设 $F_j = (f_j \circ T^{jh}) \, \overline{f_j}$。那么 $\langle u_{n+h}, u_n \rangle$ 是 $\prod_j F_j \circ T^{jn}$ 的积分。这个函数是 $\big( F_1 \prod_{j \ge 2} F_j \circ T^{(j-1)n} \big) \circ T^n$，而 $T^n$ 保持 $\mu$ 不变，所以
$$ \langle u_{n+h}, u_n \rangle = \int F_1 \, (F_2 \circ T^n) (F_3 \circ T^{2n}) \cdots (F_k \circ T^{(k-1)n}) \, d\mu . $$ {#eq:wmx-differences}
现在有$k - 1$个因子依赖于$n$。对$F_2, \dots, F_k$用归纳假设，并与$\overline{F_1}$作内积，得$\frac1N \sum_{n<N} \langle u_{n+h}, u_n \rangle \to \prod_{j} \int F_j \, d\mu$，所以$\gamma_h = \prod_{j} \lvert \langle U^{jh} f_j, f_j \rangle \rvert$。

*结论。* 设 $b_m = \lvert \langle U^m f_i, f_i \rangle \rvert$。则 $\gamma_h \le C' b_{ih}$，其中常数为 $C' = \prod_{j \ne i} \lVert f_j \rVert_\infty^2$。由 @eq:wmx-weak-functions 和 $\int f_i \, d\mu = 0$ 可知，$b_m$ 的平均值趋于 $0$。数字 $ih$ 中满足 $h < L$ 的属于 $m < iL$，因此 $b_{ih}$ 在 $h < L$ 上的平均值至多是 $i$ 倍的 $b_m$ 在 $m < iL$ 上的平均值，并趋于 $0$。所以 @lem:wmx-van-der-corput 给出 $\frac1N \sum_{n<N} u_n \to 0$。
:::

取 $f_1 = \dots = f_k = 1_A$ 与 $1_A$ 的内积。在弱混合系统中
$$ \frac1N \sum_{n=0}^{N-1} \mu(A \cap T^{-n}A \cap \dots \cap T^{-kn}A) \to \mu(A)^{k+1} . $$ {#eq:wmx-szemeredi}
所以若$\mu(A) > 0$，则$A$中有某一点经过$n, 2n, \dots, kn$步回到$A$，其中$n \ge 1$取某个值。第11章对所有系统证明这一点，并由此推出塞迈雷迪定理。对@eq:wmx-multiple来说，遍历系统不够。对$R_\alpha$，$f_1 = e_2$和$f_2 = e_{-1}$的每一项都是$e_{2}(x + n\alpha) e_{-1}(x + 2n\alpha) = e_1(x)$，所以极限是$e_1$，不是$0$。

::: definition def:wmx-order-k (k阶混合)
设 $k \ge 2$。若对所有 $A_1, \dots, A_k \in \mathcal{B}$，当所有间隙 $n_2, n_3 - n_2, \dots, n_k - n_{k-1}$ 都趋于无穷时都有 $\mu(A_1 \cap T^{-n_2}A_2 \cap \dots \cap T^{-n_k}A_k) \to \mu(A_1) \cdots \mu(A_k)$，则称该系统是 **k阶混合** 的。
:::

$2$阶混合。倍增映射和伯努利移位都是任意阶混合的（@exr:wmx-doubling-orders）。目前没人知道有是混合、但不是$3$阶混合的系统。OpenAI 一篇日期为 2026 年 9 月 23 日的预印本声称，每个混合系统都是各阶混合的 [@openai2026ai]。撰写本章时它尚未经过同行评审，本章也没有用到它。

::: check chk:wmx-orders
1. 设$H = \mathbb{C}$和$u_n = e^{2 \pi i n^2 \alpha}$，其中$\alpha$为无理数。对$h \ge 1$求$\gamma_h$。@lem:wmx-van-der-corput关于$n^2 \alpha \bmod 1$说明了什么？
2. 为$k = 2$写出@eq:wmx-differences并验证它。
:::
