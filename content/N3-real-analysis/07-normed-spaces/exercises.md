---
title: 练习
---

::: exercise exr:nsp-norms-practice {level=1}
1. 在$[0, 1]$上，对$f(x) = x^3 - x$和$f(x) = \sin(\pi x)$分别求$\lVert f \rVert_\infty$、$\lVert f \rVert_1$和$\lVert f \rVert_{C^1}$。
2. 对数列$x_k = 2^{-k}$，$k \ge 1$，求$\lVert x \rVert_1$、$\lVert x \rVert_2$和$\lVert x \rVert_\infty$。
3. 对于哪些实数$p$，数列$x_k = k^{-p}$属于$\ell^1$、属于$\ell^2$、属于$\ell^\infty$并且属于$c_0$？
:::

::: exercise exr:nsp-uniform-or-not {level=1}
判断$f_n$在给定集合上是否一致收敛，并求点态极限。

1. $f_n(x) = x/n$在$[0, 1]$上，以及在$\mathbb{R}$上。
2. $f_n(x) = nx/(1 + n^2 x^2)$在$[0, 1]$上，以及在$[1, 2]$上。
3. $f_n(x) = \sqrt{x^2 + 1/n^2}$在$\mathbb{R}$上。
4. $\gamma_n(t) = (\cos t, \sin t) + \tfrac1n (\cos nt, \sin nt)$ 对 $[0, 2\pi]$，作为映射到 $\mathbb{R}^2$ 与 $d_2$。
:::

::: exercise exr:nsp-matrix-norms {level=1}
设矩阵$A$的行向量为$(2, -1)$和$(1, 3)$。

1. 对$\mathbb{R}^2$上的范数$\lVert \cdot \rVert_\infty$，按@ex:nsp-operators中的定义求$\lVert A \rVert$。
2. 证明：两边的范数都取$\lVert \cdot \rVert_1$时，矩阵的范数等于其最大列和$\max_j \sum_i |a_{ij}|$。求此范数下的$\lVert A \rVert$。
3. 证明：$\lVert A^2 \rVert \le \lVert A \rVert^2$对两种范数都成立，并比较两边。
:::

::: exercise exr:nsp-integral-operator-norm {level=2}
设$k$在$[a, b]^2$上连续，$T$为@sec:nsp-operators中作用在$C[a, b]$上的积分算子。

1. 若$k \ge 0$，证明$\lVert T \rVert = \max_x \int_a^b k(x, y) \, dy$。取$f = 1$。
2. 求$k(x, y) = x - y$在$[0, 1]^2$上的$\lVert T \rVert$。
3. 一般地，设$x_0$是使$\int_a^b |k(x, y)| \, dy$取得最大值的点，并设$f_\varepsilon(y) = k(x_0, y)/(|k(x_0, y)| + \varepsilon)$。证明$Tf_\varepsilon(x_0) \ge \int_a^b |k(x_0, y)| \, dy - \varepsilon (b - a)$，并推出$\lVert T \rVert = \max_x \int_a^b |k(x, y)| \, dy$。
:::

::: exercise exr:nsp-c0-closed {level=2}
1. 证明$c_0$是$\ell^\infty$的闭子空间。因此$c_0$是 Banach 空间。
2. 证明$c_{00}$在$c_0$中是稠密的：每一个$x \in c_0$都是$c_{00}$的序列的极限。
3. 证明$c_{00}$在$\ell^\infty$中的闭包是$c_0$。求$(1, 1, 1, \dots)$到$c_0$的距离。
:::

::: exercise exr:nsp-dini-fails {level=2}
迪尼定理（@prop:nsp-dini）有四个前提：$K$是紧集，$f_n$是连续的，序列是单调的，且极限函数是连续的。对每一个前提，给出一个反例，其中该前提不成立，其余三个前提成立，但收敛不是一致的。
:::

::: exercise exr:nsp-polynomials-incomplete {level=2}
设$P$为在$[0, 1]$上的多项式空间，配备上确界范数。

1. 证明泰勒多项式 $p_n(x) = \sum_{k \le n} x^k/k!$ 构成 $P$ 中的一个柯西序列，但在 $P$ 中没有极限。
2. 证明对每一个$n$，次数不超过$n$的多项式构成$C[0, 1]$的一个闭子空间。
3. 证明映射$p \mapsto p(2)$在$P$上是线性的，但无界。
:::

::: exercise exr:nsp-power-series-uniform {level=2}
1. 证明$\sum_{n \ge 1} x^n/n^2$在$[-1, 1]$上一致收敛，且其和函数在其上连续。
2. 证明：对每个$r < 1$，导数级数$\sum_{n \ge 1} x^{n-1}/n$在$[-r, r]$上一致收敛。
3. 由此推出，第1部分中的和$f$在$(-1, 1)$上可微，且$f'(x) = \sum_{n \ge 1} x^{n-1}/n$。
:::

::: exercise exr:nsp-volterra {level=2}
设$V$是作用在$C[0, 1]$上的线性映射，具有$(Vf)(x) = \int_0^x f(t) \, dt$。

1. 证明 $|V^k f(x)| \le \lVert f \rVert_\infty \, x^k/k!$，并推导出 $\lVert V^k \rVert \le 1/k!$。
2. 证明级数$S = \sum_k \lambda^k V^k$在$L(C[0, 1])$中对每个实数$\lambda$收敛，尽管$\lVert \lambda V \rVert \ge 1$在$|\lambda| \ge 1$处不成立。
3. 证明 $(I - \lambda V) S = S (I - \lambda V) = I$，其中 $I$ 是恒等映射。因此方程 $f - \lambda V f = g$ 在 $C[0, 1]$ 中恰好有一个解 $f = Sg$。
4. 求 $f$ 对 $g = 1$ 的导数。
:::

::: exercise exr:nsp-lean {level=2 lean=true}
陈述这些事实时使用 Lean 4 和 Mathlib，并用库中的引理为每一项进行证明。Mathlib 用 `E →L[ℝ] F`表示有界线性映射（它称为连续线性映射），用 `‖T‖`表示算子范数。

1. 上界 $\lVert Tx \rVert \le \lVert T \rVert \, \lVert x \rVert$。
2. 若 $\lVert Tx \rVert \le M \lVert x \rVert$ 对所有 $x$ 成立，且 $M \ge 0$，则 $\lVert T \rVert \le M$。
3. 界$\lVert ST \rVert \le \lVert S \rVert \, \lVert T \rVert$是@thm:nsp-bounded-continuous中的结论。
4. 在Banach空间中，绝对收敛的级数收敛（@thm:nsp-absolute-series）。
:::

::: lean exr:nsp-lean
:::

::: exercise exr:nsp-certified-sup-compute {level=2 compute=true}
1. 为@alg:nsp-certified-sup编写一个程序。用它在$[0, 1]$上检验$x^n (1 - x)$，该函数的最大值为$n^n/(n + 1)^{n+1}$，Lipschitz 常数为$2n + 1$。
2. 编写一个自适应版本：只有当某个单元的上界超过目前最佳值且超出量大于容差$\tau$时，才分裂该单元。比较两个版本在$n = 20$和$\tau = 10^{-6}$两种情形下所需的$f$的值个数。
3. 使用程序求出级数@ex:nsp-cosine-series和$n = 2, 5, 10$的$\lVert s_n - f \rVert_\infty$，并与尾项$t_n$比较。
:::

::: exercise exr:nsp-absolute-series {level=3}
证明@thm:nsp-absolute-series的逆命题。设$V$是每个绝对收敛级数都收敛的赋范空间，设$(x_n)$是$V$中的一个柯西序列。

1. 选取$n_1 < n_2 < \dots$，使得对所有$m \ge n_j$都有$\lVert x_m - x_{n_j} \rVert < 2^{-j}$。
2. 证明级数$\sum_j (x_{n_{j+1}} - x_{n_j})$绝对收敛，并由此推得子列$(x_{n_j})$收敛。
3. 结合@prop:cmpl-cauchy-bounded得出结论：$(x_n)$收敛。
4. 利用这一结果，给出$\ell^1$完备的第二种证明。
:::

::: exercise exr:nsp-norms-induction {level=3}
本题不用紧性，而对维数归纳来证明@prop:nsp-norms-equivalent。设$\lVert \cdot \rVert$是空间$V$上的范数，基为$e_1, \dots, e_n$，并假设命题在维数$n - 1$时成立。

1. 设$Y$为$e_1, \dots, e_{n-1}$的所有线性组合构成的子空间。证明$Y$配备范数$\lVert \cdot \rVert$后是完备的，因而在$V$中是闭的。
2. 设$\delta$为$e_n$到$Y$的距离。证明$\delta > 0$，且对$y \in Y$和$c \in \mathbb{R}$有$\lVert y + c e_n \rVert \ge |c| \delta$。
3. 推导出$\lVert y \rVert \le (1 + \lVert e_n \rVert/\delta) \lVert y + c e_n \rVert$，并完成$\lVert x \rVert \ge a \lVert x \rVert_1$的证明。
:::

::: exercise exr:nsp-dual-c0 {level=3}
取值于$V \to \mathbb{R}$的有界线性映射称为有界线性泛函。设序列$e_k$在第$k$位为$1$，其余各位为$0$。

1. 对$a \in \ell^1$，令$\varphi_a(x) = \sum_k a_k x_k$对每个$x \in c_0$成立。证明$\varphi_a$是$c_0$上的有界线性泛函，且$\lVert \varphi_a \rVert = \lVert a \rVert_1$。
2. 设$\varphi$是$c_0$上的有界线性泛函，并令$a_k = \varphi(e_k)$。取序列$(\pm 1, \dots, \pm 1, 0, 0, \dots)$，即$a_1, \dots, a_n$的符号序列，用$\varphi$作用在它上面，并证明$\sum_k |a_k| \le \lVert \varphi \rVert$。
3. 证明 $\varphi = \varphi_a$。利用 @exr:nsp-c0-closed 和 $\varphi$ 的连续性。
:::

::: exercise exr:nsp-riesz-best {level=3}
1. 设$Y$是赋范空间$V$的有限维子空间，且$v \in V$。证明存在$y_0 \in Y$，使得$\lVert v - y_0 \rVert = \inf_{y \in Y} \lVert v - y \rVert$。由此推出：当$Y$有限维且$Y \ne V$时，Riesz 引理成立，常数为$\theta = 1$。
2. 设$\varphi$是$V$上的有界线性泛函，且$\varphi \ne 0$，令$Y = \{ x : \varphi(x) = 0 \}$。证明$Y$是闭集，并且从$x$到$Y$的距离为$|\varphi(x)|/\lVert \varphi \rVert$。
3. 在$c_0$上定义$\varphi(x) = \sum_k 2^{-k} x_k$。利用@exr:nsp-dual-c0和第2部分，证明不存在满足$\lVert x \rVert_\infty = 1$且到$Y$距离为$1$的$x \in c_0$。因此当$\theta = 1$时 Riesz 引理不成立。
:::

::: exercise exr:nsp-power-series-trace {level=3}
1. 设$f_n$在$[a, b]$上连续，且$(f_n)$在$(a, b)$上一致柯西。证明$(f_n)$在$[a, b]$上一致柯西。
2. 设$\sum a_n x^n$在$(-1, 1)$上一致收敛。证明$\sum a_n$与$\sum (-1)^n a_n$收敛，且该级数在$[-1, 1]$上一致收敛。
3. 证明$\sum x^n/n$在$[0, 1)$上不一致收敛，且$\sum (-1)^n x^n/n$在$[0, 1]$上一致收敛。
:::

::: exercise exr:nsp-parallelogram {level=4 source=jordanvonneumann1935}
当对称双线性型$\langle \cdot, \cdot \rangle$满足$\lVert x \rVert^2 = \langle x, x \rangle$，且对所有$x \ne 0$都有$\langle x, x \rangle > 0$时，范数来自内积。Jordan 和 von Neumann 于1935年证明：范数来自内积，当且仅当它满足平行四边形法则。
$$ \lVert x + y \rVert^2 + \lVert x - y \rVert^2 = 2 \lVert x \rVert^2 + 2 \lVert y \rVert^2 . $$

1. 证明一个由内积产生的范数满足该法则。
2. 证明$\ell^1$、$\ell^\infty$和$C[0, 1]$的范数不满足这一性质。检验$e_1$、$e_2$，以及两个支撑集不相交的函数。
3. 设该性质成立，并令$\langle x, y \rangle = \tfrac14 \big( \lVert x + y \rVert^2 - \lVert x - y \rVert^2 \big)$。证明$\langle x, x \rangle = \lVert x \rVert^2$，且该形式是对称的。
4. 将该性质分别用于数对$(x + y, z)$和$(x - y, z)$，相减后可证明$\langle x + z, y \rangle + \langle x - z, y \rangle = 2 \langle x, y \rangle$。由此推出$\langle x + x', y \rangle = \langle x, y \rangle + \langle x', y \rangle$。
5. 先对整数$c$推导$\langle c x, y \rangle = c \langle x, y \rangle$，再对有理数$c$推导，最后通过连续性对实数$c$推导。
:::

::: exercise exr:nsp-riesz-compact {level=4 source=riesz1918}
Riesz 于1918年证明了后来以他命名的引理，用来研究$C[a, b]$中的方程$x - Tx = y$，其中$T$把单位球映射到紧集。设$V$为赋范空间，$T \in L(V)$，并设$T(\{ x : \lVert x \rVert \le 1 \})$的闭包是紧集。

1. 证明$N = \{ x : Tx = x \}$是$V$的一个闭子空间。
2. 证明$N$的闭单位球包含于$T$作用在单位球上的像的闭包中，并且它是紧致的。
3. 证明$N$是有限维的。
4. 证明在无限维赋范空间中，恒等映射不会将单位球映射到紧集。
:::
