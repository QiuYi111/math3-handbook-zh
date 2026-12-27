---
title: 练习
---

::: exercise exr:ffld-f8-inverse {level=1}
在第@ex:ffld-f8题的$\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$中，计算$(\alpha^2 + \alpha + 1)^{-1}$和$\alpha^{100}$。找出满足$b^2 = \alpha$的元素$b$。
:::

::: exercise exr:ffld-f13-generator {level=1}
证明 2 生成 $\mathbb{F}_{13}^\times$，而 3 不生成。列出 $\mathbb{F}_{13}^\times$的所有生成元。
:::

::: exercise exr:ffld-f64-subfields {level=1}
画出$\mathbb{F}_{64}$和$\mathbb{F}_{4096}$的子域格。在$\mathbb{F}_{64}$的子域中，哪些包含阶为7的元素？哪些包含阶为9的元素？
:::

::: exercise exr:ffld-frobenius-f27 {level=1}
证明$x^3 - x - 1$在$\mathbb{F}_3$上不可约。在$\mathbb{F}_{27} = \mathbb{F}_3[x]/(x^3 - x - 1)$中，令$\beta$为$x$的类。计算$\operatorname{Fr}(\beta)$和$\operatorname{Fr}^2(\beta)$，验证它们与$\beta$之和为0。
:::

::: exercise exr:ffld-f32-generators {level=2}
证明：$\mathbb{F}_{32}$中除0和1外的每个元素都生成$\mathbb{F}_{32}^\times$。由此推出：在$\mathbb{F}_2$上有六个首一不可约五次多项式，且每个都是本原的。
:::

::: exercise exr:ffld-discrete-log {level=2}
用@ex:ffld-f16的表格计算$(\alpha^3 + \alpha + 1)(\alpha^3 + \alpha^2 + \alpha)/(\alpha^2 + 1)$，并求出满足$b^2 = \alpha^3 + \alpha$的$b$。然后求$\operatorname{ind}_{\alpha^7}(\alpha^3 + \alpha)$。
:::

::: exercise exr:ffld-count-degree-six {level=2}
计算$\mathbb{F}_3$上次数为6的首一不可约多项式的个数，以及$\mathbb{F}_2$上次数为12的个数。
:::

::: exercise exr:ffld-sum-two-squares {level=2}
证明：有限域中每个元素都是两个平方之和。（当$q$为奇数时，数一数平方的个数，并比较集合$\{a^2\}$与$\{c - b^2\}$。）
:::

::: exercise exr:ffld-x4-plus-1 {level=2}
多项式$x^4 + 1$在$\mathbb{Q}$上不可约。证明对每个素数$p$，它在$\mathbb{F}_p$上都可约。（当$p$为奇数时，证明有一个根在$\mathbb{F}_{p^2}$中。）
:::

::: exercise exr:ffld-lfsr-cycles {level=2}
让反馈多项式为$x^4 + x^3 + x^2 + x + 1$的寄存器从状态$1000$开始运行，列出状态直到回到起点。十五个非零状态分成多少个循环？给出$1100$所在的循环。
:::

::: exercise exr:ffld-primitive-table {level=2 compute=true}
首一不可约多项式$f$在$\mathbb{F}_2$上次数为$n$，当$x$的类生成$(\mathbb{F}_2[x]/(f))^\times$时，它是本原的。这与A4中的含义不同；在A4中，本原多项式的系数最大公约数为1。用软件包`examples/A5/gf`中的`Irreducibles`和`IsGenerator`，统计每个次数$n \leq 8$的本原多项式个数，并与$\varphi(2^n - 1)/n$比较。
:::

::: exercise exr:ffld-lean-generator {level=1 lean=true}
在Lean中证明3生成$\mathbb{F}_7^\times$，形式如@prop:ffld-generators：$3^6 = 1$，而$3^{6/2} \neq 1$和$3^{6/3} \neq 1$。在`ZMod 7`中，可用策略`decide`检查每个幂。

```lean
example : (3 : ZMod 7) ^ 6 = 1 ∧ (3 : ZMod 7) ^ 2 ≠ 1 ∧ (3 : ZMod 7) ^ 3 ≠ 1 := by
  sorry
```
:::

::: lean exr:ffld-lean-generator
:::

::: exercise exr:ffld-wilson {level=3}
证明$\mathbb{F}_q$中所有非零元素的乘积为$-1$。当$q = p$时，这就是威尔逊定理。再证明对$0 < k < q - 1$，有$\sum_{a \in \mathbb{F}_q} a^k = 0$。
:::

::: exercise exr:ffld-euler-criterion {level=3}
设$q$为奇数，且$a \in \mathbb{F}_q^\times$。证明$a$是平方当且仅当$a^{(q-1)/2} = 1$，并证明$\mathbb{F}_q^\times$中有一半是平方。由此推出：$-1$在$\mathbb{F}_q$中是平方当且仅当$q \equiv 1 \pmod 4$。
:::

::: exercise exr:ffld-intersection {level=3}
设$m$和$n$都整除$N$，并把$\mathbb{F}_{p^m}$和$\mathbb{F}_{p^n}$看作$\mathbb{F}_{p^N}$的子域。证明它们的交是满足$d = \gcd(m, n)$的$\mathbb{F}_{p^d}$，包含两者的最小子域是满足$e = \operatorname{lcm}(m, n)$的$\mathbb{F}_{p^e}$。
:::

::: exercise exr:ffld-trace {level=3}
设$q$为素数幂，$n \geq 1$，并令$\operatorname{Tr}(a) = a + a^q + a^{q^2} + \dots + a^{q^{n-1}}$，其中$a \in \mathbb{F}_{q^n}$。证明$\operatorname{Tr}$是$\mathbb{F}_q$-线性的，取值在$\mathbb{F}_q$中，并把$\mathbb{F}_{q^n}$映满$\mathbb{F}_q$。
:::

::: exercise exr:ffld-closure {level=3}
证明代数闭域是无限的。（对有限域$K$，考察$1 + \prod_{a \in K}(x - a)$。）再令$\Omega$为链$\mathbb{F}_{p^{1!}} \subset \mathbb{F}_{p^{2!}} \subset \mathbb{F}_{p^{3!}} \subset \cdots$的并集，其中每个域借助@thm:ffld-subfields放进下一个域。证明$\Omega$上每个非常数多项式在$\Omega$中都有根。
:::

::: exercise exr:ffld-galois-imaginaries {level=4 source=galois1830}
Galois [@galois1830] 取一个模 $p$ 下不可约的 $F$，次数为 $\nu$，以及一个符号 $i$，带有 $F(i) = 0$。证明 $p^\nu$ 表达式 $a_0 + a_1i + \dots + a_{\nu-1}i^{\nu-1}$ 构成一个域，且每个非零元素满足 $x^{p^\nu - 1} = 1$。Galois 进一步声称其中有一个元素的阶恰好为 $p^\nu - 1$。在不使用 @prop:fab-field-cyclic 的前提下，通过计算每个阶为 $d$ 且整除 $p^\nu - 1$ 的元素个数来证明这一点。
:::

::: exercise exr:ffld-moore {level=4 source=moore1893}
摩尔@moore1893证明了每个有限域都是伽罗瓦域。请给出一个不借助分裂域的证明。设$K$有$p^n$个元素，设$g$生成$K^\times$，并设$m$是它在$\mathbb{F}_p$上的最小多项式。证明$K \cong \mathbb{F}_p[x]/(m)$。如果$K'$是另一个有$p^n$个元素的域，证明$m$在$K'$中有一个根，并由此推出$K \cong K'$。
:::
