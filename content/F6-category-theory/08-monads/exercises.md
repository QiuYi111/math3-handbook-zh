---
title: 练习
---

::: exercise exr:mnd-maybe-laws {level=1}
设$T$为可能单子，且$X = \{a\}$。写出集合$T(X)$、$T(T(X))$和$T(T(T(X)))$，以及映射$\eta_X$、$\mu_X$、$\eta_{T(X)}$、$T(\eta_X)$、$\mu_{T(X)}$和$T(\mu_X)$的表格。验证@def:mnd-monad的三条法则。然后验证$\mu$在映射$\{a, b\} \to \{a\}$处的自然性。
:::

::: exercise exr:mnd-maybe-algebras {level=1}
证明每个点$x_0 \in X$都给出一个可能单子的代数$(X, a)$，且满足$a(\ast) = x_0$；并证明每个代数都恰好由一个这样的点以这种方式产生。证明代数间的态射就是保持这些点的映射。
:::

::: exercise exr:mnd-ab-monad {level=1}
描述自由阿贝尔群函子$S \mapsto \mathbb{Z}^{(S)}$与遗忘函子$\mathsf{Ab} \to \mathsf{Set}$（@ex:adj-free-three）之间伴随的单子。对于$S = \{x, y\}$，计算$\mu_S$在$\mathbb{Z}^{(\mathbb{Z}^{(S)})}$的元素$2 e_u + 3 e_v$上的值，其中$u = e_x - e_y$和$v = e_y$。
:::

::: exercise exr:mnd-two-point {level=1}
使用@prop:mnd-closure-operator，找出偏序集$\{0 < 1\}$上的所有单子。证明其中恰好有一个不是恒等单子，并找出它的代数。
:::

::: exercise exr:mnd-kleisli-partial {level=2}
设$\mathsf{Set}_\ast$为带点集合的范畴。使用@prop:mnd-maybe-partial将@thm:mnd-initial-terminal的 maybe 代数的比较函子$L$视为函子$\mathsf{Par} \to \mathsf{Set}_\ast$。证明$L$是满忠实函子，因此$\mathsf{Par}$等价于$\mathsf{Set}_\ast$。$L$是范畴的同构吗？
:::

::: exercise exr:mnd-power-set-algebras {level=2}
完成@prop:mnd-power-set-algebras的证明。设$X$是完备格，且满足$a(A) = \sup A$。证明$(X, a)$是幂集单子的代数。然后证明，两个这样的代数之间的映射是代数同态，当且仅当它保持所有最小上界；并证明这样的映射是单调的。
:::

::: exercise exr:mnd-action-algebras {level=2}
设$G$是一个群。证明$G \times -$的代数是带有$G$作用的集合，且代数间的态射是满足$f(g x) = g f(x)$的映射$f$。证明$G \times -$是$\mathsf{Set}$与$G$-集范畴之间伴随关系的单调。找出$\mathbb{Z}/2 \times -$在$\{0, 1, 2\}$上的$4$代数。
:::

::: exercise exr:mnd-ab-monadic {level=2}
使用@thm:mnd-beck证明遗忘函子$\mathsf{Ab} \to \mathsf{Set}$是单子的。依照@prop:mnd-grp-monadic的证明过程，验证$C$上的积是可交换的。
:::

::: exercise exr:mnd-comonad-product {level=2}
固定一个集合 $A$。验证 $T(X) = X \times A$ 连同 $\varepsilon_X(x, a) = x$ 和 $\delta_X(x, a) = ((x, a), a)$ 在 $\mathsf{Set}$ 上构成一个余单子。余代数是一个映射 $c \colon X \to T(X)$，其中 $\varepsilon_X \circ c = 1$ 且 $T(c) \circ c = \delta_X \circ c$。证明余代数就是由集合 $X$ 和一个映射 $X \to A$ 组成的对。找一个伴随对，使它的余单子是 $T$。
:::

::: exercise exr:mnd-from-adjunction {level=3}
证明@thm:mnd-from-adjunction中关于余单子的那一半，并在每一步说明用到的三角恒等式或自然性方块。然后计算自由幺半群伴随对的余单子 $F G$：对一个幺半群 $M$，描述 $F G(M)$、$\varepsilon_M$ 和 $\delta_M$，并计算 $\delta_M$ 在词 $(m_1)(m_2)$ 上的值。
:::

::: exercise exr:mnd-list-monoids {level=3}
完成@thm:mnd-list-monoids的证明。设 $M$ 是一个幺半群，并设 $a$ 把一个列表映射为其各元素的乘积，其中 $a([\,]) = e$。利用一般的结合律证明$(M, a)$是列表单子的代数。证明“从代数到幺半群”和“从幺半群到代数”这两个构造互为逆。由此推出，自由幺半群伴随对的比较函子是范畴的同构。
:::

::: exercise exr:mnd-initial-terminal {level=3}
证明@thm:mnd-initial-terminal的第 2 部分。说明 $L$ 是一个函子，$G \circ L = G_T$ 且 $L \circ F_T = F$，并且没有别的函子同时满足这两个性质。然后说明 $L$ 是全忠实的，因此 $\mathcal{C}_T$ 与 $\mathcal{D}$ 的满子范畴等价，该满子范畴的对象是 $F(X)$。
:::

::: exercise exr:mnd-beck {level=3}
证明@thm:mnd-beck的另一半。首先设 $G = U^T$。设 $f, g \colon (A, \alpha) \to (B, b)$ 是代数的态射，并设 $e \colon B \to C$ 连同 $s$ 和 $t$ 是 $f$ 与 $g$ 在 $\mathcal{C}$ 中的分裂余等化子。证明 $c = e \circ b \circ T(s)$ 使 $(C, c)$ 成为代数，进而 $e$ 是代数的态射，并且它是 $\mathcal{C}^T$ 中的余等化子。证明 $U^T$ 产生这个余等化子。然后通过等价 $K$ 推广到任意单子伴随 $G$。
:::

::: exercise exr:mnd-chaus {level=3}
设 $X$ 是一个集合。给 $\beta X$ 赋予拓扑，其基为集合 $\widehat{A}$（$A \subseteq X$）。证明 $\beta X$ 是紧致的豪斯多夫空间。证明每个从 $X$ 到紧致豪斯多夫空间 $K$ 的映射 $f$ 都恰好延拓为一个连续映射 $\beta X \to K$，即 $\mathcal{U} \mapsto \lim f(\mathcal{U})$。由此推出 $X \mapsto \beta X$ 是遗忘函子 $\mathsf{CHaus} \to \mathsf{Set}$ 的左伴随，且它的单子是超滤子单子。描述这个单子在有限集上是什么样。
:::

::: exercise exr:mnd-manes {level=4 source=manes1969}
证明@thm:mnd-manes的另一半。设 $(X, a)$ 是超滤子单子的代数。称 $A \subseteq X$ 为闭集，如果对每个包含 $A$ 的超滤子 $\mathcal{U}$，都有 $a(\mathcal{U}) \in A$。证明这些闭集构成一个拓扑，其中 $\mathcal{U}$ 收敛到 $x$ 当且仅当 $a(\mathcal{U}) = x$，且该拓扑是紧致的豪斯多夫拓扑。证明这是唯一满足 $a = \lim$ 的紧致豪斯多夫拓扑，并证明代数的态射是连续的。
:::

::: exercise exr:mnd-moggi {level=4 source=moggi1991}
设 $T$ 是 $\mathsf{Set}$ 上的单子。用 $t(x, w) = T(y \mapsto (x, y))(w)$ 定义 $t_{X, Y} \colon X \times T(Y) \to T(X \times Y)$。证明 $t$ 关于 $X$ 和 $Y$ 是自然的，$t(x, \eta_Y(y)) = \eta_{X \times Y}(x, y)$ 成立，且 $t$ 与 $\mu$ 相容。证明 $t$ 是唯一关于 $X$ 自然、且在 $X = \{\ast\}$ 时与该公式一致的族。然后用 $t$ 说明程序 `do let y ← m x; f x y`（其中 $m \colon X \to T(Y)$，$f \colon X \times Y \to T(Z)$）的含义。
:::

::: exercise exr:mnd-compute {level=2 compute=true}
利用`monad`包中的函数 `Algebras`，结合幂集单子，数一数含有 $3$ 个元素的集合上有多少个代数。用@prop:mnd-power-set-algebras解释答案：列出 $\{0, 1, 2\}$ 上的所有完全格。然后数一数在 $3$ 个点上 maybe 单子和 $\mathbb{Z}/3 \times -$ 各有多少个代数，并解释这两个答案。
:::

::: exercise exr:mnd-lean {level=2 lean=true}
在 Mathlib 中，`Adjunction.toMonad` 是来源于@thm:mnd-from-adjunction的单子。它的单位是 `η`，乘法是 `μ`。证明这些定义与正文一致，只需用`rfl`：

```lean
import Mathlib.CategoryTheory.Monad.Adjunction
open CategoryTheory

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (X : C) : adj.toMonad.obj X = G.obj (F.obj X) :=
  sorry

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (X : C) :
    adj.toMonad.μ.app X = G.map (adj.counit.app (F.obj X)) :=
  sorry
```
:::

::: lean exr:mnd-lean
:::

## 谈谈它

- 一个单调看起来像一个幺半群，其中 $\mu$ 是乘积，$\eta$ 是单位。向朋友解释，在何种意义上一个单调是一个幺半群，以及在哪个范畴中。
- 克莱利范畴仅包含自由代数，而埃伦伯格-莫尔范畴包含所有代数。对于幺半群，哪些对象属于前者，哪些属于后者？
- 群在 $\mathsf{Set}$ 上是单子的，拓扑空间不是，但紧致豪斯多夫空间是。讨论这说明代数结构与拓扑有何区别。
- 本是一位 Go 程序员，每完成一步就写一次 `if err != nil { return err }`。解释 maybe 单子（或错误单子）如何隐藏这些代码行。
- 小项目：使用`monad`包，为乘法下的幺半群 $\{0, 1\}$ 编写单子 $M \times -$，用`CheckLaws`验证其定律，并数一数它在 $2$ 和 $3$ 个点上有多少个代数。
