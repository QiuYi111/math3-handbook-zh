---
title: 幂零根基与根式理想
---

取 $A = \mathbb{Z}/12$。根据对应定理（A4，@thm:rquo-correspondence），$A$的素理想是$\mathbb{Z}$中包含$12$的素理想的像，即为$(2)$和$(3)$。因此，$\operatorname{Spec}\mathbb{Z}/12$有两个点。$a \in A$在$(2)$处的值是$a \bmod 2$，在$(3)$处的值是$a \bmod 3$。两个值都是$0$的元素是$6$的倍数，即为$0$和$6$。这些也是$A$的幂零元素（A4，@def:rng-nilpotent）：由于$6^2 = 36 = 0$在$A$中，若$a^n = 0$，则$12$整除$a^n$，所以$2$和$3$整除$a$。@fig:prsp-z12按两个值列出十二个元素。

::: figure fig:prsp-z12 {fig=a7-prsp-z12 width=0.85}
把$\mathbb{Z}/12$的十二个元素放在$\operatorname{Spec}\mathbb{Z}/12$的两个点处：横轴为$a \bmod 2$，纵轴为$a \bmod 3$。每个位置放两个元素，二者相差$6$。元素$(0, 0)$所在的位置放着$0$和幂零元$6$。
:::

所以这些值并不能确定该元素：$a$和$a + 6$在两个点上的值相同。

::: definition def:prsp-nilradical (幂零根)
环 $A$ 的**幂零根**是由 $A$ 的幂零元组成的集合 $\operatorname{nil}(A)$。
:::

::: lean def:prsp-nilradical
:::

幂零根是一个理想。如果 $f^m = 0$ 和 $g^n = 0$，那么 $(f + g)^{m + n - 1}$ 中每一项 $\binom{m + n - 1}{i} f^i g^{m + n - 1 - i}$ 都满足 $i \ge m$ 或 $m + n - 1 - i \ge n$，因此它等于 $0$。且 $(af)^m = a^m f^m = 0$ 对每一个 $a \in A$ 成立。商环 $A/\operatorname{nil}(A)$ 没有非零的幂零元：如果 $f^n \in \operatorname{nil}(A)$，则 $f^{nm} = 0$ 对某个 $m$ 成立，所以 $f \in \operatorname{nil}(A)$。

::: theorem thm:prsp-nilradical (幂零根是所有素理想的交集)
对每个环 $A$，
$$ \operatorname{nil}(A) = \bigcap_{\mathfrak{p} \in \operatorname{Spec} A} \mathfrak{p} . $$ {#eq:prsp-nilradical}
所以$f \in A$在$\operatorname{Spec} A$的每一点上消失，当且仅当$f$是幂零的。
:::

::: proof
设$f$是幂零元，满足$f^n = 0$，并设$\mathfrak{p}$是素理想。则$f^n \in \mathfrak{p}$，且由于$\mathfrak{p}$是素理想，对$n$作归纳可得$f \in \mathfrak{p}$。

现在设$f$不是幂零元。我们找一个不包含$f$的素理想。设$S = \{1, f, f^2, \dots\}$，它不包含$0$。设$\Sigma$为$A$中满足$I \cap S = \emptyset$的理想$I$的集合，按包含关系排序。它包含$(0)$。$\Sigma$中任意非空链的并是理想，且不与$S$相交，因此是$\Sigma$中的上界。由佐恩引理（A2，@thm:fld-zorn），$\Sigma$有极大元$\mathfrak{p}$。

我们证明$\mathfrak{p}$是素理想。它不等于$A$，因为$1 \in S$。设$a, b \notin \mathfrak{p}$。理想$\mathfrak{p} + (a)$和$\mathfrak{p} + (b)$都真包含$\mathfrak{p}$，所以不在$\Sigma$中，且与$S$相交。因此对某些$x, y \in \mathfrak{p}$和$r, s \in A$，有$f^m = x + ra$和$f^n = y + sb$。于是
$$ f^{m + n} = xy + xsb + ray + rs\,ab \in \mathfrak{p} + (ab) . $$
若$ab \in \mathfrak{p}$，则$f^{m + n}$属于$\mathfrak{p}$，与$\mathfrak{p} \cap S = \emptyset$矛盾。所以$ab \notin \mathfrak{p}$，且$\mathfrak{p}$是素理想。它不包含$f$。
:::

::: lean thm:prsp-nilradical
:::

零环中，@eq:prsp-nilradical两边都是整个环，因为$A$中一族理想的空交是$A$。证明仿照极大理想存在性的证明（A4，@prop:rquo-maximal-exists），只是用集合$S$代替元素$1$。

::: definition def:prsp-radical (理想的根)
设 $I$ 是 $A$ 的理想。理想 $I$ 的**根**是
$$ \operatorname{rad}(I) = \{ f \in A : f^n \in I \text{ for some } n \ge 1 \} . $$
:::

::: lean def:prsp-radical
:::

所以 $\operatorname{nil}(A) = \operatorname{rad}(0)$。设 $\pi : A \to A/I$为商映射。则 $f \in \operatorname{rad}(I)$当且仅当 $\pi(f)$是幂零元，因此 $\operatorname{rad}(I) = \pi^{-1}(\operatorname{nil}(A/I))$。这表明 $\operatorname{rad}(I)$是一个包含 $I$的理想。A4 用 $\sqrt{I}$表示同一个理想。

::: corollary cor:prsp-radical-primes (根是上方所有素理想的交集)
设$I$是$A$的理想。则$\operatorname{rad}(I)$是$A$中包含$I$的所有素理想的交。
:::

::: proof
由对应定理，$\mathfrak{p} \mapsto \pi(\mathfrak{p})$是从包含$I$的理想到$A/I$的理想的集合的一个双射。由于$(A/I)/\pi(\mathfrak{p}) \cong A/\mathfrak{p}$，它把包含$I$的素理想与$A/I$的素理想对应起来（A4，@thm:rquo-prime-maximal）。现在$f \in \operatorname{rad}(I)$当且仅当$\pi(f)$是幂零元。由@thm:prsp-nilradical，这等价于对每个满足$\mathfrak{p} \supseteq I$的素理想，都有$\pi(f) \in \pi(\mathfrak{p})$。由于$\mathfrak{p} \supseteq I = \ker\pi$，这就是说$f \in \mathfrak{p}$。
:::

::: lean cor:prsp-radical-primes
:::

::: definition def:prsp-reduced (约化环和根理想)
一个环 $A$ 是一个 **约化环**，如果 $\operatorname{nil}(A) = 0$。理想 $I$ 为环 $A$ 的一个 **根理想**，如果 $\operatorname{rad}(I) = I$。
:::

::: lean def:prsp-reduced
:::

理想$I$是根理想当且仅当$A/I$是约化环。每个素理想都是根理想，根理想的交集也是根理想，因为$f^n \in \bigcap I_j$对每个$j$都有$f \in I_j$。由@cor:prsp-radical-primes，根理想恰好是素理想的交集。整环是约化的，整环的乘积也是约化的。对每个环$A$，商环$A/\operatorname{nil}(A)$是约化的。

::: example ex:prsp-radical-zn ($\mathbb{Z}$与$k[x]$中的根)
设 $n = p_1^{e_1} \cdots p_r^{e_r}$，其中 $p_i$ 是互异素数，且所有 $e_i \ge 1$。包含 $(n)$ 的 $\mathbb{Z}$ 的素理想是 $(p_1), \dots, (p_r)$，因此 $\operatorname{rad}(n) = (p_1) \cap \dots \cap (p_r) = (p_1 \cdots p_r)$。所以 $\mathbb{Z}/n$ 的幂零根是由 $p_1 \cdots p_r$ 生成的理想，且 $\mathbb{Z}/n$ 是约化的当且仅当 $n$ 是无平方因子的。对于 $n = 12$，这给出 $(6)$；对于 $n = 72 = 2^3 \cdot 3^2$，这也给出 $(6)$。在 $k[x]$ 中，$(f)$ 的根由 $f$ 的互异首一不可约因子的乘积生成。因此 $\operatorname{rad}(x^3 - x^2) = (x^2 - x)$。
:::

::: example ex:prsp-embedded (一条含嵌入点的直线)
将$I = (x^2, xy)$代入$k[x, y]$，得到@sec:a7-rings的一个环。包含$x^2$的素理想也包含$x$。因此，包含$I$的素理想就是包含$x$且包含$\operatorname{rad}(I) = (x)$的素理想，因为$(x)$是素数。在$A = k[x, y]/I$中，零维理想是类$\bar{x}$的理想。它不是$0$，因为$x \notin I$，而是$\bar{x}^2 = 0$。第四章解释了在直线$(x)$之外，原点处$I$如何涉及嵌入素理想。
:::

## 计算$\mathbb{Z}/n$的谱

@ex:prsp-radical-zn变为一个程序。$n$的因式分解给出了全部内容。

::: algorithm alg:prsp-primes-zn (素理想与$\mathbb{Z}/n$的幂零根)
输入一个整数 $n \ge 2$。输出 $\mathbb{Z}/n$的素理想、$\operatorname{nil}(\mathbb{Z}/n)$的一个生成元，以及$\mathbb{Z}/n$是否是约化的。

1. 用试除法找出$n$的互异素因子$p_1, \dots, p_r$，试除到$\sqrt{n}$为止。
2. 返回$\mathbb{Z}/n$的理想$(p_1), \dots, (p_r)$。
3. 返回 $p_1 \cdots p_r \bmod n$ 作为幂零根的生成元。
4. 返回$\mathbb{Z}/n$是约化的当且仅当$p_1 \cdots p_r = n$。
:::

对于$n = 360 = 2^3 \cdot 3^2 \cdot 5$，程序返回素数$(2), (3), (5)$和生成元$30$。对于$n = 30$，它返回$0$，因为$30$是无平方因子的。试除法需要约$\sqrt{n}$步。

```go file=examples/A7/spec/spec.go region=primes-zn
ps := rings.PrimeFactors(n) // the primes (p) of Z that contain n
r := 1
for _, p := range ps {
    r *= p // r is the product of the distinct primes, so (r) is the intersection of the (p)
}
return ZnSpectrum{Primes: ps, Nil: r % n, Reduced: r == n}
```


::: pitfall
两个根理想之和不必是根理想。在$k[x, y]$中，理想$(y)$和$(y - x^2)$是素理想，分别对应直线与抛物线。它们的和是$(y, x^2)$，它包含$x^2$但不包含$x$，令$y = 0$即可看出。这个和反映了抛物线在原点与直线相切。它的根是$(x, y)$。
:::

::: check chk:prsp-radical
1. 求$\mathbb{Z}/100$的幂零根，并给出其中的一个非零幂零元。
2. $(x^2 + 1)$是$\mathbb{R}[x]$的一个根理想吗？$(x^2 - 2x + 1)$呢？
3. 为什么幂零元素在$\operatorname{Spec} A$的每一点都消失？请用一句话回答。
:::
