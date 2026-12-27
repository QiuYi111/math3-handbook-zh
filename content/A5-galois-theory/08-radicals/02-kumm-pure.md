---
title: 纯方程
---

最简单的可用根式求解的方程是纯方程$x^n = a$。本节求它们的伽罗瓦群。当基域包含$n$次单位根时，该群是循环群。在$\mathbb{Q}$上还需要添入单位根；对于$x^5 - 2$，该群的阶为20。

## 当域包含单位根时

设 $n \geq 1$。域 $K$ 中一个原始的 $n$ 次单位根是阶恰好为 $n$ 的元素 $\zeta \in K^\times$。如果 $K$ 中存在这样的元素，则 $1, \zeta, \dots, \zeta^{n-1}$ 有 $n$ 个不同的 $x^n - 1$ 的根，因此它们都是其所有根。在 $\mathbb{C}$ 中取 $\zeta_n = e^{2\pi i/n}$。若 $\alpha^n = a \neq 0$，则 $x^n - a$ 的根为 $\alpha, \zeta\alpha, \dots, \zeta^{n-1}\alpha$。

::: theorem thm:kumm-pure (包含单位根的域上的纯方程)
设$K$是特征为0的域，包含本原$n$次单位根$\zeta$。设$a \in K$且$a \neq 0$，并设$L = K(\alpha)$满足$\alpha^n = a$。则：

1. $L$是$x^n - a$的分裂域，且$L/K$是伽罗瓦扩张。
2. 对每一个$\sigma \in \operatorname{Gal}(L/K)$，都存在唯一的$k_\sigma \in \mathbb{Z}/n$满足$\sigma(\alpha) = \zeta^{k_\sigma}\alpha$。映射$\sigma \mapsto k_\sigma$是一个单射同态$\operatorname{Gal}(L/K) \to \mathbb{Z}/n$。
3. 所以 $\operatorname{Gal}(L/K)$ 是某个阶的循环群，其阶 $d$ 整除 $n$、$[L : K] = d$ 和 $\alpha^d \in K$。特别地，$d = n$ 当且仅当 $x^n - a$ 在 $K$ 上不可约。
:::

::: proof
1. 根$\zeta^k\alpha$都在$L$中，且彼此不同，因为$\alpha \neq 0$。所以$L$是可分多项式$x^n - a$的分裂域；由@thm:ftgt-galois-equiv可知，$L/K$是伽罗瓦扩张。
2. $\sigma(\alpha)$是$x^n - a$的根，所以对模$n$恰好有一个$k$使$\sigma(\alpha) = \zeta^k\alpha$成立。由于$\sigma$固定$\zeta \in K$，
$$ \sigma\tau(\alpha) = \sigma(\zeta^{k_\tau}\alpha) = \zeta^{k_\tau}\zeta^{k_\sigma}\alpha , $$
所以$k_{\sigma\tau} = k_\sigma + k_\tau$。如果$k_\sigma = 0$，那么$\sigma$固定$\alpha$和$K$，所以$\sigma$在$L = K(\alpha)$上是恒等映射。
3. 循环群$\mathbb{Z}/n$的子群是循环群，其阶$d$整除$n$。于是由@thm:ftgt-galois-equiv得$[L : K] = \lvert\operatorname{Gal}(L/K)\rvert = d$。设$\sigma$生成该群。它的像$k_\sigma$在$\mathbb{Z}/n$中的阶为$d$，所以$dk_\sigma \equiv 0 \pmod n$，且
$$ \sigma(\alpha^d) = \zeta^{dk_\sigma}\alpha^d = \alpha^d . $$
所以整个群都固定$\alpha^d$，而@thm:ftgt-galois-equiv固定$\alpha^d \in K$。最后，$x^n - a$不可约，当且仅当$\alpha$在$K$上的次数为$n$，也就是当且仅当$d = n$。
:::

::: lean thm:kumm-pure
:::

::: definition def:kumm-kummer (Kummer 扩张)
设$K$是特征为0的域，包含本原$n$次单位根。满足$\alpha^n \in K$的扩张$K(\alpha)/K$称为指数为$n$的**Kummer扩张**。
:::

::: lean def:kumm-kummer
:::

::: example ex:kumm-pure-examples (三个纯方程)
1. 在$K = \mathbb{Q}(\omega)$上，多项式$x^3 - 2$是不可约的：若其在$K$中有根，则该根对$\mathbb{Q}$的次数至多为2，但$\sqrt[3]{2}$的次数为3。因此，$\operatorname{Gal}(K(\sqrt[3]{2})/K)$是一个3阶的循环群，由$\sqrt[3]{2} \mapsto \omega\sqrt[3]{2}$生成。
2. 在$K = \mathbb{Q}(i)$上，以$\zeta = i$和$n = 4$为条件，取$a = 4$和$\alpha = \sqrt 2$。这里$d = 2$，而且确实$\alpha^2 = 2 \in K$和$x^4 - 4 = (x^2 - 2)(x^2 + 2)$。
3. 在$K = \mathbb{Q}(i)$上，域$\mathbb{Q}(\sqrt[4]{2}, i)$相对于$\mathbb{Q}$的次数为8（第六章），因此相对于$K$的次数为4。所以$x^4 - 2$在$K$上不可约，该群是阶为4的循环群，由$\sqrt[4]{2} \mapsto i\sqrt[4]{2}$生成。
:::

## 方程$x^5 = 2$在有理数范围内的解

在$\mathbb{Q}$上，单位根缺失，群随之增长。设$\alpha = \sqrt[5]{2}$为实数第五次根，且$\zeta = \zeta_5$。方程$x^5 - 2$的五个根为$\alpha_k = \zeta^k\alpha$，对应$k \in \mathbb{Z}/5$，是正五边形的顶点（@fig:kumm-x5-minus-2-roots）。

::: figure fig:kumm-x5-minus-2-roots {fig=a5-kumm-x5-minus-2-roots width=0.7}
五个根 $\alpha_k = \zeta^k\alpha$ of $x^5 - 2$ 在半径为 $\alpha = \sqrt[5]{2} \approx 1.1487$ 的圆上构成一个正五边形。实根 $\alpha_0$ 位于正实轴上。复共轭将 $\alpha_1$ 与 $\alpha_4$ 交换，将 $\alpha_2$ 与 $\alpha_3$ 交换。
:::

::: proposition prop:kumm-x5-minus-2 (x⁵ − 2 的伽罗瓦群) {lean="none: the statement is a computation in the splitting field of x^5 - 2 over Q, which Mathlib does not carry out"}
$x^5 - 2$的分裂域$L = \mathbb{Q}(\alpha, \zeta)$在$\mathbb{Q}$上的次数为20。对每个$\sigma \in \operatorname{Gal}(L/\mathbb{Q})$，存在$a \in (\mathbb{Z}/5)^\times$和$b \in \mathbb{Z}/5$使$\sigma(\zeta) = \zeta^a$且$\sigma(\alpha) = \zeta^b\alpha$，于是$\sigma(\alpha_k) = \alpha_{ak + b}$。把$\sigma$映到$k \mapsto ak + b$的映射是$\operatorname{Gal}(L/\mathbb{Q})$到由$\mathbb{Z}/5$上满足$a \neq 0$的映射$k \mapsto ak + b$所成群$F_{20}$的同构。
:::

::: proof
根据艾森斯坦准则在 2 上（@thm:irrt-eisenstein），$x^5 - 2$不可约，因此 $[\mathbb{Q}(\alpha) : \mathbb{Q}] = 5$。由 @lem:rcc-prime-power得 $[\mathbb{Q}(\zeta) : \mathbb{Q}] = 4$。两者均整除 $[L : \mathbb{Q}]$，由层律可知，20 整除它。但 $L = \mathbb{Q}(\zeta)(\alpha)$，且 $\alpha$在 $\mathbb{Q}(\zeta)$上的次数至多为 5，故 $[L : \mathbb{Q}] \leq 20$。因此 $[L : \mathbb{Q}] = 20$，且伽罗瓦群 $G$有 20 个元素。

每个$\sigma \in G$将$\zeta$映射到一个原始五次单位根，$\zeta^a$与$a \neq 0$，并将$\alpha$映射到一个根$\zeta^b\alpha$。于是$\sigma(\alpha_k) = \sigma(\zeta)^k\sigma(\alpha) = \zeta^{ak + b}\alpha = \alpha_{ak + b}$。因此$\sigma$通过$k \mapsto ak + b$作用于索引。这是一个同态，因为复合自同构会使其在根上的作用也复合。它是单射的，因为$\sigma$由$\sigma(\alpha)$和$\sigma(\zeta)$唯一确定。两个群都有20个元素，所以它是同构。
:::

这个群$F_{20}$有一个正常的平移子群$T = \{k \mapsto k + b\}$，阶为5，且$F_{20}/T \cong (\mathbb{Z}/5)^\times$是阶为4的循环群。因此$F_{20}$是可解群，其导出列是$F_{20} \supset T \supset 1$。直到共轭，它的子群有：平凡群、阶为2的$\{k \mapsto \pm k\}$、阶为4的$\{k \mapsto ak\}$、阶为5的$T$、阶为10的$D_5 = \{k \mapsto \pm k + b\}$，以及自身$F_{20}$。根据基本定理，每个子群都有一个不变域：

- 这些映射$k \mapsto ak$固定$\alpha_0 = \alpha$，它们的阶为4$= [L : \mathbb{Q}(\alpha)]$，因此恰好固定$\mathbb{Q}(\alpha)$；
- 翻译使$\zeta$不变，因此也使$\mathbb{Q}(\zeta)$不变，其度数为4的$= 20/5$不变；
- $D_5$固定$\sqrt 5 = \zeta - \zeta^2 - \zeta^3 + \zeta^4$，因为$a = \pm 1$将$\{\zeta, \zeta^4\}$和$\{\zeta^2, \zeta^3\}$映射到自身，所以$D_5$固定$\mathbb{Q}(\sqrt 5)$；
- 这些映射固定$k \mapsto \pm k$和$\alpha$以及$\sqrt 5$，因此也固定$\mathbb{Q}(\alpha, \sqrt 5)$，其度为$10$。

映射$k \mapsto -k$是复共轭。@fig:kumm-f20-lattices绘制了两个晶格。

::: figure fig:kumm-f20-lattices {fig=a5-kumm-f20-lattices width=0.95}
左图：$F_{20}$的所有共轭子群及其阶数，其中正规子群$1$$T$$D_5$$F_{20}$已标出。右图：$\mathbb{Q}$与$L = \mathbb{Q}(\sqrt[5]{2}, \zeta_5)$之间的匹配域及其相对于$\mathbb{Q}$的次数。阶为4的子群匹配$\mathbb{Q}(\sqrt[5]{2})$，其五个共轭子群分别匹配五个域$\mathbb{Q}(\alpha_k)$。
:::

同样的论证适用于域$K$中特征为0的任意$n$和任意$a \neq 0$。设$\alpha$是$x^n - a$的一个根，设$\zeta$是原始$n$次单位根，且设$\alpha_k = \zeta^k\alpha$。则每个$K(\alpha, \zeta)$关于$K$的自同构作用于索引上时满足$k \mapsto ck + b$，其中$c \in (\mathbb{Z}/n)^\times$和$b \in \mathbb{Z}/n$成立。因此，$x^n - a$的伽罗瓦群是这些映射构成的群的子群，该群是A3的半直积$\mathbb{Z}/n \rtimes (\mathbb{Z}/n)^\times$。该群是可解群，其平移构成正规阿贝尔子群，商群也是阿贝尔群。所以每一个纯方程的伽罗瓦群都是可解的（@thm:solv-closure）。

::: check chk:kumm-pure
1. $x^3 - 5$相对于$\mathbb{Q}(\omega)$的伽罗瓦群是什么？$x^3 - 8$呢？
2. 在$\mathbb{Q}(i)$上，求$d$关于$x^4 + 4$的值，并验证$\alpha^d \in \mathbb{Q}(i)$在根$\alpha$处成立。
3. 在$F_{20}$中，计算$k \mapsto 2k + 1$与$k \mapsto 3k$的复合，按两种顺序进行。
:::
