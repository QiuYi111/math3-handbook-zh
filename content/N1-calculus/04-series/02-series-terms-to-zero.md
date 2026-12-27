---
title: 趋于零的项
---

若一个级数收敛，它的部分和会稳定下来，所以每个新项对部分和造成的改变会越来越小。取上一节的级数$\sum 1/2^n$：它的和是 1，项$a_{10} = 1/1024$把$s_9$变成$s_{10}$，改变量小于$0.001$。对级数的第一种判别法就只问这个问题：项的本身如何。

::: proposition prop:ser-terms-to-zero (一个收敛级数的项趋于零。)
若$\sum_{n=1}^\infty a_n$收敛，则$a_n \to 0$。等价地，若$a_n$不趋于 0，级数发散。
:::

::: proof
设和为$L$。则$s_n \to L$，且$s_{n-1} \to L$也成立，因为$(s_{n-1})$是同一个数列平移一位得到的。由@thm:limit-algebra得$a_n = s_n - s_{n-1} \to L - L = 0$。
:::

::: lean prop:ser-terms-to-zero
:::

第二种形式是实用的。级数$\sum \frac{n}{n + 1}$发散，因为它的项趋于1。级数$\sum (-1)^n$发散，因为它的项没有趋于任何值。公比为$|r| \ge 1$的几何级数发散，因为$|r^n| \ge 1$；这完成了@prop:ser-geometric的证明。

逆命题不成立，本章的主要例子说明了这一点。趋于 0 的项并不能使级数收敛。

## 调和级数

**调和级数**是
$$ \sum_{n=1}^{\infty} \frac{1}{n} = 1 + \frac12 + \frac13 + \frac14 + \cdots . $$
它的项趋于 0。它的部分和增长很慢：$s_4 = 2.083$，$s_{11} = 3.020$，要到$n = 12367$时才超过 10。计算机把一百万项相加，得到$s_{10^6} \approx 14.39$。这样的数并不能说明部分和会不会停在某个界限以下。@fig:ser-harmonic-blocks中的分组方法可以追溯到十四世纪的奥雷斯姆，它说明部分和不会停下来。

::: figure fig:ser-harmonic-blocks {fig=n1-harmonic-blocks width=1}
把项$1/k$画成$[k - 1, k]$上的矩形条，分成块$k = 3, 4$，然后是$k = 5, \dots, 8$，再然后是$k = 9, \dots, 16$。每块有$2^{j}$项，每项至少为$1/2^{j+1}$，所以每块的阴影面积至少为$\tfrac12$。
:::

::: proposition prop:harmonic-diverges (调和级数发散)
调和级数的部分和对每个$k \ge 0$都满足$s_{2^k} \ge 1 + k/2$。所以$s_n \to \infty$，且$\sum_{n=1}^\infty \frac1n = \infty$。
:::

::: proof
从第二项起，把项分成每块以 2 的幂结尾的块：
$$ s_{2^k} = 1 + \frac12 + \Bigl(\frac13 + \frac14\Bigr) + \Bigl(\frac15 + \dots + \frac18\Bigr) + \dots + \Bigl(\frac{1}{2^{k-1} + 1} + \dots + \frac{1}{2^k}\Bigr) . $$
结束于$2^j$的块有$2^{j-1}$项，其中最小的一项是$1/2^j$。因此该块至少为$2^{j-1} \cdot 2^{-j} = \tfrac12$。在第一个项之后有$k$个这样的块（第$\tfrac12$项对应的是$j = 1$的块），所以$s_{2^k} \ge 1 + k/2$。

部分和递增，因为所有项均为正数。对于任意上界$M$，选取$k$使得$1 + k/2 > M$；则对所有$n \ge 2^k$有$s_n \ge s_{2^k} > M$。因此$s_n \to \infty$。
:::

证明给出一个下界，它以$n$的倍增次数的速度增长。同样的分组方法反过来给出上界：从$2^{j-1}$开始的块有$2^{j-1}$项，每项至多为$1/2^{j-1}$，所以每个这样的块至多为 1。合起来，$s_n$的增长速度和$\log_2 n$差不多，相差的倍率在$\tfrac12$到 1 之间。

@fig:ser-harmonic-integral提供了更精确的比较。它使用了自然对数，本书第16章中有定义；此处仅作为示例。

::: figure fig:ser-harmonic-integral {fig=n1-harmonic-integral width=1}
高度为$1/k$、底为$[k, k + 1]$的矩形$k = 1, \dots, 8$个，都位于曲线$y = 1/x$上方。因此$s_8 \approx 2.718$大于曲线从 1 到 9 下方的面积，即$\ln 9 \approx 2.197$（第 16 章）。
:::

::: example ex:ser-harmonic-log (调和级数与对数)
从 1 到 $n + 1$，$y = 1/x$下方的面积是 $\ln(n + 1)$，这一点已在第16章证明。@fig:ser-harmonic-integral中的矩形覆盖了这个面积，所以 $s_n \ge \ln(n + 1)$。在 $[k - 1, k]$ 上、高为 $1/k$ 的矩形（其中 $k \ge 2$）位于曲线下方，所以 $s_n - 1 \le \ln n$。综合起来，
$$ \ln(n + 1) \le s_n \le 1 + \ln n . $$
要达到100，部分和需要$\ln n \ge 99$，因此需超过$e^{99} \approx 10^{43}$项。更细致的分析显示约为$1.5 \times 10^{43}$项。一台每秒加$10^{9}$项的计算机需要约$5 \times 10^{26}$年。
:::

## 级数的柯西审敛准则

要证明一个级数收敛，我们通常事先不知道其和。柯西准则（@thm:cauchy-criterion）指出，一个序列收敛当且仅当它的项彼此越来越接近。对于部分和，$s_m - s_n$是一组连续的项。

::: proposition prop:ser-cauchy (级数的柯西审敛准则)
级数 $\sum a_n$ 收敛当且仅当对于每一个 $\varepsilon > 0$，都存在一个 $N$ 使得
$$ |a_{n+1} + a_{n+2} + \dots + a_m| < \varepsilon \quad\text{for all } m > n \ge N . $$
:::

::: proof
条纹中的和是 $s_m - s_n$。因此该条件说明 $(s_n)$是一个柯西序列（@def:cauchy-sequence），而由 @thm:cauchy-criterion可知，这等价于 $(s_n)$收敛。
:::

该准则说，收敛级数在远处的小段任意长，和却很小。调和级数不满足它：从$n + 1$到$2n$的一段有$n$项，每项至少$1/(2n)$，所以对任意$n$，这段之和至少为$\tfrac12$。这就一行证明了@prop:harmonic-diverges。取$m = n + 1$，该准则给出：对$n \ge N$，有$|a_{n+1}| < \varepsilon$，这又回到了@prop:ser-terms-to-zero。

::: pitfall pit:ser-terms-zero-converse
“通项趋于 0，所以级数收敛”是处理级数时最常见的错误。调和级数的通项趋于 0，部分和却趋于$\infty$。@prop:ser-terms-to-zero只能用来证明发散。当$a_n \to 0$时，它什么也说明不了，必须用别的判别法来判断。
:::

::: check chk:ser-terms-to-zero
1. 用@prop:ser-terms-to-zero能判断下面哪些级数发散：$\sum \frac{n^2}{2n^2 + 1}$、$\sum \frac{1}{\sqrt n}$、$\sum (-1)^n \frac{n}{n + 3}$？
2. 利用@prop:harmonic-diverges的证明中的分组，找出一个$n$，使$s_n \ge 6$。
3. 证明对于每一个$n$，块$\frac{1}{n+1} + \dots + \frac{1}{2n}$至多为1。
:::
