---
title: 答案与解法
---

## 自我检测

::: answer chk:kumm-radicals
1. 由$p = 6$和$q = -20$，得$q^2/4 + p^3/27 = 100 + 8 = 108$，所以$d = \sqrt{108} = 6\sqrt 3$。由于$(1 + \sqrt 3)^3 = 1 + 3\sqrt 3 + 9 + 3\sqrt 3 = 10 + 6\sqrt 3$，可取$u = 1 + \sqrt 3$。于是$v = -2/(1 + \sqrt 3) = 1 - \sqrt 3$，第一个根是$u + v = 2$。另外两个根是$\omega u + \omega^2 v = (\omega + \omega^2) + \sqrt 3(\omega - \omega^2) = -1 + 3i$及其共轭$-1 - 3i$。确实，$x^3 + 6x - 20 = (x - 2)(x^2 + 2x + 10)$。
2. 取$\mathbb{Q} \subseteq \mathbb{Q}(\sqrt 2) \subseteq \mathbb{Q}(\sqrt 2, \sqrt 5) \subseteq \mathbb{Q}(\sqrt 2, \sqrt 5, \gamma)$，其中$\gamma = \sqrt[3]{1 + \sqrt 5}$。各步指数为2、2和3，因为$\gamma^3 = 1 + \sqrt 5$在第二个域中。顶层包含$\sqrt 2 + \gamma$。
3. 由指数为2和2的塔$\mathbb{Q} \subseteq \mathbb{Q}(\sqrt 2) \subseteq \mathbb{Q}(\sqrt 2, \sqrt 3)$可知，它是根式扩张。因为它是$(x^2 - 2)(x^2 - 3)$的分裂域，所以它是正规扩张。
:::

::: answer chk:kumm-pure
1. 多项式$x^3 - 5$在$\mathbb{Q}(\omega)$上不可约：若其在$\mathbb{Q}$中有根，则该根的次数至多为2，但$\sqrt[3]{5}$的次数为3。因此该群是阶为3的循环群，由$\sqrt[3]{5} \mapsto \omega\sqrt[3]{5}$生成。多项式$x^3 - 8$的根为$2$、$2\omega$和$2\omega^2$，均位于$\mathbb{Q}(\omega)$中，故$d = 1$成立，该群为平凡群。
2. 由$(1 + i)^2 = 2i$得$(1 + i)^4 = -4$，所以$\alpha = 1 + i$是$x^4 + 4$的根。它属于$\mathbb{Q}(i)$，因此有$d = 1$和$\alpha^1 \in \mathbb{Q}(i)$。四个根是$\pm 1 \pm i$。
3. 设$f(k) = 2k + 1$和$g(k) = 3k$。则$f(g(k)) = 6k + 1 = k + 1$和$g(f(k)) = 6k + 3 = k + 3$都是$\mathbb{Z}/5$中的元素。两个复合不同，所以$F_{20}$不是阿贝尔群。两者都是平移，这与$F_{20}/T$是阿贝尔群相符。
:::

::: answer chk:kumm-cyclic
1. 这里$n = 2$，$\zeta = -1$，而$\sigma$保持$\sqrt 2$不变。所以$(-1, \sqrt 2 + \sqrt 3) = (\sqrt 2 + \sqrt 3) - (\sqrt 2 - \sqrt 3) = 2\sqrt 3$，其平方为$12 \in K$。所以$L = K(\sqrt{12})$。
2. $(1, \theta) = \theta + \sigma(\theta) + \dots + \sigma^{n-1}(\theta) = \operatorname{Tr}_{L/K}(\theta)$，它属于$K$。它只生成$K$。@thm:kumm-cyclic的证明需要$\zeta$是原根，这样$\sigma$才能移动预解式。
3. 由@def:kumm-resolvent后的计算得$\sigma(r_1) = \omega^{-1}r_1 = \omega^2 r_1$和$\sigma(r_2) = \omega^{-2}r_2 = \omega r_2$。直接计算得$\sigma(r_1) = a_2 + \omega a_4 + \omega^2 a_1 = \omega^2(a_1 + \omega a_2 + \omega^2 a_4)$。
:::

::: answer chk:kumm-hilbert90
1. $N(3 + 2\sqrt 2) = (3 + 2\sqrt 2)(3 - 2\sqrt 2) = 9 - 8 = 1$。取$\gamma = 2 + \sqrt 2$时，
$$ \frac{\gamma}{\sigma(\gamma)} = \frac{2 + \sqrt 2}{2 - \sqrt 2} = \frac{(2 + \sqrt 2)^2}{2} = \frac{6 + 4\sqrt 2}{2} = 3 + 2\sqrt 2 . $$
2. 我们需要$m^2 - n^2 = 7$和$2mn = 24$。配对$(m, n) = (4, 3)$给出$16 - 9 = 7$、$24$和$16 + 9 = 25$。
3. 它在$0, 1, 2$处的值分别是$-1$、$-1$和$5 = 2$，都在$\mathbb{F}_3$中。没有根的三次多项式不可约。它是$x^p - x - a$，其中$p = 3$、$a = 1$。所以由@prop:kumm-artin-schreier可知，其分裂域$\mathbb{F}_3(\beta) = \mathbb{F}_{27}$是$\mathbb{F}_3$上的3次循环扩张，生成元为$\beta \mapsto \beta + 1$。由于$\beta^3 = \beta + 1$，这个生成元是弗罗贝尼乌斯自同构。
:::

::: answer chk:kumm-criterion
1. 塔$\mathbb{Q} \subseteq \mathbb{Q}(\sqrt[3]{2})$有$\alpha_1 = \sqrt[3]{2}$、$n_1 = 3$和$m_1 = x^3 - 2$。对于$n = 3$，证明取$M$为$(x^3 - 1)(x^3 - 2)$的分裂域，即次数为6的域$\mathbb{Q}(\omega, \sqrt[3]{2})$。塔$\mathbb{Q} \subseteq \mathbb{Q}(\omega) \subseteq \mathbb{Q}(\omega, \sqrt[3]{2})$是根式扩张，另外两个共轭$\omega\sqrt[3]{2}$和$\omega^2\sqrt[3]{2}$各增加一个1次扩张。
2. 设$L = \mathbb{Q}(\sqrt[4]{2}, i)$，并设$\sigma$是满足$\sigma(\sqrt[4]{2}) = i\sqrt[4]{2}$和$\sigma(i) = i$的4阶元。取$D_4 \supset \langle\sigma\rangle \supset \langle\sigma^2\rangle \supset 1$。则$\sigma^2(\sqrt[4]{2}) = -\sqrt[4]{2}$，所以$\sigma^2$固定$\sqrt 2$和$i$。固定域为$\mathbb{Q} \subset \mathbb{Q}(i) \subset \mathbb{Q}(i, \sqrt 2) \subset L$，次数依次为1、2、4和8。每一步都添加一个平方根：先是$-1$的平方根，然后是$2$的平方根，再是$\sqrt 2$的平方根。
3. 每一步$E_i/E_{i-1}$都是阶为素数$p_i$的循环扩张，而@thm:kumm-cyclic需要$E_{i-1}$中有$p_i$次本原单位根。只有当$p_i$整除$n$时，域$K(\zeta)$才提供$\zeta^{n/p_i}$。由于$p_i$整除$\lvert H\rvert$，所以只需$\lvert H\rvert$整除$n$。
:::

::: answer chk:kumm-cubic-quartic
1. 由$p = -3$和$q = 1$，得$\delta^2 = -4p^3 - 27q^2 = 108 - 27 = 81 = 9^2$。所以$\delta \in \mathbb{Q}$，群中每个元素都保持$\delta$不变，因此该群包含于$A_3$。三次多项式不可约，所以该群是$A_3 \cong \mathbb{Z}/3$，如@ex:kumm-cyclic-cubic所示。
2. 这里$p = 4$，$q = 0$，$r = 2$，所以$R(z) = z^3 - 8z^2 + 8z = z(z^2 - 8z + 8)$，根为$0$和$4 \pm 2\sqrt 2$。验证一下：根满足$x^2 = -2 \pm \sqrt 2$。对满足$x_2 = -x_1$的两个根，有$\theta = 0$。对于$x_1^2 = -2 + \sqrt 2$和$x_3^2 = -2 - \sqrt 2$，有$x_1x_3 = \pm\sqrt 2$和$(x_1 + x_3)^2 = -4 \pm 2\sqrt 2$，所以$\theta = 4 \mp 2\sqrt 2$。
3. 当$\pi$把$\{1, 2\}$映到自身时，排列$\pi$保持$x_1 + x_2$不变。这些排列是$e$、$(1\,2)$、$(3\,4)$和$(1\,2)(3\,4)$。只有$e$和$(1\,2)(3\,4)$属于$V_4$。
:::

## 练习题

::: solution exr:kumm-cardano-example
这里$p = -6$和$q = -9$，所以$q^2/4 + p^3/27 = 81/4 - 8 = 49/4$和$d = 7/2$。于是$-q/2 + d = 9/2 + 7/2 = 8$，所以$u = 2$和$v = 6/6 = 1$。根是$u + v = 3$和
$$ \omega u + \omega^2 v = 2\omega + \omega^2 = \omega - 1 = \frac{-3 + i\sqrt 3}{2}, \qquad \omega^2 u + \omega v = \frac{-3 - i\sqrt 3}{2} , $$
使用$\omega + \omega^2 = -1$。$x^2 + 3x + 3$的根为$(-3 \pm \sqrt{9 - 12})/2 = (-3 \pm i\sqrt 3)/2$，与前面一致。
:::

::: solution exr:kumm-pure-degree
取$\zeta = -\omega^2$和$n = 6$。对$x^6 - 8$，取$\alpha = \sqrt 2$，因为$(\sqrt 2)^6 = 8$。域$\mathbb{Q}(\omega) = \mathbb{Q}(\sqrt{-3})$不含$\sqrt 2$，所以$d = [K(\sqrt 2) : K] = 2$，该群是$\mathbb{Z}/2$，且$\alpha^2 = 2 \in K$。在$\mathbb{Q}$上，$x^6 - 8 = (x^2 - 2)(x^4 + 2x^2 + 4)$。

对$x^6 - 9$，取$\alpha = \sqrt[3]{3}$，因为$\alpha^6 = 9$。次数$[K(\alpha) : \mathbb{Q}]$能被2和3整除，且$[K(\alpha) : K] \leq 3$。所以$d = 3$，该群是$\mathbb{Z}/3$，且$\alpha^3 = 3 \in K$。在$\mathbb{Q}$上，$x^6 - 9 = (x^3 - 3)(x^3 + 3)$。
:::

::: solution exr:kumm-ferrari-exercise
这里$p = -4$、$q = 8$和$r = -4$。然后
$$ R(z) = z^3 + 8z^2 + 32z + 64 = (z + 4)(z^2 + 4z + 16) , $$
根为$-4$和$-2 \pm 2i\sqrt 3$。$m$中的三次方程是$m^3 - 4m^2 + 8m - 8 = (m - 2)(m^2 - 2m + 4)$。对$\theta = -4$取$m = -\theta/2 = 2$。则$s = \sqrt 4 = 2$和$t = q/(2s) = 2$。二次方程为
$$ x^2 - 2x + (-2 + 2 + 2) = x^2 - 2x + 2, \qquad x^2 + 2x + (-2 + 2 - 2) = x^2 + 2x - 2 . $$
它们的乘积是 $x^4 - 4x^2 + 8x - 4$，根是 $1 \pm i$ 和 $-1 \pm \sqrt 3$。数对 $1 \pm i$ 的和是 $s = 2$，这符合预期。
:::

::: solution exr:kumm-norm-examples
1. $N(17 + 12\sqrt 2) = 289 - 288 = 1$. 取 $\gamma = 3 + 2\sqrt 2$，其共轭 $3 - 2\sqrt 2$ 是其逆元。则 $\gamma/\sigma(\gamma) = \gamma^2 = 9 + 12\sqrt 2 + 8 = 17 + 12\sqrt 2$。
2. $N((-7 + 24i)/25) = (49 + 576)/625 = 1$。如@prop:kumm-pythagorean中那样，我们需要$m^2 - n^2 = -7$和$2mn = 24$，所以$(m, n) = (3, 4)$。取$\gamma = 3 + 4i$，
$$ \frac{\gamma}{\bar\gamma} = \frac{(3 + 4i)^2}{25} = \frac{-7 + 24i}{25} . $$
:::

::: solution exr:kumm-cyclic-quartic
由于$\beta^2 = 2 + \sqrt 2$，塔$\mathbb{Q} \subseteq \mathbb{Q}(\sqrt 2) \subseteq \mathbb{Q}(\sqrt 2, \beta)$是根式扩张，且$\sqrt 2 = \beta^2 - 2$属于$L$，因此其顶部为$L$。元素$\beta$是$(x^2 - 2)^2 - 2 = x^4 - 4x^2 + 2$在 2 处由 Eisenstein 判别法不可约。所以$[L : \mathbb{Q}] = 4$.

设 $\beta' = \sqrt{2 - \sqrt 2}$。则 $\beta\beta' = \sqrt{4 - 2} = \sqrt 2$，所以 $\beta' = \sqrt 2/\beta \in L$。方程 $x^4 - 4x^2 + 2$ 的四个根为 $\pm\beta$ 和 $\pm\beta'$，全部在 $L$ 中。因此 $L$ 是分裂域，且 $L/\mathbb{Q}$ 是伽罗瓦扩张，次数为 4。设 $\sigma$ 为满足 $\sigma(\beta) = \beta'$ 的元素。则 $\sigma(\sqrt 2) = \beta'^2 - 2 = -\sqrt 2$，且
$$ \sigma^2(\beta) = \sigma(\sqrt 2/\beta) = -\sqrt 2/\beta' = -\beta . $$
所以$\sigma^2 \neq 1$，且$\sigma$的阶为 4。该群是循环群。

@thm:kumm-cyclic需要基域中含有一个本原四次单位根，且$i \notin \mathbb{Q}$。事实上，对每个满足$\alpha^4 \in \mathbb{Q}$的$\alpha$，都有$L \neq \mathbb{Q}(\alpha)$。否则，$\alpha$的最小多项式将是$x^4 - \alpha^4$；由于$L$是正规的，它将包含$i\alpha$。但$L \subseteq \mathbb{R}$，且$i\alpha$不是实数。
:::

::: solution exr:kumm-x6-minus-2
设$\alpha = \sqrt[6]{2}$为实数，且$\zeta = \zeta_6 = (1 + i\sqrt 3)/2$。分裂域是$L = \mathbb{Q}(\alpha, \zeta)$。由艾森斯坦判别法得$[\mathbb{Q}(\alpha) : \mathbb{Q}] = 6$。由于$\mathbb{Q}(\alpha) \subseteq \mathbb{R}$，且$\zeta$不是实数，故$[L : \mathbb{Q}(\alpha)] = 2$，并有$[L : \mathbb{Q}] = 12$。

至于$x^5 - 2$，每个$\sigma$都有$\sigma(\zeta) = \zeta^a$，其中$a \in (\mathbb{Z}/6)^\times = \{1, 5\}$且$\sigma(\alpha) = \zeta^b\alpha$，进而$\sigma(\zeta^k\alpha) = \zeta^{ak + b}\alpha$。从群到映射$k \mapsto ak + b$的映射是单射。两边都有$2 \cdot 6 = 12$个元素，因此是满射。商群为阿贝尔群的链是$G \supset T \supset 1$，其中$T$是平移构成的循环群$k \mapsto k + b$，其不动域为$\mathbb{Q}(\zeta)$，且$G/T \cong (\mathbb{Z}/6)^\times$的阶为 2。测试`TestDerivedSeries`检验映射$k \mapsto ak + b$构成一个阶为 12 的群。
:::

::: solution exr:kumm-x7-minus-3
设 $\alpha = \sqrt[7]{3}$ 和 $\zeta = \zeta_7$。由关于 3 的 Eisenstein 判别法，$[\mathbb{Q}(\alpha) : \mathbb{Q}] = 7$，以及 $[\mathbb{Q}(\zeta) : \mathbb{Q}] = 6$。它们都整除 $[L : \mathbb{Q}]$，且至多为 $6 \cdot 7 = 42$。所以阶为 42，并且正如 @prop:kumm-x5-minus-2 中那样，该群是 $\mathbb{Z}/7$ 的满足 $a \neq 0$ 的映射 $k \mapsto ak + b$ 所构成的群。

它关于平移群$T$的商是$(\mathbb{Z}/7)^\times$，是阿贝尔群，所以换位子群包含在$T$中。$k \mapsto 3k$与$k \mapsto k + 1$的换位子是一个非恒等的平移，而$T$的阶是素数 7，所以换位子群是$T$。于是$T' = 1$。导出列为$G \supset T \supset 1$，各群阶依次为 42、7、1，正如`TestDerivedSeries`所检验的。平移群固定$\zeta$，且$\lvert T\rvert = 7 = [L : \mathbb{Q}(\zeta)]$，所以$T$的不动域为$\mathbb{Q}(\zeta)$。映射$k \mapsto ak$固定$\alpha_0 = \alpha$，且有$6 = [L : \mathbb{Q}(\alpha)]$个，所以它们构成不动域为$\mathbb{Q}(\alpha)$的子群。
:::

::: solution exr:kumm-pythagorean-triples
1. $(m, n) = (3, 2)$给出$(5, 12, 13)$。接着$(4, 1)$给出$(15, 8, 17)$，而$(5, 2)$给出$(21, 20, 29)$。在这两个结果中，偶直角边$2mn$排在第二位，因此两边互换了。
2. 设素数$\ell$整除$m^2 + n^2$和$2mn$。由于$m - n$为奇数，$m, n$中一个为偶数，另一个为奇数，因此$m^2 + n^2$为奇数且$\ell \neq 2$。则$\ell$整除$mn$，设$\ell \mid m$。由$\ell \mid m^2 + n^2$得$\ell \mid n^2$，所以$\ell \mid n$，与$\gcd(m, n) = 1$矛盾。因此$2mn$和$m^2 + n^2$没有公共素因子。
:::

::: solution exr:kumm-casus-x3-3x-1
这里$p = -3$且$q = 1$，所以$q^2/4 + p^3/27 = 1/4 - 1 = -3/4$，且$d = i\sqrt 3/2$。于是$u^3 = -1/2 + i\sqrt 3/2 = \omega$。取$u = \zeta = e^{2\pi i/9}$，所以$\zeta^3 = \omega$。于是$v = 1/u = \zeta^{-1}$，结合$\omega = \zeta^3$，根为
$$ \zeta + \zeta^{-1} = 2\cos\tfrac{2\pi}{9}, \qquad \zeta^4 + \zeta^{-4} = 2\cos\tfrac{8\pi}{9}, \qquad \zeta^7 + \zeta^{-7} = 2\cos\tfrac{4\pi}{9} . $$
这些是@ex:kumm-cyclic-cubic的$a_1$、$a_4$和$a_2$。这里$r_1 = 3\zeta$，所以$u = r_1/3$，正如@thm:kumm-cubic之后的注记所说。立方根$u$是一个九次单位根：该公式以其单位根$\zeta_9$作为根式。
:::

::: solution exr:kumm-norm-f9
$\mathbb{F}_9/\mathbb{F}_3$的群是$\{1, \sigma\}$，其中$\sigma(\beta) = \beta^3$。由@prop:kumm-norm-product知，$N(\beta) = \beta\beta^3 = \beta^4$。范数为 1 的元素是$x^4 - 1$的根，它们为$1, -1, i, -i$。对$\gamma \neq 0$，有$\gamma/\sigma(\gamma) = \gamma^{-2}$。因此：

- $\gamma = 1$给出 1，$\gamma = i$给出$i^{-2} = -1$；
- $\gamma = 1 + i$有$(1 + i)^2 = 2i$，所以它给出$(2i)^{-1} = 2 \cdot (-i) = i$；
- $\gamma = 1 - i$有$(1 - i)^2 = -2i = i$，所以它给出$i^{-1} = -i$。
:::

::: solution exr:kumm-artin-schreier-fp
每一个 $c \in \mathbb{F}_p$ 都有 $c^p - c = 0 \neq a$，因此该多项式在 $\mathbb{F}_p$ 中没有根。由 @prop:kumm-artin-schreier 知它不可约，其分裂域 $\mathbb{F}_p(\beta)$ 对 $\mathbb{F}_p$ 的度为 $p$，因此它是 $\mathbb{F}_{p^p}$。Frobenius 自同构将 $\beta$ 映射到 $\beta^p = \beta + a$，因此其 $k$ 次幂将 $\beta$ 映射到 $\beta + ka$。当 $ka = 1$ 在 $\mathbb{F}_p$ 中时，这等于 $\beta + 1$。所以 $\beta \mapsto \beta + 1$ 是 $\operatorname{Fr}^k$ 与 $k \equiv a^{-1} \pmod p$ 的乘积。
:::

::: solution exr:kumm-compute-formulas
三次方程是`Cubic(1, -2, 5)`和`Cubic(-3, 0, 7)`，四次方程是`Ferrari(1, 1, 1, 1)`和`Ferrari(0, 5, 0, 4)`。测试`TestAgainstNewton`运行这四个方程，并检查每组根与`NewtonRoots`到$10^{-7}$一致，顺序可换。四次方程$x^4 + 5x^2 + 4 = (x^2 + 1)(x^2 + 4)$的根是$\pm i$和$\pm 2i$。对于第一个四次方程，$x^5 - 1 = (x - 1)(x^4 + x^3 + x^2 + x + 1)$，因此其根是$e^{2\pi ik/5}$，其中$k = 1, 2, 3, 4$成立。测试`TestFifthRoots`检查来自`Ferrari`的根的五次方为1，且不等于1。
:::

::: solution exr:kumm-lean-x5-minus-2
该引理明确给出了$n$和$a$。

```lean
open Polynomial in
example : Group.IsSolvable ((X ^ 5 - C (2 : ℚ)).Gal) := by
  exact gal_X_pow_sub_C_isSolvable 5 2
```

其在 Mathlib 中的证明遵循 @sec:kumm-pure。分裂域包含 $x^n - 1$的分裂域，后者群是阿贝尔群，且在其之上，$x^n - a$的群也是阿贝尔群。
:::

::: solution exr:kumm-xp-minus-a
若$a = 0$，则 0 是根。设$a \neq 0$，设$\alpha$是分裂域$E$中的一个根。$x^p - a$在$E$中的$p$个根互不相同，因为导数$px^{p-1}$只在 0 处为零。它们除以$\alpha$的商都是$p$次单位根，所以这些根是$\eta\alpha$，其中$\eta^p = 1$。假设$x^p - a = gh$，其中$g$是首一的$d$次多项式，$0 < d < p$。$g$的常数项是$d$个根的$\pm$乘积，所以它是$\pm\eta\alpha^d$，其中$\eta$满足$\eta^p = 1$。所以$b = \eta\alpha^d$在$K$中，且$b^p = \alpha^{dp} = a^d$。因为$p$是素数且$0 < d < p$，存在整数$u, v$满足$ud + vp = 1$。于是$c = b^ua^v \in K$，并且
$$ c^p = a^{du}a^{vp} = a , $$
所以$c$是$x^p - a$在$K$中的根。
:::

::: solution exr:kumm-same-field
由@exr:kumm-xp-minus-a、$x^p - a$及$x^p - b$不可约，因为$K$中的根会使$a$或$b$成为$p$次幂。因此$K(\alpha)$与$K(\beta)$在$K$上的次数为$p$，且由@thm:kumm-pure知二者均为伽罗瓦扩张且循环。

假设 $b = a^kc^p$。则 $(\alpha^kc)^p = b$，所以 $\alpha^kc$是 $x^p - b$的一个根。其他根是 $\eta\alpha^kc$，其中 $p$次单位根为 $\eta \in K$。因此 $\beta \in K(\alpha)$，且 $K(\beta) = K(\alpha)$，因为它们的次数都是 $p$。

反之，假设$K(\alpha) = K(\beta)$，设$\sigma$生成其群，其中$\sigma(\alpha) = \zeta\alpha$为原始$p$次单位根$\zeta$。元素$\sigma(\beta)$是$x^p - b$的根，因此$\sigma(\beta) = \zeta^k\beta$对某个$k$成立，且$0 \leq k < p$。这里$k \neq 0$，因为$\beta \notin K$且$\sigma$生成该群。则
$$ \sigma(\beta/\alpha^k) = \zeta^k\beta/(\zeta^k\alpha^k) = \beta/\alpha^k , $$
所以$c = \beta/\alpha^k$由群固定且位于$K$中。因此$b = \beta^p = c^p\alpha^{kp} = a^kc^p$。
:::

::: solution exr:kumm-casus
设$x_1, x_2, x_3$为实根，并设$\delta = (x_1 - x_2)(x_1 - x_3)(x_2 - x_3)$，它是满足$\delta^2 \in K$的实数。假设某根位于$R \subseteq \mathbb{R}$中，其中$R/K$是根式的。那么$R(\delta) \subseteq \mathbb{R}$，且它关于$K' = K(\delta)$是根式的。三次式在$K'$上保持不可约：若有根在$K'$中，它关于$K$的次数至多为 2，而非 3。所以我们可以用$K'$替换$K$，并假设$\delta \in K$。

取一个指数均为素数的根式塔$K = K_0 \subseteq \dots \subseteq K_r \subseteq \mathbb{R}$，其顶端含有一个根，如@sec:kumm-radicals中那样。设$i$是最小的指标，使$f$在$K_i$中有根。那么$i \geq 1$，且$f$在$K_{i-1}$上不可约，因为可约的三次式有根。写成$K_i = K_{i-1}(\alpha)$，其中$\alpha^p \in K_{i-1}$且$p$为素数，且$\alpha \notin K_{i-1}$。

多项式$x^p - \alpha^p$在$K_{i-1}$上不可约。否则，由@exr:kumm-xp-minus-a可知，它在$K_{i-1} \subseteq \mathbb{R}$中有一个根。它的实根为$\alpha$（当$p$为奇数时）和$\pm\alpha$（当$p = 2$时），且没有根在$K_{i-1}$中。因此$[K_i : K_{i-1}] = p$。根$x_1 \in K_i$在$K_{i-1}$上的次数为3，所以3整除$p$，且$p = 3$。因此$K_i = K_{i-1}(x_1)$。

其他的根也位于$K_i$中。确实，$x_2 + x_3$等于$-x_1$减去首一多项式$f$中$x^2$的系数，且$x_2 - x_3 = \delta/((x_1 - x_2)(x_1 - x_3)) = \delta/f'(x_1)$，其中$\delta \in K_{i-1}$。因此，$K_i$是$f$在$K_{i-1}$上的分裂域，所以它是正规的。它包含不可约多项式$x^3 - \alpha^3$的根$\alpha$，所以它包含$\omega\alpha$。但$\omega\alpha$不是实数，且$K_i \subseteq \mathbb{R}$。这一矛盾证明了该命题。
:::

::: solution exr:kumm-prime-degree
设$c$为一个$p$-循环，$\tau = (a\ b)$是$S_p$中的一个对换。某个幂$c^k$将$a$映射到$b$。由于$p$是素数且$c^k \neq e$，$c^k$仍是一个$p$-循环。给点重新编号，使得$c^k = (1\ 2\ \cdots\ p)$和$\tau = (1\ 2)$。用$c^k$的幂共轭$\tau$可得$(i\ i{+}1)$，这对每个$i < p$都成立。这些元素生成所有对换，因为$(i\ j{+}1) = (j\ j{+}1)(i\ j)(j\ j{+}1)$，而对换生成$S_p$（@prop:alt-transpositions-generate）。

伽罗瓦群$G$忠实地置换$p$个根，因此$G \subseteq S_p$。由于$f$不可约，$p$整除$\lvert G\rvert$（@prop:ftgt-transitive的第3部分），所以由柯西定理，$G$有一个阶为$p$的元素，它是$p$-循环。复共轭把分裂域映到自身，并给出$G$中的一个元素。它固定$p - 2$个实根，交换另外两个根，因此它是一个对换。所以$G = S_p$。对于$p \geq 5$，群$S_p$不可解（@thm:solv-sn），所以由@thm:kumm-criterion可知，$f$不能由根式求解。

对于$x^5 - 6x + 3$，在素数3处应用艾森斯坦判别法可得其不可约性。导数$5x^4 - 6$在$\pm(6/5)^{1/4} \approx \pm 1.0466$处为零，此时$f$的取值约为$8.02$和$-2.02$。因此$f$有三个实根，分别接近$-1.6709$、$0.5055$和$1.4016$，其伽罗瓦群为$S_5$。
:::

::: solution exr:kumm-ars-magna
1. 设各部分为$a$、$x$、$c$，满足$a/x = x/c$和$ax = 6$。则$a = 6/x$和$c = x^2/a = x^3/6$。条件$6/x + x + x^3/6 = 10$乘以$6x$，得$36 + 6x^2 + x^4 = 60x$。
2. 这里 $f = x^4 + 6x^2 - 60x + 36$，所以 $p = 6$，$q = -60$ 和 $r = 36$。@alg:kumm-ferrari 的立方是
$$ m^3 + 6m^2 + \frac{36 - 144}{4}m - \frac{3600}{8} = m^3 + 6m^2 - 27m - 450 . $$
平移$m = y - 2$将其变为$y^3 - 39y - 380$，卡尔丹公式给出实根$y = \sqrt[3]{190 + \sqrt{33903}} + \sqrt[3]{190 - \sqrt{33903}}$。因此$m \approx 7.0098$。然后$s = \sqrt{2m} \approx 3.7443$和$t = q/(2s) \approx -8.0122$。第一个二次方程是$x^2 - sx + (3 + m + t) \approx x^2 - 3.7443x + 1.9976$，其根为$x \approx 3.0999$和$x \approx 0.6444$。第二个二次方程没有实根。两个解都成立：对于$x \approx 3.0999$，各部分约为$1.9356$、$3.0999$和$4.9646$。
:::

::: solution exr:kumm-lagrange-quartic
1. $p - \theta_1 = e_2 - (x_1 + x_2)(x_3 + x_4)$，其中$e_2$是六个乘积$x_ix_j$的和。乘积$(x_1 + x_2)(x_3 + x_4)$是四个乘积$x_ix_j$的和，其中$i \in \{1, 2\}$和$j \in \{3, 4\}$。剩下的是$x_1x_2 + x_3x_4 = \varphi_1$。另外两个也类似。
2. $\theta_i$是$R$的根，所以$\varphi_i = p - \theta_i$是$-R(p - z)$的根。展开得：
$$ -R(p - z) = z^3 - pz^2 - 4rz + 4pr - q^2 . $$
3. $\varphi_1$只依赖于分组$\{\{1, 2\}, \{3, 4\}\}$，而一个置换固定$\varphi_1$当且仅当它把这个分组映射到自身。根据@thm:kumm-quartic的第4部分，这些置换构成$S_3$中一个阶为2的子群的原像。这个原像有$4 \cdot 2 = 8$个元素：$V_4$、$(1\,2)$、$(3\,4)$、$(1\,3\,2\,4)$和$(1\,4\,2\,3)$。它是顶点依次为$1, 3, 2, 4$的正方形的对称群，是一个8阶二面体群。
:::
