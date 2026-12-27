---
title: 根的欧几里得空间
---

根是复空间上的线性函数。在图中，我们将它们画成实平面上的向量，带有长度和角度。本节说明这些图示的依据。

## 对偶空间上的一个形式

@cor:rtsp-form-on-h的同构$\lambda \mapsto t_\lambda$把$\kappa$从$H$送到$H^*$。对于$\lambda, \mu \in H^*$，我们令
$$ (\lambda, \mu) = \kappa(t_\lambda, t_\mu) = \lambda(t_\mu) = \mu(t_\lambda) . $$ {#eq:rtsp-form-dual}
这是$H^*$上的一个非退化对称双线性型。对于根$\alpha, \beta$，@eq:rtsp-coroot给出
$$ \beta(h_\alpha) = \frac{2(\beta, \alpha)}{(\alpha, \alpha)} = \langle \beta, \alpha \rangle, $$ {#eq:rtsp-cartan-integer}
其中最后一个符号是这个整数的简记。它关于$\beta$是线性的，关于$\alpha$不是线性的。由@prop:rtsp-form-sum和$\dim L_\gamma = 1$，对所有$\lambda, \mu \in H^*$，
$$ (\lambda, \mu) = \sum_{\gamma \in \Phi} \gamma(t_\lambda)\gamma(t_\mu) = \sum_{\gamma \in \Phi} (\gamma, \lambda)(\gamma, \mu) . $$ {#eq:rtsp-form-as-sum}

在$\mathbb{C}$上，形式没有符号：$(\lambda, \lambda)$可以是任意复数。引入实数的步骤是@eq:rtsp-cartan-integer的整数性。

::: lemma lem:rtsp-rational (有理数) {lean="none: needs the rational form of the Killing form on the roots, which Mathlib does not state"}
对于$\alpha, \beta \in \Phi$，数$(\alpha, \beta)$是有理数，且
$$ \frac{1}{(\alpha, \alpha)} = \frac14\sum_{\gamma \in \Phi} \langle \gamma, \alpha \rangle^2 > 0 . $$ {#eq:rtsp-length}
:::

::: proof
由于$h_\alpha = 2t_\alpha/(\alpha, \alpha)$，我们有$\kappa(h_\alpha, h_\alpha) = 4/(\alpha, \alpha)$。由@prop:rtsp-form-sum可知$\kappa(h_\alpha, h_\alpha) = \sum_\gamma \gamma(h_\alpha)^2$。数$\gamma(h_\alpha) = \langle\gamma, \alpha\rangle$都是整数，并且对于$\gamma = \pm\alpha$，它们是$\pm2$。因此和是正整数，这就证明了该公式。所以$(\alpha, \alpha)$是有理数，$(\beta, \alpha) = \tfrac12\langle\beta, \alpha\rangle(\alpha, \alpha)$也是有理数。
:::

## 实线性张成

::: theorem thm:rtsp-euclidean (根的欧几里得空间) {lean="none: Mathlib gives a root system of the roots but not the Euclidean space over ℝ in the book form"}
设$L$是定义在$\mathbb{C}$上的半单李代数，具有最大对角子代数$H$和根集合$\Phi$。设$E \subseteq H^*$为所有实系数根的组合构成的集合。

1. $E$是实向量空间，且$\dim_{\mathbb{R}} E = \dim_{\mathbb{C}} H$。每个根都可以表示为从$\Phi$中选出的$H^*$的一组基里的根的有理系数线性组合。
2. 形式$(\,\cdot\,, \cdot\,)$在$E$上取实数值，且是$E$上的内积。
3. 对于$\alpha, \beta \in \Phi$，数$\langle\beta, \alpha\rangle = 2(\beta, \alpha)/(\alpha, \alpha)$是整数，且$\beta - \langle\beta, \alpha\rangle\alpha \in \Phi$。
:::

::: proof
1. 由@lem:rtsp-root-facts可知，$\Phi$在$\mathbb{C}$上张成$H^*$。所以我们可以选取根$\alpha_1, \dots, \alpha_n$，使它们构成$H^*$的一组基，其中$n = \dim_{\mathbb{C}} H$。设$\beta \in \Phi$。则$\beta = \sum_i c_i\alpha_i$，其中$c_i \in \mathbb{C}$。把两边同时作用在$h_{\alpha_j}$上：
$$ \sum_{i=1}^n \langle\alpha_i, \alpha_j\rangle c_i = \langle\beta, \alpha_j\rangle \qquad (j = 1, \dots, n) . $$ {#eq:rtsp-rational-system}
这是一个关于 $c_i$ 的线性方程组，系数为整数，右端项为整数。余根 $h_{\alpha_j}$ 是 $t_{\alpha_j}$ 的非零倍数，它们构成 $H$ 的一组基。因此，由数 $\alpha_i(h_{\alpha_j})$ 组成的矩阵，对于 $H^*$ 和 $H$ 的两组基，是可逆的。$\mathbb{Q}$ 上可逆方程组的唯一解是有理数，所以 $c_i \in \mathbb{Q}$。

所以$E$是$\alpha_1, \dots, \alpha_n$的实系数组合构成的集合。这些根在$\mathbb{C}$上线性无关，因此在$\mathbb{R}$上也线性无关，并且$\dim_{\mathbb{R}} E = n$。

2. 对于根，形式的值是有理数（@lem:rtsp-rational），所以对于实系数组合，它们是实数。该形式是对称线性的。设$\lambda \in E$。由@eq:rtsp-form-as-sum，$(\lambda, \lambda) = \sum_{\gamma \in \Phi} (\gamma, \lambda)^2$，它是实数平方的和。所以$(\lambda, \lambda) \geq 0$。如果它等于$0$，那么对所有$\gamma \in \Phi$都有$\gamma(t_\lambda) = (\gamma, \lambda) = 0$。根张成$H^*$，所以$t_\lambda = 0$，且$\lambda = 0$。

3. 这是@cor:rtsp-reflection-closed，且@eq:rtsp-cartan-integer。
:::

所以$E$是欧几里得空间，根的长度为$\sqrt{(\alpha, \alpha)}$，角度$\theta$满足$\cos\theta = (\alpha, \beta)/\sqrt{(\alpha, \alpha)(\beta, \beta)}$。形式在基$\alpha_1, \dots, \alpha_n$下于$E$上的矩阵是正定矩阵（@def:positive-definite），其元素为有理数。

映射$\beta \mapsto \beta - \langle\beta, \alpha\rangle\alpha$在这个空间中起什么作用？它固定与$\alpha$正交的向量，并把$\alpha$送到$-\alpha$。所以它是关于与$\alpha$正交的超平面的反射。第3部分说明，这个反射把根集映射到自身，正如六边形的情形。第七章研究所有具有这一性质的有限向量集。

::: example ex:rtsp-hexagon ($\mathfrak{sl}_3$的六边形是正六边形)
在$\mathfrak{sl}_n$中，有$\kappa(x, y) = 2n\operatorname{tr}(xy)$（@prop:kill-sl-n）。取$\alpha = \varepsilon_i - \varepsilon_j$，这给出$t_\alpha = \tfrac{1}{2n}(E_{ii} - E_{jj})$和$(\alpha, \alpha) = \alpha(t_\alpha) = \tfrac1n$。对于$n = 3$，设$\alpha = \varepsilon_1 - \varepsilon_2$和$\beta = \varepsilon_2 - \varepsilon_3$。则
$$ (\alpha, \alpha) = (\beta, \beta) = \tfrac13, \qquad (\alpha, \beta) = \beta(t_\alpha) = \tfrac16 \cdot (-1) = -\tfrac16, \qquad \cos\theta = \frac{-1/6}{1/3} = -\tfrac12 . $$
这个角是$120$度。对于$\alpha + \beta$，长度的平方是$\tfrac13 + \tfrac13 - 2 \cdot \tfrac16 = \tfrac13$，它位于两者之间。因此六个根具有相等的长度，相邻根之间的夹角为$60$度。这是@fig:rtsp-opening的正六边形。

我们检验 @eq:rtsp-length。根在 $h_\alpha = \operatorname{diag}(1, -1, 0)$ 处的值为 $\pm2, \pm1, \pm1$，和 $\tfrac14 \cdot 12 = 3 = 1/(\alpha, \alpha)$。
:::

::: check chk:rtsp-euclidean
1. 计算 $\langle\alpha, \beta\rangle$、$\langle\beta, \alpha\rangle$，以及 $\mathfrak{sl}_3$中 $\alpha = \varepsilon_1 - \varepsilon_2$ 和 $\beta = \varepsilon_1 - \varepsilon_3$ 的角度。
2. 设$\Phi$为$\mathfrak{sl}_2$的根，设$\alpha$是其中之一。从@eq:rtsp-length求$(\alpha, \alpha)$。
3. 设$\alpha, \beta \in \Phi$。证明$\langle\alpha, \beta\rangle = 0$当且仅当$\langle\beta, \alpha\rangle = 0$。
:::
