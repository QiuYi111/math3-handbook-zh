---
title: 练习
---

::: exercise exr:pst-small-stats {level=1}
求排列 $31524$、$2413$ 和 $54321$ 的 $\operatorname{inv}$、$\operatorname{des}$、$\operatorname{maj}$、$\operatorname{exc}$、$\operatorname{cyc}$ 和 $\operatorname{rec}$。
:::

::: exercise exr:pst-lehmer-codes {level=1}
1. 求 $3412$ 和 $54321$ 的勒梅尔码。
2. 在编码$(1, 2, 0, 0)$和$(3, 1, 1, 0, 0)$上运行@alg:pst-lehmer，并用@eq:pst-inv-code检验结果的逆序数。
:::

::: exercise exr:pst-eulerian-five {level=1}
1. 计算欧拉三角形的第5行，并验证其总和为$5!$。
2. 一个恰好有一个下降点的排列，先递增到位置$k$，再从位置$k + 1$起递增。证明它由其前$k$个值唯一确定，并由此推出$A(n, 2) = 2^n - n - 1$。
:::

::: exercise exr:pst-distributions {level=1 compute=true}
使用`examples/D2/permstat`中的`Distribution`，打印$\operatorname{inv}$、$\operatorname{maj}$和$\operatorname{des}$在$S_5$和$S_6$上的分布。将前两个与@eq:pst-inversion-gf比较，第三个与@fig:pst-eulerian-triangle比较。
:::

::: exercise exr:pst-inverse-inversions {level=2 lean=true}
用$w$的逆序与$w^{-1}$的逆序之间的双射，证明对每个排列$w$都有$\operatorname{inv}(w^{-1}) = \operatorname{inv}(w)$。$w \mapsto w^{-1}$对@fig:pst-inversion-diagram中$w$的图做了什么？
:::

::: lean exr:pst-inverse-inversions
:::

::: exercise exr:pst-average-inversions {level=2}
以两种方法证明$\operatorname{inv}(w)$在$w \in S_n$上的平均值为$n (n - 1)/4$。

1. 对固定的两个位置$i < j$，将每个$w$与交换值$w_i$和$w_j$后得到的排列配对。
2. 对@eq:pst-inversion-gf在$q = 1$处求导，如@sec:pst-statistics所示。
:::

::: exercise exr:pst-sign-sum {level=2 lean=true}
将$q = -1$代入@eq:pst-inversion-gf和@eq:pst-macmahon。推出当$n \ge 2$时，$[n]$的偶排列与奇排列一样多，主指数为偶数的排列与主指数为奇数的排列也一样多。
:::

::: lean exr:pst-sign-sum
:::

::: exercise exr:pst-des-gf {level=2 compute=true}
证明@eq:pst-eulerian-rec等价于
$$ A_n(x) = n x \, A_{n-1}(x) + x (1 - x) \, A_{n-1}'(x) \qquad (n \ge 2) . $$
用$A_3(x) = x + 4x^2 + x^3$按这种方法计算$A_4(x)$，并用`examples/D2/poly`的多项式将$n \le 10$的$A_n(x)$与`EulerianRow`进行核对。
:::

::: exercise exr:pst-squares {level=2}
1. 使用@thm:pst-eulerian-gf将$\sum_m m^2 x^m$和$\sum_m m^3 x^m$写成分数形式，并检验$x^3$在第二项中的系数。
2. 将第一个式子乘以$1/(1 - x)$，并利用@prop:gf-negative-powers得出$1^2 + 2^2 + \dots + m^2 = \binom{m+2}{3} + \binom{m+1}{3}$。
:::

::: exercise exr:pst-avoiders-four {level=2}
1. 列出$[4]$的14个排列的清单，这些排列都避免$132$。
2. 在@thm:pst-avoid-132所描述的双射下，求$3412$对应的Dyck路径。
:::

::: exercise exr:pst-last-letter {level=3}
对每个$k \in [n]$，证明$\operatorname{inv}$与$\operatorname{maj}$在满足$w_n = k$的$w \in S_n$集合上是等分布的。求$k = n$时的公共多项式。
:::

::: exercise exr:pst-foata-inverse {level=3}
1. 按@thm:pst-foata的证明步骤计算$F^{-1}(2143)$和$F^{-1}(534126)$，并验证$\operatorname{maj}(F^{-1}(u)) = \operatorname{inv}(u)$。
2. 证明一个后退步能撤销@alg:pst-foata的一个前进步，只需验证两者找到的块相同。
:::

::: exercise exr:pst-worpitzky-induction {level=3}
由$n$对@eq:pst-eulerian-rec作归纳，不借助计数词，证明@thm:pst-worpitzky。使用恒等式
$$ x \binom{x + k - 1}{n - 1} = k \binom{x + k - 1}{n} + (n - k) \binom{x + k}{n} . $$
:::

::: exercise exr:pst-k-excedances {level=3}
设$E(n, k)$为满足$\operatorname{exc}(w) = k - 1$的$w \in S_n$的个数。仿照@thm:stirling-first-recurrence的证明，把$n$插入$[n - 1]$的一个排列的循环中，直接证明$E(n, k)$满足@eq:pst-eulerian-rec。这就给出了$E(n, k) = A(n, k)$的另一种证明。
:::

::: exercise exr:pst-maj-q-binomial {level=4 source=macmahon1917}
设$W(n, k)$是由$k$个1和$n - k$个0组成的词集。词$u$的逆序是满足$i < j$且$u_i > u_j$的一对位置；下降点和主指数的定义与排列相同。写出$[m]_q! = \prod_{j=1}^{m} (1 + q + \dots + q^{j-1})$。

1. 证明 $\sum_{u \in W(n, k)} q^{\operatorname{inv}(u)} = [n]_q! / ([k]_q! \, [n - k]_q!)$。
2. 证明$\operatorname{maj}$在$W(n, k)$上具有相同的多项式。

第四章研究这些多项式，即高斯二项系数。
:::

::: exercise exr:pst-foata-words {level=4 source=foata1968}
将@alg:pst-foata推广到含重复字母的词：在第5步和第6步中，等于$x$的字母视为小于$x$。证明该映射是任意满足$\operatorname{inv}(F(u)) = \operatorname{maj}(u)$的词的全体重排之间的双射。手工验证$\operatorname{inv}$和$\operatorname{maj}$在$1122$的六个重排上都服从分布$1, 1, 2, 1, 1$。
:::

::: exercise exr:pst-avoid-1342 {level=4 compute=true source=bona1997}
1. 用`Contains`计算$S_n$中避免$1342$的排列数，其中$n \le 8$。
2. 证明每一个避开$132$的人也避开$1342$，因此得到$|\operatorname{Av}_n(1342)| \ge C_n$。
3. 博纳证明了$|\operatorname{Av}_n(1342)|^{1/n} \to 8$。计算第1部分中相邻计数的比值。它们接近8吗？
:::

::: exercise exr:pst-simion-schmidt {level=4 source=simion1985}
$w$的一个从左到右极小项，是比它前面所有项都小的项。证明$\operatorname{Av}_n(123)$中的排列和$\operatorname{Av}_n(132)$中的排列，都由其从左到右极小项的位置和数值唯一确定。由此推出从$\operatorname{Av}_n(123)$到$\operatorname{Av}_n(132)$的双射，以及$|\operatorname{Av}_n(123)| = C_n$。
:::
