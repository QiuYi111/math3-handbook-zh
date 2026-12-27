---
title: 驯扩张
---

次数为$n$的艾森斯坦多项式有$n$个系数。如果剩余特征不整除$n$，那么一个数就足够了。

::: definition def:lunr-tame (驯分歧扩张)
设$K$完备，具有离散赋值，剩余特征为$p \geq 0$。有限扩张$L/K$称为**驯分歧扩张**，如果$\ell/k$可分且$p$不整除$e(L/K)$。当$p = 0$时，第二个条件总成立。
:::

::: lean def:lunr-tame
:::

我们简称其为“驯”。每个无分歧扩张都是驯的。不是驯的扩张称为“野”的，第七章度量它有多野。

::: theorem thm:lunr-tame (完全分歧驯扩张) {lean="none: the proof is long and is left to a later pass"}
设$K$完备且带有离散赋值，设$e \geq 1$不可被残差特征整除。

1. 对$K$的每个一致化子$\pi'$和$x^e - \pi'$的每个根$\Pi$，域$K(\Pi)$是$K$上次数为$e$的完全分歧扩张。
2. 设$L/K$是次数为$e$的完全分歧扩张。则存在$K$的一致化子$\pi'$和$L$的一致化子$\Pi$，使得
$$ L = K(\Pi) , \qquad \Pi^e = \pi' . $$ {#eq:lunr-tame}
:::

::: proof
第一部分成立，因为$x^e - \pi'$是艾森斯坦多项式。对于第二部分，设$\Pi_0$为$L$的任一素元（uniformizer）。则$\Pi_0^e = u\pi$，其中$u \in U_L$。$L$与$K$的剩余域相同，因此存在$w \in U_K$，它属于$u$所在的类。于是有$u/w \in U_L^{(1)}$。数$e$是$L$的单位，所以由@prop:lhen-powers可知存在$z \in U_L$，使得$z^e = u/w$。令$\Pi = \Pi_0/z$，并令$\pi' = w\pi$。则$\Pi^e = w\pi = \pi'$，且由@thm:lunr-eisenstein得$L = K(\Pi)$。
:::

换句话说：我们把素元乘以一个主单位，直到它的$e$次幂落在$K$中。这是可行的，因为每个主单位都有一个$e$次根。对$p \mid e$而言这不成立，因此该定理在此处不成立：$\mathbb{Q}_2(\sqrt3)$不能由素元的平方根生成。

::: corollary cor:lunr-tame-count (驯扩张的个数) {lean="none: the proof needs the description of the tame extensions by roots of uniformizers, which this library has not stated yet"}
设$K$为局部域，剩余域为$k = \mathbb{F}_q$，且$e$与$q$互素。令$g = \gcd(e, q - 1)$。次数为$e$的全分歧扩张在$K$上的同构意义下共有$g$类。每一类包含$\frac eg$个$\bar K$的子域，因此总共有$e$个子域。
:::

::: proof
设$\pi$和$w\pi$（其中$w \in U_K$）是两个素元。我们断言，它们生成的域同构当且仅当$w \in U_K^e$。若$w = z^e$，则$z\sqrt[e]\pi$是$x^e - w\pi$的根。反之，设域$L$包含$\Pi$和$\Pi'$，且$\Pi^e = \pi$与$\Pi'^e = w\pi$成立。则$y = \Pi'/\Pi$是单位，且$y^e = w$。它所在的类属于$\ell = k$，因此$w$所在的类是$k^\times$中的$e$次幂。由@prop:lhen-newton对$x^e - w$成立可知，若一个单位所在的类是$e$次幂，则它是$e$次幂。这就证明了该断言。

类数是循环群$k^\times$的阶为$q - 1$时，$k^{\times e}$的指数，即为$g$。与$L = K(\Pi)$同构的子域个数是$e$除以$x^e - \pi'$在$L$中的根的个数。这些根的商是$L$中阶整除$e$的单位根。$L$的剩余域是$\mathbb{F}_q$，因此共有$g$个（@prop:lhen-roots-of-unity）。
:::

::: example ex:lunr-cbrt-two ($\mathbb{Q}_2$上2的立方根)
这里$e = 3$，$q = 2$，且$g = 1$。因此，$\mathbb{Q}_2$的所有全分歧三次扩张都同构。例如，$x^3 + 2x + 2$的一个根生成一个与$\mathbb{Q}_2(\sqrt[3]2)$同构的域。在$\bar{\mathbb{Q}}_2$中有三个这样的域，即$\mathbb{Q}_2(\zeta_3^i\sqrt[3]2)$，其中$i = 0, 1, 2$。它们都不是伽罗瓦扩张，因为伽罗瓦扩张等于它的任一共轭域。分裂域是$\mathbb{Q}_2(\sqrt[3]2, \zeta_3)$，其中$e = 3$且$f = 2$。
:::

## 伽罗瓦群

::: proposition prop:lunr-tame-group (两个生成元和一个关系) {lean="none: the proof needs the description of the tame extensions by roots of uniformizers, which this library has not stated yet"}
设$K$为局部域，剩余域为$k = \mathbb{F}_q$，并设$L/K$为有限驯伽罗瓦扩张，满足$e = e(L/K)$和$f = f(L/K)$。令$I = \operatorname{Gal}(L/L_0)$，并令$\Pi$为$L$的素元。

1. $\frac{\sigma(\Pi)}\Pi$在$\ell^\times$中的类对所有素元$\Pi$都相同。这个类给出一个单射同态$\theta \colon I \to \ell^\times$。因此$I$是阶为$e$的循环群，且$e$整除$q^f - 1$。
2. 设$\tau$是$I$的生成元，设$\varphi \in \operatorname{Gal}(L/K)$是作用于$\ell$的任意元素，其作用方式为$\alpha \mapsto \alpha^q$。则$\tau$和$\varphi$生成$\operatorname{Gal}(L/K)$，且
$$ \varphi\tau\varphi^{-1} = \tau^q . $$ {#eq:lunr-tame-relation}
:::

::: proof
*第一部分。* 元素$\sigma \in I$固定$L_0$，且$L_0$的剩余域为$\ell$。因此$\sigma$在$\ell$上作用为恒等变换，且对$L$的每个单位$u$，$\frac{\sigma(u)}u$所在的类是$1$。若把$\Pi$换成$u\Pi$，该类不变。对$\sigma, \sigma' \in I$我们有
$$ \frac{\sigma\sigma'(\Pi)}\Pi = \frac{\sigma(\sigma'(\Pi))}{\sigma'(\Pi)} \cdot \frac{\sigma'(\Pi)}\Pi , $$
且$\sigma'(\Pi)$也是一个统一化元。因此$\theta$是一个同态。

由$L/L_0$的@thm:lunr-tame可知，可选取$\Pi$使得$\Pi^e \in L_0$。则$\sigma(\Pi) = \xi\Pi$满足$\xi^e = 1$。若$\theta(\sigma) = 1$，则$\xi$属于$1$所在的类，且$\xi = 1$，因为$x^e - 1$模$p$可分离。所以$\sigma(\Pi) = \Pi$，且$\sigma$是恒等元。群$\ell^\times$是阶为$q^f - 1$的循环群，且$I$的阶为$[L : L_0] = e$。

*第二部分。* 扩张$L_0/K$是伽罗瓦扩张，其伽罗瓦群为$\operatorname{Gal}(L/K)/I$。它由$\varphi$的类生成。因此$\varphi$和$\tau$生成整个群。子群$I$是正规的。至于关系式，令$\Pi' = \varphi^{-1}(\Pi)$。则
$$ \frac{\varphi\tau\varphi^{-1}(\Pi)}\Pi = \varphi\Bigl( \frac{\tau(\Pi')}{\Pi'} \Bigr) , $$
所以 $\theta(\varphi\tau\varphi^{-1}) = \theta(\tau)^q = \theta(\tau^q)$。由于 $\theta$是单射，故 @eq:lunr-tame-relation成立。
:::

@fig:lunr-tame展示了在$q = 2$时两个生成元在$x^5 - \pi$的根上的作用。

::: figure fig:lunr-tame {fig=t5-lunr-tame width=0.95}
设$x^5 - \pi$在剩余域满足$q = 2$的局部域上的根为$\zeta^j\Pi$，其中$\zeta$是阶为$5$的单位根。一点的标号是$j$。左图：$\tau$是一次转动，$j \mapsto j + 1$。右图：满足$\varphi(\Pi) = \Pi$的$\varphi$把$\zeta$映到$\zeta^2$，因此它是映射$j \mapsto 2j$。这两个映射生成一个阶为$20$的群。
:::

在$\mathbb{Q}_2$上的例子$x^3 - 2$中，关系式是$\varphi\tau\varphi^{-1} = \tau^2 = \tau^{-1}$，群是$S_3$。若驯扩张的伽罗瓦群是阿贝尔群，则$\tau^{q - 1} = 1$。因此$e$整除$q - 1$，而不仅仅是整除$q^f - 1$。

::: example ex:lunr-fourth-roots (四次方根)
设$M$是$x^4 - p$在$\mathbb{Q}_p$上的分裂域，其中$p$为奇素数。它是$\mathbb{Q}_p(\sqrt[4]p, i)$，其中$i^2 = -1$，且$\tau$把$\Pi = \sqrt[4]p$映到$i\Pi$。

若$p \equiv 1 \pmod 4$，则$i \in \mathbb{Q}_p$。域$\mathbb{Q}_p(\sqrt[4]p)$是伽罗瓦域，其群是阶为$4$的循环群，由$\tau$生成。

若$p \equiv 3 \pmod 4$，则$\mathbb{Q}_p(i)$是次数为$2$的非分歧扩张。因此$e = 4$，$f = 2$，且$\varphi$满足$\varphi(\Pi) = \Pi$，把$i$映到$i^p = -i$。关系式是$\varphi\tau\varphi^{-1} = \tau^p = \tau^{-1}$，该群是含$8$个元素的二面体群。这个关系式还表明：$\mathbb{Q}_p$没有次数为$4$的全分歧阿贝尔扩张，因为$4$不能整除$p - 1$。
:::

有限驯扩张也有一个公共的并。

::: proposition prop:lunr-maximal-tame (极大驯扩张) {lean="none: the proof needs the description of the tame extensions by roots of uniformizers, which this library has not stated yet"}
设$K$为局部域，素元为$\pi$。$\bar K$中$K$的每个有限驯扩张都包含在一个域$K_r(\sqrt[m]\pi)$中，其中$p \nmid m$且$m \mid q^r - 1$。这些域都是驯的，且在$K$上是伽罗瓦的。因此，所有有限驯扩张的并是域
$$ K^{ur}(\sqrt[m]\pi \text{ for all } m \text{ with } p \nmid m) . $$ {#eq:lunr-maximal-tame}
:::

::: proof
设$M = K_r(\sqrt[m]\pi)$，其中$m \mid q^r - 1$。它包含所有阶为$m$的单位根，因此它是$x^m - \pi$在$K_r$上的分裂域。它是$x^m - \pi$与$x^{q^r - 1} - 1$在$K$上的分裂域的复合域，而这两个分裂域都是可分的，因此它在$K$上是伽罗瓦的。它有$e = m$，因此是驯的。

现设$L$是有限驯扩张，满足$e = e(L/K)$，且$L_0 = K_f$。由@thm:lunr-tame得$L = L_0(\Pi)$，其中$\Pi^e = u\pi$且$u \in U_{L_0}$。多项式$x^e - u$模$\mathfrak{m}$可分离，因此它的根生成$L_0$的一个非分歧扩张。选取$r$，使$K_r$包含$L_0$和这些根，且$e \mid q^r - 1$。则对这些根作适当选取时有$\Pi = \sqrt[e]u\sqrt[e]\pi$，而所有选取都落在$K_r(\sqrt[e]\pi)$中。
:::

::: check chk:lunr-tame
1. 在$\bar{\mathbb{Q}}_3$中，$\mathbb{Q}_3$有多少个次数为$4$的全分歧扩张？有多少个同构类？其中有伽罗瓦扩张吗？
2. 设$L/\mathbb{Q}_2$为一个有限 tame Galois 扩张，且满足$e = 7$。关于$f$你可以得出什么结论？
3. @thm:lunr-tame的证明在哪里用到了$f(L/K) = 1$？
:::
