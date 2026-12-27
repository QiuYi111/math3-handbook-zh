---
title: 补充阅读
---

## 历史

正合序列的思想出现在 Hurewicz 于 1941 年的一篇摘要中。Kelley 和 Pitcher 在 1947 年给它起了这个名字 [@kelley1947]。对于链复形的短正合序列，他们构造了边界态射，并证明了长同调序列是正合的。他们还证明正向极限保持正合性，而逆向极限不保持。Eilenberg 和 Steenrod 把长正合序列立为同调理论的公理之一，并把 Mayer–Vietoris 序列命名为 [@eilenbergsteenrod1952]。这里我们沿用 [@weibel1999] 中的历史叙述。

Bockstein 在 1942 年研究了不同系数的同调 [@bockstein1942]，@sec:lexh-bockstein中的连接态射以他的名字命名。Puppe 在 1958 年发现，一个空间的映射及其锥构成一个无限延续的序列，并且三步之后映射以带符号的悬垂形式再次出现 [@puppe1958]。为复形的情形，这就是@thm:lexh-rotation。

## 去向

第四章用@thm:lexh-long-exact和@prop:lexh-natural构建导子的长正合序列，并找出极限额外添入的项。第五章分解@eq:lexh-bockstein。第八章无限重复@exr:lexh-couple的步骤，由此得到谱序列。第十一章把@thm:lexh-rotation和辫子立为公理。在第十二章中，@eq:lexh-phi的态射$\varphi$变为可逆，因此在那一章里每个短正合序列都是三角。

在 Mathlib [@mathlib2026] 中，长正合序列是 `CategoryTheory.ShortComplex.ShortExact.homology_exact₁` 及其两个伴随对象，连接态射是 `CategoryTheory.ShortComplex.ShortExact.δ`。锥是 `CochainComplex.mappingCone`。

## 其他书籍 {#sec:lexh-other-books}

Kashiwara 和 Schapira [@kashiwaraschapira2006，第11章]与我们一样，在加法范畴中处理锥。各处符号不完全相同。

- Mathlib 有@def:lexh-cone的锥。但它的锥三角的第三个态射是$-\pi$。因此对它来说，与@prop:lexh-triangle-sign中的$\delta$比较时不需要变号。由@exr:lexh-negative，它的三角按同样的规则旋转。
- Weibel [@weibel1994，第1.5节]写作$d(a, b) = (-da,\ db - fa)$，其中$f$的符号相反。同构$(a, b) \mapsto (-a, b)$把一个锥变到另一个锥。他的移位方向相反，因此他的$A[-1]$是本书的$A[1]$。

在照搬关于三角的命题之前，先用像@ex:lexh-sign这样的小例子比较一下第三个态射。
