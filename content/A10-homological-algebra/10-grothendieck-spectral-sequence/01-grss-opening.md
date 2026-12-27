---
title: 两步得到一个答案
---

设$N$是$G$的正规子群，并设$Q = G/N$。若$n \in N$固定$a$，则$n(ga) = g(g^{-1}ng)a = ga$。因此$G$作用于$A^N$，$N$在其中起恒等作用。所以$A^N$是$Q$-模，且
$$ A^G = (A^N)^Q . $$ {#eq:grss-opening}
这是一个问题的$n = 0$情形。我们能否从较小群$N$和$Q$的上同调中找出$H^n(G, A)$？

一个初步猜测是 $H^n(G, A) \cong H^n(Q, A^N)$。它对 $N = G$ 是错误的。一个更好的猜测让所有群 $H^q(N, A)$ 参与。群 $Q$ 作用于它们的每一个，正如我们将看到的，因此群 $H^p(Q, H^q(N, A))$ 有意义。对于 $p = q = 0$，这正是 @eq:grss-opening 的右边。

::: example ex:grss-opening (六阶对称群)
设$G = S_3$、$N = C_3$和$Q = C_2$，且有$A = \mathbb{Z}$。由@thm:grco-cyclic可知，群$H^q(N, \mathbb{Z})$对$q = 0, 1, 2, \dots$是$\mathbb{Z}, 0, \mathbb{Z}/3, 0, \mathbb{Z}/3, \dots$的。一个对换作用于$C_3$的方式为$s \mapsto s^{-1}$。它作用于$H^2(C_3, \mathbb{Z}) \cong \operatorname{Hom}(C_3, \mathbb{Q}/\mathbb{Z})$的方式为$-1$。由@prop:grco-cyclic-ring可知，群$H^{2k}(C_3, \mathbb{Z})$由$H^2$的一个生成元的$k$次幂生成。该作用保持乘积，因此在$(-1)^k$处成立。

对于$q > 0$，$H^q(N, \mathbb{Z})$的阶是奇数。所以$H^p(C_2, H^q(N, \mathbb{Z})) = 0$对于$p > 0$（@cor:grco-annihilate）。对于$p = 0$，我们得到不变量，当$4$整除$q$时为$\mathbb{Z}/3$，否则为$0$。对于$q = 0$，我们得到$H^p(C_2, \mathbb{Z}) = \mathbb{Z}, 0, \mathbb{Z}/2, 0, \mathbb{Z}/2, \dots$。现在我们将所有具有$p + q = n$的群归为一类：

| $n$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $p = n$, $q = 0$ | $\mathbb{Z}$ | $0$ | $\mathbb{Z}/2$ | $0$ | $\mathbb{Z}/2$ | $0$ | $\mathbb{Z}/2$ | $0$ | $\mathbb{Z}/2$ |
| $p = 0$, $q = n$ | | $0$ | $0$ | $0$ | $\mathbb{Z}/3$ | $0$ | $0$ | $0$ | $\mathbb{Z}/3$ |
| 合计 | $\mathbb{Z}$ | $0$ | $\mathbb{Z}/2$ | $0$ | $\mathbb{Z}/6$ | $0$ | $\mathbb{Z}/2$ | $0$ | $\mathbb{Z}/6$ |
:::

最后一行从$n = 1$开始以$4$为周期。$H^n(S_3, \mathbb{Z})$成立吗？对于$n = 1$和$n = 2$我们可以检验：$\operatorname{Hom}(S_3, \mathbb{Z}) = 0$，并且$H^2(S_3, \mathbb{Z}) \cong \operatorname{Hom}(S_3, \mathbb{Q}/\mathbb{Z}) = \mathbb{Z}/2$，因为$S_3$的交换子群是$C_3$。我们将看到整行都是正确的（@sec:grss-tables）。

但情况并不总是这么容易。对于$C_2 \subseteq C_4$和$A = \mathbb{F}_2$，所有群$H^q(N, A)$和$H^p(Q, H^q(N, A))$都是$\mathbb{F}_2$。所以有$n + 1$个群$\mathbb{F}_2$满足$p + q = n$。但$H^n(C_4, \mathbb{F}_2)$的阶是$2$。小群给出了上界，微分去掉其中一部分。群$H^p(Q, H^q(N, A))$是谱序列的第二页。

::: check chk:grss-opening
1. 取$G = C_2 \times C_2$,$N = C_2 \times 1$和$A = \mathbb{Q}$。群$H^p(Q, H^q(N, A))$中哪些非零？你对$H^n(G, \mathbb{Q})$有什么预期？
2. 取 $N = G$。哪些群 $H^p(Q, H^q(N, A))$ 非零？$p + q = n$ 的和是多少？
3. 设$a \in A$由$N$确定，且设$x \in Q$。证明元素$ga$对$x$中的任意$g$都相同。
:::
