---
title: 答案与解法
---

## 复盘自测

::: answer chk:acmp-opening
1. 由@eq:acmp-four-squares，得$182^2 + 1 = 53 \cdot 625$。因此$(182 + 625s)^2 + 1 \equiv 625(53 + 364s) \pmod{5^5}$。我们需要$53 + 364s \equiv 3 + 4s \equiv 0 \pmod 5$，所以$s = 3$，根为$182 + 1875 = 2057$。
2. 模$4$的平方数是$0$和$1$，以及$-1 \equiv 3$。对于$p = 2$，从$1^2 + 1 = 2$开始。$s$的系数$2x$模$2$等于$0$，因此$s$的方程为$1 + 0 \cdot s \equiv 0 \pmod 2$，该方程无解。
3. 不对。若$x^2 = 5$，则$x \equiv 0 \pmod 5$，所以$x^2 \equiv 0 \pmod{25}$，但$5 \not\equiv 0 \pmod{25}$。
:::

::: answer chk:acmp-topology
1. 差异为$28$、$31$和$81 = 3^4$。前两个不能被$3$整除，因此$80$最接近。
2. $2 \cdot M_0 = (2)$不包含于$M_1 = (4)$。
3. 由于$x + I^2 = \{x\}$，每一个子集都是开集。这个拓扑是离散的。
:::

::: answer chk:acmp-completion
1. 这些数字是 $2, 3, 1$，所以各项是 $2$、$2 + 3 \cdot 5 = 17$ 和 $17 + 25 = 42$。验证：$3 \cdot 2 = 6 \equiv 1 \pmod 5$、$3 \cdot 17 = 51 \equiv 1 \pmod{25}$ 和 $3 \cdot 42 = 126 \equiv 1 \pmod{125}$。
2. $1 + x + 2x^3$。确实，在$\mathbb{F}_3$上有$(1 + 2x + x^2)(1 + x + 2x^3) \equiv 1 + 3x + 3x^2 + 3x^3 \equiv 1 \pmod{x^4}$。
3. 在$(x^2)$处，它是$k[[x]]$。商$k[x]/(x^{2n})$是$(x)$的塔的每隔一层，若每隔一项已知，则相容序列就已知。在$(1)$处，它是$0$。
:::

::: answer chk:acmp-artin-rees
1. $40 = 2^3 \cdot 5$，所以 $c = 3$ 对于 $I = (2)$，而 $c = 1$ 对于 $I = (5)$。
2. 最简形式$y^2$的次数为$2$，因此$N \cap I^5 = I^3N$由@ex:acmp-artin-rees。
3. 多项式 $\sum_n a_n t^n$ 与 $x^n \mid a_n$。由 $z = xt$ 可知，这是 $k[x][z] = k[x, z]$，一个两个变量的多项式环，因为 $x$ 和 $xt$ 在代数上是独立的。
:::

::: answer chk:acmp-exact
1. $2^n(\mathbb{Z}/12) = 4\mathbb{Z}/12$对于$n \ge 2$，所以补全是$\mathbb{Z}/4$。也$\mathbb{Z}_2 \otimes \mathbb{Z}/12 \cong \mathbb{Z}_2/12\mathbb{Z}_2 = \mathbb{Z}_2/4\mathbb{Z}_2 \cong \mathbb{Z}/4$，因为$3$是$\mathbb{Z}_2$的单位。
2. 在$(5)$：$0 \to \mathbb{Z}_5 \xrightarrow{5} \mathbb{Z}_5 \to \mathbb{Z}/5 \to 0$。在$(3)$：$0 \to \mathbb{Z}_3 \xrightarrow{5} \mathbb{Z}_3 \to 0 \to 0$，因为$3^n(\mathbb{Z}/5) = \mathbb{Z}/5$。这里$5$是$\mathbb{Z}_3$的单位。
3. 阿廷-雷斯引理证明滤过$(N \cap I^nM)$是稳定的。
:::

::: answer chk:acmp-noetherian
1. $50 = 2 \cdot 5^2$，所以$\operatorname{in}(50)$是$50$在$(25)/(125)$中的类，它等于$\mathbb{F}_5[x]$中的$2x^2$。对于$f = y^2 - x^2 - x^3$，它是$y^2 - x^2$。
2. 对于 $\mathfrak{a} = (x)$、$\operatorname{in}(x) = x$ 在度数 $1$ 中，以及 $x \cdot x = 0$。所以是 $\operatorname{in}(x)^2 = 0$。
3. 由@ex:acmp-quotient可知，它是$k[[x, y]]/(xy)$。由@thm:acmp-noetherian可知，它是诺特环。它不是整环，因为$xy = 0$，且$x, y \neq 0$。
:::

::: answer chk:acmp-krull-intersection
1. $I^n = (4)$在$n \ge 2$时成立，所以交集是$(4) = \{0, 4, 8\}$。我们需要满足$4(1 - r) \equiv 0 \pmod{12}$的$r \in (2)$，例如$r = 4$。
2. $M \cong k[x]/(x^3) \times k[x]/(x - 1)$。在第一个因子上，$x$是幂零的；在第二个因子上，$x$的作用是$1$。所以交集是第二个因子，即由$x^3$生成的子模。
3. 由@cor:acmp-embeds的第3部分可知，$J_1 = J_1\hat{A} \cap A = J_2\hat{A} \cap A = J_2$。
:::

::: answer chk:acmp-hensel
1. $6$ 和 $11$ 都是 $1$ 模 $5$，而 $x^2 - 6$ 和 $x^2 - 11$ 有简单的根 $1$。模 $5$ 的平方是 $0, 1, 4$，因此 $2$ 不是平方数。
2. $f(1) = -5$和$f'(1) = 3$，结合$3 \cdot 17 = 51 \equiv 1 \pmod{25}$。所以根是$1 + 5 \cdot 17 = 86 \equiv 11 \pmod{25}$。检验：$11^3 = 1331 = 53 \cdot 25 + 6$。
3. 四．模 $5$ 下，所有 $1, 2, 3, 4$ 都是根，且在 $4x^3 \not\equiv 0$ 处，因此每个都对应一个根。每一个根都归结为这些根之一，所以没有其他根。它们是 $1$、$i$、$-i$ 和 $-1$，是方程 $i \equiv 2$ 的根 $x^2 + 1$。
:::

## 习题

::: solution exr:acmp-roots
模$5$的解是$2$和$3$，模$25$的解是$7$和$18$，模$125$的解是$57$和$68$。模$5^{n+1}$的一个解会约化为模$5^n$的一个解。反之，设$x^2 + 1 = 5^nc$且$n \ge 1$。则$(x + 5^ns)^2 + 1 \equiv 5^n(c + 2xs) \pmod{5^{n+1}}$，且$2x$与$5$互素。所以模$5$中恰有一个$s$可行，每个解有一个子解。这棵树有两条路径：$2, 7, 57$和$3, 18, 68$。
:::

::: solution exr:acmp-geometric
在$(1 - x)(1 + x + x^2 + \cdots)$中，常数项是$1$，在$n \ge 1$中，$x^n$的系数是$1 - 1 = 0$。所以其逆是$\sum x^n$。同样地，$(1 - 2x)\sum 2^nx^n = 1$，因为$x^n$的系数是$2^n - 2 \cdot 2^{n-1} = 0$。
:::

::: solution exr:acmp-six
$(6^n)$中每个非零元素的绝对值至少为$6^n$。因此，满足$|a| < 6^n$的非零$a$不在$(6^n)$中，交集为$0$。由定理可知：$\mathbb{Z}$是诺特整环，且$(6) \neq \mathbb{Z}$，因此第3部分适用。
:::

::: solution exr:acmp-kx
将$f = \sum a_nx^n$送到截断序列$f_m = \sum_{n < m} a_nx^n$在$k[x]/(x^m)$中。它是相容的。$f + g$与$fg$中次数小于$m$的系数，正是$f_m + g_m$与$f_mg_m$的系数，因此这是一个环同态。它是单射，因为$f_{n+1}$表明$a_n$。它是满射：在相容序列中，次数小于$m + 1$的代表元比次数小于$m$的代表元多扩展一项$a_mx^m$，而$\sum a_mx^m$映射到该序列。

设$f$在$(x)$之外，即$a_0 \neq 0$。方程$fg = 1$表示：$g$的系数$b_n$满足$b_0 = a_0^{-1}$和$a_0b_n = -\sum_{i=1}^{n} a_ib_{n-i}$，这就确定了它们。所以$f$是单位。每个非零元$f$都形如$x^nv$，其中$n$是使$a_n \neq 0$的最小下标，而$v$是单位。若$J \neq 0$是理想，$n$是$J$中这样的最小指数，则$x^n \in J$，且$J$的所有元素都是$x^n$的倍数。所以$J = (x^n)$。
:::

::: solution exr:acmp-rees-noetherian
1. 因为$A$是诺特环，所以$I = (a_1, \dots, a_s)$。$I^nt^n$中的每一个元素都是$n$个$a_it$的乘积之和，系数在$A$中。因此$x_i \mapsto a_it$将$A[x_1, \dots, x_s]$映射到$A[It]$。多项式环是诺特环（由希尔伯特基定理可知），其商环也是诺特环。
2. 映射$\varphi : k[x, y, u, v] \to A[It]$，带$u \mapsto xt$和$v \mapsto yt$，是满射，因为$I = (x, y)$。它将$xv - yu$映射到$xyt - yxt = 0$。模$xv - yu$，我们可以将每个乘积$xv$替换为$yu$，且这个过程会终止，因为$x$的指数下降。因此，每个类都是单项式$x^ay^bu^c$和满足$d \ge 1$的单项式$y^bu^cv^d$的组合。它们的像是
$$ x^{a+c}y^bt^c \qquad \text{and} \qquad x^cy^{b+d}t^{c+d} . $$
在第一类中，$x$的指数至少等于$t$的指数；在第二类中则较小。在每一类中，可以读出指数$a, b, c$或$b, c, d$。因此这些像是不同的单项式，且它们线性无关。映射到$0$的组合因此是$0$，核是$(xv - yu)$。
:::

::: solution exr:acmp-z-six
由中国剩余定理（A4，@thm:rcrt-crt）$\mathbb{Z}/6^n \cong \mathbb{Z}/2^n \times \mathbb{Z}/3^n$，且这些同构与约化相容。因此极限是$\varprojlim \mathbb{Z}/2^n \times \varprojlim \mathbb{Z}/3^n = \mathbb{Z}_2 \times \mathbb{Z}_3$。幂等元是$(0, 0)$、$(1, 1)$、$(1, 0)$和$(0, 1)$。元素$(1, 0)$模$4$等于$1$，模$9$等于$0$，所以模$36$等于$9$。由于$9 = 3 + 1 \cdot 6$，它的各位数字是$3, 1$。元素$(0, 1)$是$1 - 9 \equiv 28 = 4 + 4 \cdot 6$，各位数字是$4, 4$。验证：$9^2 = 81 = 2 \cdot 36 + 9$和$28^2 = 784 = 21 \cdot 36 + 28$。
:::

::: solution exr:acmp-nilpotent
设$I^m = 0$。对于$n \ge m$，有$M/I^nM = M$，且这些商之间的映射是恒等映射。相容序列满足：对$n \ge m$有$x_n = x_m$；对$n < m$，$x_n$是$x_m$的类。因此$x \mapsto (x \bmod I^nM)_n$是双射。在阿廷局部环中，极大理想是唯一的素理想，所以它是$0$的根，并且它的某次幂等于$0$（@prop:nart-radical-power，因为阿廷环是诺特环）。因此该环是$\mathfrak{m}$进完备的。
:::

::: solution exr:acmp-local
1. 映射$\hat{A} \to A/\mathfrak{m}$（$(a_n) \mapsto a_1$）是满射，其核为$\hat{\mathfrak{m}}$，是一个极大理想。若$a_1 \neq 0$，则没有$a_n$属于$\mathfrak{m}/\mathfrak{m}^n$。$A/\mathfrak{m}^n$的素理想来自$A$中一个包含$\mathfrak{m}^n$的素理想，这个素理想因而包含$\mathfrak{m}$并等于它。所以$A/\mathfrak{m}^n$是局部环，$a_n$是可逆元。$a_{n+1}^{-1}$的约化是$a_n$的逆，因此它就是$a_n^{-1}$。于是$(a_n^{-1})$属于$\hat{A}$，且$(a_n)$是可逆元。所以$\hat{\mathfrak{m}}$是唯一的极大理想。复合映射$A \to \hat{A} \to A/\mathfrak{m}$是商映射，因此$A/\mathfrak{m} \to \hat{A}/\hat{\mathfrak{m}}$是同构。若$\mathfrak{m}$是有限生成的，则@prop:acmp-complete给出$\hat{\mathfrak{m}} = \mathfrak{m}\hat{A}$，并得出$\hat{A}$对该理想的完备性。
2. 映射$\mathbb{Z}/p^n \to \mathbb{Z}_{(p)}/p^n\mathbb{Z}_{(p)}$是单射：若$a = p^nb/s$且$p \nmid s$，则$p^n \mid sa$，因此$p^n \mid a$。它也是满射：给定$b/s$，选取$s'$使得$ss' \equiv 1 \pmod{p^n}$；则$b/s - bs' = b(1 - ss')/s \in p^n\mathbb{Z}_{(p)}$。这些同构是相容的，因此极限一致。
:::

::: solution exr:acmp-radical
1. 和$b = \sum_{n \ge 0} (-a)^n$的每一项都属于$I^n$，所以该和在$A$中存在。模$I^n$有$(1 + a)b \equiv (1 + a)\sum_{j < n} (-a)^j = 1 - (-a)^n \equiv 1$。所以$(1 + a)b - 1 \in \bigcap I^n = 0$。对$a \in I$和$x \in A$，元素$1 - xa$是可逆元，因此$a$属于雅各布森根（A6，@thm:jrad-characterizations）。
2. 若$ab = 1 + c$，其中$c \in I$，则由第 1 部分，$ab$是可逆元，$a$也是可逆元。反过来，环同态$A \to A/I$把可逆元映为可逆元。
3. $1/6 = 1 - 5 + 25 - 125 + \cdots$。模$125$它是$21$，且$6 \cdot 21 = 126$。由于$21 = 1 + 4 \cdot 5 + 0 \cdot 25$，各位数字是$1, 4, 0$。
:::

::: solution exr:acmp-zp-power-series
映射 $\varphi$ 将 $\sum a_nx^n$ 映射到收敛和 $\sum a_np^n$。

1. 一个$p$进整数，各位数字为$c_n$，它等于$\varphi(\sum c_nx^n)$。
2. 设$S_n = a_0 + a_1p + \dots + a_np^n$。则模$p^{n+1}\mathbb{Z}_p$，$S_n \equiv \varphi(f) = 0$。在$\mathbb{Z}/p^{n+1}$中的类为$0$的整数能被$p^{n+1}$整除，所以$g_n = -S_n/p^{n+1}$是整数。令$g = \sum g_nx^n$。多项式$(x - p)g$的常数项是$-pg_0 = S_0 = a_0$。对$n \ge 1$，$x^n$的系数是
$$ g_{n-1} - pg_n = \frac{-S_{n-1} + S_n}{p^n} = a_n . $$
所以 $f = (x - p)g$。$\varphi$的核是 $(x - p)$，且 $\varphi$是满射。
:::

::: solution exr:acmp-artin-rees
1. 设$m_1, \dots, m_q$生成$M$。那么$I^nMt^n$由和$\sum_i a_im_it^n$组成，其中$a_i \in I^n$，且$a_im_it^n = (a_it^n)m_i$。所以$m_1, \dots, m_q$在次数$0$处生成$M^*$。
2. 若$m \in N \cap I^nM$且$a \in I^i$，则$am \in N \cap I^{n+i}M$，所以$N^*$是$M^*$的子模。由@prop:acmp-rees-noetherian，$A[It]$是诺特环，因此$N^*$是有限生成的。$N^*$中元素的每个分量都属于$N^*$，所以生成元的有限多个分量生成$N^*$。
3. 设$y_jt^{d_j}$为生成元，具有$d_j \le c$和$y_j \in N \cap I^{d_j}M$。设$n \ge c$和$y \in N \cap I^nM$。比较$yt^n = \sum_j b_j \cdot y_jt^{d_j}$中次数为$n$的项。我们可以取$b_j = a_jt^{n - d_j}$与$a_j \in I^{n-d_j} = I^{n-c}I^{c-d_j}$。由于$I^{c-d_j}y_j \subseteq N \cap I^cM$，得到$y = \sum a_jy_j \in I^{n-c}(N \cap I^cM)$。另一包含关系由$I^{n-c}I^cM = I^nM$得出。
4. 对于$N = (y)$：$x^n \mid yg$当且仅当$x^n \mid g$。所以$N \cap I^n = I^nN$，且$c = 0$。对于$N = (xy)$和$n \ge 1$：$N \cap I^n = (x^ny) = I^{n-1}N$。所以$c = 1$成立，而$c = 0$不成立，因为$N \cap I = N \neq IN$。对于$N = (x^2, y)$：$N \cap I = (x^2, xy)$，因为$xg \in (x^2, y)$当且仅当$g \in (x, y)$，且$N \cap I^n = (x^n)$对$n \ge 2$成立。所以$c = 2$成立，但$c = 1$不成立，因为$I(N \cap I) = (x^3, x^2y) \neq (x^2)$。
:::

::: solution exr:acmp-exact
1. 取$L = M/N$，得$I^nL = (I^nM + N)/N$。因此$M/I^nM \to L/I^nL = M/(I^nM + N)$是满射，其核为$(I^nM + N)/I^nM \cong N/(N \cap I^nM)$。对引理来说，$\varprojlim P_n$是核，因为序列$(q_n)$映到$0$，当且仅当每个$q_n$映到$0$。设$(r_n)$相容。假设$q_0, \dots, q_n$相容，且位于$r_0, \dots, r_n$之上。取$q'$，它在$r_{n+1}$之上。它在$Q_n$和$q_n$中的像都位于$r_n$之上，所以$q_n$减去这个像是某个$p \in P_n$的像。选取$p' \in P_{n+1}$，它在$p$之上，令$q_{n+1} = q' + p'$。它位于$r_{n+1}$之上，且映到$q_n$。
2. 这些映射$N/(N \cap I^{n+1}M) \to N/(N \cap I^nM)$是满射，因此引理给出一个精确序列，其首项为$\varprojlim N/(N \cap I^nM)$。由@eq:acmp-sandwich、$I^nN \subseteq N \cap I^nM$和$N \cap I^{n+c}M \subseteq I^nN$可知。所以@lem:acmp-compare表明首项是$\hat{N}$。
3. 第一座塔的映射是包含$p^{n+1}\mathbb{Z} \to p^n\mathbb{Z}$，所以它的极限是$\bigcap p^n\mathbb{Z} = 0$。第二座塔是常值塔，极限是$\mathbb{Z}$。第三座塔的极限是$\mathbb{Z}_p$。映射$\mathbb{Z} \to \mathbb{Z}_p$不是满射。例如，当$p \neq 2$时，它漏掉$1/(1 - p)$；当$p = 2$时，它漏掉$1/3$。失效的条件是$P_{n+1} \to P_n$为满射。
:::

::: solution exr:acmp-krull
1. 设$c$如@eq:acmp-artin-rees所述。由于$N \subseteq I^nM$对所有$n$成立，故$N = N \cap I^{c+1}M = I(N \cap I^cM) = IN$。
2. $N$是有限生成的，因为$A$是诺特环。取$N = (y_1, \dots, y_q)$和$y_i = \sum_j p_{ij}y_j$，且$p_{ij} \in I$，将关系式乘以$1 - (p_{ij})$的伴随矩阵。行列式$\delta = \det(1 - (p_{ij}))$把每个$y_j$都消去为 0，且$\delta \equiv 1 \pmod I$。因此$r = 1 - \delta \in I$满足$(1 - r)N = 0$。所以每个$x \in N$满足$(1 - r)x = 0$。反过来，若$x = ax$，其中$a \in I$，则对所有$n$都有$x = a^nx \in I^nM$，所以$x \in N$。若$I$属于雅各布森根，则$1 - r$是可逆元，因此$N = 0$。在局部环中，每个理想$I \neq A$都包含在极大理想中，而极大理想就是雅各布森根。若$A$是整环，$M = A$且$I \neq A$，则$1 - r \neq 0$，因为$1 \notin I$。所以$(1 - r)N = 0$推出$N = 0$。
3. 这里$x^2 = x$，所以对$n \ge 1$有$I^n = I$，且$N = I = (x)$。元素$r = x$满足$(1 - x)x = 0$。完备化是$\hat{A} = A/I = k$。事实上$A \cong k \times k$，而完备化保留$x = 0$的那个因子。
:::

::: solution exr:acmp-hensel
1. 由线性性质可知，只需考虑 $f = x^j$。二项式定理给出 $(a + h)^j = a^j + ja^{j-1}h + h^2\sum_{i \ge 2} \binom{j}{i}a^{j-i}h^{i-2}$，而二项式系数是整数。
2. 牛顿序列$a_{n+1} = a_n - f(a_n)/f'(a_n)$满足$a_0 = a$，且由归纳法有$a_n \equiv a \pmod{\mathfrak{m}}$和$f(a_n) \in \mathfrak{m}^{2^n}$。事实上$f'(a_n) \equiv f'(a)$是可逆元，步长$h$属于$\mathfrak{m}^{2^n}$，而第 1 部分只留下$gh^2 \in \mathfrak{m}^{2^{n+1}}$。由完备性，该序列有极限$b$，满足$b - a_n \in \mathfrak{m}^{2^n}$，且$f(b) \in \bigcap \mathfrak{m}^{2^n} = 0$。若$b'$是另一个根，满足$b' \equiv b \pmod{\mathfrak{m}}$，则对$h = b' - b$，第 1 部分给出$0 = h(f'(b) + gh)$，其中括号内是可逆元。所以$h = 0$。
3. $f(3) = 7$和$f'(3) = 6 \equiv -1 \pmod 7$。所以模$49$的根是$3 + 7 = 10$。接下来$f(10) = 98 = 2 \cdot 49$和$f'(10) = 20 \equiv -1 \pmod 7$。所以模$343$的根是$10 + 2 \cdot 49 = 108$。验证：$108^2 - 2 = 11662 = 34 \cdot 343$。
4. $\mathbb{Z}_p$中的平方元模$p$是平方元。反过来，设$a \equiv b^2 \pmod p$。则$p \nmid b$，且$f = x^2 - a$满足$f(b) \equiv 0$和$f'(b) = 2b \not\equiv 0 \pmod p$，因为$p$是奇数。所以$f$在$\mathbb{Z}_p$中有根。对$p = 2$：$5 \equiv 1$模$2$和模$4$都是平方元。奇数的平方模$8$是$1$，而$5 \not\equiv 1 \pmod 8$，所以$5$模$8$不是平方元，因此不在$\mathbb{Z}_2$中。
:::

::: solution exr:acmp-cohen
1. 非零整数在$k$中的像非零，因此它不在$\mathfrak{m}$中，是$A$的可逆元。所以$\mathbb{Q} \subseteq A$。子域链的并仍是子域，所以由佐恩引理，存在极大子域$K$。映射$K \to k$是单射。设$\bar{K}$是它的像。
2. 假设$\bar{u} \in k$关于$\bar{K}$是超越的，且$u \in A$是一个提升。对于非零的$P \in K[X]$，$P(u)$在$k$中的像为$\bar{P}(\bar{u}) \neq 0$，因此$P(u)$是$A$的一个单位。于是$A$包含$K[u]$的分式域，这是一个比$K$更大的子域。这与$K$的选择矛盾。
3. 设 $\bar{u} \in k$。由步骤 2 知，它在 $\bar{K}$ 上有一个最小多项式 $\bar{f}$。设 $f \in K[X]$ 为对应的首一多项式。在特征 $0$ 下，不可约多项式 $\bar{f}$ 是可分的，因此 $\bar{f}'(\bar{u}) \neq 0$。对于 $\bar{u}$ 的一个提升 $u$，这表示 $f(u) \in \mathfrak{m}$ 且 $f'(u) \notin \mathfrak{m}$。由 @prop:acmp-hensel 知，存在 $b \in A$，满足 $f(b) = 0$ 且 $b \equiv u \pmod{\mathfrak{m}}$。由于 $f$ 在 $K$ 上不可约，$K[X]/(f)$ 是一个域，且同构满射到 $K[b]$。因此 $K[b]$ 是 $A$ 的子域，包含 $K$，且由极大性可知 $K[b] = K$。于是 $b \in K$ 映射到 $\bar{u}$。因此 $K \to k$ 是一个同构。
4. 设$F = \sum c_\alpha x^\alpha$，其中$c_\alpha \in K$。次数为$m$的部分在$x_i = a_i$处取值于$\mathfrak{m}^m$，因此这些值之和存在于完备环$A$中。模$\mathfrak{m}^m$时，次数小于$m$的项才起作用，所以这个映射与加法和乘法相容。为证满射，设$a \in A$。因为$K \to A/\mathfrak{m}$是满射，所以$A = K + \mathfrak{m}$。$\mathfrak{m}^m$中的元素是若干乘积$b\,a_1^{\alpha_1} \cdots a_n^{\alpha_n}$之和，其中$b \in A$，且$\alpha_1 + \dots + \alpha_n = m$。记$b \in K + \mathfrak{m}$，我们看到它模$\mathfrak{m}^{m+1}$等于$G_m(a_1, \dots, a_n)$，其中$G_m$是$K$上的$m$次型。从$a$开始，依次选取$G_0, G_1, \dots$，使其满足$a - \sum_{j \le m} G_j(a_1, \dots, a_n) \in \mathfrak{m}^{m+1}$。于是$\sum G_j$映到$a$，因为$\bigcap \mathfrak{m}^m = 0$。取$J$为核，并记$K \cong k$，便得到$A \cong k[[x_1, \dots, x_n]]/J$。
:::

::: solution exr:acmp-rees
1. 若$I = (a_1, \dots, a_s)$，则$S$在$A$上由$a_1t, \dots, a_st$和$u$生成，因此它是$A$上某个多项式环的商环，是诺特环。在$A[t, t^{-1}]$中，元素$u$是单位，因此它在子环$S$中不是零因子。$S$中的元素是对整数$i$求和$\sum_i a_it^i$所得的和，其中当$i \le 0$时有$a_i \in I^i$且$I^i = A$。$A$中次数为$0$的元素恰好当它形如$u^n \cdot at^n$与$a \in I^n$的乘积时属于$u^nS$。因此$u^nS \cap A = I^n$。
2. 由$r = u^ns_n = u^{n+1}s_{n+1}$得$s_n = us_{n+1}$，因为$u$不是零因子。所以$(s_n) \subseteq (s_{n+1})$。链式终止，因此$s_{n+1} = bs_n$对某些$n$和某些$b \in S$成立。则$s_n = ubs_n$，且$r = u^ns_n = ub\,u^ns_n = bur$。
3. 设 $r \in \bigcap I^n$。由第 1 步得 $r \in \bigcap u^nS$，因此由第 2 步得 $r = bur$，其中 $b \in S$。设 $at$为 $b$中次数为 $1$的部分，且满足 $a \in I$。$bur$中次数为 $0$的部分是 $at \cdot u \cdot r = ar$。所以 $r = ar$。
4. $B = JA[t, t^{-1}] \cap S$是$\sum a_it^i$中所有$a_i \in J \cap I^i$的和构成的集合。它是$S$的一个理想，因此是有限生成的。其元素的各部分均属于该集合，故它有齐次生成元$y_jt^{d_j}$、$j = 1, \dots, q$，满足$y_j \in J \cap I^{d_j}$。令$c \ge 0$不小于所有$d_j$。对于$n \ge c$和$y \in J \cap I^n$，比较$yt^n = \sum b_jy_jt^{d_j}$中次数为$n$的部分。这得到$y = \sum a_jy_j$，且满足$a_j \in I^{n - d_j}$。对于$d_j \ge 0$，有$I^{n-d_j} = I^{n-c}I^{c-d_j}$和$I^{c-d_j}y_j \subseteq J \cap I^c$。对于$d_j < 0$，有$I^{n-d_j} \subseteq I^n = I^{n-c}I^c$和$I^cy_j \subseteq J \cap I^c$。因此$J \cap I^n \subseteq I^{n-c}(J \cap I^c)$，且另一包含关系成立，因为$I^{n-c}I^c = I^n$。
:::

::: solution exr:acmp-compute
结果是 $7$、$57$、$182$、$2057$ 和 $14557$。$14557$的各位数字是 $2, 1, 2, 1, 3, 4$，因为 $14557 = 2 + 5 + 2 \cdot 25 + 125 + 3 \cdot 625 + 4 \cdot 3125$，较短的结果是部分和 $7$、$57$、$182$ 和 $2057$。对于 $n = 1000$，数字 $e$取值为 $1, 2, 4, \dots, 512, 1000$。这些是算法的十步，每步包含一次 $f$ 和 $f'$ 的计算。
:::

::: solution exr:acmp-lean
Mathlib 中有局部环的定理。

```lean
import Mathlib

example (R : Type*) [CommRing R] [IsNoetherianRing R] [IsLocalRing R]
    (I : Ideal R) (h : I ≠ ⊤) : ⨅ n : ℕ, I ^ n = ⊥ :=
  I.iInf_pow_eq_bot_of_isLocalRing h
```
:::
