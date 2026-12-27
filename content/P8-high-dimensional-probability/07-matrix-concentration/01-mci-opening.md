---
title: 随机矩阵的和
---

设$A_1, \ldots, A_N$为固定的对称$n \times n$矩阵，且$S = \sum_{i \le N} \varepsilon_i A_i$。$\lVert S \rVert$有多大？当$n = 1$时，霍夫丁不等式说明$\mathbb{P}(|S| \ge t) \le 2 e^{-t^2/(2\sigma^2)}$，其中$\sigma^2 = \sum_i A_i^2 > 0$。证明分两步。独立性给出
$$ \mathbb{E} e^{\lambda S} = \prod_i \mathbb{E} e^{\lambda \varepsilon_i A_i} \le \prod_i e^{\lambda^2 A_i^2/2} , $$
且马尔可夫不等式完成余下部分。第二步对矩阵有良好的形式。

设$A = Q \operatorname{diag}(\lambda_1, \ldots, \lambda_n) Q^{\mathsf T}$，其中$Q$正交（@thm:spectral-real），并设$f$是定义在包含所有$\lambda_i$的区间上的实函数。我们定义
$$ f(A) = Q \operatorname{diag}(f(\lambda_1), \ldots, f(\lambda_n)) Q^{\mathsf T} . $$ {#eq:mci-function}
若$p$是满足$p(\lambda_i) = f(\lambda_i)$的多项式（对每个$i$），则$f(A) = p(A)$，因此$Q$的选取不影响结果。当$f = \exp$时，这是矩阵指数（@thm:exp-diagonal）。对于$\log A$和$A^{-1}$，矩阵$A$必须是正定的，此时$e^{\log A} = A$。$f(A)$的迹为$\sum_i f(\lambda_i)$。

::: proposition prop:mci-laplace (矩阵的指数方法) {lean="none: not in Mathlib"}
设$S$为一个随机对称$n \times n$矩阵，$\lambda > 0$和$t \in \mathbb{R}$。则
$$ \mathbb{P}\big( \lambda_{\max}(S) \ge t \big) \le e^{-\lambda t} \, \mathbb{E} \operatorname{tr} e^{\lambda S} . $$ {#eq:mci-laplace}
:::

::: proof
由@cor:man-weyl，$\lambda_{\max}$是矩阵的连续函数，因此$\lambda_{\max}(S)$是随机变量。$e^{\lambda S}$的特征值为正，$e^{\lambda \lambda_{\max}(S)}$是其中之一。所以$e^{\lambda \lambda_{\max}(S)} \le \operatorname{tr} e^{\lambda S}$。取均值，并使用马尔可夫不等式（@thm:markov-inequality）。
:::

范数为$\lVert S \rVert = \max(\lambda_{\max}(S), \lambda_{\max}(-S))$，因此两次使用@eq:mci-laplace可给出其上界。用迹的代价至多是多一个因子$n$，因为$\operatorname{tr} e^{\lambda S} \le n e^{\lambda \lambda_{\max}(S)}$。而它有一个好处：它是线性的，所以可以与均值交换。

第一步是困难的，因为它使用了$e^{a+b} = e^a e^b$。

::: example ex:mci-two-traces (两个迹)
设$A = \operatorname{diag}(1, -1)$，$B = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$。这里$A^2 = B^2 = I$，因此指数级数给出$e^A = (\cosh 1) I + (\sinh 1) A$，对$B$也一样。$A$、$B$和$AB$的迹都为$0$。所以
$$ \operatorname{tr}(e^A e^B) = 2 \cosh^2 1 = 4.762 . $$
接下来，$AB + BA = 0$，$(A + B)^2 = 2I$。所以$e^{A+B} = (\cosh \sqrt2) I + \frac{\sinh \sqrt2}{\sqrt2} (A + B)$，且$\operatorname{tr} e^{A+B} = 2 \cosh \sqrt2 = 4.356$。乘积$e^A e^B$甚至不是对称的。
:::

所以$\operatorname{tr} e^{\lambda S}$的均值不是乘积。有两个不等式可以代替等式。@sec:mci-golden-thompson证明了$\operatorname{tr} e^{A+B} \le \operatorname{tr}(e^A e^B)$，它每次分离出一个求和项。@sec:mci-lieb对所有求和项一次性地把迹中的$e^{X_i}$换成它的均值，从而得到正确的方差。

像第6章那样的网既不需要这两个不等式，但代价更高。当$A_i = e_i e_i^{\mathsf T}$且$N = n$时，矩阵$S$是对角的，且$\lVert S \rVert = 1$。对单位向量$x$，数$\langle x, Sx \rangle = \sum_i \varepsilon_i x_i^2$的方差为$\sum_i x_i^4 \le 1$。对$e^{cn}$个点用并集上界，得到数量级为$\sqrt n$的上界；本章的界给出$\sqrt{\log n}$。

::: check chk:mci-opening
1. 当$f(x) = x^2$时（其中@eq:mci-function），计算$f(A)$，并与矩阵乘积$AA$比较。
2. 为什么在上界@eq:mci-laplace中不能取$\lambda < 0$？
3. 对哪些对称矩阵$S$，$\operatorname{tr} e^S = n e^{\lambda_{\max}(S)}$成立？
:::
