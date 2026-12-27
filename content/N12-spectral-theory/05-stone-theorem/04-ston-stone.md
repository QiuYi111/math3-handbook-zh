---
title: 石氏定理
---

@prop:ston-exp表明，每个自伴算子都生成一个强连续酉群。反过来的一面，是本卷第4章谱定理之后的里程碑的另一半：每个这样的群都来自一个自伴算子，正如平移来自动量、时间演化来自能量。

证明用拉普拉斯变换求生成元的预解式。对于实数$\lambda$，
$$ \int_0^\infty e^{-t} e^{it\lambda} \, dt = \frac{1}{1 - i\lambda} , $$ {#eq:ston-laplace}
并且 $1/(1 - i\lambda) = i/(\lambda + i)$。所以如果 $U(t) = e^{itA}$，算子 $\int_0^\infty e^{-t} U(t) \, dt$应为 $i (A + i)^{-1}$。@fig:ston-laplace显示了偏积分的权重和螺旋。

::: figure fig:ston-laplace {fig=n12-ston-laplace width=0.95}
(a) 权重 $e^{-t}$ 和 $e^{-t} \cos 3t$。 (b) @eq:ston-laplace 对 $\lambda = 3$、$0 \le T \le 8$ 的部分积分，螺旋进入 $1/(1 - 3i)$。
:::

::: theorem thm:ston-stone (石氏定理)
设$U$是$\mathcal{H}$上的强连续酉群，生成元为$A$。则$A$是稠定且自伴的，并且对每个实数$t$都有$U(t) = e^{itA}$。它是具有此性质的唯一自伴算子。
:::

这就是**石氏定理**[@stone1932b]。

::: proof
生成元是线性的，因为极限是线性的。*第1步：不变性。* 对$x \in D(A)$和实数$s$，有$(U(t) U(s) x - U(s) x)/t = U(s) (U(t) x - x)/t \to i U(s) A x$，所以$U(s) x \in D(A)$且$A U(s) x = U(s) A x$；同@prop:ston-exp的第3部分的论证，$s \mapsto U(s) x$的导数为$i A U(s) x$。

*第二步：定义域是稠密的。* 对于$\varphi \in C_c^\infty(\mathbb{R})$和$x \in \mathcal{H}$令$x_\varphi = \int \varphi(t) U(t) x \, dt$。代入$t \mapsto t - s$得$(U(s) x_\varphi - x_\varphi)/s = \int (\varphi(t - s) - \varphi(t)) s^{-1} U(t) x \, dt$，且当$s \to 0$时，商式在固定紧集上一致趋于$-\varphi'(t)$。因此$x_\varphi \in D(A)$和$i A x_\varphi = -x_{\varphi'}$。现在设$\varphi_n \ge 0$的积分是$1$，且支撑在$[-\frac1n, \frac1n]$内。则$\lVert x_{\varphi_n} - x \rVert = \lVert \int \varphi_n(t) (U(t) x - x) \, dt \rVert \le \sup_{|t| \le 1/n} \lVert U(t) x - x \rVert \to 0$，所以$D(A)$是稠密的。

*第3步：$A$是对称的。* @prop:ston-exp的第2部分的证明第二段只用了$U(t)^* = U(-t)$，所以这里同样适用：对$x, z \in D(A)$有$\langle A x, z \rangle = \langle x, A z \rangle$。

*第4步：$\operatorname{ran}(A \pm i) = \mathcal{H}$。* 对$y \in \mathcal{H}$，令$R_+ y = \int_0^\infty e^{-t} U(t) y \, dt$，它收敛，因为$\lVert e^{-t} U(t) y \rVert = e^{-t} \lVert y \rVert$。对实数$s \ne 0$，代换$t \mapsto t - s$给出，其中对$s < 0$取$\int_0^s = -\int_s^0$，
$$ \frac{U(s) R_+ y - R_+ y}{s} = \frac{e^s - 1}{s} R_+ y - \frac{e^s}{s} \int_0^s e^{-t} U(t) y \, dt \to R_+ y - y . $$
所以$R_+ y \in D(A)$且$i A R_+ y = R_+ y - y$，即$(I - iA) R_+ y = y$。由于$I - iA = -i(A + i)$，每个$y$都在$\operatorname{ran}(A + i)$中。由@def:ston-generator直接可知，群$V(t) = U(-t)$的生成元是$-A$，所以同一论证对$R_- y = \int_0^\infty e^{-t} U(-t) y \, dt$给出$(I + iA) R_- = I$，并且$I + iA = i(A - i)$。因此$\operatorname{ran}(A - i) = \mathcal{H}$。由@thm:sadj-basic-criterion知，$A$是自伴的。

*第5步：$U(t) = e^{itA}$.* 设$V(t) = e^{itA}$，且设$x \in D(A)$。由步骤1及@prop:ston-exp的第3部分可知，$w(t) = U(t) x - V(t) x$属于$D(A)$，且可微，其导数为$w'(t) = i A w(t)$。则$\frac{d}{dt} \lVert w \rVert^2 = 2 \operatorname{Re} \langle w, i A w \rangle = 0$，因为$\langle w, A w \rangle$是实数。由于$w(0) = 0$，有$w = 0$。因此，有界算子$U(t)$和$V(t)$在稠密集$D(A)$上一致，故在整个空间上一致。

*第6步：唯一性。* 若$U(t) = e^{itB}$，其中$B$自伴，则由@prop:ston-exp的第2部分可知，$B$是$U$的生成元，因此$B = A$。
:::

第4步求出了预解式：$(A + i)^{-1} = -i R_+$，因此由$R(z) = (z - A)^{-1}$可得，
$$ R(-i) = i \int_0^\infty e^{-t} U(t) \, dt , $$ {#eq:ston-resolvent-laplace}
@eq:ston-laplace的算子形式。

所以$A \mapsto e^{itA}$是自伴算子与$\mathcal{H}$上的强连续酉群之间的一一对应。弱连续性已足够（@exr:ston-weak-continuity）；在可分空间上，$t \mapsto \langle y, U(t) x \rangle$的可测性也足够，这是冯·诺依曼[@vonneumann1932c]的一个定理，我们不证明。

::: check chk:ston-stone
1. 设$U$是强连续的酉群，生成元为$A$。设实数$c \ne 0$非零，令$V(t) = U(ct)$。由@def:ston-generator证明：生成元$V$的生成元是$cA$。
2. 设 $\lambda \in \mathbb{R}$。计算 $\int_0^T e^{-t} e^{it\lambda} \, dt$，并证明其到 $1/(1 - i\lambda)$的距离为 $e^{-T} / \sqrt{1 + \lambda^2}$。
:::
