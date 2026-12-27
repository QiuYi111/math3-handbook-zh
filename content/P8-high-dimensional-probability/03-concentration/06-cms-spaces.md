---
title: 其他空间
---

另外两种方法可用于更多空间的浓度估计：独立性，以及来自高斯空间的Lipschitz映射。

## 符号立方体

在$\{-1, 1\}^n$上，汉明距离$d_H(x, y)$是$x$和$y$取值不同的坐标个数。设$X = (\varepsilon_1, \ldots, \varepsilon_n)$是各分量独立取随机符号的向量，即立方体上的均匀随机点。

::: proposition prop:cms-cube (带汉明距离的立方体) {lean="none: Mathlib has the Hamming distance, but not this bound"}
设$f : \{-1, 1\}^n \to \mathbb{R}$在$d_H$上是$1$-Lipschitz的。则对所有$s \ge 0$
$$ \mathbb{P}\big( f(X) - \mathbb{E} f(X) \ge s \big) \le e^{-s^2/(2n)} . $$ {#eq:cms-cube}
如果$A \subseteq \{-1, 1\}^n$至少有半数的点，则
$$ \mathbb{P}\big( d_H(X, A) \ge s \big) \le \exp\Big( -\frac{(s - \sqrt{2n\log2})^2}{2n} \Big) \qquad (s \ge \sqrt{2n\log2}) . $$ {#eq:cms-cube-sets}
:::

::: proof
如果$x$和$y$仅在坐标$k$上不同，则$\lvert f(x) - f(y) \rvert \le 1$。因此@eq:cms-cube是@prop:mart-azuma的第2部分，其中对$s > 0$取$c_k = 1$，而对$s = 0$它是显然的。对于集合，取$f(x) = d_H(x, A)$和$\kappa = \mathbb{E} f(X)$，如@sec:cms-isoperimetry所示。下尾给出$\frac12 \le \mathbb{P}(f(X) - \kappa \le -\kappa) \le e^{-\kappa^2/(2n)}$，所以$\kappa \le \sqrt{2n\log2}$。上尾给出@eq:cms-cube-sets。
:::

两个典型点之间的距离接近$\frac n2$。但对任何含有半数点的集合，几乎所有的点到它的距离都是$\sqrt n$的数量级。函数$f(x) = \frac12 \sum x_i$的标准差为$\frac12 \sqrt n$，所以这个数量级是正确的。@exr:mart-mcdiarmid将指数改进为$2s^2/n$。

立方体上的欧几里得距离是 $\lvert x - y \rvert = 2 \sqrt{d_H(x, y)}$。对于该距离而言是 $1$-Lipschitz 的函数，在 $d_H$上是 $2$-Lipschitz 的，因此 @eq:cms-cube允许数量级为 $\sqrt n$的波动。在高斯空间中，这些量是有界的。第四章找出它们在立方体上何时有界。

## 高斯空间的图像

利普希茨映射不会破坏集中性，因为它把接近的点映到接近的点。

::: proposition prop:cms-lipschitz-image (利普希茨像) {lean="none: it uses the concentration function"}
1. 设$(T, d, \mu)$和$(T', d', \mu')$为带有概率测度的度量空间，设$F : T \to T'$在$L$下是$L > 0$-Lipschitz的，设$\mu'$为$\mu$在$F$下的像。则集中函数满足$\alpha'(t) \le \alpha(t/L)$。
2. 在$[0, 1]^n$上的均匀分布是$\gamma^n$在一个$\frac1{\sqrt{2\pi}}$-Lipschitz 映射下的像。若$U$服从这一分布，且$f : [0, 1]^n \to \mathbb{R}$是$1$-Lipschitz 的，则对$t \ge 0$有$\mathbb{P}(f(U) - \mathbb{E} f(U) \ge t) \le e^{-4t^2/\pi}$。
3. 在$\mathbb{R}^n$的单位球上的均匀分布是$\gamma^n$在一个$\sqrt{e/n}$-Lipschitz 映射下的像。若$U$服从这一分布，且$f$在球上是$1$-Lipschitz 的，则对$t \ge 0$有$\mathbb{P}(f(U) - \mathbb{E} f(U) \ge t) \le \exp\big( -\frac{2nt^2}{e\pi^2} \big)$。
:::

::: proof
1. 设 $\mu'(A) \ge \frac12$ 和 $D = F^{-1}(A)$，因此 $\mu(D) \ge \frac12$。若 $x \in D_{t/L}$，则存在一个 $y \in D$ 满足 $d(x, y) < t/L$。于是 $d'(F(x), F(y)) < t$，所以 $F(x) \in A_t$。因此 $\mu'(A_t) \ge \mu(D_{t/L}) \ge 1 - \alpha(t/L)$。

2. 若$g_i$服从$N(0, 1)$，则$\Phi(g_i)$在$[0, 1]$上服从均匀分布，因为$\Phi$是连续且递增的。映射$F(x) = (\Phi(x_1), \ldots, \Phi(x_n))$将$\gamma^n$变换为均匀分布。由于$\Phi' \le \frac1{\sqrt{2\pi}}$，故有$\lvert F(x) - F(y) \rvert^2 = \sum (\Phi(x_i) - \Phi(y_i))^2 \le \frac1{2\pi} \lvert x - y \rvert^2$。现在将@thm:cms-gauss应用于$f \circ F$，参数为$L^2 = \frac1{2\pi}$。

3. 我们将每条射线拉伸，使长度符合正确的规律。设$w(r) = \mathbb{P}(\lvert g \rvert \le r)^{1/n}$和$F(x) = w(\lvert x \rvert) \frac{x}{\lvert x \rvert}$对应于$x \ne 0$，满足$F(0) = 0$。则$\mathbb{P}(w(\lvert g \rvert) \le \rho) = \rho^n$对应于$0 \le \rho < 1$，且$F(g)$的方向是均匀的，与长度无关。因此$F(g)$在球内是均匀的，如同@alg:rvd-sphere所示。@exr:cms-extension-constant的第4部分证明了$F$是$\sqrt{e/n}$-Lipschitz的。应用@thm:cms-gauss，使用$L^2 = \frac en$。
:::

立方体$[0, 1]^n$的直径为$\sqrt n$，其利普希茨函数的波动有界。球的直径为$2$，其中的波动为$1/\sqrt n$的数量级，与球面上的情形相同。

::: remark rem:cms-orthogonal (正交群)
设$SO(n)$为行列式为$1$的正交$n \times n$矩阵群，配备距离$\lvert U - V \rvert = \big( \sum_{i,j} (u_{ij} - v_{ij})^2 \big)^{1/2}$。该群是紧致的，因此具有唯一且总质量为$1$的哈尔测度（@thm:rmk-haar）。若$U$服从此分布，且$f : SO(n) \to \mathbb{R}$是$1$-Lipschitz函数，则对所有$t \ge 0$有$\mathbb{P}(\lvert f(U) - \mathbb{E} f(U) \rvert \ge t) \le 2e^{-cnt^2}$。该证明利用了群的曲率，详见[@ledoux2001，第二章]；另见[@vershynin2018，第5.2节]。该结论对整个群$O(n)$不成立：其行列式是$1$-Lipschitz的，并以概率$\frac12$分别取值$1$和$-1$。
:::

::: check chk:cms-spaces
1. @prop:cms-lipschitz-image为$[0, a]^n$上的均匀分布提供了怎样的界？
2. 找出一个函数，表明当 $n \to \infty$ 固定且 $t$ 为较小的值时，立方体 $[0, 1]^n$ 的上界不能趋近于 $0$。
3. 设 $U, V \in O(n)$ 的行列式为 $1$ 和 $-1$。证明 $\lvert U - V \rvert \ge 2$。为什么行列式 $1$ 在 $O(n)$ 上是 Lipschitz 的？
:::
