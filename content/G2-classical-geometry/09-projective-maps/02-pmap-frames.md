---
title: 射影标架与基本定理
---

$F^{n+1}$上的线性映射由$n + 1$个基向量的像唯一确定。射影映射只“看得见”点$[v_i]$，看不见向量，所以还需要再多一个点。

::: definition def:pmap-frame (射影标架)
$\mathbf{P}^n(F)$的一个**射影标架**是由$n + 2$个点组成的列表，其中任意$n + 1$个点都由线性无关的向量张成。在$\mathbf{P}^2(F)$中，一个标架是四个点组成的列表，其中没有三个点共线。标准标架是$[e_1], \dots, [e_{n+1}], [e_1 + \dots + e_{n+1}]$。
:::

::: lean def:pmap-frame
:::

::: theorem thm:pmap-frame (标架确定射影映射) {lean="none: the proof is long and is left to a later pass"}
设$P_1, \dots, P_{n+2}$和$Q_1, \dots, Q_{n+2}$是$\mathbf{P}^n(F)$的两个射影标架。恰好存在一个射影变换$f$，使得对所有$i$都有$f(P_i) = Q_i$。
:::

::: proof
选取向量$v_i$，使$P_i = [v_i]$。向量$v_1, \dots, v_{n+1}$构成一组基，所以$v_{n+2} = a_1 v_1 + \dots + a_{n+1} v_{n+1}$。每个$a_i$都非零：若$a_j = 0$，则$v_{n+2}$，而标架中$i \ne j, n + 2$的$n + 1$个向量$v_i$线性相关。把$v_i$换成$a_i v_i$。这不改变所表示的点，并且现在
$$v_{n+2} = v_1 + \dots + v_{n+1}.$$
同样地，选取$w_i$，使$Q_i = [w_i]$，并且$w_{n+2} = w_1 + \dots + w_{n+1}$。令$A$为线性映射，使得对$i \le n + 1$有$Av_i = w_i$。则$Av_{n+2} = w_{n+2}$，所以$f_A$把每个$P_i$映射到$Q_i$。

设$f_B$为另一个这样的映射。则对$i \le n + 1$有$Bv_i = c_i w_i$，且$Bv_{n+2} = c\, w_{n+2}$，其中$c_i$和$c$非零。把$B$作用到$v_{n+2} = \sum v_i$上：
$$c_1 w_1 + \dots + c_{n+1} w_{n+1} = c\, w_1 + \dots + c\, w_{n+1}.$$
$w_i$线性无关，所以每个$c_i = c$，并且$B = cA$。由@prop:pmap-pgl-kernel得$f_B = f_A$。
:::

这个证明本身也是一个算法。要把$\mathbf{P}^2(F)$的标准标架映到$Q_1, \dots, Q_4$，先解$w_4 = a_1 w_1 + a_2 w_2 + a_3 w_3$，再取以$a_1 w_1$、$a_2 w_2$、$a_3 w_3$为列的矩阵。要把一个标架映到另一个标架，可以先回到标准标架，再走向目标标架。@sec:pmap-compute用程序实现了这一点。

::: example ex:pmap-frame-matrix (从标准标架出发的映射)
把标准标架映到$Q_1 = [1 : 0 : 1]$、$Q_2 = [0 : 1 : 1]$、$Q_3 = [0 : 0 : 1]$、$Q_4 = [1 : 1 : 3]$。解$(1, 1, 3) = a_1(1, 0, 1) + a_2(0, 1, 1) + a_3(0, 0, 1)$：于是$a_1 = 1$、$a_2 = 1$和$a_3 = 1$。所求矩阵是
$$\begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 1 & 1 & 1 \end{pmatrix}.$$
在坐标图$z \ne 0$中，它把$(x, y)$映到$(x, y) / (x + y + 1)$。单位正方形映到顶点为$(0, 0)$、$(1/2, 0)$、$(1/3, 1/3)$和$(0, 1/2)$的四边形。
:::

群$\mathrm{PGL}_3(F)$作用在$\mathbf{P}^2(F)$的有序标架上，@thm:pmap-frame说明每个标架都恰好有一个群元素把标准标架映到它。因此有序标架的个数等于$\mathrm{PGL}_3(F)$的元素个数。在$\mathbb{F}_q$上，这两个数都等于$q^3(q^3 - 1)(q^2 - 1)$（@exr:pmap-pgl-count）。

## 基本定理

在实数范围内，保持直线就足以成为射影变换。

::: theorem thm:pmap-fundamental (实射影几何基本定理) {lean="none: the proof is long and is left to a later pass"}
$\mathbb{RP}^2$的每一个共线变换都是射影变换。
:::

::: proof
设$f$为共线变换，$\ell_\infty$为直线$z = 0$。直线$f(\ell_\infty)$是直线$\ell_\infty$在某个射影变换$g$下的像，因为$\mathrm{PGL}_3(\mathbb{R})$能把任意直线映到任意另一条直线（选取各含两条已知直线上的点的标架）。所以$h = g^{-1} \circ f$是把$\ell_\infty$映到自身的共线变换。

于是$h$把$\ell_\infty$的补集，即坐标图$\mathbb{R}^2$，映到自身。$\mathbb{R}^2$中的直线是除$\ell_\infty$外的射影直线去掉其无穷远点。所以$h$把$\mathbb{R}^2$中的直线映到$\mathbb{R}^2$中的直线。由仿射几何基本定理（@thm:afg-fundamental），$h$在$\mathbb{R}^2$上与某个仿射映射$a$一致。由@prop:pmap-affine-maps可知，$a$是射影变换。

该射影变换$k = a^{-1} \circ h$固定$\mathbb{R}^2$的每个点，并把$\ell_\infty$映到自身。设$P$是$\ell_\infty$上一点，$m$是经过$P$且不同于$\ell_\infty$的一条直线。直线$m$在$\mathbb{R}^2$中有两个点$X$和$Y$，$k$固定它们，因此$k(m) = m$。于是$k(P) = k(m \cap \ell_\infty) = m \cap \ell_\infty = P$。所以$k$是恒等变换，$f = g \circ a$是射影变换。
:::

该定理在$\mathbb{C}$上不成立，@sec:pmap-transformations中的共轭映射就是例子。一般性结论需要域的自同构：双射$\sigma \colon F \to F$满足$\sigma(a + b) = \sigma(a) + \sigma(b)$和$\sigma(ab) = \sigma(a)\sigma(b)$。

::: remark rem:pmap-semilinear (其他域上的共线变换)
设$F$为域。$\mathbf{P}^2(F)$的每个射影变换都具有形式$[v] \mapsto [A\sigma(v)]$，其中$A$是可逆矩阵，$\sigma$是作用于每个坐标的$F$的自同构@artin1957。域$\mathbb{R}$除恒等映射外没有其他自同构，$\mathbb{F}_p$也没有。因此，在这些域上，每个射影变换都是射影变换。域$\mathbb{C}$有共轭自同构，而$\mathbb{F}_{p^k}$（$k \ge 2$）有映射$x \mapsto x^p$。
:::

::: check chk:pmap-frames
1. $[1 : 0 : 0]$、$[0 : 1 : 0]$、$[1 : 1 : 0]$、$[0 : 0 : 1]$构成射影基吗？
2. 求将标准基变换到$[1 : 0 : 0]$、$[0 : 1 : 0]$、$[0 : 0 : 1]$、$[1 : 2 : 3]$的矩阵。
3. 在证明@thm:pmap-fundamental时，为什么直线$f(\ell_\infty)$不能是一组不是直线的点？
:::
