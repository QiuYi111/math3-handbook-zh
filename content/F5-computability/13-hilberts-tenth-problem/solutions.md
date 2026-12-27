---
title: 答案与解法
---

## 自我检测

::: answer chk:mrdp-problem
1. $a = 2x$ 和 $a = 3x + 1$。
2. $a \ne b$当且仅当存在某个$x$使$(a - b)^2 = x + 1$成立。
3. 若用$x_1$代替$x_1 + 2$，值$x_1 = 1$就会得到$a = x_2 + 2$，即从$2$往后的所有数，素数也包括在内。
:::

::: answer chk:mrdp-goal
1. 不能。$K$是递归可枚举集，因此根据@thm:mrdp-mrdp它是丢番图集；但$\overline{K}$不是递归可枚举集（@prop:cenum-k-ce），因此根据@thm:mrdp-ce它不是丢番图集。
2. 没有它，$1 - p^2$的正值只有$1$。因子$a$在$p(a, x) = 0$时使这个值等于$a$。
3. 若能判断在$\mathbb{Z}$上是否有解，通过@sec:mrdp-problem中的四平方替换，就能判断在$\mathbb{N}$上是否有解；而在$\mathbb{N}$上没有这样的方法。
:::

::: answer chk:mrdp-pell
1. $x_3(3) = 99$ 和 $y_3(3) = 35$，以及 $99^2 - 8 \cdot 35^2 = 9801 - 9800 = 1$。
2. 由第1问以及$a - 1 = 4$，可得$y_{10}(5) \equiv 10 \equiv 2 \pmod 4$。
3. 在$i = 0$时不成立：取$a = 2$、$n = 1$，则$x_0 \equiv x_2 \pmod{x_1}$，而$2$既不是$0$也不是$4$。
:::

::: answer chk:mrdp-exponential
1. 方程（7），其中代入（5）中的$t \equiv j \pmod{4y}$来自$b \equiv 1 \pmod{4y}$。方程（6），其中代入（5）中的$s \equiv x_j \pmod u$来自$b \equiv a \pmod u$。
2. 是的：$5 = 101_2$和$13 = 1101_2$。确实$\binom{13}{5} = 1287$是奇数。
3. $\binom{n}{i}$必须小于底数，否则进位会把它们混在一起；它们最大可达$2^n$。
:::

::: answer chk:mrdp-bounded
1. 每一个素数$p \le Q$整除$Q! = t$，且没有任何素数同时整除$t$和$1 + kt$。
2. $288 = 15 \cdot 19 + 3$.
3. 需要一个$Q$，它大于$u$，并且对所有见证值都界定$|P|$，使每个模$p > Q$的余数都是某个见证值$x_i \le u$。没有$u$，就不存在这样的$Q$。@cor:mrdp-bounded则通过把$u$设为未知量来取消这一上界。
:::

::: answer chk:mrdp-theorem
1. $\forall z < t \, \psi$的情况，通过@cor:mrdp-bounded。
2. $L_1$的数字是$1, 0, 0, 1, 0, 0, 1, 0$，$M_1$有$1, 0, 0, 1, 0, 0, 0, 0$。
3. 一个指令不会改变的寄存器在整个运行过程中保持$0$，因此$\mathrm{dec}(z, n + 1)$总是跳转到$n + 1$。
:::

## 练习题

::: solution exr:mrdp-odd-composites
$a = (2x + 3)(2y + 3)$：两个因子都是奇数且至少为$3$，并且每个奇合数都有这样的分解。
:::

::: solution exr:mrdp-order
$x \le y$等于$\exists w \, (x + w = y)$。那么$z = \max(x, y)$等于$(z = x \wedge y \le x) \vee (z = y \wedge x \le y)$，且$\min$与$\le$互为逆序。使用@prop:mrdp-closure。
:::

::: solution exr:mrdp-descent
这一步是$(x, y) \mapsto (2x - 3y, 2y - x)$。它依次给出$(26, 15)$、$(7, 4)$、$(2, 1)$、$(1, 0)$，共四步，所以$(97, 56) = (x_4(2), y_4(2))$。
:::

::: solution exr:mrdp-coprime
对$a, b \ge 1$，$\gcd(a, b) = 1$当且仅当存在某个$x, y \in \mathbb{N}$使$a x = b y + 1$成立。若$\gcd(a, b) = 1$，则取$x \ge 1$满足$a x \equiv 1 \pmod b$。反过来，任一公因数都整除$1$。由于$\gcd(a, 0) = a$，该集合就是$\{ (a, b) : \exists x \, \exists y \, a x = b y + 1 \} \cup \{ (0, 1) \}$，而这一方程还包含$(1, 0)$。
:::

::: solution exr:mrdp-not-divides
$x \nmid y$当且仅当（$x = 0$且$y \ge 1$）或（$y = q x + r$且$1 \le r < x$）。两部分都是丢番图集，分别用到$r = s + 1$和$r + w + 1 = x$，它们的并集也是丢番图集。
:::

::: solution exr:mrdp-double
取$m = n$，由$d y_n^2 = x_n^2 - 1$可得$x_{2n} = x_n^2 + d y_n^2 = 2 x_n^2 - 1$，又有$y_{2n} = 2 x_n y_n$。所以$x_6(2) = 2 \cdot 676 - 1 = 1351$和$y_6(2) = 2 \cdot 26 \cdot 15 = 780$。
:::

::: solution exr:mrdp-mod-a
对$n$进行归纳，并结合$x_{n + 1} = 2a x_n - x_{n - 1}$。模$a - 1$时，有$2a \equiv 2$和$x_0 = 1$，$x_1 = a \equiv 1$，以及$2 - 1 = 1$。模$a + 1$时，有$2a \equiv -2$和$x_1 = a \equiv -1$，以及$-2 (-1)^n - (-1)^{n - 1} = (-1)^{n + 1}$。
:::

::: solution exr:mrdp-power-two
$a$不是$2$的幂，当且仅当$a = 0$成立或$a$有至少为$3$的奇因数。因此，该集合是$\{ 0 \} \cup \{ (2x + 3)(y + 1) : x, y \in \mathbb{N} \}$，它是两个丢番图集的并集。$2$的幂构成$\{ a : \exists k \, a = 2^k \}$，由@thm:mrdp-exponential和@prop:mrdp-closure可知它是丢番图的。
:::

::: solution exr:mrdp-primes-bounded
$p$是质数，当且仅当$p \ge 2$和$\forall k \le p \, (k \le 1 \vee k = p \vee k \nmid p)$成立。方括号中的关系由@exr:mrdp-not-divides和@prop:mrdp-closure可知是丢番图的，因此@cor:mrdp-bounded连同$y = p$使整个关系成为丢番图的。
:::

::: solution exr:mrdp-register-small
这段连分数展开是$(1; 0, 3)$，$(2; 0, 2)$，因此$s = 1$。我们需要$B/2 > 2$和$B/2 > 3 + 1$，所以需要$K = 4$和$B = 16$。于是$I = 17$，$R_1 = 3 + 2 \cdot 16 = 35$，$Z_1 = 17$，$L_1 = 1$，$L_2 = 16$，$M_1 = 1$，以及$X_1 = 16$。对于$R_1$，条件（9）写作$35 + 16 = 51 \equiv 3 + 16 \cdot 35 = 563 \pmod{256}$，它成立。`TestRegisterSmall`核验了这些数。
:::

::: solution exr:mrdp-pell-units
若$y \ge 1$，则$x^2 = 1 + d y^2 \ge a^2$，所以$x + y \sqrt{d} \ge \varepsilon$。设$\alpha = x + y \sqrt{d} \ge 1$，并选取$n$，使得$\varepsilon^n \le \alpha < \varepsilon^{n + 1}$。于是$\beta = \alpha (a - \sqrt{d})^n = r + s \sqrt{d}$，其中$r, s$、$r^2 - d s^2 = 1$和$1 \le \beta < \varepsilon$为整数。其逆$r - s \sqrt{d}$属于$(0, 1]$，所以$r > 0$且$s \ge 0$。由第一部分知$(r, s) = (1, 0)$，因此$\alpha = \varepsilon^n$。
:::

::: solution exr:mrdp-gcd-y
若$m = 0$或$n = 0$，则结论显然成立，因为$y_0 = 0$。设$g = \gcd(m, n)$。根据@prop:mrdp-congruences的第4部分，$y_g$整除$y_m$和$y_n$。反之，写作$u m = v n + g$，其中$u, v \in \mathbb{N}$。那么$y_{um} = x_g y_{vn} + x_{vn} y_g$。任何$y_m$和$y_n$的公因数$c$都整除$y_{um}$和$y_{vn}$，从而$x_{vn} y_g$。由于$\gcd(x_{vn}, y_{vn}) = 1$，故$c \mid y_g$。
:::

::: solution exr:mrdp-infinitely-many
给定$p(x_1, \dots, x_k)$，把它看作关于$x_1, \dots, x_k, z$的多项式，其中不出现$z$。它在$\mathbb{N}^{k + 1}$中有无穷多个零点，当且仅当$p$在$\mathbb{N}^k$中有一个零点。因此，解决这个新问题的算法就能解决希尔伯特问题，这与@thm:mrdp-tenth矛盾。
:::

::: solution exr:mrdp-positive
$p(x_1, \dots, x_k) = 0$在$\mathbb{N}$中有解，当且仅当$p(x_1 - 1, \dots, x_k - 1) = 0$在正整数中有解。若有处理正整数的算法，就能解决$\mathbb{N}$上的问题，这与@thm:mrdp-tenth矛盾。
:::

::: solution exr:mrdp-matiyasevich1970
恒等式在$n = 0$处成立，在$n + 1$处的值是$F_{n + 2} F_n - F_{n + 1}^2$，它等于在$n$处的值的相反数。讨论解时，对$y$归纳。若$y \le 1$，则解为$(0, 1)$和$(1, 1)$。若$y \ge 2$，则$1 \le x < y$，而$y > 2x$将推出$y(y - x) - x^2 > x^2 \ge 1$。所以$(y - x, x)$是一个解，满足$y - x \le x < y$，且等于$(F_n, F_{n + 1})$，因此$(x, y) = (F_{n + 1}, F_{n + 2})$。

取$Q = \left(\begin{smallmatrix} 1 & 1 \\ 1 & 0 \end{smallmatrix}\right)$，则$Q^n = F_n Q + F_{n - 1} \mathrm{Id}$，所以$Q^{nl} \equiv F_{n - 1}^l \mathrm{Id} + l F_{n - 1}^{l - 1} F_n Q \pmod{F_n^2}$和$F_{nl} \equiv l F_{n - 1}^{l - 1} F_n$。如同@prop:mrdp-congruences的第4部分，由$F_n \mid F_m$可得对$n \ge 3$有$m = nl$。写作$m = qn + r$，其中$0 \le r < n$。若$q \ge 1$，则由加法公式$F_{i + j} = F_i F_{j + 1} + F_{i - 1} F_j$可得$F_m = F_{qn} F_{r + 1} + F_{qn - 1} F_r$。这里$F_n \mid F_{qn}$，由恒等式得$\gcd(F_{qn}, F_{qn - 1}) = 1$，所以$F_n \mid F_r$。这也适用于$q = 0$，而$F_r < F_n$推出$r = 0$。于是$F_n^2 \mid F_m$给出$F_n \mid l F_{n - 1}^{l - 1}$，所以$F_n \mid l$。
:::

::: solution exr:mrdp-davis1973
若$p = rs$，其中$1 < r < p$，则$r \mid (p - 1)!$。若$p$是质数，则$(p - 1)!$的任何因数都不能被$p$整除。因此$p$是质数，当且仅当$p \ge 2$、$m = (p - 1)!$和$\gcd(m, p) = 1$成立；由@prop:mrdp-binomial和@exr:mrdp-coprime可知这是丢番图的。孪生质数就是这样的$p$：$p$和$p + 2$都是质数，这是一个合取。该集合是否无穷是一个形如$\forall n \, \exists p > n$的陈述，不是可解性问题；而由@exr:mrdp-infinitely-many可知，没有一般方法能判定这类陈述。
:::

::: solution exr:mrdp-compute
1. `CheckPell`没有发现失败。它检查方程、界和加法公式，并对不超过$50$的每个下标检查@prop:mrdp-congruences的第1、3、4部分；对$m \le 12$，它检查第5部分和@prop:mrdp-step-down，模$x_m$。
2. `Check`对所有偶数输入都通过，且$s = 3x/2 + 1$：每两次减一用三步，第1行的最后一次测试用一步。
3. $R_1$的条件（9）不成立，因为各位数字已不再按这段运行顺序排列。
:::

::: solution exr:mrdp-lean
```lean
import Mathlib.NumberTheory.PellMatiyasevic

example : (26 : ℤ) ^ 2 - 3 * 15 ^ 2 = 1 := by norm_num

example (n : ℕ) :
    Pell.xn (by norm_num : 1 < 2) n * Pell.xn (by norm_num : 1 < 2) n
      - 3 * Pell.yn (by norm_num : 1 < 2) n * Pell.yn (by norm_num : 1 < 2) n = 1 :=
  Pell.pell_eq (by norm_num : 1 < 2) n
```

在 Mathlib 中，`Pell.pell_eq`指出$x_n^2 - (a \cdot a - 1) y_n^2 = 1$在$\mathbb{N}$中成立，对于$a = 2$，因子$2 \cdot 2 - 1$经计算化为$3$。这是@def:mrdp-pell-sequence的恒等式，而$(26, 15)$是具有$n = 3$的数对。
:::
