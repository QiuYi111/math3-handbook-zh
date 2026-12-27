---
title: 表示
---

这些单反射生成$W$。我们需要知道它们之间哪些关系，才能推出其他所有关系？

## 两个单反射

对$i \neq j$，设$m_{ij}$为$s_is_j$在$W$中的阶，并设$m_{ii} = 1$。$s_js_i = (s_is_j)^{-1}$的阶相同，所以$m_{ij} = m_{ji}$。我们由整数$\langle\alpha_i, \alpha_j\rangle$求出它。

设$\theta$为$\alpha_i$与$\alpha_j$之间的夹角。两个反射都保持每个与$\alpha_i$和$\alpha_j$正交的向量不变。在$\alpha_i$和$\alpha_j$张成的平面内，它们是两条直线上的反射，且这两条直线的夹角也是$\theta$。因此$s_is_j$是这个平面上沿两个方向之一的$2\theta$旋转。由@lem:rsys-obtuse，这个角不是锐角。由@prop:rsys-pairs，$\langle\alpha_i, \alpha_j\rangle\langle\alpha_j, \alpha_i\rangle = 4\cos^2\theta$是$0$、$1$、$2$或$3$。这就给出下表。

| $\langle\alpha_i, \alpha_j\rangle\langle\alpha_j, \alpha_i\rangle$ | $\theta$ | $2\theta$ | $m_{ij}$ |
| --- | --- | --- | --- |
| $0$ | $90^\circ$ | $180^\circ$ | $2$ |
| $1$ | $120^\circ$ | $240^\circ$ | $3$ |
| $2$ | $135^\circ$ | $270^\circ$ | $4$ |
| $3$ | $150^\circ$ | $300^\circ$ | $6$ |

对于$m_{ij} = 2$，两次反射可交换。一般地，关系$(s_is_j)^m = e$与$m = m_{ij}$表示
$$ \underbrace{s_is_js_i\cdots}_{m \text{ letters}} = \underbrace{s_js_is_j\cdots}_{m \text{ letters}} . $$ {#eq:wgrp-braid}
确实，$(s_is_j)^m$是长度为$2m$的交替词。依次乘以其末尾$m$个字母的逆元。由于$s_i^2 = s_j^2 = e$，便得到@eq:wgrp-braid的右边。这一计算没有用到其他关系，所以它在任何由满足这些关系的元素生成的群中都成立。

值$m_{ij} = 6$只出现在$\alpha_i$和$\alpha_j$是$\Phi$的一部分$G_2$的基时。为说明这一点，设$a$和$b$是沿$\alpha_i$和$\alpha_j$的单位向量，满足$(a, b) = -\tfrac12\sqrt3$。假设第三个单根不垂直于二者。可设它不垂直于$\alpha_j$，并设$c$为其单位向量。则$(b, c) \leq -\tfrac12$且$(a, c) \leq 0$。令$v = \sqrt3a + 2b + c$。则$(v, v) = 8 + 4\sqrt3(a, b) + 4(b, c) + 2\sqrt3(a, c) \leq 8 - 6 - 2 = 0$，故$v = 0$。这与单根线性无关矛盾。交换$a$和$b$作同样的计算，排除了不垂直于$\alpha_i$的单根。因此所有其他单根都同时垂直于$\alpha_i$和$\alpha_j$。若存在这样的根，则由@prop:rsys-irreducible-base的证明，$\Phi$是正交并，且其中一部分的基是$\alpha_i, \alpha_j$。由它的夹角可知，这一部分是$G_2$。

## 定理

::: theorem thm:wgrp-presentation (韦伊群的表示) {lean="none: Mathlib does not show that the Weyl group of a root system is a Coxeter group"}
设$s_1, \dots, s_\ell$是$\Phi$的一个基的单反射。则$W$有这样的表示：
$$ W \cong \langle x_1, \dots, x_\ell \mid (x_ix_j)^{m_{ij}} \text{ for } 1 \leq i \leq j \leq \ell \rangle , $$ {#eq:wgrp-presentation}
且$x_i$对应$s_i$。这些数是$m_{ii} = 1$；对$i \neq j$，当$\langle\alpha_i, \alpha_j\rangle\langle\alpha_j, \alpha_i\rangle$为$0$、$1$、$2$或$3$时，数$m_{ij}$为$2$、$3$、$4$或$6$。
:::

设$G$是带有此表示（@def:pres-presentation）的群，并用$x_i$也记$G$的生成元。对应$i = j$的关系子是$x_i^2$，因此$x_i^{-1} = x_i$，且$G$的每个元素都是$x_i$中一个词所表示的乘积。对词$a = (i_1, \dots, i_k)$，令$X(a) = x_{i_1}\cdots x_{i_k} \in G$。这些关系对$s_i$在$W$中成立。因此由冯·迪克定理（@thm:pres-dyck），它依赖于@thm:pres-universal，存在同态$\varphi : G \to W$满足$\varphi(x_i) = s_i$。由@thm:wgrp-generated知它是满射。我们须证它是单射。

::: proof
*第1步：若$a$和$b$是$W$的同一元素的最短词，则$X(a) = X(b)$。* 假设这是错的。取$a, b$为一个反例，使其字母数$k$尽量小，并设$w$为乘积。则$k \geq 1$。$w$的两个最短词若末字母相同，则其$X$相同。为看出这一点，去掉末字母$i$。剩下的是一对$k - 1$个字母的$ws_i$的最短词，由$k$的选取，它们的$X$相同。对首字母相同的两个最短词也成立。

设$a = (i_1, \dots, i_k)$，并设$j$为$b$的末字母。我们证明：
$$ a' = (i_2, \dots, i_k, j) \text{ is a shortest word of } w, \text{ and } X(a') = X(b) \neq X(a) . $$ {#eq:wgrp-rotate}
由于$j$是$w$的一个最短词的末字母，所以$\ell(ws_j) < \ell(w)$，故$w\alpha_j$为负。由@lem:wgrp-deletion的第1部分，$ws_j$是$a$去掉一个字母后的乘积。添上$j$：这是$w$的一个$k$字词，所以它是最短词。它与$b$的末字母相同，故其$X$为$X(b)$。若去掉的字母不是第一个，则新词与$a$首字母相同，其$X$会是$X(a)$。这与$X(a) \neq X(b)$矛盾。所以去掉的字母是$i_1$，新词是$a'$。

放入 $i = i_k$。现在 $a', a$ 也是一个反例，有 $k$ 个字母，且 $a$ 的最后一个字母是 $i$。因此我们可以对它应用 @eq:wgrp-rotate，得到 $a'' = (i_3, \dots, i_k, j, i)$，共 $X(a'') = X(a)$ 个字母。下一个配对是 $a'', a'$，它产生 $(i_4, \dots, i_k, j, i, j)$。经过 $k$ 和 $k + 1$ 步后，$a$ 中的所有字母都被消去。我们得到了两个交替出现的词，分别在 $i$ 和 $j$ 中，各有 $k$ 个字母。其中一个以 $i$ 结尾，另一个以 $j$ 结尾。两者都是 $w$ 的最短词，且它们的 $X$ 不同。这里 $i \neq j$，因为 $a$ 和 $b$ 的末尾字母不同。

两个交替词在$W$中有相同的乘积。第一个词后接第二个词（次序相反）是一个$2k$字母的交替词，乘积为$e$。所以$(s_is_j)^k = e$，且$m_{ij}$整除$k$。若$k > m_{ij}$，则$k \geq 2m_{ij}$，且每个交替词都含$2m_{ij}$个相邻字母，乘积为$e$。所以它不是最短词。因此$k = m_{ij}$。于是这两个词是@eq:wgrp-braid的两边，或这两边次序相反。由$G$的关系，它们的$X$相同，矛盾。

*第二步：对于每一个词 $b$，都存在一个最短的词 $a$，它在 $W$ 和 $X(a) = X(b)$ 中具有相同的乘积。* 我们对字母的个数 $k$ 进行归纳。当 $k = 0$ 时，取 $a = b$。设 $b = (b', i)$ 的最后一个字母是 $i$。由归纳法可知，存在一个最短的词 $a'$，它与 $b'$ 在 $X(a') = X(b')$ 中具有相同的乘积 $w'$。如果 $\ell(w's_i) = \ell(w') + 1$，则 $(a', i)$ 是一个最短词，且 $X(a', i) = X(b)$。否则，设 $a$ 是 $w's_i$ 的一个最短词。它有 $\ell(w') - 1$ 个字母。因此，$(a, i)$ 是 $w'$ 的一个最短词，且 $X(a)x_i = X(a')$ 由步骤1得出。所以 $X(b) = X(a')x_i = X(a)x_i^2 = X(a)$。

*第3步。* 设$g = X(b)$属于$\varphi$的核。则词$b$在$W$中的乘积为$e$。$e$的唯一最短词是空词。由第2步，$g = X(b)$是空乘积$e$。所以$\varphi$是单射。
:::

证明只用了一处根系：交换性质。第2步还表明，每个词都能只用这些关系来缩短。

## 例子

::: example ex:wgrp-rotate (第1步用两对词演示)
我们跟着第1步的第一个动作走，它从$a$和$b$得到一个新词。

在$A_2$中取$a = (1, 2, 1)$和$b = (2, 1, 2)$，则$j = 2$。于是$ws_2 = s_1s_2s_1s_2 = s_2s_1$是$a$去掉首字母后的乘积。添上$2$，得$a' = (2, 1, 2)$，即@eq:wgrp-rotate的形式。两个词都已经是以$k = m_{12} = 3$个字母组成的交替词。所以由关系$x_1x_2x_1 = x_2x_1x_2$，它们的$X$相同。

在$A_3$中取$a = (2, 1, 3)$和$b = (2, 3, 1)$，则$j = 1$。于是$ws_1 = s_2s_1s_3s_1 = s_2s_3$是$a$去掉第二个字母后的乘积。添上$1$，得词$(2, 3, 1)$。它与$a$首字母相同，与$b$末字母相同。对更短的词，第1步成立，所以它的$X$等于$X(a)$和$X(b)$。这正是证明中要排除的反例情形。对这对词，一个关系就够了：$x_1x_3 = x_3x_1$。
:::

::: example ex:wgrp-presentation-a2 ($A_2$ 和平面)
对于$A_2$的表示是$\langle x_1, x_2 \mid x_1^2, x_2^2, (x_1x_2)^3\rangle$。借助$r = x_1x_2$和$s = x_2$，它成为二面体群在@prop:pres-dihedral上的表示$\langle r, s \mid r^3, s^2, (sr)^2\rangle$。这里$x_1 = rs$，且$x_1^2 = (rs)^2$与$(sr)^2$共轭。在@fig:wgrp-cayley-a2中，关系$(x_1x_2)^3$是一圈六边形。对于$B_2$和$G_2$，指数$3$变为$4$和$6$，我们得到阶为$8$和$12$的二面体群（@exr:pres-two-reflections）。
:::

::: example ex:wgrp-presentation-an (对称群)
对于$A_n$，关系式为$x_i^2$、$(x_ix_{i+1})^3$和$(x_ix_j)^2$，适用于$j \geq i + 2$。根据定理，这构成了$S_{n+1}$的一个表示，其中$x_i$是邻居$i$与$i + 1$的交换。第二种关系表示为$x_ix_{i+1}x_i = x_{i+1}x_ix_{i+1}$，第三种关系说明距离上的交换是可交换的。
:::

一个展示使同态的定义变得简单。从生成元$s_i$到一个群$H$的映射，只要其像满足关系（@thm:pres-dyck），就能扩展为一个同态$W \to H$。例如，取$H = \{1, -1\}$，并将每一个$s_i$映射到$-1$。所有指数$m_{ij}$都以偶数个字母出现，因此关系成立。这个同态是$w \mapsto (-1)^{\ell(w)} = \det w$。

这种形式的群对于任意的 $m_{ij} \geq 2$ 与 $m_{ij} = m_{ji}$ 都有意义，且其中一些关系也可能缺失。它们不必是有限群，一般情况下它们在我们意义上的根系也不存在。关于几何群论的卷册 G25 介绍了这些群。在由阶为 $2$ 的元素生成的群中，交换性质可以刻画这些群。

::: check chk:wgrp-presentation
1. 写出 $m_{ij}$ 对于 $B_3$ 和 对于 $D_4$ 的所有内容。
2. 哪些同态$W(B_2) \to \{1, -1\}$存在？哪些同态$A_2$存在？
3. 利用$S_4$中的关系简化单词$x_1x_3x_2x_3x_2$。
:::
