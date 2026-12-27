---
title: 练习
---

::: exercise exr:splf-x2-x-1 {level=1}
求$x^2 + x + 1$在$\mathbb{Q}$上和在$\mathbb{F}_2$上的分裂域，并求各自的次数。在$\mathbb{F}_3$上，有$x^2 + x + 1 = (x - 1)^2$，所以分裂域是$\mathbb{F}_3$，两根重合。
:::

::: exercise exr:splf-two-quadratics {level=1}
求$(x^2 - 2)(x^2 - 3)$与$(x^2 - 2)(x^2 - 8)$的分裂域相对于$\mathbb{Q}$的次数，并说明其差异。
:::

::: exercise exr:splf-sum-squares {level=1}
写出$x^2 + y^2 + z^2$和$x^2y^2 + x^2z^2 + y^2z^2$关于$e_1$、$e_2$和$e_3$的多项式，依照@alg:splf-symmetric-reduce的算法。利用前者计算$x^3 - 4x^2 + x + 6$的根的平方和，并用根$-1, 2, 3$验证之。
:::

::: exercise exr:splf-aut-quadratic {level=1}
设$d \in \mathbb{Q}$不是平方数。证明$\operatorname{Aut}(\mathbb{Q}(\sqrt d)/\mathbb{Q})$有两个元素，并给出它们。也证明$\operatorname{Aut}(\mathbb{F}_4/\mathbb{F}_2)$有两个元素，且非单位元的那个是$\beta \mapsto \beta^2$。
:::

::: exercise exr:splf-x4-minus-2 {level=2}
设$\delta = \sqrt[4]{2}$和$L = \mathbb{Q}(\delta, i)$，是$x^4 - 2$（@ex:splf-six）的分裂域。

1. 证明 $[L : \mathbb{Q}] = 8$。
2. 证明$\operatorname{Aut}(L/\mathbb{Q})$有8个元素，每个元素由一对$(\sigma(\delta), \sigma(i))$与$\sigma(\delta) \in \{\pm\delta, \pm i\delta\}$和$\sigma(i) = \pm i$确定。
3. 证明：这些自同构作用在@fig:splf-x4-minus-2-roots的平方上，正好是它的八个对称，因此该群是二面体群$D_4$（A3，@def:grp-dihedral）。
:::

::: exercise exr:splf-x6-minus-1 {level=2}
证明$x^6 - 1$在$\mathbb{Q}$上的分裂域是$\mathbb{Q}(\omega)$，$\omega = e^{2\pi i/3}$，次数为 2。（提示：把$x^6 - 1$分解成四个不可约因式。）$x^6 + 3$的分裂域是什么？
:::

::: exercise exr:splf-aut-fourth-root {level=2}
证明$\operatorname{Aut}(\mathbb{Q}(\sqrt[4]{2})/\mathbb{Q})$的阶为 2，尽管其度为 4。它固定的是哪个中间域？
:::

::: exercise exr:splf-f2-cubic {level=2}
设$\beta$是$x^3 + x + 1$在$\mathbb{F}_2$上的根，且$L = \mathbb{F}_2(\beta)$。

1. 证明$L$有8个元素，且是$x^3 + x + 1$的分裂域。
2. 证明 $\phi(\gamma) = \gamma^2$ 是 $L$ 上的 $\mathbb{F}_2$-自同构，且 $\operatorname{Aut}(L/\mathbb{F}_2)$ 是阶为 3 的循环群，由 $\phi$ 生成。
:::

::: exercise exr:splf-newton-cubes {level=2}
利用牛顿恒等式，把$n \geq 4$个变量的$p_3 = \sum x_i^3$和$p_4 = \sum x_i^4$写成$e_k$的多项式。验证当$n = 3$成立时，$p_3$的结果与@ex:splf-sum-cubes一致。包`symmetric`中的测试`TestNewtonSymbolic`检验$p_4$。
:::

::: exercise exr:splf-resultant-sextic {level=2 compute=true}
使用`examples/A5/symmetric`包中的`ResultantY`来计算$h(y) = \operatorname{Res}_x\bigl(x^2 - 2, (y - x)^3 - 3\bigr)$。作为`Bivariate`，$(y - x)^3 - 3$的系数是$x^0, \dots, x^3$的$y^3 - 3$、$-3y^2$、$3y$和$-1$。检查是否
$$ h(y) = y^6 - 6y^4 - 6y^3 + 12y^2 - 36y + 1 , $$
$h$有根$\sqrt 2 + \sqrt[3]{3}$，且它是@exr:fext-sqrt2-cbrt3-minpoly中找到的最小多项式。为什么$h$不可约？（提示：@ex:fext-sqrt2-cbrt3。）
:::

::: exercise exr:splf-lean-algebraic {level=2 lean=true}
在 Mathlib 中，`Algebra.IsAlgebraic K L`指出$L$的每一个元素都是$K$上的代数元；`FiniteDimensional K L`说明$L/K$是有限的。有限扩张是代数扩张的定理（@thm:fext-finite-algebraic）是`Algebra.IsAlgebraic.of_finite`。完成证明。

```lean
example (K L : Type*) [Field K] [Field L] [Algebra K L] [FiniteDimensional K L] :
    Algebra.IsAlgebraic K L := by
  sorry
```

本章给出分裂域的哪个结果？
:::

::: lean exr:splf-lean-algebraic
:::

::: exercise exr:splf-extension-count {level=3}
设$L/K$为有限扩张，$M/K$为任意扩张。证明固定$K$的同态$L \to M$至多有$[L : K]$个。（提示：写出$L = K(\gamma_1, \dots, \gamma_r)$，逐个使用@thm:splf-extension的第二部分，对每一生成元应用塔律。）
:::

::: exercise exr:splf-uniqueness-tower {level=3}
设$L$是$f$关于$K$的分裂域，且设$E$是具有$K \subseteq E \subseteq L$的域。

1. 证明$L$是$f$关于$E$的分裂域。
2. 设$\sigma \colon E \to L$是固定$K$的同态。证明$\sigma$可以延拓为$L$的自同构。（提示：$L$也是$f = f^\sigma$在$\sigma(E)$上的分裂域。）
3. 由此推出：满足$\sqrt[3]{2} \mapsto \omega\sqrt[3]{2}$的嵌入$\mathbb{Q}(\sqrt[3]{2}) \to \mathbb{Q}(\sqrt[3]{2}, \omega)$恰好有两种延拓方式，可延拓为自同构。
:::

::: exercise exr:splf-symmetric-induction {level=3}
用归纳法证明@thm:splf-symmetric-fundamental的存在性部分，先按变量个数$n$归纳，再按总次数归纳。设$p$在$n$个变量上对称，且$\bar p = p(x_1, \dots, x_{n-1}, 0)$。

1. 证明$\bar p$具有对称性，并通过数学归纳法写出$\bar p = \bar q(\bar e_1, \dots, \bar e_{n-1})$，其中$\bar e_k$是$e_k$代入$x_n = 0$所得的结果。
2. 证明$p - \bar q(e_1, \dots, e_{n-1})$具有对称性且能被$x_n$整除，因而也能被$e_n = x_1 \cdots x_n$整除。
3. 由总次数进行归纳法证明。
:::

::: exercise exr:splf-degree-divides {level=3}
证明：次数为$n$的多项式的分裂域的度整除$n!$，而不只是不超过$n!$。（提示：对$n$归纳，对所有域同时进行。若$f$不可约，就添上一个根。若$f = gh$且$\deg g = k$，则利用$k!\,(n - k)!$整除$n!$。）
:::

::: exercise exr:splf-sylvester {level=3}
设$f$和$g$为首一多项式，次数分别为$m$和$n$，根分别为$\alpha_1, \dots, \alpha_m$和$\beta_1, \dots, \beta_n$。把$\alpha_i$和$\beta_j$看作变量，使$f$和$g$的系数是它们的初等对称多项式的$\pm$倍。

1. 证明当$\alpha_i = \beta_j$成立时，$\det S(f, g) = 0$成立，其中存在$i$和$j$。（提示：若$f$与$g$有公共因子$x - \gamma$，则$(g/(x - \gamma))f - (f/(x - \gamma))g = 0$给出$S$各行之间的线性相关性。）
2. 推导出$\det S(f, g)$能被$\prod_{i, j}(\alpha_i - \beta_j)$整除。
3. 证明两者在$\alpha_i$和$\beta_j$中的总次数都是$mn$，且当每个$\alpha_i = 0$时，两者都等于$(-1)^{mn}(\beta_1 \cdots \beta_n)^m$。由此得出$\operatorname{Res}(f, g) = \det S(f, g)$。
:::

::: exercise exr:splf-lagrange {level=4 source=lagrange1771}
拉格朗日研究了根的表达式：根重新排列时，这些表达式只取少数几个值。设$\alpha_1, \alpha_2, \alpha_3$是$x^3 + px + q$的根，于是有$e_1 = 0$、$e_2 = p$和$e_3 = -q$。令
$$ t = \alpha_1 + \omega\alpha_2 + \omega^2\alpha_3, \qquad t' = \alpha_1 + \omega^2\alpha_2 + \omega\alpha_3 . $$

1. 证明六个根的排列将$t^3$映射到$t^3$或映射到$t'^3$。
2. 证明 $tt' = e_1^2 - 3e_2 = -3p$ 和 $t^3 + t'^3 = 2e_1^3 - 9e_1e_2 + 27e_3 = -27q$。
3. 推得$t^3$和$t'^3$是$z^2 + 27qz - 27p^3$的根，并且$\alpha_1 = (t + t')/3$。这是通过对称函数得出的卡尔丹公式。
:::

::: exercise exr:splf-newton-arithmetica {level=4 source=newton1707}
牛顿在他的《普遍算术》中把@prop:splf-newton-identities当作根的幂和的法则提出，但没有给出证明。

1. 设 $m \geq n$。用 $x_i^{m-n}$ 乘 $x_i^n - e_1x_i^{n-1} + \dots + (-1)^ne_n = 0$，再对 $i$ 求和。证明所得即 $p_m$ 的恒等式。
2. 设 $m < n$，设 $P$ 是 $p_m$ 的恒等式左边，它是 $n$ 个变量的 $m$ 次对称多项式。证明当 $x_{m+1} = \dots = x_n = 0$ 时，$P$ 变成 $m$ 个变量的恒等式左边，从而由第 1 部分得 0。
3. 证明：次数为$m < n$的对称多项式在$x_{m+1} = \dots = x_n = 0$时取值为零。这就完成了不用导数的恒等式证明。
4. 用该法则求出$x^3 - 6x^2 + 11x - 6$的根的$p_5$和$p_6$，并用根$1, 2, 3$验证。
:::
