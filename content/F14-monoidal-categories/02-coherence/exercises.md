---
title: 练习
---

::: exercise exr:mlch-words {level=1}
找出这三个词在$\{a, b, c\}$上的普通形式和标准形式：
$$ ((a \otimes I) \otimes b) \otimes (I \otimes (c \otimes b)) , \qquad (a \otimes (I \otimes I)) \otimes a , \qquad I \otimes (I \otimes I) . $$
在他们之间，谁之间存在形式态射？
:::

::: exercise exr:mlch-which-formal {level=1}
每一小题都给出单子范畴中源和目标相同的两个态射。它们是某个形式态射$v \to w$的取值吗？它们相等吗？

1. $\lambda_{I \otimes A}$与$1_I \otimes \lambda_A$，从$I \otimes (I \otimes A)$到$I \otimes A$。
2. 对于空间$V = K^2$，考虑映射$x \otimes y \mapsto y \otimes x$与$V \otimes V$上的恒等映射。
3. $\alpha_{B, C, D} \circ ((f \otimes 1_C) \otimes 1_D)$ 和 $(f \otimes (1_C \otimes 1_D)) \circ \alpha_{A, C, D}$，对于一个态射 $f \colon A \to B$。
4. 对于一个满足$(T \otimes T) \otimes T = T \otimes (T \otimes T)$的对象，考虑$\alpha_{T, T, T}$和$\alpha_{T, T, T} \circ \alpha_{T, T, T}$。
:::

::: exercise exr:mlch-four {level=1}
写出四个因子$a$、$b$、$c$、$d$的五种括号方式，以及它们之间的五步。计算每一种对应的@prop:mlch-routes的度量$m$。从第一个词到最后一个词有多少条路径？这些路径分别有多长？
:::

::: exercise exr:mlch-strict-pentagon {level=1}
1. 设$\mathcal{D}$是严格单子范畴。五边形和三角形说明了什么？
2. 设$M$是交换幺半群。它给出一个单对象$\ast$的严格单子范畴：态射是$M$的元素，$\circ$和$\otimes$都是$M$的乘积。现在把结合子换成可逆元$a \in M$，把$\lambda$和$\rho$分别换成可逆元$l$和$r$。对于哪些$a$、$l$和$r$，我们仍得到单子范畴？
:::

::: exercise exr:mlch-group-cayley {level=2}
设$G$是一个群，把它看作单子范畴：元素是对象，只有恒等态射。

1. 描述$\mathcal{E}(G)$中的对象和态射。
2. @thm:mlch-strictification对$G$说了什么？
3. 推导凯莱定理：$G$同构于集合$G$的一个置换群。在哪里使用了逆元？
:::

::: exercise exr:mlch-loops {level=2}
1. 设$f \colon v \to v$是形式态射。证明在每个单子范畴中，$f(X)$都是$v(X)$的恒等映射。
2. 设$K$有超过两个元素，且设$c \in K$带有$c \neq 0, 1$。乘以$c$是一个在$V$上自然的同构$V \otimes V \to V \otimes V$。证明当$V \neq 0$成立时，它不是形式态$a \otimes a \to a \otimes a$的值。
3. 找出$K$-空间上两个不同的自然同构$(V \otimes W) \otimes V \to V \otimes (W \otimes V)$，它们由不含标量的公式给出。哪一个是形式同构？
:::

::: exercise exr:mlch-free-monoid {level=2}
设$S^*$是以$S$为字母表的自由幺半群，即字母的有限序列集合。把它看作只有恒等态射的单子范畴。

1. 证明$v \mapsto \bar v$是严格单子函子$\mathcal{F}(S) \to S^*$，并且它是等价。
2. 函子$r \colon S^* \to \mathcal{F}(S)$把$p$映到它的标准形。找出使它成为强单子函子的结构。它是严格的吗？
3. 证明第1部分中的命题蕴含@thm:mlch-coherence。
:::

::: exercise exr:mlch-invertible {level=2}
设$G$是一个群，$\omega$是$G$的一个归一化的3上余循环，其值在$K^\times$中。

1. 称单子范畴中的对象$A$为可逆的，如果存在对象$B$使得$A \otimes B \cong I \cong B \otimes A$。证明严格骨架单子范畴的可逆对象在$\otimes$下构成群。
2. 设$\mathsf{Vect}_K(G, \omega)$与一个严格骨架范畴单态等价。证明$\omega$是一个上同调边界。
3. 设$\omega = 1$。找出一个严格骨架单子范畴，它与$V$中满足$V \cong K_a$的分次空间范畴单子等价，其中$a \in G$取某些值。
:::

::: exercise exr:mlch-left-module {level=3}
$\mathcal{C}$的左模自函子带有自然同构$\gamma_{X, Y} \colon X \otimes F(Y) \to F(X \otimes Y)$。

1. 设$M$是幺半群。求出所有满足$f(xy) = x f(y)$的映射$f \colon M \to M$，以及它们的复合。
2. 设$\mathcal{C}^{\mathrm{rev}}$是范畴$\mathcal{C}$，乘积取$A \otimes^{\mathrm{rev}} B = B \otimes A$。由$\mathcal{C}$的相应结构求出它的$\alpha$、$\lambda$和$\rho$。
3. 写出$\gamma$必须满足的两条规则。证明$- \otimes A$是左模自函子。
4. 以复合为运算的左模自函子范畴，等价于哪个单子范畴？
:::

::: exercise exr:mlch-degree {level=2}
画出$n \ge 3$个因子的所有括号化组成的图。

1. 证明每一点处恰好有$n - 2$条边相交。
2. 对$n = 5, 6, 7$，由点的数目推出边的数目。
:::

::: exercise exr:mlch-count {level=2 compute=true}
使用包`coherence`中的`LeftBrackets`、`Graph`和`Count`。对$n = 3, 4, 5, 6, 7$，求出括号化的数目以及它们之间的步数。再计算从左边所有括号化到右边所有括号化的路径数，并求出最短路径和最长路径的长度。与@prop:mlch-routes和@exr:mlch-degree比较。
:::

::: exercise exr:mlch-lean {level=2 lean=true}
在 Lean 中证明@ex:mlch-one-line中的等式两次：一次用战术`monoidal`，一次手动证明。在 Mathlib 中，`f ▷ X`是$f \otimes 1_X$，`X ◁ f`是$1_X \otimes f$，而`f ≫ g`先为`f`，再为`g`。

```lean
import Mathlib.Tactic.CategoryTheory.Monoidal.Basic
open CategoryTheory MonoidalCategory

example {V : Type*} [Category V] [MonoidalCategory V] (A B C : V) :
    (ρ_ A).hom ▷ B ▷ C ≫ (α_ A B C).hom =
      (α_ A (𝟙_ V) B).hom ▷ C ≫ (α_ A (𝟙_ V ⊗ B) C).hom ≫
        A ◁ (α_ (𝟙_ V) B C).hom ≫ A ◁ (λ_ (B ⊗ C)).hom := by
  sorry
```
:::

::: exercise exr:mlch-termination {level=3}
我们允许在词中使用单位。一步是将词的一部分$(x \otimes y) \otimes z$替换为$x \otimes (y \otimes z)$，或将一部分$I \otimes x$替换为$x$，或将一部分$x \otimes I$替换为$x$。这里$x$、$y$和$z$都是任意的词。

1. 把@prop:mlch-routes的度量$m$推广到带单位的词，并证明每一步都使它减小。
2. 证明：若一个词中没有步骤开始，则该词是正规形。
3. 设$v$是一个词。证明：从$v$出发的每一步序列，无论按什么顺序执行，都在有限步后终止于$r(\bar v)$。
:::

::: exercise exr:mlch-composite-functor {level=3}
设$F \colon \mathcal{C} \to \mathcal{D}$和$F' \colon \mathcal{D} \to \mathcal{D}_1$为强单态函子，设$G_F$、$G_{F'}$和$G_{F' \circ F}$为证明@prop:mlch-strict-functor中的严格函子。证明$G_{F' \circ F} = G_{F'} \circ G_F$。
:::

::: exercise exr:mlch-direct {level=4 source=maclane1963natural}
对所有带单位的词，由五边形、三角形和@thm:mnct-kelly证明@thm:mlch-coherence，不使用严格范畴。使用@exr:mlch-termination中的步骤，以及@sec:mlch-rewriting中重写证明的形式。
:::

## 谈谈它

- *讲一讲。* 向朋友解释“所有结合子图都可交换”与“所有形式图都可交换”的区别。用一个对象$T$和符号$-1$。
- 有些书说“由麦克莱恩定理，我们可以假设$\mathcal{C}$是严格的”。找一个关于单子范畴的命题，使这句话是该命题证明的正确第一步；再找一个命题，使这句话不是正确证明的第一步。
- 项目：把包`coherence`推广到带单位的词，采用@exr:mlch-termination的步骤。画出从$((I \otimes a) \otimes (b \otimes I)) \otimes c$出发可以到达的所有词的图。
