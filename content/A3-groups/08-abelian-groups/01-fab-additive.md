---
title: 加法记法的阿贝尔群
---

本章中每个群都是阿贝尔群，且以加法记。运算为$g + h$，单位元是$0$，$g$的逆元是$-g$。对于整数$n$，元素$ng$在$n > 0$时是$n$个$g$的和；在$n = 0$时是$0$；在$n < 0$时是$(-n)(-g)$。这就是第1章的幂$g^n$在新记号下的形式。通常的运算法则成立：
$$ (m + n) g = mg + ng, \qquad m(ng) = (mn) g, \qquad n(g + h) = ng + nh . $$
最后一条规则利用了群是阿贝尔群的事实。

## 整数线性组合

群$\mathbb{Z}^2$是由整数对$(x, y)$构成的集合，其运算为坐标相加。每个整数对都是$e_1 = (1, 0)$和$e_2 = (0, 1)$的整数线性组合，因为$(x, y) = x e_1 + y e_2$。群$\mathbb{Z}/2 \times \mathbb{Z}/3$也由两个元素$(1, 0)$和$(0, 1)$生成。在这两个群中，每个元素都是若干固定元素的整数系数组合。在阿贝尔群中，由$g_1, \dots, g_n$（@def:cos-generated）生成的子群就是这些组合构成的集合：
$$ \langle g_1, \dots, g_n \rangle = \{ a_1 g_1 + \dots + a_n g_n : a_1, \dots, a_n \in \mathbb{Z} \} . $$
右边的集合包含每个$g_i$，且对加法和取负封闭，因此是一个子群。每个包含这些$g_i$的子群都包含它们的所有组合。所以它是包含这些$g_i$的最小子群。

::: definition def:fab-finitely-generated (有限生成阿贝尔群)
阿贝尔群$G$是**有限生成的**，如果存在$G$中有限多个元素$g_1, \dots, g_n$满足$G = \langle g_1, \dots, g_n \rangle$。这时称元素$g_i$为$G$的*生成元*。
:::

::: example ex:fab-fg (有限生成群)
1. 群$\mathbb{Z}^n$由$n$个向量$e_1, \dots, e_n$生成，其中$e_i$在第$i$位为$1$，其余位置为$0$。
2. 循环群由一个元素生成。所以$\mathbb{Z}$和每个$\mathbb{Z}/n$都是有限生成的。
3. 一个有限阿贝尔群由它的所有元素构成的列表生成。
4. 如果$G$和$H$分别由$g_1, \dots, g_m$和$h_1, \dots, h_n$生成，那么$G \times H$由$m + n$个元素$(g_i, 0)$和$(0, h_j)$生成。
5. 有理数在加法下构成的群$\mathbb{Q}$不是有限生成的（@exr:fab-q-not-fg）。$\mathbb{R}$也不是，因为有限生成群是可数的。
:::

## 每个有限生成群都是某个格的商群

设$G$由$g_1, \dots, g_n$生成。定义
$$ \varphi \colon \mathbb{Z}^n \to G, \qquad \varphi(a_1, \dots, a_n) = a_1 g_1 + \dots + a_n g_n . $$
上述规则表明$\varphi$是一个同态，且是满射，因为$g_i$生成$G$。它的核$K$是由满足$a_1 g_1 + \dots + a_n g_n = 0$的向量$(a_1, \dots, a_n)$组成的集合。我们称这些向量为生成元之间的*关系*。第一个同构定理（@thm:hom-first-isomorphism）给出以下结论。

::: proposition prop:fab-quotient-of-zn ($\mathbb{Z}^n$的商群)
阿贝尔群$G$由$n$个元素生成，当且仅当存在$\mathbb{Z}^n$的子群$K$使得$G \cong \mathbb{Z}^n / K$。
:::

::: proof
如果$G$由$g_1, \dots, g_n$生成，上面的映射$\varphi$给出$\mathbb{Z}^n / K \cong G$。反过来，$\mathbb{Z}^n / K$由$n$个陪集$e_i + K$生成，而同构把生成元映为生成元。
:::

有限生成阿贝尔群的研究，就是对$K$的子群$\mathbb{Z}^n$的研究。例如，$\mathbb{Z}/2 \times \mathbb{Z}/3$以生成元$(1, 0)$和$(0, 1)$给出，满足关系$(2, 0)$和$(0, 3)$及其所有组合，因此为$K = 2\mathbb{Z} \times 3\mathbb{Z}$。

我们把$\mathbb{R}^n$中坐标为整数的点画出来，记为$\mathbb{Z}^n$。由两个不平行向量张成的$\mathbb{Z}^2$的子群是网格$\mathbb{Z}^2$中的一个点阵，我们称它为*子格*。在引言@fig:fab-opening中，子格$L$由$(3, 1)$和$(1, 2)$张成。映射$(x, y) \mapsto x + 2y \bmod 5$是从$\mathbb{Z}^2$到$\mathbb{Z}/5$的同态，它把这两个向量都映到$0$，其核为$L$，如@sec:fab-structure所示。所以$\mathbb{Z}^2 / L \cong \mathbb{Z}/5$。图中的标签是$L$的陪集。

## 挠

在$\mathbb{Z} \times \mathbb{Z}/4$中，元素$(0, 1)$的阶为4，而$(1, 0)$的阶为无穷。有限阶的元素构成群$\{0\} \times \mathbb{Z}/4$，它是$\mathbb{Z}/4$的一个复制。在阿贝尔群中，有限阶的元素总是构成子群。

::: definition def:fab-torsion (挠子群)
阿贝尔群$G$中阶有限的元素叫*挠元素*。$G$的**挠子群**是挠元素构成的集合
$$ T(G) = \{ g \in G : ng = 0 \text{ for some integer } n \geq 1 \} $$
集合。当$T(G) = \{0\}$时，群$G$称为*无挠的*。
:::

集合$T(G)$是一个子群。它包含$0$。如果$mg = 0$和$nh = 0$满足$m, n \geq 1$，则
$$ mn(g - h) = n(mg) - m(nh) = 0 , $$
所以 $g - h \in T(G)$。这一步使用了规则 $n(g + h) = ng + nh$，因此需要 $G$是阿贝尔群。在非阿贝尔群中，两个有限阶元素的乘积可以是无限阶。映射 $s(x) = -x$ 和 $t(x) = 1 - x$ 将 $\mathbb{R}$ 映到自身，阶为 2，但 $t s (x) = 1 + x$ 是一个无限阶的平移。

::: example ex:fab-torsion (挠子群)
1. $T(\mathbb{Z}^n) = \{0\}$，所以$\mathbb{Z}^n$是无挠的。$\mathbb{Q}$和$\mathbb{R}$也一样。
2. 有限群中所有元素都是挠元素：由@prop:grp-order-divides可知，$T(G) = G$。
3. 在实数模1的群$\mathbb{R}/\mathbb{Z}$中，陪集$x + \mathbb{Z}$的阶有限，当且仅当存在$n \geq 1$，使$nx$为整数，也就是说，当且仅当$x$是有理数。所以$T(\mathbb{R}/\mathbb{Z}) = \mathbb{Q}/\mathbb{Z}$，这是一个无限挠群。
4. 在非零复数关于乘法构成的群$\mathbb{C}^\times$中，挠元素就是单位根。
:::

::: proposition prop:fab-torsion-quotient (对挠子群取商，得到无挠群)
对于每一个阿贝尔群$G$，商群$G / T(G)$是无挠的。
:::

::: proof
设$g + T(G)$在$G / T(G)$中的阶为有限数$n$。则$ng \in T(G)$，所以存在$m \geq 1$，使$m(ng) = 0$。因此$(mn) g = 0$，且$g \in T(G)$。于是$g + T(G)$是商群的单位元。
:::

@sec:fab-structure的结构定理表明，有限生成阿贝尔群是其挠子群与一个群$\mathbb{Z}^s$的乘积。挠子群是有限部分，我们可以数它；$\mathbb{Z}^s$是我们可以画的部分。

::: check chk:fab-additive
1. 将$\mathbb{Z}/4 \times \mathbb{Z}/6$表示为$\mathbb{Z}^2$的商，并给出两个生成核的关系。
2. 求$\mathbb{Z}^2 \times \mathbb{Z}/6$的挠子群，以及$\mathbb{R}^\times$（非零实数在乘法下构成的群）的挠子群。
3. 证明$\mathbb{Z} \times \mathbb{Z}/2$中的元素$(1, 1)$的阶为无穷，且$2 (1, 1)$也不是挠元素。
:::
