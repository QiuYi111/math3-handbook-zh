---
title: 答案与解法
---

## 自我检测

::: answer chk:strd-diagrams
1. 层是$((), i, a)$和$((), m, ())$。词语是$a$，然后是$a \, a$，然后是$a$。
2. 第一层有源语言$a \, a \, a \, a$。词语是$a^4$、$a^3$、$a^2$和$a$，所以源语言是$a^4$，目标语言是$a$。
3. 在第三组中，$k$是第二层，$f$是最末一层，所以$k$比$f$高。在前两组中，$f$较高。
:::

::: answer chk:strd-interchange
1. 图示为$((), f, b), (a, g, ())$和$(a, g, ()), ((), f, b)$。该步棋有$u = v = w = ()$。
2. 不对。层间之间的词是$b \, a$，包含$t(g) = b$和$s(f) = a$。仅适用移动的第一种形式，左框为$g$。它返回$((), f, ())$、$((), g, ())$。
3. 它使用了$4 \cdot 5 = 20$步。
:::

::: answer chk:strd-value
1. 一个选择是 $X_m \circ (1 \otimes X_i) \circ \rho^{-1} \colon X_a \to X_a \otimes I \to X_a \otimes X_a \to X_a$。它包含 $\rho^{-1}$。
2. 是的：取$X_f = 1$。这不成立，因为一步操作保持层数不变，而两个图分别有两层和一层。
3. 证明仅需严格范畴$\mathcal{D}(\Sigma)$。假设中类别越少，推论所表达的内容就越强。
:::

::: answer chk:strd-calculus
1. 第一条规则有两个三叶树。其他两条规则有一个始于$i$的链，连接来自左侧或右侧的链$a$。它们的右侧是一条直链。
2. 在左链上有两个框$z$，规则将它们替换为一个。因此复合结构是$z \otimes z$。
3. 镜像，以及旋转半圈的图像。图像本身与上下颠倒的图像，左侧都有标量。
:::

::: answer chk:strd-decide
1. 列有 2、1 和 1 个方格，所以有 $4!/2! = 12$ 个图示。
2. 这个班有$3! = 6$个图，每个对应一个顺序，因为每一对相邻元素都可以互换。第二部分不适用，因为这些词是空的。
:::

::: answer chk:strd-functors
1. 在$R$与$L$之间是$\mathcal{D}$，在外部的是$\mathcal{C}$。
2. 图片中有$L \, R$的线段，它们之间有一段$\eta$的弧。结合律$(\delta L R) \circ \delta = (L R \delta) \circ \delta$是两个$\eta$的副本之间的一次交换操作。
:::

## 练习题

::: solution exr:strd-layers
$m \circ (m \otimes 1)$有层次 $((), m, a)$、$((), m, ())$。公式 $m \circ (i \otimes m)$有层次 $((), i, a \, a)$、$(a, m, ())$、$((), m, ())$。公式 $(m \otimes 1) \circ (1 \otimes i \otimes 1)$有层次 $(a, i, a)$、$((), m, a)$。只有第二个有另一个列表：$i$，而第一个 $m$可以交换，由此得到 $((), m, ())$、$((), i, a)$、$((), m, ())$。在另外两个中，第二个框使用了第一个框的一条弦。
:::

::: solution exr:strd-formula
1. 这些词是 $a$、$b \, b$、$b$、$a$。公式是 $h \circ (g \otimes 1) \circ f$。
2. 这些词是 $a \, a$、$a \, b \, b$、$b \, b \, b \, b$、$b \, b \, b$。公式是 $(1 \otimes g \otimes 1 \otimes 1) \circ (f \otimes f)$。
3. 这些词是 $b \, b$、$a \, b$、$a$、$b \, b$。公式是 $f \circ (h \otimes g)$。
:::

::: solution exr:strd-orders
1. 有$5!/(2! \, 3!) = 10$：LLRRR，LRLRR，LRRLR，LRRRL，RLLRR，RLRLR，RLRRL，RRLLR，RRLRL，RRRLL。
2. 有$4!/(1! \, 1! \, 2!) = 12$。
:::

::: solution exr:strd-equal
1 和 2 可通过一步操作相互等价，即 $u = v = w = ()$。同样，5 和 6 也等价：在图 5 中，$e$的目标位置为空，而执行 $u = v = w = ()$的操作可得到 $(a, f, ())$和 $((), e, a)$。没有其他配对。图 1 到 4 的目标都是 $a \, a$，而图 5 和 6 的目标是 $a$。1 的类是 $\{1, 2\}$，因为这两个图没有其他移动方式。3 的类包含 3 和 $(a, f, ()), ((), g, a)$。图 4 没有移动。
:::

::: solution exr:strd-floating
1. 这是图$s \colon () \to ()$和图$f \colon p \to q$的@lem:strd-exchange：$(1_{()} \cdot f) \circ (s \cdot p) \sim (s \cdot q) \circ f$。在右端有$s$时，将其应用于$f$和$s$。
2. 两个图都只有一层，因此都没有移动。层次$((), s, a)$和$(a, s, ())$是不同的。
3. 若$q = ()$，则$s \cdot q = s = q \cdot s$，且两边是相同的列表。若$p = ()$，则第一部分得到$(s \cdot q) \circ f \sim f \circ s$，加上右边的$s$得$(q \cdot s) \circ f \sim f \circ s$。因此，一个标量可以绕过没有上方弦的框。
:::

::: solution exr:strd-subsets
1. 在@eq:strd-move中，有$s(f) = s(g) = ()$和$t(f) = t(g) = a$。在$u = a^j$和$v = a^l$中，$(j, j + 1 + l)$被$(j + l, j)$所替代。因此，规则是$(j, j') \leftrightarrow (j' - 1, j)$对应$j' > j$。
2. 如果两个邻居$(x, y)$有$x \ge y$，则规则将它们替换为$(y, x + 1)$，且这些数值是递增的。所有数字的总和增加1。所有数字最多为$n - 1$，因此总和有界，过程最终结束。结束时所有邻居都会增加。
3. 图$a^m \to a^n$到$j_1 < \dots < j_{n - m}$编号的图属于$\{0, \dots, n - 1\}$中具有$n - m$个元素的子集。每个后续的框位于前面框的右侧，因此$j_1, \dots, j_{n - m}$是新丝线在目标中的位置，从0开始计数。每个子集都会出现：我们有$j_i \le n - 1 - (n - m - i) = m + i - 1$，这表示层$i$之上的丝线数量。因此最多有$\binom{n}{n - m} = \binom{n}{m}$类。不同的子集对应不同的类。为此，考虑具有对象$0, 1, 2, \dots$和严格递增映射$\{1, \dots, m\} \to \{1, \dots, n\}$作为态射的范畴，态射并列构成乘积。该范畴是严格的。赋值$X_a = 1$，其中$X_i$为空映射$\emptyset \to \{1\}$，将一个图映射到像集为旧丝线的映射。如果从1开始计数位置，则这相当于子集的补集。
:::

::: solution exr:strd-discrete
1. 没有盒子就没有层次，因此每个图都是某个$1_p$。对象是词语$a^n$，而$\mathcal{D}(\Sigma)$是将$(\mathbb{N}, +)$作为具有仅单位态射的单子范畴。
2. 一个移动保持层数不变，因此它对一个类是定义好的，且数值在复合下相加。如果 $e \circ d \sim 1_p$，那么 $d$ 和 $e$ 的层数之和为 0。因此两者都没有层数，且 $d$ 是单位元。
3. 取字母$a$和$b$，方框$f \colon a \to b$和$g \colon b \to a$，以及规则$g \circ f = 1_a$和$f \circ g = 1_b$。
:::

::: solution exr:strd-mirror
1. 交换结合律的镜像就是将该定律的两边互换。两个单位法则也相互交换位置。
2. 由单位法则和$z$的法则可知$z = z \circ m \circ (i \otimes 1) = m \circ (z \otimes 1) \circ (i \otimes 1) = m \circ (z i \otimes 1)$。镜像形式为：若$m \circ (1 \otimes z) = z \circ m$，则$z = m \circ (1 \otimes z i)$。
3. 对于一个具有$\delta \colon a \to a \, a$和$e \colon a \to ()$的余代数：若$(z \otimes 1) \circ \delta = \delta \circ z$，则$z = (e z \otimes 1) \circ \delta$。
:::

::: solution exr:strd-functor-image
1. 兰兰与本设定$v = r(s(f))$和$w = r(t(f))$，并设置$(FX)_f = \varphi_w^{-1} \circ F(X_f) \circ \varphi_v$。
2. 只需逐个检查括号内的复合步骤。对于形式同构 $c$，方程 $\varphi_w \circ c(FX) = F(c(X)) \circ \varphi_v$是 @thm:mlch-iterated的一部分。对于步骤 $z[X_f]$，我们对括号内的词 $z$进行归纳。对于 $z = \bullet$，它是第1部分中的定义。对于 $z = z' \otimes y$，我们有 $\varphi_z = \varphi \circ (\varphi_{z'} \otimes \varphi_y)$，且由 $z'$的结论以及 $\varphi$的自然性可得结论。情况 $z = y \otimes z'$相同。
3. 若$d_{v, w}(X) = e_{v, w}(X)$，则由第2部分得$\varphi_w \circ d_{v, w}(FX) = \varphi_w \circ e_{v, w}(FX)$，且$\varphi_w$是同构。
:::

::: solution exr:strd-composite
图从$L' \, L$开始。在其右侧，$\eta$的弧段上方是$R \, L$，$\eta'$的弧段在其内部打开。接着，$\varepsilon$将第一个$L$与$R$连接，$\varepsilon'$将第一个$L'$与$R'$连接。用公式表示，各层为
$$ L' L \eta , \quad L' L R \eta' L , \quad L' \varepsilon R' L' L , \quad \varepsilon' L' L . $$
盒子$\eta'$和$\varepsilon$并排放置，$\varepsilon$在左边。我们交换它们：
$$ L' L \eta , \quad L' \varepsilon L , \quad L' \eta' L , \quad \varepsilon' L' L . $$
前两层是 $L' \bigl( (\varepsilon L) \circ (L \eta) \bigr) = 1$。后两层是 $\bigl( (\varepsilon' L') \circ (L' \eta') \bigr) L = 1$。其余的锯齿形方程同样可以这样推导。
:::

::: solution exr:strd-random
`strings` 包位于 `examples/F14/strings` 文件夹中，其程序包含测试，测试中对随机数的起始值进行了固定。对于有上下丝线的 8 个盒子，最小类有 1 个图，中位数为 77，最大值为 888，这远低于 $8! = 40320$。对于包含 $() \to a$ 和 $a \to ()$ 的 6 个盒子，数值分别为 6、211 和 5670，最后一个数值大于 $6! = 720$。因此，当存在空词时，一个盒子的顺序可能属于多个图，如 @ex:strd-cup 所示。你的数值可能会不同，但在第二次运行中应出现较大的类。
:::

::: solution exr:strd-lean
引理`whisker_exchange`是交换移动。其余部分是缠绕尊重复合的规则。

```lean
example {C : Type*} [Category C] [MonoidalCategory C] {A B D A' B' D' : C}
    (f : A ⟶ B) (g : B ⟶ D) (h : A' ⟶ B') (k : B' ⟶ D') :
    (f ▷ A' ≫ B ◁ h) ≫ (g ▷ B' ≫ D ◁ k) = (f ≫ g) ▷ A' ≫ D ◁ (h ≫ k) := by
  with_panel_widgets [Mathlib.Tactic.Widget.StringDiagram]
    simp only [comp_whiskerRight, MonoidalCategory.whiskerLeft_comp, Category.assoc]
    rw [← Category.assoc (B ◁ h), whisker_exchange, Category.assoc]
```
:::

::: solution exr:strd-mates
1. 图片上方有$R'$这条弦。其左侧，$\eta$的弧段下方连接着$R$和$L$两条弦。盒子$\theta$将$L$变为$L'$，且$\varepsilon'$连接了$L'$和$R'$。对于$\theta = 1_L$来说，这是第二次折线。
2. $\hat\theta \circ \hat\theta'$的图层依次为$\eta'$、$\theta'$、$\varepsilon''$、$\eta$、$\theta$、$\varepsilon'$。方框$\eta$和$\theta$位于前三个图层的左侧，所以移动后它们会移到最上方。接着$\varepsilon'$位于$\theta'$和$\varepsilon''$的左侧，所以它会移到两者之上。新的顺序是
$$ \eta R'' , \quad R \theta R'' , \quad R L' \eta' R'' , \quad R \varepsilon' L' R'' , \quad R \theta' R'' , \quad R \varepsilon'' . $$
第三层和第四层是$R \bigl( (\varepsilon' L') \circ (L' \eta') \bigr) R'' = 1$。剩下的部分是$\theta' \circ \theta$的配对。
3. 对于$\sigma \colon R' \Rightarrow R$，令$\check\sigma = (\varepsilon L') \circ (L \sigma L') \circ (L \eta') \colon L \Rightarrow L'$。若插入$\sigma = \hat\theta$，则经过移动，$\varepsilon$会移到$\eta$的转折处，并且剩下一个$L$的折线和一个$L'$的折线。因此$\check\sigma = \theta$；同理，对$\theta = \check\sigma$有$\hat\theta = \sigma$。若$R = R'$有两个左伴随$L$和$L'$，则由第1部分和第2部分，属于$1_R$的变换互为逆变换。
:::

::: solution exr:strd-trees
令$r_1 = 1_a$，并令$r_{j + 1} = m \circ (r_j \otimes 1) \colon a^{j + 1} \to a$。

*第一步：$m \circ (r_i \otimes r_j) = r_{i + j}$。* 对$j = 1$，这是定义。对于从$j$到$j + 1$这一步，
$$ m \circ (r_i \otimes r_{j + 1}) = m \circ (1 \otimes m) \circ (r_i \otimes r_j \otimes 1) = m \circ (m \otimes 1) \circ (r_i \otimes r_j \otimes 1) = m \circ (r_{i + j} \otimes 1) = r_{i + j + 1} . $$

*第二步：每个态射$a^k \to a^n$都具有形式$r_{k_1} \otimes \dots \otimes r_{k_n}$，其中$k_1 + \dots + k_n = k$，且所有$k_i \ge 1$。* 我们对层数作归纳。没有层时，所有$k_i$都为1。如果最后一层是$(a^j, m, a^l)$，那么它上方的图就是这种形式的乘积，共有$n + 1$个因子。方框$m$把相邻的两个因子连接起来，由第一步，它们合并为一个因子。

*第三步：这些态射互不相同。* 考虑范畴，其对象为$0, 1, 2, \dots$，态射为不减的满射$\{1, \dots, k\} \to \{1, \dots, n\}$，复合为并排复合。它是严格单子范畴。令$X_a = 1$，其中$X_m$为映射$\{1, 2\} \to \{1\}$，这个赋值满足结合律。由@prop:strd-presentation，它给出一个函子。这个函子把$r_{k_1} \otimes \dots \otimes r_{k_n}$映为这样的映射：每个值$i$恰好被取$k_i$次。因此数值$k_i$都被确定。

用$k_i \ge 1$写出$k = k_1 + \dots + k_n$的方法数为$\binom{k - 1}{n - 1}$：在$k$个点之间的$k - 1$个空隙中选出$n - 1$个。
:::

::: solution exr:strd-cancel
1. $d \cdot a$的每一层都具有形式$(u, f, v \, a)$，其中最后一个字母属于我们添加的那条弦。我们要证明，经过一次移动后仍保持这种形式。在第一对@eq:strd-move中，第二层是$(u \, t(f) \, v, g, w)$，所以$w = w' a$。第二对的各层右端分别是词$w' a$和$v \, t(g) \, w' a$，因此也具有这种形式。反方向同理。如果从所有层中去掉最后的$a$，这次移动就变成使用的词为$u, v, w'$的移动。因此，从$d \cdot a$到$e \cdot a$的一串移动给出从$d$到$e$的一串移动。
2. 取$\mathsf{Set}$，其中$\times$且$A = \emptyset$。对于两个不同的映射$h, k \colon Y \to Z$，$h \times 1_\emptyset$和$k \times 1_\emptyset$都是空映射。
:::

::: hint exr:strd-normal-form
在第一部分中，一条弦路径从上线出发，穿过每个方框到达下线，因为任何源和目标都不为空。每个其他方框都位于这条路径上，在它的左侧或右侧，而移动不会改变这一点。因此，两个方框至多交换一次。然后证明，对同一个图所做的两次不同移动可以延拓到同一个图。这两对层要么不相交，要么共享一层。第二部分是源文中的主要定理，其中路径缺失。
:::
