---
title: 导子
---

$L$的导子是一个线性映射$D \colon L \to L$，满足$D[x, y] = [Dx, y] + [x, Dy]$；所有导子构成李代数$\operatorname{Der} L \subseteq \mathfrak{gl}(L)$（@prop:lalg-der-subalgebra）。由雅可比恒等式，每个$\operatorname{ad} x$都是导子，这些称为内导子。我们保留$k \subseteq \mathbb{C}$。

## 内导子构成理想

对于$D \in \operatorname{Der} L$和$x, y \in L$，
$$ [D, \operatorname{ad} x](y) = D[x, y] - [x, Dy] = [Dx, y] . $$
所以
$$ [D, \operatorname{ad} x] = \operatorname{ad}(Dx), $$ {#eq:kill-der-ad}
且$\operatorname{ad} L$是$\operatorname{Der} L$的理想。映射$x \mapsto \operatorname{ad} x$是到$\operatorname{ad} L$上的同态，其核为$Z(L)$。当$L$是半单的时，$Z(L)$是阿贝尔理想，所以是$0$。于是$\operatorname{ad} L \cong L$。

::: theorem thm:kill-derivations-inner (半单代数的导子是内导子。)
设$L$是定义在$k \subseteq \mathbb{C}$上的半单李代数。则$L$的每一个导数都是$\operatorname{ad} x$关于某个唯一的$x \in L$。因此$\operatorname{Der} L = \operatorname{ad} L \cong L$。
:::

::: proof
记$D = \operatorname{Der} L$，$A = \operatorname{ad} L$。代数$A$同构于$L$，所以是半单的；由@thm:kill-cartan-semisimple，它的Killing型$\kappa_A$是非退化的。由于$A$是$D$的理想，由@prop:kill-ideal-restriction，$\kappa_A$是$\kappa_D$在$A$上的限制。

设$A^{\perp}$是$A$在$D$中关于$\kappa_D$的正交补。它是以如下方式从$D$到对偶空间$A^{*}$的线性映射的核：把$\delta$映为$A$上的线性泛函$\kappa_D(\delta, \cdot)$。所以$\dim A^{\perp} \ge \dim D - \dim A$。$A \cap A^{\perp}$中的元素属于$\kappa_A$的根基，所以$A \cap A^{\perp} = 0$。综上，$D = A \oplus A^{\perp}$。

$A$和$A^{\perp}$都是$D$的理想，后者由@prop:kill-perp-ideal可知。所以$[A^{\perp}, A] \subseteq A \cap A^{\perp} = 0$。令$\delta \in A^{\perp}$。由@eq:kill-der-ad，对每个$x \in L$都有$\operatorname{ad}(\delta x) = [\delta, \operatorname{ad} x] = 0$。因为$\operatorname{ad}$是单射，所以对每个$x$都有$\delta x = 0$，并且$\delta = 0$。所以$A^{\perp} = 0$且$D = A$。因此每个导子都是某个$x$的$\operatorname{ad} x$，并且$x$是唯一的，因为$\operatorname{ad}$是单射。
:::

::: lean thm:kill-derivations-inner
:::

@fig:kill-derivations展示了证明中的两个理想，而@exr:kill-derivations-inner给出了另一种证明。

::: figure fig:kill-derivations {fig=a9-kill-derivations width=0.95}
@thm:kill-derivations-inner的证明。大框表示$\operatorname{Der} L$，它被分成理想$\operatorname{ad} L$以及它关于$\operatorname{Der} L$的 Killing 形式的正交补空间。正交补空间中的每个$\delta$对所有$x$都满足$\operatorname{ad}(\delta x) = 0$，因此该框的维数是$0$。
:::

## 例子

::: example ex:kill-der-sl3 (两个维数为 8 和 3 的代数)
对于$\mathfrak{sl}_3$，该定理给出$\dim \operatorname{Der} \mathfrak{sl}_3 = \dim \mathfrak{sl}_3 = 8$。@alg:lalg-derivations通过解关于$D$的$64$个元素构成的线性方程组得到相同的数。

对于满足$[x, y] = z$的海森堡代数，其中心是由$z$张成的直线。因此内导子的维数为$3 - 1 = 2$。导子$D$把中心映到自身，所以$Dz = cz$。记$Dx = a_{11}x + a_{21}y + b_1z$，$Dy = a_{12}x + a_{22}y + b_2z$。唯一的条件是$Dz = [Dx, y] + [x, Dy] = (a_{11} + a_{22})z$。数对$(x, z)$和$(y, z)$给出$0 = 0$。因此六个数$a_{ij}$、$b_i$是自由的，且$\dim \operatorname{Der} \mathfrak{n}_3 = 6$。内导子正是那些对所有$i$和$j$都满足$a_{ij} = 0$的导子。所以$\operatorname{Der} \mathfrak{n}_3$大于$\operatorname{ad} \mathfrak{n}_3$，该定理需要它的假设。
:::

该定理的逆命题不成立。满足$[x, y] = y$的代数可解，且它的所有导子都是内导子（@exr:lalg-der-two）。

::: check chk:kill-derivations
1. 证明$D = \operatorname{ad} h$在$\mathfrak{sl}_2$上可对角化，并求出$\mathfrak{sl}_2$的每个在基$e$、$h$、$f$下为对角的导子。
2. 设$L$半单。证明$L$的每个导子的迹为$0$。
3. 找出阿贝尔代数$k^2$的一个非内导子。
:::
