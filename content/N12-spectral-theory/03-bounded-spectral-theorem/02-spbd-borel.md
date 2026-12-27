---
title: 博雷尔函数演算
---

本节中$A \in B(\mathcal{H})$是自伴算子，$K = \sigma(A)$是非空紧子集，属于$\mathbb{R}$（@thm:sptr-self-adjoint）。由@thm:gelf-functional-calculus可知，每一个$f \in C(K)$都对应一个算子$f(A)$，且$f \mapsto f(A)$是线性且乘法的，满足$\overline{f}(A) = f(A)^*$、$1(A) = I$、$\lambda(A) = A$和$\lVert f(A) \rVert = \max_K |f|$。由于多项式在$C(K)$（@thm:sw-stone-weierstrass）中是稠密的，因此$f(A)$是$p_n(A)$在任意多项式$p_n \to f$于$K$上一致收敛时的范数极限。

## 一个向量的谱测度

设$f \in C(K)$为实数且满足$f \ge 0$，并设$g = \sqrt f \in C(K)$。则$f(A) = g(A)^2 = g(A)^* g(A)$，所以
$$ \langle x, f(A) x \rangle = \lVert g(A) x \rVert^2 \ge 0 . $$
所以$f \mapsto \langle x, f(A) x \rangle$是作用在$C(K)$上的正线性泛函，而@thm:rmk-riesz将其转化为一个测度。

::: definition def:spbd-spectral-measure (谱测度)
设 $x \in \mathcal{H}$。$x$ 关于 $A$ 的**谱测度**是定义在 $K$ 上的 Radon 测度 $\mu_x$，且
$$ \langle x, f(A) x \rangle = \int_K f \, d\mu_x \qquad \text{for every } f \in C(K) . $$ {#eq:spbd-spectral-measure}
:::

以$f = 1$、$\mu_x(K) = \lVert x \rVert^2$为依据。我们通过$0$将$\mu_x$扩展到$\mathbb{R}$的博雷尔集上，当这便于使用时。对于$\mathbb{R}$、$\mathbb{C}$及其紧致子集，每一个开集都是$\sigma$-紧致的，因此这些区域上的每一个有限博雷尔测度都是拉东测度（@thm:rmk-regular）。在@thm:rmk-riesz中的唯一性下，我们得到贯穿全书所用的基本原理：在$K$上，两个具有相同所有连续函数积分的有限正博雷尔测度是相等的。一个由有限正测度组成的复组合也由这些积分唯一确定：将系数分解为实部与虚部，并将负项移到另一侧。

::: example ex:spbd-matrix-measure
若$A x = \lambda x$，则对多项式有$p(A) x = p(\lambda) x$，且由上述极限得$f(A) x = f(\lambda) x$对$f \in C(K)$成立。因此$\mu_x = \lVert x \rVert^2 \delta_\lambda$。对于自伴矩阵$A = \sum_j \lambda_j P_j$，其特征值互异为$\lambda_j$，投影算子为$P_j$，对应于特征子空间，则有$\mu_x = \sum_j \lVert P_j x \rVert^2 \delta_{\lambda_j}$。对于$4 \times 4$矩阵，其对角线元素为$2$，次对角线元素为$-1$，其特征值为$2 - 2 \cos \frac{k\pi}{5}$，单位特征向量为$\sqrt{2/5} \, (\sin \frac{jk\pi}{5})_{j}$，所以$\mu_{e_1}$有四个质量为$\frac25 \sin^2 \frac{k\pi}{5}$的原子（@fig:spbd-riesz）。
:::

::: figure fig:spbd-riesz {fig=n12-spbd-riesz width=0.8}
$e_1$的谱测度，对应于对角线上为$2$、旁边为$-1$的$4 \times 4$矩阵。原子位于$2 - 2 \cos \frac{k\pi}{5} \approx 0.38, 1.38, 2.62, 3.62$，质量为$0.138, 0.362, 0.362, 0.138$。
:::

对于$x, y \in \mathcal{H}$设
$$ \mu_{x, y} = \frac14 \sum_{k=0}^{3} i^{-k} \mu_{x + i^k y} . $$
展开$\langle x + i^k y, f(A)(x + i^k y) \rangle$可知$\int f \, d\mu_{x, y} = \langle x, f(A) y \rangle$对$f \in C(K)$成立，且$\mu_{x, x} = \mu_x$。根据上述原理，$\mu_{x, y}$关于$y$、$\mu_{y, x} = \overline{\mu_{x, y}}$和$\mu_{cx} = |c|^2 \mu_x$是线性的：每种情况下，两边具有相同的连续函数的积分。例如$\int f \, d\mu_{y, x} = \langle y, f(A) x \rangle = \overline{\langle x, f(A) y \rangle}$对实数$f$成立。

## 有界贝塞尔函数

设$B_b(K)$为定义在$K$上的有界Borel函数，满足$\lVert f \rVert_\infty = \sup_K |f|$。

::: theorem thm:spbd-borel-calculus (博雷尔函数演算)
每一个$f \in B_b(K)$都恰好对应一个$f(A) \in B(\mathcal{H})$。
$$ \langle x, f(A) y \rangle = \int_K f \, d\mu_{x, y} \qquad \text{for all } x, y \in \mathcal{H} . $$ {#eq:spbd-borel}
对于连续$f$而言，它是@thm:gelf-functional-calculus的算子，并且：

1. $f \mapsto f(A)$是线性的且具有乘法性，$\overline{f}(A) = f(A)^*$，以及$\lVert f(A) \rVert \le \lVert f \rVert_\infty$；
2. $\lVert f(A) x \rVert^2 = \int_K |f|^2 \, d\mu_x$ 对应每一个 $x$；
3. 若在$f_n \to f$处对$K$和$\sup_n \lVert f_n \rVert_\infty < \infty$成立，则对每一个$x$有$f_n(A) x \to f(A) x$；
4. 如果$B \in B(\mathcal{H})$与$A$可交换，则$B$与$f(A)$可交换。
:::

::: proof
*有界性。* 固定一个贝努利集 $\Omega \subseteq K$。形式 $(x, y) \mapsto \mu_{x, y}(\Omega)$关于 $y$是线性的，关于 $x$是共轭线性的，并且 $\mu_{x, x}(\Omega) = \mu_x(\Omega) \ge 0$。因此，对于该形式成立柯西-施瓦茨不等式：$|\mu_{x, y}(\Omega)|^2 \le \mu_x(\Omega) \mu_y(\Omega)$。对于一个简单函数 $s = \sum_j c_j \chi_{\Omega_j}$，其支集互不相交 $\Omega_j$，这一性质以及求和的柯西-施瓦茨不等式给出
$$ \Big| \int s \, d\mu_{x, y} \Big| \le \lVert s \rVert_\infty \sum_j \mu_x(\Omega_j)^{1/2} \mu_y(\Omega_j)^{1/2} \le \lVert s \rVert_\infty \lVert x \rVert \lVert y \rVert . $$
每一个$f \in B_b(K)$都是简单函数$s$在$\lVert s \rVert_\infty \le \lVert f \rVert_\infty$下的均匀极限，且积分收敛，因此$|\int f \, d\mu_{x, y}| \le \lVert f \rVert_\infty \lVert x \rVert \lVert y \rVert$。

*存在性。* 固定 $y$。映射 $x \mapsto \overline{\int f \, d\mu_{x, y}}$ 是线性的且有界，因此由 @thm:hilb-riesz-frechet 知，它等于某个 $x \mapsto \langle w, x \rangle$，且对应唯一的 $w$，满足 $\lVert w \rVert \le \lVert f \rVert_\infty \lVert y \rVert$。令 $f(A) y = w$。则 @eq:spbd-borel 成立，它决定了 $f(A)$，且 $f(A)$ 关于 $y$ 和 $f$ 是线性的，满足 $\lVert f(A) \rVert \le \lVert f \rVert_\infty$。对于连续的 $f$，算子 @thm:gelf-functional-calculus 满足 @eq:spbd-borel，因此二者一致。伴随算子：$\langle x, \overline{f}(A) y \rangle = \int \overline{f} \, d\mu_{x, y} = \overline{\int f \, d\mu_{y, x}} = \overline{\langle y, f(A) x \rangle} = \langle f(A) x, y \rangle$。

*乘积.* 设$g$连续。对于$h \in C(K)$，
$$ \int h \, d\mu_{x, g(A) y} = \langle x, h(A) g(A) y \rangle = \langle x, (h g)(A) y \rangle = \int h g \, d\mu_{x, y} , $$
所以 $\mu_{x, g(A) y} = g \mu_{x, y}$，具有密度 $g$的测度。对一个贝氏集 $f$积分得到 $\langle x, f(A) g(A) y \rangle = \langle x, (fg)(A) y \rangle$。因此当 $g$连续时，有 $(f g)(A) = f(A) g(A)$。然后对于 $h \in C(K)$，
$$ \int h \, d\mu_{f(A)^* x, y} = \langle x, f(A) h(A) y \rangle = \int f h \, d\mu_{x, y} , $$
所以 $\mu_{f(A)^* x, y} = f \mu_{x, y}$。对于博雷尔 $g$ 这给出了 $\langle x, f(A) g(A) y \rangle = \langle f(A)^* x, g(A) y \rangle = \int g f \, d\mu_{x, y} = \langle x, (fg)(A) y \rangle$。

*第2和第3部分。* $\lVert f(A) x \rVert^2 = \langle x, f(A)^* f(A) x \rangle = \langle x, |f|^2(A) x \rangle = \int |f|^2 \, d\mu_x$。在第3部分的假设下，$|f_n - f|^2$有界且几乎处处趋近于$0$，而$\mu_x$是有限的，因此由$\lVert f_n(A) x - f(A) x \rVert^2 = \int |f_n - f|^2 \, d\mu_x \to 0$得@thm:mct-dominated。

*第四部分。* $B$ 与每一个 $p(A)$ 可交换，因此也与每一个 $h(A)$、$h \in C(K)$ 可交换。所以 $\int h \, d\mu_{x, B y} = \langle B^* x, h(A) y \rangle = \int h \, d\mu_{B^* x, y}$，且 $\mu_{x, B y} = \mu_{B^* x, y}$。对 $f$ 积分得 $\langle x, f(A) B y \rangle = \langle x, B f(A) y \rangle$。
:::

映射$f \mapsto f(A)$在$B_b(K)$上是$A$的**博雷尔函数演算**。证明仅使用了连续演算：从$C(K)$到$B(\mathcal{H})$的线性且乘法的映射$f \mapsto f(A)$，满足$\overline{f}(A) = f(A)^*$、$1(A) = I$和$\lVert f(A) \rVert \le \lVert f \rVert_\infty$。对于任意紧集$K \subseteq \mathbb{C}$以及这样的映射，相同的论证可得$K$上的测度$\mu_{x, y}$，并可扩展至$B_b(K)$，其中包含第1至第3部分。@sec:spbd-normal将此方法用于正规算子。

::: pitfall
对Borel$f$，界$\lVert f(A) \rVert \le \lVert f \rVert_\infty$可以取严格不等号；对连续$f$，则取等号。对$L^2[0, 1]$上的$M_x$，任何谱测度$\mu_u$都没有原子（@ex:spbd-position），所以对一切$u$和$f(M_x) = 0$，$f = \chi_{\{1/2\}}$都满足$\lVert f(M_x) u \rVert^2 = \mu_u(\{\frac12\}) = 0$，尽管$\lVert f \rVert_\infty = 1$。
:::

::: check chk:spbd-borel
1. 设 $A x = 3 x$ 与 $\lVert x \rVert = 2$。求 $\mu_x$ 和 $f(A) x$ 对于 $f \in B_b(K)$。
2. 设 $f = g$ 在一个贝氏集 $N$ 外部，且对每一个 $x$ 满足 $\mu_x(N) = 0$。证明 $f(A) = g(A)$。
:::
