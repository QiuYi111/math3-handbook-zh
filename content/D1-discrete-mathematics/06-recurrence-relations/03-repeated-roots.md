---
title: 重根
---

规则$a_n = 4a_{n-1} - 4a_{n-2}$的特征多项式是$x^2 - 4x + 4 = (x - 2)^2$，它只有一个根 2。数列$2^n$满足这个规则，它的倍数$b 2^n$也满足。但它们不能适合所有初值：$b 2^n$必须满足$a_1 = 2a_0$。我们需要第二个解。试试$a_n = n 2^n$：
$$ n 2^n - 4(n-1) 2^{n-1} + 4(n-2) 2^{n-2} = 2^n \bigl( n - 2(n - 1) + (n - 2) \bigr) = 0 . $$
所以$n 2^n$也是一个解，$(b_1 + b_2 n) 2^n$也是。有了$a_0 = b_1$和$a_1 = 2b_1 + 2b_2$，这些解能适合任何初值。本节说明，对每个重根都是如此。

## 定理

回忆中学代数：多项式$p$的根$r$的重数为$m$，是指$p(x) = (x - r)^m q(x)$，其中$q(r) \ne 0$。次数为$k$的复系数多项式可以分解为因式$x - r$，所以它有如下形式
$$ p(x) = (x - r_1)^{m_1} (x - r_2)^{m_2} \cdots (x - r_s)^{m_s} , $$
其中根$r_1, \dots, r_s$互不相同，重数为$m_1 + \dots + m_s = k$。在下一个定理中，“次数小于$m$的多项式”可以是零多项式。

::: theorem thm:repeated-roots-solution (重根)
考虑一个齐次线性递推关系，它的特征多项式有互不相同的根$r_1, \dots, r_s$，重数分别为$m_1, \dots, m_s$。数列$(a_n)$是解，当且仅当存在多项式$q_1, \dots, q_s$，使$q_j$的次数小于$m_j$，并且
$$ a_n = q_1(n) r_1^n + q_2(n) r_2^n + \dots + q_s(n) r_s^n \qquad \text{for each } n \ge 0 . $$
:::

::: lean thm:repeated-roots-solution
:::

当所有根都是单根时，每个$q_j$都是常数，定理就变成@thm:distinct-roots-solution。对于规则$a_n = 4a_{n-1} - 4a_{n-2}$，它给出的解是$(b_1 + b_2 n) 2^n$，这正是我们手工求出的解。$q_j$一共有$m_1 + \dots + m_s = k$个系数，每个起始值对应一个。

::: example ex:rec-double-root (二重根)
用$a_0 = 2$和$a_1 = 3$解$a_n = 6a_{n-1} - 9a_{n-2}$。特征多项式是$x^2 - 6x + 9 = (x - 3)^2$。所以$a_n = (b_1 + b_2 n) 3^n$，由初值得$b_1 = 2$和$3(b_1 + b_2) = 3$，因此$b_2 = -1$和$a_n = (2 - n) 3^n$。检验：规则给出$a_2 = 18 - 18 = 0$，公式也给出同样结果。
:::

::: example ex:rec-polynomial-solutions (1 为三重根)
规则$a_n = 3a_{n-1} - 3a_{n-2} + a_{n-3}$的特征多项式是$x^3 - 3x^2 + 3x - 1 = (x - 1)^3$。因为$1^n = 1$，它的解正好是次数不超过 2 的多项式$q(n)$。设一个数列满足这个规则，且前三项是 1、3、6。那么它就是三角数数列$\binom{n+2}{2}$，因为三角数数列满足这个规则，且前几项相同。
:::

@fig:rec-growth比较了单根和重根的解。根$r > 1$给出指数增长，较大的根占优势。重根 1 给出一个多项式，它的增长比任何幂$r^n$（$r > 1$）都慢。

::: figure fig:rec-growth {fig=d1-recurrence-growth width=0.85}
四个线性递推关系的解，横轴以 2 的幂为刻度：$2^n$（根 2）、$F_{n+1}$（根$\phi$和$\psi$）、$(n + 1)^2$（三重根 1）和$n + 1$（二重根 1）。等比数列$r^n$在这个刻度上是一条直线，斜率为$\log_2 r$；多项式则向下弯曲。
:::

## 证明

证明一次处理一个根。对一个数$r$和数列$a = (a_n)$，用$\Delta_r a$表示各项为
$$ (\Delta_r a)_n = a_{n+1} - r a_n . $$
对多项式$p(x) = e_0 + e_1 x + \dots + e_k x^k$，用$L_p a$表示各项为
$$ (L_p a)_n = e_0 a_n + e_1 a_{n+1} + \dots + e_k a_{n+k} , $$
的数列，并称当$L_p a$是零数列时，$a$满足$p$。一个数列是特征多项式为$p$的齐次递推关系的解，当且仅当它满足$p$：这就是把规则@eq:rec-linear中的$n$换成$n + k$。$\Delta_r$和$L_p$都保持数列的加法与数乘。

::: lemma lem:rec-peel (去掉一个根)
设$p(x) = (x - r) p_1(x)$。对每个数列$a$，
$$ L_p a = L_{p_1} (\Delta_r a) = \Delta_r (L_{p_1} a) . $$
特别地，$a$满足$p$当且仅当$\Delta_r a$满足$p_1$。
:::

::: proof
记$p_1(x) = g_0 + g_1 x + \dots + g_{k-1} x^{k-1}$。那么
$$ p(x) = \sum_{i=0}^{k-1} g_i x^{i+1} - r \sum_{i=0}^{k-1} g_i x^i , $$
所以$L_p a$的第$n$项是$\sum_i g_i a_{n+i+1} - r \sum_i g_i a_{n+i}$。这就是$\sum_i g_i (\Delta_r a)_{n+i}$，即$L_{p_1} (\Delta_r a)$的第$n$项。它也是$(L_{p_1} a)_{n+1} - r (L_{p_1} a)_n$，即$\Delta_r (L_{p_1} a)$的第$n$项。
:::

::: lean lem:rec-peel
:::

接下来看$\Delta_r$对数列$q(n) s^n$的作用，其中$q$是多项式，$s \ne 0$是数。按定义，
$$ \Delta_r \bigl( q(n) s^n \bigr) = \bigl( s \, q(n+1) - r \, q(n) \bigr) s^n . $$ {#eq:rec-delta}

::: lemma lem:rec-step (走一步)
设$r, s \ne 0$，设$Q$是次数为$d$的多项式。

1. 若$s \ne r$，则$\Delta_r$把每个$q(n) s^n$（$\deg q = d$）映到某个$Q'(n) s^n$（$\deg Q' = d$）。每个$Q(n) s^n$都是某个$q(n) s^n$（$\deg q = d$）的$\Delta_r$。
2. 若$s = r$，则$\Delta_r$把每个$q(n) r^n$（$\deg q = d$）映到某个$Q'(n) r^n$（$\deg Q' < d$）。每个$Q(n) r^n$都是某个$q(n) r^n$（$\deg q = d + 1$）的$\Delta_r$。
:::

::: proof
设$q$的首项为$c n^d$。由@eq:rec-delta，$\Delta_r (q(n) s^n) = Q'(n) s^n$，其中$Q'(n) = s q(n+1) - r q(n)$。由二项式定理，$q(n+1)$的首项也是$c n^d$。

1. 若$s \ne r$，则$Q'$的首项是$(s - r) c n^d \ne 0$，所以$\deg Q' = d$。第二个结论对$d$用强归纳法。设$Q$的首项为$e n^d$，令$q_0(n) = \frac{e}{s - r} n^d$。则$\Delta_r (q_0(n) s^n) = Q_0(n) s^n$，其中$Q_0$与$Q$的首项相同。所以$Q - Q_0$的次数小于$d$，或者为零。由归纳假设，$(Q - Q_0)(n) s^n$是某个$q_1(n) s^n$（$\deg q_1 < d$）的$\Delta_r$，而$q = q_0 + q_1$可行，因为$\Delta_r$保持和。
2. 若$s = r$，则$Q'(n) = r \bigl( q(n+1) - q(n) \bigr)$，项$c n^d$相消。所以$\deg Q' < d$。对于第二个结论，$(n+1)^{d+1} - n^{d+1}$的首项是$(d + 1) n^d$。所以$q_0(n) = \frac{e}{(d+1) r} n^{d+1}$给出一个$Q_0$，其首项为$e n^d$，归纳步骤与第一部分相同。
:::

::: lean lem:rec-step
:::

::: proof (重根定理的证明)
我们对阶数$k$进行归纳。当$k = 1$时，规则是$a_{n+1} = r_1 a_n$，它的解是数列$a_0 r_1^n$，定理成立。设$k \ge 2$，写成$p(x) = (x - r) p_1(x)$，其中$r = r_s$。多项式$p_1$与$p$的根和重数相同，只是$r$的重数变为$m_s - 1$，且当$m_s = 1$时它会消失。由归纳假设，定理对$p_1$成立。

设$a_n = \sum_j q_j(n) r_j^n$，其中$\deg q_j < m_j$。由@lem:rec-step得$\Delta_r a = \sum_j Q_j(n) r_j^n$，其中$\deg Q_j < m_j$（对$j < s$），且$\deg Q_s < m_s - 1$。由对$p_1$的定理，$\Delta_r a$满足$p_1$；再由@lem:rec-peel，$a$满足$p$。

反过来，设$a$满足$p$。由@lem:rec-peel，$\Delta_r a$满足$p_1$，所以$\Delta_r a = \sum_j Q_j(n) r_j^n$，次数如上。由@lem:rec-step，存在数列$u_n = \sum_j q_j(n) r_j^n$，使$\Delta_r u = \Delta_r a$；对$j < s$，$\deg q_j = \deg Q_j < m_j$；且$\deg q_s \le \deg Q_s + 1 < m_s$。于是$\Delta_r (a - u) = 0$，即对每个$n$都有$a_{n+1} - u_{n+1} = r (a_n - u_n)$。所以$a_n - u_n = c r^n$，其中$c = a_0 - u_0$。于是$a_n = u_n + c r^n$，这正是定理的形式：把$c$加到$q_s$的常数项上。
:::

这个证明也适用于每个阶数$k$，从而完成了@thm:distinct-roots-solution的证明。用 A1 线性代数的语言说，这些解构成一个维数为$k$的向量空间，数列$n^i r_j^n$（$i < m_j$）是一组基。第 7 章用生成函数和部分分式以另一种方式得到同样的公式。

::: check chk:rec-repeated
1. 求解$a_n = 4a_{n-1} - 4a_{n-2}$，使用$a_0 = 0$和$a_1 = 2$。
2. 某递推关系的特征多项式是$(x - 1)^2 (x + 2)$。写出它的解的形式。
3. $a_n = n^2 2^n$是$a_n = 4a_{n-1} - 4a_{n-2}$的解吗？
:::
