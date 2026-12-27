---
title: 使用该定理
---

使用@thm:dac-akra-bazzi时，先找出指数$p$，计算积分，再乘以$x^p$。指数通常靠猜测得到，例如$p = 1$，而$\varphi(p) - 1$的正负号能告诉我们真正的指数$p$在猜测值的哪一侧。对于$g(x) = x^c$，积分分为三种情况，正好对应主定理的三种情形。

::: example ex:dac-median-recurrence
中位数的中位数：$T(x) = T(x/5) + T(7x/10) + x$。在$p = 1$处，$\varphi(1) = \frac15 + \frac{7}{10} = \frac{9}{10} < 1$，且$\varphi$递减，所以$p < 1$。数值解给出$p \approx 0.840$。然后
$$
\int_1^x \frac{u}{u^{p+1}} \, du = \int_1^x u^{-p} \, du = \frac{x^{1-p} - 1}{1 - p} ,
$$
且$x^p (1 + (x^{1-p} - 1)/(1 - p)) = \Theta(x)$。所以$T(x) = \Theta(x)$。第二章中定理@thm:srt-linear-select的证明需要先猜测$T(n) \le Cn$，再用归纳法。该定理不用猜测就直接给出阶，而且$p$的确切值并不重要，只需知道$p < 1$。
:::

::: example ex:dac-third-recurrence
$T(x) = T(x/3) + T(2x/3) + x$. 这里 $\varphi(1) = \frac13 + \frac23 = 1$，所以 $p = 1$，并且
$$
\int_1^x \frac{u}{u^2} \, du = \ln x .
$$
所以$T(x) = \Theta(x(1 + \ln x)) = \Theta(x \log x)$。在递归树中，叶子节点的深度在$\log_3 x$和$\log_{3/2} x$之间。深度到$\log_3 x$的各层都是满的，每层的工作量都是$x$，没有哪一层的工作量更多。所以这里递归树给出了同样的阶，但对于大多数各部分不等的递推关系，各层的结构没有这么简单。
:::

::: example ex:dac-master-case
一部分，$T(x) = aT(x/b) + x^c$满足$a \ge 1$、$b > 1$和$c \ge 0$。这里$a b^{-p} = 1$，所以$p = \log_b a$。积分为$\int_1^x u^{c-p-1} \, du$。若$c < p$，它至多为$1/(p - c)$，且$T(x) = \Theta(x^p)$。若$c = p$，它是$\ln x$，且$T(x) = \Theta(x^p \log x)$。若$c > p$，它是$(x^{c-p} - 1)/(c - p)$，且$T(x) = \Theta(x^c)$。这些就是@thm:master-theorem的三种情况，现在对所有实数$x$和所有实数$c \ge 0$成立。
:::

对于其他$g$，积分能给出主定理给不出的结果。对于$T(x) = 2T(x/2) + x/(1 + \ln x)$，我们有$p = 1$，而$\int_1^x du/(u(1 + \ln u)) = \ln(1 + \ln x)$，所以$T(x) = \Theta(x \log \log x)$。

::: pitfall pit:dac-akra-limits (定理不适用的情形)
该定理要求各部分的数量$k$固定、各部分所占比例$b_i < 1$为常数、系数为$a_i > 0$，且函数$g$具有多项式增长。它对这些递推关系没有任何说明：

1. $T(n) = T(n - 1) + n$，快速排序最坏情况：部分$n - 1$不是$n$的常数比例，且$T(n) = \Theta(n^2)$由一个求和构成。
2. $T(n) = \sqrt{n} \, T(\sqrt{n}) + n$：部分的数量随$n$增长。令$S(n) = T(n)/n$；则$S(n) = S(\sqrt{n}) + 1$，于是$T(n) = \Theta(n \log \log n)$。
3. $T(n) = 2T(n/2) + 2^n$: $g$增长过快。此处$T(n) = \Theta(2^n)$，因为根项占主导。
4. $T(n) = 2T(n/2) - n$：$g$是负数，$T$也可能是负数。
:::

::: check chk:dac-akra-examples
1. 求解$T(x) = 2T(x/4) + \sqrt{x}$。
2. 求解$T(x) = T(x/2) + T(x/4) + T(x/8) + x$。
3. 求解$T(x) = 3T(x/3) + x \ln x$。
:::
