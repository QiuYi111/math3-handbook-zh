---
title: 由对称性得到的场，以及焦点
---

## Killing场

::: proposition prop:jac-killing (Killing场是Jacobi场)
设$X$是$M$上的基灵场，$\gamma \colon I \to M$是一条测地线。则$J(t) = X_{\gamma(t)}$是沿$\gamma$的雅可比场，且满足$J' = \nabla_{\gamma'} X$。
:::

::: proof
设 $[a, b] \subseteq I$，并设 $\psi_s$为 $X$的流。其定义域是开集（@thm:vff-fundamental-flows），且包含紧致集 $\{0\} \times \gamma([a, b])$。因此，对 $t \in [a, b]$ 和小 $|s|$，$f(s, t) = \psi_s(\gamma(t))$ 有定义且光滑。由于 $\mathcal{L}_X g = 0$，映射 $\psi_s$是局部等距。所以每条曲线 $t \mapsto f(s, t)$都是测地线。由 @thm:jac-equation 可知，$\partial_s f(0, t) = X_{\gamma(t)}$是 $[a, b]$上的雅可比场。由 @thm:lcc-along-curve可得，其导数为 $\nabla_{\gamma'} X$。
:::

只要拥有足够的等距变换，就能找到所有雅可比场，而无需涉及曲率。

::: example ex:jac-cpn ($\mathbb{C}P^n$中的共轭点)
取 @def:rmet-fubini-study的度量，其中 $K$从 $1$ 到 $4$。设 $\pi \colon S^{2n+1} \to \mathbb{C}P^n$为投影，且
$$ \gamma(t) = \pi(c(t)) , \qquad c(t) = \cos t \, z + \sin t \, w , \qquad |z| = |w| = 1 , \quad \langle z, w \rangle_{\mathbb{C}} = 0 , $$
一条单位速度的测地线（@ex:rgeo-cpn）。$\mathbb{C}^{n+1}$的酉变换作为等距作用在 $\mathbb{C}P^n$上。我们使用其中固定 $z$ 的变换。

*将 $w$ 旋转一个相位。* 满足 $w \mapsto e^{is} w$ 且固定 $w^\perp$ 的映射把 $c$ 映到 $\cos t \, z + \sin t \, e^{is} w$。在 $s = 0$ 处的导数是 $\sin t \, iw$。我们需要它的水平部分，所以减去沿纤维单位向量 $ic = \cos t \, iz + \sin t \, iw$ 的部分：
$$ \sin t \, iw - \sin^2 t \, (\cos t \, iz + \sin t \, iw) = \sin t \cos t \, (\cos t \, iw - \sin t \, iz) . $$ {#eq:jac-cpn-phase}
最后一个括号是一个单位向量。因此这个雅可比场的长度为$|\sin t \cos t| = \frac{1}{2} |\sin 2t|$。

*将 $w$ 转向 $u$。* 设 $u$ 是满足 $\langle z, u \rangle_{\mathbb{C}} = \langle w, u \rangle_{\mathbb{C}} = 0$ 的单位向量。将向量对 $(w, u)$ 旋转角度 $s$ 的映射给出 $\cos t \, z + \sin t (\cos s \, w + \sin s \, u)$。其导数为 $\sin t \, u$，它是水平的，长度为 $|\sin t|$。向量 $u$ 张成一个实维数为 $2(n + 1) - 4 = 2n - 2$ 的空间。

*这些就是全部。* 两种类型都在 $t = 0$ 处为零。它们在该点的导数分别是 $iw$ 和 $u$。在 $z$ 处的水平空间的实维数是 $2n$，其中与 $w$ 正交的向量由 $iw$ 和所有 $u$ 张成。因此，所有满足 $J(0) = 0$ 和 $J \perp \gamma'$ 的雅可比场构成 $2n - 1$ 维空间，我们得到了它的一组基。对于满足 $|u| = 1$ 的 $J'(0) = a \, iw + b \, u$，
$$ |J(t)|^2 = \tfrac{1}{4} a^2 \sin^2 2t + b^2 \sin^2 t , \qquad \theta(t) = \tfrac{1}{2} \sin 2t \, \sin^{2n-2} t = \sin^{2n-1} t \cos t . $$ {#eq:jac-cpn}
它们是 @fig:jac-cpn 的两个因子。满足 $b \ne 0$ 的场仅在 $\pi$ 的整数倍处为零。因此，对 $0 < t \le \pi$，共轭点是 $\gamma(\frac{\pi}{2}) = [w]$，重数为 $1$，以及 $\gamma(\pi) = [z]$，重数为 $2n - 1$。在 $\mathbb{C}P^2$ 中，一个方向的因子是 $\frac{1}{2} \sin 2t$，两个方向的因子是 $\sin t$。

这与 @cor:rcur-cpn 一致：对 $w, iw$ 张成的平面，$K = 4$ 成立，因为 $\mathrm{sn}_4(t) = \frac{1}{2} \sin 2t$；而对 $w, u$ 张成的平面，$K = 1$ 成立。对于 $n = 1$，不存在 $u$，且两个共轭点的重数都是 $1$。这是半径为 $\frac{1}{2}$ 的球面。
:::

::: figure fig:jac-cpn {fig=g8-jac-cpn width=1.0}
$\mathbb{C}P^2$中半径为$r$的球面。(a) 映射$\xi \mapsto \exp_p(r\xi)$拉伸相位的方向$iw$、$\frac{1}{2} |\sin 2r|$以及方向$u$、$\sin r$的倍数。(b) 平面内$u$（横向）和$iw$（纵向）上的小圆的像，其中$r = \frac{\pi}{8}, \frac{\pi}{4}, \frac{3\pi}{8}, \frac{\pi}{2}$。在$\frac{\pi}{2}$处它是一条线段。
:::

在 $r = \frac{\pi}{2}$ 处，球面沿相位圆周收缩为所有满足 $w \perp z$ 的 $[w]$ 的集合，这是一个 $\mathbb{C}P^{n-1}$。这是 $[z]$ 的共轭轨迹。

## 焦点

现在把第一个点换成一个子流形 $S \subset M$，并取从 $S$ 正交出发的测地线。设 $p \in S$，设 $\nu$ 为 $S$ 在 $p$ 处的法向量，且 $\nu \ne 0$，并对 $0 \le t \le b$ 设 $\gamma(t) = \exp_p(t\nu)$。设 $S_\nu$ 为 $T_pS$ 的对称映射，满足 $\langle S_\nu X, Y \rangle = \langle \mathrm{II}(X, Y), \nu \rangle$。

::: definition def:jac-focal (焦点)
一个沿$\gamma$的$S$-雅可比场是满足$J$的雅可比场。
$$ J(0) \in T_pS , \qquad J'(0) + S_\nu J(0) \perp T_pS . $$ {#eq:jac-focal}
对于 $0 < t_0 \le b$，如果存在非零的 $S$-雅可比场 $J \ne 0$ 满足 $J(t_0) = 0$，则点 $\gamma(t_0)$ 是子流形 $S$ 沿 $\gamma$ 的**焦点**。这些场构成的空间的维数称为其重数。
:::

::: proposition prop:jac-focal (正态测地线族)
沿$\gamma$的$S$-雅可比场是族$f(s, t) = \exp(t \, \nu(s))$的场$\partial_s f(0, t)$，其中$\nu(s)$是$S$沿曲线$\sigma(s)$的一个光滑法场，该曲线在$S$中，满足$\sigma(0) = p$和$\nu(0) = \nu$。它们构成一个$n$维空间。
:::

::: proof
设 $f$ 为这样的族。如同 @thm:jac-equation 的证明中那样，对小的 $|s|$，它在 $[0, b]$ 上存在，且 $J = \partial_s f(0, t)$ 是雅可比场。于是 $J(0) = \sigma'(0) \in T_pS$ 且 $J'(0) = D_s \nu(0)$。对于沿 $\sigma$ 的 $S$ 的切向量场 $Y(s)$，有 $\langle \nu, Y \rangle = 0$。因此在 $s = 0$ 处有 $\langle D_s \nu, Y \rangle = -\langle \nu, D_s Y \rangle = -\langle \nu, \mathrm{II}(\sigma', Y) \rangle = -\langle S_\nu \sigma', Y \rangle$。这就是 @eq:jac-focal。

反过来，设$J$满足@eq:jac-focal。取一条位于$S$中的曲线$\sigma$，且满足$\sigma'(0) = J(0)$。令$W(s)$为$\nu + sJ'(0)$在$M$中沿$\sigma$的平行移动，令$\nu(s)$为$W(s)$中垂直于$S$的部分。对于沿$\sigma$的法向场$\eta(s)$，有$\langle W - \nu(s), \eta \rangle = 0$。在$s = 0$处的导数，其中$W - \nu(s) = 0$，为$\langle J'(0) - D_s \nu(0), \eta \rangle = 0$。因此$D_s \nu(0)$与$J'(0)$具有相同的法向部分。由证明的第一部分及@eq:jac-focal可知，它们具有相同的切向部分$-S_\nu J(0)$。所以$\nu(s)$的族具有场$J$。

无论怎样选取，一个 $S$-雅可比场都由 $J(0) \in T_pS$ 和 $J'(0)$ 的法向部分决定。维数之和为 $n$。
:::

若 $S$ 是一个点，则条件是 $J(0) = 0$，此时焦点就是共轭点。一般地，$t\gamma'$ 是一个在 $t > 0$ 上无零点的 $S$-雅可比场，所以重数至多为 $n - 1$。

::: example ex:jac-centres (曲率中心)
设 $S \subset \mathbb{R}^n$ 是超曲面，在 $p$ 处有单位法向量 $\nu$，并设 $e_i$ 是 $S_\nu$ 的特征向量，特征值为 $\kappa_i$。在 $\mathbb{R}^n$ 中，雅可比场关于 $t$ 是线性的。因此 $S$-雅可比场是 $t\nu$ 的和：
$$ J_i(t) = (1 - t\kappa_i) \, e_i . $$ {#eq:jac-centres}
沿 $p + t\nu$ 的焦点是满足 $\kappa_i > 0$ 的点 $p + \frac{1}{\kappa_i} \nu$。它们是这一侧的曲率中心。正的 $\kappa_i$ 表示 $S$ 朝 $\nu$ 弯曲。

对于平面中半径为 $r$ 的圆和内法向量 $\nu = -x/r$，有 $\kappa = \frac{1}{r}$（参见 @ex:rcur-hypersurface，那里 $\nu$ 指向外）。所以中心是唯一的焦点。对于外法向量，$\kappa = -\frac{1}{r}$，没有焦点。
:::

对于平面曲线，焦点构成其渐屈线（@prop:scv-evolute-centres），也就是法线的包络（@fig:jac-focal）。如同 @eq:jac-envelope 中那样，当 $\rho = \frac{1}{\kappa}$ 时，渐屈线的速度为 $\rho' \nu$，并在 $\rho'$ 变号处出现尖点。

::: figure fig:jac-focal {fig=g8-jac-focal width=0.8}
椭圆的半轴为 $2$ 和 $1.4$，其法线画在内侧并延伸到焦点处。焦点构成粗曲线，即椭圆的渐屈线。它有四个尖点，分别对应椭圆的四个顶点。
:::

::: check chk:jac-killing
1. 沿 $S^2$ 的赤道，哪个雅可比场来自绕极轴的旋转？哪个来自绕赤道上一点的旋转？
2. 在 $\mathbb{C}P^3$ 中长度为 $2\pi$ 的测地线上，求共轭点及其重数。
3. 求 $\mathbb{R}^3$ 中半径为 $r$ 的圆的焦点，其中单位法向量 $\nu$ 与指向圆心的方向成角 $\beta$。
:::
