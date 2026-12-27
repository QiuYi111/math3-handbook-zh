---
title: 对偶空间
---

在$X$上的有界线性泛函是将$X$映射到$\mathbb{R}$的有界线性映射。线性代数中已有对偶空间$W^*$，它由向量空间$W$上的所有线性泛函组成（@def:dual-space）。在赋范空间中，我们仅保留有界的那些。

::: definition def:bop-dual (赋范空间的对偶空间)
设$X$为一个赋范空间。赋范空间$X$的**对偶空间**$X^* = B(X, \mathbb{R})$是作用在$X$上的有界线性泛函的空间。泛函$f \in X^*$的**范数**是其算子范数。
$$ \lVert f \rVert = \sup \{ |f(x)| : x \in X, \ \lVert x \rVert \le 1 \} . $$
:::

::: lean def:bop-dual
:::

在有限维中，每个线性泛函都是有界的，所以$X^*$是带有范数的A2中的对偶空间。在无限维中，这两个空间不同。在带一致范数的$c_{00}$上，泛函$f(x) = \sum_k k \, x_k$是线性的，因为每个和都是有限和。它无界，因为$f(e_k) = k$，而$\lVert e_k \rVert_\infty = 1$。哈梅尔基能在每个无限维赋范空间上给出这样的泛函（@exr:bop-unbounded-functional）。

::: proposition prop:bop-dual-complete (对偶是完备的)
对于每一个赋范空间$X$，其对偶$X^*$（以函数的范数为范数）是巴拿赫空间。
:::

::: proof
$\mathbb{R}$是完备的，因此这是@thm:bop-complete的第1部分，带有$Y = \mathbb{R}$。
:::

::: lean prop:bop-dual-complete
:::

空间$X$不必是完备的。例如，$c_{00}$配备上确界范数不是完备的，但它的对偶空间是一个巴拿赫空间。下面我们将发现这个对偶空间是$\ell^1$。

## $c_0$的对偶

每个$a \in \ell^1$给出$c_0$上的泛函$\varphi_a(x) = \sum_k a_k x_k$，而N3证明了$c_0$上的每个泛函都具有这种形式，并满足$\lVert \varphi_a \rVert = \lVert a \rVert_1$（@exr:nsp-dual-c0）。所以$a \mapsto \varphi_a$是从$\ell^1$到$c_0^*$的保范线性双射。第3.7节把这样的映射称为等距同构。在这个意义下，$c_0^* = \ell^1$。

$\varphi_a$的范数是一个不一定被达到的上确界。符号序列$x$由$a_1, \dots, a_n$的符号组成，后接无穷多个零，具有$\lVert x \rVert_\infty = 1$和$\varphi_a(x) = \sum_{k \le n} |a_k|$。当$n \to \infty$时，这些值趋近于$\lVert a \rVert_1$。所有$a_k$的符号序列会立即给出$\lVert a \rVert_1$，但当有无穷多个$a_k \ne 0$时，它并不在$c_0$中。

::: example ex:bop-dual-c0 (一个作用在$c_0$上的函数)
设 $a_k = (-1)^{k+1}/k^2$。则 $\lVert \varphi_a \rVert = \sum_k 1/k^2 = \pi^2/6 \approx 1.645$。符号序列 $x^{(n)} = (1, -1, 1, \dots, \pm 1, 0, 0, \ldots)$ 得到 $\varphi_a(x^{(n)}) = \sum_{k \le n} 1/k^2$，其趋近于 $\pi^2/6$。@fig:bop-dual-c0 表明 $a$ 和 $x^{(6)}$。
:::

::: figure fig:bop-dual-c0 {fig=n7-bop-dual-c0 width=0.8}
$a_k = (-1)^{k+1}/k^2$ 以条形表示，$\ell^1$ 的符号序列是 $x^{(6)}$，对于 $c_0$，$\pm 1$ 代表 $k \le 6$ 和 $0$ 之后的部分。$\sum a_k x^{(6)}_k = \sum_{k \le 6} 1/k^2 \approx 1.491$ 的和接近 $\lVert a \rVert_1 = \pi^2/6$。
:::

由于$c_{00}$在$c_0$中是稠密的，因此每个在$c_{00}$上的有界泛函都有且仅有一个在$c_0$上的有界延拓，且范数相同。所以$c_{00}^*$也是$\ell^1$。

## $\ell^1$和$\ell^p$的对偶形式

对于其他空间$\ell^p$，配对方式相同，$\varphi_b(x) = \sum_k b_k x_k$。每次，泛函由其在$b_k = \varphi(e_k)$上的取值确定，工作是根据$\varphi$的范数求出$b$的范数。

::: theorem thm:bop-dual-ell1 ($\ell^1$的对偶)
映射$b \mapsto \varphi_b$是$\ell^\infty$到$(\ell^1)^*$的一个线性双射，并且是$\lVert \varphi_b \rVert = \lVert b \rVert_\infty$。
:::

::: proof
对于$b \in \ell^\infty$和$x \in \ell^1$，$|\varphi_b(x)| \le \sum_k |b_k| |x_k| \le \lVert b \rVert_\infty \lVert x \rVert_1$。所以$\varphi_b \in (\ell^1)^*$与$\lVert \varphi_b \rVert \le \lVert b \rVert_\infty$。也$\varphi_b(e_k) = b_k$和$\lVert e_k \rVert_1 = 1$，因此$\lVert \varphi_b \rVert \ge |b_k|$对每个$k$成立。所以$\lVert \varphi_b \rVert = \lVert b \rVert_\infty$，且该映射是一一对应的。

设 $\varphi \in (\ell^1)^*$，且设 $b_k = \varphi(e_k)$。则 $|b_k| \le \lVert \varphi \rVert$，因此 $b \in \ell^\infty$。函数泛函 $\varphi$ 和 $\varphi_b$ 在每个 $e_k$ 上一致，所以在 $c_{00}$ 上一致。空间 $c_{00}$ 在 $\ell^1$ 中是稠密的，因为可求和级数的尾项趋于 $0$。两个有界泛函在稠密集上相等，则处处相等，所以 $\varphi = \varphi_b$。
:::

::: lean thm:bop-dual-ell1
:::

::: theorem thm:bop-dual-ellp ($\ell^p$的对偶)
设$1 < p < \infty$，且设$q$满足$1/p + 1/q = 1$。映射$b \mapsto \varphi_b$是$\ell^q$到$(\ell^p)^*$的线性双射，且$\lVert \varphi_b \rVert = \lVert b \rVert_q$。
:::

::: proof
对于$b \in \ell^q$和$x \in \ell^p$，求和形式的霍尔德不等式（即@thm:lsp-holder中的计数测度情形）给出$|\varphi_b(x)| \le \lVert b \rVert_q \lVert x \rVert_p$。因此得$\varphi_b \in (\ell^p)^*$和$\lVert \varphi_b \rVert \le \lVert b \rVert_q$。

设$\varphi \in (\ell^p)^*$，且设$b_k = \varphi(e_k)$。固定$N$，令$x_k = \operatorname{sgn}(b_k) |b_k|^{q-1}$对$k \le N$，且令$x_k = 0$对$k > N$。则$(q - 1) p = q$，所以
$$ \varphi(x) = \sum_{k \le N} |b_k|^q = s_N , \qquad \lVert x \rVert_p = \Big( \sum_{k \le N} |b_k|^{(q-1) p} \Big)^{1/p} = s_N^{1/p} . $$
界 $\varphi(x) \le \lVert \varphi \rVert \, \lVert x \rVert_p$ 给出 $s_N \le \lVert \varphi \rVert s_N^{1/p}$。如果 $s_N > 0$，除以 $s_N^{1/p}$ 得到 $s_N^{1/q} \le \lVert \varphi \rVert$。令 $N \to \infty$：$b \in \ell^q$ 和 $\lVert b \rVert_q \le \lVert \varphi \rVert$。如同 @thm:bop-dual-ell1 的证明中，$\varphi$ 和 $\varphi_b$ 在 $c_{00}$ 上一致，而这对 $p < \infty$ 在 $\ell^p$ 中稠密。所以 $\varphi = \varphi_b$。

对于$\varphi = \varphi_b$任意$b \in \ell^q$，得到$\lVert b \rVert_q \le \lVert \varphi_b \rVert$。结合第一段，$\lVert \varphi_b \rVert = \lVert b \rVert_q$，因此该映射是一对一的。
:::

::: lean thm:bop-dual-ellp
:::

证明中的测试向量$x$是霍尔德不等式等号成立的情况。对于$p = 2$，它是$b$本身，定理说明$\ell^2$上的每一个泛函都是$x \mapsto \langle x, b \rangle$。这是$\ell^2$（@thm:hilb-riesz-frechet）的雷兹-弗雷歇定理，N6已证明了它在$L^2(\mu)$（@prop:lsp-l2-functional）上的情形。

::: example ex:bop-harmonic-functional (一个序列，三种范数)
设 $b_k = 1/k$，且设 $\varphi(x) = \sum_k x_k/k$。在 $\ell^2$上，$\lVert \varphi \rVert = \lVert b \rVert_2 = (\sum_k 1/k^2)^{1/2} = \pi/\sqrt6 \approx 1.283$在 $x = b$处取得。在 $\ell^1$上，$\lVert \varphi \rVert = \lVert b \rVert_\infty = 1$在 $e_1$处取得。在 $c_0$上，该和不定义一个有界泛函，因为 $b \notin \ell^1$。对于 $x_k = 1/\log(k + 1)$属于 $c_0$，级数发散。
:::

空间$\ell^\infty$不在列表中。其对偶空间包含$\ell^1$，通过相同的配对关系，但其更大。第四章构建了一个作用于$\ell^\infty$的泛函，该泛函扩展了对$c$的限制，且其形式并非$\varphi_b$。对于空间$L^p(\mu)$，$L^p$的对偶空间是$L^q$，当$1 \le p < \infty$成立时，且为一个$\sigma$-有限的$\mu$。证明使用了N6中的Radon-Nikodym定理，该证明在第六章给出。

::: check chk:bop-dual
1. 求$x \mapsto x_1 - 2 x_2 + 3 x_3$在$\ell^1$、在$\ell^2$和在$c_0$上的范数。
2. 设 $\varphi(x) = \sum_k 2^{-k} x_k$。求 $\lVert \varphi \rVert$ 在 $\ell^1$、在 $\ell^2$ 和 在 $c_0$ 上的值。哪三种范数是可达的？
3. 在@thm:bop-dual-ellp的证明中，我们何时使用$p < \infty$？
:::
