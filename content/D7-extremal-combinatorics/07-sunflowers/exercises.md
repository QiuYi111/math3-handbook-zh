---
title: 练习
---

::: exercise exr:sunf-eight-triples {level=1}
考虑$[7]$中形如$124$、$135$、$236$、$147$、$257$、$346$、$156$、$237$的三元组族，其中恰好有两个“三花瓣向日葵”。找出它们，并给出它们的内核。（哪些点出现在最多的成员中？）
:::

::: exercise exr:sunf-two-petals {level=1}
设 $r = 2$。

1. @eq:sunf-erdos-rado和块族对$f_2(w)$有何说法？与真实值比较。
2. 一个不包含两个花瓣的太阳花的 $[n]$ 的子集族最多可以有多少个成员？
3. 设$0 \le k < w$且$n \ge 2w - k$。在$[n]$中，所有$w$-集构成的族包含多少朵有两个花瓣、内核含$k$个点的向日葵？
:::

::: exercise exr:sunf-four-values {level=1}
设$A$是家族$\emptyset$、$\{1\}$、$\{1, 2\}$、$\{1, 2, 3\}$中的一个随机成员，每个成员的概率为$\frac 14$。依照规则1计算$H(A)$。然后计算$H(A_1)$、$H(A_2 \mid A_1)$和$H(A_3 \mid A_1, A_2)$，并验证链式法则。$H(A_2)$和$H(A_2 \mid A_1)$中哪一个数值更大？
:::

::: exercise exr:sunf-one-or-two {level=1}
设$n \ge 2$，并设$\mathcal{F}$为$[n]$中所有包含 1 或 2（或两者）的子集构成的族。证明$\mathcal{F}$是并封闭的，数出它的成员个数，并求出所有频次。
:::

::: exercise exr:sunf-pairs-four {level=2}
证明 $f_4(2) = 10$。

1. 找出两个不同的族，每个族由 10 个对构成且不含四花瓣向日葵。（第一个用 7 个顶点的图，第二个用含一个三角形连通分量的图。）
2. 设$G$是最大度数至多为 3、且至多有 3 条两两不相交的边的图。利用 Tutte-Berge 公式（@thm:gmat-tutte-berge）证明$G$至多有 10 条边。（考察图$G - S$的连通分量，找出最优集合$S$。含 3、5 或 7 个顶点的连通分量最多能有多少条边？）
:::

::: exercise exr:sunf-disjoint-spread {level=2}
设 $w \ge 1$ 和 $r \ge 2$。

1. 设$\mathcal{F}$是由$m$个两两不相交的$w$-集构成的族。求使得它是$\tau$-分散的最小$\tau$。
2. 设$\kappa > (r-1)w$，并设$\mathcal{H}$是一个$\frac 1\kappa$-分散的$w$-均匀族。证明$\mathcal{H}$有$r$个两两不相交的成员。
3. 由@lem:sunf-spread-link得出$f_r(w) \le ((r-1)w)^w$。将此与@eq:sunf-erdos-rado比较。
:::

::: exercise exr:sunf-threshold-two {level=2 compute=true}
比较引理@sec:sunf-history中对$r = 2$的两个界。

1. 用手算证明：利用$(w!)^{1/w} > \frac we$，@thm:sunf-log-bound中的界对所有满足$1914 \le w \le 2047$的$w$，以及所有$w \ge 2088$，都更小。
2. 用程序找出更优的界发生变化的所有$w$。
3. $f_2(w)$的真实值是多少？这对两个上界的比较说明了什么？
:::

::: exercise exr:sunf-lower-twelve {level=2}
1. 比较由两点的块、6 个对和 20 个三元组得到的$f_3(12)$的下界。将它们与上界@eq:sunf-erdos-rado比较。
2. 证明对所有$w \ge 1$，都有$f_3(w) \ge 0.73 \cdot 20^{w/3}$。
3. 当$w$为偶数时，利用$f_4(2) = 10$改进$f_4(w)$的下界$3^w$。
:::

::: exercise exr:sunf-small-member {level=2}
设$\mathcal{F}$是一个有限的并封闭族。

1. 设 $\{a\} \in \mathcal{F}$。证明 $a$ 的频率至少为 $\frac 12$。
2. 设$\{a, b\} \in \mathcal{F}$且$a \ne b$。证明$a$或$b$的频次至少为$\frac 12$。（按其与$\{a, b\}$的交集给成员排序。）
:::

::: exercise exr:sunf-union-entropy {level=2}
设$0 < p < 1$，并以$p$的概率独立地包含每个点，随机选取$[n]$的独立随机子集$A$和$B$。计算$H(A)$和$H(A \cup B)$，并证明$H(A \cup B) > H(A)$当且仅当$p < \psi$。
:::

::: exercise exr:sunf-small-n {level=2}
设 $k \ge 2$ 和 $n \ge k + 1$。证明：一个在 $[n]$ 中的 $k$-集的 $(k-1)$-相交家族至多有 $\max(n - k + 1, \, k + 1)$ 个元素，且这两个数值均可达到。因此，对于哪些 $n$，一个 $(k-1)$-集的星族不是最大的家族？（如果该家族不包含于某个星族中，证明其所有成员都包含在一个具有 $k + 1$ 个点的集合中。）
:::

::: exercise exr:sunf-intersections {level=2}
一个集合族 $\mathcal{G}$ 是集合 $[n]$ 的子集，若对所有 $A, B \in \mathcal{G}$ 都有 $A \cap B \in \mathcal{G}$。设 $\mathcal{G}$ 是这样一个集合族，且至少有一个成员不同于 $[n]$。

1. 证明$[n]$中有点至多属于$0.6181 \, \lvert \mathcal{G} \rvert$个成员。
2. 就这类族提出一个与 Frankl 猜想等价的猜想，并证明二者等价。
:::

::: exercise exr:sunf-equality {level=3}
找出在$[0, 1]^2$中满足等式@lem:sunf-two-variables的所有数对$(x, y)$。
:::

::: exercise exr:sunf-log-frequency {level=3}
设$\mathcal{F}$是一个闭包族，包含$m \ge 2$个有限集合。证明在不使用熵的情况下，存在某个点属于至少$\frac{m - 1}{\log_2 m}$个集合。（取一个最小的点集$T$，使得它与每个非空集合相交。那么关于集合$A \cap T$与$A \in \mathcal{F}$可以得出什么结论？）
:::

::: exercise exr:sunf-kernel-size {level=3}
设$0 \le l < k \le n$且$r \ge 2$。设$\mathcal{F}$是$[n]$中由$k$-集构成的族，它没有$r$个花瓣、内核至多为$l$个点的向日葵。（允许内核更大的向日葵。）证明
$$ \lvert \mathcal{F} \rvert \le \frac{k!}{(k-l-1)!} \, (r-1)^{l+1} \binom{n-l-1}{k-l-1} . $$
举一个例子，说明当$k$、$l$和$r$固定时，顺序$n^{k-l-1}$是正确的。
:::

::: exercise exr:sunf-infinite {level=3}
无限向日葵是指一个无限集合族，其中任意两个不同成员的公共交集都相同。

1. 设 $w \ge 1$。证明每一个无限族的 $w$-集包含一个无限的太阳花。
2. 找出一个由有限集构成的无限族，其中没有三花瓣向日葵。
:::

::: exercise exr:sunf-nearly-closed {level=4 source=chaselovett2022}
本题表明，常数$\psi$对近乎并封闭的族是最优的 [@chaselovett2022]。对大的$n$，令$m = \lceil \psi n + n^{2/3} \rceil$。设$\mathcal{F}_1$为$[n]$中所有$m$-集构成的族，设$\mathcal{F}_2$为$[n]$的至少含$(1 - \psi) n$个点的子集构成的族，并设$\mathcal{F} = \mathcal{F}_1 \cup \mathcal{F}_2$。

1. 证明$\binom nm \ge \frac{1}{n+1} 2^{h(m/n) n}$。（参数为$n$和$\frac mn$的二项随机变量取哪个值最可能？）
2. 证明 $\lvert \mathcal{F}_2 \rvert / \lvert \mathcal{F}_1 \rvert \to 0$ 对于 $n \to \infty$。
3. 设$A$和$B$是$\mathcal{F}$中独立的均匀随机成员。证明$\mathbb{P}(A \cup B \in \mathcal{F}) \to 1$。（先在$\mathcal{F}_1$中取$A$和$B$。求$\lvert A \cup B \rvert$的平均值，并用切比雪夫不等式。）
4. 证明$\mathcal{F}$中所有点具有相同的频率，并且其趋向于$\psi$。
:::

::: exercise exr:sunf-six-points {level=2 compute=true}
设$\mathcal{F}$是$[6]$中不含三花瓣向日葵的三元组族。

1. 用手算证明$\lvert \mathcal{F} \rvert \le 10$。（一个点对能出现在多少个成员中？）
2. 用程序找出一个有 10 个成员的族。共有多少个？检查你的族中每两个成员是否相交。
3. 使用@prop:sunf-copies来证明$f_3(3) \ge 20$。
:::

::: exercise exr:sunf-lean {level=2 lean=true}
设 `X : Finset α`。在 Lean 中使用 Mathlib 表述并证明：

1. 族`X.powerset`对并运算封闭。
2. 若`a ∈ X`，则`X.powerset`中的成员恰好有一半包含`a`。（避免使用除法：说一个数的两倍是另一个数。）
:::

## 讨论

- 为什么关于并的熵论证只能到 0.38196，而所有例子都指向二分之一？要证明二分之一，这个证明还必须看到什么它没有看到的东西？
- *教一教* 给每个学生一张卡片，上面写着一对数或三个数。让全班找出三张卡片组成一个向日葵，并数一数需要多少张卡片才能保证总能找到。
- 项目：寻找最大频率接近$\frac 12$但不是幂集的并闭家族。从随机生成器开始，逐个改变一个生成器。你的家族中哪些是更小家族的乘积？
