---
title: 答案与解法
---

## 自我检测

::: answer chk:wo-well-orders
1. 集合$\{1 - \tfrac{1}{n} : n \ge 1\} = \{0, \tfrac{1}{2}, \tfrac{2}{3}, \tfrac{3}{4}, \dots\}$是一个良序：$n \mapsto 1 - \tfrac{1}{n}$是递增的，因此该集合与$\mathbb{N} \setminus \{0\}$同构。集合$\{\tfrac{1}{n} : n \ge 1\} = \{1, \tfrac{1}{2}, \tfrac{1}{3}, \dots\}$不是良序：整个集合没有最小元素。
2. $(0, 5)$的直接后继是$(0, 6)$。没有直接前驱的元素是$(0, 0)$（最小元素）和$(1, 0)$（它下方有整个第一份副本）。
3. 第一轮中，最小元素是$2$：$2 \mathrel{R} 0$和$2 \mathrel{R} 1$，没有元素与2相关。接着$0$是$\{0, 1\}$中的最小元素，然后是$1$。排列顺序为$2, 0, 1$，所以$R$是良序。
:::

::: answer chk:wo-segments
1. 共有四个：$\varnothing$、$\{0\}$、$\{0, 1\}$和$\{0, 1, 2\}$。前三个是$W_0$、$W_1$和$W_2$。最后一个是整个序，它不是真初始段。
2. 不。该映射是同构$\mathbb{N}$到$\{1, 2, 3, \dots\}$，但它不是初始段，因为遗漏了$0$。这与该命题一致，该命题的一般形式只禁止映入一个段的映射$W_a$.
3. $\infty$以下的初始段是$\mathbb{N}$。它与整个序不同构，因为整个序有最大元素，而$\mathbb{N}$没有。
:::

::: answer chk:wo-comparison
1. 情形2。匹配是$n \mapsto (0, n)$和$\infty \mapsto (1, 0)$，且$A$与$B$中$b = (1, 1)$以下的初始段同构。
2. 由第2步：若$a \in D$且$a' < a$，则$A_a$到$B_{f(a)}$的同构限制为$A_{a'}$到$B$的某个初始段上的同构，所以$a' \in D$。
3. 两个列表是$2, 0, 1$和$1, 3, 0, 2$。对应关系是$f(2) = 1$、$f(0) = 3$、$f(1) = 0$。由$3 < 4$，答案是$A \cong B_2$，即$B$的初始段$\{1, 3, 0\}$。
:::

::: answer chk:wo-ordinals
1. $\{0, 1, 3\}$不是序数，因为它缺少$2 \in 3$和$2$。$\{0, 1, 2, 3\} = 4$是序数。$\{0, \{0\}, \{\{0\}\}\}$是传递集，但$0$和$\{\{0\}\}$无法按$\in$比较，所以它不是序数。$\omega \setminus \{0\}$不是传递集，因为$0 \in 1$。
2. $\sup \{1, 4\} = 4$，$\sup \omega = \bigcup \omega = \omega$和$\sup(\omega + 1) = \omega$。
3. 集合$\alpha \cap \beta$是序数的集合，并且是传递集，因为它是传递集的交集。所以由@prop:wo-sup知，它是序数。由@prop:wo-ordinal-trichotomy，有$\alpha \subseteq \beta$或$\beta \subseteq \alpha$，所以$\alpha \cap \beta$是两者中较小的一个。
:::

::: answer chk:wo-order-types
1. 类型是$4$和$\omega + 1$。集合$\{-n : n \in \mathbb{N}\}$不是良序集，因此没有序型。
2. 这个初始段由$\{0\} \times \mathbb{N}$接着$(1, 0)$、$(1, 1)$和$(1, 2)$组成。它的序型是$\omega + 3$。
3. $F(a)$的值是序数，它们并不属于预先给定的集合：不存在一个包含所有序数的集合，可以从其中取出这些序数。替换公理将$F$在集合$D$上的取值收集成一个集合。
:::

::: answer chk:wo-burali-forti
1. $\omega + 3$是$\omega + 2$的后继。$\omega \cdot 2$是极限序数。$0$两者都不是。
2. $\sup S = \bigcup S = \omega \cdot 2$位于每个$\omega + n$之上，且不在$S$中。任何$\ge \omega \cdot 2$的序数都行。
3. 在由集合$\Omega$形成$\mathrm{On} = \{x \in \Omega : x \text{ is an ordinal}\}$的那一步。
:::

::: answer chk:wo-countable
1. $f(3) = 0$. 对于 $a_1 = 0$，只有 $U = \{0\}$ 非空，因此 $f(0) = -1$。对于 $a_2 = 1$、$L = \{-1\}$ 和 $U = \{0\}$，因此 $f(1) = -\tfrac{1}{2}$。对于 $a_3 = 4$，$L = \{0, -1, -\tfrac{1}{2}\}$ 和 $U$ 为空，因此 $f(4) = 1$。对于 $a_4 = 2$，$L = \{-1, -\tfrac{1}{2}\}$ 和 $U = \{0, 1\}$，因此 $f(2) = -\tfrac{1}{4}$。
2. 点$(2, 1)$是$I_2 = [\tfrac{3}{4}, \tfrac{7}{8})$中第1个副本的第1个点，位于$\tfrac{3}{4} + (1 - 2^{-1}) \cdot \tfrac{1}{8} = \tfrac{13}{16}$。
3. 是的：$\omega + 5$是可数的，因此它属于$\omega_1$。是的：$\omega_1 + 1 = \omega_1 \cup \{\omega_1\}$。
:::

## 习题

::: solution exr:wo-which-orders
1. 是，$\mathbb{N}$的一个子集；它的类型是$\omega$。
2. 是的：$-1 < -\tfrac{1}{2} < -\tfrac{1}{3} < \dots$，$\omega$的副本。
3. 是的，属于类型$\omega \cdot 2$。一个非空子集要么有最小的偶数元素，要么如果没有偶数元素，则有最小的奇数元素。
4. 是的。每一对下方仅有有限多对，因此每个非空子集都有最小元素：取一个元素，观察它下方的有限多个元素。它的类型是 $\omega$。
5. 是的，这是以新方式列出的$\mathbb{N}$，属于类型$\omega$：每个元素前面只有有限多个。
6. 不对。集合$\{\mathrm{b}, \mathrm{ab}, \mathrm{aab}, \dots\}$没有最小元素，因为$\mathrm{a}^{k+1}\mathrm{b}$在$\mathrm{a}^k\mathrm{b}$之前。
:::

::: solution exr:wo-finite-types
1. 类型为$3$，$4$（顺序为$\varnothing, \{1\}, \{2\}, \{1, 2\}$）和$0$。
2. 对$n \ge 1$作映射$n \mapsto n - 1$，并令$0 \mapsto \omega$。这是到$\omega \cup \{\omega\}$的双射，而且是递增的：它保持正数的顺序，并把最大元素$0$映到最大元素$\omega$。
3. 第2部分的序有最大元素，而通常的序没有。
:::

::: solution exr:wo-successor-limit
1. $4$的后继。
2. 极限。
3. $\omega$的后继。
4. 极限。
5. $\omega \cdot 2$的后继。
6. 极限。
7. $\sup \{2, 4, 6\} = 6$，它是$5$的后继。$\sup \{2n : n \in \omega\} = \omega$，它是极限序数。
:::

::: solution exr:wo-segments-small
1. 初始段有$\varnothing$、各$n = \{0, \dots, n - 1\}$、$\omega$和$\omega + 1$。除$\omega + 1$外都是真初始段。由@prop:wo-segments-are-wa，每个真初始段都是某点以下的初始段：$n = (\omega + 1)_n$和$\omega = (\omega + 1)_\omega$。
2. 若$(i, m) < (0, n)$，则$i = 0$，所以该集合向下封闭。它是$(1, 0)$以下的初始段。
3. 如果$y$在并集中且$x < y$，那么$y$在某一段中，因此$x$也在其中。如果$y$在交集中且$x < y$，那么$x$在每一段中。
:::

::: solution exr:wo-increasing
若$f(x) < x$，则$f(f(x)) < f(x)$（因为$f$递增），且由归纳法，对每个$n$都有$f^{n+1}(x) < f^n(x)$。所以$x > f(x) > f(f(x)) > \dots$是无限递减序列，这是@prop:wo-basic-facts第4部分所禁止的。在$[0, 1]$中的有理数上，映射$f(x) = x / 2$递增，且$f(\tfrac{1}{2}) = \tfrac{1}{4} < \tfrac{1}{2}$。
:::

::: solution exr:wo-iso-unique
设$a$是满足$f(a) \ne g(a)$的最小元素，并设$f(a) < g(a)$。假设$f(a) = g(c)$。若$c < a$，则$g(c) = f(c)$，于是有$f(c) = f(a)$和$c = a$，这为假。若$c = a$，则$f(a) = g(a)$，这为假。若$c > a$，则$g(c) > g(a) > f(a)$，这为假。所以$f(a)$不在$g$的像中，但$g$是从$B$出发的满射。所以$f = g$。
:::

::: solution exr:wo-lex-not-iso
1. 在$\omega \times 2$中，序是$(0, 0) < (0, 1) < (1, 0) < (1, 1) < \dots$，且$(n, i) \mapsto 2n + i$是到$\omega$的同构。
2. 在$2 \times \omega$中，元素$(1, 0)$的下方有无穷多个元素。在$\omega$中，每个元素的下方都只有有限多个元素，而且同构映射把$x$下方的集合映到它的像下方的集合上。因此，这两种序不同构。$2 \times \omega$的类型是$\omega \cdot 2$。
3. 第一个是一行类型$\omega$；第二个是两行这样的行，一行接一行，就是@fig:wo-opening中的第三行。
:::

::: solution exr:wo-transitive-ordinals
1. $\{0, 1, 2, \omega\}$不是传递的，原因见$3 \in \omega$。集合$\omega \cup \{\omega, \omega + 1\}$是传递的，因为$\omega + 1 = \omega \cup \{\omega\}$是它的子集，所以它是一个序数，即$\omega + 2$。第三个集合不是传递的：有$3 \in 4$，但缺少$3$。
2. 两者都是序数集合。如果$y \in x \in \alpha \cap \beta$，则$y \in \alpha$且$y \in \beta$。如果$y \in x \in \alpha \cup \beta$，则$y$在$\alpha$或在$\beta$中。因此，两个集合都是传递的，并且根据@prop:wo-sup，两者都是序数。
3. 集合$\{0, 1, \{1\}\}$是传递的，而$0$和$\{1\}$之间不能通过$\in$比较。
:::

::: solution exr:wo-descending
假设$S \subseteq L$非空且没有最小元。那么对每个$x \in S$，都有某个$y \in S$满足$y < x$：由可比性，如果某个元素的下方没有$S$中的元素，这个元素就会是最小元。按原理所述取$g$，并取$x_0 \in S$，再按$n$递归定义$x_{n+1} = g(x_n)$。于是有$x_0 > x_1 > x_2 > \dots$，与已知矛盾。所以$L$是良序。
:::

::: solution exr:wo-compute-type
1. $x = 0, \dots, 4$对应的值$3x \bmod 5$依次为$0, 3, 1, 4, 2$。列表是$0, 2, 4, 1, 3$，这些元素下方的段的类型为$0, 1, 2, 3, 4$。
2. 现在$4 \mathrel{R} 0$，且$0 \mathrel{R} 4$。第一轮中没有最小元：$0$不成立，因为$4 \mathrel{R} 0$；其余每个元素也都不成立，因为它们与$0$无关系，但$4$除外，它与$2$也无关系。
3. 列表是 $0, 2, 4, 1, 3$ 和 $2, 0, 1$。对应关系是 $0 \mapsto 2$、$2 \mapsto 0$、$4 \mapsto 1$，且第二序先耗尽。因此情形为 $+1$：第二序与第一序中位于 $1$ 下方的段 $\{0, 2, 4\}$ 同构。
:::

::: solution exr:wo-comparison
1. 由@exr:wo-transitive-ordinals，集合$\gamma = \alpha \cap \beta$是序数。假设$\gamma \ne \alpha$，并设$\delta$为$\alpha \setminus \gamma$的最小元。若$\varepsilon \in \delta$，则$\varepsilon \in \alpha$，并且由$\delta$的取法可知$\varepsilon \in \gamma$。若$\varepsilon \in \gamma$，则$\varepsilon$和$\delta$都是$\alpha$的元素，因此二者可以比较；若$\varepsilon = \delta$或$\delta \in \varepsilon$，就会使$\delta$属于$\gamma$，因为$\gamma$是传递的。所以$\varepsilon \in \delta$。因此$\gamma = \delta \in \alpha$。同理，$\gamma \ne \beta$推出$\gamma \in \beta$。若两者都成立，则$\gamma \in \alpha \cap \beta = \gamma$，这是错的。所以$\gamma = \alpha$，即$\alpha \subseteq \beta$，或$\gamma = \beta$。再结合@prop:wo-ordinal-trichotomy证明的第二部分，便得三歧性。
2. @prop:wo-ordinal-elements只用到定义。@prop:wo-sup和@thm:wo-ordinal-type用到序数的可比性，即@prop:wo-ordinal-trichotomy，以及@sec:wo-segments中的事实。
3. 由@thm:wo-ordinal-type，设$A \cong \alpha$，$B \cong \beta$。若$\alpha = \beta$，则$A \cong B$。若$\alpha \in \beta$，则$\alpha = \beta_\alpha$，并且$\beta$到$B$的同构把它映到一个段$B_b$上，所以$A \cong B_b$。情形$\beta \in \alpha$同理。
:::

::: solution exr:wo-embed-in-q
建立有限子集之间的递增双射$f_0 \subseteq f_1 \subseteq \dots$（$A$与$B$之间），并令$f_0 = \varnothing$。在第$2k + 1$步，令$a$为$A$的列表中第一个不在$f_{2k}$的定义域中的元素。定义域中小于$a$的元素映到有限集$L \subseteq B$，大于$a$的元素映到有限集$U$，且$L$在$U$之下。因为$B$稠密且没有端点，所以存在$b \in B$在$L$之上、在$U$之下；在$B$的列表中取第一个这样的$b$，并加入$(a, b)$。第$2k + 2$步以同样方式从$B$到$A$进行。所有$f_n$的并是递增的，由奇数步定义在整个$A$上，由偶数步映射到$B$上。$\mathbb{Q}$和$\mathbb{Q} \cap (0, 1)$都是可数的、稠密的且没有端点，所以它们同构。
:::

::: solution exr:wo-bounded
1. 序数$\sup S + 1$不在$S$中，所以集合$(\sup S + 2) \setminus S$非空。它的最小元$\mu$不在$S$中。序数$\gamma < \mu$属于$\sup S + 2$，所以也属于$S$。因此$\mu$是不在$S$中的最小序数。
2. 这个集合是传递的：如果$\beta \in \alpha \in S$，那么$\beta < \alpha$，所以$\beta \in S$。它是一个序数，依据@prop:wo-sup。
3. 设$\gamma$是$\alpha + 1$后接一个$\mathbb{N}$的类型的序。该序没有最大元，所以由@prop:wo-three-kinds，$\gamma$是极限。序$\alpha + 1$是真初始段，所以由@thm:wo-comparison得$\alpha + 1 < \gamma$。如果极限构成一个集合$L$，那么$\sup L$上方的极限会在$L$中，并且在$\sup L$上方。
4. 如果后继构成一个集合，那么对每个$\alpha$，它都会包含$\alpha + 1 > \alpha$，所以它没有上界，与@prop:wo-bounded矛盾。
:::

::: solution exr:wo-real-countable
固定$\mathbb{Q}$的一个列表$r_0, r_1, \dots$，并令$q_x$为该列表中在$x$与$x'$之间的第一个有理数。若$x < y$在$W$中，则$x' \le y$，所以$q_x < x' \le y < q_y$。因此$x \mapsto q_x$在$W$去掉最大元（如果有的话）的部分上是单射，并且$W$是可数的。序数$\omega_1$不可数，所以它不能是$\mathbb{R}$的某个子集的类型。
:::

::: solution exr:wo-order-preserving-type
若$\operatorname{type}(A) > \operatorname{type}(B)$，则由@thm:wo-comparison可知，存在某个$a \in A$的同构$h : B \to A_a$。则$h \circ f : A \to A$在$A_a$中单调递增，与@prop:wo-no-segment-iso矛盾。对于$\alpha$的子集$X$，包含映射是单调递增的，因此$\operatorname{type}(X) \le \alpha$成立。
:::

::: solution exr:wo-burali-forti-paper
提纲。布拉利-福尔蒂研究的是他所说的“完全有序类”。他认为这就是康托尔的良序集，实际上二者并不相同@moore1981。他论证道，这些类的序型并非都可以比较，因此@prop:wo-ordinal-trichotomy的类比不成立。他的目的是得到关于序型的一个定理，而不是一个悖论。后来的读者把他的论证用于康托尔的良序，在那里可比性成立，这个论证就导出了朴素集合论中的矛盾。摩尔和加西亚迪戈追溯了这一含义的变化。在ZFC中，这个论证证明了@thm:wo-burali-forti：序数不构成一个集合。
:::

::: solution exr:wo-von-neumann-paper
提纲。冯·诺伊曼的序数是这样的良序集：其中每个元素都是排在它前面的所有元素的集合@vonneumann1923。这是@prop:wo-ordinal-elements的第一部分，由此每个序数就是比它小的序数的集合。每个良序集都与某个序数同构，这个定理是@thm:wo-ordinal-type。证明它必须把各段$W_a$的序数收集成一个集合，而事先并没有给定一个包含所有这些序数的集合。所以分离公理不够用，需要某种替换公理，正如@sec:wo-order-types所解释的。
:::
