---
title: 练习
---

::: exercise exr:rquo-tables-z2x {level=1}
设$R = \mathbb{Z}[x]/(2, x^2)$，记$\alpha$为$x$的类。

1. 证明$R$恰好有四个元素，$0$、$1$、$\alpha$和$1 + \alpha$。
2. 写出加法表和乘法表。
3. 求$R$的单位、零因子和幂零元素。
4. $R$是否与$\mathbb{Z}/4$同构，或与域$\mathbb{F}_4$同构（见@ex:rquo-f4）？
:::

::: exercise exr:rquo-x2-plus-1 {level=1}
判断$(x^2 + 1)$是否为$\mathbb{R}[x]$、$\mathbb{C}[x]$、$\mathbb{F}_2[x]$、$\mathbb{F}_3[x]$、$\mathbb{F}_5[x]$的极大理想。在每种不是极大理想的情况下，给出商环中的一个零因子。
:::

::: exercise exr:rquo-order-zi-3 {level=1}
设$n \geq 1$。证明$\mathbb{Z}[i]$模$(n)$的每个类恰有一个代表元$a + bi$，满足$0 \leq a, b \leq n - 1$。由此推出$\mathbb{Z}[i]/(n)$有$n^2$个元素，并用@fig:rquo-gaussian-classes检验$n = 3$的情形。
:::

::: exercise exr:rquo-zx-mod-x {level=2}
1. 证明对每个整数$a$，$\mathbb{Z}[x]/(x - a) \cong \mathbb{Z}$。
2. 证明$\mathbb{Z}[x]/(x^2)$不是整环，并找出它的幂零元。
3. $\mathbb{Z}[x]/(x^2 - x)$是整环吗？
:::

::: exercise exr:rquo-primes-zn {level=2}
设 $n \geq 2$。利用 @thm:rquo-correspondence 和 @prop:rquo-third-isomorphism 证明 $\mathbb{Z}/n$ 的素理想是形如 $(\bar p)$ 的理想，其中 $p$ 是整除 $n$ 的素数，且每个这样的理想都是极大的。列出 $n = 60$ 的情形。
:::

::: exercise exr:rquo-zi-mod-1-plus-i {level=2}
证明$\varphi(a + bi) = \overline{a + b}$是从$\mathbb{Z}[i]$到$\mathbb{F}_2$的满环同态，核为$(1 + i)$。由此推出$\mathbb{Z}[i]/(1 + i) \cong \mathbb{F}_2$，且$(1 + i)$是$\mathbb{Z}[i]$的极大理想。
:::

::: exercise exr:rquo-build-f8 {level=2}
设$K = \mathbb{F}_2[x]/(x^3 + x^2 + 1)$，记$\beta$为$x$的类。

1. 证明$K$是一个有八个元素的域。
2. 把幂$\beta^0, \dots, \beta^6$写成$a + b\beta + c\beta^2$的形式，并验证$\beta$的阶为 7。
3. 设$\alpha$是$x$在域$\mathbb{F}_2[x]/(x^3 + x + 1)$中的类（见@ex:rquo-f8）。证明$\gamma = \alpha^2 + 1$是$x^3 + x^2 + 1$的根，由此推出$a + b\beta + c\beta^2 \mapsto a + b\gamma + c\gamma^2$是从$K$到该域的同构。
:::

::: exercise exr:rquo-third-proof {level=2}
证明@prop:rquo-third-isomorphism。首先证明$J/I$是$R/I$的理想。然后对商映射$R \to R/J$应用@prop:rquo-universal，并使用@thm:rquo-first-isomorphism。
:::

::: exercise exr:rquo-preimage-prime {level=2}
设$\varphi : R \to S$是交换环的同态。

1. 证明$S$的素元的原像是$R$的素理想。
2. 若$\varphi$是满射，则$S$中任一极大理想之原像为$R$中的极大理想。
3. 利用第1部分证明$\{f \in \mathbb{Z}[x] : f(i) \in (2 + i)\}$是$\mathbb{Z}[x]$的一个素理想。
:::

::: exercise exr:rquo-prime-maximal-proof {level=3}
不用对应定理，证明@thm:rquo-prime-maximal的第2部分。

1. 设$M$是极大理想，且$a \notin M$。证明$M + (a) = R$，于是对某些$m \in M$和$r \in R$有$1 = m + ra$。由此推出$\bar a$在$R/M$中有逆元。
2. 设$R/M$是域，$J$是满足$M \subsetneq J$的理想。取$a \in J$使$a \notin M$，证明$1 \in J$。
:::

::: exercise exr:rquo-finite-prime-maximal {level=3}
1. 使用@exr:rng-finite-domain证明：在有限交换环中，每一个素理想都是极大理想。
2. 给出$\mathbb{Z} \times \mathbb{Z}$的一个不是极大理想的素理想。
:::

::: exercise exr:rquo-sum-quotient {level=3}
设$I$和$J$是交换环$R$的理想。

1. 证明$J$在$R/I$中的像是理想$(I + J)/I$，且$R/(I + J) \cong (R/I)/((I + J)/I)$。
2. 推导出 $\mathbb{Z}/(m) \big/ (\bar n) \cong \mathbb{Z}/(\gcd(m, n))$。
3. 用两种方式识别$\mathbb{Z}[x]/(x^2 + 1, x - 2)$：先消去$x^2 + 1$，先消去$x - 2$。与@ex:rquo-gaussian-z5比较。
:::

::: exercise exr:rquo-2x-not-principal {level=3}
证明$\mathbb{Z}[x]$的理想$(2, x)$不是主理想。提示：若$(2, x) = (g)$，则$g$整除$2$和$x$。找出可能的$g$，并用@ex:rquo-zx-chain逐一排除。
:::

::: exercise exr:rquo-kronecker {level=4 source=kronecker1887}
克罗内克通过同时对多项式进行模素数和模多项式的运算来构造多项式的根，且无需预先给出根的域。设$p$为素数，$f \in \mathbb{Z}[x]$为一个首一多项式，其模$p$的约化形式$\bar f$在$\mathbb{F}_p$上不可约，次数为$n$。

1. 证明 $\mathbb{Z}[x]/(p, f) \cong \mathbb{F}_p[x]/(\bar f)$。推得 $(p, f)$是$\mathbb{Z}[x]$的一个极大理想，且商环是一个含$p^n$个元素的域。
2. 证明 $\mathbb{Z}[i]/(p) \cong \mathbb{F}_p[x]/(x^2 + 1)$。
3. 证明：在$\mathbb{F}_p$上，$x^2 + 1$不可约，当且仅当$p \equiv 3 \pmod 4$。提示：当$p \equiv 1 \pmod 4$时，利用威尔逊定理$(p - 1)! \equiv -1 \pmod p$证明$\bigl(\tfrac{p - 1}{2}\bigr)!$是$-1$的一个平方根。当$p \equiv 3 \pmod 4$时，如果$x^2 + 1$有一个根，那么这个根在阶为$p - 1$的群$\mathbb{F}_p^{\times}$中的阶为4。
4. 推导出$(p)$是$\mathbb{Z}[i]$的一个极大理想，当且仅当$p \equiv 3 \pmod 4$。
:::

::: exercise exr:rquo-primes-zx {level=4 source=dummitfoote2004}
本题求出$\mathbb{Z}[x]$的素理想。设$P$是其中之一。

1. 证明$P \cap \mathbb{Z}$是$\mathbb{Z}$的一个素理想，因此它是$(0)$或$(p)$，对应于一个素$p$。
2. 证明$\mathbb{F}_p[x]$的每一个理想都是$(g)$，其中$g$为某个元素。提示：取一个次数最小的非零元素，用它去除。
3. 假设$P \cap \mathbb{Z} = (p)$。利用第2部分、@thm:rquo-correspondence和@prop:rquo-irreducible-maximal，证明$P = (p)$，或$P = (p, f)$，其中$f$是模$p$的首一不可约多项式。这些理想中哪些是极大理想？
4. 假设$P \cap \mathbb{Z} = (0)$且$P \neq (0)$。接受第五章高斯引理中的事实：对于$\mathbb{Z}[x]$中不可约且次数至少为1的多项式$f$，有$P = (f)$。证明$P$不是极大理想。提示：找出一个素数$p$，使得$(p, f)$是真理想。
:::

::: exercise exr:rquo-compute-tables {level=2 compute=true}
编写一个程序，输入一个素数$p$和$\mathbb{F}_p$上一个首一多项式$f$，输出$\mathbb{F}_p[x]/(f)$的和与积表，并检验每一个非零元素是否都有逆元。可以使用包`examples/A4/fpoly`。

1. 对$p = 2, 3, 5, 7, 11, 13$运行$x^2 + 1$。当$p$取何值时，商环是一个域？与@exr:rquo-kronecker比较。
2. 对$\mathbb{F}_2$上次数为3的八个首一多项式运行程序。哪些会生成域？
:::
