---
title: 柯西序列
---

要从定义证明$a_n \to L$，需要知道数$L$。但通常并不知道它。级数$\sum 1/k^2$的部分和收敛，可是它的极限$\pi^2/6$是在人们知道它收敛一个世纪后才被求出的。柯西的想法是让各项互相比较，而不是与极限比较：收敛序列中各项会彼此接近。

::: definition def:cauchy-sequence (柯西序列)
一个数列$(a_n)$是**柯西数列**，如果对任意$\varepsilon > 0$，都存在$N$，使得
$$ \lvert a_m - a_n \rvert < \varepsilon \quad \text{for all } m, n \ge N . $$
:::

用文字说：从某个下标起，任意两项的差都小于$\varepsilon$。这个定义不提极限，只谈各项，所以可以直接用你已有的序列来检验。@fig:cpl-cauchy-tail展示了交错调和级数的部分和$s_n = 1 - \tfrac12 + \tfrac13 - \dots \pm \tfrac1n$如何满足这个条件。

::: figure fig:cpl-cauchy-tail {fig=n1-cauchy-tail width=1}
$s_n$的$1 - \tfrac12 + \tfrac13 - \tfrac14 + \dots$的$n = 1, \dots, 30$部分和。以$\varepsilon = 1/10$和$N = 10$为依据，从$s_{10} \approx 0.6456$项以后的所有项都位于$s_{10}$与$s_{11} \approx 0.7365$之间，形成一个高度为$1/11 < \varepsilon$的带状区域。因此，尾部任意两项之差小于$\varepsilon$，图中无需标注极限来体现这一点。
:::

图中的和在$\tfrac1{11}, \tfrac1{12}, \tfrac1{13}, \dots$这些步长上上下移动，每一步都部分返回到前一步的水平。这使得尾部不会在带内$s_{10}$之外继续延伸。第4章证明这对所有项递减的交错级数都成立。

## 柯西序列与收敛序列

::: proposition prop:cpl-convergent-cauchy (收敛序列是柯西序列。)
每一个收敛序列都是柯西序列。
:::

::: proof
设$a_n \to L$，$\varepsilon > 0$。取$N$，对所有$n \ge N$都有$\lvert a_n - L \rvert < \varepsilon/2$。对$m, n \ge N$，由三角不等式（@thm:reals-triangle）得
$$ \lvert a_m - a_n \rvert \le \lvert a_m - L \rvert + \lvert L - a_n \rvert < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon . $$
:::

::: lean prop:cpl-convergent-cauchy
:::

::: proposition prop:cpl-cauchy-bounded (柯西序列是有界的。)
每一个柯西序列都是有界的。
:::

::: proof
在定义中取$\varepsilon = 1$。存在$N$，对所有$n \ge N$都有$\lvert a_n - a_N \rvert < 1$，所以对这些$n$有$\lvert a_n \rvert < \lvert a_N \rvert + 1$。于是对所有$n$有$\lvert a_n \rvert \le \max\{ \lvert a_1 \rvert, \dots, \lvert a_{N-1} \rvert, \lvert a_N \rvert + 1 \}$。
:::

@prop:cpl-convergent-cauchy的逆命题是本节的主要结果。它需要完备性。

::: theorem thm:cauchy-criterion (柯西准则)
实数列收敛当且仅当它是柯西数列。
:::

::: proof
一个方向是@prop:cpl-convergent-cauchy。另一个方向：设$(a_n)$是柯西数列。由@prop:cpl-cauchy-bounded它有界，再由@thm:bolzano-weierstrass存在子列$a_{n_k} \to x$，对某个$x$成立。下面证明整个数列趋于$x$。

设$\varepsilon > 0$。取$N$，对所有$m, n \ge N$都有$\lvert a_m - a_n \rvert < \varepsilon/2$；再取$K$，对所有$k \ge K$都有$\lvert a_{n_k} - x \rvert < \varepsilon/2$。取一个$k \ge \max\{K, N\}$，由@eq:cpl-nk-ge-k得$n_k \ge k \ge N$。对每个$n \ge N$，
$$ \lvert a_n - x \rvert \le \lvert a_n - a_{n_k} \rvert + \lvert a_{n_k} - x \rvert < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon . $$
:::

证明显示了一个反复出现的模式：一个具有收敛子列的柯西序列也收敛，且收敛到同一个极限。序列的项接近于子列的项，而这些项又接近于$x$。

## 使用判据

::: example ex:cpl-squares-cauchy (1/k² 的和构成柯西数列)
设$s_n = \sum_{k=1}^{n} 1/k^2$。对$k \ge 2$，有$1/k^2 < 1/(k(k-1)) = 1/(k-1) - 1/k$。于是对$m > n$，和式可望远镜求和：
$$ 0 < s_m - s_n = \sum_{k=n+1}^{m} \frac{1}{k^2} < \sum_{k=n+1}^{m} \Bigl( \frac{1}{k-1} - \frac{1}{k} \Bigr) = \frac{1}{n} - \frac{1}{m} < \frac{1}{n} . $$
给定$\varepsilon > 0$，取$N > 1/\varepsilon$。则对$m > n \ge N$有$\lvert s_m - s_n \rvert < 1/N < \varepsilon$。所以$(s_n)$是柯西数列，由@thm:cauchy-criterion收敛。证明在不知道极限值的情况下，给出$s_n$的误差不超过$1/n$的估计。
:::

::: example ex:cpl-harmonic-not-cauchy (调和级数的部分和不是柯西数列)
设 $h_n = 1 + \tfrac12 + \dots + \tfrac1n$。和 $h_{2n} - h_n$ 共有 $n$ 项，每一项至少为 $1/(2n)$，所以
$$ h_{2n} - h_n = \frac{1}{n+1} + \frac{1}{n+2} + \dots + \frac{1}{2n} \ge n \cdot \frac{1}{2n} = \frac12 . $$
对于$\varepsilon = \tfrac12$没有$N$成立，因为$m = 2N$和$n = N$得出$\lvert h_m - h_n \rvert \ge \tfrac12$。所以$(h_n)$不是柯西序列，它发散。它是递增的，因此趋向于$\infty$，依据@cor:cpl-monotone-infinity。
:::

::: pitfall pit:cpl-steps-to-zero (小步子不够。)
定义比较所有$m, n \ge N$中的成对项，不只是相邻项。在@ex:cpl-harmonic-not-cauchy中，步长$h_{n+1} - h_n = 1/(n+1)$趋于0，但数列发散。对$a_n = \sqrt{n}$也一样，其中$a_{n+1} - a_n = 1/(\sqrt{n+1} + \sqrt{n}) \to 0$。
:::

只要步长缩小得足够快，小步长就足够。下面的判别法涵盖许多由递推给出的数列。

::: proposition prop:cpl-geometric-steps (等比步长给出柯西数列)
若$C \ge 0$和$0 \le r < 1$，且$\lvert a_{n+1} - a_n \rvert \le C r^n$对所有$n$成立，则$(a_n)$是柯西序列。其极限$L$具有$\lvert a_n - L \rvert \le C r^n / (1 - r)$。
:::

::: proof
对于$m > n$，由三角不等式和等比数列求和公式得
$$ \lvert a_m - a_n \rvert \le \sum_{k=n}^{m-1} \lvert a_{k+1} - a_k \rvert \le C (r^n + r^{n+1} + \dots + r^{m-1}) < \frac{C r^n}{1 - r} . $$
由于$r^n \to 0$（@prop:geometric-sequence-limit），当$N$取得适当时，对一切$n \ge N$右边都小于$\varepsilon$。令$m \to \infty$代入$\lvert a_m - a_n \rvert \le C r^n / (1 - r)$，得到$L$的界，其中@prop:limit-preserves-le。
:::

## 该准则在有理数范围内不成立。

柯西数列的定义只在$\mathbb{Q}$中使用差和绝对值，因此在该集合中也有意义。海伦数列$2, \tfrac32, \tfrac{17}{12}, \tfrac{577}{408}, \dots$是@sec:cpl-monotone给出的有理数列。它在$\mathbb{R}$中收敛，所以由@prop:cpl-convergent-cauchy它是柯西数列。但它的极限$\sqrt{2}$不是有理数，因此在$\mathbb{Q}$中，它是柯西数列却不收敛。柯西判别法是完备性的又一种表述。@exr:cpl-cauchy-implies-complete表明，结合阿基米德性质，它能推出完备性公理。

第1章在@sec:constructions-of-r中已见过这一想法：Cantor 和 Méray 用有理数的柯西数列构造出$\mathbb{R}$，在那里，完备性变成“每个柯西数列都有极限”这一定理。同样的想法用于完备化其他带距离的空间，后面各卷还会用到。

::: check chk:cpl-cauchy
1. 写出“$(a_n)$不是柯西数列”的含义。
2. 对于$a_n = 1/n$，找出一个$N$，使得对所有$m, n \ge N$都有$\lvert a_m - a_n \rvert < 0.01$。
3. 设$a_1 = 0$，$a_{n+1} = a_n + (-1)^n / 3^n$。用@prop:cpl-geometric-steps证明$(a_n)$收敛，并估计$\lvert a_5 - L \rvert$。
:::
