---
title: 答案与解法
---

## 自我检测

::: answer chk:splf-roots
1. 在$\mathbb{F}_2$上，$x^2 + 1 = (x + 1)^2$，因此它分裂。在$\mathbb{F}_3$上，它在$0, 1, 2$处取值$1, 2, 2$，因此没有根，不分裂。在$\mathbb{F}_5$上，$2^2 = 4 = -1$，所以$x^2 + 1 = (x - 2)(x - 3)$分裂。
2. 在$\mathbb{Q}$上：$(x^2 - 2)(x^2 + 2)$。在$\mathbb{Q}(\sqrt 2)$上：$(x - \sqrt 2)(x + \sqrt 2)(x^2 + 2)$。在$\mathbb{Q}(\sqrt 2, i)$上：$(x - \sqrt 2)(x + \sqrt 2)(x - i\sqrt 2)(x + i\sqrt 2)$。它只在最后一个域上分裂。
3. 若$f = ax^2 + bx + c$，根的和为$-b/a$，因此另一根是$-b/a - \alpha$。
:::

::: answer chk:splf-kronecker
1. 在特征2中，平方保持加法，所以$(\beta^2)^3 + \beta^2 + 1 = (\beta^3 + \beta + 1)^2 = 0$。
2. 不可约因式是 $x^2 - 2$ 和 $x^3 - 2$，因此第一步的次数为 2 或 3。
3. 任何四个一次因式的乘积，例如 $(x - 1)(x - 2)(x - 3)(x - 4)$。
:::

::: answer chk:splf-splitting
1. $x^4 - 5x^2 + 6 = (x^2 - 2)(x^2 - 3)$，其分裂域为$\mathbb{Q}(\sqrt 2, \sqrt 3)$，次数为4。
2. $x^3 - 1 = (x - 1)(x^2 + x + 1)$的分裂域是$\mathbb{Q}(\omega)$，$x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$的分裂域是$\mathbb{Q}(i)$。两者次数均为2。
3. 否：$\pi$是实数，且在$\mathbb{Q}$上超越。是：$a + bi$是$x^2 - 2ax + a^2 + b^2 \in \mathbb{R}[x]$的根。
4. $1.532^2 = 2.347$，和 $2.347 - 2 = 0.347$。
:::

::: answer chk:splf-extend
1. 共有四个，$x^4 - 2$的每个复根对应一个。其中两个的像在$\mathbb{R}$中，就是那些把$\sqrt[4]{2}$映到$\pm\sqrt[4]{2}$中的自同构。
2. $f^\sigma = x^2 + ix - 1$.
3. 二：$\mathbb{F}_4 = \mathbb{F}_2(\alpha)$，其最小多项式$x^2 + x + 1$在$\mathbb{F}_4$中有两个根$\alpha$和$\alpha + 1$。
:::

::: answer chk:splf-unique
1. $f$在$L$和$L = K(\alpha_1, \dots, \alpha_n) \subseteq K(\alpha)(\alpha_1, \dots, \alpha_n) \subseteq L$上分裂，因此$L$由$f$的根在$K(\alpha)$上生成。
2. 两个：恒等映射和$\sqrt 2 \mapsto -\sqrt 2$。上界$[\mathbb{Q}(\sqrt 2) : \mathbb{Q}] = 2$取到，尽管$(x^2 - 2)^2$的根不互异。根互异足以使等号成立，但并非必要。
3. 二：恒等式与$\alpha \mapsto \alpha + 1$。
:::

::: answer chk:splf-automorphisms
1. 恒等式与复共轭 $a + bi \mapsto a - bi$。
2. $\rho^2(\theta) = \omega^2\theta$，所以 $\rho^2(\theta^2) = \omega^4\theta^2 = \omega\sqrt[3]{4}$。而且 $\rho(\omega\theta) = \omega^2\theta$，所以 $\kappa\rho(\omega\theta) = \kappa(\omega^2\theta) = \omega\theta$。
3. 不是。它会把$2 = \sqrt 2 \cdot \sqrt 2$映到$2\sqrt 2 \cdot 2\sqrt 2 = 8$，但它固定$2$。
:::

::: answer chk:splf-symmetric
1. $x^2y + xy^2 = xy(x + y) = e_1e_2$.
2. $p_1 = e_1 = 0$，$p_2 = e_1p_1 - 2e_2 = 2$，和$p_3 = e_1p_2 - e_2p_1 + 3e_3 = 3$。
3. $\operatorname{Res}(x^2 - 1, x^2 - 4) = g(1)g(-1) = (-3)(-3) = 9$.
4. 不是：交换$y$和$z$得到$x^2 + y^2 + z^2 - xz$。
:::

## 练习题

::: solution exr:splf-x2-x-1
在$\mathbb{Q}$上，根为$\omega$和$\omega^2 = \bar\omega$，因此分裂域是$\mathbb{Q}(\omega) = \mathbb{Q}(\sqrt{-3})$，次数为2。在$\mathbb{F}_2$上，它是$\mathbb{F}_4$，次数为2（@ex:splf-kronecker-f2）。在$\mathbb{F}_3$上，$(x - 1)^2 = x^2 - 2x + 1 = x^2 + x + 1$，因为$-2 = 1$。所以该多项式在$\mathbb{F}_3$上分裂，有重根1。
:::

::: solution exr:splf-two-quadratics
$(x^2 - 2)(x^2 - 3)$的分裂域是$\mathbb{Q}(\sqrt 2, \sqrt 3)$，次数为4。对于$(x^2 - 2)(x^2 - 8)$，根是$\pm\sqrt 2$和$\pm 2\sqrt 2$，都在$\mathbb{Q}(\sqrt 2)$中，因此次数为2。第二个因式不增加任何东西，因为$8 = 2 \cdot 2^2$，即8与2相差一个平方因子。
:::

::: solution exr:splf-sum-squares
对于$x^2 + y^2 + z^2$，主项$x^2$给出$b = (2, 0, 0)$，以及$x^2 + y^2 + z^2 - e_1^2 = -2e_2$。所以$x^2 + y^2 + z^2 = e_1^2 - 2e_2$。对于$x^2y^2 + x^2z^2 + y^2z^2$，主项$x^2y^2$有$a = (2, 2, 0)$和$b = (0, 2, 0)$。由于$e_2^2 = \sum x^2y^2 + 2xyz(x + y + z)$，答案是$e_2^2 - 2e_1e_3$。

对于$x^3 - 4x^2 + x + 6$、$e_1 = 4$和$e_2 = 1$，根的平方和为$16 - 2 = 14$。根为$-1, 2, 3$：$1 + 4 + 9 = 14$。
:::

::: solution exr:splf-aut-quadratic
一个$\mathbb{Q}$-自同构将$\sqrt d$映射到$x^2 - d$的一个根，因此映射到$\pm\sqrt d$。两种选择都由@thm:splf-aut-bound给出自同构，因为$\mathbb{Q}(\sqrt d)$是$x^2 - d$的分裂域，次数为2，且有两个不同的根。它们分别是恒等映射和$a + b\sqrt d \mapsto a - b\sqrt d$。同样地，$\mathbb{F}_4$是$x^2 + x + 1$关于$\mathbb{F}_2$的分裂域，具有不同的根$\alpha, \alpha + 1$，所以$\operatorname{Aut}(\mathbb{F}_4/\mathbb{F}_2)$有两个元素。映射$\beta \mapsto \beta^2$保持乘积和加法，因为$2 = 0$。它是单射的，因此在有限集合上是双射。它将$\alpha$映射到$\alpha^2 = \alpha + 1$，所以它是非恒等的那个元素。
:::

::: solution exr:splf-x4-minus-2
1. $x^4 - 2$在质数2处满足艾森斯坦准则，因此不可约，故$[\mathbb{Q}(\delta) : \mathbb{Q}] = 4$。域$\mathbb{Q}(\delta)$包含于$\mathbb{R}$，而$i$不包含于其中，因此$x^2 + 1$是$i$关于$\mathbb{Q}(\delta)$的最小多项式。由塔法则可知其次数为$4 \cdot 2 = 8$。
2. $x^4 - 2$的根互不相同，因此由@thm:splf-aut-bound得$\lvert\operatorname{Aut}(L/\mathbb{Q})\rvert = 8$。每个$\sigma$将$\delta$映射到$x^4 - 2$的一个根，将$i$映射到$x^2 + 1$的一个根，这些值决定了$\sigma$（@prop:splf-roots-permuted）。共有$4 \cdot 2 = 8$对，因此每对都出现。
3. 正方形的两个顶点相邻，当且仅当它们的比值为$\pm i$。若$\gamma'/\gamma = \pm i$，则$\sigma(\gamma')/\sigma(\gamma) = \sigma(\pm i) = \pm i$。因此$\sigma$保持相邻的顶点相邻，并作为正方形的一个对称操作。这给出了一个单射同态到$D_4$，这是一个阶为8的群，因此是同构。旋转是$\delta \mapsto i\delta$、$i \mapsto i$，复共轭是一个反射。
:::

::: solution exr:splf-x6-minus-1
$x^6 - 1 = (x - 1)(x + 1)(x^2 + x + 1)(x^2 - x + 1)$，根为$\pm 1$、$\omega, \omega^2$和$-\omega, -\omega^2$。所有根均在$\mathbb{Q}(\omega)$中，且分裂域包含$\omega$。因此它是$\mathbb{Q}(\omega)$，次数为2。

对于$x^6 + 3$，设$\gamma = \sqrt[6]{3}\,e^{\pi i/6}$。则$\gamma^6 = 3e^{\pi i} = -3$，且$\gamma^3 = \sqrt 3\, i = \sqrt{-3}$。所以$\omega = (-1 + \sqrt{-3})/2$在$\mathbb{Q}(\gamma)$中，所有六次单位根$\pm 1, \pm\omega, \pm\omega^2$也在其中。$x^6 + 3$的根是$\gamma$倍的这些根，因此分裂域是$\mathbb{Q}(\gamma)$。它次数为6，因为$x^6 + 3$对素数3满足艾森斯坦准则而不可约。一个根可推出所有六个根。
:::

::: solution exr:splf-aut-fourth-root
设 $\delta = \sqrt[4]{2}$。一个 $\mathbb{Q}$-自同构将 $\delta$映射到 $x^4 - 2$在 $\mathbb{Q}(\delta) \subset \mathbb{R}$中的一个根，即映射到 $\pm\delta$。由 @thm:splf-extension与 $\alpha' = -\delta$可知，存在一个同构 $\mathbb{Q}(\delta) \to \mathbb{Q}(-\delta) = \mathbb{Q}(\delta)$到 $\delta \mapsto -\delta$。因此该群的阶为 2。自同构 $\delta \mapsto -\delta$将 $a + b\delta + c\delta^2 + d\delta^3$映射到 $a - b\delta + c\delta^2 - d\delta^3$。所以它固定了恰好 $\mathbb{Q}(\delta^2) = \mathbb{Q}(\sqrt 2)$。
:::

::: solution exr:splf-f2-cubic
1. $x^3 + x + 1$在0和1处取值为1，因此在$\mathbb{F}_2$内没有根。一个没有根的三次多项式是不可约的，所以$[L : \mathbb{F}_2] = 3$和$L$有$2^3 = 8$个元素。由@ex:splf-kronecker-f2可知，其根$\beta$、$\beta^2$和$\beta^4 = \beta^2 + \beta$互不相同，且位于$L$中。因此$L$是分裂域。
2. $\phi$尊重乘积与和，因为$(a + b)^2 = a^2 + b^2$在特征为2的情况下成立。它是单射的，因此是双射的，并且保持0和1不变。群$L^\times$的阶为7，所以$\gamma^7 = 1$对$\gamma \neq 0$成立，且$\phi^3(\gamma) = \gamma^8 = \gamma$对每一个$\gamma$成立。由于$\phi(\beta) = \beta^2 \neq \beta$，$\phi$的阶为3。由@thm:splf-aut-bound可知该群的阶至多为3，因此它是$\{1, \phi, \phi^2\}$。
:::

::: solution exr:splf-newton-cubes
利用$p_1 = e_1$和$p_2 = e_1^2 - 2e_2$，
$$ p_3 = e_1p_2 - e_2p_1 + 3e_3 = e_1^3 - 3e_1e_2 + 3e_3 , $$
如同@ex:splf-sum-cubes。然后
$$ p_4 = e_1p_3 - e_2p_2 + e_3p_1 - 4e_4 = e_1^4 - 4e_1^2e_2 + 4e_1e_3 + 2e_2^2 - 4e_4 . $$
对于$n = 3$填入$e_4 = 0$。
:::

::: solution exr:splf-resultant-sextic
模块`examples`中的一个程序实现了它：

```text
f := poly.New(-2, 0, 1)
g := symmetric.Bivariate{poly.New(-3, 0, 0, 1), poly.New(0, 0, -3), poly.New(0, 3), poly.New(-1)}
h, err := symmetric.ResultantY(f, g)
```

它打印出系数$1, -36, 12, -6, -6, 0, 1$，从$y^0$到$y^6$，这是测试`TestResultantSum`。通过@prop:splf-resultant-sum与$\alpha = \sqrt 2$和$\beta = \sqrt[3]{3}$相除，$h$是首一多项式，其根为$\gamma = \sqrt 2 + \sqrt[3]{3}$。由@ex:fext-sqrt2-cbrt3知，$\gamma$在$\mathbb{Q}$上次数为6。它的最小多项式整除$h$，且次数相同，因此等于$h$。这是@exr:fext-sqrt2-cbrt3-minpoly的多项式，而$h$不可约，因为最小多项式不可约。所需的余式对$y$的7个值各需一个5阶行列式，且在$\mathbb{Q}(\sqrt 2, \sqrt[3]{3})$中无运算。
:::

::: solution exr:splf-lean-algebraic
该定理将两个域作为显式参数：

```lean
example (K L : Type*) [Field K] [Field L] [Algebra K L] [FiniteDimensional K L] :
    Algebra.IsAlgebraic K L := by
  exact Algebra.IsAlgebraic.of_finite K L
```

分裂域是有限的，由@prop:splf-degree-bound可知，因此它是代数扩张，正如@sec:splf-splitting所述。
:::

::: solution exr:splf-extension-count
设 $L_k = K(\gamma_1, \dots, \gamma_k)$，因此 $L_0 = K$ 且 $L_r = L$。我们对 $k$ 进行归纳，证明至多有 $[L_k : K]$ 个同态 $L_k \to M$ 固定 $K$。当 $k = 0$ 时，只有一个。每个同态 $\rho \colon L_k \to M$ 在 $L_{k-1}$ 上的限制是一个同态。固定 $\rho_0 \colon L_{k-1} \to M$；它将其同构于其像 $\rho_0(L_{k-1})$。设 $m$ 为 $\gamma_k$ 关于 $L_{k-1}$ 的最小多项式。由 @thm:splf-extension，将 $\rho_0$ 延拓到 $L_k = L_{k-1}(\gamma_k)$ 的方式对应于 $m^{\rho_0}$ 在 $M$ 中的不同根。因此至多有 $\deg m = [L_k : L_{k-1}]$ 种。故由塔律，$L_k$ 的同态数目至多为 $[L_{k-1} : K][L_k : L_{k-1}] = [L_k : K]$。
:::

::: solution exr:splf-uniqueness-tower
1. $f$ 在 $L$ 和 $L = K(\alpha_1, \dots, \alpha_n) \subseteq E(\alpha_1, \dots, \alpha_n) \subseteq L$ 上分裂。
2. 图像$\sigma(E)$位于$K$与$L$之间，因此由第1部分可知，$L$是$f$关于$E$及关于$\sigma(E)$的分裂域。由于$f$的系数在$K$中，故$f^\sigma = f$成立。现在将@thm:splf-uniqueness应用于同构$\sigma \colon E \to \sigma(E)$，其中$L$在两个角色中均出现。
3. 这里$E = \mathbb{Q}(\sqrt[3]{2})$和$[L : E] = 2$。方程$x^3 - 2$的根互不相同，因此@thm:splf-uniqueness的第3部分给出恰好两个扩张。在@prop:splf-cbrt2-s3的记号下，它们是$\rho$和$\rho\kappa$。
:::

::: solution exr:splf-symmetric-induction
对于 $n = 1$，$x_1$ 中的每一个多项式都是 $e_1 = x_1$ 中的多项式。设 $n \geq 2$。对称多项式的每一项齐次部分仍然是对称的，因此我们可以取 $p$ 阶为 $d$ 的齐次部分，并对 $d$ 进行归纳。当 $d = 0$ 时情形显然成立。

1. 一个排列$x_1, \dots, x_{n-1}$固定$p$，并与设置$x_n = 0$交换，因此$\bar p$是对称的。$\bar e_k$与$k < n$是$n - 1$个变量的初等对称多项式，且$\bar e_n = 0$。通过归纳法对$n$、$\bar p = \bar q(\bar e_1, \dots, \bar e_{n-1})$，并仅保留$\bar q$中权为$d$的项，可假设$\bar q(e_1, \dots, e_{n-1})$是次数为$d$的齐次多项式。
2. $r = p - \bar q(e_1, \dots, e_{n-1})$是对称且齐次的，次数为$d$。设$x_n = 0$可得$\bar p - \bar p = 0$。因此，$r$中的每一个单项式都包含$x_n$。由于$r$是对称的，每一个单项式都包含每个$x_i$，所以$r = e_n r'$。多项式$r'$是对称的：$e_n\,\pi r' = \pi r = r = e_n r'$，且$e_n$不是零除子。
3. $r'$为零或齐次于度$d - n < d$，因此由归纳法可知它是$e_k$的多项式。那么$p = \bar q(e_1, \dots, e_{n-1}) + e_n r'$也是多项式。
:::

::: solution exr:splf-degree-divides
我们对$n$进行归纳证明：对于每一个域$K$和每一个$f \in K[x]$，其次数为$n$，分裂域$L$具有$[L : K] \mid n!$。对于$n = 1$，有$L = K$。设$n \geq 2$。

若$f$不可约，设$\alpha \in L$为根。则$[K(\alpha) : K] = n$，且$L$是$K(\alpha)$上$f/(x - \alpha)$的分裂域，次数为$n - 1$。由归纳法知$[L : K(\alpha)]$整除$(n - 1)!$，故$[L : K]$整除$n \cdot (n - 1)! = n!$。

若$f = gh$连同$\deg g = k$以及$1 \le k < n$，令$E \subseteq L$为在$K$上由$g$的根生成的域。它是$g$的分裂域，因此$[E : K] \mid k!$。而$L$是在$E$上由$h$的根生成的，因此它是$h$在$E$上的分裂域，并且$[L : E] \mid (n - k)!$。所以$[L : K]$整除$k!\,(n - k)!$整除$n!$，这是因为二项式系数$\binom{n}{k}$是整数。
:::

::: solution exr:splf-sylvester
1. 设 $\gamma = \alpha_i = \beta_j$。多项式 $u = g/(x - \gamma)$ 和 $v = -f/(x - \gamma)$ 的次数分别为 $n - 1$ 和 $m - 1$，不同时为零，且满足 $uf + vg = 0$。矩阵 $S$ 的行是多项式 $x^{n-1}f, \dots, f$ 和 $x^{m-1}g, \dots, g$ 的系数向量。因此，多项式 $u$ 和 $v$ 的系数给出行之间的非零线性相关关系，且 $\det S = 0$。
2. 在$\mathbb{Q}$上，$\det S$是关于$\alpha_i$和$\beta_j$的多项式，当$\alpha_i = \beta_j$时为零。因此，由变量$\alpha_i$的因式定理可知，$\alpha_i - \beta_j$整除它。$mn$的因子$\alpha_i - \beta_j$是不可约的且两两不相伴，所以它们的乘积整除$\det S$。
3. 矩阵$S$第$r$行第$c$列的元素，作为根的多项式，对$f$的各行而言次数为$c - r$，对$g$的各行而言次数为$c - (r - n)$。因此，$\det S$的展开式中每个乘积的次数都是$\sum_c c - \sum_{r < n} r - \sum_{r < m} r$，即$mn$。乘积$\prod(\alpha_i - \beta_j)$的次数也是$mn$，所以$\det S = c\prod(\alpha_i - \beta_j)$，其中$c$是常数。当每个$\alpha_i = 0$、且$f = x^m$、且$S$的前$n$行为单位向量时。$\det S$是由这些行组成的三角块矩阵的行列式，对角线上的元素是$b_0$，所以其值为$b_0^m = (-1)^{mn}(\beta_1 \cdots \beta_n)^m$。该乘积取相同的值，且不为零，因此$c = 1$。若$f$与$g$的首项系数分别为$a$和$b$，则等式两边都多出因子$a^nb^m$。
:::

::: solution exr:splf-lagrange
1. 三循环$\alpha_1 \to \alpha_2 \to \alpha_3 \to \alpha_1$将$t$映为$\alpha_2 + \omega\alpha_3 + \omega^2\alpha_1 = \omega^2 t$，并将$t'$映为$\omega t'$。对调$\alpha_2$与$\alpha_3$会互换$t$和$t'$。它们生成$S_3$，因此每个置换将$t$映为$\omega^k t$或$\omega^k t'$，并将$t^3$映为$t^3$或$t'^3$。
2. 用$\omega + \omega^2 = -1$展开可得$tt' = \sum\alpha_i^2 - \sum_{i<j}\alpha_i\alpha_j = p_2 - e_2 = e_1^2 - 3e_2 = -3p$。由于$e_1 = 0$，所以$t + t' = 2\alpha_1 - \alpha_2 - \alpha_3 = 3\alpha_1$。因此
$$ t^3 + t'^3 = (t + t')^3 - 3tt'(t + t') = 27\alpha_1^3 + 27p\alpha_1 = 27(\alpha_1^3 + p\alpha_1) = -27q . $$
3. $t^3$与$t'^3$之和为$-27q$，之积为$(tt')^3 = -27p^3$。所以它们是$z^2 + 27qz - 27p^3$的根，并且$\alpha_1 = (t + t')/3$，其中$t = \sqrt[3]{t^3}$，$t' = -3p/t$。拉格朗日的洞察是：表达式$t^3$在$S_3$下只取两个值，因此它满足一个系数在$K$中的二次方程。第八章将由此给出用根式求解的方法。
:::

::: solution exr:splf-newton-arithmetica
1. 和为$p_m - e_1p_{m-1} + \dots + (-1)^ne_np_{m-n} = 0$，其中$p_0 = n$。当$m = n$时，最后一项是$(-1)^n n\,e_n$；当$m > n$时，含$e_k$的项（$k > n$）为零。这是$p_m$的恒等式。
2. 令$x_{m+1} = \dots = x_n = 0$，每个$e_k$和$p_k$都化为关于$x_1, \dots, x_m$的同一多项式，并且当$k > m$时$e_k$化为0。于是$P$成为$p_m$在$m$个变量中的恒等式；由第1部分，该恒等式为0，前提是$n = m$。
3. 设$P \neq 0$为次数为$m < n$的对称多项式，且$c\,x^a$是含有$c \neq 0$的项。至多$m$个变量出现在$x^a$中。一个置换将它们移到$x_1, \dots, x_m$，而$P$中的该项具有相同的系数$c$。令$x_{m+1}, \dots, x_n$等于0可保留该项，因此结果不为0。
4. 由$e = (6, 11, 6)$和$p_2, p_3, p_4 = 14, 36, 98$：$p_5 = 6 \cdot 98 - 11 \cdot 36 + 6 \cdot 14 = 276$，$p_6 = 6 \cdot 276 - 11 \cdot 98 + 6 \cdot 36 = 794$。直接计算得：$1 + 32 + 243 = 276$，$1 + 64 + 729 = 794$。
:::
