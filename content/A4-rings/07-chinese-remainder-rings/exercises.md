---
title: 练习
---

::: exercise exr:rcrt-system {level=1}
1. 使用@alg:rcrt-integers来求解$x \equiv 1 \pmod 4$、$x \equiv 2 \pmod 9$和$x \equiv 3 \pmod 5$。给出元素$e_1$、$e_2$、$e_3$，以及$0$与$179$之间的解。
2. 系统的模$x \equiv 3 \pmod 4$、$x \equiv 5 \pmod 6$不互素。证明它有解，并求出所有解。
3. 证明$x \equiv 1 \pmod 4$、$x \equiv 2 \pmod 6$无解。
:::

::: exercise exr:rcrt-idempotents-z12 {level=1}
1. 找出$\mathbb{Z}/12$的所有幂等元，通过平方十二个类。
2. 对照@prop:rcrt-idempotents-zn检查你的清单。
3. 取 $e = 4$。求环 $4 \cdot \mathbb{Z}/12$ 和 $9 \cdot \mathbb{Z}/12$，它们的单位元，以及它们分别同构于哪个环 $\mathbb{Z}/n$。
:::

::: exercise exr:rcrt-three-values {level=1}
1. 求在$\mathbb{Q}[x]$中次数不超过$2$的$f$，利用$f(-1) = 2$、$f(1) = 0$和$f(2) = 5$，并采用拉格朗日基函数。
2. 求$\mathbb{F}_7[x]$中次数不超过$2$的$f$，用$f(0) = 1$、$f(1) = 2$和$f(2) = 4$。
:::

::: exercise exr:rcrt-x-and-x-minus-1 {level=2}
1. 证明理想$(x)$和$(x - 1)$在$\mathbb{Z}[x]$中互素，并且它们的乘积是$(x^2 - x)$。
2. 证明 $\mathbb{Z}[x]/(x^2 - x) \cong \mathbb{Z} \times \mathbb{Z}$ 由 $f \mapsto (f(0), f(1))$ 得出。
3. 找出证明@thm:rcrt-crt中的元素$e_1$和$e_2$，并验证它们的类是幂等元。
4. 证明$\mathbb{Z}[x]/(x^2 - 2x)$与$\mathbb{Z} \times \mathbb{Z}$不存在相同的映射关系。找出一对整数，它不是$(f(0), f(2))$的取值对。
:::

::: exercise exr:rcrt-product-intersection {level=2}
1. 证明：对交换环中的任意理想 $I$ 和 $J$，有 $(I \cap J)(I + J) \subseteq IJ$。
2. 推导两个理想的情形下的@prop:rcrt-product-inter。
3. 求 ideals $I = (x)$ 和 $J = (x, y)$ 在 $\mathbb{Q}[x, y]$ 中的 $IJ$ 和 $I \cap J$，并说明它们不同。
:::

::: exercise exr:rcrt-gaussian-5 {level=2}
1. 使用@prop:ufd-gaussian-mod-p和在$\mathbb{F}_5$上的因式分解$x^2 + 1 = (x - 2)(x + 2)$，证明$\mathbb{Z}[i]/(5) \cong \mathbb{F}_5 \times \mathbb{F}_5$。
2. 找出$\mathbb{Z}[i]/(5)$中除$0$和$1$以外的两个幂等元，形式为$a + bi$，其中包含$0 \leq a, b \leq 4$，并验证它们是幂等元。
3. 证明$\mathbb{Z}[i]/(3)$是一个域，因此它不是两个非零环的乘积。
:::

::: exercise exr:rcrt-hermite-one {level=2}
1. 求$\mathbb{Q}[x]$中次数不超过$2$的$f$，以$x - 1$的幂表示，且满足$f(1) = 2$、$f'(1) = -1$和$f''(1) = 4$。
2. 求次数不超过$2$、且满足$f(0) = 1$、$f'(0) = 0$和$f(1) = 0$的$f$，其中理想为$(x^2)$和$(x - 1)$。
3. 说明为什么@cor:rcrt-hermite中的情形$k = 1$是第1部分，并说明它为什么是泰勒公式。
:::

::: exercise exr:rcrt-roots-105 {level=2}
1. 求@alg:rcrt-integers中对应模$3$、$5$和$7$的元素$e_1$、$e_2$、$e_3$。
2. 求$1$在$\mathbb{Z}/105$中的八个平方根，并写成$\pm e_1 \pm e_2 \pm e_3$的形式。
3. 对于每一个平方根 $u \neq \pm 1$，计算 $\gcd(u - 1, 105)$。
:::

::: exercise exr:rcrt-crt-induction {level=3}
对$k$用归纳法，从$k = 2$的情形出发，证明$k$个理想的@thm:rcrt-crt。

1. 证明情形$k = 2$，使用@eq:rcrt-one中的元素$a$和$b$。
2. 对于$k \geq 3$，设$J = I_1 \cdots I_{k-1}$。证明$J$与$I_k$互素，且$R/JI_k \cong R/J \times R/I_k$。
3. 完成归纳，并验证所得同构就是@eq:rcrt-map中的映射。
:::

::: exercise exr:rcrt-split-direct {level=3}
设$e$是交换环$R$中的幂等元。不用@thm:rcrt-crt证明@prop:rcrt-idempotent-split。

1. 证明$Re = \{re : r \in R\}$在$R$的加法和乘法下封闭，并且是一个具有单位元$e$的环。
2. 证明$R \to Re \times R(1 - e)$、$r \mapsto (re, r(1 - e))$是环同构。
3. 证明一个整环除了$0$和$1$外没有幂等元，因此整环不能是两个非零环的乘积。
4. 设$e$和$f$为幂等元，且满足$ef = 0$。证明$e + f$为幂等元。
:::

::: exercise exr:rcrt-x4-minus-1 {level=3}
利用$x^4 - 1$的分解和@thm:rcrt-crt，把每个环写成域的乘积。

1. $\mathbb{C}[x]/(x^4 - 1)$.
2. $\mathbb{R}[x]/(x^4 - 1)$，其中$\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$。
3. $\mathbb{F}_5[x]/(x^4 - 1)$ 和 $\mathbb{F}_3[x]/(x^4 - 1)$。

每种情况下，计算幂等元的个数。
:::

::: exercise exr:rcrt-needs-coprime {level=3}
设$I$和$J$是交换环$R$的理想。

1. 证明映射$R/(I \cap J) \to R/I \times R/J$是满射，当且仅当$I + J = R$。提示：若$r$映到$(1, 0)$，看$1 - r$和$r$。
2. 证明$\mathbb{Z}/mn \to \mathbb{Z}/m \times \mathbb{Z}/n$是同构，当且仅当$\gcd(m, n) = 1$。
3. 在$\mathbb{Z}[x]$中，令$I = (2)$和$J = (x)$。证明$(1, 0)$不在$\mathbb{Z}[x] \to \mathbb{Z}[x]/I \times \mathbb{Z}[x]/J$的像中。
:::

::: exercise exr:rcrt-sunzi {level=4 source=oconnor2003sz}
《孙子算经》要求一个数：三个三个地数余$2$，五个五个地数余$3$，七个七个地数余$2$。其法则是：把三个余数分别乘以$70$、$21$和$15$，相加，再减去$105$的若干倍@oconnor2003sz。

1. 证明$70$、$21$和$15$分别是模$3$、$5$和$7$时@alg:rcrt-integers的元素$e_1$、$e_2$、$e_3$，并验证它们模$105$都是幂等的。
2. 使用规则求出这个数，并进行验算。
3. 求对模$4$、$5$和$9$分别起$70$、$21$和$15$作用的数。
:::

::: exercise exr:rcrt-qin {level=4 source=oconnor2003qj}
秦九韶在其1247年的著作中，解决了模数不两两互素的方程组。他首先将模数替换为两两互素的数，且新旧方程组有相同的解 [@oconnor2003qj]。

1. 证明$x \equiv a \pmod{12}$、$x \equiv b \pmod{18}$有解当且仅当$a \equiv b \pmod 6$。
2. 证明：当它有解时，该方程组与$x \equiv a \pmod 4$、$x \equiv b \pmod 9$相同。求$a = 5$和$b = 11$时的解。
3. 给定模$m_1, \dots, m_k$，说明如何选取$m_i$的两两互素的因子$n_i$，使它们的最小公倍数与原模相同。提示：把每个素数幂分给一个能完整容纳它的模。
:::

::: exercise exr:rcrt-garner {level=4 source=knuth1997}
加纳方法将$x \equiv a_i \pmod{m_i}$、$i = 1, \dots, k$的解写成
$$ x = v_1 + v_2 m_1 + v_3 m_1 m_2 + \dots + v_k m_1 \cdots m_{k-1}, \qquad 0 \leq v_i < m_i . $$
阅读@knuth1997第4.3.2节中的方法。

1. 证明$v_1 = a_1 \bmod m_1$，并证明$v_2 = (a_2 - v_1) c \bmod m_2$，其中$c$是$m_1$模$m_2$的逆元。
2. 给出$v_i$的一般步骤，并说明：若每个$m_i$能用一个机器字表示，该步骤只用到比模数小的数。
3. 用此方法解孙子问题。
4. 将这种按位运算的次数与@alg:rcrt-integers进行比较。
:::

::: exercise exr:rcrt-multiply-go {level=2 compute=true}
使用包`crt`及其函数`MulModular`。

1. 多少个小于$2^{31}$的质数相乘，可以得到两个具有$1000$位数字的数？用`Primes`找出它们。
2. 相乘$50$个随机的$1000$位数，通过这些质数，并将每个结果与`math/big`的乘积进行比较。
3. 用太少的质数重复上述过程，并检查结果是否等于乘积模$M$。
4. 测量两种方法的时间，并用@sec:rcrt-computing解释结果。
:::

## 讨论

- 数$70$、$21$和$15$能同时满足模$3$、$5$和$7$的每一个同余方程组。向朋友解释为什么列三个数就够了，以及这和正方体的顶点有什么关系。
- 拉格朗日插值和孙子问题是同一个定理。讨论当$\mathbb{Z}$变为$F[x]$时，证明中哪些部分会改变，哪些部分保持不变。
- 一个环如果是乘积，那么只有当其中一个因子为零时它才是整环。讨论为什么这么多例子里的因子是有零因子吗？没有零因子的域，而乘积却从来不是域。
- 一个小项目：对每个$n \leq 100$，计算幂等元的个数，以及$1$在$\mathbb{Z}/n$中的平方根的个数。找出这两个数不同的$n$，并解释原因。
