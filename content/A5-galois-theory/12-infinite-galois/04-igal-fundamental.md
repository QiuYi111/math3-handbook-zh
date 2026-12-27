---
title: 无限扩张的基本定理
---

对于有限伽罗瓦扩张，@thm:ftgt-fundamental把所有子群与全部中间域一一对应。对于无限扩张，子群太多。子群$\langle\operatorname{Fr}\rangle$是$\operatorname{Gal}(\overline{\mathbb{F}}_p/\mathbb{F}_p)$的子群，它像整个群一样只固定$\mathbb{F}_p$。克鲁尔定理说，应该数的是闭子群。

## 定理

::: theorem thm:igal-fundamental (无限伽罗瓦理论的基本定理)
设$L/K$是伽罗瓦扩张，$L$可数，设$G = \operatorname{Gal}(L/K)$带克鲁尔拓扑。

1. 对$G$的每个子群$H$，都有$\operatorname{Gal}(L/L^H) = \overline{H}$。
2. 映射$F \mapsto \operatorname{Gal}(L/F)$和$H \mapsto L^H$将$L/K$的中间域与$G$的闭子群之间建立互为逆的双射关系。它们反转包含关系。
3. $F/K$有限当且仅当$\operatorname{Gal}(L/F)$是开集，此时$[G : \operatorname{Gal}(L/F)] = [F : K]$。
4. $F/K$是伽罗瓦扩张当且仅当$\operatorname{Gal}(L/F)$在$G$中正规，此时限制给出$G/\operatorname{Gal}(L/F) \cong \operatorname{Gal}(F/K)$。
:::

::: proof
第A步：对每个中间域$F$，$L^{\operatorname{Gal}(L/F)} = F$。$F$的每个元素都被固定。设$\alpha \in L$且$\alpha \notin F$。扩张$L/F$是伽罗瓦的，因为元素在$F$上的极小多项式整除它在$K$上的极小多项式。由@prop:igal-finite-pieces在$F$上的情形，$\alpha$落在$F$的一个有限伽罗瓦扩张$M$中，而该扩张包含在$L$中。由@thm:ftgt-fundamental，$\operatorname{Gal}(M/F)$的不动域是$F$，所以某个$\tau \in \operatorname{Gal}(M/F)$把$\alpha$移出不动域。由@prop:igal-extend，$\tau$延拓为某个$\sigma \in G$。于是$\sigma$固定$F$并移动$\alpha$。

第1部分。群$\operatorname{Gal}(L/L^H)$包含$H$，且由@prop:igal-closed-open知它是闭的，所以它包含$\overline{H}$。反之，设$\sigma$固定$L^H$，设$E \in \mathcal{E}$。$H|_E$在$E$中的不动域是$E \cap L^H$，它被$\sigma$固定。由@thm:ftgt-fundamental对$E/K$的情形，$\sigma|_E \in H|_E$。这对每个$E$都成立，所以$\sigma \in \overline{H}$。

第2部分。由@prop:igal-closed-open，$\operatorname{Gal}(L/F)$是闭的，第A步给出$L^{\operatorname{Gal}(L/F)} = F$。对闭子群$H$，第1部分给出$\operatorname{Gal}(L/L^H) = H$。两个映射都反转包含关系。

第3部分。设$F/K$有限，设$F = K(\alpha_1, \dots, \alpha_r)$。由@prop:igal-finite-pieces，某个$E \in \mathcal{E}$包含$F$。于是$N_E \subseteq \operatorname{Gal}(L/F)$，所以它是开集。到$E$的限制在@prop:igal-extend下满射到$\operatorname{Gal}(E/K)$，由$F$上的同一结论，它把$\operatorname{Gal}(L/F)$满射到$\operatorname{Gal}(E/F)$。核$N_E$位于$\operatorname{Gal}(L/F)$中。所以由@thm:ftgt-fundamental，指数为$[\operatorname{Gal}(E/K) : \operatorname{Gal}(E/F)] = [F : K]$。反之，如果$\operatorname{Gal}(L/F) \supseteq N_E$，第A步给出$F \subseteq L^{N_E} = E$，所以$F/K$有限。

第4部分。如果$F/K$正规，则每个$\sigma \in G$都把每个$\alpha \in F$映到$m_\alpha$的一个根，该根在$F$中。所以$\sigma(F) \subseteq F$，同理$\sigma^{-1}(F) \subseteq F$，所以$\sigma(F) = F$。于是$\sigma\operatorname{Gal}(L/F)\sigma^{-1} = \operatorname{Gal}(L/\sigma(F)) = \operatorname{Gal}(L/F)$。反之，如果该子群正规，则$\operatorname{Gal}(L/\sigma(F)) = \operatorname{Gal}(L/F)$，由第A步得$\sigma(F) = F$。设$\alpha \in F$，设$\beta \in L$是$m_\alpha$的一个根。由@thm:splf-extension，有同态$K(\alpha) \to L$满足$\alpha \mapsto \beta$。它延拓为某个$\sigma \in G$，所以$\beta = \sigma(\alpha) \in F$。因此$F/K$正规，且因为$L/K$可分，所以它也可分。限制$G \to \operatorname{Gal}(F/K)$的核为$\operatorname{Gal}(L/F)$，并且它由@prop:igal-extend满射。
:::

::: lean thm:igal-fundamental
:::

对于有限扩张，每个子群都是闭的，因为有限$G$的每个子集都是开集：取$E = L$。所以对于可数$L$，该定理包含@thm:ftgt-fundamental。Mathlib 对每个伽罗瓦扩张（无论可数与否）都证明了该定理，即`InfiniteGalois.IntermediateFieldEquivClosedSubgroup`。

## 有限域的代数闭包的子域

取$L = \overline{\mathbb{F}}_p$和$G = \widehat{\mathbb{Z}}$。开子群是$n\widehat{\mathbb{Z}}$，第3部分把$n\widehat{\mathbb{Z}}$与$\mathbb{F}_{p^n}$对应起来（@fig:igal-lattices）。每个子群都正规，所以每个子域在$\mathbb{F}_p$上都是伽罗瓦的，其群为$\widehat{\mathbb{Z}}/n\widehat{\mathbb{Z}} \cong \mathbb{Z}/n$。

::: figure fig:igal-lattices {fig=a5-igal-lattices width=0.95}
$\overline{\mathbb{F}}_p/\mathbb{F}_p$的部分对应关系。左图：开子群$n\widehat{\mathbb{Z}}$是$\widehat{\mathbb{Z}}$的子群，针对$n \mid 12$，$\{0\}$在顶部，稠密子群$\mathbb{Z} = \langle\operatorname{Fr}\rangle$在$\widehat{\mathbb{Z}}$旁边。右图：域$\mathbb{F}_{p^n}$位于同样的位置，$\overline{\mathbb{F}}_p$在顶部。子群$\mathbb{Z}$和$\widehat{\mathbb{Z}}$有相同的不动域$\mathbb{F}_p$，只有$\widehat{\mathbb{Z}}$是闭的。
:::

无限子域来自无限指数的闭子群。设$\sigma_e$是@ex:igal-not-power的自同构。它固定$x \in \mathbb{F}_{p^n}$当且仅当$x^{p^{e_n}} = x$，即当且仅当$x \in \mathbb{F}_{p^d}$且$d = \gcd(e_n, n)$。对于$n = 2^j m$且$m$为奇数的情形，$e_n$被$2^j$整除且与$m$互素，所以$d = 2^j$。因此$\langle\sigma_e\rangle$的不动域是
$$ \mathbb{F}_{p^{2^\infty}} = \bigcup_{j \geq 0} \mathbb{F}_{p^{2^j}} . $$
由第1部分，它的群是$\langle\sigma_e\rangle$的闭包。在@prop:igal-zhat-product的乘积中，该闭包是$\{0\} \times \prod_{\ell \text{ odd}} \mathbb{Z}_\ell$。它的商$\operatorname{Gal}(\mathbb{F}_{p^{2^\infty}}/\mathbb{F}_p)$是$\mathbb{Z}_2$。

每一个子域$F$都是它所包含的$\mathbb{F}_{p^n}$的并集。这些$n$的集合在除法和最小公倍数下封闭。通过为每个素数$\ell$指定其中最大的幂$\ell^k$，且允许$k = \infty$，即可确定它。斯坦因茨于1910年以这种方式描述了$\overline{\mathbb{F}}_p$的子域（@exr:igal-steinitz）。它们有不可数多个，每个对应一组指数的选择。

::: check chk:igal-fundamental
1. 哪个闭子群在$\widehat{\mathbb{Z}}$中固定$\mathbb{F}_{p^6}$？它的指数是多少？
2. $\mathbb{F}_{p^{2^\infty}}$在$\mathbb{F}_p$上是伽罗瓦扩张吗？在$\mathbb{F}_{p^2}$上是伽罗瓦扩张吗？
3. 子群$\langle\operatorname{Fr}\rangle$和$\widehat{\mathbb{Z}}$有相同的不变域。定理的哪一部分解释了这一点？
:::
