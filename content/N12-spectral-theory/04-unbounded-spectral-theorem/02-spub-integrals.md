---
title: 无界函数的积分
---

设$E$是$\mathbb{R}$、$\mathbb{C}$或$\mathbb{R}^n$上的投影值测度（@def:spbd-pvm），其谱测度为$\mu_x(\Omega) = \langle x, E(\Omega) x \rangle = \lVert E(\Omega) x \rVert^2$。第 3 章在$\mathbb{R}$和$\mathbb{C}$上工作；在$\mathbb{R}^n$上定义和证明都相同。由@prop:spbd-pvm-integral，有界博雷尔函数$f$的积分为$I(f) = \int f \, dE \in B(\mathcal{H})$，其中满足
$$ \lVert I(f) x \rVert^2 = \int |f|^2 \, d\mu_x . $$ {#eq:spub-bounded-norm}
对于无界$f$，右边可能为无穷，它说明了$I(f)$可以定义的位置。常常用到两个事实。首先，对于有界$g$，$E(\Omega) I(g) = I(\chi_\Omega g)$，因此由@eq:spub-bounded-norm
$$ \mu_{I(g) x}(\Omega) = \lVert I(\chi_\Omega g) x \rVert^2 = \int_\Omega |g|^2 \, d\mu_x , \qquad \text{that is,} \qquad d\mu_{I(g) x} = |g|^2 \, d\mu_x . $$ {#eq:spub-measure-change}
其次，$\mu_{x + y}(\Omega) = \lVert E(\Omega) x + E(\Omega) y \rVert^2 \le 2 \mu_x(\Omega) + 2 \mu_y(\Omega)$。

::: proposition prop:spub-integral (无界函数的积分)
设$f$是处处有限的复值博雷尔函数，并设$D_f = \{ x \in \mathcal{H} : \int |f|^2 \, d\mu_x < \infty \}$。

1. $D_f$是稠密子空间。设$\Omega_n = \{ |f| \le n \}$和$f_n = f \chi_{\Omega_n}$。对于$x \in D_f$，极限$I(f) x = \lim_n I(f_n) x$存在，且算子$I(f) = \int f \, dE$在$D(I(f)) = D_f$上满足
$$ \lVert I(f) x \rVert^2 = \int |f|^2 \, d\mu_x , \qquad \langle x, I(f) x \rangle = \int f \, d\mu_x . $$ {#eq:spub-unbounded-norm}
2. $I(f)$是闭的，$I(f)^* = I(\overline f)$，且对$x \in D_f = D(I(f)^*)$有$\lVert I(f) x \rVert = \lVert I(f)^* x \rVert$。所以$I(f)$是正规的；当$f$为实值时它是自伴的。
3. 若$g$有界，则$I(f) I(g) = I(f g)$，且$I(g) I(f) \subset I(f g)$。对常数$c$，有$I(f) + c = I(f + c)$。
4. 对任意博雷尔函数$g$，有$I(f) + I(g) \subset I(f + g)$和$I(f) I(g) \subset I(f g)$，其中$D(I(f) I(g)) = D_g \cap D_{fg}$。
:::

::: proof
*第 1 部分。* 由上面的第二个事实，$D_f$是子空间。设$x \in \mathcal{H}$。在$g = \chi_{\Omega_n}$下应用@eq:spub-measure-change，得$\int |f|^2 \, d\mu_{E(\Omega_n) x} = \int_{\Omega_n} |f|^2 \, d\mu_x \le n^2 \lVert x \rVert^2$，所以$E(\Omega_n) x \in D_f$。由于$f$有限，$\Omega_n$增大到整个空间，且由@eq:spbd-pvm得$E(\Omega_n) x \to x$。所以$D_f$是稠密的。

设 $x \in D_f$。由 @eq:spub-bounded-norm得 $\lVert I(f_n) x - I(f_m) x \rVert^2 = \int |f_n - f_m|^2 \, d\mu_x$。被积函数逐点趋于 $0$，且不超过 $|f|^2 \in L^1(\mu_x)$，因此由控制收敛定理（@thm:mct-dominated）可知 $I(f_n) x$是柯西序列。其极限 $I(f) x$关于 $x$是线性的，且满足 $\lVert I(f) x \rVert^2 = \lim \int |f_n|^2 \, d\mu_x = \int |f|^2 \, d\mu_x$。另外，由 @prop:spbd-pvm-integral知 $\langle x, I(f_n) x \rangle = \int f_n \, d\mu_x$，由于 $|f_n| \le |f| \le 1 + |f|^2$成立且 $\mu_x$有限，由控制收敛定理可得 @eq:spub-unbounded-norm的第二个公式。

*第三部分.* 设 $x \in \mathcal{H}$。由 @eq:spub-measure-change、$\int |f|^2 \, d\mu_{I(g) x} = \int |f g|^2 \, d\mu_x$，可知 $I(g) x \in D_f$ 当且仅当 $x \in D_{fg}$。对于这样的 $x$，有 $I(f) I(g) x = \lim I(f_n) I(g) x = \lim I(f_n g) x$。现在 $f_n g = (f g) \chi_{\Omega_n}$。$f_n g$ 以及 $f g$ 的截断项逐点收敛于 $f g$，且被 $|f g|$ 有界，因此由 @eq:spub-bounded-norm 及控制收敛定理得 $I(f_n g) x \to I(f g) x$。所以 $I(f) I(g) = I(f g)$。若 $x \in D_f$，则 $x \in D_{fg}$，因为 $|f g| \le \sup |g| \, |f|$，且 $I(g) I(f) x = \lim I(g) I(f_n) x = \lim I(g f_n) x = I(f g) x$。常数的规则是明确的，因为 $D_{f + c} = D_f$ 和 $(f + c) \chi_{\Omega_n} - f_n - c \to 0$ 有界。

*第二部分.* 写出$T = I(f)$和$S = I(\overline f)$，定义域均为$D_f$。对于$x, y \in D_f$，由$\langle S y, x \rangle = \lim \langle I(\overline{f_n}) y, x \rangle = \lim \langle y, I(f_n) x \rangle = \langle y, T x \rangle$通过@prop:spbd-pvm-integral得$S \subset T^*$。反之，设$y \in D(T^*)$和$z = T^* y$。对每一个$x$，第三部分给出$T E(\Omega_n) x = I(f_n) x$，因此得$\langle E(\Omega_n) z, x \rangle = \langle y, T E(\Omega_n) x \rangle = \langle y, I(f_n) x \rangle = \langle I(\overline{f_n}) y, x \rangle$。故有$I(\overline{f_n}) y = E(\Omega_n) z$，且$\int_{\Omega_n} |f|^2 \, d\mu_y = \lVert E(\Omega_n) z \rVert^2 \le \lVert z \rVert^2$。由单调收敛性（@thm:mct-monotone）得$y \in D_f$。所以$T^* = S$。将$\overline f$代入$f$的位置，同样可得$S^* = T$，因此$T$是闭集，因其为伴随算子。最后，$\lVert T x \rVert^2 = \int |f|^2 \, d\mu_x = \lVert S x \rVert^2$对$x \in D_f$成立。

第四部分是@exr:spub-integral-rules。
:::

第4部分的包含关系可能是严格的。如果$f(\lambda) = \lambda$和$g(\lambda) = -\lambda$，则$f + g = 0$和$I(f + g) = 0$处处有定义，而$I(f) + I(g)$仅在$D_f$上有定义。$x$是否包含于$D_f$，仅取决于$\mu_x$的尾部。两个单位向量可能位于它的两侧（@fig:spub-domain）。

::: figure fig:spub-domain {fig=n12-spub-domain width=0.95}
两个单位向量 $x$ 和 $y$，对应于算子 $A = \int \lambda \, dE$ 的 @sec:spub-opening。 (a) $\mu_x$ 的密度，与 $e^{-\lambda/2\pi} \lambda^{-1/2}$ 成正比，以及 $\mu_y$ 的密度，与 $(1 + \lambda)^{-5/2}$ 成正比，以对数坐标表示。$\mu_y$ 的尾部更重。 (b) 部分积分 $\int_0^\Lambda \lambda^2 \, d\mu$。对于 $x$，积分收敛，因此 $x \in D(A)$。对于 $y$，积分增长如 $\Lambda^{1/2}$，因此 $y \notin D(A)$。
:::

::: pitfall
复测度 $\langle y, I(f) x \rangle = \int f \, d\mu_{y, x}$ 对 $\mu_{y, x}(\Omega) = \langle y, E(\Omega) x \rangle$ 成立于 $x \in D_f$ 以及每一个 $y$（@exr:spub-integral-rules），但对其他 $x$ 并不定义 $I(f) x$。若 $x \notin D_f$，积分仍可能对许多 $y$ 存在。对于 $E$ 的 @sec:spub-opening 和 $f(\lambda) = \lambda$，取 $\hat x(\xi) = (1 + \xi^2)^{-1}$，它不在 $D_f$ 中，以及任意具有紧支集的 $y$（$\hat y$）。
:::

::: check chk:spub-integrals
1. 设$E$是作用于$\ell^2$上的对角算符在$\mathbb{R}$上的投影值测度，$E(\Omega) x = \sum_{n : n \in \Omega} x_n \delta_n$。求$D_f$和$I(f)$关于$f(\lambda) = \lambda^2$的值。
2. 证明当 $f$ 有界时，$D_f = \mathcal{H}$ 成立，且此时 $I(f)$ 是 @prop:spbd-pvm-integral 的算子。
:::
