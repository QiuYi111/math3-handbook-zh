---
title: 平移
---

每天抛一次硬币，并记录结果。当有一天过去后，列表从下一个位置开始，其规律相同。这是一个保测度的映射。

设$\Sigma_k$为符号取自$\{0, \dots, k - 1\}$的序列$x = (x_0, x_1, x_2, \dots)$所构成的空间。设$\Sigma_k^{\pm}$为双侧序列$(x_i)_{i \in \mathbb{Z}}$所构成的空间。移位在两个空间上均为$(\sigma x)_i = x_{i+1}$。对于一个词$w = w_0 w_1 \dots w_{n-1}$，其圆柱集$[w]$是所有满足$x_i = w_i$的$x$的集合，其中$0 \le i < n$成立。这两个空间都是紧致且度量的。在$\Sigma_k$中，两个圆柱集要么互不相交，要么一个包含另一个。因此，圆柱集与$\emptyset$构成一个π系，并生成Borel集。

::: lemma lem:mps-cylinders (由圆柱集上的取值构造测度)
对每个长度至少为$1$的词$w$，设$c(w) \ge 0$是一个数，满足
$$ \sum_j c(j) = 1 \qquad \text{and} \qquad \sum_j c(wj) = c(w) \text{ for each } w . $$ {#eq:mps-right-sum}

1. 对每个$w$，在$\Sigma_k$上存在唯一一个概率测度$\mu$，满足$\mu[w] = c(w)$。
2. 平移保持$\mu$当且仅当$\sum_j c(jw) = c(w)$对每个$w$成立。
3. 在这种情况下，存在唯一一个在$\Sigma_k^{\pm}$上定义的概率，该概率在每个$[w]$上的取值为$c(w)$。
:::

::: proof
1. 对于$n \ge 1$，设$\nu_n$是$\mathbb{R}^n$上的概率测度，它对每个长度为$n$的词$w$，给点$w$赋予质量$c(w)$。由@eq:mps-right-sum可知这些概率是相容的，而@thm:indep-kolmogorov-extension给出了实数序列空间上的一个概率。几乎必然地每个坐标都是符号，所以测度存在于$\Sigma_k$上。唯一性由@thm:salg-uniqueness得出。
2. 集合$\sigma^{-1}[w]$是圆柱集$[jw]$的不相交并集。因此，当且仅当$\sum_j c(jw) = c(w)$成立时，$\sigma$保持所有圆柱集的测度，而@prop:mps-pi-system处理其余部分。
3. 这两个求和说明，当$w$的长度为$2n + 1$时，数$c(w)$对坐标$x_{-n}, \dots, x_n$（$n = 0, 1, 2, \dots$）给出一致的分布。按$0, -1, 1, -2, 2, \dots$的顺序写出坐标，并应用扩张定理。在所得测度下，事件$x_s = w_0, \dots, x_{s+n-1} = w_{n-1}$对每个$s \in \mathbb{Z}$的测度为$c(w)$。这些事件与$\emptyset$及整个空间一起包含一个π系，该π系生成Borel集：即固定从$-n$到$n$所有符号的事件。因此，移位保持测度，并且测度唯一。
:::

::: definition def:mps-bernoulli (伯努利移位)
设$p = (p_0, \dots, p_{k-1})$是概率向量。满足$\mu_p[w] = p_{w_0} p_{w_1} \cdots p_{w_{n-1}}$的概率测度$\mu_p$使各符号相互独立，每个符号的分布为$p$。系统$(\Sigma_k, \mu_p, \sigma)$是$p$的单侧**伯努利移位**。在$\Sigma_k^{\pm}$上，它是双侧情形。
:::

@lem:mps-cylinders 的所有和都是 $c(w) \sum_j p_j = c(w)$。双向移位是一个同胚，因此其系统是可逆的。假设 $p_0 > 0$ 和 $p_1 > 0$，则单向移位不可逆。若 $\mu_p(X') = 1$，则对于几乎每一个 $y$，序列 $0y$ 和 $1y$ 都属于 $X'$，且移位将它们都映射到 $y$。

::: definition def:mps-markov (马尔可夫移位)
设$P$是随机$k \times k$矩阵：$P_{ij} \ge 0$，且每行之和为$1$。对概率向量$p$，令$\mu_{p,P}$是$\Sigma_k$上满足下式的概率测度
$$ \mu_{p,P}[w] = p_{w_0} P_{w_0 w_1} P_{w_1 w_2} \cdots P_{w_{n-2} w_{n-1}} . $$ {#eq:mps-markov}
设$\pi$为平稳律，$\pi P = \pi$。系统$(\Sigma_k, \mu_{\pi,P}, \sigma)$是$P$和$\pi$的**马尔可夫移位**。
:::

这是马尔可夫链的分布，其初始分布为$p$，转移矩阵为$P$。若$P$的每一行都是$p$，它就是$p$的伯努利移位。不可约矩阵$P$恰有一个平稳分布，且其所有元素都为正（@thm:stationary-exists-unique）。在A1中，随机矩阵的列之和为$1$（@def:steady-state），所以那里的矩阵是我们的矩阵的转置。

::: theorem thm:mps-stationary (平稳分布与不变分布)
设$P$是随机矩阵，$p$是概率向量。移位保持$\mu_{p,P}$，当且仅当$pP = p$。
:::

::: proof
$P$的行之和为$1$，所以@eq:mps-right-sum成立。对词$w$，
$$ \sum_j \mu_{p,P}[jw] = \Big( \sum_j p_j P_{j w_0} \Big) P_{w_0 w_1} \cdots P_{w_{n-2} w_{n-1}} . $$
若$pP = p$，括号中的和为$p_{w_0}$，右边为$\mu_{p,P}[w]$。由@lem:mps-cylinders可知，移位保持该测度。反之，设移位保持该测度。长度为$1$的词$w = i$给出$(pP)_i = p_i$。
:::

::: example ex:mps-markov (两个状态)
设$P$的行是$(0.9, 0.1)$和$(0.5, 0.5)$。方程$\pi P = \pi$给出$0.1 \, \pi_0 = 0.5 \, \pi_1$，所以$\pi = (\frac56, \frac16)$。圆柱集$010$的测度为$\frac56 \cdot \frac1{10} \cdot \frac12 = \frac1{24}$。@fig:mps-markov列出了所有长度为$3$的词。

```go file=examples/N16/systems/systems.go region=cylinder
// Cylinder returns the measure of the cylinder [w] of the Markov shift.
func Cylinder(pi []float64, p [][]float64, w []int) float64 {
    c := pi[w[0]]
    for i := 1; i < len(w); i++ {
        c *= p[w[i-1]][w[i]]
    }
    return c
}
```
:::

::: figure fig:mps-markov {fig=n16-mps-markov width=0.95}
@ex:mps-markov中的链。左图：带转移概率的图。右图：单位正方形，划分为长度为$3$的圆柱集。每个小矩形的面积就是对应圆柱集的测度。
:::

## 从硬币到倍增映射

对$x \in \Sigma_2$，令$h(x) = \sum_{i \ge 0} x_i 2^{-i-1} \bmod 1$，即圆周上二进制数字为$x$的点。

::: proposition prop:mps-digits (数字)
设$\mu$是$(\frac12, \frac12)$的单侧伯努利移位的测度，$T$是倍增映射。则$h \circ \sigma = T \circ h$且$h_*\mu = m$。除可数个最终恒定的序列外，$h$是一一的。
:::

::: proof
由$2 \sum_i x_i 2^{-i-1} = x_0 + \sum_i x_{i+1} 2^{-i-1}$得$T(h(x)) = h(\sigma x)$。设$J = [a 2^{-n}, (a+1) 2^{-n})$，其中$0 \le a < 2^n$，并设$w$是$a$的$n$个二进制数字组成的词。集合$h^{-1}(J)$与$[w]$至多在两个序列上不同，且单个序列的测度为$0$。所以$\mu(h^{-1}J) = 2^{-n} = m(J)$。这些区间与$\emptyset$构成一个生成Borel集的π系，而@prop:mps-pi-system给出$h_*\mu = m$。有两个二进制展开的点形如$a / 2^n$，且它的两个展开都最终恒定。
:::

因此，倍增映射与硬币移位在零测集的意义下是相同的系统。第九章称这类系统为同构的。

::: check chk:mps-shifts
1. 求@ex:mps-markov与$p = (1, 0)$所给矩阵的$\mu_{p,P}(\sigma^{-1}[0])$。
2. 给出一个具有多个平稳分布的$2 \times 2$随机矩阵。
3. $h$由$(1, 0)$的伯努利移位在$[0, 1)$上得到什么概率测度？倍增映射保持它吗？
:::
