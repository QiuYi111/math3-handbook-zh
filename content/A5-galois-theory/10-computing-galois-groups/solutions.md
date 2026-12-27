---
title: 答案与解法
---

## 自测

::: answer chk:cgal-discriminant
1. 这里 $p = -4$ 和 $q = 1$，所以 $\Delta = -4(-4)^3 - 27 = 256 - 27 = 229$。它是正数，所以三次方程有三个实根。
2. 由根得出 $\delta = i - (-i) = 2i$ 和 $\Delta = \delta^2 = -4$。由公式得 $b^2 - 4ac = 0 - 4 = -4$。
3. 这里$n = 4$，所以符号是$(-1)^6 = 1$，且$a = 1$。根之积是$d = -2$，所以$\prod f'(\alpha_i) = 4^4(-2)^3 = -2048$。这是负数，所以它在$\mathbb{Q}$中不是平方数，由@thm:cgal-discriminant-square可知$\operatorname{Gal}(f)$不在$A_4$中。
:::

::: answer chk:cgal-cubics
1. 可能的有理根只有$\pm 1$，而$f(1) = -3$，$f(-1) = 1$。所以这个三次多项式不可约。它的判别式是$-4(-3)^3 - 27 = 81 = 9^2$，所以由@thm:cgal-cubic可知群是$A_3$。
2. 三次多项式在$K = \mathbb{Q}(\sqrt{-3})$上不可约：若存在一个$K$中的根，则该根对$\mathbb{Q}$的次数至多为2，但$\sqrt[3]{2}$的次数为3。其判别式$-108 = (6\sqrt{-3})^2$在$K$中是平方数。因此，该多项式在$K$上的 Galois 群是$A_3$。
3. 不对。要使群$A_3$成立，$\Delta$必须是$\mathbb{Q}$中的平方数，而有理数的平方不可能是负数。
:::

::: answer chk:cgal-quartics
1. 这里$a = c = 0$、$b = 4$和$d = 2$，所以由@thm:cgal-quartic得$R = x^3 - 4x^2 - 8x + 32 = (x - 4)(x^2 - 8)$和$\Delta = \Delta(R) = (4 - 2\sqrt2)^2(4 + 2\sqrt2)^2(4\sqrt2)^2 = 64 \cdot 32 = 2048$。四次多项式在素数2处满足艾森斯坦判别法，不可约。三次多项式$R$有一个有理根$t = 4$。于是$t^2 - 4d = 8$和$8 \cdot 2048 = 128^2$，并且$a^2 - 4(b - t) = 0$。两者都满足，所以由@prop:cgal-c4-d4得$G = C_4$。
2. 根是$\pm\beta, \pm\gamma$，且$\beta^2 + \gamma^2 = -b$。把$\beta$与$-\beta$配对，得到$\theta = -\beta^2 - \gamma^2 = b$，它是$R$在$K$中的一个根。所以$R$在$K$中有一个根，由@thm:cgal-quartic可知$G$包含在$V_4$或$D_4$的一个共轭中。
3. 五个传递子群是$S_4$、$A_4$、$D_4$、$C_4$和$V_4$，至共轭为止。一个4循环是奇置换，因此$D_4$和$C_4$不在$A_4$中。位于$A_4$中的那些是$A_4$和$V_4$。
:::

::: answer chk:cgal-reduction
1. 模11时，$x^3 - 2 = (x + 4)(x^2 - 4x + 5)$，其中二次因式不可约。模式是$1\,2$，弗罗贝尼乌斯置换是一个对换。模13时，三次多项式不可约，因为2模13不是立方数。模式是$3$，弗罗贝尼乌斯置换是一个3循环。两者都属于$S_3$，即$x^3 - 2$的群。
2. 素数$p \geq 5$不整除$\Delta$。由@thm:cgal-dedekind可知，模式是$V_4$中某个元素的循环类型，所以它是$1\,1\,1\,1$或$2\,2$。两者都不是模式$4$，所以$f$模$p$可约。
3. 该群$C_4$包含单位元、两个4循环和一个两两对换的乘积。因此，这些模式是$1\,1\,1\,1$、$4$和$2\,2$。模式$1\,1\,2$和$1\,3$永远不会出现。
:::

::: answer chk:cgal-chebotarev
1. $x^4 + 1$的群是$V_4$，所以由@cor:cgal-frobenius-density可知密度是$1/4$。四次多项式模奇素数$p$完全分裂，当且仅当$\mathbb{F}_p$含有$x^4 + 1$的一个根，即本原8次单位根。这发生在$8 \mid p - 1$时，所以这些素数就是满足$p \equiv 1 \pmod 8$的素数。
2. 群$A_3$含有单位元和两个3循环。所以模式$1\,1\,1$的密度为$1/3$，模式$3$的密度为$2/3$，模式$1\,2$永远不会出现。
3. 由@thm:cgal-dedekind可知，$G$包含一个3循环和一个4循环。因此$12$整除$\lvert G\rvert$，且$G$包含一个奇排列。$S_4$中唯一满足条件的子群是$S_4$。
:::

::: answer chk:cgal-resolvents
1. 一个置换固定$x_1 + x_2$，当且仅当它把$\{1, 2\}$映射到自身。所以稳定子是$\langle (12), (34) \rangle$，阶为4，$R_F$的次数是$24/4 = 6$。它的根是六个和$\alpha_i + \alpha_j$。
2. 不。由@prop:cgal-resolvent-root可知，如果有有理根，那么$G$会落在$\langle (12), (34) \rangle$的一个共轭中。这个群把一对指标保持在一起，所以不是传递群。但不可约四次多项式的群是传递群。
3. 4循环$k \mapsto 2k$属于$F_{20}$，且是奇置换。所以$F_{20} \not\subseteq A_5$，且$F_{20} \cap A_5$在$F_{20}$中的指数为2，因此阶为10。它包含五个平移和五个映射$k \mapsto -k + b$。这些映射各固定一个点并交换两对点，所以是偶置换。这十个映射是正五边形的对称变换，构成群$D_5$。
:::

::: answer chk:cgal-inverse
1. 这里 $A = C_5$，所以 $r = 1$ 和 $n_1 = 5$。最小的素数 $p \equiv 1 \pmod 5$ 是 $p = 11$。证明使用了 $\mathbb{Q}(\zeta_{11})$，其中群为 $(\mathbb{Z}/11)^\times \cong C_{10}$，并把 $E$ 取作其阶为 2 的子群的不变域。该域为 $\mathbb{Q}(\zeta_{11} + \zeta_{11}^{-1})$，次数为 5。
2. 若 $p_1 = p_2 = p$，则该群会是 $(\mathbb{Z}/p)^\times$ 或 $(\mathbb{Z}/p^2)^\times$，对奇素数 $p$ 而言这是循环群。循环群的商群仍是循环群，所以 $C_2 \times C_2$ 不是商群。该证明需要两个群的乘积，而不同的素数通过 @prop:rcrt-units-product 给出了这个乘积。
3. 是的。它来自位于 $t = (0, 0, 0, 1)$ 处的一般四次方程 $x^4 - t_1x^3 + t_2x^2 - t_3x + t_4$，其群为 $V_4$。这并不矛盾。希尔伯特定理说的是：在许多特殊化下群保持为 $S_4$，但并非对所有特殊化都成立。
:::

## 练习题

::: solution exr:cgal-x3-9x-9
它在 3 处由艾森斯坦判别法可知不可约。这里 $p = -9$ 且 $q = 9$，所以 $\Delta = -4(-729) - 27 \cdot 81 = 2916 - 2187 = 729 = 27^2$。于是由 @thm:cgal-cubic 得该群为 $A_3$。因为 $\Delta > 0$，三个根都是实数。
:::

::: solution exr:cgal-x3-3x-3
这里 $p = -3$ 且 $q = 3$，所以 $\Delta = 108 - 243 = -135 = -15 \cdot 3^2$。该三次多项式在 3 处由艾森斯坦判别法可知不可约。判别式不是完全平方数，所以在 $\mathbb{Q}$ 上的群为 $S_3$。因为 $\Delta < 0$，有一个实根。

在 $K = \mathbb{Q}(\sqrt{-15})$ 上，三次多项式仍不可约，因为若它在 $K$ 中有根，该根在 $\mathbb{Q}$ 上的次数至多为 2。现在 $\Delta = (3\sqrt{-15})^2$ 在 $K$ 中是平方数，所以在 $K$ 上的群为 $A_3$。
:::

::: solution exr:cgal-x3-2-patterns
模 17 时，三次多项式等于 $(x - 8)(x^2 + 8x - 4)$，因为 $8^3 = 512 = 30 \cdot 17 + 2$ 且二次因子没有根。模式是 $1\,2$，即一个对换。模 19 时，三次多项式不可约，因为 2 不是模 19 的立方，所以模式是 $3$，即一个 3 循环。模 43 时，它有三个根 $-9$、$-11$ 和 $20$，所以模式是 $1\,1\,1$，即恒等置换。三种循环类型均在 $S_3$ 中出现。
:::

::: solution exr:cgal-x4-plus-3
这里 $a = b = c = 0$ 且 $d = 3$。公式给出 $R = x^3 - 12x = x(x^2 - 12)$，其中只有一个有理根 $t = 0$。判别式为 $256 \cdot 27 = 6912 = 2^8 \cdot 3^3$，它不是完全平方数。该四次多项式在 3 处由艾森斯坦判别法可知不可约。

所以我们处于@alg:cgal-quartic的第6步。这里$a^2 - 4(b - t) = 0$是正确的，但$t^2 - 4d = -12$不是平方数，$-12 \cdot 6912 < 0$也不是平方数。因此$G = D_4$。
:::

::: solution exr:cgal-x4-5x-5
它在 5 处由艾森斯坦判别法可知不可约。这里 $a = b = 0$，$c = d = 5$，所以 $R = x^3 - 20x - 25 = (x - 5)(x^2 + 5x + 5)$。二次因子的判别式为 5，所以 $t = 5$ 是唯一的有理根。判别式 $5^3 \cdot 11^2$ 不是完全平方数。

于是 $t^2 - 4d = 5$ 且 $a^2 - 4(b - t) = 20$。这里 $5\Delta = (5^2 \cdot 11)^2$ 且 $20\Delta = (2 \cdot 5^2 \cdot 11)^2$。两者都满足条件，所以由 @prop:cgal-c4-d4 得 $G = C_4$。
:::

::: solution exr:cgal-cyclic-cubic-7
设 $\zeta = e^{2\pi i/7}$，所以 $c_k = \zeta^k + \zeta^{-k}$。则 $c_1 + c_2 + c_3 = \zeta + \dots + \zeta^6 = -1$。又 $c_1c_2 = c_1 + c_3$，$c_1c_3 = c_2 + c_3$ 且 $c_2c_3 = c_1 + c_2$，所以 $c_1c_2 + c_1c_3 + c_2c_3 = 2(c_1 + c_2 + c_3) = -2$。并且 $c_1c_2c_3 = (c_1 + c_3)c_3 = c_2 + c_3 + (c_1 + 2) = 1$，用到了 $c_3^2 = c_6 + 2 = c_1 + 2$。因此 $c_k$ 是 $x^3 + x^2 - 2x - 1$ 的根。

接下来，$c_1^2 - 2 = \zeta^2 + \zeta^{-2} = c_2$，同样地 $c_2^2 - 2 = \zeta^4 + \zeta^{-4} = c_3$。所以 $\mathbb{Q}(c_1)$ 包含全部三个根，是分裂域。该三次多项式没有有理根，因为 $f(1) = -1$ 且 $f(-1) = 1$，所以它不可约，该域的次数为 3。于是群的阶为 3，即 $A_3$。这与 @thm:cgal-cubic 一致，因为 $\Delta = 49 = 7^2$ 是平方数。
:::

::: solution exr:cgal-c3-c3
$f_1f_2$ 的判别式是 $\Delta(f_1)\Delta(f_2)\operatorname{Res}(f_1, f_2)^2 = 49 \cdot 81$，因为其 $\delta$ 是 $f_1$ 的根差的乘积、 $f_2$ 的根差的乘积，以及$\alpha_i - \beta_j$ 的乘积。所以 13 不整除它，$f_1f_2$ 的根互不相同。$f_1f_2$ 模 13 的模式是 $1\,1\,1\,3$。由 @thm:cgal-dedekind，$f_1f_2$ 的群包含一个元素 $\sigma$，它固定 $f_1$ 的三个根，并把 $f_2$ 的根按 3 循环移动。

若 $L_1 = L_2$，则 $\sigma$ 固定 $L_1$，从而固定 $L_2$ 及 $f_2$ 的根。这是错的，所以 $L_1 \neq L_2$。于是 $L_1 \cap L_2$ 是 $L_1$ 的真子域，而 $[L_1 : \mathbb{Q}] = 3$ 是素数，所以 $L_1 \cap L_2 = \mathbb{Q}$。$f_1f_2$ 的分裂域是 $L_1L_2$。它的群通过限制映射映入 $\operatorname{Gal}(L_1/\mathbb{Q}) \times \operatorname{Gal}(L_2/\mathbb{Q}) \cong C_3 \times C_3$，且该映射是单射。阶 $[L_1L_2 : \mathbb{Q}]$ 整除 9，因为限制映射是单射；又大于 3，因为 $L_1L_2 \neq L_2$。所以它等于 9。于是该群为 $C_3 \times C_3$。
:::

::: solution exr:cgal-a4-patterns
判别式为 $576^2 = 2^{12} \cdot 3^4$，所以每个素数 $p \geq 5$ 在 @thm:cgal-dedekind 中都允许出现。该群为 $A_4$，其元素是恒等元、八个 3 循环和三个两个对换的乘积。其中没有 4 循环，所以模式永远不会是 $4$，且 $f$ 模 $p$ 可约。模式为 $1\,1\,1\,1$、$1\,3$ 和 $2\,2$，由 @cor:cgal-frobenius-density 可知它们的密度分别为 $1/12$、$2/3$ 和 $1/4$。
:::

::: solution exr:cgal-guess-from-shares
该测试在前 2000 个素数中统计模式 $1\,1\,1\,1$、$1\,1\,2$、$2\,2$、$1\,3$ 和 $4$，不计整除 $\Delta$ 的素数。

| $f$ | 计数 | 使用的素数 | 最接近的群 |
| --- | --- | --- | --- |
| $x^4 - x - 1$ | 69, 517, 247, 673, 493 | 1999 | $S_4$ |
| $x^4 + 8x + 12$ | 167, 0, 497, 1334, 0 | 1998 | $A_4$ |
| $x^4 + 1$ | 486, 0, 1513, 0, 0 | 1999 | $V_4$ |
| $x^4 - 4x^2 + 2$ | 500, 0, 494, 0, 1005 | 1999 | $C_4$ |
| $x^4 - 2$ | 236, 508, 755, 0, 500 | 1999 | $D_4$ |

按总数 24 缩放后，各循环类型的份额如下。$S_4$ 给出 1、6、3、8、6，$A_4$ 给出 2、0、6、16、0。$D_4$ 给出 3、6、9、0、6，$C_4$ 给出 6、0、6、0、12，$V_4$ 给出 6、0、18、0、0。对于 $x^4 - 2$，统计得到的份额为 0.118、0.254、0.378、0 和 0.250，接近 $D_4$ 的份额 0.125、0.25、0.375、0 和 0.25。每一行中，最接近的群就是 `Group` 返回的那个。仅凭这些零就排除了大多数群。对于 $x^4 + 8x + 12$，位于 $1\,1\,2$ 和 $4$ 的零只留下 $A_4$ 和 $V_4$，而大量 3 循环排除了 $V_4$。
:::

::: solution exr:cgal-lean-cubic-disc
定义 `Cubic.discr` 是 @prop:cgal-cubic-formula 在四个域中的公式。展开它后只剩下算术运算，而 `norm_num` 能完成这些运算。

```lean
example : (⟨1, 0, -3, 1⟩ : Cubic ℚ).discr = 81 := by
  norm_num [Cubic.discr]
```

Mathlib 还证明了 `Cubic.discr` 等于根差平方的乘积，见 `Cubic.discr_eq_prod_three_roots`。这就是与 @def:cgal-discriminant 的联系。
:::

::: solution exr:cgal-biquadratic
这里 $a = c = 0$，所以公式给出 $R = x^3 - bx^2 - 4dx + 4bd = (x - b)(x^2 - 4d)$。由 @prop:cgal-cubic-formula 及 $f'(\alpha) = 4\alpha^3 + 2b\alpha$ 可知，各 $f'(\alpha_i)$ 的乘积等于 $16d$ 乘以 $\prod(2\alpha_i^2 + b)$。数 $2\alpha^2 + b$ 是 $\pm\sqrt{b^2 - 4d}$，各出现两次，所以该乘积为 $(b^2 - 4d)^2$，从而 $\Delta = 16d(b^2 - 4d)^2$。

若 $d$ 是平方数，则 $R$ 在 $\mathbb{Q}$ 中有三个根，所以 $G = V_4$。否则 $R$ 只有一个根 $t = b$，且 $t^2 - 4d = b^2 - 4d$$a^2 - 4(b - t) = 0$。现在 $b^2 - 4d$ 不是平方数，因为否则 $f$ 在 $x^2$ 中会分解成两个二次式的乘积；它也不是 0，因为 $f$ 的根互不相同。所以它恰在 $(b^2 - 4d)\Delta = 16d(b^2 - 4d)^3$ 是平方数时满足条件，也就是 $d(b^2 - 4d)$ 是平方数时。此时 $G = C_4$，否则 $G = D_4$，由 @prop:cgal-c4-d4 得出。
:::

::: solution exr:cgal-trinomial
对于根 $\alpha$，有 $\alpha f'(\alpha) = n\alpha^n + a\alpha = n(-a\alpha - b) + a\alpha = -(n - 1)a\alpha - nb$。先假设 $ab \neq 0$，并取 $c = (n - 1)a$。则
$$ \prod_i \alpha_if'(\alpha_i) = \prod_i(-c\alpha_i - nb) = c^n\prod_i\Big(-\frac{nb}{c} - \alpha_i\Big) = c^nf\Big(-\frac{nb}{c}\Big) . $$
乘开后得 $c^nf(-nb/c) = (-1)^nn^nb^n - nbac^{n-1} + bc^n = (-1)^nn^nb^n - b(n - 1)^{n-1}a^n$。又有 $\prod\alpha_i = (-1)^nb$。相除得
$$ \prod_i f'(\alpha_i) = n^nb^{n-1} + (-1)^{n-1}(n - 1)^{n-1}a^n , $$
结合 @prop:cgal-cubic-formula 即得该公式。两边都是关于 $a$ 和 $b$ 的多项式，只要 $ab \neq 0$ 就相等，所以处处相等。

对 $n = 2$，公式给出 $-(4b - a^2) = a^2 - 4b$。对 $n = 3$，公式给出 $-(27b^2 + 4a^3)$，即在公式 $-4p^3 - 27q^2$ 中取 $p = a$、$q = b$。
:::

::: solution exr:cgal-sn-every-n
1. 首项系数是 $-15 + 10 + 6 = 1$。模 2 时 $-15 \equiv 1$ 且 $10 \equiv 6 \equiv 0$，所以 $f \equiv f_2$。同理 $f \equiv f_3 \pmod 3$ 且 $f \equiv f_5 \pmod 5$。在每个 $\mathbb{F}_p$ 上，对每个次数都存在不可约多项式（由 @thm:ffld-factor-xq），所以 $f_2, f_3, f_5$ 存在。对于 $f_5$，把 $n - 2$ 写成一个奇数或写成 $1 + (n - 3)$，并选取互不相同的因式。
2. 每个 $f_2, f_3, f_5$ 模其素数都有互不相同的不可约因式，所以它在该素数模下的根互不相同，且对 $p = 2, 3, 5$ 有 $p \nmid \Delta(f)$。模 2 时模式是 $n$，所以 $f$ 不可约，且 $G$ 含有一个 $n$ 循环。所以 $G$ 是传递的。模 3 时模式是 $1\,(n - 1)$，它给出一个 $(n - 1)$ 循环。模 5 时模式是 $2$ 加若干奇数部分，它给出 $\sigma$，其中有一个 2 循环和若干奇循环。若 $m$ 是各奇数部分的最小公倍数，则 $\sigma^m$ 是一个对换。
3. $(n - 1)$ 循环固定一个点 $i$，并让其余点循环移动。所以 $i$ 的稳定子对其余点是传递的；结合 $G$ 的传递性，就使 $G$ 在互不相同的点的有序对上是传递的。用把 $j, k$ 送到任意 $j', k'$ 的元素共轭对换 $(jk)$，便得到 $(j'k')$。所以 $G$ 包含所有对换，由 @prop:alt-transpositions-generate 得 $G = S_n$。
:::

::: solution exr:cgal-q8
1. 设$N$是从$K$到$\mathbb{Q}(\sqrt 3)$的范数，即一个元素与其在$s$下的像的乘积。则$N(u) = (2 + \sqrt 2)(2 - \sqrt 2)(3 + \sqrt 3)^2 = 2(3 + \sqrt 3)^2$。若$u = w^2$且$w \in K$，则$N(u) = N(w)^2$是$\mathbb{Q}(\sqrt 3)$中的平方。那么$2$将会是$\mathbb{Q}(\sqrt 3)$中的平方，而这是不成立的。所以$x^2 - u$在$K$上不可约，且$[L : \mathbb{Q}] = 8$。
2. 让$t$改变$\sqrt 3$的符号。那么$u\,s(u) = 2(3 + \sqrt 3)^2$，$u\,t(u) = 6(2 + \sqrt 2)^2$和$u\,st(u) = 12$。所以
$$ s(u) = \Big(\frac{\sqrt 2(3 + \sqrt 3)}{a}\Big)^2, \quad t(u) = \Big(\frac{\sqrt 6(2 + \sqrt 2)}{a}\Big)^2, \quad st(u) = \Big(\frac{2\sqrt 3}{a}\Big)^2 . $$
$a$在$\mathbb{Q}$上的最小多项式的根为$\pm\sqrt{u}$，以及$\pm$$u$的共轭的平方根。这些根都在$L$中，且$L = \mathbb{Q}(a)$，因为由次数可知$K \subseteq \mathbb{Q}(a)$。所以$L$是分裂域，$L/\mathbb{Q}$是伽罗瓦扩张。
3. $\rho$是在$K$上限制为$s$的元素，它将$a$映到$s(u)$的一个平方根，因此$\rho(a) = \varepsilon\sqrt 2(3 + \sqrt 3)/a$，其中$\varepsilon = \pm 1$。于是
$$ \rho^2(a) = \frac{\varepsilon\rho(\sqrt 2)(3 + \sqrt 3)}{\rho(a)} = \frac{-\varepsilon\sqrt 2(3 + \sqrt 3)\,a}{\varepsilon\sqrt 2(3 + \sqrt 3)} = -a . $$
相同的计算在$t$和$st$上成立，因为$t$和$st$会改变$\sqrt 6$和$\sqrt 3$在公式中的符号。因此，移动$K$的六个元素都具有平方$z\colon a \mapsto -a$，这固定了$K$。该群的阶为8，其唯一的二阶元素是$z$。它不是循环群，因为它有六个四阶元素，没有八阶元素。阶为8且只有一个二阶元素的群是$C_8$和$Q_8$，所以该群是$Q_8$。
:::

::: solution exr:cgal-stickelberger
由于$p \nmid \Delta(f)$，约化$\bar f$在$\mathbb{F}_p$上的分裂域$\bar L$中有互异根。群$\operatorname{Gal}(\bar L/\mathbb{F}_p)$由$x \mapsto x^p$（@thm:ffld-galois-cyclic）生成。这个映射将每个次数为$k$的不可约因式的根轮换成一个$k$-循环，因此它的符号是$(-1)^{n-r}$。@thm:cgal-discriminant-square的证明表明，一个元素固定$\bar\delta$当且仅当它是偶置换，因为$\bar\delta \neq -\bar\delta$。所以$\Delta(f) \bmod p = \bar\delta^2$是$\mathbb{F}_p$中的平方当且仅当$\bar\delta \in \mathbb{F}_p$，也就是当且仅当$n - r$是偶数。

对于$x^3 - 2$，有$\Delta = -108$。模 5，$-108 \equiv 2$不是平方，且$x^3 - 2 = (x + 2)(x^2 - 2x - 1)$有$r = 2$，所以$n - r = 1$是奇数。模 7，$-108 \equiv 4 = 2^2$，且$x^3 - 2$不可约，所以$r = 1$，因此$n - r = 2$是偶数。
:::

::: solution exr:cgal-frobenius-divisions
1. 若$\tau = g\sigma g^{-1}$，则$\langle\tau\rangle = g\langle\sigma\rangle g^{-1}$，因此共轭元素属于同一个划分。所以一个划分是若干共轭类的并。若$\langle\sigma\rangle = g\langle\tau\rangle g^{-1}$，则$\sigma = g\tau^kg^{-1}$，其中$k$与$\tau$的阶互素。$\tau$的每个循环长度$\ell$都整除这个阶，所以$\tau^k$以长度为$\ell$的循环移动相同的点。因此$\tau^k$和$\sigma$具有$\tau$的循环类型。
2. 在$S_n$中，具有相同循环类型的两个置换是共轭的（@thm:alt-conjugacy）。由第1部分可知，$\sigma$的循环类型为$\tau$，因此$\sigma$与$\tau$是共轭的。
3. 这个群$C_5 = \langle\sigma\rangle$是阿贝尔群，因此有五个共轭类，每类对应一个元素。它的划分是$\{1\}$和$\{\sigma, \sigma^2, \sigma^3, \sigma^4\}$，因为四个元素生成同一个子群。弗罗贝尼乌斯定理给出了密度$1/5$和$4/5$，从而得到模式$1^5$和$5$的占比。切博塔廖夫定理给出每个$\sigma^k$的密度$1/5$，因此可以区分第二划分中的四个共轭类。
:::

::: solution exr:cgal-hilbert-x5-x-t
1. 模 2 时，$x^5 - x - 1 = (x^2 + x + 1)(x^3 + x^2 + 1)$，两个因子都不可约，因为它们都没有根在$\mathbb{F}_2$中。模 3 时它不可约。2 和 3 都不整除$2869$。所以$f_1$在$\mathbb{Q}$上不可约，由@thm:cgal-dedekind知$G$含有一个 5-循环和一个类型为$2\,3$的元素$\sigma$。于是$\sigma^3$是一个对换。一个 5-循环和一个对换生成$S_5$，如@ex:cgal-quintic-s5所示。所以$G = S_5$。
2. $f_0 = x(x^4 - 1)$，且$f_{30}(2) = 32 - 2 - 30 = 0$，所以$f_{30} = (x - 2)(x^4 + 2x^3 + 4x^2 + 8x + 15)$。两者都可约，所以它们的群不是传递的，也不是$S_5$。
:::
