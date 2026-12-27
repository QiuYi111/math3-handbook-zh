---
title: 答案与解法
---

## 自测

::: answer chk:idfn-opening
1. $2 - \sqrt{-26} = 3 - (1 + \sqrt{-26})$。因此，两对$3, 1 + \sqrt{-26}$和$3, 2 - \sqrt{-26}$中的每一对都由另一对中的元素的组合得到。
2. 不是。$\mathfrak{q}^2\mathfrak{q}' = \mathfrak{q} \cdot (3) = 3\mathfrak{q}$。若$3\mathfrak{q} = (\gamma)$，则$\gamma \in (3)$且$\mathfrak{q} = (\gamma/3)$，但$\mathfrak{q}$不是主理想。
3. 设 $\delta = 4 + \sqrt{-5}$，因此 $\delta\delta' = 21$。积为 $(21, 3\delta, 7\delta, \delta^2)$。所有生成元都是 $\delta$ 的倍数，且 $7\delta - 2 \cdot 3\delta = \delta$。所以积为 $(4 + \sqrt{-5})$。
:::

::: answer chk:idfn-dedekind
1. 包含$2$的理想整除$(2) = \mathfrak{p}_2^2$。它们是$(1)$、$\mathfrak{p}_2$和$(2)$。包含$1 + \sqrt{-5}$的理想整除$\mathfrak{p}_2\mathfrak{p}_3$。它们是$(1)$、$\mathfrak{p}_2$、$\mathfrak{p}_3$和$(1 + \sqrt{-5})$。
2. 和的指数取较小者，交的指数取较大者。因此，和是$\mathfrak{p}_2$，交是$\mathfrak{p}_2^2\mathfrak{p}_3 = 2\mathfrak{p}_3$。两者都不是主理想。范数$2$和$3$都不是$a^2 + 5b^2$的取值，所以$\mathfrak{p}_2$和$\mathfrak{p}_3$没有生成元。$2\mathfrak{p}_3$若有一个生成元$\gamma$，就会给出$\mathfrak{p}_3$的生成元$\gamma/2$。
3. 第二点是单位。例如$(-1)(-4) = 2^2$。在$\mathbb{Z}$中，每个理想都是主理想，所以第一个障碍不存在，且$a$是平方数或其相反数。
:::

::: answer chk:idfn-norm
1. 由A7的@prop:dede-quadratic-primes可知，$\operatorname{N}\mathfrak{p}_2 = 2$且$\operatorname{N}\mathfrak{p}_3 = 3$。范数是乘性的，所以$\operatorname{N}(\mathfrak{p}_2^3\mathfrak{p}_3) = 8 \cdot 3 = 24$。
2. 除以$(2)$所得的商是$\mathbb{Z}/2 \oplus \mathbb{Z}/2$，所以$d_1 = d_2 = 2$。$(1 + \sqrt{-5})$的范数是$6 = d_1d_2$，其中$d_1 \mid d_2$，所以$d_1^2 \mid 6$且$d_1 = 1$，$d_2 = 6$。
3. 不对。范数整除 $\operatorname{N}(1 + 2i) = 5$。由于 $5 = (1 + 2i)(1 - 2i)$，该理想是 $(1 + 2i)$，范数为 $5$。
:::

::: answer chk:idfn-computing
1. 在$\sqrt{-5}, 1$的坐标系中，理想$(3)$的行是$(3, 0)$和$(0, 3)$。对于$\mathfrak{p}_7$，我们有$7 \mid 3^2 + 5$，因此$\mathfrak{p}_7 = \mathbb{Z}7 + \mathbb{Z}(3 + \sqrt{-5})$的行是$(1, 3)$和$(0, 7)$。
2. $ac^2 = 4$给出$c = 2, a = 1, b = 0$，即理想$(2)$，或是在$4 \mid b^2 + 5$下的$c = 1, a = 4$。对于$b = 0, 1, 2, 3$，$b^2 + 5$的值为$5, 6, 9, 14$，而$4$不能整除其中任何一个。因此$(2)$是唯一的。
3. 元素$\theta, \theta^2, \theta^3 = 2$是$(\theta)$的一组基。在$\theta^2, \theta, 1$的坐标下，矩阵的对角元是$1, 1, 2$，其余位置为零。它处于埃尔米特标准形，其范数为$2$。
:::

::: answer chk:idfn-classes
1. 在阿贝尔群中，类$[\mathfrak{q}]$的阶为$3$，类$[\mathfrak{t}]$的阶为$2$，因此$[\mathfrak{q}\mathfrak{t}]$的阶为$6$。它生成了该群。
2. 是的。范数$3$和$7$都不是$a^2 + 5b^2$的取值，所以这两个素理想都不是主理想。在阶为$2$的群中，两个不等于$1$的元素的乘积是$1$。
3. 这里$t = 0$，$m = 26$且$\operatorname{N}\mathfrak{t} = 2$。只要$104v^2 \leq 8$，循环就继续，所以只出现$v = 0$。于是$s = 2$是$\sqrt 8$的整数部分，候选值为$u = 1$和$u = -1$。它们的范数是$1$而不是$2$，因此没有生成元。
:::

::: answer chk:idfn-elements
1. $(30) = (2)(3)(5) = \mathfrak{p}_2^2\,\mathfrak{p}_3\,\mathfrak{p}_3'\,(\sqrt{-5})^2$。范数为$5$的素理想$(\sqrt{-5})$是主理想，而另外四个不是。所以每个长度都是$2 + 4/2 = 4$。
2. $(2) = \mathfrak{t}^2$不是素理想，所以$2$不是素元。它是不可约的，因为$\mathfrak{t}$不是主理想。
3. 第一个同构于$\mathcal{O}_K \oplus \mathfrak{p}_2\mathfrak{p}_3$，且$\mathfrak{p}_2\mathfrak{p}_3 = (1 + \sqrt{-5})$是主理想。所以它是自由的。第二个形如@eq:idfn-steinitz，其类为$[\mathfrak{p}_2] \neq 1$，所以它不是自由的。
:::

::: answer chk:idfn-ideal-numbers
1. $(2, \sqrt{-6})^2 = (4, 2\sqrt{-6}, -6)$包含$6 - 4 = 2$，且它的所有生成元都是$2$的倍数。所以它就是$(2)$，而$\sqrt 2$是该理想的一个理想数。
2. $(7 + 3\sqrt{-5})/\sqrt 2$的平方是$(49 - 45 + 42\sqrt{-5})/2 = 2 + 21\sqrt{-5}$。这是一个代数整数，所以商为一，且$7 + 3\sqrt{-5} \in \mathfrak{p}_2$。事实上$7 + 3\sqrt{-5} = 4 + 3(1 + \sqrt{-5})$。
3. 差一个单位。如果$\beta\mathcal{O}_L = \beta_1\mathcal{O}_L$，则$\beta_1/\beta$是$\mathcal{O}_L$中的单位，且$\beta$的每个单位倍数也都是$\mathfrak{a}$的理想数。
:::

::: answer chk:idfn-equations
1. 在应用@lem:idfn-power-principal时：类群的阶为$2$，且$2$与指数$3$互素。对于平方，这一步不成立。方程$y^2 + 5 = x^2$有解$(3, 2)$和$(2 + \sqrt{-5}) = \mathfrak{p}_3'^2$，其中$\mathfrak{p}_3'$不是主理想。
2. 对于$d = 7$，数$x$可以是偶数，因为$y^2 \equiv -7 \equiv 1 \pmod 4$有解。对于$y = 1$，数$1 + \sqrt{-7}$和$1 - \sqrt{-7}$在整数环中都能被$2$整除，因为$(1 \pm \sqrt{-7})/2$都是整数。所以这两个理想不互素。
3. $\varepsilon = -3 + \sqrt{-26}$。它的范数是$9 + 26 = 35 = x$，且当$a = -3$时，$a^3 - 78a = -27 + 234 = 207$。
:::

## 练习题

::: solution exr:idfn-norm-three
由于$3 \mid 1^2 + 5$，@prop:idfn-quadratic-ideals表明$\mathbb{Z}3 + \mathbb{Z}(1 + \sqrt{-5})$是范数为$3$的理想。它包含两个生成元，并且包含于$\mathfrak{p}_3$，所以它就是$\mathfrak{p}_3$。

$\mathfrak{p}_3^2$的范数是$9$。设$\alpha = 1 + \sqrt{-5}$。该理想包含$9$、$3\alpha$和$\alpha^2 = -4 + 2\sqrt{-5}$，因此也包含$3\alpha - \alpha^2 = 7 + \sqrt{-5}$。现在$9 \mid 7^2 + 5 = 54$，所以$\mathbb{Z}9 + \mathbb{Z}(7 + \sqrt{-5})$是$\mathfrak{p}_3^2$中范数为$9$的理想，且二者相等。该矩阵的行是$(1, 7)$和$(0, 9)$。理想中的元素$2 - \sqrt{-5} = 9 - (7 + \sqrt{-5})$的范数是$4 + 5 = 9$，因此它是生成元。
:::

::: solution exr:idfn-minus-six
1. $\mathfrak{a}^2 = (4, 2\sqrt{-6}, -6)$包含$6 - 4 = 2$，且所有生成元都是$2$的倍数。所以$\mathfrak{a}^2 = (2)$且$(\operatorname{N}\mathfrak{a})^2 = 4$，从而$\operatorname{N}\mathfrak{a} = 2$。生成元的范数应为$a^2 + 6b^2 = 2$，这是不可能的。
2. $\mathfrak{b}^2 = (9, 3\sqrt{-6}, -6)$包含$9 - 6 = 3$，所以$\mathfrak{b}^2 = (3)$。理想$\mathfrak{a}\mathfrak{b} = (6, 2\sqrt{-6}, 3\sqrt{-6}, -6)$包含$\sqrt{-6}$，它整除四个生成元，所以$\mathfrak{a}\mathfrak{b} = (\sqrt{-6})$。因此$(6) = \mathfrak{a}\mathfrak{a}\mathfrak{b}\mathfrak{b}$。分组$\mathfrak{a}^2 \cdot \mathfrak{b}^2$是$2 \cdot 3$，而分组$\mathfrak{a}\mathfrak{b} \cdot \mathfrak{a}\mathfrak{b}$是$(\sqrt{-6})^2$，直到单位$-1$。
:::

::: solution exr:idfn-prime-norm
设$\operatorname{N}\mathfrak{a}$为一个素数。则$\mathfrak{a} \neq \mathcal{O}_K$，因此$\mathfrak{a}$至少有一个素因子。范数是各个素因子范数的乘积，且每个范数都大于$1$。所以只有一个因子，且$\mathfrak{a}$是素数。

逆命题不成立。在$\mathbb{Z}[i]$中，理想$(3)$是范数为$9$的素理想，这由A7的@prop:dede-quadratic-primes可知，因为$-1$不是模$3$的平方剩余。
:::

::: solution exr:idfn-gauss-four
我们使用 @prop:idfn-quadratic-ideals 与 $\omega = i$。理想由 $ac^2$ 和 $a \mid b^2 + 1$ 给出。对于范数 $4$，$c = 2$ 和 $a = 1$ 得到 $(2)$。对于 $c = 1$ 和 $a = 4$，我们需要 $4 \mid b^2 + 1$，而这永不成立。所以 $(2) = (1 + i)^2$ 是唯一范数为 $4$ 的理想。对于范数 $5$，$c = 1$ 和 $5 \mid b^2 + 1$ 得到 $b = 2$ 和 $b = 3$。这些是理想 $(2 + i)$ 和 $\mathbb{Z}5 + \mathbb{Z}(3 + i) = (2 - i)$，因为 $2 - i = 5 - (3 + i)$ 的范数是 $5$。
:::

::: solution exr:idfn-primes
1. 由@exr:nfld-infinitely-many-primes可知，$\mathfrak{p}$中恰好包含一个素数$p$。理想$\mathfrak{p} \cap \mathbb{Z}$⊆$\mathbb{Z}$，它包含$p\mathbb{Z}$且不包含$1$。由于$p\mathbb{Z}$是极大理想，二者相等。
2. 由同一题目的练习可知$\mathfrak{p}$是极大的，因此$\mathcal{O}_K/\mathfrak{p}$是一个域。它有限性由@cor:nfld-ideal-rank得出。映射$\mathbb{Z} \to \mathcal{O}_K/\mathfrak{p}$的核是$p\mathbb{Z}$，所以该域包含$\mathbb{F}_p$，且有$p^f$个元素，其中$f \geq 1$。由于$p\mathcal{O}_K \subseteq \mathfrak{p}$，该域是$\mathcal{O}_K/p\mathcal{O}_K$的商域。这个群有$p^n$个元素，因为$\mathcal{O}_K \cong \mathbb{Z}^n$。所以$f \leq n$。
3. 一个素理想$\mathfrak{p}$包含$p$当且仅当$\mathfrak{p} \supseteq p\mathcal{O}_K$，且由@prop:idfn-divides可知，这等价于$\mathfrak{p}$整除$p\mathcal{O}_K$。理想$p\mathcal{O}_K$有有限个素因子。它至少有一个，因为$p\mathcal{O}_K \neq \mathcal{O}_K$：商环有$p^n > 1$个元素。
:::

::: solution exr:idfn-norm-inside
设 $m = \operatorname{N}\mathfrak{a}$。加法群 $\mathcal{O}_K/\mathfrak{a}$ 有 $m$ 个元素，因此每个元素的 $m$ 倍是 $0$。对于 $1$ 的陪集，这表示 $m \in \mathfrak{a}$。

范数不必是$\mathfrak{a}$中最小的正整数。理想$(2)$⊆$\mathbb{Z}[i]$，其范数为$4$，且包含$2$。
:::

::: solution exr:idfn-finite
设$m \leq X$为正整数。范数为$\mathfrak{a}$的理想$m$包含$m$，因此$m\mathcal{O}_K \subseteq \mathfrak{a} \subseteq \mathcal{O}_K$。商环$\mathcal{O}_K/m\mathcal{O}_K$是有限的，所以它只有有限多个子群，而$\mathfrak{a}$是其中一个子群的原像。所以范数为$m$的理想只有有限个。满足$m \leq X$的也只有有限个。
:::

::: solution exr:idfn-pid-gcd
1. 由于$g \in (a, b)$，我们有$g = ra + sb$。由于$a, b \in (g)$，$g$整除$a$和$b$。如果$d$整除$a$和$b$，则$d$整除$ra + sb = g$。所以$g$是最大公因数。
2. 范数分别是 $4$ 和 $6$。公因数的范数整除两者，所以它是 $1$ 或 $2$。值 $2$ 不能写成 $a^2 + 5b^2$ 的形式，所以每个公因数都是单位，而 $1$ 是最大公因数。数 $2r + (1 + \sqrt{-5})s$ 构成范数为 $\mathfrak{p}_2$ 的理想 $2$，它不包含 $1$。
:::

::: solution exr:idfn-prime-to-six
取 $\mathfrak{p}_7 = (7, 3 + \sqrt{-5})$，其范为 $7$。由A7、$7$可知，@prop:dede-quadratic-primes是$3^2 \equiv -5 \pmod 7$的素因子。数 $7$不是形如 $a^2 + 5b^2$的形式，因此 $\mathfrak{p}_7$不是主理想。类群的阶为 $2$，所以 $\mathfrak{p}_7 \sim \mathfrak{p}_2$。

要找$\lambda$，注意$3 + \sqrt{-5} = 2 + (1 + \sqrt{-5})$在$\mathfrak{p}_2$和$\mathfrak{p}_7$中，且其范数为$14$。这两个素元不同，所以$(3 + \sqrt{-5}) \subseteq \mathfrak{p}_2\mathfrak{p}_7$，且它们的范数都是$14$。因此$\mathfrak{p}_2\mathfrak{p}_7 = (3 + \sqrt{-5})$。由$\mathfrak{p}_2^2 = (2)$可得$2\mathfrak{p}_7 = \mathfrak{p}_2^2\mathfrak{p}_7 = (3 + \sqrt{-5})\mathfrak{p}_2$。所以$\mathfrak{p}_7 = \lambda\mathfrak{p}_2$与$\lambda = (3 + \sqrt{-5})/2$。其他解是与$-1$的乘积。
:::

::: solution exr:idfn-minus-13
由于 $-13 \equiv 3 \pmod 4$，整数环是 $R = \mathbb{Z}[\sqrt{-13}]$。设 $y^2 + 13 = x^3$，并令 $\delta = y + \sqrt{-13}$ 和 $\delta' = y - \sqrt{-13}$。

整除 $(\delta)$ 和 $(\delta')$ 的素理想 $\mathfrak{p}$ 包含 $x$ 和 $2\sqrt{-13}$。所以素数 $p \in \mathfrak{p}$ 整除 $x$ 和 $52$。若 $p = 2$，则 $y^2 \equiv -13 \equiv 3 \pmod 4$，这不可能。若 $p = 13$，则 $13 \mid y$ 且 $13^2 \mid x^3 - y^2 = 13$，这不成立。所以这两个理想互素，由 @prop:idfn-product-power 得 $(\delta) = \mathfrak{a}^3$。

类群的阶为$2$，与$3$互素，所以由@lem:idfn-power-principal，$\mathfrak{a}$是主理想。$R$的单位是$\pm 1$，它们都是立方。所以有整数 $a, b$ 使 $\delta = (a + b\sqrt{-13})^3$，且
$$ y = a^3 - 39ab^2, \qquad 1 = b(3a^2 - 13b^2) . $$
所以 $b = \pm 1$，且 $3a^2 = 13 \pm 1$ 取相同的符号。若 $b = 1$，则 $3a^2 = 14$ 不可能。若 $b = -1$，由 $3a^2 = 12$ 得 $a = \pm 2$。于是 $x = a^2 + 13b^2 = 17$，$y = a^3 - 39a = \mp 70$。反之，$70^2 + 13 = 4913 = 17^3$。
:::

::: solution exr:idfn-units-modulo
1. 设 $\mathfrak{a} = \prod \mathfrak{p}_i^{k_i}$。由 A7，@prop:dede-crt，从 $\mathcal{O}_K/\mathfrak{a}$ 到环的乘积 $\mathcal{O}_K/\mathfrak{p}_i^{k_i}$ 的映射是满射。它也是单射，因为属于所有 $\mathfrak{p}_i^{k_i}$ 的元素由 @prop:idfn-divides 属于 $\mathfrak{a}$。所以它是环同构，单位的个数相乘。考虑 $\mathcal{O}_K/\mathfrak{p}^k$。若 $x \notin \mathfrak{p}$，则 $x\mathcal{O}_K + \mathfrak{p}^k$ 不被任何素数整除，因为这样的素数会包含 $\mathfrak{p}^k$，从而是 $\mathfrak{p}$。所以 $x\mathcal{O}_K + \mathfrak{p}^k = \mathcal{O}_K$，且 $x$ 模 $\mathfrak{p}^k$ 是单位。若 $x \in \mathfrak{p}$，则 $x$ 模 $\mathfrak{p}^k$ 不是单位。所以单位的个数是 $\operatorname{N}\mathfrak{p}^k$ 减去 $\mathfrak{p}/\mathfrak{p}^k$ 的元素个数，由 @thm:idfn-norm-multiplicative 后者是 $\operatorname{N}\mathfrak{p}^{k-1}$。结果是 $\operatorname{N}\mathfrak{p}^k\bigl(1 - \frac{1}{\operatorname{N}\mathfrak{p}}\bigr)$，对 $i$ 取乘积即得结论。
2. 设这个数为 $\varphi(\mathfrak{a})$。若 $x\mathcal{O}_K$ 与 $\mathfrak{a}$ 互素，则 $x^{\varphi(\mathfrak{a})} \equiv 1 \pmod{\mathfrak{a}}$。$x$ 的陪集是单位，它的阶整除单位群的阶。
3. $(6) = \mathfrak{p}_2^2\,\mathfrak{p}_3\,\mathfrak{p}_3'$的范数是$36$，且$36 \cdot \frac12 \cdot \frac23 \cdot \frac23 = 8$。
:::

::: solution exr:idfn-class-prime-to
设 $c$ 为一个类，设 $\mathfrak{a}$ 是类 $c^{-1}$ 中 $\mathcal{O}_K$ 的一个理想。设 $\mathfrak{p}_1, \dots, \mathfrak{p}_r$ 是整除 $\mathfrak{b}$ 的素理想。由 A7 的第二部分，@prop:dede-crt，存在非零的 $\alpha \in \mathfrak{a}$，使得对每个 $i$ 都有 $v_{\mathfrak{p}_i}(\alpha) = v_{\mathfrak{p}_i}(\mathfrak{a})$。（若 $r = 0$，取任意非零的 $\alpha \in \mathfrak{a}$。）则 $\alpha\mathfrak{a}^{-1}$ 是 $\mathcal{O}_K$ 的理想，因为 $\alpha \in \mathfrak{a}$。它属于类 $c$，在每个 $\mathfrak{p}_i$ 处的指数为 $0$。所以它与 $\mathfrak{b}$ 互素。
:::

::: solution exr:idfn-minus-14
环 $\mathbb{Z}[\sqrt{-14}]$ 是整数环，因为 $-14 \equiv 2 \pmod 4$。范数为 $a^2 + 14b^2$，不超过 $27$ 的取值有 $0, 1, 4, 9, 14, 15, 16, 18, 23, 25$。等式 $5^2 + 14 \cdot 2^2 = 81$ 给出第二个分解。

1. $3$ 的一个因子，若不是单位，也不与 $3$ 相伴，则其范数为 $3$，但该值不是范数的取值。所以 $3$ 是不可约元。若 $5 \pm 2\sqrt{-14}$ 是两个非单位元素的乘积，则它们的范数分别为 $3$ 和 $27$，或 $9$ 和 $9$。值 $3$ 不会出现，而值 $9$ 只在 $\pm 3$ 处出现。但 $3$ 不整除 $5 \pm 2\sqrt{-14}$。所以这两个数都是不可约元。
2. 我们有 $1^2 \equiv -14 \pmod 3$。由 A7，@prop:dede-quadratic-primes，$\mathfrak{p}$ 及其共轭 $\mathfrak{p}'$ 是 $3$ 上的素理想，它们不同，且 $\mathfrak{p}\mathfrak{p}' = (3)$。理想 $(5 + 2\sqrt{-14})$ 的范数为 $3^4$，所以对某个 $i$，它是 $\mathfrak{p}^i\mathfrak{p}'^{4-i}$。它不包含于 $(3) = \mathfrak{p}\mathfrak{p}'$，所以它是 $\mathfrak{p}^4$ 或 $\mathfrak{p}'^4$。现在 $5 + 2\sqrt{-14} = 3 + 2(1 + \sqrt{-14})$ ∈ $\mathfrak{p}$，所以它是 $\mathfrak{p}^4$。$[\mathfrak{p}]$ 的阶整除 $4$。若 $\mathfrak{p}^2$ 是主理想，其生成元的范数为 $9$，于是 $\mathfrak{p}^2 = (3) = \mathfrak{p}\mathfrak{p}'$ 且 $\mathfrak{p} = \mathfrak{p}'$，这不成立。所以阶为 $4$。
:::

::: solution exr:idfn-extension
包含关系$\mathfrak{a} \subseteq \mathfrak{a}\mathcal{O}_L \cap K$由定义得出。设$x \in \mathfrak{a}\mathcal{O}_L \cap K$。对每个$y \in \mathfrak{a}^{-1}$，乘积$xy$属于$K$，且
$$ xy \in \mathfrak{a}^{-1}\mathfrak{a}\mathcal{O}_L = \mathcal{O}_L . $$
所以$xy$是$K$中的代数整数，即$xy \in \mathcal{O}_K$。因此$x\mathfrak{a}^{-1} \subseteq \mathcal{O}_K$。乘以$\mathfrak{a}$得$x\mathcal{O}_K \subseteq \mathfrak{a}$，所以$x \in \mathfrak{a}$。

若$\mathfrak{a}\mathcal{O}_L = \mathfrak{b}\mathcal{O}_L$，则与$K$的交点相等，故$\mathfrak{a} = \mathfrak{b}$。
:::

::: solution exr:idfn-gcd
1. 设 $\mathfrak{g} = (a, b)$，它是一个非零理想，且对某个 $m \geq 1$，$\mathfrak{g}^m$ 是主理想。由 @thm:idfn-ideal-numbers，存在数域 $L \supseteq K$ 和 $g \in \mathcal{O}_L$ 满足 $\mathfrak{g}\mathcal{O}_L = g\mathcal{O}_L$。由于 $a, b \in g\mathcal{O}_L$，$g$ 整除两者。理想 $\mathfrak{g}\mathcal{O}_L$ 是所有满足 $r, s \in \mathcal{O}_L$ 的 $ra + sb$ 的集合，它包含 $g$。
2. $a$与$b$在$\mathcal{O}_L$中的公因数能整除每一个$ra + sb$，因此$g$。
3. 设$\alpha = 1 + \sqrt{-5}$和$\gamma = \alpha/\sqrt 2$，由@ex:idfn-sqrt-2知其为整数。我们将$2$用$\mathfrak{p}_2^2 = (2)$的生成元$4$、$2\alpha$、$\alpha^2$表示。由于$\alpha^2 = -4 + 2\sqrt{-5}$，
$$ 2 = 2\alpha - \alpha^2 - 4 . $$
除以$\sqrt 2$得到$\sqrt 2 = \sqrt 2\,\alpha - \gamma\alpha - 2\sqrt 2$。所以$r = -\sqrt 2$和$s = \sqrt 2 - \gamma$成立。
:::

::: solution exr:idfn-carlitz-converse
1. 设$\mathfrak{p} \in c$和$\mathfrak{r} \in c^{-1}$为素数。理想$\mathfrak{p}^m$、$\mathfrak{r}^m$和$\mathfrak{p}\mathfrak{r}$是主理想的。设$\pi$、$\rho$和$\sigma$为其生成元。乘积$i$个因子$\mathfrak{p}$具有类$c^i$，该类不是$1$对于$0 < i < m$。因此$\pi$不可约，$\rho$亦然。理想$\mathfrak{p}$和$\mathfrak{r}$不是主理想，所以$\sigma$不可约。现在$(\pi)(\rho) = \mathfrak{p}^m\mathfrak{r}^m = (\sigma)^m$。因此$\pi\rho$是单位乘以$\sigma^m$。该单位可并入一个因子$\sigma$。所以$\pi\rho$有长度为$2$和$m$的因式分解，以及$m \geq 3$。
2. 设$c_1 \neq c_2$为两个不同于$1$的类。则$c_3 = c_1c_2$不是$1$，因为$c_1c_2 = 1$会导致$c_2 = c_1^{-1} = c_1$。设$\mathfrak{p}_i$为$c_i$中的一个素元。乘积$\mathfrak{p}_1\mathfrak{p}_2\mathfrak{p}_3$具有类$c_3^2 = 1$，因此它有一个生成元$\tau$。不存在单一的$\mathfrak{p}_i$是主理想的。两个这样的元素的乘积具有第三个类，因为$c_3^{-1} = c_3$，依此类推，且它不是主理想。所以$\tau$是不可约的。每个$\mathfrak{p}_i^2$都有一个生成元$\pi_i$，它是不可约的。于是$\tau^2$是单位乘以$\pi_1\pi_2\pi_3$，其因子长度分别为$2$和$3$。
3. 假设$\operatorname{Cl}(K)$是有限的且包含超过两个元素。每个类都有有限的阶。若某个阶至少为$3$，则适用第1部分。否则，所有$c^2 = 1$均满足，适用第2部分。在两种情况下，都存在一个整数具有两种长度的因式分解，因此$\mathcal{O}_K$不是半因子化。
4. $\mathbb{Z}[\sqrt{-26}]$中的任何元素范数都不是$5$，因此$5$是不可约的，且由A7可知，$(5) = \mathfrak{r}\mathfrak{r}'$与$\mathfrak{r} = (5, 2 + \sqrt{-26})$可得@prop:dede-quadratic-primes。我们有$109^2 + 26 \cdot 12^2 = 11881 + 3744 = 15625 = 5^6$，所以
$$ 5^6 = (109 + 12\sqrt{-26})(109 - 12\sqrt{-26}) . $$
左边的长度是$6$。理想$(109 + 12\sqrt{-26})$的范数是$5^6$，且不包含于$(5)$，因此它是$\mathfrak{r}^6$或$\mathfrak{r}'^6$。类$\mathfrak{r}$的阶为$6$：幂$\mathfrak{r}^2$和$\mathfrak{r}^3$都不是主理想。$\mathfrak{r}^2$的一个生成元的范数应为$25$，因此它将是$\pm 5$，但$\mathfrak{r}^2 \neq \mathfrak{r}\mathfrak{r}'$。$\mathfrak{r}^3$的一个生成元的范数应为$125$，但$a^2 + 26b^2 = 125$无解，因为$125$、$99$和$21$都不是平方数。如同第1部分，右边的两个因子都是不可约的。所以$15625$的长度为$2$和$6$。
:::

::: solution exr:idfn-compute
设$\omega = (1 + \sqrt{-23})/2$，因此$\omega^2 = \omega - 6$和$\operatorname{N}(b + \omega) = b^2 + b + 6$。由@prop:idfn-quadratic-ideals知，范数不超过$50$的理想来自满足$ac^2 \leq 50$、$0 \leq b < a$和$a \mid b^2 + b + 6$的三元组。两个理想$\mathfrak{a}$和$\mathfrak{b}$属于同一类，当且仅当$\mathfrak{a}\mathfrak{b}'$是主理想（@lem:idfn-conjugate），而@alg:idfn-generator判定这是否成立。程序包`examples/T2/ideals`包含函数`Classes`。它找出$98$个理想，分属$3$个类。$(1)$这一类的理想有$32$个，$\mathfrak{c} = (2, \omega)$和$\mathfrak{c}' = (2, 1 + \omega)$这两类各有$33$个。

@prop:idfn-class-bound给出了不含长列表的类数。该上界为$\sqrt{23/3} < 3$，范数不超过$2$的理想有$(1)$、$\mathfrak{c}$和$\mathfrak{c}'$。$u + v\omega$的范数为$u^2 + uv + 6v^2$，而$4$倍的它等于$(2u + v)^2 + 23v^2$。这永远不会是$8$，因此$\mathfrak{c}$不是主理想。数$-2 + \omega \in \mathfrak{c}$的范数为$4 - 2 + 6 = 8$，且它不是$2$的倍数。由于$\mathfrak{c}\mathfrak{c}' = (2)$，它生成了$\mathfrak{c}^3$。所以$[\mathfrak{c}]$的阶为$3$。

在$m \leq 50$中，是理想的范数但不是元素范数的数是$2, 3, 13, 29, 31, 41, 46, 47, 50$。
:::

::: solution exr:idfn-lean
```lean
import Mathlib.RingTheory.Ideal.Norm.AbsNorm
import Mathlib.NumberTheory.Zsqrtd.GaussianInt
import Mathlib.RingTheory.DedekindDomain.PID

/-- The basis `1, i` of the Gaussian integers. -/
noncomputable def basisOneI : Module.Basis (Fin 2) ℤ GaussianInt :=
  .ofEquivFun
    { toFun := fun z => ![z.re, z.im]
      invFun := fun v => ⟨v 0, v 1⟩
      map_add' := fun x y => by ext i; fin_cases i <;> simp
      map_smul' := fun c x => by ext i; fin_cases i <;> simp
      left_inv := fun x => by simp
      right_inv := fun v => by ext i; fin_cases i <;> simp }

example (a : GaussianInt) :
    Ideal.absNorm (Ideal.span {a}) = (a.re ^ 2 + a.im ^ 2).natAbs := by
  have : Module.Free ℤ GaussianInt := .of_basis basisOneI
  have : Module.Finite ℤ GaussianInt := .of_basis basisOneI
  rw [Ideal.absNorm_span_singleton, Algebra.norm_eq_matrix_det basisOneI, Matrix.det_fin_two]
  simp [Algebra.leftMulMatrix_eq_repr_mul, basisOneI]
  ring_nf
```

两条`have`线告诉Lean，$\mathbb{Z}[i]$是一个具有有限基的自由阿贝尔群。重写将理想范数转化为矩阵$z \mapsto az$在基$1, i$下的行列式。该矩阵的行是$x, -y$和$y, x$，其行列式为$x^2 + y^2$。
:::
