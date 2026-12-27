---
title: 答案与解法
---

## 自我检测

::: answer chk:sepn-derivative
1. 在$\mathbb{F}_7$上：$7x^6 + 9x^2 + 1 = 2x^2 + 1$。在$\mathbb{F}_3$上，项$3x^3$为 0，所以多项式是$x^7 + x$，其导数为$7x^6 + 1 = x^6 + 1$。
2. $f = x^3 - 3x - 2$和$f' = 3x^2 - 3$。做除法得$f = \frac{x}{3}f' - 2x - 2$，且$-2x - 2$整除$f'$。所以$\gcd(f, f') = x + 1$，$-1$是重根。确实$f = (x + 1)^2(x - 2)$。
3. 导数是 $2x = 0$。所以 $f'(1) = 0$，而第1部分说明1是一个重根，正如 $(x + 1)^2$ 所示。
:::

::: answer chk:sepn-separable
1. $x^4 + 1$和$4x^3$的最大公因式是 1，因为$4x^3$的唯一根是 0，而 0 不是$x^4 + 1$的根。所以$x^4 + 1$可分。接下来，$x^4 + x^2 + 1 = (x^2 + x + 1)(x^2 - x + 1)$不是不可约的。它仍然可分：它的根是本原三次单位根和六次单位根，共四个不同的数。
2. $(x^3 - t)' = 3x^2 = 0$和$(x^6 - t)' = 6x^5 = 0$，而$(x^3 - x - t)' = -1$。
3. 这里$\beta = t$位于$K$之中，且$x^p - t^p = (x - t)^p$不是不可约的。论证的最后一步，即$t$不是$p$次幂，需要$t$。
:::

::: answer chk:sepn-perfect
1. 不是。令$u = t^2$，则$\mathbb{F}_2(t^2) = \mathbb{F}_2(u)$，由@ex:sepn-xp-t中的次数论证可知$u$在其中不是平方。因此$x^2 - u = x^2 + t^2$在$\mathbb{F}_2(t^2)$上不可约，且其导数为 0。
2. $x^{p^n} - x$的导数是$p^nx^{p^n - 1} - 1 = -1$，$x^4 + x + 1$在$\mathbb{F}_2$上的导数是$4x^3 + 1 = 1$。多项式的导数为非零常数时，它与导数互素，所以两者都可分。
3. $m_{\alpha, \mathbb{Q}} = x^3 - 2$和$m_{\alpha, E} = x - \sqrt[3]{2}$。第二个将第一个在$E[x]$中除尽，如同在@prop:sepn-tower的证明中所示。
:::

::: answer chk:sepn-normal
1. 是的，两点都对。$\mathbb{Q}(\sqrt[4]{2}, i)$是$x^4 - 2$在$\mathbb{Q}(i)$上的分裂域，因为它的根$\pm\sqrt[4]{2}$、$\pm i\sqrt[4]{2}$在$\mathbb{Q}(i)$上生成它。且$\mathbb{Q}(i)/\mathbb{Q}$的次数为 2。
2. 是的，$\omega$和$\omega^2 = \bar\omega$是$x^2 + x + 1$的根，所以$\mathbb{Q}(\omega)$是它的分裂域。
3. $\mathbb{Q}(\sqrt 2 + \sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 3)$已经是正规扩张，所以它的正规闭包就是它本身。
:::

::: answer chk:sepn-embeddings
1. 有四个嵌入，分别对应不可约多项式$x^4 - 2$的四个根$\pm\sqrt[4]{2}$、$\pm i\sqrt[4]{2}$。只有实根在$\mathbb{Q}(\sqrt[4]{2})$中，所以有两个自同构：恒等映射和$\sqrt[4]{2} \mapsto -\sqrt[4]{2}$。
2. $[L : K]_s = 4 = [L : K]$，因为$L/\mathbb{Q}$是可分离的。四个嵌入会改变$\sqrt 2$和$\sqrt 3$的符号。
3. 是的，一个自同构将$\beta$映射到$x^p - t = (x - \beta)^p$的一个根，因此映射到$\beta$。
:::

::: answer chk:sepn-primitive
1. 只有$c = 0$。不合要求的值是$0$和$-\sqrt 2/\sqrt 5$，其中第二个是无理数。
2. $\gamma^2 = 5 + 2\sqrt 6$和$\gamma^3 = (5 + 2\sqrt 6)(\sqrt 2 + \sqrt 3) = 5\sqrt 2 + 5\sqrt 3 + 4\sqrt 3 + 6\sqrt 2 = 11\sqrt 2 + 9\sqrt 3$。所以$\gamma^3 - 9\gamma = 2\sqrt 2$，从而$\sqrt 2 = \frac12(\gamma^3 - 9\gamma)$。
3. $(s + t)^2 = s^2 + t^2 \in K$，且$s + t \notin K$：否则$t \in K(s)$，而$L = K(s)$的次数至多为 2，不会是 4。因此最小多项式是$x^2 + s^2 + t^2$，它在特征 2 下等于$(x + s + t)^2$。
:::

## 练习题

::: solution exr:sepn-multiple-roots
$f' = 4x^3 - 6x^2 + 2 = 2(x - 1)^2(2x + 1)$。最大公因式是$(x - 1)^2$，因为$f(-\frac12) = \frac{1}{16} + \frac14 - 1 - 1 \neq 0$。所以唯一的重根是 1；由@thm:sepn-multiple-root第 4 部分，它的重数为 3。做除法得$f = (x - 1)^3(x + 1)$。根$-1$是单根。
:::

::: solution exr:sepn-f3-cubic
$f' = 3x^2 + 1 = 1$，所以$f$是可分离的。由于$f(1) = 3 = 0$，$f$有根1，但它不可约。做除法得到$f = (x - 1)(x^2 + x + 2)$。这个二次多项式在$\mathbb{F}_3$中没有根：它在0、1、2处的值分别为2、1、2。因此分解为不可约因式为$(x - 1)(x^2 + x + 2)$。
:::

::: solution exr:sepn-sqrt23-normal
$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$是$(x^2 - 2)(x^2 - 3)$的分裂域，所以由@thm:sepn-normal-splitting知它是正规的，由@thm:sepn-char-zero知它是可分离的。到$\mathbb{C}$的一个嵌入把$\sqrt 2$映到$\pm\sqrt 2$，把$\sqrt 3$映到$\pm\sqrt 3$。由$[L : \mathbb{Q}] = 4$，根据@thm:sepn-embeddings，这四种选择都会出现。四个像都是$L$，所以$\lvert\operatorname{Aut}(L/\mathbb{Q})\rvert = 4 = [L : \mathbb{Q}]$，正如@prop:sepn-aut-equality所预测的。
:::

::: solution exr:sepn-derivatives
在$\mathbb{F}_5$上，$(x^{10} + x^5 + 1)' = 10x^9 + 5x^4 = 0$。所以$\gcd(f, f') = f$，且$f$不可分离；事实上$f = (x^2 + x + 1)^5$。在$\mathbb{F}_3$上，$(x^6 + x^3 + x)' = 6x^5 + 3x^2 + 1 = 1$，因此该多项式是可分离的。在$\mathbb{F}_2$上，$(x^4 + x^2)' = 4x^3 + 2x = 0$，且$x^4 + x^2 = x^2(x + 1)^2$不可分离。
:::

::: solution exr:sepn-artin-schreier
$f' = px^{p-1} - 1 = -1$，所以$\gcd(f, f') = 1$和$f$是可分离的。如果$f(\alpha) = 0$，则由@prop:idom-frobenius-hom
$$ (\alpha + 1)^p - (\alpha + 1) - 1 = \alpha^p + 1 - \alpha - 1 - 1 = f(\alpha) = 0 . $$
由归纳法可知，$\alpha + k$是$k = 0, 1, \dots, p - 1$的一个根。这些$p$元素互不相同，且$f$的次数为$p$，因此它们就是所有根。
:::

::: solution exr:sepn-primitive-i-fourth-root
$x^4 - 2$由艾森斯坦准则不可约，因此$[\mathbb{Q}(\alpha) : \mathbb{Q}] = 4$。由于$\mathbb{Q}(\alpha) \subset \mathbb{R}$，$i \notin \mathbb{Q}(\alpha)$，和$[L : \mathbb{Q}(\alpha)] = 2$。所以$[L : \mathbb{Q}] = 8$。

$L$是$x^4 - 2$的分裂域，所以由@prop:sepn-aut-equality知它有8个自同构。每个自同构把$\alpha$映到某个$i^a\alpha$，把$i$映到$\pm i$。这样的配对共有8种，所以它们都会出现。$\gamma = \alpha + i$的像就是这八个数$i^a\alpha \pm i$。若$i^a\alpha + \varepsilon i = i^{a'}\alpha + \varepsilon' i$，其中$a \neq a'$，则$\alpha = (\varepsilon' - \varepsilon)i/(i^a - i^{a'}) \in \mathbb{Q}(i)$，这与$\alpha$的次数为4矛盾。所以$a = a'$，且$\varepsilon = \varepsilon'$。这八个数是$m_\gamma$的互不相同的根，所以$[\mathbb{Q}(\gamma) : \mathbb{Q}] = 8$，且$L = \mathbb{Q}(\gamma)$。该程序包求得$m_\gamma = x^8 + 4x^6 + 2x^4 + 28x^2 + 1$。
:::

::: solution exr:sepn-degree-two
正规性是@ex:sepn-normal-examples的第4部分。设特征不为2，且$m_\alpha = x^2 + bx + c$。它的导数$2x + b$不为0，所以由@thm:sepn-char-zero知$m_\alpha$是可分离的。于是$L = K(\alpha)$中的每个元素都属于由一个可分离元素生成的域，所以由@cor:sepn-separable-tower知$L/K$是可分离的。配方得$\delta = \alpha + \frac b2$满足$\delta^2 = \frac{b^2}{4} - c = d \in K$，且$L = K(\delta) = K(\sqrt d)$。在特征为2时，设$K = \mathbb{F}_2(t)$，且$L = K(\beta)$满足$\beta^2 = t$。由@ex:sepn-xp-t和$p = 2$知，$x^2 - t$不可约且不可分离，所以$L/K$的次数为2且不可分离。
:::

::: solution exr:sepn-normal-closure-fourth-root
设 $\alpha = \sqrt[4]{2}$。最小多项式是 $x^4 - 2$，因此在 @def:sepn-normal-closure之后的构造得到 $M = \mathbb{Q}(\alpha, i\alpha, -\alpha, -i\alpha) = \mathbb{Q}(\alpha, i)$。由 @exr:sepn-primitive-i-fourth-root可知其次数为 8。$\mathbb{Q}(\alpha)$在 $M$中的 K-嵌入共有 4 个，每个对应一个 $x^4 - 2$的根，而 $\mathbb{Q}(\alpha)$中有 2 个自同构，对应于位于其中的根 $\pm\alpha$。
:::

::: solution exr:sepn-squarefree-compute
测验`TestExerciseSquareFree`会检查两个答案。在$\mathbb{Q}$上，列表为$x - 2$、$x + 1$、$x - 1$：
$$ x^6 - 3x^5 + 6x^3 - 3x^2 - 3x + 2 = (x - 2)(x + 1)^2(x - 1)^3 . $$
在$\mathbb{F}_3$上，该多项式的导数为0，所以循环什么也找不到，而第$p$次根为$h = x^3 + x^2 + 2x + 2 = (x + 1)(x^2 - 1) = (x + 1)^2(x + 2)$。然后
$$ x^9 + x^6 + 2x^3 + 2 = h^3 = (x + 1)^6(x + 2)^3 , $$
返回的映射是$\{3 \mapsto x + 2,\ 6 \mapsto x + 1\}$。
:::

::: solution exr:sepn-lean-separable
```lean
open Polynomial in
example : (X ^ 3 - C (2 : ℚ)).Separable := by
  exact Polynomial.separable_X_pow_sub_C (2 : ℚ) (by norm_num) (by norm_num)
```
第一个`norm_num`证明了$(3 : \mathbb{Q}) \neq 0$和第二个$(2 : \mathbb{Q}) \neq 0$。在特征为3时，第一个事实不成立，勒mmas的结论也随之失效：存在$x^3 - 2 = (x + 1)^3$。
:::

::: solution exr:sepn-higher-multiplicity
用$g(\alpha) \neq 0$写出$f = (x - \alpha)^mg$。如同@thm:sepn-multiple-root，
$$ f' = (x - \alpha)^{m-1}\bigl(mg + (x - \alpha)g'\bigr) . $$
所以重数至少为$m - 1$。如果$p \nmid m$，那么第二个因子在$\alpha$处的值为$m\,g(\alpha) \neq 0$，重数恰好为$m - 1$。如果$p \mid m$，那么$mg = 0$，且$f' = (x - \alpha)^mg'$，所以重数至少为$m$。例如，取$\mathbb{F}_p$上的$f = x^p + x^{2p+1}$。根0的重数为$p$，而$f' = (2p + 1)x^{2p} = x^{2p}$在0处有根，重数为$2p > p$。
:::

::: solution exr:sepn-normal-embeddings
每个满足$\alpha \in L$的最小多项式$m_\alpha$在$M$中有根$\alpha$，所以它在$M$上分裂。因此，如同@sec:sepn-embeddings所述，$M$是一个域。

假设$L/K$是正规的，设$\sigma$是一个K-嵌入。对于$\alpha \in L$，$\sigma(\alpha)$是$m_\alpha$的根，而这些根都在$L$中。所以$\sigma(L) \subseteq L$。二者次数都是$[L : K]$，所以$\sigma(L) = L$。

假设每个$\sigma$都满足$\sigma(L) = L$。设$\alpha \in L$，又设$\beta \in M$是$m_\alpha$的一个根。由@thm:splf-extension，存在K-嵌入$K(\alpha) \to M$满足$\alpha \mapsto \beta$。由于在@thm:sepn-embeddings的证明中每一步都至少有一个扩张，它可以扩张成某个$\sigma \colon L \to M$。于是$\beta = \sigma(\alpha) \in \sigma(L) = L$。所以$m_\alpha$在$L$上分裂，且$L/K$是正规的。
:::

::: solution exr:sepn-bad-c
假设$\omega^a\theta + c\omega^b = \omega^{a'}\theta + c\omega^{b'}$成立且$(a, b) \neq (a', b')$成立。若$b = b'$，则$a \neq a'$且$\theta(\omega^a - \omega^{a'}) = 0$，矛盾。所以$b \neq b'$，且$\omega^b - \omega^{b'} = \pm(\omega - \omega^2) = \pm i\sqrt 3$。然后
$$ c = \theta\,\frac{\omega^{a'} - \omega^a}{\omega^b - \omega^{b'}} . $$
对于$a = a'$，这就是$c = 0$。对于$a \neq a'$，分子是$\pm(1 - \omega)$、$\pm(1 - \omega^2)$、$\pm(\omega - \omega^2)$之一，它们的绝对值都是$\sqrt 3$。这些商是六次单位根，例如$(1 - \omega)/(i\sqrt 3) = \omega^2$。所以坏值是$c = 0$，以及满足$\zeta^6 = 1$的$c = \zeta\theta$，共七个。如果$\zeta\theta$是有理数，那么$\theta \in \mathbb{Q}(\omega)$，它的次数为2，而$\theta$的次数为3。所以$c = 0$是唯一的有理坏值；当$c \in \mathbb{Q}$非零时，$\theta + c\omega$的六个共轭互不相同。如同@ex:sepn-cbrt2-omega-primitive，此时$\theta + c\omega$是本原元。
:::

::: solution exr:sepn-infinitely-many
设$c \neq c'$在$K$中，并假设$F = K(s + ct) = K(s + c't)$。则$(c - c')t = (s + ct) - (s + c't) \in F$，所以$t \in F$，进而$s \in F$。所以$F = L$。但由@prop:sepn-no-primitive的证明，$[F : K] \leq p$；而$[L : K] = p^2$。这个矛盾说明域$K(s + ct)$两两不同。域$K$是无限的，因为它包含$\mathbb{F}_p[s^p]$，所以这样的域有无穷多个，它们都在$K$与$L$之间。
:::

::: solution exr:sepn-perfect-extension
对于$\alpha \in L$，$m_\alpha$在完美域$K$上不可约，所以是可分离的，从而$\alpha$是可分离的。

设$L/K$是有限扩张。特征为0时，由@thm:sepn-perfect-fields知$L$是完美域。特征为$p$时，设$L^p = \{a^p : a \in L\}$。它是$L$的子域，是Frobenius映射的像，且包含$K^p = K$。Frobenius映射是同构$L \to L^p$，把$K$映到$K^p = K$上。所以$L$在$K$上的一组基映到$L^p$在$K$上的一组基，且$[L^p : K] = [L : K]$。由于$K \subseteq L^p \subseteq L$，由塔律得$L^p = L$。所以$L$的Frobenius映射是满射，由@thm:sepn-perfect-fields知$L$是完美域。
:::

::: solution exr:sepn-steinitz
若$L = K(\gamma)$，则由@exr:sepn-artin可知，每一个中间域都是$m_{\gamma, K}$在$L[x]$中的一个首一因式的系数所生成的。这样的因式是有限的，因此中间域也是有限的。

假设$L/K$只有有限多个中间域。若$K$是有限的，则$L$也是有限的，且$L^\times$是循环群（@prop:fab-field-cyclic），所以$L$是单扩张。设$K$是无限的。有限扩张是$K(\alpha_1, \dots, \alpha_n)$，所以由归纳法，只需证明$K(\alpha, \beta)$是单扩张。对每个$c \in K$，域$K(\alpha + c\beta)$都是中间域，因此只有有限多个；但$K$是无限的。所以对某个$c \neq c'$，$K(\alpha + c\beta) = K(\alpha + c'\beta) = F$。于是$(c - c')\beta \in F$，所以$\beta \in F$，$\alpha \in F$。因此$K(\alpha, \beta) = F = K(\alpha + c\beta)$。Steinitz 在[@steinitz1910]中证明了这一点。
:::

::: solution exr:sepn-artin
$g$的系数在$E$中，所以$E_0 \subseteq E$。多项式$g$在$E_0[x]$中，有根$\gamma$，且在$E$上不可约，所以在更小的域$E_0$上也不可约。因此$g = m_{\gamma, E_0}$。由于$L = E_0(\gamma) = E(\gamma)$，由@thm:fext-degree-minpoly得$[L : E_0] = \deg g = [L : E]$。由塔律得$[E : E_0] = 1$，且$E = E_0$。

所以$E \mapsto m_{\gamma, E}$在中间域上是单射，因为由系数可以还原$E$。每个$m_{\gamma, E}$在$E[x]$中整除$m_{\gamma, K}$，所以它是$m_{\gamma, K}$在$L[x]$中的首一因式。在$m_{\gamma, K}$的一个分裂域中，这些因式都是其中某些一次因式的乘积，因此只有有限多个。Artin [@artin1944]利用这种计数，并结合Steinitz的逆命题，证明了本原元定理。
:::
