---
title: 练习
---

除非题目另有说明，$\Phi$是$E$中的根系，其基为$\alpha_1, \dots, \alpha_\ell$，Weyl群为$W$。

::: exercise exr:wgrp-a2-elements {level=1}
对六个排列$w \in W(A_2)$中的每一个，写出列表 $w(1)w(2)w(3)$、根 $w\alpha_1$ 和 $w\alpha_2$，并通过计算逆序数求出长度 $\ell(w)$。与 @fig:wgrp-cayley-a2 比较。
:::

::: exercise exr:wgrp-b2-lengths {level=1}
写出$W(B_2)$的八个元素，表示为带符号的排列$(v_1, v_2) \mapsto \dots$，并表示为最短词。求出每个元素的长度，即它使根$\varepsilon_1 - \varepsilon_2$、$\varepsilon_2$、$\varepsilon_1$、$\varepsilon_1 + \varepsilon_2$中变负的个数。
:::

::: exercise exr:wgrp-minus-one {level=1}
1. 用坐标证明$s_1s_2s_1s_2 = -1$在$W(B_2)$中。
2. 用排列证明$-1 \notin W(A_2)$。
3. 证明：若$-1 \in W$，则对所有 $w \in W$ 有$\ell(-w) = N - \ell(w)$。
:::

::: exercise exr:wgrp-reading {level=1}
设 $\Phi = A_2$。单词 $(1, 2)$的镜像走廊经过哪些镜子？顺序如何？$(2, 1)$的镜像走廊经过哪些镜子？在 @fig:wgrp-opening中找出两个走廊的终点。
:::

::: exercise exr:wgrp-finite {level=2}
这是一个@prop:wgrp-finite的第二个证明。设$w \in W$。

1. 证明$w$在基$\Delta$下的矩阵元素都是整数，且每一列属于一个根。由此可得$\lvert W\rvert \leq \lvert\Phi\rvert^\ell$。
2. 证明第3部分时无需使用$s_\alpha$的公式：找出使$ws_\alpha w^{-1}$不变的向量，以及$w\alpha$的像。
:::

::: exercise exr:wgrp-simple-permutes {level=2}
用室（chambers）证明@lem:wgrp-simple-permutes。证明对每个正根$\beta \neq \alpha_i$，存在$\gamma \in C$使$(\gamma, \beta) > \langle\gamma, \alpha_i\rangle\,\lvert(\alpha_i, \beta)\rvert$成立。求$(s_i\gamma, \beta)$在$\beta \in \Phi^+$上的符号。
:::

::: exercise exr:wgrp-length-inversions {level=2}
这是不依赖@lem:wgrp-deletion的$\ell(w) = n(w)$的一个证明。设$(i_1, \dots, i_k)$是$w$的最短词，且$\gamma_a = s_{i_k}\cdots s_{i_{a+1}}(\alpha_{i_a})$。

1. 证明$ws_{\gamma_a}$是删去第$i_a$个字母后所得词的乘积。
2. 证明对$a \neq b$有$\gamma_a \neq \pm\gamma_b$。
3. 设$\beta \in \Phi^+$。让$\beta$沿这个词依次经过。证明符号恰在$\beta = \pm\gamma_a$时于第$a$步改变。由此得出$n(w) = k$。
:::

::: exercise exr:wgrp-longest {level=2}
不依赖@thm:wgrp-regular证明@prop:wgrp-longest。从长度最大的元素出发，并使用@prop:wgrp-length-inversions的第2部分。
:::

::: exercise exr:wgrp-dn {level=2}
证明@prop:wgrp-classical的第3部分。设$H$是$\mathbb{R}^n$的带符号排列中符号变化次数为偶数的那些所成的集合，其中$n \geq 2$。

1. 证明$H$是$W(B_n)$的一个子群，且有$2^{n-1}n!$个元素。
2. 证明 $W(D_n) \subseteq H$。
3. 证明 $H \subseteq W(D_n)$。
:::

::: exercise exr:wgrp-b3-orbits {level=2}
对于$v = (1, 0, 0)$、$(1, 1, 0)$、$(1, 1, 1)$、$(2, 1, 0)$和$(3, 2, 1)$，找出固定$v$的$B_3$的简单反射，求出稳定子的阶数以及轨道的大小。用立方体描述前三个轨道。
:::

::: exercise exr:wgrp-compute {level=2 compute=true}
1. 计算$W(E_7)$的阶（用@alg:wgrp-order）。
2. 用程序证明$W(E_8)$在根上有一个含$240$个点的轨道，并且其中有一个根是满足$\langle v, \alpha_8\rangle = 1$和$\langle v, \alpha_j\rangle = 0$（对$j < 8$）的向量。
3. 得出 $\lvert W(E_8)\rvert = 240 \cdot 2903040$，并计算这个数值。
:::

::: exercise exr:wgrp-lean {level=2 lean=true}
在Lean中证明：关于某个根的反射属于根配对的Weyl群。使用 `RootPairing.reflection_mem_weylGroup`。

```lean
import Mathlib

example (ι R M N : Type*) [CommRing R] [AddCommGroup M] [Module R M]
    [AddCommGroup N] [Module R N] (P : RootPairing ι R M N) (i : ι) :
    RootPairing.Equiv.reflection P i ∈ P.weylGroup := by
  sorry
```
:::

::: exercise exr:wgrp-generated {level=3}
这是一个不依赖@prop:rsys-add-simple的@thm:wgrp-generated的证明。设$W'$是由$s_1, \dots, s_\ell$生成的群，并设$\beta \in \Phi$。

1. 证明对每一个正则的$\gamma'$，都存在$w \in W'$使得$w\gamma' \in C$。
2. 证明存在一个正则的$\gamma'$，使得对所有满足$\delta \neq \pm\beta$的根$0 < (\gamma', \beta) < \lvert(\gamma', \delta)\rvert$都成立。
3. 取满足$w\gamma' \in C$的$w \in W'$，证明$w\beta \in \Delta$。由此得出$W' = W$。
:::

::: exercise exr:wgrp-regular {level=3}
这是一个@thm:wgrp-regular的第二个证明。

1. 设$\gamma \in C$，并设$C'$是一个室。证明存在$\gamma' \in C'$，使得从$\gamma$到$\gamma'$的线段上没有点同时落在两个不同的镜面上。
2. 沿线段追踪，证明对反射之积$w$有$C' = wC$。
3. 证明：若$w = e$具有交换性质，则$wC = C$；且不使用数$n(w)$。
:::

::: exercise exr:wgrp-presentation {level=3}
这是@thm:wgrp-presentation中第1步的另一个证明。设$a$和$b$是$w$的两个最短词，它们的末字母满足$i \neq j$。设$m = m_{ij}$，设$W_{ij}$是由$s_i$和$s_j$生成的子群，设$u$是$wW_{ij}$中长度最小的元素，且满足$w = uv$。

1. 证明$u$把由$\alpha_i$和$\alpha_j$张成的空间中的每个正根都送到正根。证明$v$把这些根都送到负根。
2. 证明$\ell(w) = \ell(u) + m$，并找出$w$的两个最短词，它们分别以$i$和$j$结尾，且有相同的$X$。
3. 对$\ell(w)$作归纳，完成第1步。
:::

::: exercise exr:wgrp-a3-counts {level=3}
证明$\sum_{w \in W(A_n)} t^{\ell(w)} = \prod_{k=1}^n (1 + t + \dots + t^k)$。对$n = 3$求出系数。从一个含$n$个数的列表出发，每次插入最大的数，构造一个含$n + 1$个数的列表。
:::

::: exercise exr:wgrp-reflection-groups {level=4 source=coxeter1934}
设$G \neq \{e\}$是$E$上的有限正交变换群，由关于过$0$的超平面的反射生成。设$u_1, \dots, u_\ell$是$E$的一个基，并假设$G$把$L = \mathbb{Z}u_1 + \dots + \mathbb{Z}u_\ell$映到自身。

1. 对每个反射$s \in G$，证明$L$中含有一个与非零向量$s$的镜面正交的向量。设$\pm\alpha_s$为其中最短的那些。
2. 证明向量$\pm\alpha_s$在它们的张成空间中构成一个根系，$G$是其Weyl群（在正交补上取恒等扩展）。再证明每个Weyl群都把这样的集合$L$映到自身。
3. 正二十面体的对称群是有限的，由反射生成，且包含一个$72^\circ$的旋转。证明它不是$\mathbb{R}^3$中某个根系的Weyl群。
:::

::: exercise exr:wgrp-e8-eigenvalues {level=4 source=humphreys1990}
按第8.8节给$E_8$的简单根编号。则$(\alpha_i, \alpha_i) = 2$，且对$13$、$34$、$45$、$56$、$67$、$78$、$24$这些数对有$(\alpha_i, \alpha_j) = -1$，对其他数对有$0$。设$c = s_1s_2\cdots s_8$。

1. 设$U$为上三角矩阵，对角线上为$1$，且当$i < j$时，位置$(i, j)$处的元素为$(\alpha_i, \alpha_j)$。证明$c$在基$\Delta$下的矩阵为$-U^{-1}U^{\mathsf{T}}$。因此其特征多项式为$p(x) = \det(xU + U^{\mathsf{T}})$。
2. 证明 $p(x) = x^8 + x^7 - x^5 - x^4 - x^3 + x + 1$。
3. 证明$p(x)(x^5 + 1)(x^3 + 1) = (x^{15} + 1)(x + 1)$。求$c$的特征值及其阶。
:::
