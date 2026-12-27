---
title: 答案与解法
---

## 自我检测

::: answer chk:hsam-opening
1. $x^2, xz, z^2, xy, yz$，配图$u^4, u^2v^2, v^4, u^3v, uv^3$。这些是 $u, v$ 中次数为 $4$ 的五个单项式。
2. 这个平面有环 $k[x, y]$ 和 $n + 1$ 个形式。这条直线有 $k[x]$，并且在每个次数上都有一个形式。
3. $(xy)$ 之外的单项式是 $x^n$ 和 $y^n$。所以当 $n = 0$ 时有 $1$ 个形式，而每个 $n \ge 1$ 有 $2$ 个。
:::

::: answer chk:hsam-graded
1. 第一个问题是肯定的，因为 $(x + y^2, y^2) = (x, y^2)$。第二个问题是否定的。它包含 $x + y^2$，但其次数为 $1$ 的部分 $x$ 不是 $x + y^2$ 的倍数。
2. 层 $p^n\mathbb{Z}/p^{n + 1}\mathbb{Z}$ 由 $p$ 的类 $T$ 的 $n$ 次幂生成，并且它有 $p$ 个元素。所以该环是 $\mathbb{F}_p[T]$。
3. $y - x^2$ 的最低次形式是 $y$，所以切锥是直线 $y = 0$，即切线。$x^2y - x^4 - y^4$ 的最低次形式是 $x^2y$。切锥是直线 $x = 0$（计两次），以及直线 $y = 0$。
:::

::: answer chk:hsam-hilbert
1. 由 @eq:hsam-hypersurface-series，级数是 $(1 + t + t^2)/(1 - t)^2$。所以当 $n \ge 1$ 时有 $H(n) = (n + 1) + n + (n - 1) = 3n$，且 $P = 3n$。当 $n = 0$ 时，函数为 $1$。
2. 对于 $(x^2)$，分子是 $1 - t^2$。对于 $m = xy$，$(x^2 : xy) = (x)$ 的分子是 $1 - t$。所以 $N = 1 - t^2 - t^2(1 - t) = 1 - 2t^2 + t^3 = (1 - t)(1 + t - t^2)$。除以 $(1 - t)^2$，这就是第三个例子的级数。
3. 单项式 $1, x, y, xy$ 保留下来，所以 $H_S = 1, 2, 1, 0, 0, \dots$ 和 $P_S = 0$。级数是 $(1 + t)^2$，所以 $c = 0$。
:::

::: answer chk:hsam-samuel
1. 环 $A/(x^n)$ 的基是 $x^i, x^iy$，其中 $i < n$，所以它的长度是 $2n$。次数是 $1$，与 $2n - 1$ 相同。
2. 对于 $\mathbb{Z}_{(p)}$，$\mathbb{Z}/p^n$ 的长度是 $n$。对于 $k[x]/(x^3)$，它是 $\min(n, 3)$。
3. 阶数是 $s = 3$。各层是 $1, 2, 3, 3, \dots$，所以长度是 $0, 1, 3, 6, 9, \dots$。当 $n \ge 2$ 时，这是 $3n - 3$。
:::

::: answer chk:hsam-three
1. 对于 $k[x, y]_{(x, y)}$，三者都是 $2$。链 $0 \subset (x) \subset (x, y)$ 给出 $\dim \ge 2$，而 $x, y$ 生成 $\mathfrak{m}$，所以 $\delta \le 2$。对于 $k[x]/(x^3)$，三者都是 $0$。
2. 对于 $n \ge 1$ 有 $\ell(M/p^nM) = n + 1$，所以 $d(M) = 1$。
3. 这里 $\chi_{\mathfrak{q}, M} = \chi_{\mathfrak{q}, N} = n$，而 $L = k$ 有 $\chi_{\mathfrak{q}, L} = 1$。所以 $\rho = 1$，次数为 $0 < 1$。对 $n \ge 1$ 有 $N \cap \mathfrak{q}^n = (x^n)$，而 $\mathfrak{q}^nN = (x^{n + 1})$。所以 $c = 0$ 不成立，而 $c = 1$ 成立。
:::

::: answer chk:hsam-dimension
1. 这个环的极小素理想是 $(x)$ 和 $(y, z)$，其商环的维数分别为 $2$ 和 $1$，所以这个环的维数是 $2$。模去 $x$ 后得到 $k[y, z]$，维数为 $2$，因为 $x$ 属于素理想 $(x)$。模去 $y$ 后得到 $k[x, z]/(xz)$，维数为 $1$。模去 $x - y$ 后得到 $k[x, z]/(x^2, xz)$，维数为 $1$。
2. 在原点处，$k[x, y, z]$ 的局部环维数为 $3$。把 @prop:hsam-hypersurface 的第 1 部分使用两次。
3. $\mathfrak{m}/\mathfrak{m}^2$具有基$x, y$，因此给出$\dim A \le 2$。这并非等式，因为$\dim A = 1$。
:::

::: answer chk:hsam-parameters
1. 全都成立。在 $A/(x^a, z^b)$ 中，$x$ 和 $z$ 的类是幂零的，并且 $y^2 = xz$，所以 $y$ 也是幂零的。
2. 三者都成立，逐一来看，因为 $\dim A = 1$。商环分别是 $k[y]/(y^2)$ 除以 $x$、$k[x]/(x^2)$ 除以 $y$ 以及 $k[x]/(x^3)$ 除以 $y - x$。对于 $y$，注意 $1 + x$ 是可逆元。
3. 这一对是$x + y, z$。商是$k[x]/(x^2)$，维度是$2$。
:::

::: answer chk:hsam-multiplicity
1. 指令是 $2$、$3$ 和 $1$。
2. $e((x), A) = \ell(k[y]/(y^2)) = 2$ 和 $e((y), A) = \ell(k[x]/(x^3)) = 3$。直线 $x = 0$ 是一般的，而 $y = 0$ 是切锥。
3. $\sum_{i < n}(3i + 1) = (3n^2 - n)/2$。首项系数是 $3/2$，所以 $e(A) = 2! \cdot 3/2 = 3$。
:::

## 练习题

::: solution exr:hsam-plane
满足 $a + b = n$ 的单项式 $x^ay^b$ 由 $a = 0, \dots, n$ 给出。所以对所有 $n \ge 0$、$P = n + 1$，有 $H(n) = n + 1$，级数是 $1/(1 - t)^2$。模 $(x, y)$ 的各部分相同，只是在次数 $0$ 处为零。所以它的函数是 $0, 2, 3, 4, \dots$，多项式仍是 $n + 1$，级数是 $1/(1 - t)^2 - 1 = (2t - t^2)/(1 - t)^2$。
:::

::: solution exr:hsam-two-lines
函数是 $1, 2, 2, \dots$，并且 $1 + 2t/(1 - t) = (1 + t)/(1 - t)$。希尔伯特多项式是 $2$。两者仅在 $n = 0$ 处不同。
:::

::: solution exr:hsam-extra-point
一个单项式 $x^ay^b$ 在 $(x^2, xy)$ 之外，当 $a = 0$，或当 $a = 1$ 且 $b = 0$。所以次数 $1$ 有 $x$ 和 $y$，而其他每个次数 $n$ 有 $y^n$。对于第二个函数，也要保留 $xy$。$(x^2, xy^2)$ 之外的单项式是 $y^n$、$x$ 和 $xy$。这样就得到 $1, 2, 2, 1, 1, \dots$。
:::

::: solution exr:hsam-cone
在 $k[x, y, z]$ 上乘以 $f = xz - y^2$ 是单射，并且把次数提高 $2$。所以 $H(n) = \binom{n + 2}{2} - \binom{n}{2} = 2n + 1$。

对于 $(y^2)$，递推从零理想的分子 $1$ 开始，并且 $(0 : y^2) = 0$。所以 $N = 1 - t^2$，级数是 $(1 - t^2)/(1 - t)^3 = (1 + t)/(1 - t)^2$，系数是 $(n + 1) + n$。在满足 $y^2 > xz$ 的单项式序下，例如以 $y$ 优先的字典序，$gf$ 的首项单项式是 $g$ 乘以 $y^2$。所以 $(f)$ 的首项单项式生成 $(y^2)$。根据 @alg:hsam-monomial 之后的论证，$(y^2)$ 之外的单项式构成两个商环的基。
:::

::: solution exr:hsam-node-cusp
1. 在节点上，$y^2 = x^2(1 + x)$；在尖点上，$y^2 = x \cdot x^2$。两种情况下都有 $y^2 \in (x^2)$。所以满足 $j \ge 2$ 的单项式 $x^{n - j}y^j$ 属于 $(x^{n - j + 2}y^{j - 2})$。重复这一过程，直到 $y$ 的指数成为 $0$ 或 $1$。
2. 令 $B = k[x]_{(x)}$。环 $C = B[y]/(y^2 - g(x))$ 满足 $g = x^2 + x^3$ 或 $g = x^3$，它是 $B$ 上的自由环，基为 $1, y$。它关于 $B$ 是整的，所以它的每个极大理想都位于 $B$（@prop:intx-field）的极大理想之上，并包含 $x$。由于 $C/xC = k[y]/(y^2)$，这样的理想只有一个。所以 $C$ 是局部环，并且 $C = A$。由第 1 部分，对 $n \ge 1$ 有 $\mathfrak{m}^n = x^nB \oplus x^{n - 1}yB$。因此 $\mathfrak{m}^n/\mathfrak{m}^{n + 1} \cong B/xB \oplus B/xB$，长度为 $2$。当 $\ell(A/\mathfrak{m}) = 1$ 时，和为 $1 + 2(n - 1) = 2n - 1$。
:::

::: solution exr:hsam-independent
1. 如果 $\deg F > \deg G$，那么 $F(n)/G(n) \to \infty$，这对大的 $n$ 与 $F(n) \le G(n)$ 矛盾。令 $M \ne 0$。对于 $\mathfrak{m}^N \subseteq \mathfrak{q} \subseteq \mathfrak{m}$，长度给出 $\chi_{\mathfrak{m}, M}(n) \le \chi_{\mathfrak{q}, M}(n) \le \chi_{\mathfrak{m}, M}(Nn)$，这对大的 $n$ 成立。这些多项式对大的 $n$ 为正，由中山引理，它们的首项系数为正。代入 $Nn$ 保持次数不变，所以三个次数一致。当 $M = 0$ 时，三个多项式都是 $0$。
2. $\mathfrak{m}^3 = (x^3, x^2y, xy^2, y^3) \subseteq \mathfrak{q}$，并且 $xy \notin \mathfrak{q}$。所以 $N = 3$。
3. 环 $k[x, y]$ 是 $k[x^2, y^2]$ 上的自由模，基为 $1, x, y, xy$。所以 $\ell(A/\mathfrak{q}^n) = 4\binom{n + 1}{2} = 2n(n + 1)$。这里 $\chi_{\mathfrak{m}, A} = \binom{n + 1}{2}$。首项系数分别是 $2$ 和 $1/2$，虽然次数一致，但它们不同。
:::

::: solution exr:hsam-d-le-delta
$r$ 个生成元的乘积 $i$ 生成 $\mathfrak{q}^i$。当 $r \ge 1$ 时，这样的乘积有 $\binom{i + r - 1}{r - 1}$ 个，所以 $\mathfrak{q}^i/\mathfrak{q}^{i + 1}$ 是 $A/\mathfrak{q}$ 那样多个副本的和的商模。对 $i < n$ 求和得到 $\ell(A/\mathfrak{q}^n) \le \ell(A/\mathfrak{q})\binom{n + r - 1}{r}$。右边关于 $n$ 的次数是 $r$，所以 $d(A) \le r$。如果 $r = 0$，那么 $\mathfrak{q} = 0$，且对所有 $n \ge 1$ 长度都是 $\ell(A)$，所以 $d(A) = 0$。结合 $r = \delta(A)$，这就是所要求的结论。$\chi_{\mathfrak{q}, A}$ 是多项式这一点，仍然来自 @thm:hsam-samuel。
:::

::: solution exr:hsam-cone-parameters
1. $\dim A = 2$，且$A/(x, z) = k[y]/(y^2)$的长度为$2$。因此$(x, z)$是具有两个生成元的理想定义。但$A/(x, y) = k[z]_{(z)}$的长度是无限的。
2. $\mathfrak{m}^2$由$x, y, z$中两个因子的乘积生成。除$y^2$外，其余各项都含有$\{x, z\}$和$y^2 = xz \in \mathfrak{q}\mathfrak{m}$的因子。因此$\mathfrak{m}^2 = \mathfrak{q}\mathfrak{m}$，乘以$\mathfrak{m}^{n - 1}$得$\mathfrak{m}^{n + 1} = \mathfrak{q}\mathfrak{m}^n$。故有$\mathfrak{m}^{n + 1} = \mathfrak{q}^n\mathfrak{m} \subseteq \mathfrak{q}^n \subseteq \mathfrak{m}^n$。长度给出大$n$时的$n^2 \le \chi_{\mathfrak{q}, A}(n) \le (n + 1)^2$，所以首项系数为$1$，且$e(\mathfrak{q}, A) = 2 = e(A)$成立。
:::

::: solution exr:hsam-powers
当$n$很大时，$\chi_{\mathfrak{q}^a, M}(n) = \ell(M/\mathfrak{q}^{an}M) = \chi_{\mathfrak{q}, M}(an)$。右边$n^d$的系数是$\chi_{\mathfrak{q}, M}$的系数的$a^d$倍。若$\mathfrak{m}^N \subseteq \mathfrak{q}$，则@prop:hsam-multiplicity-rules的第3部分给出$e(\mathfrak{q}, A) \le e(\mathfrak{m}^N, A) = N^d e(A)$。
:::

::: solution exr:hsam-hilbert
对于$r = 0$，该函数在大$n$时是$0$的。设$r \ge 1$，设$x$为最后一个生成元，设$K$和$L$分别为$x$在$M$上的核与上核。它们是$S/xS$上的有限生成分次模，由$r - 1$个元素生成。由归纳法可知，$H_K$和$H_L$在大$n$时是次数不超过$r - 2$的多项式，或为零。由@eq:hsam-difference可知，$H_M(n + 1) - H_M(n)$也是多项式。现在@lem:hsam-difference表明，$H_M$在大$n$时是次数不超过$r - 1$的多项式。

由于$x$的次数为$1$，左边是相邻两项之差。若$x$的次数为$s$，我们只能控制$H_M(n + s) - H_M(n)$。对于次数分别为$1$和$2$的$k[x, y]$，单项式$x^{n - 2b}y^b$给出$H(n) = \lfloor n/2 \rfloor + 1$。当$n$为偶数时这是$(n + 2)/2$，当$n$为奇数时这是$(n + 1)/2$；模$2$的不同剩余类得到不同的多项式。
:::

::: solution exr:hsam-dim-le-d
设$\mathfrak{p}$是域$A$中的非零素元，且满足$d(A) = 1$，令$0 \ne x \in \mathfrak{p}$。由@cor:hsam-drop知$d(A/xA) \le 0$。因此，当$n$充分大时，$\ell(A/(\mathfrak{m}^n + xA))$为常数。则极大理想$A/xA$的两个相邻幂相等，由纳卡雅马引理可知它们是$0$。故$\mathfrak{m}^n \subseteq xA \subseteq \mathfrak{p}$对某个$n$成立，且$\mathfrak{p} = \mathfrak{m}$。

一般步骤如文中所述：一个链 $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_l$ 由 $A$ 构成，得到在 $C = A/(\mathfrak{p}_0 + xA)$ 中长度为 $l - 1$ 的链，具有 $x \in \mathfrak{p}_1 \setminus \mathfrak{p}_0$，且 $d(C) \le d(A) - 1$。

在$A$本身中，$x$可能是一个零因子，此时增长无需下降。设$A$为$k[x, y, z]/(xy, xz)$在原点处的局部环，$\mathfrak{p}_0 = (y, z)$和$\mathfrak{p}_1 = \mathfrak{m}$。元素$x$属于$\mathfrak{p}_1$，但不属于$\mathfrak{p}_0$。然而，$d(A) = 2$，且$A/xA = k[y, z]_{(y, z)}$也具有$d = 2$。在$A/\mathfrak{p}_0 = k[x]_{(x)}$中，增长从$1$下降到$0$。
:::

::: solution exr:hsam-dimension
两个命题得出$\dim A \le d(A) \le \delta(A)$。设$d = \dim A = \operatorname{ht}(\mathfrak{m})$。由@thm:kpit-converse可知，$\mathfrak{m}$在理想$\mathfrak{q}$上是最小的，该理想有$d$个生成元。因此它是$\mathfrak{q}$上的唯一素理想，故有$\operatorname{rad}(\mathfrak{q}) = \mathfrak{m}$和$\delta(A) \le d$。相比之下，@thm:kpit-height给出$\dim A \le \delta(A)$，但这并非缺失的不等式。

第二部分中，$\mathfrak{p}$在$I = (a_1, \dots, a_n)$关于$B$中是最小的。在诺特局部环$B_{\mathfrak{p}}$中，$IB_{\mathfrak{p}}$的素理想对应于$B$中位于$I$与$\mathfrak{p}$之间的素理想（@thm:lclz-prime-correspondence）。只剩下$\mathfrak{p}$，因此$IB_{\mathfrak{p}}$是定义理想。故$\operatorname{ht}(\mathfrak{p}) = \dim B_{\mathfrak{p}} \le \delta(B_{\mathfrak{p}}) \le n$成立，且@prop:lclz-height为等式。此证明仅使用了$\dim \le d \le \delta$中的@sec:hsam-three，而未使用@thm:kpit-converse。因此这是高度定理的一个新证明，且无循环。
:::

::: solution exr:hsam-order
$f \colon R \to R/\mathfrak{M}^n$的余核是$R/(fR + \mathfrak{M}^n) = A/\mathfrak{m}^n$。核由$g$且满足$fg \in \mathfrak{M}^n$的元素构成。阶数相加，因此这意味着$\operatorname{ord}(g) \ge n - s$或$g = 0$，即$g \in \mathfrak{M}^{n - s}$。这就是精确序列。现在$R/\mathfrak{M}^n$以次数小于$n$的单项式为基，因此其长度为$\binom{n + 1}{2}$。由可加性得$\ell(A/\mathfrak{m}^n) = \binom{n + 1}{2} - \binom{n - s + 1}{2} = sn - \binom{s}{2}$对于$n \ge s$。次数为$1 = \dim A$，且$e(A) = 1! \cdot s$。
:::

::: solution exr:hsam-associativity
设 $0 = M_0 \subsetneq \dots \subsetneq M_s = M$ 与 $M_i/M_{i - 1} \cong A/\mathfrak{p}_i$。由 @prop:hsam-multiplicity-rules 的第 2 部分可知，$e(\mathfrak{q}, M) = \sum_i e(\mathfrak{q}, A/\mathfrak{p}_i)$。由 @cor:hsam-module-dimension 及第 1 部分可知，仅 $i$ 与 $\dim A/\mathfrak{p}_i = d$ 起作用。

设$\mathfrak{p}$为一个素数，且满足$\dim A/\mathfrak{p} = d$。它是一个极小素数，且这样的素数只有有限个。在$\mathfrak{p}$处对链进行局部化。因子$(A/\mathfrak{p}_i)_{\mathfrak{p}}$除非满足$\mathfrak{p}_i \subseteq \mathfrak{p}$，即除非$\mathfrak{p}_i = \mathfrak{p}$，否则为零。在此情况下，它是$A_{\mathfrak{p}}$的余留域，其长度为$1$。因此，$\ell_{A_{\mathfrak{p}}}(M_{\mathfrak{p}})$是满足$\mathfrak{p}_i = \mathfrak{p}$的$i$的个数，公式得证。

对于$k[x, y]/(x^2y)$，质数是$(x)$和$(y)$，长度分别为$2$和$1$，且两个商的重数均为$1$。总和为$3$，是$x^2y$的阶。
:::

::: solution exr:hsam-samuel-theory
导读。例如，节点上的参数$x$，满足$e((x), A) = \ell(k[y]/(y^2)) = 2$。对于无穷域上阶数为$s$的平面曲线$f = 0$，选取$a \in k$使$f_s(1, a) \ne 0$成立。这可以做到：$f_s(1, T)$是非零多项式，因为$f_s$是非零形式，所以它只有有限个根。取$u = y - ax$后，商环$A/(u)$的长度为$s$。特别地，在$R$中$u$不能整除$f$，且$u$生成$R$的一个素理想。若$uh \in fR$，写成$uh = fg$。于是$u$整除$g$，且$h \in fR$成立。因此$u$是$A$上的非零除子，且@eq:hsam-one-parameter给出$e((u), A) = s = e(A)$。萨缪尔的一般定理指出：对于剩余域为无穷域的诺特局部环，存在一组参数，它们生成的理想与$\mathfrak{m}$具有相同的重数。
:::

::: solution exr:hsam-serre
$d = 1$的导读。$x$在$M$上的Koszul复形是$x \colon M \to M$，因此$H_0 = M/xM$和$H_1 = \{u \in M : xu = 0\}$成立。乘法$x^n \colon M \to M$的核是$K_n$，这些核逐渐变大，最终变为常数，即$K_n = K$对$n \ge N$成立。在$M' = M/K$上，元素$x$是非零除子，因此$\ell(M'/x^nM') = n\,\ell(M'/xM')$和$e((x), M') = \ell(M'/xM')$。这一点对$M' = 0$也成立。模$K$被$x^N$零化，因此它具有有限长度，且$e((x), K) = 0$。序列$0 \to H_1 \to K \to K \to K/xK \to 0$给出$\ell(K/xK) = \ell(H_1)$。若$xu \in K$，则$u \in K$，所以$K \cap xM = xK$且$0 \to K/xK \to M/xM \to M'/xM' \to 0$正合。因此$\ell(H_0) - \ell(H_1) = \ell(M'/xM') = e((x), M)$。在一般证明中，当Koszul复形按$\mathfrak{q}$的幂进行过滤，并对大的$n$比较长度时，就会用到Artin-Rees引理。
:::

::: solution exr:hsam-compute
其值为$1, 4, 7, 10, 13, 16, 19$，对应$n = 0, \dots, 6$。例如，当$n = 2$时，有$10$个单项式，且三个子式相互独立，因此剩下$7$个。当$n = 3$时，有$20$个单项式和$12$个乘积，其秩为$10$。乘积之间的两个关系来自沿矩阵的重复行展开。测试`TestTwistedCubic`位于`examples/A7/hilbert`中，它在含$101$个元素的域上完成线性代数运算，而`TestFunctionAndSeries`在$(y^2, yz, z^2)$上运行两种算法。
:::

::: solution exr:hsam-lean
该陈述位于库中，针对多项式`Polynomial.hilbertPoly p d`。

```lean
import Mathlib

example (F : Type*) [Field F] [CharZero F] (p : Polynomial F) (d : ℕ) :
    ∃! h : Polynomial F, ∃ N : ℕ, ∀ n > N,
      PowerSeries.coeff n (p * PowerSeries.invOneSubPow F d : PowerSeries F)
        = h.eval (n : F) := by
  exact Polynomial.existsUnique_hilbertPoly p d
```
:::
