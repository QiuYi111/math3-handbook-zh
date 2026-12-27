---
title: 练习
---

::: exercise exr:dfn-small-definable {level=1}
1. 证明每个$\{0, 1, 2, 3\}$的子集在$(\{0, 1, 2, 3\}, <)$中都是可定义的。
2. 设图$C_4$的顶点为$0, 1, 2, 3$，对$i$与$i + 1$的差别模$4$为 1 的两点连一条边。证明在$C_4$中可定义的子集只有$\emptyset$和$\{0, 1, 2, 3\}$。提示：@thm:dfn-automorphism。
3. 哪些$C_4$的顶点子集可以以顶点$0$为参数来定义？
:::

::: exercise exr:dfn-which-complete {level=1}
哪些理论是完备的？为每个答案给出理由。

1. $\operatorname{Th}(\mathbb{Z}, <)$.
2. 线性序理论。
3. $\operatorname{Cn}(\{ \forall x \, \forall y \, (x = y) \})$在空语言中。
4. $\operatorname{Cn}(\emptyset)$在空语言中。
5. $\mathrm{ACF}_3$.
6. 特征为$0$的域的理论。
:::

::: exercise exr:dfn-two-rounds {level=1}
在$(\mathbb{Z}, <)$和$(\mathbb{Q}, <)$上玩埃伦费斯特-弗拉伊赛游戏。

1. 提供一种策略，使得复制者在$2$轮游戏中获胜。
2. 给出先手玩家在$3$轮游戏中获胜的策略。
3. 找出一个量词阶数为$3$的句子，使其在一个结构中为真、在另一个结构中为假，并与先手玩家（Spoiler）的走法比较。
:::

::: exercise exr:dfn-real-order {level=2}
证明集合$\{0\}$和$\{1\}$以及关系$\{ (a, b) : a \leq b \}$在$(\mathbb{R}, +, \cdot)$中是可定义的。提示：一个实数是$\geq 0$当且仅当它是平方数。推得$(\mathbb{R}, +, \cdot)$的每一个自同构都保持顺序。
:::

::: exercise exr:dfn-evens-z {level=2}
证明在$(\mathbb{Z}, <)$中，偶数集合无法用参数定义；而在$(\mathbb{Z}, +)$中，偶数集合可以无参数地定义。在$(\mathbb{Z}, <)$中，$\mathbb{Z}$的哪些子集可以无参数地定义？
:::

::: exercise exr:dfn-infinite-sets {level=2}
设$\mathcal{L}$为空语言，因此结构是一个非空集合，且公式仅使用$=$。设$T = \operatorname{Cn}(\{ \lambda_n : n \geq 1 \})$，其中$\lambda_n$表示至少有$n$个元素。证明$T$在每种无限大小下是范畴的，且$T$是完备的。描述$\operatorname{Th}(\mathbb{N})$在此语言中的内容。
:::

::: exercise exr:dfn-z-plus-z {level=2}
设$\mathbb{Z} + \mathbb{Z}$是$\{0, 1\} \times \mathbb{Z}$上的序，使得$(i, a) < (j, b)$在$i < j$时，或$i = j$且$a < b$。它是由两个$(\mathbb{Z}, <)$依次连接而成。证明：在$n$轮游戏中，复制者在$(\mathbb{Z}, <)$和$\mathbb{Z} + \mathbb{Z}$上对每个$n$获胜。提示：借鉴@prop:dfn-linear-orders-rank的距离策略，并将不同副本中的两点视为相距很远。推得$(\mathbb{Z}, <) \equiv \mathbb{Z} + \mathbb{Z}$。
:::

::: exercise exr:dfn-finite-structure {level=2}
设$\mathcal{L}$为一个有限语言，$\mathfrak{A}$为一个有限结构。找出一个句子$\sigma$，使得结构$\mathfrak{B}$满足$\sigma$当且仅当$\mathfrak{B} \cong \mathfrak{A}$。推得$\operatorname{Th}(\mathfrak{A})$的每个模型都与$\mathfrak{A}$同构，从而两个元素等价的有限结构同构。
:::

::: exercise exr:dfn-z-not-categorical {level=2}
证明$\operatorname{Th}(\mathbb{Z}, <)$不是可数范畴的。提示：使用@exr:dfn-z-plus-z。为什么这不与$\operatorname{Th}(\mathbb{Z}, <)$是完备的事实相矛盾？
:::

::: exercise exr:dfn-compute {level=2 compute=true}
利用`Winner`、`Rank`和`Table`中的 examples/F2/efgame，计算对每个$1 \leq m, k \leq 9$，在$L_m$和$L_k$上复制者（Duplicator）赢得$n$轮游戏的最大$n \leq 4$。打印表格，并找出当$m \neq k$时$(m, k)$处结果的公式。将其与@prop:dfn-linear-orders-rank和@exr:dfn-linear-orders-sharp比较。然后计算在具有$4$个顶点的路径与循环$C_4$上进行$2$轮游戏的胜者，把二者看作图。
:::

::: exercise exr:dfn-embed-q {level=3}
设$(A, <)$为可数线性序。证明存在一个单射映射$h \colon A \to \mathbb{Q}$满足$a < a'$当且仅当$h(a) < h(a')$。提示：仅使用@thm:dfn-cantor证明的第四步。
:::

::: exercise exr:dfn-dlo-completions {level=3}
设$T_0$为具有至少两个元素且无端点条件的稠密线性序理论。

1. 证明$T_0$的一个可数模型与$\mathbb{Q} \cap (0, 1)$、$\mathbb{Q} \cap [0, 1)$、$\mathbb{Q} \cap (0, 1]$、$\mathbb{Q} \cap [0, 1]$中的某一个同构。
2. 推得$T_0$恰好有四个完备扩张，并给出一个句子把每个扩张区分出来。
:::

::: exercise exr:dfn-linear-orders-sharp {level=3}
设$L_m$是$\{1, \dots, m\}$上的序，如@prop:dfn-linear-orders-rank所示。证明：若$m < 2^n - 1$且$m \neq k$，则先手玩家在$n$轮游戏中，在$L_m$和$L_k$上获胜。提示：如@prop:dfn-linear-orders-rank的证明中那样，添加点$0$和$m + 1$。对$n$归纳证明：若两个区间$[u, v]$和$[u', v']$的端点已配对，长度$g = v - u$和$g' = v' - u'$满足$g \neq g'$且$\min(g, g') < 2^n$，则先手玩家在它们内部赢得$n$轮游戏。归纳这一步，让先手玩家在较长的区间内走子。
:::

::: exercise exr:dfn-infinite-sets-qe {level=3}
设$T$为@exr:dfn-infinite-sets的理论。证明$T$具有量词消去。提示：如同@lem:dfn-qe-one所示，只需从由公式$y = x_i$和$\neg y = x_i$构成的合取式中去掉$\exists y$即可。推得：无限集合中带有参数的可定义子集是有限集及其补集。
:::

::: exercise exr:dfn-ax-frobenius {level=3}
设$p$为一个质数。

1. 找出一个在$\mathrm{ACF}_2$中为真、在$\mathbb{C}$中为假的句子。因此在@lem:dfn-lefschetz中，不能把“无穷多个素数”换成“一个素数”。
2. 证明$x \mapsto x^p$是$K_p$到自身的单射映射。提示：在特征为$p$的情况下，$(a - b)^p = a^p - b^p$成立。由@lem:dfn-ax-closure可知，$K_p$中的每个元素都有一个$p$次方根。
3. 设$\mathbb{F}_p(t)$是由$t$生成、系数在$\mathbb{F}_p$中的有理函数域。证明$x \mapsto x^p$在$\mathbb{F}_p(t)$上是单射，且$t$不在其像中。
:::

::: exercise exr:dfn-vaught {level=4 source=vaught1954}
阅读测试@vaught1954的陈述，并将其假设与@thm:dfn-vaught进行比较。使用该测试证明如下内容：设$\mathcal{L} = \{<, P\}$中$P$为一个一元关系符号，且$T$表示$<$是一个稠密线性序且无端点。设$T$也表示：在任意两个元素之间，存在一个属于$P$的元素和一个不属于$P$的元素。证明$T$是可数范畴的，通过一种保持$P$的来回构造法，并证明$T$是完备的。
:::

::: exercise exr:dfn-ehrenfeucht {level=4 source=ehrenfeucht1961}
[@ehrenfeucht1961] 通过博弈证明了初等等价性。使用 @thm:dfn-ef 以这种方式证明两个结果。

1. 任何两个没有端点的稠密线性序都是元素等价的，无需使用@thm:dfn-cantor。
2. 设$\mathbb{N} + \mathbb{Z}$是由一个$(\mathbb{N}, <)$的副本接着一个$(\mathbb{Z}, <)$的副本组成的序。证明$(\mathbb{N}, <) \equiv \mathbb{N} + \mathbb{Z}$。这是非标准算术模型在其第一个无穷块上的序型，第10章会再讲到它。
:::

::: exercise exr:dfn-langford {level=4 source=langford1926}
@langford1926对无端点的稠密序消去量词。把该方法推广到有端点的序。设$T$是带最小元和最大元的稠密线性序理论，语言为$\{<, b, e\}$，其中常量$b$和$e$分别表示两个端点。仿照@alg:dfn-dlo-qe的方法，以$b$和$e$作为额外的界，证明$T$具有量词消去。证明在没有这些常量的情况下，公式$\forall y \, (x = y \vee x < y)$在$T$中不等价于任何不含量词的公式。
:::
