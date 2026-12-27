---
title: 同构与紧实实形式
---

复李代数$\mathfrak{sl}(2, \mathbb{C})$是$\mathfrak{su}(2)$的复化，也是$\mathfrak{sl}(2, \mathbb{R})$的复化。第一个实代数属于一个紧群，第二个则不属于。每个半单复李代数是否都来自一个紧群？是的，根据第10.6节中的@cor:ccls-compact-group。这里我们从根出发构造紧形式：所用映射把每个根对应的根向量映到相反根的负根向量。为定义这个映射，我们需要一个定理，把根系的同构转化为代数的同构。

本节中，$L$是半单复李代数，$H$是其最大环面子代数，根系为$\Phi$，基为$\{\alpha_1, \dots, \alpha_\ell\}$。我们选择$e_i \in L_{\alpha_i}$和$f_i \in L_{-\alpha_i}$，使$[e_i, f_i] = h_i$成立，其中$h_i$是$\alpha_i$的余根（@thm:rtsp-sl2-of-root）。

## 同构定理

A9 陈述下一个定理，并由塞尔定理推出它，但没有证明塞尔定理（@thm:dynk-isomorphism）。我们给出一个不用塞尔定理的证明。

::: theorem thm:ccls-isomorphism (同构定理) {lean="none: Mathlib has semisimple Lie algebras and root systems, but not the isomorphism theorem"}
设$L'$是另一个半单复李代数，具有$H'$、$\Phi'$，且设$\varphi \colon \Phi \to \Phi'$是根系的同构。则$\alpha'_i = \varphi(\alpha_i)$是$\Phi'$的一个基。同样地，为它选取$e'_i$、$f'_i$和$h'_i$。则恰有一个同构$g \colon L \to L'$，使得$g(e_i) = e'_i$、$g(f_i) = f'_i$对所有$i$成立。对每个$\beta \in \Phi$，它满足$g(h_i) = h'_i$、$g(H) = H'$和$g(L_\beta) = L'_{\varphi(\beta)}$。
:::

::: proof
计划如下。数对$(e_i, e'_i)$和$(f_i, f'_i)$生成$L \oplus L'$的子代数$D$。我们证明$D$是$L$到$L'$的一个映射的图像。这个映射是$g$。

*唯一性及最后一条结论。*$e_i$和$f_i$生成$L$（@prop:dynk-serre-hold），所以$g$至多有一个。它把$h_i = [e_i, f_i]$映到$h'_i$。$h_i$是$H$的一组基，所以$g(H) = H'$。对$x \in L_\beta$，我们有$[h'_i, g(x)] = \beta(h_i)g(x)$；并且$\beta(h_i) = \varphi(\beta)(h'_i)$，因为$\varphi$保持这些整数不变。所以$g(x) \in L'_{\varphi(\beta)}$，而根空间的维数是$1$。

*当$L$单时的存在性。*此时$\Phi$不可约（@thm:rsys-simple-irreducible），所以$\Phi'$也不可约，从而$L'$单。设$\theta$是$\Phi$的最高根（@prop:dynk-highest）。则$\theta' = \varphi(\theta)$是$\Phi'$的最高根。设$M = L \oplus L'$，并选取非零的$x \in L_\theta$和$x' \in L'_{\theta'}$。在$M$中令
$$ \bar x = (x, x') , \quad \bar e_i = (e_i, e'_i) , \quad \bar f_i = (f_i, f'_i) , \quad \bar h_i = [\bar e_i, \bar f_i] = (h_i, h'_i) , $$
且令$D$为由$\bar e_i$和$\bar f_i$生成的子代数。我们首先证明$D \ne M$。令$V$为所有元素的张成。
$$ y = \operatorname{ad}\bar f_{i_1} \cdots \operatorname{ad}\bar f_{i_k}\,\bar x , \qquad k \ge 0 . $$
代数$D$把$V$映到自身。对$\bar f_i$，这由定义成立。元素$\bar h_j$把$y$乘以$(\theta - \alpha_{i_1} - \dots - \alpha_{i_k})(h_j)$，且两个分量中的因子相同。对$\bar e_j$，我们对$k$用归纳法。我们有$[\bar e_j, \bar x] = 0$，因为$\theta + \alpha_j$不是根。并且有$[\bar e_j, \bar f_i] = \delta_{ij}\bar h_i$，因为对$i \ne j$，$\alpha_j - \alpha_i$不是根。所以只要$[\bar e_j, y]$，就有$[\bar e_j, [\bar f_i, y]] = \delta_{ij}[\bar h_i, y] + [\bar f_i, [\bar e_j, y]]$属于$V$。

对$k \ge 1$，令$\beta = \theta - \alpha_{i_1} - \dots - \alpha_{i_k} \ne \theta$。若$\beta$是根，则$y$在$L_\beta \oplus L'_{\varphi(\beta)}$中。若$\beta = 0$，则$y$在$H \oplus H'$中。其余情形下$y = 0$。所以$V$与平面$L_\theta \oplus L'_{\theta'}$的交，正好是$\bar x$所在的直线，并且$V \ne M$。若$D$是$M$，则$V$是$M$的理想。$M$的理想是$0$、$L$、$L'$和$M$（@cor:kill-ideals）。但$V \ne M$包含$\bar x$，而它既不在$L$中，也不在$L'$中。所以$D \ne M$。

$D$到$L$和到$L'$的投影都是满射，因为像中含有生成元。设$y \in D \cap L$和$z \in L$。存在一对$(z, z') \in D$，且$[(z, z'), y] = [z, y]$。所以$D \cap L$是$L$的理想。若它是$L$，则$D$包含$L$；并且，由于它满射到$L'$，它还包含整个$M$。所以$D \cap L = 0$，同理$D \cap L' = 0$。于是$D$是双射线性映射$g \colon L \to L'$的图像。由于$D$是子代数，$g$是李代数的同构。

*一般情形的存在性。*设$\Phi_1, \dots, \Phi_m$是$\Phi$的不可约部分（@prop:rsys-decomposition），并设$L_j$是所有$h_\beta$和$L_\beta$的张成，其中$\beta \in \Phi_j$。设$\beta$和$\gamma$属于不同的部分。则$\gamma(h_\beta) = 0$。此外$\beta + \gamma$既不是$0$，也不是根，因为它既不与$\beta$正交，也不与$\gamma$正交，而一个根只属于一个部分。所以$[L_j, L_k] = 0$对$j \ne k$成立。若$\beta$和$\gamma$在$\Phi_j$中，且$\beta + \gamma$是根，则这个根在$\Phi_j$的张成中，从而在$\Phi_j$中。所以每个$L_j$是子代数，$L$是理想$L_j$的直和。每个$L_j$是半单的，其根系$\Phi_j$不可约，所以它是单的。映射$\varphi$把$\Phi$的各部分映到$\Phi'$的各部分。由各单部分的同构，我们得到$g$。
:::

## 紧形式

::: definition def:ccls-compact-form (紧实形式)
设$L$是有限维复李代数。$L$的一个**紧实形式**是$L$的一个实形式，且它是紧李代数（@def:lhaa-compact-algebra）。
:::

::: lean def:ccls-compact-form
:::

所以$\mathfrak{su}(n)$是$\mathfrak{sl}(n, \mathbb{C})$的一个紧实形式。在其中，映射$\sigma X = -X^*$是恒等映射。在$\mathfrak{sl}(n, \mathbb{C})$上，该映射是共轭线性的，是实李代数的自同构，并把根向量$E_{jk}$映到$-E_{kj}$。我们一般地寻找这样的映射。

::: theorem thm:ccls-compact-form (紧实形式) {lean="none: Mathlib has no compact real form of a semisimple complex Lie algebra"}
设$L$是半单复李代数，具有如上所述的$H$、$\Phi$和$e_i, f_i, h_i$，且其基灵型为$\kappa$。

1. 恰有一个共轭线性映射$\sigma \colon L \to L$，使得对一切$x, y$都有$\sigma[x, y] = [\sigma x, \sigma y]$，并且
$$ \sigma(e_i) = -f_i , \qquad \sigma(f_i) = -e_i \qquad \text{for } i = 1, \dots, \ell . $$ {#eq:ccls-sigma}
   对$\beta \in \Phi$，它满足$\sigma^2 = 1$、$\sigma(h_i) = -h_i$和$\sigma(L_\beta) = L_{-\beta}$。
2. $(x, y) \mapsto -\kappa(x, \sigma y)$是定义在$L$上的正定埃尔米特型。
3. $\mathfrak{u} = \{x \in L : \sigma x = x\}$是$L$的一个紧实形式，且它的基灵型是负定的。由$ih_1, \dots, ih_\ell$张成的实线性空间$\mathfrak{t}$是$\mathfrak{u}$的一个极大阿贝尔子代数，且$\mathfrak{t} \oplus i\mathfrak{t} = H$。
:::

::: proof
计划如下。第1部分是$L$及其复共轭的同构定理。第2部分中，我们检验$H$和$e_i$上的符号，并用与$\sigma$交换的自同构把它推广到所有根空间。第3部分随之成立。

*第1部分。*设$\overline L$是实李代数$L$，采用新的数乘$c \cdot x = \bar cx$。它是半单复李代数，其最大环面子代数是$H$。对$x \in L_\beta$和$h \in H$，有$[h, x] = \beta(h)x = \overline{\beta(h)} \cdot x$。所以$\overline L$的根是取值$\overline{\beta(h)}$的函数$\bar\beta$，根空间相同，余根也相同。这里$\bar\beta(h_\gamma) = \beta(h_\gamma)$，因为这是整数。所以$\beta \mapsto -\bar\beta$是$\Phi$到$\overline L$的根系的同构。对根$-\bar\alpha_i$，可以选取根向量$e'_i = -f_i$和$f'_i = -e_i$，因为$[e'_i, f'_i] = [f_i, e_i] = -h_i$是它的余根。由@thm:ccls-isomorphism，恰有一个同构$L \to \overline L$，使得$e_i \mapsto -f_i$和$f_i \mapsto -e_i$成立。这就是$\sigma$。它把$h_i$映到$-h_i$，把$L_\beta$映到$L_{-\beta}$。映射$\sigma^2$是复线性自同构，它固定所有$e_i$和$f_i$，而这些元素生成$L$。所以$\sigma^2 = 1$。

*第2部分。*由于$\operatorname{ad}(\sigma x) = \sigma\operatorname{ad}(x)\sigma^{-1}$，且$\sigma$是共轭线性的，所以$\kappa(\sigma x, \sigma y) = \overline{\kappa(x, y)}$。因此$(x, y) = -\kappa(x, \sigma y)$是埃尔米特型。由$\sigma(L_\beta) = L_{-\beta}$和@prop:rtsp-orthogonality，空间$H$与$L_\beta$（$\beta \in \Phi$）在此型下两两正交。所以只需逐个检验。

对$x \in H$和$\beta \in \Phi$，有$\beta(\sigma x) = -\overline{\beta(x)}$，因为$\beta(h_i)$是实数。由@prop:rtsp-form-sum，有$-\kappa(x, \sigma x) = \sum_{\beta \in \Phi}|\beta(x)|^2$；当$x \ne 0$时它为正，因为根张成$H^*$。对根向量$e_i$，得到$-\kappa(e_i, \sigma e_i) = \kappa(e_i, f_i) = \tfrac{1}{2}\kappa([h_i, e_i], f_i) = \tfrac{1}{2}\kappa(h_i, [e_i, f_i]) = \tfrac{1}{2}\kappa(h_i, h_i) > 0$。

现在设 $\tau_i = \exp(\operatorname{ad}e_i)\exp(-\operatorname{ad}f_i)\exp(\operatorname{ad}e_i)$。这是 $L$ 的一个自同构。在 $e_i, h_i, f_i$ 的张成空间上，该空间是 $\mathfrak{sl}(2, \mathbb{C})$ 的一个复制品，它是矩阵的共轭。
$$ \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}\begin{pmatrix} 1 & 0 \\ -1 & 1 \end{pmatrix}\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} . $$
所以$\tau_ie_i = -f_i$，$\tau_if_i = -e_i$和$\tau_ih_i = -h_i$。若$h \in H$满足$\alpha_i(h) = 0$，则$h$与$e_i$和$f_i$交换，且$\tau_ih = h$。所以$\tau_i$在$H$上的作用如同$\alpha_i$的反射，且$\tau_i(L_\beta) = L_{s_i\beta}$。由$\tau_i = \tau_i\tau_i\tau_i^{-1}$，我们得到下式中的第一个方程
$$ \tau_i = \exp(-\operatorname{ad}f_i)\exp(\operatorname{ad}e_i)\exp(-\operatorname{ad}f_i) = \sigma\tau_i\sigma^{-1} , $$
而第二个方程是@eq:ccls-sigma。所以$\tau_i$与$\sigma$交换。它保持$\kappa$，所以保持型$(x, y)$。每个根都形如$w\alpha_i$，其中$w$是反射$s_j$的乘积（@thm:wgrp-generated）。所以由映射$\tau_j$的乘积，把$L_{\alpha_i}$映到$L_\beta$上，从而该型在$L_\beta$上也为正。

*第三部分。* 因为$\sigma$是$\sigma^2 = 1$的共轭线性映射，每个$x$都是$\tfrac{1}{2}(x + \sigma x) \in \mathfrak{u}$与$\tfrac{1}{2}(x - \sigma x) \in i\mathfrak{u}$之和。所以$\mathfrak{u}$是一个实形式，它的基灵型是$\kappa$在其上的限制。对$x \ne 0$∈$\mathfrak{u}$，有$\kappa(x, x) = \kappa(x, \sigma x) < 0$。所以$-\kappa$是一个不变的数量积，且$\mathfrak{u}$是一个紧李代数。接下来，$\sigma(ih_i) = -i\sigma(h_i) = ih_i$，因此$\mathfrak{t} \subseteq \mathfrak{u}$且$\mathfrak{t} \oplus i\mathfrak{t} = H$。在$\mathfrak{u}$中与$\mathfrak{t}$交换的元素属于$C_L(H) = H$（@thm:rtsp-centralizer），并且有$H \cap \mathfrak{u} = \mathfrak{t}$。
:::

$\mathfrak{sl}(3, \mathbb{C})$的情形在@fig:ccls-compact-form中。

::: figure fig:ccls-compact-form {fig=g12-ccls-compact-form width=0.9}
兰兰定义了$\mathfrak{sl}(3, \mathbb{C})$的根上的映射$\sigma$。该映射交换$\beta$与$-\beta$的根空间。每一对的紧形式中都含有一个由$x_\beta + \sigma x_\beta$和$i(x_\beta - \sigma x_\beta)$张成的实平面。这三个平面加上平面$\mathfrak{t}$，给出$\dim\mathfrak{su}(3) = 8$。
:::

::: example ex:ccls-sl3 ($\mathfrak{sl}(3, \mathbb{C})$上的形式)
取$e_1 = E_{12}$、$e_2 = E_{23}$、$f_1 = E_{21}$和$f_2 = E_{32}$。映射$x \mapsto -x^*$满足@eq:ccls-sigma，所以它是$\sigma$，并且有$\mathfrak{u} = \mathfrak{su}(3)$。对第三个正根，有$E_{13} = [e_1, e_2]$和$\sigma E_{13} = [f_1, f_2] = E_{21}E_{32} - E_{32}E_{21} = -E_{31}$。基灵型为$\kappa(x, y) = 6\operatorname{tr}(xy)$（@prop:kill-sl-n）。所以$-\kappa(E_{13}, \sigma E_{13}) = 6\operatorname{tr}(E_{13}E_{31}) = 6 > 0$。
:::

::: pitfall pit:ccls-signs (符号很重要。)
也存在一个共轭线性自同构，具有$e_i \mapsto f_i$和$f_i \mapsto e_i$。对于$\mathfrak{sl}(2, \mathbb{C})$，其不变代数的基为$e + f$、$i(e - f)$和$ih$。其中$\operatorname{tr}\big((e + f)^2\big) = 2 > 0$，因此李形式不是负定的。这个实形式同构于$\mathfrak{sl}(2, \mathbb{R})$，而不同构于$\mathfrak{su}(2)$。
:::

形式$\mathfrak{u}$依赖于$H$和$e_i$的选取。第11章证明，$L$的两个紧实形式总是相差$L$的一个内自同构。这里不需要用到这一点。

::: check chk:ccls-compact-form
1. 在@thm:ccls-isomorphism的证明中，哪里用到了$L$是单的这一条件？
2. 用$e, f, h$写出$\mathfrak{sl}(2, \mathbb{C})$的紧实形式的一组基。
3. 若$L$是$G_2$型，则$\dim_{\mathbb{R}}\mathfrak{u}$是什么？
:::
