---
title: 覆盖与上升
---

设 $A \subseteq B$。每一个素数 $\mathfrak{q}$ 在 $B$ 中收缩为素数 $\mathfrak{q} \cap A$ 在 $A$ 中，即素数 $\mathfrak{q}$ 在映射 $\operatorname{Spec} B \to \operatorname{Spec} A$ 作用下的像 @prop:prsp-functorial。本节探讨哪些素数 $A$ 被命中，以及两个环中素数链之间的关系。

::: definition def:intx-lying-over (覆盖、上推、下推和不可比性)
设$A \subseteq B$。当$\mathfrak{q} \cap A = \mathfrak{p}$时，称$B$的素理想$\mathfrak{q}$位于$A$的素理想$\mathfrak{p}$之上。该扩张具有

1. **覆盖（lying over）**：当$A$的每个素理想都有$B$中的一个素理想位于其上方时；
2. **上升（going up）**：当$A$的素理想$\mathfrak{p} \subseteq \mathfrak{p}'$和位于$\mathfrak{p}$之上的$\mathfrak{q}$分别有位于$\mathfrak{p}'$之上的$\mathfrak{q}' \supseteq \mathfrak{q}$时；
3. **下降（going down）**：当$A$的素理想$\mathfrak{p}' \subseteq \mathfrak{p}$和位于$\mathfrak{p}$之上的$\mathfrak{q}$分别有位于$\mathfrak{p}'$之上的$\mathfrak{q}' \subseteq \mathfrak{q}$时；
4. **不可比较性**：当$B$的两个位于$A$的同一素理想上方的素理想$\mathfrak{q} \subseteq \mathfrak{q}'$相等时。
:::

::: lean def:intx-lying-over
:::

$\mathfrak{p}$上的素理想构成@def:lclz-fibre的纤维。覆盖（lying over）说的是每个纤维都非空，不可比较性说的是没有纤维包含两个彼此包含的素理想（@fig:intx-lying-over）。扩张$k[x] \subseteq k[x, 1/x]$没有位于$(x)$之上的素理想，因为$x$是在上方联系的单位。所以覆盖不成立，该扩张不是整扩张。

::: figure fig:intx-lying-over {fig=a7-intx-lying-over width=0.9}
$\mathbb{Z} \subseteq \mathbb{Z}[\sqrt{-5}]$的覆盖与不可比较性。$\mathbb{Z}[\sqrt{-5}]$的谱位于$\mathbb{Z}$的谱上方，每一列是$x^2 + 5$模$p$下某一个素理想的纤维。没有一列是空的，同一列中没有两个点互相包含。空心小点是泛点$(0)$，大的空心点是惰性素理想$(11)$。
:::

## 整环的整扩张

::: proposition prop:intx-field (整扩张中的域)
设$A \subseteq B$是整数扩张。

1. 若$A$和$B$是整环，则$A$是域当且仅当$B$是域。
2. 设$\mathfrak{q}$是$B$的素理想，且$\mathfrak{p} = \mathfrak{q} \cap A$。则$\mathfrak{q}$是极大理想当且仅当$\mathfrak{p}$是极大理想。
:::

::: proof
1. 设$A$是域，$b \in B$非零。取$b$的次数最低的整依赖方程@eq:intx-integral-equation，次数为$n$。若$a_n = 0$，则$b$乘以一个次数为$n - 1$的方程得零，由于$B$是整环，这给出一个次数更低的方程。所以$a_n \neq 0$，并且
$$ b \cdot (b^{n-1} + a_1 b^{n-2} + \dots + a_{n-1}) = -a_n $$
这表表明$b$的逆是$-a_n^{-1}(b^{n-1} + \dots + a_{n-1}) \in B$。现在设$B$是域，$a \in A$非零。则$a^{-1} \in B$在$A$上是整的，满足$a^{-n} + a_1 a^{-n+1} + \dots + a_n = 0$。乘以$a^{n-1}$得$a^{-1} = -(a_1 + a_2 a + \dots + a_n a^{n-1}) \in A$。
2. 映射$A/\mathfrak{p} \to B/\mathfrak{q}$是单射，其核为$(\mathfrak{q} \cap A)/\mathfrak{p} = 0$。把整依赖方程对$\mathfrak{q}$取模，可得$B/\mathfrak{q}$在$A/\mathfrak{p}$上是整的。两者都是整环，所以第1部分适用：$B/\mathfrak{q}$是域当且仅当$A/\mathfrak{p}$是域。
:::

::: lean prop:intx-field
:::

## 覆盖

::: theorem thm:intx-lying-over (覆盖)
设$A \subseteq B$是整扩张。对$A$的每个素理想$\mathfrak{p}$，存在$B$的一个素理想$\mathfrak{q}$，使得$\mathfrak{q} \cap A = \mathfrak{p}$。
:::

::: proof
设$S = A \setminus \mathfrak{p}$，并令$B_{\mathfrak{p}} = S^{-1}B$。由@prop:intx-normal-local证明的前半部分可知，$A_{\mathfrak{p}} \subseteq B_{\mathfrak{p}}$是整扩张。环$B_{\mathfrak{p}}$非零，因为它包含$A_{\mathfrak{p}}$，所以它有一个极大理想$\mathfrak{n}$。由@prop:intx-field的第2部分可知，$\mathfrak{n} \cap A_{\mathfrak{p}}$是$A_{\mathfrak{p}}$的极大理想。这个局部环只有唯一的极大理想$\mathfrak{p}A_{\mathfrak{p}}$（@prop:lclz-local），所以$\mathfrak{n} \cap A_{\mathfrak{p}} = \mathfrak{p}A_{\mathfrak{p}}$。设$\mathfrak{q}$为$\mathfrak{n}$在$B$中的原像，它是$B$的素理想。两个映射$A \to B \to B_{\mathfrak{p}}$和$A \to A_{\mathfrak{p}} \to B_{\mathfrak{p}}$一致。所以$\mathfrak{q} \cap A$是$\mathfrak{p}A_{\mathfrak{p}}$在$A$中的原像，由@thm:lclz-prime-correspondence可知，它就是$\mathfrak{p}$。
:::

::: lean thm:intx-lying-over
:::

包含关系$A \subseteq B$很重要。映射$\mathbb{Z} \to \mathbb{Z}/2$是满射，因此是整的，但$\mathbb{Z}/2$没有素理想位于$(3)$上方。对于整映射$\varphi : A \to B$，该定理适用于$\varphi(A) \cong A/\ker\varphi$。所以$\operatorname{Spec} B \to \operatorname{Spec} A$的像是闭集$V(\ker\varphi)$。

::: proposition prop:intx-incomparability (不可比性)
设$A \subseteq B$是整扩张，设$\mathfrak{q} \subseteq \mathfrak{q}'$是$B$的素理想，且$\mathfrak{q} \cap A = \mathfrak{q}' \cap A$成立。则$\mathfrak{q} = \mathfrak{q}'$。
:::

::: proof
令$\mathfrak{p} = \mathfrak{q} \cap A$。如同@prop:intx-field的第2部分，$A/\mathfrak{p} \subseteq B/\mathfrak{q}$是整环的整扩张。由于一个代表元属于$\bar{\mathfrak{q}}'$的$a \in A$必定属于$\mathfrak{q}' \cap A = \mathfrak{p}$，所以$B/\mathfrak{q}$的素理想$\bar{\mathfrak{q}}' = \mathfrak{q}'/\mathfrak{q}$与$A/\mathfrak{p}$的交为零。假设$\bar{\mathfrak{q}}'$有非零元$b$，取$b$关于$A/\mathfrak{p}$的次数最低的方程@eq:intx-integral-equation。如同@prop:intx-field的证明，$a_n \neq 0$。但$a_n = -b(b^{n-1} + \dots + a_{n-1})$属于$\bar{\mathfrak{q}}' \cap (A/\mathfrak{p}) = 0$，矛盾。所以$\bar{\mathfrak{q}}' = 0$且$\mathfrak{q}' = \mathfrak{q}$。
:::

::: lean prop:intx-incomparability
:::

## 上升

::: theorem thm:intx-going-up (上升)
设$A \subseteq B$是整扩张。设$\mathfrak{p} \subseteq \mathfrak{p}'$是$A$的素理想，$\mathfrak{q}$是位于$\mathfrak{p}$上方的$B$的素理想。则存在位于$\mathfrak{p}'$上方的$B$的素理想$\mathfrak{q}' \supseteq \mathfrak{q}$。
:::

::: proof
如同@prop:intx-field的第2部分，$A/\mathfrak{p} \subseteq B/\mathfrak{q}$是整扩张。由@thm:intx-lying-over可知，它有一个素理想$\bar{\mathfrak{q}}'$位于素理想$\mathfrak{p}'/\mathfrak{p}$上方。它在$B$中的原像$\mathfrak{q}'$是一个包含$\mathfrak{q}$的素理想。$a \in A$属于$\mathfrak{q}'$当且仅当它的类属于$\bar{\mathfrak{q}}' \cap (A/\mathfrak{p}) = \mathfrak{p}'/\mathfrak{p}$，即当且仅当$a \in \mathfrak{p}'$。
:::

::: lean thm:intx-going-up
:::

重复使用该定理，可以逐步提升整个链（@fig:intx-going-up）。在$\mathbb{Z}[x] \subseteq \mathbb{Z}[i][x]$中（由于$i$是$T^2 + 1$的根，它是整扩张），链$(0) \subset (x) \subset (x, 5)$提升为$(0) \subset (x) \subset (x, 2 + i)$。事实上，$\mathbb{Z}[i][x]/(x, 2 + i) \cong \mathbb{Z}[i]/(2 + i) \cong \mathbb{F}_5$，所以$(x, 2 + i)$收缩为$\mathbb{Z}[x] \to \mathbb{F}_5$的核$(x, 5)$。素理想$(x, 2 - i)$是顶端那一步的另一个提升。

::: figure fig:intx-going-up {fig=a7-intx-going-up width=0.8}
$\mathbb{Z}[x] \subseteq \mathbb{Z}[i][x]$中的上升。左侧是$\mathbb{Z}[x]$的链$(0) \subset (x) \subset (x, 5)$，右侧是提升后的链。每一步都从已经选定的素理想开始向上提升。顶端一步有两种选择：$(x, 2 + i)$和$(x, 2 - i)$。
:::

::: corollary cor:intx-dimension (整扩张保持维数)
设$A \subseteq B$是整扩张，且$A \neq 0$。则$\dim B = \dim A$。
:::

::: proof
设$\mathfrak{q}_0 \subsetneq \dots \subsetneq \mathfrak{q}_n$是由$B$的素理想构成的链，意义同@def:prsp-chain。素理想$\mathfrak{q}_i \cap A$构成$A$的链，由@prop:intx-incomparability可知，相邻两个素理想的收缩绝不相同。所以$\dim A \ge n$。反之，设$\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_n$是$A$的链。由@thm:intx-lying-over得位于$\mathfrak{p}_0$上方的$\mathfrak{q}_0$，再由@thm:intx-going-up得$\mathfrak{q}_0 \subseteq \mathfrak{q}_1 \subseteq \dots \subseteq \mathfrak{q}_n$，使得$\mathfrak{q}_i$位于$\mathfrak{p}_i$上方。这些素理想互不相同，因为它们的收缩互不相同。所以$\dim B \ge n$。对@def:prsp-krull-dimension取上确界，得$\dim B = \dim A$。
:::

::: lean cor:intx-dimension
:::

例如，$\dim \mathbb{Z}[\omega] = \dim \mathbb{Z} = 1$，和$\dim k[x, y]/(y^2 - x^3) = \dim k[x] = 1$，因为尖点环是$k[x]$上的有限代数，其基为$1, y$。

::: check chk:intx-going-up
1. 找出$\mathbb{Z}[\sqrt{-5}]$中位于$(2)$上方的所有素理想，并检验它们的不可比较性。
2. 对于特征不等于$2$的$k$，在$k[x]$中找出$k[x, y]/(y^2 - x)$中位于$(x - 1)$上方的两个素理想。
3. 为什么@cor:intx-dimension对$\mathbb{Z} \subseteq \mathbb{Q}$不成立？
:::
