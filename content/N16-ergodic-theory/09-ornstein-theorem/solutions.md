---
title: 答案与解法
---

## 自我检测

::: answer chk:orn-opening
1. 第二个平移。其常见符号的词$ooo$的概率为$\frac18$。在第一个平移中，每个长度为$3$的词的概率为$\frac1{64}$。
2. 法则$(\frac12, \frac14, \frac14)$的熵为$\frac12 \cdot 1 + \frac12 \cdot 2 = \frac32$比特。
3. 它们的熵分别是$\log 2$和$\log 4$，而熵是不变量（@prop:kse-invariant）。
:::

::: answer chk:orn-isomorphism
1. 是的。令 $s(x, y) = (y, x)$。由 $e = \lfloor 2y \rfloor$可知 $B^{-1}(x, y) = (\frac{x + e}{2}, 2y - e) = sBs(x, y)$。所以 $s$是从 $B$到 $B^{-1}$的同构。
2. 对每个集合，都存在一个零测集，使得集合之间的关系在此零测集上失效。可数多个零测集的并仍是零测集。但$\mathcal{C}$中所有集合的并可能覆盖整个空间。
3. 不。$\varphi$是因子映射：给定$z_0$，对$-n \le i < n$的取值$z_i + z_{i+1} \bmod 2$和对$-n \le i \le n$的取值$z_i$互相决定，所以像中所有词的概率相同。但$z$和所有比特都改变的文本有相同的像。全体比特取反保持测度，所以每个测度为$1$的集合都包含这样一对。因此，$\varphi$在任何测度为$1$的集合上都不是一一映射。
:::

::: answer chk:orn-meshalkin
1. 只有$y_7$。位于$4$位的比特移到搭档$7$，且$y_7$由$01$变为$11$。
2. 如果下一个括号是右括号，伙伴位于$i + 1$，概率为$\frac12$。如果接下来三个类型依次是左括号、右括号、右括号，则伙伴恰好位于$i + 3$，概率为$\frac18$。
3. 那么两个符号$y_j$和$y_{j'}$会共享一位。它们不会相互独立，图像分布就不是乘积分布。
:::

::: answer chk:orn-codes
1. 是的，使用窗口$3$和$f(x_{-3}, \dots, x_3) = x_3$。其逆映射是$x_i \mapsto x_{i-3}$，同样使用窗口$3$。
2. 它是$\frac12(\frac14 + 0 + \frac14) = \frac14$。
3. 设$\delta$为距离。由@prop:orn-dbar-entropy取$k = 2$得$\log 2 - 0 \le H(\delta, 1 - \delta)$。对$\delta \ne \frac12$，右边小于$\log 2$。所以$\delta = \frac12$。
:::

::: answer chk:orn-joinings
1. 它只有一个元素，即位于$X \times Y$唯一一点上的质点。
2. 乘积$\mu \times \mu$，以及$T^k$的图像上关于$k \ge 0$的测度$\lambda_{T^k}$。它们不同：若$k < l$时$\lambda_{T^k} = \lambda_{T^l}$，则$T^l = T^k$几乎处处成立，因而$T^{l-k} = \mathrm{id}$几乎处处成立，因为$T^k$保持$\mu$。由于没有原子，存在集合$E$，其测度严格介于$0$与$\frac{1}{l-k}$之间。$0 \le j < l - k$时$T^{-j}E$的并集是不变集，其测度严格介于$0$与$1$之间，所以$T$不是遍历的。
3. 配对$(x_i, y_i)$相互独立，服从分布$(0.45, 0.45, 0.05, 0.05)$。所以熵为$1 + H(0.9, 0.1) = 1.469$比特。
:::

::: answer chk:orn-sinai
1. 对所有$r$属于$(0, 1)$。熵$H(r, 1 - r)$至多为$\log 2$，而按$x_0$的划分的熵为$\log 2$，所以第1部分适用。
2. 对于有限字母表，词$(x_{-n}, \dots, x_n, y_0)$只有有限多个。所以集合$\{ y_0 \ne f(x_{-n}, \dots, x_n) \}$是有限多个圆柱集的并，既开又闭。步骤3中$J$的紧性也需要有限字母表。
3. 只有单符号的移位，因为因子的熵至多为$0$。
:::

::: answer chk:orn-ornstein
1. 是的。$(\frac12, \frac12)$的移位的平方等于比特对的移位，依据@exr:orn-square。这不需要奥恩斯坦定理。
2. 交换两个坐标的映射是与移位可交换的同胚。它把$\mu$和$\nu$的连接变为$\nu$和$\mu$的连接，并把不变集变为不变集。
3. 不对。@chk:orn-isomorphism的映射$z_i + z_{i+1} \bmod 2$是二对一的，而两边都是$(\frac12, \frac12)$的移位。如果这个因子是伯努利移位，定理说明存在另一个映射是同构。
:::

::: answer chk:orn-k
1. 不对，它没有混合（@thm:wmx-mixing-examples），所以@thm:orn-k-mixing将其排除。
2. 由满足$t$位于长度为$\frac12$的弧内的数对$(z, t)$组成的集合。它的划分只看到旋转，而旋转的熵为$0$。
3. 第三部分。这里对所有$n$都有$T^{-n}\mathcal{B} = \mathcal{B}$，因为$T$可逆，交集是$\mathcal{B}$。
:::

::: answer chk:orn-computing
1. 符号$y_j$只依赖于$x_j$和位置$j$之前的括号。回溯时，左括号的比特放在它的配对右括号处，而这个右括号在后面。所以回溯是从右往左读的。
2. 对于$n = 1$，块就是单个符号。由@prop:orn-dbar-iid的证明，最省开销的耦合满足$\mathbb{P}(x_0 \ne y_0) = d_{TV}$。
3. 那么所有块的分布相同，所以过程是同一个。
:::

## 解答

::: solution exr:orn-two-three
熵能区分它们：$\log 2$和$\log 3$。遍历性、混合性以及算子$U_T$在酉变换下的等价类都不能。由@thm:kpm-lebesgue，两者都具有可数勒贝格谱。
:::

::: solution exr:orn-six
例如$(\frac12, \frac14, \frac1{16}, \frac1{16}, \frac1{16}, \frac1{16})$。以比特计的熵是$\frac12 \cdot 1 + \frac14 \cdot 2 + 4 \cdot \frac1{16} \cdot 4 = 2$。
:::

::: solution exr:orn-spectral
设$\varphi : X' \to Y'$是同构，且对$f \in L^2(\nu)$有$Wf = f \circ \varphi$。由于$\varphi_*\mu = \nu$，$W$保持范数。它是满射，因为$g \in L^2(\mu)$是$g \circ \varphi^{-1}$的像。所以$W$是酉算子。最后$W U_S f = f \circ S \circ \varphi = f \circ \varphi \circ T = U_T W f$。
:::

::: solution exr:orn-six-brackets
配对是$(2, 3)$、$(4, 5)$和$(1, 6)$。因此$y = o \; o \; 01 \; o \; 00 \; 11$。回溯：位置$6$处的右括号的比特是$11$。它自己的比特是第二个，它的配对位置$1$得到第一个比特。同样，$01$把比特$0$给位置$2$，把比特$1$给位置$3$，而$00$把$0$给位置$4$和$5$。这就是文本$(1 \; (0 \; )1 \; (0 \; )0 \; )1$。
:::

::: solution exr:orn-product
设$p$是$A$上的分布，$q$是$B$上的分布。映射$((x_i), (y_i)) \mapsto ((x_i, y_i))$是从$A^{\mathbb{Z}} \times B^{\mathbb{Z}}$到$(A \times B)^{\mathbb{Z}}$的双射。它在两个方向上都是可测的，因为一边的每个符号都是另一边两个文本各一个符号的函数。它与移位可交换。在位置$i \in F$处数对为$(a_i, b_i)$的圆柱集，在两边的测度都是$\prod_{i \in F} p(a_i)q(b_i)$。所以两个测度相同。对于两个公平硬币，分布为$(\frac14, \frac14, \frac14, \frac14)$。
:::

::: solution exr:orn-square
设$q = p^n$为$A^n$上的乘积分布。映射$\varphi(x)_i = (x_{in}, x_{in+1}, \dots, x_{in+n-1})$是从$A^{\mathbb{Z}}$到$(A^n)^{\mathbb{Z}}$的双射，且在两个方向上可测。不同$i$的块使用不同的位置，所以相互独立，各自服从$q$。我们有$\varphi(\sigma^n x)_i = \varphi(x)_{i+1}$。所以$\varphi$是到$p^n$的移位的同构。它的熵为$H(p^n) = nH(p)$，与@prop:kse-rules的第1部分一致。
:::

::: solution exr:orn-triangle
设$\lambda_1$是$\mu$与$\nu$的最佳连接，设$\lambda_2$是$\nu$与$\rho$的连接。设$K = A^{\mathbb{Z}}$。我们把文本编码成实数。设$A = \{0, \dots, k - 1\}$，并设$i_1, i_2, \dots$是$\mathbb{Z}$中所有位置的一个排列。数$\sum_{j \ge 1} x_{i_j}(k + 1)^{-j}$在$k + 1$进制下的数字是$x_{i_1}, x_{i_2}, \dots$。数字$k$从不出现，所以不同文本得到不同的数。该映射连续，所以是从$K$到$\mathbb{R}$中紧集的同胚。因此由@thm:cexp-regular-exists，存在正则条件分布：$\lambda_1$，$x$在给定$y$时的分布为$\kappa_1(y, dx)$；$\lambda_2$，$z$在给定$y$时的分布为$\kappa_2(y, dz)$。

设$\tau$是$K^3$上的概率，并满足
$$ \int f \, d\tau = \int_K \int_K \int_K f(x, y, z) \, \kappa_1(y, dx) \, \kappa_2(y, dz) \, \nu(dy) . $$
由@thm:cexp-disintegration，数对$(x, y)$在$\tau$下的分布是$\lambda_1$，数对$(y, z)$的分布是$\lambda_2$。

设$S$是三个文本上的移位，并设$\tau_n = \frac1n \sum_{k<n} S^k_*\tau$。由于$\lambda_1$和$\lambda_2$不变，数对$(x, y)$和$(y, z)$在每个$\tau_n$下的分布都是$\lambda_1$和$\lambda_2$。由紧性，子列弱收敛到一个测度$\bar\tau$。它的数对分布相同。它是不变的，因为对每个集合，$\tau_n$和$S_*\tau_n$相差至多$\frac2n$。所以$(x, z)$在$\bar\tau$下的分布是$\bar d(\mu, \rho)$定义中的测度之一，并且
$$ \bar d(\mu, \rho) \le \bar\tau \{ x_0 \ne z_0 \} \le \bar\tau \{ x_0 \ne y_0 \} + \bar\tau \{ y_0 \ne z_0 \} = \bar d(\mu, \nu) + \bar d(\nu, \rho) . $$
:::

::: solution exr:orn-inverse
从右往左读片段，用一个空栈。遇到右括号$(b, b')$时，写出$)b'$，把$b$压入栈。遇到符号$o$时，从栈顶取出比特$b$并写出$(b$。若栈为空，就写出一个比特未知的左括号。

栈中存放已读、但还没有配对的右括号的第一个比特，最左边的在栈顶。位置$i$处左括号的配对，是$i$右边第一个没有被中间的括号用掉的右括号。这就是栈顶的那个。所以规则是对的。未知比特是那些配对位置在片段之后的左括号的比特。所有右括号的比特都已知。函数`Decode`执行的就是这一步。
:::

::: solution exr:orn-graph
对$B \in \mathcal{B}$和$C \in \mathcal{C}$，集合$B \times C$与$(B \cap \varphi^{-1}C) \times Y$相差一个$\lambda$零测集，因为$y = \varphi(x)$几乎必然成立。所以
$$ \lambda(B \times C) = \lambda((B \cap \varphi^{-1}C) \times Y) = \mu(B \cap \varphi^{-1}C) = \lambda_\varphi(B \times C) . $$
矩形构成一个π系，它生成乘积σ-代数，所以由@thm:salg-uniqueness得$\lambda = \lambda_\varphi$。取$B = X$，得到$\nu(C) = \mu(\varphi^{-1}C)$。

由于$\lambda$不变，数对$(Tx, Sy)$的分布也是$\lambda$。所以$Sy = \varphi(Tx)$几乎必然成立。另外$Sy = S\varphi(x)$也几乎必然成立。因此对$\mu$几乎每个$x$，都有$\varphi(Tx) = S\varphi(x)$。在标准空间上，由@def:mps-factor之后的正文，这就足以得到因子映射。

若还满足$x = \psi(y)$，则对几乎每个$x$有$\psi(\varphi(x)) = x$。所以$\varphi$在测度为$1$的集合上是一对一的。由@def:orn-isomorphism之后的正文，它在某个测度为$1$的集合上是同构，并且其逆是几乎处处成立的$\psi$。
:::

::: solution exr:orn-one-sided
设$P = p^{\mathbb{N}}$和$Q = q^{\mathbb{N}}$是单侧文本上的测度。假设$\varphi : X' \to Y'$是同构，逆为$\psi$。设$N$是$X'$的补集。文本$x$有四个原像$ax$，其中$a \in A$。满足$ax \in N$的所有$x$组成的集合，测度为$P(N \cap [a]) / p(a) = 0$。所以对几乎每个$x$，点$x$及其四个原像都在$X'$中。同样，对$Q$几乎每个$y$，点$y$及其五个原像都在$Y'$中。由于$\varphi_*P = Q$，存在一个$x$，使它对$x$满足第一个条件，对$y = \varphi(x)$满足第二个条件。

若$\sigma x' = x$，则$\sigma\varphi(x') = \varphi(x) = y$。所以$\varphi$把$x$的原像映入$y$的原像。同样，$\psi$把$y$的原像映入$x$的原像，因为在$Y'$上有$\psi\sigma = \sigma\psi$。这两个映射互逆。所以含四个元素的集合与含五个元素的集合之间存在双射，矛盾。
:::

::: solution exr:orn-algebra
*若$\Phi$是满射的。* 让$B_1, B_2, \dots$生成$\mathcal{B}$，并分离$X$的点。对每个$i$，存在一个$C_i \in \mathcal{C}$满足$\Phi[C_i] = [B_i]$，因此$B_i \mathbin{\triangle} \varphi^{-1}C_i$是零测集$N_i$。令$N = \bigcup_i N_i$。令$x, x' \notin N$满足$\varphi(x) = \varphi(x')$。则$x \in B_i$当且仅当$\varphi(x) \in C_i$，且对$x'$也成立。所以$x$和$x'$位于相同的集合$B_i$中，且属于$x = x'$。因此，$\varphi$在$N$之外是一一对应的。根据@def:orn-isomorphism之后的文本，存在一个测度为$1$的集合，在该集合上它是同构的。

*若$\varphi$是同构。* 设$\varphi : X' \to Y'$有可测的逆，并设$\Phi[C] = [\varphi^{-1}C]$。这个映射保持运算和测度，且$\varphi^{-1}S^{-1}C$与$T^{-1}\varphi^{-1}C$在零测集上一致。对$B \in \mathcal{B}$，集合$C = \varphi(B \cap X')$是$B \cap X'$在可测映射$\varphi^{-1} : Y' \to X'$下的原像。因此$C \in \mathcal{C}$，且$\varphi^{-1}C = B \cap X'$。故$\Phi[C] = [B]$，且$\Phi$是满射。
:::

::: solution exr:orn-rotations
令$\theta(t) = (2t, 3t)$从圆周$\mathbb{T}$到$\mathbb{T}^2$，并设$\lambda = \theta_*m$。我们有$\theta(t + \gamma) = \theta(t) + (2\gamma, 3\gamma)$。因此$\theta$是从旋转$\gamma$到$\mathbb{T}^2$的因子映射，其中$\lambda$，并且是两个旋转的乘积。映射$t \mapsto 2t$和$t \mapsto 3t$保持$m$，所以$\lambda$是连接。遍历的系统的因子是遍历的，因此$\lambda$是遍历的。

这不是乘积：$e^{2\pi i(3u - 2v)}$关于$\lambda$的积分是$1$，因为$3 \cdot 2t = 2 \cdot 3t$，而乘积的积分是$0$。它也不是$u$上的图像。点$t$和$t + \frac12$给出相同的$u = 2t$，却给出两个不同的值$v = 3t$和$3t + \frac12$。如果$v = \varphi(u)$对几乎每个$t$成立，那么对几乎每个$t$，它会同时在$t$和$t + \frac12$处成立，这是矛盾的。对于$v$上的图像，同理使用$t$和$t + \frac13$。
:::

::: solution exr:orn-positive
首先，$T$是遍历的。若$E$是不变的，则对$\xi = \{E, E^c\}$，所有联合$\xi_0^{n-1}$都是$\xi$，所以$h_\mu(T, \xi) = 0$。因此$H(\xi) = 0$，且$\mu(E)$为$0$或$1$。

假设$T$不是弱混合的。由@thm:wmx-eigenfunctions可知，存在非常数的特征函数$f$，满足$f \circ T = cf$。因为$T$保持$\mu$，所以$\lvert c \rvert = 1$。函数$\lvert f \rvert$是不变的，因此是常数，可取$\lvert f \rvert = 1$。令$\nu = f_*\mu$，它是单位圆上的测度，在$R(w) = cw$下不变。所以$f$是到由$R$和$\nu$构成的系统的因子映射。

这个因子的熵为$0$。如果$c$不是单位根，则$R$是无理旋转。它只有一个不变概率测度，即均匀测度，所以由@ex:kse-rotation知熵为$0$。如果$c^k = 1$，则$f^k$不变，因而是常数，且$f$至多有$k$个值。于是$R$置换有限多个点，由@exr:kse-permutation知熵为$0$。

由于$f$不是常数，存在一段弧$D$满足$0 < \nu(D) < 1$。将$\xi$分割为$f^{-1}D$及其补集，具有$H(\xi) > 0$。但$h_\mu(T, \xi) = h_\nu(R, \{D, D^c\}) = 0$。这与假设矛盾。

对于最后一个结论，设$\varphi$是到$(Y, \nu, S)$的因子映射，并设$\eta$是$Y$的有限划分，满足$H(\eta) > 0$。划分$\varphi^{-1}\eta$的各单元具有相同的测度，各联合也是如此。因此$h_\nu(S, \eta) = h_\mu(T, \varphi^{-1}\eta) > 0$。
:::

::: solution exr:orn-two-coins
把第二个移位的符号写成比特对$(a, b)$。取前一个比特的映射是到$(\frac12, \frac12)$的移位系统的一个因子映射。反过来不可能，因为$(\frac12, \frac12)$的移位系统的因子至多具有熵$\log 2 < \log 4$（@prop:kse-invariant）。

对$k \in \mathbb{Z}$，令$\varphi_k(a, b)_i = a_i + b_{i+k} \bmod 2$。它与移位可交换。给定文本$b$，其像是文本$a$，其中某些比特按固定规则改变，因此是独立公平比特组成的序列。所以$\varphi_k$是到$(\frac12, \frac12)$的移位系统的因子映射。令$k \ne l$。我们证明$\varphi_k(a, b)$和$\varphi_l(a, b)$相互独立。对$\lvert i \rvert \le n$，比特$a_i + b_{i+k}$和$a_i + b_{i+l}$是若干独立公平比特的和。它们的任何非空集合之和都不恒等于$0$。事实上，让$i$遍历这样的位置：两个比特中至少有一个属于该集合。这个和不能含有比特$a_i$，所以对每个这样的$i$，两个比特都属于该集合，于是这个和就是$b_{i+k} + b_{i+l}$的和。对这样的$i$中最大的一个，比特$b_{i + \max(k, l)}$只出现一次，所以这个和不是常数。因此这些比特的每个非空和都是公平的，因而有限多个比特上的分布律的一切特征函数除平凡者外都为零。所以分布律是均匀的，这些比特相互独立。如果对应于$k$和$l$的σ-代数在零测集意义下相同，那么各自的每个集合都与自身独立，测度只能是$0$或$1$。但对于像在位置$0$处取比特$0$的集合，这不成立。
:::

::: solution exr:orn-k-order
对$k$用归纳法。当$k = 1$时，无需证明，并把“$1$阶混合”视为一个真命题。设命题对$k - 1$成立，并设$A_1, \dots, A_k \in \mathcal{B}$和$\varepsilon > 0$。由@lem:indep-approximation，存在$m$和集合$A'_2, \dots, A'_k \in T^m\mathcal{K}$，满足$\mu(A_i \mathbin{\triangle} A'_i) < \varepsilon$。如果把每个$A_i$换成$A'_i$，命题两边变化都至多为$k\varepsilon$。所以可设$A_i \in T^m\mathcal{K}$对所有$i \ge 2$成立。

设$n_2 < n_3 < \dots < n_k$且$n_2 \ge m$，并设$C = T^{-n_2}A_2 \cap \dots \cap T^{-n_k}A_k$。由于$T^{-1}\mathcal{K} \subseteq \mathcal{K}$，这些集合都在$T^{m - n_2}\mathcal{K} = \mathcal{G}_{n_2 - m}$中，$C$也在其中。同@eq:orn-k-bound一样，
$$ \lvert \mu(A_1 \cap C) - \mu(A_1)\mu(C) \rvert \le \lVert \mathbb{E}[1_{A_1} \mid \mathcal{G}_{n_2 - m}] - \mu(A_1) \rVert_1 , $$
并随$n_2 \to \infty$趋于$0$。由于$T$保持$\mu$，我们有$\mu(C) = \mu(A_2 \cap T^{-(n_3 - n_2)}A_3 \cap \dots \cap T^{-(n_k - n_2)}A_k)$。这些时间的间隔是最初那些时间的间隔，所以由归纳法得$\mu(C) \to \mu(A_2) \cdots \mu(A_k)$。这就证明了结论。
:::

::: solution exr:orn-roots
若$H(p) = 0$，空间只有一个点，且$R = \sigma$。设$H(p) > 0$和$A$有$k$个符号。由$(1 - s)\delta + s \cdot \text{uniform}$给出的$k$个符号上的分布律，其熵从$0$连续变到$\log k \ge H(p)$。所以存在概率全为正的分布律$r$，满足$H(r) = \frac1n H(p)$。

设$X$是$r$的文本空间。由@exr:orn-square，系统$(X, r^{\mathbb{Z}}, \sigma^n)$同构于$r^n$的移位系统，其熵为$H(p)$。由@thm:orn-ornstein，存在从$(X, r^{\mathbb{Z}}, \sigma^n)$到$p$的移位系统的同构$\varphi : X' \to Y'$。设$X'' = \bigcap_{j \in \mathbb{Z}} \sigma^{-j}X'$。这个集合的测度为$1$，且$\sigma X'' = X''$。在测度同样为$1$的$Y'' = \varphi(X'')$上，令$R = \varphi \circ \sigma \circ \varphi^{-1}$。这是$Y''$的双射，两个方向都可测，并且保持$p^{\mathbb{Z}}$。在$Y''$上有$R^n = \varphi \circ \sigma^n \circ \varphi^{-1} = \sigma$。
:::

::: solution exr:orn-finitary
*第1部分。* 如果$0$处的括号是开括号，则由$x_0$可知$y_0 = o$。所以$W = 0$。如果它是与$i < 0$配对的闭括号，$i, \dots, 0$处的类型显示其配对，而$i$和$0$处的比特给出$y_0$。窗口更小时，$y_0$的第一个比特无法确定，因为给定窗口后它是公平的。所以$W = \lvert i \rvert$。由@lem:orn-open，对$n \ge 1$有$\mathbb{P}(W > n) = \frac12 u_n$。反过来，在闭括号处由$y_0$可知$x_0$；在开括号处则需要$j > 0$处的配对。所以$W = j$，分布律相同。均值为$\sum_{n \ge 0} \mathbb{P}(W > n)$。由于$u_n$约为$\sqrt{2/(\pi n)}$，总和为无穷大。

*第2部分。* 若对几乎每个显示$w$的$x'$，都有$\varphi(x')_0 = b$，则说在位置$\lvert i \rvert \le n$上的词$w$为$\varphi$*决定*了值$b$。因此，$\varphi$是有限可定的，当且仅当几乎每个$x$都显示一个起决定作用的词。设$\varphi$从$A^{\mathbb{Z}}$到$B^{\mathbb{Z}}$，$\psi$从$B^{\mathbb{Z}}$到$C^{\mathbb{Z}}$，二者都是有限可定的。对几乎每个$x$，文本$y = \varphi(x)$在位置$\lvert i \rvert \le n$上显示一个词$w$，它为$\psi$决定值$c$。对每个这样的$i$，文本$\sigma^i x$显示一个为$y_i$起决定作用的词。所有这些词都落在$x$的一个有限窗口$\lvert i \rvert \le N$内。设$x'$在这个窗口上与$x$一致。对几乎所有这些$x'$，文本$\varphi(x')$显示$w$。显示$w$而$\psi$在$0$处不给出$c$的文本集合是$\varphi_*\mu$-零测集。所以对几乎所有这些$x'$有$\psi(\varphi(x'))_0 = c$。因此$\psi \circ \varphi$是有限可定的。对于乘积$\varphi_1 \times \varphi_2$，取两个窗口中较大的一个。

*第3部分。* 取梅沙尔金码与自身的乘积。由@exr:orn-product，它从$4 \cdot 4 = 16$个符号上的均匀分布律的移位系统到$q \times q$的移位系统，其中$q = (\frac12, \frac18, \frac18, \frac18, \frac18)$。这个分布律有$25$个符号：一个概率为$\frac14$，八个概率为$\frac1{16}$，十六个概率为$\frac1{64}$。由第2部分，这个映射及其逆都是有限可定的。
:::

::: solution exr:orn-million
对码包运行测试`TestFrequencies`时使用固定种子$1$。在长度为$3$的全部$999998$个$998526$个词中，所有比特都已知。频率与其概率之差的最大值为$0.00036$。词$ooo$的频率是$0.12479$，其概率为$0.125$。

这个大小正常吗？两个词$ooo$在距离$1$处重叠的概率是$\frac1{16}$，在距离$2$处重叠的概率是$\frac1{32}$。因此，每个位置上这两个词重叠数的方差约为$\frac18 \cdot \frac78 + 2(\frac1{16} - \frac1{64}) + 2(\frac1{32} - \frac1{64}) = \frac{15}{64}$。对于$10^6$个位置，频率的标准差是$\sqrt{15/64} \cdot 10^{-3}$，约为$0.00048$。差值$0.00021$小于它的一半。
:::

::: solution exr:orn-trans
```lean
import Mathlib.Dynamics.Ergodic.MeasurePreserving

open MeasureTheory

/-- Two maps that preserve the measures, are inverse to each other almost
everywhere and commute with the systems `T` and `S` almost everywhere. -/
def IsoSystems {X Y : Type*} [MeasurableSpace X] [MeasurableSpace Y]
    (μ : Measure X) (T : X → X) (ν : Measure Y) (S : Y → Y) : Prop :=
  ∃ (f : X → Y) (g : Y → X), MeasurePreserving f μ ν ∧ MeasurePreserving g ν μ ∧
    (∀ᵐ x ∂μ, g (f x) = x) ∧ (∀ᵐ y ∂ν, f (g y) = y) ∧ ∀ᵐ x ∂μ, f (T x) = S (f x)

theorem IsoSystems.trans {X Y Z : Type*} [MeasurableSpace X]
    [MeasurableSpace Y] [MeasurableSpace Z] {μ : Measure X} {ν : Measure Y}
    {ρ : Measure Z} {T : X → X} {S : Y → Y} {R : Z → Z}
    (h₁ : IsoSystems μ T ν S) (h₂ : IsoSystems ν S ρ R) : IsoSystems μ T ρ R := by
  obtain ⟨f, g, hf, hg, hgf, hfg, hT⟩ := h₁
  obtain ⟨f', g', hf', hg', hgf', hfg', hS⟩ := h₂
  refine ⟨f' ∘ f, g ∘ g', hf'.comp hf, hg.comp hg', ?_, ?_, ?_⟩
  · filter_upwards [hgf, hf.quasiMeasurePreserving.ae hgf'] with x h h'
    simp [h', h]
  · filter_upwards [hfg', hg'.quasiMeasurePreserving.ae hfg] with z h h'
    simp [h', h]
  · filter_upwards [hT, hf.quasiMeasurePreserving.ae hS] with x h h'
    simp [h, h']
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。若$f, g$属于第一个同构，而$f', g'$属于第二个，则新的映射为$f' \circ f$和$g \circ g'$。几乎对每一个$y$成立的关系，在$y = f(x)$处对几乎每一个$x$也成立，因为$f$保持了测度。
:::
