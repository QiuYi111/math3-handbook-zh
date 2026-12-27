---
title: 循环码的零点
---

本节中$\gcd(n, q) = 1$，且$\alpha$是扩张$\mathbb{F}_{q^m}$中的一个阶为$n$的元素，其中$m$是$q$模$n$的阶。则$x^n - 1$是互异因子$x - \alpha^i$（@eq:ffc-xn-linear）的乘积。

::: definition def:cycc-defining-set (定义集合)
设$C$为长度为$n$、在$\mathbb{F}_q$上的循环码，其生成多项式为$g$。循环码$C$关于$\alpha$的**定义集**为$T = \{ i \in \mathbb{Z}/n\mathbb{Z} : g(\alpha^i) = 0 \}$。
:::

::: lean def:cycc-defining-set
:::

具有$\alpha^i$的$i \in T$称为$C$的零点。

::: theorem thm:cycc-zeros (由零点构造码字) {lean="none: rests on prop:ffc-coset-degree"}
设 $\gcd(n, q) = 1$，设 $C$ 是长度为 $n$、在域 $\mathbb{F}_q$ 上的循环码，其定义集为 $T$。

1. 集合 $T$ 是 $q$ 模 $n$、$g = \prod_{i \in T} (x - \alpha^i)$ 和 $\dim C = n - \lvert T \rvert$ 的 cyclotomic cosets 的并集。
2. 一个词$v \in \mathbb{F}_q^n$出现在$C$中，当且仅当$V_j = v(\alpha^j) = 0$对所有$j \in T$成立。
3. 每一个循环共轭类的并集都是恰好一个循环码的定义集。
:::

::: proof
1. 由@thm:ffc-xn-factor可知，$g$是互异多项式$M_s$的乘积。$M_s$的根是$\alpha^i$中满足$i \in K_s$的元素，每个出现一次（@prop:ffc-coset-degree）。因此，$T$是这些$K_s$的并集，而$g$是$x - \alpha^i$的乘积，其中包含$i \in T$。维数为$n - \deg g$。
2. 如果$g$整除$v(x)$，则$g$的每一个根都是$v(x)$的根。反之，设$V_j = 0$对所有$j \in T$成立。由@thm:pring-roots可知，乘积$g$在$\mathbb{F}_{q^m}[x]$中整除$v(x)$。用$\mathbb{F}_q[x]$中的首一多项式$g$去除，所得余式也是$\mathbb{F}_{q^m}[x]$中的余式，因为余式是唯一的。所以余式为0，且$v \in C$被@thm:cycc-generator整除。
3. $K_s$ 与 $s \in S'$ 的并集是码的定义集，且由 $g = \prod_{s \in S'} M_s$ 给出。根据第1部分，$T$ 决定 $g$ 以及 $C$。
:::

对于一个在 $\mathbb{F}_q$ 上的词，值 $V_s = 0$ 在整个陪集 $K_s$ (@prop:ffc-conjugate-spectrum) 上给出 $V_j = 0$。因此，对于 $T$ 中的每个陪集，只需一个在 $\mathbb{F}_{q^m}$ 上的方程 $v(\alpha^s) = 0$。在 @ex:cycc-seven、$T = \{1, 2, 4\}$ 中，唯一的方程是 $v(\alpha) = 0$。

定义集取决于$\alpha$。若$\alpha' = \alpha^u$与$\gcd(u, n) = 1$，则$g(\alpha'^i) = 0$当且仅当$ui \in T$。因此，关于$\alpha'$的定义集是$u^{-1} T$。对于@ex:cycc-seven和$\alpha' = \alpha^3$的码，其是$5 \cdot \{1, 2, 4\} = \{3, 5, 6\}$。

## 汉明码

::: proposition prop:cycc-hamming-cyclic (二进制汉明码是循环码。) {lean="none: rests on thm:cycc-zeros"}
设$m \ge 2$，$n = 2^m - 1$，且设$\alpha$为$\mathbb{F}_{2^m}^\times$的一个生成元。长度为$n$、定义集为$K_1 = \{1, 2, 4, \dots, 2^{m-1}\}$的二进制循环码等价于$\operatorname{Ham}(m, 2)$。
:::

::: proof
由@thm:cycc-zeros可知，码字$c$在码中当且仅当$c(\alpha) = \sum_i c_i \alpha^i = 0$成立。取$\mathbb{F}_{2^m}$在$\mathbb{F}_2$上的一组基，将$\alpha^i$写成一个包含$m$个比特的列向量。则方程为$H c^{\mathsf T} = 0$，其中$H$的各列是$\alpha^0, \dots, \alpha^{n-1}$。由于$\alpha$是生成元，这些向量正是$\mathbb{F}_2^m$中的所有非零向量，且每个出现一次。因此$H$是一个如@def:hgol-hamming所示的矩阵，其列的另一种排列可得等价码。
:::

生成多项式是$M_1$，是一个本原多项式。对于$m = 4$，我们可以取$1 + x + x^4$。对于$q > 2$，同样的论证需要对$m$（@exr:cycc-hamming-q）施加条件。

## 二元戈利码

模 23 下，2 的陪集为 $\{0\}$、$K_1$ 和 $K_5$，分别包含 1、11 和 11 个元素。因此存在两个二进制循环$[23, 12]$码。其中一个码的生成多项式为
$$ g = 1 + x^2 + x^4 + x^5 + x^6 + x^{10} + x^{11} . $$ {#eq:cycc-golay-g}
设$\alpha$是这个$g$的根。则其定义集为$K_1 = \{1, 2, 3, 4, 6, 8, 9, 12, 13, 16, 18\}$（@fig:cycc-zeros）。

::: figure fig:cycc-zeros {fig=d5-cycc-zeros width=1}
$x^{15} - 1$（左）和$x^{23} - 1$（右）的根$\alpha^i$的指数$i$。实心点构成长度为 15 的汉明码和循环 Golay 码的定义集。闭合路径表示乘以 2。
:::

::: proposition prop:cycc-golay-cyclic (二进制戈利码是循环码。) {lean="none: needs an explicit permutation of the 23 positions that maps one code onto the other; it is not in the module"}
长度为23的二进制循环码，其生成多项式为@eq:cycc-golay-g，等价于长度为@def:hgol-golay的戈利码$\mathcal{G}_{23}$。
:::

::: proof
给$\mathcal{G}_{23}$的位置从1编号到23。对于$i = 0, 1, \dots, 22$，将$x^i$的字母移动到列表的第$i + 1$项位置。
$$ \begin{gathered} 1, 2, 3, 4, 5, 12, 17, 21, 19, 18, 14, 10, \\ 16, 22, 20, 9, 7, 15, 8, 6, 13, 11, 23 . \end{gathered} $$
$g, xg, \dots, x^{11} g$构成循环码的一个基。测试`TestGolay`在`examples/D5/cyclic`中验证了该置换将十二个元素全部映射到$\mathcal{G}_{23}$。因此，它将循环码映射到$\mathcal{G}_{23}$。两个码的维数均为12，所以它们是等价的。
:::

循环码是一个完美的$[23, 12, 7]$码（@thm:hgol-golay23-perfect）。一个具有11个单元的寄存器对其进行编码。

定义集包含四个连续的指数 1、2、3、4。第七章证明了则$d \ge 5$，第六章第6.6节证明奇数权重至少为7。

::: check chk:cycc-zeros
1. 设 $\alpha \in \mathbb{F}_{16}$与$\alpha^4 = \alpha + 1$。给出长度为15的二元循环码的定义集及其维数，其中包含$g = (1 + x)(1 + x + x^4)$。该码包含哪些汉明码的码字？
2. 设 $\gcd(n, q) = 1$。$0 \in T$对码字说了什么？
3. 长度为 23 的二进制循环码共有多少个？它们的维数是多少？
:::
