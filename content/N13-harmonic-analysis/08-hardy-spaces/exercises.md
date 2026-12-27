---
title: 练习
---

::: exercise exr:hhs-which {level=1}
哪些在直线上定义的函数是$H^1$原子？$f_1 = 1_{[0, 1)} - 1_{[1, 2)}$、$f_2(x) = \frac x2 \, 1_{[-1, 1]}(x)$、$f_3 = \frac12 \, 1_{[0, 1)}$、$f_4 = \frac14 (1_{[0, 1)} - 1_{[3, 4)})$。
:::

::: exercise exr:hhs-scaling {level=1}
设$f \in H^1(\mathbb{R}^n)$，$r > 0$，$h \in \mathbb{R}^n$和$g(x) = f(rx - h)$。证明$\lVert g \rVert_{H^1} = r^{-n} \lVert f \rVert_{H^1}$。
:::

::: exercise exr:hhs-integral {level=1}
证明对于$f \in H^1(\mathbb{R}^n)$，$\int f \, dx = 0$成立。哪些$f \in H^1$满足$f \ge 0$？对于哪些$c$，$1_{[0, 2]} - c \, 1_{[0, 1]}$在$H^1(\mathbb{R})$中？
:::

::: exercise exr:hhs-constant {level=1}
设$f = 1_{[0, 1)} - 1_{[1, 2)}$。对于哪些$c \in \mathbb{C}$，$cf$是一个原子？证明$\lVert f \rVert_{H^1} = 2$。
:::

::: exercise exr:hhs-bounded {level=2}
设$f$有界，且在立方体$Q$外为$0$，并满足$\int f = 0$。证明$f \in H^1$和$\lVert f \rVert_{H^1} \le |Q| \, \lVert f \rVert_\infty$。将此界与$1_{[0, 1)} - 1_{[N, N+1)}$在@ex:hhs-telescoping中的界进行比较。
:::

::: exercise exr:hhs-tail {level=2}
设对于$x > e$，$f(x) = \frac{1}{x \log^2 x}$；在$[0, 1]$上，$f = -1$；其余情形下，$f = 0$。证明$f \in L^1(\mathbb{R})$、$\int f = 0$和$f \notin H^1(\mathbb{R})$。
:::

::: exercise exr:hhs-fourier {level=2}
证明对于$f \in H^1(\mathbb{R}^n)$，$\hat f$连续且满足$\hat f(0) = 0$。对于$\xi_0 \ne 0$，求满足$\hat f(\xi_0) \ne 0$的$f \in H^1(\mathbb{R}^n)$。
:::

::: exercise exr:hhs-two-blocks {level=2}
设$N \ge 1$为一个实数。证明$\lVert 1_{[0, 1)} - 1_{[N, N+1)} \rVert_{H^1} \le 2 + 2 \log_2 (N + 1)$。
:::

::: exercise exr:hhs-l2-atoms {level=2}
证明@prop:hhs-l2-atoms。
:::

::: exercise exr:hhs-hardy-inequality {level=3}
证明Hardy不等式：对于$f \in H^1(\mathbb{R})$，我们有$\int_{\mathbb{R}} \frac{|\hat f(\xi)|}{|\xi|} \, d\xi \le (\pi + \sqrt2) \, \lVert f \rVert_{H^1}$。
:::

::: exercise exr:hhs-llogl {level=3}
设$f \in L^1(\mathbb{R}^n)$在某个球外为$0$，且满足$\int f = 0$；又设$|f| \log^+ |f|$可积。证明$f \in H^1(\mathbb{R}^n)$。
:::

::: exercise exr:hhs-positive {level=3}
设$f \in H^1(\mathbb{R}^n)$，且在球$B_R(z)$上$f \ge 0$。证明对每个$R' < R$，$f \log^+ f$在$B_{R'}(z)$上可积。用$M_\Phi f$（其中$\Phi \ge 0$）来估计$f$在小球上的平均值。
:::

::: exercise exr:hhs-not-reflexive {level=3}
设$a_j = \frac j2 \operatorname{sgn}(x) \, 1_{\{|x| < 1/j\}}$。证明$(a_j)$的任何子列在$H^1(\mathbb{R})$中都不弱收敛。由此得出$H^1(\mathbb{R})$不是自反空间。
:::

::: exercise exr:hhs-poincare-cubes {level=3}
证明将@lem:hhs-poincare中的球换成立方体$Q$、将$t$换成$\ell(Q)$时的结论。
:::

::: exercise exr:hhs-riesz-higher {level=4 source=feffermanstein1972}
1. 设$A$是实对称矩阵，有$n + 1$行，迹为$0$；设$e$是单位向量。证明$|Ae|^2 \le \frac{n}{n+1} \lVert A \rVert^2$，其中$\lVert A \rVert^2$是矩阵各元素平方之和。
2. 设$h$是实值函数，且在$\mathbb{R}^{n+1}$的一个开集上调和，并满足$F = \nabla h$。证明对于$q \ge \frac{n-1}{n}$，当$F \ne 0$时$\Delta |F|^q \ge 0$成立。
3. 设 $n \ge 2$，设 $f \in L^1 \cap L^2(\mathbb{R}^n)$为实数且满足 $R_1 f, \dots, R_n f \in L^1$。证明 @eq:hhs-riesz中的第一个不等式。
:::

::: exercise exr:hhs-latter {level=4 source=latter1978}
设$0 < p \le 1$，$f \in L^1(\mathbb{R}^n)$，且$\mathcal{G} f \in L^p$。证明在分布意义下$f = \sum_j c_j a_j$，其中$\int a_j = 0$；$a_j = 0$在立方体$Q_j$外成立；$|a_j| \le |Q_j|^{-1/p}$和$\sum_j |c_j|^p \le C \lVert \mathcal{G} f \rVert_p^p$。对于哪些$p$，对所有这样的函数$a$，$\lVert \mathcal{G} a \rVert_p$都一致有界？
:::

::: exercise exr:hhs-compute {level=2 compute=true}
计算$\lVert Hf_N \rVert_1$在$N = 1, 10, \dots, 10^6$（其中@alg:hhs-hilbert-l1）时的值。利用$F$求出范数中来自$|x| > 2N$的部分，并求它当$N \to \infty$时的极限。增长出现在哪里？
:::

::: exercise exr:hhs-lean {level=2 lean=true}
设$\mu$为一个测度，设$a_1, \dots, a_m$可积，且满足$\int a_j \, d\mu = 0$与$\int |a_j| \, d\mu \le 1$。在Lean中证明$\sum_j c_j a_j$的积分是$0$，且其在$L^1$中的范数至多为$\sum_j |c_j|$。在Mathlib中，不可积函数的积分是$0$。能否省略“可积”一词？
:::

::: lean exr:hhs-lean
:::

## 谈谈它

- 向朋友解释，为什么$\lVert f_N \rVert_{H^1}$的增长像$\log N$，而不像$N$。
- 本章何处由原子的界推出$H^1$的界？每次我们使用哪一个第二个事实？
- 项目：取一张灰度图像的一行，减去它的平均值，然后用@alg:hhs-atoms求它的二进原子。哪些原子位于物体的边缘？
