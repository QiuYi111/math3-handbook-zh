---
title: Krawtchouk多项式
---

麦克威廉斯恒等式的系数为每个权值提供一个线性方程，对应一个固定的整数表。

::: definition def:macw-krawtchouk (Krawtchouk多项式)
设 $n \ge 1$、$q \ge 2$ 和 $0 \le k \le n$ 为整数。度数为 $k$ 的 **克劳特丘克多项式** 是
$$ K_k(X) = \sum_{j=0}^{k} (-1)^j (q - 1)^{k-j} \binom{X}{j} \binom{n - X}{k - j} , $$ {#eq:macw-krawtchouk}
其中 $\binom{X}{j} = X(X - 1) \cdots (X - j + 1)/j!$。
:::

::: lean def:macw-krawtchouk
:::

符号未显示 $n$ 和 $q$。$K_k$ 的首项系数是 $(-q)^k/k!$。对于整数 $i$ 满足 $0 \le i \le n$，二项式定理给出
$$ \sum_{k=0}^{n} K_k(i) \, z^k = \bigl( 1 + (q - 1)z \bigr)^{n-i} (1 - z)^i . $$ {#eq:macw-generating}

::: theorem thm:macw-krawtchouk (对偶权重分布)
设$C$是长度为$n$、定义在$\mathbb{F}_q$上的线性码，其权分布为$(A_i)$，设$(A'_k)$为$C^{\perp}$的权分布。则
$$ A'_k = \frac{1}{|C|} \sum_{i=0}^{n} A_i K_k(i) \qquad (0 \le k \le n) . $$ {#eq:macw-transform}
:::

::: proof
将$x = 1$和$y = z$代入@eq:macw-identity。右边得到$|C|^{-1} \sum_i A_i (1 + (q - 1)z)^{n-i} (1 - z)^i$。比较$z^k$的系数，并使用@eq:macw-generating。
:::

::: lean thm:macw-krawtchouk
:::

在@eq:macw-word-transform中对一个重量为$i$的码字$u$作同样的比较，得到
$$ \sum_{\operatorname{wt}(v) = k} \chi(u \cdot v) = K_k(i) $$ {#eq:macw-sphere-sum}
对$\mathbb{F}_q$的每个非平凡加法特征$\chi$。因此$K_k(i)$是所有权值为$k$（@fig:macw-krawtchouk）的码字的单位根之和。

::: figure fig:macw-krawtchouk {fig=d5-macw-krawtchouk width=1}
$K_k(i)$在整数$i = 0, \dots, 12$处的$n = 12$、$q = 2$与$k = 1, 2, 3, 4$的值，除以$K_k(0) = \binom{12}{k}$。细线表示整数之间的多项式。
:::

::: proposition prop:macw-k1 (最初的几个值)
我们有$K_0 = 1$、$K_1(X) = (q - 1)n - qX$和$K_k(0) = \binom{n}{k} (q - 1)^k$。
:::

::: proof
对于$k = 1$，定义给出$(q - 1)(n - X) - X$。对于$X = 0$，只有项$j = 0$不为0。
:::

::: lean prop:macw-k1
:::

::: proposition prop:macw-orthogonality (正交性与递推关系) {lean="none: needs the generating function of the Krawtchouk polynomials in two variables; the proof is long"}
1. 对于$0 \le k, l \le n$，
$$ \sum_{i=0}^{n} \binom{n}{i} (q - 1)^i K_k(i) K_l(i) = \begin{cases} q^n \binom{n}{k} (q - 1)^k & \text{if } k = l , \\ 0 & \text{if } k \ne l . \end{cases} $$ {#eq:macw-orthogonality}
2. 对于$1 \le k \le n - 1$和$0 \le i \le n$，
$$ (k + 1) K_{k+1}(i) = \bigl( k + (q - 1)(n - k) - qi \bigr) K_k(i) - (q - 1)(n - k + 1) K_{k-1}(i) . $$ {#eq:macw-recurrence}
:::

::: proof
1. 将左边乘以$z^k w^l$，并对$k$和$l$求和。由@eq:macw-generating及二项式定理可知结果为
$$ \bigl[ (1 + (q - 1)z)(1 + (q - 1)w) + (q - 1)(1 - z)(1 - w) \bigr]^n = \bigl[ q + q(q - 1)zw \bigr]^n . $$
只有乘积 $z^k w^k$ 出现，其系数为 $q^n \binom{n}{k} (q - 1)^k$。

2. 设$G$为@eq:macw-generating的右边。其导数满足$(1 + (q - 1)z)(1 - z) \, G' = \bigl( (q - 1)n - qi - (q - 1)nz \bigr) G$。左边$z^k$项的系数是$(k + 1)K_{k+1} + (q - 2)kK_k - (q - 1)(k - 1)K_{k-1}$，在$i$处成立。右边的系数是$((q - 1)n - qi)K_k - (q - 1)nK_{k-1}$。解出$(k + 1)K_{k+1}$。
:::

递推式中的所有数值都是整数，且每项除以$k + 1$的结果都是精确的。

::: algorithm alg:macw-krawtchouk (Krawtchouk 值表)
1. $n \ge 1$ 和 $q \ge 2$
2. 对于$i = 0, \dots, n$：设$K_0(i) = 1$，并设$K_1(i) = (q - 1)n - qi$
3. 对于$k = 1, \dots, n - 1$：由@eq:macw-recurrence计算$K_{k+1}(i)$
:::

::: algorithm alg:macw-transform (麦克威廉姆斯变换)
1. 输入：一个整数列表$(A_0, \dots, A_n)$，其中$A_0 = 1$、$A_i \ge 0$，以及$q$
2. 计算表$K_k(i)$及$b_k = \sum_i A_i K_k(i)$，其中$0 \le k \le n$
3. 将每个$b_k$除以$M = \sum_i A_i$；若商为负数或不是整数，则报告在$\mathbb{F}_q$上不存在具有这些权值的线性码。
4. 输出：商$A'_k = b_k / M$
:::

```go file=examples/D5/weights/weights.go region=transform
t := Krawtchouk(n, q)
b := make([]*big.Int, n+1)
for k := range b {
    b[k] = new(big.Int)
    for i := range a {
        b[k].Add(b[k], new(big.Int).Mul(a[i], t[k][i]))
    }
}
```

通过检验的列表不一定来自某个码。对于第3、6和7章的码，结果与对偶码的枚举一致。

## 洛伊德多项式

第3.7节使用了S. P. 洛伊德的一个多项式来排除完美码。它是$L_t = K_0 + K_1 + \dots + K_t$。将@eq:macw-generating除以$1 - z$。对$1 \le i \le n$，我们看到$L_t(i)$是$z^t$在$(1 + (q - 1)z)^{n-i} (1 - z)^{i-1}$中的系数。这是长度为$n - 1$、次数为$t$的克劳特丘克多项式在$i - 1$处的值。当$n = 23$、$t = 3$和$q = 2$时，其零点为8、12和16，正如第3.7节所述。@exr:macw-lloyd证明了线性码的洛伊德条件。

## MDS码

参数$n$、$k$和$q$决定了MDS码的全部重量。

::: theorem thm:macw-mds-weights (一个MDS码的权重) {lean="none: needs the number of codewords that vanish on each set of positions and an inversion of the binomial sums; the proof is long"}
设$C$是$\mathbb{F}_q$上的一个长度为$n$、维数为$k \ge 1$的线性MDS码，且设$d = n - k + 1$。对$d \le w \le n$，
$$ A_w = \binom{n}{w} \sum_{j=0}^{w-d} (-1)^j \binom{w}{j} \bigl( q^{w-d+1-j} - 1 \bigr) . $$ {#eq:macw-mds}
:::

::: proof
对于$s$个位置的集合$S$，令$N(S)$为在$S$之外全为0的码字个数。若$s < d$，则$N(S) = 1$。若$s \ge d$，则在$S$之外有$n - s \le k - 1$个位置。它们位于$C$的一个信息集中（@prop:cbd-mds-columns），在这些位置上码字可取任意$k$个符号，并由它们唯一确定。因此$N(S) = q^{k-(n-s)} = q^{s-d+1}$。

设$|S| = w \ge d$。由容斥原理（@thm:inclusion-exclusion），考虑$S$中取值为字母0的位置，恰在$S$上非零的码字个数为
$$ \sum_{T \subseteq S} (-1)^{w - |T|} N(T) = \sum_{T \subseteq S} (-1)^{w - |T|} \bigl( N(T) - 1 \bigr) . $$
第二种形式成立，因为当$w \ge 1$时$\sum_T (-1)^{w - |T|} = 0$。现在只计算满足$|T| = w - j \ge d$的集合。对每个$j$有$\binom{w}{j}$个这样的集合，且有$N(T) - 1 = q^{w-j-d+1} - 1$。最后共有$\binom{n}{w}$个集合$S$。
:::

对于$k = n$，公式给出$\binom{n}{w} (q - 1)^w$，即整个空间的权重。对于$k = 1$，它给出$A_n = q - 1$。

::: example ex:macw-rs (一个里德-所罗门码)
对于$\operatorname{RS}_{16}[15, 5]$我们有$d = 11$和$A_{11} = 15 \binom{15}{11} = 20475$。其他数字是$A_{12} = 34125$、$A_{13} = 204750$、$A_{14} = 389250$和$A_{15} = 399975$（@fig:macw-mds）。加上$A_0 = 1$，它们的和是$16^5 = 1048576$。
:::

::: figure fig:macw-mds {fig=d5-macw-mds width=0.9}
$\operatorname{RS}_{16}[15, 5]$的重量分布。各点表示长度为15的$16^5$个随机码字中各重量的平均个数。
:::

## 幂矩

当$r$较小时，和$\sum_i i^r A_i$只依赖于对偶码的少数几个码字。

::: proposition prop:macw-pless (幂矩) {lean="none: needs an exchange of binomial sums of both weight distributions; the proof is long"}
设$C$、$(A_i)$和$(A'_j)$如@thm:macw-krawtchouk中所定义，对$0 \le r \le n$，
$$ \sum_{i=0}^{n} \binom{i}{r} A_i = \frac{|C|}{q^r} \sum_{j=0}^{r} (-1)^j \binom{n - j}{r - j} (q - 1)^{r-j} A'_j . $$ {#eq:macw-binomial-moments}
特别是，对于$n \ge 2$，
$$ \begin{aligned} \sum_i A_i &= |C| , \qquad \sum_i i A_i = \frac{|C|}{q} \bigl( (q - 1)n - A'_1 \bigr) , \\ \sum_i i^2 A_i &= \frac{|C|}{q^2} \bigl( (q - 1)n((q - 1)n + 1) - (2(q - 1)n - q + 2) A'_1 + 2A'_2 \bigr) . \end{aligned} $$ {#eq:macw-power-moments}
:::

::: proof
将恒等式应用于$C^{\perp}$，取$|C^{\perp}| = q^n/|C|$，再令$x = 1$、$y = 1 + t$。于是$x + (q - 1)y = q + (q - 1)t$且$x - y = -t$，所以
$$ \sum_i A_i (1 + t)^i = \frac{|C|}{q^n} \sum_j A'_j \bigl( q + (q - 1)t \bigr)^{n-j} (-t)^j . $$
$t^r$的系数给出@eq:macw-binomial-moments。特殊情形则由$i^2 = 2\binom{i}{2} + i$得出。
:::

每个幂$i^r$都是$\binom{i}{0}, \dots, \binom{i}{r}$的线性组合，系数为$v! \, S(r, v)$，其中$S(r, v)$是第二类斯特林数。因此对每个$r \le n$，$\sum_i i^r A_i$是$A'_0, \dots, A'_r$的线性组合。这些公式就是**Pless幂矩**。

若所有码字的任一位置都不恒为0，则$A'_1 = 0$，码字的平均重量为$(1 - 1/q)n$。若$C^{\perp}$的最小距离至少为3，则重量的方差为$(q - 1)n/q^2$。两者都是$\mathbb{F}_q^n$中均匀随机码字的对应值。

::: check chk:macw-krawtchouk
1. 是否存在一个长度为4的二元线性码，含四个码字，重量为$0, 3, 3, 3$？使用@eq:macw-transform中的$k = 1$。
2. 当$q = 2$时，哪些$i$使$K_1(i) = 0$成立？这说明当$\operatorname{wt}(u) = n/2$时，码$\{0, u\}$及其对偶码的重量有什么特点？
3. 设$C$是$\mathbb{F}_q$上的线性MDS码，且$n = 4$、$k = 2$。计算$A_3$和$A_4$。
:::
