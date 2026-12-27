---
title: 答案与解法
---

## 自我检测

::: answer chk:oar-addition
1. $2 + \omega = \omega$，$\omega + 2$已经是标准形式，并且$(\omega + 2) + \omega = \omega + (2 + \omega) = \omega \cdot 2$。
2. 例如$\alpha = \omega + 1$和$\beta = \omega + 2$：$\alpha + \omega$和$\beta + \omega$都是$\omega \cdot 2$。任意两个不同序数$\omega \cdot n + k$和$\omega \cdot n + k'$，只要$n \ge 1$，也有同样的性质。
3. 在$[0, \tfrac{1}{2})$中的点$\tfrac{1}{2} \bigl( 1 - \tfrac{1}{n + 1} \bigr)$处画出第一份$\omega$，在$[\tfrac{1}{2}, 1)$中画出第二份。点$(1, 0)$是第二份的第一个点，它下方有整个第一份，且正下方没有紧邻的点。它代表序数$\omega$。
:::

::: answer chk:oar-multiplication
1. $3 \cdot \omega = \omega$，$\omega \cdot 3 = \omega + \omega + \omega$，以及$(\omega \cdot 3) \cdot \omega = \omega \cdot (3 \cdot \omega) = \omega \cdot \omega = \omega^2$。
2. $\omega \cdot (\omega + 2) = \omega \cdot \omega + \omega \cdot 2 = \omega^2 + \omega \cdot 2$.
3. $(\omega + 2) \cdot 3 = (\omega + 2) + (\omega + 2) + (\omega + 2)$。中间的每个$2 + \omega$都是$\omega$，因此结果是$\omega \cdot 3 + 2$。
:::

::: answer chk:oar-exponentiation
1. $3^\omega = \sup_n 3^n = \omega$，$3^{\omega + 1} = 3^\omega \cdot 3 = \omega \cdot 3$，以及$\omega^{1 + \omega} = \omega^\omega$，因为$1 + \omega = \omega$。
2. 满足$f(0) = 1$、$f(1) = 7$和$f(2) = 4$的函数，即$(k_0, k_1, k_2) = (1, 7, 4)$。
3. 由@prop:oar-exp-laws的第3部分可得$(\omega^\omega)^\omega = \omega^{\omega \cdot \omega} = \omega^{\omega^2}$。
:::

::: answer chk:oar-division
1. $\omega \cdot 7 + 4 = \omega \cdot 2 \cdot 3 + (\omega + 4)$，所以$q = 3$且$r = \omega + 4 < \omega \cdot 2$。又有$(\omega + 1) \cdot \omega^2 = (\omega + 1) \cdot \omega \cdot \omega = \omega^2 \cdot \omega = \omega^3$，所以$q = \omega^2$且$r = 0$。
2. $\omega^2 - \omega = \omega^2$，因为$\omega + \omega^2 = \omega^2$。还有$(\omega^2 + \omega) - \omega^2 = \omega$。
3. 不是：若$\xi < \omega^2$，则$\xi + \omega < \omega^2$；若$\xi \ge \omega^2$，则$\xi + \omega > \omega^2$。也不是：因为$\xi + 1$是后继序数，$\omega^2$是极限序数。
:::

::: answer chk:oar-cantor-normal-form
1. $\omega \cdot 2 + 3 + \omega = \omega \cdot 2 + \omega = \omega \cdot 3$。又由@lem:oar-normal-arith的第3部分得$(\omega^2 + 1) \cdot \omega = \omega^{2 + 1} = \omega^3$，或者直接由$\sup_n (\omega^2 \cdot n + 1)$得。
2. $100 = 81 + 18 + 1 = 3^4 + 3^2 \cdot 2 + 1$.
3. $\omega^\omega = (2^\omega)^\omega = 2^{\omega \cdot \omega} = 2^{\omega^2}$，只有一个数位为$1$的项。
:::

::: answer chk:oar-computing
1. $\omega^\omega \cdot 2 + 1 < \omega^{\omega + 1}$，因为首项指数依次为$\omega < \omega + 1$。又$\omega^3 \cdot 5 + \omega > \omega^3 \cdot 5 + 7$，因为第二项中$1 > 0$。
2. $\omega \cdot 2 + 1$这一项被吸收：和为$\omega^3 + \omega^2 \cdot 4 + 3$。对于积，$(\omega + 1)^2 = (\omega + 1) \cdot \omega + (\omega + 1) = \omega^2 + \omega + 1$，然后$(\omega^2 + \omega + 1) \cdot (\omega + 1) = \omega^3 + \omega^2 + \omega + 1$。
3. 是：它是有限树，所以由@prop:oar-epsilon-zero可知它小于$\varepsilon_0$。不是：$\omega^{\varepsilon_0 + 1} = \varepsilon_0 \cdot \omega > \varepsilon_0 + 1$。
:::

::: answer chk:oar-goodstein
1. $100 = 3^4 + 3^2 \cdot 2 + 1$和$4 = 3 + 1$，所以$100 = 3^{3 + 1} + 3^2 \cdot 2 + 1$。然后$o_3(100) = \omega^{\omega + 1} + \omega^2 \cdot 2 + 1$和$B_3(100) = 4^{4 + 1} + 4^2 \cdot 2 + 1 = 1057$。
2. $2 = 2^1$提升为$3$，所以$g_1 = 2$，然后$g_2 = 1$和$g_3 = 0$。相应的序数是$\omega$、$2$、$1$、$0$。
3. $g_3 = 60 = 5^2 \cdot 2 + 5 \cdot 2$的底数提升到$6^2 \cdot 2 + 6 \cdot 2 = 84$，所以$g_4 = 83 = 6^2 \cdot 2 + 6 + 5$。一项$6$的一份变成数位$5 = 6 - 1$，序数从$\omega^2 \cdot 2 + \omega \cdot 2$降到$\omega^2 \cdot 2 + \omega + 5$。
:::

## 练习题

::: solution exr:oar-compute-sums
1. $3 + \omega + 5 = \omega + 5$.
2. $\omega + 3 + \omega^2 = \omega^2$.
3. $(\omega + 1) + (\omega + 1) = \omega + (1 + \omega) + 1 = \omega \cdot 2 + 1$.
4. $2 \cdot \omega \cdot 3 = \omega \cdot 3$，因为$2 \cdot \omega = \omega$。
5. $\omega \cdot 2 \cdot \omega = \omega \cdot (2 \cdot \omega) = \omega^2$.
6. $(\omega \cdot 2 + 1) \cdot 2 = \omega \cdot 2 + 1 + \omega \cdot 2 + 1 = \omega \cdot 4 + 1$.
7. $(\omega + 5) \cdot \omega = \omega^2$，由@lem:oar-normal-arith的第3部分得。
8. $\omega \cdot (\omega + 5) = \omega^2 + \omega \cdot 5$，由左分配律得。
:::

::: solution exr:oar-normal-forms
1. $\omega \cdot 3 + \omega^2 \cdot 2 + \omega^3 + 4 = \omega^3 + 4$，因为前两项被吸收。$(\omega^2 + \omega + 1) \cdot 3 = \omega^2 \cdot 3 + \omega + 1$，由@lem:oar-normal-arith的第2部分得。$(\omega + 2)^2 = (\omega + 2) \cdot \omega + (\omega + 2) \cdot 2 = \omega^2 + \omega \cdot 2 + 2$。而$\omega^{1 + \omega} = \omega^\omega$被$\omega^{\omega + 1}$吸收，所以最后一项是$\omega^{\omega + 1}$。
2. $2^{\omega + 3} = 2^\omega \cdot 2^3 = \omega \cdot 8$，还有$2^{\omega \cdot 2 + 1} = (2^\omega)^2 \cdot 2 = \omega^2 \cdot 2$。
3. $\omega + 5 = 2^\omega + 2^2 + 2^0$.
:::

::: solution exr:oar-which-equalities
1. 不成立：$1 + \omega = \omega \ne \omega + 1$。
2. 失败：$(1 + 1) \cdot \omega = \omega$，但$1 \cdot \omega + 1 \cdot \omega = \omega \cdot 2$。
3. 成立：@prop:oar-mul-laws的第3部分。
4. 失败：$(2 \cdot 2)^\omega = 4^\omega = \omega$，但$2^\omega \cdot 2^\omega = \omega^2$。
5. 成立：@prop:oar-exp-laws的第二部分。
6. 失败：$1 + \omega = 2 + \omega$。
7. 不成立，用同一个例子：$1 < 2$，但$1 + \omega = 2 + \omega$。
8. 成立：$\alpha^2 = \alpha^{1 + 1} = \alpha^1 \cdot \alpha = \alpha \cdot \alpha$。
:::

::: solution exr:oar-order-pictures
1. $\omega + 3$.
2. $3 + \omega = \omega$.
3. 先按第一个坐标排序时，这个集合是$\omega$个$3$，类型为$3 \cdot \omega = \omega$。先按第二个坐标排序时，它是$3$份$\mathbb{N}$，类型为$\omega \cdot 3$。
4. 对每个$m$，点$m - \tfrac{1}{n}$填满$[m - 1, m)$，构成$\omega$的一份副本，这些副本依次排列。类型是$\omega \cdot \omega = \omega^2$。
5. $\omega^3$，把@prop:oar-mul-type用两次得到，或者对@prop:oar-finite-support取$F(3, \omega)$得到。
6. 有限集的指示函数构成集合$F(\omega, 2)$，其序关系是@eq:oar-finite-support。所以由@prop:oar-finite-support可知类型是$2^\omega = \omega$。换句话说，$A \mapsto \sum_{a \in A} 2^a$是到$\mathbb{N}$上的同构。
:::

::: solution exr:oar-left-cancellation
1. 若$\beta \ne \gamma$，设$\beta < \gamma$，则由第3部分得$\alpha + \beta < \alpha + \gamma$，故$\alpha + \beta \ne \alpha + \gamma$。对于$\alpha > 0$，由@prop:oar-mul-laws的第4部分可得$\alpha \cdot \beta < \alpha \cdot \gamma$，方式相同。
2. $\xi + \omega = \omega$当且仅当$\xi < \omega$。当$\xi = n$时，和为$\sup_m (n + m) = \omega$。当$\xi \ge \omega$时，和至少为$\omega + \omega > \omega$。接下来，$\xi \cdot \omega = \omega$当且仅当$1 \le \xi < \omega$：当$n \ge 1$时，有$0 \cdot \omega = 0$和$n \cdot \omega = \sup_m n \cdot m = \omega$；当$\xi \ge \omega$时，有$\xi \cdot \omega \ge \omega \cdot \omega > \omega$。
3. $1 + \omega = 2 + \omega$且$1 \cdot \omega = 2 \cdot \omega$，而$1 \ne 2$。
:::

::: solution exr:oar-omega-plus-one-squared
1. $(\omega + 1)^2 = (\omega + 1) \cdot \omega + (\omega + 1) = \omega^2 + \omega + 1$，由左分配律和@lem:oar-normal-arith的第3部分得。它小于$\omega^2 + \omega \cdot 2 + 1$：第二项满足$\omega < \omega \cdot 2$。
2. 同理，$(\omega + 1)^{n + 1} = (\omega + 1)^n \cdot \omega + (\omega + 1)^n = \omega^{n + 1} + (\omega + 1)^n$，所以由归纳法得$(\omega + 1)^n = \omega^n + \omega^{n - 1} + \dots + \omega + 1$。由@lem:oar-normal-bound得$\omega^n \le (\omega + 1)^n < \omega^{n + 1}$。由于$\omega$是极限序数，$(\omega + 1)^\omega = \sup_n (\omega + 1)^n$介于$\sup_n \omega^n = \omega^\omega$与$\sup_n \omega^{n + 1} = \omega^\omega$之间。
3. $(\omega + 1)^{\omega + 1} = (\omega + 1)^\omega \cdot (\omega + 1) = \omega^\omega \cdot \omega + \omega^\omega = \omega^{\omega + 1} + \omega^\omega$.
:::

::: solution exr:oar-absorption
1. 因为$\omega^\gamma \le \beta$，由@thm:oar-division的第1部分得$\beta = \omega^\gamma + \delta$。再由结合律和@lem:oar-absorb得$\alpha + \beta = (\alpha + \omega^\gamma) + \delta = \omega^\gamma + \delta = \beta$。
2. 假设$\alpha \cdot \omega \le \beta$，并写成$\beta = \alpha \cdot \omega + \delta$。那么$\alpha + \alpha \cdot \omega = \alpha \cdot (1 + \omega) = \alpha \cdot \omega$，所以$\alpha + \beta = \beta$。反过来，设$\alpha + \beta = \beta$。由归纳法，对每个$n$都有$\alpha \cdot n + \beta = \beta$：$\alpha \cdot (n + 1) + \beta = \alpha \cdot n + (\alpha + \beta) = \alpha \cdot n + \beta$。所以由@prop:oar-add-laws的第6部分得$\alpha \cdot n \le \beta$，从而$\alpha \cdot \omega = \sup_n \alpha \cdot n \le \beta$。
:::

::: solution exr:oar-two-to-omega
1. 由于$\omega$是极限序数，$2^\omega = \sup_n 2^n$。每个$2^n$都是自然数，且$2^n \ge n$，所以上确界是$\omega$。同样的论证也适用于$n^\omega = \sup_m n^m$。
2. $2^{\omega + 1} = 2^\omega \cdot 2 = \omega \cdot 2$. $2^{\omega \cdot 2} = 2^{\omega + \omega} = 2^\omega \cdot 2^\omega = \omega^2$. $4^\omega = \omega$.
3. $(2^2)^\omega = 4^\omega = \omega$和$2^{2 \cdot \omega} = 2^\omega = \omega$相等，而$2^{\omega \cdot 2} = \omega^2$不同。由@prop:oar-exp-laws的第3部分得$(2^2)^\omega = 2^{2 \cdot \omega}$，其中因式的顺序与指数一致。
:::

::: solution exr:oar-no-right-division
1. 若$\xi < \omega$，则$\xi + \omega = \omega$。若$\xi \ge \omega \cdot 2$，则$\xi + \omega > \omega \cdot 2$。序数$\xi$与$\omega \le \xi < \omega \cdot 2$的差为$\omega + n$，由左减法得出，且为$(\omega + n) + \omega = \omega + (n + \omega) = \omega \cdot 2$。
2. 对于$\xi \ge 1$，其首项指数为$\beta_1$，@lem:oar-normal-arith的第3部分给出$\xi \cdot \omega = \omega^{\beta_1 + 1}$。但$\omega^1 < \omega \cdot 2 < \omega^2$，且$\beta \mapsto \omega^\beta$严格递增，所以$\omega \cdot 2$不是$\omega$的幂。
3. 如果$q$是自然数，那么$q \cdot 2 + r$也是自然数。如果$q \ge \omega$，则$q \cdot 2 + r \ge \omega \cdot 2 > \omega$，由@prop:oar-mul-laws的第6部分可知。
:::

::: solution exr:oar-compute-goodstein
1. $2$的序列是$2, 2, 1, 0$，其序数为$\omega, 2, 1, 0$。$3$的序列是$3, 3, 3, 2, 1, 0$，其序数为$\omega + 1, \omega, 3, 2, 1, 0$。
2. 各项为 $4, 26, 41, 60, 83, 109, 139, 173, 211, 253, 299, 348$。在底数 $11$中，$g_9 = 253 = 11^2 \cdot 2 + 11$，序号为 $\omega^2 \cdot 2 + \omega$。在底数 $12$中，$g_{10} = 299 = 12^2 \cdot 2 + 11$，序号为 $\omega^2 \cdot 2 + 11$。最后一位是 $0$，出现在 $g_0 = 2^2$、$g_3 = 60$和 $g_9 = 253$。在这些位置之后，下一项从较高项中取一个底数的量，最后一位重新从底数减一开始。
3. 项是 $5, 27, 255, 467, 775$。它们的序数是 $\omega^\omega + 1$、$\omega^\omega$、$\omega^3 \cdot 3 + \omega^2 \cdot 3 + \omega \cdot 3 + 3$、$\omega^3 \cdot 3 + \omega^2 \cdot 3 + \omega \cdot 3 + 2$ 和 $\omega^3 \cdot 3 + \omega^2 \cdot 3 + \omega \cdot 3 + 1$。例如 $255 = 4^4 - 1 = 4^3 \cdot 3 + 4^2 \cdot 3 + 4 \cdot 3 + 3$。
:::

::: solution exr:oar-division-least
1. 如$\beta \ge 1$，@prop:oar-mul-laws的第6部分给出$\beta \cdot (\alpha + 1) \ge 1 \cdot (\alpha + 1) > \alpha$。因此，具有$\alpha < \beta \cdot \xi$的$\xi \le \alpha + 1$的集合非空，且它有一个最小元素$\xi_0$，这是所有这样的$\xi$中的最小者。
2. $\beta \cdot 0 = 0 \le \alpha$，所以$\xi_0 \ne 0$。若$\xi_0$是极限序数，则由@prop:oar-mul-laws的第8部分可得$\beta \cdot \xi_0 = \sup_{\xi < \xi_0} \beta \cdot \xi \le \alpha$，因为对每个$\xi < \xi_0$都有$\beta \cdot \xi \le \alpha$。
3. 由$\xi_0$的选择，$\beta \cdot q \le \alpha < \beta \cdot (q + 1) = \beta \cdot q + \beta$。由@thm:oar-division的第1部分，对某个$r$有$\alpha = \beta \cdot q + r$。若$r \ge \beta$，则由@prop:oar-add-laws的第3部分得$\alpha \ge \beta \cdot q + \beta$。所以$r < \beta$。
:::

::: solution exr:oar-change-of-base
1. 由@prop:oar-exp-laws的第2部分和第3部分，$2^{\omega \cdot \eta + n} = (2^\omega)^\eta \cdot 2^n = \omega^\eta \cdot 2^n$。
2. 随着$\delta_i$减小，商$\eta_i$不增，所以相等的$\eta_i$相邻。左分配律把一组$\omega^\eta \cdot 2^{n_1} + \dots + \omega^\eta \cdot 2^{n_j}$变为$\omega^\eta \cdot (2^{n_1} + \dots + 2^{n_j})$。系数是不超过$0$的自然数，不同组的$\eta$严格递减，所以结果是正规形。
3. 指数按如下方式相除：$\omega \cdot (\omega + 3) + 1$、$\omega \cdot \omega + 4$、$\omega \cdot 1 + 2$和$\omega \cdot 1 + 0$。各项为$\omega^{\omega + 3} \cdot 2$、$\omega^\omega \cdot 16$、$\omega \cdot 4$和$\omega$。所以正规形是$\omega^{\omega + 3} \cdot 2 + \omega^\omega \cdot 16 + \omega \cdot 5$。
4. 若两个正规形不同，则其中一个为另一个的真前缀，或它们在某个序号处首次不同。在每种情况下，@prop:oar-normal-compare说明其中一个序数小于另一个，因此二者不相等。
:::

::: solution exr:oar-weak-goodstein
1. 设$b = k + 2$。把$b$换成$b + 1$不改变各位数字，所以序数仍为$\sigma = \sum_i \omega^{e_i} \cdot d_i$。减去$1$改变最后一项$(b + 1)^{e} \cdot d$。若$e = 0$，数字$d$减一，序数也减一。若$e > 0$，该项变为$(b + 1)^e \cdot (d - 1) + b \cdot (b + 1)^{e - 1} + \dots + b \cdot (b + 1) + b$，序数为$\omega^e \cdot (d - 1) + \omega^{e - 1} \cdot b + \dots + b < \omega^e \cdot d$。两种情况下序数都减小，且都低于$\omega^\omega$。序数的递减序列是有限的，所以某个$h_k$等于$0$。
2. 该序列为$4, 8, 9, 10, 11, 11, 11, 11, 11, 11, 11, 10, 9, \dots, 1, 0$，其序数依次为$\omega^2$、$\omega \cdot 2 + 2$、$\omega \cdot 2 + 1$、$\omega \cdot 2$，然后从$\omega + 5$递减到$\omega$，此时在$11$进制下$h_9 = 11$，接着是$11, 10, \dots, 0$。所以$h_{21} = 0$。
3. 在弱序列中，指数$e_i$始终不变，所以序数的指数是自然数，序数都小于$\omega^\omega$。在遗传序列中，指数也会被提升，并依次变为序数。会出现任意高度的幂塔，例如数$2^{2^{\cdot^{\cdot^{2}}}}$的序数$e_n$，所以需要用到整个$\varepsilon_0$。
:::

::: solution exr:oar-epsilon-countable
1. 集合$\alpha \oplus \beta$是两个可数集的并集，集合$\alpha \otimes \beta$是两个可数集的乘积。根据F1，两者都是可数的。
2. $F(\beta, \alpha)$中的函数由有限个满足$f(x) \ne 0$的数对$(x, f(x))$给出，这是可数集$\beta \times \alpha$的有限子集。可数集的有限子集构成可数集。所以由@prop:oar-finite-support知$\alpha^\beta$是可数的。
3. $e_0 = \omega$是可数的，且$e_{n + 1} = \omega^{e_n}$由第2部分及归纳法可知是可数的。
4. 用递归定义$\alpha < \varepsilon_0$的字符串$s(\alpha)$：$s(0)$是符号$0$；若$\alpha$为正规形，则$s(\alpha)$是字符串$(s(\beta_1), c_1; \dots; s(\beta_k), c_k)$，其中每个$c_i$用十进制表示。该递归有意义，因为由@prop:oar-epsilon-zero有$\beta_i < \alpha$。由@thm:oar-cantor-normal-form中的唯一性和归纳法，$s$是单射。有限字母表上的字符串可按长度、再按字典序排列，所以它们构成可数集，无需选择公理。仅靠第3部分得不到这一点，因为可数个可数集的并集一般需要可数选择（第7章）。
:::

::: solution exr:oar-normal-product
1. 由@prop:oar-add-laws的第3部分，对$\beta'_i > 0$的项$\omega^{\beta_1 + \beta'_i} \cdot c'_i$指数严格递减，且都大于$\beta_1 = \beta_1 + 0$。最后一项$\alpha \cdot c'_m$是$\omega^{\beta_1} \cdot (c_1 c'_m) + \rho$，其指数至多为$\beta_1$。所以这些项如所写即为正规形，首项指数为$\beta_1 + \beta'_1$。当$\alpha'$是自然数时，它就是$\beta_1 + 0$。
2. 由归纳法：$\alpha^{n + 1} = \alpha^n \cdot \alpha$的首项指数为$\beta_1 \cdot n + \beta_1 = \beta_1 \cdot (n + 1)$。
3. 若$\alpha \ge \omega$，则$\beta_1 \ge 1$。由第2部分和@lem:oar-normal-bound，$\omega^{\beta_1 \cdot n} \le \alpha^n < \omega^{\beta_1 \cdot n + 1} \le \omega^{\beta_1 \cdot (n + 1)}$。取上确界，由@prop:oar-exp-laws的第7部分和@prop:oar-mul-laws的第8部分得$\alpha^\omega = \sup_n \omega^{\beta_1 \cdot n} = \omega^{\beta_1 \cdot \omega}$。所以$(\omega^2 + 1)^\omega = \omega^{2 \cdot \omega} = \omega^\omega$且$(\omega^\omega + \omega)^\omega = \omega^{\omega \cdot \omega} = \omega^{\omega^2}$。
:::

::: solution exr:oar-cantor-paper
概要。康托尔通过良序集的和与积定义序数的和与积@cantor1897；他于1895年已为序型定义了这些概念@cantor1895。和是第一个集后面接第二个集，如@def:oar-ordered-sum所示。本文中他像我们一样把被乘数写在左边、乘数写在右边，所以$\omega \cdot 2$是$\omega$取两次。他1883年的早期工作用的是相反的顺序。他关于幂和正规形的各节讨论第二数类，即可数序数；第19节把它们写成以$\omega$为底的形式，如@thm:oar-cantor-normal-form所示。第20节讨论ε数，即$\omega^\xi = \xi$的解，以及其中最小的$\varepsilon_0$。我们的理论涵盖所有序数，而不只是可数序数，因为超限递归（第4章）一次性为所有序数定义了这些运算。
:::

::: solution exr:oar-goodstein-paper
概要，据 Rathjen [@rathjen2015]。受序数定理说：每个由$\varepsilon_0$以下的序数构成的严格递减序列都是有限的。Goodstein 证明它等价于一个关于自然数的命题 [@goodstein1944]：以遗传记号换底再减去1构造的序列会达到$0$。@def:oar-goodstein的序列就是这种类型。@thm:oar-goodstein的证明是“从序数到数”的方向：一个达不到$0$的序列会给出$\varepsilon_0$以下的无限递减序列。Gentzen 曾用直到$\varepsilon_0$的超限归纳法证明皮亚诺算术的一致性 [@gentzen1936]，所以一种只谈自然数的这种归纳法很受关注。Goodstein 最初用 Gentzen 的定理来命名他的论文。
:::

::: solution exr:oar-kirby-paris
概要。Kirby 和 Paris 证明，“每个 Goodstein 序列都达到 0”这一命题可以在皮亚诺算术中表述，但不能在皮亚诺算术中证明 [@kirby1982]。他们的证明用到非标准算术模型。在九头蛇游戏中，玩家从一棵有限树上砍下头，每次砍头后树会长出新的头。每棵树对应一个小于$\varepsilon_0$的序数，每次砍头都使它变小，所以每局游戏都会结束。Kirby 和 Paris 证明，这一事实也不能在皮亚诺算术中证明。这与@thm:oar-goodstein没有冲突：我们的证明在 ZF 中进行，ZF 能证明$\varepsilon_0$是良序的，因此比皮亚诺算术更强。
:::
