---
title: 练习
---

::: exercise exr:cmpl-cauchy-practice {level=1}
判断每个序列在给定空间中是否为柯西序列，以及是否在此空间中收敛。

1. $x_n = 1/n$在$\mathbb{R}$中、在$(0, 1]$中，以及在$\mathbb{R}$上（取离散度量）的情形。
2. $x_n = (1 + 1/n)^n$在$\mathbb{Q}$中和在$\mathbb{R}$中的情形。
3. $x_n = \sum_{k=1}^n 1/k^2$在$\mathbb{R}$中。
4. $x_n = (-1)^n$在$\mathbb{R}$中，以及$x_n = 3^n$在$\mathbb{Q}$中（取 3 进距离）的情形。
:::

::: exercise exr:cmpl-complete-subsets {level=1}
判断$\mathbb{R}$的下列子集在通常距离下哪些是完备的：$[0, \infty)$、$\mathbb{Q} \cap [0, 1]$、$\{ 1/n : n \ge 1 \}$、$\{0\} \cup \{ 1/n : n \ge 1 \}$、$\mathbb{Z}$、$(0, 1)$和$\{ \sqrt n : n \ge 1 \}$。
:::

::: exercise exr:cmpl-ramps-distance {level=1}
设$f_n$是@prop:cmpl-l1-incomplete中的坡道。

1. 对于$m > n$，计算$d_1(f_n, f_m)$和$d_\infty(f_n, f_m)$。
2. 证明$(f_n)$关于$d_\infty$不是柯西序列。
3. 对阶跃函数$h$，即在$[0, \tfrac12]$上取$0$、在$(\tfrac12, 1]$上取$1$的函数，用 N1 中的积分计算$d_1(f_n, h)$。
:::

::: exercise exr:cmpl-open-interval {level=2}
对$0 < x < 1$，设$\varphi(x) = \tan\big(\pi (x - \tfrac12)\big)$，并在$(0, 1)$上设$d'(x, y) = |\varphi(x) - \varphi(y)|$。

1. 证明$(0, 1)$在通常度量下不完备。
2. 证明$d'$是$(0, 1)$上的度量，且$(0, 1)$关于$d'$是完备的。
3. 证明$d'$与通常度量等价。利用$\varphi$及其反函数都是连续的。
:::

::: exercise exr:cmpl-l1-complete {level=2}
仿照@prop:cmpl-l2-complete的证明，证明$\ell^1$是完备的。
:::

::: exercise exr:cmpl-nested-intervals {level=2}
1. 由@thm:cmpl-cantor-intersection推出：若闭有界区间$[a_n, b_n]$满足$[a_{n+1}, b_{n+1}] \subseteq [a_n, b_n]$和$b_n - a_n \to 0$，则这些区间的交集恰好有一个点。
2. 设$F$是一个具有阿基米德性质的有序域，其中每个柯西序列都收敛。设$A \subseteq F$非空且有上界。将区间$[a, b]$不断二等分，每次分出的两半中，$a$不是$A$的上界，$b$是上界，并证明$A$在$F$中有上确界。
:::

::: exercise exr:cmpl-c0-closed {level=2}
设$c_0$为趋于$0$的实数序列的集合，设$c_{00}$为仅有有限个非零项的序列的集合。两者都是$\ell^\infty$的子集。

1. 证明$c_0$是$\ell^\infty$的闭集，因此它是完备的。
2. 证明$c_{00}$不完备，且其完备化是$c_0$。
:::

::: exercise exr:cmpl-cauchy-metric-dependence {level=2}
在$\mathbb{N} = \{1, 2, 3, \dots\}$上定义$d(m, n) = |1/m - 1/n|$。

1. 证明$d$是一个度量，其开集恰好是$\mathbb{N}$的所有子集，与离散度量的情形相同。
2. 证明$(n)$关于$d$是柯西序列但没有极限，而离散度量使$\mathbb{N}$成为完备空间。
3. 求$(\mathbb{N}, d)$的完备化。
:::

::: exercise exr:cmpl-closed-lean {level=2 lean=true}
在 Mathlib 中，`CompleteSpace X`说明`X`的每个柯西序列都收敛，`IsComplete s`说明集合`s`也有同样的性质。在 Lean 中证明：完备度量空间的闭集`s`是完备的，并给出`IsClosed.isComplete`；`s`的子类型是完备空间，并给出`IsClosed.completeSpace_coe`。然后证明`Set.Icc (0 : ℝ) 1`是完备的。
:::

::: lean exr:cmpl-closed-lean
:::

::: exercise exr:cmpl-hensel-compute {level=2 compute=true}
1. 编写一个用于计算@alg:cmpl-hensel的程序，并求出$-1$在$\mathbb{Q}_5$中两个平方根的五进制前 20 位数字。
2. 验证这两个数字串逐位相加（含进位）后，结果等于$0$（模$5^{20}$）。
3. 从$3^2 = 9 \equiv 2 \pmod 7$开始，计算$\mathbb{Q}_7$中$2$的平方根在七进制下的前 15 位数字。
:::

::: exercise exr:cmpl-completion-details {level=3}
补全@sec:cmpl-completion的构造细节。

1. 证明$\sim$具有传递性，且$\widehat{d}$满足三角不等式。
2. 证明：当且仅当$(x_n) \sim (y_n)$时，$\widehat{d}([x_n], [y_n]) = 0$。
3. 证明：当且仅当$X$完备时，$\iota$是满射。
4. 证明$\widehat{X}$的完备化就是$\widehat{X}$本身，并带恒等映射。
:::

::: exercise exr:cmpl-nested-converse {level=3}
设$X$是一个度量空间，其中每个由非空闭集构成的序列$F_1 \supseteq F_2 \supseteq \cdots$，若满足$\operatorname{diam} F_n \to 0$，就有公共点。证明$X$是完备的。利用柯西序列的尾部$\{ x_m : m \ge n \}$的闭包。
:::

::: exercise exr:cmpl-squares-qp {level=3}
1. 证明$-1$在$\mathbb{Q}_3$中没有平方根。利用这一点：如果平方根$\xi$存在，则满足$|\xi|_3 = 1$，且接近$\xi$的整数会解方程$x^2 + 1 \equiv 0 \pmod 3$。
2. 证明$6$在$\mathbb{Q}_5$中有平方根，并计算其前三位数字。
3. 证明$x^2 + 1$在$\mathbb{Q}_5$中恰有两个根。
4. 设$p$为奇素数。用@prop:cmpl-hensel-five的方法证明$1 - p$在$\mathbb{Q}_p$中有平方根，并推出$\mathbb{Q}_p$不是有序域。
:::

::: exercise exr:cmpl-qp-field {level=3}
设$p$为素数，$\mathbb{Q}_p$为$\mathbb{Q}$关于$p$进距离的完备化。

1. 证明柯西序列的和与积仍是柯西序列，且和与积所属的类只依赖于各项所属的类。
2. 证明：对$\xi = [x_n]$，有$|\xi|_p = \lim |x_n|_p$；且当$\xi \ne 0$时，序列$|x_n|_p$从某一项起为常数。
3. 证明每个$\xi \ne 0$都有逆元，即$(1/x_n)$所在的类，其中去掉所有使$x_n = 0$的项。
4. 推出$\mathbb{Q}_p$是域，且满足$|\xi \eta|_p = |\xi|_p |\eta|_p$。
:::

::: exercise exr:cmpl-completion-examples {level=3}
1. 证明$\mathbb{Z}$关于 2 进距离的完备化是$\mathbb{Z}_2$，且$\mathbb{Z}_2$的每个元素都是恰好一个级数$\sum_{k \ge 0} c_k 2^k$的和，其数字满足$c_k \in \{0, 1\}$。
2. 求$\tfrac13$的 2 进数字，并证明$\tfrac13$属于$\mathbb{Z}_2$。
3. 证明$\mathbb{Q} \cap [0, 1]$的完备化是$[0, 1]$；在一致距离下，$[0, 1]$上以有理数为系数的多项式集合的完备化是$C[0, 1]$。
:::

::: exercise exr:cmpl-kuratowski-embedding {level=4 source=kuratowski1935}
设$(X, d)$为非空度量空间，固定一点$a \in X$。对$x \in X$，定义$f_x(y) = d(x, y) - d(a, y)$。

1. 证明函数$f_x$在$X$上有界，且$d_\infty(f_x, f_{x'}) = d(x, x')$。
2. 推出$x \mapsto f_x$是$X$到$B(X)$的等距嵌入。
3. 证明集合$\{ f_x : x \in X \}$在$B(X)$中的闭包是$X$的完备化。这样便得到了不借助序列类的完备化。
:::

::: exercise exr:cmpl-hensel-lemma {level=4 source=koblitz1984}
设$P$为整系数多项式，$p$为素数，$x_1$为满足$P(x_1) \equiv 0 \pmod p$和$P'(x_1) \not\equiv 0 \pmod p$的整数。

1. 证明：对整数$x$和$t$，当$k \ge 1$时，有$P(x + t p^k) \equiv P(x) + t p^k P'(x) \pmod{p^{k+1}}$。
2. 证明存在整数$x_k$满足$P(x_k) \equiv 0 \pmod{p^k}$和$x_{k+1} \equiv x_k \pmod{p^k}$，且它们的极限$\xi \in \mathbb{Z}_p$是$P$的一个根。
3. 证明$\xi$是$P$在$\mathbb{Z}_p$中满足$\xi \equiv x_1 \pmod p$的唯一根。
4. 将此应用于$P(x) = x^{p-1} - 1$，得出$\mathbb{Z}_p$含有$p - 1$个阶整除$p - 1$的单位根。
:::
