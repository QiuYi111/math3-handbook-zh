---
title: 戈卢布-赖因施算法
---

经过@alg:svdc-bidiagonalize之后，$A$的奇异值就是双对角矩阵$B$的奇异值。戈卢布和赖因施用移位QR算法在$T = B^{\mathsf T} B$上求出它们，计算过程直接作用于$B$本身[@golub1970]。加上本节的改进，他们的方法就是LAPACK中稠密SVD的QR方法。

## 隐式步

对$T$以位移$\mu$做一次QR步，就是把$T - \mu I = Q R$分解，再把$T$替换为$R Q + \mu I = Q^{\mathsf T} T Q$。戈卢布-赖因施步从不构造$T$。它从两侧对$B$施加旋转，使$B$保持双对角，只多出一个元素，即“凸起”。第一个旋转$G_1$作用于第1列和第2列。它就是$T$的QR步首先会用的旋转，所以由$T - \mu I$的第一列$(d_1^{2} - \mu, \; d_1 f_1, \; 0, \dots, 0)^{\mathsf T}$确定。它产生凸起$b_{21}$。对第1行和第2行做一次旋转消去它，并产生$b_{13}$。再对第2列和第3列做一次旋转消去它，并产生$b_{32}$，依此类推，直到凸起从底部传出（@fig:svdc-bulge）。

::: figure fig:svdc-bulge {fig=c3-svdc-bulge width=0.95}
对$5 \times 5$矩阵做一次隐式步，其中$d = (5, 4, 3, 2, 1)$，且所有$f_i = 1$。每幅图展示一次旋转（两列或两行）之后的矩阵。对角线和上对角线为灰色，凸起是标有$+$的强调色格。经过八次旋转后，$B$又成为双对角矩阵，$f_4$已从1降到0.089。
:::

::: proposition prop:svdc-implicit-shift (隐式步就是QR步)
设$B$是阶数为$n$的上双对角矩阵，所有$d_i$和$f_i$都非零。设$T = B^{\mathsf T} B$，且$\mu$不是$T$的特征值。设$T - \mu I = Q R$是一个QR分解。设$\bar B = \bar U^{\mathsf T} B \bar V$是上双对角矩阵，其中$\bar U$和$\bar V$正交，且$\bar V e_1 = \pm Q e_1$。那么
$$ \bar B^{\mathsf T} \bar B = D Q^{\mathsf T} T Q D $$ {#eq:svdc-implicit}
其中$D$是对角矩阵，元素为$\pm 1$。
:::

证明见@exr:svdc-implicit-shift。两边都是三对角矩阵，都与$T$正交相似，并由同一个第一向量生成，所以由第10章（@eq:arn-lanczos）中的兰佐斯递推可知，二者相等。$G_1$之后的旋转只作用于第$2, \dots, n$列，所以$\bar V e_1 = G_1 e_1$，这是因为按$G_1$的选法有$\pm Q e_1$。

## 移位、降阶与整个算法

移位是$T$的威尔金森移位（@def:evc-wilkinson-shift）：$T$矩阵末尾$2 \times 2$块中距离其最后一个对角元素$t_{nn}$较近的特征值。该块仅涉及$d_{n - 1}$、$d_n$、$f_{n - 2}$和$f_{n - 1}$。如同对称QR算法一样，$f_{n - 1}$随后迅速趋近于0，我们进行收缩。超对角元素
$$ \lvert f_i \rvert \le \varepsilon_{\mathrm{mach}} \bigl( \lvert d_i \rvert + \lvert d_{i + 1} \rvert \bigr) $$ {#eq:svdc-deflate}
设为0，将$B$分为两个块。这里$\varepsilon_{\mathrm{mach}} = 2^{-52} = 2u$是机器精度。该测试是相对于邻近值进行的，而非相对于$\lVert B \rVert_2$。它保持每个奇异值的绝对精度约为$\varepsilon_{\mathrm{mach}} \lVert B \rVert_2$。Demmel和Kahan提出了一种更精确的测试方法，该方法也保证小值具有较高的相对精度[@demmel1990]。每一步都作用于最后一个未约化块。

对角元素为零需要小心处理，因为移位步假设$B$未约简且$T$非奇异。若$d_i = 0$，对$i$和$j$行（$j = i + 1, i + 2, \dots$）进行旋转，可将$f_i$向右移出该块。若$i$是该块的最后一个指标，则改为对列进行旋转，将$f_{i - 1}$向上移出。第$i$行或第$i$列变为零，该块因此分裂，出现一个零奇异值。

::: algorithm alg:svdc-golub-reinsch (戈卢布-赖因施算法)
1. 最多重复$30n$次，然后报错停止：
2. | 对每个满足@eq:svdc-deflate的$i$，设置$f_i \leftarrow 0$
3. | 找到最后一个未约简块 $lo, \dots, hi$；如果不存在，则返回 $\lvert d_i \rvert$
4. | 若块中存在某个$\lvert d_i \rvert \le \varepsilon_{\mathrm{mach}} \lVert B \rVert$：设置$d_i \leftarrow 0$，将$f_i$旋转出去（若$i = hi$则旋转$f_{i - 1}$），然后转至第2行
5. | $\mu \leftarrow$ 该块的威尔金森移位
6. | 若$\mu \le \varepsilon_{\mathrm{mach}} d_{lo}^{2}$：对该块进行一步零移位，然后转至第2行
7. | $(y, z) \leftarrow (d_{lo}^{2} - \mu, \; d_{lo} f_{lo})$
8. | 对于 $k = lo, \dots, hi - 1$:
9. | | 旋转$B$和$V$的第$k$、$k + 1$列，使得$(y, z)$变为$(r, 0)$
10. | | 旋转$B$的第$k$、$k + 1$行，以及$U$的列，使得$b_{k + 1, k}$变为0
11. | | 若 $k < hi - 1$: $(y, z) \leftarrow (b_{k, k + 1}, \; b_{k, k + 2})$
:::

每步在$B$上耗费$O(n)$次浮点运算，对$U$或$V$应用每次旋转需$6m$或$6n$次浮点运算。@fig:svdc-convergence展示了`GolubReinsch`在$10 \times 8$矩阵上的情况：16步求得8个奇异值。在第一个块中，$\lvert f_7 \rvert$从$2 \cdot 10^{-3}$降至$2 \cdot 10^{-8}$，然后低于$10^{-22}$，这是对称矩阵上威尔金森移位的立方收敛速率。奇异值与LAPACK的结果一致至$10^{-14}$，且`TestAgainstJacobi`将其与矩阵A1的单侧雅可比SVD进行了比较。

::: figure fig:svdc-convergence {fig=c3-svdc-convergence width=0.9}
在$10 \times 8$矩阵上应用戈卢布-赖因施算法。每个步骤后，点表示$\lvert f_{\mathrm{last}} \rvert$，即当前活动块的最后一个超对角元素。每条运行曲线以该元素标注，从$f_7$到$f_1$。当该元素通过收缩测试@eq:svdc-deflate时，运行结束。虚线表示$\varepsilon_{\mathrm{mach}}$。
:::

由@thm:svdc-perturbation及旋转的稳定性可知，整个算法计算$A + E$的奇异值，误差$\lVert E \rVert_2$是$u \lVert A \rVert_2$的一个适度倍数。每个$\sigma_i$的绝对误差约为$u \sigma_1$。

## 小奇异值的高相对精度

对双对角矩阵而言，还有更强的结论。其奇异值（包括小的奇异值）可由其元素以高相对精度确定。

::: theorem thm:svdc-demmel-kahan (德梅尔与卡汉)
设$B$为上双对角矩阵，其奇异值为$\sigma_1 \ge \dots \ge \sigma_n$。设$\tilde B$的元素为$\alpha_{ij} b_{ij}$，满足$\alpha_{ij} \ne 0$，且$\alpha = \prod \max(\lvert \alpha_{ij} \rvert, 1/\lvert \alpha_{ij} \rvert)$在$2n - 1$上的元素。则$\tilde B$的奇异值$\tilde \sigma_i$满足$\sigma_i / \alpha \le \tilde \sigma_i \le \alpha \sigma_i$。
:::

若每个元素的相对误差至多为$\eta$，则$\alpha \le (1 - \eta)^{1 - 2n}$，约为$1 + 2 n \eta$。要从中获益，算法必须仅对每个元素做微小的相对调整。移位步会减去$\mu$，可能丢失小值。零移位步采用$\mu = 0$时，可以写成每一步新元素都由乘积、商和平方和的平方根算出，无需相减。Demmel和Kahan证明，该步骤计算所有奇异值时，其相对误差以$n$乘以$u$的一个适度函数为界 [@demmel1990]。`ZeroShiftStep`即为此步骤，且当移位可忽略时，第6行使用它。对于取$d_i = 10^{-2(i - 1)}$和$f_i = 10^{1 - 2i}$、且$n = 8$的分级矩阵，其奇异值从约1降到约$10^{-14}$。测试`TestZeroShift`验证其计算出的乘积在$10^{-13}$的误差内等于$\lvert \det B \rvert = \prod \lvert d_i \rvert$。

A1给出了另一种方法：单侧雅可比SVD（@alg:svd-jacobi）。它旋转$A$的成对列，直到它们正交，此时各列的范数即为奇异值。它比戈卢布-赖因施算法更简单，也更慢，并且对某些病态缩放的矩阵也能在相对意义下保持精确。

::: check chk:svdc-golub-reinsch
1. 一个隐式步的第一次旋转依赖于$B$中的哪些元素？
2. 为什么收缩测试将$f_i$与其邻项$d_i$和$d_{i + 1}$比较，而不是与$\lVert B \rVert$比较？
3. 为何零移位步骤能保持较高的相对精度，而移位步骤可能无法做到？
:::
