---
title: p^n 次的循环扩张
---

本节中$K$是特征为$p$的任意域，$K_s$是$K$的代数闭包中的可分元素组成的域。$K$的$p$次循环扩张由$x^p - x - a$（@prop:kumm-artin-schreier）的一个根生成。那么次数是$p^2$时呢？库默尔理论给不出答案，因为在特征$p$下，$x^{p^n} - 1$只有根$1$。维特把元素$x$和$a$换成维特向量，并保留同样的方程。

对满足$pA = 0$的环$A$，映射$F$把各分量取$p$次幂，所以它也定义在$W_n(A)$上。令
$$ \wp: W_n(A) \to W_n(A) , \qquad \wp(y) = F(y) - y . $$ {#eq:lwit-wp}
这是加法群同态。对$n = 1$，它是$y \mapsto y^p - y$。域$K_s$的自同构$\sigma$按分量作用在$W_n(K_s)$上，给出环自同构$W_n(\sigma)$，并且它与$F$、$V$和$\wp$都交换。按@cor:lwit-unramified，我们记$W_n(\mathbb{F}_p) = \mathbb{Z}/p^n$，它是$W_n(K)$的一个子环。

## 希尔伯特第九定理的加法形式

::: lemma lem:lwit-hilbert90 (维特向量的希尔伯特90) {lean="none: Mathlib has Hilbert 90 for the multiplicative group, but not for Witt vectors"}
设$L/K$是特征为$p$的域的伽罗瓦扩张，其伽罗瓦群是阶为$m$的循环群，生成元为$\sigma$。对$y \in W_n(L)$，令$\operatorname{Tr}(y) = \sum_{j = 0}^{m - 1} \sigma^j(y)$。

1. $\operatorname{Tr}$把$W_n(L)$满射到$W_n(K)$上。
2. 如果$\operatorname{Tr}(y) = 0$，则对某个$z \in W_n(L)$有$y = \sigma(z) - z$。
:::

::: proof
*第1部分。* $\operatorname{Tr}(y)$被$\sigma$固定，所以它的分量在$K$中。我们对$n$用归纳法。当$n = 1$时，该映射是$K$-线性的，并由@thm:ftgt-dedekind知它不为零，因此满射到$K$上。设$n \geq 2$和$u \in W_n(K)$。选取$b \in L$，使$\operatorname{Tr}(b) = u_0$。向量$u - \operatorname{Tr}([b])$的第一个分量是$0$，所以该向量为$V(u')$加上$u' \in W_{n - 1}(K)$。由归纳假设得$u' = \operatorname{Tr}(y')$，于是$u = \operatorname{Tr}([b] + V(y'))$。

*第2部分。* 由第1部分，存在$c \in W_n(L)$使$\operatorname{Tr}(c) = 1$。对$1 \leq j \leq m$令$s_j = y + \sigma(y) + \dots + \sigma^{j - 1}(y)$。则$s_1 = y$、$s_m = 0$，且对$j < m$有$\sigma(s_j) = s_{j + 1} - y$。令$z' = \sum_{j = 1}^{m - 1} s_j\,\sigma^j(c)$。我们得到
$$ \sigma(z') = \sum_{j = 2}^{m} (s_j - y)\,\sigma^j(c) = \sum_{j = 1}^{m} (s_j - y)\,\sigma^j(c) = z' - y\operatorname{Tr}(c) = z' - y . $$
所以$z = -z'$满足所需性质。
:::

## 定理

::: theorem thm:lwit-artin-schreier (次数为$p^n$的循环扩张) {lean="none: Mathlib has no Artin-Schreier-Witt theory"}
设$K$是特征为$p$的域，$n \geq 1$，$a \in W_n(K)$。

1. 方程$\wp(y) = a$有解$y \in W_n(K_s)$。所有解都是$y + u$，其中$u \in \mathbb{Z}/p^n$。域$K(y) = K(y_0, \dots, y_{n - 1})$在$K$上是伽罗瓦的，且不依赖于$y$的选择。映射$\sigma \mapsto \sigma(y) - y$是单同态$\operatorname{Gal}(K(y)/K) \to \mathbb{Z}/p^n$。所以$K(y)/K$是循环扩张，次数整除$p^n$。
2. 次数为$p^n$当且仅当$a_0 \notin \wp(K)$。
3. $K$在$K_s$中每个次数整除$p^n$的循环扩张，都对某个$a$为$K(y)$。
4. 设$a, a' \in W_n(K)$给出扩张$K(y)$和$K(y')$，次数都是$p^n$。则$K(y) = K(y')$当且仅当$a' = ua + \wp(b)$，其中$u$是$\mathbb{Z}/p^n$的单位，$b \in W_n(K)$。
:::

::: proof
*第一部分.* 方程为$F(y) = y + a$。由@ex:lwit-s-one，带有指标$i$的分量是
$$ y_i^p = y_i + a_i + Q_i(y_0, \dots, y_{i - 1}, a_0, \dots, a_{i - 1}) . $$
我们按此顺序求解$y_0, y_1, \ldots$。每个多项式$x^p - x - c$的导数为$-1$，因此其根位于$K_s$。若$\wp(y) = \wp(y')$，则$u = y' - y$满足$F(u) = u$，所以$u_i^p = u_i$且$u \in W_n(\mathbb{F}_p)$。这给出了所有解。这些解在$K(y)$中有分量，因此$K(y)$与选择无关。对于$K_s$上关于$K$的自同构$\sigma$，也存在$\sigma(y)$为解，且$\sigma(K(y)) = K(y)$。所以$K(y)/K$是伽罗瓦扩张。令$\sigma(y) = y + u_\sigma$。由于$\sigma$固定$\mathbb{Z}/p^n$，故有$\sigma\tau(y) = y + u_\sigma + u_\tau$。若$u_\sigma = 0$，则$\sigma$固定所有$y_i$，因此映射$\sigma \mapsto u_\sigma$是单射的。

*第二部分.* 伽罗瓦群的像是$\mathbb{Z}/p^n$的子群。它不是整个群，当且仅当它包含于$p\mathbb{Z}/p^n$，即由满足$u_0 = 0$的$u$组成的集合。$\sigma(y) - y$的第一个分量是$\sigma(y_0) - y_0$。因此，次数小于$p^n$当且仅当$y_0 \in K$。由于$y_0^p - y_0 = a_0$以及$x^p - x - a_0$的所有根都是$y_0 + c$，其中$c \in \mathbb{F}_p$，这意味着$a_0 \in \wp(K)$。

*第三部分.* 设$L/K$是阶为$p^r$的循环扩张，满足$r \leq n$，生成元为$\sigma$。设$c = p^{n - r} \in \mathbb{Z}/p^n$。则$\operatorname{Tr}(c) = p^rc = 0$。由@lem:lwit-hilbert90，存在$y \in W_n(L)$满足$\sigma(y) = y + c$。设$a = \wp(y)$。则$\sigma(a) = a + \wp(c) = a$，所以$a \in W_n(K)$。对$0 < j < p^r$，有$\sigma^j(y) - y = jc \neq 0$。因此只有$\operatorname{Gal}(L/K)$的单位元固定$K(y)$，且由@thm:ftgt-fundamental得$K(y) = L$。

*第四部分.* 对$u \in \mathbb{Z}/p^n$，我们有$F(u) = u$和$\wp(uy) = u\wp(y)$。若$a' = ua + \wp(b)$，则$uy + b$是$a'$的解，所以$K(y') \subseteq K(y)$。两者的次数都是$p^n$，且域相同。反之，设$L = K(y) = K(y')$。映射$\sigma \mapsto \sigma(y) - y$和$\sigma \mapsto \sigma(y') - y'$是同构$\operatorname{Gal}(L/K) \to \mathbb{Z}/p^n$。因此第二个映射等于第一个映射乘以单位$u$后的$u$倍。故$b = y' - uy$被群固定，$b \in W_n(K)$，且$a' = \wp(uy + b) = ua + \wp(b)$。
:::

::: example ex:lwit-degree-four (四次循环扩张)
设$K = \mathbb{F}_2((t))$和$a = (t^{-1}, 0) \in W_2(K)$。当$S_1 = X_1 + Y_1 - X_0Y_0$时，方程$F(y) = y + a$是
$$ y_0^2 + y_0 = t^{-1} , \qquad y_1^2 + y_1 = t^{-1}y_0 . $$ {#eq:lwit-degree-four}
$t^{-1}$是否在$\wp(K)$中？若$c \in K$有极点，则$v(c^2 - c) = 2v(c)$是偶数。否则$v(c^2 - c) \geq 0$。所以$t^{-1} \notin \wp(K)$，且$L = K(y_0, y_1)$是次数为$4$的循环扩张。

生成元$\sigma$满足$\sigma(y) = y + 1$，由$y + (1, 0) = (y_0 + 1, \, y_1 + y_0)$给出。所以
$$ \sigma(y_0) = y_0 + 1 , \quad \sigma(y_1) = y_1 + y_0 , \qquad \sigma^2(y_0) = y_0 , \quad \sigma^2(y_1) = y_1 + 1 . $$
将$K$的赋值延拓到$L$。则$v(y_0) = -\frac12$，由$2v(y_1) = -1 - \frac12$得$v(y_1) = -\frac34$。所以$L/K$是完全分歧的，且$ty_1$是一致化元，其赋值为$\frac14$。@fig:lwit-tower展示该扩张塔。
:::

::: figure fig:lwit-tower {fig=t5-lwit-tower width=0.9}
$K = \mathbb{F}_2((t))$在@ex:lwit-degree-four中的次数为$4$的循环扩张。左图：两步扩张及其方程。右图：$\sigma$对生成元及其赋值的作用。下层是$t^{-1}$的阿廷–施莱尔扩张。上层右边的$t^{-1}y_0$来自多项式$S_1$。
:::

$K(y_0)$的任意二次扩张一般甚至不是$K$上的伽罗瓦扩张。多项式$S_1$挑选出使整个扩张成为循环的上层方程。

::: check chk:lwit-artin-schreier
1. 设 $K = \mathbb{F}_p$。对于哪些 $a \in W_n(\mathbb{F}_p)$，$K(y)$ 的次数为 $p^n$，并且属于哪个域？
2. 设 $K = \mathbb{F}_2((t))$ 和 $a = (0, t^{-1})$。求 $K(y)$ 及其次数。
3. 哪些域位于$K$与$L$之间，在@ex:lwit-degree-four中？
:::
