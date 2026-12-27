---
title: 练习
---

::: exercise exr:fcls-minus-7 {level=1}
证明$\mathbb{Q}(\sqrt{-7})$的类数为$1$。
:::

::: exercise exr:fcls-minus-6 {level=1}
证明$\mathbb{Q}(\sqrt{-6})$的类数为$2$。给出证明的两部分。
:::

::: exercise exr:fcls-minus-two {level=1}
由@thm:fcls-cubes推出：$(\pm5, 3)$是$x^2 + 2 = y^3$仅有的整数解。把此证明与@prop:dio-mordell-minus-two的证明作比较。
:::

::: exercise exr:fcls-minus-163 {level=1}
证明：对$K = \mathbb{Q}(\sqrt{-163})$，$M_K < 9$，并且$h_K = 1$。
:::

::: exercise exr:fcls-generators {level=2}
证明 @prop:fcls-generators。
:::

::: exercise exr:fcls-minus-21 {level=2}
证明$\mathbb{Q}(\sqrt{-21})$的类群是$\mathbb{Z}/2 \times \mathbb{Z}/2$。
:::

::: exercise exr:fcls-minus-47 {level=2}
设$K = \mathbb{Q}(\sqrt{-47})$，$\omega = \frac12(1 + \sqrt{-47})$。利用数$\omega$和$4 + \omega$，证明$\operatorname{Cl}(K)$是阶为$5$的循环群。
:::

::: exercise exr:fcls-minus-146 {level=2}
域 $\mathbb{Q}(\sqrt{-146})$ 的类数为 $16$。求方程 $x^2 + 146 = y^3$ 的所有整数解。
:::

::: exercise exr:fcls-cbrt-2 {level=2}
证明$\mathbb{Q}(\sqrt[3]{2})$的类数为$1$。
:::

::: exercise exr:fcls-sqrt-82 {level=2}
设$K = \mathbb{Q}(\sqrt{82})$，$\mathfrak{p}_3 = (3, 1 + \sqrt{82})$。

1. 利用数$1 + \sqrt{82}$和$10 + \sqrt{82}$，证明$[\mathfrak{p}_3]$生成$\operatorname{Cl}(K)$，并且$[\mathfrak{p}_3]^4 = 1$。
2. 利用单位$9 + \sqrt{82}$和@lem:fcls-real-generator，证明$[\mathfrak{p}_3]$的阶是$4$。
3. 为什么关于范数$\pm9$的同余关系不能证明第2部分？
:::

::: exercise exr:fcls-hurwitz {level=3}
用$T$的值代入@eq:fcls-hurwitz-constant证明@lem:fcls-hurwitz。
:::

::: exercise exr:fcls-all-principal {level=3}
证明@cor:fcls-all-principal。把$\operatorname{Cl}(K)$写成循环群的直积，并对每个因子取一个根。
:::

::: exercise exr:fcls-fails-26 {level=3}
设 $d = 26 = 3 \cdot 3^2 - 1$。

1. 计算由@eq:fcls-cubes-solution给出的$x^2 + 26 = y^3$的解。
2. $(1, 3)$是另一个解。定理@thm:fcls-cubes的哪条假设不成立？证明中的哪句话对这个解不成立？
3. 设$d > 1$为无平方因子数，且$d \not\equiv 3 \pmod 4$成立。证明：方程$x^2 + d = y^3$的每一个不是由@eq:fcls-cubes-solution给出的整数解，都对应于$\operatorname{Cl}(\mathbb{Q}(\sqrt{-d}))$中的一个阶为$3$的类。
:::

::: exercise exr:fcls-zeta-11 {level=3}
设 $K = \mathbb{Q}(\zeta)$ 与 $\zeta = \zeta_{11}$。其闵可夫斯基界为 $58.96\ldots$。

1. 证明：范数不超过$58$的素理想是$(1 - \zeta)$以及$23$上方的十个素理想。
2. 证明 $1 + \zeta + \zeta^3$ 的范数为 $23$。
3. 证明 $h_K = 1$。
:::

::: exercise exr:fcls-nagell {level=3 source=nagell1922}
设$m \geq 2$，$D = 2^{m+2} - 1$为无平方因子数，且$K = \mathbb{Q}(\sqrt{-D})$。

1. 证明$\alpha = \frac12(1 + \sqrt{-D})$是$K$中的代数整数，范数为$2^m$，并且对$2$上方的一个素理想$\mathfrak{p}$，有$(\alpha) = \mathfrak{p}^m$。
2. 证明$[\mathfrak{p}]$在$\operatorname{Cl}(K)$中的阶为$m$。
3. 读出$m = 2, 3, 5$所对应数域的类数的下界，并与真正的值$2$、$3$、$5$比较。
:::

::: exercise exr:fcls-cohen-lenstra {level=4 source=cohenlenstra1984}
科恩和伦斯特拉猜想：对奇素数$p$，按$\lvert d_K\rvert$排序的虚二次域中，满足$p \mid h_K$的比例趋于
$$ c_p = 1 - \prod_{k=1}^\infty\Bigl( 1 - \frac{1}{p^k} \Bigr) . $$
这一点的情形都还没有得到证明。

1. 证明 $\frac1p < c_p < \frac{1}{p - 1}$，并计算 $c_3$、$c_5$ 和 $c_7$，结果保留三位小数。
2. 计算$\lvert d_K\rvert < 10^3$和$\lvert d_K\rvert < 10^4$的真实份额，并进行比较。
3. 素数$2$被排除是有原因的。证明：对虚二次域$K$，若至少有两个素数整除$d_K$，则$h_K$是偶数。
:::

::: exercise exr:fcls-compute {level=2 compute=true}
为@alg:fcls-class-group编写程序。计算所有二次域$\mathbb{Q}(\sqrt d)$的类群，其中$d$无平方因子且$\lvert d\rvert \leq 200$。哪些类群不是循环群？用另一种方法检验阶。
:::

::: exercise exr:fcls-lean {level=2 lean=true}
在Lean中证明$\mathbb{Z}[\sqrt{-5}]$的理想$(2, 1 + \sqrt{-5})$不是主理想。在Mathlib中，环是`ℤ√(-5)`，元素是整数对，而`Zsqrtd.norm_mul`说明范数是乘性的。

```lean
import Mathlib.NumberTheory.Zsqrtd.Basic
import Mathlib.RingTheory.PrincipalIdealDomain

example : ¬ (Ideal.span {(2 : ℤ√(-5)), ⟨1, 1⟩}).IsPrincipal := by
  sorry
```
:::
