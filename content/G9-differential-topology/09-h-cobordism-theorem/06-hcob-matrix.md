---
title: 矩阵
---

第二个消去定理需要矩阵中有一个数$\pm 1$，每行有一个柄，每列有一个柄。一般来说，这些数字会更大。但矩阵依赖于柄，而滑动会改变矩阵。用滑动能进行到什么程度？

## 每一个基都来自柄

设$\lambda$-柄为$h_1, \dots, h_c$。将$h_i$沿$h_j$滑动，符号为$m = \pm 1$，会把$C_\lambda$的基元素$e_i$换成$e_i + m e_j$（@prop:hndl-slide）。@fig:hcob-basis展示了$h_i$的附着球如何越过另一个球。给$h_i$的核心取一个新定向，会把$e_i$换成$-e_i$。用这两种操作，可以达到任意一组基。

::: figure fig:hcob-basis {fig=g9-hcob-basis width=1.0}
一次滑动会改变基。(a) 同一层中两个柄的附着球$S_1$和$S_2$。(b) 第一个球越过第二个柄移动。新球$S_1'$是$S_1$，通过一根细管与$S_2$的一个平行副本相连。在同调中，它的类是$[S_1] + [S_2]$。
:::

::: lemma lem:hcob-elementary (初等矩阵已足够) {lean="none: Mathlib has the reduction to a diagonal matrix by transvections for fields, not for the integers"}
设$P$是一个$c \times c$整数矩阵，其行列式为$\pm 1$。那么$P$是一些矩阵$I \pm E_{ji}$的乘积，其中$i \neq j$；并且，如果$\det P = -1$，还包括一个对角矩阵，它有一个元素为$-1$，其余元素都为$1$。
:::

::: proof
将$P$从右边乘以$I + m E_{ji}$，意味着把第$j$列乘以$m$加到第$i$列上。我们证明这样的步骤能把$P$变成对角矩阵，其对角元为$1, \dots, 1, \det P$。$I + m E_{ji}$的逆是$I - m E_{ji}$，所以这证明了结论。

设$c \geq 2$。看第一行。只要其中两个元素都不为$0$，就把绝对值较大的那一列减去或加上绝对值较小的那一列，使较大的绝对值变小。最后会有一个元素为$g \neq 0$。它整除$\det P$，所以$g = \pm 1$。若$g$在第$j \neq 1$列，就把第$j$列的$g$倍加到第$1$列上。若$g$在第$1$列且$g = -1$，就先用第$2$列减去第$1$列，再把第$2$列加到第$1$列上两次。两种情况下，这一行的第一个元素现在都等于$1$。用第$1$列清除这一行其余的元素。

第一行是$(1, 0, \dots, 0)$。取列$2, \dots, c$，并去掉第一行，得到一个行列式相同的矩阵。由归纳法，用这些列作相应步骤可将它化为对角形式。最后，从第$1$列中减去列$2, \dots, c$的倍数，直到第一行$1$下方的元素都为$0$。
:::

::: theorem thm:hcob-basis (每组基都来自柄) {lean="none: Mathlib has no handle decompositions"}
设$W$是一个紧致的$n$维流形，满足$\partial W = V \sqcup V'$，其中$V$连通且非空。取一个相对于$V$的有序柄分解，其中所有指标都在$2$与$n - 2$之间。设$\lambda$是其中一个指标，$c$是指标为$\lambda$的柄的个数，$P$是一个$c \times c$整数矩阵，满足$\det P = \pm 1$。那么$W$相对于$V$有一个有序分解，柄的个数不变，对应的矩阵为
$$ D_\lambda' = D_\lambda P , \qquad D_{\lambda+1}' = P^{-1} D_{\lambda+1} , $$ {#eq:hcob-basis}
其余所有矩阵都相同。
:::

::: proof
*各层连通。* 假设指标为$\mu$的柄（$2 \leq \mu \leq n - 2$）沿球面$S$附加到连通的一层$N$上。$S$在$N$中的余维数是$n - \mu \geq 2$。所以由@prop:trnv-complement的第1部分，$N \setminus S$连通。由@eq:hcob-complements知，它微分同胚于$N' \setminus B$。腰球$B$的余维数为$\mu \geq 2$，所以$N' \setminus B$在$N'$中稠密，从而$N'$连通。由于$V$连通，所有层都连通。

*这些操作。* 由@prop:hndl-slide的第3部分，对每对$i \neq j$的柄和每个符号$m$，都存在$h_i$沿$h_j$的一次滑动。由第2部分，它按@eq:hcob-basis的方式改变矩阵，只是用$I + mE_{ji}$代替$P$。给$h_i$的核心取一个新定向，会改变$D_\lambda$的第$i$列的符号和$D_{\lambda+1}$的第$i$行的符号。这就是在位置$i$为$-1$的对角矩阵情形下的@eq:hcob-basis。

*积*。将$P = P_1 P_2 \cdots P_m$写成如@lem:hcob-elementary的形式，并按以下顺序进行变换。矩阵$D_\lambda$变为$D_\lambda P_1 P_2 \cdots P_m = D_\lambda P$，而$D_{\lambda+1}$变为$P_m^{-1} \cdots P_1^{-1} D_{\lambda+1} = P^{-1} D_{\lambda+1}$。
:::

::: example ex:hcob-two-slides (两道滑梯)
设两个$\lambda$-柄$g_1$、$g_2$和两个$(\lambda+1)$-柄$h_1$、$h_2$在左侧具有矩阵$D_{\lambda+1}$：
$$ \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} \longrightarrow \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \longrightarrow \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} . $$ {#eq:hcob-two-slides}
第一张$h_1$滑过$h_2$，符号为$-1$：第$1$列变为第$1$列减去第$2$列。然后$h_2$滑过$h_1$，符号为$-1$。现在$h_1$经过$g_1$一次，总共经过$g_2$$0$次，包含符号计算。
:::

::: example ex:hcob-matrix-two (矩阵 (2))
设$W$有一个$\lambda$-柄和一个$(\lambda+1)$-柄带有$D_{\lambda+1} = (2)$。行列式为$\pm 1$的整数$1 \times 1$矩阵是$(1)$和$(-1)$。因此我们只得到$(2)$和$(-2)$。先添加标准对无助于解决问题。因为$D_{\lambda+1}$的上同调群是$H_\lambda(W, V) = \mathbb{Z}/2$，且$W$的任何分解都无法改变它。圆柱的相对同调是$0$，所以$W$不是圆柱。
:::

## 证明的结束

现在所有部分都已准备就绪。定理@thm:hcob-h-cobordism的假设是：$W$、$V$和$V'$都是单连通的，$H_*(W, V) = 0$，以及$n \geq 6$。

::: proof (h-配边定理的证明)
*计划。* 按下标从小到大的顺序添加手柄。最后两个下标$n - 3$和$n - 2$超出了@thm:hcob-second-cancellation的范围。对于这两个下标，我们将$W$翻过来。见@fig:hcob-plan。

*第1步：中间部分。* 根据@prop:hcob-index-0-1，存在一个相对于$V$的有序分解，其所有下标都介于$2$与$n - 2$之间。设$D_\mu$为其矩阵。由@thm:hndl-boundary-operator的第3部分可知，复形$C$是正合的，因为$H_*(W, V) = 0$。

*第2步：从下方考虑。* 设$\lambda$为满足$c_\lambda > 0$的最小下标，且设$\lambda \leq n - 4$。由于$C_{\lambda-1} = 0$和$H_\lambda(C) = 0$，映射$D_{\lambda+1} \colon C_{\lambda+1} \to C_\lambda$是满射。对$C_\lambda$的每个基元素$e_\alpha$，选取一个元素$b_\alpha$，使得$D_{\lambda+1} b_\alpha = e_\alpha$。映射$D_{\lambda+1}$的核是有限秩自由阿贝尔群的子群，因此它有有限基。连同$b_\alpha$一起，它构成$C_{\lambda+1}$的一组基：每个$x$都是$\sum_\alpha x_\alpha b_\alpha$与核中一个元素之和，其中$D_{\lambda+1} x = \sum_\alpha x_\alpha e_\alpha$，并且这种分解是唯一的。设$P$为以这些基元素为列的矩阵。那么
$$ D_{\lambda+1} P = \begin{pmatrix} I & 0 \end{pmatrix} . $$ {#eq:hcob-identity-block}
由关于下标$\lambda + 1 \leq n - 3$的@thm:hcob-basis，可假设$D_{\lambda+1}$具有这种形式。因此，第一个$(\lambda+1)$-柄和第一个$\lambda$-柄的交数是$1$。由于$2 \leq \lambda$和$\lambda + 1 \leq n - 3$，@thm:hcob-second-cancellation把这两个柄都消去。在新分解中，矩阵$D_{\lambda+1}$可能看起来不同，但新复形仍是正合的。因此我们重复这一步，经过$c_\lambda$轮之后，不再有$\lambda$-柄。然后我们继续处理下一个下标。

*第3步：从上方考虑。* 到最后只剩下下标$n - 3$和$n - 2$。复形是正合的，所以$D_{n-2}$是同构。把分解翻转过来。相对于$V'$，它只有下标$2$和$3$的柄。由于$W$是单连通的，它是可定向的（@prop:pdual-orientation-cover，应用于$W$的内部）。由@eq:hndl-dual-matrix，矩阵$D_3^*$在相差一个符号的意义下是$D_{n-2}$的转置，所以它也是同构。现在$V'$是单连通的，且$2 \leq n - 4$。因此第2步适用于用$V$代替$V'$且$\lambda = 2$的情形。它消去所有下标为$2$的柄。于是$D_3^*$是同构到$0$上，并且不再有下标为$3$的柄。

*第4步：圆柱。* 没有手柄的分解给出一个微分同胚$\Psi \colon W \to V' \times [0, 1]$，它在$V'$上满足$\Psi(x) = (x, 0)$。它通过微分同胚$x \mapsto (\psi(x), 1)$把$V$映到$V' \times 1$。因此，$W \to V \times [0, 1]$，$\Psi^{-1}(y, t) \mapsto (\psi^{-1}(y), 1 - t)$，是一个把$x \in V$映到$(x, 0)$的微分同胚。
:::

对于$n = 6$，下标是$2$、$3$和$4$。第2步消去2-柄以及同样多的3-柄。从$V'$看，其余的3-柄和4-柄是下标为$3$和$2$的柄。这里$\lambda + 1 = n - 3$，这是最后一种允许的情形。对于$n = 5$，只有下标$2$和$3$，且$2 + 1 \leq n - 3$不成立。

::: check chk:hcob-matrix
1. 用$P$代替时，$\begin{pmatrix} 1 & 0 \\ -3 & 1 \end{pmatrix}$对应哪一种手柄操作？
2. 为什么证明第2步中的矩阵$P$在$\mathbb{Z}$上可逆？
3. 在第2步中，一次消去后的新矩阵可能有既不是$0$也不是$1$的元素。为什么这不成问题？
4. 证明中哪里用到了$V'$是单连通的？
:::
