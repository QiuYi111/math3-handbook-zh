---
title: 答案与解法
---

## 自我检测

::: answer chk:grob-opening
1. $(x + 1)(y^2 - 1) = xy^2 + y^2 - x - 1$和$x(xy - 1) = x^2y - x$的和加上$2x + 1$等于$x^2y + xy^2 + y^2$。
2. 减去 $xy(x - y)$，得到 $2xy^2 + y^2$。减去 $2y^2(x - y)$，得到 $2y^3 + y^2$。减去 $2y(y^2 - 1)$ 再减去 $1 \cdot (y^2 - 1)$，得到 $2y + 1$。
3. 不对。两个生成元在$(1, 1)$处都等于$0$，因此该理想中的每个元素在该处都等于$0$，但$2x + 1$是$3$。
:::

::: answer chk:grob-orders
1. 字典序：$x^3, xyz, xz^2, y^4, y^2z$。分次字典序：$y^4, x^3, xyz, xz^2, y^2z$。分次反字典序：$y^4, x^3, xyz, y^2z, xz^2$。
2. 字典序：$7x^3$。分次字典序：$3x^2z^2$。分次反字典序：$-5xy^3$。
3. 性质2不成立，因为$1$是最高次单项式。性质1成立。这个顺序不是良序，因为$1 > x > x^2 > \cdots$。
:::

::: answer chk:grob-division
1. 结果与@eq:grob-division-run相同。项$x^3$不能被$xy$整除，因此第一步使用$x^2 - y$。下一步使用$xy - 1$与因子$3$，而$y$和$3$移至余数部分。
2. 先用$x - y$：$x^2 \to xy \to y^2$，因此余式是$y^2$。先用$x - z$：$x^2 \to xz \to z^2$，因此余式是$z^2$。
3. 对于$s = 0$，没有可用的除式，并且$r = f$。如果$f_i$是非零常数，那么$\mathrm{LM}(f_i) = 1$整除每个单项式，因此$r = 0$。
:::

::: answer chk:grob-bases
1. 不对。该理想包含$(x - z) - (x - y) = y - z$，其首项$y$不是$x$的倍数。
2. 是的，它是一个非零元素的有限集合，属于$I$。它的首项幂次位于$\operatorname{in}(I)$，而$G$的首项幂次已经生成它。
3. 是的，除法将$x^3y^2$变为$y^4$，再变为$y^2$。所以$x^3y^2 - y^2$的余数是$0$。
:::

::: answer chk:grob-buchberger
1. $L = x^2y^2$，和 $S(f, g) = \frac{y}{2} f - \frac{x}{3} g = -\frac{x}{3} - \frac{yz}{2}$。
2. 对于$(2, 4)$：$S = z(x^3 - z) - x^2(xz - y^2) = x^2y^2 - z^2$。减去$y^2(x^2 - y)$得到$y^3 - z^2$，此时$g_1, \dots, g_4$中没有一个首项能整除$y^3$或$z^2$。对于$(3, 4)$：$S = z(xy - z) - y(xz - y^2) = y^3 - z^2 = g_5$，因此余式是$0$。
3. $S = (x + 2y) - (x + y) = y$，约化基是$\{x, y\}$。对于次数为$1$的多项式，首项为$\mathrm{LM}(f) = \mathrm{LM}(g)$的S-多项式是一次行变换，约化基就是约化行阶梯形。
:::

::: answer chk:grob-elimination
1. 字典序下的约化基是$\{x - y, y^2 - 1\}$，正如@sec:grob-opening所提示的，并由@exr:grob-reduced-example证明。因此$I_1 = (y^2 - 1)$。零点是$(1, 1)$和$(-1, -1)$，在特征$2$下二者相等。
2. 手动计算，$t = x - 1$和$y = (x - 1)^2$。结合$t > x > y$，$(x - t - 1, y - t^2)$的约化基为$\{t - x + 1,\ x^2 - 2x - y + 1\}$。因此，消元理想由$x^2 - 2x - y + 1$生成。
3. $\{x^2 - y\}$是字典序下的Gröbner基，所以$I_1 = (0)$，其零点集就是整条轴。投影由满足$y \ge 0$的项组成，因为$y = x^2$。
:::

::: answer chk:grob-hilbert
1. 标准单项式是 $1$ 和 $y$，因此维数是 $2$。
2. $\operatorname{in}((f)) = (m)$，其中$m = \mathrm{LM}(f)$的次数为$e$。在次数$d$上有$d + 1$个单项式；当$d \ge e$时，其中$d - e + 1$个是$m$的倍数。因此，当$d < e$时$H_{P/(f)}(d) = d + 1$，而当$d \ge e$时$H_{P/(f)}(d) = e$。
3. $S(f, g) = w(xz - y^2) - z(xw - yz) = yz^2 - y^2w = -y(yw - z^2)$。在字典序下$y^2w > yz^2$。因此这是用$f$、$g$和$yw - z^2$表示的标准形式。
:::

::: answer chk:grob-decide
1. 是的。$(x^2, y^3, 1 - t(x + y))$在$k[t, x, y]$中的约化基是$\{1\}$。直接计算时，$(x + y)^4$的每一项$x^iy^{4 - i}$都满足$i \ge 2$或$4 - i \ge 3$，所以$(x + y)^4 \in (x^2, y^3)$。
2. $\mathbb{R}^2$中不存在，因为$x^2 + 1 > 0$。但该基不是$\{1\}$，因为在$\mathbb{C}^2$中有公共零点，即$x = \pm i$和$y = \pm 1$。字典序下的约化基是$\{x^2 + 1, y^2 - 1\}$。
3. 设$U = (tx, (1 - t)y)$。$tx$与$ty - y$的S-多项式是$y \cdot tx - x(ty - y) = xy$。在满足$t > x > y$的字典序下，约化基为$\{tx, ty - y, xy\}$，所以$(x) \cap (y) = (xy)$。
:::

## 练习题

::: solution exr:grob-order-quadrics
兰兰和字典序：$x^2, xy, xz, y^2, yz, z^2$。次数相等，因此字典序使用字典序，两个列表相同。反序字典序：$x^2, xy, y^2, xz, yz, z^2$。此处先比较$z$的幂次，幂次较小者获胜。因此$xz$和$y^2$交换位置。
:::

::: solution exr:grob-two-remainders
先用$xy - 1$，余下的多项式依次变为
$$ x^2y + xy^2 + y^2 \ \to\ xy^2 + y^2 + x \ \to\ y^2 + x + y \ \to\ x + y + 1 . $$
倍数是$x(xy - 1)$、$y(xy - 1)$和$y^2 - 1$，之后再也无法继续分解。以$y^2 - 1$为先，$x^2y$仍只是$xy$的倍数。
$$ x^2y + xy^2 + y^2 \ \to\ xy^2 + y^2 + x \ \to\ y^2 + 2x \ \to\ 2x + 1 , $$
倍数分别为 $x(xy - 1)$、$x(y^2 - 1)$ 和 $y^2 - 1$。

先用$x^2y^2$和$xy - 1$，得到$x^2y^2 \to xy \to 1$。先用$y^2 - 1$，得到$x^2y^2 \to x^2$，而余式是$x^2$。两个余式与$x^2y^2$之差都属于该理想。所以$x^2 - 1 \in (xy - 1, y^2 - 1)$。
:::

::: solution exr:grob-leading
在字典序和分次字典序中，当$x > y > z$时，首项分别是$-x^2$和$-x^3$，它们生成$(x^2)$，但不生成$\operatorname{in}(I)$。因为$x(y - x^2) - (z - x^3) = xy - z$在$I$中，并且在两种序下，它的首单项式都是$xy$，而不在$(x^2)$中。

在满足$z > y > x$的字典序下，首项是$y$和$z$，它们生成$\operatorname{in}(I)$。否则会存在某个非零的$f \in I$，其首单项式不是$y$或$z$的幂。这是$x$的幂，所以所有更小的单项式都是$x$和$f \in k[x]$的幂。代入$y = x^2$和$z = x^3$。$I$中的每个元素都变为$0$，但$f$不变。因此$f = 0$，矛盾。
:::

::: solution exr:grob-well-ordered
1. 若$1 > m$对某个单项式$m$成立，则乘以$m^i$可得$m^i > m^{i + 1}$对所有$i \ge 0$成立。所以$1 > m > m^2 > \cdots$，于是$m$的幂构成的集合没有最小元。这证明了一个方向。另一个方向是@prop:grob-well-ordered。下面给出第二个证明。假设$m_1 > m_2 > \cdots$是无限序列。理想$(m_1, \dots, m_i)$构成递增链，因此对某个$i$，单项式$m_{i + 1}$属于$(m_1, \dots, m_i)$。所以它是某个$m_j$的倍数，其中$j \le i$，于是$m_{i + 1} \ge m_j$，矛盾。没有最小元的非空集合必包含这样的序列。
2. 若$a + b\sqrt{2} = c + d\sqrt{2}$，则$(b - d)\sqrt{2}$是整数，所以$b = d$且$a = c$。因此这个序是全序，因为实数的序是全序。乘以$x^uy^v$会给两个数同时加上$u + v\sqrt{2}$，这满足性质1。性质2成立是因为$a + b\sqrt{2} \ge 0$。由于$1 < \sqrt{2} < 2$，有$x < y < x^2$。
:::

::: solution exr:grob-unique-remainder
1. 对于$f \in P$，其余式为$r$，有$f = (f - r) + r \in I + W$。由@prop:grob-macaulay的第1部分，$I \cap W$中的一个元素等于$0$。所以$P = I \oplus W$，余式是$W$中的分量，投影是线性的。设$r$和$r'$分别是$f$和$g$的余式。则$fg - rr' = f(g - r') + r'(f - r)$属于$I$。由@cor:grob-membership，$fg$和$rr'$的余式相同。
2. 设$f \in I$非零。若不存在$\mathrm{LM}(g)$使得$g \in G$整除$\mathrm{LM}(f)$，则除法的第一步将$\mathrm{LT}(f)$移至余式，对$G$的每一顺序而言。所有后续项均更小，因此它保持在余式中，余式不再$0$。这与假设矛盾。所以$\mathrm{LM}(f)$是某个$\mathrm{LM}(g)$的倍数，且$G$的首项生成$\operatorname{in}(I)$。
:::

::: solution exr:grob-s-pair
最小公倍数是$xy^2$，且$S = y(xy - 1) - x(y^2 - 1) = x - y$。$x$和$y$都不能被$xy$或$y^2$整除，所以余式是$x - y \ne 0$。由@thm:grob-criterion，该集合不是Gröbner基。直接来看，$x - y$属于该理想，但它的首单项式$x$不在$(xy, y^2)$中。

对于$xy - a$和$y^2 - b$，得到$S = -ay + bx$，它等于自身的余式。当且仅当$a = b = 0$时，它是$0$。所以只有$\{xy, y^2\}$是Gröbner基。
:::

::: solution exr:grob-reduced-example
由上一题得 $x - y \in I$。也有 $xy - 1 = y(x - y) + (y^2 - 1)$，所以 $I = (x - y, y^2 - 1)$。这两个多项式的 S-多项式为
$$ y^2(x - y) - x(y^2 - 1) = x - y^3 = (x - y) - y(y^2 - 1) , $$
一个标准表示，因为 $x > y^3$ 在字典序下成立。因此它们构成格罗布纳基。两个首项系数都是 $1$。$x - y$ 的任一项都不是 $y^2$ 的倍数，$y^2 - 1$ 的任一项也都不是 $x$ 的倍数。所以该基是约化的。

标准单项式是 $1$ 和 $y$，所以维数是 $2$。将 $x$ 换为 $y$，将 $y^2$ 换为 $1$。于是得到 $x^2y + xy^2 + y^2 \to 2y^3 + y^2 \to 2y + 1$，而 $x + y + 1$ 和 $2x + 1$ 也给出 $2y + 1$。开头两个余式不同，但模 $I$ 时它们是同一个元素。
:::

::: solution exr:grob-node
取首项系数 $1$，生成元为 $g_1 = t^2 - x - 1$ 和 $t^3 - t - y$。从第二式减去 $t g_1$，得到 $tx - y$，因为 $t^3 - t - y - t^3 + tx + t = tx - y$。所以 $I = (g_1, g_2)$，其中 $g_2 = tx - y$。然后
$$ S(g_1, g_2) = x(t^2 - x - 1) - t(tx - y) = ty - x^2 - x , $$
这是新的；记为 $g_3$。接下来
$$ S(g_2, g_3) = y(tx - y) - x(ty - x^2 - x) = x^3 + x^2 - y^2 , $$
这是新的；记为 $g_4$。其余各对有标准表示：

- $S(g_1, g_3) = y g_1 - t g_3 = tx^2 + tx - xy - y = (x + 1) g_2$;
- $S(g_1, g_4) = x^3 g_1 - t^2 g_4 = (y^2 - x^2) g_1 - (x + 1) g_4$，首项为 $t^2x^2$；
- $S(g_2, g_4) = x^2 g_2 - t g_4 = -tx^2 + ty^2 - x^2y = -x g_2 + y g_3$;
- $S(g_3, g_4) = x^3 g_3 - ty g_4 = (y^2 - x^2) g_3 - (x^2 + x) g_4$.

所以约化基是 $\{t^2 - x - 1,\ tx - y,\ ty - x^2 - x,\ x^3 + x^2 - y^2\}$。由 @thm:grob-elimination 可知，$I \cap k[x, y] = (x^3 + x^2 - y^2)$。该节点是 $(0, 0)$，其中 $t^2 = 1$ 且 $t^3 = t$。所以 $t = 1$ 和 $t = -1$ 都能给出它，并且当 $2 \ne 0$ 时二者不同。
:::

::: solution exr:grob-quotient
由于$P$是整环，$g \in (f)$决定了$g/f \in P$。若$h \in (I : f)$，则$hf \in I \cap (f)$且$h = (hf)/f$。反之，若$g \in I \cap (f)$，则$(g/f) f = g \in I$，所以$g/f \in (I : f)$。若$g = \sum_i a_i h_i$，则$g/f = \sum_i a_i (h_i/f)$，这证明了生成元的命题。

对于 $I = (x^2, xy)$，我们有 $I \subseteq (x)$，所以 $I \cap (x) = I$，且 $(I : x) = (x, y)$。单项式属于 $I \cap (y)$ 当且仅当它是 $y$ 的倍数，同时是 $x^2$ 或 $xy$ 的倍数，也就是 $xy$ 的倍数。所以 $I \cap (y) = (xy)$，且 $(I : y) = (x)$。
:::

::: solution exr:grob-division
设 $\Delta_i$ 为满足以下条件的单项式集合：它能被 $\mathrm{LM}(f_i)$ 整除，且不被任何满足 $j < i$ 的 $\mathrm{LM}(f_j)$ 整除。设 $\Delta_0$ 为不被任何 $\mathrm{LM}(f_i)$ 整除的单项式集合。集合 $\Delta_0, \dots, \Delta_s$ 互不相交，并且包含所有单项式。这些条件说明：$r$ 中的单项式都属于 $\Delta_0$，并且对 $q_i$ 的每个单项式 $m$，都有 $m\,\mathrm{LM}(f_i) \in \Delta_i$。

*存在性。* 算法使用第一个满足$\mathrm{LM}(f_i)$整除$\mathrm{LM}(p)$的$i$。因此，对每一个进入$q_i$的项$t$，都有$\mathrm{LM}(p) = \mathrm{LM}(t f_i) \in \Delta_i$。

*唯一性*。差和常数倍也满足条件，因为条件只限制哪些单项式出现。因此只需证明 $\sum_i q_i f_i + r = 0$ 蕴含 $q_1 = \dots = q_s = r = 0$。非零的 $q_i f_i$ 的首项是 $\mathrm{LM}(q_i)\,\mathrm{LM}(f_i) \in \Delta_i$，非零的 $r$ 的首项属于 $\Delta_0$。所以这些首项彼此不同。若某些加项不是 $0$，则这些单项式中最大的一个无法抵消，矛盾。

*线性性。*设$f$和$g$的商为$q_i, q_i'$余式为$r, r'$，并设$a \in k$。那么$q_i + a q_i'$和$r + a r'$满足$f + ag$的条件。由唯一性，它们就是它的商和余式。
:::

::: solution exr:grob-criterion
1. $S(g_i, g_j)$ 的标准表示中，所有项都满足 $\mathrm{LM}(a_l g_l) \le \mathrm{LM}(S(g_i, g_j)) < L_{ij}$。若 $S(g_i, g_j) = 0$，则所有 $a_l$ 都是 $0$。因此该数对是好的。在 @thm:grob-criterion 中证明 (3) 蕴含 (1) 时，标准表示只用了一次，用来估计 $v_j a_{jl} g_l$ 的界。这里 $e$ 是 $J$ 的最后一个下标，且由 @lem:grob-cancellation 的第 2 部分得 $v_j L_{je} = x^\delta$。若数对 $(j, e)$ 是好的，则 $\mathrm{LM}(v_j a_{jl} g_l) < v_j L_{je} = x^\delta$。证明所需的仅此而已。
2. 由于$\mathrm{LM}(g_i)$和$\mathrm{LM}(g_l)$整除$L_{ij}$，所以$L_{il}$也整除$L_{lj}$同理，$L_{ij}$整除@eq:grob-s-polynomial由$g_l$含这些项的项相消于
$$ \frac{L_{ij}}{L_{il}}\, S(g_i, g_l) + \frac{L_{ij}}{L_{lj}}\, S(g_l, g_j) = S(g_i, g_j) . $$
代入好数对的两个表达式。每个乘积都小于 $(L_{ij}/L_{il}) L_{il} = L_{ij}$ 或 $(L_{ij}/L_{lj}) L_{lj} = L_{ij}$。所以 $(i, j)$ 是好的。一个数对与它的反向数对同时是好的，因为 $S(g_j, g_i) = -S(g_i, g_j)$。

首项单项式是 $x^2, x^3, xy, xz, y^3$。检查五个数对 $(1, 2)$、$(1, 3)$、$(1, 4)$、$(3, 4)$ 和 $(3, 5)$。其余数对按这个顺序推出。由于 $x^2$ 整除 $x^3y$ 和 $x^3z$，数对 $(2, 3)$ 和 $(2, 4)$ 可由 $(1, 2)$ 结合 $(1, 3)$ 和 $(1, 4)$ 推出。由于 $xy$ 整除 $x^2y^3$ 和 $xy^3z$，数对 $(1, 5)$ 可由 $(1, 3)$ 和 $(3, 5)$ 推出，数对 $(4, 5)$ 可由 $(3, 4)$ 和 $(3, 5)$ 推出。由于 $x^2$ 整除 $x^3y^3$，数对 $(2, 5)$ 可由 $(1, 2)$ 和 $(1, 5)$ 推出。

顺序很重要。一个数对之所以可以跳过，只能是因为另有已证明是好的数对。在字典序下，对 $x,\ x - y,\ x - z$ 中的每一对来说，它都可由另外两对推出。但 $S(x, x - y) = y$ 不能被 $x$ 整除，所以该集合不是格罗布纳基。
:::

::: solution exr:grob-reduced
1. 去掉 $g$ 不改变首项单项式生成的理想，所以仍得到格罗布纳基。最后，没有哪个首项单项式整除另一个。现在设 $r$ 为 $g$ 除以其余元素的余式。第一步把 $\mathrm{LT}(g)$ 移到余式中，因为没有其他首项单项式整除它。所以 $\mathrm{LT}(r) = \mathrm{LT}(g)$。又有 $r \in I$，所以新集合仍是格罗布纳基，且首项单项式不变。$r$ 的任一项都不被其他元素的首项单项式整除。后续各步中这一性质保持不变，因为首项单项式不变。经过一轮并除以首项系数后，该基是约化的。由 @thm:grob-reduced 可知，它就是约化基。
2. 它们相等。首先，$xy - z = x(y - x^2) - (z - x^3)$ 属于第一个理想，$x^2 - y$ 也属于它。反之，$x^3 - z = x(x^2 - y) + (xy - z)$ 属于第二个理想。也可以比较约化基，它们都是 @eq:grob-cubic-lex。
3. 设 $G$ 为 $I$ 的约化格罗布纳基。它在 $K[x_1, \dots, x_n]$ 上生成 $IK$。S-多项式和除法在 $P$ 与 $K[x_1, \dots, x_n]$ 中是同样的计算，所以所有余式都是 $0$。由 @thm:grob-criterion 可知，$G$ 是 $IK$ 的格罗布纳基，且 @def:grob-reduced 没有提到域。所以它是约化基。设 $f \in IK \cap P$。它除以 $G$ 的余式是 $0$，且除法在 $P$ 中进行。所以 $f \in I$。另一个包含关系成立，因为 $I \subseteq IK$。
:::

::: solution exr:grob-elimination
1. 若 $\mathrm{LM}(g)$ 只包含 $x_{l + 1}, \dots, x_n$，则由消元性质，所有更小的单项式也如此。这是 @thm:grob-elimination 的证明中唯一用到字典序（lex）的地方。其余部分逐字成立，只需把给定的序限制在 $x_{l + 1}, \dots, x_n$ 中的单项式上。
2. 两个不同的单项式总能由 grevlex 分出大小，所以这是全序。它是传递的，因为它按字典序比较（次数，单项式）对。乘以一个单项式会给两个次数加上同一个数，并保持 grevlex 比较，这就得到性质 1。$x_1, \dots, x_l$ 中的次数至少为 $0$，且 $1$ 在 grevlex 下最小，这就得到性质 2。若一个单项式含 $x_1, \dots, x_l$ 中的某一个，则它在其中的次数为正。所以它比不含这些变量的单项式大。
3. 设 $h_1 = x^2 - y$，$h_2 = xy - z$，$h_3 = y^2 - xz$。由 @exr:grob-reduced 的第 2 部分，$I = (h_1, h_2)$。在 grevlex 下，首项单项式是 $x^2$，$xy$，$y^2$。我们有
$$ \begin{gathered} S(h_1, h_2) = xz - y^2 = -h_3 , \qquad S(h_2, h_3) = x^2z - yz = z h_1 , \\ S(h_1, h_3) = x^3z - y^3 = xz h_1 - y h_3 . \end{gathered} $$
所以 $h_3 \in I$，且三者都是标准表示。在最后一个中，两个乘积的首项单项式是 $x^3z$ 和 $y^3$，而 $x^3z$ 的次数是 $4$。该基是约化的。它的任一元素都不属于 $k[y, z]$。但 $I_1 = (y^3 - z^2)$ 不是 $0$。所以 @thm:grob-elimination 对 grevlex 不成立。
:::

::: solution exr:grob-finite
1. 由 @prop:grob-macaulay，$P/I$ 的维数等于标准单项式的个数。这也是 $P/\operatorname{in}(I)$ 的维数。由 A4 中的 @prop:noeth-standard-basis，它有限当且仅当对每个 $i$，某个幂 $x_i^N$ 属于 $\operatorname{in}(I)$。这意味着存在某个 $\mathrm{LM}(g)$，满足 $g \in G$，且整除 $x_i^N$，所以 $\mathrm{LM}(g)$ 是 $x_i$ 的幂。反之，若 $x_i$ 的某个幂是首项单项式，则它属于 $\operatorname{in}(I)$。
2. 设 $a^{(1)}, \dots, a^{(m)} \in \overline{k}^n$ 是 $I$ 的不同零点。对 $i \ne j$，选取一个坐标 $c$ 使 $a^{(i)}_c \ne a^{(j)}_c$，并令 $p_i$ 为各项 $(x_c - a^{(j)}_c)/(a^{(i)}_c - a^{(j)}_c)$ 对 $j \ne i$ 的乘积。则 $p_i(a^{(i)}) = 1$，且对 $j \ne i$ 有 $p_i(a^{(j)}) = 0$。假设 $\sum_i c_i p_i$ 属于 $I$ 在 $\overline{k}$ 上生成的理想，其中 $c_i \in \overline{k}$。在 $a^{(i)}$ 处的值为 $0$，所以 $c_i = 0$。因此 $p_i$ 的类线性无关，且 $m$ 至多等于该商环在 $\overline{k}$ 上的维数。由 @exr:grob-reduced 的第 3 部分，约化格罗布纳基不变，所以该维数是 $\dim_k P/I$。
3. 若 $x = 0$，则 $y^2 = x^3 = 0$，这给出 $(0, 0)$。若 $x \ne 0$，则 $xy^2 = x$ 给出 $y^2 = 1$，进而 $x^3 = 1$。由于 $6 \ne 0$，这样的 $x$ 有三个，这样的 $y$ 有两个。这又给出六个零点，所以共有 $7 < 8$。因此第 2 部分的上界未必能达到。理想 $(x_1^2)$（其中 $n = 1$）也说明了这一点：它只有一个零点，维数为 $2$。
:::

::: solution exr:grob-buchberger-thesis
指南。第五节研究最小公倍数，第六节给出简化算法。

1. 将$f$和$g$除以它们的首项系数，就得到$f = u - f'$和$g = v - g'$，其中$u = \mathrm{LM}(f)$、$v = \mathrm{LM}(g)$。由于没有变量同时出现在$u$和$v$中，所以$L = uv$，
$$ S(f, g) = vf - ug = (g + g')f - (f + f')g = g' f - f' g . $$
若$f' = 0$或$g' = 0$，则至多剩下一个乘积，且这种表示是标准的。否则，首项分别是$\mathrm{LM}(g')u$和$\mathrm{LM}(f')v$。若二者相等，则$u$整除$\mathrm{LM}(f')v$，从而$\mathrm{LM}(f')$，因为$u$和$v$没有公共变量。但$\mathrm{LM}(f') < u$。所以二者不相等，较大的是$\mathrm{LM}(S(f, g))$，且这种表示是标准的。
2. 设 $g_1 = x^2 + x - 2y$、$g_2 = xz - z$ 和 $g_3 = z^2 + y - 2z$。箭头表示除以已找到的元素。三组配对产生新的元素：
$$ S(g_1, g_2) = 2xz - 2yz \to -2(yz - z) , \qquad g_4 = yz - z , $$
$$ S(g_2, g_3) = -xy + 2xz - z^2 \to -(xy - y) , \qquad g_5 = xy - y , $$
$$ S(g_3, g_4) = y^2 - 2yz + z^2 \to y^2 - y , \qquad g_6 = y^2 - y . $$
这里，余式除以首项系数后加入列表。首项单项式是$x^2, xz, z^2, yz, xy, y^2$。规则跳过六对$(1, 3)$、$(1, 4)$、$(1, 6)$、$(2, 6)$、$(3, 5)$和$(3, 6)$，它们的首项单项式没有公共变量。其余六对给出$0$：
$$ S(g_1, g_5) = 2xy - 2y^2 \to 2y - 2y = 0 , \qquad S(g_2, g_4) = xz - yz \to z - z = 0 , $$
$$ S(g_4, g_5) = -xz + yz \to -z + z = 0 , \qquad S(g_5, g_6) = xy - y^2 \to y - y = 0 , $$
$$ S(g_2, g_5) = -yz + yz = 0 , \qquad S(g_4, g_6) = -yz + yz = 0 . $$
这解释了全部十五组项。没有任何一个$g_i$的项能被另一个的首项整除，因此六个多项式构成简化基。标准单项式$1, x, y, z$构成$\mathbb{Q}[x, y, z]/I$的一个基。这就是论文所发现的基。
:::

::: solution exr:grob-mayr-meyer
1. *字典序。*把前一个生成元中的$x_{n - 1}$替换为$x_n^d$，依此类推。这样得到$x_i - x_n^{d^{n - i}} \in I$，其中$1 \le i < n$；这些多项式生成$I$。它们的首项单项式$x_1, \dots, x_{n - 1}$两两没有公共变量。根据@exr:grob-buchberger-thesis的第1部分，它们构成格罗布纳基，而且是约化的。最高次数是$d^{n - 1}$。*分次反字典序。*由于$d \ge 2$，给定生成元的首项单项式是$x_2^d, \dots, x_n^d$。它们也两两没有公共变量。所以$\{x_{i + 1}^d - x_i : 1 \le i < n\}$是约化基，次数为$d$。
2. 指南。根据@swanson2003，梅尔-迈耶理想中变量的个数随$n$线性增长，生成元的次数随$d$线性增长。该理想中某个元素所需的系数，其次数关于$n$是双指数的。赫尔曼界关于变量个数是双指数的，所以两者的增长形态相同。在第1部分中，每增加一个变量，次数就乘以$d$。留意生成元的每一层是如何建立在前一层之上的。
:::

::: solution exr:grob-compute
函数`Buchberger`和`Reduced`的@alg:grob-buchberger给出$x^2 - y$、$xy - z$、$xz - y^2$、$y^3 - z^2$，对应于$x > y > z$。对于$z > y > x$，它们给出$z - x^3$和$y - x^2$，即生成元本身。它们的首项$z$和$y$没有公共变量，因此一个S-多项式余式为$0$。顺序$z > y > x$将$z$和$y$用参数$x$表示出来。顺序$x > y > z$要求不含$x$的关系，而这些关系在生成元中不可见。测试`examples/A7/groebner`包含两种情形。
:::

::: solution exr:grob-lean
库仑定理要求首项系数是单位，这在域中成立。它把商式给出为具有有限支撑的函数，而`Finsupp.linearCombination`是各项乘积之和。

```lean
import Mathlib

open scoped MonomialOrder

example (F σ : Type*) [Field F] (m : MonomialOrder σ) (s : ℕ)
    (b : Fin s → MvPolynomial σ F) (hb : ∀ i, b i ≠ 0) (f : MvPolynomial σ F) :
    ∃ (q : Fin s → MvPolynomial σ F) (r : MvPolynomial σ F),
      f = ∑ i, q i * b i + r ∧
      (∀ i, m.degree (b i * q i) ≼[m] m.degree f) ∧
      ∀ c ∈ r.support, ∀ i, ¬ m.degree (b i) ≤ c := by
  have hu : ∀ i, IsUnit (m.leadingCoeff (b i)) := fun i =>
    (m.leadingCoeff_ne_zero_iff.mpr (hb i)).isUnit
  obtain ⟨q, r, hf, hq, hr⟩ := m.div hu f
  refine ⟨q, r, ?_, hq, hr⟩
  rw [hf, Finsupp.linearCombination_apply, Finsupp.sum_fintype _ _ (by simp)]
  simp [smul_eq_mul]
```
:::
