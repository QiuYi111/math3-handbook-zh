---
title: 一次一个加数
---

黄金-汤普森不等式给出了和的指数矩的一个初等上界。我们还需要一个事实。对于正半定矩阵$P$和$Q$
$$ 0 \le \operatorname{tr}(PQ) \le \lVert Q \rVert \operatorname{tr} P , $$ {#eq:mci-trace-norm}
由@lem:mci-order-rules的第4部分，因为$0 \preceq Q \preceq \lVert Q \rVert I$。

::: theorem thm:mci-ahlswede-winter (阿赫斯韦德与温特) {lean="none: rests on the Golden-Thompson inequality"}
设$X_1, \ldots, X_N$为独立的随机对称$n \times n$矩阵，且每个$e^{X_i}$的元素可积。则
$$ \mathbb{E} \operatorname{tr} \exp\Big( \sum_{i=1}^N X_i \Big) \le n \prod_{i=1}^N \lVert \mathbb{E} e^{X_i} \rVert . $$ {#eq:mci-ahlswede-winter}
:::

::: proof
设$S_k = X_1 + \cdots + X_k$和$S_0 = 0$。由@thm:mci-golden-thompson、$\operatorname{tr} e^{S_k} \le \operatorname{tr}(e^{S_{k-1}} e^{X_k})$可知，右边至少为$0$。矩阵$S_{k-1}$和$X_k$相互独立。因此，由托内利定理（@thm:fub-tonelli），可先对$X_k$取平均，固定$S_{k-1}$的值。迹关于$e^{X_k}$是线性的，且@eq:mci-trace-norm给出
$$ \mathbb{E} \operatorname{tr} e^{S_k} \le \mathbb{E} \operatorname{tr}\big( e^{S_{k-1}} \, \mathbb{E} e^{X_k} \big) \le \lVert \mathbb{E} e^{X_k} \rVert \, \mathbb{E} \operatorname{tr} e^{S_{k-1}} . $$
用于$k = N, \ldots, 1$。最后$\operatorname{tr} e^{S_0} = \operatorname{tr} I = n$。
:::

对于随机符号$X_i = \lambda \varepsilon_i A_i$，均值$\mathbb{E} e^{X_i} = \cosh(\lambda A_i)$的范数至多为$e^{\lambda^2 \lVert A_i \rVert^2/2}$，因为$\cosh x \le e^{x^2/2}$对每个数$x$成立。若并非所有$A_i$都是$0$，则@prop:mci-laplace结合$\lambda = t / \sum_i \lVert A_i \rVert^2$可得
$$ \mathbb{P}\Big( \Big\lVert \sum_i \varepsilon_i A_i \Big\rVert \ge t \Big) \le 2n \exp\Big( - \frac{t^2}{2 \sum_i \lVert A_i \rVert^2} \Big) \qquad (t > 0) . $$ {#eq:mci-aw-signs}

这是带有数值$\lVert A_i \rVert$和因子$n$的霍夫丁不等式。但参数$\sum_i \lVert A_i \rVert^2$通常过大。

::: example ex:mci-aw-loss (失去一个因子 $n$)
设$N = n$和$A_i = e_i e_i^{\mathsf T}$。则$\sum_i \lVert A_i \rVert^2 = n$，而@eq:mci-aw-signs只对阶至少为$\sqrt{n \log n}$的$t$给出结论。事实是$\lVert \sum_i \varepsilon_i A_i \rVert = 1$。矩阵$\sum_i A_i^2 = I$的范数为$1$。
:::

在证明的第$k$步中，$\mathbb{E} e^{X_k}$的范数取了对$X_k$最不利的方向。在例子中，每一项都有自己的方向，而证明却把各项最不利的情况加起来，就好像它们一起出现。数$\prod_i \lVert \mathbb{E} e^{X_i} \rVert$是$\exp\big( \sum_i \lambda_{\max}(\log \mathbb{E} e^{X_i}) \big)$。我们希望用和的最大特征值来代替最大特征值之和：
$$ \mathbb{E} \operatorname{tr} \exp\Big( \sum_i X_i \Big) \le \operatorname{tr} \exp\Big( \sum_i \log \mathbb{E} e^{X_i} \Big) . $$ {#eq:mci-wish}
对于$N = 1$这是一个等式。对于$N = 2$，黄金-汤普森不等式给出$\operatorname{tr}\big( \mathbb{E} e^{X_1} \, \mathbb{E} e^{X_2} \big)$作为界。由同一不等式可知，这个数至少等于@eq:mci-wish的右边，而非至多等于。因此@eq:mci-wish需要新的思路。

::: check chk:mci-ahlswede-winter
1. 对$N = 1$和$X_1 = 0$分别计算@eq:mci-ahlswede-winter的左右两边。
2. 设$X_1, \ldots, X_N$相互独立且为对角矩阵。不使用任何矩阵不等式，你能得到$\mathbb{E} \operatorname{tr} \exp(\sum_i X_i)$的什么界？
3. 为什么$e^{X_i}$的元素必须可积，@eq:mci-ahlswede-winter的右边才有意义？
:::
