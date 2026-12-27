---
title: 实表示与四元数表示
---

$\mathbb{R}^3$的旋转是实矩阵。我们能否选取$\mathbb{C}^2$的一组基，使$SU(2)$的所有元素也都是实矩阵？不能：实的$2 \times 2$矩阵构成的紧群可共轭入$O(2)$，后者的维数为$1$，而$SU(2)$的维数为$3$。对于其他表示，我们使用双线性型。

::: definition def:sutw-type (类型)
设$V$是群$G$的有限维不可约复表示。**自对偶表示的类型**$V$是

- *实型*，若$V$上存在非零的不变对称双线性形式$b \ne 0$；
- *四元数型*，若$V$上存在非零的不变交错双线性形式$b \ne 0$。

如果不存在非零的不变双线性形式$b \ne 0$，那么$V$不是自对偶的，它具有*复*型。
:::

::: lean def:sutw-type
:::

这里$b$是不变的，是指$b(gv, gw) = b(v, w)$。不变的形式$b$等同于$G$-映射$V \to V^*$，$v \mapsto b(v, \cdot)$。对偶表示$V^*$也是不可约的。由@prop:sutw-schur，$b \ne 0$是双射，所以$V \cong V^*$是 [self-dual]{.idx}，且$b$在相差一个常数因子下唯一。形式$b'(v, w) = b(w, v)$也是不变的，所以$b' = cb$，而$b'' = b$给出$c = \pm1$。因此每个$V$恰好有一种类型。

::: proposition prop:sutw-structure (类型的意义) {lean="none: the proof is long and is left to a later pass"}
设$G$为紧致李群，$V$为不可约表示。

1. $V$是实型，当且仅当$V$中存在一组基，使所有$g$都是实矩阵。
2. $V$是四元数型，当且仅当存在反线性映射$J \colon V \to V$（即$J(cv) = \bar cJv$），它与$G$可交换，且$J^2 = -1$。此时$\dim V$是偶数。
:::

::: proof
设$\langle \, , \rangle$为不变标量积，$b \ne 0$为不变双线性形式。定义$J$如下：$b(v, w) = \langle Jv, w \rangle$。由于标量积对第一个变量是反线性的，所以$J(cv) = \bar cJv$。由于两个形式都不变，$J$与$G$可交换。因此$J^2$是线性的$G$-映射，且$J^2 = c$，其中$c \in \mathbb{C}$。设$b(w, v) = \varepsilon b(v, w)$满足$\varepsilon = \pm1$。则
$$ \bar c\,|v|^2 = \langle J(Jv), v \rangle = b(Jv, v) = \varepsilon\,b(v, Jv) = \varepsilon\,|Jv|^2 . $$ {#eq:sutw-structure}
所以$c$是实数，符号为$\varepsilon$。把$b$除以$\sqrt{|c|}$，得到$J^2 = \varepsilon$。

若$\varepsilon = 1$，则$V_{\mathbb{R}} = \{v : Jv = v\}$是$G$保持不变的实空间。每个$v$都按$\frac12(v + Jv) + i\,\frac{1}{2i}(v - Jv)$分解，其中两项$v + Jv$和$\frac1i(v - Jv)$都属于$V_{\mathbb{R}}$，且$V_{\mathbb{R}} \cap iV_{\mathbb{R}} = 0$。因此$V_{\mathbb{R}}$的一组基也是$V$的基，在这组基下所有矩阵都是实矩阵。反之，紧群的实矩阵保持一个实标量积（@thm:lhaa-averaging），它的复双线性延拓是对称且不变的。

若$\varepsilon = -1$，则$J$是第二部分的映射。反之，由满足$J^2 = -1$的$J$得到不变形式$b(v, w) = \langle Jv, w \rangle \ne 0$。它是对称的或交错的，且由@eq:sutw-structure得$\varepsilon = -1$。非退化交错形式只存在于偶数维中。
:::

在第二部分中，$V$是四元数上的向量空间，乘以$j$就是乘以$J$。

::: proposition prop:sutw-types ($SU(2)$和$SO(3)$）{lean="none: 该陈述用到 SU(2) 的表示 V_m"), which this library has not defined yet"}
若$m$是偶数，则$V_m$是实型；若$m$是奇数，则是四元数型。所以$SO(3)$的所有不可约表示都是实型。
:::

::: proof
由@thm:sutw-clebsch-gordan，$V_m$上的形式$b(p, q) = \Omega^m\big( p(z)q(w) \big)$是不变的且不为$0$。交换$z$和$w$会改变$\Omega$的符号。所以$b(q, p) = (-1)^mb(p, q)$。
:::

当$m = 2l$时，空间$V_{2l}$是$\mathcal{H}_l$，实调和多项式构成它的实形式。

## 指示函数

::: theorem thm:sutw-indicator ($\chi(g^2)$的积分) {lean="none: the proof needs the orthogonality of characters for compact groups, which Mathlib does not have"}
设$G$为一个紧致李群，其测度为$dg$，总质量为$1$，设$V$为一个有限维的不可约复表示。则
$$ \int_G \chi_V(g^2) \, dg = \begin{cases} 1 & \text{for the real type,} \\ 0 & \text{for the complex type,} \\ -1 & \text{for the quaternionic type.} \end{cases} $$ {#eq:sutw-indicator}
:::

::: proof
由@eq:sutw-squares$\chi_V(g^2) = \chi_{\operatorname{Sym}^2 V}(g) - \chi_{\Lambda^2 V}(g)$可知。由@eq:lhaa-trace，一个表示的特征的积分，等于其不变向量空间的维数。所以该积分是实数，等于$s - a$，其中$s = \dim(\operatorname{Sym}^2 V)^G$、$a = \dim(\Lambda^2 V)^G$。这是一个实数。由$\chi_{V^*} = \overline{\chi_V}$可知，$V^*$的积分相同。$\operatorname{Sym}^2 V^*$和$\Lambda^2 V^*$的元素是$V$上的对称与反对称双线性形式。由于$b$在相差一个因子的意义下唯一，$V^*$对应的数对$(s, a)$是$(1, 0)$、$(0, 0)$或$(0, 1)$。
:::

该定理包含有限群，其积分是平均值。对于$V_m$，我们有$\chi_m(d(t)^2) = \sum_j e^{2i(m-2j)t}$，而@eq:sutw-integration结合$\sin^2 t = \frac12(1 - \cos 2t)$得到$(-1)^m$，这符合预期。

::: example ex:sutw-types (值 $0$)
所有$V_m$都是自对偶的，所以值$0$需要另一个群。对于$G = U(1)$和$V = \mathbb{C}$，在$e^{it}$的作用下，该积分为$\frac{1}{2\pi}\int_0^{2\pi} e^{2it}dt = 0$。对于$G = SU(3)$和$V = \mathbb{C}^3$，标量$\omega = e^{2\pi i/3}$属于$G$。它把所有双线性形式乘以$\omega^2 \ne 1$，所以没有双线性形式$b \ne 0$是不变的。@fig:sutw-types汇总了这三种情况。
:::

::: figure fig:sutw-types {fig=g12-sutw-types width=1.0}
三种类型及其不变形式、映射$J$、积分值及实例。
:::

::: check chk:sutw-types
1. 维数为$4$的$SU(2)$的表示属于哪种类型？维数为$5$的表示又属于哪种类型？
2. 设$V$是四元数型的。$V \oplus V$是否有一个基，使得所有$g$都是实矩阵？
3. 求每个$k \in \mathbb{Z}$对应的$U(1)$的表示$e^{it} \mapsto e^{ikt}$的类型。
:::
