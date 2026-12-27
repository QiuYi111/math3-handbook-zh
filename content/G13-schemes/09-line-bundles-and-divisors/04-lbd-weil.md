---
title: 韦伊除子
---

## 顺序与因数

本节中$X$是一个诺特整正则方案，其函数域为$K = K(X)$。

::: definition def:lbd-weil (素因子，韦伊除子)
一个**方案上的素除子**$X$是码维为$1$的闭合整除子方案$Y$。一个**韦伊除子**在$X$上是素除子的自由阿贝尔群$\operatorname{Div}(X)$中的元素$D = \sum_Y n_Y Y$：$n_Y \in \mathbb{Z}$，且仅有有限多个$n_Y$是非零的$0$。除子$D$是*有效的*，$D \geq 0$，如果所有$n_Y \geq 0$都是非负的。
:::

::: lean def:lbd-weil
:::

一个闭合的积分子方案由其一般点决定。因此，素除子对应于点 $y$ 与 $\dim\mathcal{O}_{X, y} = 1$。这样的局部环是诺特环且整闭的。因此，它是一个离散赋值环（@thm:dede-dvr），具有一个赋值 $v_Y : K^\times \to \mathbb{Z}$。我们称 $v_Y(f)$ 为 $f$ 沿 $Y$ 的*阶*。如果它是正的，则 $f$ 在 $Y$ 处有零点；如果它是负的，则有极点。

::: lemma lem:lbd-finite (有限个零点和极点) {lean="none: the proof is long and is left to a later pass"}
仅对$f \in K^\times$而言，$Y$有$v_Y(f) \neq 0$个有限个素因子。
:::

::: proof
该方案$X$是若干个仿射开集的有限并集$U = \operatorname{Spec} A$。与$U$相交的素理想对应于$A$中的高度为$1$的素理想。设$f = a/b$且$a, b \in A$非零。若$v_{\mathfrak{p}}(f) \neq 0$，则$a \in \mathfrak{p}$或$b \in \mathfrak{p}$。高度为$1$且包含$a \neq 0$的素理想是最小覆盖$(a)$的，而在诺特环中，这样的素理想只有有限多个（@cor:prsp-minimal-components，@thm:prsp-components）。
:::

所以*函数$f$的除子*定义为：
$$ \operatorname{div} f = \sum_Y v_Y(f)\,Y . $$ {#eq:lbd-div}
由于$v_Y(fg) = v_Y(f) + v_Y(g)$，函数的除子构成一个子群。它们被称为*主除子*。

::: definition def:lbd-class-group (类群) {lean="none: the definition is left to a later pass, with the results that use it"}
**韦伊除子类群**为$X$，是$\operatorname{Cl}(X)$对$\operatorname{Div}(X)$中主除子的商。两个除子称为*线性等价*，$D \sim E$，当且仅当$D - E$为主除子。
:::

对于$X = \operatorname{Spec} A$，当$A$为戴德金整环时，其素因子即为非零素理想。由@thm:dede-factorization可知，$\operatorname{Div}(X)$是分式理想群，且$\operatorname{Cl}(X) = \operatorname{Cl}(A)$。例如$\operatorname{div}(12) = 2(2) + (3)$在$\operatorname{Spec}\mathbb{Z}$上成立。

::: example ex:lbd-plane-function (平面上的一个函数)
设$k$为一个域，$f = (x^2 - y^2)/z^2$在$\mathbb{P}^2_k$上定义。不与$D_+(z)$相交的唯一素因子是$V_+(z)$。在$D_+(z)$上，该函数是$(x/z - y/z)(x/z + y/z)$。若特征不是$2$，则各因式不成比例，且
$$ \operatorname{div} f = V_+(x - y) + V_+(x + y) - 2V_+(z) . $$ {#eq:lbd-plane-function}
$V_+(z)$的系数在$D_+(x)$上计算：那里$f = (1 - (y/x)^2)/(z/x)^2$，且分子不可被$z/x$整除。在特征$2$下，两条直线相等，且$\operatorname{div} f = 2V_+(x - y) - 2V_+(z)$。关于@fig:lbd-divisor的三次曲线也以相同方式运作。
:::

::: figure fig:lbd-divisor {fig=g13-lbd-divisor width=0.9}
平面上的函数$f = z(xy - z^2)/(x + y)^3$，在坐标$x/z$和$y/z$中绘制。双曲线$xy = z^2$是一个阶数为$1$的零点。直线$x + y = 0$是一个阶数为$3$的极点。无穷远直线$z = 0$未出现在图中，且在那里$f$有一个阶数为$1$的零点。符号显示了$f$为正和为负的区域。
:::

::: proposition prop:lbd-factorial-ring (类群为零) {lean="none: the statement uses the class group of a scheme, which this library has not stated yet"}
设$A$为诺特整闭整环。则$\operatorname{Cl}(\operatorname{Spec} A) = 0$当且仅当$A$是唯一分解整环。此时，素除子就是由素元$f$决定的$V(f)$，且$\operatorname{div} f = V(f)$。
:::

::: proof
由@prop:kpit-ufd可知，环$A$是唯一分解整环当且仅当每个高度为$1$的素理想都是主理想。若$\mathfrak{p} = (f)$的高度为$1$，则$v_{\mathfrak{p}}(f) = 1$。对于另一个高度为$1$的素理想$\mathfrak{q}$，有$f \notin \mathfrak{q}$，因此$v_{\mathfrak{q}}(f) = 0$。故$\operatorname{div} f = V(\mathfrak{p})$。反之，设$V(\mathfrak{p}) = \operatorname{div} f$。由@thm:lbd-intersection知$f \in A$，因而$f \in \mathfrak{p}A_{\mathfrak{p}} \cap A = \mathfrak{p}$。对$g \in \mathfrak{p}$，$g \neq 0$，$g/f$的所有阶数均至少为$0$。所以由同一定理得$g/f \in A$，且$\mathfrak{p} = (f)$。
:::

因此对每个域$k$，有$\operatorname{Cl}(\mathbb{A}^n_k) = 0$；且$\operatorname{Cl}(\mathbb{A}^n_{\mathbb{Z}}) = 0$，因为$k$和$\mathbb{Z}$上的多项式环都是唯一分解整环。

## 移除一个闭集

::: proposition prop:lbd-open (开子集的类群) {lean="none: the statement uses the class group of a scheme, which this library has not stated yet"}
设$Z$是$X$中的闭子集，满足$Z \neq X$，并令$U = X \setminus Z$。设$Z_1, \dots, Z_r$是$Z$中在$X$里余维数为$1$的不可约分量。则序列
$$ \mathbb{Z}^r \xrightarrow{\ (n_i) \mapsto \sum n_i[Z_i]\ } \operatorname{Cl}(X) \xrightarrow{\ Y \mapsto Y \cap U\ } \operatorname{Cl}(U) \to 0 $$ {#eq:lbd-open}
是精确的。这里$Y \cap U$若为空，则视为$0$。特别地，当$Z$的每个分量的余维数至少为$2$时，$\operatorname{Cl}(X) \cong \operatorname{Cl}(U)$成立。
:::

::: proof
$U$的维数为一的点是那些位于$X$中且属于$U$的点，其局部环相同。因此，$Y \mapsto Y \cap U$是从$X$的与$U$相交的素除子到$U$的素除子的一个双射，并保持阶数。故$\operatorname{div}_X f$限制为$\operatorname{div}_U f$。第二个映射是定义良好且满射的。两个映射的复合是$0$。

设$D \in \operatorname{Div}(X)$限制为$\operatorname{div}_U f$。则$D - \operatorname{div}_X f$中只出现满足$Y \subseteq Z$的素除子。这样的$Y$位于$Z$的一个不可约分量$Z'$中，且$Z' \neq X$。由于$Y$的余维为$1$，得$Y = Z'$。因此$Y$是$Z_i$之一。
:::

::: theorem thm:lbd-class-pn (射影空间的类群) {lean="none: the statement uses the class group of a scheme, which this library has not stated yet"}
设$k$为一个域，$n \geq 1$。$\mathbb{P}^n_k$的素除子就是由不可约形式$F$给出的$V_+(F)$，且$F$在乘以$k^\times$中元素的意义下唯一。规则$V_+(F) \mapsto \deg F$给出一个同构
$$ \deg : \operatorname{Cl}(\mathbb{P}^n_k) \to \mathbb{Z} . $$ {#eq:lbd-class-pn}
:::

::: proof
设 $S = k[x_0, \dots, x_n]$。设 $F$为次数为 $d$的不可约形式。则 $(F)$是 $S$中的齐次素理想。它是 $\operatorname{Proj} S = \mathbb{P}^n_k$中的一个点 $y$，因为 $n \ge 1$（@prop:prj-projective-space），其闭包是 $V_+(F)$。若 $x_i \notin (F)$，则 $y$在 $A_i = S_{(x_i)}$中的素理想由满足 $G \in S_e$的元素 $FG/x_i^{d + e}$构成。因此它由 $F/x_i^d$生成。其高度为 $1$，依据 @thm:kpit-principal。故 $V_+(F)$是一个素除子，且 $F/x_i^d$沿它具有阶数 $1$。沿其他与 $U_i$相交的素除子，其阶数为 $0$。

设$H = V_+(x_0)$。由最后两句可知，对$F \ne cx_0$，
$$ \operatorname{div}(F/x_0^d) = V_+(F) - dH . $$ {#eq:lbd-form-divisor}
对$H$处的系数，取某个$i \neq 0$。在$U_i$上，该函数为$(F/x_i^d)/(x_0/x_i)^d$，且$F/x_i^d$沿$H$的阶为$0$。

反过来，设$Y \neq H$是素除子。它与$U_0$相交，因为$H$内的素除子等于$H$。那么由@prop:lbd-factorial-ring，$Y \cap U_0 = V(g)$，其中$g$是$A_0$的素元。对于最小的$d$使得$F = x_0^dg \in S$，形式$F$不被$x_0$整除。它是不可约的，因为$F$的分解会给出$g$的分解。集合$V_+(F)$是不可约的，并且它在$U_0$上与$Y$一致。所以$V_+(F) = Y$。

由@eq:lbd-form-divisor，每个类都是$[H]$的倍数。假设$mH = \operatorname{div} f$。在$U_0 = \mathbb{A}^n_k$上，这个除子是$0$。所以由@cor:lbd-codim-one，$f$是$A_0$的单位，也就是常数，并且$m = 0$。所以$m \mapsto m[H]$是同构$\mathbb{Z} \to \operatorname{Cl}(\mathbb{P}^n_k)$。$V_+(F)$的类是$\deg(F)[H]$。
:::

与前一命题结合，可得平面中无曲线的类群（@fig:lbd-complement）。

::: corollary cor:lbd-complement (去掉一条曲线的平面) {lean="none: the statement uses the class group of a scheme, which this library has not stated yet"}
设$F$是$k$上三元、次数为$d$的不可约形式。$\mathbb{P}^2_k \setminus V_+(F)$的类群是$\mathbb{Z}/d$。
:::

::: proof
在@eq:lbd-open中，$\mathbb{Z}$在$\operatorname{Cl}(\mathbb{P}^2_k) = \mathbb{Z}$中的像是$d\mathbb{Z}$。
:::

::: figure fig:lbd-complement {fig=g13-lbd-complement width=0.95}
平面中不含圆锥曲线 $C$。一条直线 $L$ 是补集 $U$ 的除子，其类为 $1$。它的二倍与平面中的 $C$ 线性等价，由函数 $\ell^2/F$ 实现。在 $U$ 上，曲线 $C$ 缺失，因此 $2L$ 在那里是主除子。$U$ 的类群有两个元素，即 $L$ 和 $0$ 的类。
:::

::: example ex:lbd-real-conic (域很重要)
在$\mathbb{R}$上，形式$F = x^2 + y^2$是不可约的。因此，$\mathbb{R}$上的平面去掉$V_+(F)$后，其类群为$\mathbb{Z}/2$。在$\mathbb{C}$上，该形式分解为因子$x \pm iy$，且两条直线的补集的类群为$0$，因为直线的类是$1$。不存在矛盾。在$k$上的类群由系数在$k$中的形式构成，而$x + iy$以及它乘以一个常数的任意次幂都不是这样的形式。
:::

::: check chk:lbd-weil
1. 求$y^2/(x(x - z))$在$\mathbb{P}^2_k$上的除子。验证其度为$0$。
2. 设 $X = \operatorname{Spec}\mathbb{Z}[x]$。求 $(x^2 - 4)/6$ 的除数。
3. 求 $\operatorname{Cl}(U)$ 对于 $U = \mathbb{P}^3_k \setminus Z$，其中 $Z$ 是一条直线，而 $Z$ 是一个平面与一个二次锥面的并集。
4. 设$U$如@cor:lbd-complement中所述，且$d = 2$，并设$\ell$为线性形式。求$U$上除子为$2(V_+(\ell) \cap U)$的函数。
:::
