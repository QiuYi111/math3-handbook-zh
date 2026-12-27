---
title: 练习
---

::: exercise exr:sadj-multiplication-adjoint {level=1}
设$(X, \mu)$为一个$\sigma$-有限测度空间，$g$是定义在$X$上的可测函数，且几乎处处有限。证明$M_g^* = M_{\bar g}$。对于包含关系$M_g^* \subset M_{\bar g}$，用函数$\chi_{X_n} h$检验其定义，其中$X_n = \{ |g| \le n \}$。
:::

::: exercise exr:sadj-derivative-adjoint {level=1}
设 $D = \frac{d}{dx}$ 在 $H^1(0, 1)$ 上。证明 $D^*$ 在 $H^1_0(0, 1) = \{ u \in H^1(0, 1) : u(0) = u(1) = 0 \}$ 上是 $-\frac{d}{dx}$。由 @thm:sadj-closable 推出结果 @exr:ubd-closure-cc：集合 $-i \frac{d}{dx}$ 在 $C_c^\infty(0, 1)$ 上的闭包，它不关于 @ex:ubd-cc-not-closed 闭合，是 $-i \frac{d}{dx}$ 在 $H^1_0(0, 1)$ 上的。
:::

::: exercise exr:sadj-real-spectrum {level=1}
设$A = M_x$在$L^2(0, 1)$上。证明$A$是有界的且自伴的，$\sigma(A) = [0, 1]$，且$A$无特征值。找出一个不在$A - \frac{1}{2}$像中的函数$f \in L^2(0, 1)$。
:::

::: exercise exr:sadj-half-line-indices {level=1}
1. 求$-i \frac{d}{dx}$在$C_c^\infty(0, \infty)$上的缺陷指数和在$C_c^\infty(-\infty, 0)$上的缺陷指数，并证明这两个算子均无自伴延拓。
2. 证明$-\frac{d^2}{dx^2}$在$C_c^\infty(0, \infty)$中的指标为$(1, 1)$。
:::

::: exercise exr:sadj-adjoint-graph {level=2}
证明@prop:sadj-adjoint-graph。首先证明$J(x, y) = (-y, x)$在$\mathcal{H} \oplus \mathcal{H}$上关于$J^2 = -1$是酉算子，并且对每一个子空间$M$有$(J M)^\perp = J (M^\perp)$。
:::

::: exercise exr:sadj-maximal {level=2}
证明@prop:sadj-maximal。推得两个不同的自伴算子彼此不能互为扩展，且$-i \frac{d}{dx}$在$C_c^\infty(0, 1)$上的闭包，在$H^1_0(0, 1)$上等于$-i \frac{d}{dx}$，并非自伴算子。
:::

::: exercise exr:sadj-neumann-domain {level=2}
设$A$是$-\frac{d^2}{dx^2}$在$C_c^\infty(0, 1)$上的闭包，且设$\omega = \frac{1 - i}{\sqrt 2}$，使得$\omega^2 = -i$。设$c_+ = \cosh \omega(x - \frac{1}{2})$、$s_+ = \sinh \omega(x - \frac{1}{2})$，并设$c_-$、$s_-$为将$\bar\omega$替换为$\omega$后的相同函数。

1. 证明$c_\pm, s_\pm$是$K_\pm$的正交基，且$\lVert c_+ \rVert = \lVert c_- \rVert$与$\lVert s_+ \rVert = \lVert s_- \rVert$。
2. 求使得$A_U$为Neumann扩展的单位ary映射$U : K_+ \to K_-$，对应于@thm:sadj-extensions，即$u'(0) = u'(1) = 0$。
:::

::: exercise exr:sadj-bounded-perturbation {level=2}
设$A$自伴，$B$有界且自伴，满足$D(B) = \mathcal{H}$。证明$A + B$在$D(A)$上自伴，且$\sigma(A + B) \subset \mathbb{R}$。对任意有界实连续函数$q$，$-\frac{d^2}{dx^2} + q$在$H^2(\mathbb{R})$上都是自伴的吗？
:::

::: exercise exr:sadj-bounded-below {level=2}
证明@prop:sadj-bounded-below。设$\lambda < -C$，设$u$满足$\tau u = \lambda u$和$u(0) = u'(0) = 1$。证明$u \ge 1$在$[0, \infty)$上成立，并由此得出@thm:sadj-weyl-alternative。
:::

::: exercise exr:sadj-inverse-square {level=3}
证明@prop:sadj-inverse-square。分情况讨论$c > -\frac{1}{4}$、$c = -\frac{1}{4}$（其中解为$x^{1/2}$和$x^{1/2} \log x$）以及$c < -\frac{1}{4}$（其中指数为复数）。
:::

::: exercise exr:sadj-point-interaction {level=3}
设$A = -\frac{d^2}{dx^2}$作用在$C_c^\infty(\mathbb{R} \setminus \{0\})$上。

1. 证明$A^*$在$u \in L^2(\mathbb{R})$上等于$-\frac{d^2}{dx^2}$，且其在$(-\infty, 0)$和$(0, \infty)$上的限制属于$H^2$，并说明$A$的指标为$(2, 2)$。
2. 对于实数 $\alpha$，设 $B_\alpha$ 为在 $u$ 上以 $u(0+) = u(0-)$ 和 $u'(0+) - u'(0-) = \alpha u(0)$ 为条件的 $A^*$。证明 $B_\alpha$ 是 $A$ 的自伴扩展。
3. 对于$\alpha < 0$，证明$B_\alpha$恰有一个特征值$-\frac{\alpha^2}{4}$，特征函数为$e^{\alpha |x| / 2}$。
:::

::: exercise exr:sadj-two-intervals {level=3}
设$I = (0, 1) \cup (2, 3)$，$A = -i \frac{d}{dx}$在$C_c^\infty(I)$上，作用于$L^2(I)$。对$A^*$定义域中的$u$，令$b_{\mathrm{in}}(u) = (u(0), u(2))$和$b_{\mathrm{out}}(u) = (u(1), u(3))$。

1. 证明$A$具有指标$(2, 2)$。
2. 证明$A$的自伴延拓，就是$A^*$限制在$\{ u : b_{\mathrm{out}}(u) = U b_{\mathrm{in}}(u) \}$上的限制，每个酉$2 \times 2$矩阵$U$对应一个。
3. 哪些$U$给出的延拓是$(0, 1)$上和$(2, 3)$上延拓的和？哪些是长度$2$的单个圆环？
:::

::: exercise exr:sadj-astara {level=3}
设$A$是闭的稠密定义算子，设$A^* A$的定义域为$\{ x \in D(A) : A x \in D(A^*) \}$。

1. 利用@prop:sadj-adjoint-graph证明：每个$h \in \mathcal{H}$都可以写成$h = x + A^* A x$，其中$x \in D(A^* A)$。
2. 证明$D(A^* A)$是稠密的，且$A^* A$关于$\langle x, A^* A x \rangle \ge 0$是对称的。
3. 推出$A^* A$是自伴的。
:::

::: exercise exr:sadj-punctured-laplacian {level=3}
设$A = -\Delta$作用在$C_c^\infty(\mathbb{R}^3 \setminus \{0\})$和$\omega = \frac{1 - i}{\sqrt 2}$上。证明$u(x) = \frac{e^{-\omega |x|}}{|x|}$属于$L^2(\mathbb{R}^3)$和$\ker(A^* - i)$。由此推出$A$不是本质自伴的，尽管在$C_c^\infty(\mathbb{R}^3)$上的$-\Delta$是本质自伴的（@prop:sadj-laplacian）。利用$r = |x| > 0$时，$\Delta \frac{f(r)}{r} = \frac{f''(r)}{r}$。
:::

::: exercise exr:sadj-weyl-1910 {level=4 source=weyl1910b}
韦伊用@lem:sadj-weyl-circles中的圆证明了这一二择一定理，并研究了极限点情形下的点$m_\infty$。沿用@sec:sadj-weyl的记号，其中$P_b = \int_0^b |\varphi|^2$。

1. 证明$\operatorname{Im}(\overline{\psi_m(b)} \psi_m'(b)) = -y P_b \big( |m - c_b|^2 - r_b^2 \big)$，其中$c_b$和$r_b$是$D_b$的圆心和半径。
2. 设$m_\infty \in D_\infty$。证明对$\psi = \psi_{m_\infty}$，$0 \le \operatorname{Im}(\overline{\psi(b)} \psi'(b)) \le \frac{1}{4 y P_b}$成立。
3. 在极限点情形下，证明$\operatorname{Im} m_\infty = y \int_0^\infty |\psi_{m_\infty}|^2$，且$\psi_{m_\infty}$是$\tau u = z u$在$L^2(0, \infty)$中唯一的解（至多相差一个因子）。
4. 对$q = 0$、$z = i$和$\alpha = 0$，验证第3部分。
:::

::: exercise exr:sadj-von-neumann-1930 {level=4 source=vonneumann1930}
冯·诺依曼刻画了所有闭对称扩张，而不仅仅是自伴扩张。设$A$闭且对称。

1. 证明$A$的闭对称扩张$B$与从闭子空间$D_W \subset K_+$到$K_-$的等距映射$W$一一对应，对应关系由$D(B) = \{ x + u + W u : x \in D(A), \ u \in D_W \}$给出。
2. 证明$A$没有适当的对称延拓当且仅当$n_+ = 0$或$n_- = 0$。
3. 证明$-i \frac{d}{dx}$在$C_c^\infty(0, \infty)$上的闭包没有真对称扩张，也不是自伴的。
:::

::: exercise exr:sadj-robin-compute {level=2 compute=true}
利用`examples/N12/extensions`中的`RobinEigenvalues`，计算$-\frac{d^2}{dx^2}$在$(0, 1)$上、对$41$值$h = -10, -9.5, \dots, 10$的罗宾扩张$u'(0) = h u(0)$、$u'(1) = -h u(1)$的前三个特征值。

1. 验证特征值随$h$增大而增加，并找出$\lambda_2$与$0$在何处相交。
2. 对于$h = 10^2, 10^3, 10^4$，将$\lambda_k(h)$与Dirichlet特征值$(k\pi)^2$比较，并用数值方法证明$h \big( 1 - \lambda_k(h) / (k\pi)^2 \big)$趋于$4$。
3. 对于$h = -10, -20, -40$，将$\lambda_1$和$\lambda_2$与$-h^2$比较，并将$\lambda_3$与$\pi^2$比较。
:::

::: exercise exr:sadj-lean {level=2 lean=true}
在 Mathlib 中，一个具有定义域的算子是一个`LinearPMap`，记作`E →ₗ.[ℂ] E`，而`IsSelfAdjoint A`表示其伴随算子`A†`的`A† = A`。用 Lean 声明：一个复希尔伯特空间上的自伴`A`是闭的，并用`IsSelfAdjoint.isClosed`证明它。这是本章的哪个命题？
:::

## 谈谈它

- 物理学家写道：“动量算子$p = -i \frac{d}{dx}$”。向同学解释：为什么这还没有定义出$L^2(0, 1)$上的算子，以及选择$\theta$对一个圆环上的粒子意味着什么。
- 对矩阵和有界算子，对称与自伴相同。讨论：对$A_c$在$(0, 1)$上的情形，矩阵谱定理的哪一步会失效。
- 在极限圈情形下，经典粒子在有限时间内到达无穷远。讨论为何量子力学此时需要在无穷远处设定边界条件，以及这在物理上可能意味着什么。
- 项目：对$1$和$3$之间的若干$\gamma$，计算$q(x) = -x^\gamma$的韦伊圆，并猜测极限点情形在哪里结束。
