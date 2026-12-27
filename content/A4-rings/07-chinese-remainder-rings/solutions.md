---
title: 答案与解法
---

## 自我检测

::: answer chk:rcrt-coprime
1. $22 = 15 + 7$，且$15 = 2 \cdot 7 + 1$，所以$1 = 15 - 2(22 - 15) = 3 \cdot 15 - 2 \cdot 22$。取$a = 45$和$b = -44$。
2. $x^2 + 1 = (x + 1)(x - 1) + 2$，且$2$是$\mathbb{Q}$的单位，所以$(x^2 + 1)$和$(x + 1)$互素。由于$x + 1$整除$x^2 - 1$，和$(x^2 - 1) + (x + 1)$就是$(x + 1)$，它不属于$\mathbb{Q}[x]$。这两个理想不互素。
3. 对$10\mathbb{Z}$和$15\mathbb{Z}$：$IJ = 150\mathbb{Z}$，且$I \cap J = 30\mathbb{Z}$。对互素的$10\mathbb{Z}$和$21\mathbb{Z}$：$IJ = I \cap J = 210\mathbb{Z}$。
:::

::: answer chk:rcrt-theorem
1. $M = 36$。$M_1 = 9 \equiv 1 \pmod 4$，所以$e_1 = 9$。$M_2 = 4$模$9$的逆元是$7$，所以$e_2 = 28$。于是$x = 3 \cdot 9 + 7 \cdot 28 = 223 \equiv 7 \pmod{36}$。验证：$7 \equiv 3 \pmod 4$。
2. $f = 5 e_1 + e_2 = \tfrac52 (x + 1) + \tfrac12 (1 - x) = 2x + 3$。于是$f(1) = 5$，且$f(-1) = 1$。
3. $6 \cdot 10 \cdot 15 = 900 = 30 \cdot 30$。模$2$时，因子$6$和$10$都等于$0$；模$3$时，因子$6$和$15$都等于$0$；模$5$时，因子$10$和$15$都等于$0$。所以乘积属于$2\mathbb{Z} \cap 3\mathbb{Z} \cap 5\mathbb{Z} = 30\mathbb{Z}$。数$15$、$10$、$6$是模数$2$、$3$、$5$的$e_i$，并且当$i \neq j$时$e_i e_j = 0$。
:::

::: answer chk:rcrt-products
1. $\mathbb{Z}^\times = \{\pm 1\}$，$(\mathbb{Z}/4)^\times = \{1, 3\}$，所以单位是$(1, 1)$、$(1, 3)$、$(-1, 1)$、$(-1, 3)$。两个因子都只有幂等元$0$和$1$，所以幂等元是$(0, 0)$、$(1, 0)$、$(0, 1)$、$(1, 1)$。
2. 域只有理想$0$和整个域。所以这些理想是$0 \times 0$、$\mathbb{Q} \times 0$、$0 \times \mathbb{Q}$和$\mathbb{Q} \times \mathbb{Q}$。其中极大理想是$\mathbb{Q} \times 0$和$0 \times \mathbb{Q}$。
3. $5^2 = 25 \equiv 5$，所以$e = 5$满足要求，且$1 - e = -4 = 6$。于是$5 \cdot \mathbb{Z}/10 = \{0, 5\}$以$5$为恒等元，是$\mathbb{Z}/2$；$6 \cdot \mathbb{Z}/10 = \{0, 2, 4, 6, 8\}$以$6$为恒等元，是$\mathbb{Z}/5$。
:::

::: answer chk:rcrt-interpolation
1. 设 $f = ax^2 + bx + c$。则 $c = 1$、$a - b + 1 = 4$ 和 $a + b + 1 = 0$，所以 $a = 1$、$b = -2$ 和 $f = x^2 - 2x + 1 = (x - 1)^2$。
2. $f$在$2$和$3$处取值为零，所以$f = c(x - 2)(x - 3)$。再由$f(1) = 2c = 1$得$c = 3$，从而在$\mathbb{F}_5$上$f = 3x^2 - 15x + 18 = 3x^2 + 3$。
3. $f \equiv 1 + 2x \pmod{x^2}$，所以 $f = 1 + 2x + cx^2$。然后 $f(1) = 3 + c = 0$，并且 $f = 1 + 2x - 3x^2$。
:::

::: answer chk:rcrt-computing
1. 余数分别是$123 \cdot 45 \equiv 4 \cdot 3 \equiv 5 \pmod 7$、$\equiv 2 \cdot 1 = 2 \pmod{11}$和$\equiv 6 \cdot 6 \equiv 10 \pmod{13}$。重建出的数是$530$。但$123 \cdot 45 = 5535 > 1001$，所以$M$太小，且$530 = 5535 - 5 \cdot 1001$。再取第四个质数$17$，得到$M = 17017$，这样就够了。
2. 该乘积至多有$200$位数字。$9000$与$10^4$之间的每个质数都超过$3.95$位数字，而且$51 \cdot 3.95 > 201$。所以$51$个这样的质数就够了。小于$10^4$的五十个质数并不总够用，因为它们的乘积小于$10^{200}$，而两个数的乘积可能更大。
3. $18$模$5$等于$3$，模$7$等于$4$。在$-17.5$到$17.5$的范围内，它就是$18 - 35 = -17$。
:::

::: answer chk:rcrt-zn
1. $45 = 9 \cdot 5$，所以$(\mathbb{Z}/45)^\times \cong (\mathbb{Z}/9)^\times \times (\mathbb{Z}/5)^\times \cong \mathbb{Z}/6 \times \mathbb{Z}/4$，且$\varphi(45) = 24$。
2. $36 = 4 \cdot 9$有两个质因数，所以共有$4$个幂等元：$0$，$1$，$9$（模$4$等于$1$，模$9$等于$0$）和$28$（模$4$等于$0$，模$9$等于$1$）。
3. $24 = 8 \cdot 3$，所以共有$4 \cdot 2 = 8$个。$1, 5, 7, 11, 13, 17, 19, 23$就是$\mathbb{Z}/24$的全部单位。
:::

## 练习题

::: solution exr:rcrt-system
1. $M = 180$。$M_1 = 45 \equiv 1 \pmod 4$，所以$e_1 = 45$。$M_2 = 20 \equiv 2 \pmod 9$，其模 9 的逆元是$5$，所以$e_2 = 100$。$M_3 = 36 \equiv 1 \pmod 5$，所以$e_3 = 36$。于是$x = 45 + 200 + 108 = 353 \equiv 173 \pmod{180}$。验证：$173 = 43 \cdot 4 + 1 = 19 \cdot 9 + 2 = 34 \cdot 5 + 3$。
2. 同余式$x \equiv 5 \pmod 6$等价于这一对数$x \equiv 1 \pmod 2$和$x \equiv 2 \pmod 3$。第一个由$x \equiv 3 \pmod 4$推出。所以方程组为$x \equiv 3 \pmod 4$，$x \equiv 2 \pmod 3$，模数互素，它的解是$x \equiv 11 \pmod{12}$。
3. $x \equiv 1 \pmod 4$使$x$为奇数，且$x \equiv 2 \pmod 6$使$x$为偶数。
:::

::: solution exr:rcrt-idempotents-z12
1. $0, 1, \dots, 11$模$12$的平方是$0, 1, 4, 9, 4, 1, 0, 1, 4, 9, 4, 1$。所以对$x = 0, 1, 4, 9$有$x^2 = x$。
2. $12 = 4 \cdot 3$有两个质因数，所以有$2^2 = 4$个幂等元。$4$模$4$等于$0$，模$3$等于$1$；$9$模$4$等于$1$，模$3$等于$0$。
3. $4 \cdot \mathbb{Z}/12 = \{0, 4, 8\}$具有恒等元$4$，因为$4 \cdot 4 = 16 = 4$和$4 \cdot 8 = 32 = 8$。它是$\mathbb{Z}/3$。而$9 \cdot \mathbb{Z}/12 = \{0, 3, 6, 9\}$具有恒等元$9$，因为$9 \cdot 3 = 27 = 3$、$9 \cdot 6 = 54 = 6$和$9 \cdot 9 = 81 = 9$。它在加法下是阶为$4$的循环群，由$9$生成，因此是$\mathbb{Z}/4$。这得到$\mathbb{Z}/12 \cong \mathbb{Z}/3 \times \mathbb{Z}/4$。
:::

::: solution exr:rcrt-three-values
1. 对节点$-1$、$1$、$2$：
   $$ l_0 = \frac{(x - 1)(x - 2)}{6}, \qquad l_1 = -\frac{(x + 1)(x - 2)}{2}, \qquad l_2 = \frac{(x + 1)(x - 1)}{3} . $$
   所以$f = 2 l_0 + 5 l_2 = \frac13 (x^2 - 3x + 2) + \frac53 (x^2 - 1) = 2x^2 - x - 1$。验证：$f(2) = 8 - 2 - 1 = 5$。
2. 设$f = ax^2 + bx + c$。则$c = 1$，$a + b = 1$，且$4a + 2b = 3$。所以$2a = 3 - 2 = 1$，$a = 4$，且$b = -3 = 4$。于是$f = 4x^2 + 4x + 1 = (2x + 1)^2$，并且在$\mathbb{F}_7$中$f(2) = 25 = 4$。
:::

::: solution exr:rcrt-x-and-x-minus-1
1. $x - (x - 1) = 1$。它们属于理想的乘积，即该乘积为$(x(x - 1)) = (x^2 - x)$。
2. 在$0$处求值给出$\mathbb{Z}[x]/(x) \cong \mathbb{Z}$，在$1$处求值给出$\mathbb{Z}[x]/(x - 1) \cong \mathbb{Z}$（@prop:pring-factor-theorem）。@thm:rcrt-crt给出该同构。
3. 由满足$x \in (x)$和$1 - x \in (x - 1)$的恒等式$1 = x + (1 - x)$，理想$(x)$对应的元素是$e_1 = 1 - x$，其值为$(1, 0)$；理想$(x - 1)$对应的元素是$e_2 = x$，其值为$(0, 1)$。模$x^2 - x$有$x^2 \equiv x$，且$(1 - x)^2 = 1 - 2x + x^2 \equiv 1 - x$。
4. $f(2) - f(0)$是形如$a_j 2^j$的项之和，其中$j \geq 1$，所以它是偶数。因此$(0, 1)$不是$(f(0), f(2))$这一对。理想$(x)$和$(x - 2)$不互素（@ex:rcrt-coprime-poly）。
:::

::: solution exr:rcrt-product-intersection
1. $(I \cap J)(I + J)$由乘积$c(a + b)$生成，其中$c \in I \cap J$，$a \in I$，$b \in J$。这里$ca = ac$属于$IJ$，因为$c \in J$；而$cb$属于$IJ$，因为$c \in I$。
2. 如果 $I + J = R$，那么 $I \cap J = (I \cap J)R \subseteq IJ \subseteq I \cap J$。
3. $IJ = (x^2, xy)$，且$I \cap J = (x)$，因为$(x) \subseteq (x, y)$。$(x^2, xy)$中每个元素的每一项总次数至少为$2$，所以$x \notin IJ$。这里$I + J = (x, y)$不是整个环。
:::

::: solution exr:rcrt-gaussian-5
1. 由@prop:ufd-gaussian-mod-p得$\mathbb{Z}[i]/(5) \cong \mathbb{F}_5[x]/(x^2 + 1)$。在$\mathbb{F}_5$中，有$x^2 + 1 = x^2 - 4 = (x - 2)(x + 2)$。这两个因子互素，因为$(x + 2) - (x - 2) = 4$是单位。所以由$f \mapsto (f(2), f(-2))$得$\mathbb{F}_5[x]/(x^2 + 1) \cong \mathbb{F}_5 \times \mathbb{F}_5$，其中$i$映射到$(2, -2)$。
2. 取$(1, 0)$的元素是$(x + 2)/4 = 4(x + 2) = 4x + 3$，即$3 + 4i$。确实，$(3 + 4i)^2 = -7 + 24i \equiv 3 + 4i \pmod 5$。另一个是$1 - (3 + 4i) \equiv 3 + i$，且$(3 + i)^2 = 8 + 6i \equiv 3 + i$。
3. $\mathbb{Z}[i]/(3) \cong \mathbb{F}_3[x]/(x^2 + 1)$. 多项式$x^2 + 1$在$0, 1, 2$处的值分别为$1, 2, 2$，所以它没有根，并且在$\mathbb{F}_3$上不可约。商是一个有$9$个元素的域。一个域只有幂等元$0$和$1$，所以由@prop:rcrt-idempotent-split可知，它不是两个非零环的乘积。
:::

::: solution exr:rcrt-hermite-one
1. $f = 2 - (x - 1) + 2(x - 1)^2 = 2x^2 - 5x + 5$，因为 $c_2 = f''(1)/2 = 2$。
2. $f \equiv 1 \pmod{x^2}$表示$f(0) = 1$和$f'(0) = 0$，所以$f = 1 + cx^2$。然后$f(1) = 1 + c = 0$，并且$f = 1 - x^2$。
3. 当只有一个点$a$、重数为$m$时，次数小于$m$的唯一多项式$f$是$f$模$(x - a)^m$的剩余类，即$\sum_{j < m} \frac{f^{(j)}(a)}{j!} (x - a)^j$。这就是在$a$处的泰勒公式，截断到次数为$m - 1$的项。
:::

::: solution exr:rcrt-roots-105
1. $e_1 = 70$，$e_2 = 21$，$e_3 = 15$，如@ex:rcrt-sunzi所示。
2. 和$\pm 70 \pm 21 \pm 15$模$105$的值为
   $$ 1, \ 76, \ 64, \ 34, \ 71, \ 41, \ 29, \ 104 $$
   对于符号 $+++$、$++-$、$+-+$、$+--$、$-++$、$-+-$、$--+$、$---$。例如 $29^2 = 841 = 8 \cdot 105 + 1$。
3. $\gcd(28, 105) = 7$, $\gcd(33, 105) = 3$, $\gcd(40, 105) = 5$, $\gcd(63, 105) = 21$, $\gcd(70, 105) = 35$, $\gcd(75, 105) = 15$, 对应 $u = 29, 34, 41, 64, 71, 76$。每一个都是素数 $p$ 与 $u \equiv 1 \pmod p$ 的乘积。
:::

::: solution exr:rcrt-crt-induction
1. 设 $a + b = 1$与$a \in I$，$b \in J$。数对$(r + I, s + J)$是$rb + sa$的像，因为$b \equiv 1$与$a \equiv 0$模$I$，且$b \equiv 0$与$a \equiv 1$模$J$。核为$I \cap J = IJ$由@prop:rcrt-product-inter得出。
2. $I_k$与$I_1, \dots, I_{k-1}$互素，因此它也与它们的乘积$J$互素，依据@lem:rcrt-coprime-product。情形$k = 2$给出$R/JI_k \cong R/J \times R/I_k$。
3. 由归纳法得 $R/J \cong R/I_1 \times \dots \times R/I_{k-1}$。将两个同构结合。两者均将 $r$ 的类映射到每个位置的 $r$ 的类，因此结果是 @eq:rcrt-map 的映射。
:::

::: solution exr:rcrt-split-direct
1. $re + se = (r + s)e$和$(re)(se) = (rs)e^2 = (rs)e$，所以$Re$是封闭的。它包含$0 = 0e$和$-re = (-r)e$。对于每一个$re$，$e \cdot re = re^2 = re$，所以$e$是它的单位元。环公理成立，因为它们在$R$中成立。
2. 这个映射保持加法。它保持乘法，因为$(rs)e = (re)(se)$和$(rs)(1 - e) = (r(1 - e))(s(1 - e))$，并将$1$映射到$(e, 1 - e)$，即单位元。如果$re = 0$和$r(1 - e) = 0$，则$r = re + r(1 - e) = 0$。对于满射，$ae + b(1 - e)$映射到$(ae, b(1 - e))$，因为$e(1 - e) = 0$。
3. 在整环中，$e(1 - e) = 0$可以推出$e = 0$或$e = 1$。两个非零环的直积$R \times S$有幂等元$(1, 0)$，它既不等于$0$，也不等于$1$。
4. $(e + f)^2 = e^2 + 2ef + f^2 = e + f$.
:::

::: solution exr:rcrt-x4-minus-1
1. $x^4 - 1 = (x - 1)(x + 1)(x - i)(x + i)$，四个互质的线性因子，因此环是 $\mathbb{C}^4$，有 $16$ 个幂等元。
2. $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$，且$x^2 + 1$在$\mathbb{R}$上不可约。这三个因子两两互素，因此环是$\mathbb{R} \times \mathbb{R} \times \mathbb{C}$，有$8$个幂等元。
3. 在$\mathbb{F}_5$上，$1, 2, 3, 4$都是根，所以$x^4 - 1 = (x - 1)(x - 2)(x - 3)(x - 4)$，该环是$\mathbb{F}_5^4$，有$16$个幂等元。在$\mathbb{F}_3$上，$x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$，其中$x^2 + 1$不可约，所以该环是$\mathbb{F}_3 \times \mathbb{F}_3 \times \mathbb{F}_3[x]/(x^2 + 1)$，即若干个域的直积，这些域分别含$3$个、$3$个和$9$个元素，共有$8$个幂等元。
:::

::: solution exr:rcrt-needs-coprime
1. 如果$r$映射到$(1, 0)$，则$1 - r \in I$和$r \in J$，因此$1 = (1 - r) + r \in I + J$。反之，如果$I + J = R$，该映射是满射的，依据@thm:rcrt-crt。
2. 如果$\gcd(m, n) = 1$，那么@cor:rcrt-f1。如果$\gcd(m, n) = d > 1$，则$\operatorname{lcm}(m, n) = mn/d < mn$映射到$(0, 0)$，但不是$0$在$\mathbb{Z}/mn$中。因此该映射不是一一对应的，且由于两边都有$mn$个元素，它也不是满射的。
3. 像为$(1, 0)$的元素必定是$x$的$xg$倍，并且模$2$约等于$1$。它的常数项是$0$；而模$2$约等于$1$的多项式，常数项是奇数。
:::

::: solution exr:rcrt-sunzi
1. $70 = 2 \cdot 35$，其中$2 \cdot 35 \equiv 1 \pmod 3$；$21 = 1 \cdot 21$，其中$21 \equiv 1 \pmod 5$；$15 = 1 \cdot 15$，其中$15 \equiv 1 \pmod 7$。每一个模其他两个模数都等于$0$。模$105$：$70^2 = 4900 = 46 \cdot 105 + 70$，$21^2 = 441 = 4 \cdot 105 + 21$，$15^2 = 225 = 2 \cdot 105 + 15$。
2. $2 \cdot 70 + 3 \cdot 21 + 2 \cdot 15 = 233$，以及 $233 - 2 \cdot 105 = 23$。验证：$23 = 7 \cdot 3 + 2 = 4 \cdot 5 + 3 = 3 \cdot 7 + 2$。
3. $M = 180$。对模数$4$的数是$45$（因为$45 \equiv 1 \pmod 4$），对模数$5$的数是$36$（因为$36 \equiv 1 \pmod 5$），对模数$9$的数是$100$（因为$100 \equiv 1 \pmod 9$）。每个数模其他两个模数都等于$0$。
:::

::: solution exr:rcrt-qin
1. 一个解满足$x \equiv a$和$x \equiv b$模$\gcd(12, 18) = 6$，所以$a \equiv b \pmod 6$。反之，设$a \equiv b \pmod 6$，且设$x$满足$x \equiv a \pmod 4$，$x \equiv b \pmod 9$，由@cor:rcrt-f1知该方程有解。则$x \equiv b \equiv a \pmod 3$，所以$x \equiv a \pmod{12}$。且$x \equiv a \equiv b \pmod 2$，所以$x \equiv b \pmod{18}$。
2. 第一个系统的解满足$x \equiv a \pmod 4$和$x \equiv b \pmod 9$，第1部分给出了其逆命题。对于$a = 5$，$b = 11$：由$x \equiv 1 \pmod 4$和$x \equiv 2 \pmod 9$得$x \equiv 29 \pmod{36}$。验证：$29 \equiv 5 \pmod{12}$和$29 \equiv 11 \pmod{18}$。
3. 对于每个整除某个$m_i$的素数$p$，设$p^e$为能整除其中一项的最大$p$的幂次，并选取一个$i$使得$p^e \mid m_i$成立。令$n_i$为分配给$i$的各个素数幂的乘积。则$n_i \mid m_i$，这些$n_i$两两互素，且它们的乘积为$\operatorname{lcm}(m_1, \dots, m_k)$。若该方程组有解，则其解与$x \equiv a_i \pmod{n_i}$相同，由第1部分对每个素数的论证可知。
:::

::: solution exr:rcrt-garner
1. 模 $m_1$，除了 $v_1$ 以外每一项都是 $0$，因此 $v_1 = a_1 \bmod m_1$。模 $m_2$，只剩下 $v_1 + v_2 m_1$，所以 $v_2 m_1 \equiv a_2 - v_1$，且 $v_2 = (a_2 - v_1) c \bmod m_2$。
2. $v_i = (a_i - s_i) c_i \bmod m_i$，其中$s_i = v_1 + v_2 m_1 + \dots + v_{i-1} m_1 \cdots m_{i-2}$和$c_i$是$m_1 \cdots m_{i-1}$模$m_i$的逆元。用霍纳法则计算$s_i \bmod m_i$，得到$s = v_{i-1}$，然后得到$s = s \cdot m_{i-2} + v_{i-2}$，依此类推，每一步均取模$m_i$。其中每一个数都小于$m_i$，或为两个这样的数的乘积。常数$c_i$仅依赖于模数，可预先计算一次。
3. $v_1 = 2$. $v_2 = (3 - 2) \cdot 2 \bmod 5 = 2$，因为 $3^{-1} = 2$ 模 $5$，所以 $x \equiv 2 + 2 \cdot 3 = 8 \pmod{15}$。$v_3 = (2 - 8) \cdot 1 \bmod 7 = 1$，因为 $15 \equiv 1 \pmod 7$。所以 $x = 8 + 1 \cdot 15 = 23$。
4. 数字运算大约需要$k^2/2$次单词操作。最终求和大约需要$k^2/2$次单词操作，涉及长数与单个数字的乘法。@alg:rcrt-integers也需要$k^2$倍的单词操作，但包含长除法$M / m_i$和长乘法$u_i M_i$。因此，运算量数量级相同，而加纳方法的常数更小，且无需进行长除法。
:::

::: solution exr:rcrt-multiply-go
1. 这个乘积小于$10^{2000}$，所以$M$的位数必须超过$2000$。不超过$2^{31}$的最大$214$个素数相乘，结果只有$1998$位，太小了；最大的$215$个素数相乘，结果有$2007$位。所以需要$215$个素数。`Primes(215, 1<<31)`可以找出它们。
2. 在一次含有$50$对随机数的运行中，每个结果都与`math/big`的乘积一致。程序包中的测试`TestMulModular`对$5$对随机数和$220$个素数做了同样的验证。
3. 在$100$个质数的情况下，结果等于$ab \bmod M$，这被`Mod`的`math/big`所证实。
4. 一次服务器运行中，`MulModular`每对数据耗时约$5$毫秒，而`math/big`的乘积耗时约$5$微秒。该方法对单个乘积而言大约慢$1000$倍。其每个$215$步的重构操作处理的数值约为$215$个单词，而`math/big`则直接将两个约$52$个单词的数相乘。正如@sec:rcrt-computing所说，当在一次重构前对余数进行大量运算时，该方法才具有优势。
:::
