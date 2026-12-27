---
title: 从根系到李代数
---

每个半单李代数都给出一个根系。我们能反过来吗？我们先在代数中寻找只用到卡坦矩阵的关系。

## 半单代数的生成元

设$L$是定义在$\mathbb{C}$上的半单李代数，其最大对角子代数为$H$，根系为$\Phi$，基为$\alpha_1, \dots, \alpha_n$（属于$\Phi$）。对每一个$i$，取根$\alpha_i$（@thm:rtsp-sl2-of-root）的$\mathfrak{sl}_2$的一个副本：
$$ e_i \in L_{\alpha_i}, \qquad f_i \in L_{-\alpha_i}, \qquad h_i = h_{\alpha_i} = [e_i, f_i] . $$
由第6章可知，对每个根$\beta$都有$\beta(h_i) = \langle\beta, \alpha_i\rangle$。所以$h_i$以数值$\langle\alpha_j, \alpha_i\rangle = c_{ji}$作用于$L_{\alpha_j}$。注意下标顺序：$h$的下标排在第二位。

::: definition def:dynk-serre-relations (塞尔关系)
设$C = (c_{ij})$为一个基的卡坦矩阵，该基有$n$个元素。$C$的**塞尔关系**是以下关于$3n$个元素$e_i, f_i, h_i$的关系，对所有$i$和$j$（从$1$到$n$）都成立。

- (S1) $[h_i, h_j] = 0$.
- （S2）$[e_i, f_i] = h_i$，且对$i \neq j$有$[e_i, f_j] = 0$。
- （S3）$[h_i, e_j] = c_{ji}e_j$和$[h_i, f_j] = -c_{ji}f_j$。
- （S4）对$i \neq j$有$(\operatorname{ad} e_i)^{1 - c_{ji}}(e_j) = 0$和$(\operatorname{ad} f_i)^{1 - c_{ji}}(f_j) = 0$。

我们用 $L(C)$ 表示定义在 $\mathbb{C}$ 上的李代数，其生成元为 $e_i, f_i, h_i$，并满足关系（@def:pbw-relations）。
:::

::: lean def:dynk-serre-relations
:::

这里对$i \neq j$有$c_{ji} = \langle\alpha_j, \alpha_i\rangle \leq 0$，所以指数$1 - c_{ji}$是$1$、$2$、$3$或$4$。当$c_{ji} = 0$时，关系式（S4）说明$[e_i, e_j] = 0$。一般而言，它说明沿$\alpha_i$方向的$\alpha_j$串终止于$\alpha_j - c_{ji}\alpha_i$。

::: proposition prop:dynk-serre-hold (这些关系在$L$中成立。) {lean="none: needs the standard generators of a semisimple Lie algebra; Mathlib has the relations only in its own construction"}
$L$中的元素$e_i, f_i, h_i$满足$\Phi$的卡坦矩阵的塞尔关系，并且生成李代数$L$。
:::

::: proof
(S1) 成立是因为$H$是交换的，(S3) 成立是因为$e_j \in L_{\alpha_j}$、$f_j \in L_{-\alpha_j}$和$\alpha_j(h_i) = c_{ji}$。(S2) 的第一部分是对$f_i$的选取。对于$i \neq j$，我们有$[e_i, f_j] \in L_{\alpha_i - \alpha_j}$。由 (B2)，$\alpha_i - \alpha_j$不是根，也不是$0$。所以括号为$0$。

对于 (S4)，考虑沿$\alpha_i$的$\alpha_j$串。由于$\alpha_j - \alpha_i$不是根，有$r = 0$，且由@prop:rsys-strings得$q = -\langle\alpha_j, \alpha_i\rangle = -c_{ji}$。所以$\alpha_j + (1 - c_{ji})\alpha_i$不是根。它也不是$0$，所以它的根空间是$0$，且这个空间包含$(\operatorname{ad} e_i)^{1 - c_{ji}}(e_j)$。对于$f_i$，把每个根换成它的相反数。

*它们生成$L$。* 设$K$是它们生成的子代数。元素$h_\alpha$是$t_\alpha$的倍数，且$\alpha_i$构成$H^*$的一组基。所以$h_i$构成$H$的一组基，且$H \subseteq K$。我们用对高度归纳的方法证明：每个正根$\beta$都满足$L_\beta \subseteq K$。对单根$L_{\alpha_i} = \mathbb{C}e_i$成立。若$\beta$不是单根，则由@prop:rsys-add-simple有$\beta = \beta' + \alpha_i$，其中$\beta'$是正根。由@prop:rtsp-string的第3部分，得$L_\beta = [L_{\alpha_i}, L_{\beta'}] \subseteq K$。对$f_i$做同样的论证，得$L_{-\beta} \subseteq K$。所以$K = L$。
:::

::: example ex:dynk-serre-sp4 ($\mathfrak{sp}_4$中下标的顺序)
在$\mathfrak{sp}_4$中取$C_2$的基$\alpha_1 = \varepsilon_1 - \varepsilon_2$和$\alpha_2 = 2\varepsilon_2$。取$1' = 3$和$2' = 4$如第6章所述，我们选取
$$ e_1 = E_{12} - E_{43}, \quad e_2 = E_{24}, \quad f_1 = E_{21} - E_{34}, \quad f_2 = E_{42} . $$
于是$h_1 = E_{11} - E_{22} - E_{33} + E_{44}$和$h_2 = E_{22} - E_{44}$。我们计算$[h_1, e_2] = -2e_2$和$[h_2, e_1] = -e_1$。卡坦矩阵有$c_{12} = \langle\alpha_1, \alpha_2\rangle = -1$和$c_{21} = \langle\alpha_2, \alpha_1\rangle = -2$。所以$h_1$以$c_{21}$作用于$e_2$，而不是以$c_{12}$。

相同的顺序也出现在 (S4) 中。我们有$[e_1, e_2] = E_{14} + E_{23}$和$[e_1, [e_1, e_2]] = 2E_{13}$，而后者不是$0$。第三次与$e_1$作括号得$0$。所以（对应$i = 1$、$j = 2$的）指数是$3 = 1 - c_{21}$。对于$\mathfrak{sl}_3$，两个数都是$-1$，错误的顺序看不出来。
:::

## 塞尔定理

由@prop:pbw-free-universal可知，存在从$3n$个生成元上的自由李代数到$L$的同态，它把生成元映为$L$中的元素$e_i, f_i, h_i$。这些元素满足关系并生成$L$，所以我们得到满同态$L(C) \to L$。它是同构吗？代数$L(C)$是自由李代数的商，可能比$L$大。它甚至可能是无限维的。下面的定理说明这不会发生，而且完全不需要代数$L$。这就是**关于生成元与关系的塞尔定理**，我们不加证明地陈述它。

::: theorem thm:dynk-serre (塞尔定理（不加证明）) {lean="none: Mathlib does not prove Serre's theorem, and the book gives no proof"}
设$\Phi$是根系，以$\alpha_1, \dots, \alpha_n$为基，卡坦矩阵为$C$。则$L(C)$是有限维半单李代数。元素$h_1, \dots, h_n$构成$L(C)$的最大环面子代数$H$的一组基。设$\alpha'_j \in H^*$是满足$\alpha'_j(h_i) = c_{ji}$的线性函数。则$\alpha'_1, \dots, \alpha'_n$是$L(C)$关于$H$的根系的一个基，其卡坦矩阵为$C$。所以这个根系同构于$\Phi$。
:::

证明见@serre1966第VI章附录和@humphreys1972第18节。最后一句由@thm:dynk-cartan-determines推出。要点是$L(C)$既不太大也不太小。

对于$C = (2)$，关系式就是$\mathfrak{sl}_2$的关系式，定理是@prop:pbw-sl2-presentation。对于其他经典类型，我们已知一个代数$L$，其根系为$\Phi$，新消息是这些关系就足以定义它。对于$E_6$、$E_7$、$E_8$、$F_4$和$G_2$，新消息是存在这样的代数。对于$E_8$，它有$24$个生成元，而且没有人必须写出它那个$248 \times 248$的矩阵。

定理对非有限型的矩阵不成立。对于行向量为$(2, -2)$和$(-2, 2)$的矩阵，关系式有意义，但代数是无限维的。

## 同构的根系给出同构的代数

::: theorem thm:dynk-isomorphism (同构定理) {lean="none: Mathlib has no isomorphism theorem for semisimple Lie algebras"}
设$L$和$L'$是$\mathbb{C}$上的半单李代数，最大环面子代数分别为$H$和$H'$，根系分别为$\Phi$和$\Phi'$。设$\varphi$是从$\Phi$到$\Phi'$的同构。则存在李代数的同构$g \colon L \to L'$，使得$g(H) = H'$，并且对每个$\beta \in \Phi$都有$g(L_\beta) = L'_{\varphi(\beta)}$。
:::

我们从塞尔定理来证明它。

::: proof
设$\alpha_1, \dots, \alpha_n$是$\Phi$的一组基。则$\varphi(\alpha_1), \dots, \varphi(\alpha_n)$是$\Phi'$的一组基，且两者的卡坦矩阵都是$C$，因为$\varphi$保持配对。我们如上选取$L$的生成元$e_i, f_i, h_i$和$L'$的生成元$e'_i, f'_i, h'_i$。由@prop:dynk-serre-hold和@prop:pbw-free-universal可知，存在满同态$\pi \colon L(C) \to L$和$\pi' \colon L(C) \to L'$，它们把这些生成元映到上述元素。

由根空间分解和@thm:rtsp-dim-one可知，半单代数的维数等于最大环面子代数的维数加上它的根的个数。对于$L$和$L'$，这是$n + |\Phi|$。由@thm:dynk-serre可知，对于$L(C)$，这也是$n + |\Phi|$。所以$\pi$和$\pi'$是同构，且$g = \pi' \circ \pi^{-1}$是从$L$到$L'$的同构。

我们有$g(h_i) = h'_i$，这些元素张成$H$和$H'$。所以$g(H) = H'$。对于$x \in L_\beta$，我们有$[h_i, x] = \langle\beta, \alpha_i\rangle x$。所以对所有$i$都有$[h'_i, g(x)] = \langle\beta, \alpha_i\rangle g(x) = \langle\varphi(\beta), \varphi(\alpha_i)\rangle g(x)$。因此$g(x)$在$\varphi(\beta)$的根空间中。两个空间的维数都是$1$，所以$g(L_\beta) = L'_{\varphi(\beta)}$。
:::

证明只用到塞尔定理中的维数部分。同构定理的其他证明不需要关系式@humphreys1972第14节。也有直接从根系构造代数、不用自由李代数的方法。格克写出了$e_i$和$f_i$在具有$n + |\Phi|$个基元素的空间上的矩阵，其所有元素都是整数$\geq 0$@geck2017。

::: check chk:dynk-isomorphism
1. 对$G_2$写出$\alpha_1$为短根时的关系式 (S4)。
2. 设$\Phi$是一个根系。证明以$\Phi$为根系的半单李代数$L$有一个自同构，对每个根$\beta$都把$L_\beta$映到$L_{-\beta}$。
3. 如果在 (S4) 中把$1 - c_{ji}$换成$1 - c_{ij}$，$\mathfrak{sp}_4$的哪个关系会失效？
:::
