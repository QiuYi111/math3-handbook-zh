---
title: 哪些指数可能出现？
---

从现在起设$\ell/k$可分。若给定$e$，则指数$d(L/K)$不能随便取。先看完全分歧的情形：这时一切都能从某个多项式的系数读出。

::: proposition prop:ldif-eisenstein (由艾森斯坦多项式求指数) {lean="none: the proof is long and is left to a later pass"}
设$L/K$完全分歧且可分，次数为$n$。设$g(x) = \sum_{i = 0}^n a_ix^i$是素元$\Pi$的极小多项式，满足$a_n = 1$。则
$$ d(L/K) = \min_{1 \leq i \leq n} v_L(ia_i\Pi^{i - 1}) = \min_{1 \leq i \leq n} \bigl( n\,v_K(ia_i) + i - 1 \bigr) . $$ {#eq:ldif-eisenstein}
:::

::: proof
由@thm:lunr-eisenstein，$\mathcal{O}_L = \mathcal{O}_K[\Pi]$。所以由@prop:ldif-derivative，$d(L/K)$是$g'(\Pi) = \sum_i ia_i\Pi^{i - 1}$的赋值。数$ia_i$在$K$中，其赋值$v_L$是$n$的倍数，或为$\infty$。所以不为$0$的项，其赋值模$n$两两不同类，最小者就是和的赋值。
:::

所以，塞尔质量公式中计数的$d(L)$（见@lem:lunr-discriminant）正好是差分的指数。

::: theorem thm:ldif-exponent (指数的上下界) {lean="none: this library has only a lower bound for the exponent"}
设$L/K$为有限可分扩张，且其剩余扩张可分。

1. 若$L/K$是驯的，则$d(L/K) = e - 1$。
2. 若$L/K$是野的，则
$$ e \leq d(L/K) \leq e - 1 + v_L(e) . $$ {#eq:ldif-bounds}
:::

::: proof
设$L_0$是$L$中$K$的最大非分歧扩张（@cor:lunr-inertia-field）。由@thm:ldif-unramified得$d(L_0/K) = 0$。由塔公式得$d(L/K) = d(L/L_0)$。现在$L/L_0$完全分歧，次数为$e$；对它用@prop:ldif-eisenstein，其中$n = e$。

含$i = n$的项是$v_L(e) + e - 1$。所以这在两种情形下都是上界。当$i < n$时，系数$a_i$被$L_0$的素元整除。所以含$i$的项至少为$n + i - 1 \geq e$。

若$L/K$是驯的，则$v_L(e) = 0$，含$i = n$的项是$e - 1$，它也是最小的一项。若$L/K$是野的，则剩余特征整除$e$。所以$v_L(e) \geq e$，所有项至少为$e$。
:::

第一部分是关于指数$e - 1$的定理T2（@thm:ramk-different-exponent），但证明更短。新的是上界。对$\mathbb{Q}_p$的有限扩张$K$，这是一个只依赖$K$和$e$的有限数。对野素数，T2原本只有界$d \geq e$。

::: example ex:ldif-exponents ($\mathbb{Q}_2$和$\mathbb{Q}_3$上的小次数)
设$L/\mathbb{Q}_p$完全分歧，次数为$n$。我们逐一考察满足@eq:ldif-eisenstein的所有艾森斯坦多项式。

*$p = 2$, $n = 2$.* 项是 $2v(a_1) \geq 2$ 和 $2 + 1 = 3$。所以 $d$ 是 $2$ 或 $3$。

*$p = 2$，$n = 4$.* 各项为$4v(a_1)$，然后是$4v(a_2) + 5$（因为出现$2a_2$），再是$4v(a_3) + 2$，以及$8 + 3 = 11$。系数的赋值至少为$1$。所以各项至少为$4$、$9$和$6$，且依次相差$4$。最小值可能是$4, 6, 8, 9, 10$或$11$。数$5$和$7$不会出现。

*$p = 3$, $n = 3$.* 项为 $3v(a_1)$, $3v(a_2) + 1$ 和 $3 + 2 = 5$。所以 $d$ 是 $3$, $4$ 或 $5$。

其余$n \leq 4$的情形都是驯的，$d = n - 1$。@fig:ldif-exponents列出了所有这些情形。
:::

::: figure fig:ldif-exponents {fig=t5-ldif-exponents width=0.95}
$\mathbb{Q}_2$和$\mathbb{Q}_3$上次数为$2$、$3$和$4$的完全分歧扩张的指数$d$。实心点表示出现的指数。在野情形中，横线从$e$延伸到$e - 1 + v_L(e)$。空心点表示横线范围内未出现的数值。
:::

若$K$的特征不整除$n$，则上界可达到：多项式$x^n - \pi$只有$i = n$这一项。下界$e$恰好达到，当且仅当某个艾森斯坦多项式满足$v_K(a_1) = 1$。介于两界之间的数由 Ore [@ore1926] 确定，本章注释中给出了他的条件。

::: example ex:ldif-characteristic-p (特征$p$时无上界)
设$K = \mathbb{F}_p((t))$和$L = K(y)$满足$y^p - y = t^{-m}$，其中$m \geq 1$与$p$互素。由@exr:lrmg-artin-schreier知，$L/K$是次数为$p$的完全分歧扩张，唯一的跳跃点为$m$。因此由希尔伯特公式可得
$$ d(L/K) = (p - 1)(m + 1) . $$
这个数没有上界。定理的上界在这里不适用：在特征$p$中，有$v_L(p) = v_L(0) = \infty$。缺少上界是一个原因，说明为什么$K$有无穷多个次数为$p$的扩张，而$\mathbb{Q}_p$只有有限多个（@thm:lunr-finitely-many）。
:::

::: algorithm alg:ldif-exponent (不同理想的指数)
输入：一个素数$p$，以及$\mathbb{Z}_p$上次数为$n$的一个艾森斯坦多项式$g(x) = \sum_i a_ix^i$。输出：一个根所在的域$L$的指数$d(L/\mathbb{Q}_p)$。

1. 对满足$a_i \neq 0$的$i = 1, \dots, n$，计算$n\,v_p(ia_i) + i - 1$。
2. 返回这些数中最小的一个。
:::

```go file=examples/T5/different/different.go region=exponent
// Exponent returns the exponent of the different for the field of a root of
// the Eisenstein polynomial a[0] + a[1]x + ... + a[n]x^n over Z_p.
func Exponent(p int64, a []int64) int {
    n := len(a) - 1
    d := n*val(int64(n), p) + n - 1 // the term with i = n
    for i := 1; i < n; i++ {
        if a[i] != 0 {
            d = min(d, n*val(int64(i)*a[i], p)+i-1)
        }
    }
    return d
}
```

不需要精确的系数。只有当$n\,v_p(ia_i) + i - 1$低于@eq:ldif-bounds中的上界时，系数$a_i$才重要。因此，只需知道$a_i$模$p^r$的值，其中$r$只依赖于$n$和$p$。

::: check chk:ldif-exponent
1. 求$x^4 + 2x + 2$、$x^4 + 2x^3 + 2$和$x^4 - 2$各自的域的$d(L/\mathbb{Q}_2)$。
2. $\mathbb{Q}_3$的完全分歧扩张次数为$6$时，哪些指数可能出现？
3. 设$L/\mathbb{Q}_2$满足$e = 2$和$f = 3$。$2$的哪些次幂可以是判别式？
:::
