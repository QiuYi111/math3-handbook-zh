---
title: 伽罗瓦群
---

第2章对每个扩张$L/K$指定其固定$K$的自同构群$\operatorname{Aut}(L/K)$。当$L$是分裂域时，该群置换各根，而根的置换决定这个自同构（@prop:splf-roots-permuted）。本章研究它在这样的扩张中的群，这类扩张中的群尽可能大。我们先给出一个名称和四个例子，本章还会回到这些例子。

## 扩张的群

::: definition def:ftgt-galois-group (伽罗瓦群)
设$L/K$是有限扩张。$L/K$的**伽罗瓦群**是群
$$ \operatorname{Gal}(L/K) = \operatorname{Aut}(L/K) $$
由$L$的域自同构组成，它们固定$K$的每个元素，群运算为复合。
:::

::: lean def:ftgt-galois-group
:::

这个名字主要用于$L/K$是伽罗瓦扩张的情形（定义见@sec:ftgt-galois），有些书只在这种情况下用它。对其他扩张，这个群太小，说明不了什么。对$L = \mathbb{Q}(\sqrt[3]{2})$，该群是平凡的（@ex:splf-cbrt2-trivial），尽管$[L : \mathbb{Q}] = 3$。由@prop:sepn-aut-equality可知，总有$\lvert\operatorname{Gal}(L/K)\rvert \le [L : K]$，等号成立当且仅当$L/K$是正规且可分的。

$\operatorname{Gal}(L/K)$中的元素，因为固定了标量，所以是$L$作为$K$上的向量空间的线性映射。它也保持乘积。所以它既是环自同构，又是$K$-线性映射，这两种观点都很有用。线性观点用戴德金（Dedekind）关于无关性的定理（@exr:ftgt-dedekind-embeddings），给出了$\lvert\operatorname{Gal}(L/K)\rvert \le [L : K]$的第二个证明。

## 多项式的群

实践中大多数伽罗瓦群来自一个多项式。分裂域在同构意义下是唯一的，因此该群也是唯一的。

::: definition def:ftgt-poly-group (多项式的伽罗瓦群)
设$f \in K[x]$是可分多项式，$L$是$f$在$K$上的分裂域。多项式$f$在$K$上的**伽罗瓦群**是$\operatorname{Gal}(f) = \operatorname{Gal}(L/K)$。若需指明基域，我们写作$\operatorname{Gal}_K(f)$。
:::

::: lean def:ftgt-poly-group
:::

另一个分裂域$L'$会产生同构的群：由@thm:splf-uniqueness可知，在$K$上存在一个同构$\varphi \colon L \to L'$，而$\sigma \mapsto \varphi\sigma\varphi^{-1}$是从$\operatorname{Gal}(L/K)$到$\operatorname{Gal}(L'/K)$的同构。

将$f$在$L$中的根编号为$\alpha_1, \dots, \alpha_n$。每个$\sigma \in \operatorname{Gal}(f)$将一个根映射到另一个根，因此存在一个$\{1, \dots, n\}$上的排列$\pi_\sigma$。
$$ \sigma(\alpha_i) = \alpha_{\pi_\sigma(i)}, \qquad i = 1, \dots, n . $$
由@prop:splf-roots-permuted的第3部分，$\sigma \mapsto \pi_\sigma$是单同态$\operatorname{Gal}(f) \to S_n$。所以$\operatorname{Gal}(f)$是根的置换群，它的阶整除$n!$。给根换一种编号，像在$S_n$中相差一个共轭，所以像在共轭意义下是确定的。

该群作用于根的集合，其作用具有轨道（A3，@def:act-orbit）。这些轨道是不可约因式的根。

::: proposition prop:ftgt-transitive (不可约等价于传递)
设$f \in K[x]$可分离，次数为$n$，其根$\alpha_1, \dots, \alpha_n$位于分裂域$L$中，且$G = \operatorname{Gal}(f)$。

1. 如果$g$是$f$在$K[x]$中的不可约因式，则$g$的根构成$G$的一个轨道。
2. $f$在$K$上不可约当且仅当$G$在$f$的根上作用是传递的。
3. 如果$f$是不可约的，则$n$整除$\lvert G\rvert$。
:::

::: proof
1. 设$\alpha, \beta$为$g$的根。由@thm:splf-extension可知，在$K$上存在一个同构$K(\alpha) \to K(\beta)$，且满足$\alpha \mapsto \beta$。域$L$是$f$在$K(\alpha)$和$K(\beta)$上的分裂域，因此由@thm:splf-uniqueness可知，该同构可延拓为$L$上的一个自同构$\sigma$。它固定了$K$，所以$\sigma \in G$，且$\sigma(\alpha) = \beta$。因此，$g$的根位于同一个轨道中。反之，每一个$\sigma \in G$都将$g$的根映射到$g$的根（@prop:splf-roots-permuted）。所以该轨道恰好是$g$的所有根的集合。
2. 若$f$不可约，则根据第1部分及$g = f$可知，该作用是传递的。设$f = gh$中$g, h$的次数为正，并令$g_1$是$g$的一个不可约因式。由第1部分可知，$g_1$的根构成一个轨道。由于$f$可分离，$h$的根不是$g_1$的根。因此该轨道不是全部根，作用不传递。
3. 根据轨道-稳定子定理（A3，@thm:act-orbit-stabilizer），$\lvert G\rvert$等于$n$乘以$\alpha_1$的稳定子的阶。
:::

::: lean prop:ftgt-transitive
:::

传递的置换群是不可约多项式的标志。对于@ex:rcc-quartic中的$f = x^4 - x - 1$，该群是$S_4$的一个传递子群，其阶是4的倍数。第10章表明，它就是整个$S_4$。

::: pitfall pit:ftgt-transitive-not-all (传递性不等同于所有置换。)
根的传递置换群可以远小于$S_n$。对于$\mathbb{Q}$上的不可约四次多项式$x^4 + 1$，该群的阶为4，而非24（@ex:splf-x4-plus-1）。它的元素把$\zeta_8$送到$\zeta_8^k$，对$k = 1, 3, 5, 7$成立，并且$k^2 \equiv 1 \pmod 8$，因此每个元素的阶至多为2，该群是$V_4$。每个非单位元都移动全部四个根。
:::

## 四个例子

下面四个群在本章每一节中都会出现。

::: example ex:ftgt-four-groups (四个伽罗瓦群)
1. $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$是$(x^2 - 2)(x^2 - 3)$的分裂域。其群是克莱因四元群$V_4$（@ex:splf-v4）。我们记$\sigma$为作用于$\sqrt 2 \mapsto -\sqrt 2$的自同构，记$\sqrt 3 \mapsto \sqrt 3$为作用于$\sqrt 2 \mapsto \sqrt 2$的自同构，记$\tau$为作用于$\sqrt 3 \mapsto -\sqrt 3$的自同构。则$V_4 = \{1, \sigma, \tau, \sigma\tau\}$。该多项式可约，群在四个根上有两个轨道$\{\pm\sqrt 2\}$和$\{\pm\sqrt 3\}$。
2. $L = \mathbb{Q}(\theta, \omega)$是$x^3 - 2$的分裂域，其中$\theta = \sqrt[3]{2}$，$\omega = e^{2\pi i/3}$。其群是整个$S_3$，由$\rho \colon \theta \mapsto \omega\theta$、$\omega \mapsto \omega$和复共轭$\kappa$生成（@prop:splf-cbrt2-s3）。它作用在根$\theta, \omega\theta, \omega^2\theta$上，如同三角形的对称（@fig:splf-s3-triangle）。
3. $L = \mathbb{F}_{p^n}$是含$p^n$个元素的有限域，是$\mathbb{F}_p$的扩张。第五章表明，$L$是$x^{p^n} - x$的分裂域，其根互不相同，其群是阶为$n$的循环群。它由弗罗贝尼乌斯映射$a \mapsto a^p$生成。
4. $L = \mathbb{Q}(\zeta)$是$x^7 - 1$的分裂域，其中$\zeta = e^{2\pi i/7}$。其群是单位群$(\mathbb{Z}/7)^\times$，是阶为6的循环群。证明如下。
:::

::: example ex:ftgt-zeta7 (七次单位根的群)
设 $\zeta = e^{2\pi i/7}$ 和 $L = \mathbb{Q}(\zeta)$。$x^7 - 1$ 的根是幂 $\zeta^k$，所以 $L$ 是它的分裂域。那么 $\zeta$ 是 $1 + x + \dots + x^6$ 的一个根，由 @lem:rcc-prime-power 可知它在 $\mathbb{Q}$ 上的次数为 6，所以这就是它的极小多项式，并且 $[L : \mathbb{Q}] = 6$。自同构 $\sigma$ 把 $\zeta$ 映到这个多项式的根，所以对某个 $a \in \{1, \dots, 6\}$ 有 $\sigma(\zeta) = \zeta^a$，并且 $a$ 确定 $\sigma$。记它为 $\sigma_a$。

由于$x^7 - 1$的根互不相同，@thm:splf-aut-bound给出$\lvert\operatorname{Gal}(L/\mathbb{Q})\rvert = 6$。因此六个$\sigma_a$都存在。它们的复合是$\sigma_a\sigma_b(\zeta) = \sigma_a(\zeta^b) = \zeta^{ab}$，所以$\sigma_a \mapsto a \bmod 7$是到$(\mathbb{Z}/7)^\times$的同构。3 mod 7 的幂依次是$3, 2, 6, 4, 5, 1$，因此该群是循环群，由$\sigma_3$生成。
:::

这四个群的阶分别是 4、6、$n$ 和 6，在每种情形下，阶都等于次数$[L : K]$。正是这种相等使这些扩张成为伽罗瓦扩张，@sec:ftgt-galois把它作为四种等价定义之一。在前两个例子中，群由一次只移动$L$的一个生成元的自同构生成。在后两个例子中，群由一个元素生成，因此每个子群都是循环群，且每个因数对应一个子群。

::: pitfall pit:ftgt-depends-on-base (该群依赖于基域)
$\operatorname{Gal}(f)$依赖于$f$所取的基域$K$。在$\mathbb{Q}$上，$x^2 - 3$的群是$\mathbb{Z}/2$。在$\mathbb{Q}(\sqrt 3)$上，同一个多项式分裂，其群是平凡群。在$\mathbb{Q}(\omega)$上，$x^3 - 2$的群是$\langle\rho\rangle \cong \mathbb{Z}/3$，而不是$S_3$，因为$\kappa$移动$\omega$。
:::

::: check chk:ftgt-group
1. $\operatorname{Gal}_{\mathbb{Q}}(x^2 + 1)$ 是什么，它如何作用于根？$\operatorname{Gal}_{\mathbb{R}}(x^2 + 1)$ 是什么？
2. 在$\operatorname{Gal}(\mathbb{Q}(\zeta)/\mathbb{Q})$与$\zeta = e^{2\pi i/7}$中，哪一个$\sigma_a$是复共轭？它的阶数是多少？
3. 多项式$(x^2 - 2)(x^2 - 3)$是可约的。@prop:ftgt-transitive如何看出这一点？
:::
