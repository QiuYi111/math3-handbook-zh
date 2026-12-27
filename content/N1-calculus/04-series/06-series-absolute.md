---
title: 绝对收敛与条件收敛
---

级数中各项的符号不必交替。考虑按$+ + - - + + - - \cdots$的模式排列的项$1/n^2$：
$$ 1 + \frac14 - \frac19 - \frac1{16} + \frac1{25} + \frac1{36} - \cdots . $$
交错级数判别法不适用，比较判别法又要求各项非负。但各项的绝对值组成级数$\sum 1/n^2$，它收敛。从远处看，级数中任意一段的绝对值，至多等于$\sum 1/n^2$中对应一段的绝对值，因为符号只会相互抵消。所以$\sum 1/n^2$的柯西准则在这里同样适用，级数收敛。

::: definition def:absolute-convergence (绝对收敛)
如果$\sum |a_n|$收敛，则称级数$\sum a_n$**绝对收敛**。
:::

::: proposition prop:absolute-implies-convergent (绝对收敛推出收敛)
若$\sum a_n$绝对收敛，则它收敛，且$\bigl|\sum_{n=1}^\infty a_n\bigr| \le \sum_{n=1}^\infty |a_n|$。
:::

::: proof
设$\varepsilon > 0$。由对级数$\sum |a_n|$的@prop:ser-cauchy，存在$N$，使对所有$m > n \ge N$都有$|a_{n+1}| + \dots + |a_m| < \varepsilon$。由第1章的三角不等式$|x + y| \le |x| + |y|$，
$$ |a_{n+1} + \dots + a_m| \le |a_{n+1}| + \dots + |a_m| < \varepsilon $$
其中$m$和$n$相同。所以$\sum a_n$满足柯西准则，因而收敛。三角不等式还给出对每个$n$成立的$|s_n| \le \sum_{k=1}^n |a_k| \le \sum_{k=1}^\infty |a_k|$，再用@prop:limit-preserves-le取极限即得。
:::

::: lean prop:absolute-implies-convergent
:::

有了这个命题，前两节中的每个判别法都变成适用于各项可正可负的级数的判别法：把它用于$|a_n|$。这种形式的比值判别法用的是$|a_{n+1}|/|a_n|$。

::: example ex:ser-absolute (绝对收敛级数)
1. 每个公比满足$|r| < 1$的几何级数都绝对收敛，因为$\sum |r|^n$是公比为$|r| < 1$的几何级数。
2. $\sum \frac{(-1)^n}{n^2}$以及上面符号模式为$+ + - - \cdots$的级数都绝对收敛。
3. $\sum \frac{(-3)^n}{n!}$由比值判别法绝对收敛，因为$\frac{3^{n+1}/(n+1)!}{3^n/n!} = \frac{3}{n + 1} \to 0$。
4. $\sum \frac{\sin n}{n^2}$绝对收敛，因为$|\sin n| \le 1$（第16章定义了$\sin$）。
:::

::: definition def:conditional-convergence (条件收敛)
收敛但不绝对收敛的级数称为**条件收敛**。
:::

交错调和级数$1 - \frac12 + \frac13 - \cdots$是标准的例子：它由@thm:alternating-series-test收敛，而它的绝对值级数是调和级数，后者发散。$\sum (-1)^{n+1}/\sqrt n$也一样。反方向的反例是$\sum (-1)^n$：它的各项绝对值不趋于0，所以既不绝对收敛，也不条件收敛；它发散。

## 改变项的顺序

有限和与各项的顺序无关。级数则不然。把交错调和级数写成先一个正项、后两个负项：
$$ 1 - \frac12 - \frac14 + \frac13 - \frac16 - \frac18 + \frac15 - \frac1{10} - \frac1{12} + \cdots . $$
$1 - \frac12 + \frac13 - \cdots$的每一项都恰好出现一次。把每个正项和它后面的那个负项配成一组：
$$ \Bigl(1 - \frac12\Bigr) - \frac14 + \Bigl(\frac13 - \frac16\Bigr) - \frac18 + \Bigl(\frac15 - \frac1{10}\Bigr) - \frac1{12} + \cdots = \frac12 - \frac14 + \frac16 - \frac18 + \frac1{10} - \frac1{12} + \cdots . $$
这是交错调和级数的一半。确切地说，新级数前$3k$项的部分和等于$\tfrac12 s_{2k}$，其中$s_{2k}$是原级数的部分和，因为第$k$组的三项是$\frac{1}{2k - 1} - \frac{1}{2(2k - 1)} - \frac{1}{4k} = \frac12\bigl(\frac{1}{2k - 1} - \frac{1}{2k}\bigr)$。前$3k + 1$项和前$3k + 2$项的部分和与之相差的项趋于0。所以新级数收敛于$\tfrac12 \ln 2 \approx 0.347$，即原级数和的一半。

::: definition def:rearrangement (重排)
设$\sigma : \{1, 2, 3, \dots\} \to \{1, 2, 3, \dots\}$为一个双射。级数$\sum_{n=1}^\infty a_{\sigma(n)}$是级数$\sum_{n=1}^\infty a_n$的一个**重排**。
:::

双射说明每个项$a_k$在新级数中恰好出现一次，位置是$n = \sigma^{-1}(k)$。对于上面的级数，$\sigma$给出指标序列$1, 2, 4, 3, 6, 8, 5, 10, 12, \dots$。

对于绝对收敛的级数，各项的顺序无关紧要。

::: proposition prop:ser-rearrange-absolute (重排绝对收敛级数)
如果$\sum a_n$绝对收敛，和为$L$，那么每个重排$\sum a_{\sigma(n)}$都绝对收敛，且和仍为$L$。
:::

::: proof
设$\varepsilon > 0$，设$s_n$和$t_m$分别为级数及其重排的前n项和。由@prop:ser-tail对$\sum |a_n|$，存在一个$N$满足$\sum_{k > N} |a_k| < \varepsilon$。那么由@prop:absolute-implies-convergent也有$|L - s_N| = \bigl|\sum_{k > N} a_k\bigr| < \varepsilon$。下标$1, \dots, N$都出现在$\sigma(1), \sigma(2), \dots$中；设$M$是一个位置，到此处所有这些下标都已出现。对于$m \ge M$，和$t_m$包含$a_1, \dots, a_N$以及另一些项$a_k$，这些项的指标$k > N$互不相同。所以
$$ |t_m - s_N| \le \sum_{k > N} |a_k| < \varepsilon , \qquad |t_m - L| \le |t_m - s_N| + |s_N - L| < 2\varepsilon . $$
所以 $t_m \to L$。对项 $|a_{\sigma(n)}|$ 的相同论证表明 $\sum |a_{\sigma(n)}|$ 收敛。
:::

## 黎曼定理

对于条件收敛级数，相反的情况成立，且是最强形式。@fig:ser-rearrangement展示了一个对$1 - \frac12 + \frac13 - \cdots$的重排，其和为2。该规则是贪婪的：按顺序取正项，直到和超过2，然后取负项，直到和降至2或以下，再重复此过程。

::: figure fig:ser-rearrangement {fig=n1-rearrangement width=1}
将$1 - \tfrac12 + \tfrac13 - \cdots$重新排列，得到一个和为2、包含240项的级数。它先取正项$1, \tfrac13, \tfrac15, \dots$，直到和超过2（在第八项之后，达到$\tfrac1{15}$），然后取负项$-\tfrac12, -\tfrac14, \dots$，直到和回落，如此循环往复。灰色曲线是该级数按其原始顺序排列的情形，其极限趋向于$\ln 2$（第16章）。
:::

::: theorem thm:riemann-rearrangement (黎曼重排定理)
设$\sum a_n$是条件收敛的，且$c$为一个实数。则$\sum a_n$存在一种重排，使其收敛于$c$。
:::

这个证明比本章其他证明都长。初读时，主要看图和贪心规则。

::: proof
设$P_1, P_2, \dots$是满足$a_n > 0$的项，按原来的顺序排列；设$-Q_1, -Q_2, \dots$是满足$a_n \le 0$的项，也按原来的顺序排列，因此$Q_j \ge 0$。级数的每一项恰好属于这两个列表之一。

两个列表都是无限的，且$\sum P_i = \sum Q_j = \infty$。为看出这一点，看$\sum a_n$的部分和$s_n$，以及$\sum |a_n|$的$S_n$。设$p_n$和$q_n$分别是$a_1, \dots, a_n$中正项之和与其余项绝对值之和。那么$s_n = p_n - q_n$且$S_n = p_n + q_n$，所以$p_n = (S_n + s_n)/2$且$q_n = (S_n - s_n)/2$。这里$S_n \to \infty$，因为该级数不绝对收敛，而$s_n$收敛。所以$p_n \to \infty$且$q_n \to \infty$。

逐项构造重排。设 $t_0 = 0$。若目前的前n项和 $t_{m-1}$ 至多为 $c$，则下一项是尚未使用的第一个 $P_i$；若 $t_{m-1} > c$，则下一项是尚未使用的第一个 $-Q_j$。每一项至多使用一次。

每个列表都被用了无限多次。若从某处起只取$P$，那么和会至多保持为$c$，同时又不断增加，每次增加量之和$\infty$为$P_i, P_{i+1}, \dots$，这不可能。同理，$Q$也不会停止。由于每个列表都按自己的顺序被无限多次取用，级数的每一项都会出现，所以这是一个重排。此外，和会无限多次地在$c$的两侧来回移动。

称$m$为一个交叉点，若$t_{m-1} \le c < t_m$或$t_{m-1} > c \ge t_m$。在交叉点处，$|t_m - c|$至多是最后加上的那一项的大小$u_m$。在两个交叉点之间，和朝$c$移动但不越过它，所以$|t_m - c|$不会增加。因此$|t_m - c| \le u_k$，其中$k \le m$是$m$之前的最后一个交叉点。

最后$u_k \to 0$。由@prop:ser-terms-to-zero，各项$a_n$趋于0，所以对每个$\varepsilon > 0$，只有有限多项满足$|a_n| \ge \varepsilon$，而且这些项都出现在重排中某个位置$K$之前。当$m$足够大，使得$m$之前的最后一个交叉点$k$越过了$K$时，我们得到$|t_m - c| \le u_k < \varepsilon$。所以$t_m \to c$。
:::

把同一个规则中的目标$c$换成目标$1, 2, 3, \dots$，就得到趋向于$\infty$的重排（@exr:ser-rearrange-infinity）。所以条件收敛级数没有一个与顺序无关的和。它的和取决于级数的顺序。绝对收敛级数的表现像有限和一样。

::: remark rem:ser-why-order
两种收敛的区别在于收敛来自何处。在绝对收敛级数中，各项足够小，它们的大小加起来是有限数。在条件收敛级数中，正项本身加起来为$\infty$，负项也是如此；和之所以有限，只是因为顺序使它们相互抵消。换一种顺序，抵消的方式就不同了。
:::

::: pitfall pit:ser-regroup
合并项与移项是不同的运算。在收敛级数中插入括号不会改变其和，因为新的部分和是原来的一些部分和（@exr:ser-brackets）。将项移到其他位置可能会改变和，除非级数绝对收敛。去掉括号可能使一个收敛级数变为发散级数：$(1 - 1) + (1 - 1) + \cdots = 0$，但$1 - 1 + 1 - \cdots$发散。
:::

::: check chk:ser-absolute
1. 下列哪些级数绝对收敛，哪些条件收敛，哪些发散：$\sum \frac{(-1)^n}{n^{3/2}}$，$\sum \frac{(-1)^n}{2n + 1}$，$\sum \frac{(-1)^n n}{n + 1}$？
2. 在重排 $1 - \frac12 - \frac14 + \frac13 - \cdots$ 中，第10项是哪一个？
3. 把$\sum \frac{(-1)^n}{n^2}$重新排列，和可以是5吗？
:::
