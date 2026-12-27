---
title: 弗朗西斯双移位
---

实矩阵可能有复特征值。这时，实$2 \times 2$块的威尔金森移位是复数，做一次带移位的步就需用复数运算。弗朗西斯找到了一种方法，可以在实数运算中一次取两个共轭移位[@francis1962]。

## 一步完成两个移位

设$\sigma_1$和$\sigma_2$为$H$的尾部$2 \times 2$块的特征值，并令
$$ s = \sigma_1 + \sigma_2 = h_{n - 1, n - 1} + h_{nn} , \qquad t = \sigma_1 \sigma_2 = h_{n - 1, n - 1} h_{nn} - h_{n - 1, n} h_{n, n - 1} . $$ {#eq:qra-double-shift}
两者都是实数，无论位移是实数还是共轭复数对。

::: proposition prop:qra-double-shift-real (实数运算中的两次移位)
设$H$为实上 Hessenberg 矩阵，$s$和$t$为实数。矩阵$M = H^{2} - s H + t I = (H - \sigma_1 I)(H - \sigma_2 I)$是实矩阵，它的第一列是
$$ M e_1 = \bigl( h_{11}^{2} + h_{12} h_{21} - s h_{11} + t , \; h_{21} (h_{11} + h_{22} - s) , \; h_{21} h_{32} , \; 0 , \dots , 0 \bigr)^{\mathsf T} . $$ {#eq:qra-first-column}
若 neither 移位是 $H$ 的特征值，则使用移位 $\sigma_1$ 和 $\sigma_2$ 的两个 QR 迭代步骤得到 $Q^{\mathsf T} H Q$，其中 $M = Q R$ 是一个实 QR 分解。
:::

::: proof
$M$是实的，因为$s$和$t$是实数。它的第一列是$H (H e_1) - s H e_1 + t e_1$，其中$H e_1 = (h_{11}, h_{21}, 0, \dots, 0)^{\mathsf T}$。于是$H (H e_1)$的元素为$h_{11}^{2} + h_{12} h_{21}$、$h_{21} h_{11} + h_{22} h_{21}$和$h_{32} h_{21}$，下方全为零。由此得到@eq:qra-first-column。

设 $H - \sigma_1 I = Q_1 R_1$、$H_1 = R_1 Q_1 + \sigma_1 I = Q_1^{*} H Q_1$ 和 $H_1 - \sigma_2 I = Q_2 R_2$。则
$$ Q_1 Q_2 R_2 R_1 = Q_1 (H_1 - \sigma_2 I) R_1 = (H - \sigma_2 I) Q_1 R_1 = (H - \sigma_2 I)(H - \sigma_1 I) = M . $$
所以 $Q_1 Q_2$ 乘以 $R_2 R_1$ 是 $M$ 的一个 QR 分解，而它是可逆的。可逆矩阵的 QR 分解在相差一个酉对角因子的意义下是唯一的。所以 $Q = Q_1 Q_2$ 等于 $M$ 的实 $Q$，最多相差一个酉对角因子，并且当且仅当 $R_1$，$R_2$ 与 $R$ 的对角元为正时成立。第二步给出 $Q^{*} H Q$。
:::

计算$M$需要$n^{3}$次浮点运算。隐式Q定理避免了这一开销：只需$Q e_1$，它是$M e_1$的倍数。

::: definition def:qra-francis-step (弗朗西斯双移位步)
设$H$为实的、非约化的上 Hessenberg 矩阵，$s$和$t$为实数。**弗朗西斯双移位步**先在坐标$1, 2, 3$中求一个反射$P_1$，把@eq:qra-first-column的$M e_1$映为$e_1$的倍数，并构造$P_1 H P_1$。然后依次在坐标$k, k + 1, k + 2$中施加反射$P_2, \dots, P_{n - 2}$（其中$P_k$），在坐标$n - 1, n$中施加反射$P_{n - 1}$。每个$P_k$把第$k - 1$列次对角线以下的元素变为零。最终得到$H'' = Z^{\mathsf T} H Z$，其中$Z = P_1 \cdots P_{n - 1}$。
:::

弗朗西斯双移位步满足$Z e_1 = P_1 e_1$，它是$M e_1$的倍数，因为$P_2, \dots, P_{n - 1}$不触及第一个坐标。由@thm:qra-implicit-q，只要结果仍是非约化的，这一步在差一个符号的意义下等于@prop:qra-double-shift-real中的两步移位步。

## 凸起

用$P_1$作相似变换，填充了$(3, 1)$、$(4, 1)$和$(4, 2)$这三个元素，即次对角线下方的一个三角形，称为**凸起**。反射$P_2$从左侧把$(3, 1)$和$(4, 1)$变为零。从右侧它又填充了$(5, 2)$和$(5, 3)$，于是凸起向右下方移动了一位。

@fig:qra-bulge展示了追赶过程。整个步骤就是追赶凸起：移位只通过第一列进入。3 阶反射会改变三行和三列，所以该步约需$10 n^{2}$次浮点运算，更新$Z$另需$10 n^{2}$次。

::: figure fig:qra-bulge {fig=c3-qra-bulge width=1.0}
对$6 \times 6$阶 Hessenberg 矩阵做一步弗朗西斯步。每做一次 3 阶反射$P_1, \dots, P_4$，凸起（高亮）就下移一位；做完$P_4$后只剩元素$(6, 4)$，再用 2 阶反射$P_5$把它消去。
:::

## 降阶

迭代进行时，次对角元逐渐小到可忽略，首先出现在底部。我们把它们置零，并把矩阵分裂开。

::: proposition prop:qra-deflation (降阶)
设$H$为上 Hessenberg 矩阵，且
$$ \lvert h_{k + 1, k} \rvert \le u \bigl( \lvert h_{kk} \rvert + \lvert h_{k + 1, k + 1} \rvert \bigr) . $$ {#eq:qra-deflation-test}
设$\hat H$为$H$将$h_{k + 1, k}$替换为零所得。则$\hat H = H + E$，其中$\lVert E \rVert_2 \le 2 u \lVert H \rVert_2$；$\hat H$的特征值就是其$k$阶对角块和$n - k$阶对角块的特征值。
:::

::: proof
$E = -h_{k + 1, k} e_{k + 1} e_k^{\mathsf T}$的范数为$\lvert h_{k + 1, k} \rvert$，且每个对角元素的大小不超过$\lVert H \rVert_2$。矩阵$\hat H$是块上三角矩阵，因此其特征多项式是两个块的特征多项式的乘积。
:::

降阶带来的后向误差约为一个舍入单位的大小。与相邻元素比较而不是与$\lVert H \rVert$比较，能保证分级矩阵的小特征值仍然准确。`examples/C3/hqr/`中的程序在这个检验中用$2^{-52} = 2 u$代替$u$，使$E$的上界加倍。@fig:qra-deflation展示了一次分裂。

::: figure fig:qra-deflation {fig=c3-qra-deflation width=0.8}
一个 8 阶 Hessenberg 矩阵，其元素$h_{54} = 10^{-17}$通过了检验@eq:qra-deflation-test。把它置零后，留下两个 4 阶对角块（浅色高亮）。它们的特征值与$H$的特征值之差在$10^{-15}$以内。
:::

分裂后，算法处理尚未成为三角块的最低块。1 阶块就是一个特征值。2 阶块含一对实特征值或一对复特征值（@sec:qra-schur）。

## 例外移位

移位可能循环。循环移位矩阵在次对角线和角上位置$(1, n)$处为 1，它的尾部块的两行是$(0, 0)$和$(1, 0)$。于是$s = t = 0$，且$M = H^{2}$是正交的。该步返回的仍是$H$本身。

如果当前块上经过 10 步或 20 步仍无元素降阶，就用**例外移位**打破循环。取$w = \lvert h_{m, m - 1} \rvert + \lvert h_{m - 1, m - 2} \rvert$和$h = h_{mm} + 0.75 w$，它取
$$ s = 2 h , \qquad t = h^{2} + 0.4375 \, w^{2} , $$ {#eq:qra-exceptional}
即行分别为$(h, -0.4375 w)$和$(w, h)$的矩阵的迹与行列式。这些常数来自 EISPACK，依据是经验。即便用了它们，也没有已知的收敛性证明，但失败很少见。

## 算法

`examples/C3/hqr/`中的`Francis`在行、列$l, \dots, m$构成的窗口上执行@alg:qra-francis。

::: algorithm alg:qra-francis (弗朗西斯双移位 QR)
1. 用@alg:qra-hessenberg把$A$化为$H = Z^{\mathsf T} A Z$；$m \leftarrow n$
2. 当$m \ge 1$时：
3. $\quad$按@eq:qra-deflation-test找出使$l = 1$或$h_{l, l - 1}$可忽略的最大$l \le m$，并置$h_{l, l - 1} \leftarrow 0$
4. $\quad$若$l = m$：接受$h_{mm}$，$m \leftarrow m - 1$，转到第 2 步
5. $\quad$若$l = m - 1$：接受$2 \times 2$块，$m \leftarrow m - 2$，转到第 2 步
6. $\quad$在该块的第 10 步和第 20 步按@eq:qra-exceptional取$s$和$t$，其他步按@eq:qra-double-shift取
7. $\quad$在行、列$l, \dots, m$上做一步弗朗西斯步，把每个$P_k$作用于整个$H$和$Z$
8. $\quad$经过$30 n$步后失败停止
9. 返回 $T = H$ 和 $Z$
:::

整个算法求特征值约需$10 n^{3}$次浮点运算，求$Z$时约需$25 n^{3}$次[@golubvanloan2013，第 7.5 节]。对 100 阶拉普拉斯矩阵，程序执行 137 步，平均每个特征值不到 1.4 步。

对于大矩阵，LAPACK 一次追赶许多小凸起。它还使用激进早期降阶[@bramanbyersmathias2002]，即计算尾部窗口的 Schur 形，在任何次对角元变小之前就找出可分离的特征值。对大型$n$，这能省去大部分步数。

::: check chk:qra-francis
1. 求矩阵各行分别为$(1, 2, 0)$、$(3, 4, 5)$和$(0, 6, 7)$，且具有$s = t = 0$的$M e_1$。
2. 在$8 \times 8$矩阵的弗朗西斯步之后，$P_3$处的弗朗西斯步凸起位于何处？
3. 为什么@eq:qra-deflation-test会将$h_{k + 1, k}$与其邻项比较，而不是与$\lVert H \rVert$比较？
:::
