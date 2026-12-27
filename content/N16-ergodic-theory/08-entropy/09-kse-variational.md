---
title: 变分原理
---

设$X$为紧度量空间，$T : X \to X$为连续映射。则$T$具有两种熵。拓扑熵$h(T)$of@def:chao-entropy计数轨道，无需测度。对每个$\mu \in M(X, T)$，存在一个数$h_\mu(T)$。它可能远小于$h(T)$，因为测度可能忽略大部分轨道。

回想一下，$s(n, \varepsilon)$是$(n, \varepsilon)$-分离集$E$的最大大小：对于$E$中的任意两点$x \neq y$，存在$j < n$，使得$d(T^j x, T^j y) \ge \varepsilon$成立。$\frac1n \log s(n, \varepsilon)$关于$n \to \infty$的上极限随着$\varepsilon \to 0$趋近于$h(T)$。

::: theorem thm:kse-variational (变分原理)
设$T : X \to X$是紧度量空间上的连续映射。则
$$ h(T) = \sup \{ h_\mu(T) : \mu \in M(X, T) \} . $$ {#eq:kse-variational}
这是**熵的变分原理**。
:::

::: proof
没有任何测度的熵能超过$h(T)$。设$\mu \in M(X, T)$，设$\xi = \{ A_1, \dots, A_k \}$为一个有限的博雷尔集划分。由@thm:rmk-regular可知，存在紧集$K_i \subseteq A_i$，使得$K_0 = X \setminus (K_1 \cup \dots \cup K_k)$具有$\mu(K_0) \log k \le 1$。设$\eta = \{ K_0, K_1, \dots, K_k \}$。包含$i \ge 1$的胞腔$K_i$位于$A_i$中，因此只有$K_0$对$H(\xi \mid \eta)$有贡献。由@thm:kse-entropy-rules的第一部分可知，该熵至多为$\mu(K_0) \log k \le 1$。

集合$U_i = K_0 \cup K_i$与$1 \le i \le k$是开集，因为它们的补集是有限个紧集的并。它们覆盖$X$。设$\varepsilon$是该覆盖的勒贝格数（@thm:cpt-lebesgue-number）：每个半径为$\varepsilon$的开球都包含在某个$U_i$中，因此至多与$\eta$的两个胞腔相交。设$E$为$(n, \varepsilon)$-分离集，大小为$s(n, \varepsilon)$。由于$E$不能再增大，对每个$x$，存在$y \in E$，使得对所有$j < n$都有$d(T^j x, T^j y) < \varepsilon$。对于固定的$y$，这些点$x$至多位于$\eta_0^{n-1}$的$2^n$个胞腔中。因此$\eta_0^{n-1}$最多有$2^n s(n, \varepsilon)$个非空胞腔，且
$$ h_\mu(T, \xi) \le h_\mu(T, \eta) + 1 \le \log 2 + h(T) + 1 . $$ {#eq:kse-goodwyn}
因此，对每个映射$T$和每个$\mu \in M(X, T)$，都有$h_\mu(T) \le h(T) + \log 2 + 1$。将此用于$T^m$。对$T^m$的$(n, \varepsilon)$-分离集也是$T$的$(mn, \varepsilon)$-分离集，所以$h(T^m) \le m \, h(T)$。结合@prop:kse-rules的第一部分，得到$m \, h_\mu(T) = h_\mu(T^m) \le m \, h(T) + \log 2 + 1$。除以$m$，并令$m \to \infty$。

有些测度接近$h(T)$。设$\varepsilon > 0$。我们找到一个$\mu \in M(X, T)$，满足$h_\mu(T) \ge \limsup_n \frac1n \log s(n, \varepsilon)$，这就够了。设$E_n$是大小为$s(n, \varepsilon)$的$(n, \varepsilon)$-分离集。设$\nu_n$给$E_n$中每个点分配相同的质量，并令
$$ \mu_n = \frac1n \sum_{i=0}^{n-1} T^i_* \nu_n . $$ {#eq:kse-misiurewicz-measure}
选取整数$n_1 < n_2 < \dots$，使得$\frac1n \log s(n, \varepsilon)$沿这些整数趋向上极限，且$\mu_{n_l}$弱收敛于一个概率测度$\mu$。由@thm:wconv-prokhorov可知这是可能的。对$f \in C(X)$，$f \circ T$与$f$关于$\mu_n$的积分之差至多为$\frac2n \lVert f \rVert_\infty$。因此$\mu$不变（@prop:uqe-integrals）。

接下来我们需要一个有限划分$\xi$，划分为直径小于$\varepsilon$的集合，且这些集合的边界对$\mu$都是零测集。对于一点$x$，半径为$t$的球的边界位于球面$\{ d(x, \cdot) = t \}$上。这些球面互不相交，因此只有可数多个具有正测度。对每个$x$选取一个半径$t < \frac\varepsilon2$，使得对应球面的测度为$0$。有限多个这样的球覆盖$X$，我们通过从每个球中去掉前面的球来使其互不相交。设$\xi$有$k$个单元。

$\xi_0^{n-1}$的同一单元中的两点，在所有时刻$j < n$的距离都小于$\varepsilon$。因此一个单元至多包含$E_n$中的一个点，且$H_{\nu_n}(\xi_0^{n-1}) = \log s(n, \varepsilon)$。下标表示熵是对哪个测度取的。

固定$q \ge 1$，设$n > q$。对每个满足$0 \le i < q$的$i$，用长度为$q$的块覆盖时间$0, \dots, n - 1$，这些块从$i, i + q, i + 2q, \dots$开始，位于$[0, n)$内。最多剩下$2q$个时刻，每个时刻至多增加$\log k$。由@eq:kse-subadditive得
$$ \log s(n, \varepsilon) = H_{\nu_n}(\xi_0^{n-1}) \le \sum_{r} H_{\nu_n}\big( T^{-(i + rq)} \xi_0^{q-1} \big) + 2q \log k , $$
其中求和遍历各块（@fig:kse-tiling）。对$\nu_n$，$T^{-p}\xi_0^{q-1}$的熵等于对$T^p_* \nu_n$，$\xi_0^{q-1}$的熵。对$i = 0, \dots, q - 1$将这些不等式相加。每个$p \le n - q$恰好是一个块的起点。所以
$$ q \log s(n, \varepsilon) \le \sum_{p=0}^{n-1} H_{T^p_* \nu_n}(\xi_0^{q-1}) + 2q^2 \log k \le n \, H_{\mu_n}(\xi_0^{q-1}) + 2q^2 \log k . $$ {#eq:kse-tiling}
最后一步成立，因为$\phi$是凹函数，而$\mu_n$是测度$T^p_* \nu_n$的平均值。

除以$qn$，令$n = n_l$趋于无穷。对$\xi_0^{q-1}$的某个单元，其边界位于集合$T^{-j}(\partial A)$（$A \in \xi$，$j < q$）的并中。这些集合对不变测度$\mu$是零测集。因此由@thm:wconv-portmanteau，对每个单元$C$，$\mu_{n_l}(C) \to \mu(C)$，且
$$ \limsup_n \frac1n \log s(n, \varepsilon) \le \frac1q H_\mu(\xi_0^{q-1}) . $$
现在令 $q \to \infty$。右边趋于 $h_\mu(T, \xi) \le h_\mu(T)$。
:::

::: figure fig:kse-tiling {fig=n16-kse-tiling width=0.85}
对$n = 23$，时刻$0, \dots, n - 1$以及长度为$q = 5$的块，对每个起点$i$。剩余的点是未被任何块覆盖的时刻。每个时刻$p \le n - q$都是某一行中一个块的起点。
:::

::: definition def:kse-maximal-entropy (熵最大的测度)
满足$h_\mu(T) = h(T)$的测度$\mu \in M(X, T)$是一个**熵最大的测度**。
:::

上确界不一定被取到。

::: example ex:kse-no-maximum (没有最大熵测度的系统)
对$n \ge 2$，设$X_n$为不含$n$个连续$1$的$0$和$1$序列的集合，赋以直径不超过$1$的度量。设$X$由一个固定点$p$和每个$X_n$的一份副本组成。在$X_n$的每份副本中，将所有距离除以$n$。其中每个点到$p$的距离为$\frac1n$，且$X_n$与$X_m$的副本中满足$n \ne m$的点之间距离为$\frac1n + \frac1m$。则$X$是紧度量空间，各副本上的移位给出连续映射$T$，且$T(p) = p$。

拓扑熵是$\log 2$。取长度为$kn$的词，在位置$n, 2n, \dots, kn$处为$0$，其余位置为自由符号。它们属于$X_n$中的序列，共有$2^{k(n-1)}$个。因此对每个$n$，$h(T) \ge (1 - \frac1n) \log 2$。反之，设$\varepsilon > 0$。满足$\frac1n < \varepsilon$的副本都在以$p$为中心、半径为$\varepsilon$的球内。在其余有限多个副本中，每个副本至多需要$c \, 2^k$个点，使每个轨道在$k$步内与某点$\varepsilon$-接近，其中$c$与$k$无关。因此$h(T) \le \log 2$。

没有测度具有这种熵。设$\nu$不变。若$\nu = \delta_p$，则其熵为$0$。否则对某个$n$，$a = \nu(X_n) > 0$。设$\nu_n$为限制在$X_n$上再除以$a$所得的测度。第一个符号给出$X_n$的一个生成划分，包含两个单元，且至多有$2^n - 1$个长度为$n$的词出现。由@prop:kse-rate得$h_{\nu_n}(T) \le \frac1n \log(2^n - 1) < \log 2$。由@exr:kse-affine与@thm:kse-variational得$h_\nu(T) \le a h_{\nu_n}(T) + (1 - a) \log 2 < \log 2$。
:::

## 有限型移位空间

设$A$为不可约的$0$与$1$矩阵，行指标为$i = 1, \dots, k$。由@def:symb-sft定义的$\Sigma_A$由单侧序列$x$组成，满足对所有$n$都有$A_{x_n x_{n+1}} = 1$。其拓扑熵为$\log \lambda$，其中$\lambda$是$A$的佩龙值（@thm:chao-sft-entropy）。哪个测度具有这个熵？由@thm:man-perron-frobenius用于$A$及其转置，存在向量$r > 0$与$l > 0$，满足$Ar = \lambda r$与$lA = \lambda l$。我们缩放它们使得$\sum_i l_i r_i = 1$，并令
$$ P_{ij} = \frac{A_{ij} r_j}{\lambda r_i} , \qquad \pi_i = l_i r_i . $$ {#eq:kse-parry}
$P$的行和为$1$，因为$Ar = \lambda r$，且$\pi P = \pi$，因为$lA = \lambda l$。

::: definition def:kse-parry (帕里测度)
$\Sigma_A$的**帕里测度**是@eq:kse-parry中$P$和$\pi$的马尔可夫移位的测度。
:::

::: proposition prop:kse-parry (熵最大的测度)
设$A$不可约。帕里测度是$\Sigma_A$上移位的唯一熵最大测度。
:::

::: proof
设$\nu$是$\Sigma_A$上的不变概率，设$\xi$是由$x_0$构成的划分。记$i$和$ij$对应的圆柱测度分别为$\nu(i)$和$\nu(ij)$。由@prop:kse-rate及链式法则
$$ h_\nu(\sigma) = \lim_{n \to \infty} \big( H(\xi_0^n) - H(\xi_0^{n-1}) \big) \le H(\xi_0^1) - H(\xi) = -\sum_{i,j} \nu(ij) \log \frac{\nu(ij)}{\nu(i)} , $$ {#eq:kse-parry-one}
因为差值递减。对每个$i$满足$\nu(i) > 0$，数$\frac{\nu(ij)}{\nu(i)}$构成一个概率向量，且它等于$0$，其中$P_{ij} = 0$。吉布斯不等式（@prop:ldev-gibbs）给出
$$ -\sum_{i,j} \nu(ij) \log \frac{\nu(ij)}{\nu(i)} \le -\sum_{i,j} \nu(ij) \log P_{ij} = \log \lambda + \sum_{i,j} \nu(ij) (\log r_i - \log r_j) = \log \lambda . $$ {#eq:kse-parry-two}
最后一个和是 $0$，因为 $\nu(i) = \sum_j \nu(ij)$，且由于 $\nu$不变，故有 $\nu(j) = \sum_i \nu(ij)$。

现在设 $h_\nu(\sigma) = \log \lambda$。则两个不等式都变为等式。@eq:kse-parry-two中的等式给出 $\nu(ij) = \nu(i) P_{ij}$对所有 $i, j$成立。因此，$\nu(i)$的向量是 $P$的驻点。矩阵 $P$是不可约的，所以这个向量是 $\pi$（@thm:man-perron-frobenius）。@eq:kse-parry-one中的等式说明所有差值相等。差值 $H(\xi_0^n) - H(\xi_0^{n-1})$是 $x_n$在给定 $x_0, \dots, x_{n-1}$条件下的熵，由 @thm:kse-entropy-rules的第4部分可知，$x_n$的条件分布仅依赖于 $x_{n-1}$。因此，$x_0 \dots x_n$的圆柱测度为 $\pi_{x_0} P_{x_0 x_1} \cdots P_{x_{n-1} x_n}$，且 $\nu$是帕里测度。对于帕里测度本身，所有不等式都变为等式。
:::

::: example ex:kse-golden-shift (黄金均值移位)
设$A$的各行为$(1, 1)$和$(1, 0)$：一行中不能有两个1。取$\varphi = \frac{1 + \sqrt 5}{2}$，可得$\lambda = \varphi$和$r = l = (\varphi, 1)$（相差一个因子）。所以$P$的各行为$(\frac1\varphi, \frac{1}{\varphi^2}) = (0.6180, 0.3820)$和$(1, 0)$，且$\pi = (0.7236, 0.2764)$。熵为$\log \varphi = 0.4812$。在$\Sigma_A$上，不变马尔可夫测度的各行为$(p, 1 - p)$和$(1, 0)$，熵为$\frac{H(p, 1 - p)}{2 - p}$。@fig:kse-variational显示了这个函数。
:::

::: figure fig:kse-variational {fig=n16-kse-variational width=0.75}
黄金均值移位上马尔可夫测度的熵。最大值在$p = \frac1\varphi = 0.6180$处取得，为$\log \varphi = 0.4812$，它等于拓扑熵。
:::

::: check chk:kse-variational
1. 在$k$个符号上的全移位的帕里测度及其熵是什么？
2. 圆周绕$\alpha$的旋转，其拓扑熵为$0$（@prop:chao-rotation）。这说明了它的不变测度的什么情况？
3. 在证明的后半部分，我们何时使用$\mu(\partial A) = 0$？
:::
