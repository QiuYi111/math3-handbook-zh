---
title: 练习
---

::: exercise exr:ptid-partitions-of-seven {level=1}
1. 列出7分成互不相同的部分的划分，以及7分成奇数部分的划分。
2. 对每个由奇数部分组成的划分，分别应用 Glaisher 映射$G_2$和 Sylvester 映射。这两个映射在哪些划分上一致？
3. 对 Sylvester 映射的每个像，数一数连续段，并与不同部分的个数作比较。
:::

::: exercise exr:ptid-small-numbers {level=1 compute=true}
1. 从$p(0) = 1$开始，按@eq:ptid-euler-recurrence计算$n \le 15$时的$p(n)$。
2. 运行`examples/D2/partitions`中的`Numbers`，取$n = 15$，然后进行比较。
3. 第1部分用了多少次加法和减法？与@alg:partition-numbers所得的数字比较一下。
:::

::: exercise exr:ptid-durfee-small {level=1}
1. 求$5 + 5 + 2$、$4 + 4 + 4 + 4$、$7 + 1 + 1 + 1$和$3 + 3 + 2 + 1$的杜费方块。
2. 利用@thm:ptid-durfee的证明，数出 9 的 Durfee 正方形边长为2的分拆数。
:::

::: exercise exr:ptid-at-most-k {level=2 lean=true}
设$p_{\le k}(n)$为$n$的至多$k$部分划分的个数。

1. 证明 $p_{\le 2}(n) = \lfloor n/2 \rfloor + 1$。
2. 由@eq:ptid-at-most-k-parts计算$n \le 12$时的$p_{\le 3}(n)$。
3. 验证对每个$n \le 12$，$p_{\le 3}(n)$都是最接近$(n + 3)^2/12$的整数。
:::

::: lean exr:ptid-at-most-k
:::

::: exercise exr:ptid-twice {level=2}
1. 证明：$n$的每个部分出现不超过两次的分拆数，等于$n$中没有任何部分能被3整除的分拆数。
2. 列出$n = 6$的这两类分拆，并对每个没有部分能被3整除的分拆应用@thm:ptid-glaisher中的$G_3$。
3. 求每个部分出现不超过两次的分拆的生成函数：写成因子$1 + q^j + q^{2j}$的乘积，以及$q$-Pochhammer 符号的商。
:::

::: exercise exr:ptid-franklin-twelve {level=2 compute=true}
1. 列出12分成互不相同的部分的全部15种划分。
2. 对每个分拆应用 Franklin 对合（对合变换）$\varphi$，并把它们配对。哪个分拆被固定？
3. 用`examples/D2/partitions`中的`Franklin`核对结果，并用@eq:ptid-pentagonal中$q^{12}$的系数核对结果。
:::

::: exercise exr:ptid-sigma-small {level=2 compute=true}
1. 按@eq:ptid-sigma-recurrence计算$n \le 10$时的$\sigma(n)$。
2. 逐一列出因数来检验每个值。
3. 编写一个程序，用递推式对$n \le 1000$计算$\sigma(n)$，并把结果与约数之和比较。
:::

::: exercise exr:ptid-pentagonal-dots {level=2}
1. 证明：$n$是广义五边形数，当且仅当$24n + 1$是与6互素的某个整数的平方。
2. 利用第1部分判断 70、80 和 100 是否为广义五边形数。
3. 逐层数@fig:ptid-pentagonal-numbers中的点，并证明：编号为$k$的五边形比前一个多$3k - 2$个点。
:::

::: exercise exr:ptid-franklin-full {level=3 lean=true}
完成@prop:ptid-franklin-involution的证明。设$\lambda$有互不相同的部分，且满足$s > t$，但既不满足$t = r$，也不满足$s = t + 1$。设$\mu$是执行操作 B 后的结果。

1. 证明$\mu$有互异的部分，其底为$t$，斜率至少为$t$。
2. 证明动作 A 作用于 $\mu$，得到 $\lambda$。
3. 由此得出$\varphi$是对合（自反变换），并由此证明@thm:ptid-pentagonal。
:::

::: exercise exr:ptid-gauss {level=3 lean=true}
1. 由@thm:ptid-triple-product推导出@cor:ptid-gauss-identities中的两个恒等式，检查证明过程中的每一步。
2. 把第一个恒等式看成一个关于分拆的命题：$(q; q)_\infty / (-q; q)_\infty$中$q^n$的系数，是各对分拆的带符号计数。请说明这些分拆对以及它们的符号。
3. 把$x = q$代入@eq:ptid-triple-product，证明所得结果就是@eq:ptid-gauss中的第二个恒等式，只是其中的$q$换成了$q^2$。
:::

::: exercise exr:ptid-sylvester-bijection {level=3}
设$d_1 > d_2 > \dots > d_r \ge 1$是由互不相同的部分组成的划分。

1. 通过关于$r$的归纳法，根据$S(\lambda) = d$构造一个各部分为奇数的分拆$\lambda$，不要用@thm:odd-equals-distinct来计数。使用@thm:ptid-sylvester的证明中的公式，并验证这些公式给出的奇数部分按由大到小的顺序排列。
2. 由此得出@thm:odd-equals-distinct的第二种证明。
3. 找出所有在$S$作用下图像中仅有一个段的奇数部分划分。
:::

::: exercise exr:ptid-self-conjugate {level=3}
一个划分是自共轭的当且仅当 $\lambda' = \lambda$（@ex:ptn-self-conjugate）。

1. 将一个自共轭分割在其Durfee方块边长为$d$处截断，并证明自共轭分割具有级数$\sum_{d \ge 0} q^{d^2} / (q^2; q^2)_d$。
2. 利用@exr:ptn-self-conjugate的双射关系证明该级数等于$(-q; q^2)_\infty$。
3. 计算 $n$ 的自共轭分割，共有 $n \le 12$ 种。
:::

::: exercise exr:ptid-durfee-rectangle {level=3}
设$k \ge 0$。划分$\lambda$的 Durfee 矩形是其图形左上角中最大的、由$b$行和$b + k$列组成的矩形。

1. 像@thm:ptid-durfee的证明中那样，在每个划分的 Durfee 矩形处切开，证明@eq:ptid-durfee-rectangle。
2. 把这种切法对同一个$k$的 Wright 映射作比较，并证明二者给出相同的$b$。
3. 对$k = 1$，验证@eq:ptid-durfee-rectangle在$q^{10}$以内成立。
:::

::: exercise exr:ptid-no-part-one {level=4 source=franklin1881}
Franklin 的短文用@sec:ptid-pentagonal中的操作证明了@thm:ptid-pentagonal[@franklin1881]。

1. 设$c_n$为$n$中部分互不相同且每个部分至少为2的分拆：偶数个部分的分拆数减去奇数个部分的分拆数。证明$\sum_n c_n q^n = (q; q)_\infty / (1 - q)$。
2. 由此推出：当对某个$k \ge 0$有$k(3k + 1)/2 \le n < (k + 1)(3k + 2)/2$时，$c_n = (-1)^k$；对其余的$n$，$c_n = 0$。
3. Franklin 的对合并不把这些分拆映到自身。找出部分互不相同、每个部分至少为2，且被$\varphi$映成含有部分1的分拆的那些分拆。
:::

::: exercise exr:ptid-wright-proof {level=4 source=wright1965}
Wright 的论文用一页篇幅给出了@lem:ptid-wright的双射[@wright1965]。

1. 证明在@lem:ptid-wright的证明中，逆映射给出的集合$A$和$B$具有正确的大小，并且这两个映射互为逆映射。
2. 对于$k = 0$，证明数对$(A, B)$是Frobenius记法中的行对。设$d$为Durfee方块的边长，且$i \le d$。证明$B_i$是单元格$(i, i)$在其行中的右侧单元格数目，$A_i - 1$是其列中的下方单元格数目。
3. 在$x = -1$处检验@eq:ptid-triple-wright的两边。
:::

::: exercise exr:ptid-sudler {level=4 source=sudler1966}
Sudler 用计数分拆的方法给出了三重积的另外两个证明[@sudler1966]。

1. 将乘积 $\prod_{n \ge 1} (1 + x q^{2n-1})(1 + x^{-1} q^{2n-1})$ 展开为奇数集合对 $(A, B)$ 的和，并求出每一对的权重。
2. 直接证明@eq:ptid-triple-product。找出满足$|A| - |B| = k$的数对，与将$\mu$分拆成偶数部分的划分之间的双射，使得$\Sigma A + \Sigma B = |\mu| + k^2$。
3. 把你的映射与苏德勒的一个映射作比较。
:::

::: exercise exr:ptid-rogers {level=4 compute=true source=rogers1893}
罗杰斯于1893年证明了@thm:ptid-rogers-ramanujan[@rogers1893]。设$F(x) = \sum_{k \ge 0} x^k q^{k^2} / (q)_k$，则左边分别为$F(1)$和$F(q)$。

1. 证明 $F(x) - F(xq) = x q F(x q^2)$。
2. 推出$F(1) - F(q) = q F(q^2)$，并把它表述为关于各部分至少相差2的划分的命题。
3. 用$N = 200$运行`examples/D2/partitions`中的`RogersRamanujan`，并把检验扩展到$N = 500$的64位整数范围。它们够用吗？
:::

::: exercise exr:ptid-macmahon-mod-six {level=4 compute=true source=pak2006}
1. 证明：在$n$的分拆中，没有任何部分恰好出现一次的分拆个数，等于将$n$分拆成模6不同余于$\pm 1$的部分的分拆个数。
2. 用机器检验第1问，其中$n \le 30$。
3. 找出这两类之间的双射。[@pak2006]这份综述介绍了许多这类双射，以及它们背后的方法。
:::
