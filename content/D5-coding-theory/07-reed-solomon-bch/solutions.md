---
title: 答案与解法
---

## 自我检测

::: answer chk:rsb-opening
1. 这个多项式是$6 - 2x$，所以值是$-2 = 3$。
2. 若有$e$个错误值，$f$与其中$12 - e$个值相符，而另一个三次多项式最多与$3 + e$个值相符。所以$e \le 4$。
3. 长度为$n$的重复码。
:::

::: answer chk:rsb-rs
1. $d = 9$，因此可纠正4个错误或8个擦除。
2. 它是$\mathbb{F}_q^n$，其中$d = 1$，其对偶是$\{0\}$。
3. 差值$\alpha_i - \alpha_j$（其中$j \ne i$）取遍所有非零元素，所以$u_i = -1$对所有$i$成立。其对偶是$\operatorname{RS}_q[q, q - k]$。
:::

::: answer chk:rsb-cyclic
1. $(x - 2)(x - 4) = x^2 - 6x + 8 = x^2 + 4x + 3$.
2. $C_{11}$，因为 $-4 \equiv 11 \pmod{15}$。
3. 它的长度是$q$，而0不是$\alpha$的幂。该定理需要$\alpha$的$q - 1$次幂作为点。
:::

::: answer chk:rsb-bch
1. 连续段$0, 1, 2$给出$d \ge 4$。
2. $T = K_1 \cup K_3$有12个元素，所以$k = 51$。
3. 码$\{0\}$没有最小距离，证明从非零码字开始。一段$n$个幂次覆盖整个$\mathbb{Z}/n\mathbb{Z}$，由此得到$C = \{0\}$。
:::

::: answer chk:rsb-subfield
1. 两者都是在$\mathbb{F}_q$上的重复码。对于迹的使用，利用其是满射的（@prop:ffc-trace-onto）。
2. 该界为$15 - 4 \cdot 2 = 7$。该子码是BCH码，其中$\delta = 3$，所以维数为11。
3. 在从对所有$\lambda$的$\operatorname{Tr}(\lambda (x \cdot y)) = 0$推出$x \cdot y = 0$的那一步中。
:::

::: answer chk:rsb-concatenation
1. $[12, 4]$，其中$d \ge 2 \cdot 3 = 6$。
2. 则该码关于$\mathbb{F}_q$是线性的。对于任意双射，它仍具有$q^{mK}$个码字，且最小距离至少为$dD$，因为不同的字母映射到内码字，其距离至少为$d$。
3. $(1 - 1/2) \cdot 0.110 = 0.055$.
:::

::: answer chk:rsb-practice
1. 突发错误的长度至多为30，码长为150。
2. 每个码字中至多有$\lceil \ell/I \rceil$个字母，其中$\ell \le In$。
3. $d = 5$，因此可纠正2个错误字节或4个擦除字节。
:::

## 练习题

::: solution exr:rsb-list25
$m_0 + m_1 x$的词是$(m_0 + m_1, m_0 + 2m_1, m_0 + 3m_1, m_0 + 4m_1)$。对于$m_0 = 0, \dots, 4$，这些词是

| $m_1$ | 词语 |
| --- | --- |
| 0 | 0000, 1111, 2222, 3333, 4444 |
| 1 | 1234, 2340, 3401, 4012, 0123 |
| 2 | 2413, 3024, 4130, 0241, 1302 |
| 3 | 3142, 4203, 0314, 1420, 2031 |
| 4 | 4321, 0432, 1043, 2104, 3210 |

有16个权值为3的词，8个权值为4的词，以及词0。
:::

::: solution exr:rsb-defining-157
$T = K_1 \cup K_3 = \{1, 2, 3, 4, 6, 8, 9, 12\}$。校验多项式的零点为$\alpha^i$，其中$i \in K_0 \cup K_5 \cup K_7$，所以它是$(1 + x)(1 + x + x^2)(1 + x^3 + x^4) = 1 + x^4 + x^6 + x^7$。

重量为偶数的码字满足$c(1) = 0$，所以定义集是$T \cup \{0\}$。连续段$0, 1, 2, 3, 4$给出$d \ge 6$。
:::

::: solution exr:rsb-bytes
该二进制码是$[2040, 1784]$，其中$d \ge 1 \cdot 33$。外部解码器可纠正16个错误字节。在最好情况下，这些字节中的8位全都出错，共128位。在最坏情况下，17个字节中只有17位出错，但这仍超出该解码器的纠错能力。
:::

::: solution exr:rsb-depth
该码可纠正16个错误，因此需要$16 I \ge 100$，即$I \ge 7$。深度8可支持长达128字节的突发错误。
:::

::: solution exr:rsb-shorten
我们保留最后一个字母为0的码字，并删去这个字母。那些满足$v_n f(\alpha_n) = 0$的码字正是满足$f = (x - \alpha_n) h$和$\deg h < k - 1$的码字。因此新码字是$(v_i (\alpha_i - \alpha_n) h(\alpha_i))_{i < n}$。这是维数为$k - 1$的GRS码，其点为$\alpha_1, \dots, \alpha_{n-1}$，非零乘子为$v_i (\alpha_i - \alpha_n)$。

每一步都保持$n - k$，并使$d = n - k + 1$。从$[255, 251]$出发，经过223步得到$[32, 28]$，经过227步得到$[28, 24]$，两者都有$d = 5$。
:::

::: solution exr:rsb-other-run
对于一个码字$c$，令$c'_i = \alpha^{i(b-1)} c_i$。那么$c'(\alpha^j) = c(\alpha^{j+b-1})$。所以$c$属于给定的码，当且仅当对所有$1 \le j \le n - k$，有$c'(\alpha^j) = 0$。根据@thm:rsb-cyclic-rs，这说明存在次数小于$\deg f < k$的$f$，使得$c'_i = f(\alpha^i)$。所以$c_i = \alpha^{-i(b-1)} f(\alpha^i)$。
:::

::: solution exr:rsb-ternary
$K_{qi} = K_i$，所以是$q$的倍数的$i \le \delta - 1$次幂对$T$没有贡献。这样的幂次有$\lfloor (\delta - 1)/q \rfloor$个。其余的每个至多给出$m$个元素。

当$m = 3$且$T = \{1, 3, 9\} \cup \{2, 6, 18\} \cup \{4, 12, 10\}$时。因此$k = 17$，界也是$26 - 3(4 - 1) = 17$。
:::

::: solution exr:rsb-simplex-concat
1. 重量为$D$的外码码字得到的码字重量恰好为$dD$。单纯形码的参数为$[49, 3k, 4(8 - k)]$。
2. 当$a \ne 0$时，三个字母就是三个非零元素，它们的比特按某种顺序分别是$10$、$01$和$11$。所以所有非零码字的重量都是4，但$dD = 3$。
:::

::: solution exr:rsb-interleaved-cyclic
利用$c^{(i)}(x) = a_i(x) g(x)$和$\deg a_i < k$可得交错词为
$$ \sum_{i=0}^{I-1} x^i c^{(i)}(x^I) = \Bigl( \sum_{i=0}^{I-1} x^i a_i(x^I) \Bigr) g(x^I) . $$
括号内的求和遍历所有次数小于 $Ik$ 的多项式，因为我们可按指数对模 $I$ 的余数进行排序。且 $g(x^I)$ 是首一多项式，次数为 $I(n - k)$，并整除 $x^{In} - 1$。因此由 @thm:cycc-generator 可知，这些码字构成以该生成多项式为生成元的循环码。
:::

::: solution exr:rsb-lean
```lean
import Mathlib.Algebra.Polynomial.Roots

open Polynomial

/-- A polynomial of degree less than n with n distinct zeros is 0. -/
example {F : Type*} [Field F] {n : ℕ} (a : Fin n → F) (ha : Function.Injective a) (p : F[X])
    (hp : p.natDegree < n) (h : ∀ i, p.eval (a i) = 0) : p = 0 :=
  eq_zero_of_natDegree_lt_card_of_eval_eq_zero p ha h (by simpa using hp)
```

设$f \ne 0$的次数小于$k$，并设其码字有$z$个零点。关于这$z$个点的结论给出$z \le \deg f \le k - 1$。因此重量至少为$n - k + 1$。
:::

::: solution exr:rsb-self-dual
设 $P_i = \prod_{j \ne i} (\alpha_i - \alpha_j) \ne 0$。条件 $v_i = (v_i P_i)^{-1}$表示 $v_i^2 = P_i^{-1}$。在特征为 2 的情况下，映射 $x \mapsto x^2$是 $\mathbb{F}_q$的一个自同构，因此这样的 $v_i$恰好只有一个，且不等于 0。具有 $n - k = k$时，对偶码相同。

对于$n = q$我们有$P_i = -1 = 1$，所以$v_i = 1$。代码是$\operatorname{RS}_q[q, q/2]$。
:::

::: solution exr:rsb-bch-step
1. 元素$\beta = \alpha^a$的阶也是$n$。令$aa' \equiv 1 \pmod n$。那么$\alpha^i = \beta^{a' i}$，所以关于$\beta$的定义集是$a'T$。它包含$a'b, a'b + 1, \dots, a'b + \delta - 2$。现在对$\beta$应用@thm:rsb-bch-bound。
2. 步长为1的最长连续序列包含两个指数，例如$1, 2$，因此$d \ge 3$。步长为3时，我们有$15, 1, 4$，因此$d \ge 4$。
3. 重量为偶数的码字构成循环码，其校验多项式为$T \cup \{0\}$的因子。该码包含连续段$15, 16, 0, 1, 2$，所以其非零码字的重量至少为6。由第2部分，重量为奇数的码字重量至少为4，因此至少为5。
:::

::: solution exr:rsb-delsarte-bch
1. 由@prop:rsb-bch-subfield，$C$是$\operatorname{RS}_{2^m}[n, n - 2t]$的子域子码。该码的对偶码由$(\alpha^{ij})_i$（其中$1 \le j \le 2t$）张成。由@thm:rsb-delsarte，$C^{\perp}$的码字为$(\operatorname{Tr} F(\alpha^i))_i$，其中$F = \sum_{j=1}^{2t} b_j x^j$。写成$j = 2^s j'$，其中$j'$为奇数，并取$b_j = c^{2^s}$。那么在每个点处都有$\operatorname{Tr}(b_j x^j) = \operatorname{Tr}(c x^{j'})$，所以只剩奇数次幂。
2. 对于$a \ne 0$，元素$a \alpha^i$遍历$\mathbb{F}_{2^m}^\times$。迹是线性的且映射到$\mathbb{F}_2$，因此恰好有$2^{m-1}$个元素的迹为1。
3. $f$的值满足：当$f = a x^5$且$a \in \mathbb{F}_4$时，该值为0。对于$z = \alpha^{5i} \in \mathbb{F}_4$，我们有$\operatorname{Tr}(az) = az + (az)^2 + (az)^4 + (az)^8$以及$(az)^4 = az$，因此和为0。这些都是4个多项式。从$f$到该值的映射是线性的，其核包含$2^{12}/2^{10} = 4$个元素，因此没有其他情况。
:::

::: solution exr:rsb-wozencraft
1. 一个非零词$(x, \alpha^i x)$满足$x \ne 0$并确定$\alpha^i$，因此它仅属于一个码。在$r = \lfloor 2m\omega \rfloor$下由@thm:chan-ball-entropy可知，重量至多为$2m\omega$的词最多有$2^{2m h(r/2m)} \le 2^{2m h(\omega)}$个。
2. 这些映射$x \mapsto (x, \alpha^i x)$是线性的且一一对应的。因此，该码是长度为$2mN$、速率为$mK/(2mN)$的线性码，其速率趋于$R$。任意非零外词至少有$N - K + 1 > (1 - 2R)N$个非零字母。至多有$B = 2^{2m h(\omega)}$个内词的权值不超过$2m\omega$。因此，相对距离至少为
$$ \frac{((1 - 2R)N - B) \, 2m\omega}{2mN} = \Bigl( 1 - 2R - \frac{B}{N} \Bigr) \omega . $$
对于$\omega < h^{-1}(1/2)$，我们有$2h(\omega) < 1$，所以当$m \to \infty$时$B/N \to 0$。选择$\omega$使它与$h^{-1}(1/2)$足够接近，使$(1 - 2R)\omega$与目标值之差在$\varepsilon/2$之内，然后取$m$足够大。
:::

::: solution exr:rsb-compute-bch
长度为31的数值在第7.4节的表格中。对于长度为15的情况：

| $\delta$ | $k$ | $d$ |
| --- | --- | --- |
| 3 | 11 | 3 |
| 5 | 7 | 5 |
| 7 | 5 | 7 |
| 9 到 15 | 1 | 15 |

偶数$\delta$给出$\delta + 1$的码。因此在长度15时，$d = \delta$对$\delta = 3, 5, 7, 15$成立；在长度31时，对$\delta = 3, 5, 7, 11, 15, 31$成立。

`TestShortRun`遍历长度为15的各陪集并集。满足$T = K_3 \cup K_5 = \{3, 5, 6, 9, 10, 12\}$的码有$k = 9$。其最长连续段为$5, 6$，由此得到$d \ge 3$，但$d = 4$。其偶权子码（在$T$中加入0）也有$d = 4$。对于长度15的所有其他码，最长连续段给出$d$。
:::

::: hint exr:rsb-paper
1. 一组 $k$ 位置仅在 $y$ 与 $g$ 一致时才投票支持 $g \ne f$。最多有 $k - 1$ 个正确的 $n - e$ 位置与 $g$ 一致，最多有 $e$ 个错误的位置与之一致。
2. $e \le (n - k)/2$给出$n - e > e + k - 1$，且$\binom{x}{k}$随$x \ge k$增加。若$e + k - 1 < k$，则其他多项式将得不到投票。
3. $\binom{15}{5} = 3003$，且$\binom{255}{223} = \binom{255}{32}$约为$5 \cdot 10^{40}$。对于第一个码和$e = 5$，票数至少252，至多126。
4. 看第一节。点的个数就是域的元素的个数。
:::
