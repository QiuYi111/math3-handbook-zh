---
title: 酉群
---

本章的证明把连续的$g : [a, b] \to \mathcal{H}$当作黎曼和的范数极限来处理，并将它与积分结合起来。然后$\langle y, \int_a^b g \, dt \rangle = \int_a^b \langle y, g \rangle \, dt$、$\lVert \int_a^b g \, dt \rVert \le \int_a^b \lVert g \rVert \, dt$、$\frac1h \int_t^{t + h} g \, ds \to g(t)$和有界算子都可以穿过积分号。在$[0, \infty)$上，它是$\int_0^T$的极限，当$\int_0^\infty \lVert g \rVert \, dt < \infty$成立时存在。

::: definition def:ston-unitary-group (强连续酉群)
一个**强连续酉群**，或称**一参数酉群**，在$\mathcal{H}$上是指从$\mathbb{R}$到$\mathcal{H}$上的酉算子的映射$t \mapsto U(t)$，满足$U(0) = I$、$U(s + t) = U(s) U(t)$，对所有实数$s$和$t$成立，并且对每一个$x \in \mathcal{H}$，函数$t \mapsto U(t) x$是连续的。
:::

然后 $U(-t) = U(t)^{-1} = U(t)^*$，且在 $t = 0$ 处的连续性已足够，因为 $\lVert U(t + h) x - U(t) x \rVert = \lVert U(t) (U(h) x - x) \rVert = \lVert U(h) x - x \rVert$。@eq:ston-free-groups 的群 $e^{-itH}$ 都属于此类。它们在范数下不连续：对每一个 $t \ne 0$，都有 $\lVert e^{-itH} - I \rVert = 2$。

::: definition def:ston-generator (生成元)
酉群的**生成元**$U$是算子$A$，满足
$$ D(A) = \{ x \in \mathcal{H} : \lim_{t \to 0} \frac{U(t) x - x}{t} \text{ exists} \} , \qquad i A x = \lim_{t \to 0} \frac{U(t) x - x}{t} . $$ {#eq:ston-generator}
:::

选取因子$i$，是为了让$U(t) = e^{itA}$在$A$为自伴算子时成立，如下面的结果所示。由@ex:ston-free-gaussian及其后的计算可知，$t \mapsto e^{-itH}$的生成元延拓了$-H$。

::: proposition prop:ston-exp (自伴算子的指数)
设$A$为自伴算子，$U(t) = e^{itA}$是$e^{it\lambda}$关于$A$的函数。

1. $U$是一个强连续的酉群。
2. $x \in D(A)$ 当且仅当 $(U(t) x - x)/t$ 当 $t \to 0$ 趋于极限时，该极限为 $i A x$。因此，$U$ 的生成元是 $A$。
3. $U(t) D(A) = D(A)$ 和 $A U(t) x = U(t) A x$ 对于 $x \in D(A)$。对于这样的 $x$，$t \mapsto U(t) x$ 是可导的，导数为 $i A U(t) x$。
:::

::: proof
设$f_t(\lambda) = e^{it\lambda}$。*第一部分。* 由于$|f_t| = 1$，由@prop:ston-calculus-rules的第一部分可知，$U(t)$有界，范数为$1$。由@prop:spub-integral、$U(t)^* = \overline{f_t}(A) = f_{-t}(A) = U(-t)$和$U(s) U(t) = (f_s f_t)(A) = U(s + t)$可知，且因$f_t$有界，等号成立。因此$U(t)^* U(t) = U(t) U(t)^* = U(0) = I$，且$U(t)$是酉算子。由于$t \to 0$，$f_t \to 1$逐点收敛于$|f_t| \le 1$，所以由@prop:ston-calculus-rules的第三部分得$U(t) x \to x$。

*第二部分。* 设$B$为生成元。设$x \in D(A)$，并设$g_t(\lambda) = (e^{it\lambda} - 1)/t$对$t \ne 0$成立。则由@prop:spub-integral中的规则$f(A) + c = (f + c)(A)$得$g_t(A) = (U(t) - I)/t$。由于$|e^{i\theta} - 1| \le |\theta|$，有$|g_t(\lambda)| \le |\lambda|$和$g_t(\lambda) \to i\lambda$。函数$F(\lambda) = |\lambda|$满足$D(F(A)) = D(A)$，因为两者都是$x$且$\int \lambda^2 \, d\mu_x < \infty$。因此，由@prop:ston-calculus-rules的第三部分得$g_t(A) x \to i A x$。故$x \in D(B)$且$B x = A x$，即$A \subset B$。

现在$B$是对称的：对于$x, z \in D(B)$、$\langle (U(t) x - x)/t, z \rangle = \langle x, (U(-t) z - z)/t \rangle$，以及$t \to 0$，这得到$\langle i B x, z \rangle = \langle x, -i B z \rangle$。对称算子属于其伴随算子，取伴随会反转包含关系，因此$A \subset B \subset B^* \subset A^* = A$。故得$B = A$。

*第三部分。* 由@prop:spub-integral的第3部分，结合有界函数$f_t$，有$A U(t) = (\lambda f_t)(A)$且$D((\lambda f_t)(A)) = D(A)$，因为$|\lambda f_t(\lambda)| = |\lambda|$。所以$U(t) x \in D(A)$当且仅当$x \in D(A)$，且由包含关系$U(t) A \subset (f_t \lambda)(A)$，对$x \in D(A)$有$A U(t) x = (\lambda f_t)(A) x = U(t) A x$。最后$(U(t + h) x - U(t) x)/h = U(t) (U(h) x - x)/h \to U(t) i A x = i A U(t) x$。
:::

所以对$x \in D(A)$，轨道$u(t) = e^{itA} x$满足$u' = i A u$，且$u(0) = x$。当$A = -H$时，这就是$u' = -iHu = i \Delta u$，即@thm:fpde-schrodinger的自由薛定谔方程。@exr:ston-exp-multiplication通过乘法形式给出了该命题的另一种证明。

::: example ex:ston-translations (直线上的平移)
设$(T(s) u)(x) = u(x + s)$在$L^2(\mathbb{R})$上，其变换为$e^{2\pi i s \xi} \hat u(\xi)$。设$P = -i \, d/dx$在$H^1(\mathbb{R})$上。由@ex:spub-momentum知，$P$是自伴算子且$f(P) = \mathcal{F}^{-1} M_{f(2\pi\xi)} \mathcal{F}$，因此$e^{isP}$是乘子$e^{2\pi i s \xi}$，即$T(s)$。由@prop:ston-exp知，平移构成一个强连续酉群，其生成元为$P$：商空间$(T(t) u - u)/t$在$L^2$中收敛当且仅当$u \in H^1(\mathbb{R})$，且极限为$i P u = u'$。

对$u = \chi_{[0, 1]}$和$0 < |t| \le 1$，$T(t) u - u$只在测度为$2|t|$的集合上取$\pm 1$，所以这个函数的范数为$(2/|t|)^{1/2} \to \infty$。@fig:ston-generator将它与高斯函数$e^{-\pi x^2}$作比较，后者的范数趋于$\lVert u' \rVert = (\pi / \sqrt 2)^{1/2}$。
:::

::: figure fig:ston-generator {fig=n12-ston-generator width=0.95}
(a) 商$(T(t) u - u)/t$在$u = e^{-\pi x^2}$处的$t = 0.5$、$0.2$和$0.05$，以及$u'$（虚线）。(b) 它们相对于$t$的范数，以及$\chi_{[0, 1]}$的范数，增长类似于$(2/t)^{1/2}$。
:::

::: example ex:ston-rotations (圆的旋转)
设$\mathbb{T} = \mathbb{R} / 2\pi\mathbb{Z}$，取测度$d\theta / 2\pi$下的$L^2(\mathbb{T})$，并设$(R(s) f)(\theta) = f(\theta + s)$。通过$\theta = 2\pi x$把@ex:spub-periodic移到$\mathbb{T}$，则$H^1$中的周期函数上的算子$A = -i \, d/d\theta$是自伴的，基底$e_k = e^{ik\theta}$是正交规范基，且$A e_k = k e_k$。因此$E(\Omega) = \sum_{k \in \Omega} \langle e_k, \cdot \rangle e_k$且$e^{isA} e_k = e^{iks} e_k = R(s) e_k$，进而$R(s) = e^{isA}$且$R(2\pi) = I$，因为$e^{2\pi i k} = 1$；@fig:ston-group画出了一条轨道。
:::

::: figure fig:ston-group {fig=n12-ston-group width=0.95}
(a) $f = e_1 + \frac i2 e_2$ 的轨道，通过其两个系数的实部绘制，$(\cos s, -\frac12 \sin 2s)$ 对应 $0 \le s \le 2\pi$。 (b) $\operatorname{Re} R(s) f$ 对应 $s = 0$、$\frac\pi3$ 和 $\frac{2\pi}3$。
:::

同样的论证表明，一个群 $e^{itA}$ 的周期为 $2\pi$ 当且仅当 $\sigma(A) \subset \mathbb{Z}$，而 @exr:ston-oscillator-period 将此结果应用于振子。

::: check chk:ston-groups
1. 设$A$为自伴算子且$A x = \lambda x$。证明$e^{itA} x = e^{it\lambda} x$。
2. 求实数 $a$ 的生成元 $U(t) = e^{iat} I$，及其定义域。
:::
