---
title: 答案与解法
---

## 自查

::: answer chk:ffc-opening
1. 在 $\mathbb{F}_2$ 上，位于 $\mathbb{F}_2$ 外的 $\mathbb{F}_4$ 的两个元素是 $\alpha^5$ 和 $\alpha^{10}$。在 $\mathbb{F}_4$ 上，位于 $\mathbb{F}_4$ 外的元素共有 12 个。
2. 在域中，每个非零元素都有逆元。模 256 时，数字 2 没有逆元，因为 2 整除 256。
3. $\varphi(255) = 128$.
:::

::: answer chk:ffc-primitive
1. 有$\varphi(15)/4 = 2$，即$x^4 + x + 1$和$x^4 + x^3 + 1$。多项式$x^4 + x^3 + x^2 + x + 1$不可约且非本原，因为它整除$x^5 - 1$。
2. 对于$i = 4$，因为$g^4 = -1$。
3. 状态$1$和$x$具有周期2，因为$x^2 = 1$。状态$1 + x$具有周期1，因为$x(1 + x) = x + 1$。
:::

::: answer chk:ffc-cyclotomic
1. 在$\mathbb{F}_2$上，次数为1和4。在$\mathbb{F}_4$上，次数为1、2和2，因为4模5的阶是2。在$\mathbb{F}_{11}$上，五个次数都是1，因为$11 \equiv 1 \pmod 5$。
2. 当且仅当$q \equiv 1 \pmod n$成立时。1的陪集大小为1仅在此情形下成立，此时所有陪集的大小都为1。
:::

::: answer chk:ffc-trace
1. $2^7 = 128$在$\mathbb{F}_2$上，以及$16$在$\mathbb{F}_{16}$上。
2. 仅当$a = 0$时成立，由@thm:ffc-trace-functionals中的唯一性得出。
3. $\operatorname{Tr}(1) = 1 + 1 = 2$，以及$\operatorname{Tr}(i) = i + i^3 = i - i = 0$。
:::

::: answer chk:ffc-fourier
1. 这里$\alpha = 1$，并且$V = v$。
2. 第一个是$(n, 0, \dots, 0)$，由@thm:ffc-fourier-inverse证明中的求和得到。第二个是$(1, 1, \dots, 1)$。
3. 5 对 15 的陪集是 $\{5, 10\}$。所以 $V_5 = V_{20} = V_{10}^2 = V_5^4$，且 $V_5$属于 $\mathbb{F}_4$。但 $\alpha^4 \ne \alpha$。
:::

::: answer chk:ffc-polynomials
1. $\deg t_4 = 10 - \deg r_3 = 6$.
2. 当且仅当$f$在$\mathbb{F}_q$中没有根时成立。
:::

::: answer chk:ffc-package
1. $2 \cdot 3 + 1 = 7$.
2. `Of`选择一个本原多项式，但AES所用的多项式不是本原的。
:::

## 练习题

::: solution exr:ffc-log-f8
| $k$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $g^k$ | $1$ | $g$ | $g^2$ | $g + 1$ | $g^2 + g$ | $g^2 + g + 1$ | $g^2 + 1$ |

积是 $g^{6 + 4} = g^{10} = g^3 = g + 1$。$g + 1 = g^3$的逆是 $g^4 = g^2 + g$。
:::

::: solution exr:ffc-cosets-nine
陪集是$\{0\}$、$\{1, 2, 4, 8, 7, 5\}$和$\{3, 6\}$。因此这些因子的次数为1、6和2。$\alpha^3$和$\alpha^6$是$x^2 + x + 1$在$\mathbb{F}_4$中的两个根。由$x^9 - 1 = (x^3 - 1)(x^6 + x^3 + 1)$得到
$$ x^9 - 1 = (x + 1)(x^2 + x + 1)(x^6 + x^3 + 1) . $$
2模9的阶是6，所以最小的域是$\mathbb{F}_{64}$。
:::

::: solution exr:ffc-trace-f4
在$\mathbb{F}_4$中，$\operatorname{Tr}(a) = a + a^2$。它在$0$和$1$处为0，在另外两个元素处为1。在$\mathbb{F}_8$中，$\operatorname{Tr}(a) = a + a^2 + a^4$。所以$\operatorname{Tr}(1) = 1$和$\operatorname{Tr}(g) = g + g^2 + (g^2 + g) = 0$。于是$\operatorname{Tr}(g^3) = \operatorname{Tr}(g) + \operatorname{Tr}(1) = 1$。共轭元素的迹相同。因此在$1, g^3, g^5, g^6$处迹为1，在$0, g, g^2, g^4$处迹为0。
:::

::: solution exr:ffc-primitive-three
这里$N = 8$，且它的唯一素因子是2。因此$f$是本原多项式，当且仅当$x^8 = 1$且$x^4 \ne 1$模$f$。这样的多项式有$\varphi(8)/2 = 2$个。模$x^2 + x + 2$，有$x^2 = 2x + 1$和$x^4 = 4x^2 + 4x + 1 = x^2 + x + 1 = 2$。模$x^2 + 2x + 2$，有$x^2 = x + 1$和$x^4 = x^2 + 2x + 1 = 2$。两种情形都有$x^8 = 4 = 1$。所以这两个就是所求。第三个不可约多项式$x^2 + 1$给出$x^4 = 1$。
:::

::: solution exr:ffc-primitive-mersenne
由于$2^1 - 1$不是素数，$m \ge 2$。设$f$为次数为$m$的不可约多项式。其在$\mathbb{F}_{2^m}$中的根不是0或1，因此它们的阶整除素数$2^m - 1$且不等于1。所以每个根都是生成元。在$m = 11$中，共有$(2^{11} - 2)/11 = 186$个不可约多项式和$\varphi(23 \cdot 89)/11 = 22 \cdot 88/11 = 176$个本原多项式。
:::

::: solution exr:ffc-coset-count
把余数$s$按$d = n/\gcd(n, s)$分组。对$n$的每个因子$d$，这样的余数有$\varphi(d)$个，它们就是满足$t$与$d$互素的$s = (n/d)t$。乘以$q$保持$d$不变。由@prop:ffc-coset-degree，这些余数各自所在的陪集大小为$e_d$。因此它们构成$\varphi(d)/e_d$个陪集。

对于$n = 63$，因子$1, 3, 7, 9, 21, 63$给出$1/1 + 2/2 + 6/3 + 6/6 + 12/6 + 36/6 = 13$个因式。
:::

::: solution exr:ffc-trace-kernel
设$\lambda(b) = b^q - b$。这个映射是$\mathbb{F}_q$-线性的，核是$\mathbb{F}_q$，所以它的像的维数是$m - 1$。由于$\operatorname{Tr}(b^q) = \operatorname{Tr}(b)$，像包含在迹的核中。这个核的维数也是$m - 1$，所以两者相等。当$q = 2$时，$x^2 + x + c$有根$b$当且仅当$c = b^2 - b$。
:::

::: solution exr:ffc-reciprocal
如果$f$是生成元$g$的最小多项式，则$f^{*}$是$m$次首一多项式，以生成元$g^{-1}$为根。由@eq:ffc-minpoly，它的最小多项式的次数为$m$，所以它就是$f^{*}$。由于$(f^{*})^{*} = f$，逆命题也成立。

解@eq:ffc-recurrence求$u_t$，得到$f_0 u_t = -f_1 u_{t+1} - \dots - f_{m-1} u_{t+m-1} - u_{t+m}$。所以倒序读出的数列满足$f^{*}$的递推关系。

若$f = f^{*}$，则对某个$0 \le i < m$有$g^{-1} = g^{2^i}$。所以$2^m - 1$整除$2^i + 1 \le 2^{m-1} + 1$。当$m \ge 3$时这不可能，因为$2^{m-1} + 1 < 2^m - 1$。因此本原多项式成对出现$\{f, f^{*}\}$。
:::

::: solution exr:ffc-fourier-product
由@thm:ffc-fourier-inverse，$u_i = \frac{1}{n} \sum_k U_k \alpha^{-ik}$。因此字$(u_i v_i)$的变换有项
$$ \sum_i u_i v_i \alpha^{ij} = \frac{1}{n} \sum_k U_k \sum_i v_i \alpha^{i(j-k)} = \frac{1}{n} \sum_k U_k V_{j-k} . $$
$V$的变换在$i$处的项是$\sum_j V_j \alpha^{ij} = n v_{-i}$，下标模$n$。
:::

::: solution exr:ffc-m-sequence
设$R = \mathbb{F}_2[x]/(f)$，令$\lambda \colon R \to \mathbb{F}_2$是对$0 \le t < m$满足$\lambda(x^t) = u_t$的线性映射。序列$\lambda(x^t)$也满足@eq:ffc-recurrence，所以对所有$t$，$\lambda(x^t) = u_t$。由于$u$不为0，$\lambda \ne 0$。在一个周期内，$x^t$遍历$R$的所有非零元素。映射$\lambda$的核有$2^{m-1}$个元素，所以在其余$2^{m-1}$个元素上，$\lambda$等于1。
:::

::: solution exr:ffc-repeated-roots
在特征 $p$ 下，有 $x^n - 1 = (x^{n'} - 1)^{p^a}$。设 $s$ 为模 $n'$ 时 $q$ 的循环陪集个数。由@thm:ffc-xn-factor，$x^{n'} - 1$ 是 $s$ 个互不相同的不可约多项式的乘积，所以每个多项式在 $x^n - 1$ 中恰好出现 $p^a$ 次。由唯一分解定理，每个首一因子的指数都从 $0$ 取到 $p^a$。所以共有 $(p^a + 1)^s$ 个因子。当 $n = 14 = 2 \cdot 7$、 $q = 2$ 时，有 $s = 3$。所以 $x^{14} - 1 = (x + 1)^2 (x^3 + x + 1)^2 (x^3 + x^2 + 1)^2$，共有 $3^3 = 27$ 个因子。
:::

::: solution exr:ffc-dual-power-basis
设 $\alpha_j = \alpha^{q^j}$ 和 $0 \le j < m$ 是 $f$ 的根。它们互不相同，因此 $f'(\alpha_j) = \prod_{l \ne j} (\alpha_j - \alpha_l) \ne 0$。对于 $0 \le k < m$ 考虑
$$ P(x) = \sum_{j=0}^{m-1} \frac{\alpha_j^k}{f'(\alpha_j)} \cdot \frac{f(x)}{x - \alpha_j} . $$
它的次数小于 $m$，在 $\alpha_j$ 处其值为 $\alpha_j^k$。由 @prop:dual-lagrange，得 $P = x^k$。

映射$a \mapsto a^{q^j}$保持$f$的系数不变。因此，它将$b_i$映射到$f(x)/(x - \alpha_j)$中$x^i$的系数，也将$\alpha^k b_i/f'(\alpha)$映射到$j$这一项中$x^i$的系数。故$\operatorname{Tr}(\alpha^k b_i/f'(\alpha))$是$x^k$中$x^i$的系数。当$i = k$成立时为1，其余情况为0。

对于$\mathbb{F}_4$我们有$f = x^2 + x + 1$、$f' = 1$和$f(x)/(x - \alpha) = x + \alpha + 1$。对偶基是$\alpha + 1, 1$，如@ex:ffc-dual-f4所示。
:::

::: solution exr:ffc-idempotents
设$V$是$v$在域$\mathbb{F}_{2^m}$中的变换，其中$m$是2对$n$的阶。由@prop:ffc-convolution和@thm:ffc-fourier-inverse可知，$v * v = v$对所有$j$表示为$V_j^2 = V_j$，因此所有$V_j$均为0或1。由@prop:ffc-conjugate-spectrum知，$v$是$\mathbb{F}_2$上的一个字，当且仅当$V_{2j} = V_j^2$成立。对于取值0和1的情况，这说明$V$在每个陪集上为常数。因此共有$2^s$种选择。

对于码字本身，在 $\mathbb{F}_2$ 上有 $v(x)^2 = v(x^2)$。所以 $v * v = v$ 说明，对所有 $i$ 都有 $v_{2i} = v_i$，并且 $v$ 在每个陪集上也是常数。当 $n = 7$ 时，这 8 个和分别由在 $\{0\}$、在 $\{1, 2, 4\}$ 和在 $\{3, 5, 6\}$ 处为 1 的码字相加得到。
:::

::: hint exr:ffc-zech-large
1. 在特征为2的情况下，$1 + (1 + g^i) = g^i$给出第一条规则，$(1 + g^i)^2 = 1 + g^{2i}$给出第二条规则。对于第三条规则，将$1 + g^i$除以$g^i$。
2. 有 $g^{10} = g^4 + 1$ 和 $g^8 = g^3 \cdot g^5 = g^5 + g^3 = g^3 + g^2 + 1$。所以 $g^{18} = (g^4 + 1)(g^3 + g^2 + 1) = g + 1$。不断加倍，30 个非零元素 $i \ne 0$ 构成 6 个模 $1, 3, 5, 7, 11, 15$ 的陪集，每个陪集中只需求出一个值。值 $Z(1) = 18$ 在 5 的陪集中给出 $Z(18) = 1$，在 15 的陪集中给出 $Z(30) = 17$。于是 $Z(17) = 30$ 在 3 的陪集中，$Z(14) = Z(17) - 17 = 13$ 在 7 的陪集中，$Z(13) = 14$ 在 11 的陪集中。由于 $3 \equiv 2 \cdot 17$，所以 $Z(3) = 2 Z(17) = 60 \equiv 29$。
3. 陪集个数分别是 4、8 和 31，这与`TestZechClasses`在`examples/D5/gf`中得到的结果一致。
:::

::: solution exr:ffc-degree-eight
`TestDegreeEight`在`examples/D5/gf`中遍历次数为8的256个首一多项式，保留满足`Irreducible`的多项式，并计算`OrderOfX`的值。各阶数的计数结果为：阶数255对应16个多项式，阶数85对应8个，阶数51对应4个，阶数17对应2个。对于这些阶数，$d$的计数值为$\varphi(d)/8$，因为2模$d$的阶为8。
:::

::: solution exr:ffc-lean-pow-card
```lean
import Mathlib.FieldTheory.Finite.Basic

/-- Every element of a finite field with q elements satisfies a ^ q = a. -/
example {K : Type*} [Field K] [Fintype K] (a : K) : a ^ Fintype.card K = a :=
  FiniteField.pow_card a

/-- The same from a ^ (q - 1) = 1 for a ≠ 0. -/
example {K : Type*} [Field K] [Fintype K] (a : K) : a ^ Fintype.card K = a := by
  rcases eq_or_ne a 0 with rfl | ha
  · exact zero_pow Fintype.card_ne_zero
  · have h : Fintype.card K = Fintype.card K - 1 + 1 :=
      (Nat.sub_add_cancel Fintype.card_pos).symm
    rw [h, pow_succ, FiniteField.pow_card_sub_one_eq_one a ha, one_mul]
```
:::
