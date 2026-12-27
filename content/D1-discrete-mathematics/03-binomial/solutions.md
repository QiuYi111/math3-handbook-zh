---
title: 答案与解法
---

## 自我检验

::: answer chk:bin-meanings
1. 不含5的$\{1, \dots, 5\}$的2元子集，就是$\{1, \dots, 4\}$的2元子集，共有$\binom{4}{2} = 6$个。含5的则是$\{x, 5\}$，其中$x \in \{1, \dots, 4\}$，共有$\binom{4}{1} = 4$个。所以$\binom{5}{2} = 4 + 6 = 10$。
2. $\binom{10}{0} + \binom{10}{1} + \binom{10}{2} = 1 + 10 + 45 = 56$.
3. $\binom{6}{2} = 15$是$[6]$的2元子集的个数，是从$(0, 0)$到$(2, 4)$的格路数，也是$(1 + x)^6$中$x^2$的系数。
:::

::: answer chk:bin-counting
1. 由@thm:hockey-stick与$k = 3$及$n = 6$，和为$\binom{7}{4} = 35$。相加得$1 + 4 + 10 + 20 = 35$。
2. $\binom{9}{3} = 84$。按茶的数量$j$：$\binom{4}{3} + \binom{5}{1}\binom{4}{2} + \binom{5}{2}\binom{4}{1} + \binom{5}{3} = 4 + 30 + 40 + 10 = 84$。
3. $\binom{12}{3} = 220$.
:::

::: answer chk:bin-algebra
1. $2^7 = 128$，然后 $0$，然后 $7 \cdot 2^6 = 448$。
2. 直接地，$1 - 8 + 28 - 56 = -35$。由@prop:bin-partial-alternating结合$n = 8$和$m = 3$，和为$(-1)^3 \binom{7}{3} = -35$。
3. 它写着$11^n = \sum_k \binom{n}{k} 10^k$。对于$n = 4$，条目$1, 4, 6, 4, 1$是数字，且$11^4 = 14641$。第五行包含10，这不是一个数字，因此产生进位并混合了数位：$11^5 = 161051$。
:::

::: answer chk:bin-central
1. 对于$n = 4$：$256/9 \approx 28.4 \le 70 \le 256$。
2. 比例$\binom{9}{k+1}/\binom{9}{k} = (9 - k)/(k + 1)$在$k < 4$中大于1，在$k = 4$中等于1。因此最大的元素是$\binom{9}{4} = \binom{9}{5} = 126$。
3. $\binom{8}{4} = 4^4 \cdot \frac12 \cdot \frac34 \cdot \frac56 \cdot \frac78 = 256 \cdot \frac{105}{384} = 70$.
:::

::: answer chk:bin-paths
1. 由$\binom{3 + 3}{3} = 20$得@eq:bin-paths-count。
2. 由$\sigma(3, 0) = (0 - 2, 3 + 2) = (-2, 5)$得$t = 2$。
3. $\frac{5 - 3}{5 + 3}\binom{8}{5} = \frac{2}{8} \cdot 56 = 14$.
:::

::: answer chk:bin-mod-p
1. 37 的最后一位二进制数字是 1，而 100 的最后一位是 0。因此根据 Lucas 定理对于 $p = 2$，$\binom{100}{37}$是偶数。
2. $31 = 11111$以二进制表示，因此第31行有$2^5 = 32$个奇数项：全部都是。$32 = 100000$，所以第32行有$2^1 = 2$个奇数项，位于两端。
3. $14 = 112_3$和$5 = 012_3$，所以$\binom{14}{5} \equiv \binom{1}{0}\binom{1}{1}\binom{2}{2} = 1 \pmod{3}$。确实$\binom{14}{5} = 2002 = 3 \cdot 667 + 1$。
:::

## 练习题

::: solution exr:bin-evaluate-sums
1. $2^9 = 512$由@cor:bin-row-sum得出。
2. $\binom{11}{3} = 165$由@thm:hockey-stick得出。
3. $6 \cdot 2^5 = 192$由@eq:bin-first-moment得出。
4. $(1 + 3)^5 = 1024$由@prop:bin-expansion与$x = 3$构成。
5. $(-1)^4\binom{9}{4} = 126$由@prop:bin-partial-alternating得出。验证：$1 - 10 + 45 - 120 + 210 = 126$。
:::

::: solution exr:bin-row-small
1. 行是$1$；$1, 1$；$1, 2, 1$；$1, 3, 3, 1$；$1, 4, 6, 4, 1$；$1, 5, 10, 10, 5, 1$；$1, 6, 15, 20, 15, 6, 1$；$1, 7, 21, 35, 35, 21, 7, 1$；$1, 8, 28, 56, 70, 56, 28, 8, 1$。
2. 第8行从两端读起来相同。它的和是$2 (1 + 8 + 28 + 56) + 70 = 256$。它的交错和是$2 (1 - 8 + 28 - 56) + 70 = 0$。第4行各数平方的和是$1 + 16 + 36 + 16 + 1 = 70 = \binom{8}{4}$。
3. 第7行有两个最大的数值$\binom{7}{3} = \binom{7}{4} = 35$，分别位于$k = 3 = (7 - 1)/2$和$k = 4$。第8行有一个最大的数值$\binom{8}{4} = 70$，位于中间位置。
:::

::: solution exr:bin-lucas-small
1. 设$\binom{12}{k}$。把$k$换成$1100$：由对称性得$k \in \{0, 4, 8, 12\}$。把两式相加：$1, 495, 495, 1$。
2. $20 = 202_3$和$7 = 021_3$。7的中间数字是2，20的中间数字是0，所以$\binom{20}{7} \equiv 0 \pmod{3}$。
3. $30 = 110_5$和$12 = 022_5$。12的中间数字是2，大于30的数字1，所以$\binom{30}{12} \equiv 0 \pmod{5}$。确实$86\,493\,225$以5结尾。
:::

::: solution exr:bin-vandermonde-two-ways
1. 由@prop:bin-expansion，得$(1+x)^m (1+x)^n = \bigl(\sum_i \binom{m}{i} x^i\bigr)\bigl(\sum_l \binom{n}{l} x^l\bigr)$。在该乘积中，$x^k$的系数收集了配对项$(i, l)$与$i + l = k$，因此为$\sum_j \binom{m}{j}\binom{n}{k-j}$。$(1 + x)^{m+n}$中$x^k$的系数是$\binom{m+n}{k}$。两个相等的多项式具有相等的系数。
2. 两边都在数从 $(0, 0)$ 到 $(k, m + n - k)$ 的格路径。每条这样的路径走完 $m$ 步后，在 $(j, m - j)$ 处穿过直线 $x + y = m$。到达该点有 $\binom{m}{j}$ 种走法，然后再走 $n$ 步，其中 $k - j$ 步为 E，有 $\binom{n}{k-j}$ 种走法。路径总数为 $\binom{m+n}{k}$。
3. 由对称性 $\binom{n}{j} = \binom{n}{n-j}$，因此该和为 $\sum_j \binom{m}{j}\binom{n}{n-j} = \binom{m+n}{n} = \binom{m+n}{m}$ 由 @thm:vandermonde 与 $k = n$。
:::

::: solution exr:bin-sum-squares
1. 每条从$(0, 0)$到$(n, n)$的路径都在第$x + y = n$处相遇于一点$(j, n - j)$，经过$n$步。有$\binom{n}{j}$条路径从$(0, 0)$到$(j, n - j)$，有$\binom{n}{n - j} = \binom{n}{j}$条路径从那里到$(n, n)$。所以$\binom{2n}{n} = \sum_j \binom{n}{j}^2$。
2. 设 $S = \sum_j j \binom{n}{j}^2$。将 $j$ 替换为 $n - j$：由对称性得 $S = \sum_j (n - j)\binom{n}{j}^2$。将两个形式相加：$2S = n \sum_j \binom{n}{j}^2 = n \binom{2n}{n}$。
:::

::: solution exr:bin-absorption
1. $\frac{1}{k+1}\binom{n}{k} = \frac{n!}{(k+1)!\,(n-k)!} = \frac{1}{n+1} \cdot \frac{(n+1)!}{(k+1)!\,(n-k)!} = \frac{1}{n+1}\binom{n+1}{k+1}$.
2. 将第一部分的和按$k$: $\frac{1}{n+1}\sum_{k=0}^{n}\binom{n+1}{k+1} = \frac{1}{n+1}\bigl(2^{n+1} - \binom{n+1}{0}\bigr) = \frac{2^{n+1} - 1}{n+1}$进行划分。
3. $\int_0^1 (1+x)^n \, dx = \frac{2^{n+1} - 1}{n + 1}$，和 $\int_0^1 \sum_k \binom{n}{k} x^k \, dx = \sum_k \binom{n}{k}\frac{1}{k+1}$。
:::

::: solution exr:bin-hockey-algebra
1. 对于$n = k$，两边都等于1。如果恒等式对$n$成立，则$\sum_{j=k}^{n+1}\binom{j}{k} = \binom{n+1}{k+1} + \binom{n+1}{k} = \binom{n+2}{k+1}$由帕斯卡法则得出。
2. 由对称性得$\binom{n+j}{j} = \binom{n+j}{n}$，因此总和为$\sum_{i=n}^{n+k}\binom{i}{n} = \binom{n+k+1}{n+1} = \binom{n+k+1}{k}$，根据第一个斜对角线及对称性。在三角形中，它沿另一条对角线向下延伸，从左边缘的$\binom{n}{0}$出发，终止于$\binom{n+k+1}{k}$的上方和右侧；它是第一条斜对角线的镜像。
3. $j(j+1)(j+2) = 6\binom{j+2}{3}$，所以和是 $6\sum_{i=3}^{n+2}\binom{i}{3} = 6\binom{n+3}{4} = \frac{n(n+1)(n+2)(n+3)}{4}$。
:::

::: solution exr:bin-even-subsets
1. 把 $S$（$[n]$ 中含偶数个元素的子集）映到 $S \setminus \{n\}$，它是 $[n-1]$ 的子集。逆映射是：若 $\lvert T \rvert$ 为偶数，就把 $T \subseteq [n-1]$ 映到 $T$；若为奇数，就映到 $T \cup \{n\}$。因此含偶数个元素的子集有 $2^{n-1}$ 个，其个数为 $\sum_j \binom{n}{2j}$。
2. 由于$i^{2j} = (-1)^j$和$i^{2j+1} = (-1)^j i$，$(1 + i)^n = \sum_k \binom{n}{k} i^k$的实部是$\binom{n}{0} - \binom{n}{2} + \binom{n}{4} - \dots$。现在$(1+i)^2 = 2i$，所以$(1+i)^4 = -4$和$(1+i)^8 = 16$。验证：$1 - 6 + 1 = -4$和$1 - 28 + 70 - 28 + 1 = 16$。
:::

::: solution exr:bin-chains
1. 最长链每步添加一个元素。第一步有$n$种选择，下一步有$n - 1$种，依此类推，因此共有$n!$条链（由乘法原理得出）。该链对应于按添加顺序列出元素的排列。
2. 一条经过$S$的链，先按其中一种$k!$种顺序将$S$的$k$个元素相加，再按其中一种$(n-k)!$种顺序将剩下的$n - k$个元素相加。
3. 每条$n!$链上恰好有一个$k$-子集。每个$\binom{n}{k}$$k$-子集位于$k!\,(n-k)!$条链上。所以$n! = \binom{n}{k}\,k!\,(n-k)!$。
:::

::: solution exr:bin-catalan-paths
1. @cor:bin-paths-below的图是$\frac{1}{4}\binom{6}{3} = 5$。
2. $\frac{5 - 3 + 1}{6}\binom{8}{3} = \frac{3}{6} \cdot 56 = 28$.
3. $\binom{2n}{n+1} = \frac{n}{n+1}\binom{2n}{n}$由@prop:bin-unimodal与$k = n$得出$\binom{2n}{n} - \binom{2n}{n+1} = \frac{1}{n+1}\binom{2n}{n}$。整数的差仍是整数。
:::

::: solution exr:bin-odd-entries
1. $13 = 1101$以二进制表示，因此$k$可使用值为8、4和1的位置：$k \in \{0, 1, 4, 5, 8, 9, 12, 13\}$八个值，$2^3$。
2. 由@cor:bin-odd-entries可知，所有$n + 1$项为奇数当且仅当$2^{s(n)} = n + 1$。设$n \ge 1$有$b$个二进制数字，因此$2^{b-1} \le n < 2^b$且$s(n) \le b$。若$2^{s(n)} = n + 1 > 2^{b-1}$，则$s(n) = b$：所有数字均为1，且$n = 2^b - 1$。反之，$n = 2^b - 1$有$s(n) = b$且$2^b = n + 1$。$n = 0 = 2^0 - 1$的情况也成立。
3. 由$j$进行归纳，结合@prop:pascal-mod-2的第3部分：第$2^j$到$2^{j+1} - 1$行包含0到$2^j - 1$行的两份副本，因此计数从$3^j$增至$3^{j+1}$，变为三倍。这些行共包含$2^j(2^j + 1)/2$个条目，其中奇数条目的占比为$2 \cdot 3^j / (2^j (2^j + 1))$，该值小于$2 (3/4)^j$且趋于0。
:::

::: solution exr:bin-pascal-image
`Art`函数的`examples/D1/binomial`打印出以`#`和`.`为参数的三角形，其测试输出第0到第7行模2的结果。

1. $p = 2$的图是@fig:sierpinski-pascal。
2. 对于$p = 3$，第0到第8行包含三层结构：第0到第2行的六份副本，其中顶层1份，中间层2份，底层3份，各份之间有空三角形间隔。第0到第26行包含第0到第8行的六份副本，结构相同，依此类推。根据卢卡斯定理，$\binom{n}{k} \not\equiv 0$成立当且仅当$k$的每一位三进制数字都不超过$n$的对应数字。第$3^j a + r$行中，当$a \in \{0, 1, 2\}$和$r < 3^j$成立时，首位因子为$\binom{a}{b}$，因此重复顶部$3^j$行共$a + 1$次。
3. 数据是 6, 36, 216, 1296，所以公式是 $6^j$。证明：根据卢卡斯定理，满足$(n, k)$与$n < 3^j$以及$\binom{n}{k} \not\equiv 0$的数对是其各位数字满足$k_i \le n_i$在每一个$j$位上的情况。每一位有$1 + 2 + 3 = 6$组$(n_i, k_i)$与$k_i \le n_i \le 2$，且各位置相互独立，因此共有$6^j$这样的数对。
:::

::: solution exr:bin-lean
```lean
import Mathlib

open Finset

theorem vandermonde (m n k : ℕ) :
    (m + n).choose k = ∑ ij ∈ antidiagonal k, m.choose ij.1 * n.choose ij.2 :=
  Nat.add_choose_eq m n k

theorem four_pow_le (n : ℕ) (hn : 0 < n) : 4 ^ n ≤ 2 * n * (2 * n).choose n := by
  rw [← Nat.centralBinom_eq_two_mul_choose]
  exact Nat.four_pow_le_two_mul_self_mul_centralBinom n hn
```
3. 第二部分的界限是$\binom{2n}{n} \ge 4^n/(2n)$。由于$2n < 2n + 1$，这比$4^n/(2n + 1)$更强。@exr:bin-central-sharp的界限更加强劲。
:::

::: solution exr:bin-ballot
1. $i$ 投票后路径到达 $(x, y)$，$x$ 投票后到达 $A$，$y$ 投票后到达 $B$。$A$ 在每个点 $y \le x$ 处都不落后，即在 $y < x + 1$ 处，由于坐标为整数，这意味着没有任何点位于或在 $y = x + 1$ 之上。路径若越过该直线，必定会接触它，因为 $y - x$ 在每一步都变化 1。
2. 点$(0, 0)$和$(a, b)$在$y = x + 1$之下，因为$b \le a$。点$(0, 0)$的镜像为$(-1, 1)$。由@thm:reflection-principle和@eq:bin-paths-count可知，接触第$\binom{a+b}{a+1}$条线的路径有，因此良好路径的数量为$\binom{a+b}{a} - \binom{a+b}{a+1} = \bigl(1 - \frac{b}{a+1}\bigr)\binom{a+b}{a} = \frac{a - b + 1}{a+1}\binom{a+b}{a}$。
3. 一个以$A$严格领先开始的顺序，始于对$A$的一票。移除它。之后，$i$轮投票中，$A$在旧计数中有$x + 1 > y$票，其中$x$和$y$是新计数中的票数；也就是说，$x \ge y$。因此，其余部分是$a - 1$和$b$票的一个顺序，其中$A$从未落后，且该映射是一一对应。由第2部分结合$a - 1 \ge b$，该数值为$\frac{a - b}{a}\binom{a+b-1}{a-1} = \frac{a - b}{a} \cdot \frac{a}{a+b}\binom{a+b}{a} = \frac{a-b}{a+b}\binom{a+b}{a}$。
4. $\frac{6 - 4 + 1}{7} = \frac{3}{7}$，所以210个订单中的90个。
:::

::: solution exr:bin-central-sharp
1. $P_n^2 = \prod_k \frac{(2k-1)^2}{(2k)^2} < \prod_k \frac{(2k-1)^2}{(2k-1)(2k+1)} = \prod_k \frac{2k-1}{2k+1} = \frac{1}{3} \cdot \frac{3}{5} \cdots \frac{2n-1}{2n+1} = \frac{1}{2n+1}$.
2. $P_n^2 = \frac14 \prod_{k=2}^{n} \frac{(2k-1)^2}{(2k)^2} \ge \frac14 \prod_{k=2}^{n} \frac{(2k-2)\,2k}{(2k)^2} = \frac14 \prod_{k=2}^{n} \frac{2k-2}{2k} = \frac14 \cdot \frac{2}{2n} = \frac{1}{4n}$中，乘积发生 telescoping。对于$n = 1$，存在相等关系。
3. 取平方根并乘以 $4^n$。对于 $n = 10$：$165\,794 \le 184\,756 \le 228\,818$。
4. 概率是$P_n \le 1/\sqrt{2n+1}$，它趋近于0。也$P_n \ge 1/(2\sqrt{n})$，而$\frac{1/(2\sqrt{n})}{1/n^{0.6}} = n^{0.1}/2$无限增长，因此$P_n$最终大于$1/n^{0.6}$。
:::

::: solution exr:bin-primes-product
1. 每个素数$p$带有$m + 1 < p \le 2m + 1$，整除$(2m+1)!$，但不整除$m!$或$(m+1)!$的任何因数，因此如同第4节一样，它也整除$\binom{2m+1}{m} = \frac{(2m+1)!}{m!\,(m+1)!}$。这些不同素数的乘积也整除它（F1 第9章）。
2. $\binom{2m+1}{m} = \binom{2m+1}{m+1}$，且两者都是第$2m + 1$行的项，其和为$2^{2m+1}$。所以$2\binom{2m+1}{m} \le 2^{2m+1}$。
3. 对于$x = 1$和$x = 2$：$1 < 4$和$2 < 16$。对于偶数$x \ge 4$，$x$不是质数，所以$\Pi(x) = \Pi(x - 1) < 4^{x-1} < 4^x$。对于奇数$x = 2m + 1 \ge 3$，小于等于$x$的质数是那些小于等于$m + 1$的质数以及$(m + 1, 2m + 1]$中的质数。所以$\Pi(x) \le \Pi(m+1)\binom{2m+1}{m} < 4^{m+1} \cdot 4^m = 4^x$，由$m + 1 < x$的归纳假设可得。
4. 设$N$为$(x/2, x]$中的质数个数。每个质数都大于$x/2$，且它们的乘积不超过$\Pi(x) < 4^x$。因此$(x/2)^N < 4^x$，即$N \log_2(x/2) < 2x$。
:::

::: solution exr:bin-lucas
1. 写出$n = \sum_i n_i p^i$。于是$(1 + x)^n = \prod_i \bigl((1+x)^{p^i}\bigr)^{n_i}$，且由@prop:bin-prime-row可知，每个$(1+x)^{p^i}$都与$1 + x^{p^i}$同余。乘积保持同余关系。
2. 由@prop:bin-expansion得$(1 + x^{p^i})^{n_i} = \sum_{c_i=0}^{n_i}\binom{n_i}{c_i} x^{c_i p^i}$。将$i$的乘积展开，从每个因子中选取一项$c_i$，得到$\prod_i \binom{n_i}{c_i} x^{c_i p^i}$。
3. $(c_0, \dots, c_r)$对应的项是$x^e$的倍数，且$e = \sum_i c_i p^i$。由于$0 \le c_i \le p - 1$，$c_i$是$e$的$p$进制各位数字。由$p$进制表示的唯一性可知，$p$进制各位数字不同的两个数必不相等。
4. 由第3部分可知，右边$x^k$的系数至多来自一种选择，即对所有$i$都有$c_i = k_i$的情况。当所有$i$都满足$k_i \le n_i$时，这种选择存在，其系数为$\prod_i \binom{n_i}{k_i}$。左边的系数为$\binom{n}{k}$，因此两边在模$p$下同余。若某个$k_i > n_i$成立，则没有项产生$x^k$，故$\binom{n}{k} \equiv 0$；这与公式一致，因为$\binom{n_i}{k_i} = 0$。
5. $pn$的$p$进制各位数字是0后接$n$的各位数字，$pk$也是如此。卢卡斯定理给出$\binom{pn}{pk} \equiv \binom{0}{0}\prod_i\binom{n_i}{k_i} \equiv \binom{n}{k} \pmod{p}$。
:::
