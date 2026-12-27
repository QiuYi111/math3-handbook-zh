---
title: F[x] 上的矩阵与史密斯形式
---

$A$的不变量来自矩阵$xI - A$，它的元素是多项式。本节只用行变换和列变换化简这类矩阵，就像 A1 中化简数矩阵一样。区别在于，这里只能除以非零常数，即次数为$0$的多项式。所以目标不是单位矩阵，而是一个多项式对角矩阵。

## F[x]上的初等运算

设$M$为一个$m \times k$矩阵，其元素属于$F[x]$。对其行进行的初等运算有：

1. 交换两行；
2. 将某一行乘以$F$中的非零常数$c$；
3. 将某一行的$q$倍加到另一行，其中$q$是$F[x]$中的多项式。

对列的运算相同，只是把行换成列。每种运算都有同类型的逆运算：第三种运算用$-q$抵消。每种运算都相当于乘上一个$F[x]$上的初等矩阵，行运算乘在左边，列运算乘在右边。两个矩阵在 F[x] 上[等价]{.idx}，记作$M \approx N$，是指可以通过有限次初等运算把$M$变成$N$。这时$N = PMQ$，其中$P$和$Q$是初等矩阵的乘积，并且$\det P$和$\det Q$是非零常数。

不允许用 $x$ 乘一行。其逆运算将用 $1/x$ 相乘，而这不是多项式。

::: definition def:rcf-smith-form (Smith 标准形)
一个$m \times k$矩阵 over $F[x]$处于**Smith形式**当且仅当它是对角矩阵。
$$ \operatorname{diag}(d_1, d_2, \dots, d_r, 0, \dots, 0), $$
每个$d_i$都是首一多项式，且$d_1 \mid d_2 \mid \dots \mid d_r$。末尾的零可以省略。
:::

::: lean def:rcf-smith-form
:::

为证明 Smith 标准形存在且唯一，我们需要行变换的一个不变量。对$1 \leq j \leq \min(m, k)$，令$D_j(M)$为$M$的所有$j \times j$阶子式的首一最大公因式；若这些子式全为$0$，则取$0$。

::: lemma lem:rcf-minors (各子式的最大公约数) {lean="none: Mathlib has no gcd of the minors of a matrix over a polynomial ring, the determinantal divisors"}
如果 $M \approx N$，则 $D_j(M) = D_j(N)$ 对每个 $j$ 成立。
:::

::: proof
只需检查一种行变换，列的情况相同。交换两行或乘以常数，只会让每个$j \times j$子式至多相差一个常数倍。设$N$由$M$把第$s$行的$q$倍加到第$t$行得到。若$N$的一个$j \times j$子式不含第$t$行，或同时含第$s$行和第$t$行，它就等于$M$的同一个子式。若这个子式含第$t$行但不含第$s$行，则它等于$M$的相应子式加上$q$乘以$M$的一个子式，这是按一行之和展开的规则（A1，@thm:det-unique）。无论哪种情形，$N$的子式都是$M$的子式在$F[x]$上的线性组合，所以$D_j(M)$整除$D_j(N)$。逆运算给出反向的整除关系，而两者都是首一的。
:::

::: theorem thm:rcf-smith-form (Smith 标准形) {lean="none: Mathlib has the Smith normal form of a submodule over a principal ideal domain, but not the Smith form of a matrix over F[x] with its entries from the minors"}
每个$F[x]$上的矩阵$M$都等价于唯一一个 Smith 标准形矩阵。其对角线元素是
$$ d_1 = D_1(M), \qquad d_j = \frac{D_j(M)}{D_{j-1}(M)} \quad (j = 2, \dots, r), $$
其中$r$是满足$D_j(M) \neq 0$的最大$j$。
:::

::: proof
存在性。若$M = 0$，则无需操作。否则，把次数最低的元素移到$(1, 1)$的位置，称为主元$a$。将第$1$列的其他元素$b$除以$a$，写成$b = qa + r$，其中$\deg r < \deg a$（@prop:minp-division）。用$q$倍第$1$行减去$b$所在的行，该位置便剩下$r$。对第$1$行用列变换同样处理。若有某个余数不是$0$，它的次数比$a$小，就把它作为新主元重新开始。若所有余数都是$0$，则除$a$外，第一行和第一列其余元素都是$0$。若$a$整除其余每个元素，就停止。否则，把$a$不能整除的那个元素所在的行加到第$1$行，再重新开始：带余除法会得到次数更小的余数。每次重新开始，主元的次数都会降低，所以过程会停止。将$a$化为首一，然后对去掉第$1$行和第$1$列后的矩阵重复上述步骤。它的元素都是$a$的倍数，所以之后的主元都是$a$的倍数。

唯一性。对于 Smith 标准形的矩阵$\operatorname{diag}(d_1, \dots, d_r, 0, \dots)$，一个非零的$j \times j$子式是$d_i$中$j$个元素的乘积。由于$d_1 \mid d_2 \mid \dots$，每个这样的乘积都是其中某一个的倍数，即$d_1 d_2 \cdots d_j$的倍数。所以当$j \leq r$时$D_j = d_1 \cdots d_j$，当$j > r$时$D_j = 0$。由@lem:rcf-minors可知，这些最大公因式对$M$都相同，于是按命题所述得到各个$d_j$。
:::

存在性证明本身就是一个算法。它只用到带余除法，所以可以在我们能精确计算的每个域上运行。函数`Smith`在`examples/A2/smith`上运行它，以$\mathbb{Q}$为例。

::: algorithm alg:rcf-smith (Smith 标准形)
1. 对$k = 1, 2, \dots$，只要从$k$开始的行和列中还有非零元，就继续
2. | 将一个次数最低的非零元素移到$(k, k)$位置
3. | 将第$k$列的其余元素和第$k$行分别除以它，再减去这些倍数
4. | 若余数不是 $0$，则转到步骤 2
5. | 若$(k, k)$不能整除某个$(i, j)$元素（$i, j > k$），则把第$i$行加到第$k$行，并返回步骤 2
6. | 将元素$(k, k)$化为首一多项式
7. 返回对角线
:::

::: example ex:rcf-smith-two (2×2 的史密斯标准形)
设$M = \begin{bmatrix} x^2 & x + 1 \\ x - 1 & x^2 \end{bmatrix}$定义在$\mathbb{Q}[x]$上。主元是$x + 1$，次数为$1$。交换两列。由于$x^2 = (x - 1)(x + 1) + 1$，用第$2$行减去第$1$行的$x - 1$倍，再用第$2$列减去第$1$列的$x - 1$倍：
$$ \begin{bmatrix} x + 1 & x^2 \\ x^2 & x - 1 \end{bmatrix} \approx \begin{bmatrix} x + 1 & 1 \\ 1 & x^2 - x^3 \end{bmatrix}. $$
余数为$1$，次数为$0$，因此$1$是新的主元。交换行，用行$2$减去$x + 1$倍的行$1$，并化简行$1$：
$$ \begin{bmatrix} 1 & x^2 - x^3 \\ x + 1 & 1 \end{bmatrix} \approx \begin{bmatrix} 1 & 0 \\ 0 & x^4 - x^2 + 1 \end{bmatrix}. $$
作为验证，$D_1 = 1$，且$D_2 = \det M = x^4 - x^2 + 1$。@fig:rcf-smith-steps与次数相符。
:::

::: figure fig:rcf-smith-steps {fig=a2-rcf-smith-steps width=1.0}
算法过程中$M$在@ex:rcf-smith-two中的各元素的次数。横线表示零元素。加框的主元次数为$1$，其后为$0$。$(2, 2)$处的元素次数变为$4 = \deg \det M$。
:::

对于较大的矩阵，公式$d_j = D_j / D_{j-1}$是很好的验证方法；对于较小的矩阵，它往往是最快的方法。@fig:rcf-smith-diagonal展示了 Smith 标准形的结构及对应的最大公因式。

::: example ex:rcf-smith-jordan (xI - J 的Smith型)
设$J = J_2(2) \oplus J_1(2)$，且
$$ xI - J = \begin{bmatrix} x - 2 & -1 & 0 \\ 0 & x - 2 & 0 \\ 0 & 0 & x - 2 \end{bmatrix}. $$
条目$-1$给出$D_1 = 1$。每个$2 \times 2$阶余子式都是$x - 2$的倍数，行$1, 3$与列$2, 3$的余子式是$-(x - 2)$。因此$D_2 = x - 2$。最后，$D_3 = (x - 2)^3$。Smith 形式为$\operatorname{diag}(1, x - 2, (x - 2)^2)$。
:::

::: figure fig:rcf-smith-diagonal {fig=a2-rcf-smith-diagonal width=0.8}
一个Smith标准型矩阵，具有$3 \times 4$，$d_1 = 1$，$d_2 = x$和$d_3 = x^2 (x + 1)$。每条箭头表示整除关系。右侧是各阶子式的最大公因数，即$D_j = d_1 \cdots d_j$。
:::

::: pitfall pit:rcf-row-only (行变换需要配合列变换)
只用行变换时，$M$可以化为上三角形式（Hermite 标准形），但一般不能化为对角形。以$M = \begin{bmatrix} x & 1 \\ 0 & x \end{bmatrix}$为例。行变换得到的每一行都是$f \cdot (x, 1) + g \cdot (0, x)$。这样的行只有当$f = -gx$时才形如$(a, 0)$，此时$a = -gx^2$。形如$(0, b)$的行需要满足$f = 0$，所以$b$是$x$的倍数。因此，在对角形$\operatorname{diag}(a, b)$中，$\det$应是$x^3$的倍数，而不是$x^2$。同时使用列变换时，Smith 标准形为$\operatorname{diag}(1, x^2)$。
:::

::: check chk:rcf-smith
根据各阶子式的最大公因式，求$\begin{bmatrix} x & 0 \\ 0 & x + 1 \end{bmatrix}$和$\begin{bmatrix} x - 1 & 0 \\ 0 & x - 1 \end{bmatrix}$在$\mathbb{Q}[x]$上的 Smith 标准形。
:::
