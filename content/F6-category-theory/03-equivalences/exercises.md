---
title: 练习
---

::: exercise exr:eqv-exponent-two {level=1}
设$A$是一个阿贝尔群，且对每个$a \in A$都有$a + a = 0$。证明$A$是域$\mathbb{F}_2$上的向量空间，并且这种向量空间结构只有一个。再证明$\mathsf{Ab}$中由这些群构成的满子范畴与$\mathsf{Vect}_{\mathbb{F}_2}$同构。
:::

::: exercise exr:eqv-two-one {level=1}
设$\mathsf{1}$为只有一个对象和一个态射的范畴，设$\mathsf{2}$为序集$0 < 1$。证明不存在函子$\mathsf{1} \to \mathsf{2}$，也不存在函子$\mathsf{2} \to \mathsf{1}$是等价函子。因此$\mathsf{1}$和$\mathsf{2}$不等价。
:::

::: exercise exr:eqv-preorder-skeleton {level=1}
按整除关系给整数排序：当$a$整除$b$时，$a \le b$。证明这是一个前序，并求出它的同构类。描述一个骨架。骨架中的最大元素是哪个整数？
:::

::: exercise exr:eqv-initial {level=1}
求$\mathrm{Mat}_K$和$\mathsf{FinVect}_K$的初始对象与终对象。验证@thm:eqv-mat-vect中的函子$M$把它们互相对应，如@prop:eqv-preserves所述。
:::

::: exercise exr:eqv-group-categories {level=1}
设$G$和$H$为群。证明$\mathsf{B}G \simeq \mathsf{B}H$当且仅当$G \cong H$。
:::

::: exercise exr:eqv-opposite-equivalence {level=2}
1. 证明等价$F \colon \mathcal{C} \to \mathcal{D}$给出等价$\mathcal{C}^{\mathrm{op}} \to \mathcal{D}^{\mathrm{op}}$，且二者在对象和态射上的作用相同。
2. 证明偏序集$(\mathbb{Z}, \le)$与其对偶偏序集同构。
3. 证明偏序集$(\mathbb{N}, \le)$不等价于其对偶偏序集。（使用@prop:eqv-preserves。）
:::

::: exercise exr:eqv-polynomials {level=2}
设$K$为一个域，对于$n \ge 0$，令$P_n$为$K$上次数小于$n$的多项式空间，带有$P_0 = \{0\}$。

1. 证明$\mathsf{FinVect}_K$中在空间$P_n$上的满子范畴是一个骨架。
2. 用基$1, t, \dots, t^{n-1}$，描述这个骨架与$\mathrm{Mat}_K$之间的等价。它是范畴的同构吗？
3. 导数$P_3 \to P_3$对应的矩阵是什么？
:::

::: exercise exr:eqv-bijections-skeleton {level=2}
设$\mathcal{B}$为由有限集及其间的双射构成的群胚。设$\mathcal{S}$是以$0, 1, 2, \dots$为对象的范畴，其中$\mathcal{S}(n, n) = S_n$，即$\{1, \dots, n\}$上的对称群，$S_0$是平凡群，不同对象之间没有态射。证明$\mathcal{B} \simeq \mathcal{S}$。这与@ex:eqv-bijections有何关系？
:::

::: exercise exr:eqv-pointed {level=2}
带点集合是指带有选定元素$x_0$的集合$X$；从$(X, x_0) \to (Y, y_0)$到另一个带点集合的态射是一个映射$f$，满足$f(x_0) = y_0$。部分函数$X \rightharpoonup Y$是定义在子集$D \subseteq X$上的函数$g \colon D \to Y$。若$g$在$x$处有定义，且$h$在$g(x)$处有定义，则$g \colon X \rightharpoonup Y$与$h \colon Y \rightharpoonup Z$的复合在$x$处有定义。

1. 证明集合与部分函数构成一个范畴 $\mathsf{Par}$。
2. 证明$(X, x_0) \mapsto X \setminus \{x_0\}$给出从带点集合到$\mathsf{Par}$的一个函子，其中$f$对应$f$在满足$f(x) \ne y_0$的点$x$上的限制。
3. 证明这个函子是等价。它是范畴的同构吗？
:::

::: exercise exr:eqv-character-compute {level=2}
使用@prop:eqv-finite-abelian中的特征标。

1. 列出$A = \mathbb{Z}/2 \times \mathbb{Z}/4$的特征标，写出它们在$(1, 0)$和$(0, 1)$上的取值。证明$\widehat{A} \cong A$。
2. 设$i \colon \mathbb{Z}/2 \to \mathbb{Z}/4$为映射$x \mapsto 2x$。计算$\widehat{i} \colon \widehat{\mathbb{Z}/4} \to \widehat{\mathbb{Z}/2}$。证明$i$是单射，$\widehat{i}$是满射。
:::

::: exercise exr:eqv-skeletons-iso {level=3}
1. 证明两个骨架范畴之间的等价是范畴的同构。
2. 设$\mathcal{S}$是$\mathcal{C}$的骨架，$\mathcal{T}$是$\mathcal{D}$的骨架。证明$\mathcal{C} \simeq \mathcal{D}$当且仅当$\mathcal{S} \cong \mathcal{T}$。
:::

::: exercise exr:eqv-unique-inverse {level=3}
设$F \colon \mathcal{C} \to \mathcal{D}$是一个函子，且$G$和$G'$都是$F$的逆等价函子，并带有自然同构：对$G$为$\eta, \varepsilon$，对$G'$为$\eta', \varepsilon'$。证明$G \cong G'$，所用的自然同构由$\eta$和$\varepsilon'$构造。由此推出：在@thm:eqv-criterion的证明中，两种不同选择所得的函子$G$彼此自然同构。
:::

::: exercise exr:eqv-boolean-atoms {level=3}
1. 设$B$为$30$的所有正因数构成的集合，并规定$b \wedge c = \gcd(b, c)$、$b \vee c = \operatorname{lcm}(b, c)$、$b' = 30/b$、$0 = 1$和$1 = 30$。证明$B$是一个布尔代数。求出它的原子，并找出集合$X$，使得$B \cong \mathcal{P}(X)$。
2. 证明：有限布尔代数有 $2^n$ 个元素，其中 $n \ge 0$。由此推出：对任意补元运算，$12$ 的 $\gcd$ 和 $\operatorname{lcm}$ 的因数都不构成布尔代数。
3. 在有限集的映射中，哪一个在@thm:eqv-boolean下对应于从$6$的因数到$30$的因数的同态？这个同态把$2$映到$2$，把$3$映到$15$。
:::

::: exercise exr:eqv-groupoid-connected {level=3}
设$\mathcal{G}$为一个广群。对每个同构类$c$，在其中选取一个对象$X_c$，并令$G_c$为$X_c$的自同构群。

1. 证明：$\mathcal{G}$等价于这样一个范畴：每个类$c$对应一个对象；从$c$到$c$的态射是$G_c$中的元素；不同对象之间没有态射。
2. 由此推出：两个广群等价，当且仅当它们的同构类之间存在一个双射，且该双射将同构的群对应起来。
:::

::: exercise exr:eqv-stone {level=4 source=stone1936}
斯通证明：布尔代数与每个元素都满足$x^2 = x$的环是同一类对象[@stone1936]。把带有$1$的这种环称为布尔环。

1. 证明：在布尔环中成立$x + x = 0$和$xy = yx$。（展开$(x + x)^2$和$(x + y)^2$。）
2. 在布尔环中，设$x \wedge y = xy$、$x \vee y = x + y + xy$和$x' = 1 + x$。证明这构成一个布尔代数。
3. 在布尔代数中，设$x + y = (x \wedge y') \vee (x' \wedge y)$和$xy = x \wedge y$。证明这是个布尔环。
4. 证明这两个对应互为逆映射，并且一个映射是布尔代数同态，当且仅当它是保持$1$的环同态。由此推出：布尔代数范畴与布尔环范畴同构。$x + y$在$\mathcal{P}(X)$中是什么？
:::

::: exercise exr:eqv-morita {level=4 source=andersonfuller1992}
设$R$为一个环，$n \ge 1$，$S = M_n(R)$是$R$上的$n \times n$矩阵环。记$e_{ij}$为在第$(i, j)$个位置为$1$、其余位置为$0$的矩阵@andersonfuller1992。

1. 对于一个模 $M$ 关于 $R$，证明列 $M^n$ 构成一个关于 $S$ 的模，通过矩阵与列的乘积。证明 $M \mapsto M^n$ 是一个函子 $\mathsf{Mod}_R \to \mathsf{Mod}_S$。
2. 设$N$为$S$上的模。证明：$e_{11} N$是$R$上的模，其中$r$的作用是矩阵$r e_{11}$。证明$N \mapsto e_{11} N$是函子$\mathsf{Mod}_S \to \mathsf{Mod}_R$。
3. 证明：$e_{11}(M^n) \cong M$和$N \cong (e_{11} N)^n$通过$u \mapsto (e_{11} u, e_{12} u, \dots, e_{1n} u)$自然同构。由此推出$\mathsf{Mod}_R \simeq \mathsf{Mod}_S$。
4. 设$R = K$为一个域，$n = 2$。证明：环$K$与$M_2(K)$不同构，尽管它们的模范畴等价。
:::

::: exercise exr:eqv-finset-count {level=2 compute=true}
`equiv`包中的函数`FinSets(k)`构建$\mathsf{FinSet}$的满子范畴，其对象是满足$n \le k$的集合$\{0, \dots, n - 1\}$。

1. 手动证明`FinSets(4)`有$499$个态射。
2. 有多少个是同构？
3. 在`FinSets(4)`上运行`Classes`和`Skeleton`。检查是否有$5$个同构类，以及骨架是否有$499$个态射。为什么？
:::

::: exercise exr:eqv-lean-faithful {level=2 lean=true}
在 Mathlib 中，当一个函子`F : C ⥤ D`具有实例`F.Faithful`时，它就是忠实的；此时`F.map_injective`表明`F.map`在每个 hom-集上是单射。两个函子`F`与`G`的复合是`F ⋙ G`。证明两个忠实函子的复合仍是忠实的：

```lean
import Mathlib.CategoryTheory.Equivalence
open CategoryTheory

example {C D E : Type*} [Category C] [Category D] [Category E] (F : C ⥤ D) (G : D ⥤ E)
    [F.Faithful] [G.Faithful] : (F ⋙ G).Faithful where
  map_injective := sorry
```

Mathlib 中有这个公式 `Functor.Faithful.comp`。其结构 `Equivalence`，写作 `C ≌ D`，包含函子以及自然同构 `unitIso` 和 `counitIso`。
:::

::: lean exr:eqv-lean-faithful
:::

## 谈谈它

- 向一位懂线性代数的朋友解释，为什么“矩阵等同于线性映射”这句话既对又不对。哪一半是@prop:eqv-mat-not-iso，哪一半是@thm:eqv-mat-vect？
- 等价的定义要求$G \circ F \cong 1$，而不是$G \circ F = 1$。以$\mathsf{FinSet}$及其骨架为例，讨论函子方程为何过于严格。
- 一个骨架包含每种对象的一个实例，且在同构意义下是唯一的。为什么数学家仍偏好$\mathsf{FinVect}_K$而非$\mathrm{Mat}_K$，以及偏好$\mathsf{FinSet}$而非其骨架？
- 讨论“一个空间通过其上的函数来认识”这一观点。哪些关于@sec:eqv-duality的对偶关系支持这一说法？
- 一个小项目：使用包`equiv`，构建最多包含四个元素的有限集合及其双射所组成的广群。计算其骨架，并将其自同构群与@exr:eqv-groupoid-connected比较。
