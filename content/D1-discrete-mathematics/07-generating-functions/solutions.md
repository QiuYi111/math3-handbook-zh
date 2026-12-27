---
title: 答案与解法
---

## 自我检测

::: answer chk:gf-formal
1. $a_0 b_3 + a_1 b_2 + a_2 b_1 + a_3 b_0 = -1 + 2 - 3 + 4 = 2$.
2. 它是$x^3$在$(1 + x)^4$中的系数，为$\binom{4}{3} = 4$。
3. 导数是$\sum_{n \ge 1} n x^{n-1} = \sum_{n \ge 0} (n + 1) x^n$，系数为$1, 2, 3, \dots$。
:::

::: answer chk:gf-inverses
1. 这里 $a_0 = 1$，$a_1 = a_2 = -1$。然后 $b_0 = 1$，$b_1 = 1$，$b_2 = -(a_1 b_1 + a_2 b_0) = 2$ 和 $b_3 = -(a_1 b_2 + a_2 b_1) = 3$。这些是斐波那契数 $F_{n+1}$。
2. 由@eq:gf-negative-powers及$k = 2$与$c = -2$，系数为$(n + 1)(-2)^n$。
3. $2 + x$和$-1$都有逆元。级数$x + x^2$的常数项为0，因此它没有逆元。
:::

::: answer chk:gf-recurrences
1. $Q(x) = 1 - 3x + 2x^2$ 和$P(x) = a_0 + (a_1 - 3a_0) x = 2 - 3x$。用部分分式可得$a_n = 1 + 2^n$。
2. $\frac{1}{(1 - x)(1 - 2x)} = \frac{2}{1 - 2x} - \frac{1}{1 - x}$，所以系数是 $2^{n+1} - 1$。
3. $\lfloor 10/2 \rfloor + 1 = 6$种。
:::

::: answer chk:gf-catalan
1. $C_9 = \frac{34}{10} \cdot 1430 = 4862$.
2. $UDUDUD = U \, w(L) \, D \, w(R)$中$w(L)$为空且$w(R) = UDUD$。因此根节点仅有一个右孩子，而该右孩子也仅有一个右孩子。
3. 这五个是 $(((ab)c)d)$、$((a(bc))d)$、$((ab)(cd))$、$(a((bc)d))$ 和 $(a(b(cd)))$。只有右孩子的树给出 $(a(b(cd)))$。
:::

::: answer chk:gf-partitions
1. 互不相同的部分：$7$，$6 + 1$，$5 + 2$，$4 + 3$，$4 + 2 + 1$。奇数部分：$7$，$5 + 1 + 1$，$3 + 3 + 1$，$3 + 1 + 1 + 1 + 1$，以及七个 1。各五种。
2. 部分 3 出现$3 = 2 + 1$次，产生$6$和$3$；部分 1 出现两次，产生$2$。像为$6 + 3 + 2$。反过来，$12 = 3 \cdot 4$产生四个部分 3，$5$保持不变：得到$5 + 3 + 3 + 3 + 3$。
3. 经过$k = 1$这一轮后，所有$r_m = 1$。经过$k = 2$这一轮，对于$m = 0, \dots, 6$得到$r_m = 1, 1, 2, 2, 3, 3, 4$。
:::

::: answer chk:gf-egf
1. $E(2x) = \sum 2^n x^n/n!$ 和 $E(-x) = \sum (-1)^n x^n/n!$。
2. $D_4/4! = 1 - 1 + \frac12 - \frac16 + \frac{1}{24} = \frac{9}{24}$，所以 $D_4 = 9$。
3. $S(4, 2) = 2^3 - 1 = 7$.
:::

::: answer chk:gf-convergence
1. 这个级数是$\sum x^n$，收敛半径为1。
2. 它的系数是 $3^{n+1} - 2^{n+1}$（@ex:gf-extra-term），相邻系数的比值趋于 3，所以收敛半径是 $\frac13$。
3. $\binom{1/2}{2} = \frac{\frac12 \cdot (-\frac12)}{2} = -\frac18$，以及 $-\frac12 \cdot (-\frac18) \cdot 16 = 1 = C_1$。
:::

## 练习题

::: solution exr:gf-simple-series
1. $\frac{1}{1 - x^2}$.
2. $\frac{1}{1 - 3x}$.
3. $\sum (n + 1) x^n + \sum x^n = \frac{1}{(1 - x)^2} + \frac{1}{1 - x} = \frac{2 - x}{(1 - x)^2}$.
4. $\frac{x^2}{1 - x}$，即$\frac{1}{1 - x}$平移$x^2$。
5. $\frac{1}{(1 + x)^2}$，由$\frac{1}{(1 - x)^2}$把$x$替换为$-x$得到。
:::

::: solution exr:gf-read-coefficients
1. $5^n$.
2. 当$n < 3$时，为$0$；当$n \ge 3$时，$\frac{1}{(1 - x)^2}$中$x^{n-3}$的系数为$n - 2$。
3. $(1 + 2x + x^2) \sum x^j$的系数在$n = 0$时为$1$，在$n = 1$时为$1 + 2 = 3$，在$n \ge 2$时为$1 + 2 + 1 = 4$。
4. 如果3整除$n$，则为$1$；否则为$0$。
:::

::: solution exr:gf-small-catalan
1. $C_5 = 14 + 5 + 4 + 5 + 14 = 42$，$C_6 = 42 + 14 + 10 + 10 + 14 + 42 = 132$ 和$C_7 = 132 + 42 + 28 + 25 + 28 + 42 + 132 = 429$。
2. 一个带有左孩子的根节点产生$U (UD) D = UUDD$。一个带有右孩子的根节点产生$U D (UD) = UDUD$。
3. 五边形的三角剖分有两条对角线，它们相交于一个顶点。所以每个顶点对应一种三角剖分：从该顶点引出的两条对角线。因此共有$5 = C_3$种三角剖分。
:::

::: solution exr:gf-small-partitions
1. $6$，$5 + 1$，$4 + 2$，$4 + 1 + 1$，$3 + 3$，$3 + 2 + 1$，$3 + 1 + 1 + 1$，$2 + 2 + 2$，$2 + 2 + 1 + 1$，$2 + 1 + 1 + 1 + 1$ 和六个 1。
2. 互不相同的部分：$6$，$5 + 1$，$4 + 2$，$3 + 2 + 1$。奇数部分：$5 + 1$，$3 + 3$，$3 + 1 + 1 + 1$ 和六个 1。各四种。
3. 划分由部分 2 的个数决定，这个个数是$0, 1, 2, 3$或$4$。所以一共有 5 种，即$\lfloor 8/2 \rfloor + 1 = 5$。
:::

::: solution exr:gf-solve-recurrences
1. $Q(x) = 1 - 5x + 6x^2 = (1 - 2x)(1 - 3x)$ 和$P(x) = 0 + (1 - 0) x = x$。由于$x = (1 - 2x) - (1 - 3x)$，所以$A(x) = \frac{1}{1 - 3x} - \frac{1}{1 - 2x}$，且$a_n = 3^n - 2^n$。
2. $Q(x) = 1 - 6x + 9x^2 = (1 - 3x)^2$和$P(x) = 1 + (6 - 6) x = 1$。所以$A(x) = \frac{1}{(1 - 3x)^2}$和$a_n = (n + 1) 3^n$。验证：$a_2 = 36 - 9 = 27 = 3 \cdot 9$。
3. $A(x) - 1 = x A(x) + \frac{1}{1 - 2x} - 1$，所以 $A(x) = \frac{1}{(1 - x)(1 - 2x)} = \frac{2}{1 - 2x} - \frac{1}{1 - x}$ 和 $a_n = 2^{n+1} - 1$。
:::

::: solution exr:gf-change
1. 由@prop:gf-change，$\frac{1}{(1 - x^2)(1 - x^3)}$。
2. 将$1 + x^2 + x^4 + \dots$乘以$1 + x^3 + x^6 + \dots$并合并：$c_0, \dots, c_{12} = 1, 0, 1, 1, 1, 1, 2, 1, 2, 2, 2, 2, 3$。
3. 设$e$为3分硬币的枚数。其余$n - 3e$必须用2分硬币支付，当$n - 3e$为偶数且不少于0时，有且仅有一种支付方式；否则无支付方式。
4. 共有 9 种。10 分硬币的枚数是 0、1 或 2。对于每一种选择，剩下的$r = 20, 10$或$0$分用 1 分和 5 分硬币有$\lfloor r/5 \rfloor + 1$种支付方式，合计$5 + 3 + 1 = 9$。
:::

::: solution exr:gf-sum-of-squares
1. $\frac{1}{1 - x}$的导数是$\frac{1}{(1 - x)^2}$（第2节），所以$\sum n x^n = \frac{x}{(1 - x)^2}$。由法则$(A^k)' = k A^{k-1} A'$（其中$A = \frac{1}{1 - x}$），$\frac{1}{(1 - x)^2}$的导数是$\frac{2}{(1 - x)^3}$。乘积法则给出
$$ \Bigl( \frac{x}{(1 - x)^2} \Bigr)' = \frac{1}{(1 - x)^2} + \frac{2x}{(1 - x)^3} = \frac{1 + x}{(1 - x)^3} , $$
再乘以$x$，即得结论。
2. 部分和$1^2 + \dots + n^2$构成级数$\frac{x + x^2}{(1 - x)^4}$。由@eq:gf-negative-powers结合$k = 4$，$x^n$的系数为$\binom{n + 2}{3} + \binom{n + 1}{3} = \frac{(n + 1) n}{6} \bigl( (n + 2) + (n - 1) \bigr) = \frac{n (n + 1)(2n + 1)}{6}$。
:::

::: solution exr:gf-egf-basics
1. $E(2x)$；$\sum n \frac{x^n}{n!} = \sum_{n \ge 1} \frac{x^n}{(n - 1)!} = x E(x)$；以及$\sum (n + 1)! \frac{x^n}{n!} = \sum (n + 1) x^n = \frac{1}{(1 - x)^2}$。
2. 一个字由字母$a$出现的位置集合$S$以及其余位置上的由$\{b, c\}$组成的字共同确定。在$S$上，当$\lvert S \rvert$为偶数时有一种结构，否则没有，其级数为$\sum_{m \text{ even}} \frac{x^m}{m!} = \frac{E(x) + E(-x)}{2}$。其余位置上有$2^m$个字，级数为$E(2x)$。由@prop:gf-binomial-convolution和@prop:gf-exp-add，乘积为$\frac{E(3x) + E(x)}{2}$，所以$w_n = \frac{3^n + 1}{2}$。
:::

::: solution exr:gf-partitions-compute
包`examples/D1/partitions`用两种方式实现：`ByParts`是@alg:partition-numbers，而`Pentagonal`是递推式。测试`TestAgree`检验两者在$n \le 1000$时一致，并且$p(1000) = 24061467864032622473692149727991$成立。五边形递推式在计算每个$n$时用到前面约$2\sqrt{2n/3}$个值，所以总共约需$n^{3/2}$次加法，而@alg:partition-numbers约需$n^2/2$次。因此$n$较大时，五边形递推式更快。

1. 两者一致。对于所有$n \le 1000$，`ByParts`约进行$5 \cdot 10^5$次大整数加法，而`Pentagonal`约$3.5 \cdot 10^4$次。运行时间与这些次数相符。
2. $p(405)$可以放入一个有符号 64 位整数，而$p(406) > 2^{63} - 1$，所以$n = 406$。
3. 验算通过：$p(4) = 5$，$p(9) = 30$，$p(14) = 135$，依此类推，直到$p(999)$。
4. @alg:partition-numbers的循环，结合$r_m = r_m + r_{m-k}$，对$m$从$n$递减到$k$，乘以$1 + x^k$。它计算出 100 分成互不相同部分的划分数 444793。
:::

::: solution exr:gf-catalan-lean
```lean
example (n : ℕ) : catalan n = n.centralBinom / (n + 1) :=
  catalan_eq_centralBinom_div n

example : catalan 4 = 14 := by
  rw [catalan_eq_centralBinom_div]
  decide

example (n : ℕ) : (n + 1) * catalan n = n.centralBinom :=
  succ_mul_catalan_eq_centralBinom n
```
第 2 部分，$\binom{8}{4} = 70$ 和$70 / 5 = 14$。第 3 部分的最后一条定理说，$n + 1$整除$\binom{2n}{n}$，商为`catalan n`。所以自然数除法余数为 0，得到的结果与@eq:gf-catalan-formula中有理数除法的结果相同。
:::

::: solution exr:gf-catalan-binomial
对于$m \ge 1$，
$$ \binom{1/2}{m} = \frac{\frac12 \bigl( \frac12 - 1 \bigr) \cdots \bigl( \frac12 - m + 1 \bigr)}{m!} = \frac{(-1)^{m-1} \cdot 1 \cdot 3 \cdots (2m - 3)}{2^m \, m!} = \frac{(-1)^{m-1} (2m - 2)!}{2^{2m-1} \, m! \, (m - 1)!} , $$
因为 $1 \cdot 3 \cdots (2m - 3) = \frac{(2m - 2)!}{2 \cdot 4 \cdots (2m - 2)} = \frac{(2m - 2)!}{2^{m-1} (m - 1)!}$。代入$m = n + 1$：
$$ -\frac12 \binom{1/2}{n+1} (-4)^{n+1} = -\frac12 \cdot \frac{(-1)^n (2n)!}{2^{2n+1} (n + 1)! \, n!} \cdot (-1)^{n+1} 2^{2n+2} = \frac{(2n)!}{(n + 1)! \, n!} . $$
符号给出$(-1)^{2n+2} = 1$，2的幂次相互抵消。
:::

::: hint exr:gf-central-binomial
1. 商$\binom{2n+2}{n+1} / \binom{2n}{n}$为$\frac{2(2n + 1)}{n + 1}$。比较两边$x^n$的系数。
2. 导数是 $-4B^2 + 2(1 - 4x) B B'$；使用第 1 部分。导数为 0 的级数就是它的常数项，这里是 1。然后除以 $1 - 4x$。
3. 比较$x^n$在$B(x)^2$和$\frac{1}{1 - 4x}$中的系数。
:::

::: hint exr:gf-motzkin
1. 非空路径要么先走一个水平步，再接一条长度为$n - 1$的路径，要么先走一个向上步。在第二种情况下，在第一次回到轴处截断，如@prop:gf-dyck-count的证明中那样。
2. 由第 1 部分得到$x^2 M^2 = (1 - x) M - 1$。用它消去$D^2$中的$x^4 M^2$。
3. 对$D^2$求导并乘以$D$，得$(1 - 2x - 3x^2) D' = -(1 + 3x) D$。这里$d_0 = 1$，$d_1 = -1$，以及当$n \ge 2$时$d_n = -2 M_{n-2}$。这些值是$1, 1, 2, 4, 9, 21, 51$。
:::

::: hint exr:gf-glaisher-three
1. 约去因子$1 - x^k$与$3 \mid k$，其中各部分受$K$的限制，如@thm:odd-equals-distinct的证明中那样。
2. 每个正整数都可按$m \cdot 3^j$与$3 \nmid m$恰好以一种方式表示。把数$m$写成三进制，并把每位数字$e_j \in \{0, 1, 2\}$换成$e_j$个$m \cdot 3^j$。
3. 每种有七个。没有能被3整除的部分：$5 + 1$，$4 + 2$，$4 + 1 + 1$，$2 + 2 + 2$，$2 + 2 + 1 + 1$，$2 + 1 + 1 + 1 + 1$，六个部分。没有是三倍关系的部分：$6$，$5 + 1$，$4 + 2$，$4 + 1 + 1$，$3 + 3$，$3 + 2 + 1$，$2 + 2 + 1 + 1$。
:::

::: hint exr:gf-involutions
1. 要么$\sigma(n) = n$，要么$\sigma$将$n$与另一个$n - 1$数交换。
2. $x^n/n!$在$\hat{T}'$中的系数是$t_{n+1}$，在$(1 + x) \hat{T}$中是$t_n + n t_{n-1}$。
3. $\sum \frac{x^{2k}}{2^k k!}$的导数是$x$乘以相同的级数。方程$G' = (1 + x) G$从前面的系数确定$G$中的每一个系数，且$G$与$\hat{T}$的常数项均为1。
4. 使用@prop:gf-binomial-convolution。将$2k$个点分成$k$对的方法数是$\frac{(2k)!}{2^k k!}$。
:::

::: hint exr:gf-sicherman
一个面数为$f_1, \dots, f_6$的骰子，其面值序列是$x^{f_1} + \dots + x^{f_6}$，两枚骰子的乘积为$x^2 (1 + x)^2 (1 + x + x^2)^2 (1 - x + x^2)^2$。每个骰子都有因数$x$，因为它的面值均为正数，且在$x = 1$处有数值6。因数$1 + x$、$1 + x + x^2$和$1 - x + x^2$在$x = 1$处分别取值2、3和1。因此，每枚骰子获得一个$1 + x$和一个$1 + x + x^2$。将两个因数$1 - x + x^2$都放在一枚骰子上：其面值为$1, 2, 2, 3, 3, 4$和$1, 3, 4, 5, 6, 8$。
:::

::: hint exr:gf-bell-egf
1. $B_n = \sum_k S(n, k)$，且只有$k \le n$时才会增加$x^n$的系数。
2. $E' = E$，所以$\frac{(E - 1)^k}{k!}$的导数是$\frac{(E - 1)^{k-1}}{(k - 1)!} E$。每个和的系数都是有限和，因此和可以逐项求导。
3. 比较$x^n/n!$与@prop:gf-binomial-convolution的系数。这些值是$1, 1, 2, 5, 15, 52, 203$。在计数证明中，设$k$为$[n]$中不属于$n + 1$所在块的元素个数。
:::

::: hint exr:gf-partition-radius
1. 每个因子都是各项为正的几何级数。$K$个级数的乘积是$\sum_m p_{\le K}(m) x^m$，且$p_{\le K}(n) = p(n)$。
2. $-\ln(1 - t) = \sum_{m \ge 1} \frac{t^m}{m} \le \sum_{m \ge 1} t^m$.
3. 对第1部分中的乘积取对数，并使用$1 - x^k \ge 1 - x$。
4. 取$n$次根，令$n \to \infty$，再令$x \to 1$。柯西–阿达马公式（@thm:cauchy-hadamard）给出的半径至少为1，而$p(n) \ge 1$给出的半径至多为1。
:::

::: hint exr:gf-pentagonal
1. 展开 $\prod_{k \le K} (1 - x^k)$：每一项选取一组互不相同的部分，符号 $(-1)$为部分的个数。
2. 若该映射移动的是最小部分，则新阶梯至少有$s$那么长，所以逆映射会把它再移回去。把$s \le \sigma$和$s > \sigma$两种情况相互对照。
3. 当阶梯包含最小部分且$s = \sigma$或$s = \sigma + 1$时，映射失效。此时恰好有$j$个部分，这两种划分是$(2j - 1) + \dots + j = \frac{j(3j - 1)}{2}$和$2j + \dots + (j + 1) = \frac{j(3j + 1)}{2}$。
4. 两边的乘积是1。比较$n \ge 1$中$x^n$的系数。
:::
