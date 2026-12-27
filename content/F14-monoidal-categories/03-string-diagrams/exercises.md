---
title: 练习
---

::: exercise exr:strd-layers {level=1}
取盒子 $m \colon a \, a \to a$ 和 $i \colon () \to a$。画出每个公式的图形，并将其写成层列表：$m \circ (m \otimes 1)$、$m \circ (i \otimes m)$ 和 $(m \otimes 1) \circ (1 \otimes i \otimes 1)$。其中哪一个有多个列表？
:::

::: exercise exr:strd-formula {level=1}
设 $f \colon a \to b \, b$、$g \colon b \to ()$ 和 $h \colon b \to a$。对于每组列表，找出边上的词语，画出图画，并写出公式。

1. $((), f, ())$, $((), g, b)$, $((), h, ())$.
2. $(a, f, ())$, $((), f, b \, b)$, $(b, g, b \, b)$.
3. $((), h, b)$, $(a, g, ())$, $((), f, ())$.
:::

::: exercise exr:strd-orders {level=1}
1. 两列分别有 2 个和 3 个方框，每个方框上方和下方各有一条弦。这个图样包括多少个分层图？请用字母 L（左）和 R（右），把它们写成词并列出。
2. 三列分别有 1、1 和 2 个同类型的方框。现在共有多少个？
:::

::: exercise exr:strd-equal {level=1}
设$f, g \colon a \to a$和$e \colon a \to ()$。下列六个具有源$a \, a$的图中，哪些是等价的？

1. $((), f, a)$, $(a, g, ())$.
2. $(a, g, ())$, $((), f, a)$.
3. $((), g, a)$, $(a, f, ())$.
4. $((), f, a)$, $((), g, a)$.
5. $((), e, a)$, $((), f, ())$.
6. $(a, f, ())$, $((), e, a)$.
:::

::: exercise exr:strd-floating {level=2}
设$s \colon () \to ()$为$\Sigma$的盒子，设$f \colon p \to q$为任意盒子。

1. 证明$(s \cdot q) \circ f \sim f \circ (s \cdot p)$；把$s$放在右边时，结论也成立。
2. 证明对每个字母$a$，都有$s \cdot a \not\sim a \cdot s$。
3. 设$p = ()$或$q = ()$。证明此时有$(s \cdot q) \circ f \sim (q \cdot s) \circ f$。
:::

::: exercise exr:strd-subsets {level=2}
设$\Sigma$有一个字母$a$和一个方框$i \colon () \to a$。用$a^n$表示有$n$个字母的词。

1. 一层$(a^j, i, a^k)$由数字$j$记录。写出两个相邻数字之间的交换操作规则。
2. 证明每个图都等价于一个具有递增数列$j_1 < j_2 < \dots$的图。
3. 证明$\mathcal{D}(\Sigma)$恰好有$\binom{n}{m}$个$a^m \to a^n$。
:::

::: exercise exr:strd-discrete {level=2}
1. 设$\Sigma$有一个字母且没有方框。证明$\mathcal{D}(\Sigma)$仅包含恒等态射。它是哪个幺半群？
2. 证明：对每个签名，$\mathcal{D}(\Sigma)$的每个同构都是恒等态射。
3. 给出一个签名 $\Sigma$ 和规则 $R$，使得 $\mathcal{D}(\Sigma \mid R)$ 在两个不同的对象之间存在同构。
:::

::: exercise exr:strd-mirror {level=2}
设$m$和$i$满足@ex:strd-monoid中的规则。

1. 三条规则中，哪些是自身的镜像？哪些规则会互换位置？
2. 设一个方框$z \colon a \to a$满足$m \circ (z \otimes 1) = z \circ m$。证明$z = m \circ (z i \otimes 1)$。然后写出这个命题的镜像。
3. 把第二部分上下翻转。对于余幺半群，会得到什么？
:::

::: exercise exr:strd-functor-image {level=2}
设$(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{C}'$是强单态函子，$X$把$\Sigma$指派到$\mathcal{C}$中。对于加括号的词$v$，令$\varphi_v \colon v(FX) \to F(v(X))$为@sec:mlch-functors的标准映射，其中$FX$的对象是$F(X_a)$。

1. 为方框$f$定义$(FX)_f$，使得$FX$是$\mathcal{C}'$中的一个指派。
2. 证明对于每个图$d$，都成立$\varphi_w \circ d_{v, w}(FX) = F(d_{v, w}(X)) \circ \varphi_v$。
3. 推导：两个图之间的方程在$X$成立时，在$FX$也成立。
:::

::: exercise exr:strd-composite {level=2}
在@ex:strd-nested中写出$\eta'' = (R \eta' L) \circ \eta$和$\varepsilon'' = \varepsilon' \circ (L' \varepsilon R')$。画出$(\varepsilon'' L' L) \circ (L' L \eta'')$的图。用移动操作和折线方程证明它是$L' L$的恒等。
:::

::: exercise exr:strd-random {level=2 compute=true}
为@alg:strd-class编写程序。计算以$a \, a \, a$为源的随机图所在类的大小。首先取 100 个由$a \to a$、$a \, a \to a$和$a \to a \, a$类型的方框组成的、含 8 个方框的列表。然后取 100 个由$a \to a$、$a \, a \to a$、$() \to a$和$a \to ()$类型的方框组成的、含 6 个方框的列表。将最大类与$8!$和$6!$进行比较。
:::

::: exercise exr:strd-lean {level=2 lean=true}
在 Lean 中为一个非严格的单态范畴证明四框法则。把光标放进证明中，观察 widget 显示的图。

```lean
import Mathlib.CategoryTheory.Monoidal.Category
import Mathlib.Tactic.Widget.StringDiagram

open CategoryTheory MonoidalCategory

example {C : Type*} [Category C] [MonoidalCategory C] {A B D A' B' D' : C}
    (f : A ⟶ B) (g : B ⟶ D) (h : A' ⟶ B') (k : B' ⟶ D') :
    (f ▷ A' ≫ B ◁ h) ≫ (g ▷ B' ≫ D ◁ k) = (f ≫ g) ▷ A' ≫ D ◁ (h ≫ k) := by
  sorry
```
:::

::: exercise exr:strd-mates {level=3}
设$L, L', L'' \colon \mathcal{C} \to \mathcal{D}$有右伴随$R$、$R'$、$R''$，其中单位、余单位分别为$\eta, \eta', \eta''$、$\varepsilon, \varepsilon', \varepsilon''$。$\theta \colon L \Rightarrow L'$的伴是$\hat\theta = (R \varepsilon') \circ (R \theta R') \circ (\eta R') \colon R' \Rightarrow R$。

1. 画出$\hat\theta$。证明$1_L$的伴是$1_R$。
2. 设$\theta' \colon L' \Rightarrow L''$。证明$\theta' \circ \theta$的伴是$\hat\theta \circ \hat\theta'$。
3. 证明$\theta \mapsto \hat\theta$是双射。由此推出：同一个函子的两个左伴随是同构的。
:::

::: exercise exr:strd-trees {level=3}
设$\Sigma$具有字母$a$和框$m \colon a \, a \to a$，且设$R$仅满足结合律。证明$\mathcal{D}(\Sigma \mid R)$恰好有$\binom{k - 1}{n - 1}$个态射$a^k \to a^n$到$k, n \ge 1$。
:::

::: exercise exr:strd-cancel {level=3}
1. 设$d$和$e$是关于$\Sigma$的平行图，且$a$是一个带有$d \cdot a \sim e \cdot a$的字母。证明$d \sim e$。
2. 找出一个态射为$h \neq k$且对象为$A$的单子范畴，使得$h \otimes 1_A = k \otimes 1_A$。
:::

::: exercise exr:strd-normal-form {level=4 source=delpeuchvicary2022}
1. 设$\Sigma$为签名，其中源和目标都不为空；设$d$为图。只用交换移动，并且只能按从@eq:strd-move第一对到第二对的方向进行。证明任何这样的移动序列都会终止，且最后的图只取决于$d$的类。
2. 对任意签名下的连通图，证明同样的结论。
:::

## 讨论

- 讲一讲：用桌上的两枚硬币，向朋友解释为什么对两个标量有$s \circ t = t \circ s$。然后解释为什么一枚硬币不能穿过横跨桌面的线。
- 有些书从下到上绘图。本章的哪些定理和图形会因此改变？
- 项目：扩展 Go 包，使它也能用幺半群的规则替换层。让它搜索两个有五个叶子的树是否相等，并画出每一步。
