---
title: 不可约分支
---

当$z = 0$或$x = y = 0$时，$\mathbb{A}^3$中的方程$xz = 0$和$yz = 0$成立。因此$V(xz, yz)$是一个平面与一条在实际图形中垂直于该平面的直线（@fig:avar-components）。空间中的两个方程不一定给出一条曲线，同一个簇也可能包含不同维数的部分。

::: figure fig:avar-components {fig=g7-avar-components width=0.62}
空间中的变种$V(xz, yz)$。它的不可约分量是平面$z = 0$和直线$x = y = 0$，二者在原点相交。
:::

## 分解

每一个代数簇$X$都是诺特拓扑空间（@sec:avar-topology）。因此A7，@thm:prsp-components成立：$X$有有限多个不可约分量$X_1, \dots, X_r$，且
$$ X = X_1 \cup \dots \cup X_r . $$ {#eq:avar-components}
它们是$X$中最大的不可约闭子集。同一定理还给出了一个判别方法：如果$X$能写成有限个不可约闭集的并，且其中没有一个包含于另一个，那么这些集合就是不可约分支。

按@thm:avar-dictionary的对应关系，较大的不可约集合对应较小的素理想。因此$X$的不可约分支就是$k[X]$的极小素理想$\mathfrak{p}$所对应的集合$V(\mathfrak{p})$。多项式在$X$上为零，当且仅当它在每个不可约分支上为零，所以
$$ I(X) = I(X_1) \cap \dots \cap I(X_r) . $$ {#eq:avar-components-ideal}

::: example ex:avar-plane-line (一个平面和一条直线)
设 $X = V(xz, yz)$。点$\mathbb{A}^3$属于$X$，当且仅当$z = 0$或$x = y = 0$成立，因此$X = V(z) \cup V(x, y)$。理想$(z)$和$(x, y)$是$k[x, y, z]$的素理想，因为其商环分别是$k[x, y]$和$k[z]$。所以由@thm:avar-dictionary可知，这两个集合都是不可约的，且互不包含。它们是$X$的两个不可约分支。

理想$X$由$(z) \cap (x, y)$生成，由@eq:avar-components-ideal产生。设$f = zg$位于$(x, y)$中。该理想是素理想，且不包含$z$，因此$g \in (x, y)$，且$f \in (xz, yz)$。故$I(X) = (xz, yz)$，而我们开始的两个方程生成了整个理想。在$k[X]$中，非零函数$x$与$z$的乘积为$0$：前者在直线上消失，后者在平面上消失。
:::

## 超曲面

::: definition def:avar-hypersurface (仿射超曲面)
在$\mathbb{A}^n$中，**仿射超曲面**是不定常多项式$f \in k[x_1, \dots, x_n]$所定义的簇$V(f)$。当$n = 2$时，它称为仿射平面曲线；当$n = 3$时，称为$\mathbb{A}^3$中的曲面。
:::

::: lean def:avar-hypersurface
:::

环$k[x_1, \dots, x_n]$是唯一分解整域（A4，@cor:pring-z-ufd）。因此$f = c\,f_1^{e_1} \cdots f_r^{e_r}$，其中$c \neq 0$，$e_i \geq 1$，$f_i$是不可约多项式，且任意两个都不相差一个常数因子。

::: proposition prop:avar-hypersurface (超曲面的不可约分支) {lean="none: the components of a hypersurface from the factorization of f need the Nullstellensatz for principal ideals and unique factorization in k[x_1, ..., x_n], which Mathlib does not combine"}
设$f = c\,f_1^{e_1} \cdots f_r^{e_r}$如上所述。

1. $V(f)$的不可约分支是$V(f_1), \dots, V(f_r)$。它们互不相同，且$I(V(f_i)) = (f_i)$。
2. $I(V(f)) = (f_1f_2 \cdots f_r)$.
3. 两个非常数多项式定义同一超曲面，当且仅当它们的不可约因子的差异仅在一个非零常数因子上。特别地，不可约超曲面$V(f)$在相差一个常数因子的意义下唯一确定$f$。
:::

::: proof
1. 一个乘积在某点$0$，当且仅当它的某个因子在该点也如此，因此$V(f) = V(f_1) \cup \dots \cup V(f_r)$。在唯一分解整环中，不可约元素生成素理想。所以$(f_i)$是素的，因而也是根理想，而@thm:avar-dictionary表明$V(f_i)$不可约，其理想为$(f_i)$。若$V(f_i) \subseteq V(f_j)$，则$(f_j) \subseteq (f_i)$，所以$f_i$整除$f_j$。由于二者都不可约，它们只相差一个常数因子，故$i = j$。所以$V(f_i)$就是各分支。
2. 由@eq:avar-components-ideal可知，该理想为$(f_1) \cap \dots \cap (f_r)$。一个多项式能被每一个$f_i$整除，当且仅当它能被它们的乘积整除，因为这些$f_i$是互不相同的不可约元素。
3. 由第1部分可知，集合$V(f)$决定理想$(f_i)$，因此$f_i$在相差常数因子的意义下被决定。反之，$f_i$决定$V(f)$。
:::

该命题在$\mathbb{R}$处不成立：存在$x^2 + y^2$，它是不可约的，其零点集是一个点（@sec:avar-computing）。

例如，$x^4 - y^4 = (x - y)(x + y)(x^2 + y^2)$在$\mathbb{A}^2$上关于$\mathbb{C}$定义了四条直线，因为$x^2 + y^2 = (x + iy)(x - iy)$。在特征$2$时，有$x^4 - y^4 = (x - y)^4$，且只有一条直线。

::: check chk:avar-components
1. 求$V(x^2y^3 - x^2y^2) \subseteq \mathbb{A}^2$的不可约分支，以及该簇的理想。
2. 求$V(xy - x, \; y^2 - y) \subseteq \mathbb{A}^2$的不可约分支。
3. 设$f$和$g$是$k[x, y]$中的不可约多项式，且满足$g \notin (f)$。$V(f) \cap V(g)$最大可以多大？
:::
