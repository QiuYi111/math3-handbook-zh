---
title: 范数群的指数
---

设$L/K$是局部域的有限扩张。$L^\times$中元素的范数构成$K^\times$的一个子群$N_{L/K}(L^\times)$，即范数群。它有多大？对于次数为$n$的无分歧扩张，指数为$n$（@prop:lunr-norm-units）。证明是通过单位的各层完成的。现在我们对所有素数次数的循环扩张做同样的事。

::: theorem thm:lrmg-norm-index (素数次数的范数指数) {lean="none: the proof is long and is left to a later pass"}
设$L/K$是局部域的伽罗瓦扩张，次数$r$为素数。则
$$ [K^\times : N_{L/K}(L^\times)] = r . $$ {#eq:lrmg-norm-index}
如果$L/K$在断点$t \geq 0$处完全分歧，则$N_{L/K}(L^\times)$包含$U_K^{(t + 1)}$且不包含$U_K^{(t)}$。
:::

我们有$e f = r$，所以$L/K$是非分歧或完全分歧的。第一种情况已完成。在第二种情况下$\ell = k$，共有$q$个元素。我们记$L/K$的范数和迹分别为$N$和$\operatorname{Tr}$。由于$L = K(\Pi)$是完全分歧的，$\pi = N(\Pi)$是$K$的一致化元。$K^\times$中的每个元素都是$\pi^mu$乘以一个单位$u$，而$L^\times$中的每个元素都是$\Pi^mw$乘以一个单位$w$。所以
$$ [K^\times : N(L^\times)] = [U_K : N(U_L)] . $$ {#eq:lrmg-units-index}

*驯服情形.* 设$r$不同于剩余特征$p$。则$G_1 = 1$，所以$t = 0$；由@cor:lrmg-structure得$r$整除$q - 1$。$L$中的单位$w$对所有$\sigma$满足$\sigma(w) \equiv w \pmod \Pi$，所以$N(w) \equiv w^r$。因此$N(w)$在$k^\times$中的类是$r$次幂。反之，设$u$是$K$中的单位，其类是$r$次幂。多项式$x^r - \bar u$在$k$中有一个单根，所以由@prop:lhen-newton得$u = y^r$，其中$y \in U_K$。于是$u = N(y)$。因此$N(U_L)$是$k^{\times r}$的逆像。群$k^\times$是阶为$q - 1$的循环群，所以$k^{\times r}$的指数为$r$。这在驯服情形下证明了定理，因为$U_K^{(1)}$包含于$N(U_L)$，而$U_K$不在其中。

## $\Pi$ 的幂的迹

现在设 $r = p$。群 $G$是一个 $p$-群，因此 $G = G_1$且 $t \geq 1$。所有 $\sigma \neq 1$都有 $i_G(\sigma) = t + 1$。我们需要了解迹的大小。

::: lemma lem:lrmg-trace ($\Pi^m\mathcal{O}_L$的迹) {lean="none: the proof needs the different of a totally ramified extension of degree p, which this library has not stated yet"}
对于$m \geq 0$我们有$\operatorname{Tr}(\Pi^m\mathcal{O}_L) = \pi^{s(m)}\mathcal{O}_K$与
$$ s(m) = \Bigl\lfloor \frac{m + (p - 1)(t + 1)}p \Bigr\rfloor = t + \Bigl\lceil \frac{m - t}p \Bigr\rceil . $$ {#eq:lrmg-trace}
:::

::: proof
设$g(x)$是$\Pi$关于$K$的最小多项式。则$g'(\Pi) = \prod_{\sigma \neq 1}(\Pi - \sigma(\Pi))$的赋值为$d = (p - 1)(t + 1)$。欧拉公式@eq:ramk-euler来自$\frac1{g(x)}$的部分分式，因此它在$K$上也成立：$\frac{\Pi^j}{g'(\Pi)}$的迹在$0 \leq j \leq p - 2$处为$0$，在$j = p - 1$处为$1$。在$x = 0$处的相同部分分式给出
$$ \operatorname{Tr}\Bigl( \frac1{\Pi\,g'(\Pi)} \Bigr) = -\frac1{g(0)} , $$ {#eq:lrmg-euler-zero}
一个赋值元素 $-1$。具有 $0 \leq j < p$ 的幂 $\Pi^j$ 是 $\mathcal{O}_L$ 关于 $\mathcal{O}_K$ 的一组基。所以
$$ \operatorname{Tr}\bigl( g'(\Pi)^{-1}\mathcal{O}_L \bigr) = \mathcal{O}_K , \qquad \operatorname{Tr}\bigl( \Pi^{-1}g'(\Pi)^{-1}\mathcal{O}_L \bigr) \not\subseteq \mathcal{O}_K . $$

设 $s = \lfloor \frac{m + d}p \rfloor$。则 $\Pi^m\mathcal{O}_L = \Pi^{m + d}g'(\Pi)^{-1}\mathcal{O}_L$包含于 $\pi^sg'(\Pi)^{-1}\mathcal{O}_L$，所以其迹位于 $\pi^s\mathcal{O}_K$。另一方面 $m + d \leq p(s + 1) - 1$。因此 $\Pi^m\mathcal{O}_L$包含 $\pi^{s + 1}\Pi^{-1}g'(\Pi)^{-1}\mathcal{O}_L$，且其迹不包含于 $\pi^{s + 1}\mathcal{O}_K$。迹是 $\mathcal{O}_K$-子模 of $K$，所以它是 $\pi^s\mathcal{O}_K$。$s(m)$的第二种形式由 $\lfloor \frac{x + p - 1}p \rfloor = \lceil \frac xp \rceil$对整数 $x$推出。
:::

我们需要的值是 $s(m) > m$ 对于 $m < t$，然后 $s(t) = t$，以及 $s(t + p(m - t)) = m$ 对于 $m \geq t$。

## 逐级的范数水平

设 $\psi = \psi_{L/K}$。函数 $\varphi_{L/K}$在 $1$处斜率为上升，直到 $t$，之后斜率为 $\frac1p$。因此对于整数 $m$
$$ \psi(m) = m \quad (0 \leq m \leq t) , \qquad \psi(m) = t + p(m - t) \quad (m \geq t) . $$ {#eq:lrmg-psi-prime}

::: lemma lem:lrmg-norm-filtration (各层上的范数) {lean="none: the proof needs the trace of the powers of the maximal ideal, which this library has not stated yet"}
设$L/K$是完全分圆且循环的，次数为$p$，断裂点为$t$和$\pi = N(\Pi)$。对每个$m \geq 0$，范映射将$U_L^{(\psi(m))}$映到$U_K^{(m)}$，并将$U_L^{(\psi(m) + 1)}$映到$U_K^{(m + 1)}$。因此它给出了商群之间的同态$N_m$。对于$m = 0$，它是$x \mapsto x^p$在$k^\times$上的映射。对于$m \geq 1$，我们将$1 + a\Pi^{\psi(m)}$的类与$1 + a\pi^m$的类以$\bar a \in k$相等。然后
$$ N_m(x) = \begin{cases} x^p & \text{for } 1 \leq m < t , \\ x^p - \beta x & \text{for } m = t , \\ \beta_mx & \text{for } m > t , \end{cases} $$ {#eq:lrmg-norm-levels}
具有 $\beta, \beta_m \in k^\times$。映射 $N_m$在 $m \neq t$下是双射的。对于 $m = t$，其核和余核各有 $p$个元素。
:::

::: proof
设 $y \in \Pi^n\mathcal{O}_L$ 与 $n \geq 1$。$1 + y$ 的范数是 $1 + \sigma(y)$ 的乘积。我们将它展开为对 $G$ 的子集 $S$ 的求和，得到乘积 $\prod_{\sigma \in S} \sigma(y)$。空集对应于 $1$，单元素集合对应于 $\operatorname{Tr}(y)$，而 $S = G$ 对应于 $N(y)$。设 $S$ 包含 $j$ 个元素，其中包含 $1 < j < p$。群 $G$ 的阶为 $p$，作用于这些子集上通过平移，且没有任何子集是固定的。因此，这些子集构成轨道，每个轨道包含 $p$ 个元素，对轨道上的求和即为 $\Pi^{jn}\mathcal{O}_L \subseteq \Pi^{2n}\mathcal{O}_L$ 中某元素的迹。故
$$ N(1 + y) \equiv 1 + \operatorname{Tr}(y) + N(y) \pmod{\pi^{s(2n)}} . $$ {#eq:lrmg-norm-expansion}
这里$\operatorname{Tr}(y) \in \pi^{s(n)}\mathcal{O}_K$和$N(y) \in \pi^n\mathcal{O}_K$。对于$y = a\Pi^n$与$a \in \mathcal{O}_K$，我们有$N(y) = a^p\pi^n$和$\operatorname{Tr}(y) = a\operatorname{Tr}(\Pi^n)$。

*水平 $0$.* 一个单位 $w$满足 $N(w) \equiv w^p \pmod \Pi$，且 @eq:lrmg-norm-expansion与 $n = 1$表明 $U_L^{(1)}$进入 $U_K^{(1)}$。映射 $x \mapsto x^p$在有限域 $k$上是双射的。

*水平 $1 \leq m < t$.* 取 $n = m$。然后 $s(2m) \geq s(m) \geq m + 1$。所以 $N(1 + a\Pi^m) \equiv 1 + a^p\pi^m \pmod{\pi^{m + 1}}$。

*水平 $t$.* 这里 $s(t) = t$ 和 $s(2t) \geq s(t + 1) = t + 1$。$\Pi^t\mathcal{O}_L$ 的每一个元素是某些 $a\Pi^t$ 与 $a \in \mathcal{O}_K$ 以及 $\Pi^{t + 1}\mathcal{O}_L$ 的一个元素之和。$\Pi^{t + 1}\mathcal{O}_L$ 的迹是 $\pi^{t + 1}\mathcal{O}_K$，但 $\Pi^t\mathcal{O}_L$ 的迹是 $\pi^t\mathcal{O}_K$。所以 $\operatorname{Tr}(\Pi^t) = -b\pi^t$ 与 $K$ 的单位 $b$ 相乘。利用 $\beta = \bar b$，我们得到公式 $x^p - \beta x$。

*水平$m > t$。* 取$n = \psi(m) = t + p(m - t)$。然后$n > m$，因此$N(y) \in \pi^{m + 1}\mathcal{O}_K$。另外$s(n) = m$和$s(2n) \geq s(n + 1) = m + 1$。与水平$t$一样，$\Pi^n$的迹的赋值恰好是$m$，由此得到$\beta_mx$。

所有情况下，对$y \in \Pi^{\psi(m) + 1}\mathcal{O}_L$，都有$N(1 + y) \in U_K^{(m + 1)}$，可由对$s(n)$的相同估计得出。因此$N_m$是完全定义的。

*$m = t$的核。* 它是$x^p - \beta x$在$k$中的根的集合，因此至多有$p$个元素。对$\sigma \in G$，元素$\frac{\sigma(\Pi)}\Pi$属于$U_L^{(t)}$，且其范数为$1$。所以$\theta_t(\sigma)$在核中。由@thm:lrmg-quotients，$\theta_t$在$G = G_t$上是单射，这给出$p$个元素。映射$N_t$是从$k$到$k$的同态，因此其像的指数为$p$。
:::

核是群$\theta_t(G)$。因此，伽罗瓦群本身就位于范数损失因子$p$的层次，正如@fig:lrmg-norm所示。

::: figure fig:lrmg-norm {fig=t5-lrmg-norm width=0.95}
在断点$t = 2$和$p = 2$处各单位层的范数，如$\mathbb{Q}_2(\sqrt2)$那样。$L$的第$\psi(m)$层映到$K$的第$m$层。除$m = t$处外，映射在每一层都是双射。在该处，核与余核都有$p$个元素。
:::

::: proof of=thm:lrmg-norm-index
尚余$r = p$时的完全分歧扩张的情形。

*群$U_K^{(t + 1)}$由范数构成。* 设$u \in U_K^{(m)}$且$m > t$。由于$N_m$是满射，存在$w_m \in U_L^{(\psi(m))}$使$u \cdot N(w_m)^{-1} \in U_K^{(m + 1)}$。我们继续处理这个商。乘积$w = w_mw_{m + 1} \cdots$由@prop:lcdv-filtration收敛。范数是连续的，因为它是连续映射$\sigma$的乘积。所以$N(w) = u$。

*指数。* 当$m < t$时，映射$N_m$是满射。因此每个$u \in U_K$都是范数与$U_K^{(t)}$中元素的乘积，并且
$$ [U_K : N(U_L)] = [U_K^{(t)} : U_K^{(t)} \cap N(U_L)] . $$
设$w \in U_L$且$N(w) \in U_K^{(t)}$。当$m < t$时，映射$N_m$是单射，所以$w \in U_L^{(t)}$。因此$U_K^{(t)} \cap N(U_L) = N(U_L^{(t)})$。这个群包含$U_K^{(t + 1)}$，它在$U_K^{(t)}/U_K^{(t + 1)}$中的像就是$N_t$的像。所以指数为$p$。结合@eq:lrmg-units-index，即可证明定理。
:::

::: example ex:lrmg-norms-three (来自$\mathbb{Q}_2(\sqrt3)$的范数)
断点为$t = 1$。因此范数群包含$U^{(2)} = 1 + 4\mathbb{Z}_2$，且在$\mathbb{Q}_2^\times$中的指数为$2$。它包含所有平方元。$\sqrt3$、$1 + \sqrt3$和$3 + \sqrt3$的范数分别是$-3$、$-2$和$6$。用@ex:lcdv-square-classes-two的记号，它们分别是类$5$、$14$和$6$。所以范数群是这些类的并集
$$ 1, 5, 6, 14 . $$
数$-1$、$2$和$3$不是范数：方程$x^2 - 3y^2 = -1$在$\mathbb{Q}_2$中无解。域$\mathbb{Q}_2(\sqrt3)$是分歧的，但仍有半数单位是范数。
:::

::: example ex:lrmg-norms-two (来自$\mathbb{Q}_2(\sqrt2)$的范数)
这里$t = 2$。因此$1 + 8\mathbb{Z}_2$由范数构成，而$1 + 4\mathbb{Z}_2$不是。故$5$不是范数。$1 + \sqrt2$的范数$-1$和$2 + \sqrt2$的范数$2$说明这些类为$1, 2, 7, 14$。由于$3 \equiv -5 \pmod 8$，数$3$是$-5$乘以平方，所以它也不是范数。
:::

$\mathbb{Q}_2$的两个不同二次扩张有不同的范数群。这并非偶然。对局部域$K$，映射$L \mapsto N_{L/K}(L^\times)$是$K$的有限阿贝尔扩张与$K^\times$中有限指数的开子群之间的双射，指数为$[L : K]$。这是局部类域论的主定理，T6证明了它。对非阿贝尔扩张，范数群的指数小于扩张次数。第11章在二次情形中使用希尔伯特符号。

::: check chk:lrmg-norm-index
1. 求$\mathbb{Q}_3(\sqrt3)$在$\mathbb{Q}_3^\times$中的范数群。
2. 对$p = 3$、$t = 1$和$m = 0, 1, 2, 3, 4$，计算$s(m)$。
3. 证明中在哪里用到$k$的有限性？
:::
