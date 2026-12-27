---
title: G7回顾了A7和前几卷中的内容
---

本书不再证明A7、G1以及与它们相关的内容已经证明过的东西。本页列出所回顾的内容，每组想法用一段简短的文字，按各章首次使用的顺序排列。每段都注明前几卷中的标签，以便你直接查阅相应的定义或定理。在许多章中都会用到的代数簇列在@sec:g7-how-to-use中。

## 自第一章起使用

**零点与理想。** A4定义了一个多项式集合$S$的零点集$V(S)$、仿射代数簇，以及一个点集的理想$I(X)$（@def:noeth-variety）。仿射代数簇的有限并和有限交仍是仿射代数簇（@prop:noeth-variety-operations）。域上的多项式环是诺特环（@cor:noeth-polynomials）。所以，有限多个方程总是足够的，并且仿射代数簇的降链会终止（@prop:noeth-varieties-stop）。

**零点定理**。设$k$是代数闭域。若多项式$f$在理想$J$的每个公共零点处都为零，则$f$的某次幂属于$J$（@thm:nlst-strong）。因此仿射簇对应根理想，不可约仿射簇对应素理想，点对应极大理想（@prop:nlst-varieties）。$X$的坐标环是$k[x_1, \dots, x_n]/I(X)$（@def:nlst-coordinate-ring）。每一章都用到这些对应。

**不可约空间。** 非空且不能写成两个更小的闭子集的并时，称这个空间为不可约的（@def:prsp-irreducible）。诺特空间是有限多个不可约分支的并（@thm:prsp-components）。A7 把这一点用于诺特环的素谱（@def:prsp-spectrum），第1章把它用于$k^n$中的点集。

**唯一分解与理想。** 一个域上的多项式环在任意多个变量情况下是唯一分解整环（@cor:pring-z-ufd），高斯引理将环上的因式分解与它的分式域上的因式分解联系起来（@thm:pring-gauss-lemma、@lem:pring-divides-primitive）。对于两两互素的理想，中国剩余定理将商环表示为乘积（@thm:rcrt-crt）。第1章和第7章利用因式分解研究平面曲线，第8章和第12章则使用环的乘积。

**局部化。** 环$A_f$的元素是分数$a/f^n$（@def:lclz-away），环$A_{\mathfrak{p}}$的元素是分母满足$s \notin \mathfrak{p}$的分数$a/s$（@def:lclz-at-prime）。从$A$出发的映射若把分母映射到单位，就可唯一地延拓到这些分数上（@thm:lclz-universal）。第1章把$A_f$看作开集$f \neq 0$上的函数，把$A_{\mathfrak{p}}$看作一点附近的函数。要检验模是否为$0$，或序列是否正合，只需看极大理想即可（@prop:lclz-exact-local）。

**代数的张量积。** 两组基的张量$e_i \otimes f_j$构成张量积的一组基（@thm:tnsm-free），两个代数的张量积仍是代数（@thm:tnsm-algebra）。第1章用这个环处理两个代数簇的乘积。

**结果式。** 两个一元多项式的结果式为$0$，当且仅当它们在更大的域中有一个公共根（@def:splf-resultant）。第1、3、7章用它从两个方程中消去一个未知量。

## 从第2章开始使用

**二次型。** 当$2 \neq 0$在域中时，二次型与对称双线性型（@thm:form-polarization）是同一回事，并且在适当的基底下可表示为若干平方项的倍数之和（@thm:form-orthogonal-basis）。第二章利用它对射影空间中的二次曲面进行分类。

## 从第3章开始使用

**吕罗特定理。** 若域位于$K$与$K(t)$之间且大于$K$，则它是$K(u)$的一个元素$u$生成的域（@thm:aclo-luroth）。第3章把它表述为关于由参数给出的曲线的命题。

## 从第4章开始使用

**整扩张。** 整元构成一个环，整扩张的整扩张仍是整扩张（@prop:intx-tower）。上升性质表明，$A$的每个素理想$\mathfrak{p}$都是整扩张$B$的某个素理想$\mathfrak{q}$的$\mathfrak{q} \cap A$（@thm:intx-lying-over），并且$A$与$B$有相同的维数（@cor:intx-dimension）。第4章将此理解为有限态射的几何。

**维数。** 在无限域上，诺特正规化使一个非零的仿射代数成为多项式环上的有限代数（@thm:nlst-noether-normalization）。仿射域的克鲁尔维数等于其分式域的超越度（@thm:nlst-dimension），且这一超越度不依赖于超越基（@thm:aclo-degree-invariant）。在仿射域中，素理想的高与它的商环的维数之和等于该环的维数（@prop:nlst-catenary）。根据克鲁尔定理，在诺特环中，一个位于$n$个元素之上的极小素理想的高度至多为$n$（@thm:kpit-height）。

**可分扩张。** 特征为 0 的每个域以及每个有限域都是完美的（@thm:sepn-perfect-fields），代数闭域也是完美的。有限可分扩张具有一个原始元（@thm:sepn-primitive-element）。第四章利用它找到一个与给定代数簇birational的超曲面，第八章将其用于曲线。一个元素在有限可分扩张$K$上可分，则它在$K$上也可分（@cor:sepn-separable-tower），第四章和第十二章均使用了这一性质。

**纳伊拉玛引理。** 设$M$是局部环上的有限生成模，最大理想为$\mathfrak{m}$。若$\mathfrak{m}M = M$，则$M = 0$（@thm:jrad-nakayama）。第4至8章及第12章均使用该引理。

## 从第5章开始使用

**正规局部环。** Noetherian 局部环的嵌入维数是 $\dim_k \mathfrak{m}/\mathfrak{m}^2$（@def:rlr-edim），且至少等于该环的维数（@prop:rlr-dim-edim）。当两者相等时，该环是正规的（@def:rlr-regular-local）。此时它是一个整环（@thm:rlr-domain），且 $\mathfrak{m}$具有一个正规参数系（@def:rlr-regular-parameters）。商环 $f \neq 0$ / $\mathfrak{m}$再次是正规的，当且仅当 $f \notin \mathfrak{m}^2$（@cor:rlr-hypersurface）。第五章表明，这些正是光滑点处的局部环。它还利用了所有 $\mathfrak{m}$的幂的交集是 $0$（@thm:acmp-krull-intersection）。

## 从第6章开始使用

**离散赋值环。** 维数为 1 的诺特局部环是正则环，当且仅当它是离散赋值环（@prop:rlr-dimension-one）。其极大理想由一个元素$\pi$生成，即一致化子（@def:dede-uniformizer），每个非零元素都可写成$u\pi^n$，其中$u$是单位（@lem:dede-powers）。第 6 章用它确定曲线上零点和极点的阶，第 8 章用这些阶构造除子。

**幂级数。** 多项式环在原点处的完备化是形式幂级数环（@prop:acmp-power-series）。亨泽尔引理把剩余域中的单根提升到完备局部环中（@prop:acmp-hensel）。第6章用这两者把曲线的二重点化为较简单的形式。

## 从第7章开始使用

**长度与阿廷环。** 模的长度是它的合成列的长度（@def:flen-length），并且在短正合序列上具有可加性（@thm:flen-length-additive）。域上的有限维代数是阿廷环（@prop:nart-finite-algebra），阿廷环是若干阿廷局部环的乘积（@thm:nart-structure）。第7章用这样的维数度量两条曲线在一点处的交点。

**希尔伯特多项式。** 对于多项式环上的有限生成分次模，当次数足够大时，各次数部分的维数是一个多项式的取值（@thm:hsam-hilbert）。第七章通过它读出射影变种的次数。

## 从第8章开始使用

** Dedekind 域。** 一个诺特环是 Dedekind 域，当且仅当它在每个非零素理想处的局部化都是离散赋值环（@prop:dede-local）。每个非零理想都可以唯一地表示为素理想的乘积（@thm:dede-factorization）。在域的分式域的有限可分离扩张中，整闭包仍然是一个 Dedekind 域（@prop:dede-closure）。一个有限生成的无挠模，若在主理想域上，则是自由模（@cor:snf-torsion-free）。第八章利用这些事实来研究光滑曲线上的函数。

**整闭包。** 整环在其分式域中的整闭包与局部化可交换（@prop:intx-normal-local）。若整环是整闭的诺特整环，则它在分式域的有限可分扩张中的整闭包是有限模（@thm:intx-finite-closure）。唯一分解整环是整闭的（@prop:intx-ufd-normal）。一维诺特局部整环是整闭的，当且仅当它是离散赋值环（@thm:dede-dvr）。第8章用整闭包构造曲线的光滑模型，第9章把它与奇点处的吹胀进行比较，第12章把它发展为代数簇。

## 从第10章开始使用

**外幂与普吕克坐标。** 维数为$r$的子空间对应一个可分解的$r$-向量，它由非零倍数确定（@prop:wedge-subspace）。它的坐标叫普吕克坐标（@def:wedge-decomposable）；当$r = 2$时，普吕克关系决定哪些 2-向量可分解（@thm:wedge-decomposable）。第10章用它们构造格拉斯曼簇，并找出曲面上的直线；第11章从这些直线出发。
