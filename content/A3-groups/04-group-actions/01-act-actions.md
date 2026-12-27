---
title: 作用
---

立方体的旋转会移动它的面、顶点和棱。正方形的对称会移动它的顶点。可逆矩阵会移动向量$\mathbb{R}^n$。在每种情况下，群的元素会移动一个集合中的点，而两个移动依次进行会得到乘积的移动。这就是一个作用。

## 作用于集合的群

::: definition def:act-action (行动)
设$G$为一个群，$X$为一个集合。$G$在$X$上的一个**作用**是映射$G \times X \to X$，记作$(g, x) \mapsto g \cdot x$，使得对所有$x \in X$和$g, h \in G$成立：

1. $e \cdot x = x$;
2. $g \cdot (h \cdot x) = (gh) \cdot x$.

然后我们说 $G$作用于 $X$。
:::

第二条规则说明：先作用$h$，再作用$g$，等同于作用$gh$，从右到左读取，与书中其他地方一致。当作用明确时，我们写$gx$表示$g \cdot x$。

::: example ex:act-examples (作用)
1. $S_n$按$\sigma \cdot i = \sigma(i)$作用于$\{1, 2, \dots, n\}$。规则成立，因为$\sigma(\tau(i)) = (\sigma\tau)(i)$。同样，$S_X$作用于任意集合$X$。
2. $D_n$作用于正$n$边形的$n$个顶点上，也作用于它的$n$条边上以及平面上。
3. $\mathrm{GL}_n(\mathbb{R})$按$A \cdot \mathbf{v} = A\mathbf{v}$作用于$\mathbb{R}^n$。第二条规则是$A(B\mathbf{v}) = (AB)\mathbf{v}$，即矩阵乘法的结合律。
4. 群$G$通过左乘作用于自身，$g \cdot x = gx$。第二条规则是结合律。
5. 群$G$通过共轭作用于自身，$g \cdot x = gxg^{-1}$。这里$e \cdot x = x$，且$g \cdot (h \cdot x) = g(hxh^{-1})g^{-1} = (gh)x(gh)^{-1}$。
6. 设$H$是$G$的子群。那么$G$按$g \cdot aH = gaH$作用于$H$的左陪集集合。这条规则是良定义的：若$aH = bH$，则对某个$h \in H$有$b = ah$，所以$gbH = gahH = gaH$。
7. 立方体的24种旋转作用于其6个面、8个顶点、12条棱以及4条长对角线（连接两个相对顶点的直线）上。
8. 每个群都按$g \cdot x = x$作用于任意集合。这是平凡作用。
:::

::: pitfall pit:act-right-multiplication (右乘)
规则$g \cdot x = xg$不是$G$在自身上的作用，除非$G$是阿贝尔群。它给出$g \cdot (h \cdot x) = xhg$，而$(gh) \cdot x = xgh$。规则$g \cdot x = xg^{-1}$是一个作用，因为$xh^{-1}g^{-1} = x(gh)^{-1}$。
:::

## 一个作用是同态

固定$g$，考虑映射$x \mapsto g \cdot x$在$X$上的作用。用$g^{-1}$作用可以撤销它，因为$g^{-1} \cdot (g \cdot x) = e \cdot x = x$。所以$G$的每个元素都给出$X$的一个置换，即对称群$S_X$中的一个元素（@def:grp-symmetric-group）。

::: proposition prop:act-action-hom (作用与同态)
设$G$作用于$X$。对$g \in G$，设$\sigma_g : X \to X$是映射$\sigma_g(x) = g \cdot x$。那么：

1. 每一个$\sigma_g$都是双射，其反函数为$\sigma_{g^{-1}}$；
2. 映射$g \mapsto \sigma_g$是同态$G \to S_X$。

反之，一个同态 $\rho : G \to S_X$ 给出一个作用 $g \cdot x = \rho(g)(x)$。
:::

::: proof
1. $\sigma_{g^{-1}}(\sigma_g(x)) = g^{-1} \cdot (g \cdot x) = (g^{-1}g) \cdot x = x$，同样地 $\sigma_g(\sigma_{g^{-1}}(x)) = x$。
2. $\sigma_{gh}(x) = (gh) \cdot x = g \cdot (h \cdot x) = \sigma_g(\sigma_h(x))$，所以 $\sigma_{gh} = \sigma_g \sigma_h$。

反过来，由@prop:hom-basic知$\rho(e)$是$S_X$的单位元，而$\rho(gh) = \rho(g)\rho(h)$是作用的第二条规则。
:::

所以，一旦把点编号，$G$在$n$个点组成的集合上的作用就等同于一个同态$G \to S_n$。这个同态的核是固定每个点的那些元素组成的集合。

::: definition def:act-faithful (忠实作用)
$G$在$X$上的作用的核，是所有对每个$x \in X$都满足$g \cdot x = x$的$g \in G$组成的集合。当核是$\{e\}$时，这个作用是**忠实**的，即$G$中不同的元素以不同的方式作用在$X$上。
:::

这个核是同态$G \to S_X$的核，所以是$G$的正规子群（@prop:hom-kernel-normal）。由第一同构定理（@thm:hom-first-isomorphism），$G$除以这个核，同构于$S_X$的一个子群。忠实作用使$G$本身同构于$X$的一个置换群。

::: example ex:act-kernels (作用的核)
1. $D_n$在$n$边形的顶点上的作用是忠实的：固定每个顶点的对称变换都是恒等变换。
2. $\mathrm{GL}_n(\mathbb{R})$在$\mathbb{R}^n$上的作用是忠实的：对所有$j$都有$A\mathbf{e}_j = \mathbf{e}_j$，就说明$A = I$。
3. $G$通过共轭作用在自身上，其核是所有满足对一切$x$都有$gxg^{-1} = x$的元素$g$，即中心$Z(G)$。这个作用忠实当且仅当$Z(G) = \{e\}$，$S_3$就是如此。
4. $\mathrm{GL}_2(\mathbb{R})$也作用于$\mathbb{R}^2$中过原点的直线集合上。它的核是所有满足$c \neq 0$的矩阵$cI$的集合，因为保持每条直线不变的矩阵，会让每个非零向量都成为其特征向量。
:::

::: check chk:act-actions
1. $g \cdot x = g^{-1}x$是否定义了$G$在自身上的作用？
2. 群$\mathbb{Z}$通过$k \cdot x = x + k$作用于$\mathbb{R}$。验证这两条规则，并求出核。
3. 写出正方形顶点上作用的同态$D_4 \to S_4$在元素$r$和$s$处的取值。
4. 求$D_4$在正方形两条对角线上的作用的核。
:::
