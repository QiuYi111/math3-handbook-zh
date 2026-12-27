---
title: 具有定义域的算子
---

导数$u \mapsto u'$不定义在整个$L^2(0, 1)$上，而有许多合理的子空间可以定义它。在$(0, 1)$中紧支集的光滑函数上，它是一个算子；在满足$u(0) = 0$的函数上，它是另一个；在满足$u(0) = u(1)$的函数上，它是第三个。第1.5节表明，它们的谱分别是整个平面、空集和$2\pi i \mathbb{Z}$。所以子空间必须是定义的一部分。

::: definition def:ubd-operator (有定义域的算子)
一个**无界算子**$A$在$\mathcal{H}$中，是指其定义域$D(A)$作为$\mathcal{H}$的一个子空间，以及一个线性映射$A \colon D(A) \to \mathcal{H}$。当两个算子具有相同的定义域且在其上一致时，它们相等。若$D(A)$在$\mathcal{H}$中是稠密的，则该算子称为**稠定算子**。

值域是$\operatorname{ran} A = \{ A x : x \in D(A) \}$，核是$\ker A = \{ x \in D(A) : A x = 0 \}$，图像是
$$ \Gamma(A) = \{ (x, A x) : x \in D(A) \} \subseteq \mathcal{H} \oplus \mathcal{H} . $$
若$D(A) \subseteq D(B)$且对$x \in D(A)$有$B x = A x$，则称算子$B$延拓$A$，记作$A \subset B$。
:::

“无界”的意思是“不一定有界”：整个$\mathcal{H}$上的有界算子在这种意义下也是无界算子，此时$D(A) = \mathcal{H}$。从现在起，“算子”指带定义域的算子，整个$\mathcal{H}$上的有界算子记作$T$，如N7。这里的图是@def:omap-closed-operator的图，记作$\Gamma(A)$，而不是$\Gamma_A$。空间$\mathcal{H} \oplus \mathcal{H}$是希尔伯特空间，内积为$\langle (x, y), (x', y') \rangle = \langle x, x' \rangle + \langle y, y' \rangle$，其范数给出的闭集与N7中的相同。

## 和、积与逆

算子在公式有意义的最大子空间上运算：
$$ D(A + B) = D(A) \cap D(B) , \qquad D(AB) = \{ x \in D(B) : B x \in D(A) \} , $$ {#eq:ubd-sum-product}
其中$(A + B) x = A x + B x$和$(AB) x = A(B x)$。对$z \in \mathbb{C}$，$z - A$的定义域为$D(A)$。若$A$是单射，其逆$A^{-1}$的定义域为$\operatorname{ran} A$，且$\Gamma(A^{-1})$就是$\Gamma(A)$，只是两个坐标互换。

通常的代数规则只在定义域允许的范围内成立，如第1.7节所示。

## 乘法算子

设$(X, \mu)$为一个测度空间，设$g \colon X \to \mathbb{C}$为可测函数。乘法算子$M_g$在$L^2(X, \mu)$中是
$$ D(M_g) = \{ f \in L^2(X, \mu) : g f \in L^2(X, \mu) \} , \qquad M_g f = g f . $$ {#eq:ubd-multiplication}
对于$\mathbb{R}$上的$g(x) = x$，这是位置算子，现在的定义域比$\mathcal{S}(\mathbb{R})$更大。N7研究了有界$g$对应的$M_g$，它定义在整个$L^2$上。

::: proposition prop:ubd-multiplication-dense (乘法算子是稠密定义的)
设$g \colon X \to \mathbb{C}$可测。则$D(M_g)$在$L^2(X, \mu)$中稠密。
:::

::: proof
设 $X_n = \{ x : |g(x)| \le n \}$。对于 $f \in L^2$，令 $f_n = f \mathbf{1}_{X_n}$。则 $|g f_n| \le n |f|$，因此 $f_n \in D(M_g)$。集合 $X_n$ 递增趋于 $X$，因为 $g$ 取有限值。所以 $|f - f_n|^2 = |f|^2 \mathbf{1}_{X \setminus X_n}$ 在每一点上趋于 $0$，且不超过 $|f|^2$。由控制收敛定理（@thm:mct-dominated），得 $\lVert f - f_n \rVert_2 \to 0$。
:::

对于$\mathbb{R}$上的$g(x) = x$，$D(M_x)$包含$\mathcal{S}(\mathbb{R})$，也包含像$(1 + x^2)^{-1}$这样的函数，但不包含$(1 + x^2)^{-1/2}$。

## 四个定义域上的导数

我们需要定义在$[0, 1]$上、导数属于$L^2$的函数空间。绝对连续函数（@def:ldiff-absolutely-continuous）是合适的函数类。一个复函数是绝对连续的，当且仅当它的实部和虚部都绝对连续。

::: example ex:ubd-sobolev-interval
索伯列夫空间$H^1(0, 1)$由这样的$u \in L^2(0, 1)$组成：它们几乎处处等于一个绝对连续函数（这里仍记为$u$），且这个函数的导数$u'$属于$L^2(0, 1)$。这个连续代表元是唯一的，因此$u(0)$和$u(1)$都有意义。由@thm:ldiff-ftc，
$$ u(x) = u(0) + \int_0^x u'(t) \, dt \qquad (0 \le x \le 1) . $$ {#eq:ubd-ftc}
反之，对于每一个$v \in L^2(0, 1)$和$c \in \mathbb{C}$，函数$c + \int_0^x v$属于$H^1(0, 1)$，其导数为$v$。
:::

在$L^2(0, 1)$上定义四个算子，它们都具有$A u = u'$：
$$ \begin{aligned} D(A_c) &= C_c^\infty(0, 1) , & D(A_0) &= \{ u \in H^1(0, 1) : u(0) = 0 \} , \\ D(A_{per}) &= \{ u \in H^1(0, 1) : u(0) = u(1) \} , & D(A_{max}) &= H^1(0, 1) . \end{aligned} $$ {#eq:ubd-four-domains}
这里$C_c^\infty(0, 1)$是定义在$(0, 1)$内、支集为紧集的光滑函数空间。于是$A_c \subset A_0 \subset A_{max}$和$A_c \subset A_{per} \subset A_{max}$成立，并且没有其他包含关系（@fig:ubd-domains）。

::: figure fig:ubd-domains {fig=n12-ubd-domains width=0.85}
导数在$L^2(0, 1)$中的四个定义域。$H^1(0, 1)$包含由$u(0) = 0$给出的子空间和由$u(0) = u(1)$给出的子空间，且这两个子空间都包含$C_c^\infty(0, 1)$，其中$u$在两端附近恒为零。每个区域都展示了一个该域中的典型函数。
:::

::: example ex:ubd-dense-domains
四个算子都是密集定义的，因为它们包含$A_c$，且$C_c^\infty(0, 1)$在$L^2(0, 1)$中是密集的。事实上，根据@thm:lsp-dense，区间指示函数$[a, b] \subset (0, 1)$的组合是密集的。每个这样的指示函数都是$C_c^\infty(0, 1)$中函数的$L^2$极限，这些函数在$0$到$1$上上升，在$[a - \frac1n, a]$上下降并回到$[b, b + \frac1n]$。
:::

四个算子的公式相同，但性质不同。$A_{max}$的核很大，包含所有常数函数；$A_{per}$的核也很大，同样包含所有常数函数；$A_0$和$A_c$是单射，因为满足$u' = 0$和$u(0) = 0$的函数恒为零。$A_0$的值域是整个$L^2(0, 1)$：给定$f$，函数$u(x) = \int_0^x f$属于$D(A_0)$，并且满足$u' = f$。$A_c$的值域不是整个空间：由@eq:ubd-ftc可知，每个$u' \in \operatorname{ran} A_c$都满足$\int_0^1 u' = u(1) - u(0) = 0$。

::: pitfall
“导数$d/dx$”如果没有给出定义域，就不能当作一个算子来说。像“$d/dx$是单射”这样的说法，对$A_0$成立，对$A_{max}$不成立。
:::

::: check chk:ubd-domains
1. 设$A$和$B$为算子。证明$\Gamma(A) \subseteq \Gamma(B)$当且仅当$A \subset B$。
2. 对于哪些实数$s$，函数$(1 + x^2)^{-s}$在$L^2(\mathbb{R})$上属于$D(M_x)$？
3. $u(x) = \sqrt{x}$是否在$H^1(0, 1)$中？是否在$x^{3/4}$中？
:::
