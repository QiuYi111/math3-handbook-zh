---
title: 增量服从亚高斯分布的过程
---

在@eq:chn-dyadic中，高斯定律只用来处理增量的尾部。因此，我们只关心这些尾部，不涉及别的。

::: definition def:chn-process (具有亚高斯增量的过程) {lean="none: Mathlib has no Orlicz norm"}
设$T$为非空集合，其上定义距离$d$，并设$K > 0$。若随机变量族$(X_t)_{t \in T}$满足以下条件……则称它是关于$d$的、常数为$K$的**具有亚高斯增量的过程**：
$$ \lVert X_s - X_t \rVert_{\psi_2} \le K \, d(s, t) \qquad (s, t \in T) . $$ {#eq:chn-increments}
若每个$X_t$可积，且$\mathbb{E} X_t = 0$，则称该过程是*中心化的*。
:::

若$d(s, t) = 0$，则$X_s = X_t$几乎必然成立。

假设过程是中心化的，考虑$M$对$(s_i, t_i)$，其距离不超过$r$。我们将它们称为长度不超过$r$的*连接*。由@thm:sgv-equivalence$\mathbb{E} e^{\lambda(X_{s_i} - X_{t_i})} \le e^{K^2 r^2 \lambda^2}$对所有$\lambda$成立，且@prop:sgv-maximum满足$\sigma = \sqrt2 \, K r$得出
$$ \mathbb{E} \max_{i \le M} ( X_{s_i} - X_{t_i} ) \le 2 K r \sqrt{\log M} . $$ {#eq:chn-links}
许多过程满足更紧的界，该界用的是高斯变量的最佳常数：
$$ \mathbb{E} e^{\lambda (X_s - X_t)} \le e^{\lambda^2 d(s, t)^2/2} \qquad (\lambda \in \mathbb{R}) . $$ {#eq:chn-exponential}
然后@eq:chn-increments成立，其中$K = \sqrt{8/3}$（@thm:sgv-equivalence以$d/\sqrt2$代替$K$），且@eq:chn-links的右边变为$\sqrt2 \, r \sqrt{\log M}$。因此，从@eq:chn-links得出的每一个下界中，因子$2K$都可以被$\sqrt2$替代。

## 四个例子

::: example ex:chn-processes (这类过程的来源)
*高斯过程。* 对中心化高斯过程及其标准度量$d$，变量$X_s - X_t$服从高斯分布，方差为$d(s, t)^2$，且@eq:chn-exponential取等号。对$[0, 1]$上的布朗运动，有$d(s, t) = \sqrt{\lvert s - t \rvert}$。

*符号之和。* 设$T \subset \mathbb{R}^n$，$X_t = \sum_{i=1}^n \varepsilon_i t_i$，其中随机符号相互独立。由于$\cosh u \le e^{u^2/2}$，
$$ \mathbb{E} e^{\lambda(X_s - X_t)} = \prod_{i=1}^n \cosh(\lambda (s_i - t_i)) \le e^{\lambda^2 \lvert s - t \rvert^2/2} . $$
所以@eq:chn-exponential在欧几里得距离下成立，就像过程$\langle g, t \rangle$那样。

*经验过程。* 设$\mathcal{F}$是一类有界可测函数，$P_N$是样本$\xi_1, \ldots, \xi_N$的经验测度，样本服从分布$P$。定义$X_f = \sqrt N ( P_N f - Pf )$。变量$f(\xi_i) - h(\xi_i)$的取值在一个长度为$2 \lVert f - h \rVert_\infty$的区间内。由Hoeffding引理（@lem:lln-hoeffding-lemma），
$$ \mathbb{E} e^{\lambda(X_f - X_h)} \le \exp\Big( N \cdot \frac{\lambda^2}{N} \cdot \frac{4 \lVert f - h \rVert_\infty^2}{8} \Big) = e^{\lambda^2 \lVert f - h \rVert_\infty^2/2} . $$
所以@eq:chn-exponential成立，其中$d(f, h) = \lVert f - h \rVert_\infty$。

*随机矩阵。* 设$A$为$m \times n$矩阵，其各元素相互独立，均值为$0$，且$\lVert A_{ij} \rVert_{\psi_2} \le K$。对$x \in S^{n-1}$和$y \in S^{m-1}$，定义$X_{x,y} = \langle Ax, y \rangle = \sum_{i,j} A_{ij} y_i x_j$。此过程的上确界就是算子范数$\lVert A \rVert$。由@prop:sgv-sum，
$$ \lVert X_{x,y} - X_{x',y'} \rVert_{\psi_2} \le \frac{4K}{\sqrt3} \Big( \sum_{i,j} (y_i x_j - y_i' x_j')^2 \Big)^{1/2} \le \frac{4K}{\sqrt3} \big( \lvert x - x' \rvert + \lvert y - y' \rvert \big) , $$
因为 $y_i x_j - y_i' x_j' = y_i (x_j - x_j') + (y_i - y_i') x_j'$且向量的长度为 $1$。
:::

## 不可数多个变量的上确界

当$T$是无限集时，我们使用8.1节的规则：对于中心化过程，
$$ \mathbb{E} \sup_{t \in T} X_t = \sup \big\{ \mathbb{E} \max_{t \in F} X_t : F \subseteq T \text{ finite and nonempty} \big\} \in [0, \infty] . $$ {#eq:chn-sup-finite}
它是否等于路径上确界的期望？并不总是。

::: example ex:chn-bad-version (在单个随机时刻跳跃的过程)
设$U$在$[0, 1]$上服从均匀分布。对$t \in [0, 1]$，令$X_t = 0$；若$U = t$，取$Y_t = 1$，否则取$Y_t = 0$。对每个固定的$t$，几乎必然有$Y_t = X_t$。因此两种过程都以任意$K$为常数满足@eq:chn-increments，并且对两者而言，数@eq:chn-sup-finite都等于$0$。但是，对每个$\omega$都有$\sup_t Y_t = 1$。
:::

$(X_t)$的一个*版本*就是同一概率空间上的过程$(\tilde X_t)$，满足对每个$t$几乎必然有$\tilde X_t = X_t$。我们需要一种路径由可数多个点决定的版本。设$D$是$T$的可数稠密子集。过程$(\tilde X_t)$称为以$D$为分离集的**可分过程**，条件是：对每个$\omega$和每个$t \in T$，都存在点$s_k \in D$使得$s_k \to t$且$\tilde X_{s_k}(\omega) \to \tilde X_t(\omega)$。于是对每个$\omega$，
$$ \sup_{t \in T} \tilde X_t = \sup_{t \in D} \tilde X_t , $$ {#eq:chn-separable-sup}
右边是随机变量。例子中的过程$(Y_t)$不可分：对所有满足$U \notin D$的$\omega$，在$D$上都有$Y_t = 0$。

::: proposition prop:chn-separable (可分的版本) {lean="none: Mathlib has no separable version of a process"}
设$T$有可数稠密子集$D$，且$(X_t)_{t \in T}$依概率连续：当$s_k \to t$时，$X_{s_k} \to X_t$依概率成立。则存在取值于$[-\infty, \infty]$的版本$(\tilde X_t)$，它以$D$为分离集可分。如果该过程是中心化的，且具有亚高斯增量，则$\mathbb{E} \sup_{t \in T} \tilde X_t$就是@eq:chn-sup-finite中的数。
:::

具有亚高斯增量的过程在概率意义下是连续的，因为$\mathbb{P}(\lvert X_s - X_t \rvert \ge u) \le 2 e^{-u^2/(K d(s,t))^2}$。证明思路：几乎必然地，$X_t$是值$X_{s_k}$的极限，其中$s_k \in D$。在不成立的地方，我们用这样的极限来替代$X_t$，该极限可能是无穷大（@exr:chn-separable）。

从现在起，$\sup_{t \in T} X_t$表示可分版本的上确界，或对$D$取上确界，两者相同。对$\langle g, t \rangle$和$T \subset \mathbb{R}^n$的符号之和，它就是通常的上确界，因为这些路径连续。

::: check chk:chn-increments
1. 设$X_t = t g$，其中$t \in \mathbb{R}$，$g$为标准高斯变量。$\mathbb{R}$上哪种距离能使@eq:chn-exponential取等号？
2. 集合$\mathcal{F}$包含$f$和$f + 1$。经验过程的$X_{f+1} - X_f$是什么？这对距离$\lVert f - h \rVert_\infty$说明什么？
3. 在@ex:chn-bad-version中，对可数稠密集$D$，求$\mathbb{E} \sup_{t \in D} Y_t$。
:::
