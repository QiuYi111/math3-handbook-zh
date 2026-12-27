---
title: 映射的熵
---

设$(X, \mathcal{B}, \mu, T)$是一个系统，$\xi$是一个划分。集合$T^{-1}A$由这样一些点组成：它们经过一步后会进入$A$。所以，$x$在$T^{-j}\xi = \{ T^{-j}A : A \in \xi \}$中的单元告诉我们$T^j x$在哪里。我们记
$$ \xi_m^n = T^{-m}\xi \vee T^{-(m + 1)}\xi \vee \dots \vee T^{-n}\xi . $$ {#eq:kse-join}
$\xi_0^{n-1}$中包含$x$的单元，给出$x$的前$n$个符号，即单元$x, Tx, \dots, T^{n-1}x$。所以$H(\xi_0^{n-1})$就是这$n$步的信息。@fig:kse-cat-partition画出了三个并。

::: figure fig:kse-cat-partition {fig=n16-kse-cat-partition width=1.0 panels=3}
环面上的猫映射，以及把环面分成四个方形的划分$\xi$。从左到右：$\xi$、$\xi \vee T^{-1}\xi$和$\xi \vee T^{-1}\xi \vee T^{-2}\xi$。颜色标出最后一个时刻$\xi$的四个单元：$x$所在的单元、$Tx$所在的单元和$T^2x$所在的单元。
:::

通常$H(\xi_0^{n-1})$随$n$成比例增长，比例系数就是每一步的信息量。由所有$T^{-j}\xi$（其中$j \ge 1$）生成的σ-代数称为$\xi$的过去，记作$\xi_1^\infty$。每一步的信息量应是$\xi$加在过去的哪些信息上。

对双边序列上的映射$\sigma^{-1}$来说，“过去”这个说法是合适的。对移位$\sigma$和按符号$x_0$给出的划分，σ-代数$\xi_1^\infty$知道的是$x_1, x_2, \dots$，它们是后面的符号。

::: proposition prop:kse-rate (每步的信息量)
设 $H(\xi) < \infty$。

1. 数$\frac1n H(\xi_0^{n-1})$收敛到它们的下确界，记作$h_\mu(T, \xi)$。
2. 数列$H(\xi \mid \xi_1^n)$递减，极限为$H(\xi \mid \xi_1^\infty)$，并且$H(\xi \mid \xi_1^\infty) = h_\mu(T, \xi)$。
3. 如果 $H(\eta) < \infty$，那么 $h_\mu(T, \xi) \le h_\mu(T, \eta) + H(\xi \mid \eta)$。
:::

::: proof
记$a_n = H(\xi_0^{n-1})$。对第一部分，有$\xi_0^{m+n-1} = \xi_0^{m-1} \vee T^{-m} \xi_0^{n-1}$，所以由@eq:kse-subadditive和@thm:kse-entropy-rules的第6部分得$a_{m+n} \le a_m + a_n$。再由Fekete引理（@lem:bkh-fekete）得到极限。

对第二部分，令$b_0 = H(\xi)$，$b_n = H(\xi \mid \xi_1^n)$。由@thm:kse-entropy-rules的第7部分，数列$b_n$递减到$H(\xi \mid \xi_1^\infty)$。由链式法则@eq:kse-chain得
$$ a_n = H(\xi_1^{n-1}) + H(\xi \mid \xi_1^{n-1}) = a_{n-1} + b_{n-1} , \qquad \text{so} \qquad a_n = b_0 + b_1 + \dots + b_{n-1} . $$ {#eq:kse-increments}
所以$\frac{a_n}{n}$是前$n$个数$b_j$的平均值，它的极限与$b_n$的极限相同。

对第3部分，由@thm:kse-entropy-rules的第3部分和链式法则得$H(\xi_0^{n-1}) \le H(\eta_0^{n-1}) + H(\xi_0^{n-1} \mid \eta_0^{n-1})$。由链式法则和第4部分，最后一项至多为$\sum_{j < n} H(T^{-j}\xi \mid T^{-j}\eta) = n H(\xi \mid \eta)$。两边除以$n$。
:::

由于$b_n$减小，$b_{n-1} \le \frac{a_n}{n}$。因此，条件熵是对相同符号数量的更好界限。

::: example ex:kse-rate (马尔可夫移位的熵率)
取@ex:mps-markov的马尔可夫移位，其转移矩阵的行为$(0.9, 0.1)$和$(0.5, 0.5)$，并按$x_0$划分。一个符号有$H(\frac56, \frac16) = 0.6500$比特。两个符号有$1.2075$比特，所以$b_1 = 0.5575$比特。@cor:kse-markov表明，之后所有的$b_n$都等于此值。平均值$\frac{a_n}{n} = 0.5575 + \frac{0.0925}{n}$需取$n = 93$，才能落在$0.001$比特以内（@fig:kse-rate）。
:::

::: figure fig:kse-rate {fig=n16-kse-rate width=0.8}
@ex:kse-rate的马尔可夫移位。平均值$\frac1n H(\xi_0^{n-1})$下降得很慢，条件熵$H(\xi \mid \xi_1^{n-1})$从$n = 2$起就已经达到极限。
:::

::: definition def:kse-entropy (系统的熵)
一个系统的**熵** $(X, \mathcal{B}, \mu, T)$ 是
$$ h_\mu(T) = \sup_\xi h_\mu(T, \xi) , $$
其中$\xi$遍历$X$的所有有限划分。它也称为柯尔莫哥洛夫-辛奈熵。$\infty$这个值也是可能的。
:::

熵有限的可数划分取上确界，值也相同。事实上，设$\xi = \{ A_1, A_2, \dots \}$，并设$\xi^{(k)}$的单元为$A_1, \dots, A_k$以及其余单元的并。σ-代数$\sigma(\xi^{(k)})$递增并生成$\sigma(\xi)$。所以由@thm:kse-entropy-rules的第5和第7部分得$H(\xi \mid \xi^{(k)}) \to 0$，并且$h_\mu(T, \xi) \le h_\mu(T, \xi^{(k)}) + H(\xi \mid \xi^{(k)})$。

::: proposition prop:kse-invariant (因子与同构系统)
设$(Y, \mathcal{C}, \nu, S)$是$(X, \mathcal{B}, \mu, T)$的因子。则$h_\nu(S) \le h_\mu(T)$。同构的系统熵相同。
:::

::: proof
设$\varphi : X \to Y$为因子映射，设$\eta$是$Y$的一个有限划分。则$\xi = \varphi^{-1}\eta$是$X$的一个划分。除去零测集，有$T^{-j}\varphi^{-1}B = \varphi^{-1}S^{-j}B$，因此$\xi_0^{n-1} = \varphi^{-1}(\eta_0^{n-1})$。由于$\varphi$把$\mu$映到$\nu$，两个连接的熵相同，故$h_\nu(S, \eta) = h_\mu(T, \xi) \le h_\mu(T)$。同构的系统互为因子。
:::

对于有限个符号的双边伯努利移位，逆命题成立。这是奥尔斯坦在第九章中的定理。对单边移位，该命题不成立：权重$(\frac14, \frac14, \frac14, \frac14)$和$(\frac12, \frac18, \frac18, \frac18, \frac18)$都产生$2$比特，但每点在第一个移位中有$4$个原像，在第二个移位中有$5$个原像。

::: check chk:kse-entropy
1. 恒等映射的熵是多少？
2. 对于一个系统，有$H(\xi_0^{0}) = 1$和$H(\xi_0^{1}) = 1.4$比特。由$a_1$、$a_2$、$b_1$分别能得到的$h_\mu(T, \xi)$的最佳上界是什么？
3. 设$\xi$及其所有原像$T^{-j}\xi$相互独立。那么$h_\mu(T, \xi)$是多少？
:::
