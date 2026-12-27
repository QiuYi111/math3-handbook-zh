---
title: 答案与解法
---

## 自我检测

::: answer chk:prec-initial
1. $(x, y, z) \mapsto y$ 等于 $\operatorname{proj}^3_2$。两个参数的常数函数 $2$ 是 $\operatorname{succ} \circ \operatorname{succ} \circ \operatorname{zero} \circ \operatorname{proj}^2_1$。
2. $h(5, 7) = \operatorname{succ}(\operatorname{succ}(7)) = 9$.
3. 每个初始函数的复合要么是常数函数 $c$，要么具有形式 $x_i + c$，而 $x + y$ 两者都不是：它不是常数函数，且 $x + y = x_1 + c$ 在 $y = c + 1$ 处不成立，$x + y = x_2 + c$ 在 $x = c + 1$ 处不成立。
:::

::: answer chk:prec-recursion
1. $\operatorname{pow} = \operatorname{Rec}(\operatorname{succ} \circ \operatorname{zero}, \operatorname{mult} \circ (\operatorname{proj}^3_3, \operatorname{proj}^3_1))$.
2. $h(x, 0) = x$ 且 $h(x, y + 1) = h(x, y)^2$，所以 $h(2, \cdot) = 2, 4, 16, 256$ 且 $h(x, y) = x^{2^y}$。
3. $3y + 2$ 次调用：$14$ 次用于 $\operatorname{add}(5, 4)$，$17$ 次用于 $\operatorname{add}(4, 5)$。这个次数只取决于第二个参数。
:::

::: answer chk:prec-predicates
1. $\mu y \le 10 \, [\, y^2 > 30 \,] = 6$，因为 $5^2 = 25 \le 30 < 36$。取上界 $4$ 时，没有 $y$ 满足条件，其值为 $4 + 1 = 5$。
2. $w = 0, 1, 2, 3$ 对应的乘积分别是 $1$、$1 \cdot 1 = 1$、$1 \cdot 1 \cdot 0 = 0$ 和 $0$，所以总和是 $2$。
3. $7 = T(3) + 1$，所以 $m + n = 3$ 和 $n = 1$：$\pi_1(7) = 2$ 和 $\pi_2(7) = 1$。然后 $\operatorname{code}(1, 0) = \operatorname{cons}(1, \operatorname{cons}(0, 0)) = \operatorname{cons}(1, 1) = 1 + \pi(1, 1) = 1 + T(2) + 1 = 5$，以及 $\operatorname{lh}(5) = 2$，因为 $\operatorname{tl}(5) = 1$，$\operatorname{tl}(1) = 0$。
:::

::: answer chk:prec-loop
1. 它计算$2x$：$R_0$从$x$开始，循环将其加上$1$，共执行$x$次。在循环体内包含$R_1 \leftarrow R_1 + 1$时，它仍计算$2x$，因为循环在开始时会读取$R_1$一次。
2. $R_0 \leftarrow 0$；$R_2 \leftarrow 0$；$\mathrm{LOOP}\ R_1\ \mathrm{DO}\ R_0 \leftarrow R_2;\ R_2 \leftarrow R_2 + 1\ \mathrm{END}$。第 $i$ 轮结束后，$R_2 = i$ 且 $R_0 = i - 1$，所以程序在 $x \ge 1$ 时以 $R_0 = x - 1$ 结束，在 $x = 0$ 时以 $R_0 = 0$ 结束。
3. 外层循环之前的指令计数为$4$，第 $y$ 轮循环再计数 $4 + y(1 + (y - 1)!)$。因此，对于输入 $0$，FactL 执行 $4$ 条指令；对于输入 $1$，它执行 $4 + 6 = 10$ 条指令；对于输入 $2$，它执行 $10 + 8 = 18$ 条指令。
:::

::: answer chk:prec-course-of-values
1. $\overline{h}(3) = \operatorname{code}(F_2, F_1, F_0) = \operatorname{code}(1, 1, 0) = \operatorname{cons}(1, \operatorname{cons}(1, \operatorname{cons}(0, 0)))$.
2. $g(y, z) = 1$若$y = 0$，且$g(y, z) = \sum_{1 \le i \le y} \operatorname{entry}(z, i)$若$y \ge 1$。数值为$1, 1, 2, 4, 8$，因此$h(4) = 8$。
3. 历史 $\overline{h}(x, y)$ 的长度为 $y$，因此从 $1$ 到 $y$ 的条目依次是数值 $h(x, y - 1)$ 一直到 $h(x, 0)$。对于 $i > y$，由 @prop:prec-coding 中的定义，$\operatorname{entry}$ 等于 $0$。
:::

::: answer chk:prec-ackermann
1. $A(1, 2) = A(0, A(1, 1)) = A(1, 1) + 1$、$A(1, 1) = A(1, 0) + 1$和$A(1, 0) = A(0, 1) = 2$，所以$A(1, 2) = 4 = 2 + 2$。而且$A(2, 0) = A(1, 1) = 3$、$A(2, 1) = A(1, 3) = 5$、$A(2, 2) = A(1, 5) = 7 = 2 \cdot 2 + 3$。
2. 各堆栈依次是 $1, 2$；$0, 1, 1$；$0, 0, 1, 0$；$0, 0, 0, 1$；$0, 0, 2$；$0, 3$；以及 $4$。整个运行需要 $6$ 步，等于 $N(1, 2) = 2 \cdot 2 + 2$。
3. $\operatorname{proj}^1_1$ 的界是 $0$。$\operatorname{succ}$ 的界是 $1$，$\operatorname{proj}^3_3$ 的界是 $0$，所以复合函数的界是 $K + 2 = 3$。对于递归情形，$M = 3$ 且 $K = \max(4, 2) = 4$，所以这个证明给出的界是 $6$。界 $2$ 也成立：$x + y \le 2t < 2t + 3 = A(2, t)$ 在 $t = \max(x, y)$ 下成立。界 $1$ 不成立：$A(1, 2) = 4 = 2 + 2$。
:::

::: answer chk:prec-diagonal
1. $\operatorname{cons}(1, 0) = 1 + \pi(1, 0) = 1 + T(1) = 2$. $\operatorname{cons}(1, 2) = 1 + T(3) + 2 = 9$. $\operatorname{cons}(2, 9) = 1 + T(11) + 9 = 1 + 66 + 9 = 76$.
2. $f_7(7) = \operatorname{proj}^1_1(\operatorname{zero}(7)) = 0$，所以 $d(7) = 1$。
3. 该论证仅针对原始递归函数列表$f_0, f_1, \dots$进行对角化，证明了$d$与其中每一个函数都不同。要证明一个函数与所有全定义可计算函数均不同，就需要一个可计算的包含所有这些函数的列表，而@sec:prec-diagonal的第一个要点表明这样的列表并不存在。此外，$A(n, n)$本身是全定义且可计算的，因此它不可能与自身不同。
:::

## 练习题

::: solution exr:prec-pred
1. 初始函数的复合要么是常数函数，要么具有形式 $x_1 + c$，如 @sec:prec-initial 所示。$\operatorname{pred}$ 不是常数函数，因为 $\operatorname{pred}(0) = 0 \ne 1 = \operatorname{pred}(2)$；它也不是 $x_1 + c$，因为 $\operatorname{pred}(0) = \operatorname{pred}(1)$。
2. $h(0) = 0$、$h(1) = \operatorname{proj}^2_1(0, 0) = 0$、$h(2) = \operatorname{proj}^2_1(1, 0) = 1$ 和 $h(3) = \operatorname{proj}^2_1(2, 1) = 2$。求值时，递归调用一次，三个递推步骤各调用一次，共 $4$ 次。
:::

::: solution exr:prec-ackermann-hand
$A(1, 0) = A(0, 1) = 2$，$A(1, 1) = A(0, A(1, 0)) = 3$，$A(1, 2) = A(0, A(1, 1)) = 4$和$A(1, 3) = A(0, A(1, 2)) = 5 = 3 + 2$。然后$A(2, 0) = A(1, 1) = 3$，$A(2, 1) = A(1, A(2, 0)) = A(1, 3) = 5$和$A(2, 2) = A(1, A(2, 1)) = A(1, 5)$。展开如前，$A(1, 5) = 7 = 2 \cdot 2 + 3$。
:::

::: solution exr:prec-loop-monus
对于 $\operatorname{sg}$：$R_0 \leftarrow 0$；$\mathrm{LOOP}\ R_1\ \mathrm{DO}\ R_0 \leftarrow 0;\ R_0 \leftarrow R_0 + 1\ \mathrm{END}$。对于 $x \mathbin{\dot -} y$，把计算 @chk:prec-loop 中 $\operatorname{pred}$ 的程序放进一个对 $R_2$ 的循环里，并使用在每一轮都会清零的新寄存器：
$$ R_0 \leftarrow R_1;\ \mathrm{LOOP}\ R_2\ \mathrm{DO}\ R_3 \leftarrow 0;\ R_4 \leftarrow 0;\ \mathrm{LOOP}\ R_0\ \mathrm{DO}\ R_3 \leftarrow R_4;\ R_4 \leftarrow R_4 + 1\ \mathrm{END};\ R_0 \leftarrow R_3\ \mathrm{END}. $$
对于输入 $5, 2$，寄存器 $R_0$ 依次取 $5, 4, 3$，结果为 $3$。对于输入 $2, 5$，它依次取 $2, 1, 0, 0, 0, 0$，结果为 $0$。
:::

::: solution exr:prec-divides
用量词表示：$x \mid y$ 当且仅当 $\exists q \le y \, [\, q \cdot x = y \,]$。若 $x \ge 1$ 整除 $y$，则商 $q = y / x$ 不超过 $y$，所以这个界没有遗漏任何情况。对于 $x = 0$，该公式表示 $y = 0$。由 @thm:prec-closure 的第 2 和第 3 部分可知，该谓词是原始递归的。

用余数表示：$\chi(x, y) = \overline{\operatorname{sg}}(\operatorname{rem}(y, x))$。对于 $x \ge 1$，$\operatorname{rem}(y, x) = 0$ 当且仅当 $x \mid y$。对于 $x = 0$，@sec:prec-predicates 中的公式给出 $\operatorname{rem}(y, 0) = y \mathbin{\dot -} 0 = y$，它等于 $0$ 当且仅当 $y = 0$。因此，两种方法对所有 $x$ 和 $y$ 都一致。
:::

::: solution exr:prec-prime-bound
1. 数 $N = p_0 \cdots p_n + 1 \ge 2$ 有一个质因数 $q$。对于每个 $p_i$，它除以 $N$ 的余数都是 $1$，所以 $q$ 不是其中任何一个，于是 $q > p_n$。因此 $p_{n + 1} \le q \le N$。现在 $p_0 = 2 = 2^{2^0}$，并且如果 $p_i \le 2^{2^i}$ 对所有 $i \le n$ 都成立，那么
$$ p_{n + 1} \le 2^{2^0 + 2^1 + \cdots + 2^n} + 1 = 2^{2^{n + 1} - 1} + 1 \le 2^{2^{n + 1}}. $$
2. 在它下方恰好有 $n$ 个素数的素数 $y$，就是 $p_n$，且 $p_n \le 2^{2^n}$。所以
$$ p_n = \mu y \le 2^{2^n} \, \Bigl[\, y \text{ prime} \wedge \sum_{z < y} \chi_{\mathrm{prime}}(z) = n \,\Bigr], $$
这是一个有界最小化，其界为原始递归函数 $n \mapsto 2^{2^n}$，所作用的谓词由 @thm:prec-closure 构建。
:::

::: solution exr:prec-row-three
对 $n$ 归纳。$A(3, 0) = A(2, 1) = 5 = 2^3 - 3$。若 $A(3, n) = 2^{n + 3} - 3$，则 $A(3, n + 1) = A(2, A(3, n)) = 2(2^{n + 3} - 3) + 3 = 2^{n + 4} - 3$。
:::

::: solution exr:prec-ackermann-rows
1. 对 $n$ 归纳。$A(4, 0) = A(3, 1) = 2^4 - 3 = 13$，且 $2 \uparrow\uparrow 3 = 2^{2^2} = 16$。若 $A(4, n) = 2 \uparrow\uparrow (n + 3) - 3$，则由 @exr:prec-row-three
$$ A(4, n + 1) = A(3, A(4, n)) = 2^{A(4, n) + 3} - 3 = 2^{2 \uparrow\uparrow (n + 3)} - 3 = 2 \uparrow\uparrow (n + 4) - 3. $$
2. $A(4, 2) = 2^{65\,536} - 3$。因为 $65\,536 \log_{10} 2 \approx 19\,728.3$，幂 $2^{65\,536}$ 约为 $2.0 \cdot 10^{19\,728}$，减去 $3$ 不改变其位数：$19\,729$。
:::

::: solution exr:prec-fibonacci
当 $y \le 1$ 时，取 $g(y, z) = y$；当 $y \ge 2$ 时，取 $g(y, z) = \operatorname{entry}(z, 1) + \operatorname{entry}(z, 2)$。这是分情况定义。那么 $\overline{F}(4)$ 是 $(F_3, F_2, F_1, F_0) = (2, 1, 1, 0)$ 的编码。历史会把所有先前的值从一步传到下一步，而数对 $a, b$ 只保留最后两个值。两者都是原始递归的，而数对更省：它的编码保持很小，而历史随每一步增长。
:::

::: solution exr:prec-rows-pr
1. 第$0$行是$\operatorname{succ}$。如果第$A_m$行有项$t_m$，那么第$m + 1$行是$t_{m + 1} = \operatorname{Rec}(A(m, 1), t_m \circ \operatorname{proj}^2_2)$：它从$A(m + 1, 0) = A(m, 1)$这个固定数值开始，其步长为$h(n + 1) = A_m(h(n))$，即@eq:prec-ackermann。
2. 每一行都有其对应的项，且$t_{m + 1}$包含$t_m$，因此各项随$m$增长。一个二元原始递归函数必须由一项给出，其中$m$是参数，而非项的一部分。@thm:prec-ackermann-not-pr表明不存在单一的项可以满足这一要求。
:::

::: solution exr:prec-ackermann-steps
$N(1, 0) = 1 + N(0, 1) = 2$，和$N(1, n + 1) = 1 + N(1, n) + N(0, A(1, n)) = N(1, n) + 2$，所以$N(1, n) = 2n + 2$。然后$N(2, 0) = 1 + N(1, 1) = 5$和
$$ N(2, n + 1) = 1 + N(2, n) + N(1, 2n + 3) = N(2, n) + 4n + 9. $$
公式 $2n^2 + 7n + 5$ 等于 $5$ 在 $n = 0$ 处的值，从 $n$ 到 $n + 1$ 之间增长了 $2(2n + 1) + 7 = 4n + 9$。其在 $n \le 5$ 处的值 $5, 14, 27, 44, 65, 90$ 如表所示。
:::

::: solution exr:prec-diagonal-max
1. 为计算$D(x)$，先依照@thm:prec-diagonal的证明求出$f_0, \dots, f_x$的码值，将每个码值代入$x$，取最大值再加上$1$。每一个一元原始递归函数$f$都是某个$f_e$，而对于$x \ge e$，最大值包含$f_e(x)$，因此$D(x) > f(x)$。
2. 若$D = f_e$，则由第一部分得$D(e) > f_e(e) = D(e)$，这为假。该论证是对角论证，但其结论涉及增长，如@thm:prec-ackermann-dominates：$D$最终超过每一个原始递归函数，正如$n \mapsto A(n, n)$所展示的那样。
:::

::: solution exr:prec-loop-depth-one
我们证明：每个深度至多为$1$的程序$P$，都有一个常数$c_P \ge 1$，具有如下性质：如果开始时每个寄存器的值至多为$B \ge 1$，结束时每个寄存器的值至多为$c_P B$。对于$R_i \leftarrow 0$和$R_i \leftarrow R_j$，取$c = 1$。对于$R_i \leftarrow R_i + 1$，只需注意$B + 1 \le 2B$，所以$c = 2$。对于指令序列，把常数相乘。对于循环$\mathrm{LOOP}\ R_i\ \mathrm{DO}\ Q\ \mathrm{END}$，设$Q$的深度为$0$，其中有$q$条指令：每一遍至多使最大寄存器的值增加$q$，因为只有自增会使其增大，而复制不会使它超过原值。该循环至多执行$B$遍，因此结束时每个寄存器的值至多为$B + qB$，取$c = 1 + q$。

开始时寄存器中存放$x_1, \dots, x_k$和零，所有值都小于等于$B = \max x + 1$。所以$f(x) \le c_P (\max x + 1)$。如果一个深度为$1$的程序能计算$x \cdot y$，那么对所有$n$都有$n^2 \le c_P (n + 1)$，但这对$n = c_P + 1$不成立，此时$n^2 = c_P n + n > c_P n + c_P$。
:::

::: solution exr:prec-loop-while
1. 取两个新寄存器$T$和$U$，指令$R_i \leftarrow R_i \mathbin{\dot -} 1$变为$T \leftarrow 0;\ U \leftarrow 0;\ \mathrm{LOOP}\ R_i\ \mathrm{DO}\ T \leftarrow U;\ U \leftarrow U + 1\ \mathrm{END};\ R_i \leftarrow T$，$\mathrm{IF}\ R_i = 0\ \mathrm{THEN}\ Q\ \mathrm{END}$变为$T \leftarrow 0;\ T \leftarrow T + 1;\ \mathrm{LOOP}\ R_i\ \mathrm{DO}\ T \leftarrow 0\ \mathrm{END};\ \mathrm{LOOP}\ T\ \mathrm{DO}\ Q\ \mathrm{END}$。最后一个循环在$R_i = 0$时执行$Q$一次，否则永不执行。每次翻译都会先清空所用的新寄存器，因此它也能在循环内使用。把每条新指令都替换掉，就得到一个计算同一函数的LOOP程序。
2. 将@alg:prec-ackermann的栈以代码形式保存在寄存器$Z$中，栈顶在前。步骤的编码是一个原始递归函数$\operatorname{step}(z)$，根据$\operatorname{hd}(\operatorname{tl}(z)) = 0$和$\operatorname{hd}(z) = 0$分情况处理，并结合$\operatorname{cons}$，如@exr:prec-ackermann-graph所示，$\operatorname{sg}(\operatorname{lh}(z) \mathbin{\dot -} 1)$也是如此。由@thm:prec-loop可知，每个函数都有一个LOOP程序，该程序作为子程序在前述证明中运行。该程序设置$Z \leftarrow \operatorname{code}(R_2, R_1)$和$F \leftarrow \operatorname{sg}(\operatorname{lh}(Z) \mathbin{\dot -} 1)$，然后执行$\mathrm{WHILE}\ F \ne 0\ \mathrm{DO}\ Z \leftarrow \operatorname{step}(Z);\ F \leftarrow \operatorname{sg}(\operatorname{lh}(Z) \mathbin{\dot -} 1)\ \mathrm{END}$，最后以$R_0 \leftarrow \operatorname{hd}(Z)$结束。由@prop:prec-ackermann-computable可知，它最终停机并输出$A(x_1, x_2)$。程序$R_0 \leftarrow 0;\ R_0 \leftarrow R_0 + 1;\ \mathrm{WHILE}\ R_0 \ne 0\ \mathrm{DO}\ R_0 \leftarrow R_0 + 1\ \mathrm{END}$永远不会停机。因此，WHILE程序计算的函数比LOOP程序更多，且其部分运行不会终止。
:::

::: solution exr:prec-ackermann-graph
1. 一步只改变最内层的应用$A(a_j, b)$。若$a_j = 0$，则把它替换为$b + 1 = A(0, b)$。若$a_j > 0$且$b = 0$，则替换为$A(a_j - 1, 1) = A(a_j, 0)$。其余情况替换为$A(a_j - 1, A(a_j, b - 1)) = A(a_j, b)$。每一种替换都是@eq:prec-ackermann的等式，所以值不变。由@prop:prec-ackermann-monotone的第1部分，每次应用$j$至少使值增加$1$，因此值至少为$b + j$。
2. 第一个栈$m, n$的值是$A(m, n) = v$，以后的每个栈也都是这个值。所以$b + j \le v$：这个栈有$j + 1 \le v + 1$个数，且$b \le v$。栈顶以下的数$a_i$都不超过$m$；因为一步只可能在栈顶以下压入$m' - 1$和$m'$两个数，而那里的$m'$是本来就有的。在栈顶以下放$j$个数的栈，至多有$(m + 1)^j (v + 1)$种选择，且$\sum_{j \le v} (m + 1)^j (v + 1) \le (v + 1)^2 (m + 1)^v$。该运行会停机，所以不会出现重复的栈：栈一旦重复，它之后的过程也会重复。因此该运行所需的步数少于$K(m, v)$。
3. 将栈$a_1, \dots, a_j, b$编码为$z = \operatorname{code}(b, a_j, \dots, a_1)$。令$b = \operatorname{hd}(z)$、$a = \operatorname{hd}(\operatorname{tl}(z))$和$r = \operatorname{tl}(\operatorname{tl}(z))$，定义$\operatorname{step}(z)$为：若$\operatorname{lh}(z) < 2$，则为$z$；否则，若$a = 0$，则为$\operatorname{cons}(b + 1, r)$；若$a > 0 = b$，则为$\operatorname{cons}(1, \operatorname{cons}(a - 1, r))$；若$a, b > 0$，则为$\operatorname{cons}(b - 1, \operatorname{cons}(a, \operatorname{cons}(a - 1, r)))$。这是分情况定义，因此是原始递归的；$\operatorname{run}(z, t)$也是原始递归的，它是把该步骤应用$t$次的函数，由对$t$的原始递归给出。现在
$$ A(m, n) = v \iff \operatorname{run}\bigl(\operatorname{code}(n, m), K(m, v)\bigr) = \operatorname{code}(v). $$
若左边成立，该过程在$K(m, v)$步内以$v$结束，并保持不变。若右边成立，该过程以$v$结束，因此$A(m, n) = v$。右边是关于$m, n, v$的原始递归谓词。
4. 一个搜索$\mu v \le b(m, n) \, [A(m, n) = v]$需要一个原始递归界限$b(m, n) \ge A(m, n)$。有了这样的界限，$n \mapsto A(n, n)$将是原始递归的，这与@thm:prec-ackermann-not-pr相矛盾。因此，没有原始递归函数能限制$A$，图是简单的，而函数则不是。
:::

::: solution exr:prec-ackermann1928
1. 该论文为$n \ge 3$定义了$\varphi(a, b, 0) = a + b$、$\varphi(a, 0, 1) = 0$、$\varphi(a, 0, 2) = 1$、$\varphi(a, 0, n) = a$，并定义$\varphi(a, b + 1, n + 1) = \varphi(a, \varphi(a, b, n + 1), n)$。第$1$级是把$a$加到前一个值上，从$0$开始，因此$\varphi(a, b, 1) = a \cdot b$。第$2$级是乘以$a$，从$1$开始，因此$\varphi(a, b, 2) = a^b$。第$3$级是把$a$提升到前一个值次方，从$a$开始，因此$\varphi(a, b, 3)$是由$b + 1$个$a$组成的幂塔。
2. 概括地说，阿克曼证明：本章用递归构造出的每个函数，都被某个固定层级的$\varphi$所限制。证明是对函数的定义作归纳。函数$\varphi$本身则不受限制，因为它的层级是它的一个参数。这就是@thm:prec-ackermann-dominates的思路，只是用$\varphi$的层级代替了$A$的行。
:::

::: solution exr:prec-peter1935
1. 彼得把各行写成函数$\varphi_m$，从$\varphi_0(n) = 2n + 1$开始，采用$\varphi_{m + 1}(0) = \varphi_m(1)$和$\varphi_{m + 1}(n + 1) = \varphi_m(\varphi_{m + 1}(n))$[@peter1935，第56页]。罗宾逊保留最后两个方程，把各行写成一个二元函数，并把第一行换成$A(0, n) = n + 1$[@robinson1948]。作了这些选择后，每一行都是前一行的迭代，起点为$1$，如@eq:prec-ackermann-iterate所示。这样得到的第$1$行和第$2$行分别是$n + 2$和$2n + 3$，而@sec:prec-ackermann的证明只需这三个方程。
2. 对角论证需要一个原始递归函数的列表，以及一种计算第$e$个函数在$x$处取值的方法。@thm:prec-diagonal从项的编码得到这个列表，并用一个带栈的程序求值。彼得写作于1936年可计算性定义之前，因此不能借助程序。她必须证明，她的对角函数可以由一组递归方程给出，而这种递归比原始递归更一般。思路是相同的：改动第$e$个函数的第$e$个值。
:::

::: solution exr:prec-compute
1. 测试`TestAckermann`把`AckStack`与`Ack`对比，也就是@eq:prec-ackermann-iterate和`AckSteps`在$m \le 3$和$n \le 6$时的各行；`TestStackTrace`则打印$n \le 5$的步骤和高度。当$m \ge 1$时，高度为$A(m, n)$；当$m = 0$时，栈中的数从不超过最开始的2个，所以高度为$2$。
2. 不加`-short`时，`TestAckermann`运行`AckStack(4, 1, nil)`：对$65\,533$要运行$2\,862\,984\,010$步，栈中最多有$65\,533$个数。在繁忙的服务器上，这个测试用了约一分钟。一步最多压入一个比它所弹出的数更大的数，即$n' + 1$，所以栈中的最大数每步至多增加$1$。它从$4$开始，最后达到$A(4, 2) = 2^{65\,536} - 3$，所以该运行至少需要$2^{65\,536} - 7$步，远超任何计算机能做到的步数。
3. 测试`TestCalls`检查：程序会不会调用$\operatorname{mult}(3, 4) = 12$共$58$次；在较小的$x$和$y$时，计数是否为$2 + y(3x + 5)$；以及会不会调用$4! = 24$共$178$次。
:::

::: solution exr:prec-lean
`exists_lt_ack_of_nat_primrec`说：若对`f : ℕ → ℕ`有`Nat.Primrec f`，则`∃ m, ∀ n, f n < ack m n`。这就是$k = 1$时的@thm:prec-ackermann-dominates。Mathlib的`Nat.Primrec`处理一元函数，多个参数用配对编码，所以一个参数就够了。`ack_three`给出`ack 3 n = 2 ^ (n + 3) - 3`，`norm_num`用它改写并完成其中的算术。（`ack_three`是一个`simp`引理，所以只用`simp`也能完成目标。）

```lean
import Mathlib

example : ack 3 2 = 29 := by
  norm_num [ack_three]

#check @exists_lt_ack_of_nat_primrec
#check @not_primrec₂_ack
```
:::
