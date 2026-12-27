---
title: 闭算子与图范数
---

无界算子不连续，所以它的定义域中的序列$x_n \to x$未必使$A x_n$收敛。最多只能要求：当极限存在时，它应当是正确的结果。这就是 N7（@def:omap-closed-operator）中的闭算子：$A$是闭的，当且仅当$\Gamma(A)$在$\mathcal{H} \oplus \mathcal{H}$中是闭的。用序列来表述，$A$是闭的，当且仅当
$$ x_n \in D(A) , \quad x_n \to x , \quad A x_n \to y \qquad \Longrightarrow \qquad x \in D(A) \text{ and } A x = y . $$ {#eq:ubd-closed-sequences}
作用于整个$\mathcal{H}$的有界算子是闭算子。根据闭图像定理（@thm:omap-closed-graph），具有$D(A) = \mathcal{H}$的闭算子是有界的。

## 图范数

::: definition def:ubd-graph-norm (图范数)
设$A$是$\mathcal{H}$中的一个算子。$A$的**图范数**是$D(A)$上的一个范数，由下式给出
$$ \lVert x \rVert_A^2 = \lVert x \rVert^2 + \lVert A x \rVert^2 , $$ {#eq:ubd-graph-norm}
其内积为$\langle x, y \rangle_A = \langle x, y \rangle + \langle A x, A y \rangle$。
:::

映射$x \mapsto (x, A x)$是$(D(A), \lVert \cdot \rVert_A)$到$\Gamma(A)$的线性等距映射，具有$\mathcal{H} \oplus \mathcal{H}$的范数。在图形范数下，$A$是$D(A)$到$\mathcal{H}$的有界映射，范数至多为$1$。

::: proposition prop:ubd-closed-graph-norm (闭意味着在图范数下完备)
一个算子$A$是闭的，当且仅当$D(A)$在图范数下是完备的。那么$(D(A), \langle \cdot, \cdot \rangle_A)$是一个希尔伯特空间。
:::

::: proof
等距映射$x \mapsto (x, A x)$从$(D(A), \lVert \cdot \rVert_A)$映到$\Gamma(A)$，这表明$D(A)$完备当且仅当$\Gamma(A)$完备，也就是在完备空间$\mathcal{H} \oplus \mathcal{H}$中闭。图范数来自$\langle \cdot, \cdot \rangle_A$。
:::

@fig:ubd-graph依次画出对角算子的各个坐标。

::: figure fig:ubd-graph {fig=n12-ubd-graph width=0.7}
$A e_k = k e_k$在$\ell^2$平面上，以$x$和$A x$的第$k$个坐标为变量的图像：直线$y = k x$，对于$k = 1, 2, 4, 8$。这些直线趋向于垂直轴$\{0\} \oplus \mathcal{H}$，因此$A$无界，但每条直线仅与之相交于$0$。
:::

## 闭算子

::: example ex:ubd-multiplication-closed
每个乘法算子$M_g$都是闭的。设$f_n \in D(M_g)$，且$f_n \to f$、$g f_n \to h$都在$L^2$中。由@thm:lsp-riesz-fischer可知，存在子列$f_{n_k}$几乎处处收敛于$f$；由同一定理，再取一个子列，使得$g f_{n_k} \to h$几乎处处成立。沿这个子列，$g f_{n_k} \to g f$几乎处处成立，所以$h = g f$几乎处处成立。因此$g f \in L^2$，且$f \in D(M_g)$、$M_g f = h$。
:::

对导数，我们需要用图范数来估计$u$的值。对于$u \in H^1(0, 1)$和$x, t \in [0, 1]$，由@eq:ubd-ftc得$u(x) = u(t) + \int_t^x u'$。在$t \in [0, 1]$上积分，并对$(0, 1)$上的任意函数使用$\lVert w \rVert_1 \le \lVert w \rVert_2$：
$$ \max_{0 \le x \le 1} |u(x)| \le \int_0^1 |u| + \int_0^1 |u'| \le \lVert u \rVert_2 + \lVert u' \rVert_2 \le \sqrt 2 \, \lVert u \rVert_{A_{max}} . $$ {#eq:ubd-sup-bound}

::: example ex:ubd-derivative-closed
$A_{max}$、$A_0$和$A_{per}$都是@eq:ubd-four-domains中的闭算子。设$u_n \in H^1(0, 1)$，且$u_n \to u$、$u_n' \to v$都在$L^2(0, 1)$中。那么$(u_n)$在图范数下是柯西列，由@eq:ubd-sup-bound可知它在$[0, 1]$上一致收敛到一个连续函数$\tilde u$。由于$u_n \to u$在$L^2$中，故$\tilde u = u$几乎处处成立。对每个$x$，有$\big| \int_0^x (u_n' - v) \big| \le \lVert u_n' - v \rVert_2 \to 0$，所以$u_n(x) = u_n(0) + \int_0^x u_n'$的极限为
$$ \tilde u(x) = \tilde u(0) + \int_0^x v(t) \, dt . $$
因此$u \in H^1(0, 1)$，且满足$u' = v$，所以$A_{max}$是闭的。函数值收敛，所以由$u_n(0) = 0$对所有$n$成立可知$u(0) = 0$；再由$u_n(0) = u_n(1)$可得$u(0) = u(1)$。因此$A_0$和$A_{per}$也是闭的。
:::

N7 对$C[0, 1]$中带最大范数的$C^1[0, 1]$上的导数证明了同样的结论（@prop:omap-derivative-closed）。空间的选择很重要：# 在$L^2(0, 1)$中，$C^1[0, 1]$上的导数不是闭的（@exr:ubd-c1-not-closed）。

::: example ex:ubd-cc-not-closed
算子$A_c$不是闭的。设$u(x) = x(1 - x)$，它属于$D(A_0) \cap D(A_{per})$，但不属于$C_c^\infty(0, 1)$。取光滑函数$\chi \colon \mathbb{R} \to [0, 1]$，使$\chi = 0$在$(-\infty, 1]$上成立、$\chi = 1$在$[2, \infty)$上成立，并令$\chi_n(x) = \chi(n x) \chi(n (1 - x))$和$u_n = \chi_n u \in C_c^\infty(0, 1)$。则$u_n \to u$属于$L^2$，且
$$ u_n' - u' = (\chi_n - 1) u' + \chi_n' u . $$
由控制收敛定理，第一项趋于$0$。第二项在$[\frac1n, \frac2n] \cup [1 - \frac2n, 1 - \frac1n]$之外为零，而在那里$|\chi_n'| \le n \max |\chi'|$且$|u| \le \frac2n$。所以$\lVert \chi_n' u \rVert_2^2 \le \frac2n \cdot (2 \max |\chi'|)^2 \to 0$。因此$A_c u_n \to u'$，但$u \notin D(A_c)$。
:::

由@exr:ubd-closure-cc可知，$\Gamma(A_c)$的闭包是定义在所有满足$u(0) = u(1) = 0$的$u \in H^1(0, 1)$上的导数的图像。

::: pitfall
“闭”是指图像闭，不是指定义域闭；闭算子不一定有界：$M_x$在$L^2(\mathbb{R})$上是闭的，但无界。
:::

::: check chk:ubd-closed
1. 设$A$是闭的。为什么$\ker A$是闭子空间？$\operatorname{ran} A$总是闭的吗？
2. 计算$u(x) = e^{x}$在$A_{max}$上的图范数。
:::
