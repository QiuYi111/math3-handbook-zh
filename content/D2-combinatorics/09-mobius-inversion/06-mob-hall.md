---
title: 霍尔定理与项链
---

这个递推式从$t$以下的取值算出$\mu(s, t)$。P. Hall 发现了一个把区间$[s, t]$作为一个整体来考察的公式：$\mu(s, t)$是它的链的交替计数。本节后半部分回到第7章的项链问题。在因数上的莫比乌斯反演可以计算非周期的项链，即 Lyndon 词，以及$\mathbb{F}_p$上的不可约多项式。

## 链与莫比乌斯函数

::: theorem thm:mob-hall (霍尔定理) {lean="none: needs chains in the incidence algebra, long"}
在局部有限的偏序集中，设$s < t$，并设$c_i$为长度为$i$的链$s = u_0 < u_1 < \dots < u_i = t$的个数。则
$$ \mu(s, t) = -c_1 + c_2 - c_3 + \dots = \sum_{i \ge 1} (-1)^i c_i . $$ {#eq:mob-hall}
:::

::: proof
设$\eta = \zeta - \delta$。由@prop:mob-zeta-powers得$\eta^i(s, t) = c_i$。设$\ell$为从$s$到$t$的最长链的长度。则当$i > \ell$时，对$[s, t]$中所有$u \le v$都有$\eta^i(u, v) = 0$。设$\nu = \sum_{i=0}^{\ell} (-1)^i \eta^i$，其中$\eta^0 = \delta$。这个和逐项相消：
$$ \zeta \nu = (\delta + \eta) \sum_{i=0}^{\ell} (-1)^i \eta^i = \delta + (-1)^{\ell} \eta^{\ell + 1} , $$
并且最后一项在每个满足$u \le v$的区间$[s, t]$上都为 0。所以$\zeta \nu$和$\delta$在$[s, t]$上一致。由@eq:mob-inverse（取$f = \zeta$），这些等式逐项确定了$\zeta$的逆元在$[s, t]$上的取值。所以$\nu$和$\mu$在$[s, t]$上一致，在$(s, t)$处这个值就是@eq:mob-hall。
:::

@fig:mob-hall-chains在@fig:mob-recursion的偏序集上验证该定理。在布尔格$B_k$中，从$\varnothing$到$[k]$的长度为$i$的链，相当于把$[k]$的元素按顺序分成$i$个非空组。因此$c_i = i! \, S(k, i)$，定理给出$\sum_i (-1)^i i! \, S(k, i) = (-1)^k$。长度为$i$的链就是第8章中含$i$个块的有序集合划分。

::: figure fig:mob-hall-chains {fig=d2-mob-hall-chains width=1.0}
在@fig:mob-recursion的偏序集中，从$\hat{0}$到$\hat{1}$有7条链，每条画成一条彩色路径。长度为1的链符号为$-1$，4条长度为2的链符号为$+1$，2条长度为3的链符号为$-1$。和$-1 + 4 - 2 = 1$等于$\mu(\hat{0}, \hat{1})$。
:::

Hall 定理在拓扑学中有意义。开区间$\{u : s < u < t\}$上的链构成一个由单形搭成的空间，而$\mu(s, t)$是它的约化欧拉示性数。后面关于偏序集与格的一卷会用到这个观点。这里我们用该定理来计数、来估计上界：从$s$到$t$的链至多有$\lvert \mu(s, t) \rvert$条。

## 本原词与 Lyndon 词

固定一个由$k$个字母组成的字母表$0 < 1 < \dots < k - 1$。如第 7 章所述，词$w_1 w_2 \cdots w_n$的一次旋转指词$w_{j+1} \cdots w_n w_1 \cdots w_j$；项链是指一个词在旋转下得到的等价类。

::: definition def:mob-lyndon (本原词与 Lyndon 词)
长度为$n \ge 1$的词$w$若是某个较短词$u$的幂$u^m = u u \cdots u$，其中$m \ge 2$，则称它为本原词。**本原项链**是一个本原词在旋转下得到的等价类。**Lyndon 词**是本原词中按字典序小于它的每个其他旋转的词。
:::

::: lean def:mob-lyndon
:::

$0001$、$0011$和$0111$是 Lyndon 词。$0101 = (01)^2$不是本原词；$0010$是本原词但不是 Lyndon 词，因为它的旋转$0001$更小。@fig:mob-lyndon展示了长度为 4 的二进制项链。

::: figure fig:mob-lyndon {fig=d2-mob-lyndon width=1.0}
长度为 4 的二进制项链有 6 个。每个都画成圆上的 4 颗珠子，其旋转列在下方。3 个本原项链已上色，它们的 Lyndon 词$0001$、$0011$和$0111$位于上方。项链$0000$、$1111$和$0101$是较短词的幂，它们的旋转少于 4 个。
:::

::: lemma lem:mob-primitive (本原根) {lean="none: primitive roots of words, long"}
每个长度为$n \ge 1$的词$w$都是$u^{n/d}$，对应唯一一个词$u$，其长度$d$整除$n$。长度为$n$的词有$n$个不同的旋转，而且它们全都如此。
:::

::: proof
让$\rho$把单词循环移动一位。@thm:smb-cycle的证明表明：满足$\rho^j w = w$的$j$恰好是最小正整数$d > 0$的倍数；并且$d \mid n$，且$w$是一个由$d$个字母组成的块$u$，重复了$n/d$次。如果$u = v^e$且$e \ge 2$，那么$\rho^{d/e} w = w$，这与$d$的选取矛盾。所以$u$是本原的。如果$w = (u')^{n/d'}$，其中$u'$是本原的，那么$\rho^{d'} w = w$，于是$d \mid d'$，且$u' = u^{d'/d}$。由于$u'$是本原的，$d' = d$，且$u' = u$。

一个词$w$恰有$d$个不同的旋转，所以一个原始词有$n$个旋转。对$u^m$旋转之后得到$(u')^m$，其中$u'$是$u$的一个旋转，所以原始词的旋转也是原始的。
:::

::: theorem thm:mob-lyndon-count (Lyndon 词的计数) {lean="none: rests on lem:mob-primitive and Lyndon factorization"}
长度为$n$、使用$k$个字母的 Lyndon 词的个数是
$$ M_k(n) = \frac{1}{n} \sum_{d \mid n} \mu(d) \, k^{n/d} . $$ {#eq:mob-lyndon}
它也是长度为$n$、使用$k$个字母的本原项链的个数。
:::

::: proof
设$P(n)$是长度为$n$的原始词的个数。由@lem:mob-primitive，这$k^n$个词中的每一个都恰好是某个长度为$d \mid n$的原始词$u$的$u^{n/d}$。所以$k^n = \sum_{d \mid n} P(d)$，而@eq:mob-classical给出$P(n) = \sum_{d \mid n} \mu(n/d) \, k^d$。由引理，每个原始项链含有$n$个原始词，所以共有$P(n)/n$个原始项链。每个原始项链恰好含有一个林登词，即它最小的成员，因为这$n$个旋转互不相同。变换$d \mapsto n/d$给出@eq:mob-lyndon。
:::

当$k = 2$且$n = 6$时，$M_2(6) = (64 - 8 - 4 + 2)/6 = 9$。长度为$n$的项链是某个本原项链$u$的$u^{n/d}$在旋转下得到的等价类，这个本原项链的长度$d \mid n$。所以所有项链的个数是$\sum_{d \mid n} M_k(d)$；当$k = 2$且$n = 6$时，它为$2 + 1 + 2 + 9 = 14$，这正是@eq:smb-necklaces用欧拉函数得到的结果。

## 杜瓦尔算法

Lyndon 词可以拼出所有词。根据 K.-T. Chen、R. H. Fox 和 R. C. Lyndon 的一条定理，每个词都能唯一地写成 Lyndon 词的乘积$w = \ell_1 \ell_2 \cdots \ell_m$，其中各 Lyndon 词按字典序满足$\ell_1 \ge \ell_2 \ge \dots \ge \ell_m$。这就是[Lyndon 分解]{.idx}，我们直接使用它，不加证明。J.-P. Duval 在 1983 年给出了一种算法，能在线性时间内求出该分解@duval1983。

::: algorithm alg:mob-duval (杜瓦尔算法)
1. 输入：词$w_0 w_1 \cdots w_{n-1}$
2. $i \gets 0$
3. 而$i < n$：
4. | $j \gets i + 1$, $k \gets i$
5. | 当$j < n$且$w_k \le w_j$时：
6. | | 若$w_k < w_j$，则$k \gets i$；否则$k \gets k + 1$。
7. | | $j \gets j + 1$
8. | 当$i \le k$时：
9. | | 输出因子$w_i \cdots w_{i + j - k - 1}$，并令$i \gets i + j - k$。
10. 按输出顺序返回这些因子。
:::

在第5到第7行的循环中，部分$w_i \cdots w_{j-1}$是长度为$j - k$的Lyndon词的幂，后接该词的一个前缀。第8行输出该Lyndon词的副本，之后重新读取剩余部分。每个字母被比较的次数有界，因此该算法使用了$O(n)$次比较。一个词是Lyndon词当且仅当该算法返回一个因子。`LyndonWords`在`examples/D2/poset`中列出了通过此测试的Lyndon词，其测试检查@eq:mob-lyndon对于$k \le 3$和$n \le 10$的情况。

```go file=examples/D2/poset/poset.go region=duval
i := 0
for i < n {
    j, k := i+1, i
    for j < n && w[k] <= w[j] {
        if w[k] < w[j] {
            k = i
        } else {
            k++
        }
        j++
    }
    for i <= k {
        out = append(out, w[i:i+j-k])
        i += j - k
    }
}
```

## 不可约多项式

同样的计数也出现在代数中。关于$\mathbb{F}_p$的多项式，若其最高次项系数为 1，则称为首一多项式；若其次数至少为 1，且不能写成两个次数较小的多项式的乘积，则称为不可约多项式。我们从代数中借用如下事实：每个首一多项式都能唯一地写成首一不可约多项式的乘积，因子的顺序除外。

::: corollary cor:mob-irreducible-count (不可约多项式) {lean="none: the count of irreducible polynomials over `F_p` is not in Mathlib; long"}
设$I_n$为$\mathbb{F}_p$上次数为$n$的首一不可约多项式的个数。则
$$ p^n = \sum_{d \mid n} d \, I_d \quad \text{and} \quad I_n = \frac{1}{n} \sum_{d \mid n} \mu(d) \, p^{n/d} = M_p(n) . $$
特别地，对每个$n \ge 1$都有$I_n \ge 1$。
:::

::: proof
设$\mathcal{I}$为首一不可约多项式的类，以次数作为大小。由唯一分解性质，首一多项式是$\mathcal{I}$中元素的多重集，次数为$n$的首一多项式有$p^n$个。由@thm:smb-multiset，
$$ \frac{1}{1 - p x} = \exp \Bigl( \sum_{m \ge 1} \frac{I(x^m)}{m} \Bigr) . $$
两边取以@lem:smb-exp-log为底的对数。左边得到$\sum_n p^n x^n / n$，右边$x^n$的系数是$\sum_{d \mid n} I_d / (n/d)$。乘以$n$得$p^n = \sum_{d \mid n} d \, I_d$。再由@eq:mob-classical得$n I_n = \sum_{d \mid n} \mu(n/d) \, p^d$，这就是$n M_p(n)$。

当$n \ge 2$时，项$d = n$等于$p^n$，其余各项都满足$d \le n/2$。它们的绝对值之和至多为$p + p^2 + \dots + p^{\lfloor n/2 \rfloor} < p^{\lfloor n/2 \rfloor + 1} \le p^n$。所以$n I_n > 0$。当$n = 1$时，$I_1 = p$。
:::

当$p = 2$时，计数$I_1, \dots, I_6$为$2, 1, 2, 3, 6, 9$，与二进制 Lyndon 词的计数相同。$\mathbb{F}_2$上唯一的 2 次不可约多项式是$x^2 + x + 1$。后面关于代数的某卷会用次数为$n$的不可约多项式构造一个含$p^n$个元素的域，而本推论表明，对每个$n$都存在这样的多项式。

::: check chk:mob-hall
1. 数一数从$\hat{0}$到$\hat{1}$在$\Pi_3$中的链的数量，并验证@eq:mob-hall。
2. 列出长度为 5 的二进制 Lyndon 词，并将它们的个数与@eq:mob-lyndon比较。
3. 求$I_4$，其中$p = 3$。
:::
