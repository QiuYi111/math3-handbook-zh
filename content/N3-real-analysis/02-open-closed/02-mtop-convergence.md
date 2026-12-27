---
title: 收敛序列
---

$X$中的序列是$X$中点的一个列表$x_1, x_2, x_3, \dots$，记作$(x_n)$。N1 用距离$|a_n - L|$定义了数列的极限（@def:sequence-limit）。同样的定义用$X$的距离也适用。

::: definition def:mtop-limit (数列的极限)
$X$中的序列$(x_n)$收敛到$x \in X$，是指$d(x_n, x) \to 0$：对每个$\varepsilon > 0$，都存在一个$N$，使得对所有$n \ge N$都有$d(x_n, x) < \varepsilon$。这时点$x$就是这个序列的**极限**，我们记作$x_n \to x$或$\lim_{n \to \infty} x_n = x$。
:::

::: lean def:mtop-limit
:::

换句话说，每个球$B(x, \varepsilon)$包含从某个下标开始的所有项$x_n$。由于每个包含$x$的开集都包含关于$x$的一个球，等价的形式是：每个包含$x$的开集都包含$x_n$，对所有足够大的$n$而言。这种形式仅使用开集而无需具体数值，第五章和G1均以此为基础。

::: proposition prop:mtop-limit-unique (极限是唯一的)
一个度量空间中的序列至多有一个极限。收敛序列是有界的。
:::

::: proof
设 $x_n \to x$ 和 $x_n \to y$。对每一个 $n$，$d(x, y) \le d(x, x_n) + d(x_n, y)$，右边趋于 0。因此 $d(x, y) \le \varepsilon$ 对每一个 $\varepsilon > 0$成立，从而得到 $d(x, y) = 0$ 和 $x = y$。若 $x_n \to x$，则存在一个 $N$，使得 $d(x_n, x) < 1$ 对 $n \ge N$ 成立。在 $x_N$ 之前的有限项与 $x$ 之间的距离为有限值，所以所有项都位于一个球 $B(x, R)$ 内，其半径为 $R = 1 + \max_{n < N} d(x_n, x)$。
:::

::: lean prop:mtop-limit-unique
:::

唯一性的证明使用了正性：$d(x, y) = 0$仅适用于$x = y$。一个满足其他两条规则但对某些$x \ne y$有$d(x, y) = 0$的函数，会使一个序列有两个极限。

## 例子中的收敛性

::: example ex:mtop-convergence (第一章所讨论的空间中的收敛性)
1. 在$\mathbb{R}^m$中结合$d_\infty$，一个序列收敛当且仅当每个坐标都收敛，因为$|x_{n,k} - x_k| \le d_\infty(x_n, x)$对每个坐标$k$成立，而$d_\infty(x_n, x)$是$m$这些数中的最大值。由@eq:ms-plane-comparison及其在$\mathbb{R}^m$中的形式可知，度量$d_1$和$d_2$给出相同的收敛序列。
2. 在离散度量中，$x_n \to x$当且仅当$x_n = x$对所有充分大的$n$成立：球$B(x, \tfrac12)$是$\{x\}$。
3. 在$\mathbb{Q}$中以2进距离定义，$2^n \to 0$，因为$|2^n|_2 = 2^{-n}$。在直线上，该序列没有极限。
4. 在$B(X)$中以统一距离而言，$f_n \to f$在$X$上是一致收敛的。函数$x^n$在$B([0, \tfrac12])$中收敛于$0$，因为$d_\infty(x^n, 0) = 2^{-n}$。
:::

在$\ell^\infty$中，如同在$\mathbb{R}^m$中，一个收敛序列在每个坐标上都收敛。记$x_n = (x_{n,1}, x_{n,2}, \dots)$为$\ell^\infty$中序列的项。若$x_n \to x$，则对每个$k$有$|x_{n,k} - x_k| \le d_\infty(x_n, x)$，因此对每个$k$有$x_{n,k} \to x_k$。逆命题不成立。设$e^{(n)}$为在第$n$处为1、其余位置为0的序列，如@ex:ms-sequence-spaces所示。$e^{(n)}$的每个坐标在$n$大于其位置时均为0，因此各坐标收敛于$0$。但对所有$n$有$d_\infty(e^{(n)}, 0) = 1$，而$e^{(n)}$不收敛于$0$。它根本没有极限：任何极限都应具有$0$的坐标，因此将是$0$。同一个序列也显示了在$\ell^1$和$\ell^2$中的相同情形。在无穷多个坐标上，每个坐标的收敛比度量意义下的收敛是更弱的条件。

## 子列

一个子列是序列$(x_n)$中满足$n_1 < n_2 < n_3 < \cdots$（@def:subsequence）的序列$(x_{n_k})$。如同N1所述，若$x_n \to x$，则每个子列都收敛于$x$，因为$n_k \ge k$。具有两个收敛于不同点的子列的序列没有极限。在$\mathbb{R}$中，波尔zano-魏尔斯特拉斯定理指出，每个有界序列都有一个收敛的子列（@thm:bolzano-weierstrass）。在度量空间中，这可能不成立：$e^{(n)}$在$\ell^\infty$中有界，且由于$d_\infty(e^{(m)}, e^{(n)}) = 1$对$m \ne n$成立，它的任何子列都不收敛。第四章研究那些每个序列都有收敛子列的空间。

::: check chk:mtop-convergence
1. 在平面内给定$d_1$时，求$x_n = (1/n, \, 2 - 1/n^2)$的极限，并找出一个$N$，使其满足$d_1(x_n, (0, 2)) < 0.01$，适用于$n \ge N$。
2. 在$\ell^\infty$中，数列$x_n = (1/n, 1/n, 1/n, \dots)$收敛吗？$y_n = (1/n, 1/(2n), 1/(3n), \dots)$呢？
3. 在$\mathbb{Q}$中使用3进制距离，求$1 + 3 + 9 + \dots + 3^{n-1}$的极限。
:::
