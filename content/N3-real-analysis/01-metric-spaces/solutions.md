---
title: 答案与解法
---

## 自我检测

::: answer chk:ms-distances
1. 差值是$(3, -4)$，所以$d_1 = 7$、$d_2 = 5$和$d_\infty = 4$。
2. 方程$|x_1| + |x_2| = \max(|x_1|, |x_2|)$恰好当$|x_1|$和$|x_2|$中较小的那个为0时成立。因此，这些点就是两条坐标轴上的点。
3. 取$(0, 0)$和$(1, 1)$时：$d_\infty = 1$，$d_2 = \sqrt 2$，$d_1 = 2$和$2 d_\infty = 2$，以及$1 \le \sqrt 2 \le 2 \le 2$。一般地，$d_1 = 2 d_\infty$恰好当$|x_1 - y_1| = |x_2 - y_2|$时成立，也就是当从$x$到$y$的线段与一条对角线平行时。
:::

::: answer chk:ms-metric-spaces
1. 它不是度量：$d(0, 2) = 4$，而$d(0, 1) + d(1, 2) = 2$。
2. 两点的点积为 0，因此大圆距离是 $\arccos 0 = \pi/2$。弦的长度是 $\sqrt{1 + 1} = \sqrt 2 \approx 1.414$，小于 $\pi/2 \approx 1.571$。
3. 子空间度量是$Y$上的离散度量：$Y$中两个不同的点之间的距离为1。
:::

::: answer chk:ms-function-spaces
1. $x_k - y_k = \tfrac1k - \tfrac{1}{k+1} = \tfrac{1}{k(k+1)}$，在$k = 1$处最大，因此$d_\infty(x, y) = \tfrac12$。部分和逐项相消，得到$1 - \tfrac{1}{N+1}$，所以总和为1。这不是$\ell^1$上的距离，因为$x$和$y$不在$\ell^1$中：调和级数发散。
2. 在$[0, 1]$上$f - g = x - x^2 \ge 0$，最大值$\tfrac14$在$x = \tfrac12$处取得。因此$d_\infty(f, g) = \tfrac14$和$d_1(f, g) = \int_0^1 (x - x^2) \, dx = \tfrac12 - \tfrac13 = \tfrac16$。
3. $\sum_k (1/\sqrt k)^2 = \sum_k 1/k$发散，因此这个数列不在$\ell^2$中。它以1为界，所以它在$\ell^\infty$中。
:::

::: answer chk:ms-hamming
1. 单词在第1、2和4个位置不同，所以$d_H = 3$。编辑距离是2：删除第一个字母得到$\mathtt{0110}$，然后在末尾添加$\mathtt{0}$。一次编辑不够：插入或删除会改变长度，而一次替换只会改变一个位置。
2. 这张表格每行对应$\mathtt{abc}$的一个开头，每列对应$\mathtt{ca}$的一个开头：

| | $\varnothing$ | c | a |
| --- | --- | --- | --- |
| $\varnothing$ | 0 | 1 | 2 |
| a | 1 | 1 | 1 |
| b | 2 | 2 | 2 |
| c | 3 | 2 | 3 |

所以 $d_E(\mathtt{abc}, \mathtt{ca}) = 3$。

3. 取$n = 5$和$e = 1$，这个界给出$6|C| \le 32$，所以$|C| \le 5$。码$\{\mathtt{00000}, \mathtt{11111}\}$的最小距离为$5 \ge 3$，因此能纠正一个错误。
:::

::: answer chk:ms-p-adic
1. $360 = 2^3 \cdot 3^2 \cdot 5$，所以 $|360|_2 = \tfrac18$，$|360|_3 = \tfrac19$，$|360|_5 = \tfrac15$和 $|360|_7 = 1$。
2. $\tfrac12 - 5 = -\tfrac92$和$\tfrac12 - \tfrac1{11} = \tfrac{9}{22}$，所以两个3进距离都是$\tfrac19$。
3. 球是所有满足$x$的整数集合，其中$9$整除$x - 4$。在$-10$与$10$之间，这些数是$-5$和$4$。
:::

::: answer chk:ms-balls
1. 球是满足$|\arctan x| < 1$的$x$组成的集合，即开区间$(-\tan 1, \tan 1) \approx (-1.557, 1.557)$。
2. 三点之间的距离分别是$3$、$4$，以及$(3, 0)$与$(0, 4)$之间的距离，该距离对$d_1$是7，对$d_2$是5，对$d_\infty$是4。因此，直径分别为7、5和4。
3. 对每个满足$\lVert a \rVert \le 1$的点$a$，由@prop:ms-reverse-triangle有$\lVert (3, 4) - a \rVert \ge 5 - \lVert a \rVert \ge 4$，等号在$a = (\tfrac35, \tfrac45)$处成立。这个点在圆上，也在圆盘里，所以两个距离都是4。
:::

::: answer chk:ms-isometries
1. 不是：$|2x - 2y| = 2|x - y|$。第二个映射也不是等距嵌入，因为它不是单射：$0$和$2\pi$的像相同。
2. 两个因子中的距离是$a = 3$和$b = d_H(\mathtt{000}, \mathtt{110}) = 2$。因此$d_1 = 5$，$d_2 = \sqrt{13}$和$d_\infty = 3$。
3. 由@eq:ms-plane-comparison，$d_2 \le d_1$，所以$c = 1$成立。由@lem:ms-cauchy-schwarz-sums，$|s| + |t| \le \sqrt 2 \sqrt{s^2 + t^2}$，所以$C = \sqrt 2$成立。对点$(0, 0)$和$(1, 1)$，$d_1 = 2 = \sqrt 2 \, d_2$，因此不存在更小的$C$。
:::

## 练习题

::: solution exr:ms-axioms-practice
1. 一个度量，由@ex:ms-metric-from-injection可知，因为$x \mapsto x^3$是单射的。
2. 不是度量：$d(1, \tfrac12) = 0$，但$1 \ne \tfrac12$。对称性也不成立：$d(1, 0) = 1$，而$d(0, 1) = 2$。
3. 是度量。正定性和对称性直接成立。对三角不等式，当$a, b \ge 0$时$\sqrt{a + b} \le \sqrt a + \sqrt b$，因为右边的平方是$a + b + 2\sqrt{ab}$。所以$\sqrt{|x - z|} \le \sqrt{|x - y| + |y - z|} \le \sqrt{|x - y|} + \sqrt{|y - z|}$。
4. 不是度量：对两个不同的点有$d((0, 0), (0, 1)) = 0$。
5. 由@ex:ms-metric-from-injection可知是度量，因为$|\log(x/y)| = |\log x - \log y|$，且$\log$是单射。
:::

::: solution exr:ms-sequence-distances
1. $d_1(x, 0) = \sum_{k \ge 1} 2^{1-k} = 2$，$d_2(x, 0) = (\sum_k 4^{1-k})^{1/2} = (4/3)^{1/2} = 2/\sqrt 3$，和$d_\infty(x, 0) = 1$。
2. $x_k - z_k$在$k$为奇数时是 0，在$k$为偶数时是$2^{2-k}$，所以这些差依次是$1, \tfrac14, \tfrac1{16}, \dots$，出现在位置$2, 4, 6, \dots$。因此，$d_1(x, z) = \tfrac43$、$d_2(x, z) = (\tfrac{16}{15})^{1/2} = 4/\sqrt{15}$和$d_\infty(x, z) = 1$。
3. $1/k$位于$\ell^2$和$\ell^\infty$之中，但不在$\ell^1$中。$(-1)^k$仅位于$\ell^\infty$中。$1/k^2$位于三者之中。
:::

::: solution exr:ms-hamming-practice
1. 前两个词在第2、3、6和7位不同，所以距离是4。$\mathtt{GATTACA}$和$\mathtt{GACTATA}$在第3和6位不同，所以距离是2。
2. 更改三个位置中的两个：$\mathtt{011}$、$\mathtt{110}$和$\mathtt{000}$。
3. $\binom40 + \binom41 + \binom42 = 1 + 4 + 6 = 11$.
4. $u \oplus v$的第$i$位恰好在$u_i \ne v_i$时为1，所以$u \oplus v$中为1的位置正是$d_H$所计数的位置。
:::

::: solution exr:ms-p-adic-practice
1. $\tfrac{3}{40} = \tfrac{3}{2^3 \cdot 5}$，所以这些值是$8$、$\tfrac13$、$5$和$1$。与$\tfrac{3}{40}$的乘积是$8 \cdot \tfrac13 \cdot 5 \cdot \tfrac{3}{40} = 1$。
2. $2^{10} - 1 = 1023 = 3 \cdot 11 \cdot 31$. 所以 $|1023|_2 = 1$、$|1023|_3 = \tfrac13$ 和 $|1023|_{11} = \tfrac1{11}$。
3. 该条件表示$25$整除$x - 1$：这些整数是$1$、$26$、$51$和$76$。
4. 对于$n \ne 0$，$v_p(n) \ge 0$是$p$在$n$中的指数，所以$|n|_p = p^{-v_p(n)} \le 1$；且$|0|_p = 0$。
:::

::: solution exr:ms-truncated-metric
1. 如果$d(x, y) \ge 1$或$d(y, z) \ge 1$，三角不等式右边至少为$1 \ge d'(x, z)$。否则它为$d(x, y) + d(y, z) \ge d(x, z) \ge d'(x, z)$。
2. $\varphi(t) = t/(1 + t) = 1 - 1/(1 + t)$增长，因此$\varphi(d(x, z)) \le \varphi(d(x, y) + d(y, z))$，和
$$ \frac{a + b}{1 + a + b} = \frac{a}{1 + a + b} + \frac{b}{1 + a + b} \le \frac{a}{1 + a} + \frac{b}{1 + b} . $$
3. 两个指标都不超过1。对于$r \le 1$，$\min(d, 1) < r$恰好当$d < r$时成立。对于$r < 1$，$d/(1 + d) < r$恰好当$d < r/(1 - r)$时成立。
4. $|x - y| \le C \min(|x - y|, 1)$对$|x - y| > C$不成立。
:::

::: solution exr:ms-quadrilateral
1. 由三角不等式可知，$d(x, y) \le d(x, x') + d(x', y') + d(y', y)$，因此 $d(x, y) - d(x', y') \le d(x, x') + d(y, y')$。交换$(x, y)$与$(x', y')$的角色可得$d(x', y') - d(x, y)$的界。
2. 对于$n = 1$，无需证明。若不等式对$n$个点（从$x_0$算起）成立，则由三角不等式有$d(x_0, x_{n+1}) \le d(x_0, x_n) + d(x_n, x_{n+1})$，而归纳假设给出$d(x_0, x_n)$的界。
3. 将$x' = x$和$y' = z$放入第一部分，并重新命名：$|d(x, y) - d(x, z)| \le d(y, z)$。
:::

::: solution exr:ms-ball-diameters
1. 记$d_1$、$d_2$和$d_\infty$的闭单位球分别为$D$、$E$和$S$。

| 球 | $d_1$ | $d_2$ | $d_\infty$ |
| --- | --- | --- | --- |
| $D$ | 2 | 2 | 2 |
| $E$ | $2\sqrt2$ | 2 | 2 |
| $S$ | 4 | $2\sqrt2$ | 2 |

这些值通过$(\pm 1, 0)$在$D$处取得，通过$\pm(1/\sqrt2, 1/\sqrt2)$和$(\pm 1, 0)$在$E$处取得，通过$\pm(1, 1)$在$S$处取得；@eq:ms-plane-comparison给出了上界。

2. $d(y, z) \le d(y, x) + d(x, z) \le 2r$.
3. 序列$\pm(r, 0, 0, \dots)$的距离为$2r$。在子空间$\{0, 5\}$中，属于$\mathbb{R}$的，$\overline{B}(0, 1) = \{0\}$。
:::

::: solution exr:ms-railway
1. 在通过$P$的同一条线上，$d(x, y) = \lVert x - y \rVert \le \lVert x \rVert + \lVert y \rVert$。否则$d(x, y) = \lVert x \rVert + \lVert y \rVert \ge \lVert x - y \rVert$。
2. 第一部分给出正性，对称性显然成立。若$P$、$x$和$z$共线，则$d(x, z) = \lVert x - z \rVert \le \lVert x - y \rVert + \lVert y - z \rVert \le d(x, y) + d(y, z)$。否则，$d(x, z) = \lVert x \rVert + \lVert z \rVert$。对于$y = P$，右边相同。对于$y \ne P$，$y$位于两条直线之一上，设为过$x$的直线。则$d(x, y) = \lVert x \rVert + \lVert y \rVert$和$d(y, z) \ge \lVert z \rVert - \lVert y \rVert$。
3. 一个点 $y$ 不在过 $P$ 和 $x$ 的直线上时，当且仅当 $\lVert y \rVert < r - \lVert x \rVert$ 属于 $B(x, r)$。对于 $r \le \lVert x \rVert$，球是以 $x$ 为圆心、长度为 $2r$ 的开线段；对于 $r > \lVert x \rVert$，球是这条线段以及以 $P$ 为圆心、半径为 $r - \lVert x \rVert$ 的开圆盘。球 $B(P, r)$ 是欧几里得圆盘。
:::

::: solution exr:ms-chord-arc
1. $\lVert u - w \rVert^2 = \lVert u \rVert^2 - 2 u \cdot w + \lVert w \rVert^2 = 2 - 2\cos\theta = 4 \sin^2(\theta/2)$，以及$\sin(\theta/2) \ge 0$用于$\theta \in [0, \pi]$。
2. 对于$0 \le t \le \pi/2$、$\tfrac{2}{\pi} t \le \sin t \le t$：正弦函数在此处是凹的，因此其图像位于从$(0, 0)$到$(\pi/2, 1)$的弦的上方，且位于0点处的切线之下。代入$t = \theta/2$，并乘以2。
3. 反向点 $u$ 和 $-u$ 给出最大值：大圆距离的直径为 $\pi$，弦长为 2。
:::

::: solution exr:ms-isometry-practice
1. 双射 $f$ 满足 $f(x) = f(y)$ 当且仅当 $x = y$，因此对于离散度量，有 $d(f(x), f(y)) = d(x, y)$，且 $f$ 是满射。
2. 等距嵌入是单射，而有限集到自身的单射映射必是满射。
3. 位置的一个排列把$u$和$v$不同的位置移到像中不同的位置，因此不同位置的个数不变。在固定的一组位置上翻转比特，会同时改变两个词在这些位置上的取值的比特，因此相同的位置不变。对于$n = 2$，有2个排列和4组位置，这8个复合映射互不相同。它们就是以$\mathtt{00}$、$\mathtt{10}$、$\mathtt{11}$和$\mathtt{01}$为顶点的正方形的8种对称。
:::

::: solution exr:ms-edit-compute
1. 程序打印$d_E(\mathtt{intention}, \mathtt{execution}) = 5$和$d_E(\mathtt{sunday}, \mathtt{saturday}) = 3$。
2. 在$(i, j)$处，若@eq:ms-edit-recursion的第一项给出最小值，则转至$(i - 1, j - 1)$，并在$a_i \ne b_j$时记录一次替换；否则，删除一个字符并转至$(i - 1, j)$，或插入一个字符并转至$(i, j - 1)$。最后将列表反转。按这一测试顺序，程序对第一对找到五次替换，即$\mathtt{inten} \to \mathtt{execu}$；对第二对，在$\mathtt{s}$后插入$\mathtt{a}$和$\mathtt{t}$，并进行替换$\mathtt{n} \to \mathtt{r}$。
3. 第$i$行只需第$i - 1$行，因此两个长度为$n + 1$的数组就够了。第2部分的回溯步骤需要整个表格。
:::

::: solution exr:ms-hamming-lean
Mathlib 为每类类型证明了这三个事实，所以它们对词 `Fin n → Bool` 成立：

```lean
example (n : ℕ) (x y z : Fin n → Bool) :
    hammingDist x z ≤ hammingDist x y + hammingDist y z :=
  hammingDist_triangle x y z

example (n : ℕ) (x y : Fin n → Bool) :
    hammingDist x y = hammingDist y x :=
  hammingDist_comm x y

example (n : ℕ) (x : Fin n → Bool) : hammingDist x x = 0 :=
  hammingDist_self x
```
:::

::: hint exr:ms-lp-spaces
1. 对于$b > 0$，函数$g(a) = a^p/p + b^q/q - ab$有$g'(a) = a^{p-1} - b$，所以最小值在$a_0 = b^{1/(p-1)}$处取到。在该点$a_0^p = a_0 b = b^q$，因此$g(a_0) = b^q(\tfrac1p + \tfrac1q - 1) = 0$。
2. 两边都乘以相同的因子缩放，因此可设$\lVert x \rVert_p = \lVert y \rVert_q = 1$。第1部分给出$\sum_k |x_k y_k| \le \tfrac1p + \tfrac1q = 1$。
3. 记$S_N = \sum_{k \le N} |x_k + y_k|^p$并取$(p - 1)q = p$，第2部分给出$S_N \le (\lVert x \rVert_p + \lVert y \rVert_p) S_N^{1/q}$。两边除以$S_N^{1/q}$，并令$N \to \infty$。
4. 对$x - y$和$y - z$应用第3部分。
5. 对于$\lVert x \rVert_p = 1$，每个$|x_k| \le 1$，所以$|x_k|^r \le |x_k|^p$，从而$\sum_k |x_k|^r \le 1$。
:::

::: hint exr:ms-sequence-ultrametric
1. 设$m$和$m'$分别是$x, y$和$y, z$首次不同的位置。在位置$\min(m, m')$之前，三个序列都相同，因此$d(x, z) \le 2^{-\min(m, m')} = \max(d(x, y), d(y, z))$。
2. $d(x, y) \le 2^{-m}$表示$x$与$y$在位置$m$之前没有不同，所以前$m - 1$项相同。第$m$项把球分成两个半径为$2^{-m-1}$的球。
3. 若$m$是首个不同的位置，则$f(x) - f(y) = \pm 2 \cdot 3^{-m} + \sum_{k > m} 2(x_k - y_k) 3^{-k}$，且和的绝对值至多为$3^{-m}$。
4. 两个不同的 0-1 序列在某处相差 1，且在每处的差值最多为 1。
:::

::: hint exr:ms-indel-distance
1. 在最短的编辑列表中，插入的字母以后不会被删除。$s$中从未被删除的字母构成一个长度为$\ell \le L$的公共子序列，而列表中有$(m - \ell) + (n - \ell)$次编辑。反之，保留一个最长公共子序列，删除和插入其余的字母。
2. 依照@thm:ms-edit-distance的证明。
3. 替换是一种删除和一种插入。对于$\mathtt{a}$和$\mathtt{b}$，$d_E = 1$和$d_{ID} = 2$。
4. 若$a_i = b_j$，则$D(i, j) = D(i - 1, j - 1)$；否则$\min(D(i - 1, j), D(i, j - 1)) + 1$。对于$\mathtt{flaw}$和$\mathtt{lawn}$，$L = 3$且$d_{ID} = 2$。
:::

::: solution exr:ms-hamming-perfect
1. $x_1$只出现在$s_1$中，$x_2$只出现在$s_2$中，$x_4$只出现在$s_3$中，因此这些方程依此由$x_3$、$x_5$、$x_6$和$x_7$确定它们。
2. $c \oplus c'$的每个分量$s_j$等于$c$和$c'$的对应分量之和模2。由@exr:ms-hamming-practice，$d_H(c, c')$是$c \oplus c'$中1的个数，而$d_H(c, \mathtt{0000000})$是$c$中1的个数。
3. 若只有一个1在位置$i$，则得$s_1 + 2s_2 + 4s_3 = i \ne 0$。若位置$i \ne j$处有1，则得$i$和$j$的二进制数字模2相加，结果不为零。词$\mathtt{1110000}$属于$C$。
4. 由$16 \cdot (1 + 7) = 2^7$，这16个互不相交的集合$S_c$共有128个词。
5. 翻转位置 $i$，就是把$i$的二进制数字加到$(s_1, s_2, s_3)$上。对于 $\mathtt{1111010}$，$(s_1, s_2, s_3) = (0, 1, 0)$，所以 $i = 2$，码字为 $\mathtt{1011010}$。
:::

::: hint exr:ms-kuratowski
1. 由@prop:ms-reverse-triangle得$|d(z, x) - d(z, a)| \le d(x, a)$。
2. $|f_x(z) - f_y(z)| = |d(z, x) - d(z, y)| \le d(x, y)$，在$z = y$处取等。
3. 第1部分和第2部分。
4. 同样的论证，但不使用$a$。
5. 对于$X = \{x_1, \dots, x_n\}$，$B(X)$是$\mathbb{R}^n$配上度量$d_\infty$，而第4部分把$x$送到$(d(x_1, x), \dots, d(x_n, x))$。
:::

::: hint exr:ms-ostrowski
1. 由$\lVert 1 \rVert^2 = \lVert 1 \rVert \ne 0$得$\lVert 1 \rVert = 1$和$\lVert -1 \rVert^2 = \lVert 1 \rVert$。由三角不等式得$\lVert n \rVert \le n \lVert 1 \rVert$，从而$\lVert a/b \rVert = \lVert a \rVert / \lVert b \rVert$。
2. 把$m^k = \sum_{i=0}^{L} a_i n^i$写成数字为$0 \le a_i < n$和$n^L \le m^k$的形式，于是$L \le k \log m / \log n$。然后$\lVert m \rVert^k \le \sum_i \lVert a_i \rVert \lVert n \rVert^i \le (L + 1)\, n \max(1, \lVert n \rVert)^L$。$(1 + k \log m / \log n)\, n$的$k$次方根趋于1。
3. 对$m = n_0$应用第2部分得$1 < \lVert n_0 \rVert \le \max(1, \lVert n \rVert)^{\log n_0 / \log n}$，所以$\lVert n \rVert > 1$。再由第2部分得$\lVert m \rVert^{1/\log m} \le \lVert n \rVert^{1/\log n}$，交换$m$和$n$得等号。记这个公共值为$e^\alpha$，其中$\alpha > 0$，所以$\lVert n \rVert = n^\alpha$。于是$2^\alpha = \lVert 1 + 1 \rVert \le 2$。
4. 由$\lVert x + y \rVert^k \le \sum_{i=0}^{k} \lVert \tbinom{k}{i} \rVert \lVert x \rVert^i \lVert y \rVert^{k-i} \le (k + 1) \max(\lVert x \rVert, \lVert y \rVert)^k$，取$k$次方根并令$k \to \infty$。满足$\lVert n \rVert < 1$的整数对加法和乘整数封闭，并且含非零整数，否则绝对值是平凡的。所以它们是最小正成员$p$的倍数。若$p = ab$且$1 < a, b < p$，则$\lVert a \rVert = \lVert b \rVert = 1$且$\lVert p \rVert = 1$，这不可能；所以$p$是素数。写成$n = p^k m$，其中$p \nmid m$：那么$\lVert m \rVert = 1$且$\lVert n \rVert = \lVert p \rVert^k = |n|_p^\alpha$。
:::
