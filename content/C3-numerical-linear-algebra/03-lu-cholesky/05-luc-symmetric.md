---
title: 对称矩阵
---

对称矩阵的独立元素只有一般矩阵的一半，其分解的计算量也应只有一半。对于正定矩阵，这就是A1中的Cholesky分解$A = L L^{\mathsf T}$（@thm:cholesky，@alg:cholesky）。它约需$\frac{1}{3} n^{3}$次浮点运算，无需选主元，C1还证明了它没有增长因子时后向稳定（@thm:dls-cholesky-stable）。原因在于@thm:luc-schur-spd：每个舒尔补都正定，所以每个主元都为正。对不定对称矩阵，这些都不成立。

## LDLᵀ 分解

没有伴随列交换的行交换会破坏对称性。将行$i$与行$j$、列$i$与列$j$一起进行对称交换，可以保持对称性：对任意置换矩阵$P$，$P A P^{\mathsf T}$都是对称的。

::: definition def:luc-ldlt (LDLᵀ 分解)
对称矩阵$A$的**LDLᵀ分解**是$P A P^{\mathsf T} = L D L^{\mathsf T}$，其中$P$是置换矩阵，$L$是单位下三角矩阵，$D$是对称的分块对角矩阵，各块阶数为1或2。当$D$在第$k$和第$k + 1$行有一个2阶块时，$L$的元素$l_{k + 1, k}$为0。
:::

当所有块的阶均为 1 和 $P = I$时，这是 A1（@eq:ldlt）的因子分解 $A = L D L^{\mathsf T}$，其为对角 $D$。

::: proposition prop:luc-ldlt-exists (不用选主元的LDLᵀ分解)
设$A$是$n$阶对称矩阵，且其$k$阶前导块$A_k$对$k = 1, \dots, n - 1$可逆。那么$A = L D L^{\mathsf T}$，其中$L$是单位下三角矩阵，$D$是对角矩阵，且$d_k = \det A_k / \det A_{k - 1}$，其中$\det A_0 = 1$。
:::

::: proof
由@prop:luc-schur-det的第1部分可知，$\det A_k$是消去法前$k$个主元的乘积。所以主元$d_1, \dots, d_{n - 1}$都非零，不用交换就能把消去进行到底，并且@thm:lu给出$A = L U$，其中$u_{kk} = d_k = \det A_k / \det A_{k - 1}$。写成$U = D M^{\mathsf T}$，其中$D$是$U$的对角元，$M$是单位下三角矩阵。那么
$$ L^{-1} A L^{-\mathsf T} = D M^{\mathsf T} L^{-\mathsf T} . $$
左边是对称的。因为$M^{\mathsf T} L^{-\mathsf T}$是单位上三角矩阵，右边也是上三角矩阵。所以两边都是对角矩阵，且右边等于$D$。因此，当$d_k \ne 0$时，$M^{\mathsf T} L^{-\mathsf T}$的第$k$行是$e_k^{\mathsf T}$，这对$k < n$成立；第$n$行是$e_n^{\mathsf T}$，因为该矩阵是单位上三角矩阵。因此$M^{\mathsf T} L^{-\mathsf T} = I$，所以$M = L$$A = L D L^{\mathsf T}$。
:::

该分解约需$\frac{1}{3} n^{3}$次浮点运算，因为每次更新舒尔补只需更新其下三角部分。但@prop:luc-ldlt-exists的条件可能不满足，而对称交换并不能总能补救。矩阵
$$ J = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} $$
可逆且对称。两个置换都得到$P J P^{\mathsf T} = J$，而若$J = L D L^{\mathsf T}$且$D$是对角矩阵，就需要$d_1 = j_{11} = 0$，进而得到$l_{21} d_1 = j_{21} = 1$。所以$J$本身必须作为主元，即$D$中一个2阶块。当每个对角元都比非对角元小得多时，1阶主元很小，而增长很大。

## Bunch与Kaufman的选主元方法

J. R. Bunch和L. Kaufman找到了一种策略：每步最多查看两列，代价与部分选主元法差不多，并能控制增长[@bunch1977]。它用到数
$$ \alpha = \frac{1 + \sqrt{17}}{8} \approx 0.6404 . $$ {#eq:luc-alpha}

::: definition def:luc-bunch-kaufman (Bunch-Kaufman选主元法)
在对称矩阵的LDLᵀ分解的第$k$步中，设$\lambda$是活跃块第$k$列中主对角线以下元素的最大绝对值。设$r$是取得这一值的行。若$\lambda = 0$，则该列已经完成消元，$a_{kk}$是1阶主元。否则，设$\sigma$是第$r$列中非对角元素的最大绝对值。**Bunch-Kaufman选主元法**取：

1. 若$\lvert a_{kk} \rvert \ge \alpha \lambda$，则取1阶主元$a_{kk}$；
2. 否则，若$\lvert a_{kk} \rvert \sigma \ge \alpha \lambda^{2}$，则取1阶主元$a_{kk}$；
3. 否则，若$\lvert a_{rr} \rvert \ge \alpha \sigma$，则对称交换$k$和$r$后，取1阶主元$a_{rr}$；
4. 否则，对称交换$k + 1$和$r$后，取2阶主元$\begin{pmatrix} a_{kk} & a_{rk} \\ a_{rk} & a_{rr} \end{pmatrix}$。
:::

函数`BunchKaufman`做出这一选择，然后消去一列或两列。

一个一阶主元，其下方元素为$a_{ik}$，把当前块替换为它的舒尔补$a_{ij} \leftarrow a_{ij} - a_{ik} a_{kj} / a_{kk}$。一个二阶主元$E$，其下方有两列的块$C$，把当前块替换为$A_{22} - C E^{-1} C^{\mathsf T}$，同样是舒尔补。增长因子$\rho_n$是所有这些块中最大元素与$A$中最大元素之比，定义同C1。

::: theorem thm:luc-bunch-kaufman-growth (Bunch-Kaufman选主元法的增长情况)
设$A$对称且可逆。那么Bunch-Kaufman选主元法选出的每个主元都可逆，且
$$ \rho_n \le \Bigl( 1 + \frac{1}{\alpha} \Bigr)^{n - 1} \approx 2.56^{\, n - 1} . $$ {#eq:luc-bk-growth}
:::

::: proof
设$\mu$为一步之前当前块中最大的绝对值。因为第$r$列含有大小为$\lambda$的元素$a_{kr}$，所以$\lambda \le \sigma \le \mu$。下面证明：一阶主元的一步使$\mu$至多增大为原来的$1 + 1/\alpha$倍，二阶主元的一步使其至多增大为原来的$1 + 2/(1 - \alpha)$倍。

情况1：$\lvert a_{ik} / a_{kk} \rvert \le \lambda / (\alpha \lambda) = 1/\alpha$，所以$\lvert a_{ij} - (a_{ik} / a_{kk}) a_{kj} \rvert \le \mu + \mu/\alpha$。情况2：$\lvert a_{ik} a_{kj} / a_{kk} \rvert \le \lambda^{2} / \lvert a_{kk} \rvert \le \sigma/\alpha \le \mu/\alpha$。情况3：第$r$列的非对角元素绝对值至多为$\sigma$，主元绝对值至少为$\alpha \sigma$，所以乘子的大小至多为$1/\alpha$，与情况1相同。在情况1和情况3中，主元非零，因为$\lambda > 0$。在情况2中，主元因其不等式而非零。若$\lambda = 0$，则当前块的第$k$列非对角元素全为0，而由@prop:luc-schur-det的第2部分，当前块可逆，所以$a_{kk} \ne 0$；该步骤不改变其他任何元素。

情况4：这里$\lvert a_{kk} \rvert < \alpha \lambda^{2}/\sigma$和$\lvert a_{rr} \rvert < \alpha \sigma$，所以$\lvert a_{kk} a_{rr} \rvert < \alpha^{2} \lambda^{2}$，且
$$ \lvert \det E \rvert = \lvert a_{kk} a_{rr} - a_{rk}^{2} \rvert \ge \lambda^{2} - \lvert a_{kk} a_{rr} \rvert > (1 - \alpha^{2}) \lambda^{2} > 0 . $$
因此逆矩阵$E^{-1} = \frac{1}{\det E} \begin{pmatrix} a_{rr} & -a_{rk} \\ -a_{rk} & a_{kk} \end{pmatrix}$各元素的绝对值，至多等于$\frac{1}{(1 - \alpha^{2}) \lambda^{2}} \begin{pmatrix} \alpha \sigma & \lambda \\ \lambda & \alpha \lambda^{2}/\sigma \end{pmatrix}$中对应元素的绝对值。$C$的某一行，在第$k$列处有一个绝对值至多为$\lambda$的元素，在第$r$列处有一个绝对值至多为$\sigma$的元素。所以$C E^{-1} C^{\mathsf T}$的每个元素至多为
$$ \frac{\lambda^{2} \alpha \sigma + 2 \lambda \sigma \lambda + \sigma^{2} \alpha \lambda^{2}/\sigma}{(1 - \alpha^{2}) \lambda^{2}} = \frac{2 (1 + \alpha) \sigma}{1 - \alpha^{2}} = \frac{2 \sigma}{1 - \alpha} \le \frac{2 \mu}{1 - \alpha} . $$

@eq:luc-alpha的数$\alpha$满足方程$4 \alpha^{2} - \alpha - 1 = 0$，该方程等价于$(1 + 1/\alpha)^{2} = 1 + 2/(1 - \alpha)$（@exr:luc-alpha）。所以，消去两列的二阶一步，至多使$\mu$增长为原来的$(1 + 1/\alpha)^{2}$倍，与两个一阶步相同。每个改变当前块的步骤之后至少还剩一列，所以至多$n - 1$列通过更新被消去，从而得到@eq:luc-bk-growth。
:::

这个界大于部分主元法的界$2^{n - 1}$，而且和那里一样，实际矩阵远远达不到这个界。测试程序`TestBunchKaufman`对随机对称矩阵$B + B^{\mathsf T}$做因式分解，其中$B$服从标准正态分布。对$n = 5$、20和100，它分别找到1、4和25个二阶主元，增长因子分别为2.18、2.78和11.4，$\max \lvert P A P^{\mathsf T} - L D L^{\mathsf T} \rvert / \max \lvert a_{ij} \rvert$分别等于$4.6 \cdot 10^{-16}$、$1.1 \cdot 10^{-15}$和$3.5 \cdot 10^{-14}$。N. Higham证明了用这种选主元法的因式分解在范数意义下是向后稳定的[@higham2002，第11章]。

还有一个弱点。这个界针对的是舒尔补的元素，而不是$L$的元素。在情况2中，乘子$a_{ik}/a_{kk}$可以大到$\sigma/(\alpha \lambda)$，而这没有上界。C. Ashcraft、R. Grimes和J. Lewis证明，$L$中的大元素会破坏解的质量。他们提出了一种车寻找法来选择二阶主元，它把$L$的元素限制在$\max(1/\alpha, 1/(1 - \alpha))$以内[@ashcraft1998]。LAPACK提供这两种形式。

::: check chk:luc-symmetric
1. $J$适用@def:luc-bunch-kaufman的哪种情况？$L$和$D$分别是什么？
2. 计算@eq:luc-alpha的$\alpha$，保留四位数字；再计算$1 + 1/\alpha$，保留三位数字。
3. 为何对称交换能保持矩阵的对称性？
:::
