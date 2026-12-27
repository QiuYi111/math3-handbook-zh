---
title: 答案与解法
---

## 自我检测

::: answer chk:mlch-opening
1. 它把$b$、$c$和$d$移向$\alpha_{b, c, d}$，并分别在左边乘以$a$、在右边乘以$e$。
2. 一步得到$a(b(c(de)))$。两步可到达它，分别来自$((ab)c)(de)$和$(ab)((cd)e)$。
:::

::: answer chk:mlch-formal
1. 普通词是$a, b, a$，标准形式是$a \otimes (b \otimes a)$。
2. $a$、$I \otimes a$和$a \otimes I$。
3. 全部形式表达式都保持原始词语，$a, b$和$b, a$是不同的序列。
4. 不。源词是$(x \otimes x) \otimes x$，目标词是$x \otimes (x \otimes x)$。箭头$1_X$不是这两个词之间形式态的值。
:::

::: answer chk:mlch-cayley
1. 将固定字符串$w = f(\text{empty string})$置于前面的映射$f(y) = wy$。
2. $A$、$X$、$Y$和$Z$的五边形。
3. 复合$A \otimes (B \otimes -) = (A \otimes B) \otimes -$，其中$\gamma = 1$。
:::

::: answer chk:mlch-strictification
1. 在第2步中，对于含有$\Lambda(\rho_A)$的方程。我们所使用的凯利定理的两个方程也依赖于它。
2. 它是一个严格函子，因为$\varphi$和$\varphi_0$是恒等变换。一般而言，它不是范畴的同构。取$\mathrm{Mat}_K$，并对每个$n$取一个可逆的$n \times n$矩阵$P_n$。函子$F(n) = n$$F(A) = P_n A P_m^{-1}$带有$\gamma_{m, n} = P_{mn}(P_m^{-1} \otimes 1)$是一个模自函子。如果$F$不是恒等函子，则它与$\Lambda(1)$同构，但不等于任何$\Lambda(k)$。
3. 幺半群$M$与由映射$f \colon M \to M$组成的幺半群同构，后者满足$f(xy) = f(x)y$，同构由$a \mapsto L_a$给出。
:::

::: answer chk:mlch-coherence
1. 忠实性用于最后一步，从$\Lambda(f) = \Lambda(g)$推导到$f = g$。严格性用于$N(v)$，它没有括号，因此$N(v) = N(w)$。它再次用于该命题中，其中$\mathcal{D}$的结构映射是恒等映射。
2. 是的，两者都是形式态射$I \otimes I \to I$。相干定理的证明只用到@thm:mnct-kelly的前两个等式，所以我们可以由它推出第三个等式。不过前两个等式必须先证明。
3. 对于$a \otimes b$和$c \otimes d$，映射$n$是恒等式。因此$n_v = j_{(a, b), (c, d)} = (1 \otimes j_{b, (c, d)}) \circ \alpha_{a, b, c \otimes d} = \alpha_{a, b, c \otimes d}$。
:::

::: answer chk:mlch-limits
1. 证明需要一个对象满足$N \times N = N$，并且有不止一个映射$N \to N$。当它是有限集时，这迫使$N$至多只有一个元素，于是只有唯一一个映射。
2. 数字$5$表示$(1, 1)$，因为$6 = 2 \cdot 3$。这个映射把它送到$(2, 2)$，即数$4 \cdot 5 - 1 = 19$。
3. 由严格性得到不含结合子的等式$\beta$。由骨架性得到$D_a \otimes D_b = D_{a + b}$，因此$\mu_{a, b}$是自同构，并有一个标量$\beta(a, b)$。
:::

::: answer chk:mlch-functors
1. 一个是$\varphi_{X, Y}$。另一个是$F(\rho_X \otimes 1_Y) \circ \varphi_{X \otimes I, Y} \circ (\varphi_{X, I} \otimes 1) \circ ((1 \otimes \varphi_0) \otimes 1) \circ (\rho^{-1}_{F(X)} \otimes 1)$。由@def:mcc-monoidal-functor的第三个等式和$\varphi$的自然性，两者相等。
2. $\mathcal{C}'$的对象是$M$中元素组成的有限序列。两个序列在$M$中乘积相同时，它们之间恰有一个态射；否则没有。函子$G$对每个位置作用以相应的同态映射。
:::

::: answer chk:mlch-rewriting
1. $(ab)((cd)e)$的度量是$2 + 1 + 2 + 1 = 6$，最后一个词的度量是$4$。因此最多只有两步。两步是可能的，一步对应$ab$，一步对应$(cd)e$，且两者都必需。因此每条路径都有两步。
2. 结果是$((ab)c)(de)$、$((ab)(cd))e$和$((a(bc))d)e$。第一个和第二个从一个五边形出发，它的块是$ab$、$c$、$d$、$e$。第二个和第三个从一个五边形出发，它的块是$a$、$b$、$c$、$d$。第一个和第三个从一个四边形出发，因为第三步发生在第一个的块$(ab)c$内部。
3. 不对。两边不是同样两个词之间的形式态射，而且这个等式一般不成立。
:::

## 练习题

::: solution exr:mlch-words
各普通词依次是$a, b, c, b$、$a, a$和空序列。对应的标准形式是$a \otimes (b \otimes (c \otimes b))$、$a \otimes a$和$I$。这些普通词各不相同，所以列表中不同的词之间没有形式态射。
:::

::: solution exr:mlch-which-formal
1. 两者都是形式的，从词$I \otimes (I \otimes a)$到词$I \otimes a$。所以它们相等。
2. 交换映射不是形式的，而且两个映射在$e_1 \otimes e_2$处取值不同。
3. 它们不是形式的，因为$f$可以是任意态射。由$\alpha$的自然性，它们相等。
4. 第一个是形式的。第二个不是$\mathcal{F}(S)$中复合的取值：第一个因子的目标词是$t \otimes (t \otimes t)$，第二个因子的源词是$(t \otimes t) \otimes t$。它们相等当且仅当$\alpha_{T, T, T} = 1$，因为$\alpha_{T, T, T}$可逆。在@sec:mlch-limits的第一个例子里，它是$-1$。
:::

::: solution exr:mlch-four
这些词及其对应数值是：$((ab)c)d$对应$3 + 2 + 1 = 6$，$(a(bc))d$对应$3 + 1 + 1 = 5$，$(ab)(cd)$对应$2 + 1 + 1 = 4$，$a((bc)d)$对应$1 + 2 + 1 = 4$，$a(b(cd))$对应$3$。步骤如下：
$$ ((ab)c)d \to (a(bc))d \to a((bc)d) \to a(b(cd)) , \qquad ((ab)c)d \to (ab)(cd) \to a(b(cd)) . $$
这两条路径，各有$3$和$2$步，没有其他步骤。这是五边形。
:::

::: solution exr:mlch-strict-pentagon
1. 两个图中的所有映射都是恒等映射，所以两者都表示$1 = 1$。
2. 自然性对任意$a$、$l$和$r$都成立，因为$M$是可交换的。五边形一边有两个结合因子，另一边有三个。因子$1 \otimes a$是$1 \cdot a = a$。因此它表示$a^2 = a^3$。由于$a$可逆，得$a = 1$。三角形表示$l a = r$，所以$l = r$。答案是$a = 1$和$l = r$，其中$l$可取任意可逆元素。
:::

::: solution exr:mlch-group-cayley
1. 一个函子$G \to G$是集合$G$上的映射$f$。同构$\gamma$是恒等映射，因此$f(xy) = f(x) y$成立。两个规则成立，因为所有态射都是恒等映射。由@eq:mlch-equivariant及其后的文字可知，对象是映射$L_a$。自然变换的值是恒等映射，因此唯一的态射是恒等映射。
2. 函子$\Lambda$把$a$映到$L_a$。它是在只含恒等态射的两个范畴之间的等价，所以在对象上是双射。它保持乘积和单位。所以$G$与映射$L_a$构成的幺半群同构。
3. 由于$L_a \circ L_{a^{-1}} = L_1 = 1$，每一个$L_a$都是集合$G$的一个排列。这是唯一一处我们使用逆元的地方。对于一个幺半群，映射$L_a$不必是双射。
:::

::: solution exr:mlch-loops
1. 恒等式$1_v$是一个形式映射$v \to v$。由@thm:mlch-coherence$f = 1_v$可知，因此$f(X) = 1$。
2. 根据第1部分，唯一的形式态射$a \otimes a \to a \otimes a$的值是恒等映射。将$u \neq 0$代入$V$中，则得$c (u \otimes u) \neq u \otimes u$，因为$u \otimes u \neq 0$和$c \neq 1$。
3. 映射$(x \otimes y) \otimes z \mapsto x \otimes (y \otimes z)$和$(x \otimes y) \otimes z \mapsto z \otimes (y \otimes x)$。当$V$的维数至少为$2$且$W \neq 0$时，它们不同。第一个是结合子，所以是形式的。第二个不是，因为只有一个形式态射$(a \otimes b) \otimes a \to a \otimes (b \otimes a)$。两个字母$a$的值相同，都是$V$，而第二个映射把它们交换了。
:::

::: solution exr:mlch-free-monoid
1. 存在形式态$v \to w$的充要条件是$\bar v = \bar w$，且该函子将其映射为$\bar v$的恒等态射。我们有$\overline{v \otimes w} = \bar v \, \bar w$和$\bar I = ()$，因此该函子是严格的。它由@thm:mlch-coherence可知是满射且忠实的：当$\bar v = \bar w$成立时，恰好存在一个态射$v \to w$，否则不存在。它在对象上是满射，因为$p$是$r(p)$的平凡表达。所以它是等价函子。
2. 我们需要同构 $r(p) \otimes r(q) \to r(p \, q)$，且存在唯一的形式选择，即证明 @thm:mlch-coherence中的映射 $j_{p, q}$。取单位为 $1 \colon I \to r(())$。三个等式成立，因为它们是形式态之间的等式。该函子不是严格的：$r(a, b) \otimes r(c) = (a \otimes b) \otimes c$不等于词 $r(a, b, c)$。
3. 一个等价是满射且忠实的。在$\bar v$和$\bar w$之间，若它们相等则存在一个态射，否则不存在。因此，$v$和$w$之间也是如此。这个态射是同构的，因为每个形式态射都是同构的。
:::

::: solution exr:mlch-invertible
1. 在同构的骨架范畴中，同构的对象是相等的。因此，$A$可逆当且仅当存在一个$B$满足$A \otimes B = I = B \otimes A$。若$A$和$A'$均可逆，且满足$B$和$B'$，则$(A \otimes A') \otimes (B' \otimes B) = I$成立，且反向也成立。乘法是结合的，且$I$是单位元，因为该范畴是严格的。$A$的逆是$B$。因此我们得到一个群。
2. @prop:mlch-skeletal 的证明只需做少量修改。设 $D_a = F(K_a)$，令 $\beta(a, b)$ 为自同构 $F(m_{a, b}) \circ \varphi$ 在 $D_a \otimes D_b = D_{ab}$ 上的标量。标量通过乘积的方式保持不变，理由相同。$\beta$ 的方程变为
$$ \beta(a, bc) \, \beta(b, c) = \omega(a, b, c) \, \beta(ab, c) \, \beta(a, b) , $$
所以$\omega$是$\beta$的上边界。我们没有使用$K$的特征，也没有使用$G$的可交换性。
3. 以$G$中的元素为对象，以$\operatorname{End}(a) = K$和$0$为$a \neq b$中唯一的态射$a \to b$。设$a \otimes b = ab$，且设$\otimes$是$K$在态射$s \colon a \to a$、$t \colon b \to b$上的积。若其中一个因子是$0$，则积为$0$。这是一个严格单态范畴，不同对象不互为同构。函子$a \mapsto K_a$，具有$\varphi_{a, b} = m_{a, b}$和$\varphi_0 = 1$，是强单态的，因为$\omega = 1$。它满射、忠实且本质上满射。
:::

::: solution exr:mlch-left-module
1. 代入 $y = 1$。然后 $f(x) = x f(1)$，所以 $f = R_a$与$R_a(x) = xa$。我们有 $R_a(R_b(x)) = xba$，所以 $R_a \circ R_b = R_{ba}$。
2. 结合子必须从$(A \otimes^{\mathrm{rev}} B) \otimes^{\mathrm{rev}} C = C \otimes (B \otimes A)$到$(C \otimes B) \otimes A$。取$\alpha_{C, B, A}^{-1}$。新范畴的左单位映射是$\rho$，右单位映射是$\lambda$。五边形和三角形是$\mathcal{C}$的五边形和三角形，箭头方向相反。
3. $\mathcal{C}$的左模自函子与$\mathcal{C}^{\mathrm{rev}}$的模自函子相同，只是把$(X, Y)$的$\gamma$换成$(Y, X)$的$\gamma$。所以@def:mlch-module-endofunctor的规则变成
$$ F(\alpha_{X, Y, Z}^{-1}) \circ \gamma_{X, Y \otimes Z} \circ (1_X \otimes \gamma_{Y, Z}) = \gamma_{X \otimes Y, Z} \circ \alpha_{X, Y, F(Z)}^{-1} , \qquad F(\lambda_X) \circ \gamma_{I, X} = \lambda_{F(X)} . $$
对于$F = - \otimes A$取$\gamma_{X, Y} = \alpha_{X, Y, A}^{-1} \colon X \otimes (Y \otimes A) \to (X \otimes Y) \otimes A$。这是@thm:mlch-strictification的第1步，用于$\mathcal{C}^{\mathrm{rev}}$。
4. 由@thm:mlch-strictification对$\mathcal{C}^{\mathrm{rev}}$，再结合$A \mapsto - \otimes A$，它等价于$\mathcal{C}^{\mathrm{rev}}$。第1部分说明了同样的次序变更。
:::

::: solution exr:mlch-degree
1. 一个含$n$个字母的括号化乘积有$n - 1$个乘积。乘积中字母的序列称为它的块。除最外层乘积外，其他乘积要么是另一个乘积的左因子，要么是右因子。如果$x \otimes y$是$(x \otimes y) \otimes z$中的左因子，就有一从该词出发的步骤：去掉$x \otimes y$的块，加上$y \otimes z$的块。如果$y \otimes z$是$x \otimes (y \otimes z)$中的右因子，就有一进入该词的步骤，起点的词不含$y \otimes z$的块。所以$n - 2$个内部乘积各给出一条边，每条边都来自其中一个内部乘积。另一端的词包含原词的除一个块之外的所有块。所以不同乘积对应不同点，共有$n - 2$条边。
2. 每条边有两个端点。所以$V$个点有$V(n - 2)/2$条边。$n = 5$时，这是$14 \cdot 3/2 = 21$；$n = 6$时，是$42 \cdot 4/2 = 84$；$n = 7$时，是$132 \cdot 5/2 = 330$。
:::

::: solution exr:mlch-count
结果见表格。该程序将一个词的路径数视为其后续词语路径数之和，并保存每个结果。

| 因子 | 点数 | 边数 | 路径 | 最短路径 | 最长路径 |
| --- | --- | --- | --- | --- | --- |
| 3 | 2 | 1 | 1 | 1 | 1 |
| 4 | 5 | 5 | 2 | 2 | 3 |
| 5 | 14 | 21 | 9 | 3 | 6 |
| 6 | 42 | 84 | 98 | 4 | 10 |
| 7 | 132 | 330 | 2981 | 5 | 15 |

最后两列是$n - 2$和$(n - 1)(n - 2)/2$，边数与@exr:mlch-degree一致。测试`TestGraph`检验所有这些数值。
:::

::: solution exr:mlch-lean
手算的证明就是@ex:mlch-one-line的证明。引理`leftUnitor_tensor_hom`是@thm:mnct-kelly的第一个方程，形式为$\lambda_{B \otimes C} = (\lambda_B \otimes 1_C) \circ \alpha_{I, B, C}^{-1}$。然后两个结合子$\alpha_{I, B, C}$相互抵消。$\alpha$的自然性把$\lambda_B$移到前面，最后用三角形完成证明。

```lean
import Mathlib.Tactic.CategoryTheory.Monoidal.Basic
open CategoryTheory MonoidalCategory

example {V : Type*} [Category V] [MonoidalCategory V] (A B C : V) :
    (ρ_ A).hom ▷ B ▷ C ≫ (α_ A B C).hom =
      (α_ A (𝟙_ V) B).hom ▷ C ≫ (α_ A (𝟙_ V ⊗ B) C).hom ≫
        A ◁ (α_ (𝟙_ V) B C).hom ≫ A ◁ (λ_ (B ⊗ C)).hom := by
  monoidal

example {V : Type*} [Category V] [MonoidalCategory V] (A B C : V) :
    (ρ_ A).hom ▷ B ▷ C ≫ (α_ A B C).hom =
      (α_ A (𝟙_ V) B).hom ▷ C ≫ (α_ A (𝟙_ V ⊗ B) C).hom ≫
        A ◁ (α_ (𝟙_ V) B C).hom ≫ A ◁ (λ_ (B ⊗ C)).hom := by
  rw [← whiskerLeft_comp, leftUnitor_tensor_hom, Iso.hom_inv_id_assoc,
    ← associator_naturality_middle, ← comp_whiskerRight_assoc,
    MonoidalCategory.triangle]
```

第一个证明没有说明它用了哪些公理。第二个证明按课文的顺序列出了这些公理。
:::

::: solution exr:mlch-termination
1. 设$m(w)$是所有乘积$u \otimes v$（在$w$中）的$u$的字母数之和，其中每个$I$算作一个字母。结合子的一步使$m$减少，减少量是$x$的字母数，如@prop:mlch-routes所示。步骤$I \otimes x \to x$去掉一个左因子为一个字母的乘积。步骤$x \otimes I \to x$去掉左因子为$x$的乘积。两步都去掉一个字母，所以这一部分周围各乘积的左因子不会变大。因此每种情况下$m$至少减少$1$。
2. 我们对字母数作归纳。只有一个字母的词是$s = r(s)$或$I = r(())$。假设没有步骤从$w = u \otimes v$开始。那么$u$不是乘积，因为有第一类步骤；且$u \neq I$，因为有第二类步骤。所以$u = s$是$S$的一个字母。没有步骤从$v$开始，所以$v = r(p)$对某个$p$成立。若$p = ()$，则$v = I$，第三类步骤就可行。所以$p \neq ()$且$w = s \otimes r(p) = r(s \, p)$。
3. 由于$m \ge 0$，最多有$m(v)$步，序列终止于一个没有步骤起始的词$w$。由第2部分，$w = r(p)$对某个$p$成立。步骤不改变普通词，所以$p = \bar w = \bar v$。
:::

::: solution exr:mlch-composite-functor
设$\varphi$、$\varphi'$和$\varphi''$分别是$F$、$F'$和$F'' = F' \circ F$的结构。则$\varphi''_{A, B} = F'(\varphi_{A, B}) \circ \varphi'_{F(A), F(B)}$且$\varphi''_0 = F'(\varphi_0) \circ \varphi'_0$。我们断言，@eq:mlch-standard-map的标准映射满足
$$ \varphi''_v = F'(\varphi_v) \circ \varphi'_v $$
对每个词$v$，其中$\varphi'_v$是$F'$在对象$F(X_s)$处的标准映射。对一个字母，三个映射都是恒等映射；对$I$，它是$\varphi''_0$的公式。对乘积，由$\varphi'$的自然性得
$$ \begin{aligned} \varphi''_{v \otimes w} &= F'(\varphi_{v(X), w(X)}) \circ \varphi'_{F(v(X)), F(w(X))} \circ \bigl( F'(\varphi_v) \otimes F'(\varphi_w) \bigr) \circ (\varphi'_v \otimes \varphi'_w) \\ &= F'(\varphi_{v(X), w(X)}) \circ F'(\varphi_v \otimes \varphi_w) \circ \varphi'_{v(FX), w(FX)} \circ (\varphi'_v \otimes \varphi'_w) = F'(\varphi_{v \otimes w}) \circ \varphi'_{v \otimes w} . \end{aligned} $$
对对象，每个条目都应用 $F' \circ F$。对于一个态射 $f \colon \mathbf{X} \to \mathbf{Y}$，我们得到
$$ G_{F'}(G_F(f)) = \varphi_{F\mathbf{Y}}'^{-1} \circ F' \bigl( \varphi_{\mathbf{Y}}^{-1} \circ F(f) \circ \varphi_{\mathbf{X}} \bigr) \circ \varphi'_{F\mathbf{X}} = \varphi_{\mathbf{Y}}''^{-1} \circ F''(f) \circ \varphi''_{\mathbf{X}} = G_{F''}(f) . $$
:::

::: hint exr:mlch-direct
由@exr:mlch-termination，每个词都有通向其标准形的路径。对$m$作归纳，证明所有这些路径给出同一个形式态射。从一个词出发且相互重叠的两步属于以下几类：

- 两个结合子，由五边形封闭；
- $(I \otimes y) \otimes z$、$(x \otimes I) \otimes z$和$(x \otimes y) \otimes I$，各自带有结合子；去掉单位后，由@thm:mnct-kelly的第一式、三角关系以及@thm:mnct-kelly的第二式封闭；
- $I \otimes I$加上两种去掉单位的方法，由$\lambda_I = \rho_I$封闭。

其余所有配对都给出方块形交换图，这由$\alpha$、$\lambda$和$\rho$的自然性以及$\otimes$是函子得到。
:::
