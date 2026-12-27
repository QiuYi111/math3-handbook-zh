---
title: 当两个群相同时
---

模 4 的整数在加法下，与模 5 的单位在乘法下，看起来不同。前者使用$+$，后者使用$\times$，两者的元素是不同的数。然而，它们的运算表具有相同的模式。本节将精确说明什么是“相同的模式”，并给出检验两个群是否不同的方法。

## 给表重新命名

将$\mathbb{Z}/4$列为$0, 1, 2, 3$，将$U(5)$列为$1, 2, 4, 3$。它们是模 5 的幂$2^0, 2^1, 2^2, 2^3$。现在把$\mathbb{Z}/4$中的每个$k$重新命名为$2^k \bmod 5$。和$1 + 2 = 3$变为积$2 \cdot 4 = 8 = 3$，和$3 + 3 = 2$变为$3 \cdot 3 = 9 = 4$。@fig:grp-same-tables检查全部 16 个条目：重命名后，第一个表就是第二个表。

::: figure fig:grp-same-tables {fig=a3-grp-same-tables width=0.75}
$\mathbb{Z}/4$加法下的运算表和$U(5)$乘法下的运算表，其中$U(5)$的元素按$1, 2, 4, 3$列出。每个单元格的颜色由它包含的元素在列表中的位置决定。两个表相同位置的单元格颜色相同。
:::

重命名之所以成立，是因为$2^{a+b} = 2^a 2^b$，以及$2^4 = 16 = 1$模 5，使得指数按模 4 计算。下一个定义的核心正是这种重命名。

::: definition def:grp-isomorphism (群的同构)
设$G$和$H$为群。从$G$到$H$的**同构**是一个双射$\varphi \colon G \to H$，且满足
$$ \varphi(ab) = \varphi(a)\,\varphi(b) \quad \text{for all } a, b \in G . $$ {#eq:grp-hom-rule}
如果从$G$到$H$存在同构，那么这两个群同构，记作$G \cong H$。
:::

左边的积$ab$在$G$中取，右边的积在$H$中取。如果群用$+$表示，那么等式在这一边也写作$+$：对上面的$\varphi(k) = 2^k$，它写作$\varphi(a + b) = \varphi(a)\varphi(b)$。用运算表来说，$\varphi$把$a$所在的行与$b$所在的列交叉处的条目，映到$\varphi(a)$所在的行与$\varphi(b)$所在的列交叉处的条目。因此，同构就是通过重命名元素，把一个凯莱表变成另一个凯莱表。

再看两个例子。映射$\mathbb{Z}/2 \to \{1, -1\}$，其中$0 \mapsto 1$和$1 \mapsto -1$，是到乘法群$\{1, -1\}$的同构：$1 + 1 = 0$变为$(-1)(-1) = 1$。指数函数$x \mapsto e^x$是从$\mathbb{R}$到正实数的双射，且满足$e^{a+b} = e^a e^b$。因此，加法下的实数群与乘法下的正实数群同构，对数就是这一同构的逆。三百年来，对数表正是借助这一同构，把乘积变成和。

## 同构保持什么

::: proposition prop:grp-isomorphism-basics (恒等元、逆元与幂)
设$\varphi \colon G \to H$是同构映射。那么对$G$中的任意$g$和所有整数$n$，都有$\varphi(e_G) = e_H$、$\varphi(g^{-1}) = \varphi(g)^{-1}$和$\varphi(g^n) = \varphi(g)^n$。逆映射$\varphi^{-1} \colon H \to G$也是同构映射。
:::

::: proof
由$e_G e_G = e_G$得$\varphi(e_G)\varphi(e_G) = \varphi(e_G)$，由消去律（@prop:grp-cancellation）得$\varphi(e_G) = e_H$。接着，$\varphi(g)\varphi(g^{-1}) = \varphi(g g^{-1}) = e_H$，所以$\varphi(g^{-1})$是$\varphi(g)$的逆。对$n \geq 0$，幂法则由@eq:grp-hom-rule通过归纳法得出；对$n < 0$，把它应用于$g^{-1}$即可。

逆映射$\varphi^{-1}$是双射（@thm:bijective-iff-inverse）。取$H$中的$x$和$y$，并令$a = \varphi^{-1}(x)$、$b = \varphi^{-1}(y)$。那么$\varphi(ab) = xy$，所以$\varphi^{-1}(xy) = ab = \varphi^{-1}(x)\varphi^{-1}(y)$。
:::

同构的表现就像相等。每个群都通过恒等映射与自身同构。如果$G \cong H$，那么由命题得$H \cong G$。如果$\varphi \colon G \to H$和$\psi \colon H \to K$是同构，那么$\psi \circ \varphi$是双射，且有$\psi(\varphi(ab)) = \psi(\varphi(a))\,\psi(\varphi(b))$（@cor:fun-comp-bijective）。因此$\cong$在任何群集合上具有等价关系的三个性质。

::: proposition prop:grp-isomorphism-invariants (同构的不变量)
设$G \cong H$。那么：

1. $|G| = |H|$;
2. $G$是阿贝尔群当且仅当$H$是阿贝尔群；
3. 对每个整数$n \geq 1$，$G$和$H$中阶为$n$的元素个数相同。
:::

::: proof
同构$\varphi$是双射，这给出第一个结论。如果$G$是阿贝尔群，取$H$中的$x = \varphi(a)$和$y = \varphi(b)$。那么$xy = \varphi(ab) = \varphi(ba) = yx$。对$\varphi^{-1}$用同样的论证，就得到逆命题。对第三个结论，$g^k = e_G$当且仅当$\varphi(g)^k = \varphi(g^k) = e_H$，因为$\varphi$一一对应，并且把$e_G$映到$e_H$。因此$g$和$\varphi(g)$的阶相同，于是$\varphi$把$G$中阶为$n$的元素映到$H$中阶为$n$的元素上。
:::

这些不变量可以回答“这些群是否不同？”群$\mathbb{Z}/6$和$S_3$都有六个元素，但$\mathbb{Z}/6$是阿贝尔群，而$S_3$不是，所以它们不同构。群$\mathbb{Z}/4$和$U(8)$都是阶为 4 的阿贝尔群。但$1$在$\mathbb{Z}/4$中的阶是 4，而$U(8)$中除$1$外的每个元素的阶都是 2。所以$U(8) \not\cong \mathbb{Z}/4$，克莱因四元群是另一个阶为 4 的群。

::: pitfall pit:grp-invariants-not-enough
这三个不变量对某些不同构的群也可能表现一致。最小的例子阶为 16。因此，这些不变量能证明两个群不同，却不能证明两个群相同。要证明两个群同构，你需要一个同构映射。
:::

## 寻找同构

要证明$G \cong H$，写出一个双射并验证@eq:grp-hom-rule。对于由生成元给出的群，验证很简短。下一个例子以三角形为例说明这一点。

::: example ex:grp-d3-s3 (三角形群是$S_3$)
把三角形的每个对称变换映到它对位置 1、2、3 造成的置换。旋转$r$变为$(1\ 2\ 3)$，关于经过位置 1 的轴的反射$s$变为$(2\ 3)$。一个对称变换由它对三个不共线的顶点的作用决定（@lem:grp-three-points）。所以不同的对称变换给出不同的置换，该映射是单射。两个群都有六个元素，所以它是双射。乘法法则成立，因为把动作复合，就相当于把它们对各位置的作用复合。因此$D_3 \cong S_3$。对$n \geq 4$，同一个映射是单射但不是满射，因为$2n < n!$。
:::

同样地，@sec:grp-permutations在$GL_n$内给出了$S_n$的一个副本：映射$\sigma \mapsto M_\sigma$满足$M_\sigma M_\tau = M_{\sigma\tau}$，并且是从$S_n$到置换矩阵群的同构。

阶为 4 的群，在同构意义下有多少个？@exr:grp-cayley-1854表明有两个：$\mathbb{Z}/4$和克莱因四元群；阶为 6 的群也有两个：$\mathbb{Z}/6$和$S_3$。阿瑟·凯利于 1854 年得到了这两个计数结果。第 12 章把列表扩展到阶不超过 15 的所有群。

::: check chk:grp-isomorphic
1. 写出从$\mathbb{Z}/2$到非等边等腰三角形的两个对称变换$e$和$s$构成的群的同构映射。
2. $\mathbb{Z}/6$和$U(7)$同构吗？求$3$在$U(7)$中的阶。
3. $\mathbb{Z}/8$与$D_4$同构吗？$D_4$与$U(15)$同构吗？
:::
