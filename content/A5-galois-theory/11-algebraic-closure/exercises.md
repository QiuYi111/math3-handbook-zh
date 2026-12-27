---
title: 练习
---

::: exercise exr:aclo-real-algebraic {level=1}
设$A = \overline{\mathbb{Q}} \cap \mathbb{R}$为实代数数域。证明$A$不是代数闭域，且$A(i) = \overline{\mathbb{Q}}$。（对于$\alpha \in \overline{\mathbb{Q}}$，考察其实部$(\alpha + \bar\alpha)/2$和虚部$(\alpha - \bar\alpha)/2i$。）
:::

::: exercise exr:aclo-qpi {level=1}
$\mathbb{Q}(\pi)/\mathbb{Q}$是代数数吗？求$\operatorname{trdeg}_{\mathbb{Q}} \mathbb{Q}(\pi)$和次数$[\mathbb{Q}(\pi) : \mathbb{Q}(\pi^2)]$。$\mathbb{Q}(\pi)$与$\mathbb{Q}(\pi^2)$是否同构？
:::

::: exercise exr:aclo-basis-examples {level=1}
找出每个域相对于$\mathbb{Q}$的超越基及其超越度，其中$x$、$y$、$z$是独立变量：

1. $\mathbb{Q}(x, y, z, \sqrt{xy}, (x + y)/z)$;
2. $\mathbb{Q}(x, \sqrt x, \sqrt[3]{x})$;
3. $\mathbb{Q}(x + y, x - y, xy)$.
:::

::: exercise exr:aclo-sin-one {level=1}
使用@prop:aclo-hermite-lindemann证明$\sin 1$、$\cos 1$和$\ln 3$是超越数。（如果$\sin 1$是代数数，那么$e^i$会是什么？）
:::

::: exercise exr:aclo-fp-count {level=1}
利用@prop:aclo-fpbar计算$\overline{\mathbb{F}}_2$中在$\mathbb{F}_2$上次数恰为4的元素个数，以及次数恰为12的元素个数。$\mathbb{F}_2$上有多少个12次首一不可约多项式？
:::

::: exercise exr:aclo-two-factorial {level=2}
证明$\sum_{k=1}^{\infty} 2^{-k!}$是一个刘维尔数。更一般地，证明对于每一个整数$b \geq 2$，$\sum_{k=1}^\infty b^{-k!}$都是一个刘维尔数。
:::

::: exercise exr:aclo-symmetric-independent {level=2}
证明$x + y$与$xy$在$\mathbb{Q}$上关于$\mathbb{Q}(x, y)$是代数无关的。（域$\mathbb{Q}(x, y)$在$\mathbb{Q}(x + y, xy)$上是代数的，因为$x$和$y$是$T^2 - (x + y)T + xy$的根。比较超越次数。）对$e_1, e_2, e_3$（三个变量的情形）做同样证明。
:::

::: exercise exr:aclo-cone {level=2}
多项式$x^2 + y^2 - z^2$在$\mathbb{Q}[x, y, z]$中不可约。设$F$为$\mathbb{Q}[x, y, z]/(x^2 + y^2 - z^2)$的分式域。证明$\operatorname{trdeg}_{\mathbb{Q}} F = 2$。再证明$F = \mathbb{Q}(z, t)$，其中$t = y/(z + x)$，因此$F$是纯粹超越的。（对$x/z$和$y/z$应用@prop:aclo-circle。）
:::

::: exercise exr:aclo-t-squared {level=2}
证明$[\mathbb{Q}(t) : \mathbb{Q}(t^2)] = 2$和$[\mathbb{Q}(t) : \mathbb{Q}(t^3/(t + 1))] = 3$，并分别给出$t$的最小多项式。对于哪些形如$(at + b)/(ct + d)$的$u$，有$\mathbb{Q}(u) = \mathbb{Q}(t)$？
:::

::: exercise exr:aclo-countable-closure {level=2}
证明：可数域的代数扩张是可数的。由此推出$\overline{\mathbb{F}}_p$、$\overline{\mathbb{Q}}$和$\mathbb{Q}(t)$的代数闭包都是可数的，且它们都不与$\mathbb{C}$同构。
:::

::: exercise exr:aclo-compute {level=2 compute=true}
使用软件包`examples/A5/transcend`。

1. 打印`Digits(30)`，以及$n = 1, \dots, 4$时的`LiouvillePartial(n)`。
2. 对$n = 1, \dots, 4$和$d = 2, 3, 4$制作`LogScaledError(n, d)`的表格。哪些数对满足$q_n^d\,|L - p_n/q_n|$小于$10^{-20}$？
3. 将`SqrtTwoMin(1000)`与@ex:aclo-sqrt2中的界$1/(2\sqrt 2 + 1)$比较。
4. 利用`TrDeg`求$\mathbb{Q}(x + y + z, xy + yz + zx, xyz, x^2 + y^2 + z^2)$的超越度，以及由单个元素$x^2 + y^2 + z^2$生成的域的超越度。
:::

::: exercise exr:aclo-lean {level=2 lean=true}
在 Mathlib 中，`liouvilleNumber m`等于$\sum_{i \geq 0} m^{-i!}$，其中把位置 1 计算了两次，因为$0! = 1! = 1$。所以`liouvilleNumber 10`等于$L + 1/10 = 0.210001\dots$。在 Lean 中证明它关于$\mathbb{Z}$是超越元。引理`liouville_liouvilleNumber`表明它对$m \geq 2$是刘维尔数，且`Liouville.transcendental`等于@cor:aclo-liouville-transcendental。

```lean
example : Transcendental ℤ (liouvilleNumber 10) := by
  sorry
```
:::

::: lean exr:aclo-lean
:::

::: exercise exr:aclo-countable-construction {level=3}
设$K$为可数域。将$K$上次数至少为1的首一多项式排成$f_1, f_2, \dots$。设$E_0 = K$，令$E_n$为$f_n$在$E_{n-1}$上的分裂域。证明$E_n$的并集是$K$的代数闭包。这就对可数域证明了@thm:aclo-existence，且不使用 Zorn 引理。（并集上的任一多项式，其系数都在某个$E_n$中。证明它的每个根在$K$上都是代数的，且该根在$K$上的最小多项式是某个$f_N$。）
:::

::: exercise exr:aclo-cbrt2 {level=3}
设$\alpha = \sqrt[3]{2}$。利用$p^3 - 2q^3 = (p - \alpha q)(p^2 + \alpha pq + \alpha^2q^2)$证明
$$ \Big|\alpha - \frac pq\Big| \geq \frac{1}{(3\alpha^2 + 3\alpha + 1)\,q^3} \approx \frac{0.105}{q^3} $$
对所有整数$p$和$q \geq 1$成立。与@thm:aclo-liouville的证明所给出的常数比较。
:::

::: exercise exr:aclo-tower-additive {level=3}
设$K \subseteq L \subseteq M$为域。设$B$是$L/K$的一个超越基，$C$是$M/L$的一个超越基。证明$B \cup C$是$M/K$的一个超越基，并且
$$ \operatorname{trdeg}_K M = \operatorname{trdeg}_K L + \operatorname{trdeg}_L M . $$
:::

::: exercise exr:aclo-c-subfield {level=3}
证明$\mathbb{C}$同构于它的一个真子域。（从$\mathbb{C}/\mathbb{Q}$的一个超越基$B$中去掉元素$b$，再取在$\mathbb{Q}(B \setminus \{b\})$上代数的元素。）
:::

::: exercise exr:aclo-galois-qbar {level=3}
设$p_1, p_2, \dots$为素数，设$F = \mathbb{Q}(\sqrt{p_1}, \sqrt{p_2}, \dots) \subseteq \overline{\mathbb{Q}}$。假设对每个$n$都有$\sqrt{p_{n+1}} \notin \mathbb{Q}(\sqrt{p_1}, \dots, \sqrt{p_n})$。证明：对任意符号序列$\varepsilon_1, \varepsilon_2, \dots$，存在$F$的自同构，使得$\sqrt{p_k} \mapsto \varepsilon_k\sqrt{p_k}$。然后利用@thm:aclo-uniqueness证明$\overline{\mathbb{Q}}$有不可数多个自同构。
:::

::: exercise exr:aclo-luroth-subfield {level=3}
设$M = \mathbb{Q}(t^2 + t^{-2}, t^3 + t^{-3}) \subseteq \mathbb{Q}(t)$。求满足$M = \mathbb{Q}(u)$的$u$，并计算$[\mathbb{Q}(t) : M]$。（将两个生成元用$w = t + 1/t$表示。）然后证明：每个满足$\mathbb{Q} \subsetneq M \subseteq \mathbb{Q}(t)$的域$M$都与$\mathbb{Q}(t)$同构。
:::

::: exercise exr:aclo-liouville-1844 {level=4 source=liouville1844}
Liu 利用快速收敛的级数构造了超越数。证明：对任意满足$a_k \in \{1, 2\}$的序列$(a_k)$，数$\sum_k a_k 10^{-k!}$都是刘维尔数。由此推出刘维尔数不可数，且刘维尔数集在$\mathbb{R}$中稠密。
:::

::: exercise exr:aclo-cantor-1874 {level=4 source=cantor1874}
兰兰给出了一个整数系数的不可约多项式 $a_nx^n + \dots + a_0$，$\gcd(a_0, \dots, a_n) = 1$ 和 $a_n > 0$ 是其高度 $N = n - 1 + |a_0| + \dots + |a_n|$。这与多项式 @alg:aclo-enumerate 的高度不同，后者是最大的 $|a_i|$。证明仅有有限个多项式具有给定的高度，因此实代数数可以按高度列出。列出高度为 1、2 和 3 的实代数数，并统计高度为 4 的个数。
:::
