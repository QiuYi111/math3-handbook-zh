---
title: 答案与解法
---

## 自我检测

::: answer chk:fld-fields
1. $5 + 4 = 9 = 2$、$5 \cdot 4 = 20 = 6$、$-3 = 4$和$3^{-1} = 5$，因为$3 \cdot 5 = 15 = 1$。
2. 由@eq:fld-inverse-sqrt2、$1/(1 + \sqrt{2}) = -1 + \sqrt{2}$和$1/(3 - 2\sqrt{2}) = (3 + 2\sqrt{2})/(9 - 8) = 3 + 2\sqrt{2}$。
3. $2 \cdot 3 = 6 = 0$在$\mathbb{Z}/6\mathbb{Z}$中，所以由@thm:fld-fp-field的证明可知，元素 2 没有逆元。可逆元素是与 6 互素的那些，即 1 和 5，其中$5 \cdot 5 = 25 = 1$。
:::

::: answer chk:fld-spaces
1. 倍数$t(1, 3)$是$(0, 0)$、$(1, 3)$、$(2, 1)$、$(3, 4)$、$(4, 2)$。平面$\mathbb{F}_5^2$有$5 + 1 = 6$条过原点的直线。
2. $x^3 - x$，即$x^3 + 2x$：它在 0、1、2 处的值分别为$0$、$0$和$8 - 2 = 6 = 0$。
3. 行列式是 $-2$。秩在 $\mathbb{Q}$ 和 $\mathbb{F}_3$ 上均为 2，其中 $-2 = 1 \neq 0$。在 $\mathbb{F}_2$ 上，矩阵是 $\begin{bmatrix} 1 & 0 \\ 1 & 0 \end{bmatrix}$，秩为 1。
:::

::: answer chk:fld-families
1. 这组向量线性相关，因为$v_1 - v_3 = 0$。集合$\{v_1, v_2, v_3\}$是$\{(1, 0), (0, 1)\}$，它是线性无关的。
2. 设 $p_k = 1 + x + \dots + x^k$。则 $1 = p_0$ 和 $x^k = p_k - p_{k - 1}$，所以 $p_k$ 张成 $F[x]$。在一种有限支撑的组合 $\sum c_k p_k$ 中，以 $c_K \neq 0$ 为最大的此类 $K$，$x^K$ 的系数是 $c_K$，因此该组合不为零。
3. 否。有限个$e_k$的组合从某一项开始为零，而这个序列不是这样。
:::

::: answer chk:fld-zorn
1. 第一个是链，因为$\{1\} \subseteq \{1, 2\} \subseteq \{1, 2, 3\}$。第二个不是，因为$\{1\}$和$\{2\}$中既不包含另一个。
2. 例如$(1, 1, 0)$、$(0, 1, 0)$、$(0, 0, 1)$：由于$(1, 0, 0) = (1, 1, 0) - (0, 1, 0)$，这些向量张成空间，而张成$\mathbb{R}^3$的三个向量构成一组基。
3. 证明需要链条中有一个成员包含给定的有限集合。集合$\{(1, 0)\}$和$\{(2, 0)\}$各自线性无关，但它们的并集线性相关。
:::

::: answer chk:fld-dimension
1. $\dim_{\mathbb{R}} \mathbb{C}^3 = 6$，以及$\dim_{\mathbb{Q}} \mathbb{Q}(\sqrt{2})^2 = 2 \cdot 2 = 4$，后者由@thm:fld-tower得到。
2. $(8 - 1)/(2 - 1) = 7$条直线和$\binom{3}{2}_2 = (7 \cdot 6)/(3 \cdot 2) = 7$个平面。
3. 是的。它是$\mathbb{Q} \times \mathbb{Q}$的像，由@prop:card-product-countable可知它是可数的。
:::

::: answer chk:fld-hom
1. $3 \cdot 4 = 12$，以及 $3 \cdot 3 = 9$，因为 $\dim \mathcal{P}_2 = 3$。
2. $E_{11} + 2E_{12} - E_{22} + 3E_{23}$.
3. 否。线性映射$T$满足$T(1, 1) = T(1, 0) + T(0, 1) = 7$。
:::

::: answer chk:fld-change-of-field
1. 基$(1, 0)$、$(i, 0)$、$(0, 1)$、$(0, i)$。由于$(1 + i, 2) = 1 \cdot (1, 0) + 1 \cdot (i, 0) + 2 \cdot (0, 1) + 0 \cdot (0, i)$，坐标为$(1, 1, 2, 0)$。
2. 乘以$a + bi$的矩阵是$\begin{bmatrix} a & -b \\ b & a \end{bmatrix}$，因此这里$\begin{bmatrix} 2 & 3 \\ -3 & 2 \end{bmatrix}$。
3. 不。如果$K$有4个元素位于$F$有8个元素之内，那么$F$将是$K$的某个维度的$d$空间，包含$4^d = 8$个元素，而没有任何整个$d$能实现这种情况。
:::

## 练习题

::: solution exr:fld-arithmetic
1. $3 + 4 = 2$，$3 \cdot 4 = 2$，$3 - 4 = -1 = 4$和$2^{-1} = 3$。由$3x + 4 = 1$得$3x = -3 = 2$，所以$x = 2 \cdot 3^{-1} = 2 \cdot 2 = 4$。检验：$12 + 4 = 16 = 1$。
2. $1^{-1} = 1$, $2^{-1} = 4$, $3^{-1} = 5$, $4^{-1} = 2$, $5^{-1} = 3$, $6^{-1} = 6$.
3. $2^6 = 64 = 9 \cdot 7 + 1 = 1$，以及$3^6 = 729 = 104 \cdot 7 + 1 = 1$，正如费马小定理（@thm:fermat-little）所述。
:::

::: solution exr:fld-solve-f5
1. 用第1行减去第2行和第3行：$y + 2z = 1$和$2y + 3z = 2$。用第1行的2倍去减第2行：$-z = 0$。因此得$z = 0$、$y = 1$和$x = -y - z = -1 = 4$。解为$(4, 1, 0)$。
2. 第二个方程给出$x = -2y = y$。第一个方程则给出$z = 1 - 2y = 1 + y$。由于$y$是自由变量，共有3个解：$(0, 0, 1)$、$(1, 1, 2)$和$(2, 2, 0)$。
3. 两倍的第一个方程减去第二个方程，得到$5y = -1$。在$\mathbb{Q}$上，$y = -\frac15$且$x = \frac45$。在$\mathbb{F}_5$上，方程变为$0 = -1$，因此无解。在$\mathbb{F}_7$上，$5^{-1} = 3$，所以$y = -3 = 4$，进而$2x = 1 - 12 = 3$，所以$x = 3 \cdot 4 = 12 = 5$。解$(5, 4)$是$(\frac45, -\frac15)$模 7 的约化。
:::

::: solution exr:fld-plane-design
1. 一条直线是$p + \operatorname{span}(v)$，其中$v \neq 0$。映射$t \mapsto p + tv$是单射，因为$tv = sv$推出$(t - s)v = 0$且$t = s$。所以这条直线有$q$个点。
2. 过点$P$的一条直线是$P + \operatorname{span}(v)$，因为包含$P$的直线$p + \operatorname{span}(v)$等于$P + \operatorname{span}(v)$。所以过$P$的直线与过原点的$q + 1$条直线相匹配。
3. 对于$q = 3$有$\binom{9}{2} = 36$组点。共有12条直线，每条直线有$\binom{3}{2} = 3$组点，因此为$12 \cdot 3 = 36$，这与每组点恰好在一条直线上的情况一致。
:::

::: solution exr:fld-euclid-inverses
1. 余数是 $101, 17, 16, 1, 0$，商是 $5, 1, 16$。系数是 $s = 0, 1, -5, 6$，所以逆元是 6。验证：$17 \cdot 6 = 102 = 101 + 1$。
2. $7^{-1} = 9$，因为 $7 \cdot 9 = 63 = 2 \cdot 31 + 1$。
3. 一开始是$r_0 = n \equiv 0 \cdot a$和$r_1 = a = 1 \cdot a$。如果$r_0 \equiv s_0a$和$r_1 \equiv s_1a$，那么$r_0 - qr_1 \equiv (s_0 - qs_1)a$，这就是新一对的关系。
:::

::: solution exr:fld-dim-hom
1. $\dim \mathcal{P}_3 = 4$，所以 $\dim \operatorname{Hom}(\mathbb{R}^2, \mathcal{P}_3) = 2 \cdot 4 = 8$。$\dim \mathbb{R}^{2 \times 2} = 4$，所以 $\dim \operatorname{End}(\mathbb{R}^{2 \times 2}) = 16$。
2. 对于每个$3 \times 2$矩阵，在$\mathbb{F}_2$上对应一个映射：共$2^6 = 64$个。
3. 当一个算子的两列向量线性无关时，该算子是可逆的。第一列是三个非零向量中的任意一个，第二列是第一列张成空间外的任意向量，有$4 - 2 = 2$种选择。因此，16个矩阵中有6个是可逆的。在$\mathbb{F}_q$的情况下，相同的计数得到$(q^2 - 1)(q^2 - q)$。
:::

::: solution exr:fld-q-sqrt2-field
1. $\dfrac{1}{3 + \sqrt{2}} = \dfrac{3 - \sqrt{2}}{9 - 2} = \dfrac37 - \dfrac17\sqrt{2}$.
2. 这两个数由$\mathbb{Q}(\sqrt{2})$定义。如果$a + b\sqrt{2} = 0$与$b \neq 0$，那么$\sqrt{2} = -a/b$将是有理数。所以$b = 0$，然后$a = 0$。
3. 假设$c^2 = a + bc$，其中$a$、$b$为有理数。乘以$c$：$2 = ac + bc^2 = ac + b(a + bc) = ab + (a + b^2)c$。若$a + b^2 \neq 0$，则$c = (2 - ab)/(a + b^2)$为有理数，这与事实不符。所以$a = -b^2$且$ab = 2$，从而得到$b^3 = -2$和$b = -c$，二者仍为无理数。因此$c^2$不是形如$a + bc$的数，所以由$c$生成的域需要基$1$、$c$、$c^2$。
:::

::: solution exr:fld-rank-mod-p
1. $\det A = 1(50 - 48) - 2(40 - 42) + 3(32 - 35) = 2 + 4 - 9 = -3$，所以其在$\mathbb{Q}$上的秩为3。
2. 秩仅在$p$整除$\det A = -3$时下降，因此仅当$p = 3$成立时。模3下各行是$(1, 2, 0)$、$(1, 2, 0)$和$(1, 2, 1)$。前两行相等，第一行与第三行线性无关，因此秩为2。
3. 设对$\mathbb{F}_p$的秩为$s$。则某些$s$行在模$p$下约化为$s$个线性无关的行，而这些行组成的$s \times n$矩阵有一个$s \times s$子矩阵，其模$p$下的行列式非零。该行列式是一个不被$p$整除的整数，因此不为零。所以这些$s$行在$\mathbb{Q}$上也线性无关，故对$\mathbb{Q}$的秩至少为$s$。
:::

::: solution exr:fld-gaussian-binomial
1. 写出$q^n - q^i = q^i(q^{n - i} - 1)$和$q^k - q^i = q^i(q^{k - i} - 1)$。幂$q^i$相互抵消，并且利用$[m]! = (q - 1)(q^2 - 1) \cdots (q^m - 1)$，
$$ \binom{n}{k}_q = \frac{(q^n - 1) \cdots (q^{n - k + 1} - 1)}{(q^k - 1) \cdots (q - 1)} = \frac{[n]!}{[k]!\,[n - k]!} , $$
当$k$和$n - k$互换位置时，其值保持不变。
2. $H$内部的子空间，即$\mathbb{F}_q^{n - 1}$的副本，共有$\binom{n - 1}{k}_q$个。若$W \not\subseteq H$，则$W$上的映射$x \mapsto x_n$满射到$\mathbb{F}_q$，因此由秩-零化度定理，$U = W \cap H$的维数是$k - 1$。在$H$中固定这样一个$U$。维数为$k$且满足$W \cap H = U$的$W$，必为$U + \operatorname{span}(v)$，其中$v$在$H$外。这样的$v$共有$q^n - q^{n - 1}$个，而每个$W$包含其中$q^k - q^{k - 1}$个，即$W$中在$U$外的向量。所以每个$U$位于$q^{n - 1}(q - 1)/(q^{k - 1}(q - 1)) = q^{n - k}$个这样的$W$中，求和得$\binom{n - 1}{k}_q + q^{n - k}\binom{n - 1}{k - 1}_q$。
3. $1 + 7 + 7 + 1 = 16$.
:::

::: solution exr:fld-r-over-q
1. 由@ex:fld-tower-sqrt2-sqrt3，$1$、$\sqrt{2}$、$\sqrt{3}$、$\sqrt{6}$是$\mathbb{Q}$上一个域的基。线性无关族的一部分仍然线性无关。
2. 设 $a\ln 2 + b\ln 3 = 0$，其中 $a$为有理数，$b$。通分后使 $a$、$b$变为整数。则 $2^a3^b = 1$，唯一分解得到 $a = b = 0$。
3. 有限组合 $\sum c_p \ln p = 0$ 加上整数 $c_p$ 得到 $\prod p^{c_p} = 1$，因此所有 $c_p = 0$ 都由唯一分解得到。存在无穷多个素数，所以 $\mathbb{R}$ 在 $\mathbb{Q}$ 上有无穷多个线性无关的元素组。根据交换引理，没有任何有限列表能张成它。
:::

::: solution exr:fld-four-elements
1. 在特征为 2 的情况下，$b = a + 1$，$a \cdot a = a + 1 = b$，$a \cdot b = a^2 + a = 1$和$b \cdot b = a^2 + 2a + 1 = a^2 + 1 = a$。结合$1 \cdot x = x$和$0 \cdot x = 0$，这就构成了完整的表，其逆元为$1^{-1} = 1$，$a^{-1} = b$，$b^{-1} = a$。其他规则成立，因为这是在$a$中多项式的乘积，其中$a^2$被$a + 1$替代（A4 环）。
2. $2 \cdot 2 = 0$在$\mathbb{Z}/4\mathbb{Z}$中，所以 2 没有逆元（@thm:fld-fp-field）。
3. 一个含$2^m$个元素的域对$\mathbb{F}_2$的次数为$m$，由@prop:fld-finite-field-size的证明可知。若$K \subseteq L$满足$[L : \mathbb{F}_2] = 3$和$[K : \mathbb{F}_2] = 2$，则塔律会得出$3 = [L : K] \cdot 2$。同样地，$4 = [L : K] \cdot 3$是不可能的。
:::

::: solution exr:fld-complements
1. 设$(u_j)_{j \in J}$为$U$的一个基。由@thm:fld-basis-exists可知，它可扩充为$V$的一个基$(u_j)_{j \in J} \cup (w_k)_{k \in K}$。设$W$为$w_k$的张成空间。则$U + W = V$，因为整个基都位于$U + W$中。若$v$在$U \cap W$中，则$v = \sum a_ju_j = \sum b_kw_k$，整个基的线性无关性给出所有$a_j = b_k = 0$，所以$v = 0$。
2. 每条通过原点且不同于$U$的直线仅在0处与$U$相交，且与$U$共同张成$\mathbb{R}^2$。存在无穷多这样的直线。
3. $\mathbb{F}_2^2$有 3 条直线，所以每条直线有 2 个补空间。$\mathbb{F}_q^2$有$q + 1$条直线，所以每条直线有$q$个补空间。
:::

::: solution exr:fld-hamel-cauchy
1. $f(0) = f(0 + 0) = 2f(0)$，所以$f(0) = 0$，然后$f(-x) = -f(x)$。由归纳法可知$f(nx) = nf(x)$对全体$n \ge 0$成立，且对所有整数的负值也成立$n$。对于$q = n/m$，$mf(qx) = f(mqx) = f(nx) = nf(x)$，因此$f(qx) = qf(x)$。
2. 由第 1 部分，对有理数$q$有$f(q) = qf(1) = cq$。每个实数$x$都是有理数列$q_k$的极限，由连续性可得$f(x) = \lim f(q_k) = \lim cq_k = cx$。
3. 一个$\mathbb{Q}$-线性映射是可加的。它的值是有理数，因为$f(x)$是$x$在$h_1$处的坐标。如果$f$是连续的，那么第2部分会得出$f(x) = f(1)x = x$，从而$f(\sqrt{2}) = \sqrt{2}$就不是有理数。
4. 若$f$在$x_0$处连续，则对任意$y$有$f(x) - f(y) = f(x - y + x_0) - f(x_0)$，且当$x \to y$时它趋于 0。所以$f$处处连续，而第 3 部分排除了这一点。
:::

::: solution exr:fld-dehn
1. 若$a\pi + b\theta = 0$带有有理数$a$，$b$和$b \neq 0$，则$\theta = -(a/b)\pi$为$\pi$的有理倍数，这不成立。所以$b = 0$，进而$a = 0$。由@thm:fld-basis-exists知，$\{\pi, \theta\}$可延拓为$\mathbb{R}$关于$\mathbb{Q}$的基。由@thm:fld-free-on-basis可知，存在一个$\mathbb{Q}$-线性的$f$，在另一组基向量上满足$f(\pi) = 0$，$f(\theta) = 1$和$f = 0$，其取值均为有理数。
2. 立方体的所有12个二面角都是$\pi/2$，且$f(\pi/2) = \frac12 f(\pi) = 0$。因此，$D_f = 0$对每一个立方体成立。
3. 四面体有6条长度为1的边，所有边之间的夹角均为$\theta$，因此$D_f = 6f(\theta) = 6$。由于$6 \neq 0$，无法将四面体分割成多面体碎片并重新组合成一个立方体。
:::

::: solution exr:fld-count-subspaces-f2
两个函数一致。维度为$k = 0, \dots, n$的子空间个数是：

| $n$ | 按维度 | 总计 |
| --- | --- | --- |
| 1 | 1, 1 | 2 |
| 2 | 1, 3, 1 | 5 |
| 3 | 1, 7, 7, 1 | 16 |
| 4 | 1, 15, 35, 15, 1 | 67 |
| 5 | 1, 31, 155, 155, 31, 1 | 374 |
| 6 | 1, 63, 651, 1395, 651, 63, 1 | 2825 |

暴力法遍历$2^{nk}$个列表，因此对于$k = n/2$，其时间增长如$2^{n^2/2}$。对于$n = 6$和$k = 3$，只需遍历$2^{18}$个列表，只需几秒。对于$n = 8$和$k = 4$，则需要$2^{32}$，数量太多。该公式对任何$n$都需要$k$步。
:::

::: solution exr:fld-lean-zmod5
每个命题都涉及有限多个元素，因此`decide`通过计算来验证它。

```lean
import Mathlib

example : (3 : ZMod 5) * 2 = 1 := by decide
example : (3 : ZMod 5) + 4 = 2 := by decide
example : ∀ a : ZMod 5, a ≠ 0 → ∃ b : ZMod 5, a * b = 1 := by decide
example : ¬ ∀ a : ZMod 4, a ≠ 0 → ∃ b : ZMod 4, a * b = 1 := by decide
example : ∀ a : ZMod 5, a ^ 5 = a := by decide
```

第三行检查了4个元素，对每个元素有5个$b$的候选值。在`ZMod 4`中，元素2没有逆元，因为$2b$是0或2。最后一行是$p = 5$的费马小定理。
:::
