---
title: 随机图中不含 H 的最大子图
---

## 问题

由 Mantel 定理，$K_n$的最大无三角形子图约有 $K_n$ 的一半边数。现在把 $K_n$ 换成随机图 $G(n, p)$（@def:gnp-model），其中 $[n]$ 中的每一对顶点以概率 $p$ 相连，且彼此独立。要消除所有三角形，是否仍必须删去大约一半的边？

如果 $p$ 很小，情况就不是这样。

::: example ex:hcon-random-triangles ($p = n^{-1/2}$ 时的三角形与边)
$G(n, p)$ 的期望边数为 $\binom n2 p$，期望三角形数为 $\binom n3 p^3$。后者与前者的商为 $\frac{n-2}{3} p^2$。当 $p = n^{-1/2}$ 时，这两个期望值约为 $\frac12 n^{3/2}$ 和 $\frac16 n^{3/2}$。所以它们的阶相同。

当 $p = c\, n^{-1/2}$ 且 $c$ 很小时，每条边平均大约属于 $\frac13 c^2$ 个三角形。我们可以从每个三角形中删去一条边，从而保留几乎所有的边。而当 $p = c\, n^{-1/2}$ 且 $c$ 很大时，每条边属于许多三角形，平均约 $c^2$ 个。这时这种方法就不行了。
:::

对一般的图 $H$，同样的计算会引出 2-密度。设 $F$ 是 $H$ 的子图，满足 $v(F) \ge 3$ 和 $e(F) \ge 2$。$F$ 在 $G(n, p)$ 中的副本数的阶为 $n^{v(F)} p^{e(F)}$，边数的阶为 $n^2 p$。当 $p = n^{-(v(F)-2)/(e(F)-1)}$ 时，这两个阶相等。这些幂中最大的对应于使 $m_2(H)$ 取到最大值的子图，其值为 $n^{-1/m_2(H)}$。@fig:hcon-random-turan 展示了三角形的情形。

::: figure fig:hcon-random-turan {fig=d7-hcon-random-turan width=1}
最大无三角形子图的边数占 $G(n, p)$ 边数的比例。左图：对每个 $p = 0.1, 0.2, \dots, 0.9$，在 12 个顶点的随机图上精确计算 200 个样本所得的值，以及 $K_{12}$ 在 $p = 1$ 处的值。这个点表示两个边数之和的商。对 $K_{12}$，它是 $\frac{36}{66}$。右图：当 $p = n^{-a}$ 时，$n \to \infty$ 的极限，由 @prop:hcon-sharp 和 @thm:hcon-random-turan 得出。当 $a > 1$ 时通常根本没有三角形；当 $\frac12 < a < 1$ 时，三角形比边少得多；当 $a < \frac12$ 时，最多只能保留一半的边。
:::

## 定理

下一个定理是**随机 Turán 定理**。D. 康隆和 W. T. 高尔斯 [@conlongowers2016]，以及 M. 沙赫特 [@schacht2016] 各自独立地用不同的方法发现了它。在此之前已知一些特殊情况。

::: theorem thm:hcon-random-turan (康隆与高尔斯；沙赫特)
设 $H$ 是一个有度数至少为 2 的顶点的图，并设 $\varepsilon > 0$。存在常数 $C$，具有如下性质：设 $p = p(n)$，且对所有充分大的 $n$ 都有 $C n^{-1/m_2(H)} \le p \le 1$。那么，对每个 $G(n, p)$，其每个不含 $H$ 的子图边数至多为
$$ (\pi(H) + \varepsilon)\, p \binom n2 $$
的概率，当 $n \to \infty$ 时趋于 1。
:::

证明是对所有容器取并集。对一个固定的容器 $W$，若它至多有 $\big( \pi(H) + \frac{\varepsilon}{4} \big) \binom n2$ 条边，则随机图在 $W$ 中的边数超过 $(\pi(H) + \varepsilon) p \binom n2$ 的概率只有 $e^{-c p n^2}$。但容器共有 $n^{C' n^{2 - 1/m}}$ 个。若 $p$ 只是 $n^{-1/m}$ 的常数倍，这在指数上就多出了 $\log n$ 倍，太多了。出路在于：指纹 $S$ 也必须落在随机图里。这事的概率是 $p^{\lvert S \rvert}$。我们对所有集合陈述这一步，因为它还有别的用途。

::: lemma lem:hcon-union (指纹求和)
设 $V$ 是有 $N \ge 1$ 个元素的集合。设 $0 \le \alpha \le 1$、$0 < \varepsilon \le 1$、$0 < p \le 1$ 和 $\lambda = \varepsilon^3/400$。设 $\mathcal{I}$ 是 $V$ 的子集族。假设 $f$ 是从 $V$ 的子集到 $V$ 的子集的函数，且每个 $I \in \mathcal{I}$ 都有一个子集 $S(I)$，使得
$$ S(I) \subseteq I \subseteq f(S(I)) , \qquad \lvert S(I) \rvert \le \lambda p N , \qquad \lvert f(S(I)) \rvert \le \Big( \alpha + \frac{\varepsilon}{4} \Big) N . $$
设 $V_p$ 是 $V$ 的随机子集，其中每个元素独立地以概率 $p$ 被包含。那么，$V_p$ 含有 $\mathcal{I}$ 中某个满足 $\lvert I \rvert \ge (\alpha + \varepsilon) p N$ 的成员 $I$ 的概率至多为 $\exp \big( {-\frac{\varepsilon^2}{40} p N} \big)$。
:::

::: proof
*一个指纹。* 设 $S$ 是集合 $S(I)$ 之一。假设 $V_p$ 含有一个集合 $I \in \mathcal{I}$，满足 $S(I) = S$ 和 $\lvert I \rvert \ge (\alpha + \varepsilon) p N$。那么 $S \subseteq V_p$。设 $X$ 为 $f(S) \setminus S$ 中属于 $V_p$ 的元素个数。由于 $\lambda \le \frac{\varepsilon}{4}$，我们还有
$$ X \ge \lvert I \rvert - \lvert S \rvert \ge a , \qquad a = \Big( \alpha + \frac{3 \varepsilon}{4} \Big) p N . $$
事件$S \subseteq V_p$和$X \ge a$是独立的，因为它们属于不相交的元素集合。第一个事件的概率是$p^{\lvert S \rvert}$。

*第二个事件。* 变量 $X$ 是 $M \le \big( \alpha + \frac{\varepsilon}{4} \big) N$ 个取值为 0 和 1 的独立变量之和，其均值为 $p$。对 $0 \le t \le 1$，我们有
$$ \mathbb{E}\, e^{tX} = \big( 1 + p (e^t - 1) \big)^M \le \exp \big( p M (e^t - 1) \big) \le \exp \big( p M (t + t^2) \big) . $$
由 Chernoff 界（@thm:chernoff-bound）得 $\mathbb{P}(X \ge a) \le e^{-ta}\, \mathbb{E}\, e^{tX}$。我们取 $t = \frac{\varepsilon}{5}$。指数除以 $pN$ 后至多为
$$ - t \Big( \alpha + \frac{3\varepsilon}{4} \Big) + (t + t^2) \Big( \alpha + \frac{\varepsilon}{4} \Big) \le - \frac{t \varepsilon}{2} + \frac54 t^2 = - \frac{\varepsilon^2}{10} + \frac{\varepsilon^2}{20} = - \frac{\varepsilon^2}{20} . $$

*求和。* 设 $q = \lambda p N$。引理中的概率至多是这些概率对至多含 $q$ 个元素的所有集合 $S$ 求和，因此至多为
$$ e^{-\varepsilon^2 p N / 20} \sum_{s \le q} \binom Ns p^s . $$
这里对 $s \le q$ 有 $\binom Ns p^s \le \frac{(pN)^s}{s!} = \lambda^{-s} \frac{q^s}{s!} \le \lambda^{-q}\, \frac{q^s}{s!}$。所以和至多为 $\lambda^{-q} e^q = \exp \big( \lambda (1 + \log \frac1\lambda)\, p N \big)$。最后，
$$ \lambda \Big( 1 + \log \frac1\lambda \Big) = \frac{\varepsilon^2}{400} \Big( \varepsilon (1 + \log 400) + 3 \varepsilon \log \frac1\varepsilon \Big) \le \frac{\varepsilon^2}{400} \Big( 7 + \frac3e \Big) \le \frac{\varepsilon^2}{40} , $$
因为 $\log 400 < 6$ 且 $\varepsilon \log \frac1\varepsilon \le \frac1e$。所以概率至多为 $\exp \big( {-\frac{\varepsilon^2}{20} pN + \frac{\varepsilon^2}{40} pN} \big)$。
:::

::: proof {of=thm:hcon-random-turan}
我们可以假设 $\varepsilon \le 1$。设 $m = m_2(H)$ 和 $N = \binom n2$。我们用 @cor:hcon-few-edges，将其中的 $\varepsilon$ 换成 $\frac{\varepsilon}{4}$。它给出常数 $K$ 和 $n_0$，使得当 $n \ge n_0$ 时，每个在 $[n]$ 上的不含 $H$ 的图 $G$ 都有一个子图 $S$，满足
$$ S \subseteq G \subseteq f(S) , \qquad e(S) \le K n^{2 - 1/m} , \qquad e(f(S)) \le \Big( \pi(H) + \frac{\varepsilon}{4} \Big) N . $$
设 $C = 1600 K / \varepsilon^3$，并设 $p \ge C n^{-1/m}$。当 $n \ge 2$ 时，有 $n^2 \le 4N$。所以
$$ e(S) \le K n^{2 - 1/m} \le \frac{K}{C}\, p n^2 \le \frac{4K}{C}\, p N = \frac{\varepsilon^3}{400}\, p N . $$
现在使用@lem:hcon-union。集合$V$是$[n]$中所有顶点对的集合，族$\mathcal{I}$由$H$-自由图在$[n]$上的边集构成，另有$\alpha = \pi(H)$。随机集合$V_p$是$G(n, p)$的边集。因此，以至少$1 - \exp \big( {-\frac{\varepsilon^2}{40} p N} \big)$的概率，$G(n, p)$的每个不含$H$的子图都少于$(\pi(H) + \varepsilon) p N$条边。由$p N \ge \frac{C}{4} n^{2 - 1/m} \ge \frac C4 n$可知，这一概率趋于 1。
:::

定理中的数 $\pi(H)$ 是正确的。如果 $\pi(H) > 0$ 且 $p n^2 \to \infty$，取一个不含 $H$ 的图 $W$，它定义在 $[n]$ 上，有 $\operatorname{ex}(n, H) \ge \pi(H) \binom n2$ 条边。$G(n, p)$ 在 $W$ 中的边数的期望为 $p\, e(W)$，其方差至多等于这个期望。因此由 @thm:chebyshev-inequality，它至少为 $(1 - \varepsilon) p\, e(W)$ 的概率趋于 1。故当 $p$ 远大于 $n^{-1/m_2(H)}$ 时，$G(n, p)$ 中不含 $H$ 的最大子图通常有 $(\pi(H) + o(1))\, p \binom n2$ 条边。

## $n$的幂是最棒的之一

::: proposition prop:hcon-sharp (在密度$n^{-1/m_2(H)}$之下)
设$H$是一个具有至少一个度数为2的顶点的图，且设$0 < \varepsilon \le 1$。设$c = \varepsilon^2/16$，并设$p = p(n)$满足对所有充分大的$n$和$p n^2 \to \infty$，有$p \le c\, n^{-1/m_2(H)}$。那么对于所有充分大的$n$，以至少$1 - \varepsilon$的概率，随机图$G(n, p)$包含一个不含$H$的子图，且该子图至少有$(1 - \varepsilon)\, p \binom n2$条边。
:::

::: proof
设$m = m_2(H)$，设$F$是$H$的子图，有$v \ge 3$个顶点和$e = 1 + m(v - 2)$条边。则$e - 1 = m (v-2) \ge 1$。设$X$为$F$在$G(n, p)$中的复制数。在$[n]$个顶点上的完全图中，至多有$n^v$个$F$的复制。所以
$$ \mathbb{E} X \le n^v p^e = n^2 p \cdot \big( n p^m \big)^{v-2} \le n^2 p \cdot c^{m(v-2)} \le c\, n^2 p , $$
由于$n p^m \le c^m$和$c \le 1$。令$N = \binom n2 \ge \frac14 n^2$对于$n \ge 2$。由马尔可夫不等式（@thm:markov-inequality）
$$ \mathbb{P} \Big( X \ge \frac{\varepsilon}{2} p N \Big) \le \frac{2 c\, n^2 p}{\varepsilon p N} \le \frac{8c}{\varepsilon} = \frac{\varepsilon}{2} . $$
$G(n, p)$的边数具有均值$pN$，方差至多为$pN$。由@thm:chebyshev-inequality可知，其小于$\big( 1 - \frac{\varepsilon}{2} \big) pN$的概率至多为$\frac{4}{\varepsilon^2 p N}$。该概率趋于0，因此对于大的$n$，它至多为$\frac{\varepsilon}{2}$。

如果两个事件都不发生，我们从$G(n, p)$中的每一个$F$的副本中删除一条边。至少保留$(1 - \varepsilon) pN$条边。剩下的图中没有$F$的副本。由于$F$是$H$的子图，因此它是$H$-自由的。
:::

所以当$c$较小时，@thm:hcon-random-turan对$p = c\, n^{-1/m_2(H)}$不成立。确实$\pi(H) < 1$，因此我们可以选择$\varepsilon$满足$1 - \varepsilon > \pi(H) + \varepsilon$。若$p\, n^{1/m_2(H)} \to 0$且$p n^2 \to \infty$，则该命题对每个$\varepsilon$成立。于是，$G(n, p)$中最大的不含$H$子图通常有$(1 - o(1))\, p \binom n2$条边。

::: pitfall pit:hcon-threshold (两种不同的密度)
幂$n^{-1/m_2(H)}$并非图$H$在图$G(n, p)$中的临界阈值。该阈值取决于最大的商数$e(F)/v(F)$（@thm:gnp-subgraph-threshold）。对于三角形而言，其值为$n^{-1}$。在$n^{-1}$与$n^{-1/2}$之间，随机图通常包含许多三角形，但相对于其边数而言却很少。
:::

::: check chk:hcon-random-turan
1. 对于哪些次幂$n^{-a}$，当$p = n^{-a}$和$n$足够大时，@thm:hcon-random-turan对$H = K_4$成立？
2. @lem:hcon-union 的证明中使用了 $S(I)$ 是 $I$ 的子集这一事实吗？
3. 图形$H$是一个三角形加上一条悬挂边。哪个子图$F$用于@prop:hcon-sharp？
:::
