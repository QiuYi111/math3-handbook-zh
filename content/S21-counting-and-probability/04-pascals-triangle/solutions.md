---
title: 答案与解法
---

## 自我检测

::: answer chk:pas-rows
1. $\binom{6}{0} = 1$，$\binom{6}{1} = 6$，$\binom{6}{2} = \frac{6 \cdot 5}{2} = 15$，$\binom{6}{3} = \frac{6 \cdot 5 \cdot 4}{6} = 20$，以及由对称性可知第六行是$1, 6, 15, 20, 15, 6, 1$。
2. 第$n$行的第二个数是$\binom{n}{1} = n$，所以它是第12行。它的前三个数是$1, 12, \binom{12}{2} = 66$。
3. $2^9 = 512$.
4. 在第2个和第5个位置，因为$\binom{7}{2} = \binom{7}{5} = 21$。
:::

::: answer chk:pas-rule
1. $\binom{12}{5} = 330 + 462 = 792$.
2. 第11行是$1, 11, 55, 165, 330, 462, 462, 330, 165, 55, 11, 1$。
3. 有 Bo：$\binom{14}{5} = 2002$支队伍。没有 Bo：$\binom{14}{6} = 3003$支队伍。总数是$2002 + 3003 = 5005$。
:::

::: answer chk:pas-paths
1. $\binom{6}{3} = 20$.
2. 它有 4 步 R 和 3 步 U，因此终点为 $(4, 3)$。
3. $\binom{7}{5} = \binom{7}{2} = 21$。在网格上，第$y = 1$行是$1, 2, 3, 4, 5, 6$，第$y = 2$行是$1, 3, 6, 10, 15, 21$。
4. 从$(0, 0)$到$(1, 3)$有$\binom{4}{1} = 4$条路径。从$(1, 3)$到$(4, 4)$有3步R和1步U，所以有$\binom{4}{1} = 4$条路径。总共$4 \cdot 4 = 16$条路径。
:::

::: answer chk:pas-patterns
1. 这些数是$\binom{3}{3}, \binom{4}{3}, \dots, \binom{7}{3}$，所以和是$\binom{8}{4} = 70$。
2. $\binom{1}{1} + \dots + \binom{30}{1} = \binom{31}{2} = \frac{31 \cdot 30}{2} = 465$.
3. 从$\binom{2}{2}$到$\binom{9}{2}$的和是$\binom{10}{3} = 120$。缺少的部分是$\binom{2}{2} + \binom{3}{2} + \binom{4}{2} = \binom{5}{3} = 10$。所以答案是$120 - 10 = 110$。
4. $\binom{2}{0} + \binom{3}{1} + \binom{4}{2} + \binom{5}{3} = 1 + 3 + 6 + 10 = 20 = \binom{6}{3}$.
:::

## 练习题

::: solution exr:pas-rows-eight
第8行是$1, 8, 28, 56, 70, 56, 28, 8, 1$。第9行是$1, 9, 36, 84, 126, 126, 84, 36, 9, 1$。
:::

::: solution exr:pas-read
$\binom{7}{3} = 35$，$\binom{8}{2} = 28$，$\binom{9}{8} = 9$和$\binom{6}{6} = 1$。
:::

::: solution exr:pas-rule-use
由帕斯卡法则得 $\binom{16}{7} = \binom{15}{6} + \binom{15}{7} = 5005 + 6435 = 11\,440$。由对称性得 $\binom{16}{9} = \binom{16}{7} = 11\,440$。
:::

::: solution exr:pas-small-grids
到$(6, 1)$的路径有$\binom{7}{6} = 7$条：唯一的一步 U 可以出现在 7 个位置中的任意一个。到$(3, 4)$的路径有$\binom{7}{3} = 35$条。
:::

::: solution exr:pas-sum-rows
$2^{10} = 1024$ 和 $2^{12} = 4096$。
:::

::: solution exr:pas-hockey-check
$1 + 5 + 15 + 35 = 56$，而56在第8行的第5个位置。这四个数是$\binom{4}{4}, \binom{5}{4}, \binom{6}{4}, \binom{7}{4}$。这是@thm:pas-hockey中$k = 4$和$n = 7$的情形。
:::

::: solution exr:pas-through-point
有 $\binom{10}{6} = 210$ 条路径。从 $(0, 0)$ 到 $(3, 2)$ 有 $\binom{5}{3} = 10$ 条路径。从 $(3, 2)$ 到 $(6, 4)$ 有 3 步 R 和 2 步 U，所以有 $\binom{5}{3} = 10$ 条路径。因此有 $10 \cdot 10 = 100$ 条路径经过 $(3, 2)$。
:::

::: solution exr:pas-avoid
一共有$\binom{8}{4} = 70$条路径。经过$(2, 2)$有$\binom{4}{2} \cdot \binom{4}{2} = 36$条路径。所以有$70 - 36 = 34$条路径不经过$(2, 2)$。
:::

::: solution exr:pas-find-n
$\frac{n (n - 1)}{2} = 45$给出$n (n - 1) = 90 = 10 \cdot 9$，所以$n = 10$。又$n (n - 1) = 156 = 13 \cdot 12$，所以$n = 13$。在三角形中，45和78分别在第10行和第13行的第2个位置。
:::

::: solution exr:pas-twice
由帕斯卡法则，$\binom{n}{k} = \binom{n - 1}{k - 1} + \binom{n - 1}{k}$。对每一项再用一次这个法则。这是可以的，因为$1 \le k - 1 \le n - 2$和$1 \le k \le n - 2$：
$$ \binom{n}{k} = \binom{n - 2}{k - 2} + \binom{n - 2}{k - 1} + \binom{n - 2}{k - 1} + \binom{n - 2}{k}. $$
对于$n = 6$和$k = 3$：$\binom{4}{1} + 2 \binom{4}{2} + \binom{4}{3} = 4 + 12 + 4 = 20 = \binom{6}{3}$。
:::

::: solution exr:pas-fifty
$1 + \dots + 50 = \binom{51}{2} = \frac{51 \cdot 50}{2} = 1275$。取$k = 3$和$n = 10$，第二个和是$\binom{11}{4} = 330$。
:::

::: solution exr:pas-space
一条路径是由6个字母组成的字符串，其中包含两个X、两个Y和两个Z，分别代表三个方向的步数。由@thm:pmn-repeats可知，共有$\frac{6!}{2! \, 2! \, 2!} = \frac{720}{8} = 90$条路径。另外，选择X的位置有$\binom{6}{2} = 15$种方法，然后选择Y的位置有$\binom{4}{2} = 6$种方法：$15 \cdot 6 = 90$。
:::

::: hint exr:pas-oranges
将每一层的橙子数量表示为二项式系数。
:::

::: solution exr:pas-oranges
第$m$层有$\binom{m + 1}{2}$个橙子，共$m = 1, \dots, 10$个。由斜杆恒等式，取$k = 2$和$n = 11$，
$$ \binom{2}{2} + \binom{3}{2} + \dots + \binom{11}{2} = \binom{12}{3} = \frac{12 \cdot 11 \cdot 10}{6} = 220. $$
:::

::: hint exr:pas-increase
将@thm:cmb-formula中的两个分数相除。然后比较$n - k + 1$与$k$。
:::

::: solution exr:pas-increase
由@thm:cmb-formula，
$$ \frac{\binom{n}{k}}{\binom{n}{k - 1}} = \frac{n!}{k! \, (n - k)!} \cdot \frac{(k - 1)! \, (n - k + 1)!}{n!} = \frac{(n - k + 1)!}{(n - k)!} \cdot \frac{(k - 1)!}{k!} = \frac{n - k + 1}{k}. $$
当$n - k + 1 > k$时，商大于1，即当$k < \frac{n + 1}{2}$时。此时$\binom{n}{k} > \binom{n}{k - 1}$，这一行递增。当$k > \frac{n + 1}{2}$时，商小于1，这一行递减。当$n$为奇数且$k = \frac{n + 1}{2}$时，中间两个数相等。
:::

::: hint exr:pas-squares
在（b）中，将（a）中的方程对$m = 2, \dots, n$相加，并单独处理$1^2 = 1$。
:::

::: solution exr:pas-squares
(a) $2 \binom{m}{2} + \binom{m}{1} = m (m - 1) + m = m^2$.

（b）将（a）中的方程对$m = 2, \dots, n$相加，再加上$1^2 = 1$：
$$ 1^2 + 2^2 + \dots + n^2 = 1 + 2 \Bigl(\binom{2}{2} + \dots + \binom{n}{2}\Bigr) + \Bigl(\binom{2}{1} + \dots + \binom{n}{1}\Bigr). $$
由斜杆恒等式，第一个和是$\binom{n + 1}{3}$。又有$1 + \binom{2}{1} + \dots + \binom{n}{1} = \binom{n + 1}{2}$。所以和是$2 \binom{n + 1}{3} + \binom{n + 1}{2}$。利用公式，
$$ 2 \cdot \frac{(n + 1) n (n - 1)}{6} + \frac{(n + 1) n}{2} = \frac{n (n + 1)}{6} \bigl(2 (n - 1) + 3\bigr) = \frac{n (n + 1) (2n + 1)}{6}. $$

(c) $2 \binom{11}{3} + \binom{11}{2} = 2 \cdot 165 + 55 = 385$.
:::

::: hint exr:pas-fibonacci
在（b）中，当$i < 0$或$i > m$时，令$\binom{m}{i} = 0$。验证此时对所有整数$i$和所有$m \ge 1$，帕斯卡法则都成立。将这个法则用于$f(n)$的每一项。
:::

::: solution exr:pas-fibonacci
(a) $f(0) = 1$, $f(1) = 1$, $f(2) = 1 + 1 = 2$, $f(3) = 1 + 2 = 3$, $f(4) = 5$, $f(5) = 1 + 4 + 3 = 8$, $f(6) = 1 + 5 + 6 + 1 = 13$.

(b) 当$i < 0$或$i > m$时，设$\binom{m}{i} = 0$。那么，对于所有整数$i$和$m \ge 1$，帕斯卡法则$\binom{m}{i} = \binom{m - 1}{i - 1} + \binom{m - 1}{i}$都成立：当$i = 0$时，它表示$1 = 0 + 1$；当$i = m$时，它表示$1 = 1 + 0$；当$i < 0$或$i > m$时，它表示$0 = 0 + 0$。有了这一规定，$f(n)$就是$\binom{n - j}{j}$对$j = 0, 1, \dots, n - 1$求和的结果，因为每个新增的项都满足$j > n - j$，且为 0。对每一项应用该法则：
$$ f(n) = \sum_{j = 0}^{n - 1} \binom{n - 1 - j}{j} + \sum_{j = 0}^{n - 1} \binom{n - 1 - j}{j - 1}. $$
第一个和是$f(n - 1)$。第二个和中，$j = 0$这一项为 0。令$i = j - 1$：第二个和就是$\binom{n - 2 - i}{i}$对$i = 0, \dots, n - 2$求和，即$f(n - 2)$。所以$f(n) = f(n - 1) + f(n - 2)$。
:::

::: hint exr:pas-squares-sum
经过$n$步后，一条路径位于点$(k, n - k)$。用乘法原理计算经过该点的路径数。
:::

::: solution exr:pas-squares-sum
由@thm:pas-paths可知，从$(0, 0)$到$(n, n)$共有$\binom{2n}{n}$条格点路径。每条路径有$2n$步。走完前$n$步后，路径落在直线$x + y = n$上，正好经过一个点$(k, n - k)$；这个点满足$0 \le k \le n$。因此，我们按$k$给路径分类。

从$(0, 0)$到$(k, n - k)$有$\binom{n}{k}$条路径。从$(k, n - k)$到$(n, n)$一条路径包含$n - k$步R和$k$步U，因此有$\binom{n}{n - k} = \binom{n}{k}$条路径。根据乘法原理，有$\binom{n}{k}^2$条路径经过$(k, n - k)$。根据加法原理，对$k = 0, \dots, n$的这些数值求和得到$\binom{2n}{n}$。例如，对于$n = 3$：$1 + 9 + 9 + 1 = 20 = \binom{6}{3}$。
:::
