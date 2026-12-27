---
title: 答案与解法
---

## 自我检测

::: answer chk:spbd-opening
1. $A \delta_0 = 2 \delta_0 - \delta_1 - \delta_{-1}$，所以$\langle \delta_0, A^2 \delta_0 \rangle = \lVert A \delta_0 \rVert^2 = 4 + 1 + 1 = 6$。这个积分等于$\int (2 - 2 \cos \theta)^2 \frac{d\theta}{2\pi} = 4 + 4 \cdot \frac12 = 6$，因为$\cos \theta$的均值为$0$，而$\cos^2 \theta$的均值为$\frac12$。
2. $U \delta_1 = e^{i\theta}$。由于$|e^{i\theta}|^2 = 1$，$\langle \delta_1, p(A) \delta_1 \rangle = \int p(2 - 2\cos\theta) \frac{d\theta}{2\pi}$，所以测度相同。
:::

::: answer chk:spbd-borel
1. 对每个多项式都有$\langle x, p(A) x \rangle = p(3) \lVert x \rVert^2 = 4 p(3)$，所以$\mu_x = 4 \delta_3$。同样，对每个$y$都有$\mu_{y, x} = \langle y, x \rangle \delta_3$，所以$\langle y, f(A) x \rangle = f(3) \langle y, x \rangle$和$f(A) x = f(3) x$。
2. 由@thm:spbd-borel-calculus的第2部分可知，对每一个$x$，都有$\lVert (f - g)(A) x \rVert^2 = \int_N |f - g|^2 \, d\mu_x = 0$。
:::

::: answer chk:spbd-pvm
1. $\mathbb{R}$是$\Omega$与$\mathbb{R} \setminus \Omega$的不相交并集，因此$I = E(\Omega) + E(\mathbb{R} \setminus \Omega)$。如果$\Omega \subseteq \Omega'$，则$E(\Omega') = E(\Omega) + E(\Omega' \setminus \Omega)$，且$\langle x, E(\Omega' \setminus \Omega) x \rangle = \lVert E(\Omega' \setminus \Omega) x \rVert^2 \ge 0$。
2. $E((-\infty, \lambda])$是$0$在$\lambda < 0$上的投影，是$\mathbb{C} e_1$在$0 \le \lambda < 1$上的投影，也是$I$在$\lambda \ge 1$上的投影。因此，在这三个区间上，其值分别为$0$、$1$和$3$。
:::

::: answer chk:spbd-theorem
1. 对$n = 1, 2$，有$\frac1n \in (\frac13, 1]$，所以$E((\frac13, 1]) = P_1 + P_2$。对$n \ge 11$，有$\frac1n < \frac1{10}$，而$0$不增加任何内容，因此$E([0, \frac1{10}))$是到$e_n$张成子空间闭包上的投影，其中$n \ge 11$。
2. $E(\mathbb{Q}) = M_{\chi_{\mathbb{Q}}} = 0$，因为$\mathbb{Q}$的勒贝格测度为$0$。
:::

::: answer chk:spbd-multiplication
1. $p(A) x = (p(1), p(2), p(3))$，且通过次数为$2$的多项式插值（范德蒙德矩阵可逆），$\mathbb{C}^3$中的每个向量都具有这种形式。$\mu_x = \delta_1 + \delta_2 + \delta_3$。
2. 若$A x = \lambda x$，则$p(A) x = p(\lambda) x$，因此循环子空间是$\mathbb{C} x$。向量$e_1 + e_2$是特征值$1$的特征向量，所以其循环子空间是$\mathbb{C} (e_1 + e_2)$。
:::

::: answer chk:spbd-types
1. 若$A x = \lambda x$，则$\mu_x = \lVert x \rVert^2 \delta_\lambda$，如@chk:spbd-borel所示，且这个测度是纯点测度。
2. 对于$(v, u)$，谱测度是$|v_1|^2 \delta_1 + |v_2|^2 \delta_2 + |u(t)|^2 \, dt$。因此$\mathcal{H}_{pp} = \mathbb{C}^2 \oplus 0$，$\mathcal{H}_{ac} = 0 \oplus L^2[0, 1]$和$\mathcal{H}_{sc} = 0$。
:::

::: answer chk:spbd-normal
1. $E(\{i\})$是到$e_2$和$e_3$张成空间上的投影，且$(1, 1, 1)$的谱测度为$\delta_1 + 2 \delta_i$。
2. $\mathcal{F}^m e_1 = (-i)^m e_1$，所以$P_1 e_1 = \frac14 \sum_m i^m (-i)^m e_1 = e_1$。$\mathcal{F}^m e_2 = (-1)^m e_2$，所以$P_1 e_2 = \frac14 \sum_m (-i)^m e_2 = 0$。
:::

::: answer chk:spbd-computing
1. $\alpha_1 = \langle x, A x \rangle = \frac13 (1 + 2 + 3) = 2$。于是$A x - 2 x = \frac{1}{\sqrt 3} (-1, 0, 1)$，所以$\beta_1 = \sqrt{2/3}$。
2. $(1, 1, 1)$的循环子空间由$(1, 1, 0)$和$(0, 0, 1)$张成，维数为$2$。所以$q_1$和$q_2$存在，且$\beta_2 = 0$：过程在第$2$步中断。
:::

::: solution exr:spbd-diagonal-matrix
$p(D) x$的分量为$p(d_j) x_j$，所以$\langle x, p(D) x \rangle = \sum_j |x_j|^2 p(d_j)$；由@sec:spbd-borel的唯一性原理，$\mu_x = \sum_j |x_j|^2 \delta_{d_j}$。对$D = \operatorname{diag}(0, 1, 1, 3)$，这就是$|x_1|^2 \delta_0 + (|x_2|^2 + |x_3|^2) \delta_1 + |x_4|^2 \delta_3$。因此$\mu_x = \frac12 (\delta_1 + \delta_3)$当且仅当$x_1 = 0$、$|x_2|^2 + |x_3|^2 = \frac12$且$|x_4|^2 = \frac12$。于是$E([1, 2]) = \chi_{[1, 2]}(D) = \operatorname{diag}(0, 1, 1, 0)$且$E([1, 2]) x = (0, x_2, x_3, 0)$。
:::

::: solution exr:spbd-reflection
对于$\lambda \ne \pm 1$，$(R - \lambda)(R + \lambda) = (1 - \lambda^2) I$，所以$R - \lambda$是可逆的。如果$1 \notin \sigma(R)$，则$R - I$是可逆的，且$(R - I)(R + I) = 0$给出$R = -I$。所以$1 \in \sigma(R)$，同样地，$-1 \in \sigma(R)$也成立。在$\{-1, 1\}$上，$\{1\}$的指示函数等于$\frac12 (1 + t)$，因此$E(\{1\}) = \frac12 (I + R)$和$E(\{-1\}) = \frac12 (I - R)$成立。对于$u = \chi_{[0, 1]}$，$E(\{1\}) u = \frac12 \chi_{[-1, 1]}$和$E(\{-1\}) u = \frac12 (\chi_{[0, 1]} - \chi_{[-1, 0]})$，它们的平方范数均为$\frac12$。所以$\mu_u = \frac12 (\delta_1 + \delta_{-1})$。
:::

::: solution exr:spbd-square-root
对$\lambda < 0$，$\lVert (A - \lambda) x \rVert \lVert x \rVert \ge \langle x, (A - \lambda) x \rangle \ge |\lambda| \lVert x \rVert^2$，所以$A - \lambda$有下界。它的值域是闭的，其正交补是$\ker (A - \lambda) = 0$。因此$\sigma(A) \subseteq [0, \infty)$，且$f(t) = \sqrt t$是该处的一个实有界博雷尔函数。由@thm:spbd-borel-calculus的第1部分，$f(A)^* = \overline{f}(A) = f(A)$且$f(A)^2 = (f^2)(A) = A$，以及$\langle x, f(A) x \rangle = \int \sqrt t \, d\mu_x \ge 0$。由于$f$连续，$f(A)$是@thm:gelf-functional-calculus的算子，即@prop:gelf-square-root的平方根。

对多项式$p$，由第1部分得$p(\sqrt A) = (p \circ f)(A)$，所以$x$关于$\sqrt A$的谱测度$\nu_x$满足$\int p \, d\nu_x = \int p(\sqrt t) \, d\mu_x(t)$。因此$\nu_x(\Omega) = \mu_x(\{ t : \sqrt t \in \Omega \})$，即$\mu_x$在$t \mapsto \sqrt t$下的像。
:::

::: solution exr:spbd-multiplication-measure
由$\langle u, p(M_g) u \rangle = \int_0^1 p(t^2) |u(t)|^2 \, dt$代入$\lambda = t^2$，得$dt = d\lambda / (2 \sqrt \lambda)$。对$u = 1$，谱测度在$(0, 1]$上有密度$\frac{1}{2 \sqrt \lambda}$；对$u(t) = t$，它有密度$\lambda \cdot \frac{1}{2 \sqrt \lambda} = \frac{\sqrt \lambda}{2}$。映射$\Omega \mapsto M_{\chi_\Omega \circ g}$是一个投影值测度，且$\int \lambda \, dE = M_g$，所以由@thm:spbd-spectral中的唯一性，它是$M_g$的。因此$E([0, \frac14]) = M_{\chi_{[0, 1/4]} \circ g} = M_{\chi_{[0, 1/2]}}$。
:::

::: solution exr:spbd-pvm-integral
写出$\mu^E_{x, y}(\Omega) = \langle x, E(\Omega) y \rangle$，这是一个复测度。简单函数$s$的两种表示有一个公共的细化，即分成有限个博雷尔集$\Omega_i$的划分，使得$s$在每个集合上为常数。由$E$的有限可加性，两个和都等于$\sum_i s(\Omega_i) E(\Omega_i)$，所以$\int s \, dE$是良定义的，并且是线性的。采用同一个划分时，$s = \sum a_i \chi_{\Omega_i}$且$r = \sum b_i \chi_{\Omega_i}$，而对$i \ne k$有$E(\Omega_i) E(\Omega_k) = E(\Omega_i \cap \Omega_k)$等于$0$。所以$(\int s \, dE)(\int r \, dE) = \sum a_i b_i E(\Omega_i) = \int s r \, dE$，且$(\int s \, dE)^* = \int \overline{s} \, dE$，因为每个$E(\Omega_i)$都是自伴的。向量$E(\Omega_i) x$两两正交，所以
$$ \Big\lVert \sum_i a_i E(\Omega_i) x \Big\rVert^2 = \sum_i |a_i|^2 \lVert E(\Omega_i) x \rVert^2 = \int |s|^2 \, d\mu^E_x , $$
且$\lVert \int s \, dE \rVert \le \sup |s|$。又有$\langle x, (\int s \, dE) y \rangle = \sum_i a_i \mu^E_{x, y}(\Omega_i) = \int s \, d\mu^E_{x, y}$。

有界博雷尔函数$f$是简单函数$s_n$的一致极限：把$f$的值域切成边长为$\frac1n$的正方形。于是$\lVert \int s_n \, dE - \int s_m \, dE \rVert \le \sup |s_n - s_m| \to 0$，所以这些算子在范数下收敛，而且极限不依赖于所选序列，因为可以把两个序列交错起来。上面的每个恒等式都传递到极限，因为两边在一致收敛下都连续。该算子是唯一的，因为对所有$x, y$有$\langle x, T y \rangle$唯一确定了$T$。
:::

::: solution exr:spbd-support
第1部分。设$\lambda$在支撑集之外，因此对区间$J = (\lambda - \varepsilon, \lambda + \varepsilon)$有$E(J) = 0$。设$h(t) = (\lambda - t)^{-1}$在$J$之外，而$h = 0$在$J$上，因此有$|h| \le \frac1\varepsilon$。由@prop:spbd-pvm-integral，得$(\int h \, dE)(\lambda - A) = \int h(t) (\lambda - t) \, dE = E(\mathbb{R} \setminus J) = I$，另一侧同样成立。所以$\lambda \notin \sigma(A)$。反之，设$\lambda$在支撑集中，且$J_n = (\lambda - \frac1n, \lambda + \frac1n)$。则$E(J_n) \ne 0$；在其值域中取一个单位向量$x_n$。则$\mu^E_{x_n}(\mathbb{R} \setminus J_n) = \lVert E(\mathbb{R} \setminus J_n) E(J_n) x_n \rVert^2 = 0$，并由@eq:spbd-pvm-norm
$$ \lVert (A - \lambda) x_n \rVert^2 = \int_{J_n} |t - \lambda|^2 \, d\mu^E_{x_n} \le \frac{1}{n^2} . $$
所以$\lambda$是一个近似特征值，位于$\sigma(A)$之中。

第2部分。$\lVert (A - \lambda) x \rVert^2 = \int |t - \lambda|^2 \, d\mu^E_x$等于$0$当且仅当$\mu^E_x(\mathbb{R} \setminus \{\lambda\}) = 0$，即当$E(\{\lambda\}) x = x$时。所以$\ker(A - \lambda)$是$E(\{\lambda\})$的值域。
:::

::: solution exr:spbd-semicircle
$\int_0^\pi 2 \sin n\theta \sin m\theta \, \frac{d\theta}{\pi} = \delta_{nm}$，所以函数$\sqrt 2 \sin n\theta$是标准正交的。它们是完备的：把$f \in L^2(0, \pi)$延拓为$(-\pi, \pi)$上的奇函数；它的傅里叶级数（@thm:hilb-parseval）只含$\sin n\theta$、$n \ge 1$这些项。所以$U$是酉算子。平移下标并利用$u(0) = 0$，
$$ \sum_n \big( u(n + 1) + u(n - 1) \big) \sin n\theta = \sum_m u(m) \big( \sin (m - 1)\theta + \sin (m + 1)\theta \big) = 2 \cos \theta \sum_m u(m) \sin m\theta , $$
这给出$U A U^{-1} = M_{2 - 2\cos\theta}$。由于$U \delta_1 = \sqrt 2 \sin \theta$，
$$ \langle \delta_1, p(A) \delta_1 \rangle = \int_0^\pi p(2 - 2 \cos \theta) \, \frac{2 \sin^2 \theta \, d\theta}{\pi} = \int_0^4 p(\lambda) \frac{\sqrt{\lambda (4 - \lambda)}}{2\pi} \, d\lambda , $$
令$\lambda = 2 - 2 \cos \theta$、$d\lambda = 2 \sin \theta \, d\theta$和$\sin \theta = \frac12 \sqrt{\lambda (4 - \lambda)}$。在$A$一侧：$A \delta_1 = 2 \delta_1 - \delta_2$且$A^2 \delta_1 = 5 \delta_1 - 4 \delta_2 + \delta_3$，所以这些矩为$1$、$\langle \delta_1, A \delta_1 \rangle = 2$、$\lVert A \delta_1 \rVert^2 = 5$和$\langle A \delta_1, A^2 \delta_1 \rangle = 10 + 4 = 14$。在测度一侧，写出$\lambda = 2 + s$，其中$s = -2 \cos \theta$。在$2 \sin^2 \theta \, d\theta / \pi$下，$s$的$1, 2, 3$阶矩为$0, 1, 0$，所以$\lambda$的矩为$1$、$2$、$4 + 1 = 5$和$8 + 3 \cdot 2 = 14$。
:::

::: solution exr:spbd-arcsine-moments
由$\lambda = 4 \sin^2 \varphi$、$\varphi \in (0, \frac\pi2)$得$d\lambda = 8 \sin \varphi \cos \varphi \, d\varphi$和$\sqrt{\lambda (4 - \lambda)} = 4 \sin \varphi \cos \varphi$，因此密度变为$\frac{2}{\pi} \, d\varphi$。故
$$ \int_0^4 \lambda^k \frac{d\lambda}{\pi \sqrt{\lambda (4 - \lambda)}} = \frac{2}{\pi} 4^k \int_0^{\pi/2} \sin^{2k} \varphi \, d\varphi = \frac2\pi 4^k \cdot \frac\pi2 \binom{2k}{k} 4^{-k} = \binom{2k}{k} . $$
对于$k = 0$而言，这说明总质量是$1$。
:::

::: solution exr:spbd-multiplicity
$p(M_x) 1 = p$，且多项式在一致范数下在$C[0, 1]$中稠密，因而在$L^2[0, 1]$中也稠密。所以$1$是循环的。对$A = M_x \oplus M_x$，有$p(A)(f, g) = (p f, p g)$和
$$ \langle (\overline{g}, -\overline{f}), (p f, p g) \rangle = \int_0^1 g p f \, dt - \int_0^1 f p g \, dt = 0 . $$
若$(f, g) \ne 0$，则$(\overline{g}, -\overline{f}) \ne 0$，所以$(f, g)$的循环子空间不是整个空间。两个算子的谱都是$[0, 1]$，且两者都是纯绝对连续的，因为$(f, g)$的谱测度是$(|f|^2 + |g|^2) \, dt$。若酉算子$V$满足$V M_x V^{-1} = A$，则它满足$p(A) V 1 = V p(M_x) 1$，所以$V 1$对$A$将是循环的。
:::

::: solution exr:spbd-spectrum-supports
设$S$为这些支撑集的并集的闭包。若对某个开集$U$有$E(U) = 0$，则$\mu_x(U) = \lVert E(U) x \rVert^2 = 0$，因此由@prop:spbd-support可知每个支撑集都包含于$\sigma(A)$，且$S \subseteq \sigma(A)$。反之，设$\lambda \in \sigma(A)$，并取包含$\lambda$的开区间$I$。则$E(I) \ne 0$，所以对某个$x$有$\mu_x(I) > 0$，且$\mu_x$的支撑集与$I$相交。故$\lambda \in S$。

设$\mathcal{H}$可分，取$x = \sum_n x_n$，其$x_n$由@lem:spbd-cyclic-decomposition给出，$\lVert x_n \rVert = 2^{-n}$。子空间$\mathcal{H}_{x_n}$两两正交，且约化$A$，所以$\mu_x = \sum_n \mu_{x_n}$。若对某个开集$I$有$\mu_x(I) = 0$，则对每个$n$都有$E(I) x_n = 0$。由于$E(I)$与$A$可交换，故$E(I) p(A) x_n = p(A) E(I) x_n = 0$，因此$E(I)$在每一个$\mathcal{H}_{x_n}$和$E(I) = 0$上为零。所以$\mu_x$的支撑集等于$E$的支撑集，后者为$\sigma(A)$。对于$\mathbb{C}^2$上的恒等算子，$p(I) x = p(1) x$，因此没有向量是循环的。
:::

::: solution exr:spbd-cantor-singular
$\mu_c(\{a\}) = F(a) - F(a^-) = 0$，因为$F$连续。在康托尔集$C$的构造中，$F$在每个被挖去的开区间$J$上为常数，所以$\mu_c(J) = 0$，而由可数可加性得$\mu_c([0, 1] \setminus C) = 0$。由于$\mu_c([0, 1]) = F(1) - F(0) = 1$，$\mu_c(C) = 1$。被挖去的区间总长度为$\sum_{k \ge 1} 2^{k-1} 3^{-k} = 1$，所以$C$的勒贝格测度为$0$。因此$\mu_c$是连续的奇异测度。

对于$L^2(\mu_c)$上乘以$x$的乘法算子，$u$的谱测度是$|u|^2 \mu_c$。它没有原子，且集中在勒贝格零测集$C$上，所以每个向量都属于$\mathcal{H}_{sc}$。向量$1$是循环的，因为多项式在$C[0, 1]$中稠密，而$C[0, 1]$在$L^2(\mu_c)$中稠密。于是@exr:spbd-spectrum-supports的论证表明，谱是$\mu_1 = \mu_c$的支撑集。这个支撑集就是$C$：对每个$k$，$C$中的每个点都落在第$k$阶的某个长度为$3^{-k}$的$2^k$区间内，该区间的质量为$2^{-k}$。
:::

::: solution exr:spbd-rank-one
$\langle v, B_c u \rangle = \langle v, x u \rangle + c \langle 1, u \rangle \langle v, 1 \rangle = \langle B_c v, u \rangle$，因为$c$是实数；$B_c$是有界的，因为$c \langle 1, \cdot \rangle 1$秩为一。如果$B_c u = \lambda u$，则
$$ (\lambda - x) u(x) = c \langle 1, u \rangle . $$
对$\lambda \in [0, 1]$和$\langle 1, u \rangle \ne 0$，这给出$u = c \langle 1, u \rangle / (\lambda - x)$，它不在$L^2[0, 1]$中。所以$\langle 1, u \rangle = 0$，于是$(\lambda - x) u = 0$几乎处处成立，且$u = 0$。

对$\lambda \notin [0, 1]$，同一个方程表明每个特征向量都是$u = 1/(\lambda - x)$的倍数，且$u$恰在$c \langle 1, u \rangle = 1$时成立，即$c \log \frac{\lambda}{\lambda - 1} = 1$，由此得$\lambda = 1/(1 - e^{-1/c})$。函数$h(\lambda) = \log \frac{\lambda}{\lambda - 1}$在$(1, \infty)$上从$+\infty$递减到$0$，在$(-\infty, 0)$上从$0$递减到$-\infty$。于是对$c > 0$恰有一个解，位于$(1, \infty)$；对$c < 0$也恰有一个解，位于$(-\infty, 0)$。

由@prop:spbd-support可知，$E(\{\lambda\})$是投射到$\mathbb{C} u$上的，因此$\mu_1(\{\lambda\}) = |\langle u, 1 \rangle|^2 / \lVert u \rVert^2$。这里$\langle u, 1 \rangle = \frac1c$，且$\lVert u \rVert^2 = \int_0^1 \frac{dx}{(\lambda - x)^2} = \frac{1}{\lambda - 1} - \frac{1}{\lambda} = \frac{1}{\lambda (\lambda - 1)}$。所以该原子的质量为$\lambda (\lambda - 1) / c^2$。
:::

::: solution exr:spbd-normal-parts
$T^* T - T T^* = 2 i (B C - C B)$，所以$B C = C B$。令$K = \sigma(B) \times \sigma(C) \subseteq \mathbb{C}$。

*交换投影。* $C$与$B$可交换，所以由@thm:spbd-borel-calculus的第4部分，它与每个$E_B(\Omega)$都可交换。对$C$应用同一部分可知，$E_B(\Omega)$与每个$E_C(\Omega')$都可交换。

*$K$上的连续函数演算。* 乘积$P_{ij} = E_B(\Omega_i) E_C(\Omega'_j)$都是正交投影，对$(i, j) \ne (k, l)$有$P_{ij} P_{kl} = 0$，且$\sum_{i, j} P_{ij} = I$。所以$\lVert \sum_{i, j} c_{ij} P_{ij} \rVert \le \max_{i, j} |c_{ij}|$，因为$\lVert \sum c_{ij} P_{ij} x \rVert^2 = \sum |c_{ij}|^2 \lVert P_{ij} x \rVert^2$。对$f \in C(K)$和网格大小$\delta$，令$S_\delta(f) = \sum_{i, j} f(s_i, t_j) P_{ij}$。两个这样的和与它们公共加细上的和之差，至多为$f$在直径为$2\delta$的集合上的振幅，由一致连续性，该振幅趋于$0$。所以当$\delta \to 0$时，$S_\delta(f)$的范数极限$\Phi(f)$存在，且与选择无关。在公共划分上，这些和逐项相加、相乘，所以$\Phi$是线性的、可乘的，且$\Phi(\overline{f}) = \Phi(f)^*$、$\Phi(1) = I$、$\lVert \Phi(f) \rVert \le \lVert f \rVert_\infty$。对$f(z) = \operatorname{Re} z$，由@eq:spbd-riemann得$S_\delta(f) = \sum_i s_i E_B(\Omega_i) \to B$，类似地有$\Phi(\operatorname{Im} z) = C$，所以$\Phi(z) = T$。

*测度。* 由@thm:spbd-borel-calculus后的注记，$\Phi$可延拓为$B_b(K)$，并保持第1至第3部分。与@thm:spbd-spectral的证明一样，$E(\Omega) = \Phi(\chi_{\Omega \cap K})$是$\mathbb{C}$上的投影值测度，且$T = \int z \, dE$。

*支撑集。* 设$z_0 \notin \sigma(T)$，设$r \lVert (T - z_0)^{-1} \rVert < 1$，并设$D$为以$z_0$为圆心、半径为$r$的开圆盘。对$E(D)$的值域中的$x$，@eq:spbd-pvm-norm给出$\lVert (T - z_0) x \rVert^2 = \int_D |z - z_0|^2 \, d\mu^E_x \le r^2 \lVert x \rVert^2$，所以$\lVert x \rVert \le \lVert (T - z_0)^{-1} \rVert \, r \lVert x \rVert$，从而$x = 0$。因此$E(D) = 0$。可数多个这样的圆盘覆盖$\mathbb{C} \setminus \sigma(T)$，所以$E(\mathbb{C} \setminus \sigma(T)) = 0$。支撑集的其余部分及唯一性，可与@sec:spbd-normal中的证明同样得到；该证明只用到测度$E$。
:::

::: solution exr:spbd-powers
$f_n(t) = t^n$在$[0, 1]$上逐点趋于$\chi_{\{1\}}$，且满足$|f_n| \le 1$，所以由@thm:spbd-borel-calculus的第3部分，对每个$x$有$A^n x \to E(\{1\}) x$。若$1$不是$\sigma(A)$的极限点，则$\sigma(A) \setminus \{1\} \subseteq [0, r]$，其中$r < 1$，而@eq:spbd-pvm-norm给出$\lVert A^n - E(\{1\}) \rVert \le r^n$。若$1$是极限点，则对每个$n$，存在$\lambda \in \sigma(A)$和$\lambda \ne 1$，满足$\lambda^n > \frac12$，并存在不含$1$的开区间$I \ni \lambda$，使得在$I$上有$t^n > \frac12$。由于$E(I) \ne 0$（@prop:spbd-support），其值域中的单位向量$x$满足$\lVert (A^n - E(\{1\})) x \rVert^2 = \int_I t^{2n} \, d\mu_x \ge \frac14$。所以收敛不是范数收敛。对$M_x$，$E(\{1\}) = 0$：$M_x^n \to 0$强收敛，而$\lVert M_x^n \rVert = 1$。对投影$P$，$P^n = P = E(\{1\})$。
:::

::: solution exr:spbd-von-neumann
由@prop:spbd-support第2部分对正规算子$V$的论证，$F(\{1\})$是到$\ker(V - 1)$上的投影，且该核为$0$，因为$1 - V$是单射。对$z = e^{i\theta}$，$0 < \theta < 2\pi$，$h(z) = i (1 + z)/(1 - z) = -\cot \frac\theta2$，所以$h$是$\mathbb{T} \setminus \{1\}$到$\mathbb{R}$的同胚。$h$下不相交博雷尔集的原像仍不相交，故$E$从$F$继承@eq:spbd-pvm，且$E(\mathbb{R}) = F(\mathbb{T} \setminus \{1\}) = I - F(\{1\}) = I$。

设$x \in D(A)$，所以$x = (1 - V) y$，且$A x = i (1 + V) y$。由@prop:spbd-pvm-integral，
$$ \langle x, A x \rangle = \int \overline{(1 - z)} \, i (1 + z) \, d\mu^F_y = \int |1 - z|^2 h(z) \, d\mu^F_y , $$
由@eq:spbd-pvm-norm作用于$\chi_\Omega (1 - z)$得$d\mu^F_x = |1 - z|^2 \, d\mu^F_y$。所以$\langle x, A x \rangle = \int h \, d\mu^F_x = \int \lambda \, d\mu^E_x$，因为$\mu^E_x$是$\mu^F_x$在$h$下的像。积分绝对收敛，因为$|1 - z|^2 |h(z)| = |1 - z| |1 + z| \le 2$。
:::

::: solution exr:spbd-riesz-monotone
对每个$x$，$\langle x, S_n x \rangle$递减且$\ge 0$，所以它收敛。对$m \ge n$，令$D = S_n - S_m$，则$0 \le D \le S_1$。对形式$\langle u, D v \rangle$应用柯西-施瓦茨不等式，得
$$ \lVert D x \rVert^4 = \langle D x, D x \rangle^2 \le \langle x, D x \rangle \langle D x, D^2 x \rangle \le \langle x, D x \rangle \lVert S_1 \rVert^3 \lVert x \rVert^2 , $$
它趋近于$0$。因此$S_n x$是柯西序列，且$S_n$强收敛。

多项式$p_n$在$\sigma(A)$上递减且$\ge 0$，所以$p_n(A)$递减且$\ge 0$（由@thm:gelf-functional-calculus），从而$E(t)$存在。由@thm:spbd-borel-calculus的第3部分，$p_n(A) \to \chi_{(-\infty, t]}(A)$强收敛。所以对$A$的投影值测度$E$有$E(t) = E((-\infty, t])$：它是一个投影，且与选择无关。它关于$t$递增，并且是右连续的，因为当$t_k \downarrow t$时，由@eq:spbd-pvm有$E((t, t_k]) x \to 0$。对满足$t_0 < \min \sigma(A)$、$t_m \ge \max \sigma(A)$和$\lambda_j \in [t_{j-1}, t_j]$的划分$t_0 < \dots < t_m$，令$s = \sum_j \lambda_j \chi_{(t_{j-1}, t_j]}$。则$\sum_j \lambda_j (E(t_j) - E(t_{j-1})) = \int s \, dE$，且由@eq:spbd-pvm-norm
$$ \Big\lVert A - \int s \, dE \Big\rVert \le \sup_{\sigma(A)} |\lambda - s(\lambda)| \le \max_j (t_j - t_{j-1}) . $$
Riesz 避开了测度：若在$\sigma(A)$上有$p_n \downarrow f$和$q_m \downarrow g$，且$f \le g$，则由 Dini 定理，当$n$充分大时，在$\sigma(A)$上有$p_n \le q_m + \varepsilon$，所以$\lim p_n(A) \le \lim q_m(A)$。这直接给出独立性和单调性，而$E(t)^2 = E(t)$由$p_n^2 \downarrow \chi_{(-\infty, t]}$得到。
:::

::: solution exr:spbd-moments-compute
将$A^k = (-1)^k S^{-k} (1 - S)^{2k}$按@sec:spbd-computing展开得$v_k(j) = (-1)^j \binom{2k}{k + j}$，因此$v_k(0) = \binom{2k}{k}$。向量$v_k$在$|j| > k$时为零，所以窗口$\{-31, \dots, 31\}$对$k \le 30$无影响，且最大项$\binom{60}{30} \approx 1.18 \cdot 10^{17}$可容纳于64位整数中。整数运算等价于@alg:spbd-moments。

浮点向量首次出错的位置是$k = 29$，出错站点是$\pm 3$和$\pm 5$。对于$k \le 28$，输入$v_{k-1}(j)$是绝对值不超过$\binom{54}{27} < 2^{51}$的整数。无论步骤$2 v(j) - v(j - 1) - v(j + 1)$按什么顺序进行，每个中间结果的绝对值都不超过$4 \cdot 2^{51} = 2^{53}$，而这样的整数是双精度数，所以每次运算都是精确的。在$k = 29$处，输入仍然是精确的，但$\binom{58}{26}$是奇数，有$55$位，$\binom{58}{24}$是奇数，有$54$位。没有双精度数等于它们，所以无论按什么顺序相加，结果都是错的。中心$\binom{58}{29}$有$51$个有效位，并且保持正确；在$k = 30$处，中心值取决于运算顺序，因为部分和可能超过$2^{53}$而被舍入。按顺序$(2 v(0) - v(-1)) - v(1)$计算时，结果比正确值小$16$。
:::

::: solution exr:spbd-lean-real-spectrum
`H →L[ℂ] H`在 Mathlib 中由文件`Mathlib.Analysis.CStarAlgebra.ContinuousLinearMap`里的一个实例确认为 C*-代数，因此该引理可以直接应用于它。取$z = \operatorname{Re} z$的虚部得到$\operatorname{Im} z = 0$。

```lean
import Mathlib.Analysis.CStarAlgebra.Spectrum
import Mathlib.Analysis.CStarAlgebra.ContinuousLinearMap

variable {H : Type*} [NormedAddCommGroup H] [InnerProductSpace ℂ H] [CompleteSpace H]

/-- A point of the spectrum of a self-adjoint operator equals its real part. -/
theorem spectrum_eq_re_of_selfAdjoint {A : H →L[ℂ] H} (hA : IsSelfAdjoint A) {z : ℂ}
    (hz : z ∈ spectrum ℂ A) : z = (z.re : ℂ) :=
  hA.mem_spectrum_eq_re hz

/-- So its imaginary part is zero. -/
theorem spectrum_im_eq_zero_of_selfAdjoint {A : H →L[ℂ] H} (hA : IsSelfAdjoint A) {z : ℂ}
    (hz : z ∈ spectrum ℂ A) : z.im = 0 := by
  have h := congrArg Complex.im (hA.mem_spectrum_eq_re hz)
  simpa using h
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
