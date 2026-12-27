---
title: 弗罗贝尼乌斯元素
---

如果$\mathfrak{p}$不分歧，那么惯性群为$1$，分解群是剩余域的伽罗瓦群。该群有一个特殊的生成元，即幂映射。所以每个不分歧的素理想对应伽罗瓦群中的一个元素。本节将计算这个元素，并解释模$20$的规律。

## 定义

设$L/K$是伽罗瓦扩张，设$\mathfrak{P}$是$L$中位于$K$的不分歧素理想$\mathfrak{p}$之上的素理想。设$k$和$\ell$为剩余域。群$\operatorname{Gal}(\ell/k)$是循环群，由映射$x \mapsto x^{\operatorname{N}\mathfrak{p}}$生成（A5，@thm:ffld-galois-cyclic）。由@prop:ramk-decomposition中$e = 1$的情形可知，$D(\mathfrak{P}) \to \operatorname{Gal}(\ell/k)$是同构。

::: definition def:ramk-frobenius (弗罗贝尼乌斯元素)
**弗罗贝尼乌斯元素**$\operatorname{Frob}_{\mathfrak{P}}$是$D(\mathfrak{P})$中满足下式唯一的元素$\sigma$：
$$ \sigma(x) \equiv x^{\operatorname{N}\mathfrak{p}} \pmod{\mathfrak{P}} \quad \text{for all } x \in \mathcal{O}_L . $$ {#eq:ramk-frobenius}
:::

::: lean def:ramk-frobenius
:::

$G$中满足@eq:ramk-frobenius的元素$\sigma$在$D(\mathfrak{P})$中，因为$x \in \mathfrak{P}$推出$\sigma(x) \in \mathfrak{P}$。所以只需验证这个同余式。由此立即得到三个事实。

- $\operatorname{Frob}_{\mathfrak{P}}$的阶是$f$。所以$\mathfrak{p}$在$L$中完全分裂，当且仅当$\operatorname{Frob}_{\mathfrak{P}} = 1$。
- 对$\tau \in G$，$\operatorname{Frob}_{\tau\mathfrak{P}} = \tau\operatorname{Frob}_{\mathfrak{P}}\tau^{-1}$。所以$\mathfrak{p}$确定的是$G$的一个共轭类，即$\mathfrak{p}$的弗罗贝尼乌斯类，而不是一个元素。如果$G$是阿贝尔群，那么这个共轭类只有一个元素，记作$\operatorname{Frob}_{\mathfrak{p}}$。
- 如果$E$在$K$上是伽罗瓦扩张，且$K \subseteq E \subseteq L$，那么$\operatorname{Frob}_{\mathfrak{P}}$限制到$E$上就是$\mathfrak{P} \cap E$的弗罗贝尼乌斯元素。关于$x \in \mathcal{O}_E$的同余式模$\mathfrak{P} \cap E$成立。

## 再次得到戴德金定理

A5为多项式定义了$p$的弗罗贝尼乌斯类，见@thm:cgal-dedekind。按以下论证，这个类就是本节的弗罗贝尼乌斯类。那个证明按任意顺序取$\bar f$的根$\beta_i$。如果把$\beta_i$换成$\beta_{\rho(i)}$，那么$T$就变成$\rho^{-1}T$，$\pi$变成$\rho^{-1}\pi\rho$。所以$\tau_0^{-1}\pi\tau_0$不变，与顺序无关。设$a_1, \dots, a_n$是$f(x)$的根。取位于$p$之上的一个素理想$\mathfrak{P}$，并设$\beta_i$是$a_i$模$\mathfrak{P}$的类。于是那个证明中对$G$取乘积，模$\mathfrak{P}$后化为对同一集合$G$取乘积。所以那里$T = G$，我们可以取$\tau_0 = 1$。于是$p$的类就是满足$\beta_i^p = \beta_{\pi(i)}$的置换$\pi$的类，由@eq:ramk-frobenius可知，这作为根的置换等于$\operatorname{Frob}_{\mathfrak{P}}$。下面用本章的语言陈述这个定理。

::: proposition prop:ramk-cycles (循环与因式) {lean="none: the cycle type of the Frobenius on the roots needs the link between the factors of the polynomial modulo p and its splitting field, which Mathlib does not have"}
设$f(x) \in \mathbb{Z}[x]$是根互异的首一多项式，设$L$是它的分裂域，设$p$是不整除$\operatorname{disc} f$的素数。那么$p$在$L$中不分歧。对$L$中每个位于$p$之上的素理想$\mathfrak{P}$，元素$\operatorname{Frob}_{\mathfrak{P}}$把$f$的根分成若干循环。每个循环的长度就是$f$模$p$的某个不可约因式的次数。
:::

::: proof
设$a_1, \dots, a_n$是根。判别式是$i < j$的$(a_i - a_j)^2$的乘积。它不在$\mathfrak{P}$中，因为$\mathfrak{P} \cap \mathbb{Z} = p\mathbb{Z}$。所以$\ell = \mathcal{O}_L/\mathfrak{P}$中$\bar a_i$的各个类互不相同，它们就是$\bar f$的根。设$\sigma \in I(\mathfrak{P})$。于是$\sigma(a_i) \equiv a_i$模$\mathfrak{P}$成立，而$\sigma(a_i)$也是根，所以对所有$i$都有$\sigma(a_i) = a_i$。因此$\sigma = 1$，且$e = \lvert I(\mathfrak{P}) \rvert = 1$。

由@eq:ramk-frobenius可知，$\operatorname{Frob}_{\mathfrak{P}}(a_i) = a_j$当且仅当$\bar a_i^{\,p} = \bar a_j$。所以这些循环就是映射$x \mapsto x^p$在$\bar f$的根上的轨道。由A5可知，@prop:ffld-conjugates每个轨道就是某个不可约因式的全部根，其长度等于该因式的次数。
:::

如果$f(x)$不可约且有根$a$，那么$p$不整除$a$的指数。所以由@thm:ramk-kummer-dedekind可知，循环长度也就是$\mathbb{Q}(a)$中位于$p$之上的素理想的剩余次数。对三次多项式，这给出一种不需要因式分解的算法。弗罗贝尼乌斯元素在每个$f$的根处固定该根，这等价于这些根满足$\mathbb{F}_p$，它们就是$\gcd(x^p - x, f)$的根。

::: algorithm alg:ramk-frobenius (三次多项式的弗罗贝尼乌斯循环) {lean="none: the algorithm reads the cycles of the Frobenius from the factors modulo p, a link that Mathlib does not have"}
输入：$\mathbb{Z}$上的首一三次多项式$f$，以及不整除$\operatorname{disc} f$的素数$p$。输出：$p$的弗罗贝尼乌斯元素在$f$的根上的循环长度。

```go file=examples/T2/splitting/splitting.go region=frobenius
// Frobenius returns the lengths of the cycles in which a Frobenius element
// of p permutes the roots of the monic cubic f. The prime p must not divide
// the discriminant of f.
func Frobenius(f Poly, p int64) []int {
    pow, sq := Poly{1}, Poly{0, 1}
    for n := p; n > 0; n /= 2 { // pow = x^p mod f
        if n%2 == 1 {
            _, pow = pow.Mul(sq).DivMod(f, p)
        }
        _, sq = sq.Mul(sq).DivMod(f, p)
    }
    a, b := f.Mod(p), pow.Sub(Poly{0, 1}).Mod(p)
    for len(b) > 0 { // a becomes the gcd, with the roots of f in F_p
        _, r := a.DivMod(b, p)
        a, b = b, r
    }
    switch a.Deg() {
    case 3:
        return []int{1, 1, 1}
    case 1:
        return []int{1, 2}
    default:
        return []int{3}
    }
}
```
:::

$x$的幂模$f$约需$\log_2 p$次平方，所以$p$可以很大。当$f$的伽罗瓦群是$S_3$时，循环长度决定共轭类。当它是$A_3$时，循环长度不能区分阶为$3$的两个元素，这两个元素属于两个不同的共轭类。

## 单位根

在$\mathbb{Q}(\zeta_n)$中，弗罗贝尼乌斯元素有明确的公式。这个域的伽罗瓦群由自同构$\sigma_a \colon \zeta_n \mapsto \zeta_n^a$组成，其中$a$取遍$(\mathbb{Z}/n\mathbb{Z})^\times$中的类（A5，@thm:cycl-galois-group）。

::: theorem thm:ramk-cyclotomic (分圆域中的素数)
设$p$是不整除$n$的素数。那么$p$在$\mathbb{Q}(\zeta_n)$中不分歧，且$\operatorname{Frob}_p = \sigma_p$。剩余次数$f$是$p$模$n$的阶，且$p$上有$g = \varphi(n)/f$个素理想。特别地，$p$完全分裂，当且仅当$p \equiv 1 \pmod n$。
:::

::: proof
设$\zeta = \zeta_n$，$\mathfrak{P}$是一个位于$p$之上的素理想。多项式$x^n - 1$的导数是$nx^{n-1}$，且$\zeta^n = 1$。它的根是$\zeta^i$，所以$\prod_{i \neq j}(\zeta^i - \zeta^j) = \prod_i n\zeta^{i(n-1)}$等于$\pm n^n$。因此$p$不整除$\operatorname{disc}(x^n - 1)$。由@prop:ramk-cycles可知$p$不分歧，且$\zeta$的幂模$\mathfrak{P}$互不同余。元素$\operatorname{Frob}_{\mathfrak{P}}$把$\zeta$映到$\zeta$的一个幂，这个幂与$\zeta^p$同余。所以它把$\zeta$映到$\zeta^p$，它就是$\sigma_p$。$\sigma_p$的阶等于$p$在$(\mathbb{Z}/n\mathbb{Z})^\times$中的阶。其余部分由@eq:ramk-efg给出。
:::

::: lean thm:ramk-cyclotomic
:::

这又是A5中关于$\Phi_n$模$p$的定理（@thm:cycl-mod-q）。它证明了我们在@ex:ramk-zeta5中看到的现象。它不需要用到$\mathbb{Q}(\zeta_n)$的整数环。第九章将证明，对每个$n$，这个整数环都是$\mathbb{Z}[\zeta_n]$。

::: example ex:ramk-zeta23 (两个分圆域)
在$\mathbb{Q}(\zeta_7)$中，$p$的弗罗贝尼乌斯元把$\zeta_7$的指数乘以$p$（@fig:ramk-frobenius）。所以$2$中有$f = 3$和$g = 2$，$3$不分解，$13 \equiv -1$中有$f = 2$和$g = 3$，而$29 \equiv 1$完全分裂。

在$\mathbb{Q}(\zeta_{23})$中，素数$2$模$23$的阶为$11$，因为$2^{11} - 1 = 23 \cdot 89$。所以$(2) = \mathfrak{p}\mathfrak{q}$中有两个范数为$2^{11} = 2048$的素理想。这是$\mathbb{Q}(\zeta_p)$中唯一分解最早失效的域，第九章会再讨论这两个素数。
:::

::: figure fig:ramk-frobenius {fig=t2-ramk-frobenius width=0.95}
$p$在第七次单位根上的弗罗贝尼乌斯元是$\zeta \mapsto \zeta^p$，其中$p = 2, 3, 13, 29$。数$k$表示$\zeta^k$。该元素的阶等于循环的长度，即$3$、$6$、$2$和$1$，它也就是$p$在$\mathbb{Q}(\zeta_7)$中的剩余次数。
:::

现在设 $E$ 是 $\mathbb{Q}(\zeta_n)$ 的任意子域。$p$ 在 $E$ 中的 Frobenius 元素是 $\sigma_p$ 的限制。因此，*对于 $p \nmid n$，$p$ 在 $E$ 中的结构仅依赖于 $p$ 模 $n$*。素数完全分裂当且仅当它的类属于 $a$ 中使得 $\sigma_a$ 在 $E$ 上为单位的子群。对于 $E = \mathbb{Q}(\sqrt{-5})$，我们取 $n = 20$，因为 $i$ 和 $\sqrt5$ 属于 $\mathbb{Q}(\zeta_{20})$。我们有 $\sigma_a(i) = i^a$。由 A5，@prop:cycl-quadratic-subfield 和 $\sigma_a(\sqrt5) = \sqrt5$ 成立当且仅当 $a \equiv \pm 1 \pmod 5$。因此，$\sigma_a$ 恰好在 $a = 1, 3, 7, 9$ 时固定 $\sqrt{-5}$。这就是第1节所要求的同态，而 $20$ 这个数的存在是因为 $\sqrt{-5}$ 是 $20$ 次单位根的和。这一次我们没有使用互反律。

## 二次互反律

::: theorem thm:ramk-reciprocity (从弗罗贝尼乌斯元素出发的二次互反律)
设$q$为奇素数，$q^* = (-1)^{(q-1)/2}q$，且$p \neq q$为素数。若$p$为奇数，则
$$ \left(\frac{p}{q}\right) = \left(\frac{q^*}{p}\right) , \quad \text{that is,} \quad \left(\frac{p}{q}\right)\left(\frac{q}{p}\right) = (-1)^{\frac{p-1}{2}\cdot\frac{q-1}{2}} . $$ {#eq:ramk-reciprocity}
另外，$2$是模$q$的平方当且仅当$q \equiv \pm 1 \pmod 8$。
:::

::: proof
设 $\zeta = \zeta_q$。由A5，@prop:cycl-quadratic-subfield可知和 $s = \sum_{a=1}^{q-1}\left(\frac aq\right)\zeta^a$ 满足 $s^2 = q^*$。因此 $E = \mathbb{Q}(\sqrt{q^*})$ 是 $\mathbb{Q}(\zeta)$ 的子域。我们从两个角度考察 $\sigma_p$ 在 $E$ 上的限制。

首先，$\sigma_p(s) = \sum_a \left(\frac aq\right)\zeta^{pa}$。由$b = pa$可知$\left(\frac aq\right) = \left(\frac pq\right)\left(\frac bq\right)$，因此$\sigma_p(s) = \left(\frac pq\right)s$。所以$\sigma_p$是$E$上的恒等映射，当且仅当$p$是模$q$的平方数。

其次，$\sigma_p$是$p$在$\mathbb{Q}(\zeta)$中的弗罗贝尼乌斯元，因此其限制是$p$在$E$中的弗罗贝尼乌斯元。它恰好是单位元当且仅当$p$在$E$中完全分解。我们有$q^* \equiv 1 \pmod 4$，所以$p$不能整除$d_E = q^*$，且@prop:ramk-quadratic成立。一个奇素数$p$完全分解当且仅当$\left(\frac{q^*}{p}\right) = 1$。素数$2$完全分解当且仅当$q^* \equiv 1 \pmod 8$，即当且仅当$q \equiv \pm 1 \pmod 8$。

两个答案一致。对于奇数$p$，这是第一个方程。第二个结果由$\left(\frac{-1}{p}\right) = (-1)^{(p-1)/2}$(T1, @thm:qres-supplements)得到。
:::

::: lean thm:ramk-reciprocity
:::

T1在@thm:rcp-reciprocity中给出了这个互反律的两种证明，其中@sec:rcp-gauss-proof用的是高斯和。它指出，取$q$次幂以两种方式作用在单位根域上。现在这一点已有了精确的表述。一种方式是$\sigma_p$在$\zeta$上的作用，另一种是$p$在二次域中的分裂。"模$p$的$q^*$是平方剩余吗？"这个问题问的是无穷多个素数$p$，而答案在$p$中具有周期性，因为$E$包含在一个分圆域中。

::: check chk:ramk-frobenius
1. 求$f$和$g$在$p = 2$中于$\mathbb{Q}(\zeta_{15})$中的值，以及在$p = 7$中于$\mathbb{Q}(\zeta_{20})$中的值。
2. 在作为$\mathbb{Q}(\zeta_8)$的子域的$\mathbb{Q}(\sqrt2)$中，哪些素数完全分裂？
3. 设$L$是$x^3 - 2$的分裂域。它里面$5$、$7$和$31$的弗罗贝尼乌斯元的阶各是多少？每个弗罗贝尼乌斯类各有多少个元素？
:::
