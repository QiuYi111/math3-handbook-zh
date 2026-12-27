---
title: 带附加项的递推关系
---

汉诺塔规则$T_n = 2T_{n-1} + 1$和直线规则$L_n = L_{n-1} + n$有一个不含数列的附加项$f(n)$。这样的规则是非齐次的。本节的方法先求出一个解，再从齐次规则求出其余所有解。

## 特解

给定一个线性递推关系@eq:rec-linear，它的齐次部分是把$f(n)$换成 0 后的同一个规则。它的特征多项式不变。

::: theorem thm:inhomogeneous-solution (非齐次递推关系)
设$(u_n)$是某个线性递推关系的一个解。则序列$(a_n)$是解，当且仅当$(a_n - u_n)$是其齐次部分的解。
:::

::: proof
写出$a_n$和$u_n$的规则并相减。项$f(n)$相消，剩下的就是$a_n - u_n$的齐次规则。把同样的计算倒过来，就证明了逆命题：如果$a_n - u_n$满足齐次规则，把$u_n$的规则加上去，就得到$a_n$的完整规则。
:::

::: lean thm:inhomogeneous-solution
:::

一个单独的解$(u_n)$叫作特解。所以解为
$$ a_n = u_n + h_n , $$
设$(h_n)$取遍齐次部分的解，第2、3节对此有描述。求出特解之后，最后再由初始值确定$h_n$中的常数。

如何求一个特解？在常见情况下，$f(n)$是多项式乘幂的形式，第3节的理论会告诉我们该尝试什么。

::: proposition prop:rec-particular (一个特解)
设额外项为$f(n) = Q(n) s^n$，其中$Q$是次数为$d$的多项式，且$s \ne 0$。设$m$是$s$作为特征多项式$p$的根的重数，当$p(s) \ne 0$时，$m = 0$。那么该递推关系有一个形如$u_n = n^m q(n) s^n$的特解，其中$q$是次数至多为$d$的多项式。
:::

::: proof
设$(a_n)$为任一解。规则@eq:rec-linear中将$n + k$替换为$n$说明$L_p a$是序列$g$，乘以$g_n = f(n + k) = Q(n + k) s^k \cdot s^n$，这是一个次数为$d$的多项式，再乘以$s^n$。根据@lem:rec-step的第2部分，将$\Delta_s$应用于$g$会降低多项式的次数，因此经过$d + 1$步可得到零序列。由@lem:rec-peel使用$d + 1$次，
$$ L_{p(x)(x - s)^{d+1}} \, a = \Delta_s \bigl( \Delta_s ( \cdots \Delta_s (L_p a) \cdots ) \bigr) = 0 , $$
所以$a$满足$p(x)(x - s)^{d+1}$，其中$s$是重数为$m + d + 1$的根。由@thm:repeated-roots-solution，$a_n$是各项$q^*(n) s^n$之和，其中$\deg q^* < m + d + 1$；再加上关于$p$的其他根$r_j$的项$q_j(n) r_j^n$，其中$\deg q_j$小于$p$中的重数。这些项，以及$q^*(n) s^n$中满足$i < m$的$c_i n^i s^n$项，由@thm:repeated-roots-solution再次可知是齐次方程的解。把它们从$a_n$中减去。由@thm:inhomogeneous-solution，剩下的仍是解，并且具有形式$\sum_{i=m}^{m+d} c_i n^i s^n = n^m q(n) s^n$。
:::

::: lean prop:rec-particular
:::

实际上，我们把含未知系数的$n^m q(n) s^n$代入递推式，比较两边。该命题保证这些方程有解。

## 例子

::: example ex:rec-hanoi-again (河内塔问题（续）)
对于$T_n = 2T_{n-1} + 1$，额外项是$1 = 1 \cdot 1^n$，其中$d = 0$，$s = 1$。特征多项式$x - 2$在1处不为零，所以我们尝试常数$u_n = c$。由$c = 2c + 1$得$c = -1$。齐次部分$T_n = 2T_{n-1}$的解为$b 2^n$，所以$T_n = b 2^n - 1$，再由$T_0 = 0$得$b = 1$。这又是@prop:hanoi-moves，现在不需要猜测就能得到。
:::

::: example ex:rec-lines-again (直线问题（续）)
对于$L_n = L_{n-1} + n$，额外项是$n = n \cdot 1^n$，其中$d = 1$，$s = 1$。现在，1是$x - 1$的根，且$m = 1$，所以尝试$u_n = n(\alpha n + \beta)$。递推式要求
$$ n(\alpha n + \beta) - (n - 1)\bigl(\alpha (n - 1) + \beta\bigr) = \alpha (2n - 1) + \beta = n , $$
所以$2\alpha = 1$，$\beta - \alpha = 0$，即$\alpha = \beta = \frac12$。齐次解是常数，所以$L_n = b + \frac{n(n+1)}{2}$，由$L_0 = 1$得$b = 1$，与@prop:lines-regions一致。如果尝试不含因子$n^m$的$u_n = \alpha n + \beta$，方程就会无解。
:::

::: example ex:rec-exponential-term (幂形式的额外项)
解$a_n = 3a_{n-1} + 2^n$，其中$a_0 = 0$。这里，$s = 2$不是$x - 3$的根，所以尝试$u_n = c 2^n$。递推式要求$c 2^n = 3c 2^{n-1} + 2^n$，所以$c = \frac32 c + 1$，$c = -2$。因此$a_n = b 3^n - 2^{n+1}$，再由$a_0 = 0$得$b = 2$：
$$ a_n = 2 \cdot 3^n - 2^{n+1} . $$
检验：$a_1 = 0 + 2 = 2 = 6 - 4$，$a_2 = 6 + 4 = 10 = 18 - 8$。
:::

上例中的额外项$2^n$属于情况$m = 0$。对于递推式$a_n = 2a_{n-1} + 2^n$，2是根，尝试$c 2^n$会失败，而$c n 2^n$可行（@exr:rec-inhomogeneous）。当$f(n)$是若干形如$Q(n) s^n$的项之和时，由于递推式是线性的，对每一项分别求特解再相加。

::: pitfall pit:rec-constants-first
先加上特解，最后再确定齐次解中的常数。在@ex:rec-hanoi-again中，如果先用$T_0 = 0$来确定$b 2^n$，会得到$b = 0$，那么$0 - 1$就不是答案。初始值适用于整个解$u_n + h_n$，而不是其中某一部分。
:::

::: check chk:rec-inhomogeneous
1. 对于$a_n = 5a_{n-1} + 3$，@prop:rec-particular给出的特解是什么形式？求出它。
2. 对于$a_n = a_{n-1} + n^2$，它给出什么形式？为什么尝试$\alpha n^2 + \beta n + \gamma$会失败？
3. 解$a_n = 2a_{n-1} + 3$，其中$a_0 = 1$。
:::
