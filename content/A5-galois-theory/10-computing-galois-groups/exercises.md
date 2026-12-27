---
title: 练习
---

::: exercise exr:cgal-x3-9x-9 {level=1}
证明 $x^3 - 9x + 9$在 $\mathbb{Q}$上不可约，计算其判别式，并求其伽罗瓦群。它有多少个实根？
:::

::: exercise exr:cgal-x3-3x-3 {level=1}
计算$x^3 - 3x + 3$的判别式。求其在$\mathbb{Q}$和$\mathbb{Q}(\sqrt{-15})$上的伽罗瓦群。
:::

::: exercise exr:cgal-x3-2-patterns {level=1}
将 $x^3 - 2$ 模 17、19 和 43 分解因式。在每种情况下，指出弗罗贝尼乌斯排列的循环类型，并验证它属于 $S_3$。
:::

::: exercise exr:cgal-x4-plus-3 {level=1}
求$x^4 + 3$的预解三次方程和判别式。用@alg:cgal-quartic求它的伽罗瓦群。
:::

::: exercise exr:cgal-x4-5x-5 {level=2}
证明$x^4 + 5x + 5$在$\mathbb{Q}$上不可约，且其伽罗瓦群为$C_4$。（其判别式为$5^3 \cdot 11^2$。）
:::

::: exercise exr:cgal-cyclic-cubic-7 {level=2}
设$c_k = 2\cos(2\pi k/7)$。证明$c_1, c_2, c_3$是$x^3 + x^2 - 2x - 1$的根，并且满足$c_1^2 - 2 = c_2$。推出：不用判别式也能得到这个三次多项式的群是$A_3$；并与@ex:cgal-cubic-discriminants中的$\Delta = 49$比较。
:::

::: exercise exr:cgal-c3-c3 {level=2}
设$f_1 = x^3 + x^2 - 2x - 1$，$f_2 = x^3 - 3x + 1$，它们的分裂域分别为$L_1$和$L_2$。它们的结式为$-1$。利用模 13 的分解$f_1 \equiv (x + 3)(x + 5)(x + 6)$且$f_2$不可约，证明$L_1 \neq L_2$。推出$f_1f_2$的群是$C_3 \times C_3$。
:::

::: exercise exr:cgal-a4-patterns {level=2}
为何$x^4 + 8x + 12$对每一个素数$p \geq 5$均可约？哪些模式会出现，以及它们的密度如何？
:::

::: exercise exr:cgal-guess-from-shares {level=2 compute=true}
使用包`examples/A5/galoisgroup`中的`Shares`，统计五种四次多项式@ex:cgal-quartic-groups在前2000个素数上的模式。对每种情况，猜测其循环类型占比最接近的群，并将该猜测与`Group`比较。测试`TestGuessFromShares`执行此操作。
:::

::: exercise exr:cgal-lean-cubic-disc {level=2 lean=true}
Mathlib 把三次多项式$ax^3 + bx^2 + cx + d$定义为一个有四个字段的结构`Cubic`，并用@prop:cgal-cubic-formula的公式定义其判别式`Cubic.discr`。证明$x^3 - 3x + 1$的判别式为 81。

```lean
example : (⟨1, 0, -3, 1⟩ : Cubic ℚ).discr = 81 := by
  sorry
```
:::

::: lean exr:cgal-lean-cubic-disc
:::

::: exercise exr:cgal-biquadratic {level=3}
设$f = x^4 + bx^2 + d \in \mathbb{Q}[x]$不可约。证明$R = (x - b)(x^2 - 4d)$和$\Delta(f) = 16d(b^2 - 4d)^2$。推得当$d$是平方数时，$f$的群为$V_4$；当$d(b^2 - 4d)$是平方数时，为$C_4$；否则为$D_4$。
:::

::: exercise exr:cgal-trinomial {level=3}
证明
$$ \Delta(x^n + ax + b) = (-1)^{n(n-1)/2}\big(n^nb^{n-1} + (-1)^{n-1}(n - 1)^{n-1}a^n\big) . $$
（设$\alpha$是根，证明$\alpha f'(\alpha) = -(n - 1)a\alpha - nb$，再对所有根取积。）验证$n = 2, 3$的情形。
:::

::: exercise exr:cgal-sn-every-n {level=3}
设$n \geq 4$。按如下方式证明存在首一多项式$f \in \mathbb{Z}[x]$，次数为$n$，其群为$S_n$。选取次数为$n$的首一多项式$f_2, f_3, f_5$，使其模 2、3、5 的分解如下。模 2 时，$f_2$不可约。模 3 时，$f_3$是一个一次因子与一个次数为$n - 1$的不可约因子之积。模 5 时，$f_5$是一个不可约二次因子与若干个互异的奇数次不可约因子之积。令$f = -15f_2 + 10f_3 + 6f_5$。

1. 证明$f$是首一多项式且$f \equiv f_p \pmod p$对$p = 2, 3, 5$成立。
2. 证明$G$是传递群，并含有一个$(n - 1)$-循环和一个对换。
3. 证明：$S_n$中含这两个元素的传递子群就是$S_n$。
:::

::: exercise exr:cgal-q8 {level=3}
设 $u = (2 + \sqrt 2)(3 + \sqrt 3)$、$K = \mathbb{Q}(\sqrt 2, \sqrt 3)$ 和 $a = \sqrt u$。

1. 证明$u$不是$K$中的平方，因此$L = K(a)$的次数为 8。
2. 证明$u$关于$\mathbb{Q}$的共轭是$L$中的平方，因此$L/\mathbb{Q}$是伽罗瓦扩张。（计算$u\,s(u)$，其中$s$使$\sqrt 2$变号。）
3. 证明：在使$\sqrt 2$或$\sqrt 3$变号的$\operatorname{Gal}(L/\mathbb{Q})$的元素中，每个的阶都是 4，其平方为$a \mapsto -a$。由此推出该群是$Q_8$。
:::

::: exercise exr:cgal-stickelberger {level=3}
设$f \in \mathbb{Z}[x]$是首一次数为$n$的多项式，$p$是奇素数，满足$p \nmid \Delta(f)$，$r$是$f$模$p$的不可约因子个数。证明：$\Delta(f)$模$p$是平方当且仅当$n - r$是偶数。（@thm:cgal-discriminant-square的证明在$\mathbb{F}_p$上仍然成立，因为$\bar f$可分，且$2 \neq 0$在$\mathbb{F}_p$中不为零。把它用到$\bar f$上。）对$x^3 - 2$，$p = 5, 7$验证。
:::

::: exercise exr:cgal-frobenius-divisions {level=4 source=frobenius1896}
弗罗贝尼乌斯[@frobenius1896]没有把$G$的元素划分成共轭类，而是划分成"分组"。两个元素$\sigma, \tau$属于同一分组，当且仅当$\langle\sigma\rangle$和$\langle\tau\rangle$是共轭子群。他的定理给出了弗罗贝尼乌斯类落在某一给定分组中的素数的密度。

1. 证明一个分组是若干共轭类的并，且同一分组中的元素有相同的循环类型。
2. 证明在$S_n$中，每个分组就是一个共轭类。
3. 对@ex:cgal-sextic-four中的循环五次多项式，其群为$C_5$，求出分组和共轭类。切博塔罗夫定理比弗罗贝尼乌斯定理多说了什么？
:::

::: exercise exr:cgal-hilbert-x5-x-t {level=4 source=hilbert1892}
希尔伯特[@hilbert1892]证明了在$x$和$t$中不可约的多项式，对于许多有理数$t$的值仍保持不可约。取$f_t = x^5 - x - t$。

1. 利用模 2 和模 3 的分解，证明$f_1 = x^5 - x - 1$的群为$S_5$。它的判别式是$2869 = 19 \cdot 151$。
2. 证明$f_0$和$f_{30}$在$\mathbb{Q}$上可约。所以$t$的某些取值会失去这个群。
:::
