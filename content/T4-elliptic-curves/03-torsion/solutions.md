---
title: 答案与解法
---

## 自测

::: answer chk:tors-points
1. 它的$y$为 0，所以由@prop:tors-order-two可知它的阶为 2。2. 三次多项式$x^3 - 2$有一个实根$\sqrt[3]{2}$，该根是无理数。因此，在$\mathbb{Q}$上没有阶为 2 的点，在$\mathbb{R}$上有一个阶为 2 的点。3. 取$a = -1$和$b = 0$时，由@eq:tors-psi3可得$\psi_3 = 3x^4 - 6x^2 - 1$。
:::

::: answer chk:tors-division
1. 由@prop:tors-division-recursion的第 1 部分，$(5^2 - 1)/2 = 12$。2. 当特征不为 2 时，$2y = 0$等价于$y = 0$；由@prop:tors-order-two可知，满足$P \neq O$且$y = 0$的点阶为 2。3. $E[5]$有 25 个点。其中一个是$O$。没有一个点满足$y = 0$，因为这样的点阶为 2，而 2 不整除 5。因此有 24 个点满足$y \neq 0$，即$\psi_5$的 12 个根，每个根上方各有两个点。
:::

::: answer chk:tors-nagell-lutz
1. 这里$D = 27 \cdot 4 = 108 = 2^2 \cdot 3^3$。满足$y = 0$或$y^2 \mid 108$的$y \geq 0$为 0、1、2、3 和 6。2. 若系数不是整数，结论不成立。在$y^2 = x^3 + 1/64$上，点$(1/2, 3/8)$的阶为 6，但其坐标不是整数。3. 在$(1, 3)$处的切线斜率为$3/6 = 1/2$，所以$x(2P) = 1/4 - 2 = -7/4$。这不是整数，所以由@thm:tors-nagell-lutz可知$2P$的阶为无穷，$P$也是如此。
:::

::: answer chk:tors-proof
1. 由于$3/40 = 3/(2^3 \cdot 5)$，有$v_2 = -3$和$v_5 = -1$。2. 它的$x = 129/100$满足$v_2(x) = v_5(x) = -2$，而对所有其他$p$都有$v_p(x) \geq 0$。因此$2P$属于$E(2)$和$E(5)$，层级为 1，且不属于任何其他$E(p)$。3. 由于$pQ = O$，有$t(pQ) = 0$。第 2 部分给出$0 \equiv p\,t(Q) \pmod{p^{5k'}}$，所以$v(p\,t(Q)) = 1 + k'$至少为$5k'$。
:::

::: answer chk:tors-reduction
1. $\Delta = -16 \cdot 1728 = -2^{10} \cdot 3^3$，所以该方程在每个$p \geq 5$处都有良好约化。2. 在 2 处，$v_2(\Delta) = 16$；作变换$x = 4x'$、$y = 8y'$后得到$y'^2 = x'^3 + 1$，其中$v_2(\Delta') = 4$。所以它在 2 处不是极小方程。在 3 处，$v_3(\Delta) = 3 < 12$，所以它是极小的。3. 这里$4a^3 + 27b^2 = 432 = 2^4 \cdot 3^3$，所以 5 和 7 是允许的。挠阶整除$\gcd(6, 3) = 3$。点$(0, \pm 2)$的阶为 3，所以$E(\mathbb{Q})_{\mathrm{tors}} \cong \mathbb{Z}/3\mathbb{Z}$。
:::

::: answer chk:tors-mazur
1. 不存在阶为11的点，由@thm:tors-mazur可知。阶为12的情形出现，如表的第$\mathbb{Z}/12\mathbb{Z}$行所示。2. 由$c = 0$、$2P = (b, bc) = (b, 0)$和$-2P = (b, 0)$及@prop:tors-tate-normal-form可得。因此有$2P = -2P$和$4P = O$。3. 定理指出，扭点是整数点，但反之不成立。此处$y^2 = 25$不能整除$D = 7803$，所以定理表明$(2, 5)$的阶是无穷的。
:::

## 练习题

::: solution exr:tors-order-two-x3-4x
由于$x^3 - 4x = x(x - 2)(x + 2)$，由@prop:tors-order-two可知，阶为 2 的点是$(0, 0)$、$(2, 0)$和$(-2, 0)$。三个根都是有理数，所以$E(\mathbb{Q})[2] = E[2] \cong \mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$。
:::

::: solution exr:tors-two-three-finite
在$P = (2, 3)$处的切线斜率为$\lambda = 12/6 = 2$，所以$x(2P) = 4 - 4 = 0$和$y(2P) = 2(2 - 0) - 3 = 1$，从而$2P = (0, 1)$。过$(2, 3)$和$(0, 1)$的弦斜率为 1，所以$x(3P) = 1 - 2 - 0 = -1$和$y(3P) = 1 \cdot (2 + 1) - 3 = 0$。因此$3P = (-1, 0)$的阶为 2，且$6P = O$。由于$2P \neq O$和$3P \neq O$，$P$的阶为 6。由@thm:tors-nagell-lutz可知，$y^2 = 9$整除 27。
:::

::: solution exr:tors-delta-x3-8
$\Delta = -16 \cdot 27 \cdot 64 = -27648 = -2^{10} \cdot 3^3$。该方程在 2 和 3 处有坏约化。这两个赋值都低于 12，所以该方程在 2 和 3 处都是极小的。于是，任何系数为$p$-整数的该曲线方程，在$p = 2$处都满足$v_p(\Delta) \geq 10$，在$p = 3$处都满足$v_p(\Delta) \geq 3$。所以没有方程满足$p \nmid \Delta$，该曲线在 2 和 3 处有坏约化。
:::

::: solution exr:tors-lean-bound
每一句话都是一次封闭的、数值较小的计算，且`decide`对其进行求值。在$\mathbb{Z}$上，整除性也是可判定的。该列表由`List.range 28`构建，它遍历$0, \dots, 27$。

```lean
import Mathlib.Data.Int.GCD

/-- The bound of Nagell-Lutz on y^2 = x^3 + 1, with a = 0 and b = 1. -/
example : 3 ^ 2 ∣ 4 * 0 ^ 3 + 27 * 1 ^ 2 := by decide

example : (3 : ℤ) ^ 2 ∣ 4 * 0 ^ 3 + 27 * 1 ^ 2 := by decide

/-- The candidates y > 0 with y^2 dividing 27 are 1 and 3. -/
example : (List.range 28).filter (fun y => 0 < y ∧ 27 % (y * y) = 0) = [1, 3] := by decide
```
:::

::: solution exr:tors-x3-minus-2
这里$D = 108 = 2^2 \cdot 3^3$。对于$y = 0$，$x^3 = 2$没有整数根。满足$y^2 \mid 108$的$y > 0$为 1、2、3 和 6，对应的$x^3 = 3$为 1、6、11 或 38。它们都不是立方数。所以没有仿射点通过检验，因此$E(\mathbb{Q})_{\mathrm{tors}} = \{O\}$。特别地，$(3, 5)$的阶为无穷。它直接通不过检验，因为 25 不整除 108。素数 5 和 7 不整除$2D$，计数分别为 6 和 7，其最大公约数为 1，这证实了结果。
:::

::: solution exr:tors-x3-plus-4
这里$D = 432 = 2^4 \cdot 3^3$，所以 5 和 7 是允许的。计数分别为$\#\tilde{E}(\mathbb{F}_5) = 6$和$\#\tilde{E}(\mathbb{F}_7) = 3$，所以挠阶整除 3。点$(0, \pm 2)$的阶为 3，因为$\psi_3 = 3x(x^3 + 16)$在$x = 0$处为零（@prop:tors-order-three-flex）。所以$E(\mathbb{Q})_{\mathrm{tors}} \cong \mathbb{Z}/3\mathbb{Z}$。

素数 3 整除$D$。模 3 时，曲线为$y^2 = x^3 + 1 = (x + 1)^3$，它在$(-1, 0)$处是奇异的。该曲线有 4 个满足$\tilde{O}$的点，而$\gcd(6, 3, 4) = 1$会错误地提示挠子是平凡的。
:::

::: solution exr:tors-psi3-general
(a) $\psi_3' = 12x^3 + 12ax + 12b = 12f$.

（b）若重根$x_0$满足$\psi_3(x_0) = \psi_3'(x_0) = 0$，则$f(x_0) = 0$，因为$12 \neq 0$。于是$\psi_3(x_0) = 2f(x_0)f''(x_0) - f'(x_0)^2 = -f'(x_0)^2$，所以$f'(x_0) = 0$成立。因此$x_0$是$f$的二重根，但@prop:cubc-weierstrass-smooth排除了这种可能。由于$\psi_3$是四次多项式且首项系数为$3 \neq 0$，它有四个互异的根。

（c）对每个根$x_0$，由（b）得$f(x_0) \neq 0$。因此有两个不同的$y$满足$y^2 = f(x_0)$，因为$2 \neq 0$。由@prop:tors-order-three-flex可知，八个点$(x_0, y)$恰好是阶为 3 的点。
:::

::: solution exr:tors-37a
（a）对于$Y^2 = X^3 - 16X + 16$，$4a^3 + 27b^2 = -16384 + 6912 = -9472 = -2^8 \cdot 37$。素数 3、5 和 7 是允许的，计数分别为 7、8 和 9。它们的最大公约数为 1，所以其短形式具有平凡挠子。变换$X = 4x$、$Y = 8y + 4$是允许的，因此给出群的同构（见@def:glaw-change及其后的段落），并且 37a 也具有平凡挠子。

（b）每个短形式都满足$\Delta = -16(4a^3 + 27b^2)$，它是偶数，而@thm:tors-reduction-injective要求$p$为奇数。长方程的$\Delta = 37$是奇数。

（c）$y^2 + y = x^3 - x$的计数为：$p = 2$处为 5，$p = 3$处为 7。奇数阶挠子单射到阶为 5 的群中，阶与 3 互素的挠子单射到阶为 7 的群中。若$\ell \neq 2$，则整除挠阶的素数$\ell$将整除 5；若$\ell \neq 3$，则它整除 7。没有素数能同时做到，所以挠子是平凡的。
:::

::: solution exr:tors-x3-plus-4x
这里$D = 4 \cdot 64 = 256 = 2^8$。对于$y = 0$，$x(x^2 + 4) = 0$给出$x = 0$。对于$y \in \{1, 2, 4, 8, 16\}$，需要$x^3 + 4x = y^2$，这迫使$x \geq 0$。$x^3 + 4x$在$x = 0, \dots, 7$时的值为 0、5、16、39、80、145、240、371。只有$y = 4$、$x = 2$符合。因此候选为$(0, 0)$和$(2, \pm 4)$。

在$(2, 4)$处的切线斜率为$16/8 = 2$，所以$x(2P) = 4 - 4 = 0$和$y(2P) = 2 \cdot 2 - 4 = 0$。因此$2(2, 4) = (0, 0)$的阶为 2，$(2, 4)$的阶为 4。挠子为$\{O, (2, 4), (0, 0), (2, -4)\} \cong \mathbb{Z}/4\mathbb{Z}$。
:::

::: solution exr:tors-order-five
系数为 $[0, -1, -1, 0, 0]$，因此 $b_2 = -4$，$b_4 = 0$，$b_6 = 1$，$b_8 = -1$，以及 $\Delta = -16 \cdot (-1) - 27 = -11$。取 $b = c = 1$，由 @prop:tors-tate-normal-form 得 $2P = (1, 1)$，$3P = (1, 0)$ 和 $-P = (0, 1)$。由于 $3P = (1, 0) = -2P$，故 $5P = O$。直接由弦与切线关系：取 $(x, y)$ 的相反数，得 $(x, 1 - y)$。在 $P = (0, 0)$ 处的切线为 $y = 0$，它与曲线交于 $x^2(x - 1) = 0$，所以 $P * P = (1, 0)$ 和 $2P = (1, 1)$。过点 $P$ 和 $2P$ 的弦为 $y = x$，它与曲线交于 $x(x - 1)^2 = 0$。因此 $P * 2P = (1, 1)$ 和 $3P = (1, 0)$。在 $2P$ 处的切线也是 $y = x$，第三个交点为 $P$，所以 $2P * 2P = P$ 和 $4P = -P = (0, 1)$。故 $5P = O$，且 $P$ 的阶为 5。
:::

::: solution exr:tors-mordell-table
检验`TestMordellTable`对`examples/T4/torsion`的全部 200 个值运行@alg:tors-nagell-lutz。它对$k = 1, 64$得到$\mathbb{Z}/6\mathbb{Z}$，对$k = 4, 9, 16, 25, 36, 49, 81, 100$得到$\mathbb{Z}/3\mathbb{Z}$。它对$k = -64, -27, -8, -1, 8, 27$得到$\mathbb{Z}/2\mathbb{Z}$，对另外 184 个值则得到平凡挠子群。

阶为 3 的点存在，当且仅当$k$是平方数。这里$\psi_3 = 3x^4 + 12kx = 3x(x^3 + 4k)$。根$x = 0$给出$y^2 = k$，它是有理数，当且仅当$k$是平方数。其他根需要$x^3 = -4k$，所以$k = -2e^3$且$x = 2e$，于是$y^2 = -3k = 6e^3$。对于$|k| \leq 100$，$e \in \{\pm 1, \pm 2, \pm 3\}$，而$6e^3$永远不是平方数。更大的$k$可以用这一族：$k = -432$有阶为 3 的点$(12, \pm 36)$。阶为 2 的点来自立方$k = m^3$，对应$(-m, 0)$。$k = 1$和$k = 64$既是平方数又是立方数，由此得到阶为 6 的点。
:::

::: solution exr:tors-levels
（a）设$Q \in E(p)$的层级为$j \geq 1$。由第 1、2 部分及归纳法，$t(mQ) \equiv m\,t(Q) \pmod{p^{5j}}$。若$p \nmid m$，则$v(m\,t(Q)) = j < 5j$，所以$v(t(mQ)) = j$。因此$t(mQ) \neq 0$，所以$mQ \neq O$，且$mQ$的层级为$j$。对于$m = p$，$v(p\,t(Q)) = j + 1 < 5j$，所以$pQ \neq O$的层级为$j + 1$。将$n = p^em$写成$p \nmid m$的形式。则按$e$作归纳可得$p^eP$的层级为$k + e$，且$nP = m(p^eP)$的层级为$k + e$。

（b）若$P \in E(p)$中的$P \neq O$具有有限阶$n$，则$nP = O$，与 (a) 矛盾。

（c）对于$y^2 = x^3 - 2$上的$P = (3, 5)$，$2P$在$p = 2$和$p = 5$处的层级为 1。在$p = 2$处，(a) 给出$nP = (n/2)(2P)$的层级为$1 + v_2(n/2) = v_2(n)$，其中$n$为偶数。当$n = 2, 4, \dots, 12$时，这给出 1, 2, 1, 3, 1, 2，如图所示。在$p = 5$处，它给出$1 + v_5(n/2)$，在$n = 10$处为 2，在其他偶数$n$处为 1。奇数倍在$E(p)$之外：若$nP \in E(p)$且$n$为奇数，则$P = nP - \frac{n - 1}{2}(2P) \in E(p)$，这是错的。
:::

::: solution exr:tors-filtration-proof
（a）对$s = t^3 + ats^2 + bs^3$求导：$s' = 3t^2 + as^2 + 2atss' + 3bs^2s'$。所以斜率是$s' = (3t^2 + as^2)/(1 - 2ats - 3bs^2)$。由$t_1 = t_2 = t$和$s_1 = s_2 = s$，得$V = 3t^2 + as^2$和$U = 1 - 2ats - 3bs^2$。

（b）对于$P \in E(p^k)$，$v(t(P)) \geq k$，所以$t(P) \in p^k\mathbb{Z}_{(p)}$。由第 2 部分，映射$P \mapsto t(P) + p^{5k}\mathbb{Z}_{(p)}$是同态。它的核是满足$v(t(P)) \geq 5k$的$P$组成的集合，即$E(p^{5k})$。所以它在$E(p^k)/E(p^{5k})$上诱导一个单同态。

（c）由于$k + 1 \leq 5k$，将 (b) 中的映射复合到$p^k\mathbb{Z}_{(p)}/p^{k+1}\mathbb{Z}_{(p)}$的投影。核是$E(p^{k+1})$。由$r \mapsto r/p^k \bmod p$，目标同构于$\mathbb{Z}/p\mathbb{Z}$，因为$\mathbb{Z}_{(p)}/p\mathbb{Z}_{(p)} \cong \mathbb{Z}/p\mathbb{Z}$。
:::

::: solution exr:tors-reduction-proof
（a）$P$的两个最大公因数为 1 的三元组相差一个最简有理因子$u/w$。则$w$整除第一个三元组的每一项乘$u$，所以$w = \pm 1$，同理$u = \pm 1$。所以两个三元组仅差符号，它们的约化给出同一点。这些剩余不全为 0，因为最大公因数为 1。射影方程$F(X, Y, Z) = 0$的系数为整数，所以$\tilde{F}(\tilde{X}, \tilde{Y}, \tilde{Z}) = 0$。

（b）阶为 2 的有理点是满足$f(e) = 0$的$(e, 0)$。首一整系数三次多项式$f$的有理根$e$是整数，所以$(e, 0)$约化为$(\tilde{e}, 0)$。该点在$\tilde{E}$上，不是$\tilde{O}$，且满足$y = 0$。由于$\tilde{E}$非奇异且$p \neq 2$，由@prop:tors-order-two可知它的阶为 2。对于两个根，$(e_1 - e_2)^2$整除$f$的判别式$\prod_{i < j}(e_i - e_j)^2 = -(4a^3 + 27b^2)$，而$p$不整除它。所以$e_1 \not\equiv e_2 \pmod p$，且它们的约化不同。
:::

::: solution exr:tors-order-nonzero-y
（a）若$y = 0$，则$-P = (x, -y) = P$，所以$2P = O$，阶至多为 2。

（b）由@fig:tors-tate-normal，$P = (0, 0)$在$E(4, 2)$上的倍数为$(4, 8)$、$(2, 2)$、$(2, 4)$、$(4, 0)$、$(0, 4)$、$O$。所以$(4, 0) = 5P$的阶为$7/\gcd(5, 7) = 7$，并且它有$y = 0$。在长形式下，$-(x, y) = (x, -y - a_1x - a_3)$，所以阶为 2 意味着$2y + a_1x + a_3 = 0$。对于$(4, 0)$，这就是$0 - 4 - 4 = -8 \neq 0$。

（c）由@thm:tors-nagell-lutz，$y = 0$或$y^2 \mid D$。无平方因子的$D$除 1 外没有平方因子，所以$y \in \{0, \pm 1\}$。对于$y^2 = x^3 + x + 1$，有$D = 31$。当$y = 0$时，$x^3 + x + 1$没有整数根，因为$\pm 1$给出 3，而$-1$给出 -1。当$y = \pm 1$时，$x^3 + x = 0$给出$x = 0$。在$(0, 1)$处的切线斜率为$1/2$，所以$x(2P) = 1/4$，不是整数。所以$2P$，连同$P = (0, 1)$，具有无穷阶，$(0, -1)$也具有无穷阶。挠子群是平凡的。
:::

::: solution exr:tors-psi-degree
设$d_n = (n^2 - 1)/2$，其中$n$为奇数；设$d_n = (n^2 - 4)/2$，其中$n$为偶数。我们证明$q_n$的次数为$d_n$，首项系数为$n$。对于$n \leq 4$，这由定义成立：$q_1 = 1$，$q_2 = 2$，$q_3 = 3x^4 + \cdots$，$q_4 = 4x^6 + \cdots$。

奇数$m = 2k + 1 \geq 5$。若$k$为偶数，两个乘积为$f^2q_{k+2}q_k^3$和$q_{k-1}q_{k+1}^3$，次数分别为$6 + d_{k+2} + 3d_k = 2k^2 + 2k$和$d_{k-1} + 3d_{k+1} = 2k^2 + 2k$。若$k$为奇数，它们是$q_{k+2}q_k^3$和$f^2q_{k-1}q_{k+1}^3$，次数也都是$2k^2 + 2k = d_m$。两种情形下首项系数分别为$(k + 2)k^3$和$(k - 1)(k + 1)^3$，其差为$2k + 1 = m$。

偶数$m = 2k \geq 6$。括号中有乘积$q_{k+2}q_{k-1}^2$和$q_{k-2}q_{k+1}^2$。无论$k$是奇是偶，它们的次数都是$d_{k+2} + 2d_{k-1} = d_{k-2} + 2d_{k+1}$，加上$d_k$得到$2k^2 - 2 = d_m$。首项系数为$(k + 2)(k - 1)^2 = k^3 - 3k + 2$和$(k - 2)(k + 1)^2 = k^3 - 3k - 2$，差为 4。所以$q_m$的首项系数为$k \cdot 4/2 = 2k = m$。每一步中首项系数在$\mathbb{Z}$中都是$m \neq 0$，所以次数恰为$d_m$。
:::

::: solution exr:tors-lutz
（a）@lem:tors-denominators用到$v(x^3) = 3v(x)$、$v(a), v(b) \geq 0$、和的$v$法则以及$v(y) \in \mathbb{Z}$。这些在$\mathbb{Q}_p$中对$a, b \in \mathbb{Z}_p$都成立。在@thm:tors-filtration中，第一步用到这些法则，以及除以单位$U$保持赋值。第二步用到域上三次方程的根之和以及@exr:glaw-collinear-sum，它在任意域上都成立。第三步用到同样的法则。第四步用到整数$n$的$v_p(n)$法则，它在$\mathbb{Q}_p$中相同。所以每一步对$E(\mathbb{Q}_p)$中的点都成立。

（b）由引理，满足$v_p(x) < 0$的有限阶点属于$E(p)$，这与第 3 部分矛盾。所以$v_p(x) \geq 0$，进而$v_p(y) \geq 0$。

（c）$E(\mathbb{Q})$中的有限阶点，对每个$p$都是$E(\mathbb{Q}_p)$中的有限阶点。所以对每个$p$都有$v_p(x) \geq 0$和$v_p(y) \geq 0$，从而使$x$和$y$为整数。每个素数都在各自的域$\mathbb{Q}_p$中处理，不需要整体论证。
:::

::: solution exr:tors-mazur-list
（a）如果$P$的阶为4，$Q$的阶为3，则$P + Q$的阶为12。在十五个群中，只有$\mathbb{Z}/12\mathbb{Z}$含有阶为12的元素。群$\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/6\mathbb{Z}$的指数为6。

（b）挠子群包含$E[2] \cong \mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$，所以它不是循环群，其阶能被 4 和 3 整除。列表中唯一这样的群是$\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/6\mathbb{Z}$。

（c）列表中循环群的阶为 1 到 10 和 12，其余群的阶为 4、8、12、16。所以阶至多为 16。阶确定群，除非该阶出现两次，这发生在 4（$\mathbb{Z}/4\mathbb{Z}$或$\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$）、8（$\mathbb{Z}/8\mathbb{Z}$或$\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/4\mathbb{Z}$）和 12（$\mathbb{Z}/12\mathbb{Z}$或$\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/6\mathbb{Z}$）时。
:::
