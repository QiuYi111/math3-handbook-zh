---
title: 限制根
---

对于$X \in \mathfrak{p}$，映射$\operatorname{ad} X$关于$\kappa_\theta$是对称的，因此有实特征值。如果$\mathfrak{p}$的某个子空间中的元素两两交换，那么它们的映射有共同的特征向量基。

::: definition def:ncss-restricted-roots (限制根)
设$\mathfrak{a}$是$\mathfrak{p}$的一个极大阿贝尔子空间。对于$\mathfrak{a}$上的线性形式$\alpha$，令$\mathfrak{g}_\alpha$为满足对一切$H \in \mathfrak{a}$都有$[H, X] = \alpha(H)X$的$X \in \mathfrak{g}$所构成的空间。若线性形式$\alpha \ne 0$满足$\mathfrak{g}_\alpha \ne 0$，它就是**限制根**，$m_\alpha = \dim\mathfrak{g}_\alpha$是它的*重数*。限制根的集合为$\Phi$。
:::

::: lean def:ncss-restricted-roots
:::

::: example ex:ncss-roots-sln (群$SL(n, \mathbb{R})$)
这里$\mathfrak{a}$是迹为$0$的对角矩阵$H = \operatorname{diag}(t_1, \dots, t_n)$构成的空间。因为$[H, E_{ij}] = (t_i - t_j)E_{ij}$，限制根是$t_i - t_j$对$i \ne j$而言，其重数都是$1$。它们构成根系$A_{n - 1}$。对$SL(n, \mathbb{C})$，空间$\mathfrak{a}$相同，但$E_{ij}$和$iE_{ij}$在$\mathbb{R}$上张成$\mathfrak{g}_\alpha$，所以$m_\alpha = 2$。
:::

::: lemma lem:ncss-root-spaces (分解) {lean="none: the proof is long and is left to a later pass"}
1. $\mathfrak{g} = \mathfrak{g}_0 \oplus \bigoplus_{\alpha \in \Phi} \mathfrak{g}_\alpha$，它是关于$\kappa_\theta$的正交和，且$\Phi$是有限的并张成$\mathfrak{a}^*$。
2. $[\mathfrak{g}_\alpha, \mathfrak{g}_\beta] \subseteq \mathfrak{g}_{\alpha + \beta}$ 和 $\theta\mathfrak{g}_\alpha = \mathfrak{g}_{-\alpha}$。
3. $\mathfrak{g}_0 = \mathfrak{m} \oplus \mathfrak{a}$，其中 $\mathfrak{m} = \{U \in \mathfrak{k} : [U, \mathfrak{a}] = 0\}$。
4. 如果$H \in \mathfrak{a}$是*正则的*，即对一切$\alpha \in \Phi$都有$\alpha(H) \ne 0$，那么$\mathfrak{p}$中与$H$交换的元素恰好是$\mathfrak{a}$中的元素。
:::

::: proof
1\. 这是交换对称映射的谱定理。如果所有$\alpha(H)$都是$0$，那么$\operatorname{ad} H = 0$且$H = 0$。所以$\Phi$张成$\mathfrak{a}^*$。

2\. 第一部分是雅可比恒等式。第二部分成立是因为$\theta H = -H$。

3\. 由第2部分，$\theta\mathfrak{g}_0 = \mathfrak{g}_0$，所以$\mathfrak{g}_0$是它在$\mathfrak{k}$中的部分和在$\mathfrak{p}$中的部分之和。第一部分是$\mathfrak{m}$。因为$\mathfrak{a}$是极大的，$\mathfrak{p}$中与$\mathfrak{a}$交换的元素属于$\mathfrak{a}$。

4\. 对于正则$H$，$\operatorname{ad} H$的核是$\mathfrak{g}_0$，且$\mathfrak{g}_0 \cap \mathfrak{p} = \mathfrak{a}$。
:::

## $\mathfrak{a}$的选取 {#sec:ncss-choice}

对称矩阵可以用旋转来对角化。我们通过求最大值来找到这样的旋转。引理中固定的元素$Z$后面会用到。

::: lemma lem:ncss-maximum (把一个空间移到另一个空间) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
设$\mathfrak{a}$和$\mathfrak{b}$是$\mathfrak{p}$的极大阿贝尔子空间，且$Z \in \mathfrak{a} \cap \mathfrak{b}$。存在$k \in K$满足$\operatorname{Ad}(k)Z = Z$和$\operatorname{Ad}(k)\mathfrak{b} = \mathfrak{a}$。
:::

::: proof
设$H \in \mathfrak{a}$和$B \in \mathfrak{b}$为正则的。群$L = \{l \in \operatorname{Ad}(K) : lZ = Z\}$是紧致的，因为$\operatorname{Ad}(K) = K_1$也是紧致的。设$l$是$l \mapsto \kappa(lB, H)$在$L$上取得最大值的点，且$Y = lB \in \mathfrak{p}$。对满足$[U, Z] = 0$的$U \in \mathfrak{k}$，$\kappa(e^{t\operatorname{ad} U}Y, H)$在$t = 0$处的导数是$\kappa([U, Y], H) = \kappa(U, [Y, H]) = 0$。现在$[Y, H]$属于$\mathfrak{k}$。它和$Z$可交换，因为$Y$和$H$可交换。因此可以取$U = [Y, H]$，并且$U = 0$，因为$\kappa$在$\mathfrak{k}$上是负定的。由@lem:ncss-root-spaces得$Y \in \mathfrak{a}$。与$Y$可交换的$\mathfrak{p}$中的元素正是$l\mathfrak{b}$中的元素，所以$\mathfrak{a} \subseteq l\mathfrak{b}$。由于$\mathfrak{a}$是极大的，所以$\mathfrak{a} = l\mathfrak{b}$。
:::

::: theorem thm:ncss-a-conjugate (最大阿贝尔子空间是共轭的) {lean="none: the proof needs the adjoint representation of a Lie group, which Mathlib does not have"}
1. 如果$\mathfrak{a}$和$\mathfrak{b}$是$\mathfrak{p}$的最大阿贝尔子空间，则$\mathfrak{a} = \operatorname{Ad}(k)\mathfrak{b}$对某个$k \in K$成立。
2. 对每个$X \in \mathfrak{p}$，都存在一个$k \in K$，使得$\operatorname{Ad}(k)X \in \mathfrak{a}$。
:::

::: proof
第一部分取$Z = 0$，代入@lem:ncss-maximum。第二部分选取一个包含$X$的最大阿贝尔子空间$\mathfrak{b}$。
:::

::: definition def:ncss-real-rank (实秩)
$\mathfrak{g}$和$G$的**实秩**是$\dim\mathfrak{a}$。
:::

::: lean def:ncss-real-rank
:::

由@thm:ncss-a-conjugate和@thm:ncss-conjugate可知，它只依赖于$\mathfrak{g}$。它等于$0$当且仅当$\mathfrak{p} = 0$，也就是当且仅当$\mathfrak{g}$是紧致的。

## 根系 {#sec:ncss-root-system}

形式$\kappa$是$\mathfrak{a}$上的内积。对$\alpha \in \mathfrak{a}^*$，设$H_\alpha \in \mathfrak{a}$是满足$\kappa(H, H_\alpha) = \alpha(H)$的向量，并设$(\alpha, \beta) = \kappa(H_\alpha, H_\beta)$。反射$s_\alpha$在$\mathfrak{a}$上是$s_\alpha(H) = H - \alpha(H)\frac{2H_\alpha}{(\alpha, \alpha)}$，并且以同样的方式作用于$\mathfrak{a}^*$。设$W$是由所有满足$\alpha \in \Phi$的$s_\alpha$生成的群。设$N_K(\mathfrak{a})$和$Z_K(\mathfrak{a})$分别是使$\operatorname{Ad}(k)$保持空间$\mathfrak{a}$不变、以及逐点固定该空间的$k \in K$所构成的群。

::: theorem thm:ncss-restricted-system (限制根系) {lean="none: Mathlib has root systems, but not the restricted root system of a real semisimple Lie algebra"}
设 $\mathfrak{a} \ne 0$。

1. 对$\alpha, \beta \in \Phi$，数$2(\beta, \alpha)/(\alpha, \alpha)$是整数，且$s_\alpha\Phi = \Phi$，另有$m_{s_\alpha\beta} = m_\beta$。若$c\alpha \in \Phi$对某个数$c$成立，则$c \in \{\pm\frac12, \pm1, \pm2\}$。
2. 集合$\Phi_0 = \{\alpha \in \Phi : \frac12\alpha \notin \Phi\}$在@def:rsys-root-system的意义下是一个根系，具有相同的群$W$。
3. 对$\mathfrak{a}$的作用给出一个同构$N_K(\mathfrak{a})/Z_K(\mathfrak{a}) \cong W$。
:::

*思路：* 每个限制根对应一个$\mathfrak{sl}(2, \mathbb{R})$。其中包含旋转$90^\circ$，它在$\mathfrak{a}$上的作用为$s_\alpha$。第3部分中，我们用紧群中的一个环面。

::: proof
*$\mathfrak{sl}(2, \mathbb{R})$的一个副本。* 设$E \in \mathfrak{g}_\alpha$且$E \ne 0$。元素$[E, \theta E]$属于$\mathfrak{g}_0$，而$\theta$把它映到它的相反数，因此它也属于$\mathfrak{a}$。对$H \in \mathfrak{a}$，有$[\theta E, H] = \alpha(H)\theta E$，所以$\kappa([E, \theta E], H) = \kappa(E, [\theta E, H]) = -\alpha(H)\kappa_\theta(E, E)$。因此$[E, \theta E] = -\kappa_\theta(E, E)H_\alpha$。把$E$缩放，使$\kappa_\theta(E, E) = 2/(\alpha, \alpha)$，并令$F = -\theta E$和$h = 2H_\alpha/(\alpha, \alpha)$。则$[E, F] = h$、$[h, E] = 2E$和$[h, F] = -2F$。这些正是$\mathfrak{sl}(2, \mathbb{R})$的括号关系。

*第一部分。* 在$\mathfrak{g}_\beta$上，映射$\operatorname{ad} h$等于数$\beta(h) = 2(\beta, \alpha)/(\alpha, \alpha)$。由@cor:ssla-integer-eigenvalues应用于$\mathfrak{g}_{\mathbb{C}}$可知它是整数。对$\beta = c\alpha$，数$2c$和$2/c$都是整数，所以$|2c|$整除$4$。令$k_\alpha = \exp(\frac\pi2(E - F)) = \exp(\frac\pi2(E + \theta E)) \in K$。若$\alpha(H) = 0$，则$E - F$与$H$可交换，且$\operatorname{Ad}(k_\alpha)H = H$。向量$\operatorname{Ad}(k_\alpha)h$只依赖于这些括号，因此可以用矩阵来计算它。在那里，$k_\alpha$变为$J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$，且在$h = \operatorname{diag}(1, -1)$上有$JhJ^{-1} = -h$。所以$\operatorname{Ad}(k_\alpha) = s_\alpha$在$\mathfrak{a}$上成立。每个$k \in N_K(\mathfrak{a})$把$\mathfrak{g}_\beta$映到$\mathfrak{g}_{\beta'}$，其中$\beta' = \beta \circ \operatorname{Ad}(k)^{-1}$。取$k = k_\alpha$时，得到$s_\alpha\Phi = \Phi$，并且重数相同。

*第二部分。* 若$\alpha \in \Phi$不在$\Phi_0$中，则$\frac12\alpha \in \Phi$，由第一部分也得$\frac14\alpha \notin \Phi$。所以$\frac12\alpha \in \Phi_0$，并有相同的反射。因此$\Phi_0$张成$\mathfrak{a}^*$，并给出相同的$W$。由第一部分，它是有限的，$s_\alpha$保持它不变，其中的数都是整数。若$\alpha$和$c\alpha$都在$\Phi_0$中，则$c = \pm1$。

*第三部分，像为$W$。* $N_K(\mathfrak{a})$的作用的核是$Z_K(\mathfrak{a})$，而像包含所有$s_\alpha$。我们要证明，每个$k \in N_K(\mathfrak{a})$的像$w$都属于$W$。它置换$\Phi$，因而置换$\mathfrak{a}$中$\Phi_0$的室。群$W$在室上的作用是传递的（见@thm:wgrp-regular）。因此可以用$k_\alpha$中的元素乘$k$，并假定$w$保持一个室$\mathfrak{a}^+$不变。我们来证明这时$w = 1$。集合$\Phi$有限且张成$\mathfrak{a}^*$，所以$w$的阶有限，设为$r$。取凸锥$\mathfrak{a}^+$中的点$H$。则$H_0 = \sum_{j = 1}^r w^jH$属于$\mathfrak{a}^+$，并且$\operatorname{Ad}(k)H_0 = H_0$。

*环面。* 空间$\mathfrak{u} = \mathfrak{k} \oplus i\mathfrak{p}$是$\mathfrak{g}_{\mathbb{C}}$中的实李代数，且$\kappa$在其上为负定。设$U$为$\operatorname{Aut}(\mathfrak{u})$的恒等分支。它是正交群的闭子群，因此是紧的，其李代数为$\operatorname{ad}\mathfrak{u}$。连通群$\operatorname{Ad}(K)$作用在$\mathfrak{g}_{\mathbb{C}}$上并保持$\mathfrak{u}$，因而通过$U$中的元素作用在$\mathfrak{u}$上。群$\{e^{t\operatorname{ad} iH_0}\}$在$U$中的闭包$S$是环面，且$\operatorname{Ad}(k)$与它可交换。由@thm:mtor-centralizer，中心化子$Z_U(S)$是连通的。它的李代数是$\operatorname{ad}$，即所有满足$[H_0, X] = 0$的$X \in \mathfrak{u}$所成空间。由于$H_0$是正则的，这个空间是$\mathfrak{m} \oplus i\mathfrak{a}$，且它与$\mathfrak{a}$可交换。所以$Z_U(S)$中的每个元素都固定$i\mathfrak{a}$中每个点。特别地，$w = 1$。
:::

::: corollary cor:ncss-orbits ($\mathfrak{a}$中的轨道) {lean="none: the statement uses the adjoint representation of a Lie group, which Mathlib does not have"}
若$H, H' \in \mathfrak{a}$和$H' = \operatorname{Ad}(k)H$满足$k \in K$，则对某个$w \in W$有$H' = wH$。
:::

::: proof
对$\mathfrak{b} = \operatorname{Ad}(k)\mathfrak{a}$和$Z = H'$应用@lem:ncss-maximum。它给出一个$l \in K$，满足$\operatorname{Ad}(l)H' = H'$和$\operatorname{Ad}(lk)\mathfrak{a} = \mathfrak{a}$。所以$lk \in N_K(\mathfrak{a})$，并且它的作用是把$H$映到$H'$。
:::

::: example ex:ncss-su21 (一个非简化根系)
设$SU(2, 1)$是保持形式$|z_1|^2 + |z_2|^2 - |z_3|^2$、行列式为$1$的矩阵所构成的群。它的李代数维数为$8$，且$\theta X = -X^*$。空间$\mathfrak{a}$由$H = E_{13} + E_{31}$张成。限制根为$\pm\lambda$和$\pm2\lambda$，其中$\lambda(H) = 1$。它们的重数分别是$m_\lambda = 2$和$m_{2\lambda} = 1$，而$\mathfrak{m}$是形如$i\operatorname{diag}(s, -2s, s)$的矩阵所构成的直线。计数为$8 = 1 + 1 + 2(2 + 1)$。根向量在@exr:ncss-roots-su21中。实秩为$1$，并且$W = \{1, -1\}$。
:::

::: example ex:ncss-lorentz (洛伦兹群)
设$SO(1, n)_0$是保持形式$x_0^2 - x_1^2 - \dots - x_n^2$的群的恒等分支，其中$n \ge 2$（@ex:gsub-lorentz）。这里$\mathfrak{p}$由满足$v \in \mathbb{R}^n$的矩阵$\begin{pmatrix} 0 & v^T \\ v & 0 \end{pmatrix}$组成。其中两个矩阵仅在对应向量平行时可交换，所以实秩为$1$。$K = SO(n)$中的旋转在直线$\mathfrak{a}$上传递作用。只有一个正的限制根，重数为$n - 1$。对$SO(1, 3)_0$，计数为$6 = 1 + 1 + 2 \cdot 2$，其中沿加速方向的旋转作为$\mathfrak{m}$出现。
:::

从此以后，我们在$\mathfrak{a}$中取一个室$\mathfrak{a}^+$（见@fig:ncss-restricted）。设$\Phi^+$是在该室上为正的根的集合，并设$\{\alpha_1, \dots, \alpha_r\}$是$\Phi_0$关于这个室的基。则$\overline{\mathfrak{a}^+} = \{H : \alpha_i(H) \ge 0 \text{ for all } i\}$。设$\mathfrak{n} = \bigoplus_{\alpha \in \Phi^+} \mathfrak{g}_\alpha$和$\rho = \frac12\sum_{\alpha \in \Phi^+} m_\alpha\alpha$。于是$2\rho(H)$是$\operatorname{ad} H$在$\mathfrak{n}$上的迹。若$\mathfrak{a} = 0$，则$\Phi$为空集，$W = 1$，$\mathfrak{n} = 0$，$\mathfrak{a}^+ = \{0\}$。

::: figure fig:ncss-restricted {fig=g12-ncss-restricted width=1.0}
$SL(3, \mathbb{R})$、$SU(2, 1)$和$SU(3, 2)$的限制根，各标出其重数。一个室$\mathfrak{a}^+$被涂上阴影。中间的图是一条半直线。
:::

::: check chk:ncss-restricted
1. 求$SL(2, \mathbb{R})$和$SL(3, \mathbb{R})$的$\mathfrak{a}$、$W$和$\rho$。
2. 是否存在一个实秩为$1$且具有$m_\alpha = 5$和$2\alpha \notin \Phi$的李代数？
:::
