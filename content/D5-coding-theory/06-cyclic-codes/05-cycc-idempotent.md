---
title: 幂等元
---

当$\gcd(n, q) = 1$时，每个循环码也包含一个词，该词对码的作用相当于数字1。

## 环作为域的乘积

::: proposition prop:cycc-crt (环作为域的乘积)
设 $\gcd(n, q) = 1$，且设 $x^n - 1 = f_1 f_2 \cdots f_s$是 $\mathbb{F}_q$上互异的首一不可约多项式因式分解。则
$$ R_n \cong \mathbb{F}_q[x]/(f_1) \times \dots \times \mathbb{F}_q[x]/(f_s) , \qquad c \mapsto (c \bmod f_1, \dots, c \bmod f_s) , $$
因子$i$是一个含有$q^{\deg f_i}$个元素的域。生成多项式为$g$的循环码成为所有在每个$i$处为0的元组的集合，其中$f_i$整除$g$。
:::

::: proof
若$i \ne j$，则多项式$f_i$和$f_j$的最大公因式为1，所以理想$(f_i)$两两互素（@prop:ufd-pid-bezout）。它们的交由公共倍数组成，因此是$(x^n - 1)$。中国剩余定理给出同构（@thm:rcrt-crt）。每个因子都是域，因为$f_i$不可约（@prop:rquo-irreducible-maximal）。一个字$c$属于$C$当且仅当$g$整除$c(x)$。由于$g$是互不相同的$f_i$的乘积，这当且仅当每一个都整除$c(x)$。
:::

::: lean prop:cycc-crt
:::

当$\gcd(n, q) > 1$时，该命题不成立。例如，$1 + x$在$\mathbb{F}_2$上的$R_2$中不为0，但其平方$1 + x^2$为0。这在域的乘积中不可能发生。关于$n = 7$和$q = 2$，参见@fig:cycc-crt。

::: figure fig:cycc-crt {fig=d5-cycc-crt width=0.95}
环$R_7$（在$\mathbb{F}_2$上）是三个域的乘积，元素个数分别为2、8和8。每一行是一个幂等字及其三个分量。$\theta$的指数是其因子所在陪集中的最小指数。最后一行（第一行与第三行之和）生成$[7, 4]$码，其中$g = 1 + x + x^3$。
:::

## 生成幂等元

环的幂等元是满足$e^2 = e$的元素$e$。

::: theorem thm:cycc-idempotent (每个循环码都有唯一的生成幂等元。)
设$\gcd(n, q) = 1$，并设$C$是$\mathbb{F}_q$上长度为$n$的循环码。存在唯一的$e \in C$，使得对所有$c \in C$都有$ec = c$。它是幂等元，并作为理想生成$C$，且没有其他幂等元生成$C$。字$c \in R_n$属于$C$当且仅当$ec = c$。
:::

::: proof
设$g$和$h$分别为生成多项式和校验多项式。由于$gh = x^n - 1$没有重因子，$g$和$h$的最大公因式为1。因此存在$a, b \in \mathbb{F}_q[x]$满足$ag + bh = 1$（@prop:ufd-pid-bezout）。设$e$为$ag$所在的类，它属于$C$。对于码字$c = mg$，
$$ e c = (1 - bh) m g = mg - bm \cdot gh = c \quad \text{in } R_n . $$

若$e'$具有相同的性质，则$e = e' e$由$e \in C$得，并且$e e' = e'$由$e' \in C$得。所以$e = e'$。

取$c = e$得$e^2 = e$。每个$c \in C$都是$ec$，因此$C$属于$e$生成的理想，而这个理想包含于$C$。若$ec = c$，则$c \in C$，因为它是$e$的倍数。最后，设$f$是生成$C$的幂等元。每个$c \in C$都是某个$u$的$uf$，因此$fc = uf^2 = uf = c$。由唯一性，$f = e$。
:::

::: lean thm:cycc-idempotent
:::

零码的情形为$e = 0$，全空间的情形为$e = 1$。

::: definition def:cycc-idempotent (生成幂等元)
设$\gcd(n, q) = 1$。循环码$C$的**生成幂等元**是@thm:cycc-idempotent中的幂等元$e$。
:::

::: lean def:cycc-idempotent
:::

::: algorithm alg:cycc-idempotent (生成幂等元)
1. 输入：$\gcd(n, q) = 1$，以及长度$n$、在$\mathbb{F}_q$上的循环码的生成多项式$g$
2. $h \leftarrow (x^n - 1)/g$
3. 用欧几里得算法（@alg:ffc-poly）求$a$和$b$，使$ag + bh = 1$
4. 返回 $ag \bmod (x^n - 1)$
:::

::: lean alg:cycc-idempotent
:::

::: example ex:cycc-idempotent-seven (长度为7的码的幂等元)
设$g = 1 + x + x^3$，则$h = 1 + x + x^2 + x^4$。这里$x \cdot g + 1 \cdot h = 1$，所以$a = x$和$e = x g = x + x^2 + x^4$。确实有$e^2 = x^2 + x^4 + x^8 = e$，因为$x^8 = x$。另一个$[7, 4]$码（其中$g = 1 + x^2 + x^3$）的幂等元为$x^3 + x^5 + x^6$。
:::

## 幂等元的变换

设$T$为$C$的定义集，设$E$为$e$的变换。由@prop:ffc-convolution，$e^2 = e$给出$E_j^2 = E_j$，因此每个$E_j$为0或1。由于$e \in C$，对$j \in T$有$E_j = 0$。对于$j \notin T$，有$g(\alpha^j) \ne 0$，且$eg = g$给出$E_j = 1$。逆变换（@thm:ffc-fourier-inverse）给出$e$的字母的公式：
$$ e_i = \frac{1}{n} \sum_{j \notin T} \alpha^{-ij} . $$ {#eq:cycc-idempotent-zeros}

在例子中，$E_0 = e(1) = 3 = 1$在$\mathbb{F}_2$中成立。还有$E_1 = \alpha + \alpha^2 + \alpha^4 = 0$，因为$\alpha^4 = \alpha + \alpha^2$。对于$j = 3$，值为1。这与$T = \{1, 2, 4\}$一致。

反推的方法是用最大公约数。在$x^n - 1$的根$\alpha^j$中，满足$j \in T$的根恰是$e(x)$的根。所以
$$ g = \gcd(e(x), x^n - 1) . $$ {#eq:cycc-gcd}

## 幂等元之和

设$\theta_i \in R_n$为在@prop:cycc-crt给出的域$i$中为1、在其余域中为0的元素。它生成$(x^n - 1)/f_i$码。这是一个极小理想：它和$\{0\}$之间没有理想。幂等元$e$在属于$C$的域中为1，在其余域中为0，所以$e$是这些$\theta_i$的和。当长度为7时，三个$\theta_i$分别为$1 + x + \dots + x^6$、$1 + x + x^2 + x^4$和$1 + x^3 + x^5 + x^6$（@fig:cycc-crt）。

::: check chk:cycc-idempotent
1. 求奇数长度$n$的二进制重复码和偶权码的生成幂等元。
2. 设$\gcd(n, q) = 1$，设$e$是$C$的生成幂等元。哪个码具有幂等元$1 - e$？
3. $1 + x$是$R_3$在$\mathbb{F}_2$上的幂等元吗？它生成哪一个循环码？
:::
