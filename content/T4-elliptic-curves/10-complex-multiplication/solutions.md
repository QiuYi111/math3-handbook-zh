---
title: 答案与解法
---

## 自我检测

::: answer chk:cmul-examples
1. 因为$(-x)^3 - (-x) = -(x^3 - x) = -y^2 = (-iy)^2$，这个映射把$E$映到自身，且$O \mapsto O$，并且它是有理映射。它就是$[i]^3 = [-1][i] = [-i]$。2. $\alpha = 2i$，因为$2i \cdot 1 = 2i$和$2i \cdot 2i = -4$都属于$\Lambda_{2i}$。3. 是的。自同态$[\omega]$定义在$\mathbb{C}$上，且不属于$\mathbb{Z}$。它的格与$\Lambda_\omega$位似，所以$\tau = \omega$（@exr:cmul-lattice-x3-plus-1）。
:::

::: answer chk:cmul-orders
1. $\beta = 3i$给出$\operatorname{disc} = (6i)^2 = -36 = 3^2 \cdot (-4)$，所以导子为3。2. 不对。它的范数是$(1 + 5)/4 = 3/2$，但由@lem:cmul-integral可知，阶中的每个元素的范数都是整数。3. 由@eq:cmul-end-lattice，$\operatorname{End}(E) \cong R(\Lambda)$与$\Lambda = \varpi\mathbb{Z}[i]$。这个环包含$\mathbb{Z}[i]$，它正是$\mathcal{O}_K$对于$K = \mathbb{Q}(i)$而言。由@thm:cmul-orders的第2部分，可推知$K$的每个阶都属于$\mathcal{O}_K$，所以$R(\Lambda) = \mathbb{Z}[i]$。
:::

::: answer chk:cmul-forms
1. $x \mapsto x - y$给出$[5, -2, 1]$，交换得到$[1, 2, 5]$，而$x \mapsto x - y$给出$[1, 0, 4]$。2. 不成立：$|b| = a$但$b < 0$。变换$x \mapsto x + y$得到$[2, 2, 3]$，其值被简化。3. 这里$a \le \sqrt{8/3}$，所以$a = 1$，$b = 0$和$c = 2$。因此$h(-8) = 1$，形式为$[1, 0, 2]$。
:::

::: answer chk:cmul-j-values
1. $\mathbb{Z}[\sqrt{-3}] = \mathcal{O}_{-12}$，所以形式为$[1, 0, 3]$，其中$\tau_f = \sqrt{-3}$，且$j = 54000 = 2 \cdot 30^3$。2. 此时$\operatorname{Re}\tau_f = -b/(2a)$为$0$或$-1/2$，所以$q = e^{2\pi i\tau_f}$是实数。@eq:cmul-q-expansion的系数是整数，所以$j(\tau_f)$是实数。3. 有两个，因为$\mathbb{Z}[\sqrt{-5}] = \mathcal{O}_{-20}$、$h(-20) = 2$和@prop:cmul-forms-curves都适用。
:::

::: answer chk:cmul-integrality
1. 判别式为$-16$的本原既约形式只有$[1, 0, 4]$，因为$[2, 0, 2]$不是本原的。所以$H_{-16}(x) = x - j(2i) = x - 287496$。2. 由@eq:cmul-h-20可知，根为$632000 \pm \sqrt{632000^2 + 681472000} = 632000 \pm 282880\sqrt5$，而$\sqrt5$是无理数。3. 它的$j$是有理数，由@thm:cmul-integrality可知它在$\mathbb{Q}$上的次数为$h(D)$，所以$h(D) = 1$。
:::

::: answer chk:cmul-counting
1. $A + B = 9 \equiv 1 \pmod 4$，所以$A = 7$和$a_{53} = 14$。2. 证明中的8个点位于$E(\mathbb{F}_p)$。3. $19 = 5^2 - 5 \cdot 2 + 2^2$中$5$为奇数，$2$为偶数，且$5 + 2 \equiv 1 \pmod 3$。因此$a_{19} = 8$和$\#E(\mathbb{F}_{19}) = 16 - 8 + 4 = 12$。
:::

## 练习题

::: solution exr:cmul-forms-twenty
这里 $3a^2 \le 20$，所以 $a \in \{1, 2\}$，且 $b$是偶数，因为 $b^2 \equiv -20 \pmod 4$。对于 $a = 1$，$b = 0$和$c = 20/4 = 5$。对于 $a = 2$，$b \in \{0, 2\}$。然后 $b = 0$得出 $c = 20/8$，不是整数，而 $b = 2$得出 $c = 24/8 = 3$。简化形式为 $[1, 0, 5]$和$[2, 2, 3]$，所以 $h(-20) = 2$。它们的根位于虚轴上的 $\sqrt{-5} \approx 2.236i$和左边缘上的 $(-1 + \sqrt{-5})/2 \approx -0.5 + 1.118i$。
:::

::: solution exr:cmul-sqrt-minus-three
(a) 取$\beta = \sqrt{-3}$，@eq:cmul-disc给出$(2\sqrt{-3})^2 = -12 = 2^2 \cdot (-3)$，所以导子为 2。事实上$\mathbb{Z} + 2\mathbb{Z}[\omega] = \mathbb{Z} + \mathbb{Z}(-1 + \sqrt{-3}) = \mathbb{Z}[\sqrt{-3}]$。(b) 单位范数为$x^2 + 3y^2 = 1$，所以$y = 0$且$x = \pm1$。$\mathbb{Z}[\omega]$的六个单位中，只有$\pm1$属于$\mathcal{O}$，因为$\omega \notin \mathbb{Z}[\sqrt{-3}]$。(c) $[1, 0, 3]$有$\tau_f = \sqrt{-12}/2 = \sqrt{-3}$。对于$D = -12$，$a \le 2$且$b$为偶数。对于$a = 1$，我们得到$[1, 0, 3]$。对于$a = 2$，$b = 0$给出$c = 12/8$，而$b = 2$给出$[2, 2, 2]$，它不是本原的。所以$h(-12) = 1$。
:::

::: solution exr:cmul-j-i
各项为$1/q \approx 535.4917$、$744$、$c_1q \approx 367.6696$、$c_2q^2 \approx 74.9561$、$c_3q^3 \approx 5.6287$、$c_4q^4 \approx 0.2462$和$c_5q^5 \approx 0.0076$。部分和为$535.492$、$1279.492$、$1647.161$、$1722.117$、$1727.746$、$1727.992$和$1728.000$。从$c_1q$起，每一项都小于前一项的四分之一，因此总和迅速稳定下来。
:::

::: solution exr:cmul-primary
对于$p = 5 = 1^2 + 2^2$，配对是$(\pm1, \pm2)$和$(\pm2, \pm1)$。当$B$为偶数时，我们保持$(\pm1, \pm2)$。然后$A + B$是$3$或$-1$对于$A = 1$，以及$1$或$-3$对于$A = -1$。因此$A = -1$和$a_5 = -2$。函数$x^3 - x$在$x = 0, \dots, 4$处的值是$0, 0, 1, 4, 0$，所以有$3 + 2 + 2 = 7$个仿射点和$\#E(\mathbb{F}_5) = 8 = 5 + 1 + 2$个。

对于$p = 17 = 1^2 + 4^2$我们保持$(\pm1, \pm4)$。然后$A + B$是$5$或$-3$关于$A = 1$，两者皆为$\equiv 1 \pmod 4$，且$3$或$-5$关于$A = -1$。所以$A = 1$和$a_{17} = 2$。值$x^3 - x$在$x = 0, 1, 16$处为0。它在$x = 4, 5, 7, 10, 12, 13$处是一个非零平方，取值为$9, 1, 13, 4, 16, 8$，而在其余八个$x$处是非平方。所以$\#E(\mathbb{F}_{17}) = 1 + 3 + 12 = 16 = 17 + 1 - 2$。
:::

::: solution exr:cmul-lean-i-four
因为$i^2 = -1$，所以$i^4 = (i^2)^2 = 1$，且$i^2 = -1 \neq 1$。同构@eq:cmul-end-lattice是环同构，把$[i]$映到$i$。所以$[i]^4 = 1$且$[i]^2 = [-1] \neq 1$，并且$[i]$的阶为4。

```lean
import Mathlib.Basic.Complex.Basic
import Mathlib.Tactic.NormNum.Eq

example : Complex.I ^ 4 = 1 ∧ Complex.I ^ 2 ≠ 1 := by
  refine ⟨?_, ?_⟩
  · rw [show (4 : ℕ) = 2 * 2 by norm_num, pow_mul, Complex.I_sq]
    norm_num
  · rw [Complex.I_sq]
    norm_num
```
:::

::: solution exr:cmul-h-twenty-three
(a) 这里$3a^2 \le 23$，所以$a \le 2$，而$b$是奇数。当$a = 1$时，$b = 1$且$c = 24/4 = 6$。当$a = 2$时，$b = \pm1$且$c = 24/8 = 3$。两个符号都允许，因为$|b| < a < c$。所以$h(-23) = 3$。(b) 根是：$[2, 1, 3]$时为$\tau = (-1 + \sqrt{-23})/4$，$[2, -1, 3]$时为$(1 + \sqrt{-23})/4 = -\bar\tau$。于是$e^{2\pi i(-\bar\tau)}$是$q = e^{2\pi i\tau}$的共轭，而$c_n$都是实数，所以$j$的两个值互为共轭。当$[1, 1, 6]$时，$b = a$，且$q$是实数。(c) 这个和是$-3493225.69997 + 2 \cdot 737.84998 = -3491750.00001$，与$-3491750$在所示位数上相符。
:::

::: solution exr:cmul-omega
(a) $[\omega]^2[\omega] = [\omega]^3 = 1 = [\deg[\omega]]$，所以由@thm:isog-dual的第1部分，$[\omega]^2$是对偶。由@eq:cmul-omega-relation，它等于$-1 - [\omega]$。(b) 由@thm:isog-dual的第1、4、5部分，$\deg(a + b[\omega])$为$(a + b[\omega])(a + b[\omega]^2) = a^2 + ab([\omega] + [\omega]^2) + b^2[\omega]^3 = a^2 - ab + b^2$。(c) $a^2 - ab + b^2 = 3$的解为$\pm(1, -1)$、$\pm(2, 1)$和$\pm(1, 2)$。它们分别给出$\pm(1 - [\omega])$、$\pm(2 + [\omega])$和$\pm(1 + 2[\omega])$。这里$[\omega](1 - [\omega]) = 1 + 2[\omega]$，$[\omega]^2(1 - [\omega]) = -2 - [\omega]$，所以它们各自对六个单位$u$中的一个而言是$u(1 - [\omega])$。单位是自同构，所以由第10.1节，$\ker u(1 - [\omega]) = \ker(1 - [\omega]) = \{O, (0, \pm1)\}$。
:::

::: solution exr:cmul-a-thirteen
如同第10.6节，$A = 3$，$a_{13} = 6$和$\#E(\mathbb{F}_{13}) = 8$。$x^3 - x$在$x = 0, 1, 12$处为0。它在$x = 5$处为3，在$x = 8$处为10，两者都是平方，因为$4^2 = 16 \equiv 3$和$6^2 = 36 \equiv 10$。在其余八个$x$处它是非平方。所以$E(\mathbb{F}_{13})$是$O$、$(0, 0)$、$(1, 0)$、$(12, 0)$、$(5, \pm4)$和$(8, \pm6)$，共八个点。这里$i = 5$，因为$5^2 = 25 \equiv -1$。所以$(5, \pm4)$是$(i, \pm(1 - i))$，$(8, \pm6)$是$(-i, \pm(1 + i))$。由证明可知这四个点有$2P = (0, 0)$，其余的在$E[2]$中。
:::

::: solution exr:cmul-lattice-x3-plus-1
(a) 对于$y^2 = x^3 + ax + b$，$c_4 = -48a$且$c_6 = -864b$。取$a = 0$和$b = 1$，@thm:ctor-j-agree给出$g_2 = 0$和$g_3 = -864/216 = -4$。(b) 由@eq:ell-scaling，$g_2(\omega\Lambda) = \omega^{-4} \cdot 0 = 0$且$g_3(\omega\Lambda) = \omega^{-6}g_3(\Lambda) = g_3(\Lambda)$。由@thm:ctor-j-agree，恰有一个格具有这些不变量，所以$\omega\Lambda = \Lambda$。(c) 因为$\omega c \in \Lambda$，格$c(\mathbb{Z} + \mathbb{Z}\omega)$包含于$\Lambda$。设$\mu \in \Lambda$，并选取$\nu \in \mathbb{Z}[\omega]$使$|\mu/c - \nu| \le 1/\sqrt3$。则$\mu - \nu c \in \Lambda$且$|\mu - \nu c| \le |c|/\sqrt3 < |c|$。由$c$的选取，$\mu = \nu c$。
:::

::: solution exr:cmul-seven-isogeny
（a）$x_0^2 = (49 - 14\sqrt{-7} - 7)/4 = (21 - 7\sqrt{-7})/2$，并且$7x_0 = (-49 + 7\sqrt{-7})/2$，所以$x_0^2 + 7x_0 + 14 = -14 + 14 = 0$。于是$A = -21/2 + (3/2)\sqrt{-7}$和$B = (63 - 21\sqrt{-7})/2 - 35 = -7/2 - (21/2)\sqrt{-7}$。（b）$A' = 21 - 3\sqrt{-7}$。因为$A^2 = (189 - 63\sqrt{-7})/2$和$4B = -14 - 42\sqrt{-7}$，得到$B' = 217/2 + (21/2)\sqrt{-7} = (7/2)(31 + 3\sqrt{-7})$。（c）有$A'^2 = 378 - 126\sqrt{-7}$，所以
$$ A'^2 - 3B' = \tfrac{105}{2}(1 - 3\sqrt{-7}) , \qquad A'^2 - 4B' = 16B = -56(1 + 3\sqrt{-7}) . $$
接下来，$(1 - 3\sqrt{-7})^3 = -188 + 180\sqrt{-7}$，并且$(31 + 3\sqrt{-7})^2(1 + 3\sqrt{-7}) = (898 + 186\sqrt{-7})(1 + 3\sqrt{-7}) = 16(-188 + 180\sqrt{-7})$。所以证明中的公式$j = 256(A'^2 - 3B')^3/(B'^2(A'^2 - 4B'))$给出
$$ j = \frac{256 \cdot 105^3/8}{(49/4) \cdot 16 \cdot (-56)} = -\frac{37044000}{10976} = -3375 . $$
:::

::: solution exr:cmul-compute
（a）`J`返回$-262537412640768000.000\ldots$，前40位小数为0。它等于$-640320^3$。虚部约为$10^{-61}$，这是舍入误差，因为$b = a$使$q$成为实数。（b）该范围内共有50个判别式，全部50次调用在200位精度下都成功，输出与400位精度下相同。最大次数是$h(-95) = 8$。最大系数是$H_{-95}$的常数项，即$107789694576540010002976771996177148681640625 \approx 1.08 \cdot 10^{44}$，它有147位。（c）对于$D = -95$，`Hilbert`在128位精度下失败，在160位精度下成功。
:::

::: solution exr:cmul-reduced-unique-proof
（a）若$|x| \ge |y|$，则$f(x, y) \ge ax^2 - |b||x||y| + cy^2 \ge (a - |b|)x^2 + cy^2 \ge (a - |b| + c)y^2$，因为$a \ge |b|$。情形$|y| \ge |x|$与$c \ge |b|$相同。

（b）在互素$(x, y)$：若$y = 0$，则$x = \pm1$且$f = a$。若$x = 0$，则$f = c \ge a$。若$xy \ne 0$，则（a）给出$f \ge a - |b| + c \ge c \ge a$。所以$a$是最小值。

(c) 设$g$的列向量为$(p, r)$和$(q, s)$。则$a' = f(p, r)$和$c' = f(q, s)$，以及$g$对互素对进行排列。因此$f$和$f'$在这些位置上取相同的值，且$a' = a$由(b)可知。假设$a < c$。由(b)知，值$a$仅出现在$\pm(1, 0)$，所以$(p, r) = \pm(1, 0)$。于是$g = \pm\begin{pmatrix} 1 & q \\ 0 & 1 \end{pmatrix}$，且$f'$的中间系数为$b' = b + 2aq$。$b$和$b'$均属于$(-a, a]$，所以$|2aq| < 2a$，$q = 0$和$f' = f$。若$a' < c'$，同样的论证用$f = f' \circ g^{-1}$可得$f = f'$。否则$a = c$和$a' = c'$。于是$b^2 = D + 4a^2 = b'^2$，且由@def:cmul-reduced得$b, b' \ge 0$，因此再次得到$f' = f$。
:::

::: solution exr:cmul-orders-proof
设 $\alpha = x + y\sqrt{-d}$，并设 $\operatorname{Tr}\alpha = 2x \in \mathbb{Z}$ 和 $N(\alpha) = x^2 + dy^2 \in \mathbb{Z}$。令 $u = 2x$。则 $4dy^2 = 4N(\alpha) - u^2 \in \mathbb{Z}$。若 $y = r/s$ 为最简分数，则 $s^2 \mid 4d$，且 $s \mid 2$ 因为 $d$ 是无平方因子的。所以 $y = v/2$ 为 $v \in \mathbb{Z}$，且 $u^2 + dv^2 \equiv 0 \pmod 4$。平方数只能是 0 或 $1 \pmod 4$。

若$d \equiv 1 \pmod 4$，则$u^2 + v^2 \equiv 0$迫使$u$和$v$均为偶数。若$d \equiv 2 \pmod 4$，则$u$为偶数，进而得$2v^2 \equiv 0 \pmod 4$，所以$v$也为偶数。在两种情况下均有$-d \equiv 2, 3 \pmod 4$和$\alpha \in \mathbb{Z}[\sqrt{-d}]$。若$d \equiv 3 \pmod 4$，则$u^2 - v^2 \equiv 0$成立，因此$u \equiv v \pmod 2$和$\alpha = (u - v)/2 + v(1 + \sqrt{-d})/2$成立。反之，$\sqrt{-d}$的迹为0，范数为$d$，而$(1 + \sqrt{-d})/2$的迹为1，范数为$(1 + d)/4 \in \mathbb{Z}$当且仅当$d \equiv 3 \pmod 4$成立。每个生成元$\beta$满足$\beta^2 = \operatorname{Tr}(\beta)\beta - N(\beta)$，因此$\mathbb{Z} + \mathbb{Z}\beta$在乘法下封闭。其元素的和与积仍具有整数迹和范数。所以$\mathcal{O}_K = \mathbb{Z} + \mathbb{Z}\beta$是一个阶。由@eq:cmul-disc知其判别式为$(2\sqrt{-d})^2 = -4d$或$(\sqrt{-d})^2 = -d$。
:::

::: solution exr:cmul-gaussian-factor
(a) $(1 + [i])(0, 0) = (0, 0) + (0, 0) = O$。由于$\deg(1 + [i]) = 2$，由@thm:isog-kernel-degree，其核至多有 2 个点，所以它是$\{O, (0, 0)\}$。(b) $P \in \ker(2 + 2[i])$当且仅当$2P \in \ker(1 + [i])$，这定义了$H$。由于$\#H = 8 = \deg(2 + 2[i])$，由@thm:isog-kernel-degree，该映射是可分的。(c) $H \subseteq E(\mathbb{F}_p) = \ker(1 - \varphi)$，且$1 - \varphi \neq 0$。由@lem:isog-factor，$1 - \varphi = \lambda(2 + 2[i])$其中$\lambda \in \operatorname{End}(E) = \mathbb{Z}[[i]]$。写成$\lambda = u + v[i]$。则$\varphi = 1 - (2u - 2v) - (2u + 2v)[i]$，所以$A = 1 - 2u + 2v$是奇数，$B = -2u - 2v$是偶数，且$A + B = 1 - 4u \equiv 1 \pmod 4$。
:::

::: solution exr:cmul-real-boundary
(a) $\lambda \neq 0$上的级数$g_2 = 60\sum\lambda^{-4}$和$g_3 = 140\sum\lambda^{-6}$在$\bar{\Lambda} = \{\bar\lambda : \lambda \in \Lambda\}$上给出共轭值。所以由@eq:ell-j，$j(\bar\Lambda) = \overline{j(\Lambda)}$。由于$\bar\Lambda_\tau = \mathbb{Z} + \mathbb{Z}\bar\tau = \Lambda_{-\bar\tau}$，$j(-\bar\tau) = \overline{j(\tau)}$。(b) 只需$j(-\bar\tau) = j(\tau)$。在虚轴上$-\bar\tau = \tau$。在边$\operatorname{Re}\tau = \mp1/2$上，有$-\bar\tau = \tau \pm 1$。在弧$\bar\tau = 1/\tau$上，$-\bar\tau = -1/\tau = S\tau$。在每种情形下，$-\bar\tau$等价于$\tau$。(c) 若$j(\tau)$是实的，则$j(-\bar\tau) = j(\tau)$，所以由@thm:ell-uniformization，对某个$g$，$-\bar\tau = g\tau$。两点都在$F$中。若它们相等，则$\tau$在虚轴上。否则，由@prop:ell-fundamental-domain的第二个断言，$\tau$在$F$的边界上。
:::

::: solution exr:cmul-eisenstein-proof
(a) 这 12 个点是满足$2P \in \ker(1 - [\omega])$的$P$，即$\ker 2(1 - [\omega])$。其次数为$4 \cdot 3 = 12$，等于核中点的个数，所以由@thm:isog-kernel-degree可知它是可分的。(b) 核包含在$E(\mathbb{F}_p) = \ker(1 - \varphi)$中。由@lem:isog-factor，$1 - \varphi = 2(1 - [\omega])\lambda$其中$\lambda \in \operatorname{End}(E) = \mathbb{Z}[[\omega]]$。(c) 于是$1 - \varphi = (1 - a) - b[\omega]$被 2 整除，所以$a$是奇数而$b$是偶数。它也被$1 - \omega$整除。由于$\omega \equiv 1 \pmod{1 - \omega}$，整数$1 - a - b$被$1 - \omega$整除。取范数，$3 \mid (1 - a - b)^2$，所以$a + b \equiv 1 \pmod 3$。
:::

::: solution exr:cmul-gauss1801
(a) 高斯的$ax^2 + 2bxy + cy^2$就是我们的$[a, 2b, c]$，其判别式为$4b^2 - 4ac = 4(b^2 - ac) = -4n$。条件$\gcd(a, 2b, c) = 1$就是我们的本原性。(b) 若$B^2 - 4ac = -4n$，则$B^2 \equiv 0 \pmod 4$，所以$B$为偶数。两种情形下等价都由$\mathrm{SL}_2(\mathbb{Z})$给出，因此类数一致。(c) @eq:cmul-class-one-list中的值$D = -4n$为$-4, -8, -12, -16, -28$，所以$n = 1, 2, 3, 4, 7$，对应的形式为$x^2 + ny^2$。该列表涵盖了$|D| \le 400$。高斯还统计了诸如$2x^2 + 2xy + 2y^2$的形式，按他的记号满足$\gcd(a, b, c) = 1$，但$\gcd(a, 2b, c) = 2$，我们的计数将其排除在外。
:::

::: solution exr:cmul-heegner1952
(a) 设$m = x^2 + x + k$是合数，满足$0 \le x \le k - 2$，且$\ell$为其最小素因子。则$\ell^2 \le m \le k^2 - 2k + 2 < k^2$，所以$\ell \le k - 1$。形式$f = [\ell, 2x + 1, m/\ell]$的判别式为$(2x + 1)^2 - 4m = 1 - 4k = -p$。若某个素数整除三个系数，则其平方整除$p$，所以$f$是本原的，且$f(1, 0) = \ell$。形式$[1, 1, k]$满足$x^2 + xy + ky^2 = (x + y/2)^2 + (k - 1/4)y^2$。当$y = 0$时其值为平方数，否则至少为$k - 1/4$。因此它不取素数值$\ell$。等价形式取相同的值，所以$h(-p) \ge 2$。

(b) 若$h(-p) > 1$，则存在约化形式$[a, b, c]$满足$a \ge 2$，因为$a = 1$推出$[1, 1, k]$。这里$b$为奇数，故令$x = (|b| - 1)/2$。于是$4(x^2 + x + k) = b^2 + p = 4ac$，且$x^2 + x + k = ac$为合数，因为$c \ge a \ge 2$。又由$3a^2 \le p$得$x \le (a - 1)/2 \le k - 2$，因为此处$p \ge 11$。

(c) 由@thm:cmul-class-one和@eq:cmul-class-one-list可知，$h(-p) = 1$只对素数$p = 7, 11, 19, 43, 67, 163$成立，所以$k = 2, 3, 5, 11, 17, 41$。当$k = 41$时，从$x = 0$到$39$的值依次为$41, 43, 47, 53, \dots, 1601$，全是素数。在$x = 40$处，其值为$41^2$。
:::
