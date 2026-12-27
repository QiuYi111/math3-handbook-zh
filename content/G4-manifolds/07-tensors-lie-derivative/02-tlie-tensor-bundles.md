---
title: 张量丛
---

余矢量取一个切向量并返回一个数，且是线性的。内积取两个向量，并对每个向量都是线性的。本节收集在$k$向量上对每个向量都呈线性的函数，这些函数构成$M$上的向量丛，并将张量场定义为这些丛的截面。

## 向量空间上的协变张量

设$V$是$n$维实向量空间。$V$上阶数为$k$的**协变张量**，或称协变$k$-张量，是多线性函数$A \colon V^k \to \mathbb{R}$（@def:wedge-multilinear）。$V$上的协变$k$-张量构成向量空间$T^k(V^*)$。$1$-张量就是余向量，所以$T^1(V^*) = V^*$；$2$-张量就是双线性形式（@def:form-bilinear）。记$T^0(V^*) = \mathbb{R}$。

$A \in T^k(V^*)$与$B \in T^l(V^*)$的张量积是$(k + l)$阶张量
$$ (A \otimes B)(v_1, \dots, v_{k + l}) = A(v_1, \dots, v_k) \, B(v_{k + 1}, \dots, v_{k + l}) . $$
它在$(A, B)$上是双线性的，并且是结合的。设$V$的一个基为$e_1, \dots, e_n$，其对偶基为$\varepsilon^1, \dots, \varepsilon^n$。一个$k$-张量$A$由其分量$A_{i_1 \dots i_k} = A(e_{i_1}, \dots, e_{i_k})$唯一确定，因为$A$是多重线性的，且
$$ A = \sum_{i_1, \dots, i_k} A_{i_1 \dots i_k} \, \varepsilon^{i_1} \otimes \dots \otimes \varepsilon^{i_k} . $$ {#eq:tlie-tensor-basis}
两边在每一组基向量$(e_{j_1}, \dots, e_{j_k})$上都取相同的值，因为$\varepsilon^i(e_j) = \delta^i_j$。所以那$n^k$个张量$\varepsilon^{i_1} \otimes \dots \otimes \varepsilon^{i_k}$张成$T^k(V^*)$。它们在基向量组上的取值表明它们线性无关，因此它们是一组基，从而$\dim T^k(V^*) = n^k$。由@thm:tp-basis，$T^k(V^*)$是$k$个因子的张量积$V^* \otimes \dots \otimes V^*$。

一个$k$-张量在交换其两个参数时保持不变，则称为对称张量。对于$k = 2$，在基（@def:form-matrix）下，$A$的矩阵是$(A_{ij})$，而$A$是对称张量当且仅当该矩阵是对称的。两个余向量的对称积是相应的对称张量。
$$ \alpha \beta = \tfrac{1}{2} (\alpha \otimes \beta + \beta \otimes \alpha) , \qquad \alpha^2 = \alpha\alpha = \alpha \otimes \alpha . $$ {#eq:tlie-symmetric-product}
一个对称的$2$-张量是$A = \sum_{i, j} A_{ij} \, \varepsilon^i \varepsilon^j$，$\varepsilon^i \varepsilon^j$与$i \le j$的乘积构成对称$2$-张量的一组基，这些张量的维数为$n(n + 1)/2$。在这一记号下，$\mathbb{R}^2$的点积为$dx^2 + dy^2$，G3的首基本形式$E \, du^2 + 2F \, du \, dv + G \, dv^2$是在每一点处的一个对称$2$-张量。

当基底变为$\tilde{e}_j = \sum_i P^i_j e_i$时，坐标发生变化为
$$ \tilde{A}_{j_1 \dots j_k} = A(\tilde{e}_{j_1}, \dots, \tilde{e}_{j_k}) = \sum_{i_1, \dots, i_k} A_{i_1 \dots i_k} \, P^{i_1}_{j_1} \cdots P^{i_k}_{j_k} , $$ {#eq:tlie-tensor-change}
由多重线性可知。对于$k = 2$，这是$\tilde{A} = P^{\mathsf T} A P$，即双线性型矩阵的规则。

## 张量的束

设$M$是光滑$n$维流形。对每个切空间施行这一构造。$M$上协变$k$-张量的**张量丛**就是
$$ T^k T^*M = \bigsqcup_{p \in M} T^k(T_p^*M) , $$
该投影把$T_pM$上的张量映到$p$。坐标卡$(U, (x^i))$给出$T_pM$的基$\partial/\partial x^i|_p$，从而给出每个张量在$p$处的分量。其自然坐标卡把$p$处的张量$A$映到$(x^1(p), \dots, x^n(p))$，并把$n^k$个分量记为$A_{i_1 \dots i_k}$。下一个命题就是两个坐标卡的基之间的@eq:tlie-tensor-change。

::: proposition prop:tlie-change-of-components (组件变换) {lean="none: this library has not stated it yet"}
设$(U, (x^i))$和$(\tilde{U}, (\tilde{x}^j))$为$M$的坐标图，设$A$为在$p \in U \cap \tilde{U}$处的协变$k$型张量。其在两个坐标图中的分量之间满足关系
$$ \tilde{A}_{j_1 \dots j_k} = \sum_{i_1, \dots, i_k} A_{i_1 \dots i_k} \, \frac{\partial x^{i_1}}{\partial \tilde{x}^{j_1}}(p) \cdots \frac{\partial x^{i_k}}{\partial \tilde{x}^{j_k}}(p) . $$ {#eq:tlie-change-of-components}
对于$k = 2$而言，它读作$\tilde{A} = J^{\mathsf T} A J$，其中$J$是元素为$J^i_j = \partial x^i/\partial \tilde{x}^j(p)$的矩阵。
:::

::: proof
由@prop:tgt-change-of-coordinates交换图表的角色得，$\partial/\partial \tilde{x}^j|_p = \sum_i (\partial x^i/\partial \tilde{x}^j)(p) \, \partial/\partial x^i|_p$。因此，@eq:tlie-tensor-change的矩阵$P$的元素为$P^i_j = \partial x^i/\partial \tilde{x}^j(p)$，即$J$。
:::

对于$k = 1$，这是余向量的规则@eq:tgt-covector-change，从另一边读取。$J$的各个分量是$p$的光滑函数，且$J$可逆，其逆为$(\partial \tilde{x}^j/\partial x^i)$。因此，分量的变化是$\mathbb{R}^{n^k}$的一族光滑的可逆线性映射：它是$T^*M$的过渡函数的张量幂$(J^{\mathsf T}) \otimes \dots \otimes (J^{\mathsf T})$。这些映射满足上同调条件，所以根据@thm:vbd-cocycle和@sec:vbd-constructions，$T^kT^*M$是一个秩为$n^k$的向量丛，即张量幂$T^*M \otimes \dots \otimes T^*M$。对称张量构成一个子丛，因为分量变化保持对称性。其秩为$\binom{n + k - 1}{k}$，即$n(n + 1)/2$对于$k = 2$而言。

::: definition def:tlie-tensor-field (张量场)
$M$上的$k$阶共变**张量场**是$T^kT^*M$的一个截面$A$：它给每个点$p$指定$T_pM$上的一个$k$-张量$A_p$。如果作为映射$M \to T^kT^*M$是光滑的，它就是光滑的；如果每个$A_p$都是对称的，它就是对称的。
:::

::: lean def:tlie-tensor-field
:::

在图表中，张量场是
$$ A = \sum_{i_1, \dots, i_k} A_{i_1 \dots i_k} \, dx^{i_1} \otimes \dots \otimes dx^{i_k} , \qquad A_{i_1 \dots i_k} = A\Big( \frac{\partial}{\partial x^{i_1}}, \dots, \frac{\partial}{\partial x^{i_k}} \Big) , $$ {#eq:tlie-tensor-components}
且$A$在每个坐标图下都是光滑的，当且仅当其分量函数在该坐标图下是光滑的。一个$1$-张量场是一个余向量场，一个$0$-张量场是一个函数。

一个张量场和$k$个向量场构成一个函数$A(X_1, \dots, X_k)$，该函数在$p$处取值为$A_p(X_{1,p}, \dots, X_{k,p})$。如果$A$和$X_i$是光滑的，则这个函数也是光滑的，因为在局部坐标系中它是$\sum A_{i_1 \dots i_k} X_1^{i_1} \cdots X_k^{i_k}$。反之，如果对所有光滑的向量场$X_i$，函数$A(X_1, \dots, X_k)$都是光滑的，那么$A$就是光滑的。为了说明这一点，在一个坐标图中的点$p$附近，令$\psi$是一个在$p$附近为$1$且在坐标图内有支撑的光滑函数（@prop:pou-cutoff）。向量场$\psi \, \partial/\partial x^i$通过$0$延拓为定义在整个$M$上的光滑向量场，而在$p$附近，函数$A(\psi \, \partial/\partial x^{i_1}, \dots)$的分量是$A_{i_1 \dots i_k}$。

函数$A(X_1, \dots, X_k)$在每个域$C^\infty(M)$上是线性的：$A(\dots, fX_i, \dots) = f A(\dots, X_i, \dots)$，因为其在$p$处的值仅依赖于$p$处的向量。括号不满足这一条件，因为$[X, fY] = f[X, Y] + (Xf) Y$由导数规则得出。所以映射$(X, Y) \mapsto \omega([X, Y])$不是张量场，除非$\omega = 0$。

## 拉回张量场

设$F \colon M \to N$为一个光滑映射，设$A$为定义在$N$上的协变$k$阶张量场。其拉回是定义在$M$上的张量场，具有
$$ (F^*A)_p(v_1, \dots, v_k) = A_{F(p)}\big( dF_p(v_1), \dots, dF_p(v_k) \big) . $$ {#eq:tlie-pullback-tensor}
对于$k = 1$来说，这是@eq:tlie-pullback-covector。定义给出了$F^*(A \otimes B) = F^*A \otimes F^*B$和$F^*(hA) = (h \circ F) \, F^*A$。在@eq:tlie-pullback-rules的作用下，坐标中的拉回是一个代换：将$y^j$替换为$F^j(\mathbf{x})$，并将每个$dy^j$替换为$\sum_i (\partial F^j/\partial x^i) \, dx^i$，然后展开相乘。因此，当$A$是光滑时，$F^*A$也是光滑的。对于$k = 2$，$F^*A$的矩阵是$DF^{\mathsf T} \, (A \circ F) \, DF$，当$F$是坐标变换时，该矩阵是@prop:tlie-change-of-components。

::: example ex:tlie-polar-metric (极坐标中的平面)
设$g = dx^2 + dy^2$在$\mathbb{R}^2$上，且设$P(r, t) = (r\cos t, r\sin t)$如@ex:tlie-polar-pullback所示。在$dx = \cos t \, dr - r\sin t \, dt$和$dy = \sin t \, dr + r\cos t \, dt$下，含$dr \, dt$的项相消，且
$$ P^*g = (\cos t \, dr - r\sin t \, dt)^2 + (\sin t \, dr + r\cos t \, dt)^2 = dr^2 + r^2 \, dt^2 . $$ {#eq:tlie-polar-metric}
矩阵是$\operatorname{diag}(1, r^2)$，它是矩阵$J = DP$的$J^{\mathsf T} J$，其列向量为$(\cos t, \sin t)$和$(-r\sin t, r\cos t)$。
:::

::: check chk:tlie-tensor-bundles
1. $T^3(V^*)$的维度在$\dim V = 2$时是多少？对$\mathbb{R}^3$上的对称$2$阶张量空间的维度是多少？
2. $dx \otimes dy$是否对称？将其表示为一个对称张量与一个在交换其参数时符号改变的张量之和。
3. 由$c(s) = (\cos s, \sin s)$从$\mathbb{R}$到$\mathbb{R}^2$推导。计算$c^*(dx^2 + dy^2)$和$c^*(x \, dx + y \, dy)$。
:::
