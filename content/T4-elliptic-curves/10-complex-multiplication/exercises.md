---
title: 练习
---

::: exercise exr:cmul-forms-twenty {level=1}
按@def:cmul-reduced列出判别式为$-20$的约化形式，并求$h(-20)$。把根$\tau_f$画在基本域$F$中。
:::

::: exercise exr:cmul-sqrt-minus-three {level=1}
设$\mathcal{O} = \mathbb{Z}[\sqrt{-3}]$。(a) 求它的判别式和在$\mathbb{Z}[\omega]$中的导子。(b) 求它的单位，并与$\mathbb{Z}[\omega]$的六个单位比较。(c) 求满足$\tau_f = \sqrt{-3}$的约化形式$f$，并证明$h(-12) = 1$。
:::

::: exercise exr:cmul-j-i {level=1}
在$\tau = i$中我们有$q = e^{-2\pi} \approx 0.0018674427$。@eq:cmul-q-expansion的下一个系数是$c_4 = 20245856256$和$c_5 = 333202640600$。逐项相加七个项$1/q, 744, c_1q, \dots, c_5q^5$，并将部分和与$j(i) = 1728$比较。
:::

::: exercise exr:cmul-primary {level=1}
对$p = 5$和$p = 17$，列出所有满足$(A, B)$的数对$p = A^2 + B^2$。选出其中$B$为偶数且满足$A + B \equiv 1 \pmod 4$的数对。用勒让德符号，把@thm:cmul-gaussian-count给出的$a_p = 2A$与$y^2 = x^3 - x$在$\mathbb{F}_p$上的点数做对照。
:::

::: exercise exr:cmul-lean-i-four {level=1 lean=true}
$y^2 = x^3 - x$的自同构$[i]$在环面上的作用为$z \mapsto iz$。在 Lean 中利用`Complex.I_sq`和`norm_num`证明`Complex.I ^ 4 = 1`和`Complex.I ^ 2 ≠ 1`。由此推出$[i]$在$E$的自同构群中阶为 4。
:::

::: exercise exr:cmul-h-twenty-three {level=2}
（a）证明判别式$-23$的约化型是$[1, 1, 6]$、$[2, 1, 3]$和$[2, -1, 3]$，因此$h(-23) = 3$。（b）证明$[2, 1, 3]$和$[2, -1, 3]$的根中，有$j$个是复共轭，而$[1, 1, 6]$的根中，有$j$个是实数。（c）$H_{-23}$的两个根大约是$-3493225.69997$和$737.84998 \pm 1764.0189i$。验证它们的和接近$x^2$的系数$-3491750$并改变符号。
:::

::: exercise exr:cmul-omega {level=2}
设$E$为$\mathbb{C}$上的$y^2 = x^3 + 1$，其中$\operatorname{End}(E) = \mathbb{Z}[[\omega]]$。(a) 证明$[\omega]$的对偶是$[\omega]^2 = -1 - [\omega]$。(b) 用 (a) 给出@eq:cmul-omega-degree的第二个证明。(c) 求出度为 3 的六个自同态，并证明它们的核都是$\{O, (0, 1), (0, -1)\}$。
:::

::: exercise exr:cmul-a-thirteen {level=2}
利用$13 = 3^2 + 2^2$预测$E : y^2 = x^3 - x$的$a_{13}$和$\#E(\mathbb{F}_{13})$。用勒让德符号统计这些点，并把它们列出来。验证满足$P$的每个点都具有$2P \in \{O, (0, 0)\}$。
:::

::: exercise exr:cmul-lattice-x3-plus-1 {level=2}
设$\Lambda$是@thm:ctor-j-agree中$y^2 = x^3 + 1$的格。（a）证明$g_2(\Lambda) = 0$和$g_3(\Lambda) = -4$。（b）证明$\omega\Lambda$具有相同的$g_2$和$g_3$，并推出$\omega\Lambda = \Lambda$。（c）设$c \in \Lambda$是绝对值最小的非零元。利用每个复数都距$\mathbb{Z}[\omega]$中某个点的距离在$1/\sqrt{3}$以内，证明$\Lambda = c(\mathbb{Z} + \mathbb{Z}\omega)$。
:::

::: exercise exr:cmul-seven-isogeny {level=2}
设$x_0 = (-7 + \sqrt{-7})/2$、$A = 3x_0$和$B = 3x_0^2 - 35$，如@prop:cmul-j-values的证明中那样。（a）证明$x_0^2 + 7x_0 + 14 = 0$，并以$u + v\sqrt{-7}$的形式求出$A$和$B$。（b）求出@prop:isog-two-isogeny的像曲线的$A' = -2A$和$B' = A^2 - 4B$。（c）证明像曲线具有$j = -3375$。
:::

::: exercise exr:cmul-compute {level=2 compute=true}
(a) 用 200 位精度对形式$[1, 1, 41]$运行`J`，并将结果与$-640320^3$比较。虚部有多大？(b) 对所有判别式$-100 \le D \le -3$以 200 位精度运行`Hilbert`。哪个$D$的次数最大？哪个的系数最大？(c) 求形式$32k$位的精度中，使`Hilbert`对该$D$成功的最小精度。
:::

::: exercise exr:cmul-reduced-unique-proof {level=3}
证明@thm:cmul-reduced-unique中的唯一性，不使用@prop:ell-fundamental-domain的第二个断言。（a）对约化型$f = [a, b, c]$，证明$f(x, y) \ge (a - |b| + c)\min(x^2, y^2)$。（b）由此推出，$a$是$f$在一对互素整数处的最小值。（c）设约化型$f' = f \circ g$满足$g \in \mathrm{SL}_2(\mathbb{Z})$。证明$f' = f$：先证$a < c$的情形，再证$a = c$的情形。
:::

::: exercise exr:cmul-orders-proof {level=3}
证明@thm:cmul-orders的第1部分。将$\alpha = x + y\sqrt{-d}$写成$x, y \in \mathbb{Q}$的形式，并证明整数迹和整数范数迫使$2x$和$2y$都是整数。然后按$-d \bmod 4$对情形分类。
:::

::: exercise exr:cmul-gaussian-factor {level=3}
给出另外一种证明：$\varphi \equiv 1$在@thm:cmul-gaussian-count中模$2 + 2[i]$同余。（a）证明$\ker(1 + [i]) = \{O, (0, 0)\}$。（b）证明$\ker(2 + 2[i])$是该证明中8个点组成的子群$H$，且$2 + 2[i]$是可分的。（c）将@lem:isog-factor应用于$1 - \varphi$，并推出关于$A$和$B$的同余式。
:::

::: exercise exr:cmul-real-boundary {level=3}
（a）证明对$k = 2, 3$，有$g_k(\bar{\Lambda}) = \overline{g_k(\Lambda)}$，并推出$j(-\bar\tau) = \overline{j(\tau)}$。（b）证明$j$在虚轴上以及$F$的整个边界上是实的。在弧上，使用$-\bar\tau = -1/\tau$。（c）反过来，设$\tau \in F$且$j(\tau)$为实数。利用@thm:ell-uniformization和@prop:ell-fundamental-domain的第二个断言，证明$\tau$位于$F$的边界上或在虚轴上。
:::

::: exercise exr:cmul-eisenstein-proof {level=3}
给出@prop:cmul-eisenstein-count中同余式的另一种证明。（a）证明在证明中找到的12个点构成$\ker 2(1 - [\omega])$，且$2(1 - [\omega])$是可分离的。（b）将@lem:isog-factor应用于$1 - \varphi$，推导出$\varphi \equiv 1$模$2(1 - [\omega])$。（c）将其转化为$a$为奇数，$b$为偶数，以及$a + b \equiv 1 \pmod 3$。
:::

::: exercise exr:cmul-gauss1801 {level=4 source=gauss1801}
兰兰将形式写作$ax^2 + 2bxy + cy^2$，其行列式为$b^2 - ac$，并在[@gauss1801]的第五节中研究了它们。（a）证明兰兰行列式为$-n$且满足$\gcd(a, 2b, c) = 1$的形式，正是我们判别式为$-4n$且中间项为偶数的原始形式。（b）证明判别式为$-4n$的每一个形式的中间项均为偶数，因此兰兰对行列式$-n$的类数为$h(-4n)$。（c）兰兰猜想每个类数仅对应有限多个行列式。求出$n \le 100$与$h(-4n) = 1$来自@eq:cmul-class-one-list的结果。
:::

::: exercise exr:cmul-heegner1952 {level=4 source=heegner1952}
设$p \equiv 3 \pmod 4$是满足$p \ge 7$的素数，并设$k = (p + 1)/4$。(a) 假设$h(-p) = 1$。证明：对$0 \le x \le k - 2$中的$x^2 + x + k$都是素数。如果$\ell$是某个合数值的素因子，考虑二次型$[\ell, 2x + 1, (x^2 + x + k)/\ell]$。(b) 反之，证明：若$h(-p) > 1$，则存在满足$0 \le x \le k - 2$的某个值，它是合数。(c) 黑格纳在 1952 年证明了@thm:cmul-class-one，斯塔克在 1967 年给出了一个独立证明 [@stark1967]。用这一定理求出所有这样的$p$，并验证：对$0 \le x \le 39$中的$x^2 + x + 41$都是素数。
:::

## 谈谈它

1. 为何具有乘数$\alpha \notin \mathbb{Z}$的格点具有解一个二次方程的$\tau$？请用@fig:cmul-opening加以说明。
2. $j(\tau_f)$的值由解析级数求得，却都是代数整数。第10.5节中哪些步骤使用了分析方法，哪些步骤使用了代数方法？
3. 教它：用@fig:cmul-gaussian解释为什么$a_p$的$y^2 = x^3 - x$是每一个$p \equiv 1 \pmod 4$的两倍奇数。
4. 项目：用`Hilbert`计算$H_D$，对所有$D$满足$h(D) = 2$和$|D| \le 100$。对少数几个素数$p$进行模因子分解，并将模$p$的根与阿特金和莫兰的曲线联系起来。
