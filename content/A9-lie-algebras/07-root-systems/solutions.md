---
title: 答案与解法
---

## 自我检测

::: answer chk:rsys-opening
1. $\varepsilon_1$的镜像会改变第一个坐标的符号，因此$\beta$变为$-\varepsilon_1 + \varepsilon_2$。$\beta$的镜像将$\varepsilon_1$映射为$\varepsilon_1 - (\varepsilon_1 + \varepsilon_2) = -\varepsilon_2$。
2. $A_2$中，根之间的夹角是$60^\circ$的倍数，因此没有一个根与另一个根正交。$B_2$中，每个根都与另一个长度相同的根正交。
3. 由$2\cos45^\circ = \sqrt2$可知。这不是整数。
:::

::: answer chk:rsys-axioms
1. 第一组满足除（R2）以外的所有公理。第二组满足（R1）和（R2）。（R4）成立：取$\alpha = \tfrac12(\varepsilon_1 + \varepsilon_2)$，可得$\langle\varepsilon_i, \alpha\rangle = 2$和$\langle\alpha, \varepsilon_i\rangle = 1$。（R3）不成立，因为$s_{\varepsilon_1}(\alpha) = \tfrac12(-\varepsilon_1 + \varepsilon_2)$不在该集合中。
2. 是。六个根的长度都相同，且$f$把根映成根。所以对所有的根$\alpha, \beta$，$(f(\beta), f(\alpha)) = \tfrac12\langle\beta, \alpha\rangle(\alpha, \alpha) = (\beta, \alpha)$。这些根张成平面，所以$f$保持内积。
3. $\alpha^\vee = 2\alpha/2 = \alpha$，所以 $\Phi^\vee = \Phi$。
:::

::: answer chk:rsys-pairs
1. $s_\alpha(\beta) = \beta - 3\alpha$是根，$\beta$沿$\alpha$的根链没有间隙。所以$\beta - \alpha$、$\beta - 2\alpha$和$\beta - 3\alpha$都是根。第四个是$\alpha - \beta$。
2. 不能。如果夹角不是$90^\circ$，则长度的平方比是$1$、$2$或$3$，而不是$5$。两个根互为相反数时，平方比是$1$。
3. $\beta$沿$\alpha$的根链有$r = 0$和$q \geq 1$，因为$\beta - \alpha \notin \Phi$。（这里$\beta \neq \pm\alpha$，因为$2\alpha$和$0$不是根。）所以$\langle\beta, \alpha\rangle = -q < 0$，符号为负。
:::

::: answer chk:rsys-rank-two
1. $B_2$。其余情况中，夹角是$90^\circ$、$60^\circ$或$30^\circ$的倍数。
2. $B_2$和$G_2$中，分别在$A_1 \times A_1$中的有。$A_2$中没有。
3. 维度是$2 + \lvert\Phi\rvert$，所以它是$6$、$8$、$10$或$14$。
:::

::: answer chk:rsys-bases
1. 一个基有两个根，它们的夹角是钝角或直角，且互为相反数，所以这个角是$120^\circ$。与$\alpha$成这个角的根是$\beta$和$-(\alpha + \beta)$。$\{\alpha, \beta\}$和$\{\alpha, -\alpha - \beta\}$都是基。对于第二个基，$-\beta = \alpha + (-\alpha - \beta)$是第三个正根。
2. 它对$B_2$不是正则的，因为它与$\varepsilon_1 - \varepsilon_2$正交。它对$A_1 \times A_1$是正则的，因为$(\gamma, \pm\varepsilon_i) = \pm1$。
3. $-\Delta$是$E$的一个基。在$-\Delta$下，根的系数变号，所以它们仍全部$\geq 0$或全部$\leq 0$。$-\Delta$的正根是$\Phi^-$的元素。
:::

::: answer chk:rsys-chambers
1. $v_1 > v_2 > 0$ 是 $45^\circ$ 中位于正第一轴与对角线之间的部分。
2. $-\Delta$：对于$\gamma \in C(\Delta)$，对面的腔室包含$-\gamma$，且$(-\gamma, -\alpha) > 0$对于$\alpha \in \Delta$。
3. 两个。$\pm\alpha$的镜像对应直线$E$上的点$0$，它留下两条射线。
:::

::: answer chk:rsys-heights
1. $A_2$：$\alpha_1$和$\alpha_2$的高为$1$，$\alpha_1 + \alpha_2$的高为$2$。$B_2$，短根为$\alpha_2$：$\alpha_1$和$\alpha_2$的高为$1$，$\alpha_1 + \alpha_2$的高为$2$，$\alpha_1 + 2\alpha_2$的高为$3$。
2. $\varepsilon_i - \varepsilon_j = \alpha_i + \alpha_{i+1} + \dots + \alpha_{j-1}$的高度是$j - i$。
3. 它在$Q$中，因为它的系数是整数。由（R2），它不是根，因为$\alpha_1 + \alpha_2$是根。
:::

::: answer chk:rsys-irreducible
1. 秩为$2 + 2 = 4$，共有$6 + 8 = 14$个根。向量$v = v_1 + v_2$是正则的，当且仅当$v_1$和$v_2$分别是两部分的正则向量，且两部分的符号相互独立。所以共有$6 \cdot 8 = 48$个室。
2. 由@thm:rsys-rank-two，在秩$2$时没有。在秩$3$时，$A_1$与$B_2$的正交并集有$2 + 8 = 10$个根。
3. $\Phi$的秩是$1$，所以$\Phi = \{\alpha, -\alpha\}$。这两个根不正交，因此$\Phi$不可约，由@thm:rsys-simple-irreducible可知$L$是单的。
:::

::: answer chk:rsys-classical
1. 它们是$\varepsilon_1, \varepsilon_2, \varepsilon_3$和$\varepsilon_i \pm \varepsilon_j$，属于$i < j$，共九个。用$\varepsilon_1 = \alpha_1 + \alpha_2 + \alpha_3$和$\varepsilon_2 = \alpha_2 + \alpha_3$得到$\varepsilon_1 + \varepsilon_2 = \alpha_1 + 2\alpha_2 + 2\alpha_3$，高度为$5$。
2. $B_4$和$C_4$有$32$个根，而$D_4$有$24$个。$C_4$的长根是$8$向量$\pm2\varepsilon_i$。
3. $\varepsilon_1$在$B_n$中且不在$B_n^\vee = C_n$中。对于第二个问题，计算满足某些根$\beta \neq \pm\alpha$具有$\langle\beta, \alpha\rangle = \pm2$的根$\alpha$的个数。同构保持这个数量。由@prop:rsys-pairs可知，这样的$\alpha$比$\beta$短，因此是短根，且每一个短根都是这种类型。$B_3$有$6$个短根，$C_3$有$12$个。
:::

## 练习题

::: solution exr:rsys-b2-axioms
这个集合有$8$个元素，包含基$\varepsilon_1, \varepsilon_2$，不包含$0$。这是（R1）。根的倍数$c\alpha$的坐标必须再次属于$\{0, 1, -1\}$，所以$c = \pm1$。这是（R2）。反射是

| $\alpha$ | $s_\alpha(x, y)$ | $\langle(x, y), \alpha\rangle$ |
| --- | --- | --- |
| $\varepsilon_1$ | $(-x, y)$ | $2x$ |
| $\varepsilon_2$ | $(x, -y)$ | $2y$ |
| $\varepsilon_1 + \varepsilon_2$ | $(-y, -x)$ | $x + y$ |
| $\varepsilon_1 - \varepsilon_2$ | $(y, x)$ | $x - y$ |

$\Phi$由坐标在$\{0, 1, -1\}$中的非零向量构成。每个$s_\alpha$会改变符号或交换坐标，因此它将$\Phi$映射到自身。这是（R3）。最后一列在$\Phi$上具有整数值，所以（R4）成立。这些值在短$\alpha$上为$0, \pm2$，在长$\alpha$上为$0, \pm1, \pm2$。
:::

::: solution exr:rsys-g2-positive
1. 正根在表中。短根有$(\beta, \beta) = 2$，长根有$(\beta, \beta) = 6$。

| 根 | 坐标 | 长度 | $(\beta, \gamma)$ |
| --- | --- | --- | --- |
| $\alpha_1$ | $(1, -1, 0)$ | 短 | $1$ |
| $\alpha_2$ | $(-2, 1, 1)$ | 长 | $1$ |
| $\alpha_1 + \alpha_2$ | $(-1, 0, 1)$ | 短 | $2$ |
| $2\alpha_1 + \alpha_2$ | $(0, -1, 1)$ | 短 | $3$ |
| $3\alpha_1 + \alpha_2$ | $(1, -2, 1)$ | 长 | $4$ |
| $3\alpha_1 + 2\alpha_2$ | $(-1, -1, 2)$ | 长 | $5$ |

2. 设 $\gamma = (x, y, z)$。由 $x + y + z = 0$可知第二个条件是 $-3x = 1$，因此 $x = -\tfrac13$。第一个条件给出 $y = -\tfrac43$，于是得 $z = \tfrac53$。由于 $(\gamma, \alpha_i) = 1$，数 $(\beta, \gamma)$是 $\beta$的系数之和，即其高度。
:::

::: solution exr:rsys-b2-dual
共轭根是 $\pm2\varepsilon_1$、$\pm2\varepsilon_2$ 和 $\pm\varepsilon_1 \pm \varepsilon_2$。设 $f(\varepsilon_1) = \tfrac12(\varepsilon_1 + \varepsilon_2)$ 和 $f(\varepsilon_2) = \tfrac12(\varepsilon_1 - \varepsilon_2)$。则 $f$ 将长元素 $2\varepsilon_1$、$2\varepsilon_2$ 映射到长根 $\varepsilon_1 + \varepsilon_2$、$\varepsilon_1 - \varepsilon_2$，将短元素 $\varepsilon_1 + \varepsilon_2$、$\varepsilon_1 - \varepsilon_2$ 映射到短根 $\varepsilon_1$、$\varepsilon_2$。再加上它们的相反数，有 $f(\Phi^\vee) = \Phi$。向量 $f(\varepsilon_1)$ 和 $f(\varepsilon_2)$ 正交，平方长度为 $\tfrac12$。因此 $(f(v), f(w)) = \tfrac12(v, w)$，且 $f$ 保持配对关系。

$\Phi^\vee$的一个长元素是某个短根的共根。因此，$\alpha \mapsto f(\alpha^\vee)$把$\Phi$映射到自身，并交换长根和短根。
:::

::: solution exr:rsys-regular
1. $\varepsilon_1, \varepsilon_2, \varepsilon_3$上的值是$1, 3, 2$。其中两个数的和与差都不是$0$，因此$\gamma$是正则的。正根及其值为

| 值 | 根 |
| --- | --- |
| $1$ | $\varepsilon_1$, $\varepsilon_3 - \varepsilon_1$, $\varepsilon_2 - \varepsilon_3$ |
| $2$ | $\varepsilon_3$, $\varepsilon_2 - \varepsilon_1$ |
| $3$ | $\varepsilon_2$, $\varepsilon_1 + \varepsilon_3$ |
| $4$ | $\varepsilon_1 + \varepsilon_2$ |
| $5$ | $\varepsilon_2 + \varepsilon_3$ |

所有值都是整数，因此值为$1$的根不是两个正根之和。$B_3$的一个基有三个元素。所以$\Delta(\gamma) = \{\varepsilon_2 - \varepsilon_3, \varepsilon_3 - \varepsilon_1, \varepsilon_1\}$。

2. 这个室是$C(\Delta(\gamma))$，因此由$v_2 > v_3$、$v_3 > v_1$和$v_1 > 0$给出。一个向量对$B_3$是正则的，当且仅当它的坐标都不为$0$，且绝对值两两不同。$v_i$和$v_i \pm v_j$的符号只取决于坐标的符号以及$\lvert v_1\rvert, \lvert v_2\rvert, \lvert v_3\rvert$的大小顺序，并且它们共同决定了这两者。因此共有$2^3 \cdot 3! = 48$个室。
:::

::: solution exr:rsys-a3-d3
设$\alpha_i = \varepsilon_i - \varepsilon_{i+1}$是$A_3$的一个基，其中$i = 1, 2, 3$。定义$f$如下：
$$ f(\alpha_1) = \varepsilon_2 - \varepsilon_3, \qquad f(\alpha_2) = \varepsilon_1 - \varepsilon_2, \qquad f(\alpha_3) = \varepsilon_2 + \varepsilon_3 . $$
两边都有三个向量满足$(\alpha, \alpha) = 2$，第一个和第三个正交，另外两个内积都是$-1$。因此$f$保持一组基的内积，是一个保持内积的线性同构。$A_3$的其余正根被映射为
$$ f(\alpha_1 + \alpha_2) = \varepsilon_1 - \varepsilon_3, \qquad f(\alpha_2 + \alpha_3) = \varepsilon_1 + \varepsilon_3, \qquad f(\alpha_1 + \alpha_2 + \alpha_3) = \varepsilon_1 + \varepsilon_2 . $$
这六个像就是满足$i < j$的向量$\varepsilon_i \pm \varepsilon_j$。加上它们的相反数，就是$D_3$的所有根。因此$f(A_3) = D_3$，且$f$是同构。
:::

::: solution exr:rsys-pairs
1. $s_\beta(\alpha) = \alpha - a\beta$和$s_\alpha(\beta) = \beta - b\alpha$。所以$s_\alpha s_\beta(\alpha) = -\alpha - a(\beta - b\alpha) = (ab - 1)\alpha - a\beta$和$s_\alpha s_\beta(\beta) = -s_\alpha(\beta) = b\alpha - \beta$。矩阵是
$$ \begin{bmatrix} ab - 1 & b \\ -a & -1 \end{bmatrix} , $$
迹为$ab - 2$。
2. 两个反射都把平面映射到自身，在平面上的行列式都是$-1$。所以它们的乘积是正交变换，行列式为$1$；由@prop:orth-two-by-two，它是转角为$\varphi$的旋转，迹为$2\cos\varphi$。它不是恒等变换：否则在平面上有$s_\alpha = s_\beta$，于是$s_\beta(\alpha) = -\alpha$，从而$\alpha$是$\beta$的倍数，与（R2）矛盾。所以$-2 \leq 2\cos\varphi < 2$，且$0 \leq ab < 4$。由（R4），$ab$是整数。
3. $\cos\varphi = \tfrac12(ab - 2)$对于$ab = 0, 1, 2, 3$是$-1, -\tfrac12, 0, \tfrac12$。所以除符号外，$\varphi$是$180^\circ$、$120^\circ$、$90^\circ$或$60^\circ$，阶数分别为$2, 3, 4, 6$。
:::

::: solution exr:rsys-difference
设 $(\alpha, \beta) > 0$。若 $\alpha - \beta$是根，则 $\beta - \alpha$也是根。因此我们可以交换这两个根，假设 $(\alpha, \alpha) \leq (\beta, \beta)$。由（R2）知根不成比例，因此柯西-施瓦茨不等式严格成立：
$$ (\alpha, \beta)^2 < (\alpha, \alpha)(\beta, \beta) \leq (\beta, \beta)^2 . $$
所以$0 < (\alpha, \beta) < (\beta, \beta)$且$0 < \langle\alpha, \beta\rangle < 2$。由（R4），这个数是$1$。所以由（R3），$s_\beta(\alpha) = \alpha - \beta$是根。
:::

::: solution exr:rsys-obtuse
1. 设$\alpha \neq \beta$属于基。由（R3），$s_\alpha(\beta) = \beta - \langle\beta, \alpha\rangle\alpha$是根。它在基下的系数是：$\beta$处为$1$，$\alpha$处为$-\langle\beta, \alpha\rangle$，其余位置为$0$。由（B2），这些系数都$\geq 0$，因为其中一个是$1$。所以$\langle\beta, \alpha\rangle \leq 0$且$(\alpha, \beta) \leq 0$。
2. 由@prop:rsys-pairs，这些角分别为$90^\circ$、$120^\circ$、$135^\circ$和$150^\circ$。它们出现在$A_1 \times A_1$、$A_2$、$B_2$和$G_2$的基中。
:::

::: solution exr:rsys-dual
由@thm:rsys-base-exists，存在一个正则$\gamma$，使得$\Delta = \Delta(\gamma)$。数$(\alpha^\vee, \gamma)$和$(\alpha, \gamma)$同号，因为$\alpha^\vee$是$\alpha$的正倍数。所以$\gamma$对$\Phi^\vee$是正则的，且$(\Phi^\vee)^+(\gamma)$是所有满足$\beta \in \Phi^+$的$\beta^\vee$构成的集合。设$\Delta'$是属于$\gamma$的$\Phi^\vee$的基。

设$\alpha \in \Delta$。则$\alpha^\vee = \sum_{\delta \in \Delta'} m_\delta\delta$，其中$m_\delta \geq 0$都是整数。每个$\delta$都是$\Phi$的某个正根$\beta$的$\beta^\vee$。所以$\delta$是$\Delta$的线性组合，系数都$\geq 0$。对于满足$\alpha' \neq \alpha$的$\alpha' \in \Delta$，$\alpha'$在$\alpha^\vee$中的系数是$0$。所以在每个满足$m_\delta > 0$的$\delta$中，该系数都是$0$，而这些$\delta$都是$\alpha$的倍数。这样的$\delta$至少有一个。它是$\Phi^\vee$的正根，又是$\alpha^\vee$的倍数，所以由（R2），$\delta = \alpha^\vee$。因此$\alpha^\vee \in \Delta'$。

由此得到$\Delta^\vee \subseteq \Delta'$。两个集合的元素个数都等于秩，所以$\Delta^\vee = \Delta'$是基。
:::

::: solution exr:rsys-rank-two-chambers
1. 一个基是某个正则$\gamma$的$\Delta(\gamma)$。各根的方向为$j \cdot 180^\circ/m$，且没有一个根与$\gamma$正交。所以开半平面$(v, \gamma) > 0$包含$m$个相邻的根$\beta_k, \dots, \beta_{k + m - 1}$。这个基有两个元素，其他正根是它们的线性组合，系数$\geq 0$。所以这些正根位于两个简单根之间的扇形区域内。因此简单根是外侧的那两个，即$\beta_k$和$\beta_{k + m - 1}$。反过来，设$\gamma$是方向介于$\beta_k$和$\beta_{k + m - 1}$之间的向量。它与这两个根的夹角为$\tfrac12(m - 1) \cdot 180^\circ/m < 90^\circ$，与其余$m$个根（即它们的相反向量）的夹角大于$90^\circ$。所以$\gamma$是正则的，它的基是$\{\beta_k, \beta_{k + m - 1}\}$。这个角是$(m - 1) \cdot 180^\circ/m = 180^\circ - 180^\circ/m$。

2. 这$2m$个集合两两不同：$\{\beta_k, \beta_{k+m-1}\}$的半平面包含根$\beta_k, \dots, \beta_{k+m-1}$，而对不同的$k$，这些集合也不同。因此共有$2m$个基，由@prop:rsys-chambers-bases共有$2m$个室：当$m = 3, 4, 6$时，分别为$6$、$8$和$12$。根$\beta_j$属于基$k = j$和$k = j - m + 1$。这两个基不同，因为$1 \leq m - 1 < 2m$。所以每个根属于两个基。
:::

::: solution exr:rsys-compute
对`SimpleA(3)`、`SimpleB(3)`、`SimpleC(3)`和`SimpleD(4)`应用`Closure`，得到根。对`HeightVector`的向量应用`Positive`，得到正根；与这个向量的内积就是高度。测试`TestPrint`会打印这些数。在文件夹`examples`中运行`go test ./A9/rootsys -run TestPrint -v`。

| 类型 | 根 | 高度为$1, 2, 3, \dots$的正根 |
| --- | --- | --- |
| $A_3$ | $12$ | $3, 2, 1$ |
| $B_3$ | $18$ | $3, 2, 2, 1, 1$ |
| $C_3$ | $18$ | $3, 2, 2, 1, 1$ |
| $D_4$ | $24$ | $4, 3, 3, 1, 1$ |

根的个数与@prop:rsys-classical一致。
:::

::: solution exr:rsys-lean
```lean
import Mathlib

example (ι R M N : Type*) [CommRing R] [AddCommGroup M] [Module R M]
    [AddCommGroup N] [Module R N] (P : RootPairing ι R M N) (i : ι) :
    P.reflection i ^ 2 = 1 :=
  P.reflection_sq i
```

一个`RootPairing`的根在一个模$M$中，共根在一个模$N$中，两个模都是交换环上的模，且它们之间有一个完美配对。它的反射是$M$的线性自同构，而$1$是恒等映射。
:::

::: solution exr:rsys-rank-two
1. 由@lem:rsys-obtuse，$(\alpha, \beta) \leq 0$。@prop:rsys-pairs中元素$\leq 0$的行就是这四对。

2. 设$f \colon E \to E'$是具有$f(\alpha) = \alpha'$和$f(\beta) = \beta'$的线性映射。公式$s_\alpha$和$s_\beta$在$\alpha$和$\beta$上仅包含两个整数。因此$f \circ s_\alpha = s_{\alpha'} \circ f$和$f \circ s_\beta = s_{\beta'} \circ f$。由@prop:rsys-add-simple的第3部分可知，$\Phi$包含$\alpha$和$\beta$在$s_\alpha$与$s_\beta$的乘积作用下的所有像，且对$\Phi'$同样成立。所以$f(\Phi) = \Phi'$。

剩下只需比较配对。假设这些整数不都是$0$。那么$(\beta, \beta)/(\alpha, \alpha) = \langle\beta, \alpha\rangle/\langle\alpha, \beta\rangle$且$(\alpha, \beta) = \tfrac12\langle\beta, \alpha\rangle(\alpha, \alpha)$。于是令$c = (\alpha', \alpha')/(\alpha, \alpha)$，得到$(f(v), f(w)) = c(v, w)$对$v, w \in \{\alpha, \beta\}$成立，从而对所有$v, w \in E$成立。所以$f$保持所有配对。如果两个整数都是$0$，那么$\Phi = \{\pm\alpha, \pm\beta\}$且$\Phi' = \{\pm\alpha', \pm\beta'\}$，并且两边的所有配对都是$0$或$\pm2$。

3. 每个根系都有一个基，因此由第1和第2部分，在同构意义下至多有四个。来自@ex:rsys-four的四个根系分别有$4$、$6$、$8$和$12$个根，所以它们两两不同构，恰好有四个。
:::

::: solution exr:rsys-base-exists
1. 对于正向量之和$v + w$，看第一个使$v$或$w$不为$0$的位置。该位置的两个分量都$\geq 0$，且其中一个是$> 0$，所以$v + w > 0$。倍数的情况由定义直接得出。对$v \neq w$，$v - w$和$w - v$中恰有一个在第一个非零位置上有正数。

2. 由于$0 \notin \Phi$，第一部分结合$w = 0$可知，$\Phi$是$\Phi^+$与$-\Phi^+$的不相交并集。

*和.* 我们证明每个$\beta \in \Phi^+$都是$\Delta$中元素的和，允许重复。否则，设$\beta$是有限集$\Phi^+$中使这一结论不成立的最小元素。那么$\beta \notin \Delta$，所以$\beta = \beta_1 + \beta_2$，其中$\beta_i \in \Phi^+$。由于$\beta - \beta_1 = \beta_2 > 0$且$\beta - \beta_2 = \beta_1 > 0$，所以两者都小于$\beta$。因此它们都是$\Delta$中元素的和，$\beta$也是，矛盾。

*角度。* 设$\alpha \neq \beta$属于$\Delta$，且$(\alpha, \beta) > 0$。那么$\alpha \neq -\beta$，由@cor:rsys-difference知$\alpha - \beta$是一个根。$\alpha - \beta$和$\beta - \alpha$中有一个属于$\Phi^+$。所以$\alpha = (\alpha - \beta) + \beta$或$\beta = (\beta - \alpha) + \alpha$是$\Phi^+$中两个元素的和，矛盾。因此$(\alpha, \beta) \leq 0$。

*独立性。* 设 $\sum_{\alpha \in \Delta} c_\alpha\alpha = 0$。设 $v$ 为满足 $c_\alpha > 0$ 的 $c_\alpha\alpha$ 之和。则 $v$ 也是满足 $c_\beta < 0$ 的 $-c_\beta\beta$ 之和。故 $(v, v)$ 是若干数 $c_\alpha(-c_\beta)(\alpha, \beta) \leq 0$ 之和，且 $v = 0$。若某个 $c_\alpha$ 为正，则由第 1 部分，$v$ 为正。因此不存在这样的数；同理，没有 $c_\beta$ 为负。

所以$\Delta$是独立的。它张成$E$，因为根是它们的组合，而这些根属于$\Delta$。这得到（B1），第一步得到（B2），其中正根为$\Phi^+$。

3. 正根是$\varepsilon_i$和$\varepsilon_i \pm \varepsilon_j$，其中$i < j$。由@prop:rsys-classical可知，它们是基$\varepsilon_1 - \varepsilon_2, \dots, \varepsilon_{n-1} - \varepsilon_n, \varepsilon_n$的正根。正根的集合决定了基（第7.5节），所以这是$\Delta$。
:::

::: solution exr:rsys-add-simple
1. 由@thm:rsys-base-exists知，存在$\gamma$，使得对所有$\beta' \in \Phi^+$都有$(\gamma, \beta') > 0$。设$\beta \in \Phi^+$，使得对所有$\alpha \in \Delta$都有$(\beta, \alpha) \leq 0$。则$\beta \notin \Delta$，因为$(\beta, \beta) > 0$。由@lem:rsys-obtuse知，集合$S = \Delta \cup \{\beta\}$满足@lem:rsys-independent的条件。因此$S$线性无关。但$\Delta$是$E$的一组基，矛盾。所以存在$\alpha \in \Delta$，使得$(\beta, \alpha) > 0$。

2. 设 $\beta \in \Phi^+$ 与 $\beta \neq \alpha$。由 (R2)，$\beta$ 不是 $\alpha$ 的倍数，因此在某个 $\alpha' \in \Delta$ 处有正系数，且满足 $\alpha' \neq \alpha$。根 $s_\alpha(\beta) = \beta - \langle\beta, \alpha\rangle\alpha$ 在 $\alpha'$ 处也有相同的系数，故为正数。它不是 $\alpha$，因为 $s_\alpha(-\alpha) = \alpha$ 且 $\beta \neq -\alpha$。所以 $s_\alpha$ 将该集合映射到自身。由于 $s_\alpha^2 = 1$，它将该集合映射为自身。

3. 由第2部分知，$s_\alpha$置换$\sigma - \alpha$的各项，所以$s_\alpha(\sigma - \alpha) = \sigma - \alpha$。于是$s_\alpha(\sigma) = \sigma - \alpha + s_\alpha(\alpha) = \sigma - 2\alpha$。由@eq:rsys-reflection知$\langle\sigma, \alpha\rangle = 2$。对$G_2$，和为$\sigma = 10\alpha_1 + 6\alpha_2$。所以$\langle\sigma, \alpha_1\rangle = 20 - 18 = 2$且$\langle\sigma, \alpha_2\rangle = -10 + 12 = 2$。
:::

::: solution exr:rsys-simple-irreducible
1. 若$m = 1$，则$I_1 = L$，因为$t_\alpha$张成$H$。设$m \geq 2$。则$\Phi$是$\Phi_i$与其他部分的正交并，且$I_i$是@eq:rsys-ideal的理想。设$H_i$为$t_\alpha$与$\alpha \in \Phi_i$的张成。$H_i$共同张成$H$。集合$\Phi_i$位于一个实空间中，其维数为$\ell_i$，即$\Phi_i$的秩，所以$\dim_{\mathbb{C}} H_i \leq \ell_i$。$\ell_i$之和是$\Phi$的秩，即$\dim_{\mathbb{C}} H$。因此$H = H_1 \oplus \dots \oplus H_m$。每个根空间恰好属于一个$I_i$。所以$L = I_1 \oplus \dots \oplus I_m$。

2. 设$I$是$L$的单理想。若$I = L$，则由@thm:rsys-simple-irreducible知$\Phi$不可约，且$I = I_1$。设$I \neq L$。由本定理后半部分证明可知，$\Phi$是两个非空集合$\Phi_I$和$\Phi_J$的正交并。这里$\Phi_I$是满足$L_\alpha \subseteq I$的根的集合。每个$\Phi_i$都不可约，并且是正交集合$\Phi_i \cap \Phi_I$和$\Phi_i \cap \Phi_J$的并。所以它包含在$\Phi_I$或$\Phi_J$中。选$i$使$\Phi_i \subseteq \Phi_I$成立。对$\alpha \in \Phi_i$，元素$t_\alpha$是$h_\alpha \in [L_\alpha, L_{-\alpha}] \subseteq I$的倍数。所以$I_i \subseteq I$。由于$I$是单理想，且$I_i$是非零理想，所以$I_i = I$。

所以$L$的每个单理想都是某个$I_i$。由@thm:kill-simple-ideals知，$L$是其单理想的直和。若某个$I_i$不是单理想，单理想就都在其余部分中，由第1部分知它们的和不会是$L$。所以所有$I_i$都是单理想。

3. 有$11 - 3 = 8$个根，秩为$3$。部分$A_2$有$6$个根，秩为$2$，所以还剩两个根，秩为$1$。这是部分$A_1$。两个理想的维数分别是$2 + 6 = 8$和$1 + 2 = 3$。它们的根系分别是$A_2$和$A_1$。代数$\mathfrak{sl}_3 \oplus \mathfrak{sl}_2$是一个例子。维数为$3$的理想是由$h_\alpha$、$e_\alpha$、$f_\alpha$张成的，所以同构于$\mathfrak{sl}_2$。另一个理想同构于$\mathfrak{sl}_3$，这是由第7.4节引用的第9章定理得出的。
:::

::: solution exr:rsys-killing-g2
1. 在基$\alpha_1, \alpha_2$下，每个$S_i$都是三角矩阵，其对角线元素为$1, -1$。因此$\det S_i = -1$且$\det T = 1$。如同@exr:rsys-pairs中所示，$T(\alpha_1) = S_1(\alpha_1 - a_{12}\alpha_2) = (a_{12}a_{21} - 1)\alpha_1 - a_{12}\alpha_2$和$T(\alpha_2) = -S_1(\alpha_2) = a_{21}\alpha_1 - \alpha_2$。所以迹为$a_{12}a_{21} - 2$。

2. $T$将有限集$\Psi$映射到自身，并且是单射，因此它对$\Psi$进行置换。所以存在某个幂次$T^k$，其中$k \geq 1$，使得$\Psi$中的所有元素都被固定。由于$\Psi$张成$V$，故有$T^k = 1$。因此$T$在$\mathbb{C}$上可对角化，其特征值$\lambda, \lambda^{-1}$的模为$1$。所以$\lvert\operatorname{tr} T\rvert \leq 2$，且$a_{12}a_{21} \leq 4$。若乘积为$4$，则$\lambda + \lambda^{-1} = 2$，于是$\lambda = 1$和$T = 1$。但此时$S_1 = S_2$，因为$S_2^2 = 1$。这不可能，因为$S_1(\alpha_1) = -\alpha_1$和$S_2(\alpha_1) = \alpha_1 - a_{12}\alpha_2$。所以乘积至多为$3$。

3. 设 $p = a_{12}a_{21}$。由凯利-哈密顿定理（@thm:minp-cayley-hamilton），得 $T^2 - (p - 2)T + 1 = 0$。

- $p = 0$: 两个整数都是 $0$，且 $T = -1$ 的阶为 $2$。
- $p = 1$：$T^2 + T + 1 = 0$。所以$T^3 - 1 = (T - 1)(T^2 + T + 1) = 0$。又因$3 \neq 0$，有$T \neq 1$。阶为$3$。
- $p = 2$：$T^2 = -1$，阶为$4$。
- $p = 3$：$T^2 - T + 1 = 0$。所以$T^3 + 1 = (T + 1)(T^2 - T + 1) = 0$且$T^3 = -1$。阶整除$6$，但不整除$3$。阶不是$2$，因为若$T^2 = 1$，会推出$T^3 = T = -1$和$T^2 - T + 1 = 3$。所以阶为$6$。

由于$S_i^2 = 1$，每一个映射$S_1$与$S_2$的乘积都可以写成交错因子的形式。我们有$S_1S_2 = T$和$S_2S_1 = T^{-1}$。另外还有$S_2 = T^{-1}S_1$。因此每个乘积都是$T^k$或$T^kS_1$。如果$T$的阶是有限的，则乘积的个数是有限的，于是$\Psi$是有限的。

4. $S_1(\alpha_2) = \alpha_2 + 3\alpha_1$和$S_2(\alpha_1) = \alpha_1 + \alpha_2$。我们追踪这两个向量：
$$ \begin{gathered} \alpha_1 \xrightarrow{S_2} \alpha_1 + \alpha_2 \xrightarrow{S_1} 2\alpha_1 + \alpha_2, \\ \alpha_2 \xrightarrow{S_1} 3\alpha_1 + \alpha_2 \xrightarrow{S_2} 3\alpha_1 + 2\alpha_2 . \end{gathered} $$
这里$S_2$固定$2\alpha_1 + \alpha_2$，$S_1$固定$3\alpha_1 + 2\alpha_2$。还有$S_i(\alpha_i) = -\alpha_i$。所以这六个向量及其相反向量构成一个集合，这两个变换都保持它，它就是$\Psi$。由@ex:rsys-g2-positive知，这些是$G_2$的根。
:::

::: solution exr:rsys-coxeter
1. 由@prop:orth-two-by-two知，$G$的每个元素都是旋转或反射。两条不同直线的反射之积是不同于$1$的旋转，所以$G$含有一个。设$C$是$G$中旋转构成的群。设$\theta$是$C$中某个元素的旋转角，取满足$0^\circ < \theta < 360^\circ$的最小者。若$C$含有角为$\varphi$的旋转，写成$\varphi = q\theta + \theta'$，其中$q$是整数且$0 \leq \theta' < \theta$。角为$\theta'$的旋转属于$C$，所以$\theta' = 0$。取$\varphi = 360^\circ$，得$\theta = 360^\circ/m$，其中$m \geq 2$。所以$C$由$m$个角为$360^\circ/m$的倍数的旋转组成。设$s \in G$是一个反射。对另一个反射$s' \in G$，乘积$s's$属于$C$，所以$s' \in Cs$。$Cs$的元素行列式为$-1$，所以它们是反射。因此$G = C \cup Cs$有$m$个反射，共$2m$个元素。

设$m \geq 3$，并设$p$是直线$s$上的点，满足$p \neq 0$。$p$在$C$下的像是正$m$边形的顶点，中心为$0$。$C$中的旋转把该多边形映到自身，$s$也如此，因为$s$把$p$中角为$\varphi$的旋转映为角为$-\varphi$的旋转。所以$G$包含在多边形的对称群中，该群是$D_m$。它有$2m$个元素（@thm:grp-dihedral-elements），所以$G$与它相等。

2. 设$r$为旋转角$360^\circ/m$。由于$r$将$\mathbb{Z}u + \mathbb{Z}v$映射到自身，它在基$u, v$下的矩阵具有整数元素。因此其迹$2\cos(360^\circ/m)$为整数。它属于$\{-2, -1, 0, 1\}$，因为角度不是$0$。所以$360^\circ/m$为$180^\circ$、$120^\circ$、$90^\circ$或$60^\circ$，且$m \in \{2, 3, 4, 6\}$。$G$的阶为$2m$。

3. 设$G$是$R_m$的反射所生成的群。它的元素置换有限集合$R_m$，而该集合张成平面。所以$G$是有限的。$\beta_j$和$\beta_k$的镜面夹角为$(j - k) \cdot 180^\circ/m$，所以$s_{\beta_j}s_{\beta_k}$是旋转角为该夹角两倍的旋转，也就是$360^\circ/m$的倍数。$G$中的旋转是偶数个反射的乘积，所以它的旋转角也是$360^\circ/m$的倍数。对于$j = 1$和$k = 0$，会出现旋转角为$360^\circ/m$的旋转。所以取这个$m$时，第1部分成立，阶为$2m$：$4$，$6$，$8$，$12$。每个反射将$\mu \in Q$映射到$\mu - \langle\mu, \alpha\rangle\alpha \in Q$（第7.7节），所以$G$将根格映射到自身。因此，四个根系给出了第2部分中所有可能的阶。
:::
