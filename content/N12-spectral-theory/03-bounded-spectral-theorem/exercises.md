---
title: 练习
---

::: exercise exr:spbd-diagonal-matrix {level=1}
设$D = \operatorname{diag}(d_1, \dots, d_n)$，其中$d_j$是实数，不必互异。证明$x$的谱测度为$\sum_j |x_j|^2 \delta_{d_j}$。对$D = \operatorname{diag}(0, 1, 1, 3)$，描述所有满足$\mu_x = \frac12 (\delta_1 + \delta_3)$的单位向量$x$，并计算它们的$E([1, 2]) x$。
:::

::: exercise exr:spbd-reflection {level=1}
设$R$是自伴算子，满足$R^2 = I$，$R \ne \pm I$。证明$\sigma(R) = \{-1, 1\}$和$E(\{1\}) = \frac12 (I + R)$。对$(R u)(t) = u(-t)$在$L^2(\mathbb{R})$上的情形，求$u = \chi_{[0, 1]}$的谱测度。
:::

::: exercise exr:spbd-square-root {level=1}
设$A$是自伴算子，对所有$x$有$\langle x, A x \rangle \ge 0$。用$f(t) = \sqrt t$通过 Borel 演算在$\sigma(A)$上定义$\sqrt A = f(A)$。证明$\sqrt A$是自伴算子，满足$\langle x, \sqrt A x \rangle \ge 0$和$(\sqrt A)^2 = A$，并且它是@prop:gelf-square-root的平方根。用$\mu_x$表示$\sqrt A$处$x$的谱测度。
:::

::: exercise exr:spbd-multiplication-measure {level=1}
设$g(t) = t^2$，令$M_g$作用于$L^2[0, 1]$。求$u = 1$的谱测度、对$M_g$的$u(t) = t$的谱测度，以及投影$E([0, \frac14])$。
:::

::: exercise exr:spbd-pvm-integral {level=2}
证明@prop:spbd-pvm-integral。先对简单函数$s$定义$\int s \, dE = \sum_j c_j E(\Omega_j)$，并证明它不依赖于$s$的表示，它是线性的且满足乘法性，并且$\lVert (\int s \, dE) x \rVert^2 = \int |s|^2 \, d\mu^E_x$。然后取一致极限。
:::

::: exercise exr:spbd-support {level=2}
证明@prop:spbd-support。对第一部分，利用命题后的提示证明$\lambda \in \sigma(A)$位于支撑集中。然后利用$E((\lambda - \frac1n, \lambda + \frac1n))$的值域中的单位向量，证明支撑集中的点$\lambda$是近似特征值。
:::

::: exercise exr:spbd-semicircle {level=2}
在$\ell^2(\mathbb{N})$上，取$\mathbb{N} = \{1, 2, \dots\}$，令$(A u)(n) = 2 u(n) - u(n + 1) - u(n - 1)$，且$u(0) = 0$。证明$(U u)(\theta) = \sum_n u(n) \sqrt 2 \sin n\theta$是从$\ell^2(\mathbb{N})$到$L^2((0, \pi), d\theta / \pi)$的酉算子，并且$U A U^{-1}$是乘以$2 - 2 \cos \theta$。由此推出$\delta_1$的谱测度在$[0, 4]$上有密度$\frac{1}{2\pi} \sqrt{\lambda (4 - \lambda)}$，即半圆律，并对$k \le 3$验证其矩$1, 2, 5, 14$与$\langle \delta_1, A^k \delta_1 \rangle$一致。
:::

::: exercise exr:spbd-arcsine-moments {level=2}
用积分证明@eq:spbd-central-binomial：代入$\lambda = 4 \sin^2 \varphi$，并使用 Wallis 公式$\int_0^{\pi/2} \sin^{2k} \varphi \, d\varphi = \frac{\pi}{2} \binom{2k}{k} 4^{-k}$。同时检验反正弦密度的总质量为$1$。
:::

::: exercise exr:spbd-multiplicity {level=2}
证明$M_x$在$L^2[0, 1]$上有循环向量$1$。证明$M_x \oplus M_x$在$L^2[0, 1] \oplus L^2[0, 1]$上没有循环向量：对$(f, g)$，向量$(\overline{g}, -\overline{f})$与每个$p(A)(f, g)$正交。由此推出这两个算子有相同的谱和相同的谱类型，但不酉等价。
:::

::: exercise exr:spbd-spectrum-supports {level=3}
证明$\sigma(A)$是测度$\mu_x$、$x \in \mathcal{H}$的支撑之并的闭包。证明若$\mathcal{H}$可分，则存在一个$x$，其支撑是$\sigma(A)$的全部。并举出一个不存在循环向量$x$的例子。
:::

::: exercise exr:spbd-cantor-singular {level=3}
设$\mu_c$为康托测度，其分布函数是康托函数$F$。证明$\mu_c$无原子，因为$F$连续；并且康托集的$\mu_c$为$1$，其勒贝格测度为$0$。由此推出，在$L^2(\mu_c)$上乘以$x$的算子具有纯奇异连续谱，谱等于康托集。
:::

::: exercise exr:spbd-rank-one {level=3}
设$B_c u = x u + c \langle 1, u \rangle 1$在$L^2[0, 1]$上，其中$c \ne 0$是实数，如@ex:spbd-rank-one中那样。证明$B_c$是自伴的，且在$[0, 1]$中没有特征值。证明它在$[0, 1]$之外恰好有一个特征值，对$c$的两个符号都由@ex:spbd-rank-one的公式给出，并且$1$的谱测度在那里有一个质量为$\lambda (\lambda - 1) / c^2$的原子。
:::

::: exercise exr:spbd-normal-parts {level=3}
不依赖@thm:gelf-functional-calculus，由相互交换的自伴部分$B = \frac12 (T + T^*)$和$C = \frac{1}{2i} (T - T^*)$证明@thm:spbd-normal。证明每个$E_B(\Omega)$与每个$E_C(\Omega')$交换。把$\sigma(B)$和$\sigma(C)$划分为直径很小的 Borel 集$\Omega_i$和$\Omega'_j$，选取$(s_i, t_j) \in \Omega_i \times \Omega'_j$，并证明对每个$f \in C(\sigma(B) \times \sigma(C))$，和式$\sum_{i, j} f(s_i, t_j) E_B(\Omega_i) E_C(\Omega'_j)$在范数下收敛。然后应用@thm:spbd-borel-calculus后的注记。
:::

::: exercise exr:spbd-powers {level=3}
设$A$是自伴算子，且$\sigma(A) \subseteq [0, 1]$。证明$A^n \to E(\{1\})$强收敛，并且当且仅当$1$不是$\sigma(A)$的极限点时，收敛是范数收敛。$M_x$在$L^2[0, 1]$上和投影的极限分别是什么？
:::

::: exercise exr:spbd-von-neumann {level=4 source=vonneumann1930}
冯·诺依曼通过无界自伴算子$A$的凯莱变换$V = (A - i)(A + i)^{-1}$证明了谱定理。由@prop:sadj-cayley，$V$是酉算子，$1 - V$是单射，值域为$D(A)$，且$A = i (1 + V)(1 - V)^{-1}$。设$F$为$V$的投影值测度，令$E(\Omega) = F(\{ z \in \mathbb{T} \setminus \{1\} : i (1 + z)/(1 - z) \in \Omega \})$。证明$F(\{1\}) = 0$，$E$是$\mathbb{R}$上的投影值测度，并且对$x \in D(A)$，$\langle x, A x \rangle = \int \lambda \, d\mu^E_x(\lambda)$。
:::

::: exercise exr:spbd-riesz-monotone {level=4 source=riesznagy1955}
黎斯（Riesz）没有使用测度就构造了谱投影。设$A$是自伴算子。先证明：自伴算子的递减序列$S_1 \ge S_2 \ge \dots \ge 0$强收敛。对$t \in \mathbb{R}$，选取多项式$p_n$，使其在$\sigma(A)$上递减趋于$\chi_{(-\infty, t]}$，并令$E(t)$是$p_n(A)$的强极限。证明$E(t)$是一个与选取无关的投影，并且它关于$t$单调递增且右连续。最后证明$A$是当网格趋于$0$时和式$\sum_j \lambda_j (E(t_j) - E(t_{j-1}))$的范数极限。
:::

::: exercise exr:spbd-moments-compute {level=2 compute=true}
对$k \le 30$，计算向量$v_k = A^k\delta_0$，其中$A$是$-\Delta$在窗口$\{-31, \dots, 31\}$上的矩阵：每一步应用一次$A$，分别在 64 位整数和浮点数下进行。验证整数值满足$v_k(0) = \binom{2k}{k}$。找出第一个使浮点向量的某个分量出错的$k$，并解释为什么这个$k$与每一步中三个项相加的次序无关。
:::

::: exercise exr:spbd-lean-real-spectrum {level=2 lean=true}
在 Mathlib 中，`IsSelfAdjoint.mem_spectrum_eq_re`表明：C*-代数中自伴元素谱中的点$z$满足$z = \operatorname{Re} z$。在复希尔伯特空间上的有界算子`H →L[ℂ] H`的情形下，对$A$用 Lean 语言陈述这一结论，并推出谱中每个点的虚部为$0$。
:::

## 谈谈它

- 一个矩阵在特征向量构成的基底下是对角矩阵。解释一下$M_x$和$-\Delta$是如何在投影$E(\Omega)$、乘法形式以及@eq:spbd-riemann的和的意义下成为对角矩阵的。
- 讨论为什么@thm:spbd-borel-calculus的第 3 部分中的博雷尔演算需要强收敛，以及改用算子范数收敛会出什么问题。
- $M_x \oplus M_x$的谱等于$M_x$的谱。讨论除了谱之外，还有哪些数据能确定一个自伴算子到酉等价为止。
- 项目：对$\{-n, \dots, n\}$上$-\Delta$的矩阵，用随机单位向量运行 Lanczos 过程，观察当$N$增大时，高斯节点如何填满$[0, 4]$。
