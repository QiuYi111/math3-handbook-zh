---
title: 推论
---

@cor:kkc-fknp把分布测度转化为阈值。若一个性质的极小元有$\ell$个点，则它们上的$\tau$-分布测度给出$p_c \le 16 \, \tau \big( \lfloor \log_2 \ell \rfloor + 1 \big)$。本节中，该测度总是结构的均匀随机副本，要做的是估计随机副本$S$的$\mathbb{P}(T \subseteq S)$。关键在于下降阶乘的一个估计。

::: lemma lem:kkc-falling (关于下降阶乘的上界)
对满足$m \ge 1$的整数$0 \le s \le m$，有$m^{\underline{s}} = m (m - 1) \cdots (m - s + 1) \ge (m/e)^s$。
:::

::: proof
对数$\ln x$递增，所以对每个$j \ge 1$有$\ln j \ge \int_{j-1}^{j} \ln x \, dx$。对$j = m - s + 1, \dots, m$求和，
$$ \ln m^{\underline{s}} \ge \int_{m-s}^{m} \ln x \, dx = m \ln m - (m - s) \ln (m - s) - s , $$
其中$0 \ln 0 = 0$。由于$\ln (m - s) \le \ln m$，右边至少为$m \ln m - (m - s) \ln m - s = s \ln m - s$。
:::

::: lean lem:kkc-falling
:::

## 哈密顿环

::: theorem thm:kkc-hamilton (哈密顿环) {lean="none: rests on cor:kkc-fknp"}
设$n \ge 3$，并设$\mathcal{F}$为$[n]$上含哈密顿圈的那些图构成的上集。则
$$ p_c(\mathcal{F}) \le \frac{32 e \big( \lfloor \log_2 n \rfloor + 1 \big)}{n - 1} . $$
:::

::: proof
极小元是$K_n$的$(n - 1)!/2$个哈密顿圈，每个有$n$条边，所以$\ell = n$。设$C$为均匀随机的哈密顿圈（看作边的集合）。我们证明它的分布是$\tau$-分散的，其中$\tau = 2e/(n - 1)$。于是@cor:kkc-fknp给出该定理。

设$T$为$s$条边的集合。若$s = n$，则$T \subseteq C$迫使$T = C$，并且$\mathbb{P}(T \subseteq C) \le 2/(n - 1)!$。由@lem:kkc-falling，$(n - 1)! \ge \big( (n - 1)/e \big)^{n-1}$，所以它至多为$2 e^{n-1} / (n - 1)^{n-1}$；由于$2(n - 1) < 2^n e$，这小于$\tau^n = 2^n e^n / (n - 1)^n$。

对$s = 0$，界为$1 \le 1$。现在设$1 \le s \le n - 1$。若$T$属于某个哈密顿圈，则$T$是一个*线性森林*：由$c \ge 1$条互不相交的路径组成，没有度数为$3$或更大的顶点，也没有圈。这些路径覆盖$s + c$个顶点。把每条路径缩成一个单位。其余$n - s - c$个顶点也各是一个单位，所以共有$n - s$个单位。包含$T$的哈密顿圈就是这些单位的一个循环顺序，并为每条路径选定一个方向。不计反向，循环顺序有$(n - s - 1)!/2$种，方向有$2^c$种选择，所以有$2^{c-1} (n - s - 1)!$个哈密顿圈包含$T$。当$n - s \le 2$时该公式也成立，直接计数即可看出。因此，取$c \le s$，对$m = n - 1$取@lem:kkc-falling，
$$ \mathbb{P}(T \subseteq C) = \frac{2^{c-1} (n - s - 1)!}{(n - 1)!/2} = \frac{2^c}{(n - 1)^{\underline{s}}} \le \frac{2^s e^s}{(n - 1)^s} = \tau^s . $$
如果$T$不是线性森林且$s < n$，则$\mathbb{P}(T \subseteq C) = 0$。
:::

这个界限的量级是对的。哈密顿圈要求每个顶点的度至少为$2$，所以和完美匹配一样，当$n$较大时，需要$p_c(\mathcal{F}) > \ln n / n$。真实值由@prop:gnp-hamilton给出，为$(\ln n + \ln \ln n + O(1))/n$。正如@fig:kkc-hamilton所示，常数$32e$远不同于$1$，但证明只用了计数，没有用到哈密顿圈的其他任何性质。期望阈值的量级为$1/n$：顶点$1$处的边对构成一个覆盖，代价为$\binom{n-1}{2} p^2$，所以$q(\mathcal{F}) \ge 1/\sqrt{(n - 1)(n - 2)} > 1/(n - 1)$；再由@prop:kkc-spread-bound得到$q(\mathcal{F}) < 2e/(n - 1)$。

::: figure fig:kkc-hamilton {fig=d4-kkc-hamilton width=1}
$G(n, p)$中的哈密顿圈，在对数坐标下比较$n p$与$n$。最上面的曲线是@thm:kkc-hamilton给出的界限乘以$n$。虚线曲线是由@prop:gnp-hamilton中的$n \, p_c$得到的极限形式$\ln n + \ln \ln n - \ln \ln 2$，最低的曲线是$\ln n$。当$n = 100$时，界限为$615$，极限形式为$6.50$。当$n = 10^6$时，二者分别为$1740$和$16.8$。两条上方的曲线之比保持有界。
:::

## 超图中的完美匹配

开篇提出了随机$3$-一致超图中完美匹配的阈值问题。这一方法对每个一致度$k$，都能把阈值确定到一个常数因子以内。

::: theorem thm:kkc-hypergraph-matching (均匀超图的完美匹配) {lean="none: rests on cor:kkc-fknp"}
设$k \ge 2$，且$n \ge k$是$k$的倍数。在$\binom{n}{k}$个子集（每个大小为$k$）构成的集合$X$上，设$\mathcal{F}$是$[n]$中具有完美匹配的$k$-一致超图所构成的上集。则有
$$ p_c(\mathcal{F}) \le 16 \Big( \frac{e k}{n} \Big)^{k-1} \Big( \Big\lfloor \log_2 \frac{n}{k} \Big\rfloor + 1 \Big) . $$
:::

::: proof
设$\Phi(n)$为$n$个顶点上完全$k$-一致超图中完美匹配的个数。包含顶点$1$的那条边有$\binom{n-1}{k-1}$种选法，其余部分是其余$n - k$个顶点上的完美匹配。所以$\Phi(n) = \binom{n-1}{k-1} \Phi(n - k)$。每个完美匹配有$\ell = n/k$条边。

设$M$为均匀随机的完美匹配，$T$是由$s$条边组成的集合。若$T$不是匹配，则$\mathbb{P}(T \subseteq M) = 0$。若是匹配，则包含$T$的完美匹配就是其余$n - ks$个顶点上的完美匹配。记$m_j = n - jk$，则
$$ \mathbb{P}(T \subseteq M) = \frac{\Phi(n - ks)}{\Phi(n)} = \prod_{j=0}^{s-1} \binom{m_j - 1}{k - 1}^{-1} . $$
由$\binom{m}{k} \ge (m/k)^k$得$\binom{m - 1}{k - 1} = \frac{k}{m} \binom{m}{k} \ge (m/k)^{k-1}$。因此每个因数至多为$(k/m_j)^{k-1}$，且
$$ \mathbb{P}(T \subseteq M) \le \Big( \prod_{j=0}^{s-1} \frac{k}{n - jk} \Big)^{k-1} = \Big( \frac{1}{(n/k)^{\underline{s}}} \Big)^{k-1} \le \Big( \frac{e k}{n} \Big)^{(k-1)s} , $$
由@lem:kkc-falling（取$m = n/k$）得。所以$M$的分布满足$\tau$-扩散，其中$\tau = (ek/n)^{k-1}$；再由@cor:kkc-fknp得到该界限。
:::

对于$k = 3$，这个界是$\ln n / n^2$阶的，与开篇由孤立顶点得到的阶相同。对于$k = 2$，它给出$G(n, p)$中完美匹配的阈值上界$p_c \le 32 e \big( \lfloor \log_2 (n/2) \rfloor + 1 \big)/n$。Johansson、Kahn 和 Vu 证明了更强的结论。

::: proposition prop:kkc-jkv (Shamir 问题) {lean="none: a cited result, stated without proof in the book"}
对每个$k \ge 2$，存在常数$C_k$，使得：$p = C_k \ln n / n^{k-1}$，令$n \to \infty$取遍$k$的倍数，则$[n]$上的随机$k$-一致超图含有完美匹配的概率趋于$1$[@johanssonkahnvu2008]。
:::

@thm:kkc-hypergraph-matching给出$p_c$的界，其中概率为$1/2$。结合@thm:gnp-bollobas-thomason，当$p \, n^{k-1} / \ln n \to \infty$时，它以高概率给出完美匹配。Johansson、Kahn 和 Vu 在$\ln n / n^{k-1}$的常数倍处，使概率接近$1$。

## 度数有界的生成树

设$Y$是$[n]$上的一棵树，$n \ge 2$，最大度为$\Delta$。$Y$的一个*副本*是指边集$\sigma(Y) = \{ \sigma(u) \sigma(v) : uv \in Y \}$，其中$\sigma$是$[n]$的一个排列。设$\mathcal{F}$是$[n]$上含$Y$的副本的图组成的上集。它的极小元就是这些副本，每个副本有$\ell = n - 1$条边。

::: proposition prop:kkc-spanning-tree (生成树) {lean="none: rests on cor:kkc-fknp"}
对于$[n]$上满足$n \ge 2$、最大度为$\Delta$的树$Y$，
$$ p_c(\mathcal{F}) \le \frac{16 e^2 \Delta \big( \lfloor \log_2 (n - 1) \rfloor + 1 \big)}{n} . $$
:::

::: proof
设$\sigma$为均匀随机排列，令$S = \sigma(Y)$。它的分布是副本上的概率测度。设$T$是由$s \ge 1$条边组成的集合。若$T$含圈，则$\mathbb{P}(T \subseteq S) = 0$。否则$T$是森林。设$c$为其含边的连通分量数，$V(T)$为其$s + c$个顶点的集合。

事件$T \subseteq \sigma(Y)$表示：$\varphi = \sigma^{-1}$限制在$V(T)$上后，把$T$的每条边映到$Y$的一条边。我们来数这样的映射。在$T$的每个连通分量中选一个根，把顶点排成一列，使每个顶点都有一个邻居排在它前面。根的像最多有$n$种选法。每个后面的顶点必须映到它前面那个邻居的像的邻点，所以至多有$\Delta$种选法。含$v$个顶点的分量有$v - 1$条边，所以这类映射至多有$n^c \Delta^s$个。从$V(T)$到$[n]$的每个单射，都以概率$1 / n^{\underline{s+c}}$是$\sigma^{-1}$的限制。由@lem:kkc-falling，并取$c \le s$，得
$$ \mathbb{P}(T \subseteq S) \le \frac{n^c \Delta^s}{n^{\underline{s+c}}} \le \frac{n^c \Delta^s e^{s+c}}{n^{s+c}} = \Big( \frac{e \Delta}{n} \Big)^s e^c \le \Big( \frac{e^2 \Delta}{n} \Big)^s . $$
所以$S$的分布是$\tau$-扩散的，其中$\tau = e^2 \Delta / n$；再由@cor:kkc-fknp得到该界。
:::

对路径，$\Delta = 2$，该界为$\ln n / n$阶，这是正确的阶，因为含生成路径的图没有孤立顶点。对星形，$\Delta = n - 1$，该界没有用，这也符合预期：星形需要一个度为$n - 1$的顶点，而这样的顶点只在$p$接近$1$时才出现。Montgomery 在有界情形证明了最优阶的界，这正是 Kahn 猜想过的。

::: proposition prop:kkc-montgomery (生成树，已说明) {lean="none: a cited result, stated without proof in the book"}
对每个$\Delta$，存在常数$C_\Delta$，使得：对每个$n$，设$Y_n$是$[n]$上最大度至多为$\Delta$的树，则随机图$G(n, C_\Delta \ln n / n)$含有$Y_n$的副本的概率趋于$1$[@montgomery2019]。
:::

::: check chk:kkc-consequences
1. 对$n = 4$，数出$K_4$中含一条固定边的哈密顿圈个数，并与公式$2^{c-1} (n - s - 1)!$比较。
2. @thm:kkc-hypergraph-matching对$k = 2$和$n = 4$给出了什么结果，是否有用？
3. 为什么@prop:kkc-spanning-tree的证明需要$c \le s$？
:::
