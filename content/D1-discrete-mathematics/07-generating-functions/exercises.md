---
title: 练习
---

::: exercise exr:gf-simple-series {level=1}
写出每个序列$(a_n)_{n \ge 0}$的普通生成函数，写成多项式之比。

1. $1, 0, 1, 0, 1, 0, \dots$
2. $a_n = 3^n$.
3. $a_n = n + 2$.
4. $0, 0, 1, 1, 1, \dots$
5. $a_n = (-1)^n (n + 1)$.
:::

::: exercise exr:gf-read-coefficients {level=1}
对每个$n \ge 0$，求下列每个级数中$x^n$的系数。

1. $\frac{1}{1 - 5x}$.
2. $\frac{x^3}{(1 - x)^2}$.
3. $\frac{(1 + x)^2}{1 - x}$.
4. $\frac{1}{1 - x^3}$.
:::

::: exercise exr:gf-small-catalan {level=1}
1. 用规则@eq:gf-catalan-rule从$C_0, \dots, C_4$算出$C_5$、$C_6$和$C_7$。
2. 画出两个含两个节点的二叉树，并用第4节的映射$w$求出它们的Dyck路径。
3. 画出凸五边形的五种三角剖分。
:::

::: exercise exr:gf-small-partitions {level=1}
1. 列出6的全部11个分拆。
2. 标出把6分拆成互不相同部分的分拆和分成奇数部分的分拆，并验证@thm:odd-equals-distinct（$n = 6$）。
3. 把8分拆成各部分都等于1或2，有多少种分拆？用第3节的公式检验你的答案。
:::

::: exercise exr:gf-solve-recurrences {level=2}
用生成函数和部分分式解下列递推关系。

1. 求$a_n = 5a_{n-1} - 6a_{n-2}$（$n \ge 2$），其中$a_0 = 0$，$a_1 = 1$。
2. 求$a_n = 6a_{n-1} - 9a_{n-2}$（$n \ge 2$），其中$a_0 = 1$，$a_1 = 6$。
3. 求$a_n = a_{n-1} + 2^n$（$n \ge 1$），其中$a_0 = 1$。
:::

::: exercise exr:gf-change {level=2}
1. 写出用2分和3分硬币凑出$n$分钱的方法数$c_n$的生成函数。
2. 用两个级数的乘积计算$c_0, \dots, c_{12}$。
3. 证明：$c_n$等于满足$0 \le e \le n/3$且$n - 3e$为偶数的整数$e$的个数。
4. 用1分、5分和10分的硬币支付20分钱，有多少种方式？
:::

::: exercise exr:gf-sum-of-squares {level=2}
对级数$A(x)$，级数$x A'(x)$的系数为$n a_n$。

1. 从$\frac{1}{1 - x}$出发，把这一结论用两次，证明$\sum_{n \ge 0} n^2 x^n = \frac{x(1 + x)}{(1 - x)^3}$。
2. 除以$1 - x$，再用@eq:gf-negative-powers证明$1^2 + 2^2 + \dots + n^2 = \frac{n(n + 1)(2n + 1)}{6}$。
:::

::: exercise exr:gf-egf-basics {level=2}
1. 求序列$2^n$、$n$和$(n + 1)!$的指数生成函数。
2. 设$w_n$为长度为$n$、字母表为$\{a, b, c\}$且字母$a$出现偶数次的单词数。说明为什么$(w_n)$的指数生成函数是$\frac{E(x) + E(-x)}{2} \cdot E(2x)$，并推出$w_n = \frac{3^n + 1}{2}$。
:::

::: exercise exr:gf-partitions-compute {level=2 compute=true}
写一个程序，用大整数以两种方式计算$p(0), \dots, p(1000)$：一种用@alg:partition-numbers，另一种用五边形数递推。
$$ p(n) = \sum_{j \ge 1} (-1)^{j+1} \Bigl( p\bigl(n - \tfrac{j(3j - 1)}{2}\bigr) + p\bigl(n - \tfrac{j(3j + 1)}{2}\bigr) \Bigr) , $$
其中当$m < 0$时，$p(m) = 0$。@exr:gf-pentagonal证明了这一递推。

1. 验证两种方法的结果是否一致，并比较它们的运行时间。
2. 求最小的$n$，使得$p(n)$无法存入带符号的64位整数。
3. 拉马努金发现，若$p(5k + 4)$能被5整除。请对$5k + 4 \le 1000$验证这一点。
4. 利用@eq:gf-distinct-product中的因子，计算100分拆成互不相同部分的方案数。
:::

::: exercise exr:gf-catalan-lean {level=2 lean=true}
在Mathlib中，`catalan : ℕ → ℕ`由规则@eq:gf-catalan-rule定义，即定理`catalan_succ`。定理`catalan_eq_centralBinom_div`说明：对每个`n : ℕ`，都有`catalan n = n.centralBinom / (n + 1)`，其中`Nat.centralBinom n`是$\binom{2n}{n}$，`/`是自然数的除法。

1. 在Lean中，对所有的$n$陈述@thm:catalan-formula，并由`catalan_eq_centralBinom_div`证明它。
2. 证明 `catalan 4 = 14`。
3. `/`中的除法是向下取整的。利用`succ_mul_catalan_eq_centralBinom`（它说`(n + 1) * catalan n = n.centralBinom`）解释为什么这里取整不影响结果。
:::

::: lean exr:gf-catalan-lean
:::

::: exercise exr:gf-catalan-binomial {level=2}
（可选，见N1的链接。）第7节用二项式级数（@def:ps-binomial-series）的系数写出$C_n = -\frac12 \binom{1/2}{n+1} (-4)^{n+1}$。把$\binom{1/2}{m}$写成关于$m \ge 1$的阶乘之分数，并证明该公式给出$\frac{1}{n+1}\binom{2n}{n}$。
:::

::: exercise exr:gf-central-binomial {level=3}
设 $B(x) = \sum_{n \ge 0} \binom{2n}{n} x^n$。

1. 证明 $(1 - 4x) B'(x) = 2 B(x)$。
2. 证明$(1 - 4x) B(x)^2$的导数为0，并推出$B(x)^2 = \frac{1}{1 - 4x}$。
3. 推出：对每个$n \ge 0$，都有$\sum_{k=0}^{n} \binom{2k}{k} \binom{2n - 2k}{n - k} = 4^n$。
:::

::: exercise exr:gf-motzkin {level=3}
一条长度为$n$的莫茨金路径从$(0, 0)$走到$(n, 0)$，步长为$(1, 1)$、$(1, -1)$和$(1, 0)$，且永不低于x轴。设$M_n$为其数量，满足$M_0 = 1$，且$M(x) = \sum M_n x^n$。

1. 在第一步处剪开路径以证明 $M(x) = 1 + x M(x) + x^2 M(x)^2$。
2. 设 $D(x) = 1 - x - 2x^2 M(x)$。证明 $D(x)^2 = 1 - 2x - 3x^2$。
3. 依照@thm:catalan-formula的证明，说明$(n + 2) M_n = (2n + 1) M_{n-1} + 3(n - 1) M_{n-2}$对$n \ge 2$成立，并计算$M_0, \dots, M_6$。
:::

::: exercise exr:gf-glaisher-three {level=3}
设 $n \ge 0$。证明：没有部分能被 3 整除的 $n$的划分，其个数等于没有任何部分出现三次或更多次的 $n$的划分个数。

1. 用生成函数从$1 + x^k + x^{2k} = \frac{1 - x^{3k}}{1 - x^k}$证明它。
2. 用类似Glaisher的证明方法，通过双射来证明它。
3. 列出 $n = 6$ 的两种划分方式。
:::

::: exercise exr:gf-involutions {level=3}
$[n]$上的对合是满足$\sigma(\sigma(i)) = i$对每个$i$都成立的排列$\sigma$。设$t_n$为这种对合的个数，满足$t_0 = 1$；并设$\hat{T}(x)$为$(t_n)$的指数生成函数。

1. 观察$n$处的值，可说明$t_n = t_{n-1} + (n - 1) t_{n-2}$对$n \ge 2$成立。
2. 推导出 $\hat{T}'(x) = (1 + x) \hat{T}(x)$。
3. 设 $G(x) = E(x) \cdot \sum_{k \ge 0} \frac{x^{2k}}{2^k k!}$。证明 $G'(x) = (1 + x) G(x)$，并推导 $\hat{T}(x) = G(x)$。
4. 推导$t_n = \sum_{k} \frac{n!}{k! \, 2^k (n - 2k)!}$，并通过计数恰有$k$对的置换来解释这个和。
:::

::: exercise exr:gf-sicherman {level=3}
找出两个各有六个面的骰子，要求它们的性质与两个普通骰子相同：从 2 到 12 的每个和出现的次数都与两个普通骰子相同（@ex:gf-dice），且它们本身不是两个普通骰子。每个面上都标有正整数。使用因式分解$x + x^2 + \dots + x^6 = x (1 + x)(1 + x + x^2)(1 - x + x^2)$。
:::

::: exercise exr:gf-bell-egf {level=3}
设$B_n$为把$[n]$划分成非空块的划分数，且满足$B_0 = 1$，并设$\hat{B}(x)$为其指数生成函数。

1. 使用@eq:gf-stirling-egf证明$\hat{B}(x) = \sum_{k \ge 0} \frac{(E(x) - 1)^k}{k!}$。
2. 证明 $\hat{B}'(x) = E(x) \hat{B}(x)$。
3. 推导$B_{n+1} = \sum_{k=0}^{n} \binom{n}{k} B_k$，并计算$B_0, \dots, B_6$。也给出这条规则的计数证明。
:::

::: exercise exr:gf-partition-radius {level=3}
（可选链接至N1。）此题说明级数@eq:gf-euler-product的收敛半径为1。

1. 设$0 < x < 1$且$K \ge n$。证明$p(n) x^n \le \prod_{k=1}^{K} \frac{1}{1 - x^k}$，其中右边此时是一个数。
2. 证明$-\ln(1 - t) \le \frac{t}{1 - t}$对$0 \le t < 1$成立。
3. 推导出 $p(n) \le x^{-n} \exp\bigl( \frac{x}{(1 - x)^2} \bigr)$ 对每个 $0 < x < 1$ 成立。
4. 推导出$\limsup p(n)^{1/n} \le 1$，且半径为1。
:::

::: exercise exr:gf-pentagonal {level=4 source=franklin1881}
本题用兰兰的双射证明欧拉五边形数定理[@franklin1881]：
$$ \prod_{k \ge 1} (1 - x^k) = 1 + \sum_{j \ge 1} (-1)^j \bigl( x^{j(3j-1)/2} + x^{j(3j+1)/2} \bigr) = 1 - x - x^2 + x^5 + x^7 - x^{12} - x^{15} + \dots . $$

1. 证明左边$x^n$的系数为$q_e(n) - q_o(n)$，其中$q_e(n)$和$q_o(n)$分别表示将$n$划分为偶数个和奇数个不同部分的分拆数。
2. 设$\lambda$是一个各部分互不相同的划分。设$s$为其最小部分，并设$\sigma$为最大的$r$，使得$\lambda_1, \dots, \lambda_r$分别为$\lambda_1, \lambda_1 - 1, \dots, \lambda_1 - r + 1$。若$s \le \sigma$，则删去最小部分，并把$s$个最大部分各加 1。若$s > \sigma$，则把$\sigma$个最大部分各减 1，并新增一个最小部分$\sigma$。证明此映射使部分数改变 1，且除某些$\lambda$外，它是自身的逆。这些例外情形下该映射失效。
3. 证明该映射仅在$n = \frac{j(3j - 1)}{2}$或$n = \frac{j(3j + 1)}{2}$时失效，而且仅对一个恰有$j$个部分的划分失效。由此推出定理。
4. 把定理乘以@eq:gf-euler-product，证明@exr:gf-partitions-compute中的五边形递推关系。
:::

## 谈谈它

- 本章中，除第7节外，$x$始终是一个符号，而不是一个数。若$x$必须是数，第4节和第5节的证明会出什么问题？
- @thm:odd-equals-distinct的两个证明在第5节。哪个证明对你更有启发？对于一个新恒等式，哪个证明更容易想到？
- 第4节中的三个族与二叉树遵循同一条规则。找出第四个族及其配对，并找出产生这条规则的切分方式。
- 何时用普通生成函数，何时用指数生成函数？用@exr:gf-egf-basics中的词和@exr:gf-change中的换钱来检验你的规则。
- 分区数的增长速度比每一个$n$的幂快，但比每一个$c^n$的$c > 1$慢。讨论这种增长对列出所有$n$的分区的程序意味着什么。
