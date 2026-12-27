---
title: 中心二项式系数
---

帕斯卡三角形的第$2n$行有奇数个元素，即$2n + 1$个，因此有一个中间元素。它是本行中最大的元素，出现在许多计数中。它计数从$(0,0)$到$(n,n)$的格点路径，也计数抛硬币$2n$次恰得$n$次正面的方式。它还是第$n$行各项平方之和。本节说明它有多大。

::: definition def:central-binomial (中心二项式系数)
对于$n \ge 0$，**中心二项式系数**是$\binom{2n}{n}$。
:::

::: lean def:central-binomial
:::

对于$n = 0, 1, \dots, 8$，前几个值是
$$ 1, \ 2, \ 6, \ 20, \ 70, \ 252, \ 924, \ 3432, \ 12870 . $$
每一项大约是前一项的4倍，略少一些。本节将对此作出精确说明。

## 一行的形状

::: proposition prop:bin-unimodal (数值先上升，然后下降)
设$n \ge 1$。对于$0 \le k < n$，
$$ \frac{\binom{n}{k+1}}{\binom{n}{k}} = \frac{n - k}{k + 1} . $$
所以，当$k < (n-1)/2$时，$\binom{n}{k} < \binom{n}{k+1}$；当$k = (n-1)/2$时，两者相等；当$k > (n-1)/2$时，$\binom{n}{k} > \binom{n}{k+1}$。
:::

::: proof
由@eq:bin-factorial-formula，
$$ \frac{\binom{n}{k+1}}{\binom{n}{k}} = \frac{n!}{(k+1)!\,(n-k-1)!} \cdot \frac{k!\,(n-k)!}{n!} = \frac{n-k}{k+1} . $$
比值大于1当且仅当$n - k > k + 1$，也就是$k < (n-1)/2$；比值为1当且仅当$k = (n-1)/2$。
:::

::: lean prop:bin-unimodal
:::

所以每一行先上升到中间，再下降，如@fig:binomial-rows所示。在偶数行中，即第$2n$行，上升在$k = n$处结束，而$\binom{2n}{n}$比这一行其他各项都大。在奇数行中，两个中间项相等且最大。一个先上升后下降的序列称为单峰的。

## 用4的幂估计界限

::: proposition prop:central-binomial-bounds (中心二项式系数的界)
对于每一个$n \ge 0$，
$$ \frac{4^n}{2n + 1} \le \binom{2n}{n} \le 4^n . $$
:::

::: proof
第$2n$行有$2n + 1$个数，由@cor:bin-row-sum可知它们之和为$2^{2n} = 4^n$。所有数都是正数，所以其中一项$\binom{2n}{n}$不超过总和$4^n$。由@prop:bin-unimodal可知，$\binom{2n}{n}$是$2n + 1$个数中最大的，因此不小于它们的平均值，即$4^n / (2n + 1)$。
:::

::: lean prop:central-binomial-bounds
:::

证明只用到两个事实：一行的总和，以及峰值的位置。@fig:central-binomial展示了第20行的情况：各条形之和为$2^{20}$，平均高度是$2^{20}/21$，中间的条形高于平均值。

::: figure fig:central-binomial {fig=d1-central-binomial width=0.9}
帕斯卡三角形第20行的条形图。位于$k$处的条形高度为$\binom{20}{k}$，最高的条形是$\binom{20}{10} = 184\,756$。虚线是平均高度$2^{20}/21 \approx 49\,932$，是@prop:central-binomial-bounds在$n = 10$时的下界。上界$4^{10} = 1\,048\,576$远高于图的顶部。
:::

这两个界相差一个因子$2n + 1$。为了求出真实大小，把中心系数写成乘积。因为$(2n)! = (2 \cdot 4 \cdots 2n) \cdot (1 \cdot 3 \cdots (2n-1)) = 2^n n! \cdot (1 \cdot 3 \cdots (2n-1))$，
$$ \binom{2n}{n} = \frac{(2n)!}{n!\,n!} = \frac{2^n \cdot 1 \cdot 3 \cdots (2n-1)}{n!} = 4^n \prod_{k=1}^{n} \frac{2k-1}{2k} . $$ {#eq:bin-central-product}
对于$n = 3$：$64 \cdot \frac12 \cdot \frac34 \cdot \frac56 = 20$。@exr:bin-central-sharp利用@eq:bin-central-product证明
$$ \frac{4^n}{2\sqrt{n}} \le \binom{2n}{n} \le \frac{4^n}{\sqrt{2n+1}} \qquad (n \ge 1) . $$
N1第12章的斯特林公式给出极限：$\binom{2n}{n} \sqrt{\pi n} / 4^n \to 1$。所以真实大小约为$4^n / \sqrt{\pi n}$，接近@prop:central-binomial-bounds的两个界的几何平均。

::: example ex:bin-coin-tosses (正好一半是正面)
抛一枚公平的硬币$2n$次。全部$4^n$个正反面序列的可能性相同，其中$\binom{2n}{n}$个序列恰有$n$次正面。所以恰有$n$次正面的概率是$\binom{2n}{n}/4^n$。抛100次时，$n = 50$，上面的界给出概率介于$1/(2\sqrt{50}) \approx 0.071$和$1/\sqrt{101} \approx 0.0995$之间。精确值是$0.0796$，而$1/\sqrt{50\pi} \approx 0.0798$。最可能的结果出现的概率不到十二分之一。
:::

## 中间的质数

中心系数也包含关于素数的信息。每个素数$p$满足$n < p \le 2n$整除$\binom{2n}{n}$。确实，$p$整除分子$(2n)!$，因为$p$是其因数之一。但$p$不整除$n!\,n!$，因为$n!$的所有因数都小于$p$，而若一个素数整除一个乘积，则它必整除其中一个因数（F1 第9章）。由于$\binom{2n}{n}\,n!\,n! = (2n)!$，素数$p$整除$\binom{2n}{n}$。

::: example ex:bin-primes-middle (10到20之间的质数)
满足$p$和$10 < p \le 20$的素数是11、13、17和19，它们的乘积是$46\,189$。而$\binom{20}{10} = 184\,756 = 4 \cdot 46\,189$。
:::

当一个数被几个不同的素数整除时，它也被这些素数的乘积整除（F1第9章）。所以$(n, 2n]$中的素数之积整除$\binom{2n}{n}$，并且不超过$4^n$。许多大于$n$的素数之积不可能这么小，所以$n$和$2n$之间的素数不会太多。@exr:bin-primes-product把这一想法推广到不超过$m$的所有素数之积的界。P. Erdős用同一个系数证明了$n$和$2n$之间总有一个素数（见注）。

::: check chk:bin-central
1. 对$n = 4$检验@prop:central-binomial-bounds。
2. 第9行中哪些项最大？使用@prop:bin-unimodal。
3. 由@eq:bin-central-product计算$\binom{8}{4}$。
:::
