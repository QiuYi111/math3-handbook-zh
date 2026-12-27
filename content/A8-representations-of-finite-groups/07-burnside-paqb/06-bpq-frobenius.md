---
title: 弗罗贝尼乌斯群
---

人物们还证明了关于群结构的第二个定理。在$F_{20}$中，映射$x \mapsto ax$构成一个阶为$4$的子群$H$，而平移$x \mapsto x + b$则用其共轭填充了$F_{20}$的其余部分，即共轭$H$。平移构成一个正规子群。弗罗贝尼乌斯于1901年证明，当某个子群的共轭仅在$1$处相交时，这种情况总是会发生[@frobenius1901]。

## 定义

::: definition def:bpq-frobenius-group (弗罗贝尼乌斯群)
**弗罗贝尼乌斯群**是有限群$G$，它有一个子群$H$，满足$1 \ne H \ne G$，且对每个$g \in G$，若$g \notin H$，则$H \cap gHg^{-1} = 1$。子群$H$称为**弗罗贝尼乌斯补群**。集合
$$ N = \Bigl(G \setminus \bigcup_{g \in G} gHg^{-1}\Bigr) \cup \{1\} $$
是**弗罗贝尼乌斯核**。
:::

::: lean def:bpq-frobenius-group
:::

弗罗贝尼乌斯群来自群作用。设$G$传递地作用在集合$X$上，且$|X| > 1$，即除$1$外的元素都不固定两个点，而除$1$外的某个元素固定一个点。设$H$是$x \in X$的稳定子。对$g \notin H$，群$gHg^{-1}$是$gx \ne x$的稳定子。所以$H \cap gHg^{-1}$固定两个点，因此$1$。于是$G$是弗罗贝尼乌斯群；$N$由$1$和不固定任何点的元素组成。

1. $S_3$作用在三个点上，$H = \langle (1\ 2) \rangle$。核是$A_3$。
2. $A_4$作用在四个点上，$H = \langle (1\ 2\ 3) \rangle$。一个$3$-循环固定一个点，而$(1\ 2)(3\ 4)$不固定任何点。核是$V_4$。
3. 有限域$\mathbb{F}_q$上的映射$x \mapsto ax + b$，其中$a$属于$\mathbb{F}_q^\times$的子群$A \ne 1$。满足$a \ne 1$的映射固定唯一一点$b/(1 - a)$，而满足$b \ne 0$的平移不固定任何点。所以$H = \{x \mapsto ax\}$，核是平移群。当$q = 5$、$A = \mathbb{F}_5^\times$时，它是$F_{20}$。

@fig:bpq-frobenius给出$F_{20}$的弗罗贝尼乌斯群结构。@fig:bpq-a4把$A_4$看作四面体的旋转。这里$H$绕通过一个顶点的轴旋转，核由$1$和绕三条过对边中点的轴的半转组成。

::: figure fig:bpq-frobenius {fig=a8-bpq-frobenius width=0.95}
群$F_{20}$作用在$\mathbb{Z}/5$上。左图：五个点构成的五边形，箭头表示$H$中的映射$x \mapsto 2x$，它固定$0$。$H$的每个共轭固定一个点，而平移不固定任何点。右图：$20$个元素分为$1$、$H$的五个共轭中除$1$外的$3$个元素，以及除$1$外的$4$个平移。当$1$时，平移构成阶为$5$的核$N$。
:::

::: figure fig:bpq-a4 {fig=a8-bpq-a4 width=0.7}
群$A_4$看成正四面体的旋转群。阶为$3$的补群$H$绕通过顶点和对面中心的轴旋转。核$V_4$由$1$和绕三条过对边中点的轴的半转组成。
:::

## 计算核的大小

设$G$是弗罗贝尼乌斯群，补群为$H$，核为$N$，并设$n = [G : H]$。若$g \notin H$，则$gHg^{-1} \cap H = 1 \ne H$，所以$g$不正规化$H$。因此$N_G(H) = H$，$H$有$n$个共轭。其中两个$xHx^{-1} \ne yHy^{-1}$只交于$1$，因为$y^{-1}x \notin H$。所以这些共轭共含有$n(|H| - 1)$个非$1$的元素，且
$$ |N| = |G| - n(|H| - 1) = n . $$
所以 $|N||H| = |G|$，以及 $N \cap H = 1$。但尚不清楚 $N$是否对乘积封闭。

::: theorem thm:bpq-frobenius-kernel (弗罗贝尼乌斯定理) {lean="none: Frobenius's theorem on the kernel is not in Mathlib, and its proof by characters is long and left to a later pass"}
Frobenius 群$G$关于补群$H$的核$N$是正规子群，并满足$G = NH$和$N \cap H = 1$。
:::

::: proof
首先，设$\beta$是定义在$H$上的类函数，并通过@def:indr-induced-character计算$\operatorname{Ind}_H^G\beta$。设$h \in H$且满足$h \ne 1$。若$x^{-1}hx \in H$，则$x^{-1}hx \in H \cap x^{-1}Hx$不是$1$，因此$x \in H$。所以求和遍历$x \in H$，每一项为$\beta(h)$，且$\operatorname{Ind}_H^G\beta(h) = \beta(h)$。$N$中的元素$g \ne 1$在$H$中没有共轭，因此$\operatorname{Ind}_H^G\beta(g) = 0$。

设 $\psi \in \operatorname{Irr}(H)$，并定义
$$ \theta = \operatorname{Ind}_H^G\bigl(\psi - \psi(1)1_H\bigr) + \psi(1)1_G . $$
这是一个由@thm:indr-induced-character构成的特征差。在$1$处，其值为$n \cdot 0 + \psi(1) = \psi(1)$。在$h \in H$处，当有$h \ne 1$时，其值为$\psi(h) - \psi(1) + \psi(1) = \psi(h)$。在$N$处，其值为$\psi(1)$。除$1$外，每个元素都位于$N$或$H$的一个共轭类中。在$N$上，$|\theta|^2$的和为$n\psi(1)^2$。在$H$的每一个共轭类上，不包含$1$时，其值为$|H| - \psi(1)^2$，因为$\langle \psi, \psi \rangle = 1$。所以
$$ \sum_{g \in G} |\theta(g)|^2 = n\psi(1)^2 + n\bigl(|H| - \psi(1)^2\bigr) = |G| , $$
且 $\langle \theta, \theta \rangle = 1$。由于 $\theta(1) > 0$，$\theta$由 @prop:chor-virtual-irreducible不可约。称其为 $\theta_\psi$。

设 $K$ 为 $\theta_\psi$ 核的交集，由 @prop:ctab-kernel 知其为正规子群。每个 $\theta_\psi$ 关于 $N$ 是 $\theta_\psi(1)$，因此是 $N \subseteq K$。设 $g \notin N$，使得 $g$ 与某个 $h \in H$ 共轭，且满足 $h \ne 1$。若对所有 $\psi \in \operatorname{Irr}(H)$ 都有 $\psi(h) = \psi(1)$，则表 $H$ 中 $h$ 与 $1$ 的列给出 $\sum_\psi \psi(1)\psi(h) = |H| \ne 0$，与 @thm:ctab-column-orthogonality 矛盾。因此存在某个 $\psi$ 使得 $\theta_\psi(h) \ne \theta_\psi(1)$，且 $g \notin K$。故有 $N = K$。最后由 $N \cap H = 1$ 得 $|NH| = |N||H| = |G|$，因此 $G = NH$。
:::

**Frobenius核** 是一个正规子群，其补为$H$。对于$F_{20}$，设$\psi$为$H \cong C_4$的特征，具有$\psi(x \mapsto 2x) = i$。在$1$、$x + 1$、$4x$、$2x$和$3x$类上，各类大小为$1, 4, 5, 5, 5$，特征$\theta_\psi$取值为$1, 1, -1, i, -i$。其范数为$(1 + 4 + 5 + 5 + 5)/20 = 1$。它是第五章中的线性特征$\chi_1$，其核是平移群。

字符 $\theta_\psi$ 属于 $\psi(1)$ 在 $N$ 中，因此它们来源于 $G/N \cong H$。$G$ 的其他字符还需要进一步研究。考虑 $\mathbb{F}_7$ 上的映射 $x \mapsto ax + b$ 与 $a \in \{1, 2, 4\}$ 的作用，这是一个阶为 $21$ 的弗罗贝尼乌斯群，作用于 $|H| = 3$。$H$ 的 $7$ 共轭包含除 $1$ 外的 $7 \cdot 2 = 14$ 元素，而核包含其余的 $21 - 14 = 7$ 元素。该群有 $5$ 个共轭类：$\{1\}$、两个 $3$ 的平移类，以及 $a = 2$ 上的 $7$ 映射和 $a = 4$ 上的 $7$ 映射。三个 $\theta_\psi$ 是线性的。其余两个特征的度数平方和为 $21 - 3 = 18$，且每个度数均能被 $21$ 整除以 @thm:bpq-degree-divides。因此，这两个特征的度数均为 $3$。

证明从未直接表明两个$N$中的元素的乘积属于$N$。它通过求$N$作为特征的核的交集来得到结果。$H$的共轭条件通过$\theta_\psi$的范数体现出来。尚无不使用特征的弗罗贝尼乌斯定理的证明。仅使用群论的证明仅涵盖特殊情况，例如可解补群或偶数阶补群。

::: check chk:bpq-frobenius
1. 证明$D_5$是一个弗罗贝尼乌斯群，其中反射生成$H$。它的核是什么？
2. $S_4$作用于四个点，是否是一个弗罗贝尼乌斯群，具有$H = S_3$？
3. 对于$A_4$与$H = \langle (1\ 2\ 3) \rangle$，计算$\theta_\psi$的值，适用于$\psi((1\ 2\ 3)) = \omega$。
:::
