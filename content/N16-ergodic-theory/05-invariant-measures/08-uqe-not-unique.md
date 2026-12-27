---
title: 极小而非唯一遍历
---

若一个唯 ergodic 映射在每个非空开集上具有正的不变测度，则该映射是极小的。因为此时连续函数$f \ge 0$关于$f \ne 0$的平均值在每一点趋于$\int f \, d\mu > 0$，所以每个轨道会访问每个非空开集。反之，极小映射是否仅有唯一的不变测度？对于紧群上的旋转和原始代换而言是的，但一般情况下并非如此。

| | 唯一遍历 | 非唯一遍历 |
| --- | --- | --- |
| 极小 | 无理旋转、原始代换 | @thm:uqe-minimal-torus, @thm:uqe-minimal-subshift |
| 非最小 | $x \mapsto \frac x2$ 在 $[0, 1]$ | $x \mapsto x^2$ 在 $[0, 1]$，二倍映射 |

表中两个定理在正文中没有证明。@exr:uqe-minimal-torus和@exr:uqe-minimal-subshift的解答证明了它们。

::: theorem thm:uqe-minimal-torus (一个极小斜积的陈述)
存在无理数$\alpha$和连续函数$c : \mathbb{T} \to \mathbb{T}$，使得$\mathbb{T}^2$上的同胚$F(x, y) = (x + \alpha, y + c(x))$极小，但不是唯一遍历的。
:::

来源是[@furstenberg1961]。原因是存在可测函数$g : \mathbb{T} \to \mathbb{T}$，对几乎每个$x$都满足$g(x + \alpha) - g(x) = c(x)$。任何满足$l \ne 0$的$l g$都不几乎处处等于连续函数。于是$y - g(x)$在$F$下不变，并且$g$的图像平移一个常数后承载一个遍历测度。每个常数都给出另一个测度。但这个图像十分参差，会靠近环面上的每一个点。

::: theorem thm:uqe-minimal-subshift (一个极小子移位，表述如下)
存在闭集$X \subseteq \Sigma_2^{\pm}$，满足$\sigma(X) = X$，使得$\sigma$在$X$上极小，并且至少有两个遍历测度。
:::

奥克斯托比构造了这样一个子移位[@oxtoby1952]。在@exr:uqe-minimal-subshift中的构造是另一种方法。它从词$A_0 = 0$和$B_0 = 1$开始，并重复
$$ A_{i+1} = A_i A_i \dots A_i B_i , \qquad B_{i+1} = A_i B_i \dots B_i B_i $$ {#eq:uqe-oxtoby}
每行有$n_i$个相同的词和另一个词。两个词在两行中都出现，所以系统是极小的。但如果$n_i$增长很快，$A_i$中1的占比会很小，而$B_i$中1的占比会很大。

::: pitfall pit:uqe-dense-orbits (稠密不等于等分布)
对于@thm:uqe-minimal-torus中的映射，所有轨道都稠密，但存在两个轨道和一个连续函数，该函数在这两个轨道上的平均值有不同的极限。
:::

::: check chk:uqe-not-unique
1. 设$T$是唯一遍历的，测度为$\mu$，设$K$是满足$\mu(K) = 1$的最小闭集。证明$T$的每一个极小集都等于$K$。
2. 取$n_i = 3$时的@eq:uqe-oxtoby。求$A_1$、$B_1$、$A_2$、$B_2$中1的占比。
3. 设$c(x) = g(x + \alpha) - g(x)$，其中$g$连续。为什么$F$不是极小的？
:::
