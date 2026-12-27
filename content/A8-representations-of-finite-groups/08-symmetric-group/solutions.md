---
title: 答案与解法
---

## 自我检测

::: answer chk:symr-opening
1. 这些划分是 $(6)$, $(5, 1)$, $(4, 2)$, $(4, 1, 1)$, $(3, 3)$, $(3, 2, 1)$, $(3, 1^3)$, $(2, 2, 2)$, $(2, 2, 1, 1)$, $(2, 1^4)$ 和 $(1^6)$。属于这些类型的置换是 $(1\ 2\ 3\ 4\ 5\ 6)$, $(1\ 2\ 3\ 4\ 5)$, $(1\ 2\ 3\ 4)(5\ 6)$, $(1\ 2\ 3\ 4)$, $(1\ 2\ 3)(4\ 5\ 6)$, $(1\ 2\ 3)(4\ 5)$, $(1\ 2\ 3)$, $(1\ 2)(3\ 4)(5\ 6)$, $(1\ 2)(3\ 4)$, $(1\ 2)$ 和 $1$。
2. 这里 $m_3 = 1$，$m_1 = 3$，所以 $z_{(3, 1^3)} = 3 \cdot 1! \cdot 1^3 \cdot 3! = 18$。$(1\ 2\ 3)$ 所在的类有 $720/18 = 40$ 个元素。
3. $(4, 2, 1)$的各列长度是$3, 2, 1, 1$，所以$(4, 2, 1)' = (3, 2, 1, 1)$。
:::

::: answer chk:symr-young-modules
1. 形状为$(3, 2)$的 tabloid 由它的第二行决定，所以$\dim M^{(3, 2)} = \binom{5}{2} = 10$。当第二行是$\{1, 2\}$或是由$\{3, 4, 5\}$中两个数组成的对时，tabloid 被$(1\ 2)$固定，所以$\xi^{(3, 2)}((1\ 2)) = 1 + 3 = 4$。
2. 这里$\xi^{(n - 1, 1)} = \pi$，它是$S_n$在$n$个点上的置换特征。当$n \ge 2$时，$S_n$把任意一对不同的点映到任意另一对不同的点，所以该作用是二重传递的。由@thm:indr-doubly-transitive可知，$\chi = \pi - 1$不可约。
3. 被$\sigma$固定的 tabloid，其每一行都包含$\sigma$的若干循环。长度超过$\lambda_1$的循环放不进任何一行，所以没有 tabloid 被固定。
:::

::: answer chk:symr-dominance
1. $(4, 1, 1)$的各列长度是$3, 1, 1, 1$，所以$(4, 1, 1)' = (3, 1, 1, 1)$。$(3, 3)$的部分和是$3, 6$，$(3, 1, 1, 1)$的部分和是$3, 4, 5, 6$。所以$(3, 3) \trianglerighteq (4, 1, 1)'$。由@prop:symr-dominance-transpose可知，这等同于$(4, 1, 1) \trianglerighteq (3, 3)' = (2, 2, 2)$，其部分和$4, 5, 6$对$2, 4, 6$。
2. 没有。$t$的第一行有$3$个数，它们必须落在$s$的$3$个不同列中。但$s$只有$2$列。这与@lem:symr-row-column的第1部分一致，因为$(2, 2) \not\trianglerighteq (3, 1)$。
3. 设 $\lambda \ne (n)$。则 $\lambda_1 \le n - 1$，且对每个 $i$ 都有 $\lambda_1 + \dots + \lambda_i \le n$。$(n - 1, 1)$的部分和依次是 $n - 1$ 和 $n$。所以$(n - 1, 1)$的每个部分和都至少等于$\lambda$的相应部分和。
:::

::: answer chk:symr-characters
1. 这里 $(2, 1, 1) = (3, 1)'$，所以由@thm:symr-unique-common的第 3 部分得 $\langle \xi^{(3, 1)}, \varepsilon\xi^{(2, 1, 1)} \rangle = 1$。又有$(3, 1) = (2, 1, 1)'$$(2, 1, 1) \not\trianglerighteq (2, 2)$，所以由第 2 部分得$\langle \xi^{(2, 2)}, \varepsilon\xi^{(3, 1)} \rangle = 0$。
2. 由@prop:symr-conjugate可知，$\chi^\lambda$在所有奇排列处为零当且仅当$\chi^\lambda = \varepsilon\chi^\lambda = \chi^{\lambda'}$，即当且仅当$\lambda = \lambda'$。$5$的唯一自共轭划分是$(3, 1, 1)$。
3. $(n - 1, 1)$的列向量长度为$2, 1, \dots, 1$，因此$(n - 1, 1)' = (2, 1^{n - 2})$。由@prop:symr-conjugate可知，$\chi^{(2, 1^{n - 2})} = \varepsilon\chi^{(n - 1, 1)} = \varepsilon(\pi - 1)$。
:::

::: answer chk:symr-tables
1. 矩阵有 $(2, 0, 0), (0, 1, 1)$ 行、$(1, 1, 0), (1, 0, 1)$ 行、$(1, 0, 1), (1, 1, 0)$ 行和 $(0, 1, 1), (2, 0, 0)$ 行。因此共有 $4$ 个，尺寸为 $\langle \xi^{(2, 2)}, \xi^{(2, 1, 1)} \rangle = 4$ 乘 @prop:symr-gram。
2. 只有$1$、$(1\ 2)$和$(1\ 2\ 3)$所在的类贡献非零项，所以$\langle \xi^{(3, 1, 1)}, \chi^{(4, 1)} \rangle = \frac{1}{120}(20 \cdot 4 + 10 \cdot 6 \cdot 2 + 20 \cdot 2 \cdot 1) = \frac{240}{120} = 2$。
3. 因为$(2, 2, 1) = (3, 2)'$，所以@prop:symr-conjugate得出$\chi^{(2, 2, 1)}((1\ 2)) = -\chi^{(3, 2)}((1\ 2)) = -1$。
:::

::: answer chk:symr-lattice
1. $(3, 2, 1)$的角给出$f^{(3, 2, 1)} = f^{(3, 2)} + f^{(3, 1, 1)} + f^{(2, 2, 1)} = 5 + 6 + 5 = 16$。
2. 第一行在横线前，馅料是$1\,2\,3 \mid 4\,5$、$1\,2\,4 \mid 3\,5$、$1\,2\,5 \mid 3\,4$、$1\,3\,4 \mid 2\,5$和$1\,3\,5 \mid 2\,4$。
3. 平方为$1$的置换是若干个不相交对换的乘积。没有对换的有$1$个，有一个对换的有$\binom{5}{2} = 10$个，有两个对换的有$15$个，因为固定点有$5$种选法，其余四个元素有$3$种配对方式。所以共有$26$个。
:::

::: answer chk:symr-alternating
1. $8$的互异奇数部分划分是$(7, 1)$和$(5, 3)$。长度为$7$的钩，其臂长为$3$，腿长为$3$，下一个长度为$1$的钩只有一个方格。所以由$(7, 1)$得$(4, 2, 1, 1)$。同样，由$(5, 3)$得$(3, 3, 2)$。两者都是自共轭的。
2. $7$的互异奇数划分仅有$(7)$，因此$(4, 1, 1, 1)$是$7$的唯一自共轭划分。其余$14$个$7$的划分构成$7$对。所以$A_7$有$7 + 2 = 9$个不可约特征。
3. 分区$(3, 2, 1)$是自共轭的，所以$\chi^{(3, 2, 1)} = \varepsilon\chi^{(3, 2, 1)}$由@prop:symr-conjugate得出。在$(1\ 2)$处这表示$\chi^{(3, 2, 1)}((1\ 2)) = -\chi^{(3, 2, 1)}((1\ 2))$，因此值为$0$。
:::

## 练习题

::: solution exr:symr-five-classes
$5$的划分及各类大小$120/z_\lambda$如下：$(5)$对应$120/5 = 24$；$(4, 1)$对应$120/4 = 30$；$(3, 2)$对应$120/6 = 20$；$(3, 1, 1)$对应$120/6 = 20$；$(2, 2, 1)$对应$120/8 = 15$；$(2, 1, 1, 1)$对应$120/12 = 10$；$(1^5)$对应$120/120 = 1$。这些大小之和为$120$。长度为$k$的循环的符号是$(-1)^{k - 1}$，所以一个置换是偶置换当且仅当它含有偶数个偶长度循环。$A_5$中的类为$(5)$、$(3, 1, 1)$、$(2, 2, 1)$和$(1^5)$，共有$24 + 20 + 15 + 1 = 60$个元素。
:::

::: solution exr:symr-z-221
这里 $m_2 = 2$，$m_1 = 1$，所以 $z_{(2, 2, 1)} = 2^2 \cdot 2! \cdot 1 = 8$。置换与$\sigma = (1\ 2)(3\ 4)$可交换，当且仅当它把$\sigma$的每个循环映为$\sigma$的一个同长度循环。所以它固定$5$，并置换集合$\{1, 2\}$和$\{3, 4\}$。中心化子是
$$ \{1, (1\ 2), (3\ 4), (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3), (1\ 3\ 2\ 4), (1\ 4\ 2\ 3)\}, $$
它有$8$个元素。$\sigma$所在的类有$120/8 = 15$个元素。
:::

::: solution exr:symr-dim-m32
形状为$(3, 2)$的 tabloid 由它的第二行决定，第二行是$5$个数中$2$个数组成的集合。所以$\dim M^{(3, 2)} = \binom{5}{2} = 10$。tabloid 被$\sigma$固定，当且仅当它的第二行是$\sigma$的循环的并。按顺序$1$、$(1\ 2)$、$(1\ 2)(3\ 4)$、$(1\ 2\ 3)$、$(1\ 2\ 3)(4\ 5)$、$(1\ 2\ 3\ 4)$、$(1\ 2\ 3\ 4\ 5)$数出总长度为$2$的这些循环并集。

- 对于$1$，全部$10$对都满足。
- 对于$(1\ 2)$，有数对$\{1, 2\}$和由$\{3, 4, 5\}$中元素组成的$3$个数对，所以$4$。
- 对于$(1\ 2)(3\ 4)$，数对$\{1, 2\}$和$\{3, 4\}$，所以$2$。
- 对于$(1\ 2\ 3)$和$(1\ 2\ 3)(4\ 5)$，数对$\{4, 5\}$，所以$1$。
- 对于$(1\ 2\ 3\ 4)$和$(1\ 2\ 3\ 4\ 5)$，没有数对。

所以$\xi^{(3, 2)} = 10, 4, 2, 1, 1, 0, 0$，如@sec:symr-tables所示。
:::

::: solution exr:symr-incomparable
按字典序递减，$5$的划分是$(5)$、$(4, 1)$、$(3, 2)$、$(3, 1, 1)$、$(2, 2, 1)$、$(2, 1, 1, 1)$和$(1^5)$。每个划分都支配下一个：比较部分和，例如$3, 5$与$3, 4, 5$，以及$3, 4, 5$与$2, 4, 5$。支配关系具有传递性，所以这个列表是一条链，并且$5$的任意两个划分都可比较。

对于$6$，比较每对划分的部分和。有两对不可比较。第一对是$(4, 1, 1)$和$(3, 3)$，部分和为$4, 5, 6$和$3, 6$。第二对是$(3, 1, 1, 1)$和$(2, 2, 2)$，部分和为$3, 4, 5, 6$和$2, 4, 6$。这两对互为共轭，正如@prop:symr-dominance-transpose所预测的。其余各对都可比较。
:::

::: solution exr:symr-centralizer-count
在括号中填入数字，得到一个类型为$\lambda$的置换，且每个类型为$\lambda$的置换都来自某种填法。两种填法给出同一个置换，当且仅当其中一种可由另一种经以下变换得到：

- 将长度为$i$的括号内的数字循环轮换，每个括号有$i$种选择；
- 对$m_i$个长度为$i$的括号作置换，共有$m_i!$种选择。

这些变换在填法上的作用是自由的，并给出同一置换的全部填法，因为置换保持其循环集合不变，而每个循环恰有$i$种写法。所以每个类型为$\lambda$的置换恰来自$\prod_i i^{m_i}m_i! = z_\lambda$种填法。共有$n!$种填法，所以该类有$n!/z_\lambda$个元素，由轨道-稳定子定理，中心化子的阶为$z_\lambda$。
:::

::: solution exr:symr-transpose-min
$\lambda'_1 + \dots + \lambda'_j$计算的是$\lambda$的前$j$列中的方格数。第$i$行有$\min(\lambda_i, j)$个这样的方格，所以
$$ \lambda'_1 + \dots + \lambda'_j = \sum_i \min(\lambda_i, j). $$
对每一个$r \ge 0$，$\min(\lambda_i, j) \le j$对应$i \le r$，$\min(\lambda_i, j) \le \lambda_i$对应$i > r$。因此总和最多为$rj + \sum_{i > r}\lambda_i$。当$r$是部分的数量$\lambda_i \ge j$时取等。这证明了该公式。

现在设 $\mu \trianglerighteq \lambda$。则对每个 $r$，有 $\sum_{i > r}\mu_i = n - (\mu_1 + \dots + \mu_r) \le n - (\lambda_1 + \dots + \lambda_r) = \sum_{i > r}\lambda_i$。因此 $rj + \sum_{i > r}\mu_i \le rj + \sum_{i > r}\lambda_i$，且关于 $r$ 的最小值满足 $\mu'_1 + \dots + \mu'_j \le \lambda'_1 + \dots + \lambda'_j$。这适用于每个 $j$，所以 $\lambda' \trianglerighteq \mu'$。将这一方向分别用于 $\lambda'$ 和 $\mu'$，即可得到逆命题，因为 $\lambda'' = \lambda$。
:::

::: solution exr:symr-hook-character
$(n - 1, 1)$的列向量长度为$2, 1, \dots, 1$，因此$(2, 1^{n - 2}) = (n - 1, 1)'$。由@prop:symr-conjugate可知，$\chi^{(2, 1^{n - 2})} = \varepsilon\chi^{(n - 1, 1)} = \varepsilon(\pi - 1)$。

一个对换固定$n - 2$个点，符号为$-1$，因此值为$-(n - 3) = 3 - n$。一个$n$-循环不固定任何点，符号为$(-1)^{n - 1}$，因此值为$(-1)^{n - 1}(0 - 1) = (-1)^n$。当$n = 5$时，这些是$-2$和$-1$，如@fig:symr-s5-table中$\chi^{(2, 1^3)}$那一行所示。
:::

::: solution exr:symr-rational-powers
设$c$是$\sigma$的一个长度为$l$的循环。则$l$整除$m$，所以$k$与$l$互素，且$c^k$又是同一组点上的一个长度为$l$的循环。因此$\sigma^k$与$\sigma$具有相同的循环类型，并且由 A3、@thm:alt-conjugacy知，它与$\sigma$共轭。

设$\chi$为表示$\rho$的特征。由于$\rho(\sigma)^m = I$，矩阵$\rho(\sigma)$可对角化，其特征值为$\eta_1, \dots, \eta_d$，这些特征值是$m$次单位根。因此$\chi(\sigma^k) = \sum_i \eta_i^k$，且当$k$与$m$互素时，有$\chi(\sigma^k) = \chi(\sigma)$。设$\varphi(m)$为与$m$互素的$k \in \{0, \dots, m - 1\}$的个数。所以
$$ \varphi(m)\chi(\sigma) = \sum_{i = 1}^{d} \; \sum_{\gcd(k, m) = 1} \eta_i^k . $$
只需证明对于每个 $m$ 次单位根 $\eta$，$S(\eta) = \sum_{\gcd(k, m) = 1}\eta^k$ 都是整数。对于 $m$ 的一个因数 $e$，令 $A(e) = \sum_{0 \le k < m,\ e \mid k}\eta^k$。这是在 $\eta^e$ 中具有 $m/e$ 项的几何级数，因此当 $\eta^e = 1$ 时，$A(e) = m/e$；否则为 $A(e) = 0$。令 $p_1, \dots, p_r$ 为整除 $m$ 的素数。通过这些素数的容斥原理，
$$ S(\eta) = \sum_{I \subseteq \{1, \dots, r\}} (-1)^{|I|}A\Bigl(\prod_{i \in I}p_i\Bigr), $$
这是一个整数。因此，$\chi(\sigma)$是整数除以$\varphi(m)$，是一个有理数。由@prop:bpq-character-values知，$\chi(\sigma)$也是一个代数整数，所以@prop:bpq-rational再次给出@cor:symr-rational的整数值。
:::

::: solution exr:symr-sum-z
$\lambda$类包含$n!/z_\lambda$个元素，各类构成$S_n$。因此，由$\sum_\lambda n!/z_\lambda = n!$给出第一个和。第二个和由$\sum_\lambda \varepsilon(\lambda)\,n!/z_\lambda = \sum_{\sigma \in S_n}\varepsilon(\sigma)$给出。对于$n \ge 2$，乘以$(1\ 2)$是从偶排列到奇排列的双射，因此和为$0$。用特征的语言说，这两个和分别是$\langle 1, 1 \rangle = 1$和$\langle \varepsilon, 1 \rangle = 0$。
:::

::: solution exr:symr-s4-matrices
将划分按$(4), (3, 1), (2, 2), (2, 1, 1), (1^4)$排列。计算矩阵的数量得到$\langle \xi^\lambda, \xi^\mu \rangle$的对称表，其行对应于
$$ (1, 1, 1, 1, 1), \quad (1, 2, 2, 3, 4), \quad (1, 2, 3, 4, 6), \quad (1, 3, 4, 7, 12), \quad (1, 4, 6, 12, 24) . $$
例如，行和为$(3, 1)$、列和为$(2, 1, 1)$的矩阵，其第二行是$(1, 0, 0)$、$(0, 1, 0)$或$(0, 0, 1)$，因此共有$3$种。最后一行是$\xi^\mu(1) = 24/|S_\mu|$。

写$\xi^\lambda = \sum_\mu m_{\lambda\mu}\chi^\mu$，除非$\mu \trianglerighteq \lambda$（@prop:symr-triangular），否则写$m_{\lambda\lambda} = 1$和$m_{\lambda\mu} = 0$。然后写$\langle \xi^\lambda, \xi^\mu \rangle = \sum_\nu m_{\lambda\nu}m_{\mu\nu}$，并依次列出$m$的行。

- $\xi^{(4)} = \chi^{(4)}$.
- $\langle \xi^{(3, 1)}, \xi^{(4)} \rangle = 1$且范数为$2$，所以$\xi^{(3, 1)} = \chi^{(4)} + \chi^{(3, 1)}$。
- $\xi^{(2, 2)}$与目前两行的内积分别为$1$和$2$，因此它在$\chi^{(4)}$和$\chi^{(3, 1)}$上的系数为$1$和$1$。范数$3 = 1 + 1 + 1$只剩下一个$\chi^{(2, 2)}$。
- 对于$\xi^{(2, 1, 1)}$，内积$1, 3, 4$给出系数$1, 2, 1$，范数$7 = 1 + 4 + 1 + 1$只剩下一个$\chi^{(2, 1, 1)}$。
- 对于$\xi^{(1^4)}$，内积$1, 4, 6, 12$给出系数$1, 3, 2, 3$，范数$24 = 1 + 9 + 4 + 9 + 1$只剩下一个$\chi^{(1^4)}$。

所以$\xi^{(2, 1, 1)} = \chi^{(4)} + 2\chi^{(3, 1)} + \chi^{(2, 2)} + \chi^{(2, 1, 1)}$，以及$\xi^{(1^4)} = \chi^{(4)} + 3\chi^{(3, 1)} + 2\chi^{(2, 2)} + 3\chi^{(2, 1, 1)} + \chi^{(1^4)}$。最后一个是正则特征标，每个$\chi^\mu$出现的次数等于它的度数。
:::

::: solution exr:symr-lean-inverse
```lean
import Mathlib.GroupTheory.Perm.Cycle.Type

example {n : ℕ} (σ : Equiv.Perm (Fin n)) : IsConj σ σ⁻¹ :=
  Equiv.Perm.isConj_iff_cycleType_eq.mpr (Equiv.Perm.cycleType_inv σ).symm
```
引理`Equiv.Perm.cycleType_inv`指出`σ⁻¹.cycleType = σ.cycleType`，因为一个循环的逆仍是作用于同样那些点上的循环。然后，`isConj_iff_cycleType_eq`把相同的循环类型变成共轭。对于$S_n$的特征标$\chi$，有$\chi(\sigma^{-1}) = \overline{\chi(\sigma)}$，且有$\chi(\sigma^{-1}) = \chi(\sigma)$，因为$\sigma^{-1}$与$\sigma$共轭。所以$\chi(\sigma)$是实数。
:::

::: solution exr:symr-s6-table
测试`TestS6`在`examples/A8/symmetric/symmetric_test.go`中调用`Table(6)`，并检查度数以及$(3, 2, 1)$是$6$的唯一自共轭划分。用`TestTables`检查$\chi^{\lambda'} = \varepsilon\chi^\lambda$，就得到在奇置换处为 0 的那些行。`TestTables`检查这些行是标准正交的。取同属$1$、$(1\ 2)$、$(1\ 2)(3\ 4)$、$(1\ 2)(3\ 4)(5\ 6)$、$(1\ 2\ 3)$、$(1\ 2\ 3)(4\ 5)$、$(1\ 2\ 3)(4\ 5\ 6)$、$(1\ 2\ 3\ 4)$、$(1\ 2\ 3\ 4)(5\ 6)$、$(1\ 2\ 3\ 4\ 5)$和$(1\ 2\ 3\ 4\ 5\ 6)$这些共轭类的元素。表格如下。

| | $1$ | $2$ | $2^2$ | $2^3$ | $3$ | $3\,2$ | $3^2$ | $4$ | $4\,2$ | $5$ | $6$ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 尺寸 | $1$ | $15$ | $45$ | $15$ | $40$ | $120$ | $40$ | $90$ | $90$ | $144$ | $120$ |
| $(6)$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $(5, 1)$ | $5$ | $3$ | $1$ | $-1$ | $2$ | $0$ | $-1$ | $1$ | $-1$ | $0$ | $-1$ |
| $(4, 2)$ | $9$ | $3$ | $1$ | $3$ | $0$ | $0$ | $0$ | $-1$ | $1$ | $-1$ | $0$ |
| $(4, 1, 1)$ | $10$ | $2$ | $-2$ | $-2$ | $1$ | $-1$ | $1$ | $0$ | $0$ | $0$ | $1$ |
| $(3, 3)$ | $5$ | $1$ | $1$ | $-3$ | $-1$ | $1$ | $2$ | $-1$ | $-1$ | $0$ | $0$ |
| $(3, 2, 1)$ | $16$ | $0$ | $0$ | $0$ | $-2$ | $0$ | $-2$ | $0$ | $0$ | $1$ | $0$ |
| $(3, 1^3)$ | $10$ | $-2$ | $-2$ | $2$ | $1$ | $1$ | $1$ | $0$ | $0$ | $0$ | $-1$ |
| $(2, 2, 2)$ | $5$ | $-1$ | $1$ | $3$ | $-1$ | $-1$ | $2$ | $1$ | $-1$ | $0$ | $0$ |
| $(2, 2, 1, 1)$ | $9$ | $-3$ | $1$ | $-3$ | $0$ | $0$ | $0$ | $1$ | $1$ | $-1$ | $0$ |
| $(2, 1^4)$ | $5$ | $-3$ | $1$ | $1$ | $2$ | $0$ | $-1$ | $-1$ | $-1$ | $0$ | $1$ |
| $(1^6)$ | $1$ | $-1$ | $1$ | $-1$ | $1$ | $-1$ | $1$ | $-1$ | $1$ | $1$ | $-1$ |

奇共轭类是第$2$、$2^3$、$3\,2$、$4$和$6$列。只有$(3, 2, 1)$这一行在所有列中都是$0$，且$(3, 2, 1)$是$6$的唯一自共轭划分。度数的平方和为$1 + 25 + 81 + 100 + 25 + 256 + 100 + 25 + 81 + 25 + 1 = 720$。
:::

::: solution exr:symr-row-column-sort
称一个数具有第$j$级，如果它位于$t$的第$j$行。由假设，$s$的每一列中每一级至多有一个数。在每一列内逐步改变$s$，按$i = 1, 2, \dots$依次进行。在第$i$步，若某列有第$i$级的数，就把它移到第$1, \dots, i - 1$级的数下面的最高位置。这样每列的数集不变，所以假设仍成立。

第 $i$ 步之后，该列在最上面的位置放着第 $1, \dots, i$ 级的数，且至多有 $i$ 个。所以它们位于新填法的前 $i$ 行。$t$ 的前 $i$ 行中的全部 $\lambda_1 + \dots + \lambda_i$ 个数，现在都位于$\mu$的一个填法的前 $i$ 行中，这些行共有 $\mu_1 + \dots + \mu_i$ 个位置。所以对每个 $i$，都有 $\mu_1 + \dots + \mu_i \ge \lambda_1 + \dots + \lambda_i$，并且 $\mu \trianglerighteq \lambda$。
:::

::: solution exr:symr-unique-orbits
由于$\varepsilon\operatorname{Ind}_{S_{\lambda'}}1 = \operatorname{Ind}_{S_{\lambda'}}\operatorname{Res}\varepsilon$，互反性给出$\langle \xi^\lambda, \varepsilon\xi^{\lambda'} \rangle = \langle \operatorname{Res}_{S_{\lambda'}}\xi^\lambda, \varepsilon \rangle$。特征标$\operatorname{Res}_{S_{\lambda'}}\xi^\lambda$是$S_{\lambda'}$在形状为$\lambda$的 tabloid 上的置换特征标。它是各个轨道上$\operatorname{Ind}_K^{S_{\lambda'}}1$的和，其中$K$是轨道中一个 tabloid 的稳定子。由互反性，$\langle \operatorname{Ind}_K 1, \varepsilon \rangle = \langle 1, \operatorname{Res}_K\varepsilon \rangle_K$；当$\varepsilon$在$K$上平凡时它等于$1$，否则等于$0$。

取一个填充 $s$ 的 $\lambda$，令 $S_{\lambda'}$ 为将 $s$ 的每一列映射到自身的排列群。列的长度为 $\lambda'_1, \lambda'_2, \dots$，因此该群与 Young 子群 $S_{\lambda'}$ 相共轭，从该群诱导得到的特征相同。在该群中，一个托布利德 $\{t\}$ 的稳定子群是由将每一组（行 $i$ 的 $t$）$\cap$（列 $j$ 的 $s$）映射到自身的排列构成的。如果其中一组包含两个数字，则 $K$ 包含它们的对换，且 $\varepsilon$ 在 $K$ 上非平凡。否则，$K = 1$。因此，内积等于那些没有行 $t$ 中两个数字位于同一列 $s$ 的托布利德 $\{t\}$ 的轨道数。

根据@lem:symr-row-column的第 2 部分，这样的$t$的第$i$行在$s$的每一列$1, \dots, \lambda_i$中恰有一个数。所以$\{t\}$对每一列$j$给出列$j$中的数与行$i$之间的双射，其中$\lambda_i \ge j$。列群自由地作用在这些双射上，且只有一个轨道。这个轨道中的一个元素就是$s$本身的 tabloid。所以恰好只有一个轨道，从而$\langle \xi^\lambda, \varepsilon\xi^{\lambda'} \rangle = 1$。
:::

::: solution exr:symr-split-direct
设$\chi = \chi^\lambda$。函数$\frac{1}{2}(1 + \varepsilon)$在$A_n$上取$1$，在外部取$0$，因此
$$ \langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_{A_n} = \frac{2}{n!}\sum_{\sigma \in S_n}\frac{1 + \varepsilon(\sigma)}{2}|\chi(\sigma)|^2 = \langle \chi, \chi \rangle + \langle \chi, \varepsilon\chi \rangle = 1 + \langle \chi, \varepsilon\chi \rangle . $$
这里$\varepsilon\chi = \chi^{\lambda'}$由@prop:symr-conjugate不可约。若$\lambda' \ne \lambda$，则$\langle \chi, \varepsilon\chi \rangle = 0$，所以$\operatorname{Res}\chi$的范数为$1$，且不可约。它等于$\operatorname{Res}\chi^{\lambda'}$，因为$\varepsilon = 1$在$A_n$上成立。这是第 1 部分。

若$\lambda' = \lambda$，则$\operatorname{Res}\chi$的范数为$2$，所以$\operatorname{Res}\chi = \theta_1 + \theta_2$，其中$\theta_1, \theta_2$是$A_n$的两个不同的不可约特征标。设$\tau = (1\ 2)$，且${}^\tau\theta(a) = \theta(\tau^{-1}a\tau)$。对$a \in A_n$，诱导特征标公式给出$(\operatorname{Ind}\theta_1)(a) = \theta_1(a) + {}^\tau\theta_1(a)$，而在$A_n$之外有$\operatorname{Ind}\theta_1 = 0$。由互反律得$\langle \operatorname{Ind}\theta_1, \chi \rangle = \langle \theta_1, \operatorname{Res}\chi \rangle = 1$。所以对特征标$\psi$或$\psi = 0$都有$\operatorname{Ind}\theta_1 = \chi + \psi$。

特征标$\chi$是$S_n$上的类函数，所以${}^\tau\theta_1 + {}^\tau\theta_2 = \operatorname{Res}\chi = \theta_1 + \theta_2$，且${}^\tau\theta_1$等于$\theta_1$或$\theta_2$。假设${}^\tau\theta_1 = \theta_1$。则${}^\tau\theta_2 = \theta_2$，且$\operatorname{Ind}\theta_1$的限制是$2\theta_1$。但它也包含$\operatorname{Res}\chi = \theta_1 + \theta_2$，这是不可能的。所以${}^\tau\theta_1 = \theta_2$。于是$\theta_1(1) = \theta_2(1) = \chi(1)/2$，且$\theta_1$和$\theta_2$在$S_n$下共轭。这是第2部分。
:::

::: solution exr:symr-s5-gram-schmidt
使用@sec:symr-tables的类顺序。数一数把循环放入各行的方法数，得到
$$ \xi^{(2, 2, 1)} = 30, 6, 2, 0, 0, 0, 0, \qquad \xi^{(2, 1^3)} = 60, 6, 0, 0, 0, 0, 0, \qquad \xi^{(1^5)} = 120, 0, 0, 0, 0, 0, 0 . $$
各共轭类的大小为$1, 10, 15, 20, 20, 30, 24$时，$\xi^{(2, 2, 1)}$与$\chi^{(5)}, \chi^{(4, 1)}, \chi^{(3, 2)}, \chi^{(3, 1, 1)}$的内积为$1, 2, 2, 1$。例如，$\langle \xi^{(2, 2, 1)}, \chi^{(4, 1)} \rangle = \frac{1}{120}(30 \cdot 4 + 10 \cdot 6 \cdot 2) = 2$。所以
$$ \chi^{(2, 2, 1)} = \xi^{(2, 2, 1)} - 1 - 2\chi^{(4, 1)} - 2\chi^{(3, 2)} - \chi^{(3, 1, 1)} = 5, -1, 1, -1, -1, 1, 0 . $$
接下来是$\langle \xi^{(2, 1^3)}, \chi \rangle = \frac{1}{2}(\chi(1) + \chi((1\ 2)))$，它给出目前五行的$1, 3, 3, 3, 2$。所以
$$ \chi^{(2, 1^3)} = \xi^{(2, 1^3)} - 1 - 3\chi^{(4, 1)} - 3\chi^{(3, 2)} - 3\chi^{(3, 1, 1)} - 2\chi^{(2, 2, 1)} = 4, -2, 0, 1, 1, 0, -1 . $$
最后，$\langle \xi^{(1^5)}, \chi \rangle = \chi(1)$，它给出$1, 4, 5, 6, 5, 4$，以及
$$ \chi^{(1^5)} = \xi^{(1^5)} - \sum_{\mu \ne (1^5)}\chi^\mu(1)\chi^\mu = 1, -1, 1, 1, -1, -1, 1 . $$
符号特征标$\varepsilon$的取值为$1, -1, 1, 1, -1, -1, 1$。所以三行分别是$\varepsilon\chi^{(3, 2)}$、$\varepsilon\chi^{(4, 1)}$和$\varepsilon$，正如@prop:symr-conjugate所说，因为$(2, 2, 1) = (3, 2)'$、$(2, 1^3) = (4, 1)'$和$(1^5) = (5)'$。
:::

::: solution exr:symr-frobenius-formula
1. 设$\alpha_i \ge 0$。行长分别为$\alpha_1, \dots, \alpha_k$的托布利德构成一个置换模的基，该模同构于$M^\mu$：按行长从小到大的顺序重新编号各行。这样的托布利德被$\sigma$固定，当且仅当$\sigma$的每个循环都落在某一行内。因此$\xi^\alpha(\sigma)$就是$i$将每个循环放入一行的放法数，第$i$行中循环长度之和为$\alpha_i$。展开乘积$\prod_j (x_1^{\rho_j} + \dots + x_k^{\rho_j})$时，在因子$j$中选出项$x_i^{\rho_j}$，就会把循环$j$放入第$i$行。所以$x_1^{\alpha_1} \cdots x_k^{\alpha_k}$的系数也数出同样的放法。当某些$\alpha_i < 0$时，等式两边都是$0$。
2. 设$w \ne 1$，并设$\alpha = \lambda + \delta - w(\delta)$，其中所有$\alpha_i \ge 0$。对每个$r$，
$$ \alpha_1 + \dots + \alpha_r = \lambda_1 + \dots + \lambda_r + (\delta_1 + \dots + \delta_r) - (\delta_{w(1)} + \dots + \delta_{w(r)}) \ge \lambda_1 + \dots + \lambda_r , $$
因为$\delta_1, \dots, \delta_r$是$\delta$中最大的$r$个分量。对某些$r$，不等式是严格的，因为$w$并非对所有$r$都把$\{1, \dots, r\}$映入自身。设$\mu$为$\alpha$排序后的结果。排序只能使前$r$个分量之和变大，所以$\mu \trianglerighteq \lambda$且$\mu \ne \lambda$。于是$\omega_\lambda = \xi^\lambda + \sum_{\mu \triangleright \lambda} b_\mu\xi^\mu$，其中整数为$b_\mu$。由@prop:symr-triangular，$\xi^\lambda = \chi^\lambda$加上特征标$\chi^\nu$（其中$\nu \triangleright \lambda$），而每个$\xi^\mu$（其中$\mu \triangleright \lambda$）都是特征标$\chi^\nu$（其中$\nu \trianglerighteq \mu \triangleright \lambda$）的和。这就给出了$\omega_\lambda$的形式。
3. 用@prop:symr-triangular来分解$S_4$，并用@exr:symr-s4-matrices。对$\lambda = (4)$，有$\omega = \xi^{(4)} = \chi^{(4)}$。对$(3, 1)$和$(2, 2)$，有$\delta = (1, 0)$、$\omega_{(3, 1)} = \xi^{(3, 1)} - \xi^{(4)} = \chi^{(3, 1)}$和$\omega_{(2, 2)} = \xi^{(2, 2)} - \xi^{(3, 1)} = \chi^{(2, 2)}$。对$(2, 1, 1)$，取$\delta = (2, 1, 0)$，四个非零项给出$\omega = \xi^{(2, 1, 1)} - \xi^{(2, 2)} - \xi^{(3, 1)} + \xi^{(4)} = \chi^{(2, 1, 1)}$。对$(1^4)$，取$\delta = (3, 2, 1, 0)$，$24$个项中有八个非零，它们给出
$$ \omega_{(1^4)} = \xi^{(1^4)} - 3\xi^{(2, 1, 1)} + \xi^{(2, 2)} + 2\xi^{(3, 1)} - \xi^{(4)} . $$
$\chi^{(4)}$的系数是$1 - 3 + 1 + 2 - 1 = 0$，$\chi^{(3, 1)}$的系数是$3 - 6 + 1 + 2 = 0$，$\chi^{(2, 2)}$的系数是$2 - 3 + 1 = 0$，$\chi^{(2, 1, 1)}$的系数是$3 - 3 = 0$。所以$\omega_{(1^4)} = \chi^{(1^4)}$。
:::

::: solution exr:symr-column-sums
1. 若排列$q$把$t$的每一列都映到自身，则$\sigma q\sigma^{-1}$也把$\sigma t$的每一列都映到自身，反之亦然。由于$\varepsilon(\sigma q\sigma^{-1}) = \varepsilon(q)$和$\sigma\{qt\} = \{(\sigma q\sigma^{-1})\sigma t\}$，$\sigma e_t$之和等于$e_{\sigma t}$之和。
2. 把托布利德写成两行，两行之间加一条横线。$t_1$的各列是$\{1, 3\}$和$\{2, 4\}$，$t_2$的各列是$\{1, 2\}$和$\{3, 4\}$。所以
$$ e_1 = e_{t_1} = \{12|34\} - \{14|23\} - \{23|14\} + \{34|12\}, \qquad e_2 = e_{t_2} = \{13|24\} - \{14|23\} - \{23|14\} + \{24|13\} . $$
它们线性无关，因为只有$e_1$具有托布利德$\{12|34\}$。若$q$把$t$的每一列都映到自身，则$e_{qt} = \varepsilon(q)e_t$。由第1部分，$(1\ 2)e_2 = e_{(1\ 2)t_2} = -e_2$；同理$(3\ 4)e_2 = -e_2$。填充$(1\ 2)t_1$的列是$\{2, 3\}$和$\{1, 4\}$，且$e_{(1\ 2)t_1} = \{12|34\} - \{13|24\} - \{24|13\} + \{34|12\} = e_1 - e_2$。对$(3\ 4)t_1$同样成立。最后，$(2\ 3)t_1 = t_2$和$(2\ 3)t_2 = t_1$。所以这些矩阵是
$$ (1\ 2), (3\ 4) \mapsto \begin{pmatrix} 1 & 0 \\ -1 & -1 \end{pmatrix}, \qquad (2\ 3) \mapsto \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} . $$
这三个对换生成了$S_4$，因此$e_1$和$e_2$的张成是子模。
3. 设$A$和$B$是$(1\ 2)$和$(2\ 3)$的矩阵。在$1$和$(1\ 2)$处的迹分别为$2$和$0$。$(3\ 4)$的矩阵也是$A$，且$A^2 = I$，所以$(1\ 2)(3\ 4)$的迹为$2$。乘积$AB$和$ABA$是$(1\ 2)(2\ 3)$和$(1\ 2)(2\ 3)(3\ 4)$的矩阵，分别是一个$3$-循环和一个$4$-循环。它们的迹分别是$-1$和$0$。所以该特征标在共轭类$1$、$(1\ 2)$、$(1\ 2)(3\ 4)$、$(1\ 2\ 3)$、$(1\ 2\ 3\ 4)$上的值依次为$2, 0, 2, -1, 0$。这就是$\chi^{(2, 2)}$，即@sec:ctab-opening的$2$次不可约特征标。
:::
