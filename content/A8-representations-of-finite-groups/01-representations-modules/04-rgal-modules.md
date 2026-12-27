---
title: 表示是模
---

A6 表明，群代数 $k[G]$ 上的模是一个带有 $G$ 的线性作用的向量空间（A6, @prop:lmod-group-action）。因此，上一节中的每一个概念在模的语言中都有相应的名称，而 A6 的定理也适用于表示。

::: theorem thm:rgal-modules (表示与模)
设$G$是一个有限群，$k$是一个域。

1. 表示$(V, \rho)$是$G$在$k$上的表示，它等同于一个左$k[G]$-模$V$，其中$\bigl(\sum_g a_g g\bigr)v = \sum_g a_g \rho(g)v$。
2. 等变映射$V \to W$就是$k[G]$-模的同态，等价表示就是同构的模。
3. $V$的子表示是子模，不可约表示是简单模。
4. 正则表示就是模 $k[G]$ 本身。
:::

::: proof
第一部分是 A6，@prop:lmod-group-action。第二部分，一个模同态 $f$满足 $f(av) = af(v)$对 $a \in k$，因此它是线性的，且 $f(gv) = gf(v)$，因此它是缠结算子。反之，一个线性 $f$满足 $f\rho(g) = \sigma(g)f$也满足 $f\bigl(\sum a_g \rho(g)v\bigr) = \sum a_g \sigma(g)f(v)$。模的同构是双射同态，即等价关系。第三部分，一个子空间在所有 $k[G]$下封闭，当且仅当它在每一个 $\rho(g)$下封闭，因为 $k[G]$中的元素是 $g$的线性组合。简单模是指非零模，其子模仅有 $0$和自身，这正是不可约表示的定义。第四部分成立，因为 $\rho_{\mathrm{reg}}(g)$是 $g$在 $k[G]$中左乘。
:::

::: lean thm:rgal-modules
:::

@fig:rgal-dictionary将两种语言并列呈现。直和也相匹配：$\rho \oplus \sigma$通过块对角矩阵作用于$V \oplus W$，这是模的直和。

::: figure fig:rgal-dictionary {fig=a8-rgal-dictionary width=0.95}
@thm:rgal-modules词典。左侧列出了表示的术语：表示、缠结算子、等价、子表示、不可约表示、直和、正则表示。右侧列出了$k[G]$-模的术语：模、同态、同构、子模、简单模、直和、模$k[G]$。
:::

## 舒尔引理

A6 证明了模上的舒尔引理（A6，@thm:ssm-schur）。根据词典可知，两个不可约表示之间的缠结算子要么是$0$，要么是等价映射。在$\mathbb{C}$上它有更进一步的结论（A6，@prop:ssm-schur-closed）：如果$V$是不可约的，则每一个缠结算子$f: V \to V$都是一个标量$\lambda I$。以下是简短的证明：映射$f$有一个特征值$\lambda$，因为$\mathbb{C}$是代数闭域。于是$f - \lambda I$是一个具有非零核的缠结算子，其核是一个子表示，因此核是$V$，且$f = \lambda I$成立。

::: theorem thm:rgal-abelian-degree-one (阿贝尔群)
设$G$是一个有限阿贝尔群。$G$在$\mathbb{C}$上的每一个不可约表示的度数为$1$。
:::

::: proof
设$V$不可约且$h \in G$。由于对所有$g$都有$hg = gh$，映射$\rho(h)$满足$\rho(h)\rho(g) = \rho(g)\rho(h)$，因此它是缠结算子$V \to V$。由舒尔引理可知$\rho(h)$是标量。所以$V$的每一个子空间都是子表示，而由于$V$不可约，故$\dim V = 1$。
:::

::: lean thm:rgal-abelian-degree-one
:::

同样的论证应用于中心$Z(G)$，可得对每一群都成立一个事实。

::: corollary cor:rgal-center-scalar (中心按标量作用)
设$V$是$G$在$\mathbb{C}$上的不可约表示。中心$Z(G)$中的每一个元素$z$在$V$上按标量作用。
:::

::: proof
因为$z$与每一个$g$可交换，映射$\rho(z)$是缠结算子$V \to V$，舒尔引理使其成为一个标量。
:::

::: lean cor:rgal-center-scalar
:::

在$Q_8$中，元素$-1$是中心元，它在度数为$2$的表示中表现为$-I$。在$D_4$中，元素$r^2$是中心元，它在正方形上的作用为$-I$。这两个表示在$\mathbb{C}$上都是不可约的（@exr:rgal-q8-check和@sec:rgal-small）。

这个域很重要。绕$120^\circ$的旋转在$\mathbb{R}^2$上给出$C_3$的一个表示。它在$\mathbb{R}$上不可约，因为旋转没有实特征向量，且它的度为$2$。该旋转与整个群可交换，但它是数乘算子。在$\mathbb{R}$上，没有特征值来启动舒尔引理的证明。在$\mathbb{C}$上，平面分解为两条直线，生成元在这两条直线上分别作用为$\omega$和$\omega^2$。

::: check chk:rgal-modules
1. 设 $V$是 $k[G]$-模。证明 $v \mapsto (\sum_g g)v$是缠结算子 $V \to V$。
2. $Z(S_3)$是否在三角形的平面上按标量作用？$Z(S_3)$是什么？
3. 找出 $\mathbb{C}^2$ 的一个基，使得绕 $90^\circ$ 的旋转在这个基下是对角的。
:::
