---
title: 阿廷环就是维数为 0 的诺特环
---

主定理的两个方向都基于一个引理：关于一个商因子为向量空间的理想链。域上的向量空间$V$具有上升和下降的子空间链，当$\dim V = \infty$时链永不终止。选取线性无关的向量$v_1, v_2, \dots$，使用$v_1, \dots, v_n$的张成空间和$v_{n + 1}, v_{n + 2}, \dots$的张成空间。当$\dim V = n$有限时，$V$的长度为$n$（A6，@prop:flen-vector-space）。所以，向量空间满足链条件，当且仅当其维数有限。

::: lemma lem:nart-chain-length (乘积为零的极大理想)
设$A$是一个环，有极大理想$\mathfrak{m}_1, \dots, \mathfrak{m}_n$（不一定互异），满足$\mathfrak{m}_1 \mathfrak{m}_2 \cdots \mathfrak{m}_n = 0$。则$A$是诺特环，当且仅当$A$是阿廷环；此时$A$的长度有限。
:::

::: proof
令$I_0 = A$和$I_j = \mathfrak{m}_1 \cdots \mathfrak{m}_j$，使得
$$ A = I_0 \supseteq I_1 \supseteq \dots \supseteq I_n = 0 . $$ {#eq:nart-chain}
商因子$V_j = I_{j - 1}/I_j$是$A$-模，被$\mathfrak{m}_j$零化，所以是域$A/\mathfrak{m}_j$上的向量空间。它的$A$-子模就是它的子空间。因此，$V_j$是诺特$A$-模，当且仅当它是阿廷模，也当且仅当它的维数有限。把 A6，@prop:flen-extension，用于$I_j \subseteq I_{j - 1}$（其中$j = n, n - 1, \dots, 1$），便得：环$A$是诺特环，当且仅当每个$V_j$都是诺特环。同理，$A$是阿廷环，当且仅当每个$V_j$都是阿廷环。所以这两个条件一致。既是诺特模又是阿廷模的模，长度有限（A6，@thm:flen-finite-length）。
:::

::: lean lem:nart-chain-length
:::

对于$\mathbb{Z}/12$，链@eq:nart-chain（其中$\mathfrak{m}_1 = \mathfrak{m}_2 = (2)$、$\mathfrak{m}_3 = (3)$）从上往下读就是@eq:nart-chain-z12。它的商因子是$\mathbb{Z}/2$、$\mathbb{Z}/2$、$\mathbb{Z}/3$，每个因子在其域上的维数都是$1$。对于$k[x]/(x^3)$，该链是$A \supseteq (x) \supseteq (x^2) \supseteq 0$，是一个复合列，有三个商因子都等于$k$（@fig:nart-length）。

::: figure fig:nart-length {fig=a7-nart-length width=0.65}
$A = k[x]/(x^3)$的一个复合列。每个方框是一个理想，以单项式为基；每条箭头去掉一个单项式。所以每个商因子都是$k$的一个副本，且$\ell(A) = 3$。
:::

::: theorem thm:nart-akizuki (秋月定理)
一个环$A$是阿廷环当且仅当它是诺特环，且$A$中的每一个素理想都是极大理想。对于$A \neq 0$，第二个条件意味着$\dim A = 0$。
:::

::: proof
设$A$是阿廷环。由@prop:nart-primes-maximal，每个素理想都是极大理想。由@cor:nart-artinian-radical，存在有限个极大理想，满足$(\mathfrak{m}_1 \cdots \mathfrak{m}_r)^N = 0$。这是$rN$个极大理想的乘积，等于$0$，所以由@lem:nart-chain-length，$A$是诺特环。

反过来，设$A \neq 0$是诺特环，且每个素理想都是极大理想。由@sec:prsp-noetherian，$A$只有有限个极小素理想$\mathfrak{m}_1, \dots, \mathfrak{m}_r$，且它们都是极大理想。由@prop:prsp-minimal-exist，每个极大理想都包含一个极小素理想，所以它就是$\mathfrak{m}_i$之一。令$I = 0$，由@eq:prsp-radical-minimal得$\operatorname{nil}(A) = \mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_r$。由@prop:nart-radical-power，它幂零，设为$\operatorname{nil}(A)^N = 0$。于是$(\mathfrak{m}_1 \cdots \mathfrak{m}_r)^N = 0$，再由@lem:nart-chain-length，$A$是阿廷环。
:::

::: lean thm:nart-akizuki
:::

这就兑现了 A4，@sec:noeth-artinian中的承诺：阿廷环是诺特环。证明的前一半也可以引用 A6 中的 Hopkins–Levitzki 定理；该定理对非交换环也成立（A6，@thm:jrad-hopkins-levitzki）。它给出的结论更多：阿廷环作为自身的模有有限长度，从而其上的每个有限生成模也有有限长度。

后半部分对非交换环不成立。第一个 Weyl 代数（域为$\mathbb{Q}$）是诺特环且是单环，所以$(0)$是它唯一的素理想，也是极大理想，但它不是阿廷环。没有诺特条件时也不成立。环$k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$的维数为$0$，且不是阿廷环。

::: example ex:nart-akizuki-tests (用定理进行检验)
1. $k[x, y]/(x^2, xy)$是诺特环。它的素理想都包含$x$，所以与$k[y]$的素理想一一对应，且$(x) \subsetneq (x, y)$是长度为$1$的链。所以它不是阿廷环。这就是三次数直线带有嵌入点的情况（@ex:prsp-embedded，@exr:nart-embedded）。
2. $\mathbb{Z}[x]/(4, x^2)$是诺特环，其素理想包含$2$和$x$，所以$(2, x)$是它的唯一素理想。因此它是阿廷环，共有$16$个元素。
3. $(\mathbb{Z}/12)[x]$是诺特环，$(2) \subsetneq (2, x)$是一列素理想。所以它的维数至少为$1$，因此它不是阿廷环。
:::

::: check chk:nart-akizuki
1. 写出$\mathbb{Z}/360$的链@eq:nart-chain及其商因子。
2. $\mathbb{Z}_{(p)}/(p^n)$是阿廷环吗？它的长度是多少？
3. 证明@thm:nart-akizuki中的哪一步对$k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$不成立？
:::
