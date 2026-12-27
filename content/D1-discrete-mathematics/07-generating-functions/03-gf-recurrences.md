---
title: 递推关系与部分分式
---

第六章通过假设解的形式为$r^n$，并利用一个定理——所有解都是这种形式项的和——来求解线性递推关系。生成函数无需猜测即可得到相同的解。该方法有四个步骤，汉诺塔问题展示了这四个步骤。

::: example ex:gf-hanoi (汉诺塔问题再次出现)
移动的次数满足 $T_0 = 0$ 和 $T_n = 2T_{n-1} + 1$，对于 $n \ge 1$。设 $T(x) = \sum_{n \ge 0} T_n x^n$。

1. 将$n$的规则乘以$x^n$，并在所有$n \ge 1$上相加：$\sum_{n \ge 1} T_n x^n = 2x \sum_{n \ge 1} T_{n-1} x^{n-1} + \sum_{n \ge 1} x^n$。
2. 将每个和用 $T(x)$ 和已知级数 $T(x) - T_0 = 2x T(x) + \frac{x}{1 - x}$ 表示。
3. 解$T(x)$：$T(x) = \frac{x}{(1 - x)(1 - 2x)}$。
4. 将分数拆分为简单分数，并读出系数。这里 $x = (1 - x) - (1 - 2x)$，所以
$$ T(x) = \frac{1}{1 - 2x} - \frac{1}{1 - x} = \sum_{n \ge 0} (2^n - 1) x^n , $$
以及$T_n = 2^n - 1$，如第六章所述。
:::

## 有理生成函数

第2步适用于所有常系数线性递推关系，且总是得到两个多项式之比。

::: theorem thm:gf-rational (递推关系与分数)
设$k \ge 1$，设$c_1, \dots, c_k$为数，且设$Q(x) = 1 - c_1 x - c_2 x^2 - \dots - c_k x^k$。一个序列$(a_n)$满足
$$ a_n = c_1 a_{n-1} + c_2 a_{n-2} + \dots + c_k a_{n-k} \qquad \text{for each } n \ge k $$
当且仅当$A(x) Q(x)$是次数小于$k$的多项式$P(x)$时成立。则$A(x) = \frac{P(x)}{Q(x)}$，且$P$的系数来自$a_0, \dots, a_{k-1}$。
:::

::: proof
设 $a_m = 0$等于 $m < 0$。由 @eq:gf-convolution可知，$A(x) Q(x)$中 $x^n$的系数为 $a_n - c_1 a_{n-1} - \dots - c_k a_{n-k}$。该系数对每个 $n \ge k$都为 0，当且仅当该规则对每个 $n \ge k$成立，这正是 $A(x)Q(x)$是次数小于 $k$的多项式的意义。由于 $Q$的常数项为 1，它有逆元（@prop:gf-inverse），且 $A = P/Q$成立。$P$的系数是 $x^n$在 $AQ$中关于 $n < k$的系数，且仅使用 $a_0, \dots, a_{n}$。
:::

::: lean thm:gf-rational
:::

多项式$Q$是第六章特征多项式倒过来写的。该规则的特征多项式为$\chi(x) = x^k - c_1 x^{k-1} - \dots - c_k$（@def:recurrence-characteristic-polynomial），且$Q(x) = x^k \chi(1/x)$。若$\chi(x) = (x - r_1)^{m_1} \cdots (x - r_s)^{m_s}$具有互异的根$r_i$，则
$$ Q(x) = x^{m_1}\Bigl(\frac{1}{x} - r_1\Bigr)^{m_1} \cdots \, x^{m_s} \Bigl(\frac{1}{x} - r_s\Bigr)^{m_s} = (1 - r_1 x)^{m_1} \cdots (1 - r_s x)^{m_s} , $$
因为$m_1 + \dots + m_s = k$。所以$\chi$的根出现在$Q$中作为因子$1 - r x$。如果$c_k \ne 0$，则根不为0。

## 部分分式

第4步使用了多项式代数中的一个事实。这里我们不加证明地使用它；证明需要多项式带余除法。

::: remark rem:gf-partial-fractions (部分分式)
设 $Q(x) = (1 - r_1 x)^{m_1} \cdots (1 - r_s x)^{m_s}$ 为互异的非零数 $r_i$，设 $P$ 是次数小于 $m_1 + \dots + m_s$ 的多项式。则存在数 $b_{ij}$ 使得
$$ \frac{P(x)}{Q(x)} = \sum_{i=1}^{s} \sum_{j=1}^{m_i} \frac{b_{ij}}{(1 - r_i x)^j} . $$
:::

要找出这些数$b_{ij}$，可将等式两边乘以$Q(x)$，并比较系数，或代入适当的值$x$到由此得到的多项式恒等式中。通过@eq:gf-negative-powers可知，每个简单分数都有已知的级数：
$$ [x^n] \frac{1}{(1 - r x)^j} = \binom{n + j - 1}{j - 1} r^n , $$
且$\binom{n + j - 1}{j - 1}$是关于$n$的次数为$j - 1$的多项式。因此$a_n$是若干项$q_i(n) r_i^n$的和，其中$q_i$是次数小于$m_i$的多项式。这再次是第六章的@thm:distinct-roots-solution和@thm:repeated-roots-solution，现在无需猜测，也无需单独处理重根。

::: example ex:gf-fibonacci (斐波那契数列)
规则$F_n = F_{n-1} + F_{n-2}$结合$F_0 = 0$和$F_1 = 1$得到$Q(x) = 1 - x - x^2$和$P(x) = F_0 + (F_1 - F_0) x = x$，所以
$$ F(x) = \sum_{n \ge 0} F_n x^n = \frac{x}{1 - x - x^2} . $$ {#eq:gf-fibonacci}
特征多项式 $x^2 - x - 1$ 的根为 $\phi$ 和 $\psi$（@def:golden-ratio），因此 $1 - x - x^2 = (1 - \phi x)(1 - \psi x)$。由于 $\phi - \psi = \sqrt{5}$，
$$ \frac{1}{1 - \phi x} - \frac{1}{1 - \psi x} = \frac{(\phi - \psi) x}{(1 - \phi x)(1 - \psi x)} = \sqrt{5} \, F(x) . $$
由@eq:gf-geometric、$F_n = (\phi^n - \psi^n)/\sqrt{5}$可知，这就是比内公式（@thm:binet）。
:::

::: example ex:gf-repeated-root (重根)
设$a_0 = 1$、$a_1 = 4$和$a_n = 4a_{n-1} - 4a_{n-2}$为$n \ge 2$。这里$Q(x) = 1 - 4x + 4x^2 = (1 - 2x)^2$和$P(x) = a_0 + (a_1 - 4a_0) x = 1$。所以$A(x) = \frac{1}{(1 - 2x)^2}$，且由@eq:gf-negative-powers得$a_n = (n + 1) 2^n$。前几项$1, 4, 12, 32$符合该规则。
:::

## 带额外项的规则

规则中多出一项$f(n)$，将$f$的生成函数加入方程。若该级数为分数，例如$f(n) = Q(n) s^n$中的多项式$Q$，该方法不变。

::: example ex:gf-extra-term (一个额外项)
设$a_0 = 1$和$a_n = 2a_{n-1} + 3^n$对于$n \ge 1$。步骤1和2得到$A(x) - 1 = 2x A(x) + \frac{1}{1 - 3x} - 1$，所以
$$ A(x) = \frac{1}{(1 - 2x)(1 - 3x)} = \frac{3}{1 - 3x} - \frac{2}{1 - 2x} , $$
因为 $3(1 - 2x) - 2(1 - 3x) = 1$。所以 $a_n = 3^{n+1} - 2^{n+1}$。验证：$a_1 = 9 - 4 = 5 = 2 \cdot 1 + 3$。
:::

## 找零钱

生成函数在没有递推关系时也能用于计数。有多少种方法可以用1分和2分的硬币支付$n$分，且硬币的顺序无关？一种支付方式是一对整数$(e_1, e_2)$，其中$e_1, e_2 \ge 0$满足$e_1 + 2e_2 = n$。1分硬币对应的级数是$\sum_{e} x^{e} = \frac{1}{1 - x}$，2分硬币对应的级数是$\sum_e x^{2e} = \frac{1}{1 - x^2}$，根据乘积的计数意义，答案是
$$ [x^n] \frac{1}{(1 - x)(1 - x^2)} . $$
这里 $(1 - x)(1 - x^2) = (1 - x)^2 (1 + x)$，其部分分式为
$$ \frac{1}{(1 - x)^2 (1 + x)} = \frac{1/2}{(1 - x)^2} + \frac{1/4}{1 - x} + \frac{1/4}{1 + x} . $$
方法的数量是 $\frac{n + 1}{2} + \frac14 + \frac{(-1)^n}{4}$，即 $\lfloor n/2 \rfloor + 1$。直接计数也得到相同结果：2分硬币的数量 $e_2$ 从 0 到 $\lfloor n/2 \rfloor$。

::: proposition prop:gf-change (找零钱)
设$v_1, \dots, v_s$为互不相同的正整数。用面值为$v_1, \dots, v_s$的硬币支付$n$元，每种硬币可使用任意次，且顺序无关，共有多少种方法？
$$ [x^n] \frac{1}{(1 - x^{v_1}) (1 - x^{v_2}) \cdots (1 - x^{v_s})} . $$
:::

::: proof
一种付款方式是由整数$e_i \ge 0$组成的元组$(e_1, \dots, e_s)$，其中$e_i$是面值为$v_i$的硬币数量，且满足$e_1 v_1 + \dots + e_s v_s = n$。因子$\frac{1}{1 - x^{v_i}} = \sum_{e \ge 0} x^{e v_i}$是$e_i$的选择的生成函数，这些选择按其价值$e_i v_i$计数。由@prop:convolution-product，乘积中$x^n$的系数等于价值之和为$n$的元组个数。
:::

::: lean prop:gf-change
:::

五枚硬币分别为1分、5分、10分、25分和50分，计算机将这五个数列分别乘起来得到$x^{100}$。它发现有292种方法可以支付一美元，若不包含50分硬币，则只有242种方法。函数`Change`在`examples/D1/partitions`中通过逐个因子计算实现，如第5节所述的分拆方法。

::: check chk:gf-recurrences
1. 求 $Q(x)$ 和 $P(x)$ 的 @thm:gf-rational 对 $a_n = 3a_{n-1} - 2a_{n-2}$ 的 $a_0 = 2$ 和 $a_1 = 3$。
2. 将 $\frac{1}{(1 - x)(1 - 2x)}$ 拆分为简单分式并求其系数。
3. 用1分和2分的硬币有多少种方法可以支付10分？
:::
