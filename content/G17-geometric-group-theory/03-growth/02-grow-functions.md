---
title: 增长函数
---

::: definition def:grow-function (增长函数)
设$S$是$G$的一个有限对称生成集。群$G$关于$S$的**增长函数**$b \colon \mathbb{N} \to \mathbb{N}$是指满足$b(n)$为球$B(n) = \{ g \in G : |g| \leq n \}$中元素个数的函数。若需标明群或集合，则写作$b_G$或$b_S$。
:::

函数$b$依赖于$S$。对于$\mathbb{Z}$，集合$\{ \pm 1 \}$给出$2n + 1$，集合$\{ \pm 1, \pm 2 \}$给出$4n + 1$。我们希望比较函数，使得这样的差异消失。

::: definition def:grow-type (增长类型)
设$f, g \colon \mathbb{N} \to [0, \infty)$为非减函数。我们写$f \lesssim g$，如果存在整数$C \geq 1$，使得
$$ f(n) \leq C \, g(Cn) \qquad \text{for all } n \geq 1 . $$ {#eq:grow-type}
如果$f \lesssim g$且$g \lesssim f$，那么$f$和$g$具有相同的*增长类型*。
:::

该关系是传递的：由$f(n) \leq C g(Cn)$和$g(n) \leq D h(Dn)$得到$f(n) \leq CD \, h(CDn)$。对函数$g \geq 1$，问$f(n) \leq C g(Cn + C) + C$是同一回事，因为对$n \geq 1$有$C g(Cn + C) + C \leq 2C g(2Cn)$。当$d \neq e$时，幂$n^d$和$n^e$类型不同。函数$2^n$和$3^n$类型相同，因为$3^n \leq 2^{2n}$。

::: pitfall
@def:wmet-dehn-function中德恩函数的关系$\preceq$允许一个额外的线性项。计算增长函数时不要用它。有了这一项，函数$1$和$n$就属于同一类型，于是有限群与$\mathbb{Z}$就有相同的增长。
:::

::: proposition prop:grow-invariant (增长与准等距映射)
设$G$和$H$为有限生成群。

1. 如果存在准等距嵌入$G \to H$，那么$b_G \lesssim b_H$。因此，增长类型是准等距不变量。它与生成集的选取无关，并且有限指数子群具有该群的增长类型。
2. 如果$H$是$G$的子群，则$b_H \lesssim b_G$。
3. 如果$Q$是$G$的商，以$G$的生成元的像作为生成元，则$b_Q(n) \leq b_G(n)$。
:::

::: proof
*1.* 设$f \colon G \to H$具有整数常量$(L, C)$，且满足$C \geq 1$，并设$n \geq 1$。对于$g \in B_G(n)$，元素$f(1)^{-1} f(g)$的长度至多为$Ln + C \leq (L + C)n$。若$f(g) = f(g')$，则$d(g, g') \leq LC$由@eq:qiso-embedding得出。因此，至多有$b_G(LC)$个元素$g$具有相同的像，且
$$ b_G(n) \leq b_G(LC) \cdot b_H((L + C)n) . $$
其他结论由@prop:qiso-inverse和@prop:qiso-first得出。

*2.* 取$G$的一个有限生成集，使它包含$H$的一个生成集。那么$B_H(n) \subseteq B_G(n)$。由第1部分可知，生成集的选取无关紧要。

*3.* 投影将 $B_G(n)$ 映射到 $B_Q(n)$，因为像中的每个词都是某个词的像。
:::

## 增长率

::: proposition prop:grow-rate (增长率)
对于所有 $m, n \geq 0$，我们有 $b(m + n) \leq b(m) \, b(n)$。极限
$$ \lim_{n \to \infty} b(n)^{1/n} = \inf_{n \geq 1} b(n)^{1/n} $$ {#eq:grow-rate}
存在，并且至少为$1$。如果$G$的某个有限生成集使该值大于$1$，那么每个有限生成集都使它大于$1$。
:::

::: proof
将长度至多为$m + n$的词切分为一个长度至多为$m$的词和一个长度至多为$n$的词。所以$B(m + n) \subseteq B(m) B(n)$，不等式得证。

设$\omega$为@eq:grow-rate中的下确界。由$b(n) \geq 1$可知，它至少为$1$。设$\epsilon > 0$，选取$m \geq 1$，使得$b(m)^{1/m} < \omega + \epsilon$。写$n = qm + r$，其中$0 \leq r < m$。那么
$$ b(n) \leq b(m)^q \, b(r) \leq (\omega + \epsilon)^{qm} \, b(m) \leq (\omega + \epsilon)^n \, b(m) , $$
因为$\omega + \epsilon > 1$。$b(m)$的$n$次方根趋于$1$，所以对所有充分大的$n$都有$b(n)^{1/n} < \omega + 2\epsilon$。这个极限也至少为$\omega$，因此极限就是$\omega$。关于满足$a_{m+n} \leq a_m + a_n$的数列的这一结论，这里取$a_n = \log b(n)$，称为*Fekete引理*。

设$S$和$T$为两个生成集，其速率分别为$\omega_S$和$\omega_T$。由@prop:wmet-change-generators可知，存在整数$C \geq 1$，使得对所有$n$有$b_S(n) \leq b_T(Cn)$。取$n$次根得$\omega_S \leq \omega_T^C$。因此$\omega_S > 1$蕴含$\omega_T > 1$。
:::

::: definition def:grow-polynomial (多项式增长)
有限生成群$G$如果存在$C, d \geq 0$，使得对所有$n \geq 1$都有$b(n) \leq C n^d$，就称为**多项式增长群**。
:::

::: definition def:grow-exponential (指数增长)
有限生成群$G$如果@prop:grow-rate的极限$\omega$大于$1$，就称为**指数增长群**。如果$\omega = 1$，该群具有*亚指数增长*。
:::

由@prop:grow-invariant和@prop:grow-rate可知，这两个性质都不依赖于$S$。但数$\omega$依赖于生成集。如果$\omega > 1$，那么因为$\omega$是下确界，对所有$n$都有$b(n) \geq \omega^n$。任何群的增长都不会超过指数函数，因为$b(n) \leq b(1)^n$。多项式增长的群具有亚指数增长。是否存在介于两者之间的增长，正是@sec:grow-intermediate要回答的问题。

::: example ex:grow-first-groups (幂与指数函数)
在$\mathbb{Z}^2$中有$4k$个点具有$|p| + |q| = k \geq 1$，所以$b(n) = 1 + 4(1 + \dots + n) = 2n^2 + 2n + 1$。对于$\mathbb{Z}^k$，所有具有$|p_i| \leq n/k$的点都在$B(n)$中，且$B(n)$的所有点都有$|p_i| \leq n$。因此增长类型是$n^k$。

在自由群$F_2$中，长度为$k \geq 1$的约化词共有$4 \cdot 3^{k-1}$个，即$b(n) = 2 \cdot 3^n - 1$和$\omega = 3$。对于$F_k$，相同的计数得到$\omega = 2k - 1$。这是具有$k$个生成元及其逆元的群所能达到的最大值。
:::

::: example ex:grow-lamplighter (灯夫群)
$L_2$的球面有$1, 3, 6, 12, 22, 40, 71, 123, 212$个元素。我们将证明增长率是$\varphi = \frac{1 + \sqrt5}{2} = 1.618$，即方程$\varphi^2 = \varphi + 1$的根。长度由@prop:wmet-lamplighter-length给出。

*下界。* 统计满足$(A, w)$且具有$w \geq 0$和$A \subseteq \{ 0, 1, \dots, w \}$的元素。它们的长度是$|A| + w$。因此，长度为$m$的这样的元素个数是
$$ a_m = \sum_{w=0}^{m} \binom{w + 1}{m - w} , \qquad a_0 = 1 , \quad a_1 = 2 , \quad a_2 = 3 , \quad a_3 = 5 . $$
帕斯卡法则给出：对$m \geq 2$有$a_m = a_{m-1} + a_{m-2}$。由归纳法可得$\varphi^m \leq a_m \leq \varphi^{m+1}$。因此$b(m) \geq a_m \geq \varphi^m$，且$\omega \geq \varphi$。

上界。设$(A, p)$的长度为$k \leq n$，其中$l$和$r$如@prop:wmet-lamplighter-length所述。宽度$w = r - l$满足$|A| + w \leq k$。对于给定的$l$和$p$，集合$A - l$是所计数的集合之一。$l$最多有$n + 1$个值，$p$最多有$2n + 1$个值，所以
$$ b(n) \leq (n + 1)(2n + 1) \sum_{m=0}^{n} a_m \leq (2n + 1)^3 \, \varphi^{n+1} . $$
右侧的$n$次方根趋于$\varphi$。所以$\omega = \varphi$。
:::

## 计算球体

一个程序若能判断两个词何时相等，就能找到$b(n)$。@alg:wmet-ball保留整个球。算增长函数时，我们需要的内存更少。

::: algorithm alg:grow-spheres (各球的大小)
*输入：*$G$中元素的正规形，乘法$(g, s) \mapsto gs$，其中$s \in S$，以及$n$。*输出：*长度为$0, 1, \dots, n$的元素个数。

1. 设$S_{-1}$为空且$S_0 = \{ 1 \}$。
2. 对于$k = 1, \dots, n$，设$S_k$为所有具有$g \in S_{k-1}$和$s \in S$且不在$S_{k-1}$或$S_{k-2}$中的$gs$的集合。
3. 返回$S_0, \dots, S_n$的大小。
:::

这是正确的，因为紧邻$S_{k-1}$的元素，其长度为$k - 2$、$k - 1$或$k$。这里我们用到$S$是对称的。乘积的个数是$|S| \, b(n - 1)$。

```go file=examples/G17/growth/growth.go region=spheres
// Spheres returns the numbers of elements of length 0, 1, ..., n. The
// elements are normal forms, and gens contains the inverse of each of its
// elements. The program keeps only the last two spheres.
func Spheres[E comparable](one E, gens []E, mul func(g, s E) E, n int) []int {
    last, sphere := map[E]bool{}, map[E]bool{one: true}
    sizes := []int{1}
    for k := 1; k <= n; k++ {
        next := map[E]bool{}
        for g := range sphere {
            for _, s := range gens {
                if h := mul(g, s); !last[h] && !sphere[h] {
                    next[h] = true
                }
            }
        }
        last, sphere = sphere, next
        sizes = append(sizes, len(next))
    }
    return sizes
}
```

用这个程序，我们算出了@sec:grow-opening中表格的前三行。对$L_2$，它给出$b(16) = 31762$，其中$b(16)^{1/16} = 1.911$和$b(16)/b(15) = 1.651$。根增长到$\varphi$很慢。

::: check chk:grow-functions
1. 下列函数$n^2$、$5n^2 + 1$、$n^2 \log(n + 1)$、$2^n$和$n^2 2^n$中，哪些具有相同的增长类型？
2. 群的增长率能小于$b(5)^{1/5}$吗？能大于吗？
3. 设$G$具有指数增长，且$H$是有限指数的子群。$H$是否具有指数增长？
:::
