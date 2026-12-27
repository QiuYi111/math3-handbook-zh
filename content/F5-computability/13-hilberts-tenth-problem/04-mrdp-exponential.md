---
title: 乘方是丢番图关系
---

多项式的次数固定，所以它的增长至多与输入的某个固定次幂相当。关系$m = n^k$的增长比任何固定次幂都快，而佩尔数列让多项式方程组也能表示它。

::: definition def:mrdp-exponential-diophantine (指数丢番图关系)
一个**指数丢番图关系**是形如$R(a) \iff \exists x_1 \cdots \exists x_k \, E(a, x) = F(a, x)$的关系$R \subseteq \mathbb{N}^n$，其中$E$和$F$由$\mathbb{N}$中的变量和常数经$+$、$\cdot$及$u^v$构造而成。
:::

::: lean def:mrdp-exponential-diophantine
:::

每个丢番图关系都是指数丢番图关系。下一个定理给出逆命题：从最内层开始，把每个子项$u^v$替换成一个新未知数$w$，并加上$w = u^v$，再用@prop:mrdp-closure。

::: theorem thm:mrdp-exponential (乘方是丢番图关系)
关系$\{ (a, k, y) : a \ge 2, \, k \ge 1, \, y = y_k(a) \}$和关系$\{ (m, n, k) : m = n^k \}$都是丢番图的。因此，每个指数丢番图关系都是丢番图的。
:::

::: proof
第1步。所有未知数都取遍$\mathbb{N}$，且$d = a^2 - 1$。我们证明：对$a \ge 2$和$k \ge 1$，$y = y_k(a)$成立当且仅当存在未知数，使得
$$ \begin{gathered} x^2 - d y^2 = 1 , \quad u^2 - d v^2 = 1 , \quad s^2 - (b^2 - 1) t^2 = 1 , \quad v = (r + 1) y^2 , \\ b = 1 + 4 p y = a + q u , \quad s = x + c u , \quad t = k + 4 w y , \quad y = k + e . \end{gathered} $$
把方程按(1)到(8)的顺序写出。约束条件$a \ge 2$和$k \ge 1$分别是$a = g + 2$和$k = h + 1$。

假设这些方程成立。由@thm:mrdp-pell-solutions，存在$i, n, j$满足$(x, y) = (x_i, y_i)$、$(u, v) = (x_n, y_n)$和$(s, t) = (x_j(b), y_j(b))$，其中$x_i$表示$x_i(a)$；由(5)得$b \ge a \ge 2$。由(8)得$y \ge 1$，所以$i \ge 1$。由(4)得$y_i^2 \mid y_n$和$v > 0$，所以$n \ge 1$；由@prop:mrdp-congruences的第4部分得$y \mid n$。因此$i \le y_i \le n$。由(5)和第1部分得$t \equiv j \pmod{4y}$，所以由(7)得$j \equiv k \pmod{4y}$。由(5)和第2部分得$s \equiv x_j \pmod u$，所以由(6)得$x_j \equiv x_i \pmod{x_n}$。令$j'$为$j$除以$4n$的余数。由第5部分得$x_{j'} \equiv x_j$，而@prop:mrdp-step-down给出$j' = i$或$j' = 4n - i$。由于$4y \mid 4n$，有$k \equiv \pm i \pmod{4y}$。因为$1 \le i \le y$且$1 \le k \le y$，$k \equiv -i$不可能，所以$k \equiv i$迫使$k = i$。因此$y = y_k(a)$。

反之，设$y = y_k(a)$且$x = x_k(a)$。取$N = 2ky$、$u = x_N$和$v = y_N$。第4部分证明中的同余式$y_{kl} \equiv l \, x_k^{l - 1} y_k \pmod{y_k^3}$在取$l = 2y$时给出$y^2 \mid v$和$v \ge 1$，从而得到$r$。由第1部分，$v$是偶数，所以$u^2 = 1 + d v^2$是奇数；由于$y \mid v$和$\gcd(u, v) = 1$，有$\gcd(u, y) = 1$。由中国剩余定理，存在$b \ge a$满足$b \equiv 1 \pmod{4y}$和$b \equiv a \pmod u$，从而得到$p$和$q$。令$s = x_k(b)$和$t = y_k(b)$。则$t \equiv k \pmod{4y}$由第1部分得，$t \ge k$成立，从而得到$w$。另外，$s \equiv x \pmod u$由第2部分得；$s \ge x$成立，因为$x_k(a)$随$a$增长，从而得到$c$。最后$e = y - k \ge 0$成立。

步骤2：设$n, k \ge 1$，设$z = y_{k + 1}(n + 1)$，并令$a = z + n^2 + 1$，且$M = 2an - n^2 - 1$。则$n^k < (2n + 1)^k \le z < M$，这是由底数$n + 1$的界$(2a - 1)^k \le y_{k + 1}(a)$得到的。@prop:mrdp-congruences的第3部分取$m = n \le a$，得到$x_k(a) - y_k(a)(a - n) \equiv n^k \pmod M$。因此，$m = n^k$成立当且仅当存在$z, a, M, x, y, f, g, h$满足$z = y_{k + 1}(n + 1)$，$a = z + n^2 + 1$，$M = 2an - n^2 - 1$，$x = x_k(a)$，$y = y_k(a)$和
$$ x + y n + M f = m + y a + M g , \qquad m + h + 1 = M . $$
第二个方程表示$m < M$，第一个方程表示$m \equiv x - y(a - n) \pmod M$，这就唯一确定了$m$。由第1步，关系式$z = y_{k + 1}(n + 1)$和$y = y_k(a)$是丢番图的关系，而$x = x_k(a)$补充了$x^2 - d y^2 = 1$。情形$n = 0$或$k = 0$在$k = 0$时满足$m = 1$，在$n = 0 < k$时满足$m = 0$。由@prop:mrdp-closure合并所有情形。
:::

::: lean thm:mrdp-exponential
:::

这些见证数非常庞大。对于$a = 2$和$k = 2$，`PellWitness`给出$y = 4$，$N = 16$，$u = 708158977$，$b = 10622384657$，而$s$有$21$位数字。对于$2^3$，`PowWitness`给出$z = 204$，$a = 209$，$M = 831$，$x = 36516689$，$y = 174723$，$f = 0$，$g = 420$和$h = 822$。

## 二项式、阶乘和乘积

::: proposition prop:mrdp-binomial (二项式、阶乘和乘积) {lean="none: the proof is long and is left to a later pass"}
下列关系是丢番图的：$m = \binom{n}{k}$；$m = x!$；带条件$b \ge 1$的$m = \prod_{k = 1}^{y} (a + b k)$；以及$a \preceq b$，即$a$的每个二进制位$1$都是$b$的二进制位$1$。
:::

::: proof
二项式。设 $u = 2^n + 1$。则 $(u + 1)^n = \sum_i \binom{n}{i} u^i$，且每个 $\binom{n}{i} \le 2^n < u$，所以 $\binom{n}{k}$是 $(u + 1)^n$以 $u$为底的第 $k$位数字。因此 $m = \binom{n}{k}$当且仅当 $u = 2^n + 1$、$(u + 1)^n = w u^{k + 1} + m u^k + v$、$v < u^k$和 $m < u$对某个 $u, v, w$成立。这是指数丢番图方程，故由 @thm:mrdp-exponential可知为丢番图方程。

阶乘。令$r > (2x)^{x + 1}$。则
$$ \frac{r^x}{\binom{r}{x}} = \frac{x!}{\prod_{i < x} (1 - i / r)} \le \frac{x!}{1 - x^2 / r} = x! + \frac{x! \, x^2}{r - x^2} < x! + 1 , $$
其中对$x \ge 1$使用$\prod_{i < x} (1 - i/r) \ge 1 - x^2 / r$和$x! \, x^2 + x^2 < (2x)^{x + 1}$。所以$x! = \lfloor r^x / \binom{r}{x} \rfloor$，即当$r = (2x)^{x + 1} + 1$时$m \binom{r}{x} \le r^x < (m + 1) \binom{r}{x}$成立。这对$x = 0$也成立。

乘积。令$M = b (a + b y)^y + 1$，则$\gcd(b, M) = 1$，且存在$q$使得$b q \equiv a \pmod M$。于是
$$ b^y \, y! \binom{q + y}{y} = \prod_{k = 1}^{y} (b q + b k) \equiv \prod_{k = 1}^{y} (a + b k) \pmod M , $$
且这个乘积小于$M$。所以它是$b^y y! \binom{q + y}{y}$除以$M$的余数，由前两部分可知这是一个丢番图条件。

掩码。这里的$a \preceq b$不是第9章的公式$x \preceq y$，该公式说的是$x \le y$。卢卡斯定理说$\binom{b}{a} \equiv \prod_i \binom{b_i}{a_i} \pmod 2$，其中$a_i$和$b_i$是二进制位[@lucas1878]。它由$(1 + X)^b \equiv \prod_i (1 + X^{2^i})^{b_i} \pmod 2$推出，因为$(1 + X)^2 \equiv 1 + X^2$。因子$\binom{0}{1}$等于$0$，其余因子都等于$1$，所以$a \preceq b$当且仅当$\binom{b}{a}$为奇数，即存在$w$使$\binom{b}{a} = 2w + 1$成立。
:::

Go 包对$n \le 20$、$x \le 12$和$a, b, y \le 6$把三个公式与直接计算作比较，并对$a, b \le 64$把$a \preceq b$与按位测试作比较。

::: check chk:mrdp-exponential
1. 在第1步中，哪个等式迫使$j \equiv k \pmod{4y}$成立？哪个等式迫使$x_j \equiv x_i \pmod u$成立？
2. $5 \preceq 13$？计算$\binom{13}{5} \bmod 2$。
3. 为何二项式技巧需要$u > 2^n$？
:::
