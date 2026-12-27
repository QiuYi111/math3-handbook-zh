---
title: 链接：最大熵与最大似然
---

@sec:ldual-applications中的对偶问题是另一种形式下熟悉的统计问题。本节用P2中的估计量来解读它们。后续章节不依赖本节。

## 指数族的两种视角 {#sec:ldual-link-mle link=P2}

在带有统计量$T(k) = f_k$的有限结果集上，@prop:ldual-max-entropy的分布$p_\theta$以自然形式构成指数族（@def:pest-exponential-family），其中$h = 1$，自然参数为$\theta$，对数归一化常数为$A(\theta) = \log Z(\theta)$。取一个由结果组成的样本$k_1, \dots, k_n$，并令$m = \frac1n \sum_i f_{k_i}$为$T$的样本均值。则$\theta$的对数似然为
$$ \ell_n(\theta) = \sum_i \big( \langle \theta, f_{k_i} \rangle - \log Z(\theta) \big) = -n \big( \log Z(\theta) - \langle \theta, m \rangle \big) = -n \, \phi(\theta) . $$
因此，该族中的最大似然估计就是最大熵问题的对偶函数$\phi$的极小化点。它的条件，即@prop:mle-expfam的$d$参数形式，即在$\hat\theta$下$T$的均值等于样本均值，正是@prop:ldual-max-entropy证明中的条件$\nabla \phi(\theta^*) = 0$。这两个问题是对偶关系。最大熵在均值约束下选择一个分布；最大似然在一族中无约束地选择一个参数。它们的最优值相等：最大熵为$H(p_{\hat\theta}) = \phi(\hat\theta) = -\ell_n(\hat\theta) / n$。

这个对偶差距在P2中有一个名称。对于具有均值$m$的分布$p$，
$$ \log Z(\theta) - \langle \theta, m \rangle - H(p) = \sum_k p_k \log \frac{p_k}{p_\theta(k)} = D(p \,\|\, p_\theta) , $$
即 Kullback–Leibler 散度。不等式@eq:ldual-entropy-bound就是吉布斯不等式@thm:mle-gibbs，当且仅当$p = p_\theta$时，差距为零。P2中最大似然估计一致性的证明，对真实分布和模型使用了同一不等式。

@sec:ldual-fenchel中的芬克尔对偶以同样的方式处理P2中的惩罚估计量。在@def:ols-ridge中，岭估计量在本章的记号下最小化$\frac12 \lVert Ax - b \rVert^2 + \frac\tau2 \lVert x \rVert^2$。它的芬克尔对偶是最大化$\langle b, y \rangle - \frac12 \lVert y \rVert^2 - \frac{1}{2\tau} \lVert A^{\mathsf T} y \rVert^2$，其中解为$y^* = \tau (A A^{\mathsf T} + \tau I)^{-1} b$，而@eq:ldual-fenchel-kkt给出
$$ x^* = \tfrac1\tau A^{\mathsf T} y^* = A^{\mathsf T} (A A^{\mathsf T} + \tau I)^{-1} b . $$
这与$(A^{\mathsf T} A + \tau I)^{-1} A^{\mathsf T} b$中的估计量相同，只是用$m \times m$矩阵代替$n \times n$矩阵来表示。当观测数少于参数个数时，这种形式计算量更小；而且它只通过内积使用数据，正如核支持向量机那样。lasso 的对偶形式@eq:ldual-lasso-dual对 1-范数惩罚起同样的作用。
