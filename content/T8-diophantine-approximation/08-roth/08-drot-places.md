---
title: 几处
---

罗特定理的证明只用到一处，即实绝对值。如果分母是$2$的幂，那么$2$进绝对值会提供额外信息，同样的证明能给出更小的指数。

## 里杜特定理

::: theorem thm:drot-ridout (里杜特) {lean="none: rests on Roth's method, which is not in Mathlib"}
设$\alpha \neq 0$是实代数数，是有理数或无理数均可。设$S$和$T$是不相交的有限素数集，设$0 \leq \mu, \nu \leq 1$，并设$c > 0$和$\varepsilon > 0$。考虑整数对$(p, q)$，其中$q \geq 1$，且$p/q \neq \alpha$形如$p = p^*p'$和$q = q^*q'$。这里$p'$和$q'$是正整数，$p'$的素因子属于$S$，$q'$的素因子属于$T$。设$0 < \lvert p^*\rvert \leq c\lvert p\rvert^\mu$和$0 < q^* \leq cq^\nu$。这些整数对中只有有限多对满足
$$ \Bigl\lvert\alpha - \frac pq\Bigr\rvert < \frac1{q^{\mu + \nu + \varepsilon}} . $$
:::

这就是**里杜特定理**[@ridout1957]。取$S = T = \emptyset$和$\mu = \nu = 1$时，它包含罗特定理。取$\mu = 1$和$\nu = 0$时，它说：如果$q$的所有素因子都属于$T$，那么指数$2 + \varepsilon$降到$1 + \varepsilon$。小于$1$也不可能，因为对于最接近的$p$，有$\lvert\alpha - p/q\rvert \leq 1/(2q)$。我们不证明这个定理。证明与第8.7节相同，只是要用$\lvert P(r)\rvert_\ell$（对于@prop:drot-index-at-fractions中的$\ell \in S \cup T$）以及乘积公式，来代替“非零整数至少为$1$”这一事实。

## 两个推论

::: corollary cor:drot-lacunary (指数增长很快的求和) {lean="none: rests on Ridout's theorem"}
设$c > 1$为实数。则$\sum_{k\geq1}2^{-\lfloor c^k\rfloor}$是超越数。
:::

::: proof
设$\alpha$为和，$n_k = \lfloor c^k\rfloor$。则$n_{k+1}/n_k \to c$，且$n_{k+1} - n_k \to \infty$。固定$\varepsilon$满足$0 < \varepsilon < c - 1$，并选取$K_0$，使得$n_{k+1} > n_k$对$k \geq K_0$和$n_{K+1} - 1 > (1 + \varepsilon)n_K$成立，且对$K \geq K_0$成立。对于$K \geq K_0$，令$q = 2^{n_K}$和$p = q\sum_{k\leq K}2^{-n_k}$，为整数。则
$$ 0 < \alpha - \frac pq = \sum_{k>K}2^{-n_k} < 2\cdot2^{-n_{K+1}} < 2^{-(1+\varepsilon)n_K} = q^{-1-\varepsilon} . $$
所以$p/q \neq \alpha$，并且对$K \geq K_0$的对$(p, q)$互不相同。取$S = \emptyset$、$T = \{2\}$、$\mu = 1$、$\nu = 0$，取常数$1$，并取$p^* = p$、$p' = 1$、$q^* = 1$、$q' = q$。如果$\alpha$是代数数，这些无穷多对就会与@thm:drot-ridout矛盾。
:::

罗特定理只对$c > 2$给出这一结论，因为误差约为$q^{-c}$（@exr:drot-ten-power）。下一个结果是马勒的[@mahler1957]（@fig:drot-powers）。

::: corollary cor:drot-mahler (3/2 的幂) {lean="none: rests on Ridout's theorem"}
设$\lVert x\rVert$为$x$到最近整数的距离。对每个$\varepsilon > 0$，当$n$充分大时，都有$\lVert(3/2)^n\rVert > e^{-\varepsilon n}$。
:::

::: proof
设$n \geq 1$，并设$k \geq 1$为最接近$(3/2)^n$的整数。令$p = 2^nk$和$q = 3^n$。则
$$ \Bigl\lvert1 - \frac pq\Bigr\rvert = \frac{2^n}{3^n}\Bigl\lvert\Bigl(\frac32\Bigr)^n - k\Bigr\rvert = \Bigl(\frac23\Bigr)^n\Bigl\lVert\Bigl(\frac32\Bigr)^n\Bigr\rVert , $$
且$p \neq q$，因为$p$是偶数而$q$是奇数。取$\alpha = 1$、$S = \{2\}$、$T = \{3\}$、$p' = 2^n$、$p^* = k$、$q' = q$、$q^* = 1$、$\nu = 0$和$\mu = \log(3/2)/\log3$，使得$q^\mu = (3/2)^n$。那么$k \leq (3/2)^n + \frac12 \leq 2q^\mu$，而由$p \geq 2^n((3/2)^n - \frac12) \geq q/2$得$q^\mu \leq 2p^\mu$。所以$0 < p^* \leq 4p^\mu$。设$\varepsilon' = \varepsilon/\log3$。如果$\lVert(3/2)^n\rVert \leq e^{-\varepsilon n} = 3^{-\varepsilon'n}$，那么$\lvert1 - p/q\rvert \leq (2/3)^n3^{-\varepsilon'n} = q^{-\mu-\varepsilon'}$，而@thm:drot-ridout中取$c = 4$和$\varepsilon'/2$代替$\varepsilon$，只允许有限多个这样的$n$。
:::

::: figure fig:drot-powers {fig=t8-drot-powers width=0.9}
在对数尺度下，$\lVert(3/2)^n\rVert$随$1 \leq n \leq 200$变化的曲线，并画出曲线$(3/4)^n$和$2^{-n}$。最小值是$0.0045$，在$n = 163$处取到。这些点只有在$n = 1, 2, 3, 4, 7$时才低于$(3/4)^n$。
:::

这个推论不是有效的：它没有说明从哪个$n$起这个界成立。

::: remark rem:drot-waring (华林问题)
设$g(k)$为@sec:sqs-three-waring的个数：即使得每个正整数都是$s$个$k$次幂之和的最小$s$。设$N = 2^k\lfloor(3/2)^k\rfloor - 1$。因为$N < 3^k$，只可能用到$1$和$2^k$，所以$g(k) \geq 2^k + \lfloor(3/2)^k\rfloor - 2$。已知当$(3/2)^k$的小数部分不超过$1 - (3/4)^k$时，等号成立[@hardy2008，第21章]。由@cor:drot-mahler取$\varepsilon < \log\frac43$，这个条件对所有充分大的$k$成立。计算也验证了$2 \leq k \leq 200$的情形。
:::

## 朗定理

设$K$是数域。对$K$的每个位$v$，设$\lvert\cdot\rvert_v$是延拓$\mathbb{Q}$上通常绝对值的绝对值，再取$[K_v : \mathbb{Q}_v]/[K : \mathbb{Q}]$次幂。那么对所有$x \in K^\times$，所有$\lvert x\rvert_v$的乘积都等于$1$。绝对高度为$H(x) = \prod_v\max(1, \lvert x\rvert_v)$。

::: theorem thm:drot-lang (朗) {lean="none: rests on Roth's method, which is not in Mathlib"}
设$S$是$K$的有限位集，并且对每个$v \in S$，设$\alpha_v \in K_v$在$K$上是代数的。对每个$\varepsilon > 0$，只有有限多个$x \in K$满足
$$ \prod_{v\in S}\min\bigl(1, \lvert x - \alpha_v\rvert_v\bigr) < H(x)^{-2-\varepsilon} . $$
:::

我们也不证明这个定理@lang1960；@bombierigubler2006，第6章。对于$K = \mathbb{Q}$、$S = \{\infty\}$和$x = p/q$以最简分数表示，且满足$q \geq \lvert p\rvert$时，有$H(x) = q$，此时该定理就是罗特定理。证明中有三行需要改动。在$K$上使用了西格尔引理（@cor:dgsc-siegel-number-field）。乘积公式取代了"非零整数至少为$1$"这一事实。在每个位处应用高斯引理，并结合多项式的高度。

::: check chk:drot-places
1. 哪些$\mu$、$\nu$、$S$和$T$能从@thm:drot-ridout推出罗特定理，哪些能给出分母$10^n$的指数$1 + \varepsilon$？
2. 在@fig:drot-powers的最低点处检验@cor:drot-mahler对$\varepsilon = \frac1{10}$在$n = 163$时不成立。
3. 对于哪些$c$，罗特定理能在不使用里杜特定理的情况下证明@cor:drot-lacunary？
:::
