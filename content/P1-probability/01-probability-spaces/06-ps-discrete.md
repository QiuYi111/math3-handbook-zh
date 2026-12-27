---
title: 离散概率空间
---

抛硬币直到第一次出现正面，得到的是$\Omega = \{1, 2, 3, \ldots\}$上的权重$2^{-n}$，我们曾把一个偶数号抛掷的概率算作这些权重之和。无限次抛掷和掷飞镖的情形不适用这套方法，因为它们的样本空间是不可数的。在可数样本空间上，这套方法仍然有效，本节将证明这一点。这是大多数离散数学课程的设定，只是把“有限”换成了“可数”。

## 可数集上的求和

一个可数集合通常没有自然顺序，因此对其求和并不构成具有固定顺序的级数。我们必须首先说明当$A$为无穷时，$\sum_{\omega \in A} p(\omega)$的含义。对于非负项，顺序无关紧要，可以使用有限和。

对$p : \Omega \to [0, \infty)$和$A \subseteq \Omega$，定义
$$ \sum_{\omega \in A} p(\omega) = \sup \left\{ \sum_{\omega \in E} p(\omega) : E \subseteq A, \ E \text{ finite} \right\} , $$
$[0, \infty]$中的一个数。如果$A = \{a_1, a_2, a_3, \ldots\}$中的元素不重复地列出，这就是级数$\sum_k p(a_k)$的和。确实，每个部分和都是有限集$E$上的和，所以这个级数至多等于上确界。而每个有限集$E \subseteq A$都包含在某个$\{a_1, \ldots, a_K\}$中（$K$），所以它的和不超过某个部分和。特别地，无论按哪种顺序列出，级数的和都相同，正如@prop:ser-rearrange-absolute所说。

::: definition def:discrete-probability-space (离散概率空间)
设$\Omega$为可数集，设$p : \Omega \to [0, \infty)$为满足$\sum_{\omega \in \Omega} p(\omega) = 1$的权重。对每个$A \subseteq \Omega$，令
$$ \mathbb{P}(A) = \sum_{\omega \in A} p(\omega) . $$
三元组$(\Omega, \mathcal{P}(\Omega), \mathbb{P})$是一个**离散概率空间**，而$p$是它的权函数。
:::

::: lean def:discrete-probability-space
:::

该定义将三元组称为概率空间。下一个命题表明它确实配得上这个名称。

::: proposition prop:ps-discrete-is-space (权重给出概率)
@def:discrete-probability-space中的三元组是一个概率空间，并且对每个$\omega \in \Omega$都有$\mathbb{P}(\{\omega\}) = p(\omega)$。
:::

::: proof
$\mathcal{P}(\Omega)$是 σ-代数。对每个$A$，对$E \subseteq A$的每个有限和也是对$\Omega$的某个子集的一个有限和，所以$0 \le \mathbb{P}(A) \le \mathbb{P}(\Omega) = 1$。对于单个结果，它的有限子集只有$\varnothing$和$\{\omega\}$，所以$\mathbb{P}(\{\omega\}) = p(\omega)$。

设$A_1, A_2, \ldots$两两不相交，且并集为$A$。我们证明两个不等式。

首先，$\mathbb{P}(A) \le \sum_n \mathbb{P}(A_n)$。设$E \subseteq A$是有限集。由于各集合$A_n$两两不相交，$E$就分成了互不相交的有限集$E \cap A_n$，而且其中只有有限多个非空，设它们对应$n \le N$。因此
$$ \sum_{\omega \in E} p(\omega) = \sum_{n=1}^{N} \sum_{\omega \in E \cap A_n} p(\omega) \le \sum_{n=1}^{N} \mathbb{P}(A_n) \le \sum_{n=1}^{\infty} \mathbb{P}(A_n) . $$
这对每个有限的$E \subseteq A$成立，因此也对上确界$\mathbb{P}(A)$成立。

其次，$\sum_n \mathbb{P}(A_n) \le \mathbb{P}(A)$。固定$N$和$\varepsilon > 0$。对每个$n \le N$，由上确界的定义，可以选取有限集$E_n \subseteq A_n$，使得$\sum_{E_n} p > \mathbb{P}(A_n) - \varepsilon / N$。集合$E_1, \ldots, E_N$两两不相交，且都包含在$A$中，所以它们的并集$E$是$A$的有限子集，并且
$$ \sum_{n=1}^{N} \mathbb{P}(A_n) - \varepsilon < \sum_{n=1}^{N} \sum_{\omega \in E_n} p(\omega) = \sum_{\omega \in E} p(\omega) \le \mathbb{P}(A) . $$
由于$\varepsilon > 0$是任意的，每个部分和$\sum_{n \le N} \mathbb{P}(A_n)$至多为$\mathbb{P}(A)$，其极限亦然。
:::

::: lean prop:ps-discrete-is-space
:::

所以在可数集上，概率与权重函数是同一回事。反过来，在$(\Omega, \mathcal{P}(\Omega))$上的每个概率测度$\mathbb{P}$，只要$\Omega$是可数集，就由权重$p(\omega) = \mathbb{P}(\{\omega\})$给出：每个$A$都是它所有点的可数不相交并，所以由可数可加性得到$\mathbb{P}(A) = \sum_{\omega \in A} p(\omega)$。

## 例子

::: example ex:ps-discrete-examples (离散概率空间)
1. 每一个有限的@prop:finite-space-is-probability-space都是离散的。
2. 第一个正面：$\Omega = \{1, 2, \ldots\}$与$p(n) = 2^{-n}$。更一般地，对于一枚正面概率为$q \in (0, 1]$的硬币，有$p(n) = (1 - q)^{n-1} q$。这些权重之和为$q \cdot \frac{1}{1 - (1 - q)} = 1$，由等比数列求和得出。
3. 稀有事件：$\Omega = \{0, 1, 2, \ldots\}$取$p(n) = e^{-\lambda} \lambda^n / n!$，其中$\lambda > 0$是一个数。由指数函数的级数可知，这些权重之和为$e^{-\lambda} e^{\lambda} = 1$。第五章会说明这些权重从何而来。
4. 必然结果：固定$a \in \Omega$，取$p(a) = 1$，并对$\omega \ne a$取$p(\omega) = 0$。那么，当$a \in A$时$\mathbb{P}(A) = 1$，否则$\mathbb{P}(A) = 0$。这就是在$a$处的点质量。
:::

::: example ex:ps-discrete-worked (带权重的例题)
在$\Omega = \{1, 2, 3, \ldots\}$上，设$p(n) = c / (n(n + 1))$。求$c$，并求事件$\{n \ge 10\}$的概率。

各项相消：$\frac{1}{n(n + 1)} = \frac1n - \frac{1}{n + 1}$，因此部分和为$1 - \frac{1}{N + 1}$，总和为1。所以$c = 1$。同样地，
$$ \mathbb{P}(\{n \ge 10\}) = \sum_{n=10}^{\infty} \left(\frac1n - \frac{1}{n + 1}\right) = \frac{1}{10} . $$
:::

反例：不存在自然数的公平选择方式。假设$\mathbb{P}$是定义在$\mathbb{N} = \{0, 1, 2, \ldots\}$上的概率，每个自然数具有相同的权重$c$。若$c = 0$，则$\mathbb{P}(\mathbb{N}) = 0 + 0 + \cdots = 0$。若$c > 0$，则对大的$n$有$\mathbb{P}(\{0, \ldots, n\}) = (n + 1) c > 1$。两种情形都与$\mathbb{P}(\mathbb{N}) = 1$矛盾。像“随机选取一个自然数”这样的说法，在没有人给出权重之前是没有意义的。

::: pitfall pit:ps-weights-not-density (权重不必相等)
在有限集合上，我们常常采用相等的权重。在可数无限集合上，相等权重是不可能的，如反例所示。因此，在无限集合上的离散模型总是倾向于某些结果。当一个问题提到“一个随机整数”时，应询问它所指的权重是什么，或者是否意味着对$\{1, \ldots, n\}$上的公平选择的极限。
:::

::: check chk:ps-discrete
1. 在$\{1, 2, 3, \ldots\}$上，取$p(n) = 2^{-n}$。求第一次出现正面发生在抛掷次数能被3整除时的概率。
2. 对于哪些$c$，$p(n) = c \cdot 3^{-n}$（$n = 0, 1, 2, \ldots$）是权重函数？
3. 为什么@def:discrete-probability-space不适用于@sec:ps-beyond-finite中的无限次硬币抛掷？
:::
