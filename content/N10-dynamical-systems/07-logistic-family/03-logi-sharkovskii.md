---
title: 沙科夫斯基定理
---

逻辑斯蒂族的周期以一种奇特的顺序出现。周期$1, 2, 4, 8, \ldots$首先在级联中出现，只有在超过$\mu_\infty$之后，其他周期才依次出现，而周期$3$最后出现在$1 + \sqrt8$处。沙科夫斯基于1964年发现，这并非逻辑斯蒂族的偶然现象。对于任意一个区间上的连续映射，某些周期会迫使其他周期出现，且这种“迫使”遵循正整数的一个固定顺序@sharkovskii1964。该证明所使用的工具是介值定理，应用于相互覆盖的区间。

## 鲨科夫斯基序

::: definition def:logi-sharkovskii-order (鲨科夫斯基序)
正整数上的**Sharkovskii序**$\triangleright$先列出从$3$开始的奇数，再列出它们的2倍，再列出它们的$4$倍，依此类推，最后按递减顺序列出$2$的幂：
$$ 3 \triangleright 5 \triangleright 7 \triangleright \cdots \triangleright 2 \cdot 3 \triangleright 2 \cdot 5 \triangleright \cdots \triangleright 2^2 \cdot 3 \triangleright 2^2 \cdot 5 \triangleright \cdots \triangleright 2^3 \triangleright 2^2 \triangleright 2 \triangleright 1 . $$ {#eq:logi-sharkovskii}
:::

每个正整数都可写成$n = 2^a m$的形式，其中$m$是奇数，且恰好出现一次：若$m > 1$，则位于第$a$行；若$m = 1$，则位于$2$的幂的最后一行。在这个顺序中，$3$是第一个数，$1$是最后一个数。不存在最小的$2$的幂：每个$2$的幂前面都有一个更大的幂。@fig:logi-sharkovskii画出了这个顺序。

::: figure fig:logi-sharkovskii {fig=n10-logi-sharkovskii panels=1 width=0.9}
Sharkovskii序@eq:logi-sharkovskii，逐行读：从$3$开始的奇数，它们的2倍，$4$倍的奇数，依此类推，最后按递减顺序列出$2$的幂。区间上连续映射的一个周期，会迫使它后面的每个周期都出现。
:::

::: theorem thm:logi-sharkovskii (沙科夫斯基定理)
设$f$是把区间$I$映到自身的连续映射。若$f$有一个最小周期为$n$的点，且$n \triangleright k$，则$f$有一个最小周期为$k$的点。
:::

因此，$f$的周期构成该顺序的尾部：有某个周期，就有它后面的所有周期。有$2$-循环的映射有不动点，有$4$-循环的映射有$2$-循环，有$3$-循环的映射有各种周期的循环。若映射的某个循环的周期不是$2$的幂，则该映射有无限多种周期的循环。$\mu_\infty$之前的逻辑斯蒂映射只有周期$1, 2, \ldots, 2^n$，即$2^n$的尾部。

## 覆盖彼此的区间

设$f$连续。对于闭有界区间$K$和$L$，若$f(K) \supseteq L$，则称$K$覆盖$L$，记为$K \to L$。一个点视为一个闭区间。

::: proposition prop:logi-covering (覆盖区间)
设$f$是把区间映到自身的连续映射，设$K$和$L$是其中的闭有界区间。

1. 若$K \to K$，则$f$在$K$中有不动点。
2. 若$K \to L$，则存在一个闭区间$K' \subseteq K$，使得$f(K') = L$。
3. 若$K_0 \to K_1 \to \cdots \to K_{n-1} \to K_0$，则存在点$x \in K_0$，使$f^n(x) = x$，且对$0 \le j < n$，有$f^j(x) \in K_j$成立。
:::

::: proof
1. 设$K = [a, b]$。因为$f(K) \supseteq K$，存在$u, v \in K$，使$f(u) = a \le u$且$f(v) = b \ge v$。函数$f(x) - x$在$u$处$\le 0$，在$v$处$\ge 0$，所以由@thm:intermediate-value可知，它在这两点之间等于零。

2. 设$L = [c, d]$，满足$c < d$；对于一个点，此结论显然成立。选取$u, v \in K$，满足$f(u) = c$和$f(v) = d$，并假设$u < v$；情形$u > v$是镜像情况。设$v'$为最小的$x \in [u, v]$，满足$f(x) = d$，$u'$为最大的$x \in [u, v']$，满足$f(x) = c$。两者均存在，因为这些集合非空且闭合。若某个$x \in (u', v')$具有$f(x) > d$，则$f$会在$u'$与$x$之间取到值$d$，在$v'$之前。若某个$x$具有$f(x) < c$，则$f$会在$x$与$v'$之间取到值$c$，在$u'$之后。因此$f([u', v']) \subseteq [c, d]$，且由@thm:intermediate-value可知等号成立。取$K' = [u', v']$。

3. 倒着推。由第2部分可知，存在闭区间$L_{n-1} \subseteq K_{n-1}$，使$f(L_{n-1}) = K_0$。因为$K_{n-2} \to K_{n-1} \supseteq L_{n-1}$，存在$L_{n-2} \subseteq K_{n-2}$，使$f(L_{n-2}) = L_{n-1}$。继续这样做，得到闭区间$L_j \subseteq K_j$，对$j < n - 1$，有$f(L_j) = L_{j+1}$。于是$f^j(L_0) = L_j \subseteq K_j$且$f^n(L_0) = K_0 \supseteq L_0$。对$f^n$和$L_0$应用第1部分，得到点$x$。
:::

一族有限的区间，在区间之间画上箭头$K \to L$，就构成一个有向图，叫做覆盖图。第3部分把图中的每个闭回路变成周期点。要做的工作是证明该点的最小周期等于回路的长度。

## 周期3推出所有周期

第一个@thm:logi-sharkovskii的例子展示了该方法最简单的形式。

::: theorem thm:logi-period-three (周期3推出所有周期)
设$f$是把区间映到自身的连续映射，且有一个最小周期为$3$的点。则对每个$n \ge 1$，$f$都有最小周期为$n$的点。
:::

::: proof
设$a < b < c$为$3$-循环的点。要么$f(a) = b$、$f(b) = c$和$f(c) = a$，要么$f(a) = c$、$f(c) = b$和$f(b) = a$。第二种情况在变量替换$x \mapsto -x$下转化为第一种情况，因此我们假设第一种情况。设$I = [a, b]$和$J = [b, c]$。由@thm:intermediate-value知，$f(I)$包含$[b, c] = J$，且$f(J)$包含$[a, c] = I \cup J$。所以
$$ I \to J , \qquad J \to I , \qquad J \to J , $$
@fig:logi-covering的覆盖图。回路$J \to J$给出一个不动点。设$n \ge 2$，并考虑回路
$$ I \to J \to J \to \cdots \to J \to I $$
由$n - 1$个$J$组成。由@prop:logi-covering可知，存在$x \in I$，使$f^n(x) = x$，且对$1 \le j \le n - 1$，有$f^j(x) \in J$。假设$x$的最小周期是$k < n$。则$x = f^k(x)$在$J$中，所以$x \in I \cap J = \{ b \}$，而$k = 3$是$b$的最小周期。于是$n \ge 6$，所以$f^2(x) = a$必在$J$中，但它并不在。因此$x$的最小周期是$n$。
:::

::: figure fig:logi-covering {fig=n10-logi-covering panels=2 width=1.0}
$3$-循环的覆盖图。（a）$\mu = 3.8319$处的逻辑斯蒂映射，其中$\frac12$在一个$3$-循环$a < b = \frac12 < c$上，满足$f(a) = b$、$f(b) = c$和$f(c) = a$，虚线是对角线。花括号标出$I = [a, b]$和$J = [b, c]$。（b）覆盖图：$I \to J$、$J \to I$和$J \to J$。它的回路给出各种周期的点。
:::

逻辑斯蒂映射$f_4$有一个$3$-循环。第1章的帐篷映射$T$有$3$-循环$\frac27 \mapsto \frac47 \mapsto \frac67 \mapsto \frac27$，@prop:orb-tent-logistic的共轭把它对应到$f_4$的$3$-循环$\sin^2 \frac{\pi}{7} = 0.1883$、$\sin^2 \frac{2\pi}{7} = 0.6113$、$\sin^2 \frac{3\pi}{7} = 0.9505$。所以$f_4$有各种周期，这和第1章得到的一样。

## Sharkovskii 定理的证明

一般定理需要更繁琐的推理，这里只给出梗概。第1步是对$f$的迭代作计算。

::: lemma lem:logi-iterate-period (迭代的周期)
设$x$在$f$下具有素周期$r$，且设$s \ge 1$。则$x$在$f^s$下具有素周期$r / \gcd(r, s)$。
:::

::: proof
由@lem:orb-prime-period可知，$(f^s)^j(x) = x$成立当且仅当$r$整除$sj$，即当且仅当$r / \gcd(r, s)$整除$j$。
:::

每个循环都迫使出现不动点：若$x_1 < \cdots < x_n$是一个循环，则区间$K = [x_1, x_n]$满足$f(K) \supseteq K$，因此适用@prop:logi-covering。证明的其余部分利用循环中相邻点之间的区间。

::: proof (@thm:logi-sharkovskii的证明概要)
令$m \ge 3$为奇数，且设$f$有一个最小周期为$m$的点。因为更小的周期在序中位置更靠前，我们可以假定$m$是大于$1$的最小奇素周期。设$x_1 < \cdots < x_m$是该周期轨道，考虑$m - 1$个区间$[x_i, x_{i+1}]$的覆盖图。设$j$为满足$f(x_j) > x_j$的最大下标。则$f(x_j) \ge x_{j+1}$，且$f(x_{j+1}) \le x_j$，因此区间$I_1 = [x_j, x_{j+1}]$覆盖自身。可以证明：该图包含一条经过所有区间的环$I_1 \to I_2 \to \cdots \to I_{m-1} \to I_1$，并且$I_{m-1}$覆盖每个满足$j$为奇数的$I_j$；若有更短的环，则会产生小于$m$的奇周期。当$k > m$时，绕环$I_1 \to I_1$转$k - m + 1$圈再经过$I_2, \ldots, I_{m-1}$的环给出素周期$k$。当$k < m$为偶数时，环$I_{m-1} \to I_{m-k} \to I_{m-k+1} \to \cdots \to I_{m-1}$给出素周期$k$。与@thm:logi-period-three的证明一样，关键是要说明：由环得到的周期点，其素周期等于环的长度。

$2$的幂。用覆盖图作类似的论证可知：一个素周期为$n \ge 2$的周期轨道，必定迫使出现一个素周期为$2$的周期轨道。设$f$有一个素周期为$n$的点，且设$n \triangleright 2^b$，其中$b \ge 1$。由@lem:logi-iterate-period，该点在$g = f^{2^{b-1}}$下的素周期大于$1$，因此$g$有一个素周期为$2$的点。再次由@lem:logi-iterate-period可知，该点在$f$下的素周期为$2^b$。

一般情形。设$n = 2^a m$，其中$m > 1$为奇数；又设$k = 2^b m'$，其中$n \triangleright k$，且$m' > 1$为奇数，于是$b > a$，或者$b = a$且$m' > m$。在$f^{2^a}$下，该点的奇素周期为$m$。由奇数情形，在$f^{2^a}$下存在着一个素周期为$2^{b-a} m'$的点。@lem:logi-iterate-period表明：当$b > a$时，它在$f$下的素周期为$2^b m'$；当$b = a$时，它在$f$下的周期为$2^c m'$，其中$c \le a$。对$a$作归纳，把$f$的情形归结为$f^2$的情形，即可解决这一情形。@exr:logi-sharkovskii-full给出详细证明。
:::

## 每一种尾部都会出现

兰兰也证明了其逆命题：对于每一个$n$，都存在一个映射，其周期恰好是$n$以及它之后的所有数。该构造会将给定映射的周期加倍。对于一个连续的$g \colon [0, 1] \to [0, 1]$，令$D g$为$[0, 1]$上的映射。
$$ D g(x) = \frac23 + \frac{g(3x)}{3} \quad \left( 0 \le x \le \frac13 \right) , \qquad D g(x) = x - \frac23 \quad \left( \frac23 \le x \le 1 \right) , $$ {#eq:logi-doubling}
且在$[\frac13, \frac23]$上为线性。

::: proposition prop:logi-tails (将周期加倍)
设$g \colon [0, 1] \to [0, 1]$连续，其素周期集合为$S$。则$D g$的素周期集合为$\{ 1 \} \cup 2S$。特别地，映射$D^a(\mathrm{id})$的素周期为$1, 2, \ldots, 2^a$。若$g$的素周期恰好是奇数的尾部（该奇数为$m$），则$D^a g$的素周期恰好是$2^a m$的尾部。
:::

::: proof
$F = D g$。它将$[0, \frac13]$映射到$[\frac23, 1]$，并将$[\frac23, 1]$映射到$[0, \frac13]$，且对$x \in [0, \frac13]$
$$ F^2(x) = \frac{g(3x)}{3} . $$
所以映射$h(x) = 3x$把$F^2$在$[0, \frac13]$上的作用共轭为$g$在$[0, 1]$上的作用。在中间三分之一上，$F$从$F(\frac13) \ge \frac23$线性下降到$F(\frac23) = 0$，斜率至多为$-2$。它在中间三分之一内有一个不动点$z$，其余的点都会离开中间三分之一，因为到$z$的距离每一步至少加倍。一旦轨道进入外侧两个三分之一，它就会留在其中，并在两者之间交替。因此，除$z$外的周期点都位于外侧两个三分之一中，并且素周期$2k$为偶数。点$x \in [0, \frac13]$在$F$下的素周期为$2k$，当且仅当$3x$在$g$下的素周期为$k$。$[\frac23, 1]$中的点取自$[0, \frac13]$中的点。这就证明了第一个结论。

恒等映射的素周期为$\{ 1 \}$；由归纳法，$D^a(\mathrm{id})$的素周期为$1, 2, \ldots, 2^a$。设$g$的素周期是奇数$m$的尾部：即奇数$m' \ge m$，所有满足$b \ge 1$和$m' > 1$为奇数的数$2^b m'$，以及$2$的所有幂。那么$D^a g$的素周期为$1, 2, \ldots, 2^{a-1}$，再加上对这些素周期分别乘以$2^a$后所得的数，这正是$2^a m$的尾部。
:::

特殊情况需要一个周期恰好等于尾部周期的映射$m$。对于$m = 3$，任何包含一个$3$环的映射均可，例如$f_4$。对于奇数$m \ge 5$，一个具有奇数情况形状的分段线性映射即可；@exr:logi-period-five为$m = 5$构建了这样的映射。逻辑映射$f_{\mu_\infty}$的周期恰好是$2$的幂。因此，所有顺序的尾部都会出现。

::: check chk:logi-sharkovskii
1. 将$12$、$10$、$24$、$7$、$1$、$64$和$96$按 Sharkovskii 顺序排列。
2. 区间上的连续映射有一个素周期为$20$的点。它必须有哪些周期：$3$、$5$、$40$、$28$还是$16$？
3. 区间上的连续映射能否有一个素周期为$6$的点，却没有素周期为$10$的点？
:::
