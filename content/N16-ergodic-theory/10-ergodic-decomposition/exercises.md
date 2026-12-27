---
title: 练习
---

::: exercise exr:edc-permutation {level=1}
设$T$是五个点上的置换：$1 \mapsto 2 \mapsto 1$，$3 \mapsto 4 \mapsto 5 \mapsto 3$。求所有不变概率测度，以及均匀测度的遍历部分。
:::

::: exercise exr:edc-first-coordinate {level=1}
设$\mathcal{Y}$是单位正方形（带勒贝格测度）上第一个坐标的 σ-代数。计算$\mathbb{E}[f \mid \mathcal{Y}]$，其中$f(x, y) = (x + y)^2$。
:::

::: exercise exr:edc-partition {level=1}
设$\mathcal{Y}$由$X$的一个划分生成，该划分的各部分为具有正测度的集合$A_1, \dots, A_r$。求$\mathcal{Y}$的条件测度。
:::

::: exercise exr:edc-rational-rotation {level=1}
设$\frac pq$为最简分数。求旋转$Tx = x + \frac pq$的遍历部分。它们与$p$有关吗？
:::

::: exercise exr:edc-point-mass {level=2}
设$X$是标准空间。证明：对几乎每个$x$，$\mu_x$是点质量，当且仅当$\mathcal{Y} = \mathcal{B}$在模零集意义下成立。
:::

::: exercise exr:edc-double-skew {level=2}
求环面上$T(x, y) = (x, y + 2x)$的遍历部分。$T$在圆$x = \frac12$上有什么作用？为什么这不改变结果？
:::

::: exercise exr:edc-commute {level=2}
证明@prop:edc-equivariance的逆命题：设$T$可逆，且对每个有界函数$f$，$\mathbb{E}[f \mid \mathcal{Y}] \circ T = \mathbb{E}[f \circ T \mid \mathcal{Y}]$几乎处处成立。则$\mathcal{Y}$不变。
:::

::: exercise exr:edc-mixture {level=2}
设$T$对两个不同的测度$\nu$和$\nu'$是遍历的，且设$0 < a < 1$。证明$T$对$a \nu + (1 - a) \nu'$不是遍历的。
:::

::: exercise exr:edc-common-factor {level=2}
设两个不相交的可逆系统都在标准空间上，且都以同一个标准空间上的可逆系统$(Z, \zeta, R)$为因子。证明$Z$中每个可测集的测度是$0$或$1$。
:::

::: exercise exr:edc-everywhere {level=3}
设$T$是紧度量空间$K$上的连续映射。假设对每个$f \in C(K)$，平均$A_N f$在每一点都收敛到一个连续函数$f^*$。对每个$x \in K$，求一个概率测度$\mu_x$，使得对每个$f \in C(K)$，映射$x \mapsto \int f \, d\mu_x$连续；每个$\mu_x$都是遍历的；并且没有其他遍历测度。@sec:edc-opening中的映射满足这个假设吗？
:::

::: exercise exr:edc-self {level=3}
证明一个系统与自身不相交，当且仅当$\mathcal{B}$中每个集合的测度为$0$或$1$。
:::

::: exercise exr:edc-extremes {level=3}
分别计算$\mathcal{Y} = \{\emptyset, X\}$和$\mathcal{Y} = \mathcal{B}$情形下的$\mu \times_{\mathcal{Y}} \mu$。对哪些系统，这两个连接相等？
:::

::: exercise exr:edc-exchangeable {level=3}
设$\mu$是$\{0, 1\}^{\mathbb{N}}$上在有限位置置换下不变的测度。证明移位保持$\mu$，并求它的遍历部分。对哪些这样的$\mu$，移位是遍历的？移位是否有不属于这种类型的不变遍历测度？
:::

::: exercise exr:edc-adjoint {level=3}
设$H$是$X \times X$上的有界可测函数。求$L^2(\mu)$上算子$f \mapsto H * f$的伴随算子。
:::

::: exercise exr:edc-entropy {level=3}
证明@prop:edc-entropy。提示：证明对有限划分$\xi$，有$n \, h_\mu(T, \xi) \le H(\xi_0^{n-1} \mid \mathcal{I}) \le H(\xi_0^{n-1})$。$1_A(T^j x)$对$j \ge n$取平均，就确定了$\mathbb{E}[1_A \mid \mathcal{I}]$。
:::

::: exercise exr:edc-choquet {level=4 source=phelps2001}
Choquet 定理：设$M$是局部凸空间中的一个紧凸可度量集，且$\mu \in M$。则存在一个极点的概率测度$P$在$M$上，使得对每个连续线性泛函$\varphi$，都有$\varphi(\mu) = \int \varphi \, dP$。用这个定理给出第二个证明：紧度量空间上连续映射的每个不变测度都是遍历测度的平均。
:::

::: exercise exr:edc-zero-entropy {level=4 source=furstenberg1967}
证明熵为$0$的系统与每个具有有限符号的双向伯努利移位不相交。提示：设$\xi$为第一个空间的有限划分，$\eta$为按符号$y_0$划分的移位的划分。比较$H(\xi_0^{n-1} \vee \eta_0^{n-1})$与$n H(\eta)$。
:::

::: exercise exr:edc-cat-grid {level=2 compute=true}
对$N \le 60$，求猫映射在模$N$的数对上的循环。若一个循环的长度等于矩阵模$N$的阶，则称它是全长的。有多大比例的点位于全长循环上？对哪些$N$，除一个点外其余点都在这样的循环上？
:::

::: exercise exr:edc-lean {level=2 lean=true}
用 Lean 和 Mathlib 证明：若$T$保持有限测度$\mu$，且$\mu(B \cap T^{-1}B) = \mu(B)$，则$T^{-1}B = B$在模零集意义下成立。
:::

## 谈谈它

一家公司测量顾客在店里停留的平均时间：所有顾客的平均时间为$20$分钟。一位朋友说：“由遍历定理，如果我们对某位顾客观察得足够久，那么每位顾客平均停留$20$分钟。”遍历定理说的是什么？你会先问哪个问题？
