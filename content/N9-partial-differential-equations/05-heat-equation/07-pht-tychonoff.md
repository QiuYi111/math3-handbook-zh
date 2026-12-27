---
title: 兰兰的例子
---

## 一根无原因而变热的杆

一根杆在时刻$0$时处处温度为$0$，且无热源。我们现在写出一个在后期时间中不趋于$0$的解。安德烈·蒂霍诺夫于1935年发现它，被称为**蒂霍诺夫的例子**[@tychonoff1935b]。它并不违反@thm:pht-growth，因为它在$|x| \to \infty$处增长过快。

想法是交换$x$和$t$的角色。规定在点$x = 0$处所有时刻的温度，设为$\varphi(t)$，即$u_x(0, t) = 0$。寻找一个幂级数$u(x, t) = \sum_k c_k(t) x^k$。方程$u_{xx} = u_t$给出$(k + 2)(k + 1) c_{k+2} = c_k'$，结合$c_0 = \varphi$和$c_1 = 0$，可得
$$ u(x, t) = \sum_{k=0}^\infty \frac{\varphi^{(k)}(t)}{(2k)!} \, x^{2k} . $$ {#eq:pht-tychonoff}
我们想要一个函数$\varphi$，它在$t \le 0$处是$0$的，而在之后不是$0$的。这个光滑函数
$$ \varphi(t) = e^{-1/t^2} \ \text{ for } t > 0 , \qquad \varphi(t) = 0 \ \text{ for } t \le 0 $$ {#eq:pht-flat}
这是真的。它在$0$处的所有导数都是$0$（@ex:tay-flat）。它的在$t > 0$处的导数很大，问题是该级数是否收敛。

::: lemma lem:pht-flat-derivatives (平坦函数的导数）{lean="none: Mathlib 不存在 exp(-1/t^2) 的导数的柯西估计}) of all orders in this form"}
对所有 $k \ge 0$ 和 $t > 0$，
$$ |\varphi^{(k)}(t)| \le k! \Big( \frac8t \Big)^k e^{-1/(2t^2)} \le k! \, 8^k \Big( \frac ke \Big)^{k/2} , $$ {#eq:pht-flat-bound}
其中最后一个因子为$1$对于$k = 0$。
:::

::: proof
修正 $t > 0$。函数 $z \mapsto e^{-1/z^2}$在 $z \ne 0$处是全纯的，当实数 $z > 0$时，它为 $\varphi$。我们在圆周 $|z - t| = \frac t8$上使用柯西估计。在此圆周上，$z = t(1 + w)$满足 $|w| = \frac18$，且
$$ \Big| \frac{1}{(1 + w)^2} - 1 \Big| = \frac{|2w + w^2|}{|1 + w|^2} \le \frac{\frac28 + \frac1{64}}{(\frac78)^2} = \frac{17}{49} < \frac12 . $$
$\frac{1}{(1+w)^2}$的实部至少为$\frac12$，$\frac{1}{z^2}$的实部至少为$\frac{1}{2t^2}$。因此，在圆上成立$|e^{-1/z^2}| \le e^{-1/(2t^2)}$。由@thm:cif-estimates与半径$\frac t8$可得第一个不等式。

第二个问题填入$s = \frac1t$。函数$s^k e^{-s^2/2}$在$s > 0$上的最大值出现在$ks^{k-1} = s^{k+1}$处，即$s = \sqrt k$。该处的值为$k^{k/2} e^{-k/2}$。
:::

::: theorem thm:pht-tychonoff (Tychonoff 的例子) {lean="none: needs the bounds for the derivatives of the flat function and a series of them, which Mathlib does not have"}
设$\varphi$为函数@eq:pht-flat。级数@eq:pht-tychonoff对所有$(x, t) \in \mathbb{R}^2$收敛，其和$u$具有以下性质。

1. $u$在$\mathbb{R}^2$和$u_t = u_{xx}$上具有所有阶的连续偏导数。
2. $u(x, t) = 0$ 对所有 $x$ 和所有 $t \le 0$。但 $u(0, t) = e^{-1/t^2} > 0$ 对 $t > 0$。
3. 对所有$|u(x, t)| \le \exp\big( \frac{8x^2}{t} - \frac{1}{2t^2} \big) \le e^{32x^4}$和所有$x$、$t > 0$成立。
4. 在$\mathbb{R} \times [0, T]$上，对于任意$T > 0$，不存在常数$A, a$满足$|u(x, t)| \le A e^{a|x|^2}$。
:::

::: proof
计划。第一步表明所有微分级数在每条带域$|x| \le R$上都一致收敛。这得出第一部分。其余部分由该公式及引理推出。

第一步：设$m_k = k! \, 8^k (\frac ke)^{k/2}$为@eq:pht-flat-bound中的上界。它对所有实数$t$成立，因为$\varphi^{(k)}(t) = 0$成立于$t \le 0$。在$t$中对一项求导$i$次，在$x$中求导$j$次。结果是：若$2k < j$成立，则为$0$；否则，当$|x| \le R$时成立。
$$ \Big| \varphi^{(k+i)}(t) \, \frac{x^{2k - j}}{(2k - j)!} \Big| \le m_{k+i} \, \frac{R^{2k - j}}{(2k - j)!} . $$
右边与$(x, t)$无关。我们用比值法证明其在$k$上的和收敛。利用$l = k + i \ge 1$，
$$ \frac{m_{l+1}}{m_l} = 8(l + 1) \, \sqrt{\frac{l + 1}{e}} \, \Big( 1 + \frac1l \Big)^{l/2} \le 8(l + 1)^{3/2} , $$
因为 $(1 + \frac1l)^l \le e$。所以两个相邻项的比值至多为
$$ \frac{8(k + i + 1)^{3/2} R^2}{(2k - j + 1)(2k - j + 2)} , $$
这趋近于$0$当$k \to \infty$。

根据魏尔斯特拉斯判别法（@thm:weierstrass-m-test），所有这些级数在$[-R, R] \times \mathbb{R}$上一致收敛。它们的项都是连续的。由@thm:uniform-limit-derivative应用于逐项部分和时，级数$u$的所有偏导数都存在，这些偏导数是相应微分后的级数之和，且是连续的。由于$R$是任意的，因此这结论成立于$\mathbb{R}^2$。特别地
$$ u_{xx} = \sum_{k=1}^\infty \varphi^{(k)}(t) \, \frac{x^{2k-2}}{(2k-2)!} = \sum_{k=0}^\infty \varphi^{(k+1)}(t) \, \frac{x^{2k}}{(2k)!} = u_t . $$

第二部分：对于$t \le 0$所有项都是$0$。对于$x = 0$仅剩下项$k = 0$。

第三部分：我们有$(2k)! \ge (k!)^2$，因为$\binom{2k}{k} \ge 1$。所以$\frac{k!}{(2k)!} \le \frac{1}{k!}$，且由引理
$$ |u(x, t)| \le e^{-1/(2t^2)} \sum_{k=0}^\infty \frac{1}{k!} \Big( \frac{8x^2}{t} \Big)^k = \exp\Big( \frac{8x^2}{t} - \frac{1}{2t^2} \Big) . $$
作为$s = \frac1t$的函数，指数$8x^2 s - \frac{s^2}{2}$在$s = 8x^2$处取得最大值$32x^4$。

若这样的常数存在，则@thm:pht-growth对$u$及对$-u$成立将推出$u = 0$在$\mathbb{R} \times [0, T]$上成立，与第2部分矛盾。
:::

所以，在$\mathbb{R}$上的柯西问题若有一个解，则有无穷多个解：如果$u_1$是一个解，那么对于每个数$b$，$u_1 + bu$都是另一个解。

第3部分中的指数$4$并非最优。在$|x|$的幂中，指数$2$是唯一性与失效之间的分界点（@exr:pht-tychonoff-1935）。

## 数字

::: example ex:pht-tychonoff (数列在某一时段)
取 $t = 0.3$。然后 $u(0, t) = e^{-1/0.09} = 1.5 \cdot 10^{-5}$。表格中的数字是 @eq:pht-tychonoff的部分和，以 $60$ 位小数计算得出，最后一行是级数的和。

| 项数至 | $x = 3$ | $x = 4$ | $x = 5$ |
|---|---|---|---|
| $k = 5$ | $87.1$ | $1.31 \cdot 10^3$ | $1.12 \cdot 10^4$ |
| $k = 10$ | $290$ | $6.95 \cdot 10^4$ | $4.05 \cdot 10^6$ |
| $k = 20$ | $10.3$ | $4.76 \cdot 10^5$ | $7.09 \cdot 10^8$ |
| $k = 40$ | $3.60$ | $-71.2$ | $-7.68 \cdot 10^9$ |
| 所有 | $3.60$ | $0.204$ | $0.729$ |

各项均有正负号且几乎完全抵消。在$x = 5$处，最大项约为$2.7 \cdot 10^{11}$，和为$0.729$。因此，在加法中大约丢失了$12$位数字，即使每一项都精确到最后一位。@fig:pht-tychonoff展示了部分和。

当时$0.3$本身仍很小。增长在早期以短促的爆发形式出现。$u(x, t)$在$0 < t \le 1$上的最大值约为$23$，对应$x = 3$在$t = 0.16$时，约为$5 \cdot 10^3$，对应$x = 4$在$t = 0.084$时。
:::

::: figure fig:pht-tychonoff {fig=n9-pht-tychonoff width=0.85}
@eq:pht-tychonoff的部分和在$t = 0.3$与$x$之间，包含到$k = 5$、$10$、$20$和$40$（细线），以及级数的和（粗线）。纵轴在$-1$至$1$区间为线性刻度，超出部分为对数刻度，方向均为如此。细线曲线远离粗线的部分随着项数增加向右移动。
:::

热量来自哪里？对于较小的$t$，解在远处剧烈振荡，冷热区域彼此相邻，并随着$t \to 0$趋向无穷远。人们可以说热量是从无穷远处传入的。一根真实的杆是有限的，因此这个解对它没有意义。

另一个条件也成立。戴维·威德在1944年证明了一个解$u \ge 0$由其初始值决定，且增长没有上界[@widder1944]。@exr:pht-widder贯穿了该证明。

::: check chk:pht-tychonoff
1. 证明$u(x, t) = \sum_k \frac{\varphi^{(k)}(t)}{(2k)!} x^{2k}$是关于$x$和$t$的$\varphi(t) = t^2$的多项式，并验证该方程。
2. 在哪个证明步骤中需要不包含$t$的@eq:pht-flat-bound中的界限？
3. 函数$v = u_x$也是以起点$0$为初始条件的解。$v(0, t)$是什么？$v = 0$吗？
:::
