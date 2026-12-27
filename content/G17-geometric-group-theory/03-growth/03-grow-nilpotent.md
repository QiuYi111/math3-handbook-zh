---
title: 幂零群
---

在阿贝尔群中，我们可以对一个词的字母进行排序。长度为$n$、由字母$s_1, \dots, s_k$构成的词，经过$s_1^{e_1} \cdots s_k^{e_k}$次$0 \leq e_j \leq n$操作后变为$b(n) \leq (n + 1)^k$。而在海森堡群中，排序需要付出代价。因为$yx = xyz^{-1}$，每次交换$y$和$x$都会使一个字母$z^{-1}$发生变化。但$z$与所有元素可交换，因此代价仅是$z$的幂（即@fig:grow-letters）。

::: figure fig:grow-letters {fig=g17-grow-letters width=0.95}
由$H(\mathbb{Z})$中的$yxyxxy$及其排序后的形式。(a) 字母$x$向左移动。两条线每交叉一次，就是一次交换$yx = xyz^{-1}$，共$5$次。所以$yxyxxy = x^3y^3z^{-5}$。(b) 同样的词，画成$(p, q)$平面上的路径。两条路径之间所围的面积是$5$。
:::

在幂零群中，同样的方法也适用，但轮次更多。交换会产生换位子，再与换位子交换，会产生更长的换位子。下中心列 $G = \gamma_1 \supseteq \gamma_2 \supseteq \dots$，其中$\gamma_{i+1} = [G, \gamma_i]$，说明这一过程何时结束：$G$的类至多为$c$，当且仅当$\gamma_{c+1} = 1$（@def:solv-lower-central，@prop:solv-lower-upper）。

::: theorem thm:grow-nilpotent (幂零群的增长)
每个有限生成的幂零群都有多项式增长。
:::

::: proof
设$G$的类至多为$c$。设$T_1 = S$，并设$T_{i+1}$为所有$[s, t]$和$[s, t]^{-1}$的集合，其中$s \in S$且$t \in T_i$。我们把$T_i$中的元素称为*权为* $i$*的字母*。每个$T_i$都是有限且对称的，$T_i \subseteq \gamma_i$，并且对$i > c$有$T_i = \{ 1 \}$。

*第1步：$\gamma_i$由$T_i \cup T_{i+1} \cup \dots \cup T_c$生成。* 只要对每个$i$，$T_i$的像生成$\gamma_i/\gamma_{i+1}$就够了：这样就有$\gamma_i = \langle T_i \rangle \gamma_{i+1} = \langle T_i, T_{i+1} \rangle \gamma_{i+2}$，依此类推，直到$\gamma_{c+1} = 1$。对$i = 1$这成立。假设它对$i$成立。对$g, g' \in G$和$t, t' \in \gamma_i$，我们有
$$ [gg', t] = g [g', t] g^{-1} \cdot [g, t] , \qquad [g, tt'] = [g, t] \cdot t [g, t'] t^{-1} . $$ {#eq:grow-commutators}
群 $\gamma_{i+1}/\gamma_{i+2}$在 $G/\gamma_{i+2}$ 中是中心的。所以在模 $\gamma_{i+2}$ 下可以省去共轭，且 $[g, t]$对 $g$ 和 $t$ 都是乘积性的。对 $t \in \gamma_{i+1}$ 它在那里是平凡的。所以 $\gamma_{i+1}/\gamma_{i+2}$ 由所有$[s, t]$的像生成，其中$s \in S$且$t \in T_i$。

*第2步：排序。* 设$S = \{ s_1, \dots, s_k \}$，设$g$由长度为$n \geq 1$的$S$中的词给出。先把所有字母$s_1$依次移到最左端。再把所有字母$s_2$移到最左端，使它们排在字母$s_1$之后，依此类推。当字母$s \in S$越过权为$j$的字母$u$时，我们使用
$$ u s = s \, u \, [u^{-1}, s^{-1}] . $$ {#eq:grow-exchange}
最后一个因子是$[s^{-1}, u^{-1}]^{-1}$。它是权为$j + 1$的一个字母，位于$u$的右侧。最后
$$ g = s_1^{e_1} s_2^{e_2} \cdots s_k^{e_k} \, h , \qquad 0 \leq e_j \leq n , $$
其中$h$是权至少为$2$的字母的乘积。没有权为$1$的字母产生或消失，所以字母移到其位置至多需要$n$次移动。

*第3步：计数。* 设$l_j$是词中权为$j$的字母个数。开始时$l_1 = n$，且对$j \geq 2$有$l_j = 0$。一次移动中，每个字母至多被越过一次，所以它使$l_{j+1}$至多增加$l_j$。我们断言$l_j \leq n^j$始终成立。对$j = 1$这是对的。若它对$j$成立，则在这至多$n$次移动中，每次使$l_{j+1}$至多增加$n^j$，所以$l_{j+1} \leq n^{j+1}$。权大于$c$的字母是$1$，我们把它们删去。所以$h$至多有$n^2 + \dots + n^c \leq cn^c$个字母。

*第4步：归纳法。* 我们对$c$归纳，证明：类至多为$c$的有限生成幂零群具有多项式增长。当$c \leq 1$时，有$h = 1$和$b_G(n) \leq (n + 1)^k$。设$c \geq 2$。由第1步，群$\gamma_2$由有限对称集$T = T_2 \cup \dots \cup T_c$生成。它的类至多为$c - 1$：它的下中心列的第$i$项在$\gamma_{i+1}$中，这由对$i$归纳得出，因为$[\gamma_2, \gamma_{i+1}] \subseteq \gamma_{i+2}$。所以对某个$C, d$和所有$m \geq 1$，有$b_{\gamma_2}(m) \leq C m^d$。第2步和第3步给出
$$ b_G(n) \leq (n + 1)^k \, b_{\gamma_2}(cn^c) \leq (2n)^k \, C c^d \, n^{cd} \qquad \text{for } n \geq 1 . $$
:::

**虚幂零群**是指具有有限指数幂零子群的群。如果它是有限生成的，那么这个子群也是有限生成的，并且由@prop:grow-invariant可知两者具有相同的增长类型。因此，每个有限生成的虚幂零群都具有多项式增长。

## 增长次数

证明中给出的界远不是最好的。对$H(\mathbb{Z})$，它给出$(n + 1)^4 (4n^2 + 1)$，因为$\gamma_2 = \langle z \rangle$。精确的次数是已知的。设$G$是类为$c$的幂零群，设$r_i$为有限生成阿贝尔群$\gamma_i/\gamma_{i+1}$的秩，因此该群在相差一个有限部分的意义下是$\mathbb{Z}^{r_i}$（@thm:fab-structure）。那么$G$的增长类型是$n^D$，其中
$$ D = \sum_{i=1}^{c} i \, r_i . $$ {#eq:grow-bass}
我们陈述这个*Bass–Guivarc'h公式*，不作证明[@bass1972; @guivarch1973]。如第3步所述，权为$i$的字母在长度为$n$的词中可出现约$n^i$次，这就解释了因子$i$。我们在海森堡群的情形证明该公式，其中$r_1 = 2$、$r_2 = 1$、$D = 4$。

::: proposition prop:grow-heisenberg (海森堡群的增长)
对于$H(\mathbb{Z})$的生成元$x^{\pm 1}, y^{\pm 1}$和所有$n \geq 1$
$$ \frac{n^4}{40000} \leq b(n) \leq 8n^4 . $$
:::

::: proof
*上界。* 设$(p, q, r) \in B(n)$。它的一个词含有$i$个字母$x^{\pm 1}$和$j$个字母$y^{\pm 1}$，其中$i + j \leq n$。所以$|p| + |q| \leq n$。每个字母$y^{\pm 1}$使角至多改变$i$，所以$|r| \leq ij \leq \frac14 n^2$。共有$2n^2 + 2n + 1 \leq 5n^2$对$(p, q)$，而$r$至多有$\frac12 n^2 + 1 \leq \frac32 n^2$个取值。乘积小于$8n^4$。

*下界。* 设$m \geq 1$。由@prop:wmet-heisenberg-centre，满足$|p|, |q| \leq m$和$0 \leq r \leq m^2$的元素$x^p y^q z^r$的长度至多为$2m + 4m + 4 \leq 10m$。这些元素$(p, q, r + pq)$互不相同，共有$(2m + 1)^2 (m^2 + 1) \geq 4m^4$个。所以$b(10m) \geq 4m^4$。对$n \geq 10$，取$m = \lfloor n/10 \rfloor$。则$n < 10(m + 1) \leq 20m$，且$b(n) \geq 4 (n/20)^4 = n^4/40000$。对$n < 10$，下界小于$1$。
:::

计算机给出的图像更清晰：对$12 \leq n \leq 24$，$b(n)/n^4$在$\frac13$和$\frac12$之间；对$n = 24$，它是$0.4257$。

::: example ex:grow-unipotent (四行)
设$U_4(\mathbb{Z})$是四行整数矩阵群：对角线上为$1$，对角线下方为$0$。紧邻对角线的一行给出$\gamma_1/\gamma_2 \cong \mathbb{Z}^3$。下一行给出$\gamma_2/\gamma_3 \cong \mathbb{Z}^2$，右下角给出$\gamma_3 \cong \mathbb{Z}$。所以$D = 1 \cdot 3 + 2 \cdot 2 + 3 \cdot 1 = 10$，尽管矩阵只有$6$个自由元素。
:::

由@prop:grow-invariant可知，次数是准等距不变量。所以$H(\mathbb{Z})$与$\mathbb{Z}^3$不拟等距，尽管两者都有三个坐标。群$H(\mathbb{Z})$和$\mathbb{Z}^4$具有相同的增长类型，所以增长无法区分它们。

::: check chk:grow-nilpotent
1. 将单词$y^2x^2$在$H(\mathbb{Z})$中排序。需要多少次交换？
2. 由@eq:grow-bass，$H(\mathbb{Z}) \times \mathbb{Z}$的次数是多少？给出基于@prop:grow-heisenberg的证明。
3. @thm:grow-nilpotent的证明在哪里用到了$G$是幂零的，而不只是$S$有限？
:::
