---
title: 帕克与范定理
---

本节证明卡恩与卡拉伊的猜想，并给出显式常数。证明沿用帕克与范@parkpham2024的方法，但用独立的轮次和对半划分代替他们的固定大小集合。证明分几轮构造一个随机集合$W$，并证明$W$属于$\mathcal{F}$的概率至少为$1/2$。若不成立，则证明从$W$构造$\mathcal{F}$的一个覆盖，并由计数引理说明该覆盖平均而言成本很低。由于$\mathcal{F}$在高于$q(\mathcal{F})$时没有低成本的覆盖，失败必定很少发生。

::: theorem thm:kkc-park-pham (帕克-帕姆定理) {lean="none: the Park-Pham theorem is a long proof"}
设$\mathcal{F}$是有限集合子集的一个非平凡上集，满足$q = q(\mathcal{F})$和$\ell = \ell(\mathcal{F})$。则
$$ p_c(\mathcal{F}) \le 16 \, q \, \big( \lfloor \log_2 \ell \rfloor + 1 \big) . $$ {#eq:kkc-park-pham}
如果 $\ell \ge 2$，那么 $p_c(\mathcal{F}) \le 32 \, q \log_2 \ell < 46.2 \, q \ln \ell$。
:::

我们称这一结果为 **帕克-范定理**。第二种形式可由第一种推出：当$\ell \ge 2$时，有$\lfloor \log_2 \ell \rfloor \ge 1$，因此$\lfloor \log_2 \ell \rfloor + 1 \le 2 \log_2 \ell$，且$32 / \ln 2 < 46.2$。常数$K = 46.2$不是最优常数。关键在于存在一个与$\mathcal{F}$无关的常数。由@thm:kkc-q-le-pc，该定理把$p_c$限定在$q$与$q \log \ell$之间，至多相差一个常数因子。

## 碎片

在整个证明中，固定$X$的子集的一个顺序，使“第一个成员”有明确含义。

设$\mathcal{H}'$是$X$的一个子集族，设$S \in \mathcal{H}'$，并设$W \subseteq X$。在$\mathcal{H}'$中满足$S'' \subseteq W \cup S$的成员$S''$里，取第一个使$|S'' \setminus W|$最小的。称它为$S$的*极小片段*。
$$ T(S, W) = S'' \setminus W . $$ {#eq:kkc-fragment}
这样的$S''$存在，因为$S$本身位于$W \cup S$之内。所以$|T(S, W)| \le |S \setminus W|$。@fig:kkc-fragment给出了一个例子。这个片段具有三个由其定义直接推出的性质：

1. $T(S, W) \subseteq S$，因为 $S'' \subseteq W \cup S$；
2. $T(S, W) \cap W = \emptyset$;
3. $T(S, W) \cup W$包含$S''$这个$\mathcal{H}'$的成员。

::: figure fig:kkc-fragment {fig=d4-kkc-fragment width=1}
一个极小片段。这个族有四个成员。其中，$S$与$S''$都位于$W \cup S$之内，此外还有第三个成员，它在$W$之外有$3$个点，这个成员未画出。成员$S$在$W$之外有$4$个点，而$S''$在外有$2$个点，所以$S''$胜出，片段$T(S, W) = S'' \setminus W$就是那两个较大的点。它位于$S$之内，且不含$W$。
:::

片段是$S$中在给定$W$之后仍需的部分，所选的是该族允许的最省方式。若$W$是含很多点的随机集合，则大多数片段都很小。下一个引理把这一点说精确。

::: lemma lem:kkc-fragment (大块碎片很少见) {lean="none: rests on the fragment construction of the Park-Pham proof"}
设$\mathcal{H}'$是$X$的一个子集族，每个成员至多有$m$个点。设$0 < \rho \le 1$，并设$W = X_\rho$。对整数$t \ge 0$，令$M_t$为所有$S \in \mathcal{H}'$的、大小为$t$的不同集合$T(S, W)$的个数。则
$$ \mathbb{E}[M_t] \le \binom{m}{t} \Big( \frac{1 - \rho}{\rho} \Big)^t . $$
:::

::: proof
设$A$是由所有满足$T = T(S, W)$的数对$(W, T)$构成的集合，其中对某个$S \in \mathcal{H}'$有$|T| = t$。则
$$ \mathbb{E}[M_t] = \sum_{(W, T) \in A} \mathbb{P}(X_\rho = W) . $$
将每一对$(W, T) \in A$映射到对应的一对$(Z, T)$，使用$Z = W \cup T$。

我们断言：对$\mathcal{H}'$中每个满足$U \subseteq Z$的成员$U$，有$U \setminus W = T$。设$T = T(S, W)$，其中的成员$S''$来自该定义。由$T \subseteq S$得$U \subseteq W \cup T \subseteq W \cup S$，所以$U$就是定义中比较的成员之一。因此$|U \setminus W| \ge |S'' \setminus W| = |T|$。又由$U \subseteq W \cup T$得$U \setminus W \subseteq T$。两集合大小相同，所以$U \setminus W = T$。

由性质3，$\mathcal{H}'$中有某个成员位于$Z$之内。取首个这样的成员$S^*(Z)$。由上述断言，$T = S^*(Z) \setminus W$，故$T \subseteq S^*(Z)$。由$T \cap W = \emptyset$，可以还原出$W = Z \setminus T$，所以这个映射是单射。它的像含于由所有满足$S^*(Z)$存在、且$T \subseteq S^*(Z)$与$|T| = t$的数对$(Z, T)$所构成的集合中。对每个$Z$，这样的集合$T$至多有$\binom{m}{t}$个，因为$|S^*(Z)| \le m$。

最后，$|W| = |Z| - t$，所以
$$ \mathbb{P}(X_\rho = W) = \rho^{|Z| - t} (1 - \rho)^{N - |Z| + t} = \mathbb{P}(X_\rho = Z) \Big( \frac{1 - \rho}{\rho} \Big)^t . $$
对映射的像进行求和，
$$ \mathbb{E}[M_t] \le \sum_{Z \subseteq X} \binom{m}{t} \Big( \frac{1 - \rho}{\rho} \Big)^t \mathbb{P}(X_\rho = Z) = \binom{m}{t} \Big( \frac{1 - \rho}{\rho} \Big)^t . $$
:::

这个引理计算的是片段，而不是族的集合。该界限与$|\mathcal{H}'|$无关，因此$\mathcal{F}$的大小不会出现在定理中。

程序通过遍历族来查找片段。程序将每个集合存储为一个比特串，因此$U \subseteq W \cup S$就是检验`u &^ (w | s) == 0`。

::: algorithm alg:kkc-fragment (最小片段)
1. 设$best$为空
2. 按固定顺序，对$\mathcal{H}'$中的每个成员$u$：若$u \subseteq W \cup S$成立，且$best$为空或$|u \setminus W| < |best|$成立，则设$best = u \setminus W$
3. 返回 $best$
:::

```go file=examples/D4/thresholds/thresholds.go region=fragment
best, found := uint32(0), false
for _, u := range h {
    if u&^(w|s) == 0 { // u lies inside W and S together
        if t := u &^ w; !found || size(t) < size(best) {
            best, found = t, true
        }
    }
}
```

测验检验三个性质在$200$个随机家族上，每个家族带有随机集合$W$。它们也精确检验@lem:kkc-fragment。对于至多$8$个点的$40$个随机家族以及$\rho \in \{0.1, 0.3, 0.5, 0.8, 1\}$，计算$\mathbb{E}[M_t]$作为所有$2^N$个集合$W$的和，并与界限进行比较。

## 轮次

现在固定$p > q(\mathcal{F})$，使$\mathcal{F}$不是$p$-小的：在$p$处，每个覆盖的成本都超过$1/2$。设
$$ r = \lfloor \log_2 \ell \rfloor + 1 , \qquad \rho = 16 p . $$
我们可以假设$16 r p < 1$，否则$p_c(\mathcal{F}) < 1 \le 16 r p$。于是$\rho < 1$。设$W_1, \dots, W_r$是相互独立的随机集合，每个都服从$X_\rho$的分布，并令$W = W_1 \cup \dots \cup W_r$。

各轮的界限是$\ell_0 = \ell$和$\ell_i = \lfloor \ell_{i-1}/2 \rfloor$，所以$\ell_i = \lfloor \ell / 2^i \rfloor$。由于$2^{r-1} \le \ell < 2^r$，我们得到$\ell_{r-1} \ge 1$和$\ell_r = 0$。从较小的上集$\mathcal{H}_0 = \mathcal{H}$开始，这个上集是$\mathcal{F}$作为上集时的最小元素。在第$i = 1, \dots, r$轮，对每个$S \in \mathcal{H}_{i-1}$，令$T_i(S)$为$T(S, W_i)$关于族$\mathcal{H}' = \mathcal{H}_{i-1}$的最小片段。按片段大小划分：
$$ \mathcal{H}_i = \{ T_i(S) : S \in \mathcal{H}_{i-1}, \ |T_i(S)| \le \ell_i \} , \qquad \mathcal{G}_i = \{ T_i(S) : S \in \mathcal{H}_{i-1}, \ |T_i(S)| > \ell_i \} . $$
小片段进入下一轮，大片段则被单独保留。由归纳法可知，每个成员$\mathcal{H}_i$至多有$\ell_i$个点。@fig:kkc-rounds展示了各轮的随机集合。

::: figure fig:kkc-rounds {fig=d4-kkc-rounds width=1}
取$\ell = 8$和$r = 4$时，证明的轮次在由$24$个点构成的集合上进行。每轮中，$W_i$独立地以概率$\rho = 0.2$保留每个点（种子为 2026），其界$\ell_i$在右侧给出：$4$，$2$，$1$ 和 $0$。各轮分别保留 $3$，$3$，$4$ 和 $1$ 个点，最底行的并集 $W$ 保留 $10$ 个点。该并集服从$X_{p'}$的分布，其中$p' = 1 - 0.8^4 = 0.5904$。
:::

由性质3和对$i$的归纳，$\mathcal{H}_i$的每个成员与$W_1 \cup \dots \cup W_i$一起包含$\mathcal{H}$的一个成员。对$i = 0$这一点是显然的。若$T = T_i(S) \in \mathcal{H}_i$，则$T \cup W_i$包含$\mathcal{H}_{i-1}$的一个成员$S''$，并且$S'' \cup W_1 \cup \dots \cup W_{i-1}$包含$\mathcal{H}$的一个成员。

::: lemma lem:kkc-cover (大碎片构成一个覆盖) {lean="none: rests on the fragment construction of the Park-Pham proof"}
如果 $W \notin \mathcal{F}$，那么 $\mathcal{G} = \mathcal{G}_1 \cup \dots \cup \mathcal{G}_r$是 $\mathcal{F}$的覆盖。
:::

::: proof
由于$\ell_r = 0$，族$\mathcal{H}_r$要么为空，要么等于$\{ \emptyset \}$。若$\emptyset \in \mathcal{H}_r$，则由引理前的注记，$W = \emptyset \cup W_1 \cup \dots \cup W_r$包含$\mathcal{H}$的一个成员，所以$W \in \mathcal{F}$。因此由$W \notin \mathcal{F}$得到$\mathcal{H}_r = \emptyset$。

设 $S_0 \in \mathcal{H}$。跟随其片段：只要 $T_i(S_{i-1})$ 很小，就取 $S_i = T_i(S_{i-1}) \in \mathcal{H}_i$。由于 $\mathcal{H}_r$ 为空，链在某一轮 $i \le r$ 停止，且满足 $T_i(S_{i-1}) \in \mathcal{G}_i$。由性质 1，得 $T_i(S_{i-1}) \subseteq S_{i-1} \subseteq \dots \subseteq S_0$。因此 $S_0$ 包含 $\mathcal{G}$ 的一个成员。
:::

测试在$500$个随机族上运行这些轮次，每个族带有随机集合$W_i$，其中每个点以概率$0.3$被保留。每次运行中，测试检验$\mathcal{H}_r$不包含非空集合。在$W \notin \mathcal{F}$成立的每次运行中，测试检验$\mathcal{H}_r$为空，且$\mathcal{G}$是一个覆盖。

## 定理的证明

::: proof
@thm:kkc-park-pham的证明。保持$p$、$r$、$\rho$以及上述的轮次。设$C$为$\mathcal{G}$在$p$处的成本。由于$\mathcal{F}$不是$p$-小的，因此@lem:kkc-cover给出
$$ \mathbb{P}(W \notin \mathcal{F}) \le \mathbb{P}(C > 1/2) \le 2 \, \mathbb{E}[C] , $$
由马尔可夫不等式。我们来估计$\mathbb{E}[C]$。

$\mathcal{G}$的成本至多是$\mathcal{G}_1, \dots, \mathcal{G}_r$的成本之和。固定一轮$i$，并令$m = \ell_{i-1}$。族$\mathcal{H}_{i-1}$只依赖于$W_1, \dots, W_{i-1}$，而$W_i$与它独立。因此，在给定$W_1, \dots, W_{i-1}$的条件下，我们可以把@lem:kkc-fragment应用于$\mathcal{H}' = \mathcal{H}_{i-1}$。大片段的大小为$t > \ell_i = \lfloor m/2 \rfloor$，即$t \ge (m + 1)/2$。由于$(1 - \rho) p / \rho \le p / \rho = 1/16$，
$$ \mathbb{E}[\text{cost of } \mathcal{G}_i] \le \sum_{t \ge (m + 1)/2} \binom{m}{t} \Big( \frac{1 - \rho}{\rho} \Big)^t p^t \le \sum_{t \ge (m + 1)/2} \binom{m}{t} 16^{-t} \le 4^{-(m + 1)} \sum_{t = 0}^{m} \binom{m}{t} = \frac{2^{-m}}{4} . $$
$\ell_0 > \ell_1 > \dots > \ell_{r-1} \ge 1$是互不相同的正整数。所以
$$ \mathbb{E}[C] \le \frac{1}{4} \sum_{i=1}^{r} 2^{-\ell_{i-1}} < \frac{1}{4} \sum_{m=1}^{\infty} 2^{-m} = \frac{1}{4} , $$
和 $\mathbb{P}(W \notin \mathcal{F}) < 1/2$。

每个点以概率$(1 - \rho)^r$独立地位于$W$之外，因此$W$服从$X_{p'}$的分布，其中$p' = 1 - (1 - \rho)^r$。对轮次用并集界，得$p' \le r \rho = 16 r p$。因此$\mu_{p'}(\mathcal{F}) > 1/2$，并且$p_c(\mathcal{F}) < p' \le 16 r p$，因为$\mu_p(\mathcal{F})$是递增的。这对每个$p > q(\mathcal{F})$都成立。令$p$递减到$q(\mathcal{F})$，得到@eq:kkc-park-pham。
:::

因子$\lfloor \log_2 \ell \rfloor + 1$是$\ell$反复减半到$0$所经历的轮数，因子$16$使每个大片段的代价小于其所在轮次的随机集合。

测验计算$q$和$p_c$，如@sec:kkc-expectation所示，针对最多$8$个点的$50$组随机家族，并验证@eq:kkc-park-pham。它们所达到的最大比值$p_c / \big( q (\lfloor \log_2 \ell \rfloor + 1) \big)$为$1.27$，远低于$16$。

## 分式形式

Frankston、Kahn、Narayanan 和 Park 的定理随即成立。

::: corollary cor:kkc-fknp (分式期望阈值) {lean="none: rests on thm:kkc-park-pham"}
对每个非平凡上集$\mathcal{F}$，$p_c(\mathcal{F}) \le 16 \, q_f(\mathcal{F}) \big( \lfloor \log_2 \ell \rfloor + 1 \big)$。如果$\mathcal{F}$的极小元带有一份$\tau$-分布测度，那么$p_c(\mathcal{F}) \le 16 \, \tau \big( \lfloor \log_2 \ell \rfloor + 1 \big)$。
:::

::: proof
由@prop:kkc-fractional，$q(\mathcal{F}) \le q_f(\mathcal{F})$；由@prop:kkc-spread-bound，$q(\mathcal{F}) < \tau$。把任一界代入@eq:kkc-park-pham。
:::

实践中用的是第二种形式。@sec:kkc-consequences为随机图与超图的三个性质找到了分布测度。

::: check chk:kkc-park-pham
1. 当$\ell = 1$时，证明用多少轮？$\ell_0$和$\ell_1$分别是什么？
2. 在@lem:kkc-fragment的证明中，为何映射$(W, T) \mapsto (W \cup T, T)$是单射的？
3. 证明中在哪里使用了$p > q(\mathcal{F})$？
:::
