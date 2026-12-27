---
title: 大小为 log n 的部分
---

在 @thm:esst-erdos-stone 中，各个部分的大小 $t$ 是固定的。如果边数固定为 $(1 - \frac{1}{r} + \varepsilon) \frac{n^2}{2}$，那么 $t$ 能随 $n$ 以多快的速度增长？当 $r = 1$ 时，Kővári–Sós–Turán 的界已经给出答案：密度为 $p$ 的图在 $\frac{1}{2} (t-1)^{1/t} n^{2 - 1/t}$ 略小于 $p \, n^2/2$ 时包含 $K_{t,t}$，而且这对直到约 $\log n / \log(1/p)$ 的 $t$ 都成立。我们证明，对每个 $r$，量级 $\log n$ 都是正确的。

@sec:esst-blowup 的证明不能给出这一点：它使用超图，而那里的各部分大小只有 $(\log n)^{1/r}$，这一点可以从 @thm:esst-erdos-partite 中的指数看出。对于图，我们能做得更好，因为一个与某集合中所有顶点都相邻的顶点，会与该集合内的每个团构成一个团。下一个引理利用这一点和 Nikiforov [@nikiforov2008] 的想法：完全多部图是围绕我们保留的、互不相交的团来构造的。

我们需要一个词。设 $\mathcal{M}$ 是图 $G$ 中由 $s$ 个顶点的团组成的集合。一个*被覆盖的* $K_s(t)$ 是 $G$ 中 $K_s(t)$ 的一个副本，它的顶点可以划分为 $t$ 个互不相交的 $\mathcal{M}$ 中的成员，每个成员在该副本的每一类中恰好有一个顶点。当 $s = 1$ 时，一个团就是一个顶点，$K_1(t)$ 的一个副本就是由 $t$ 个顶点组成的集合。

::: lemma lem:esst-covered (许多团带来大的部分)
设 $s \ge 1$ 和 $0 < \alpha \le 1$。存在依赖于 $s$ 和 $\alpha$ 的 $c > 0$ 和 $n_0$，使得对每个有 $n \ge n_0$ 个顶点的图 $G$，只要 $\mathcal{M}$ 是 $G$ 中由至少 $\alpha n^s$ 个团组成的集合，而每个团有 $s$ 个顶点，那么 $G$ 就包含一个被覆盖的 $K_s(t)$，其大小为 $t \ge c \log n$。
:::

::: proof
我们对 $s$ 用归纳法。当 $s = 1$ 时，集合 $\mathcal{M}$ 至少包含 $\alpha n$ 个顶点，并且当 $n$ 足够大时 $\alpha n \ge \log n$ 成立。所以 $c = 1$ 可行。

设 $s \ge 2$，并设引理对 $s - 1$ 和 $\alpha/2$ 成立，常数为 $c'$。更小的常数也可以，所以可设 $c' \le \frac{1}{3}$。

*有许多扩张的团。* 对一个有 $s - 1$ 个顶点的团 $R$，令 $d(R)$ 为满足 $R \cup \{v\} \in \mathcal{M}$ 的顶点 $v$ 的个数。则$\sum_R d(R) = s \lvert \mathcal{M} \rvert \ge \alpha n^s$。令 $\mathcal{N}$ 为满足 $d(R) \ge \frac{\alpha}{2} n$ 的团 $R$ 的集合。其余的加起来至多为 $n^{s-1} \cdot \frac{\alpha}{2} n$，并且对每个 $R$ 都有 $d(R) \le n$。所以 $\lvert \mathcal{N} \rvert \, n \ge \frac{\alpha}{2} n^s$，即 $\lvert \mathcal{N} \rvert \ge \frac{\alpha}{2} n^{s-1}$。

*归纳。* 设 $m = \lceil c' \log n \rceil$。当 $n$ 足够大时，归纳假设给出一个被覆盖的 $\mathcal{N}$，它包含被覆盖的 $K_{s-1}(t')$，且有 $t' \ge c' \log n$，因此也有 $t' \ge m$。保留它互不相交的团中的 $m$ 个，即 $R_1, \dots, R_m$，去掉其他顶点。我们得到一个被覆盖的 $K_{s-1}(m)$。

*共同的扩张。* 若 $R_i \cup \{v\} \in \mathcal{M}$，就把下标 $i \in \{1, \dots, m\}$ 与 $G$ 的顶点 $v$ 相连。这样的对至少有 $\frac{\alpha}{2} n m$ 个。令 $L$ 为与至少 $\frac{\alpha}{4} m$ 个下标相连的顶点 $v$ 的集合。其他顶点最多出现在 $\frac{\alpha}{4} n m$ 对中，所以 $\lvert L \rvert \, m \ge \frac{\alpha}{4} n m$，从而 $\lvert L \rvert \ge \frac{\alpha}{4} n$。令 $a = \lceil \frac{\alpha}{4} m \rceil$。对每个 $v \in L$，选取一个由与 $v$ 相连的 $a$ 个下标组成的集合 $I_v$。下标集至多有 $2^m \le 2 \cdot 2^{c' \log n} \le 2 n^{1/3}$ 个。因此，存在同一个下标集 $I$，使得对某个集合 $W$ 中的所有 $v$，它都等于 $I_v$，
$$ \lvert W \rvert \ge \frac{\alpha n / 4}{2 n^{1/3}} = \frac{\alpha}{8} n^{2/3} \ge n^{1/2} \ge a $$ {#eq:esst-last-part}
当 $n$ 足够大时。

*新班级。* 选择不同的顶点 $u_i \in W$ 作为 $i \in I$。每个 $u_i$ 都与 $R_j$ 中的所有顶点相邻，对每一个 $j \in I$ 都成立，因为 $R_j \cup \{u_i\}$ 是 $\mathcal{M}$ 中的一个团。同样地，$u_i$ 不在包含 $j \in I$ 的任何 $R_j$ 中。因此，顶点 $R_j$ 与 $j \in I$ 相连，在它们各自的 $s - 1$ 类中，以及新的班级 $\{u_i : i \in I\}$ 构成一个 $K_s(a)$ 的副本。它被划分为不相交的团 $R_i \cup \{u_i\} \in \mathcal{M}$、$i \in I$。因此被覆盖，并且 $a \ge \frac{\alpha}{4} c' \log n$ 成立。该引理对 $s$ 与 $c = \alpha c'/4$ 成立。
:::

::: theorem thm:esst-log (Bollobás 与 Erdős)
设 $r \ge 1$ 和 $\varepsilon > 0$。存在依赖于 $r$ 和 $\varepsilon$ 的 $c > 0$ 和 $n_0$，使得每个有 $n \ge n_0$ 个顶点且至少有 $\left(1 - \frac{1}{r} + \varepsilon\right) \frac{n^2}{2}$ 条边的图，对某个 $t \ge c \log n$ 都包含 $K_{r+1}(t)$。
:::

::: proof
由@thm:tur-turan和@prop:tur-edge-count以及$\frac{n^2}{2} \ge \binom{n}{2}$，我们得到$\pi(K_{r+1}) = 1 - \frac{1}{r}$。由@thm:esst-supersaturation可知，当$n$足够大时，图中至少有$\delta n^{r+1}$个$K_{r+1}$的副本，其中$\delta > 0$依赖于$r$和$\varepsilon$，并且$\delta \le 1$。对@lem:esst-covered应用$s = r + 1$，取$\alpha = \delta$，并令集合$\mathcal{M}$为所有含$r + 1$个顶点的团。
:::

一个$K_{r+1}(t)$的副本对每个$t' \le t$都包含一个$K_{r+1}(t')$。所以该定理包含@thm:esst-erdos-stone，而它的证明不使用@sec:esst-partite或@sec:esst-blowup。

::: proposition prop:esst-log-sharp (这就是最佳阶数)
设$r \ge 1$和$0 < \varepsilon < \frac{1}{r}$。存在只依赖于$r$和$\varepsilon$的$C$和$n_0$，使得对每个$n \ge n_0$，都存在一个有$n$个顶点的图，它至少有$\left(1 - \frac{1}{r} + \varepsilon\right) \frac{n^2}{2}$条边，并且不含任何满足$t \ge C \log n$的$K_{r+1}(t)$。
:::

::: proof
设$q = 1 - \frac{1}{r} + \varepsilon < 1$和$p = \frac{1 + q}{2}$，所以$q < p < 1$。我们考虑随机图$G(n, p)$，并证明它与概率趋于1同时具有这两个性质。由于$r \ge 1$，包含$K_{r+1}(t)$的图也包含$K_{t,t}$。因此，只需排除$K_{t,t}$即可。

*没有大的 $K_{t,t}$。* 设 $t = \lceil 3 \log n / \log(1/p) \rceil$。一个$K_{t,t}$的副本由两个不相交的$t$元顶点集给出，所以至多有$n^{2t}$个可能的副本。每个副本有$t^2$条边。副本数的期望至多为
$$ n^{2t} p^{t^2} = \exp\left( 2t \log n - t^2 \log \frac{1}{p} \right) \le \exp\left( - \frac{t^2}{3} \log \frac{1}{p} \right) , $$
这是因为 $\log n \le \frac{t}{3} \log \frac{1}{p}$。这趋于 0，所以由马尔可夫不等式（@thm:markov-inequality），存在副本的概率也趋于 0。不含$K_{t,t}$的图也不含任何满足$t' \ge t$的$K_{t',t'}$。

边数足够。边数的期望是$p \binom{n}{2}$，方差是$p(1-p) \binom{n}{2} \le n^2$。期望值为$\frac{pn^2}{2} - \frac{pn}{2}$，比$\frac{qn^2}{2}$至少高$\frac{(p - q) n^2}{4}$，当$n$较大时成立。由切比雪夫不等式（@thm:chebyshev-inequality）可知，边数小于$\frac{qn^2}{2}$的概率至多为$16/((p-q)^2 n^2)$，该概率趋于0。

所以当$n$足够大时，存在某个图同时具有这两个性质。取$C = 4/\log(1/p)$，当$n$足够大时它至少为$t/\log n$。
:::

对于$r = 1$和密度$\frac{1}{2}$，我们可以把两边都算出来。@fig:esst-logarithm显示了@thm:tur-kst对所有图给出的最大$t$。它还显示了某个图可以避开的$t$，这来自$G(n, \frac{1}{2})$中副本的平均数。

::: figure fig:esst-logarithm {fig=d7-esst-logarithm width=1}
各部分的大小$t$相对于$\log_2 n$，对于$n = 2^4, 2^6, \dots, 2^{40}$以及至少有$\frac{1}{2} \binom{n}{2}$条边的图。低分部分：最大的$t$，使得@thm:tur-kst的界限在这些图中均给出一个$K_{t,t}$。高分部分：最小的$t$，使得$G(n, \frac{1}{2})$平均而言少于$\frac{1}{2}$个$K_{t,t}$的副本，因此其中一个图中不存在。
:::

$c$如何依赖于$\varepsilon$和$r$？上述证明给出了一个较小的数值。博尔拉布与埃尔多斯证明了阶数$\log n$[@bollobaserdos1973]，而奇瓦塔与泽默雷迪证明，当$\varepsilon$较小时，$c$可以是常数除以$\log(1/\varepsilon)$，该常数与$r$无关[@chvatalszemeredi1981]。我们陈述这一结果，但不使用它。

::: pitfall pit:esst-log-hypergraph (不适用于超图)
如果$\mathcal{M}$换成稠密的$s$-一致超图。若$s \ge 3$，则@lem:esst-covered不成立。这时由随机$s$-一致超图中@prop:esst-log-sharp的计数可知，最大的$K^{(s)}(t)$只能有阶为$(\log n)^{1/(s-1)}$的$t$。证明在最后一步失效：一个与每个$R_i$都构成边的新顶点，不一定会与由不同$R_i$的顶点混合而成的集合构成边。
:::

::: check chk:esst-logarithm
1. @lem:esst-covered的证明在哪里用到了$\mathcal{M}$由团构成这一性质？
2. 证明中选取$c' \le \frac{1}{3}$。如果改用$c' = 2$，会出什么问题？
3. 为什么@prop:esst-log-sharp需要$\varepsilon < \frac{1}{r}$？
:::
