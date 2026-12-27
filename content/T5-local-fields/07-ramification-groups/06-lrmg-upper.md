---
title: 上标编号法
---

下标编号属于$L$，它们适用于子群。赫尔布朗定理说明如何改变编号，使其适用于商群。

::: definition def:lrmg-upper (上标编号法)
$L/K$的分歧群的**上标编号**为
$$ G^v = G_{\psi_{L/K}(v)} \quad (v \geq -1) , \qquad \text{so} \quad G^{\varphi_{L/K}(u)} = G_u . $$ {#eq:lrmg-upper}
一个数$v$是上标编号中的断点，当且仅当对所有的$\varepsilon > 0$，$G^v \neq G^{v + \varepsilon}$成立。
:::

::: lean def:lrmg-upper
:::

这是同一群链，只是编号不同。我们有$G^{-1} = G$和$G^0 = G_0$。上标编号中的断点，是下标编号中的断点$t$所对应的数$\varphi_{L/K}(t)$。对于$\mathbb{Q}_2(\zeta_8)$，它们是$1$和$2$；对于$\mathbb{Q}_3(\zeta_9)$，它们是$0$和$\frac{3 + 3}6 = 1$。

::: theorem thm:lrmg-upper (上标编号法传递到商群) {lean="none: the proof needs Herbrand's theorem, which this library has not stated yet"}
设$H$是$G$的正规子群。对所有$v \geq -1$，
$$ (G/H)^v = G^vH/H . $$ {#eq:lrmg-upper-quotient}
:::

::: proof
设$M$为$H$的不变域，并设$u = \psi_{L/K}(v)$。由@eq:lrmg-tower得$u = \psi_{L/M}(\psi_{M/K}(v))$，故$\varphi_{L/M}(u) = \psi_{M/K}(v)$。赫尔布朗定理给出
$$ G^vH/H = G_uH/H = (G/H)_{\varphi_{L/M}(u)} = (G/H)_{\psi_{M/K}(v)} = (G/H)^v . $$
:::

上标编号由各部分的断点给出合成扩张的全部断点。@fig:lrmg-subquotient展示了同一域中的两条规则。

::: figure fig:lrmg-subquotient {fig=t5-lrmg-subquotient width=0.95}
$L = \mathbb{Q}_2(\zeta_8)$的两种编号法。中间一行是$G$的断点。上方：群$H = \operatorname{Gal}(L/\mathbb{Q}_2(i))$保持下标断点$3$，但其上标断点也是$3$，而非$2$。下方：商群$\operatorname{Gal}(\mathbb{Q}_2(\sqrt2)/\mathbb{Q}_2)$保持上标断点$2$，但其下标断点是$2$，而非$3$。
:::

::: example ex:lrmg-composite (一个域中的三个二次域)
域$L = \mathbb{Q}_2(\zeta_8)$包含$\mathbb{Q}_2(i)$、$\mathbb{Q}_2(\sqrt2)$和$\mathbb{Q}_2(\sqrt{-2})$。其中$-1$属于$7$的平方类，而$-2$属于$14$的平方类。由@ex:lrmg-quadratic-two可知，断点是$1$、$2$和$2$。对于二次扩张，下标断点与上标断点相等，因为在第一个断点之前$\varphi(u) = u$成立。

现在我们不用在$L$中做任何计算，就能找到$L$的链。由@thm:lrmg-upper可知，群$G^v$在$\mathbb{Q}_2(i)$上为平凡当且仅当$v > 1$，而在另外两个域上为平凡当且仅当$v > 2$。因此对$v \leq 1$，有$G^v = G$。对于$1 < v \leq 2$，它是这样的子群：在$\mathbb{Q}_2(i)$上为平凡，在$\mathbb{Q}_2(\sqrt2)$上不为平凡，所以是$\{1, \sigma_5\}$。对于$v > 2$，它是平凡的。反函数的斜率在$1$之前都是$1$，之后斜率为$2$。所以$\psi(1) = 1$和$\psi(2) = 3$，而这就是@ex:lrmg-zeta-eight的下标断点。
:::

::: corollary cor:lrmg-infinite (无限扩张) {lean="none: the statement uses infinite Galois groups with the upper numbering, which this library has not stated yet"}
设$\Omega/K$为无限伽罗瓦扩张，使得$K$在$\Omega$中的每个有限伽罗瓦扩张都有可分的剩余扩张，并设$G = \operatorname{Gal}(\Omega/K)$。对$v \geq -1$，令$G^v$为这样的$\sigma \in G$的集合：对$K$在$\Omega$中的每个有限伽罗瓦扩张$L$，其在$\operatorname{Gal}(L/K)$中的像都落在$\operatorname{Gal}(L/K)^v$中。则$G^v$是$G$的闭正规子群，且对每个这样的$L$，它在$\operatorname{Gal}(L/K)$中的像为$\operatorname{Gal}(L/K)^v$。
:::

::: proof
由@thm:igal-galois-limit可知，$G$是有限群$\operatorname{Gal}(L/K)$的逆极限。群$\operatorname{Gal}(L/K)^v$是正规子群。由@thm:lrmg-upper可知，对$L \subseteq L'$，映射$\operatorname{Gal}(L'/K) \to \operatorname{Gal}(L/K)$将$\operatorname{Gal}(L'/K)^v$映满到$\operatorname{Gal}(L/K)^v$。因此$G^v$是这些群的逆极限。它是闭的且正规。

还需证明$G^v \to \operatorname{Gal}(L/K)^v$是满射。设$s \in \operatorname{Gal}(L/K)^v$。对$\Omega$中每个有限 Galois 扩张$L' \supseteq L$，令$C_{L'}$为这样的$\sigma \in G$构成的集合：它在$\operatorname{Gal}(L/K)$中的像是$s$，且在$\operatorname{Gal}(L'/K)^v$中的像有定义。这个集合是闭的且非空的；由于域可以复合，这些集合中有限多个具有公共元。群$G$是紧的，所以所有$C_{L'}$的交非空，其中每个元素都落在$G^v$中，且其像是$s$。
:::

所以局部域的绝对伽罗瓦群有一条链$G^v$，它包含所有有限伽罗瓦扩张的链。对于下标编号，则不存在这样的链。

## 上标断点是整数吗？

数$\varphi_{L/K}(t)$是分数，其分母整除$\lvert G_0 \rvert$。在阿贝尔群的例子中，我们得到的是整数。这并非偶然。

::: theorem thm:lrmg-hasse-arf (哈塞-阿夫定理) {lean="none: the book states this result without a proof"}
设$L/K$为有限伽罗瓦扩张，其伽罗瓦群为阿贝尔群。则上标编号中的所有断点都是整数。
:::

这就是**哈斯-阿夫定理**。哈斯证明了有限剩余域的情形@hasse1930，阿夫证明了剩余扩张可分离的情形@arf1940。这里不给出证明，本卷中也没有任何证明用到它。证明见@serre1979，第五章第七节。当$G_1$的阶整除$p^2$时，@exr:lrmg-hasse-arf证明了该定理。

::: example ex:lrmg-breaks-s3 (群$S_3$的分数)
对于$x^3 - 2$在$\mathbb{Q}_3$上的分裂域，下标断点是$0$和$1$，且$\varphi(1) = \frac{\lvert G_1 \rvert}6 = \frac12$。对于$x^3 - 3$，下标断点是$0$和$3$，且$\varphi(3) = \frac32$。因此上标断点是$0, \frac12$和$0, \frac32$。群$S_3$不是阿贝尔群，该定理对它没有说明。
:::

在@fig:lrmg-s3中，$M/\mathbb{Q}_3(\zeta_3)$的断点$3$是整数，正是该定理对这种阿贝尔扩张所要求的。在$\mathbb{Q}_3$上，温和的一步把它变为$\varphi(3) = \frac32$。

::: figure fig:lrmg-s3 {fig=t5-lrmg-s3 width=0.95}
$M = \mathbb{Q}_3(\sqrt[3]3, \zeta_3)$的子域。步骤$M/\mathbb{Q}_3(\zeta_3)$的群是$A_3$，其下标断点为$3$。步骤$\mathbb{Q}_3(\zeta_3)/\mathbb{Q}_3$是温和的，断点为$0$。从三次域到$M$的步骤也是温和的。三次域不是$\mathbb{Q}_3$上的伽罗瓦扩张，所以没有断点。
:::

::: pitfall pit:lrmg-numbering (两条规则，两种编号方式)
下标编号用于子群，上标编号用于商群。两条规则不能混用：一般有$H^v \neq H \cap G^v$，且$G_u$的像不是$(G/H)_u$。使用书上的断点表之前，先确认它用的是哪种编号。有些书还会把数字整体平移$1$，这时无分歧扩张的断点是$0$。
:::

::: check chk:lrmg-upper
1. 两个二次扩张$\mathbb{Q}_2$的断点是$1$和$1$。它们的合成扩张中第三个断点是什么？并写出相应的域。
2. 求$x^3 - 3$在$\mathbb{Q}_3$上的分裂域中，对所有$v$的$G^v$。
3. 设$G$是阿贝尔群，恰好有两个下标断点$1$和$t$，且$\lvert G_0 \rvert = 9$和$\lvert G_t \rvert = 3$。哈斯-阿夫定理对$t$有什么说明？
:::
