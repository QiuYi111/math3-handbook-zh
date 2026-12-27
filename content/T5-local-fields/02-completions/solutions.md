---
title: 答案与解法
---

## 自测

::: answer chk:lcmp-opening
1. 设 $y_4 = 1 + 4t + 6t^2 + 4t^3$。$y_4^2$中$t^4$的系数在$\mathbb{F}_7$中等于$2 \cdot 4 \cdot 4 + 6 \cdot 6 = 68 = 5$。所以$2s = -5 = 2$，$s = 1$。
2. $(1 + t)^4$的平方是$(1 + t)^8 = (1 + t)(1 + t)^7 = (1 + t)(1 + t^7)$，因为在特征7中，七次方是可加的。这等于$1 + t$，模$t^7$。由$(1 + t)^4$的系数$1, 4, 6, 4, 1$，可依次得到$0, 0$，一直到$t^6$。规则的每一步都恰有一个解。所以这些是$\sqrt{1 + t}$的前七个系数。
3. 第一步就已经如此。未知量$s$以$2s$的形式出现，而在$\mathbb{F}_2$中$2 = 0$。方程是$0 = c$，其中$c$是误差的系数。当$1 + t$时，方程为$0 = 1$，无解。一般地，$\mathbb{F}_2[[t]]$中的平方只含$t$的偶次幂。
:::

::: answer chk:lcmp-completion
1. $\lvert 50 \rvert = \frac{1}{25}$，且$\lvert x - 50 \rvert < \lvert 50 \rvert$。所以$\lvert x \rvert = \frac{1}{25}$。
2. 由@prop:lcmp-invariants与$c = 9$可知，该环同构于$\mathbb{Z}_3/9\mathbb{Z}_3$。它有九个元素，即$0, 1, \ldots, 8$的剩余类。
3. 是的。设$L$为完备化。$\mathbb{Q}$在$L$中的闭包是$\mathbb{Q}_7$，由@prop:lcmp-extension可知。多项式$x^2 - 2$在$\mathbb{Q}_7$中有两个根，所以根$\sqrt 2 \in L$是其中之一。故$\mathbb{Q}(\sqrt 2) \subseteq \mathbb{Q}_7$，又$\mathbb{Q}_7$是完备的，所以它在$L$中是闭的。它包含$L$的一个稠密子域，所以$L = \mathbb{Q}_7$。
:::

::: answer chk:lcmp-series
1. 和是$\frac{1}{1 - 5} = -\frac14$，各位数字是$1, 1, 1, 1$。
2. 是的。取$a_0 = 1$、$a_1 = 2$和其他所有项为0。总和是3。绝对值总和的公式要求最大项仅出现一次。
3. 用@cor:lcmp-product，取$a_n = b_n = x^n$。内层和含$n + 1$项$x^n$，所以右边是$\sum_{n \geq 0} (n + 1)x^n$。由@eq:lcmp-geometric，左边是$\frac{1}{(1 - x)^2}$。
:::

::: answer chk:lcmp-expansion
1. 对于$S = \{0, 1, 2, 3, 4\}$，首位数字是3，且$x_1 = \frac15(-2 - 3) = -1$。$-1$的数字是4，下一个元素又是$\frac15(-1 - 4) = -1$。所以各位数字是$3, 4, 4, 4, \ldots$。对于$S = \{-2, -1, 0, 1, 2\}$，各位数字是$-2, 0, 0, \ldots$。
2. 在$S = \{1, 2, 3, 4, 5\}$中，类0的代表元是5。元素5是$1 \cdot 5 + 0$，且$0 = 5 + 4 \cdot 5 + 4 \cdot 5^2 + \cdots$。所以5有展开式$1 \cdot 5 + 5 \cdot 5^2 + 4 \cdot 5^3 + 4 \cdot 5^4 + \cdots$，其中$m = 1$。它还有另一个展开式，其中$m = 0$，即$5 + 5 \cdot 5 + 4 \cdot 5^2 + 4 \cdot 5^3 + \cdots$。展开式不唯一对应元素，$m$不能由$x$确定。
3. $t^3 = t \cdot t^2 = t(P - 1) = -t + tP$。各位数字是$2t$、$t$，之后都是0。
:::

::: answer chk:lcmp-laurent
1. 在0处：$\frac{1}{t(t - 1)} = -\frac1t \cdot \frac{1}{1 - t} = -\sum_{i \geq -1} t^i$。在无穷远处令$u = \frac1t$。于是$\frac{1}{t^2(1 - u)} = \frac{u^2}{1 - u} = u^2 + u^3 + u^4 + \cdots$。
2. 不是。数列中有无穷多个1，它们之间的间隔是$1, 3, 5, 7, \ldots$。从某处起周期的数列，间隔有界。由@prop:lcmp-rational，该级数不在$\mathbb{F}_2(t)$中。
3. 在$\mathbb{F}_3$中，系数是$1, -1, 1, -1, \ldots$。所以该元素是$\frac{1}{1 + t}$。
:::

::: answer chk:lcmp-local-fields
1. 第一个是，因为它是 $\mathbb{F}_5((\frac1t))$。第二个是 $\mathbb{Q}((t))$。它的剩余域 $\mathbb{Q}$是无限的，所以它不是局部紧的。第三个不完整：它在 $\mathbb{F}_5((t))$中稠密且不等于它。所以它不是局部紧的。
2. 要选$a \neq 0$，使$\lvert a \rvert \leq r$。对于平凡绝对值和$r < 1$，不存在这样的$a$。
3. $\lvert 50 \rvert_K = \frac{1}{25}$。因为$t^3 - t = -t(1 - t^2)$，且$1 - t^2$是单位，所以$\lvert t^3 - t \rvert_K = \lvert t \rvert_K = \frac13$。
:::

::: answer chk:lcmp-units
1. $\frac{18}{25} = 3^2 \cdot \frac{2}{25} = (-3)^2 \cdot \frac{2}{25}$。两者的单位相同，因为指数是偶数。
2. 它是$q - 1$，即$k^\times$的元素个数。约化$U_K \to k^\times$是满射，其核为$U_K^{(1)}$。
3. 它是闭合的：每一个覆盖$\mathbb{Q}_5^\times$的开集$5^nU_K$，都恰好包含群中的一个元素。它不是开集，因为它不包含$U_K^{(n)}$。
:::

::: answer chk:lcmp-global
1. 设 $a = \sqrt[3]{2}$。则 $\lvert a \rvert^3 = \lvert 2 \rvert$，且 $\lvert 2 \rvert$生成了 $\mathbb{Q}$的值群。因此，$\lvert a \rvert$类在值群的商群中的阶为 3，且 $e$能被 3 整除。由 $ef \leq 3$得 $e = 3$和 $f = 1$。
2. 它不是$\mathbb{Q}$的有限扩张，因为$t$不关于$\mathbb{Q}$是代数的。它具有特征0，所以它不是$\mathbb{F}_q(t)$的扩张。在$t$处的完备化是$\mathbb{Q}((t))$，其剩余域是无限的。
3. $K$的绝对值也显而易见。两个值群都是$\{1\}$，所以$e = 1$。剩余域是$L$和$K$，所以$f = n$。
:::

::: answer chk:lcmp-computing
1. 由于$7 \equiv 1 \pmod 3$，我们从$w = 1$开始。对于$n = 2$，得到$1 \cdot (2 - 7) = -5 \equiv 4 \pmod 9$。对于$n = 4$，得到$4(2 - 28) = -104 \equiv 58 \pmod{81}$。验证：$7 \cdot 58 = 406 = 1 + 5 \cdot 81$。58的数字是$1, 1, 0, 2$。
2. 六，因为$2^5 < 50 \leq 2^6$。
3. 步骤2未找到$w$，因为$uw \equiv 0$对所有$w$成立。程序返回错误。
:::

## 练习题

::: solution exr:lcmp-digits
使用规则 @eq:lcmp-digit-step。对于 $x_0 = \frac17$，数字 $s$ 满足 $7s \equiv 1 \pmod 5$，因此满足 $s = 3$ 和 $x_1 = \frac15\bigl(\frac17 - 3\bigr) = -\frac47$。所有后续元素均为 $\frac a7$，带有整数 $a$，且该数字为 $s$ 与 $7s \equiv a \pmod 5$。分子和数字是
$$ \begin{array}{c|cccccc} a & 1 & -4 & -5 & -1 & -3 & -2 \\ \hline s & 3 & 3 & 0 & 2 & 1 & 4 \end{array} $$
下一个分子是$\frac15(a - 7s)$。$\frac17$的前六位数字是$3, 3, 0, 2, 1, 4$。对于$-1$，该数字是4，而$\frac15(-1 - 4) = -1$再次出现。所以所有数字都是4。
:::

::: solution exr:lcmp-series-coefficients
系数满足 $a_n = a_{n - 1} + a_{n - 3}$在 $\mathbb{F}_2$中，其中 $a_0 = 1$和 $a_n = 0$对应于 $n < 0$。因此 $a_1 = 1$、$a_2 = 1$、$a_3 = a_2 + a_0 = 0$、$a_4 = a_3 + a_1 = 1$、$a_5 = a_4 + a_2 = 0$。前六个是 $1, 1, 1, 0, 1, 0$。然后 $a_6 = a_5 + a_3 = 0$、$a_7 = a_6 + a_4 = 1$、$a_8 = a_7 + a_5 = 1$和 $a_9 = a_8 + a_6 = 1$。三个系数 $a_7, a_8, a_9$等于 $a_0, a_1, a_2$，且三个系数决定所有后续的系数。所以 7 是一个周期。最小周期整除 7，且不是 1。因此周期为 7。
:::

::: solution exr:lcmp-residue-field
多项式$P$在$\mathbb{F}_2$中没有根，因此不可约。由@prop:lcmp-invariants可知，剩余域是$\mathbb{F}_2[t]/(P)$，一个含四个元素的域。多项式$0, 1, t, t + 1$构成一组代表元。除以$P$得$t^3 = (t + 1)P + 1$，因为$(t + 1)(t^2 + t + 1) = t^3 + 1$。$t^3$的各位数字是$1, t + 1$，然后是0。由@def:lcmp-normalized结合$q = 4$可得$\lvert P \rvert_K = \frac14$。
:::

::: solution exr:lcmp-which-converge
仅由@prop:lcmp-series可知，仅项数重要。

（a）$\frac{3^n}{n^2}$的估值是$n - 2v_3(n)$，且为$v_3(n) \leq \log_3 n$。它趋于无穷，级数收敛。

（b）我们用整数 $u_n$来证明 $2^{3^n} = -1 + 3^{n + 1}u_n$。对 $n = 0$取 $u_0 = 1$。若对 $n$成立，则当使用 $h = 3^{n + 1}u_n$时，立方项为 $(-1 + h)^3 = -1 + 3h - 3h^2 + h^3$，且 $3h$、$3h^2$和 $h^3$均可被 $3^{n + 2}$整除。因此各项趋于 0，级数收敛。

（c）$\frac{1}{n(n + 1)}$的绝对值至少为1，因此该级数发散。在$\mathbb{R}$中，同一级数收敛，其和为1。
:::

::: solution exr:lcmp-exponential
由勒让德公式（@thm:cheb-legendre-formula）$v_p(n!) = \frac{n - s_p(n)}{p - 1}$，其中$s_p(n)$是$n$在进制$p$下的各位数字之和。因此对于$n \geq 1$
$$ v_p\Bigl( \frac{p^n}{n!} \Bigr) = n - \frac{n - s_p(n)}{p - 1} > n \cdot \frac{p - 2}{p - 1} . $$
对于奇数$p$，它趋于无穷，因此各项趋于0，级数收敛。对于$p = 2$，赋值为$s_2(n)$。它对所有$n = 2^j$都等于1。因此各项不趋于0，级数发散。
:::

::: solution exr:lcmp-product
设 $a_n \to 0$。存在 $N$，对 $n > N$有 $\lvert a_n \rvert < 1$。则 $\lvert 1 + a_n \rvert = 1$，因此对所有 $n \geq N$有 $\lvert P_n \rvert = \lvert P_N \rvert$。现在 $P_n - P_{n - 1} = P_{n - 1}a_n$的绝对值为 $\lvert P_N \rvert \lvert a_n \rvert$，对 $n > N$成立，且趋于 0。由 @prop:lcmp-series知级数 $P_0 + \sum_{n \geq 1} (P_n - P_{n - 1})$收敛，其部分和是 $P_n$。极限 $P$具有 $\lvert P \rvert = \lvert P_N \rvert \neq 0$。

反之，设 $P_n \to P \neq 0$。则 $1 + a_n = \frac{P_n}{P_{n - 1}} \to \frac PP = 1$，且 $a_n \to 0$。
:::

::: solution exr:lcmp-density
切去$y$中$2^{N - 1}$后面的数字部分，得到一个有理数$y'$，其具有$\lvert y - y' \rvert_2 \leq 2^{-N}$。选择$M$，使其满足$\frac{2^N}{3^M} < \varepsilon$。对于整数$j$，数$y' + \frac{2^Nj}{3^M}$在实轴上等间距分布，间距小于$\varepsilon$。因此其中某个数$r$满足$\lvert r - x \rvert < \varepsilon$。由于3是$\mathbb{Z}_2$中的单位元，我们有$\lvert r - y' \rvert_2 \leq 2^{-N}$，从而$\lvert r - y \rvert_2 \leq 2^{-N}$成立。

对于习题中的数字，取$y' = 0$和$M = 4$。由$j = 10$得到$r = \frac{80}{81}$。然后$\lvert r - 1 \rvert = \frac{1}{81} < \frac{1}{10}$，以及$\lvert r \rvert_2 = \frac{1}{16} \leq \frac18$。
:::

::: solution exr:lcmp-compact-subgroup
函数$\lvert x \rvert$在$H$上连续，因此在此紧集上有界。假设$x \in H$具有$\lvert x \rvert \neq 1$。则$\lvert x \rvert > 1$或$\lvert x^{-1} \rvert > 1$，且$x^{-1} \in H$。该元素的幂位于$H$中，其绝对值无界。这是一矛盾。所以$\lvert x \rvert = 1$对所有$x \in H$成立，且$H \subseteq U_K$。对于局部域$U_K$本身是紧集，由@prop:lcmp-units可知。
:::

::: solution exr:lcmp-index
设$S$是带有$0 \in S$的代表集。它有$q$个元素。和$s_0 + s_1\pi + \cdots + s_{n - 1}\pi^{n - 1}$与$s_i \in S$代表模$\pi^n$下的每一个类恰好一次。为此，令$x \in \mathcal{O}_K$。由@eq:lcmp-digit-step中的数字可得属于$x$类的一个这样的和，依据@eq:lcmp-digits。将@thm:lcmp-expansion的第3部分应用于$\hat K$，可知不同的和属于不同的类。因此共有$q^n$个类。

设$K$为局部域，$x = \pi^nu$含$n \geq 0$且有一个单位$u$。则$x\mathcal{O}_K = \pi^n\mathcal{O}_K$，其指数为$q^n = \lvert x \rvert_K^{-1}$。
:::

::: solution exr:lcmp-not-isomorphic
1. 设$\zeta \in \mathbb{Q}_p$为单位根。则$\lvert \zeta \rvert_p = 1$。模$p$的$\zeta$类的阶整除$p - 1$，所以$\eta = \zeta^{p - 1}$属于$U_K^{(1)}$对于$K = \mathbb{Q}_p$。我们证明$\eta = 1$。否则$\eta$的某次幂具有素数阶$r$。将其写成$1 + h$，其中$0 < \lvert h \rvert_p \leq \frac1p$。然后
$$ 0 = (1 + h)^r - 1 = rh + \binom r2h^2 + \cdots + h^r . $$
若$r \neq p$，首项的绝对值为$\lvert h \rvert_p$，其余各项至多为$\lvert h \rvert_p^2 < \lvert h \rvert_p$。若$r = p$，首项为$\frac1p\lvert h \rvert_p$。中间项在二项式系数中具有因子$p$，因此至多为$\frac1p\lvert h \rvert_p^2$。末项为$\lvert h \rvert_p^p \leq p^{-(p - 1)}\lvert h \rvert_p < \frac1p\lvert h \rvert_p$，因为$p \geq 3$。在两种情况下恰好有一项最大，所以总和不为0。这是一矛盾。

2. 设两个素数均为奇数，且假设这两个域同构。由@prop:padl-roots-of-unity可知，方程$x^{l - 1} = 1$在$\mathbb{Q}_l$中的解构成一个具有$l - 1$个元素的群。有限域的乘法群中的子群是循环群。因此$\mathbb{Q}_l$，以及$\mathbb{Q}_p$，都包含一个阶为$l - 1$的单位根。由第1部分可知，$l - 1$整除$p - 1$。同样地，$p - 1$整除$l - 1$，所以$p = l$，矛盾。

现在设$p = 2$，且设$l$为奇数。一个同构会给出$\mathbb{Q}_2^\times$模平方到$\mathbb{Q}_l^\times$模平方的同构。由@prop:padl-squares可知，这些群分别有8个和4个元素。
:::

::: solution exr:lcmp-infinite-algebraic
$L$的绝对值是非平凡且非阿基米德的，所以$L$是局部域（由@thm:lcmp-locally-compact可知）。设$\Pi$是$L$的一个单位元，$\pi$是$K$中的一个元素。则$\lvert \pi \rvert = \lvert \Pi \rvert^e$带有整数$e \geq 1$。域$\ell$是$L$的剩余域，它是有限的，因此其相对于$k$的次数为有限的$f$。设$x_1, \ldots, x_f \in \mathcal{O}_L$表示$\ell$关于$k$的一组基，设$S$是$K$的一个代表集，且满足$0 \in S$。那么和式$\sum_i s_ix_i$（其中$s_i \in S$）构成一组代表集$S'$，用于$L$，且$0 \in S'$。

对于 $n \geq 0$ 写出 $n = me + j$ 与 $0 \leq j < e$，然后写入 $\Pi_n = \pi^m\Pi^j$。接着写 $\lvert \Pi_n \rvert = \lvert \Pi \rvert^n$。让 $z \in \mathcal{O}_L$。如同 @thm:lcmp-expansion 的证明一样，我们发现对所有 $N$ 都有 $c_n \in S'$ 与 $z - \sum_{n < N} c_n\Pi_n \in \Pi^N\mathcal{O}_L$：这个差的商类由 $\Pi_N$ 给出，得到下一个 $c_N$。因此 $z = \sum c_n\Pi_n$。写出 $c_n = \sum_i s_{ni}x_i$。由 @lem:lcmp-double-series 我们可以改变顺序，和
$$ z = \sum_{i = 1}^f \sum_{j = 0}^{e - 1} \Bigl( \sum_{m \geq 0} s_{me + j, \, i} \, \pi^m \Bigr) x_i\Pi^j . $$
内级数在$K$处收敛，因为$K$是完备的。因此，$ef$个元素$x_i\Pi^j$生成向量空间$L$，关于$K$：对$z \in L$某个$\pi^mz$属于$\mathcal{O}_L$。故$L$是$K$的有限扩张。无限代数扩张不是有限扩张，所以它不是局部紧的。
:::

::: solution exr:lcmp-transcendental
假设 $g(x) = 0$ 与 $g(Y) = \sum_{j = 0}^d c_jY^j$，其中 $d \geq 1$ 且 $c_d \neq 0$。我们可取 $c_j \in k[t]$，经由通分乘法处理。设 $C$ 为 $c_j$ 的最高次数。设 $x_n = \sum_{i = 1}^n t^{i!}$，这是一个次数为 $n!$ 的多项式。则 $g(x_n)$ 是关于 $t$ 的次数不超过 $d \cdot n! + C$ 的多项式，或为零。

另一方面，$x - x_n$在$t^{(n + 1)!}$中可被$k[[t]]$整除。差$g(x) - g(x_n) = -g(x_n)$可被$x - x_n$整除，所以$t^{(n + 1)!}$整除$g(x_n)$。当$n$充分大时，有$(n + 1)! = (n + 1) \cdot n! > d \cdot n! + C$。于是$g(x_n) = 0$。因此$g$在域$x_n$中有无穷多个不同的零点$k(t)$，且$g = 0$。这与假设矛盾。

设$k$是有限集或可数集。则$k(t)$是可数的，$k(t)$上的多项式集合也可数。每个非零多项式只有有限个零点。因此，$k((t))$中只有可数多个元素在$k(t)$上是代数的。但$k((t))$中每个由 0 和 1 组成的数字序列对应一个元素，而这些序列的集合不可数。
:::

::: solution exr:lcmp-no-subsequence
1. 在不同的剩余类中选取$x_1, x_2, \ldots \in \mathcal{O}_K$。则当$i \neq j$时$\lvert x_i - x_j \rvert = 1$，所以任何子列都不是柯西列。对$x \in x_n + \mathfrak{m}_K$定义$g(x) = n$，对其余的$x \in \mathcal{O}_K$定义$g(x) = 0$。模$\mathfrak{m}_K$的剩余类是开集，且$g$在每个剩余类上为常数。所以$g$连续，但无界。

2. 取值集合$\lvert x \rvert$（其中$x \in \mathfrak{m}_K$）没有最大元素。否则，@thm:lcmp-locally-compact的证明表明赋值是离散的。设$s \leq 1$为该集合的上确界。选取$x_n \in \mathfrak{m}_K$满足$0 < \lvert x_1 \rvert < \lvert x_2 \rvert < \cdots$和$\lvert x_n \rvert \to s$。对$i < j$，有$\lvert x_i - x_j \rvert = \lvert x_j \rvert \geq \lvert x_1 \rvert > 0$。所以任何子列都不是柯西列。对$x \in \mathfrak{m}_K$令$g(x) = \lvert x \rvert$，对$\lvert x \rvert = 1$令$g(x) = 0$。由于$\mathfrak{m}_K$是既开又闭的，所以$g$连续。其上确界为$s$，而$s$不是$g$的取值。
:::

::: solution exr:lcmp-finite-index
1. 设$H$是指数为有限数$m$的子群。群$K/H$有$m$个元素，所以对所有$x \in K$有$mx \in H$，即$mK \subseteq H$。特征为 0，所以在域$K$中$m \neq 0$且$mK = K$。因此$H = K$。

2. 对$n \geq 1$，设$H_n$为满足$a_n = 0$的级数$\sum a_it^i$的集合。它是到$\mathbb{F}_q$上的同态$\sum a_it^i \mapsto a_n$的核，所以指数为$q$。它包含开子群$t^{n + 1}\mathbb{F}_q[[t]]$。因此它是某个开子群的陪集的并，是开集。群的序列$H_n$两两不同，因为$t^n \in H_m$对$m \neq n$和$t^n \notin H_n$都成立。
:::

::: solution exr:lcmp-closed-subgroups
设$H$是$\mathbb{Z}_p$的闭子群，设$h \in H$和$a \in \mathbb{Z}_p$。取整数$a_n \to a$。由于$H$是群，$a_nh \in H$。又有$a_nh \to ah$，且$H$是闭的，所以$ah \in H$。因此$H$是理想。若$H \neq 0$，取$h \in H$使它在$H$中具有最小赋值$n$。则$h = p^nu$，其中$u$为单位，且$H = p^n\mathbb{Z}_p$。所以闭子群只有 0 和形如$p^n\mathbb{Z}_p$的群，其中$n \geq 0$。它们都是闭的。

在$\mathbb{F}_p[[t]]$中，常数构成的集合$\mathbb{F}_p$是有限子群，所以它是闭的。它不是理想，因为$t \cdot 1$不是常数。整数在$\mathbb{Z}_p$中稠密。在$\mathbb{F}_p[[t]]$中，1 的倍数只有$p$个常数，证明到此为止。
:::

::: solution exr:lcmp-rational-exponents
1. 设$x, y \in K$不等于 0，最小指数为$a = v(x)$和$b = v(y)$。$xy$中$t^s$的系数，是两个支集中满足$r + r' = s$的配对$(r, r')$所对应乘积之和。于是$r \leq s - b$且$r' \leq s - a$，所以这样的配对只有有限多对。同样，满足$r + r' < B$的配对也只有有限多对，所以$xy \in K$。交换环的运算律和多项式的情形一样。最低次项之积不为 0，所以$v(xy) = v(x) + v(y)$，且$v(x + y) \geq \min(v(x), v(y))$。

*完备性。* 设$(x_n)$是柯西序列。对每个界$B$，只要$n \geq N(B)$，所有$x_n$中满足$r < B$的项$t^r$的系数都相同。设$a_r$为$t^r$的最终系数。$B$以下的各项中，和$x = \sum a_rt^r$与$x_{N(B)}$一致，所以$x \in K$，且$x_n \to x$。

*域。* 设$x \neq 0$。则$x = at^r(1 - h)$，其中$a \in k^\times$，且$\lvert h \rvert < 1$。级数$\sum h^n$收敛，因为$K$完备，其和为$(1 - h)^{-1}$。所以$x$有逆元。

值群是$c^{-r}$与$r \in \mathbb{Q}$构成的集合，且是稠密的。具有$v(x) \geq 0$的元素构成$\mathcal{O}_K$，而$x \mapsto a_0$是$\mathcal{O}_K$到$k$的同态，其核为$\mathfrak{m}_K$。

2. 取$x = \sum_{n \geq 1} t^{n + 1/n}$。指数趋于无穷。$n + \frac1n$的分母是$n$，且$k((t^{1/m}))$中所有指数的分母都整除$m$。

3. 设$A$和$B$为支撑集。假设在$A \times B$中存在无穷多个不同的对$(a_i, b_i)$，其和为$s$。则$a_i$互不相同。$a_i$的集合有一个最小元素，其余部分也有一个最小元素，依此类推。因此，我们可以选出无穷多个这样的对，并将其编号为$a_1 < a_2 < \cdots$。于是$b_i = s - a_i$是严格递减的，且该集合没有最小元素。这导致矛盾。所以乘积中的每一个系数都是有限和。

乘积的支撑集包含于$A + B$。若此集合不是良序的，则存在严格递减序列$a_i + b_i$。序列$(a_i)$有一个子列满足$a_{i_1} \leq a_{i_2} \leq \cdots$：先取值最小的下标，再取其后各下标中值最小的一个，依此类推。在这个子列上，$b_i$严格递减，这就矛盾了。

4. 指数$-\frac{1}{p^n}$递增趋于 0，因此支撑集是良序的。它有小于 0 的无穷多个元素，所以$y \notin K$。对$N \geq 1$，令$y = y_N + z_N$，其中$y_N$是满足$n \leq N$的各项之和。则在特征$p$下有$y^p = y_N^p + z_N^p$，且$y_N^p = \sum_{n = 1}^N t^{-1/p^{n - 1}}$。$z_N$中的指数至少为$-\frac{1}{p^{N + 1}}$，所以$z_N^p$中的指数至少为$-\frac{1}{p^N}$。因此，对每个指数$s < 0$，取充分大的$N$可知，$y^p$中$t^s$的系数等于$\frac1t + y$中的对应系数。当$s \geq 0$时，两个系数都是 0，因为$y$和$y^p$中所有指数都是负的。故$y^p = \frac1t + y$。
:::

::: solution exr:lcmp-thousand-digits
在@sec:lcmp-computing中，程序`Inverse`需要 10 轮。在`examples/T5/completion`中的测试`TestThousandDigits`检查这些值和乘积。

| | 0 到 9 的数字 | 995 到 999 的数字 | 等于 0 的数字 |
| --- | --- | --- | --- |
| $\frac1x$在$\mathbb{Z}_7$中 | 1, 6, 0, 6, 6, 0, 5, 2, 4, 0 | 6, 5, 6, 5, 5 | 135 |
| $\frac1y$在$\mathbb{F}_7[[t]]$中 | 1, 6, 1, 6, 0, 1, 5, 3, 4, 1 | 0, 3, 4, 0, 4 | 142 |

第一个差值出现在第 2 位。两个逆元都以$1 - \pi + \pi^2$模$\pi^3$开始。对$\pi = t$，它为$1 + 6t + t^2$。对$\pi = 7$，它为$1 + 6 \cdot 7$，因为$-7 + 49 = 6 \cdot 7$。如果每个数字出现的概率相等，零的个数预计约为$\frac{1000}{7} \approx 143$。两个计数都接近这个数。
:::

::: solution exr:lcmp-lean
Mathlib 中有关于任意顺序求和的命题，`NonarchimedeanAddGroup.summable_of_tendsto_cofinite_zero`。它要求项沿滤子 `cofinite`趋于 0：对每一个 0 的邻域，仅有有限多个项位于其外部。在 $\mathbb{N}$上，该滤子是 `atTop`。实例表明，$K$的加法群是非阿基米德且完备的。可求和族具有一个和，其关于 `Finset.range n`的部分和趋于该和。

```lean
import Mathlib

open Filter Topology

example {K : Type*} [NormedField K] [IsUltrametricDist K] [CompleteSpace K]
    (a : ℕ → K) (h : Tendsto a atTop (𝓝 0)) :
    ∃ s, Tendsto (fun n => ∑ i ∈ Finset.range n, a i) atTop (𝓝 s) := by
  have hs : Summable a := by
    apply NonarchimedeanAddGroup.summable_of_tendsto_cofinite_zero
    rwa [Nat.cofinite_eq_atTop]
  exact ⟨∑' i, a i, hs.hasSum.tendsto_sum_nat⟩
```
:::
