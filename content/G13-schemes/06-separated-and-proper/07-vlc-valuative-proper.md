---
title: 恰当性的判据
---

## 恰好一个提升

分离意味着可移动的点至多有一个极限。恰当则进一步要求它有极限。与@sec:vlc-valuative-separated中一样，检验遍历所有赋值环。

::: theorem thm:vlc-proper (恰当性的赋值判别法)
设$f : X \to S$是有限型准分离态射。则$f$是恰当的，当且仅当$f$的每个赋值图都有唯一提升。
:::

::: proof
恰好一个提升是恰当的。由@thm:vlc-separated可知$f$被分离了。由@lem:vlc-lifts知，$f$的每一个基变换都有对每个图的提升，且是准紧的。因此，只需证明以下命题：一个准紧的态射$f : X \to S$，若对每个图都有提升，则是闭映射。我们使用@cor:vlc-closed-map。

设$x \in X$，并设$s'$是$s = f(x)$的一个特化。设$K = \kappa(x)$，并设由$f$给出的同态为$\sigma : \kappa(s) \to K$。由@prop:vlc-valuation可知，存在$K$的一个赋值环$R$和一个态射$b : \operatorname{Spec} R \to S$。它把闭点映到$s'$，而$b \circ j$是二元组$(s, \sigma)$的态射。这正是$f \circ i_x$，带有典范态射$i_x : \operatorname{Spec} K \to X$。因此$(i_x, b)$是赋值图。设$c$为一个提升，并设$x'$是闭点在$c$下的像。则$x'$是$x$的特化，因为$c$连续并把泛点映到$x$。此外$f(x') = s'$。

*恰当推出唯一提升。* 恰当态射是分离的，所以由@thm:vlc-separated可知提升至多有一个。设$(a, b)$是一个图，并设$X_R = X \times_S \operatorname{Spec} R$。二元组$(a, j)$给出一个在$\operatorname{Spec} R$上的态射$a' : \operatorname{Spec} K \to X_R$。设$\xi$为其像点。同态$K \to \kappa(\xi) \to K$的复合是$\mathrm{id}_K$。所以$\kappa(\xi) = K$。

设$Z = \overline{\{\xi\}} \subseteq X_R$并赋予其约化结构。它是一个整方案，其函数域为$K$。由于$f$是普遍闭的，$Z$在$\operatorname{Spec} R$中的像是闭的。它包含泛点，因此也包含闭点。设$z \in Z$是一个位于闭点之上的点，且$O = \mathcal{O}_{Z,z}$。则
$$ R \subseteq O \subseteq K , \qquad \mathfrak{m}_R \subseteq \mathfrak{m}_O . $$ {#eq:vlc-domination}
我们断言$O = R$。设$e \in O$满足$e \notin R$。由于$R$是赋值环，有$e^{-1} \in \mathfrak{m}_R \subseteq \mathfrak{m}_O$。于是$1 = e \cdot e^{-1} \in \mathfrak{m}_O$，矛盾。所以点$z$的典范态射是一个在$\operatorname{Spec} R$上的态射$\operatorname{Spec} R = \operatorname{Spec} O \to Z \to X_R$。在泛点处它是$a'$。因此，它是$a'$的图与$\operatorname{Spec} R$的恒等态射的提升。由@lem:vlc-lifts可知，它与$X_R \to X$的复合是$(a, b)$的提升。
:::

::: lean thm:vlc-proper
:::

这是**恰当性的赋值判别法**。证明说明了每个假设的作用。

- “恰当推出唯一提升”只用到$f$是分离且普遍闭的。
- “每个图都存在提升”在仅有准紧的条件下等价于“普遍闭”。我们需要这一条件用于@cor:vlc-closed-map。无穷多个$\operatorname{Spec} k$的不交并，对$k$上的每个图都恰好有一个提升。它不是准紧的，我们在@chk:vlc-valuative-proper中会看到它不是普遍闭的。
- “至多一个提升”在准分离的条件下推出“分离”，见@thm:vlc-separated。
- 有限型不是由提升推出的。它是恰当态射定义的一部分。

在证明的后半部分，赋值环在$K$的局部环中按@eq:vlc-domination的意义是支配关系下的极大者。闭集的局部环$O$不可能更大，所以它就是$R$。对于节点处的局部环，这一论证不成立，我们将在下一节看到一个例子。

::: example ex:vlc-projective-space (射影空间是恰当的)
设$S$为一个方案。则$\mathbb{P}^n_S \to S$是恰当的。它由@prop:vlc-examples知是分离的，且是有限型的。由于$\mathbb{P}^n_S$是$\mathbb{P}^n_{\mathbb{Z}}$的基变换，我们可以假设$S = \operatorname{Spec}\mathbb{Z}$。此时图中对$b$没有条件，我们需要把$\mathbb{P}^n_{\mathbb{Z}}(K)$的一个点$[a_0 : \dots : a_n]$延拓到取值于$R$的一个点。

设$v$为$R$的赋值。选取$i$，使$v(a_i)$最小。则$a_i \ne 0$，且所有$a_j/a_i$都属于$R$。向量$(a_0/a_i, \dots, a_n/a_i)$的分量$1$，所以它在$R^{n+1}$中是单模的。由@thm:schm-local-points知，它是$\mathbb{P}^n_{\mathbb{Z}}(R)$中的一个点，并且延拓了给定的点。

同一定理表明该点是唯一的。设$\alpha, \beta \in R^{n+1}$为单模矩阵，且满足$\beta = \lambda\alpha$和$\lambda \in K^\times$。某个$\alpha_i$是单位元，因此$\lambda = \beta_i\alpha_i^{-1} \in R$。由对称性可知$\lambda^{-1} \in R$。所以$\lambda$是$R$的单位元，且$[\alpha] = [\beta]$在$R$上成立。
:::

这就是我们在@sec:schm-projective-points中为$R = \mathbb{Z}_{(p)}$看到的$\mathbb{P}^n$的性质。它是一条关于分数的规则：先清分母，再提出公因子。现在它有了名字。由@prop:vlc-finite-proper和@prop:vlc-proper-rules知，$\mathbb{P}^n_S$的闭子方案在$S$上也是恰当的。第七章会回到这个例子，并用消去法给出第二种证明。

## 哪些赋值环是必需的

::: example ex:vlc-line-criterion (两种失效情形)
1. *仿射直线。* 设 $R = k[t]_{(t)}$。点 $t^{-1} \in \mathbb{A}^1_k(K)$ 不在 $R$ 中。因此不存在提升，且 $\mathbb{A}^1_k$ 不是恰当的。
2. *具有两个原点的直线。* 设 $X$ 为此概形，其组成部分为 $U_1$ 和 $U_2$。每个 $X \to \mathbb{A}^1_k$ 的图示都有一个提升，因为 $a$ 落在一个 $U_i$ 上，且 $U_i \to \mathbb{A}^1_k$ 是同构。点 $t$ 的图示有两个提升。因此这里存在性成立，但不唯一。
:::

如同上一节所述，在良好的基上，离散赋值环已经足够。设 $S$ 为局部诺特的，且 $f$ 为有限型的。若每个带有离散赋值环的赋值图示都恰好有一个提升，则 $f$ 是恰当的。此处我们不证明这一点[@stacksproject2026, Tag 0CM5]。证明还需要一步。我们检验了 $f$ 的所有基变换，且 $S$ 上的概形未必是诺特的。但对于准紧致的 $f$，只需检验到 $\mathbb{A}^m_S$ 的所有 $m \ge 0$ 的基变换即可[@stacksproject2026, Tag 05JX]。在假设 $\mathbb{A}^m_S$ 和 $\mathbb{A}^m_X$ 下，@thm:dede-existence 的更精确形式适用。在 @exr:vlc-dvr-not-enough 中，基不是诺特的。在那里，所有带有离散赋值环的赋值图示都恰好有一个提升，但该态射并非恰当的。

::: check chk:vlc-valuative-proper
1. 设 $R$ 为一个赋值环，其分式域为 $K \ne R$。给出一个没有提升的 $\operatorname{Spec} K \to \operatorname{Spec} R$ 的图示。
2. 设 $X$ 是 $\operatorname{Spec} k$ 的不相交并，每个 $n \in \mathbb{N}$ 对应一个副本。在无限域 $k$ 上，找出 $X \times_k \mathbb{A}^1_k$ 的一个闭子集，使其在 $\mathbb{A}^1_k$ 中的像不是闭集。
3. 求点 $[1/3 : 2 : 5/9]$ 在 $\mathbb{P}^2$ 上的极限，基为 $R = \mathbb{Z}_{(3)}$。
4. 证明“恰当性恰好给出一个提升”时，在何处用到了 $R$ 是赋值环，而不仅仅是局部整环？
:::
