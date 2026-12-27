---
title: 一个正规子群
---

## Lyndon、Hochschild 和 Serre 的谱序列

设$N$是$G$的正规子群，且$Q = G/N$。由@eq:grss-opening可知，函子$A \mapsto A^G$是从$G$-模到$Q$-模的函子$A \mapsto A^N$与函子$B \mapsto B^Q$的复合。

::: theorem thm:grss-lhs (兰兰、霍奇希尔德、塞雷) {lean="none: Mathlib has no the Lyndon Hochschild Serre spectral sequence"}
设$A$是$G$-模。群$H^q(N, A)$和$H_q(N, A)$自然地成为$Q$-模，并且有两个自然的第一象限谱序列
$$ E_2^{p,q} = H^p(Q, H^q(N, A)) \Rightarrow H^{p+q}(G, A) , \qquad E^2_{p,q} = H_p(Q, H_q(N, A)) \Rightarrow H_{p+q}(G, A) . $$ {#eq:grss-lhs}
:::

::: proof
一个 $Q$-模 $B$ 通过 $G \to Q$ 成为一个 $G$-模，且该函子是正合的。一个 $G$-模$B \to A$的同态，其像落在 $A^N$ 中。因此，该函子是 $A \mapsto A^N$ 的左伴随，且 $A \mapsto A^N$ 把内射模映为内射模（@prop:resl-adjoint）。因此 @thm:grss-grothendieck 适用。极限是 $H^{p+q}(G, A)$，第二页是 $H^p(Q, R^q(-)^N(A))$。

还需计算$R^q(-)^N(A)$作为群的结构。内射$G$-模也是内射$N$-模，因为限制到$N$有正合左伴随$\mathbb{Z}[G] \otimes_{\mathbb{Z}[N]} -$。因此，$G$-模$A$的内射分解$I$也是$N$-模$A$的内射分解，且$H^q(I^N) = H^q(N, A)$。群$Q$作用于$I^N$，从而也作用于$H^q(N, A)$。

对于同调，$A \mapsto A_N$是同一个正合函子的左伴随，该函子从$Q$-模到$G$-模，因此它把投射模映为投射模。另外$A_G = (A_N)_Q$，且投射$G$-模在$N$上也是投射模。现在使用@eq:grss-left。
:::

这是 **Lyndon-Hochschild-Serre 谱序列**（@fig:grss-lhs）。进行计算时，我们需要$Q$在余链上的作用。

::: figure fig:grss-lhs {fig=a10-grss-lhs width=0.95}
这是正规子群$N$及其商群$Q$的第二页。下边是$Q$以$A^N$为系数的上同调，左边是$N$的上同调在$Q$作用下的不变子群。
:::

::: proposition prop:grss-action-rows (对行的作用) {lean="none: the statement uses the Lyndon Hochschild Serre spectral sequence, which Mathlib does not have"}
设$x \in Q$是$g \in G$的类。在余链$f\colon N^q \to A$上，$x$对$H^q(N, A)$的作用是
$$ (g \cdot f)(n_1, \dots, n_q) = g\, f(g^{-1}n_1g, \dots, g^{-1}n_qg) . $$ {#eq:grss-action}
:::

::: proof
设$P \to \mathbb{Z}$是$\mathbb{Z}[G]$上的标准分解。它在$\mathbb{Z}[N]$上也是投射分解。群$G$通过$(gh)(y) = g\,h(g^{-1}y)$作用于$\operatorname{Hom}_N(P, A)$，而$N$的作用是恒等。因此群$H^q(\operatorname{Hom}_N(P, A))$是$Q$-模，并且它们构成从$G$-模到$Q$-模的δ函子。当$q > 0$时，它们在内射模上为$0$；当$q = 0$时，它们为$A^N$，且带有其作用。由@thm:drvf-universal可知，该δ函子是普遍的，因此它与@thm:grss-lhs中的δ函子同构，并且有相同的$Q$作用。

还需写出$N$-余链上的作用。在齐次形式下，$\operatorname{Hom}_N(P_q, A)$中的元素是$G^{q+1}$上的函数$h$，且满足$h(nx_0, \dots, nx_q) = n\,h(x_0, \dots, x_q)$。限制到$N^{q+1}$得到$N$的余链。右乘$\rho(x_0, \dots, x_q) = (x_0g, \dots, x_qg)$与$G$可交换，并且提升$\mathbb{Z}$的恒等映射。因此由@thm:resl-comparison可知，$h\rho$与$h$上同调等价。但$(gh\rho)(x_0, \dots, x_q) = g\,h(g^{-1}x_0g, \dots, g^{-1}x_qg)$。这就是@eq:grss-action的齐次形式。
:::

例如，设$N$以恒等变换作用于$A$。则$Q$通过$(g\varphi)(n) = g\varphi(g^{-1}ng)$作用于$H^1(N, A) = \operatorname{Hom}(N, A)$。如果$N$在$G$中也是中心元，则$(g\varphi)(n) = g\varphi(n)$。

## 膨胀与限制

设$f$是$Q$上的余链，取值于$A^N$。把它与$G \to Q$复合，得到$G$上的余链，取值于$A$。这定义了*膨胀*$\operatorname{inf}\colon H^n(Q, A^N) \to H^n(G, A)$。

::: corollary cor:grss-inflation-restriction (膨胀-限制序列) {lean="none: Mathlib has only the first three terms, in degree one"}
设$n \geq 1$，且对$0 < q < n$有$H^q(N, A) = 0$。则
$$ 0 \to H^n(Q, A^N) \xrightarrow{\ \operatorname{inf}\ } H^n(G, A) \xrightarrow{\ \operatorname{res}\ } H^n(N, A)^Q \xrightarrow{\ d_{n+1}\ } H^{n+1}(Q, A^N) \xrightarrow{\ \operatorname{inf}\ } H^{n+1}(G, A) $$ {#eq:grss-inflation-restriction}
正合。特别地，这对$n = 1$成立，且对$A$没有任何条件。
:::

::: proof
在行$0$与$n$之间，所有位置都是$0$。因此，第一个涉及$(0, n)$的微分是$d_{n+1}\colon E_2^{0,n} \to E_2^{n+1,0}$。在总次数$n$中，只剩下$(n, 0)$和$(0, n)$。没有非零微分到达$(n, 0)$，只有$d_{n+1}$到达$(n + 1, 0)$。因此，带边缘态射的序列正合，正如@thm:spsq-five-term的证明中那样。

*边缘映射。* 由@prop:grss-edges可知，第二个映射把$I^G$中的上循环类映到它在$H^n(I^N)$中的类，这就是限制。对于第一个映射，设$B$是$Q$-模，并视为$G$-模。设$B \to J$是$Q$-模的内射分解，$B \to I$是$G$-模的内射分解。它们在$G$-模的复形之间存在态射$\varphi\colon J \to I$，盖住$B$。由@prop:grss-edges可知，边缘映射是$H^n(Q, B) = H^n(J^Q) \to H^n(I^G) = H^n(G, B)$。它与连接态射可交换，并且在次数$0$上为恒等映射。膨胀也是如此。δ函子$H^\ast(Q, -)$是普遍的，所以两者相等。对于$B = A^N$，把它与$H^n(G, A^N) \to H^n(G, A)$复合，并利用自然性。
:::

这是**膨胀-限制序列**（@fig:grss-inflation）。在次数$1$时不需要定理：在$G$上、在$N$上为$0$的交叉同态，就是$Q$上的函数。从左边到下边的映射$d_{n+1}$在任意第一象限谱序列中都有专名。**横截**是微分$d_{n+1}\colon E_{n+1}^{0,n} \to E_{n+1}^{n+1,0}$。它的源是$E_2^{0,n}$的子对象，目标是$E_2^{n+1,0}$的商对象。

::: figure fig:grss-inflation {fig=a10-grss-inflation width=0.95}
膨胀与限制作为边缘映射，对应$n = 2$和$H^1(N, A) = 0$。第$q = 1$行为空，所以$d_3$是第一个离开$(0, 2)$的微分。它就是横截。
:::

::: check chk:grss-lhs
1. 对所有的$q > 0$，都有$H^q(N, A) = 0$。$H^n(G, A)$是什么？
2. 设$N$是一个自由群。哪些行可以非零？
3. 设$G = N \times Q$，且设$A$是平凡$G$-模。证明$\operatorname{res}\colon H^n(G, A) \to H^n(N, A)$是满射。这对横截有何推论？
:::
