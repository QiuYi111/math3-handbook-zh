---
title: 根数据
---

在第10.1节中，$SO(4)$和$SO(3) \times SU(2)$的余根是相同的向量，但它们在格中的位置不同。现在我们把格、根和余根合并成一个对象。它只用整数和有限集合来定义。

::: definition def:ccls-root-datum (根数据)
设$X$和$X^\vee$为有限秩的自由阿贝尔群。设$\langle\ , \ \rangle \colon X \times X^\vee \to \mathbb{Z}$为一个双线性映射，使得每个群都是另一个群的对偶。设$\Phi \subseteq X$和$\Phi^\vee \subseteq X^\vee$为有限集合，且存在双射$\alpha \mapsto \alpha^\vee$。则$(X, \Phi, X^\vee, \Phi^\vee)$是一个根datum，当且仅当对所有$\alpha \in \Phi$成立：

1. $\langle\alpha, \alpha^\vee\rangle = 2$;
2. $x \mapsto x - \langle x, \alpha^\vee\rangle\alpha$把$\Phi$映到$\Phi$，$y \mapsto y - \langle\alpha, y\rangle\alpha^\vee$把$\Phi^\vee$映到$\Phi^\vee$；
3. $\Phi$中$\alpha$的有理倍数只有$\pm\alpha$。

设$T$是紧连通李群$G$的一个极大圆。紧群$G$关于$T$的**根数据**是$(X^*(T), \Phi, X_*(T), \Phi^\vee)$，其中$\Phi^\vee$是余根的集合。
:::

::: lean def:ccls-root-datum
:::

从$(X, \Phi, X^\vee, \Phi^\vee)$到$(X_1, \Phi_1, X_1^\vee, \Phi_1^\vee)$的同构，是满足以下条件的群同构$f \colon X^\vee \to X_1^\vee$：设$f_* \colon X \to X_1$是满足$\langle f_*\lambda, f(y)\rangle = \langle\lambda, y\rangle$的映射，则$f_*\Phi = \Phi_1$，且对所有$\alpha \in \Phi$有$f(\alpha^\vee) = (f_*\alpha)^\vee$。

::: proposition prop:ccls-datum-of-group (群的根数据) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
设$G$和$G_1$是紧连通李群，极大圆分别为$T$和$T_1$。

1. $(X^*(T), \Phi, X_*(T), \Phi^\vee)$是一个根数据。
2. 设$\phi \colon G \to G_1$是满足$\phi(T) = T_1$的同构。它在$i\mathfrak{t}$上的导数给出根数据的同构。特别地，根数据在相差一个同构的意义下不依赖于$T$的选取。
:::

::: proof
*第一部分。* 这两个格通过@eq:mtor-lattices互为对偶。余根是余特征，$\alpha(\alpha^\vee) = 2$，而条件2中的反射是$s_\alpha \in W$在$i\mathfrak{t}^*$和$i\mathfrak{t}$上的作用（@thm:mtor-su2-root）。$W$中的元素置换根，因而也置换余根。条件3是@prop:mtor-roots-a9，它对$\alpha \ne \beta$给出$\alpha^\vee \ne \beta^\vee$。

*第二部分。* 映射$d\phi$把$H \mapsto \exp(2\pi iH)$的核映到$T_1$的核，并把根空间映到根空间。余根$\alpha^\vee$是$[\mathfrak{g}_\alpha, \mathfrak{g}_{-\alpha}]$中满足$\alpha(\alpha^\vee) = 2$的元素。所以$d\phi$也保持余根。$G$的两个极大圆是共轭的（@thm:mtor-conjugacy），而共轭是一个同构。
:::

我们需要关于抽象根数据的一个事实。

::: lemma lem:ccls-datum-space (根数据中的根) {lean="none: the proof is long and is left to a later pass"}
设$(X, \Phi, X^\vee, \Phi^\vee)$是一个根数据，且$\Phi \ne \emptyset$。则$\Phi$是它在实张成空间$E$中的一个根系，而$\langle\beta, \alpha^\vee\rangle$是每个根与每个余根配对得到的整数。空间$V = X^\vee \otimes \mathbb{R}$是$V_0 = \{v : \langle\alpha, v\rangle = 0 \text{ for all } \alpha \in \Phi\}$与$\Phi^\vee$的张成空间$V_1$的直和。
:::

::: proof
反射$s_\alpha$将$E$映射到自身，并置换有限集合$\Phi$，该集合张成$E$。因此它们生成一个有限群。在这个群上的标量积的平均值是定义在$E$上的一个标量积，且所有$s_\alpha$都保持它。由于$s_\alpha\alpha = -\alpha$和$s_\alpha$在某个超平面上的作用是恒等变换，因此它是正交反射。所以$\langle\beta, \alpha^\vee\rangle = 2(\beta, \alpha)/(\alpha, \alpha)$，且$\Phi$是一个根系（@def:rsys-root-system）。

对基$\{\alpha_1, \dots, \alpha_\ell\}$，矩阵$(\langle\alpha_i, \alpha_j^\vee\rangle)$的行列式$\ne 0$（@prop:dynk-det）。所以$\dim V_1 \ge \dim E$。在$E$上，函数$\langle\,\cdot\,, \alpha^\vee\rangle$决定$\alpha$，所以$\Phi^\vee$也满足条件3。因此我们可以交换$\Phi$和$\Phi^\vee$，得到$\dim V_1 = \dim E$。所以$\alpha_1^\vee, \dots, \alpha_\ell^\vee$是$V_1$的一组基。由同样的行列式可知，$V_0 \cap V_1$的元素是$0$。并且$\dim V_0 = \dim V - \dim E$。
:::

::: pitfall pit:ccls-coroots-needed (根不能决定余根。)
对半单群，格$X$连同根就决定了根数据。一般情形下则不然。$U(2)$的根是$\alpha = (1, -1) \in \mathbb{Z}^2$，$SO(3) \times U(1)$的根是$(1, 0) \in \mathbb{Z}^2$。两种情况下，$\alpha$都是$X$的一组基中的元素，所以格的同构把一对$(X, \Phi)$互相映过去。但$U(2)$的余根是$(1, -1)$，它是$X^\vee$的一组基中的元素；而$SO(3) \times U(1)$的余根是$(2, 0)$，它就不是。
:::

## 经典群与对偶性

对于经典群，格是$\mathbb{Z}^n$，但$SU(n)$除外。表中结论由@prop:mtor-classical和@ex:ccls-classical-pi1得出，其中$j < k$。

| 群 | $X$ | 根 | $X^\vee$ | 余根 |
|---|---|---|---|---|
| $U(n)$ | $\mathbb{Z}^n$ | $\pm(\mathbf{e}_j - \mathbf{e}_k)$ | $\mathbb{Z}^n$ | $\pm(\mathbf{e}_j - \mathbf{e}_k)$ |
| $SU(n)$ | $\mathbb{Z}^n/\mathbb{Z}(1, \dots, 1)$ | $\pm(\mathbf{e}_j - \mathbf{e}_k)$ | $\{m \in \mathbb{Z}^n : \sum m_j = 0\}$ | $\pm(\mathbf{e}_j - \mathbf{e}_k)$ |
| $SO(2n + 1)$ | $\mathbb{Z}^n$ | $\pm\mathbf{e}_j \pm \mathbf{e}_k$, $\pm\mathbf{e}_j$ | $\mathbb{Z}^n$ | $\pm\mathbf{e}_j \pm \mathbf{e}_k$, $\pm2\mathbf{e}_j$ |
| $Sp(n)$ | $\mathbb{Z}^n$ | $\pm\mathbf{e}_j \pm \mathbf{e}_k$, $\pm2\mathbf{e}_j$ | $\mathbb{Z}^n$ | $\pm\mathbf{e}_j \pm \mathbf{e}_k$, $\pm\mathbf{e}_j$ |
| $SO(2n)$ | $\mathbb{Z}^n$ | $\pm\mathbf{e}_j \pm \mathbf{e}_k$ | $\mathbb{Z}^n$ | $\pm\mathbf{e}_j \pm \mathbf{e}_k$ |

$SO(2n + 1)$与$Sp(n)$的各行只相差两半的交换。根数据的定义一般允许这种交换。

::: definition def:ccls-dual-datum (对偶根数据)
根数据为$(X, \Phi, X^\vee, \Phi^\vee)$的紧群的**对偶数据**是$(X^\vee, \Phi^\vee, X, \Phi)$。
:::

::: lean def:ccls-dual-datum
:::

所以$Sp(n)$的数据是$SO(2n + 1)$的数据的对偶。$U(n)$和$SO(2n)$的数据各自与自身对偶。@fig:ccls-dual展示了$n = 2$的情形。

::: figure fig:ccls-dual {fig=g12-ccls-dual width=1.0}
平面中的根数据，包含$\mathbb{Z}^2$的所有格点。左图：$SO(5)$的根与余根。右图：$Sp(2)$的根与余根。一个群的根是另一个群的余根。
:::

::: proposition prop:ccls-dual-invariants (对偶交换中心与基本群) {lean="none: the proof needs the center and the fundamental group from the roots, which this library has not stated yet"}
设$G$和$G^\vee$是紧连通李群，它们的根数据互为对偶。则$Z(G^\vee) \cong \operatorname{Hom}(\pi_1(G), U(1))$和$Z(G) \cong \operatorname{Hom}(\pi_1(G^\vee), U(1))$。所以$G$单连通当且仅当$G^\vee$的中心是平凡的。
:::

::: proof
由@thm:ccls-center得$Z(G^\vee) \cong \operatorname{Hom}(X^\vee/\mathbb{Z}\Phi^\vee, U(1))$，由@thm:ccls-fundamental-group得$X^\vee/\mathbb{Z}\Phi^\vee \cong \pi_1(G)$。第二个命题正是第一个命题对$G^\vee$的情形。有限生成阿贝尔群$A \ne 0$有一个到$U(1)$的非平凡同态，因为它是循环群的和。
:::

例如，$Sp(n)$单连通，其对偶伙伴$SO(2n + 1)$的中心平凡。群$Sp(2) \cong \mathrm{Spin}(5)$及其对偶伙伴$SO(5)$有相同的李代数。当$n \ge 3$时，对偶双方的李代数不同。

::: check chk:ccls-root-datum
1. 写出$SU(2)$和$SO(3)$的根数据，以及$X = X^\vee = \mathbb{Z}$。它们是互为对偶的吗？
2. 维度为$r$的圆环的根数据是什么？
3. @def:ccls-root-datum的哪个条件排除了$\{\pm1, \pm2\} \subset \mathbb{Z}$这样一个根集？
4. 哪个紧致群的根数据与$SO(3) \times SO(3)$的根数据互为对偶？
:::
