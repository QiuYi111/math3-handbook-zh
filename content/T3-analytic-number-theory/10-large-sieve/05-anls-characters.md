---
title: 特征
---

点$\frac aq$属于模$q$的剩余类，特征也是如此。高斯和把不等式从一边移到另一边。

## 从分数到特征

::: theorem thm:anls-multiplicative (特征的大筛法)
对每一个整数 $Q \ge 1$ 和所有复数 $a_n$ 都有
$$ \sum_{q \le Q} \frac q{\varphi(q)} {\sum_{\chi \bmod q}}^{\!\!*} \, \Big| \sum_{n = M + 1}^{M + N} a_n \chi(n) \Big|^2 \le (N + Q^2) \sum_{n = M + 1}^{M + N} |a_n|^2 . $$ {#eq:anls-multiplicative}
:::

这就是**特征的大筛法**。当$q = 1$时，唯一的特征是$\chi = 1$。它是本原的，其项为$|\sum a_n|^2$。当$q = 2$时，没有本原特征。

::: proof
设$\chi$为模$q$的本原特征，$g(\overline\chi)$为高斯和。由@eq:anch-chi-expansion，我们有
$$ \chi(n) = \frac1{g(\overline\chi)} \sum_{a \bmod q} \overline\chi(a) \, e\Big(\frac{an}q\Big) \quad\text{for all integers } n . $$
当$\gcd(n, q) > 1$时这也成立，此时两边都为0。这里需要$\chi$是本原的。乘以$a_n$再求和：
$$ \sum_n a_n \chi(n) = \frac1{g(\overline\chi)} \sum_{a \bmod q} \overline\chi(a) \, S\Big(\frac aq\Big) . $$
由于 $|g(\overline\chi)|^2 = q$（@thm:anch-gauss-sum），可知
$$ q \, {\sum_{\chi \bmod q}}^{\!\!*} \, \Big| \sum_n a_n \chi(n) \Big|^2 \le \sum_{\chi \bmod q} \Big| \sum_{a \bmod q} \overline\chi(a) \, S\Big(\frac aq\Big) \Big|^2 = \varphi(q) {\sum_{a \bmod q}}^{\!\!*} \, \Big| S\Big(\frac aq\Big) \Big|^2 . $$
中间我们加上了其他特征的项，它们都是非负的。最后一步展开平方，并利用模$q$的所有特征的正交性（@thm:anch-orthogonality）。除以$\varphi(q)$，对$q \le Q$求和，并使用@cor:anls-farey。
:::

::: example
取$Q = 3$、$N = 3$和$a_n = 1$。本原特征是1和$\chi_3$，且$\sum \chi_3(n) = 1 - 1 + 0 = 0$。左边是$3^2 = 9$。当$a_1 = 1$、$a_2 = -1$、$a_3 = 0$时，它是$\frac32 \cdot 2^2 = 6$。右边分别是36和24。
:::

## 不等式说明了什么

模不超过$Q$的本原特征大约有常数倍的$Q^2$个。若$N \le Q^2$，则定理说明$\big|\sum a_n \chi(n)\big|^2$的平均值至多为常数倍的$\sum |a_n|^2$。这相当于带随机符号的和的大小。当$a_n = \Lambda(n)$且只取一个特征时，这样的上界我们只知道在广义黎曼假设下成立，并且最多差对数因子。当$Q$远小于$\sqrt N$时，该定理对素数来说太弱，第11章需要第10.8节中的双线性型。

这个不等式对所有字符整体而言都不成立。取$a_n = 1$作为$K$个模$(\sqrt N, N]$和$a_n = 0$中的$Q = \sqrt N$的情况。每个模$q \le Q$的主特征给出项$K^2$，因此它们共同给出至少$QK^2$。不等式@eq:anls-multiplicative的右边是$2NK$。当$N$较大时，这个值更小，因为$K$大约等于$\frac N{\log N}$。对于某个模数$q$及其所有特征，还存在另一个不等式（@exr:anls-one-modulus）。

::: check chk:anls-characters
1. 写出$Q = 4$的左边对应@eq:anls-multiplicative的内容。
2. 兰兰证明在模 $q > 1$的主特征情况下为何失效？
:::
