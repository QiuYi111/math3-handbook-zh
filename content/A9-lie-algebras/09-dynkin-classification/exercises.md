---
title: 练习
---

除非题目另有说明，$\Phi$是欧几里得空间$E$中的根系，具有基$\alpha_1, \dots, \alpha_n$和卡坦矩阵$C$。顶点的编号与@fig:dynk-opening相同。

::: exercise exr:dynk-b3-c3 {level=1}
写出$B_3$和$C_3$在@prop:rsys-classical所给基下的卡坦矩阵。验证每一个矩阵都是另一个的转置，并用对偶根系解释这一现象。
:::

::: exercise exr:dynk-det-an {level=1}
用行变换或展开式计算$A_n$的卡坦矩阵在$n = 1, 2, 3, 4$时的行列式，不用@prop:dynk-det的递推关系。与$n + 1$比较。
:::

::: exercise exr:dynk-rank-two-dim {level=1}
证明秩为 $2$ 的单李代数在 $\mathbb{C}$ 上的维数为 $8$、$10$ 和 $14$。秩为 $2$ 的半单李代数若不是单李代数，其维数是多少？
:::

::: exercise exr:dynk-delete {level=1}
对于图$E_8$的每个顶点，删除该顶点及其边。记录剩余部分的连通分支类型。
:::

::: exercise exr:dynk-connected {level=2}
给出@prop:dynk-connected的第一个结论的另一种证明，不依赖@prop:rsys-irreducible-base。

1. 设该图连通。证明$\alpha_1 + \dots + \alpha_n$是根。
2. 推出$\Phi$不可约。
3. 设该图由两个非空部分组成，且两部分之间没有边。证明$\Phi$是可约的。
:::

::: exercise exr:dynk-rules {level=2}
再用单向量法证明@lem:dynk-admissible-rules中的规则3和规则4，并找出一个适用于整个链的法则。设$U$为一个可接受的集合。

1. 证明循环图的顶点和 $x$ 满足 $(x, x) \leq 0$。这给出了规则 3。
2. 设$v_1, \dots, v_k$是一条单边链，$u_1, \dots, u_l$是链外与它相连的顶点，$u_j$与链由$m_j$条边相连。对$x = 2\sum_i v_i + \sum_j \sqrt{m_j}\,u_j$计算$(x, x)$，并得出$m_1 + \dots + m_l \leq 3$。
3. 说明第2部分为何包含规则4，以及它如何替代@thm:dynk-diagrams证明中的规则5。
:::

::: exercise exr:dynk-highest-g2 {level=2}
证明$G_2$的最高根是$3\alpha_1 + 2\alpha_2$，其中$\alpha_1$是短根。只用卡坦矩阵和@prop:dynk-highest。短根中哪个是最高根？
:::

::: exercise exr:dynk-so6 {level=2}
设$V = \mathbb{C}^4$，$\mathfrak{sl}_4$通过$x(v \wedge w) = xv \wedge w + v \wedge xw$作用在外平方$\Lambda^2V$（@def:wedge-exterior-power）上。

1. 证明$\omega \wedge \omega' = B(\omega, \omega')\,e_1 \wedge e_2 \wedge e_3 \wedge e_4$定义了一个在$\Lambda^2V$上的对称双线性型$B$，且$B$是非退化的。
2. 证明对所有$x \in \mathfrak{sl}_4$成立$B(x\omega, \omega') + B(\omega, x\omega') = 0$。
3. 得出$\mathfrak{sl}_4 \cong \mathfrak{so}_6$。
:::

::: exercise exr:dynk-serre-sl3 {level=2}
证明$e_1 = E_{12}$、$e_2 = E_{23}$、$f_1 = E_{21}$、$f_2 = E_{32}$和$h_i = [e_i, f_i]$满足$A_2$在$\mathfrak{sl}_3$中的塞雷关系，并且它们生成$\mathfrak{sl}_3$。
:::

::: exercise exr:dynk-serre-so5 {level=2}
设 $e_1, e_2$ 是 $\mathfrak{so}_5$ 对于 $B_2$ 的简单根 $\alpha_1 = \varepsilon_1 - \varepsilon_2$ 和 $\alpha_2 = \varepsilon_2$ 的根向量。判断下列元素中哪些属于 $0$：$[e_1, [e_1, e_2]]$、$[e_2, [e_2, e_1]]$、$[e_2, [e_2, [e_2, e_1]]]$。求出数值 $[h_1, e_2]/e_2$ 和 $[h_2, e_1]/e_1$，并与 @ex:dynk-serre-sp4 比较。
:::

::: exercise exr:dynk-diagrams {level=3}
另证@thm:dynk-diagrams，不依赖角度@eq:dynk-arm-angle。设$U$为一个可接受的集合，其图连通。

1. 用@exr:dynk-rules的第2部分证明：该图是一条至多含一条双边的链，或只有一条三边的两个顶点，或一棵树$T_{p,q,r}$。
2. 对每棵树$T_{3,3,3}$、$T_{4,4,2}$、$T_{6,3,2}$，求顶点的正系数线性组合，使它的长度为$0$。
3. 对含五个顶点的链做同样的事，其中双边位于第三和第四个顶点之间。
4. 得出只剩九种类型的图，并找出箭矢。
:::

::: exercise exr:dynk-cartan-determines {level=3}
用反射法另证@thm:dynk-cartan-determines。设$f$是具有$f(\alpha_i) = \alpha'_i$的线性映射，设$s_i$和$s'_i$分别是$\alpha_i$和$\alpha'_i$的反射。证明$f \circ s_i = s'_i \circ f$，然后由@prop:rsys-add-simple的第3部分得$f(\Phi) = \Phi'$，再证明$f$保持所有配对。
:::

::: exercise exr:dynk-f4 {level=3}
设$\Phi_l$是@prop:dynk-exceptional-roots第一部分中$24$个长向量的集合，$\Phi_s$是$24$个短向量的集合。设$T$是$\mathbb{R}^4$上的线性映射，满足$T(x) = \tfrac12(x_1 + x_2, x_1 - x_2, x_3 + x_4, x_3 - x_4)$。

1. 证明$T$将所有长度乘以$1/\sqrt2$，即$T(\Phi_l) = \Phi_s$，且$2T(\Phi_s) = \Phi_l$。
2. 用$T$证明$\Phi_l \cup \Phi_s$是一个根系。你只需手动检验长根的反射。
3. 证明它不可约，并通过计数确定其类型。
:::

::: exercise exr:dynk-e8 {level=3}
在$\mathbb{R}^9$中，设$E$为坐标和为$0$的向量空间，设$h = \tfrac13(1, \dots, 1)$和
$$ \Psi = \{\varepsilon_i - \varepsilon_j : i \neq j\} \cup \{\pm(h - \varepsilon_i - \varepsilon_j - \varepsilon_k) : i < j < k\} . $$

1. 证明$\Psi$有$240$个元素，且是根系。把它描述为一个对加法封闭的集合中所有长度为$\sqrt2$的向量。
2. 证明$\varepsilon_i - \varepsilon_{i+1}$、$1 \leq i \leq 7$和$h - \varepsilon_1 - \varepsilon_2 - \varepsilon_3$结合图$E_8$构成一个基。
3. 得出$\Psi$与@prop:dynk-exceptional-roots第二部分中的$240$个向量组成的集合同构。
:::

::: exercise exr:dynk-octonions {level=4 source=baez2002}
设$\mathbb{O}$为满足$a, b \in \mathbb{C}$和$u, w \in \mathbb{C}^3$的四元组$(a, b, u, w)$的空间，配备乘积
$$ (a, b, u, w)(a', b', u', w') = (aa' + u \cdot w', \ bb' + w \cdot u', \ au' + b'u - w \times w', \ a'w + bw' + u \times u') . $$
这些是定义在$\mathbb{C}$上的八元数。令$p = (1, 0, 0, 0)$和$m = (0, 1, 0, 0)$，所以$p + m$是单位元。

1. 设$A \in \mathfrak{sl}_3$和$x, y \in \mathbb{C}^3$。证明下列映射都是导子：$D_A(a, b, u, w) = (0, 0, Au, -A^\mathsf{T}w)$、$D_x(a, b, u, w) = (-x \cdot w, x \cdot w, (a - b)x, x \times u)$、$D^y(a, b, u, w) = (-y \cdot u, y \cdot u, y \times w, (a - b)y)$。
2. 证明$\mathbb{O}$的每个导子都能写成$D_A + D_x + D^y$。所以$\operatorname{Der}(\mathbb{O})$的维数是$14$。
3. 证明$\operatorname{Der}(\mathbb{O})$是$G_2$型的单李代数。
:::

::: exercise exr:dynk-gabriel {level=4 source=gabriel1972}
设$f \colon V_1 \to V_2$和$g \colon V_2 \to V_3$是有向图$1 \to 2 \to 3$在域$k$上的表示，且各向量空间维数有限。

1. 证明它是由@ex:dynk-quiver-a3中的六个表示的若干个直和构成的。
2. 证明这六个表示不可分解，且它们的维数向量是$A_3$中的正根。
3. 对有向图$1 \to 2 \leftarrow 3$做同样的事。
:::

::: exercise exr:dynk-compute {level=2 compute=true}
编写程序，列出所有秩不超过$4$的有限型连通矩阵，对角线外的元素为$0$、$-1$、$-2$或$-3$（@alg:dynk-posdef）。验证（不计重排）其数量分别为$1$、$5$、$15$、$88$，以及$1$、$3$、$3$、$5$。对每种类型，比较它的矩阵个数与$n!$除以该图对称性的个数。
:::

::: exercise exr:dynk-lean {level=2 lean=true}
在 Mathlib 中，类`RootPairing.EmbeddedG2`表示结晶的约化根配对包含一对配对值为$-3$的根。用 Lean 证明：具有这一性质的不可约根配对有十二个根。使用`RootPairing.EmbeddedG2.card_index_eq_twelve`。

```lean
import Mathlib

example (ι R M N : Type*) [CommRing R] [CharZero R] [IsDomain R] [Finite ι]
    [AddCommGroup M] [Module R M] [AddCommGroup N] [Module R N]
    (P : RootPairing ι R M N) [P.EmbeddedG2] [P.IsIrreducible] :
    Nat.card ι = 12 := by
  sorry
```
:::
