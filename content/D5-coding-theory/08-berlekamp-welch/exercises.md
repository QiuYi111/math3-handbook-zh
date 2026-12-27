---
title: 练习
---

::: exercise exr:bwd-hand {level=1}
码字$y = (3, 5, 1, 1, 6, 0)$来自$\operatorname{RS}_7[6, 2]$，其点为$1, 3, 2, 6, 4, 5$。它有一个错误。找出次数为1的$E$、次数至多为2的$N$、消息和错误位置。然后描述@eq:bwd-welch在$t = 2$时的所有解。
:::

::: exercise exr:bwd-lc-one {level=1}
证明序列$0, 0, 0, 1$在每个域上都有线性复杂度4。在$\mathbb{F}_q$上，有多少个长度为4的寄存器能生成它？$0, 0, 0, 1, 0$的复杂度是多少？
:::

::: exercise exr:bwd-one-error {level=1}
设$w = 1$。用$S_1$和$S_2$表示$X_1$和$Y_1$，并验证Forney公式。在$\mathbb{F}_7$中，当$S_1 = 1$、$S_2 = 2$时，位置和值是多少？
:::

::: exercise exr:bwd-homogeneous {level=2}
把@eq:bwd-welch中关于$E$的条件换成$\deg E \le t$。现在$(0, 0)$是一个解。

1. 设$n - k$为偶数。证明对于每一个词$y$，都存在一个不同于$(0, 0)$的解。
2. 设$w \le t$。证明除$(0, 0)$外的每个解都满足$E \ne 0$和$N = fE$。
:::

::: exercise exr:bwd-too-many {level=2}
设$q \ge 5$为质数，取$\operatorname{RS}_q[3, 1]$，其点为$1, 2, 3$。证明@eq:bwd-welch对$y = (1, 2, 3)$无解。证明对$y_i = \alpha_i^{-1}$存在解，但$E$不能整除$N$。为什么这不与@thm:bwd-welch矛盾？
:::

::: exercise exr:bwd-start {level=2}
一个循环码的零点为$\alpha^b, \dots, \alpha^{b+2t-1}$，其中$b \in \mathbb{Z}$。设$S_j = y(\alpha^{b+j-1})$，并像前面那样定义$S(x)$。哪些$\Lambda$和$\Omega$满足关键方程？证明误差值为$-X_l^{1-b} \, \Omega(X_l^{-1})/\Lambda'(X_l^{-1})$。
:::

::: exercise exr:bwd-two-errors {level=2}
一个二元BCH码，若$\delta = 5$，则$t = 2$。证明在一次或两次错误时，$S_1 \ne 0$且$\Lambda = 1 + S_1 x + (S_3/S_1 + S_1^2) x^2$。接收端如何判断只有一位出错？
:::

::: exercise exr:bwd-transform {level=2}
从@ex:bwd-key中取$\Lambda = 1 + 5x^2$和$S_1, \dots, S_4 = 1, 1, 2, 2$。用递推关系计算$S_5$和$S_6 = S_0$，再由逆变换求出误差$e$。
:::

::: exercise exr:bwd-erasures-sharp {level=2}
设$1 \le k \le n$，$0 \le s \le n$，$e \ge 0$，且$2e + s > n - k$。证明$\operatorname{RS}_q[n, k]$不存在能纠正每一种$s$个擦除和至多$e$个错误的解码器。
:::

::: exercise exr:bwd-lean {level=2 lean=true}
在 Lean 4 中使用 Mathlib，设$F$为一个域，设$a, b \in F[x]$。用`EuclideanDomain.gcd_eq_gcd_ab`证明存在$s$和$t$，满足$as + bt = \gcd(a, b)$。解码器需要用到@eq:ffc-euclid中的哪几行，而这条命题并未提到它们？
:::

::: exercise exr:bwd-rank {level=3}
设$w \le t$。证明当$w \le \nu \le t$时，$H_\nu$的秩为$w$。找出某个域上的两个错误，使$H_1$奇异。
:::

::: exercise exr:bwd-euclid-points {level=3}
设$n - k = 2t$和$y \ne 0$。设$P = \prod_i (x - \alpha_i)$，且设$R$为次数小于$n$的多项式，满足对所有$i$有$R(\alpha_i) = y_i$。对$r_0 = P$和$r_1 = R$运行欧几里得算法，停在第一个次数小于$t + k$的$r_i$处。证明若$w \le t$则$f = r_i / t_i$。此解码器需要多少次运算？
:::

::: exercise exr:bwd-erasure-locator {level=3}
设$y$有$s \le 2t$个擦除，位于位置$Z_1, \dots, Z_s$，擦除处填0，其余位置有$e$个错误，且满足$2e + s \le 2t$。设$\Gamma = \prod_i (1 - Z_i x)$，$T = \Gamma S \bmod x^{2t}$。设$\Lambda$为$e$个错误的位置多项式，不包含擦除。

1. 证明存在次数小于$e + s$的$\Omega$，满足$\Lambda T \equiv \Omega \pmod{x^{2t}}$，且与$\Lambda$没有公共零点。
2. 设$u = \lfloor (2t - s)/2 \rfloor$。证明每一对满足$AT \equiv B \pmod{x^{2t}}$、$\deg A \le u$和$\deg B < u + s$的$(A, B)$都具有形式$(h\Lambda, h\Omega)$。
:::

::: exercise exr:bwd-count {level=3}
设$A_M(L)$为在$\mathbb{F}_q$上、长度为$M$、线性复杂度为$L$的序列的个数。证明$A_M(0) = 1$，且
$$ A_M(L) = (q - 1) \, q^{\min(2L - 1, \, 2M - 2L)} \qquad (1 \le L \le M) . $$
:::

::: exercise exr:bwd-compute {level=3 compute=true}
用四个解码器解码$\operatorname{RS}_{256}[255, 223]$中的1000个随机码字，每个加入16个随机错误（种子为1），并验证结果一致。然后用17个错误，统计解错码字的个数和失败的次数。与@ex:bwd-balls比较。对$\operatorname{RS}_{16}[15, 11]$分别用2个和3个错误重复上述过程。
:::

::: exercise exr:bwd-paper {level=4 source=massey1969}
设$s_0, \dots, s_{M-1}$的线性复杂度为$L$，满足$2L > M$和$L \le M$，且并非所有项都是0。设$C$、$B$和$m$为@alg:bwd-massey结束时的值。

1. 证明满足$\deg Q < 2L - M$的$q^{2L-M}$个多项式$C + Q x^m B$都是$\mathbb{F}_q$上的最短寄存器。
2. 证明关于$L$个未知数$c_1, \dots, c_L$的$M - L$个方程@eq:bwd-register线性无关。由此推出，第1部分给出了所有最短寄存器。
3. 在论文中找出对应的定理，并找出将寄存器与BCH码解码连接起来的部分。
:::
