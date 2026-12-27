---
title: 泰希米勒代表
---

在@eq:lcdv-powers-of-two中，幂$2^{5^n}$收敛。原因是每一步都有微小的提升。

::: lemma lem:lcdv-congruence ($p$次幂改进同余式)
设$k$的特征为$p > 0$，且设$x, y \in \mathcal{O}_K$满足$x \equiv y \pmod{\pi^n}$，其中$n \geq 1$为某值。则$x^{p^s} \equiv y^{p^s} \pmod{\pi^{n + s}}$对所有$s \geq 0$成立。
:::

::: proof
只需处理$s = 1$。写$x = y + \pi^nz$。在$x^p$的二项式公式中，对$1 \leq i \leq p - 1$满足$(\pi^nz)^i$的那些项，其系数能被$p$整除，所以它们能被$\pi^{n + 1}$整除。最后一项能被$\pi^{pn}$整除，且$pn \geq n + 1$。
:::

::: lean lem:lcdv-congruence
:::

如果元素$b \in k$的两个提升不同，那么它们的$p^n$-次幂彼此接近。这消除了提升的选择。代价是类也要取$p^n$次幂，所以我们必须从$k$中的一个$p^n$次根开始。特征为$p$的域$k$是完备的，当且仅当每个$a \in k$在$k$中都有一个$p$次根。这个根是唯一的，我们记$a^{1/p^n}$为$p^n$次根。每个有限域都是完备的。

::: theorem thm:lcdv-teichmuller (乘法代表元)
设$k$是特征为$p > 0$的完美域。

1. 存在唯一的映射$k \to \mathcal{O}_K$，记为$a \mapsto [a]$，使得$[a]$属于$a$的类，且对所有$a, b \in k$有$[ab] = [a][b]$。
2. 如果$x_n \in \mathcal{O}_K$是$a^{1/p^n}$类中的任意元素，则
$$ x_n^{p^n} \equiv [a] \pmod{\pi^{n + 1}} , \qquad [a] = \lim_{n \to \infty} x_n^{p^n} . $$ {#eq:lcdv-teichmuller}
3. 一个元素$x \in \mathcal{O}_K$具有形式$[a]$当且仅当对每个$n$，$x$是$\mathcal{O}_K$中的$p^n$次幂。
4. 如果$K$具有特征$p$，那么也具有$[a + b] = [a] + [b]$。
:::

::: proof
我们首先构造$[a]$，然后读出它的性质。对每一个$n$，在$a^{1/p^n}$类中选择$x_n$。元素$x_{n + 1}^p$和$x_n$属于同一类，因此@lem:lcdv-congruence与$s = n$相乘得到
$$ x_{n + 1}^{p^{n + 1}} \equiv x_n^{p^n} \pmod{\pi^{n + 1}} . $$
所以序列$x_n^{p^n}$收敛，其极限$[a]$模$\pi^{n + 1}$与$x_n^{p^n}$同余。当$n = 0$时，这说明$[a]$属于$x_0$的类，而它就是$a$。若$x_n'$是另一种选择，则$x_n' \equiv x_n \pmod \pi$且$x_n'^{p^n} \equiv x_n^{p^n} \pmod{\pi^{n + 1}}$。所以极限与选择无关，第2部分成立。

若$y_n$属于$b^{1/p^n}$的类，则$x_ny_n$属于$(ab)^{1/p^n}$的类。取极限得$[ab] = [a][b]$。若$K$的特征为$p$，则$(x_n + y_n)^{p^n} = x_n^{p^n} + y_n^{p^n}$，取极限得第4部分。

设$s: k \to \mathcal{O}_K$为第1部分中的映射。则$s(a) = s(a^{1/p^n})^{p^n}$，且$s(a^{1/p^n})$是$x_n$的一个可能选择。因此$s(a) \equiv [a] \pmod{\pi^{n + 1}}$对所有$n$成立，且$s(a) = [a]$。

第3部分，$[a] = [a^{1/p^n}]^{p^n}$。反过来，设$x = y_n^{p^n}$，对每个$n$有$y_n \in \mathcal{O}_K$，令$a$为$x$的类。则$y_n$属于$a^{1/p^n}$的类。由第2部分可知，常数序列$x$的极限是$[a]$。
:::

::: lean thm:lcdv-teichmuller
:::

元素$[a]$称为$a$的**蒂奇米勒代表元**。我们有$[0] = 0$和$[1] = 1$。所以元素$[a]$构成一个具有$0$的代表集，且@thm:lcmp-expansion成立：每个$x \in \mathcal{O}_K$都是一个和。
$$ x = \sum_{i \geq 0} [a_i]\pi^i , \qquad a_i \in k , $$ {#eq:lcdv-teichmuller-digits}
恰好有一组序列 $a_0, a_1, a_2, \ldots$

::: corollary cor:lcdv-teichmuller-finite (有限剩余域) {lean="none: the proof needs the limit of the powers x to the q to the n, which this library has not stated yet"}
设$k$是一个含$q$个元素的有限域。则$[a]$与$a \neq 0$是$K$中阶与$p$互素的$q - 1$次单位根。对类$a$中的每一$x \in \mathcal{O}_K$，有$[a] = \lim x^{q^n}$。
:::

::: proof
对于$a \neq 0$，我们有$[a]^{q - 1} = [a^{q - 1}] = 1$。$q - 1$个元素$[a]$互不相同，因此由@prop:lhen-roots-of-unity可知，它们正是阶与$p$互素的所有单位根。由$q = p^f$可得$a^{1/q^n} = a$，所以$x$是定理第2部分中$x_{fn}$的一个可能选择。
:::

@fig:lcdv-teichmuller展示了$[1], [2], [3], [4]$在$\mathbb{Z}_5$中的四个代表元。在圆盘树中，它们每一个都是一条无限路径。

::: figure fig:lcdv-teichmuller {fig=t5-lcdv-teichmuller width=0.95}
$\mathbb{Z}_5$中的四个四次单位根在模$5$的剩余类树中分别是$25$和$125$。$2$模$5$的类包含$[2]$，它模$25$为$7$，模$125$为$57$。对于$[4] = -1$，所有数位都是$4$。
:::

::: example ex:lcdv-teichmuller-two ($\mathbb{Z}_5$中的数$[2]$)
定理的第二部分说明了$2^{5^n} \equiv [2] \pmod{5^{n + 1}}$。因此，@eq:lcdv-powers-of-two中的第五个数给出
$$ [2] \equiv 2057 = 2 + 1 \cdot 5 + 2 \cdot 5^2 + 1 \cdot 5^3 + 3 \cdot 5^4 \pmod{5^5} . $$
由于$[2]^2 = [4]$和$[4] = -1$，这是$-1$的一个平方根。验证一下，$2057^2 + 1 = 4231250 = 5^5 \cdot 1354$。另一个根是$[3] = [-1][2] = -[2]$。
:::

::: example ex:lcdv-digits-of-two (新数字中的数字 2)
我们在$\mathbb{Z}_5$中写$2 = \sum [a_i]5^i$。第一位是$a_0 = 2$，且
$$ 2 - [2] \equiv 2 - 2057 = -5 \cdot 411 \pmod{5^5} . $$
现在 $-411 \equiv 4 \pmod 5$，所以 $a_1 = 4$。有了 $[4] = -1$，其余部分就是 $-411 + 1 = -5 \cdot 82$，且 $-82 \equiv 3 \pmod 5$，所以 $a_2 = 3$。接下来的部分是 $-82 - [3] = -82 + [2] \equiv 1975 \pmod{5^3}$，且 $1975 = 5^2 \cdot 79$。因此 $a_3 = 0$。整数 $2$在这里有无穷多个数字：$2 = [2] + [4]5 + [3]5^2 + [0]5^3 + [4]5^4 + \cdots$ 确实，有限和位于 $\mathbb{Z}[i]$ 内，且 $i = [2]$。它的实部能被 $5$ 整除，因为第一位数字是 $i$，所以它不是 $2$。
:::

::: pitfall pit:lcdv-teichmuller-sum (数字并不遵守加法法则。)
在$\mathbb{Z}_5$中，有$[1] + [1] = 2$，且$2 \neq [2]$。因此，两个级数@eq:lcdv-teichmuller-digits相加会产生进位。在特征$0$下，无论怎样选取代表元都无法避免进位。代表$1$的代表元$x$若保持加法，应满足$px = 0$，这迫使$x = 0$成立。对于$\pi = p$，进位由多项式给出，第九章求出了它们。
:::

::: check chk:lcdv-teichmuller
1. 由$2^7$和$3^7$计算$\mathbb{Z}_7$中的$[2]$和$[3]$模$49$。
2. $\mathbb{F}_9((t))$中的哪些元素具有形式$[a]$？
3. 设$k = \mathbb{F}_p(s)$，它不是完全域，且$K = k((t))$。对于哪些$a \in k$，@thm:lcdv-teichmuller的第2部分仍有意义？
:::
