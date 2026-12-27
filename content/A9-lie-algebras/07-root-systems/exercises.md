---
title: 练习
---

除非题目另有说明，$\Phi$是欧几里得空间$E$中的根系，$\Delta$是$\Phi$的一个基。

::: exercise exr:rsys-b2-axioms {level=1}
令$\Phi = \{\pm\varepsilon_1, \pm\varepsilon_2, \pm\varepsilon_1 \pm \varepsilon_2\}$∈$\mathbb{R}^2$。用坐标检验公理（R1）至（R4）：对每对$\pm\alpha$中的一个根，写出$s_\alpha(x, y)$，并求出$\langle\beta, \alpha\rangle$的所有值。
:::

::: exercise exr:rsys-g2-positive {level=1}
取$\alpha_1 = \varepsilon_1 - \varepsilon_2$和$\alpha_2 = -2\varepsilon_1 + \varepsilon_2 + \varepsilon_3$，如@ex:rsys-g2-coordinates中那样。

1. 用坐标写出$G_2$的六个正根，并指出哪些是短根。
2. 求出坐标和为$0$且满足$(\gamma, \alpha_1) = (\gamma, \alpha_2) = 1$的$\gamma$。用$\gamma$计算正根的高度。
:::

::: exercise exr:rsys-b2-dual {level=1}
设$\Phi$为$B_2$的根系（@exr:rsys-b2-axioms）。写出$\Phi^\vee$。求一个线性映射$f$，使得它是从$\Phi^\vee$到$\Phi$的同构，并求出$\Phi^\vee$中长元与短元的像。
:::

::: exercise exr:rsys-regular {level=1}
设$\gamma = (1, 3, 2)$，$\Phi$是$\mathbb{R}^3$中的根系$B_3$。

1. 证明$\gamma$是正则的，并求出$\Phi^+(\gamma)$和$\Delta(\gamma)$。
2. 用三个不等式描述$\gamma$的区域。$B_3$有多少个区域？
:::

::: exercise exr:rsys-a3-d3 {level=2}
证明$A_3$与$D_3$同构。给出$A_3$的基上的一个线性映射，并给出所有正根的像。
:::

::: exercise exr:rsys-pairs {level=2}
这是$\langle\alpha, \beta\rangle\langle\beta, \alpha\rangle \in \{0, 1, 2, 3\}$的另一种证明。设$\alpha, \beta \in \Phi$满足$\beta \neq \pm\alpha$。令$a = \langle\alpha, \beta\rangle$，$b = \langle\beta, \alpha\rangle$。

1. 求$s_\alpha s_\beta$在由$\alpha$和$\beta$张成的平面上关于基$\alpha, \beta$的矩阵，以及它的迹。
2. 证明$s_\alpha s_\beta$是该平面的一个旋转，而非恒等变换。由此可得$0 \leq ab \leq 3$。
3. 求每个$ab$值对应的旋转阶数。
:::

::: exercise exr:rsys-difference {level=2}
不依赖@prop:rsys-pairs，证明@cor:rsys-difference的第一部分：当$\alpha$不比$\beta$长时，用柯西–施瓦茨不等式（@thm:orth-cauchy-schwarz）证明$\langle\alpha, \beta\rangle < 2$。
:::

::: exercise exr:rsys-obtuse {level=2}
1. 不依赖@cor:rsys-difference，证明一个基中两个元素的@lem:rsys-obtuse：考察$s_\alpha(\beta)$的系数。
2. 两个简单根可以形成的角有哪些？
:::

::: exercise exr:rsys-dual {level=2}
设$\Delta^\vee = \{\alpha^\vee : \alpha \in \Delta\}$。证明$\Delta^\vee$是$\Phi^\vee$的一个基。第一步，证明$\Phi$的正则向量$\gamma$对$\Phi^\vee$也是正则的，并求出$(\Phi^\vee)^+(\gamma)$。
:::

::: exercise exr:rsys-rank-two-chambers {level=2}
设$R_m$，其中$m \in \{2, 3, 4, 6\}$，为@ex:rsys-four的根系，其根为$\beta_0, \dots, \beta_{2m - 1}$。下标按模$2m$理解。

1. 证明$R_m$的基是当$0 \leq k < 2m$时形如$\{\beta_k, \beta_{k + m - 1}\}$的集合。两个单根的夹角是多少？
2. 再次得到：$A_2$、$B_2$和$G_2$分别有$6$、$8$和$12$个室。一个根出现在多少个基中？
:::

::: exercise exr:rsys-compute {level=2 compute=true}
用 Go 函数`Closure`和`Positive`，从简单根出发构建$A_3$、$B_3$、$C_3$和$D_4$。验证它们分别有$12$、$18$、$18$和$24$个根，并统计每个高度的正根个数。
:::

::: exercise exr:rsys-lean {level=2 lean=true}
在 Lean 中证明：每个根配对的反射的平方是恒等变换。使用 `RootPairing.reflection_sq`。

```lean
import Mathlib

example (ι R M N : Type*) [CommRing R] [AddCommGroup M] [Module R M]
    [AddCommGroup N] [Module R N] (P : RootPairing ι R M N) (i : ι) :
    P.reflection i ^ 2 = 1 := by
  sorry
```
:::

::: exercise exr:rsys-rank-two {level=3}
这是@thm:rsys-rank-two的另一种证明。设$\Phi$的秩为$2$，基为$\{\alpha, \beta\}$，且$\alpha$不比$\beta$长。

1. 证明 $(\langle\alpha, \beta\rangle, \langle\beta, \alpha\rangle)$ 等于 $(0, 0)$、$(-1, -1)$、$(-1, -2)$ 或 $(-1, -3)$。
2. 设$\Phi'$是另一个根系，其基为$\{\alpha', \beta'\}$，并具有同样的两个整数。证明$\Phi$与$\Phi'$同构。
3. 由此可知，在忽略同构的意义下，秩为$2$的根系恰有四个。
:::

::: exercise exr:rsys-base-exists {level=3}
这是基存在的另一种证明。固定$E$的一组基。若$v \neq 0$，且其第一个非零坐标为负数，称$v \in E$为正，并记作$v > 0$。若$v - w > 0$，记$v > w$。设$\Phi^+$为$\Phi$中按此意义为正的元素组成的集合。设$\Delta$为$\Phi^+$中不能写成$\Phi^+$中两个元素之和的元素组成的集合。

1. 证明：正向量之和。正向量乘以正数。仍为正。对$v \neq w$，$v > w$与$w > v$中恰有一个成立。
2. 证明$\Delta$是$\Phi$的一个基，其正根为$\Phi^+$。不用正则向量。
3. 求$B_n$和$\mathbb{R}^n$的标准基对应的$\Delta$。
:::

::: exercise exr:rsys-add-simple {level=3}
1. 给出@prop:rsys-add-simple中第一个命题的另一种证明：若$\beta \in \Phi^+$且对所有$\alpha \in \Delta$都有$(\beta, \alpha) \leq 0$，则对$\Delta \cup \{\beta\}$应用@lem:rsys-independent。
2. 设$\alpha \in \Delta$。证明$s_\alpha$把集合$\Phi^+ \setminus \{\alpha\}$映到自身。
3. 设$\sigma$为所有正根的和。证明对所有$\alpha \in \Delta$有$\langle\sigma, \alpha\rangle = 2$，并验证$G_2$的情形。
:::

::: exercise exr:rsys-simple-irreducible {level=3}
设$L$是$\mathbb{C}$上的半单李代数，$H$是它的极大环子代数，并设$\Phi = \Phi_1 \cup \dots \cup \Phi_m$是其根系分解为不可约部分。设$I_i$是所有$t_\alpha$和$L_\alpha$（其中$\alpha \in \Phi_i$）的张成空间。

1. 证明$L = I_1 \oplus \dots \oplus I_m$，并且每个$I_i$都是理想。
2. 证明$I_1, \dots, I_m$是$L$的单理想。
3. 设$L$是半单李代数，维数为$11$，满足$\dim H = 3$，且其根系有一部分是$A_2$。它的单理想是什么？
:::

::: exercise exr:rsys-killing-g2 {level=4 source=killing1888b}
本习题从两个整数出发，不用内积，求出秩为$2$的根系，并求出其中$G_2$的情形。设$a_{12}, a_{21} \leq 0$为这样的整数：$0$与$0$要么都成立，要么都不成立。在实向量空间$V$上，以$\alpha_1, \alpha_2$为基，设$S_1$和$S_2$为如下的线性映射：
$$ \begin{aligned} S_1(\alpha_1) &= -\alpha_1, & S_1(\alpha_2) &= \alpha_2 - a_{21}\alpha_1, \\ S_2(\alpha_2) &= -\alpha_2, & S_2(\alpha_1) &= \alpha_1 - a_{12}\alpha_2 . \end{aligned} $$
设$\Psi$为$\alpha_1$和$\alpha_2$在$S_1$与$S_2$的乘积作用下的所有像的集合。

1. 令$T = S_1S_2$。证明$\det T = 1$和$\operatorname{tr} T = a_{12}a_{21} - 2$。
2. 证明：若$\Psi$有限，则$a_{12}a_{21} \leq 3$。
3. 证明：当$a_{12}a_{21} = 0, 1, 2, 3$时，映射$T$的阶为$2, 3, 4, 6$，并且$\Psi$有限。
4. 求当$a_{12} = -1$且$a_{21} = -3$时$\Psi$的十二个元素。
:::

::: exercise exr:rsys-coxeter {level=4 source=coxeter1934}
设$G$是欧几里得平面上的正交变换构成的有限群，它由$0$处直线的反射生成，且至少涉及两条不同直线。

1. 证明存在整数$m \geq 2$，使得$G$由$m$个旋转（旋转角为$360^\circ/m$的倍数）和$m$个反射组成。当$m \geq 3$时，证明$G$同构于@def:grp-dihedral个元素的二面体群$D_m$。
2. 设$u, v$为平面的一组基，并假设$G$把$\mathbb{Z}u + \mathbb{Z}v$映到自身。证明$m \in \{2, 3, 4, 6\}$。于是$G$的阶是$4$、$6$、$8$或$12$。
3. 证明$A_1 \times A_1$、$A_2$、$B_2$和$G_2$的反射分别生成这四个阶的群，并且每个这样的群都把根格映到自身。
:::
