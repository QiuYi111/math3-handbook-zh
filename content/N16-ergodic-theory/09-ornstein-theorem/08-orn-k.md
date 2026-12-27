---
title: 科尔莫戈罗夫自同构
---

在伯努利移位中，从时间$n$开始的符号几乎不包含关于某个固定事件的信息，如果$n$很大。这一性质定义了介于伯努利移位和混合系统之间的一类系统。

::: definition def:orn-k (柯尔莫哥洛夫自同构)
可逆系统$(X, \mathcal{B}, \mu, T)$是**柯尔莫哥洛夫自同构**，或称K-自同构，如果存在σ-代数$\mathcal{K} \subseteq \mathcal{B}$，满足三个性质。

1. $T^{-1}\mathcal{K} \subseteq \mathcal{K}$.
2. σ-代数$T^n\mathcal{K}$（$n \ge 0$）共同生成$\mathcal{B}$，直至零测集。
3. 集族$\bigcap_{n \ge 0} T^{-n}\mathcal{K}$中每个集合的测度为$0$或$1$。
:::

对于双边移位，模型为$\mathcal{K} = \sigma(x_0, x_1, x_2, \dots)$。由于$(\sigma x)_i = x_{i+1}$，我们有$\sigma^{-n}\mathcal{K} = \sigma(x_n, x_{n+1}, \dots)$和$\sigma^n\mathcal{K} = \sigma(x_{-n}, x_{-n+1}, \dots)$。因此性质1和性质2成立。在第八章中，$\sigma^{-1}\mathcal{K}$是借助$x_0$划分所得的过去$\xi_1^\infty$。第三个性质说明序列的远端决定不了任何事情（@fig:orn-k）。

::: figure fig:orn-k {fig=n16-orn-k width=0.95}
双边移位的σ-代数$\sigma^n\mathcal{K}$。一条横线覆盖了σ-代数所知晓的符号位置。当$n$减小时，横线向右移动。
:::

::: theorem thm:orn-k-mixing (伯努利、柯尔莫哥洛夫、混合)
1. 每一个双侧伯努利移位都是一个K-自同构。
2. 每一个K-自同构都是混合的。
:::

::: proof
*第一部分.* 对于$\mathcal{K} = \sigma(x_0, x_1, \dots)$，性质3中的交集是独立符号$x_0, x_1, \dots$的尾σ-代数。由@thm:indep-kolmogorov-01可知，它仅包含测度为$0$和$1$的集合。

*第二部分.* 设 $\mathcal{G}_j = T^{-j}\mathcal{K}$ 对于 $j \ge 0$。这些 σ-代数递减，且由性质3可知其交集是平凡的。设 $A \in \mathcal{B}$。函数 $\mathbb{E}[1_A \mid \mathcal{G}_j]$ 构成一个倒向鞅。由 @thm:mconv-backward 可知，它们在 $L^1$ 中收敛到 $\mu(A)$。

首先令 $B \in T^m\mathcal{K}$ 对于某个 $m \ge 0$。对于 $n \ge m$，集合 $T^{-n}B$ 位于 $\mathcal{G}_{n-m}$ 中，所以
$$ \lvert \mu(A \cap T^{-n}B) - \mu(A)\mu(B) \rvert = \Big\lvert \int_{T^{-n}B} \big( \mathbb{E}[1_A \mid \mathcal{G}_{n-m}] - \mu(A) \big) d\mu \Big\rvert \le \lVert \mathbb{E}[1_A \mid \mathcal{G}_{n-m}] - \mu(A) \rVert_1 . $$ {#eq:orn-k-bound}
这趋近于 $0$。现在设 $B \in \mathcal{B}$为任意集合，且 $\varepsilon > 0$。σ-代数 $T^m\mathcal{K}$随着 $m$而增加。因此由 @lem:indep-approximation可知存在 $m$和 $B' \in T^m\mathcal{K}$，满足 $\mu(B \mathbin{\triangle} B') < \varepsilon$。若我们将 $B$替换为 $B'$，则左边两项各自的变化量均小于 $\varepsilon$。因此左边上界至多为 $2\varepsilon$。
:::

@eq:orn-k-bound中的界限对所有$B \in T^m\mathcal{K}$都相同。混合每次只涉及一个$B$。

## 无熵的部分

::: definition def:orn-pinsker (Pinsker代数)
设$(X, \mathcal{B}, \mu, T)$为一个可逆系统。其**皮纳克尔代数**是集合族$\mathcal{P}(T)$，由集合$B \in \mathcal{B}$构成，满足$h_\mu(T, \{ B, B^c \}) = 0$。
:::

::: proposition prop:orn-pinsker (一个不变的 σ-代数)
$\mathcal{P}(T)$是包含零测集的σ-代数，且$T^{-1}\mathcal{P}(T) = \mathcal{P}(T)$。
:::

::: proof
定义给出了零测集和补集。设$B_1, \dots, B_n \in \mathcal{P}(T)$，并设$\eta$为划分$\{ B_i, B_i^c \}$的联合。把@eq:kse-subadditive分别用于每个划分的块，得$h_\mu(T, \eta) \le \sum_i h_\mu(T, \{ B_i, B_i^c \}) = 0$。由$B_1 \cup \dots \cup B_n$构成的划分比$\eta$粗，因此其熵也是$0$。

现在设$B = \bigcup_{i \ge 1} B_i$和$D_n = B_1 \cup \dots \cup B_n$。根据@prop:kse-rate的第3部分，由$B$构成的划分的熵至多为$0 + H(\{ B, B^c \} \mid \{ D_n, D_n^c \})$。这个量是$B \cap D_n$、$B \setminus D_n$和$B^c$的测度的连续函数。当$n \to \infty$时，它趋近于$D_n = B$时的值，即$0$。对于最后这一结论，$T$和$T^{-1}$保持$\mu$，因此$B$、$T^{-1}B$和$TB$给出的划分具有相同的$h_\mu(T, \cdot)$。
:::

对于K-自同构，这个σ-代数是平凡的，反之亦然。我们不证明这一点。

::: theorem thm:orn-rokhlin-sinai (Rokhlin 和 Sinai；陈述但不证明)
设$T$是标准空间上的可逆系统。则$T$是K-自同构当且仅当$\mathcal{P}(T)$仅有测度为$0$和$1$的集合。换句话说，$h_\mu(T, \xi) > 0$对每个有限划分$\xi$，均有$H(\xi) > 0$[@rokhlinsinai1961]。
:::

## 哪些系统是伯努利系统？

我们不证明下列结果。

- 每个具有有限状态的双向马尔可夫移位都与伯努利移位同构（Friedman 和 Ornstein [@friedmanornstein1970]）。
- 环面$\mathbb{T}^d$的每个遍历自同构都与伯努利移位同构（Katznelson [@katznelson1971]）。因此，猫映射与任何熵为$\log \frac{3 + \sqrt 5}{2}$的分布的移位是同一个系统。
- 两个具有有限符号且熵相同的伯努利移位，存在双向都是有限型的同构（Keane 和 Smorodinsky [@keanesmorodinsky1979]）。@exr:orn-finitary给出了这个词的定义。
- 一个K-自同构不必是伯努利的。取一枚公平硬币$x$和一枚独立的带符号的公平硬币$z$，并令$R(z, x) = (\sigma z, \sigma^{z_0}x)$。因此，步长为$z_i$的游走者会读取景物$x$。这个斜积是一个K-自同构[@denhollandersteif2006, 定理2.1]，且不与任何伯努利移位同构（Kalikow [@kalikow1982]）。

@fig:orn-hierarchy展示了各个类，每一类与下一类的空隙中都有一个系统。

::: figure fig:orn-hierarchy {fig=n16-orn-hierarchy width=0.95}
可逆系统的若干类，每一类包含在下一类之内。在最内层盒子之外，右边的系统属于其类别，但不属于更小的类别。
:::

在图中，该旋转不是弱混的（由@thm:wmx-eigenfunctions），Chacon映射也不是混的（由@thm:wmx-chacon）。在常负曲率紧致曲面上的水平线流的一阶映射是混的[@marcus1978]，其熵为$0$[@paternain2006, 第1节]。因此由@thm:orn-rokhlin-sinai可知，它不是一个K-自同构。

::: check chk:orn-k
1. 一个无理旋转是K-自同构吗？
2. 设$T$是伯努利移位与无理旋转的乘积。在$\mathcal{P}(T)$中给出一个测度为$\frac12$的集合。
3. 设$\mathcal{B}$的测度为$\frac12$。对于$\mathcal{K} = \mathcal{B}$，哪一条性质不成立？
:::
