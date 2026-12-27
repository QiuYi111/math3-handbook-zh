---
title: 链接：C5中的核
---

本节以C5的语言读取本章的公式。后续内容不依赖于此。

## 核岭回归 {#sec:gpr-ridge-link link=C5}

C5 第11章从集合$\mathcal{X}$上的正定核开始：这是一个对称函数，它的二次型非负（@def:krn-kernel）。这就是当$\mathcal{X} = T$时的@def:gpr-covariance-function。因此，根据@thm:gpr-existence，正定核恰好就是高斯过程的协方差函数。C5 用矩阵证明了和、积与极限的法则（@prop:krn-closure），@prop:gpr-closure则用随机变量证明了这些法则。C5 还指出，当二次型可以为$0$时，“定”的结论仍然成立，而在这里这些二次型就是半定的。

核岭回归在与$K$相关的函数空间中寻找一个函数$f$。它最小化$\sum_i (y_i - f(t_i))^2 + \lambda \|f\|^2$，其中$\lambda > 0$。由@prop:krn-ridge可知，解为
$$ f(s) = \sum_{i=1}^{n} \alpha_i K(s, t_i) , \qquad (K_n + \lambda I) \alpha = y , \qquad K_n = (K(t_i, t_j))_{i, j} . $$
对于$m = 0$和$\sigma^2 = \lambda$，这就是@eq:gpr-posterior中的$\hat m_y(s)$。

| | C5 | 本章 |
| --- | --- | --- |
| $K$ | 测量两个输入之间的相似程度 | 是一种协方差 |
| $\lambda$ | 范数大的代价 | 噪声的方差 |
| 回答 | 一个函数 | 函数上的一个概率分布，均值为$\hat m_y$ |

这个过程加上了方差$\hat K$和似然，代价是假设更强。如果模型错了，$\hat m_y$仍然是岭回归的解，但预测带就毫无意义了。
