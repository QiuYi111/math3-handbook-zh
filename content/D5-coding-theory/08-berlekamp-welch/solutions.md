---
title: 答案与解法
---

## 自我检测

::: answer chk:bwd-opening
1. $t = 5$和$t = 4$。
2. 若$y$是码字，则返回$y$；否则报告失败。
3. 对于二元汉明码。它们是完备的，因此半径为1的球覆盖所有字。
:::

::: answer chk:bwd-welch
1. 然后 $w = 0$ 和 $t = 2$，所以有 $7^2 = 49$ 个解。
2. $E = 1$，且$N$是次数小于$k$的多项式，具有$N(\alpha_i) = y_i$。它仅在$y$是码字时存在。
3. $n - w$个正确点必须是$n - w$个不同的$P$的根。
:::

::: answer chk:bwd-syndromes
1. $e = 0$。因为$S = 0$，有$\Omega \equiv 0$，所以$\Omega = 0$，因为它的次数小于$2t$。由@eq:bwd-omega-value可知这需要$w = 0$。
2. $\Lambda = 1 - 2x = 1 + 5x$且$\Omega = Y_1 X_1 = 8 = 1$。伴随式$4 \cdot 2^j$给出$S = 1 + 2x + 4x^2 + x^3$。
3. 是的。这个同余式仍然成立，$\deg(x\Lambda) = w + 1 \le t$，且$\deg(x\Omega) \le w < t$。
:::

::: answer chk:bwd-pgz
1. $w = t$，因为$H_t$在$w < t$处是奇异的。
2. $H_2$的行是$(1, 2)$和$(2, 4)$，所以它是奇异的。$H_1 = (1)$是可逆的，因此$w = 1$。然后$\Lambda_1 = -2$，所以$X_1 = 2$和$\Omega = 1$。Forney公式给出$Y_1 = -1/(-2) = 4$。
3. $X_l^{-1}$是$\Lambda$的单零点，而在单零点处导数不为0。
:::

::: answer chk:bwd-sugiyama
1. 停在$r_4$，且$\deg t_4 = 10 - \deg r_3 = 3$。所以有3个错误。
2. 下一个多项式$t_{i+1}$的次数为$2t - \deg r_i > t$。所以它不满足关键方程的界。
:::

::: answer chk:bwd-massey
1. 两者都有$L = 1$。寄存器对$1, 1, 1, 1$是$C = 1 + x$，对$1, 0, 0, 0$是$C = 1$。
2. $20 + 1 - 7 = 14$.
3. $2w$。任意$2w$个连续伴随式的复杂度为$w$，由@prop:bwd-lc-determined可知，这个长度的寄存器中只有唯一一个能生成它们。接收端不知道$w$，所以它读入全部$2t$个。
:::

::: answer chk:bwd-erasures
1. 由$2e + 10 \le 32$得，错误有11个。
2. $t = 2$，因此有2个错误和4个校验值。
3. 数字$s$改变码长，因此需要$n - s \ge k$。数字$e$要与较短码的唯一解码半径$\lfloor (n - s - k)/2 \rfloor$比较。
:::

## 练习题

::: solution exr:bwd-hand
这里$E = x + a$。六个线性方程的唯一解为$E = x + 5 = x - 2$和$N = x^2 + 3 = (x + 2)(x - 2)$。所以$f = x + 2$，点2是错的。这是第三个字母：它应该是4，而不是1。

对$t = 2$有$w = 1$。由@prop:bwd-welch-locator，对$\mathbb{F}_7$的7个元素$a$，解为$E = (x - 2)(x - a)$和$N = (x + 2)E$。
:::

::: solution exr:bwd-lc-one
对于$L \le 3$，$j = 3$的方程表示为$1 = 0$。对于$L = 4$，没有方程，因此所有长度为4的$q^4$寄存器均有效。对于$0, 0, 0, 1, 0$，其复杂度至少为4。当长度为4时，唯一的方程是$s_4 + c_1 s_3 = c_1 = 0$，因此复杂度为4。
:::

::: solution exr:bwd-one-error
由$S_1 = Y_1 X_1$和$S_2 = Y_1 X_1^2$得$X_1 = S_2/S_1$和$Y_1 = S_1^2/S_2$。这里$\Lambda' = -X_1$和$\Omega = Y_1 X_1$，所以$-\Omega/\Lambda' = Y_1$。在例题中$X_1 = 2$和$Y_1 = 1/2 = 4$。
:::

::: solution exr:bwd-homogeneous
1. 现在$E$中有$t + 1$个未知数，$N$中有$t + k$个。合起来，是$n$个齐次线性方程中的$2t + k + 1 = n + 1$个未知数，因此有非零解。
2. 多项式$P = N - fE$的次数小于$t + k$，至少有$n - w \ge t + k$个根。所以$N = fE$。如果$E = 0$，那么$N = 0$也成立。
:::

::: solution exr:bwd-too-many
这里$t = 1$，$\deg N \le 1$。对于$y_i = \alpha_i$，解$E = x + a$使$x(x + a) - N$成为一个以1、2、3为根的三次多项式。这是不可能的。对于$y_i = \alpha_i^{-1}$，数对$E = x$、$N = 1$是一个解。

码字是常值词。在这两个词中，三个字母各不相同，因此每个码字至少有两个错误。该定理只允许一个错误。
:::

::: solution exr:bwd-start
我们有$S_j = \sum_l Y_l X_l^{b+j-1} = \sum_l Y'_l X_l^j$，其中$Y'_l = Y_l X_l^{b-1} \ne 0$。所以@thm:bwd-key-equation以同样的$\Lambda$成立，并且在$\Omega$中以$Y'_l$代替$Y_l$。Forney公式给出$Y'_l$，以及$Y_l = X_l^{1-b} Y'_l$。
:::

::: solution exr:bwd-two-errors
对两个错误，有$S_1 = X_1 + X_2 \ne 0$，因为$X_1 \ne X_2$。在特征2中，
$$ S_1^3 = X_1^3 + X_2^3 + X_1 X_2 (X_1 + X_2) = S_3 + X_1 X_2 S_1 . $$
所以$X_1 X_2 = S_3/S_1 + S_1^2$，以及$\Lambda = 1 + (X_1 + X_2) x + X_1 X_2 x^2$。对一个错误，$S_1 = X_1 \ne 0$，且$S_3 = S_1^3$，所以最后一个系数是0，且$\Lambda = 1 + X_1 x$。因此接收端检验$S_3 = S_1^3$是否成立。
:::

::: solution exr:bwd-transform
递推式为$S_j = -5 S_{j-2} = 2 S_{j-2}$。所以$S_5 = 4$，$S_6 = 4 = S_0$。由于在$\mathbb{F}_7$中$n = 6 = -1$，逆变换为$e_i = -\sum_{j=0}^{5} S_j 3^{-ij}$，其中$(S_0, \dots, S_5) = (4, 1, 1, 2, 2, 4)$。例如$3^{-1} = 5$，以及
$$ e_1 = -(4 + 1 \cdot 5 + 1 \cdot 4 + 2 \cdot 6 + 2 \cdot 2 + 4 \cdot 3) = -41 = 1 . $$
结果是$e = (0, 1, 0, 0, 3, 0)$，如@ex:bwd-key所示。
:::

::: solution exr:bwd-erasures-sharp
取两个距离为$d = n - k + 1 \le 2e + s$的码字$c$和$c'$。擦除$s$个位置，其中尽可能多地擦除$c$与$c'$不同的位置。最多剩下$2e$个满足$c_i \ne c'_i$的位置。设$y$在其中最多与$c$一致$e$个位置，在其余位置上与$c'$一致，也最多一致$e$个位置。当$c_i = c'_i$时，令$y_i = c_i$。那么$y$既可能来自$c$，也可能来自$c'$，而解码器最多返回其中一个。
:::

::: solution exr:bwd-lean
```lean
import Mathlib.Algebra.Polynomial.FieldDivision

open Polynomial

theorem bezout {F : Type*} [Field F] [DecidableEq F] (a b : F[X]) :
    ∃ s t : F[X], a * s + b * t = EuclideanDomain.gcd a b :=
  ⟨_, _, (EuclideanDomain.gcd_eq_gcd_ab a b).symm⟩
```

该陈述针对最后一行。解码器会提前停止：当它第一次遇到次数小于$t$的$r_i$时，就需要该处的$t_i$的次数。
:::

::: solution exr:bwd-rank
由@thm:bwd-pgz的证明，$H_\nu$的秩至多为$w$。$H_\nu$的前$w$行和列构成$H_w$，它是可逆的，所以秩至少为$w$。对于$w = 0$，该矩阵为 0。

在$\mathbb{F}_7$上取$X_1 = 1$、$Y_1 = 1$、$X_2 = 3$、$Y_2 = 2$。于是$S_1 = 1 + 6 = 0$，所以$H_1$是奇异的，而$w = 2$。
:::

::: solution exr:bwd-euclid-points
我们有$\deg r_0 = n \ge t + k$，所以$i \ge 1$和$\deg r_{i-1} \ge t + k$。由@prop:ffc-euclid-degrees得$\deg t_i = n - \deg r_{i-1} \le t$，以及$t_i \ne 0$。由$r_i = s_i P + t_i R$得到对所有$j$都有$r_i(\alpha_j) = y_j t_i(\alpha_j)$。因此$r_i - f t_i$的次数小于$t + k$，且它在$n - w \ge t + k$个正确点处为零。所以$r_i = f t_i$。

插值和欧几里得算法都需要$O(n^2)$次运算，为$P$所做乘积的次数也相同。
:::

::: solution exr:bwd-erasure-locator
1. $y$中所有错误字母都位于那$e + s$个错误和擦除位置上。按@def:bwd-error-evaluator在所有这类位置上取$\Omega$。在擦除位置上的值可以是0。与@thm:bwd-key-equation的证明一样，$\Lambda \Gamma S \equiv \Omega$，且$\deg \Omega < e + s$。如果$X_l$是某个错误的位置，那么$\Omega(X_l^{-1}) = Y_l X_l \prod (1 - X X_l^{-1}) \ne 0$，其中$X$遍历其余位置。
2. 我们有$A\Omega \equiv A\Lambda T \equiv \Lambda B \pmod{x^{2t}}$。由于$e \le u$，两边次数都小于$e + u + s \le 2u + s \le 2t$。所以$A\Omega = \Lambda B$。由第1部分，$\Lambda$与$\Omega$互素，所以$A = h\Lambda$和$B = h\Omega$。
:::

::: solution exr:bwd-count
取一个长度为$M$、复杂度为$L$的序列，并添加一项。新项取某一个值时，寄存器不会失效，且$L$保持不变。新项取其余$q - 1$个值时，根据@thm:bwd-massey的证明，新的复杂度为$\max(L, M + 1 - L)$。所以当$1 \le L \le M + 1$且$A_M(M + 1) = 0$时：

- 当$2L \le M$时，有$A_{M+1}(L) = A_M(L)$；
- 当$2L = M + 1$时，有$A_{M+1}(L) = q A_M(L)$；
- 当$2L \ge M + 2$时，有$A_{M+1}(L) = q A_M(L) + (q - 1) A_M(M + 1 - L)$。

对于$M = 1$，公式成立：$A_1(0) = 1$和$A_1(1) = q - 1$。假设它对$M$成立。第一种情况下，最小值为$2L - 1$，无论$M$还是$M + 1$均成立。第二种情况下，$M$时为$M - 1$，$M + 1$时为$M = 2L - 1$。第三种情况下，先设$L \le M$。$A_M(L)$和$A_M(M + 1 - L)$都已知，其和为
$$ (q - 1) q^{2M - 2L + 1} + (q - 1)^2 q^{2M - 2L + 1} = (q - 1) q^{2(M+1) - 2L} . $$
对于$L = M + 1$，和为$(q - 1) A_M(0) = q - 1$。数$A_{M+1}(0)$等于1。
:::

::: solution exr:bwd-compute
`TestDecoders`对$\operatorname{RS}_{256}[255, 223]$做了这样的测试。有16个错误时，全部1000个词都能正确解码。有17个错误时，全部1000个词都失败，且四个解码器的结果一致。根据@ex:bwd-balls，一个随机词落在球内的概率为$2.6 \cdot 10^{-14}$，所以在1000次试验中预计不会出现错误的码字。

`TestSmallCodes`对$\operatorname{RS}_{16}[15, 11]$做了这样的测试。有2个错误时，所有词都正确。有3个错误时，1000个词中有300个得到错误的码字，700个失败。这与商$0.364$的大小相同。
:::

::: hint exr:bwd-paper
第一部分用@thm:bwd-massey的证明：$B$的长度为$L_B = j' + 1 - L$，末尾为$m = M - j'$。第二部分假设各行线性相关，设$j_0$为依赖关系中的最后一行。那么长度为$j_0 - L$的寄存器生成$s_0, \dots, s_{j_0 - 1}$。与@prop:bwd-massey-length比较。第三部分读论文标题：标题提到了这两个主题。
:::
