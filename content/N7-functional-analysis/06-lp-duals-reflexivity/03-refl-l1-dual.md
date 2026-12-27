---
title: $L^1$和$L^\infty$的对偶形式
---

对于$p = 1$，共轭指数是$q = \infty$。当测度是$\sigma$-有限的时，$L^1$的对偶是$L^\infty$。$L^\infty$的对偶比$L^1$大，这一点在$[0, 1]$上就已经成立。

::: theorem thm:refl-l1-dual ($L^1$的对偶)
设$\mu$为一个$\sigma$-有限测度。对每一个$\varphi \in L^1(\mu)^*$，存在唯一的$g \in L^\infty(\mu)$满足$\varphi = \varphi_g$，且$\lVert g \rVert_\infty = \lVert \varphi \rVert$。因此$g \mapsto \varphi_g$是$L^\infty(\mu)$到$L^1(\mu)^*$的等距同构。
:::

::: lean thm:refl-l1-dual
:::

证明与@thm:refl-lp-dual的证明相同，只改动了一步，而@exr:refl-l1-dual在$[0, 1]$上完成了这一步。有符号测度$\nu(A) = \varphi(\mathbf{1}_A)$及其密度$g$的求法如前所述。对$g$的界来自一种新形式的检验函数。若$\mu\{ |g| > c \} > 0$，则测度有限且为正的子集$B$给出$f = \mu(B)^{-1} \mathbf{1}_B \operatorname{sgn} g$，如@prop:refl-holder-norm的证明中那样。于是$c \le \varphi(f) \le \lVert \varphi \rVert$。然后对$\sigma$-有限的测度，需原样沿用前面证明中的第二步。

第三步无法推广。@ex:refl-infinite-atom满足$L^1(\mu)^* = \{ 0 \}$和$L^\infty(\mu) = \mathbb{R}$，因此$g \mapsto \varphi_g$在其中不是单射。

## $L^\infty[0, 1]$的对偶更大

在$L^\infty$上，集合函数$A \mapsto \varphi(\mathbf{1}_A)$仍然是可加的，但未必可数可加。Banach极限（@def:hahn-banach-limit）就是一个例子。

对于$f \in L^\infty[0, 1]$和$n \ge 1$，令
$$ a_n(f) = n \int_0^{1/n} f(t) \, dt , $$
为$f$在$[0, \frac1n]$上的平均值。于是$|a_n(f)| \le \lVert f \rVert_\infty$，因此序列$a(f) = (a_n(f))$属于$\ell^\infty$。设$L$为一个Banach极限，并令
$$ \Lambda(f) = L \big( a(f) \big) . $$
于是$\Lambda$是线性的。由@thm:hahn-banach-limit-exists，有$|\Lambda(f)| \le \lVert a(f) \rVert_\infty \le \lVert f \rVert_\infty$；并且只要极限存在，就有$\Lambda(f) = \lim_n a_n(f)$。如果$f$在$0$处连续，那么$\Lambda(f) = f(0)$。因此$\Lambda$看起来像在$0$处的取值，但它定义在函数的等价类上，而函数类在某一点没有确定的取值。

::: proposition prop:refl-linfty-dual ($L^\infty[0, 1]$的对偶大于$L^1$)
泛函$\Lambda$在$L^\infty[0, 1]$上有界，且$\lVert \Lambda \rVert = 1$。对任何$h \in L^1[0, 1]$，它都不是$\varphi_h$。因此$h \mapsto \varphi_h$把$L^1[0, 1]$映到$L^\infty[0, 1]^*$的一个真闭子空间上。
:::

::: proof
我们有$\lVert \Lambda \rVert \le 1$，且$\Lambda(\mathbf{1}) = 1$。假设$\Lambda = \varphi_h$且$h \in L^1$。令$0 < c < 1$。当$n > 1/c$时，区间$[0, \frac1n]$与$[c, 1]$不相交，因此$a_n(\mathbf{1}_{[c, 1]}) = 0$，且$\Lambda(\mathbf{1}_{[c, 1]}) = 0$。于是对每个$c \in (0, 1)$有$\int_c^1 h = 0$。当$c \to 0$时，由控制收敛定理得$\int_0^1 h = 0$。但$\int_0^1 h = \varphi_h(\mathbf{1}) = \Lambda(\mathbf{1}) = 1$，矛盾。$L^1$的像是闭的，因为$h \mapsto \varphi_h$保持范数，且$L^1$是完备的。
:::

::: lean prop:refl-linfty-dual
:::

@exr:refl-linfty-dual-hb再次利用Hahn-Banach定理（无需Banach极限）证明了最后一条结论，并求出了$\Lambda$到$L^1$像的距离。

## 有限可加测度

设对每个勒贝格可测集$A \subseteq [0, 1]$都有$\rho(A) = \Lambda(\mathbf{1}_A)$。则$\rho \ge 0$，$\rho([0, 1]) = 1$，且$\rho$在不相交的集合上可加。它在零测集上为零，在每个满足$c > 0$的集合$[c, 1]$上也为零。但$[0, 1]$是$\{ 0 \}$与各区间$(\frac1{k + 1}, \frac1k]$（其中$k \ge 1$）的并，而这些集合都满足$\rho = 0$。因此$\rho$不是可数可加的。

$L^\infty$上的每个泛函都来自这样的集合函数。设$\operatorname{ba}(\mu)$为有界可加集合函数$\lambda \colon \mathcal{A} \to \mathbb{R}$构成的空间，这些函数在$\mu$-零集上为零。其范数是全变差，即$\sum_i |\lambda(A_i)|$在$\Omega$的所有有限$\mathcal{A}$划分上的上确界。对简单函数$s = \sum_i c_i \mathbf{1}_{A_i}$，令$\int s \, d\lambda = \sum_i c_i \lambda(A_i)$。该积分通过一致极限推广到$L^\infty$。Hildebrandt，以及Fichtenholz和Kantorovich于1934年发现了以下定理，Yosida和Hewitt对其作了进一步研究。我们陈述该定理但不给出证明[@hildebrandt1934；@fichtenholzkantorovich1934；@yosidahewitt1952]。

::: theorem thm:refl-ba ($L^\infty$的对偶)
设$\mu$为一个测度。映射$\lambda \mapsto \big( f \mapsto \int f \, d\lambda \big)$是$\operatorname{ba}(\mu)$到$L^\infty(\mu)^*$的等距同构。若$\mu$是$\sigma$-有限的，则该泛函是某个$h \in L^1(\mu)$对应的$\varphi_h$，当且仅当$\lambda$可数可加。
:::

::: lean thm:refl-ba
:::

最后一部分由@thm:radn-radon-nikodym推出，因为可数可加的$\lambda$是一个有符号测度，且$\lambda \ll \mu$。对于$\mathbb{N}$上的计数测度，空间$L^\infty$是$\ell^\infty$。它的对偶由定义在$\mathbb{N}$的子集上的有界可加函数构成，而$\ell^1$给出其中的可数可加函数。Banach极限给出一个在每个有限集上都为零的可加函数。

::: check chk:refl-l1-dual
1. 求 $\Lambda(f)$ 对 $f(t) = t$、对 $f = \mathbf{1}_{[0, 1/2]}$ 和 对 $f = \mathbf{1}_{\mathbb{Q} \cap [0, 1]}$ 的导数。
2. 设$\mu$是定义在$\mathbb{N}$上的计数测度。@thm:refl-lp-dual和@thm:refl-l1-dual对$\ell^p$和$\ell^1$分别说明了什么？
3. 设$f = g$在$[0, c]$上几乎处处成立，其中$c > 0$。证明$\Lambda(f) = \Lambda(g)$。
:::
