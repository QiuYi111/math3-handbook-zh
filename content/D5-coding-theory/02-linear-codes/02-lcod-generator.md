---
title: 生成矩阵
---

一个子空间在我们知道一组基时就确定了。我们将基向量作为矩阵的行来书写。

::: definition def:lcod-generator (生成矩阵)
设$[n, k]_q$码$C$满足$k \ge 1$。它的**生成矩阵**是$\mathbb{F}_q$上的一个$k \times n$矩阵$G$，其各行构成$C$的一组基。
:::

::: lean def:lcod-generator
:::

所以$C$是$G$（@def:row-space）的行空间，$G$的秩为$k$。消息是一行$m \in \mathbb{F}_q^k$，编码器计算$mG$，即用系数$m_1, \dots, m_k$组合各行。该映射是从$\mathbb{F}_q^k$到$C$的线性双射，因为各行构成一组基。

一个二进制$[400, 200]$码有$2^{200}$个码字，但其生成矩阵有$200 \cdot 400 = 80\,000$位，共10千字节。编码消息时最多添加200行。

::: example ex:lcod-hamming-generator (汉明码的生成矩阵)
@alg:hamming将数据位放在第3、5、6和7个位置。它将消息1000、0100、0010和0001编码为矩阵$G$的第$1110000$、$1001100$、$0101010$和$1101001$行。第3、5、6和7列构成单位矩阵，因此各行相互独立，并张成一个维度为4的码。消息$1011$产生$1110000 + 0101010 + 1101001 = 0110011$，如@fig:lcod-opening和@ex:hamming-run所示。
:::

## 系统形式

一个码有多个生成矩阵，对应每一个有序基。行变换会改变基，但不会改变码。

::: theorem thm:lcod-systematic (系统形式) {lean="none: needs a permutation of the positions that brings an information set to the front; the proof with block matrices is long"}
设$C$是一个$[n, k]_q$码，且$k \ge 1$。适当调换$n$个位置的顺序后，$C$有生成矩阵$[\, I_k \mid A \,]$，其中$k \times (n - k)$矩阵为$A$。
:::

::: proof
设$G_0$为$C$的生成矩阵。对它进行行变换可得简化阶梯形（@thm:rref-exists），其行仍构成$C$的一个基。秩为$k$，因此有$k$个主元，主元列是$I_k$中的列，按顺序排列。将主元列移到最前面，其余列保持原有顺序。此时矩阵变为$[\, I_k \mid A \,]$，它生成了重新排列的码。
:::

生成矩阵$[\, I_k \mid A \,]$是系统形式。码字是$mG = (m, mA)$。消息在前$k$个位置，其余$n - k$个位置存放校验位。

::: algorithm alg:lcod-systematic (系统形式为 $\mathbb{F}_q$)
一个$k \times n$矩阵$G$在$\mathbb{F}_q$上的秩为$k$。输出：$[\, I_k \mid A \,]$以及列的排列$\pi$，其中$\pi(j)$是新列$j$原来的位置。开始时$\pi$是单位矩阵。

1. 对于$i = 1, \dots, k$
2. | 找到第一列 $j \ge i$ 中某行非零项的列 $r \ge i$
3. | 交换第$i$行和第$r$行，交换第$i$列和第$j$列，并在$\pi$中记录这次交换
4. | 将第$i$行乘以第$i$列对应元素的逆
5. | 每行$t \ne i$，减去行$t$乘以行$i$的倍数，使第$i$列该行的元素变为零
6. 返回矩阵和$\pi$
:::

第2步总是能在秩为$k$时找到一列。函数`Systematic`在`examples/D5/linear`中执行这些步骤，模一个素数$p$。

::: example ex:lcod-systematic (需要交换的代码)
取矩阵@ex:lcod-hamming-generator的列，顺序为 1, 3, 5, 7, 2, 4, 6。新的矩阵是@fig:lcod-systematic中的第一个矩阵。前三次迭代清除列 1、2 和 3。然后第 4 行在第 4 列为零，因此算法交换列 4 和 5。最后一次迭代后，$A$的行变为 101、110、111 和 011。
:::

::: figure fig:lcod-systematic {fig=d5-lcod-systematic width=1}
对$4 \times 7$二元矩阵运行@alg:lcod-systematic。着色的列已完成。三次之后，第4列和第5列（粗框）交换了位置。
:::

## 信息集

对于一个位置集合$I$，设$G_I$为$G$矩阵中索引属于$I$的列所组成的矩阵。

::: definition def:lcod-information-set (信息集)
设$C$为一个$[n, k]_q$码，其生成矩阵为$G$。位置集合$I$中的$k$个位置是$C$的**信息集**，当且仅当$G_I$可逆。
:::

::: lean def:lcod-information-set
:::

$G$的选择无关紧要，因为另一个生成矩阵是$BG$与$B$可逆的，且$(BG)_I = B G_I$。当$I$是信息集时，码字中位于$I$位置的字母决定了它：由$c_I = m G_I$可得$m = c_I G_I^{-1}$和$c = mG$。因此，每选择一组$k$个位于$I$的位置的字母，都恰好属于一个码字。当$G_I$是奇异的，某些$m \ne 0$满足$m G_I = 0$，非零码字$mG$在所有$I$上为零。

::: example ex:lcod-information-sets (汉明码的信息集)
数据位的第3、5、6、7位构成一个信息组。第1、3、5、7位不属于信息组：码字$0101010$在这些位置上为零。在35组四位置组合中，有28组是信息组。其余7组是码字权为3时为零的位置组合。
:::

由@thm:lcod-systematic可知，每一个具有$k \ge 1$的码都包含一个信息集。

## 等价码

::: definition def:lcod-equivalent (哪些码是等价码？)
两个长度为$n$、定义在$\mathbb{F}_q$上的线性码$C$和$C'$称为**等价码**，当且仅当$C'$是所有满足$c \in C$的码字$(a_1 c_{\pi(1)}, \dots, a_n c_{\pi(n)})$的集合。这里$\pi$是$\{1, \dots, n\}$的一个固定置换，而$a_1, \dots, a_n \in \mathbb{F}_q$是固定的非零元素。
:::

::: lean def:lcod-equivalent
:::

对于$q = 2$，所有标量均为1，因此等价性是位置的排列。等价码具有相同的$n$、$k$和$d$，以及相同数量的每种权重的码字。

::: definition def:lcod-automorphism (自同构群)
**码的自同构群** $C$ 在 $\mathbb{F}_2$ 上，长度为 $n$ 的是群 $\operatorname{Aut}(C)$，它由将 $n$ 个位置重新排列且使 $C$ 映射到自身的置换构成。
:::

::: lean def:lcod-automorphism
:::

检验一个排列，只需考察$G$的行，因为$C$的像由排列后的行张成，其维数为$C$。

::: algorithm alg:lcod-automorphisms (搜寻自同构)
一个二进制码的生成矩阵 $G$ 和校验矩阵 $H$，码长为 $n$。

1. 对$n$个位置的每个排列$\pi$
2. | 每行$g$的$G$，令$g'$为$g$的元素经$\pi$移动后所得
3. | 若所有行满足 $H g'^{\mathsf T} = 0$，输出 $\pi$
:::

::: lean alg:lcod-automorphisms
:::

矩阵$H$用来检验一个向量是否属于$C$，理由见@sec:lcod-parity。

::: example ex:lcod-aut-hamming (汉明码的对称性)
对于 [7,4] 码，程序尝试了 $7! = 5040$ 种排列，并找到了 168 个自同构。该群作用于长度为 7 的码的集合上，与汉明码等价的码构成其轨道。码的稳定子就是它的自同构群。因此，由 @thm:act-orbit-stabilizer 可知，有 $5040/168 = 30$ 个与之等价的不同长度为 7 的码。@ex:lcod-gl3 解释了数字 168 的来源。
:::

::: check chk:lcod-generator
1. 求长度为 4 的偶权码的系统形式生成矩阵。
2. 哪些位置对是码$\{0000, 1100, 0011, 1111\}$的信息集？
3. $\{000, 110\}$和$\{000, 011\}$等价吗？$\{000, 110\}$和$\{000, 111\}$等价吗？
:::
