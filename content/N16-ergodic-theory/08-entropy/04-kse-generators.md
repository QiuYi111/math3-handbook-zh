---
title: 生成器
---

对于移位，我们只想用按一个符号作出的划分。这是允许的，因为它的各平移副本能确定整个序列。

::: definition def:kse-generator (生成划分)
设$\xi$为一个可数划分，且满足$H(\xi) < \infty$。若划分$T^{-j}\xi$与$j \ge 0$能生成$\mathcal{B}$（几乎处处成立），则称其为**生成划分**，或简称生成器。若$T$是可逆的，则当划分$T^{-j}\xi$与$j \in \mathbb{Z}$能生成$\mathcal{B}$（几乎处处成立）时，称$\xi$为双边生成器。
:::

::: theorem thm:kse-kolmogorov-sinai (柯尔莫哥洛夫与辛钦)
设$(X, \mathcal{B}, \mu, T)$为一个系统。

1. 如果$\xi$是生成元，则$h_\mu(T) = h_\mu(T, \xi)$。
2. 如果$T$可逆且$\xi$是双边生成元，则$h_\mu(T) = h_\mu(T, \xi)$。
3. 设$\xi_1, \xi_2, \dots$为有限熵的划分，使得$\xi_{n+1}$细化于$\xi_n$，且二者共同生成$\mathcal{B}$（几乎处处成立）。则$h_\mu(T, \xi_n)$趋于$h_\mu(T)$。
:::

::: proof
*第三部分.* 设$\eta$为一个有限划分。σ-代数$\sigma(\xi_n)$递增，且$\eta$的每个单元都属于它们生成的σ-代数。于是由@thm:kse-entropy-rules的第5和第7部分得$H(\eta \mid \xi_n) \to 0$。由@prop:kse-rate的第3部分，$h_\mu(T, \eta) \le h_\mu(T, \xi_n) + H(\eta \mid \xi_n)$。所以$h_\mu(T, \eta) \le \lim_n h_\mu(T, \xi_n)$。极限存在，因为$(\xi_{n+1})_0^{N-1}$细化$(\xi_n)_0^{N-1}$。它至多为$h_\mu(T)$。

*第一部分.* 设 $\xi_n = \xi_0^n$。则 $(\xi_n)_0^{N-1} = \xi_0^{N+n-1}$，且
$$ h_\mu(T, \xi_n) = \lim_{N \to \infty} \frac1N H(\xi_0^{N+n-1}) = h_\mu(T, \xi) , $$ {#eq:kse-same-rate}
因为 $\frac{N + n}{N} \to 1$。现在使用第3部分。

*第二部分.* 设$\xi_n = T^n (\xi_0^{2n})$，它是$T^{-j}\xi$与$-n \le j \le n$的连接。由于$T$可逆且保持$\mu$，连接$(\xi_n)_0^{N-1}$和$(\xi_0^{2n})_0^{N-1}$具有相同的熵。因此$h_\mu(T, \xi_n) = h_\mu(T, \xi_0^{2n}) = h_\mu(T, \xi)$，第3部分再次适用。
:::

::: corollary cor:kse-bernoulli (伯努利移位)
概率向量为$p$的伯努利移位，无论是单边还是双边，熵都是$H(p) = -\sum_i p_i \log p_i$。
:::

::: proof
设$\xi$为按符号$x_0$作出的划分。柱集生成$\mathcal{B}$，因此$\xi$是生成元。对于双边移位，它是双边生成元。划分$\sigma^{-j}\xi$相互独立，所以由@eq:kse-subadditive得$H(\xi_0^{n-1}) = n H(p)$。
:::

这回答了第8.1节的问题。两枚硬币的熵分别为$\log 2$和$\log 3$，因此两个系统不同构。

::: corollary cor:kse-markov (马尔可夫移位)
设$P$为一个随机矩阵，其平稳向量为$\pi$。关于$P$和$\pi$的马尔可夫移位的熵为
$$ h = -\sum_{i, j} \pi_i P_{ij} \log P_{ij} . $$ {#eq:kse-markov}
:::

::: proof
按符号$x_0$作出的划分$\xi$是生成元。$x_0 \dots x_{n-1}$的柱集的测度为$\pi_{x_0} P_{x_0 x_1} \cdots P_{x_{n-2} x_{n-1}}$。所以
$$ I(\xi_0^{n-1})(x) = -\log \pi_{x_0} - \sum_{j=0}^{n-2} \log P_{x_j x_{j+1}} . $$
$(x_j, x_{j+1})$的分布为$\pi_i P_{ij}$。积分为$H(\xi_0^{n-1}) = H(\pi) + (n - 1) h$。
:::

所以速率是矩阵$P$各行熵以$\pi_i$为权重的加权平均。对于@ex:kse-rate的矩阵，它是$\frac56 H(0.9, 0.1) + \frac16 \log 2 = 0.3864$，即$0.5575$比特。频率相同$(\frac56, \frac16)$的独立符号会给出$0.6500$比特。一步记忆使每个符号的熵降低$0.0925$比特。

::: example ex:kse-rotation (旋转的熵为零)
设$R_\alpha x = x + \alpha$在圆上，且$m$。取划分$\xi = \{ [0, 1 - \alpha), [1 - \alpha, 1) \}$，其中$0 < \alpha < 1$。它的端点是$0$和$-\alpha$模$1$。因此，$\xi_0^{n-1}$的各单元的端点是点$0, -\alpha, -2\alpha, \dots, -n\alpha$。

若$\alpha$是无理数，则这些点共有$n + 1$个。由归纳法，每个基本区间都是一段弧：因为$T^{-n}\xi$的两个端点是$-n\alpha$（它已经是端点）和$-(n + 1)\alpha$。因此，只有包含新端点的这段弧被切开，分成两段弧。于是$\xi_0^{n-1}$共有$n + 1$个基本区间。所以长度为$n$的词一共只有$n + 1$个。这些点$-j\alpha$稠密，因此$\xi$是一个生成元，并且
$$ h_m(R_\alpha) = \lim_{n \to \infty} \frac1n H(\xi_0^{n-1}) \le \lim_{n \to \infty} \frac{\log(n + 1)}{n} = 0 . $$
若$\alpha = \frac pq$，则$R_\alpha^q$为恒等式。因此，对每个有限划分$\eta$和$n \ge q$，有$\eta_0^{n-1} = \eta_0^{q-1}$，熵再次为$0$。
:::

过去决定下一个符号，最多在零测集上成立。这在每个具有$h_\mu(T, \xi) = 0$（@exr:kse-zero）的系统中都成立。

生成元最小能有多少个单元？由@thm:kse-entropy-rules的第1部分，有$k$个单元的生成元满足$h_\mu(T) \le \log k$。Krieger 证明了逆命题：无原子的标准空间上的遍历可逆系统有$k$个单元的双边生成元，当且仅当$h_\mu(T) < \log k$[@krieger1970]。@exr:kse-krieger包含主要步骤。

::: check chk:kse-generators
1. $(\frac14, \frac14, \frac14, \frac14)$ 和 $(\frac12, \frac18, \frac18, \frac18, \frac18)$ 的伯努利移位具有相同的熵。验证这一点。
2. 划分$\{ [0, \frac12), [\frac12, 1) \}$能否是在$[0, 1)$上的系统的一个生成元，且该系统的熵为$\log 3$？
3. 计算具有行$(0, 1)$和$(\frac12, \frac12)$的马尔可夫移位的熵。
:::
