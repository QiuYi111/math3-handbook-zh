---
title: 保持下来的性质
---

我们如何证明两个群不是准等距的？我们需要一个准等距无法破坏的性质。

::: definition def:qiso-invariant (准等距不变量)
一个有限生成群的性质$P$是**准等距不变量**，如果每个与具有$P$的群准等距的群也具有$P$。
:::

有限性是这样的性质：一个群是有限的，当且仅当它的度量有界。由@prop:qiso-first可知，不变量也能在群与它的有限指数子群之间传递。因此，“阿贝尔”和“自由”不是不变量。第一个有趣的不变量与回路有关。为了证明它，我们将一个回路从一个群带到另一个群，在那里填充它，再把填充带回来。关系$\preceq$在相差一个常数的意义下比较德恩函数（@def:wmet-dehn-function）。

::: theorem thm:qiso-finitely-presented (有限表示与德恩函数)
设$G$和$H$是准等距的有限生成群。若$H$是有限表示的，则$G$也是。对$G$和$H$的任意两个有限表示，它们的德恩函数满足$\delta_G \preceq \delta_H$和$\delta_H \preceq \delta_G$。
:::

::: proof
设$S$是$G$的有限生成集，设$\langle T \mid Q \rangle$是$H$的有限表示。设$f \colon G \to H$是准等距映射，其准逆为$h$。存在整数$K \geq 1$，使得$f$和$h$将凯莱图中的邻点映射到距离至多为$K$的点，且对所有$x \in G$有$d(h(f(x)), x) \leq K$。对于$\mathrm{Cay}(G, S)$中从$x$到$y$的每条边，选取从$f(x)$到$f(y)$的一条最短路径，并从$y$到$x$的边取它的反向。于是$f$将长度为$n$的路径映射为长度至多为$Kn$的路径，我们把这个路径映射记作$f_*$。同样，$h$给出一个从$\mathrm{Cay}(H, T)$中的路径到$\mathrm{Cay}(G, S)$中的路径的映射$h_*$。来回一步对应一条来回的路径。

设$\rho \geq 1$至少等于$Q$中每个词的长度，且设$M = \max(K\rho, K^2 + 2K + 1)$。设$R$为$S$中所有长度不超过$M$且在$G$中为$1$的词的有限集合。我们断言：在$S$中长度为$n$且具有$w = 1$在$G$中的词$w$，在以$S$为生成元的自由群中，是至多$\delta_H(Kn) + n$个$R$及其逆元素的共轭积。

*填充。* 设$x_0 = 1, x_1, \dots, x_n = 1$是闭路径$w$的顶点。它在$f_*$下的像是从$f(1)$出发的闭路径，读出一个长度至多为$Kn$的词$v$。因为在$H$中$v = 1$，所以存在$N \leq \delta_H(Kn)$以及词$p_i$和$q_i \in Q \cup Q^{-1}$，使得在由$T$生成的自由群中$v = \prod_{i=1}^N p_i q_i p_i^{-1}$。将$h_*$作用于从$f(1)$出发、读出等式右边的路径。每一段$q_i$变成一条长度至多为$K\rho$的闭路径，因此它读出$R$中的一个元素。一段$p_i^{-1}$沿$p_i$的路径反向走回去。两边只差来回的步骤，所以$h_*$对两者给出由$S$生成的自由群中的同一元素。因此，闭路径在$h_* f_*$下读出的词$w'$是$N$个$R$中元素的共轭之积。

*比较。* 设$c_j$是从$x_j$到$h(f(x_j))$的最短路径的词，且$c_n = c_0$。它的长度至多为$K$。设$s_j$是$w$中从$x_{j-1}$到$x_j$的生成元，设$e_j$是这条边在$h_*f_*$下的像的词。它的长度至多为$K^2$。那么$r_j = s_j c_j e_j^{-1} c_{j-1}^{-1}$读出一条长度至多为$1 + K + K^2 + K$的闭路径，所以$r_j \in R$。我们得到
$$ w = s_1 \cdots s_n = \prod_{j=1}^n r_j \, c_{j-1} e_j c_j^{-1} . $$ {#eq:qiso-ladder}
将所有 $r_j$ 移到左边。它们变成共轭项，剩下的就是 $c_0 e_1 \cdots e_n c_n^{-1} = c_0 w' c_0^{-1}$。这证明了该命题。

所以$\langle S \mid R \rangle$是$G$的一个有限表示，且$\delta_G(n) \leq \delta_H(Kn) + n$，$\delta_G \preceq \delta_H$。现在$G$也是有限表示的，因此可以交换这两个群。对于其他有限表示，使用@prop:wmet-dehn-invariant。
:::

::: example ex:qiso-free-plane (自由群与平面)
自由群$F_2 = \langle a, b \mid \varnothing \rangle$的德恩函数为$0$。由@prop:wmet-area-square可知，群$\mathbb{Z}^2$满足$\delta(4n) \geq n^2$，而这不是$\preceq 0$。因此$\mathbb{Z}^2$与$F_2$不准等距，同理也不与$\mathbb{Z}$准等距。
:::

表格列出了本书的不变量，每个都附有两个能被它区分开的群。

| 不变量 | 两个群 | 证明 |
| --- | --- | --- |
| 是有限表示的 | $F_2$ 和路灯群 | 本节；例子见第 6 章 |
| 德恩函数的增长 | $F_2$ 和 $\mathbb{Z}^2$ | 本节 |
| $\mathbb{Z}^n$ 的维数$n$ | $\mathbb{Z}^2$ 和 $\mathbb{Z}^3$ | @sec:qiso-cones |
| 球的增长 | $\mathbb{Z}^3$ 和$H(\mathbb{Z})$ | 第 3 章 |
| 是双曲的 | $\pi_1(M_2)$ 和$\mathbb{Z}^2$ | 第 4 章 |
| 端点的个数 | $F_2$ 和$\pi_1(M_2)$ | 第 5 章 |
| 是可均的 | $F_2$ 和$BS(1, 2)$ | 第 7 章 |

## 准等距，但不可公度

可公度的群是准等距的。其逆命题不成立。对于有限群$F$，令$F \wr \mathbb{Z}$为所有对$(\varphi, p)$的集合，其中$p \in \mathbb{Z}$，且$\varphi \colon \mathbb{Z} \to F$只对有限多个$m$满足$\varphi(m) \neq 1$。乘积为
$$ (\varphi, p)(\psi, q) = (\varphi \cdot \psi_p, \; p + q) \qquad \text{with } \psi_p(m) = \psi(m - p) . $$ {#eq:qiso-wreath}
这是圈积。当$F = \mathbb{Z}/2$时，它是路灯群（@def:wmet-lamplighter）。步骤$t = (1, 1)$以及满足对所有$m \neq 0$都有$\varphi(m) = 1$的元素$(\varphi, 0)$生成这个群。

::: proposition prop:qiso-wreath (两个群具有同一个凯莱图)
群$\mathbb{Z}/60 \wr \mathbb{Z}$和$A_5 \wr \mathbb{Z}$是准等距的，但不可公度。
:::

::: proof
在$F \wr \mathbb{Z}$中，右乘$t^{\pm 1}$把$p$变为$p \pm 1$。右乘其他生成元把值$\varphi(p)$分别变为$F$中的其他元素。这不依赖$F$的乘法。群$\mathbb{Z}/60$和$A_5$都有$60$个元素。若双射$\beta$满足$\beta(1) = 1$，则由它得到双射$(\varphi, p) \mapsto (\beta \circ \varphi, p)$，它在两个方向上保持邻接关系。所以它是字度量的等距。

$\mathbb{Z}/60 \wr \mathbb{Z}$有由所有$(\varphi, 0)$组成的阿贝尔正规子群，商群为$\mathbb{Z}$，所以它是可解的，它的子群也是可解的。我们证明$G = A_5 \wr \mathbb{Z}$中每个有限指数子群$K$都包含$A_5$的一个副本，而它不可解。把$K$缩小后，可假设$K$是正规的。令$A_m \cong A_5$为所有满足$\varphi = 1$在$m$之外的$(\varphi, 0)$组成的子群。由于$A_5$是单群（@thm:alt-a5-simple），$A_m \cap K$是$1$或$A_m$。假设对每个$m$，它都是$1$。那么$G \to G/K$在每个$A_m$上都是单射。有限群$G/K$只有有限多个子群，所以对某个$m \neq l$，$A_m$和$A_l$有相同的像。$A_m$和$A_l$中的元素可交换，所以这个像是阿贝尔的，矛盾。
:::

“具有有限指数的可解子群”不是不变量@dyubina2000。

::: check chk:qiso-invariants
1. “有阶为$2$的元素”是准等距不变量吗？
2. 在@thm:qiso-finitely-presented的证明中，取$G = H$和$f = h = \operatorname{id}$，使用同一个生成集。你会得到怎样的$K$、$M$和$R$？
3. 该证明所用的$A_5 \wr \mathbb{Z}$的凯莱图中，一个顶点有多少个邻居？
:::
