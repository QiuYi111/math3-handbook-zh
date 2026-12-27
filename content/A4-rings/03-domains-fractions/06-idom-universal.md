---
title: 泛性质
---

域$\operatorname{Frac} \mathbb{Z}[i]$是由数对类构成的集合，而$\mathbb{Q}(i)$是复数的集合。它们不是同一个集合，但应属于同一个域。本节证明了$\operatorname{Frac} R$的一个性质，以解决此类问题。从$R$到一个域的映射，恰好以一种方式延拓到$\operatorname{Frac} R$。

## 延拓一个同态

::: theorem thm:idom-universal (分式域的泛性质)
设$R$是整环，$K$是域，$\varphi : R \to K$是单射环同态。则恰有一个环同态$\Phi : \operatorname{Frac} R \to K$，使得对所有$a$∈$R$，都有$\Phi(a/1) = \varphi(a)$。它是
$$ \Phi\Big(\frac{a}{b}\Big) = \varphi(a)\varphi(b)^{-1} , $$
而且它是单射。
:::

::: proof
对$b \neq 0$，$\varphi(b) \neq 0$，因为$\varphi$是单射。所以$\varphi(b)$在$K$中有逆元。

唯一性。设$\Phi$为这样的同态。则$\Phi(a/b)\Phi(b/1) = \Phi(a/1)$，因为$(a/b)(b/1) = a/1$。所以$\Phi(a/b)\varphi(b) = \varphi(a)$，且$\Phi(a/b) = \varphi(a)\varphi(b)^{-1}$。

存在性。我们证明该公式定义了一个良定映射。设$a/b = c/d$，所以$ad = bc$。则$\varphi(a)\varphi(d) = \varphi(b)\varphi(c)$，乘以$\varphi(b)^{-1}\varphi(d)^{-1}$得$\varphi(a)\varphi(b)^{-1} = \varphi(c)\varphi(d)^{-1}$。映射$\Phi$保持乘积：
$$ \Phi\Big(\frac{a}{b} \cdot \frac{c}{d}\Big) = \varphi(ac)\varphi(bd)^{-1} = \varphi(a)\varphi(b)^{-1} \cdot \varphi(c)\varphi(d)^{-1} . $$
它保持加法，因为
$$ \varphi(ad + bc)\varphi(bd)^{-1} = \varphi(a)\varphi(d)\varphi(b)^{-1}\varphi(d)^{-1} + \varphi(b)\varphi(c)\varphi(b)^{-1}\varphi(d)^{-1} = \varphi(a)\varphi(b)^{-1} + \varphi(c)\varphi(d)^{-1} . $$
同时$\Phi(1/1) = 1$且$\Phi(a/1) = \varphi(a)$。最后，$\Phi$是从域到域的同态，因此由@prop:rng-hom-from-field可知它是单射。
:::

::: lean thm:idom-universal
:::

@fig:idom-universal以三角形画出这个定理。从$R$到$K$的两条路径一致，而虚线箭头是使它们一致的唯一路径。证明在第一步使用了$\varphi$是单射的性质。分母$b$必须映射到一个具有逆元的元素$\varphi(b)$。

::: figure fig:idom-universal {fig=a4-idom-universal width=0.9}
左图：整环$R$，其分式域及映射$a \mapsto a/1$，以及一个域$K$和单射同态$\varphi$。虚线箭头$\Phi$是使三角形闭合的唯一同态。右图：$\mathbb{Z}[i]$位于$\mathbb{C}$之内时的同一个三角形，其中$\Phi$将$(1 + 2i, 3 - i)$的类映到复数$\tfrac{1}{10} + \tfrac{7}{10}i$。
:::

::: pitfall pit:idom-needs-injective (这个映射必须是单射)
模$p$约化是到域的一个同态$\mathbb{Z} \to \mathbb{F}_p$，但它不能延拓到$\mathbb{Q}$。延拓$\Phi$将满足$\Phi(1/p) \cdot \Phi(p/1) = 1$，其中$\Phi(p/1) = p \cdot 1 = 0$。事实上根本不存在同态$\mathbb{Q} \to \mathbb{F}_p$：由@prop:rng-hom-from-field，它将是单射，而$\mathbb{Q}$是无限的。
:::

## 包含 R 的最小域

设$R$是域$K$的子环。包含映射$R \to K$是单射，因此由@thm:idom-universal得到单射同态$\Phi : \operatorname{Frac} R \to K$，满足$\Phi(a/b) = ab^{-1}$。

::: corollary cor:idom-smallest-field (包含 R 的最小域)
设$R$是域$K$的子环，设$L$是$K$中形如$ab^{-1}$的商的集合，其中$a, b \in R$且$b \neq 0$。

1. $L$是$K$的一个子域，且$\Phi$是从$\operatorname{Frac} R$到$L$的同构。
2. 每一个包含$R$的$K$的子域也包含$L$。
:::

::: proof
1. $L$是同态$\Phi$的像。域在单射同态下的像仍是域：它是子环，且$\Phi(x)^{-1} = \Phi(x^{-1})$位于该像中。因此$L$是子域，且$\Phi$是同构，映到$L$。
2. 子域$E$满足$R \subseteq E$，对每个$b \neq 0$∈$R$都包含$b^{-1}$，因此包含所有乘积$ab^{-1}$。
:::

::: lean cor:idom-smallest-field
:::

所以$\operatorname{Frac} R$在同构意义下是包含$R$的最小域。这回答了开头的问题。

::: example ex:idom-smallest-fields (最小域)
1. 包含$\mathbb{Z}$的$\mathbb{R}$的最小子域是$\mathbb{Q}$。
2. 由$\mathbb{C}$包含$\mathbb{Z}[i]$的最小子域是$\mathbb{Q}(i)$，由@ex:idom-gaussian-fractions可知。因此$\operatorname{Frac} \mathbb{Z}[i] \cong \mathbb{Q}(i)$，而@fig:idom-universal的右图给出了同构的一个取值。
3. 包含$\mathbb{Z}[\sqrt 2]$的$\mathbb{R}$的最小子域是$\mathbb{Q}(\sqrt 2)$，并且$\operatorname{Frac} \mathbb{Z}[\sqrt 2] \cong \mathbb{Q}(\sqrt 2)$。
4. 环$\mathbb{Z}[\sqrt 2]$与由数$r + s\sqrt 2$构成的环$\mathbb{Q}[\sqrt 2]$有相同的分式域。整环与其分式域内更大的整环总是如此。
:::

这个推论也说明了 A2 中的素域。设$F$是特征为$0$的域。@sec:idom-characteristic的同态$\chi : \mathbb{Z} \to F$是单射。所以它延拓为单射同态$\mathbb{Q} \to F$，$m/k \mapsto (m \cdot 1)(k \cdot 1)^{-1}$。它的像是@def:fld-prime-field的素域，是$\mathbb{Q}$的一个副本。同样，对于特征为$0$的整环$R$，域$\operatorname{Frac} R$包含$\mathbb{Q}$的一个副本。

## 整环之间的映射

整环的单射同态$\psi : R \to S$可以延拓到它们的分式域。对单射复合$R \to S \to \operatorname{Frac} S$应用@thm:idom-universal。延拓把$a/b$映到$\psi(a)/\psi(b)$。

::: example ex:idom-extend-maps (两个延拓)
1. 复共轭是单射同态$\mathbb{Z}[i] \to \mathbb{Z}[i]$。它延拓到$\mathbb{Q}(i)$，把$r + si$映到$r - si$。
2. $\mathbb{F}_p[x]$的 Frobenius 映射由@prop:idom-frobenius-hom可知是单射。它延拓到$\mathbb{F}_p(x)$为$f/g \mapsto f^p/g^p$，这就是$\mathbb{F}_p(x)$的 Frobenius 映射，因为$(f/g)^p = f^p/g^p$。
:::

::: check chk:idom-universal
1. 设$\varphi : \mathbb{Z}[x] \to \mathbb{R}$为在$\pi$处的取值。$\varphi$是单射的吗？接受$\pi$不是任何非零整系数多项式的根。$\Phi$对$(x^2 + 1)/(x - 3)$做了什么？
2. 为什么在$2$处的求值，从$\mathbb{Z}[x]$到$\mathbb{Q}$，不能延拓到$\mathbb{Q}(x)$？
3. 包含$\mathbb{Z}[\sqrt{-5}]$的$\mathbb{C}$的最小子域是什么？
:::
