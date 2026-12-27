---
title: 对称空间
---

::: definition def:rsym-symmetric-space (对称空间)
设$M$为连通黎曼流形，且$p \in M$。点$p$处的*对称*是满足$s_p \colon M \to M$的等距变换，使得$s_p(p) = p$且$d(s_p)_p = -1$。**对称空间**是每个点都有对称的连通黎曼流形。
:::

等距变换由它在一点的值和导数确定（@thm:rgeo-isometry-rigidity）。因此，$p$处至多有一个对称，且$s_p \circ s_p = \mathrm{id}$。对$M$的每个等距变换$\varphi$
$$ \varphi \circ s_p \circ \varphi^{-1} = s_{\varphi(p)} , $$ {#eq:rsym-conjugate}
因为左边以$\varphi(p)$为不动点，且在该处的导数为$-1$。等距变换把测地线映为测地线，所以
$$ s_p(\exp_p v) = \exp_p(-v) $$ {#eq:rsym-exp}
每当$\exp_p$在$v$处有定义时。

::: theorem thm:rsym-homogeneous (对称空间是齐性的)
对称空间$M$是完备的，且对所有$x, y \in M$，存在等距变换$\varphi$满足$\varphi(x) = y$。
:::

::: proof
设$\gamma \colon [0, b) \to M$是测地线，且$b < \infty$。选取$t_0$使$\frac{b}{2} < t_0 < b$，并令$s$为$\gamma(t_0)$处的对称。曲线$c(t) = s(\gamma(2t_0 - t))$是$(2t_0 - b, 2t_0]$上的测地线。它有$c(t_0) = \gamma(t_0)$和$c'(t_0) = ds(-\gamma'(t_0)) = \gamma'(t_0)$。因此$c$把$\gamma$延拓到时间$2t_0 > b$。所以每条测地线对所有时间都有定义，由@thm:hori-hopf-rinow可知$M$是完备的。

设$x \ne y$。由同一定理可知，存在一条从$x$到$y$的最短测地线。设$m$为其中点。由@eq:rsym-exp可知，$m$处的对称性将$x$映射到$y$。
:::

所以对称空间是齐性流形。逆命题不成立：@ex:rsym-lens给出一个齐性但不对称的空间。

## 沿测地线移动

在$\mathbb{R}^n$中，关于两点的两次反射构成一个平移：$2q - (2p - x) = x + 2(q - p)$。我们沿测地线做同样的操作。

::: definition def:rsym-transvection (平动)
设$M$为对称空间，$\gamma \colon \mathbb{R} \to M$为非恒定测地线。对$t \in \mathbb{R}$，等距变换$\tau_t = s_{\gamma(t/2)} \circ s_{\gamma(0)}$是沿$\gamma$的**对称空间的平动**。
:::

@fig:rsym-transvection展示了两个步骤以及运动。

::: figure fig:rsym-transvection {fig=g8-rsym-transvection width=1.0}
双曲平面中沿测地线$\gamma$的平动。(a) $\gamma(0)$处的旗，经$s_{\gamma(0)}$（浅色）作用后的像，再经$s_{\gamma(t/2)}$作用后的像，其中$t = 1.6$。(b) 旗经$\tau_t$作用后的像，其中$t = -1.6, 0, 1.6$，以及三个点的轨道。只有轨道$\gamma$是测地线。
:::

::: proposition prop:rsym-transvection (平动)
设$\tau_t$为沿$\gamma$的平动。

1. $\tau_t(\gamma(s)) = \gamma(s + t)$，且$\tau_t$在$\gamma(s)$处的导数是沿$\gamma$从$\gamma(s)$到$\gamma(s + t)$的平行移动。
2. $\tau_s \circ \tau_t = \tau_{s + t}$，且$(t, x) \mapsto \tau_t(x)$是光滑的。该流的速度$X$是基灵场，沿$\gamma$有$X = \gamma'$和$\nabla X = 0$。
:::

::: proof
*第一部分.* 由 @eq:rsym-exp $s_{\gamma(a)}(\gamma(s)) = \gamma(2a - s)$. 所以 $\tau_t(\gamma(s)) = s_{\gamma(t/2)}(\gamma(-s)) = \gamma(s + t)$. 设 $E$ 是沿 $\gamma$ 的平行场。等距映射将平行场变为平行场。所以 $s \mapsto d(s_{\gamma(a)}) E(s)$ 沿 $s \mapsto \gamma(2a - s)$ 平行，且在 $s = a$ 处为 $-E(a)$. 因此 $d(s_{\gamma(a)}) E(s) = -E(2a - s)$. 两步这样的操作得到 $d\tau_t E(s) = E(s + t)$.

*第二部分，群律。* 由第一部分可知，变换$\tau_s \circ \tau_t$和$\tau_{s + t}$在$\gamma(0)$处具有相同的值和相同的导数。因此它们相等。

*光滑性。* 称$x \in M$为好的，如果$\tau_t(x)$和$d(\tau_t)_x$光滑依赖于$t$。由第1部分可知，点$\gamma(0)$是好的。若$x$是好的，且$B$是围绕$x$的正常球，则$\tau_t(\exp_x w) = \exp_{\tau_t(x)}(d(\tau_t)_x w)$在$(t, w)$上光滑，所以$\tau$在$\mathbb{R} \times B$上光滑，且$B$的所有点都是好的。由齐性，所有点周围都有同一半径的正常球。所以好点集是既开又闭的，它就是$M$。

*场。* 流$\tau$由等距变换组成，所以$X$是基灵场，且由第1部分得$X_{\gamma(s)} = \gamma'(s)$。设$v \in T_{\gamma(s)}M$，并设$c$是满足$c'(0) = v$的曲线。由@eq:lcc-symmetry得，在$t = u = 0$处有$\nabla_v X = D_u \partial_t \tau_t(c(u)) = D_t \partial_u \tau_t(c(u)) = D_t \, d\tau_t(v)$。这就是$0$，因为$t \mapsto d\tau_t(v)$是平行的。
:::

沿测地线的平行移动是整个空间运动的导数。

## 两组例子

::: example ex:rsym-group (紧群)
设$G$是带有双不变度量的连通李群。每个紧致连通李群都有这样的度量（@prop:rmet-biinvariant）。反演$s_e(x) = x^{-1}$在$e$处的导数是$-1$。对$h \in G$有$x^{-1} = h^{-1} (x h^{-1})^{-1}$。所以$s_e$在$h$处的导数依次是：右平移的导数、在$T_eG$上的$-1$、左平移的导数。因此$s_e$是等距变换。$g$处的对称是$s_g(x) = g \, x^{-1} g$。曲线$\gamma(t) = \exp(tX)$是测地线，因为$\nabla_X X = \frac{1}{2}[X, X] = 0$（@prop:lcc-biinvariant）。沿它的传递是$\tau_t(x) = \exp(\frac{t}{2}X) \, x \exp(\frac{t}{2}X)$。
:::

::: example ex:rsym-cpn (复射影空间)
群$\mathrm{U}(n + 1)$以等距变换作用在$\mathbb{C}P^n$上，并把任一点移到任一点。设$p = [1 : 0 : \dots : 0]$。对角矩阵$\operatorname{diag}(1, -1, \dots, -1)$给出映射$[1 : z] \mapsto [1 : -z]$，其中$z \in \mathbb{C}^n$。所以它是$p$处的对称，且$\mathbb{C}P^n$是对称空间。它的不动点是$p$以及所有形如$[0 : z]$的点，这些点构成$\mathbb{C}P^{n-1}$。
:::

对称可以有不等于$p$的其他不动点，但由@eq:rsym-exp，$p$在这些不动点中总是孤立的。

::: check chk:rsym-definition
1. @thm:rsym-homogeneous的证明在哪里用到$t_0 > \frac{b}{2}$？
2. 一个半径为$\mathbb{R}^2$的开球是对称空间吗？
3. 对$\gamma$赤道，$\tau_t$在$S^2$上是什么？对哪些$t$有$\tau_t = \mathrm{id}$？
:::
