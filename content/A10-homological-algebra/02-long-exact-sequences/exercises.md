---
title: 练习
---

::: exercise exr:lexh-mod-three {level=1}
一个自由阿贝尔群复形$C$满足$H^0(C) = \mathbb{Z} \oplus \mathbb{Z}/9$，且没有其他上同调。求所有$i$的$H^i(C/3C)$。
:::

::: exercise exr:lexh-zero-map {level=1}
证明零态射$0\colon A \to B$的锥是$A[1] \oplus B$。@eq:lexh-cone-long变成什么？
:::

::: exercise exr:lexh-cone-iso {level=1}
设$f\colon A \to B$是复形的同构。写出一个同伦以证明$\operatorname{cone}(f)$是可缩的，并验证它。（提示：在@eq:lexh-cone-identity中改动$h$。）
:::

::: exercise exr:lexh-acyclic-term {level=1}
设$0 \to A \to B \to C \to 0$是阿贝尔范畴中复形的短正合序列，且$A$是无环的。长正合序列中哪些项为零？由此关于$B \to C$可推出什么？如果只对$i \neq 0$有$H^i(A) = 0$，会得到什么？
:::

::: exercise exr:lexh-natural {level=2}
用@prop:lexh-delta-formula证明@prop:lexh-natural。
:::

::: exercise exr:lexh-homotopic-cones {level=2}
设$f\colon A \to B$、$f'\colon A' \to B'$、$\alpha\colon A \to A'$和$\beta\colon B \to B'$是复形的态射，且对某个同伦$t$有$\beta f - f'\alpha = dt + td$。

1. 证明$u(a, b) = (\alpha a,\ \beta b + ta)$是态射$\operatorname{cone}(f) \to \operatorname{cone}(f')$，且满足$u\iota = \iota'\beta$和$\pi' u = \alpha[1]\pi$。
2. 由此推出同伦的态射$f, f'\colon A \to B$具有同构的锥。
:::

::: exercise exr:lexh-composite {level=2}
设$f\colon A \to B$是复形的态射，设$e\colon A' \to A$和$g\colon B \to B'$是同伦等价。证明$\operatorname{cone}(fe)$、$\operatorname{cone}(f)$和$\operatorname{cone}(gf)$同伦等价。（提示：使用@exr:lexh-homotopic-cones、@eq:lexh-hom-out和五引理。）
:::

::: exercise exr:lexh-euler {level=2}
设$0 \to A \to B \to C \to 0$是向量空间复形的短正合序列，且当$A$的上同调总维数有限时，有$\chi(A) = \sum_i (-1)^i \dim H^i(A)$。

1. 证明：如果三个复形中有两个的上同调总维数有限，那么第三个也是，于是$\chi(B) = \chi(A) + \chi(C)$。复形的各项可以具有无限维。
2. 证明对这类复形的每个态射$f\colon A \to B$都有$\chi(\operatorname{cone}(f)) = \chi(B) - \chi(A)$。
:::

::: exercise exr:lexh-filtered {level=2}
证明@prop:lexh-filtered。（提示：第1部分是用元素追踪。第2部分使用@prop:chcx-exact-functors。）
:::

::: exercise exr:lexh-two-of-three {level=2}
设$(\alpha, \beta, \gamma)$是阿贝尔范畴中复形短正合序列的态射。证明：$\alpha$、$\beta$和$\gamma$中若有两个是拟同构，则第三个也是。举一个例子，其中$\alpha$和$\gamma$为上同调上的$0$，而$\beta$上不是$0$。
:::

::: exercise exr:lexh-not-split {level=3}
设$A \to B \to C$是加法范畴中逐项分裂的序列，其中$s$、$r$和$\theta$如@thm:lexh-split-cone所述。

1. 证明其他任何分裂的选取都可写成$s' = s + fu$和$r' = r - ug$，其中$u^i\colon C^i \to A^i$是一族映射，并且$\theta' = \theta + du - ud$。
2. 由此推出：当且仅当$\theta\colon C \to A[1]$同伦于$0$时，可以选择$s$使其与$d$可交换。
3. 证明$0 \to \mathbb{Z} \to \operatorname{cone}(1_{\mathbb{Z}}) \to \mathbb{Z}[1] \to 0$在每个次数上分裂，但不作为复形序列分裂。
:::

::: exercise exr:lexh-hexagon {level=3}
一个*周期复形*由两个阿贝尔群$C^0, C^1$以及同态$d\colon C^0 \to C^1$和$d\colon C^1 \to C^0$组成，且两者都满足$d^2 = 0$。因此其次数是模$2$的整数。它有两个上同调群$H^0$和$H^1$。

1. 证明周期复形的短正合序列给出六个群的正合六边形。
2. 假设$H^0(C)$和$H^1(C)$有限，并令$h(C) = |H^0(C)| / |H^1(C)|$。证明在一个所有这些群都有限的短正合序列中$h(B) = h(A) h(C)$。
3. 设$C^0$和$C^1$有限。证明$h(C) = |C^0| / |C^1|$。因此当二者阶数相同时$h(C) = 1$。
:::

::: exercise exr:lexh-triple {level=3}
证明 @prop:lexh-triple。列出辫子的交换部分，并为每一部分命名对应的短正合序列的态射。
:::

::: exercise exr:lexh-negative {level=3}
设$\mathcal{A}$为阿贝尔范畴。当$\mathsf{K}(\mathcal{A})$中的一个序列$A \to B \to Z \to A[1]$与锥三角$(f, \iota, \pi)$同构时，称它为*区分序列*；当它与序列$(f, \iota, -\pi)$之一同构时，称它为*负序列*。同构由同构映射$\alpha$、$\beta$、$\gamma$和$\alpha[1]$组成。

1. 若$(u, v, w)$为负，则$(v, w, -u[1])$也为负。因此，@thm:lexh-rotation对负序列具有相同形式。
2. 证明：对于复形的短正合序列，$f$的负序列给出连接态射$\delta$，不带符号。
3. 设 $f = 3\colon \mathbb{Z} \to \mathbb{Z}$。证明 $\operatorname{Hom}_{\mathsf{K}(\mathsf{Ab})}(\operatorname{cone}(f), \operatorname{cone}(f)) = \mathbb{Z}/3$，且 $(f, \iota, \pi)$非负。
:::

::: exercise exr:lexh-couple {level=4 source=weibel1994}
项目。设$C$是有限秩自由阿贝尔群的有界复形，$p$是一个素数。设$D$是$H^i(C)$的和，$E$是$H^i(C/pC)$的和。@eq:lexh-n在$n = p$处的长正合序列是一个正合三角形$D \xrightarrow{p} D \xrightarrow{\rho} E \xrightarrow{\delta} D$。

1. 令$D' = pD$，$E' = \ker \beta / \operatorname{im} \beta$。找出使$D' \to D' \to E' \to D'$正合的态射，其中第一个态射是$p$。（提示：把$px$映到$\rho(x)$所在的类。）
2. 重复上述步骤。证明$H^{i+1}(C)$中的一个直和项$\mathbb{Z}/p^k$给出两个一直存活到第$k$步的类，并且该步骤的连接复合把这两个类连接起来。
3. 各步的群$E$决定了$H(C)$的哪一部分？与[@weibel1994，第5.9节]中的Bockstein谱序列比较。
:::

::: exercise exr:lexh-realize {level=4 source=weibel1994}
项目。哪些关于$R$-模的长正合序列来源于关于$R$-模的复形的短正合序列？

1. 设$R$为一个域。证明每一个长正合序列都来源于一个。
2. 设$R = \mathbb{Z}/4$，考虑正合序列$0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$。把它看作$H^0(B) \to H^0(C) \to H^1(A) \to H^1(B) \to H^1(C)$，其中$H^0(B) = \mathbb{Z}/2$，其余各群都是$0$。证明它不来自$\mathbb{Z}/4$上的复形。
3. 证明相同的序列来自阿贝尔群的复形。哪个环的性质决定了这一点？（提示：参阅第五章关于$\operatorname{Ext}^3$的内容。）
:::

::: exercise exr:lexh-compute-bockstein {level=2 compute=true}
编写一个程序：输入有限秩自由阿贝尔群的有界复形$C$和素数$p$，返回所有$\beta\colon H^i(C/pC) \to H^{i+1}(C/pC)$的矩阵。用随机复形测试$\beta^2 = 0$。把$\beta$的秩与$C$的上同调中直和项$\mathbb{Z}/p$的个数进行比较，后者可用@alg:chcx-cohomology求出。
:::

::: exercise exr:lexh-lean-cone {level=2 lean=true}
Mathlib 中的锥是`CochainComplex.mappingCone`，它的锥三角在同伦范畴中是区分三角。证明锥无环的态射是拟同构。

```lean
import Mathlib

open CategoryTheory

example {V : Type*} [Category V] [Abelian V] {A B : CochainComplex V ℤ}
    (f : A ⟶ B) (h : (CochainComplex.mappingCone f).Acyclic) : QuasiIso f := by
  sorry
```
:::

::: lean exr:lexh-lean-cone
:::
