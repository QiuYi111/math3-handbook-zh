---
title: 练习
---

::: exercise exr:cho-finite-families {level=1}
设 $\mathcal{F} = \{\{1, 2\}, \{3\}, \{2, 5, 7\}\}$。

1. 为$\mathcal{F}$写出一个选择函数，作为一组有序对。
2. $\mathcal{F}$有多少个选择函数？
3. 一个由$n$个互不相交的集合组成的家族，其大小为$k_1, \dots, k_n \ge 1$。它有多少个选择函数？有多少个横截集？
:::

::: exercise exr:cho-maximal-small {level=1}
找出每个偏序集的极大元，并说明它有没有最大元。

1. $\{1, 2, \dots, 10\}$，按整除关系排序。
2. $\{1, 2, 3\}$的真子集，按包含关系排序。
3. $\mathbb{Z}$，按通常的顺序。
:::

::: exercise exr:cho-chains-bounds {level=1}
1. 在$\mathcal{P}(\omega)$中按包含关系排序，找出链$\{0, 1, \dots, n\}$（$n \in \omega$）的上界。哪个上界最小？
2. 在区间$(0, 1)$上，以通常顺序而言，链$(0, \tfrac{1}{2})$有上界吗？链$(0, 1)$有上界吗？
3. 解释$(0, 1)$为什么没有极大元，并指出佐恩引理的哪个假设不成立。
:::

::: exercise exr:cho-forms-proof {level=2}
直接在ZF中证明：@prop:cho-forms的第2部分蕴含第1部分，第3部分蕴含第2部分。对后一个，使用从$(i, a)$中满足$a \in A_i$的有序对集合到$I$的投影。
:::

::: exercise exr:cho-independent-graph {level=2}
1. 用佐恩引理证明每个图都有极大独立集，不要用图基引理。
2. 设$G$是具有$\omega$个顶点的图，对于每个$n$，在$n$与$n + 1$之间有一条边。证明偶数构成一个极大独立集。找出包含$1$和$4$的一个极大独立集。
:::

::: exercise exr:cho-finite-extension {level=2}
由集合的大小进行归纳，且不使用选择公理，证明每个有限集合上的偏序都有一个线性扩展。然后证明：一个有限偏序若恰好有一个线性扩展，则它是一个全序。
:::

::: exercise exr:cho-count-extensions {level=2 compute=true}
使用包`examples/F3/zorn`，或手动计算。

1. 计算具有无可比对的序关系的$n$个点的线性扩展数目，对于$n = 1, \dots, 5$。给出公式。
2. 计算$\{0, 1\} \times \{0, 1\}$的线性扩展数目，其中序关系$(a, b) \le (c, d)$在$a \le c$和$b \le d$时成立。
3. 计算集合$\{1, 2, 3\}$的子集按包含关系的线性扩展数量。
4. 计算$12$的因数的线性扩展数量，并与@fig:cho-szpilrajn比较。
:::

::: exercise exr:cho-szpilrajn-step {level=3}
设$M$是$A$上的偏序关系，且$a, b \in A$在$M$中不可比。证明$M' = M \cup \{(x, y) : x \mathrel{M} a \text{ and } b \mathrel{M} y\}$是偏序关系。这完成了@thm:cho-szpilrajn的证明。
:::

::: exercise exr:cho-zorn-from-hausdorff {level=3}
在ZF公理系统中，证明豪斯多夫极大原理（@prop:cho-hausdorff）蕴含佐恩引理。
:::

::: exercise exr:cho-comparability-choice {level=3}
在ZF中证明“每个集合都能单射到某个序数”这一命题蕴含选择公理。然后说明@prop:cho-comparability如何将可比性归结为该命题，以及其证明中使用了替换公理。
:::

::: exercise exr:cho-tukey-choice {level=3}
在ZF公理系统中证明Tukey引理蕴含选择公理。证明非空集合族$\mathcal{F}$的部分选择函数（视为有序对的集合）构成一个有限特征族。
:::

::: exercise exr:cho-dc-cc {level=3}
在ZF公理系统中证明依赖选择蕴含可数选择。设$(A_n)_{n \in \omega}$为非空集合。对由满足$a_i \in A_i$的有限序列$(a_0, \dots, a_{n-1})$组成的集合应用$\mathsf{DC}$，并考虑关系“$t$由$s$增加一个项而扩展”。
:::

::: exercise exr:cho-total-order {level=3}
1. 由@thm:cho-szpilrajn可知，每个集合都有一个全序。
2. 证明每一个带有全序$\le$且对每个非空子集都选取最小元素的集合$A$，在$\le$下是良序的。
3. 说明为什么第1部分没有给出良序定理。
:::

::: exercise exr:cho-zermelo-proofs {level=4 source=zermelo1908b}
阅读范·赫伊诺特翻译的策梅洛1904年的证明@zermelo1904及其1908年的第二版证明@zermelo1908b。每个证明如何使用选择函数？每个证明如何说明该列表覆盖整个集合？将这两个证明与使用序数和哈托格斯定理的证明@thm:cho-well-ordering进行比较。
:::

::: exercise exr:cho-zorn-paper {level=4 source=zorn1935}
阅读佐恩1935年的论文[@zorn1935]。用本章的语言表述他的极大原理。他用它证明了代数中的哪些定理？在每一个证明中，哪一步验证了每一条链都有上界？
:::

::: exercise exr:cho-kuratowski-paper {level=4 source=kuratowski1922}
阅读库拉托夫斯基1922年的论文[@kuratowski1922]中关于集合族的最大原理部分。将其与佐恩引理和图凯引理进行比较。该论文对集合族提出了什么假设？它是如何证明这一原理的？
:::

::: exercise exr:cho-szpilrajn-paper {level=4 source=szpilrajn1930}
阅读斯皮尔拉恩1930年的论文@szpilrajn1930。他使用何种选择原理来扩展一个偏序关系？他从一个偏序关系得到更大偏序关系的步骤，与@thm:cho-szpilrajn中的序$M'$相比如何？
:::
