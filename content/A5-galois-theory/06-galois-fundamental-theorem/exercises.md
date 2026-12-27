---
title: 练习
---

::: exercise exr:ftgt-x2-minus-3 {level=1}
求$x^2 - 3$关于$\mathbb{Q}$、关于$\mathbb{Q}(\sqrt 3)$和关于$\mathbb{Q}(\sqrt 2)$的伽罗瓦群。在每种情况下，说明该群如何作用于根。
:::

::: exercise exr:ftgt-galois-or-not {level=1}
下列哪些扩张是伽罗瓦扩张？请为每一项给出理由：$\mathbb{Q}(\sqrt 2 + \sqrt 3)/\mathbb{Q}$，$\mathbb{Q}(\sqrt[3]{5})/\mathbb{Q}$，$\mathbb{Q}(i, \sqrt[3]{2})/\mathbb{Q}$，$\mathbb{Q}(e^{2\pi i/5})/\mathbb{Q}$和$\mathbb{F}_9/\mathbb{F}_3$。
:::

::: exercise exr:ftgt-fourth-root-2 {level=1}
设$\delta = \sqrt[4]{2}$为实数。求$\operatorname{Aut}(\mathbb{Q}(\delta)/\mathbb{Q})$及其不变域。在@thm:ftgt-galois-equiv的四个条件中，$\mathbb{Q}(\delta)/\mathbb{Q}$违背了哪几个？
:::

::: exercise exr:ftgt-orbit-v4 {level=1}
在$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$中，求$\sqrt 2 + \sqrt 6$在$V_4$下的轨道及其在$\mathbb{Q}$上的最小多项式。$\sqrt 2 + \sqrt 6$能否生成$L$？$V_4$中的哪些元素固定$\sqrt 2\sqrt 3$？
:::

::: exercise exr:ftgt-zeta7-real {level=1}
设$\zeta = e^{2\pi i/7}$和$c = \zeta + \zeta^6 = 2\cos(2\pi/7)$。证明复共轭是$\sigma_6$，其不变域是$\mathbb{Q}(c)$，次数为3。求$c$的最小多项式，写成它在轨道$\{\zeta + \zeta^6, \zeta^2 + \zeta^5, \zeta^3 + \zeta^4\}$上的乘积。
:::

::: exercise exr:ftgt-three-quadratics {level=2 compute=true}
设$L$是$(x^2 - 2)(x^2 - 3)(x^2 - 5)$关于$\mathbb{Q}$的分裂域。证明$\operatorname{Gal}(L/\mathbb{Q}) \cong (\mathbb{Z}/2)^3$。证明该群有7个指数为2的子群，并列出$L$内的7个二次域。然后对六个根运行`examples/A5/galois`包中的`Correspondence`，并检验其发现的子群数量及二次域。
:::

::: exercise exr:ftgt-zeta8 {level=2}
设 $\zeta = e^{2\pi i/8}$。证明 $\operatorname{Gal}(\mathbb{Q}(\zeta)/\mathbb{Q}) \cong (\mathbb{Z}/8)^\times$是一个克莱因四元群。找出其三个阶为2的子群及其不变域，每个不变域由$\zeta$的某次幂的轨道和生成。
:::

::: exercise exr:ftgt-x4-minus-5-over-i {level=2}
求$x^4 - 5$关于$\mathbb{Q}(i)$的伽罗瓦群，以及$\mathbb{Q}(i)$与分裂域之间的所有数域。
:::

::: exercise exr:ftgt-cyclic-four {level=2}
设$L/K$是伽罗瓦扩张，其伽罗瓦群为4阶循环群。证明在$K$与$L$之间恰有一个域，且该域关于$K$是伽罗瓦的。对$L = \mathbb{Q}(\zeta)$与$\zeta = e^{2\pi i/5}$求出这个域。
:::

::: exercise exr:ftgt-a4-fields {level=2}
设$L/K$关于$A_4$是伽罗瓦扩张。每个次数关于$K$的中间域各有多少个？其中哪些关于$K$是伽罗瓦的？证明$L$内没有关于$K$的二次域。
:::

::: exercise exr:ftgt-sylow-subfield {level=2}
设$L/K$是次数为$2^km$的伽罗瓦扩张，且$m$为奇数。证明存在一个中间域$E$，其次数为$[E : K] = m$。若该群为$S_4$，则这样的$E$的次数是多少？它是否是$K$上的伽罗瓦扩张？
:::

::: exercise exr:ftgt-lean-card-aut {level=2 lean=true}
在Lean中证明：一个伽罗瓦扩张若次数为6，则恰好有6个自同构，这对应于@thm:ftgt-galois-equiv中的条件（c）。改写为`IsGalois.card_aut_eq_finrank`。

```lean
example (K L : Type*) [Field K] [Field L] [Algebra K L] [FiniteDimensional K L]
    [IsGalois K L] (h : Module.finrank K L = 6) :
    Nat.card (L ≃ₐ[K] L) = 6 := by
  sorry
```
:::

::: lean exr:ftgt-lean-card-aut
:::

::: exercise exr:ftgt-dedekind-embeddings {level=3}
设$L/K$为有限扩张，$M$是一个域，$\sigma_1, \dots, \sigma_n \colon L \to M$是定义在$K$上互不相同的域同态。

1. 证明 $\sigma_1, \dots, \sigma_n$ 在 $M$ 上线性无关。
2. 由@thm:ftgt-artin的证明前半部分的论证，推出$n \leq [L : K]$。
:::

::: exercise exr:ftgt-rational-functions {level=3}
设$k$为一个域，$L = k(t)$为有理函数域。将$t \mapsto r(t)$代入每一个的
$$ t, \quad 1 - t, \quad \frac{1}{t}, \quad \frac{1}{1 - t}, \quad \frac{t - 1}{t}, \quad \frac{t}{t - 1} $$
给出$L$关于$k$的六个自同构，它们构成一个群$H \cong S_3$。证明
$$ j = \frac{(t^2 - t + 1)^3}{t^2(t - 1)^2} $$
由$H$固定，且$L^H = k(j)$成立。（利用@thm:ftgt-artin，求一个在$k(j)$上的六次多项式，以$t$为根。）
:::

::: exercise exr:ftgt-normal-closure-core {level=3}
设$L/K$为有限且可分，$M$是$L/K$的正规闭包，$G = \operatorname{Gal}(M/K)$和$H = \operatorname{Gal}(M/L)$。

1. 证明$M$是各域$\sigma(L)$（其中$\sigma \in G$）的复合域。
2. 证明共轭$\sigma H\sigma^{-1}$、$\sigma \in G$的交集是平凡的。
3. 在$L = \mathbb{Q}(\sqrt[3]{2})$关于$\mathbb{Q}$的情形下检验这两个命题。
:::

::: exercise exr:ftgt-finitely-many-fields {level=3}
1. 证明有限可分扩张$L/K$仅有有限多个中间域。
2. 证明：无限域上的向量空间不能写成有限多个真子空间的并。
3. 由此推出：若$K$是无限域，则对某个$\alpha \in L$，有$L = K(\alpha)$。
:::

::: exercise exr:ftgt-galois1846 {level=4 source=galois1846}
伽罗瓦根据根之间的关系，定义了方程的群。设$f \in K[x]$可分，其根$\alpha_1, \dots, \alpha_n$在分裂域$L$中。把$\{1, \dots, n\}$的一个置换$\pi$称为容许的，如果每个满足$P(\alpha_1, \dots, \alpha_n) = 0$的多项式$P \in K[x_1, \dots, x_n]$也满足$P(\alpha_{\pi(1)}, \dots, \alpha_{\pi(n)}) = 0$。

1. 证明：容许置换恰好是$\pi_\sigma$给出的根的置换，其中$\sigma \in \operatorname{Gal}(f)$。
2. 伽罗瓦命题 I 还指出：根的有理表达式，如果其值在每个容许置换下都不变，那么它属于$K$。证明这一点。
:::

::: exercise exr:ftgt-artin1944 {level=4 source=artin1944}
阿廷按多项式列出了伽罗瓦扩张的中间域。设$L/K$为伽罗瓦扩张，$L = K(\gamma)$，且$H$是$\operatorname{Gal}(L/K)$的一个子群。设
$$ g_H = \prod_{h \in H}\,(x - h(\gamma)) . $$
证明$g_H$的系数在$K$上生成$L^H$。由此推出$L/K$至多有$2^{[L : K]}$个中间域，因为每个中间域都由$m_\gamma$在$L[x]$中的一个首一因式的系数生成。
:::
