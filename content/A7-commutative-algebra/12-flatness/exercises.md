---
title: 练习
---

::: exercise exr:flt-rationals {level=1}
用@thm:flt-ideal-criterion证明$\mathbb{Q}$是平坦的$\mathbb{Z}$-模，而$\mathbb{Z}/2$不是。给出一个$\mathbb{Z}$-模间的单射，它在与$\mathbb{Z}/2$张量后不再是单射。
:::

::: exercise exr:flt-summand {level=1}
由定义证明平坦模的直和项是平坦的。平坦模的子模是平坦的吗？
:::

::: exercise exr:flt-not-faithful {level=1}
证明$\mathbb{Z} \to \mathbb{Q}$是平坦的，但不是忠实平坦的。找出一个$\mathbb{Z}$-模序列，它不精确，但与$\mathbb{Q}$张量后变得精确。对哪些满足$0 \notin S$的乘法集$S \subseteq \mathbb{Z}$，$\mathbb{Z} \to S^{-1}\mathbb{Z}$是忠实平坦的？
:::

::: exercise exr:flt-dedekind {level=2}
证明@prop:flt-dedekind。

1. 证明任何整环上的平坦模都是无挠的。
2. 设$M$在Dedekind整环$A$上无挠。证明$M_{\mathfrak{m}}$在$A_{\mathfrak{m}}$上无挠，并且是平坦的。
3. 由此得出结论：$\mathbb{Z}[\sqrt{-5}]/(3)$在$\mathbb{Z}[\sqrt{-5}]$上是否平坦？
:::

::: exercise exr:flt-xy-family {level=2}
设$B = k[x, y, t]/(xy - t)$。

1. 利用挠和@eq:flt-xy-basis，证明$B$在$k[t]$上是平坦的。证明@eq:flt-xy-basis中的元素在$k[t]$上线性无关。
2. $k[t] \to B$是否是忠实平坦的？
3. 将此基底下乘法的$x^i \cdot y^j$表示出来。在$t = 0$上的纤维中它变成什么？
:::

::: exercise exr:flt-axes {level=2}
设$B = k[x, y]/(xy)$为$A = k[x]$上的一个代数。

1. 证明$B$在$A$上不平坦，可用一个非平凡关系来证明。
2. 对$I = (x)$求$\mu_I : I \otimes_A B \to B$的核。
3. 对于$A$的哪些素理想$\mathfrak{p}$，$B_{\mathfrak{p}}$在$A_{\mathfrak{p}}$上是平坦的？
:::

::: exercise exr:flt-local {level=2}
证明 @prop:flt-local。

1. 设 $N$是 $A_{\mathfrak{p}}$-模。证明 $N \otimes_A M \cong N \otimes_{A_{\mathfrak{p}}} M_{\mathfrak{p}}$，并推得第1部分蕴含第2部分。
2. 对于一个$A$-模$N$，证明$(N \otimes_A M)_{\mathfrak{m}} \cong N_{\mathfrak{m}} \otimes_{A_{\mathfrak{m}}} M_{\mathfrak{m}}$，并推导出第3部分蕴含第1部分。
:::

::: exercise exr:flt-local-faithful {level=2}
设$\varphi : A \to B$是两个局部环之间的环态射。

1. 证明@cor:flt-local-faithful的逆命题：如果$\varphi$是忠实平坦的，则它是局部同态。给出一个局部环之间的平坦映射，但它不是忠实平坦的。
2. 设$\varphi$是平坦局部同态。证明：若$B$是整环，则$A$是整环；若$B$是诺特环，则$A$是诺特环。使用@eq:flt-contract。
:::

::: exercise exr:flt-not-projective {level=2}
设$A = \prod_{n \ge 1} \mathbb{F}_2$，令$I$为只有有限个1的序列构成的理想。

1. 证明：$A$的每个有限生成理想都是主理想，即由某个元素$e$生成，且$e^2 = e$。由此推出每个$A$-模都是平坦的。
2. 证明 $A/I$ 不是投射模。
:::

::: exercise exr:flt-cusp {level=2}
设 $A = k[x^2, x^3] \subseteq B = k[x]$、$\mathfrak{q} = xB$ 和 $\mathfrak{p} = \mathfrak{q} \cap A$。

1. 证明 $A \subseteq B$ 具有向下性质。
2. 证明$B/\mathfrak{p}B$在$k$上的维数为$2$，且$B$在$A$上不平坦。使用@thm:flt-local-free。
:::

::: exercise exr:flt-ideal-criterion {level=3}
证明@thm:flt-ideal-criterion的第2部分蕴含第1部分，不用特征模。设对每个理想$I$，$\mu_I$均为单射。

1. 设$K \subseteq A^n$是子模。关于$n$用归纳法证明$K \otimes_A M \to M^n$是单射。利用$K \cap A^{n - 1}$以及$K$最后坐标构成的理想。
2. 设$N$有限生成，且$N' \subseteq N$。记$N = A^n/K$和$N' = L/K$，并证明$N' \otimes_A M \to N \otimes_A M$是单射。
3. 取消对$N$的限制。
:::

::: exercise exr:flt-equational {level=3}
1. 由第2部分推出@thm:flt-equational的第3部分，不用张量积，关于$P$的行数$m$用归纳法。
2. 设$M$平坦，$N$有限表示。证明每个线性映射$N \to M$都可分解为$N \to A^q \to M$，其中$q$为某个整数。
3. 证明：一个满足第2部分性质的模 $M$，对于所有有限生成的 $N$，是平坦的。
:::

::: exercise exr:flt-going-down {level=3}
这是@thm:flt-going-down的第二种证明。设$A \to B$平坦，$\mathfrak{p}' \subseteq \mathfrak{p}$是$A$的素理想，$\mathfrak{q}$是$B$的素理想且在$\mathfrak{p}$之上。

1. 证明$A_{\mathfrak{p}}/\mathfrak{p}'A_{\mathfrak{p}}$是$k(\mathfrak{p}')$的子环。推出$B_{\mathfrak{q}} \otimes_A k(\mathfrak{p}') \neq 0$，并求出$\mathfrak{q}'$。
2. 设$\mathfrak{q}$是$B$的素理想，在$\mathfrak{p}B$之上极小；现在$\mathfrak{p}$是$A$的任意素理想。证明$\mathfrak{q}$在$\mathfrak{p}$之上。利用@eq:flt-blow-up和$\mathfrak{p} = (y)$说明映射不平坦时这可以不成立。
:::

::: exercise exr:flt-blow-up {level=3}
设 $\varphi : A = k[x, y] \to B = k[x, u]$ 与 $y \mapsto xu$。

1. 利用@prop:flt-dimension-formula证明$\varphi$不是平坦的。
2. 设 $\mathfrak{q}$是$B$中的素元，且$\mathfrak{p} = \varphi^{-1}(\mathfrak{q})$成立。证明$A_{\mathfrak{p}} \to B_{\mathfrak{q}}$是平坦的当且仅当$x \notin \mathfrak{q}$。
:::

::: exercise exr:flt-serre {level=4 source=serre1956}
设$A = \mathbb{C}[x_1, \dots, x_n]_{(x_1, \dots, x_n)}$，令$H$为$x_1, \dots, x_n$中在$0$附近收敛的幂级数环。Serre 证明了$H$在$A$上是平坦的。可以用到：$H$是诺特局部环，其极大理想为$\mathfrak{n} = (x_1, \dots, x_n)H$。

1. 证明$A$与$H$有相同的完备化$C = \mathbb{C}[[x_1, \dots, x_n]]$，其中$\mathfrak{m} = (x_1, \dots, x_n)A$和$\mathfrak{n}$。
2. 设$A \to H \to C$为环同态，$C$在$A$上平坦，且在$H$上忠实平坦。证明$H$在$A$上平坦。
3. 证明$A \to H$是忠实平坦的。设$f, f_1, \dots, f_m$是系数在$f = \sum_i h_i f_i$中且所有$h_i \in H$的多项式。存在一个多项式$g$，其系数在$g(0) \ne 0$中且满足$gf \in (f_1, \dots, f_m)$，并位于$\mathbb{C}[x_1, \dots, x_n]$中。
:::

::: exercise exr:flt-local-criterion {level=4 source=grothendieck1961}
设$(A, \mathfrak{m}) \to (B, \mathfrak{n})$是诺特局部环之间的局部同态，$M$是有限生成的$B$-模。Grothendieck 的局部判别准则指出：只要$\mu_{\mathfrak{m}} : \mathfrak{m} \otimes_A M \to M$是单射，$M$就在$A$上平坦。证明这一点。称$A$-模$N$为优良的，如果对每个正合列$0 \to X \to Y \to N \to 0$，$X \otimes_A M \to Y \otimes_A M$都是单射。

1. 设序列$0 \to X \to F \to N \to 0$正合，其中$F$自由，$X \otimes_A M \to F \otimes_A M$是单射。证明$N$是优良的。对另一个序列$0 \to X' \to Y' \to N \to 0$，使用由$Y' \times F$中在$N$里有相同像的对组成的模$P$。推出$A/\mathfrak{m}$是优良的。
2. 设$N_1 \subseteq N$，且$N_1$和$N/N_1$都优良。证明$N$是优良的。由此，每个有限长度的$A$-模都是优良的。
3. 设$I$是$A$的理想，$z \in I \otimes_A M$满足$\mu_I(z) = 0$。证明对每个$n$，$z$都在$(I \cap \mathfrak{m}^n) \otimes_A M$的像中。利用 Artin-Rees 引理以及关于$I \otimes_A M$这个$B$-模的@thm:acmp-krull-intersection作结。
:::

::: exercise exr:flt-compute {level=2 compute=true}
对$k[x, y] \to k[x, u]$，$y \mapsto xu$，对点$(0, 0)$、$(1, 0)$和$(1, 2)$运行@alg:flt-fibres。写出纤维及其维数。对$(x, u) \mapsto (x^2, u^2)$也这样做，并用平坦性解释其差别。
:::

::: exercise exr:flt-lean {level=2 lean=true}
在 Mathlib 中，平坦模是`Module.Flat`。证明：局部环上有限表示的平坦模是自由的。

```lean
import Mathlib

example (A M : Type*) [CommRing A] [IsLocalRing A] [AddCommGroup M] [Module A M]
    [Module.FinitePresentation A M] [Module.Flat A M] : Module.Free A M := by
  sorry
```
:::
