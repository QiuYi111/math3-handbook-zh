---
title: 相对界
---

::: definition def:krel-relatively-bounded (相对有界算子)
设$A$和$B$是$\mathcal{H}$中的算子，且$D(A) \subset D(B)$。如果存在$a, b \ge 0$，使得$B$相对于$A$是**相对有界**的，或称$A$-有界，条件是
$$ \lVert B x \rVert \le a \lVert A x \rVert + b \lVert x \rVert \qquad (x \in D(A)) . $$ {#eq:krel-relative}
使得某个$b$满足@eq:krel-relative的最小非负数$a$的下确界，称为$B$相对于$A$的**相对界**。
:::

较小的$a$通常需要较大的$b$。有界的$B$相对界为$0$（@exr:krel-bounded）。

::: proposition prop:krel-relative-resolvent (用预解式给出相对界)
设$A$自伴且$D(A) \subset D(B)$。对实数$\mu \ne 0$，$B (A - i\mu)^{-1}$在整个$\mathcal{H}$上有定义；记它的范数为$c(\mu) \in [0, \infty]$。

1. 若@eq:krel-relative成立，则$c(\mu) \le a + b/|\mu|$。
2. 若$c(\mu) < \infty$，则@eq:krel-relative成立，其中$a = c(\mu)$，$b = c(\mu) |\mu|$。
3. $c(\mu)$随$|\mu|$的增大而不增，相对界为$\lim_{|\mu| \to \infty} c(\mu)$。

所以$B$是$A$-有界的，且相对界不超过$1$，当且仅当$c(\mu) < 1$对所有充分大的$|\mu|$成立。
:::

::: proof
对于$x \in D(A)$，$\langle A x, x \rangle$是实数，因此交叉项在
$$ \lVert (A - i\mu) x \rVert^2 = \lVert A x \rVert^2 + \mu^2 \lVert x \rVert^2 . $$ {#eq:krel-pythagoras}
算子$A - i\mu$把$D(A)$映到$\mathcal{H}$上（@thm:sadj-basic-criterion），所以$(A - i\mu)^{-1}$把$\mathcal{H}$映到$D(A) \subset D(B)$上。

*第1部分.* 对实数$X, Y \ge 0$，有$a X \le a \sqrt{X^2 + \mu^2 Y^2}$和$b Y = \frac{b}{|\mu|} |\mu| Y \le \frac{b}{|\mu|} \sqrt{X^2 + \mu^2 Y^2}$。取$X = \lVert A x \rVert$，$Y = \lVert x \rVert$和@eq:krel-pythagoras，
$$ \lVert B x \rVert \le a X + b Y \le \Big( a + \frac{b}{|\mu|} \Big) \lVert (A - i\mu) x \rVert . $$
对$y \in \mathcal{H}$，令$x = (A - i\mu)^{-1} y$。则$\lVert B (A - i\mu)^{-1} y \rVert \le (a + b/|\mu|) \lVert y \rVert$。

*第2部分.* 对$x \in D(A)$，$\lVert B x \rVert = \lVert B (A - i\mu)^{-1} (A - i\mu) x \rVert \le c(\mu) (\lVert A x \rVert + |\mu| \lVert x \rVert)$。

第3部分是@exr:krel-relative-resolvent。关于最后一句话：若@eq:krel-relative对某个$a < 1$成立，则第1部分对$|\mu| > b/(1 - a)$给出$c(\mu) < 1$；反过来，若$c(\mu) < 1$对某个$\mu$成立，则由第2部分，@eq:krel-relative对$a = c(\mu) < 1$成立。
:::

相对界通常在核心上证明。设$D$是闭算子$A$（@def:ubd-core）的一个核心，设$B$是闭算子，且@eq:krel-relative对$x \in D$成立。对$x \in D(A)$，取$x_n \in D$，使$x_n \to x$和$A x_n \to A x$成立。由@eq:krel-relative，$(B x_n)$是柯西序列，而$B$是闭的，所以$x \in D(B)$和$B x_n \to B x$。于是$D(A) \subset D(B)$，且@eq:krel-relative在$D(A)$上成立。

::: example ex:krel-oscillator-x (振子中的位置算子)
设$A$是振子$-\frac{d^2}{dx^2} + x^2$在$C_c^\infty(\mathbb{R})$上的闭包，它是自伴的（@ex:sadj-oscillator）；设$B = M_x$，即在其最大定义域上乘以$x$的乘法算子，它是闭的。对$u \in C_c^\infty(\mathbb{R})$，分部积分给出
$$ \lVert x u \rVert^2 \le \lVert u' \rVert^2 + \lVert x u \rVert^2 = \langle u, A u \rangle \le \lVert A u \rVert \lVert u \rVert \le \Big( \frac{\varepsilon}{2} \lVert A u \rVert + \frac{1}{2\varepsilon} \lVert u \rVert \Big)^2 $$
对每个$\varepsilon > 0$成立，因为$\sqrt{X Y} \le \frac12 (\varepsilon X + Y / \varepsilon)$。由上面的闭包论证，在$D(A)$上有$D(A) \subset D(M_x)$和$\lVert x u \rVert \le \frac\varepsilon2 \lVert A u \rVert + \frac{1}{2\varepsilon} \lVert u \rVert$。所以$x$的相对界为$0$，尽管$x$无界。
:::

对于氢原子，用高斯函数检验$V = -1/|x|$。对$\mathbb{R}^3$中的$u = e^{-r^2/2s^2}$，极坐标给出$\lVert u \rVert^2 = \pi^{3/2} s^3$、$\lVert V u \rVert^2 = 2\pi^{3/2} s$和$\lVert \Delta u \rVert^2 = \frac{15}{4} \pi^{3/2} s^{-1}$，因为$\Delta u = (r^2 s^{-4} - 3 s^{-2}) u$。所以
$$ \frac{\lVert V u \rVert}{\lVert u \rVert} = \frac{\sqrt 2}{s} \to \infty , \qquad \frac{\lVert V u \rVert}{\lVert \Delta u \rVert} = \sqrt{\frac{8}{15}} \, s \to 0 \qquad (s \to 0) , $$ {#eq:krel-gaussian-ratios}
所以$V$无界，但在窄峰上相对于$-\Delta$很小（@fig:krel-relative）。@thm:krel-kato证明它的相对界为$0$。

::: figure fig:krel-relative {fig=n12-krel-relative width=0.95}
(a) 高斯函数$u = e^{-r^2/2s^2}$，在$L^2(\mathbb{R}^3)$中归一化，当$s = 1$、$\frac12$和$\frac14$时，与$r$对照。 (b) @eq:krel-gaussian-ratios与$s$之比，用对数刻度：$\lVert V u \rVert / \lVert u \rVert$按$s^{-1}$增长，$\lVert V u \rVert / \lVert \Delta u \rVert$按$s$减小。
:::

::: check chk:krel-relative
1. 设$A$为自伴且无界，且$B = \lambda A$满足$\lambda > 0$。求$c(\mu)$及$B$的相对界。
2. 设$A = M_t$和$B = M_{|t|^{1/2}}$在$L^2(\mathbb{R})$上。证明$c(\mu) = (2|\mu|)^{-1/2}$，因此相对界为$0$。
:::
