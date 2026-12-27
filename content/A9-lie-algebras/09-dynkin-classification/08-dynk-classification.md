---
title: 分类定理
---

我们现在已具备所有组成部分：图表清单、每种图表对应的根系，以及从根系得到代数的方法。

## 例外代数

::: definition def:dynk-exceptional (例外李代数)
**例外李代数**是$\mathbb{C}$上的有限维单李代数，其根系类型为$E_6$、$E_7$、$E_8$、$F_4$或$G_2$。对于这些类型，我们把卡坦矩阵$C$对应的代数$L(C)$记为$\mathfrak{e}_6$、$\mathfrak{e}_7$、$\mathfrak{e}_8$、$\mathfrak{f}_4$和$\mathfrak{g}_2$。
:::

::: lean def:dynk-exceptional
:::

由@thm:dynk-serre可知，这五个代数$L(C)$是半单的，其根系为给定的不可约根系。由@thm:rsys-simple-irreducible可知，它们是单的。所以例外李代数是存在的，而在本书中，它们的存在性依赖于塞尔定理。

## 定理

下一个定理是$\mathbb{C}$上单李代数的**分类**。它是本卷的里程碑。

::: theorem thm:dynk-classification (单李代数的分类) {lean="none: Mathlib has no classification of the simple Lie algebras over ℂ"}
$\mathbb{C}$上每个有限维单李代数都恰好同构于下列列表中的一个代数。

- $\mathfrak{sl}_{n+1}$与$n \geq 1$结合，类型为$A_n$；
- $\mathfrak{so}_{2n+1}$与$n \geq 2$结合，类型为$B_n$；
- $\mathfrak{sp}_{2n}$与$n \geq 3$结合，类型为$C_n$；
- $\mathfrak{so}_{2n}$与$n \geq 4$结合，类型为$D_n$；
- 五个代数$\mathfrak{g}_2$、$\mathfrak{f}_4$、$\mathfrak{e}_6$、$\mathfrak{e}_7$和$\mathfrak{e}_8$，其维数分别为$14$、$52$、$78$、$133$和$248$。

一个秩为$\ell$且有$N$个正根的李代数，其维数为$\ell + 2N$。
:::

::: proof
*代数的类型。* 设$L$是单李代数。选取一个极大环面子代数$H$。由@thm:rsys-simple-irreducible可知，代数$L$关于$H$的根系$\Phi$是不可约的。由@thm:dynk-root-systems可知，无论选用什么基，它都恰好属于九种类型之一。

该类型与$H$的选取无关。设$f \colon L \to L'$是单李代数之间的同构。设$H'$是$L'$的任一极大环面子代数，其根系为$\Phi'$。情形$L' = L$和$f = \mathrm{id}$也包含在内。像$f(H)$是$L'$的极大环面子代数。由@prop:rtsp-toral-cartan，$f(H)$和$H'$都是$L'$的嘉当子代数。由@thm:rtsp-conjugacy，存在一个$g$，是$L'$的自同构，满足$g(f(H)) = H'$。令$a = g \circ f$。则$a \colon L \to L'$是同构，且满足$a(H) = H'$。

对于根$\beta \in \Phi$和$x \in L_\beta$，$h' \in H'$，我们有$[h', a(x)] = a([a^{-1}(h'), x]) = \beta(a^{-1}(h'))a(x)$。因此$\beta \mapsto \beta \circ a^{-1}$是从$\Phi$到$\Phi'$的双射，并且来自一个线性映射$H^* \to H'^*$。同构$a$把$L$的基灵型对应到$L'$的基灵型。根所张成的实空间上的内积来自基灵型，因此该线性映射保持这些内积。所以$\Phi$和$\Phi'$同构。由此可见，无论怎样选取极大环面子代数，同构的李代数都有相同的类型。

*该列表对每种类型各列出一个代数。* 由@prop:rtsp-classical-roots和第7.9节，四个典型系列都是单李代数，根系分别为$A_n$、$B_n$、$C_n$和$D_n$。对$n$的条件就是@thm:dynk-diagrams中的条件。其余五种类型属于例外代数。

*给定$L$时的存在性与唯一性。* 设$L$是类型为$X$的单李代数，设$L'$是列表中类型为$X$的代数。由@thm:dynk-root-systems，它们的根系同构。所以由@thm:dynk-isomorphism得$L \cong L'$。若$L$也同构于列表中的$L''$，则$L''$也具有类型$X$，因此$L'' = L'$。

*维数。* 根空间分解给出$\dim L = \ell + |\Phi| = \ell + 2N$。对于例外类型，根的个数分别为$12$、$48$、$72$、$126$和$240$。
:::

@fig:dynk-dimensions显示了维数如何随秩增长。

::: figure fig:dynk-dimensions {fig=a9-dynk-dimensions width=0.95}
秩不超过$8$的单李代数的维数。系列$B_n$和$C_n$的维数相同，共用一条曲线，该曲线从$n = 2$开始。五个例外代数用彩色画出，并标出了它们的维数。
:::

## 证明所依赖的内容

本书除两个只作陈述而未证明的定理外，证明了分类。我们明确指出这两个定理用在何处。

- *塞尔定理*（@thm:dynk-serre）给出了五个例外代数的存在性，也给出了同构定理。因此，要说明“每个根系为$A_n$的单李代数都是$\mathfrak{sl}_{n+1}$”，我们需要用到它；对其他所有类型也是如此。
- *共轭定理*（@thm:rtsp-conjugacy）说明类型不依赖于$H$的选取。没有它，我们只能知道每个单李代数都在列表中，却不知道列表中没有重复。

其余内容都在本书中证明：图的分类、九种根系，以及它们之间的对应关系。

对于某些重复，维数就足以区分。代数$\mathfrak{sl}_9$和$\mathfrak{so}_9$的维数分别是$80$和$36$。但$\mathfrak{so}_{13}$、$\mathfrak{sp}_{12}$和$\mathfrak{e}_6$的维数都是$78$，而$\mathfrak{so}_{2n+1}$和$\mathfrak{sp}_{2n}$的维数总是相同。要把它们区分开，我们需要根系。

还有其他方法构造例外代数。最古老的一种与$\mathfrak{g}_2$有关。八元数是维数为$8$的代数，它的乘法不满足结合律。它的导子构成一个维数为$14$的单李代数，这就是$\mathfrak{g}_2$。群论中相应的结论由嘉当于1914年给出[@baez2002]。在存在性上，@exr:dynk-octonions证明了这一点，并且没有用到塞尔的任何定理。其他例外代数也与八元数有关[@baez2002]。

::: example ex:dynk-semisimple (半单代数)
由@thm:kill-simple-ideals，半单李代数是若干单理想的直和，且这些理想是唯一的。因此该定理也分类了半单李代数：它们对应于有限的连通图列表，其中允许重复。哪些半单李代数的维数是$16$？维数不超过$16$的单李代数的维数是$3$、$8$、$10$、$14$和$15$。我们有$16 = 8 + 8 = 10 + 3 + 3$，而这些数的其他组合都等于不了$16$。所以有两个这样的代数：$\mathfrak{sl}_3 \oplus \mathfrak{sl}_3$和$\mathfrak{so}_5 \oplus \mathfrak{sl}_2 \oplus \mathfrak{sl}_2$。
:::

## 小秩

列表在$n = 2$时从$B_n$开始，在$n = 3$时从$C_n$开始，在$n = 4$时从$D_n$开始。那么，更早的情形是怎样的？

::: proposition prop:dynk-low-rank (小秩情形下的同构) {lean="none: isomorphisms of classical Lie algebras of small rank; Mathlib does not have them"}
在$\mathbb{C}$上，我们有
$$ \mathfrak{so}_3 \cong \mathfrak{sp}_2 = \mathfrak{sl}_2, \qquad \mathfrak{so}_5 \cong \mathfrak{sp}_4, \qquad \mathfrak{so}_4 \cong \mathfrak{sl}_2 \times \mathfrak{sl}_2, \qquad \mathfrak{so}_6 \cong \mathfrak{sl}_4 . $$
:::

::: proof
第一个和第三个结论在第一章中（@prop:lalg-so4）。$\mathfrak{so}_5$和$\mathfrak{sp}_4$的根系分别是$B_2$和$C_2$。两者的秩都是$2$，都有$8$个根，所以由@thm:rsys-rank-two它们同构。我们应用@thm:dynk-isomorphism。

$\mathfrak{so}_6$的根系是$D_3$，其基为$\varepsilon_1 - \varepsilon_2$、$\varepsilon_2 - \varepsilon_3$、$\varepsilon_2 + \varepsilon_3$。第一个根与另外两个根各由一条单边相连，且这两个根相互正交。所以该图是只有三个顶点的链，即图$A_3$。由@thm:dynk-cartan-determines和@thm:dynk-isomorphism得$\mathfrak{so}_6 \cong \mathfrak{sl}_4$。
:::

所以，@fig:dynk-low-rank中每个看似新情况的图，其实都是旧图。该证明没有给出显式映射。对于$\mathfrak{so}_6$，$\mathbb{C}^4$的外平方给出一个（@exr:dynk-so6）。$\mathfrak{so}_2$的维数是$1$，并且不是半单的。

::: figure fig:dynk-low-rank {fig=a9-dynk-low-rank width=0.95}
小秩情形下的相等图。$B_2$和$C_2$只是把数字交换了一下。$D_2$和$A_1 \times A_1$都是两个没有边的顶点。在$D_3$和$A_3$中，$D_3$的顶点$1$位于链的中间。
:::

::: check chk:dynk-classification
1. 一个单李代数的秩为$4$，维数为$36$。哪些李代数是可能的？你又如何区分它们？
2. 证明的哪一步在$\mathbb{R}$上会失败？
3. 在同构意义下，找出所有维数为$11$的半单李代数。
:::
