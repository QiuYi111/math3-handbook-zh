---
title: 答案与解法
---

## 自我检测

::: answer chk:ytab-opening
1. 第一列包含$1$和另外两个数，这些表格分别是$12|34|5$、$12|35|4$、$13|24|5$、$13|25|4$和$14|25|3$。这样的表格共有$5$个。
2. 行是$\{1, 3\}$和$\{2, 4\}$，所以$R_t = \{1, (1\ 3), (2\ 4), (1\ 3)(2\ 4)\}$。列是$\{1, 2\}$和$\{3, 4\}$，所以$C_t = \{1, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$。
3. 反射把$t$的第$j$列送到$t'$的第$j$行，其中的数字相同。所以，保持$t$每一列不变的置换，正是保持$t'$每一行不变的置换。
:::

::: answer chk:ytab-specht
1. 这里 $C_t = \{1, (1\ 2)\}$，且 $(1\ 2)t = 23|1$。所以 $e_t = \{13|2\} - \{23|1\}$。
2. 如果对$q, q' \in C_t$中的【2′】都有$\{qt\} = \{q't\}$，那么$q^{-1}q' \in R_t \cap C_t = 1$。所以$e_t$中有$|C_t|$个【4′】。 $(3, 2)$的各列长度为$2, 2, 1$，由此得到$2! \cdot 2! = 4$。对于$(2, 2, 1)$，各列长度为$3, 2$，由此得到$3! \cdot 2! = 12$。
3. 我们有$e_{12|3} = \{12|3\} - \{23|1\}$、$e_{23|1} = \{23|1\} - \{13|2\}$和$e_{31|2} = \{13|2\} - \{12|3\}$。它们的和是$0$。
:::

::: answer chk:ytab-submodule
1. 这里 $\kappa_t = 1 - (1\ 3)$，且 $(1\ 3)$ 固定 $\{13|2\}$。所以 $\kappa_t\{s\} = \{13|2\} - \{13|2\} = 0$。数字 $1$ 和 $3$ 位于 $s$ 的一行和 $t$ 的一列，正如第1部分所预言的那样。
2. $M^{(2, 2)}$的一个子模若同构于$S^{(2, 1, 1)}$，就给出一个非零同态$S^{(2, 1, 1)} \to M^{(2, 2)}$。那么$(2, 1, 1) \trianglerighteq (2, 2)$。但部分和依次是$2, 3$，与$2, 4$矛盾，所以不成立。
3. $M^{(n - 1, 1)} = \mathbb{C}^n$，而$S^{(n - 1, 1)}$是坐标和为$0$的向量空间。它的正交补是$(1, 1, \dots, 1)$张成的直线。
:::

::: answer chk:ytab-basis
1. $m_{1k}$ 在 $k = 1, 2, 3, 4$ 的取值分别为：在 $\{13|24\}$ 处为 $1, 1, 2, 2$，在 $\{14|23\}$ 处为 $1, 1, 1, 2$，在 $\{23|14\}$ 处为 $0, 1, 2, 2$。因此 $\{13|24\} \trianglerighteq \{14|23\}$。表格 $\{14|23\}$ 和 $\{23|14\}$ 不可比较，因为在 $k = 1$ 处 $1 > 0$，而在 $k = 3$ 处 $1 < 2$。
2. $21|3$ 的列是 $\{2, 3\}$，所以 $e_{21|3} = \{12|3\} - \{13|2\}$。由于 $e_{12|3} = \{12|3\} - \{23|1\}$ 和 $e_{13|2} = \{13|2\} - \{23|1\}$，得到 $e_{21|3} = e_{12|3} - e_{13|2}$。
3. 乘积为 $\begin{pmatrix} 0 & 1 \\ -1 & -1 \end{pmatrix}$，它是 $(1\ 2)(2\ 3) = (1\ 2\ 3)$ 对应的矩阵。它的迹为 $-1$，$\chi^{(2, 1)}$ 在 $3$-循环处的取值为 $-1$。
:::

::: answer chk:ytab-rules
1. $(3, 2)$ 的角位于第 $1$ 行和第 $2$ 行。去掉这些角后剩下 $(2, 2)$ 和 $(3, 1)$。所以限制是 $\chi^{(2, 2)} + \chi^{(3, 1)}$，其次数为 $5 = 2 + 3$。
2. 前两个 $1$ 构成第一行的开头。填法有 $112|23$ 和 $113|22$，所以 $K_{(3, 2)(2, 2, 1)} = 2$。
3. $K_{\lambda(2, 2)} \ne 0$ 需要 $\lambda \trianglerighteq (2, 2)$，所以 $\lambda = (4), (3, 1), (2, 2)$。填法 $1122$、$112|2$ 和 $11|22$ 给出 $\xi^{(2, 2)} = \chi^{(4)} + \chi^{(3, 1)} + \chi^{(2, 2)}$。
:::

::: answer chk:ytab-hooks
1. 第一行的钩长为 $4, 2$，第二行为 $3, 1$，第三行为 $1$。所以 $f^{(2, 2, 1)} = 120/24 = 5$。
2. 格子 $(1, 1)$ 的钩长为 $n$，第一行其余格子的钩长为 $n - 2, n - 3, \dots, 1$，格子 $(2, 1)$ 的钩长为 $1$。所以 $f^{(n - 1, 1)} = n!/(n \cdot (n - 2)!) = n - 1$。
3. $(1, 1)$ 的钩有 $7$ 个格子，所以游走以概率 $1/6$ 移到其余 $6$ 个格子中的每一个。
:::

::: answer chk:ytab-mn
1. 唯一符合的是第二行，它去掉后留下 $(3)$，高度为 $0$。格子 $(1, 3)$ 和 $(2, 2)$ 不相邻，其他配对去掉后不构成图示。
2. 由1，$\chi^{(3, 2)}$ 在 $(2, 2, 1)$ 处的值等于 $\chi^{(3)}$ 在 $(2, 1)$ 处的值，即 $1$。
3. $(2, 1, 1) = (4 - 2, 1^2)$，所以 $\chi^{(2, 1, 1)}$ 在$4$-循环处的值为 $(-1)^2 = 1$。$(2, 2)$ 不是钩，因此 $\chi^{(2, 2)}$ 在该处的值为 $0$。
:::

## 习题

::: solution exr:ytab-small-shapes
对于 $(2, 2)$，表格是 $12|34$ 和 $13|24$。对于 $(3, 1, 1)$，第一列是 $1, a, b$，其中 $2 \le a < b \le 5$，其余数字填入第一行：$123|4|5$、$124|3|5$、$125|3|4$、$134|2|5$、$135|2|4$ 和 $145|2|3$。钩长为 $3, 2, 2, 1$ 和 $5, 2, 1, 2, 1$，所以公式给出 $24/12 = 2$ 和 $120/20 = 6$。
:::

::: solution exr:ytab-hook-lengths
对于 $(3, 3)$，钩长为 $4, 3, 2$ 和 $3, 2, 1$，乘积为 $144$，所以 $f^{(3, 3)} = 720/144 = 5$。对于 $(4, 2, 1)$，钩长依次为 $6, 4, 2, 1$、$3, 1$、$1$，乘积为 $144$，所以 $f^{(4, 2, 1)} = 5040/144 = 35$。
:::

::: solution exr:ytab-polytabloid-21
$t = 31|2$ 的列是 $\{3, 2\}$，且 $(2\ 3)t = 21|3$。所以 $e_t = \{13|2\} - \{12|3\}$。结合 $e_{12|3} = \{12|3\} - \{23|1\}$ 和 $e_{13|2} = \{13|2\} - \{23|1\}$，这就是 $e_t = e_{13|2} - e_{12|3}$。
:::

::: solution exr:ytab-kostka-four
把划分列为 $(4), (3, 1), (2, 2), (2, 1, 1), (1^4)$。矩阵 $(K_{\lambda\mu})$ 的行，在 $\lambda$ 和 $\mu$ 均按此顺序排列时，依次为 $1, 1, 1, 1, 1$；$0, 1, 1, 2, 3$；$0, 0, 1, 1, 2$；$0, 0, 0, 1, 3$；$0, 0, 0, 0, 1$。例如，$K_{(3, 1)(1^4)} = 3$ 计数了 $123|4$、$124|3$ 和 $134|2$。按列读，$\xi^{(3, 1)} = \chi^{(4)} + \chi^{(3, 1)}$、$\xi^{(2, 2)} = \chi^{(4)} + \chi^{(3, 1)} + \chi^{(2, 2)}$ 和 $\xi^{(2, 1, 1)} = \chi^{(4)} + 2\chi^{(3, 1)} + \chi^{(2, 2)} + \chi^{(2, 1, 1)}$ 依次如 @sec:symr-tables 所示。最后一列给出正则特征标 $\chi^{(4)} + 3\chi^{(3, 1)} + 2\chi^{(2, 2)} + 3\chi^{(2, 1, 1)} + \chi^{(1^4)}$。
:::

::: solution exr:ytab-lean-transpose
```lean
import Mathlib.Combinatorics.Young.YoungDiagram

example (μ ν : YoungDiagram) (h : μ.transpose = ν.transpose) : μ = ν := by
  rw [← YoungDiagram.transpose_transpose μ, h, YoungDiagram.transpose_transpose]
```
第一次改写把目标变成 `μ.transpose.transpose = ν`。再用假设，就变成 `ν.transpose.transpose = ν`，引理随即完成证明。
:::

::: solution exr:ytab-n-cycle-mn
大小为 $n$ 的 $\lambda \vdash n$ 型边条是 $\lambda/\emptyset$，即整个图示。它是连通的，所以它是边条当且仅当没有 $2 \times 2$ 方块，即$\lambda_2 \le 1$且$\lambda = (n - k, 1^k)$。它覆盖了 $k + 1$ 行，因此高度为 $k$。令 $\rho = (n)$ 时，规则对这个 $\lambda$ 给出 $\chi^\lambda(c) = (-1)^k\chi^\emptyset = (-1)^k$，而对另一个 $\lambda$ 给出空和 $0$。
:::

::: solution exr:ytab-sum-squares-lattice
对于$\lambda \vdash n + 1$，互反律与分支法则给出$\langle \operatorname{Ind}\chi^\mu, \chi^\lambda \rangle = \langle \chi^\mu, \operatorname{Res}\chi^\lambda \rangle$，当$\lambda$包含$\mu$时为$1$，否则为$0$。$\operatorname{Ind}\chi^\mu$的度数为$[S_{n + 1} : S_n]f^\mu = (n + 1)f^\mu$，因此$\sum_{\lambda \text{ covers } \mu} f^\lambda = (n + 1)f^\mu$。然后
$$ \sum_{\lambda \vdash n + 1}(f^\lambda)^2 = \sum_\lambda f^\lambda\sum_{\lambda \text{ covers } \mu} f^\mu = \sum_{\mu \vdash n} f^\mu\sum_{\lambda \text{ covers } \mu} f^\lambda = (n + 1)\sum_\mu (f^\mu)^2 , $$
由$(f^{(1)})^2 = 1$归纳得$n!$。
:::

::: solution exr:ytab-standard-rep
形状为$(n - 1, 1)$的标准表，其第一列是$1, k$，其中$2 \le k \le n$，所以由@sec:ytab-specht得$e_t = v_k - v_1 = b_k$。设$c = (1\ 2\ \cdots\ n)$。则$cv_k = v_{k + 1}$，其中$v_{n + 1} = v_1$。所以对$k < n$，有$cb_k = v_{k + 1} - v_2 = b_{k + 1} - b_2$，且$cb_n = v_1 - v_2 = -b_2$。$b_k$所在的列中，$-1$在$b_2$所在的行，而对$k < n$，$1$在$b_{k + 1}$所在的行。唯一不为$0$的对角元是位于$b_2$处的$-1$。所以迹为$-1$，由@prop:ytab-n-cycle取$k = 1$得$\chi^{(n - 1, 1)}(c)$。
:::

::: solution exr:ytab-straighten
设$t = 123|54$。它的第二行在第$1$列有下降，因此取$A = \{5\}$和$B = \{2, 4\}$。Garnir 关系为$e_t = e_{(2\ 5)t} + e_{(4\ 5)t} = e_{153|24} + e_{123|45}$。整理第二列得$e_{153|24} = -e_{143|25}$。现在$143|25$的第一行有下降$4 > 3$，位于第$2$列。取$A = \{4, 5\}$和$B = \{3\}$：$e_{143|25} = e_{134|25} + e_{145|23}$，且$e_{145|23} = -e_{135|24}$。合起来，
$$ e_{123|54} = e_{123|45} - e_{134|25} + e_{135|24} . $$
:::

::: solution exr:ytab-conjugate
把形状为$\lambda$的标准表按对角线镜像，得到$\lambda'$的一个填充：其行是原来的列，其列是原来的行，所以仍是标准的。镜像两次得到原表，所以这是一个双射。对于公式部分，$\lambda$中的钩$(i, j)$镜像为$\lambda'$中的钩$(j, i)$，所以钩长的乘积相等。由@prop:symr-conjugate，$\chi^{\lambda'}(1) = \varepsilon(1)\chi^\lambda(1) = \chi^\lambda(1)$，这就是同一事实。
:::

::: solution exr:ytab-dominance-tabloids
1. 托布利德$\{t\}$的各行是$\{1, 3\}$和$\{2\}$，$s = (2\ 3)t$给出托布利德$\{s\}$，其各行是$\{1, 2\}$和$\{3\}$。对于$r = 1, 2, 3$，第一行的$m_{1r}(t) = 1, 1, 2$和$m_{1r}(s) = 1, 2, 2$都不超过$r$。两个表都满足$m_{2r} = r$。所以对所有$i$和$r$有$m_{ir}(s) \ge m_{ir}(t)$，仅在$i = 1$、$r = 2$处为严格不等式。这是证明中$a = 1$、$b = 2$和$k \le r < l$的情形，所以$\{s\} \triangleright \{t\}$。
2. 设$t$的各行为$3\ 1$和$2$。其第一列中$3$在$2$上方，所以$t$不是标准的。于是$q = (2\ 3)$属于$C_t$，且$qt$的各行为$2\ 1$和$3$。所以$\{t\}$的各行为$\{1, 3\}$和$\{2\}$，而$\{qt\}$的各行为$\{1, 2\}$和$\{3\}$。这些是第 1 部分的托布利德，所以$\{qt\} \triangleright \{t\}$。在引理的证明中，消去$qt$的逆序后得到列递增的表，它正是$t$仅当$t$是标准的。
:::

::: solution exr:ytab-hooks-ten
`TestHooks` 中的测试`TestHooks`，位于`examples/A8/young/young_test.go`，列出$10$的$42$个满足`symmetric.Partitions(10)`的分拆，对`Dim`的平方求和，再与$10! = 3628800$比较。最大值是$f^{(4, 3, 2, 1)} = 768$，而$10$的其他分拆都达不到它。该测试只检查平方和；两个最大值来自同一列表的排序。下一个值是$567$，出现在$(5, 3, 1, 1)$及其共轭$(4, 2, 2, 1, 1)$处。
:::

::: solution exr:ytab-submodule-field
设$u = \{1|2\}$，$w = \{2|1\}$，所以$M^{(1, 1)} = \mathbb{F}_2u \oplus \mathbb{F}_2w$，而$(1\ 2)$交换$u$和$w$。

1. 对于$t = 1|2$，$e_t = u - w = u + w$，而$S^{(1, 1)}$是$u + w$张成的直线。于是$\langle u + w, u + w \rangle = 1 + 1 = 0$。
2. 维数为$1$的子模由被$(1\ 2)$固定的向量$au + bw$张成，所以$a = b$，且这样的直线只有$S^{(1, 1)}$。所以不存在补子模。
3. 第一部分使用了$S^\lambda \cap (S^\lambda)^\perp = 0$，第二部分使用了$M^\lambda = S^\lambda \oplus (S^\lambda)^\perp$。两者都失败了，因为该形式不是正定的。这里$S^{(1, 1)}$仍然不可约，但它是一个平凡模，$S^{(2)}$也是如此。
:::

::: solution exr:ytab-branching-young
1. 在一个内容为$(\mu, 1)$的$\lambda$填表中，最大的项$l + 1$出现一次。由于行弱递增，它结束所在行；由于列严格递增，它结束所在列。因此它位于一个角落，移除它后得到一个内容为$\mu$、被$\lambda$覆盖的$\nu$填表。这是一个双射。
2. Young 子群$S_{(\mu, 1)} = S_\mu \times S_1$位于$S_{n - 1}$中。由@prop:indr-transitivity，$\operatorname{Ind}_{S_\mu \times 1}^{S_n}1 = \operatorname{Ind}_{S_{n - 1}}^{S_n}\operatorname{Ind}_{S_\mu}^{S_{n - 1}}1$。
3. 由 Young 规则和第 1 条，$\sum_\nu K_{\nu\mu}\operatorname{Ind}\chi^\nu = \xi^{(\mu, 1)} = \sum_\nu K_{\nu\mu}\sum_{\lambda \text{ covers } \nu}\chi^\lambda$。$S_{n - 1}$的 Kostka 矩阵可逆，所以$\operatorname{Ind}\chi^\nu = \sum_{\lambda \text{ covers } \nu}\chi^\lambda$。由互反性，若$\lambda$覆盖$\nu$，则$\langle \operatorname{Res}\chi^\lambda, \chi^\nu \rangle$为$1$，否则为$0$；对特征标这正是@thm:ytab-branching。
:::

::: solution exr:ytab-hook-frobenius
在第$i$行中，钩长$h(i, c)$随$c$严格递减，且$h(i, 1) = \lambda_i + k - i = l_i$。对$j > i$，数$l_i - l_j$互不相同，并落在$1, \dots, l_i$中。合计有$\lambda_i + (k - i) = l_i$个数。假设$h(i, c) = l_i - l_j$，其中$j > i$。则$\lambda'_c - j = c - 1 - \lambda_j$。若$\lambda_j \ge c$，则方格$(j, c)$在$\lambda$中，所以左边$\ge 0$，右边$< 0$。若$\lambda_j < c$，则左边$< 0$，右边$\ge 0$。所以这$l_i$个数互不相同，并且恰好是$1, \dots, l_i$。第$i$行钩长的乘积为$l_i!/\prod_{j > i}(l_i - l_j)$，而@thm:ytab-hook-length给出该公式。
:::

::: solution exr:ytab-basis-count
1. 设$\mu$有$d$种不同的部分大小。每种大小的最后一行都以一个可去方格结尾，所以这样的方格有$d$个。每种大小的第一行末尾都可以添加一个方格，最后一行下方也可以添加，所以可添方格有$d + 1$个。$\mu$在$DU\mu$中的系数是可添方格数，在$UD\mu$中的系数是可去方格数。对于与$\kappa \ne \mu$大小相同的方格，$DU\mu$中的系数是同时覆盖二者的$\lambda$的个数。若$\kappa$和$\mu$各向一个方向相差一个方格，该值为$1$，否则为$0$。对$UD\mu$同样成立，只需用$\mu \cap \kappa$代替$\mu \cup \kappa$。所以$DU - UD = 1$。
2. $U^n\emptyset$中$\lambda$的系数等于从$\emptyset$到$\lambda$的路径数。由第 1 条及归纳法，$DU^m = U^mD + mU^{m - 1}$。由于$D\emptyset = 0$，所以$D^nU^n\emptyset = nD^{n - 1}U^{n - 1}\emptyset = \dots = n!\,\emptyset$。
3. 当分拆标准正交时，$D$是$U$的伴随。所以$\sum_\lambda (f^\lambda)^2 = \langle U^n\emptyset, U^n\emptyset \rangle = \langle D^nU^n\emptyset, \emptyset \rangle = n!$。由独立性得$\dim S^\lambda \ge f^\lambda$。由@thm:ytab-irreducible和@cor:chor-sum-squares，$\sum_\lambda (\dim S^\lambda)^2 = n! = \sum_\lambda (f^\lambda)^2$。所以对每个$\lambda$有$\dim S^\lambda = f^\lambda$，且标准多表板张成。
:::

::: solution exr:ytab-mn-proof
这见于@sagan2001第4章。

1. 沿$\lambda$的右下边界，从第一列底部走到最后一列顶部，其中$k$个向上步和$\lambda_1$个向右步，依次编号为$0, 1, 2, \dots$。在第$i$行的向上步之前，有$\lambda_i$个向右步和下面各行的$k - i$个向上步，所以它的位置是$l_i$。要把大小为$r$的边条切下来，需把一个向上步从位置$l$移到空位$l - r$，再把该空位的向右步移到$l$。边条的各行是这两个位置之间的向上步再加上被移的那一步，所以高度就是$L$中严格位于$l - r$和$l$之间的元素个数。
2. 由@exr:symr-frobenius-formula，$\chi^\lambda(\rho) = \sum_w \varepsilon(w)\xi^{\lambda + \delta - w(\delta)}(\rho)$，而$\xi^\alpha(\rho)$是$x^\alpha$在$P = \prod_m p_{\rho_m}$中的系数，其中$p_r = x_1^r + \dots + x_k^r$。所以$\chi^\lambda(\rho)$是$x^{\lambda + \delta}$在$\sum_w \varepsilon(w)x^{w(\delta)}P = \det(x_i^{k - j})P = \prod_{i < j}(x_i - x_j)P$中的系数，且$\lambda + \delta = (l_1, \dots, l_k)$。
3. 写$P = p_{\rho_1}P'$和$F = \prod_{i < j}(x_i - x_j)P'$。$x^L$在$p_{\rho_1}F$中的系数是对$i$求和，每一项是$x^{L - \rho_1e_i}$在$F$中的系数。多项式$F$是交错的。因此，若$l_i - \rho_1 < 0$或$l_i - \rho_1 \in L$，该系数为$0$；否则它等于排序后指数处系数的$(-1)^m$倍，其中$m$是经过的$l_j$的个数。由第 1 条，排序后的指数属于$\lambda \setminus \gamma$，且$m = \operatorname{ht}(\gamma)$。对$n - \rho_1$用第 2 条，该系数为$\chi^{\lambda \setminus \gamma}(\rho_2, \dots)$。
:::

::: solution exr:ytab-jucys-murphy
这由@okounkovvershik1996得出。

1. 对于$\sigma \in S_{k - 1}$，$\sigma(i\ k)\sigma^{-1} = (\sigma(i)\ k)$，所以$\sigma$与$X_k$可交换。由于对$j < k$有$X_j \in \mathbb{C}[S_{k - 1}]$，各个$X_k$两两可交换。共轭会置换$S_k$中的对换，所以它们的和$T_k$是中心的。
2. 以@sec:ytab-submodule的内积，系数为$\langle \tau e_t, \{t\} \rangle = \langle e_t, \tau\{t\} \rangle$，是$\tau\{t\}$在$e_t$中的系数。若$\tau$位于$R_t$中，则$\tau\{t\} = \{t\}$，其系数为$1$。若$\tau$位于$C_t$中，则系数为$\varepsilon(\tau) = -1$。否则为$\tau = (a\ b)$，其中$a$在框$(i, j)$中，$b$在框$(i', j')$中，$i \ne i'$与$j \ne j'$。一个托布利德$\{qt\}$的$e_t$的每一行包含来自与之相交的$t$各列的一个数。$\tau\{t\}$的第$i$行不包含与第$i$行相交的列$j$中的任何数，因此系数为$0$。由于$T_n$与每一个$\sigma \in S_n$可交换，它是不可约模$S^\lambda$的 intertwining 映射，因此根据施图姆引理（A6，@prop:ssm-schur-closed），它以标量作用。该标量是$\{t\}$在$T_ne_t$中的系数。这个数值等于一行中的配对数减去一列中的配对数，即$\sum_i\binom{\lambda_i}{2} - \sum_j\binom{\lambda'_j}{2} = \sum_{(i, j)}(j - i)$。
3. 设 $\lambda^{(k)}$ 是 $\le k$ 在 $t$ 中的形状。$t$ 的直线位于一个同构于 $S^{\lambda^{(k)}}$ 的 $S_k$ 的子模中，也位于一个同构于 $S^{\lambda^{(k - 1)}}$ 的 $S_{k - 1}$ 的子模中。由 2 可知，$T_k$ 和 $T_{k - 1}$ 通过这些形状的内容和作用于其上。因此，$X_k = T_k - T_{k - 1}$ 通过方格 $\lambda^{(k)}/\lambda^{(k - 1)}$（即 $k$ 的方格）的内容作用。
:::
