---
title: 答案与解法
---

## 自测

::: answer chk:wgrp-opening
1. $s_1s_2 = (1\ 2)(2\ 3)$把$1$送到$2$，把$2$送到$3$（先到$3$，然后$3$不变），并把$3$送到$1$（先到$2$，再到$1$）。所以它是$(1\ 2\ 3)$。乘积$s_2s_1$是它的逆$(1\ 3\ 2)$。
2. $B_2$和$G_2$的群。它们包含旋转$90^\circ$和$60^\circ$，这些旋转的幂次包括旋转$180^\circ$。$A_2$的旋转是$120^\circ$的倍数，因此$-1$不在其中。
3. 由 $60^\circ$、$180^\circ$ 和 $300^\circ$ 实现的旋转，以及通过相对顶点的三条直线的反射。
:::

::: answer chk:wgrp-definition
1. $w\alpha = \varepsilon_2 - \varepsilon_3$ 的反射 $s_\alpha$ 是 $(1\ 2)$，且 $w(1\ 2)w^{-1}$ 交换 $w(1) = 2$ 和 $w(2) = 3$，因此是 $(2\ 3) = s_{w\alpha}$。
2. 由@eq:wgrp-product，阶为$6 \cdot 8 = 48$。
3. 它不在$W(D_3)$中，因为它做了三次变号。它在$W(D_4)$中，因为做了四次。
:::

::: answer chk:wgrp-simple
1. 反射$s_1$交换两个坐标。所以$\alpha_1 \mapsto -\alpha_1$、$\varepsilon_2 \mapsto \varepsilon_1$、$\varepsilon_1 \mapsto \varepsilon_2$，而$\varepsilon_1 + \varepsilon_2$不变。最后三个正根被置换，正如引理所述。
2. $\alpha_1 + \alpha_2 = s_1(\alpha_2)$，所以反射是$s_1s_2s_1$。从$\alpha_1 + \alpha_2 = s_2(\alpha_1)$我们还可以得到$s_2s_1s_2$。
3. 四个。该点是$v = \tfrac12(\varepsilon_1 + \varepsilon_2)$，因为$\langle v, \alpha_1\rangle = 0$且$\langle v, \varepsilon_2\rangle = 1$。轨道由这些点组成：$(\pm\tfrac12, \pm\tfrac12)$。
:::

::: answer chk:wgrp-length
1. 在$W(B_2)$中，有$(s_1s_2)^2 = -1$，其乘积为$-s_1$。这是反射$s_1s_2s_1s_2s_1 = s_2s_1s_2$，它使三个正根变为负根。因此长度为$3$。在$W(A_2)$中使用$s_1s_2s_1 = s_2s_1s_2$，得到$s_2s_1s_2s_2s_1 = s_2$，其长度为$1$。
2. 顺序错误的数值对是 $42$、$43$、$41$、$21$ 和 $31$。因此长度是 $5$。
3. $\ell(ws_1) = 4$和$\ell(w^{-1}) = 5$。是的：取$ws_1$的一个最短词，再添上字母$1$。它有五个字母，乘积为$w$。
:::

::: answer chk:wgrp-chambers
1. $wC$的相邻室是$ws_1C$和$ws_2C$。当$w = s_1s_2$时，它们分别是$s_1s_2s_1C$和$s_1C$。室$s_1(s_1s_2C)$是$s_2C$。
2. 闭室由$v_1 \geq v_2 \geq v_3 \geq 0$给出。因此我们把所有坐标都变为正数，并排好序：$(4, 2, 1)$。
3. 该点在闭室中。它与$\varepsilon_2 - \varepsilon_3$正交，也与$\varepsilon_3$正交。所以稳定子由$s_2$和$s_3$生成，由后两个坐标的$8$种带符号置换组成。轨道有$48/8 = 6$个点。
:::

::: answer chk:wgrp-longest
1. $w_0 = 4321$有$6$个逆序。一个最短词是$s_1s_2s_1s_3s_2s_1$。验证方法是：通过六次相邻交换，把序列$4321$排好序。
2. $N$在$B_3$中为$9$，在$D_4$中为$12$，在$A_n$中为$n(n + 1)/2$。
3. 由@prop:wgrp-longest和$\ell(w^{-1}) = k$可知，元素$w^{-1}w_0$的长度为$N - k$。将其最短词附加到给定词之后。结果的乘积为$w_0$，共$N$个字母。
:::

::: answer chk:wgrp-presentation
1. 对$B_3$：$m_{12} = 3$，$m_{23} = 4$，$m_{13} = 2$。对$D_4$：$m_{12} = m_{23} = m_{24} = 3$和$m_{13} = m_{14} = m_{34} = 2$。所有$m_{ii}$都等于$1$。
2. 对于$B_2$，$s_1$和$s_2$的像可以是任意两个符号，因为$(x_1x_2)^4$映射到$1$。所以共有四个同态。对于$A_2$，关系$(x_1x_2)^3$迫使符号相等。所以共有两个。
3. $x_1(x_3x_2x_3)x_2 = x_1(x_2x_3x_2)x_2 = x_1x_2x_3$。这个词是最短的，因为置换$s_1s_2s_3$就是序列$2341$，共有$3$个逆序。
:::

::: answer chk:wgrp-orders
1. 当$k = 3$时，该点满足$p = (0, 0, 1)$。在坐标中，我们可以取$(0, 0, 0, -1)$，但可以加上$W$所固定的向量。它的轨道有$4$个点。当$k = 2$时，子群置换前三个坐标，点$(0, 0, -1)$有$3$个像。当$k = 1$时，有$2$个。乘积为$24$。
2. $2N = \ell h_W = 7 \cdot 18 = 126$.
3. $c$是绕$90^\circ$旋转的旋转，满足$c\varepsilon_1 = \varepsilon_2$和$c\varepsilon_2 = -\varepsilon_1$。它的各次幂依次是$c$、$c^2 = -1$、$c^3 = c^{-1} = s_2s_1$和$c^4 = e$。所以$w_0 = c^2$。
:::

## 练习题

::: solution exr:wgrp-a2-elements

| $w$| 列表 |$w\alpha_1$|$w\alpha_2$|$\ell(w)$ |
| --- | --- | --- | --- | --- |
| $e$ | $123$ | $\alpha_1$ | $\alpha_2$ | $0$ |
| $s_1$ | $213$ | $-\alpha_1$ | $\alpha_1 + \alpha_2$ | $1$ |
| $s_2$ | $132$ | $\alpha_1 + \alpha_2$ | $-\alpha_2$ | $1$ |
| $s_1s_2$ | $231$ | $\alpha_2$ | $-\alpha_1 - \alpha_2$ | $2$ |
| $s_2s_1$ | $312$ | $-\alpha_1 - \alpha_2$ | $\alpha_1$ | $2$ |
| $s_1s_2s_1$ | $321$ | $-\alpha_2$ | $-\alpha_1$ | $3$ |

我们用$w\alpha_1 = \varepsilon_{w(1)} - \varepsilon_{w(2)}$和$w\alpha_2 = \varepsilon_{w(2)} - \varepsilon_{w(3)}$。这些长度是六边形中到$e$的距离。
:::

::: solution exr:wgrp-b2-lengths
这里 $s_1(v_1, v_2) = (v_2, v_1)$ 和 $s_2(v_1, v_2) = (v_1, -v_2)$。

| 词 |$(v_1, v_2)$的像 | 变为负根的正根 | 长度 |
| --- | --- | --- | --- |
| $e$ | $(v_1, v_2)$ | 无 | $0$ |
| $s_1$ | $(v_2, v_1)$ | $\varepsilon_1 - \varepsilon_2$ | $1$ |
| $s_2$ | $(v_1, -v_2)$ | $\varepsilon_2$ | $1$ |
| $s_1s_2$ | $(-v_2, v_1)$ | $\varepsilon_2$, $\varepsilon_1 + \varepsilon_2$ | $2$ |
| $s_2s_1$ | $(v_2, -v_1)$ | $\varepsilon_1 - \varepsilon_2$, $\varepsilon_1$ | $2$ |
| $s_1s_2s_1$ | $(-v_1, v_2)$ | $\varepsilon_1 - \varepsilon_2$, $\varepsilon_1$, $\varepsilon_1 + \varepsilon_2$ | $3$ |
| $s_2s_1s_2$ | $(-v_2, -v_1)$ | $\varepsilon_2$, $\varepsilon_1$, $\varepsilon_1 + \varepsilon_2$ | $3$ |
| $s_1s_2s_1s_2$|$(-v_1, -v_2)$| 全部四个 |$4$ |

字母的数量等于每行根的数量。因此，根据@prop:wgrp-length-inversions，所有词都是最短词。
:::

::: solution exr:wgrp-minus-one
1. $s_1s_2$把$(v_1, v_2)$送到$s_1(v_1, -v_2) = (-v_2, v_1)$。作用两次，得到$(-v_1, -v_2)$。
2. $W(A_2)$中的一个元素把$\varepsilon_1 - \varepsilon_2$送到$\varepsilon_{w(1)} - \varepsilon_{w(2)}$。对$w = -1$，我们需要$w(1) = 2$和$w(2) = 1$。同样，$\varepsilon_2 - \varepsilon_3$给出$w(2) = 3$。这是矛盾的。
3. 对于$\beta \in \Phi^+$，根$-w\beta$为负当且仅当$w\beta$为正。因此$n(-w) = N - n(w)$，且$n$是由@prop:wgrp-length-inversions给出的长度。
:::

::: solution exr:wgrp-reading
在第$a$步中，画廊越过$s_{i_1}\cdots s_{i_{a-1}}(\alpha_{i_a})$的镜面。对于$(1, 2)$，这两个镜面依次是$\alpha_1$和$s_1(\alpha_2) = \alpha_1 + \alpha_2$的镜面。画廊终止于$s_1s_2C$，即标号为$(1\ 2\ 3)$的房间。对于$(2, 1)$，这两个镜面依次是$\alpha_2$和$s_2(\alpha_1) = \alpha_1 + \alpha_2$的镜面。画廊终止于$s_2s_1C$，即标号为$(1\ 3\ 2)$的房间。第一个画廊逆时针转，第二个画廊顺时针转。
:::

::: solution exr:wgrp-finite
1. 每个反射$s_\beta$把$\Phi$映为$\Phi$，因此对每个$j$，$w\alpha_j$都是根。由（B2）知，它是$\Delta$的整系数线性组合。它的系数是$w$的矩阵的第$j$列。因此对$\ell$列中的每一列，最多有$\lvert\Phi\rvert$种选择，矩阵最多有$\lvert\Phi\rvert^\ell$个。线性映射由它的矩阵决定。
2. 设$t = ws_\alpha w^{-1}$。若$(v, w\alpha) = 0$，则$(w^{-1}v, \alpha) = 0$，因为$w$保持内积。所以$s_\alpha w^{-1}v = w^{-1}v$且$tv = v$。又有$t(w\alpha) = ws_\alpha(\alpha) = -w\alpha$。反射$s_{w\alpha}$在垂直于$w\alpha$的超平面上和在$w\alpha$上的作用相同。这些向量张成$E$，所以$t = s_{w\alpha}$。
:::

::: solution exr:wgrp-simple-permutes
对实数$t > 0$，设$\gamma$是满足$(\gamma, \alpha_i) = t$、且对$j \neq i$有$(\gamma, \alpha_j) = 1$的向量。它存在，因为$\Delta$是$E$的一组基，并且它属于$C$。设$\beta = \sum_j k_j\alpha_j$是满足$\beta \neq \alpha_i$的正根。由（R2），存在$k_j$（$j \neq i$）使得$1$，从而$(\gamma, \beta) \geq 1$。$\langle\gamma, \alpha_i\rangle\lvert(\alpha_i, \beta)\rvert$是$t$乘以依赖于$\beta$的常数。这样的$\beta$只有有限个，所以当$t$足够小时，对它们都有$1$。

于是对每个正的$\beta \neq \alpha_i$，有$(s_i\gamma, \beta) = (\gamma, \beta) - \langle\gamma, \alpha_i\rangle(\alpha_i, \beta) > 0$，并且$(s_i\gamma, \alpha_i) = -t < 0$。因为$(\gamma, s_i\beta) = (s_i\gamma, \beta) > 0$且$\gamma \in C$，所以根$s_i\beta$是正的。它不是$\alpha_i$，因为$s_i(-\alpha_i) = \alpha_i$且$\beta \neq -\alpha_i$。因此$s_i$把$\Phi^+ \setminus \{\alpha_i\}$映到自身。它是单射，而该集合是有限的，所以它是该集合上的一个置换。
:::

::: solution exr:wgrp-length-inversions
设$u_a = s_{i_{a+1}}\cdots s_{i_k}$。则$\gamma_a = u_a^{-1}(\alpha_{i_a})$。

1. 由@prop:wgrp-finite的第3部分，$s_{\gamma_a} = u_a^{-1}s_{i_a}u_a$。因为$w = s_{i_1}\cdots s_{i_a}u_a$，所以$ws_{\gamma_a} = s_{i_1}\cdots s_{i_a}s_{i_a}u_a = s_{i_1}\cdots s_{i_{a-1}}u_a$。

2. 假设$\gamma_a = \pm\gamma_b$，其中$a < b$。则$s_{\gamma_a} = s_{\gamma_b}$。由第1部分，去掉$i_a$的词与去掉$i_b$的词乘积相同。两边消去首尾相同的字母，得到
$$ s_{i_{a+1}}\cdots s_{i_b} = s_{i_a}s_{i_{a+1}}\cdots s_{i_{b-1}} . $$
左乘$s_{i_a}$，得$s_{i_a}s_{i_{a+1}}\cdots s_{i_b} = s_{i_{a+1}}\cdots s_{i_{b-1}}$。所以$w$是$k - 2$个字母的词之积，矛盾。

3. 设$\beta_k = \beta$且$\beta_{a-1} = s_{i_a}\beta_a$，于是$\beta_a = u_a\beta$。把@lem:wgrp-simple-permutes分别用于$\beta_a$和$-\beta_a$，则$\beta_a$与$\beta_{a-1}$异号当且仅当$\beta_a = \pm\alpha_{i_a}$。这意味着$\beta = \pm\gamma_a$。由第2部分，至多有一个$a$满足这一点。所以$w\beta = \beta_0$为负当且仅当$\beta$是根$\pm\gamma_a$之一。对每个$a$，$\gamma_a$与$-\gamma_a$中恰有一个为正，而且由第2部分，这$k$个正根互不相同。所以$n(w) = k = \ell(w)$。
:::

::: solution exr:wgrp-longest
*存在性。* $W$是有限的，因此存在$w$，其长度最大。那么对每一个$i$都有$\ell(ws_i) < \ell(w)$。由@prop:wgrp-length-inversions的第2部分可知，每一个$w\alpha_i$都是负数。正根是$\alpha_i$的线性组合，系数为$\geq 0$。因此它的像就是负根的线性组合，且系数相同，结果仍是负数。所以$w(\Phi^+) \subseteq \Phi^-$。两个集合都有$N$个元素，因此它们相等。

*唯一性。* 若$w(\Phi^+) = w'(\Phi^+) = \Phi^-$，则$w^{-1}w'$把$\Phi^+$映到$\Phi^+$。所以它的长度为$0$，从而$w = w'$。

*长度。* $\ell(w) = n(w)$至多为$N$，且等于$N$当且仅当$w$把每个正根都变为负根。所以$\ell(w_0) = N$，其他所有元素都更短。

*平方。* 元素$w_0^{-1}$把$\Phi^-$映为$\Phi^+$，因此把$\Phi^+ = -\Phi^-$映为$-\Phi^+ = \Phi^-$。由唯一性，$w_0^{-1} = w_0$。

*公式。* 对$\beta \in \Phi^+$，令$\beta' = -w_0\beta$。映射$\beta \mapsto \beta'$是$\Phi^+$的一个置换，并且$ww_0\beta = -w\beta'$。所以$ww_0$使$\beta$为负当且仅当$w$保持$\beta'$为正，且$\ell(ww_0) = N - \ell(w)$。将此用于$w^{-1}$，并对$x = w_0w$用$\ell(x) = \ell(x^{-1})$。于是得到$\ell(w_0w) = \ell(w^{-1}w_0) = N - \ell(w)$。
:::

::: solution exr:wgrp-dn
1. 设对$w\varepsilon_i = c_i\varepsilon_{\sigma(i)}$，有$\chi(w) = c_1c_2\cdots c_n$。若$w'\varepsilon_i = c'_i\varepsilon_{\sigma'(i)}$，则$w'w\varepsilon_i = c_ic'_{\sigma(i)}\varepsilon_{\sigma'\sigma(i)}$。当$i$遍历所有下标时，$\sigma(i)$也遍历所有下标。所以$\chi(w'w) = \chi(w')\chi(w)$，并且$\chi$是从$W(B_n)$到$\{1, -1\}$的同态。它是满射，因为单次符号变化的值为$-1$。它的核是$H$，所以$H$是含$2^nn!$个元素一半的子群。

2. 在$\varepsilon_i - \varepsilon_j$上的反射没有符号变化，在$\varepsilon_i + \varepsilon_j$上的反射有两个符号变化。这些都是$W(D_n)$的生成元，所以$W(D_n) \subseteq H$。

3. 设$t_{ij}$是$\varepsilon_i - \varepsilon_j$和$\varepsilon_i + \varepsilon_j$上两个反射的乘积。第二个反射把$\varepsilon_i$映为$-\varepsilon_j$，把$\varepsilon_j$映为$-\varepsilon_i$，第一个反射交换$\varepsilon_i$和$\varepsilon_j$。所以$t_{ij}$改变$i$和$j$处的符号，而固定其余$\varepsilon_m$个位置。设$w \in H$，并设$\sigma$是它的置换。根$\varepsilon_i - \varepsilon_j$上的反射生成坐标的所有置换，所以$\sigma \in W(D_n)$作为线性映射。映射$\sigma^{-1}w$把每个$\varepsilon_i$映为$c_i\varepsilon_i$，满足$c_i = -1$的位置有偶数个。把这些位置两两分组，则$\sigma^{-1}w$是映射$t_{ij}$的乘积。所以$w \in W(D_n)$。
:::

::: solution exr:wgrp-b3-orbits
五个点都在闭室$v_1 \geq v_2 \geq v_3 \geq 0$中。由@prop:wgrp-stabilizer，固定$v$的简单反射生成稳定子。

| $v$ | 固定$v$的简单反射 | 稳定子的阶数 | 轨道的大小 |
| --- | --- | --- | --- |
| $(1, 0, 0)$ | $s_2$, $s_3$ | $8$ | $6$ |
| $(1, 1, 0)$ | $s_1$, $s_3$ | $4$ | $12$ |
| $(1, 1, 1)$ | $s_1$, $s_2$ | $6$ | $8$ |
| $(2, 1, 0)$ | $s_3$ | $2$ | $24$ |
| $(3, 2, 1)$ | 无 | $1$ | $48$ |

第一行中，$s_2$和$s_3$生成类型为$B_2$的韦伊群。第二行中的两个反射可交换。第三行中，它们生成坐标的所有置换。大小是$48$除以阶数。取顶点为$(\pm1, \pm1, \pm1)$的立方体。第一个轨道由$6$个面的中心组成。第二个由$12$条棱的中点组成，第三个由$8$个顶点组成。
:::

::: solution exr:wgrp-compute
1. `Order(Pairings(rootsys.SimpleE(7)))`返回$2903040$。链的各个轨道大小为$56, 27, 16, 10, 3, 2, 2$。
2. `Orbit(a, p, 8)`与`a = Pairings(rootsys.SimpleE(8))`、`p = [0 0 0 0 0 0 0 1]`一起返回$240$个点。对$240$个根$\beta$中的每一个，计算数值$\langle\beta, \alpha_j\rangle$。其中一个根的数值为$(0, \dots, 0, 1)$。所以该轨道由根组成，其元素个数等于$\Phi$。所以它是$\Phi$。
3. $v$的稳定子由$s_1, \dots, s_7$生成（@prop:wgrp-stabilizer），所以它是$W(E_7)$。由轨道-稳定子定理，得$\lvert W(E_8)\rvert = 240 \cdot 2903040 = 696729600$。
:::

::: solution exr:wgrp-lean
程序库把这一事实作为引理，配对与指标是它的参数。

```lean
import Mathlib

example (ι R M N : Type*) [CommRing R] [AddCommGroup M] [Module R M]
    [AddCommGroup N] [Module R N] (P : RootPairing ι R M N) (i : ι) :
    RootPairing.Equiv.reflection P i ∈ P.weylGroup := by
  exact P.reflection_mem_weylGroup i
```

韦伊群定义为反射生成的子群，每个生成元都在其中。
:::

::: solution exr:wgrp-generated
1. 设$\gamma \in C$。群$W' \subseteq W$是有限的，所以可以选取$w \in W'$，使$(w\gamma', \gamma)$尽可能大。对每个$i$，也有$s_iw \in W'$。所以$(w\gamma', \gamma) \geq (s_iw\gamma', \gamma) = (w\gamma', \gamma) - \langle w\gamma', \alpha_i\rangle(\alpha_i, \gamma)$，且$\langle w\gamma', \alpha_i\rangle \geq 0$。这个数不是$0$，因为$w\gamma'$是正则的。所以$w\gamma' \in C$。

2. 对$\delta \neq \pm\beta$，由（R2），超平面$P_\delta$与$P_\beta$不同，所以$P_\delta \cap P_\beta$是$P_\beta$的真子空间。实向量空间不是有限个真子空间的并。因此存在$q \in P_\beta$，使得对所有$\delta \neq \pm\beta$都有$(q, \delta) \neq 0$。取$\gamma' = q + t\beta$，其中$t > 0$。则$(\gamma', \beta) = t(\beta, \beta)$变为$0$，且$t$，而$(\gamma', \delta)$变为$(q, \delta) \neq 0$。所以小的$t$具有该性质。特别地，$\gamma'$是正则的。

3. 由于$w\gamma' \in C$和$(w\gamma', w\beta) = (\gamma', \beta) > 0$，根$w\beta$是正的。假设它不是单根。基由这样的正根组成：它们不能写成两个正根之和（@thm:rsys-base-exists）。所以$w\beta = \delta_1 + \delta_2$，其中$\delta_1, \delta_2 \in \Phi^+$。两者都不是$\pm w\beta$：否则另一个就是$0$或$2w\beta$。所以$w^{-1}\delta_1$和$w^{-1}\delta_2$都不是$\pm\beta$。数$(\gamma', w^{-1}\delta_1) = (w\gamma', \delta_1)$和$(\gamma', w^{-1}\delta_2)$都是正的，由第2部分知它们都大于$(\gamma', \beta)$。但它们的和是$(\gamma', \beta)$，矛盾。所以$w\beta = \alpha_i$，其中$i$。

于是$\beta = w^{-1}\alpha_i$，且$w^{-1} \in W'$，这就是定理的第1部分。由@prop:wgrp-finite的第3部分，$s_\beta = w^{-1}s_iw \in W'$。所以$W'$包含$W$的所有生成元。
:::

::: solution exr:wgrp-regular
1. 设$P_\beta \neq P_\delta$是两面镜子。若从$\gamma$到$\gamma'$的线段上有一点$q \in P_\beta \cap P_\delta$，则$q \neq \gamma$，且$\gamma'$在过$\gamma$和$q$的直线上。所以$\gamma'$在$\gamma$和$P_\beta \cap P_\delta$的张成空间中，它的维数至多为$\ell - 1$。这样的子空间只有有限个。室$C'$是非空开集，所以不完全包含在这些子空间的并集中。取$\gamma' \in C'$在这些子空间之外。

2. 该线段与镜面相交于有限个点$q_1, \dots, q_r$，按此顺序排列，且每个点只在一个镜面$P_{\beta_a}$上。在相邻两点之间，线段停留在同一个室中。设这些室为$D_0 = C, D_1, \dots, D_r = C'$。我们证明$D_a = s_{\beta_a}D_{a-1}$。$D_{a-1}$和$D_a$中的点可以在线段上任意接近$q_a$，且在$P_{\beta_a}$的两侧。对根$\delta \neq \pm\beta_a$，有$(q_a, \delta) \neq 0$，所以在$q_a$附近，所有点都在$P_\delta$的同一侧。反射$s_{\beta_a}$固定$q_a$，并保持距离。因此它把靠近$q_a$的点$x \in D_{a-1}$映到$P_{\beta_a}$另一侧、靠近$q_a$的点，且仍在其他每个镜面的同一侧。这个点是$D_a$中的点。反射把室映成室，所以$s_{\beta_a}D_{a-1} = D_a$。因此$C' = s_{\beta_r}\cdots s_{\beta_1}C$。

3. 设$wC = C$。由@eq:wgrp-equivariant得$w\Delta = \Delta$，所以对每个$j$，$w\alpha_j$都是正的。假设$w \neq e$，取$w$中满足$k \geq 1$和$j = i_k$的一个最短词$(i_1, \dots, i_k)$。$w' = ws_j$是$(i_1, \dots, i_{k-1})$的乘积，且$w'\alpha_j = -w\alpha_j$是负的。由@lem:wgrp-deletion的第1部分，$w = w's_j$是去掉这个词的一个字母后得到的乘积。所以$w$有一个含$k - 2$个字母的词，矛盾。对另一个室$C' = uC$，等式$wC' = C'$给出$u^{-1}wuC = C$，所以$w = e$。
:::

::: solution exr:wgrp-presentation
1. 元素$us_i$和$us_j$在$wW_{ij}$中，所以它们不短于$u$。所以$u\alpha_i$和$u\alpha_j$是正的（@prop:wgrp-length-inversions）。$\alpha_i$和$\alpha_j$张成空间中的正根，是两个元素的组合，系数$\geq 0$。所以它在$u$下的像是系数为$\geq 0$的根，并且是正的。由于$a$以$i$结尾，$b$以$j$结尾，有$\ell(ws_i) < \ell(w)$和$\ell(ws_j) < \ell(w)$。所以$w\alpha_i = u(v\alpha_i)$和$w\alpha_j = u(v\alpha_j)$是负的。根$v\alpha_i$在$\alpha_i$和$\alpha_j$的张成空间中。若它是正的，它在$u$下的像也是正的。所以$v\alpha_i$是负的，$v\alpha_j$也是负的。所以$v$把张成空间中的每个正根都映成负根。

2. 根在张成的空间中构成一个秩为$2$的根系$\Psi$，其基为$\alpha_i, \alpha_j$，共有$m$个正根，依据$m_{ij}$和@thm:rsys-rank-two的表格。我们统计根$\beta \in \Phi^+$的$w\beta \in \Phi^-$。若$\beta \in \Psi$，则$w\beta = u(v\beta)$为负（由第1部分可知），从而得到$m$个根。元素$v$将位于$\Psi$之外的正根进行置换，因为$s_i$和$s_j$通过@lem:wgrp-simple-permutes实现这种置换。因此，位于$\Psi$之外且具有$u(v\beta)$负值的$\beta$的数量，等于位于$\Psi$之外且具有$u\beta'$负值的$\beta'$的数量。由第1部分可知，该数量为$n(u)$。所以$\ell(w) = \ell(u) + m$。

由第1部分，$v$是$\Psi$的韦伊群$W_{ij}$的最长元素，它的最短词含$m$个字母$i$和$j$。相邻的两个相同字母会消去，所以这样的词是交替的。含$m$个字母的两个交替词由@eq:wgrp-braid有相同的乘积，所以它们都是$v$的词。记它们为$d_i$和$d_j$，前者以$i$结尾，后者以$j$结尾。设$g$为$u$的一个最短词。则$(g, d_i)$和$(g, d_j)$是$w$中含$\ell(u) + m$个字母的词，所以都是最短词。由$G$中的@eq:wgrp-braid，$X(d_i) = X(d_j)$。所以$X(g, d_i) = X(g, d_j)$。

3. 我们对$\ell(w)$用归纳法。当$\ell(w) = 0$时，只有一个词。设$\ell(w) > 0$。若$w$的两个最短词的末字母相同，都是$i$，就去掉这个字母，得到$ws_i$的两个最短词，由归纳法它们的$X$相同。所以两个词的$X$相同。若末字母不同，为$i \neq j$，则用第2部分。
$$ X(a) = X(g, d_i) = X(g, d_j) = X(b) . $$
:::

::: solution exr:wgrp-a3-counts
$W(A_n) = S_{n+1}$的元素是数字$1, \dots, n + 1$的列表，它的长度是逆序对的个数。从列表中删去数$n + 1$，剩下数字$1, \dots, n$的列表，不含$n + 1$的对子不变。若$j$个数在$n + 1$的右边，则$n + 1$恰好出现在$j$个逆序对中。反过来，对每个数字$n$的列表，对每个$j = 0, 1, \dots, n$，把$n + 1$插入的方法恰有一种，使它右边有$j$个数。所以
$$ \sum_{w \in W(A_n)} t^{\ell(w)} = (1 + t + \dots + t^n)\sum_{w \in W(A_{n-1})} t^{\ell(w)} , $$
其中，当$n = 1$时，最后一项的和为$1$。由归纳法得到乘积。当$n = 3$时，得到
$$ (1 + t)(1 + t + t^2)(1 + t + t^2 + t^3) = (1 + 2t + 2t^2 + t^3)(1 + t + t^2 + t^3) = 1 + 3t + 5t^2 + 6t^3 + 5t^4 + 3t^5 + t^6 . $$
系数是@fig:wgrp-length-a3中的个数。
:::

::: solution exr:wgrp-reflection-groups
1. 向量$u_1, \dots, u_\ell$是$E$的基，且$s$不是恒等映射。所以存在$j$，使得$su_j \neq u_j$。向量$u_j - su_j$在$L$中，不是$0$，且与$s$的镜面正交。有界集只含$L$中有限多个点。所以在与镜面垂直的直线上，存在$L$中最短的非零向量。

2. 设$\Phi$为所有$\pm\alpha_s$的集合。

- $\alpha_s$所在直线上的每个$L$中的向量都是$\alpha_s$的整数倍。否则，减去$\alpha_s$的最接近的整数倍，就得到这条直线上$L$中一个更短的非零向量。
- $\Phi$是有限的，因为$G$是有限的，且它不含$0$。在每条直线上，它或者含两个相反向量，或者一个也没有。这就给出了$\Phi$张成空间中的(R2)，以及(R1)。
- 设$g \in G$。则$gL = L$，因为$gL \subseteq L$且$g^{-1}L \subseteq L$。映射$gsg^{-1}$是关于与$g\alpha_s$正交的超平面的反射。它属于$G$，且$g$把$L$中在$\alpha_s$所在直线上的向量映到$g\alpha_s$所在直线上的向量。所以$g\alpha_s$是最短的，且$g\alpha_s \in \Phi$。对反射$s' \in G$取$g = s'$，这就是(R3)。
- 对$\alpha, \beta \in \Phi$，向量$\beta - s_\alpha\beta = \langle\beta, \alpha\rangle\alpha$在$L$中。由第一点，$\langle\beta, \alpha\rangle$是整数。这就是(R4)。

所以$\Phi$是其张成空间$E'$中的根系。$\Phi$的反射就是$G$中的反射，它们生成$G$。它们固定与$E'$正交的向量。所以$G$是$\Phi$的韦伊群，再把这些向量上的映射取为恒等映射。

反过来，设$W$是$E$中根系的韦伊群，其基为$\Delta$。根格$Q$是$\Delta$的整数线性组合构成的集合（@def:rsys-root-lattice），每个$s_\alpha$都将它映到自身。所以$Q$是对$W$的一个这样的集合$L$。

3. 将$\mathbb{R}^3$旋转$72^\circ$的迹为$1 + 2\cos72^\circ = \tfrac12(1 + \sqrt5)$，而这不是整数。若该群是$\mathbb{R}^3$中某根系的韦伊群，则由第2部分，它会把某个集合$L$映到自身。每个元素在基$u_1, u_2, u_3$下的矩阵将有整数元素，其迹将是整数。迹与基无关，矛盾。

Coxeter找到了所有由反射生成的有限群[@coxeter1934]。不可约的这些群是：不可约根系的韦伊群、正多边形的对称群，以及另外两个：二十面体群，和$\mathbb{R}^4$中含$120$个十二面体的正多面体的对称群。对正多边形，当$m$边形且$m \geq 3$时，其对称群中只有$m = 3, 4, 6$的才是韦伊群（@exr:rsys-coxeter）。
:::

::: solution exr:wgrp-e8-eigenvalues
设 $g_{ij} = (\alpha_i, \alpha_j)$。所有根都有 $(\alpha, \alpha) = 2$，因此 $\langle v, \alpha_i\rangle = (v, \alpha_i)$。$g_{ij}$ 的矩阵是 $U + U^{\mathsf{T}}$。

1. 设$v = \sum x_j\alpha_j$，且$cv = \sum y_j\alpha_j$。反射$s_i$只改变$\alpha_i$的系数。在$c$中，反射$s_8$先作用，$s_1$最后作用。当$s_i$作用时，下标$j > i$的系数已经是最终值$y_j$，而下标$j \leq i$的系数仍是$x_j$。所以
$$ y_i = x_i - \sum_{j \leq i} g_{ij}x_j - \sum_{j > i} g_{ij}y_j . $$
由于$g_{ii} = 2$，这是$y_i + \sum_{j > i} g_{ij}y_j = -x_i - \sum_{j < i} g_{ij}x_j$。在矩阵中表示为$Uy = -U^{\mathsf{T}}x$。所以$c$的矩阵是$-U^{-1}U^{\mathsf{T}}$。利用$\det U = 1$可得$\det(xI + U^{-1}U^{\mathsf{T}}) = \det(xU + U^{\mathsf{T}})$。

2. 矩阵$xU + U^{\mathsf{T}}$的对角线上是$x + 1$。对于七个数对$i < j$，它在位置$(i, j)$处是$-x$，在位置$(j, i)$处是$-1$。画一个图，顶点为$1, \dots, 8$，每个数对连一条边：这是路径$1, 3, 4, 5, 6, 7, 8$，再加上顶点$2$与$4$相连。用同样的规则，可以为此图的每一部分写出矩阵。设$i$是一个只有一个邻点$j$的顶点。行列式先沿第$i$行展开，这一行有两个非零项，再沿第$i$列展开：
$$ p_{\text{graph}} = (x + 1)\,p_{\text{graph without } i} - x\,p_{\text{graph without } i, j} . $$
设$P_n$为有$n$个顶点的路径的行列式，且$P_0 = 1$，$P_1 = x + 1$。那么$P_n = (x + 1)P_{n-1} - xP_{n-2}$，由归纳法得$P_n = 1 + x + \dots + x^n$。对于我们的图，取$i = 2$，$j = 4$。去掉这两个顶点后，只剩路径$1, 3$和$5, 6, 7, 8$。因此
$$ p = (x + 1)P_7 - xP_2P_4 . $$
这里$(x + 1)P_7 = 1 + 2x + 2x^2 + \dots + 2x^7 + x^8$，而$P_2P_4 = 1 + 2x + 3x^2 + 3x^3 + 3x^4 + 2x^5 + x^6$。它们的差是$p = x^8 + x^7 - x^5 - x^4 - x^3 + x + 1$。

3. 我们有$(x^5 + 1)(x^3 + 1) = x^8 + x^5 + x^3 + 1$。用$p$乘以每一项再相加。除了$x^{16} + x^{15} + x + 1 = (x^{15} + 1)(x + 1)$，其余各项都抵消了。

$x^{15} + 1$的根是满足$z^{15} = -1$的$15$个数$z$。它们作为单位根的阶是$2d$，其中$d$整除$15$，所以阶是$2$、$6$、$10$或$30$。$x^5 + 1$的根是阶为$2$或$10$的根，$x^3 + 1$的根是阶为$2$或$6$的根。这些多项式都没有重根。右边$-1$是二重根，左边已知的两个因式各贡献一个。所以$p$的根正是阶恰好为$30$的数。它们是$e^{2\pi ik/30}$，其中$k = 1, 7, 11, 13, 17, 19, 23, 29$，共八个不同的数。

所以$c$有八个不同的特征值，并且在$\mathbb{C}$上可对角化。其$k$次幂等于单位矩阵，当且仅当所有特征值的$k$次幂为$1$。因此$c$的阶为$30$，且$h_W = 30$。
:::
