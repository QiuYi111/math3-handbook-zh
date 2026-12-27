---
title: 极限的法则
---

对每一个 $\varepsilon$ 找 $N$ 是可行的，但速度很慢。本节一次性证明几条规则。此后，和、积与商的极限由其各部分极限推导，大多数极限根本无需 $\varepsilon$。

## 和、积与商

::: theorem thm:sql-rules (极限的法则)
设 $a_n \to A$ 和 $b_n \to B$，$c$ 为一个数。则
1. $a_n + b_n \to A + B$ 和 $a_n - b_n \to A - B$；
2. $c\,a_n \to cA$;
3. $a_n b_n \to AB$;
4. 若 $B \ne 0$，则从某个下标起有 $b_n \ne 0$，且 $\frac{a_n}{b_n} \to \frac{A}{B}$。
:::

::: proof
1. 设$\varepsilon > 0$。存在一个$N_1$，对$n \ge N_1$有$|a_n - A| < \frac{\varepsilon}{2}$，以及一个$N_2$，对$n \ge N_2$有$|b_n - B| < \frac{\varepsilon}{2}$。设$N$为两者中的较大者。对于$n \ge N$，@thm:ieq-triangle给出
$$ |(a_n + b_n) - (A + B)| \le |a_n - A| + |b_n - B| < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon. $$
差的证明相同，利用 $-b_n \to -B$，它由第 2 部分取 $c = -1$ 得到。

2. 这是第 3 部分，取常数数列 $a_n = c$。

3. 写成
$$ a_n b_n - AB = a_n(b_n - B) + B(a_n - A). $$
由@prop:sql-bounded可知，存在 $K > 0$，使得对每一个 $n$ 有 $|a_n| \le K$。设 $\varepsilon > 0$。从某个下标起有 $|b_n - B| < \frac{\varepsilon}{2K}$ 和 $|a_n - A| < \frac{\varepsilon}{2(|B| + 1)}$。则
$$ |a_n b_n - AB| \le K \cdot \frac{\varepsilon}{2K} + |B| \cdot \frac{\varepsilon}{2(|B| + 1)} < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon. $$

4. 从某个下标起，$|b_n - B| < \frac{|B|}{2}$，从而 $|b_n| \ge |B| - |B - b_n| > \frac{|B|}{2} > 0$。对于这些 $n$，
$$ \left|\frac{1}{b_n} - \frac{1}{B}\right| = \frac{|B - b_n|}{|b_n|\,|B|} < \frac{2}{B^2}\,|b_n - B|. $$
给定 $\varepsilon > 0$，从某个下标起 $|b_n - B| < \frac{B^2 \varepsilon}{2}$，于是左边小于 $\varepsilon$。所以 $\frac{1}{b_n} \to \frac1B$。第 3 部分取 $a_n$ 和 $\frac{1}{b_n}$ 得到 $\frac{a_n}{b_n} \to \frac{A}{B}$。
:::

由$\frac1n \to 0$及第3部分，得$\frac{1}{n^2} = \frac1n \cdot \frac1n \to 0$，并由归纳法可知$\frac{1}{n^k} \to 0$对每一个整数$k \ge 1$成立。

::: example ex:sql-divide (除以最高次幂)
求 $a_n = \frac{3n^2 + 1}{n^2 - 5n}$ 的极限，其中 $n \ge 6$。

这些规则不适用于分子和分母，因为它们没有极限。将分子和分母都除以 $n^2$，即分母中 $n$ 的最高次幂：
$$ a_n = \frac{3 + \frac{1}{n^2}}{1 - \frac{5}{n}}. $$
现在分子趋于 $3 + 0 = 3$，分母趋于 $1 - 0 = 1 \ne 0$。由第 4 部分，$a_n \to 3$。
:::

同样的步骤适用于任意两个多项式的商，其中变量为 $n$。若分子的次数较低，商趋于 0。若次数相等，商趋于首项系数之比。若分子的次数较高，商没有极限，@sec:sql-growth说明它如何增长。

::: pitfall pit:sql-rules-exist (规则要求极限存在)
这些规则的前提是$a_n \to A$和$b_n \to B$。没有这些前提，规则什么也说明不了。数列$(-1)^n$和$-(-1)^n$都没有极限，但它们的和 $0$ 对每个 $n$ 成立。数列$n$没有极限，但 $n \cdot \frac1n = 1$ 对每个 $n$ 成立，而 $n \cdot \frac{1}{n^2} \to 0$ 和 $n^2 \cdot \frac1n$ 没有极限。增长数列与衰减数列的乘积可以有任何表现，所以“无穷乘零”不是规则。
:::

## 夹逼法

::: theorem thm:sql-squeeze (夹逼定理)
假设从某个下标开始有 $a_n \le c_n \le b_n$，且 $a_n \to L$ 和 $b_n \to L$。则 $c_n \to L$。
:::

::: proof
设 $\varepsilon > 0$。从某个下标开始，$|a_n - L| < \varepsilon$，$|b_n - L| < \varepsilon$ 和 $a_n \le c_n \le b_n$。则 $L - \varepsilon < a_n \le c_n \le b_n < L + \varepsilon$，所以 $|c_n - L| < \varepsilon$。
:::

::: example ex:sql-sin-n (数列 sin n / n)
对每一个 $n$，$-1 \le \sin n \le 1$，因此$-\frac1n \le \frac{\sin n}{n} \le \frac1n$。两边都趋于 0，所以由夹逼定理（@fig:sql-squeeze）得 $\frac{\sin n}{n} \to 0$。分子 $\sin n$ 没有极限，所以商法则在这里用不上。
:::

::: figure fig:sql-squeeze {fig=s24-sql-squeeze width=0.9}
各项 $\frac{\sin n}{n}$ 中的 $n$ 以弧度计，它们位于 $-\frac1n$ 与 $\frac1n$ 之间。两边都趋于 0，所以夹在它们之间的项也被夹到 0。
:::

夹逼定理还证明：当一个数列的绝对值趋于 0 时，该数列也趋于 0：$-|a_n| \le a_n \le |a_n|$。由此，S20 的@thm:gsq-size说明：只要 $|r| < 1$，就有 $r^n \to 0$。

::: proposition prop:sql-root (固定数的根)
对每一个数 $b > 0$，$b^{1/n} \to 1$。
:::

::: proof
设 $b > 1$。则 $b^{1/n} > 1$，所以 $b^{1/n} = 1 + d_n$，其中 $d_n > 0$。由伯努利不等式，@prop:dbl-bernoulli。
$$ b = (1 + d_n)^n \ge 1 + n d_n, \qquad \text{so} \qquad 0 < d_n \le \frac{b - 1}{n}. $$
由夹逼定理得 $d_n \to 0$，所以 $b^{1/n} \to 1$。当 $b = 1$ 时无需证明。当 $0 < b < 1$ 时，由 @thm:sql-rules 的第 4 部分，$b^{1/n} = \frac{1}{(1/b)^{1/n}}$ 趋于 $\frac11 = 1$。
:::

## 函数中的极限

要完成计算器游戏，我们还需要一条不同类型的规则：如果输入趋向于$L$，那么$\cos$的值趋向于$\cos L$。

::: proposition prop:sql-inside (余弦、正弦与平方根中的极限)
设 $a_n \to L$。则 $\cos a_n \to \cos L$ 和 $\sin a_n \to \sin L$。若所有 $a_n \ge 0$，则 $\sqrt{a_n} \to \sqrt{L}$。
:::

::: proof
首先，对每个 $u$ 都有 $|\sin u| \le |u|$。当 $0 < |u| < \frac{\pi}{2}$ 时，这就是 @thm:nfo-sinc；当 $|u| \ge \frac{\pi}{2} > 1$ 时，因为 $|\sin u| \le 1$ 而成立。加法公式给出 $\cos(p + q) - \cos(p - q) = -2\sin p \sin q$。取 $p = \frac{a + b}{2}$ 和 $q = \frac{a - b}{2}$，这变成
$$ |\cos a - \cos b| = 2\left|\sin\frac{a + b}{2}\right|\left|\sin\frac{a - b}{2}\right| \le 2 \cdot 1 \cdot \frac{|a - b|}{2} = |a - b|. $$
所以 $|\cos a_n - \cos L| \le |a_n - L|$，由夹逼定理得 $\cos a_n \to \cos L$。正弦同理，用 $\sin(p + q) - \sin(p - q) = 2\cos p \sin q$。

对于平方根，$L \ge 0$，因为由数列 $a_n \ge 0$ 的极限不能为负（@exr:sql-sign）。若 $L > 0$，则
$$ \left|\sqrt{a_n} - \sqrt{L}\right| = \frac{|a_n - L|}{\sqrt{a_n} + \sqrt{L}} \le \frac{|a_n - L|}{\sqrt{L}}, $$
它趋于 0。若 $L = 0$，只要 $a_n < \varepsilon^2$，就有 $\sqrt{a_n} < \varepsilon$。
:::

这个命题说明了递推规则中各项的去向。设 $x_{n+1} = g(x_n)$，其中 $g$ 是该命题中的函数，或由这些函数按规则构造而成，并设 $x_n \to L$。则数列 $x_{n+1}$ 也趋于 $L$，因为它是同个数列往后一步。但它也趋于 $g(L)$。由 @prop:sql-unique，$g(L) = L$。

::: example ex:sql-fixed (嵌套根式的极限)
假设 $x_0 = 0$，且 $x_{n+1} = \sqrt{2 + x_n}$ 有极限 $L$。则 $L = \sqrt{2 + L}$，所以 $L^2 = L + 2$ 和 $(L - 2)(L + 1) = 0$。由于 $L \ge 0$，得 $L = 2$。同样，若海伦法则有极限 $L > 0$，则 $L = \frac12\left(L + \frac2L\right)$，所以 $L^2 = 2$ 和 $L = \sqrt2$。
:::

::: pitfall pit:sql-fixed (先证明极限存在)
方程 $g(L) = L$ 只有在极限存在时才能求出它。对于 $x_0 = 1$ 和 $x_{n+1} = 2x_n$，方程 $L = 2L$ 给出 $L = 0$，但各项 $1, 2, 4, 8, \dots$ 没有极限。@sec:sql-growth给出了证明极限存在的方法。
:::

::: check chk:sql-rules
1. 求 $\lim_{n \to \infty} \frac{5n^3 - n}{2n^3 + 7}$ 和 $\lim_{n \to \infty} \frac{4n + 1}{n^2 + 1}$。
2. 证明 $\frac{\cos(n^2)}{\sqrt n} \to 0$。
3. 证明 $\sqrt{n + 1} - \sqrt{n} \to 0$。分子分母同乘 $\sqrt{n + 1} + \sqrt{n}$。
4. 假设$x_{n+1} = \frac{x_n}{2} + 3$有极限。它必须是哪个数？
:::
