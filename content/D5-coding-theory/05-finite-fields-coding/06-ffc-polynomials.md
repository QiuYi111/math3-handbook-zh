---
title: 实际中的多项式
---

第7和第8章的解码器需要欧几里得算法、插值以及$\mathbb{F}_q$上的根的计算。

## 用次数的欧几里得算法

设 $a, b \in \mathbb{F}_q[x]$与$b \ne 0$。从 $r_0 = a$、$s_0 = 1$、$t_0 = 0$及 $r_1 = b$、$s_1 = 0$、$t_1 = 1$开始。当 $r_i \ne 0$成立时，用带余除法（@thm:pring-division），并将相同的商用于所有三列：
$$ r_{i-1} = Q_i r_i + r_{i+1} , \qquad s_{i+1} = s_{i-1} - Q_i s_i , \qquad t_{i+1} = t_{i-1} - Q_i t_i . $$ {#eq:ffc-euclid}
这里 $r_{i+1} = 0$ 或 $\deg r_{i+1} < \deg r_i$。算法以 $r_{h+1} = 0$ 结束，对应某个 $h \ge 1$，而 $r_h$ 是最大公约数（@prop:ufd-euclid-gcd）。

::: algorithm alg:ffc-poly (除法与欧几里得算法)
1. $a$除以$b \ne 0$：$r \leftarrow a$, $Q \leftarrow 0$
2. | 而当$r \ne 0$和$\deg r \ge \deg b$成立时：用去除$r$首项的倍数$c x^e b$相减，并将$c x^e$加到$Q$上
3. | 返回 $Q$ 和 $r$
4. 欧几里得：写出第$(a, 1, 0)$行和第$(b, 0, 1)$行
5. | 最后一行$(r, s, t)$满足$r \ne 0$：将其前面的数字$r$除以$r$，再附上它前面的那一行减去$Q$乘最后一行
6. | 返回行
:::

::: lean alg:ffc-poly
:::

::: proposition prop:ffc-euclid-degrees (欧几里得算法中的次数) {lean="none: an invariant of the steps of the extended Euclidean algorithm for the degrees of the cofactors; Mathlib has no such statement"}
设 $b \ne 0$。则 $r_i = s_i a + t_i b$ 对于 $0 \le i \le h + 1$ 成立。若也满足 $a \ne 0$ 和 $\deg a \ge \deg b$，则
$$ \deg t_i + \deg r_{i-1} = \deg a \qquad \text{for } 1 \le i \le h + 1 . $$
:::

::: proof
第一个结论对$i = 0, 1$成立，@eq:ffc-euclid把结论从$i - 1$和$i$递推到$i + 1$。

第二项中，$i = 1$显然成立，因为$t_1 = 1$且$r_0 = a$。比较除法中的首项可得$\deg Q_i = \deg r_{i-1} - \deg r_i$。我们断言$\deg t_{i+1} = \deg t_i + \deg Q_i$对$1 \le i \le h$成立。当$i = 1$时，此式成立，因为$t_2 = -Q_1$。设$i \ge 2$。则$\deg Q_i \ge 1$，由归纳法得$\deg t_{i-1} \le \deg t_i$。因此$Q_i t_i$的次数大于$t_{i-1}$，它给出了$t_{i+1}$的次数。故$\deg t_{i+1} + \deg r_i = \deg t_i + \deg r_{i-1}$，且所有这些和都等于$\deg a$。
:::

若$\deg b > \deg a$且$a \ne 0$，则第一步只交换$a$与$b$。于是$t_2 = 0$，等式对$i = 2$不成立。

中途停止时，算法给出$r_i \equiv t_i b \pmod a$，其中$r_i$与$t_i$的次数都小。第八章以这种方式解码。

::: example ex:ffc-euclid (字节的逆)
让$a = x^8 + x^4 + x^3 + x + 1$和$b = x^6 + x^4 + x + 1$除以$\mathbb{F}_2$，得到字节$\texttt{53}$。各行是

| $i$ | $r_i$ | $t_i$ |
| --- | --- | --- |
| 0 | $x^8 + x^4 + x^3 + x + 1$ | $0$ |
| 1 | $x^6 + x^4 + x + 1$ | $1$ |
| 2 | $x^2$ | $x^2 + 1$ |
| 3 | $x + 1$ | $x^6 + x^2 + 1$ |
| 4 | $1$ | $x^7 + x^6 + x^3 + x$ |
| 5 | $0$ | $x^8 + x^4 + x^3 + x + 1$ |

第4行说明了$t_4 b \equiv 1 \pmod a$。因此，$\texttt{53}$在AES域中的逆元是$\texttt{CA}$。@fig:ffc-euclid展示了次数。
:::

::: figure fig:ffc-euclid {fig=d5-ffc-euclid width=0.9}
@ex:ffc-euclid中各行的次数。在第$i$行，$t_i$的条形与$r_{i-1}$的条形合起来长度为8，即$a$的次数。
:::

## 插值

设$x_1, \dots, x_n$为$\mathbb{F}_q$中互不相同的元素，且$y_1, \dots, y_n \in \mathbb{F}_q$。由@prop:dual-lagrange，存在唯一的次数小于$n$的多项式，其在$x_i$处的值为$y_i$。在拉格朗日基下，该多项式为
$$ \sum_{i=1}^{n} \frac{y_i}{P_i(x_i)}\, P_i , \qquad P_i = \prod_{j \ne i} (x - x_j) . $$ {#eq:ffc-interpolation}

函数`Interpolate`先计算$P = \prod_j (x - x_j)$，约需$n^2/2$次乘法。然后对每个$P_i = P/(x - x_i)$，计算它在$x_i$处的值以及它在和中的部分，各约需$n$次乘法。总计需$O(n^2)$次运算。

## 根

解码器找出一个多项式，其根对应错误的位置。在小域中，它尝试所有元素。

::: algorithm alg:ffc-roots (查恩搜索)
1. 输入：$f = f_0 + f_1 x + \dots + f_d x^d \ne 0$（系数在$\mathbb{F}_q$中），以及$\mathbb{F}_q^\times$的一个生成元$g$
2. $w_i \leftarrow f_i$ 用于 $i = 0, \dots, d$
3. 对于$k = 0, \dots, q - 2$：
4. | 若 $w_0 + w_1 + \dots + w_d = 0$：输出根 $g^k$
5. | $w_i \leftarrow w_i g^i$ 用于 $i = 1, \dots, d$
:::

::: lean alg:ffc-roots
:::

这就是**Chien 搜索**。在第$k$步，$w_i = f_i g^{ik}$，所以和为$f(g^k)$。每个元素需$d$次乘法和$d$次加法，与霍纳法则相同。其优势在硬件上，因为单元$i$总是乘以同一个常数$g^i$。该搜索不检验元素 0；而 0 是根当且仅当$f_0 = 0$。

::: example ex:ffc-chien (含16个元素的域中的三个根)
令 $f = x^3 + x^2 + \alpha^{12} x + \alpha^5$ 位于 $\mathbb{F}_{16}$ 上。搜索找到根 $\alpha^2$、$\alpha^7$ 和 $\alpha^{11}$（@fig:ffc-chien）。
:::

::: figure fig:ffc-chien {fig=d5-ffc-chien width=1}
@ex:ffc-chien中多项式在$k = 0, \dots, 14$处的值$f(\alpha^k)$。高度是该值的对数，值为 0 的点落在最低的线上。图中标出了三个根。
:::

对于一个大域，还有第二种方法。由@prop:ffld-roots-xq可知，$x^q - x$是$x - a$在所有$a \in \mathbb{F}_q$上的乘积。因此，$\gcd(f, x^q - x)$是$x - a$在$f$在$\mathbb{F}_q$中的不同根上的乘积。通过重复平方可求得$x^q \bmod f$，如@prop:ffld-rabin所示。gcd的次数等于根的个数。伯尔克帕姆[@berlekamp1967]将$f$完全分解。

## 更快的乘积 {#sec:ffc-link-d12 link=D12}

逐项相乘时，两个次数小于$n$的多项式的乘积在域中最多需$n^2$次乘法。D12将介绍快速傅里叶变换，它所需的乘法要少得多。

::: check chk:ffc-polynomials
1. 欧几里得算法用于次数为10的$a$和次数为8的$b$，而$r_3$的次数为4。$t_4$的次数是多少？
2. 对$f \ne 0$，何时有$\gcd(f, x^q - x) = 1$？
:::
