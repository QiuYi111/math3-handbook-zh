---
title: 对称三对角问题
---

对称矩阵可在$4 n^{3} / 3$次浮点运算内化为对称三对角矩阵$T$（@thm:qra-hessenberg-reduction）。其特征值为实数，特征向量两两正交。本节给出三种收尾方法：QR 步、二分法和分治法。

## 隐式对称QR步骤

设$T$的对角元素为$a_1, \dots, a_n$，次对角元素为$b_1, \dots, b_{n - 1}$。采用 Wilkinson 位移$\mu$（@eq:evc-wilkinson-shift）的@sec:qra-step步骤仍保持三对角型，代价为$O(n)$次浮点运算（@prop:qra-step-cost）。该步骤隐式进行：第一个旋转来自$(a_1 - \mu, b_1)$，其余旋转用来追赶凸起。

::: algorithm alg:qra-symmetric-qr (带 Wilkinson 位移的对称 QR 算法)
1. $m \leftarrow n$；当$m > 1$时：
2. $\quad$找出满足$l = 1$或$\lvert b_{l - 1} \rvert \le u (\lvert a_{l - 1} \rvert + \lvert a_l \rvert)$的最大$l \le m$，并把该$b_{l - 1} \leftarrow 0$
3. $\quad$若 $l = m$：接受 $a_m$，$m \leftarrow m - 1$，并回到第1步
4. $\quad \mu \leftarrow$由第$(a_{m - 1}, b_{m - 1})$行和第$(b_{m - 1}, a_m)$行组成的块的 Wilkinson 位移
5. $\quad x \leftarrow a_l - \mu$, $z \leftarrow b_l$
6. $\quad$对$k = l, \dots, m - 1$：在坐标$k, k + 1$中求旋转$G_k$，使$z$相对于$x$化为零；$T \leftarrow G_k^{\mathsf T} T G_k$；若$k < m - 1$，则令$x \leftarrow b_k$，$z \leftarrow t_{k + 2, k}$，即凸起
7. 返回 $a_1, \dots, a_n$
:::

`examples/C3/hqr/`中的`SymmetricQR`就是按该算法实现的。在 100 阶拉普拉斯矩阵上，它需要 210 步，平均每个特征值约 2 步，最大误差为$1.0 \cdot 10^{-14}$。在同一矩阵上，Francis 算法得到$2.2 \cdot 10^{-14}$。约化之后，只求特征值、不求特征向量需$O(n^{2})$次浮点运算。累积旋转以求出特征向量后，总运算量增至约$9 n^{3}$[@golubvanloan2013，第8.3节]。

## 二分法

C1 就通过 Sturm 序列的符号数来计算$T$在小$x$处的特征值个数（@thm:evc-sturm-count）。每次计数需$O(n)$次浮点运算。对计数做二分，可以把第$k$个特征值求到任意精度，每次计数约得到一位。若要少数几个特征值，或要某个区间内的特征值，这是首选方法。随后用逆迭代求出对应的特征向量。

## 分而治之

Cuppen 的**分治特征值法**把三对角问题分成两半 [@cuppen1981]。设$m = \lfloor n / 2 \rfloor$，$\beta = b_m$，$v = e_m + e_{m + 1}$。则
$$ T = \begin{pmatrix} T_1' & 0 \\ 0 & T_2' \end{pmatrix} + \beta v v^{\mathsf T} , $$ {#eq:qra-dc-split}
其中$T_1'$是阶数为$m$的主块，$\beta$取自其最后一个对角元素，而$T_2'$是尾块，$\beta$取自其第一个元素。求解两半，$T_i' = Q_i D_i Q_i^{\mathsf T}$。利用$Q = \operatorname{diag}(Q_1, Q_2)$和$D = \operatorname{diag}(D_1, D_2)$，
$$ T = Q (D + \beta z z^{\mathsf T}) Q^{\mathsf T} , \qquad z = Q^{\mathsf T} v . $$ {#eq:qra-dc-merge}
向量$z$包含矩阵$Q_1$的最后一行和矩阵$Q_2$的第一行。剩下的部分是一个对角矩阵加上一个秩为一的矩阵。

::: definition def:qra-secular (长期方程)
设 $D = \operatorname{diag}(d_1, \dots, d_n)$、$z \in \mathbb{R}^n$ 和 $\rho \ne 0$。$D + \rho z z^{\mathsf T}$的**特征函数**为
$$ f(\lambda) = 1 + \rho \sum_{i = 1}^{n} \frac{z_i^{2}}{d_i - \lambda} , $$ {#eq:qra-secular}
且$f(\lambda) = 0$是**特征方程**。
:::

特征方程之名源自天体力学，其中此类方程描述了行星轨道的缓慢（长期）变化。@fig:qra-secular绘制了$n = 4$的特征函数。

::: theorem thm:qra-secular (秩一修改的特征值)
设$n \ge 2$，设$d_1 < d_2 < \dots < d_n$，设每个$z_i \ne 0$都非零，且设$\rho > 0$。$D + \rho z z^{\mathsf T}$的特征值是特征方程的$n$个根$\lambda_1 < \dots < \lambda_n$，并且它们与$d_i$交错：
$$ d_1 < \lambda_1 < d_2 < \lambda_2 < \dots < d_n < \lambda_n < d_n + \rho \lVert z \rVert^{2} . $$ {#eq:qra-interlace}
对应于$\lambda_i$的特征向量是$(D - \lambda_i I)^{-1} z$。
:::

::: proof
$d_j$ 不是特征值。若 $(D + \rho z z^{\mathsf T}) x = d_j x$，第 $j$ 行给出 $\rho z_j (z^{\mathsf T} x) = 0$，于是 $z^{\mathsf T} x = 0$ 且 $D x = d_j x$。这样 $x$ 是 $e_j$ 的倍数，又 $z^{\mathsf T} x = z_j x_j \ne 0$，矛盾。

设$\lambda$为特征值，对应的特征向量为$x$。则$(D - \lambda I) x = -\rho (z^{\mathsf T} x) z$，并且由于$D - \lambda I$可逆，有$z^{\mathsf T} x \ne 0$。因此$x$是$(D - \lambda I)^{-1} z$的倍数。用$z^{\mathsf T}$左乘$x = -\rho (z^{\mathsf T} x) (D - \lambda I)^{-1} z$，再除以$z^{\mathsf T} x$得$f(\lambda) = 0$。反之，若$f(\lambda) = 0$，则
$$ (D + \rho z z^{\mathsf T}) (D - \lambda I)^{-1} z = \lambda (D - \lambda I)^{-1} z + f(\lambda) z = \lambda (D - \lambda I)^{-1} z . $$
现在 $f'(\lambda) = \rho \sum z_i^{2} / (d_i - \lambda)^{2} > 0$，所以 $f$在极值点之间增加。在接近 $d_i$时，它从左侧趋近于 $+\infty$，从右侧趋近于 $-\infty$。因此，$f$在每个区间 $(d_i, d_{i + 1})$内有一个根，在 $d_n$右侧有一个根，且该函数上升趋向于 1。在 $d_1$左侧，它没有根，且始终大于 1。在 $\lambda = d_n + \rho \lVert z \rVert^{2}$处，每一个 $\lvert d_i - \lambda \rvert \ge \rho \lVert z \rVert^{2}$都满足严格不等式 $i < n$，所以 $f(\lambda) > 0$。这些是 $n$根，因此它们都是特征值。
:::

::: figure fig:qra-secular {fig=c3-qra-secular width=0.9}
$d = (1, 2, 3.5, 4.5)$、$z_i = 0.5$和$\rho = 1$的特征函数。极点用虚线表示。每条分支都穿过零点一次（用圆点标出），分别在 1.17、2.23、3.73 和 4.87 处；最后一个根位于$d_4 + \rho \lVert z \rVert^{2} = 5.5$之下。
:::

若$\rho < 0$，把定理用于$-D - \rho z z^{\mathsf T}$。若某个$z_i = 0$，则$d_i$是特征值，对应的特征向量为$e_i$。若$d_i = d_j$，在坐标$i, j$中旋转一次，可使$z_i, z_j$之一为零。这种降阶在实际中很常见，能节省大量工作。

每个根都在其区间内用牛顿法求解@eq:qra-secular得到，并用二分法保护。把原点移到较近的极点，这样$\lambda - d_i$的计算相对误差较小。`examples/C3/hqr/`中的`Secular`就是这样做的。

公式$(D - \lambda_i I)^{-1} z$在根接近极点时会失去正交性。Gu 和 Eisenstat 修正了这个问题[@gu1995]。矩阵$D + \rho z z^{\mathsf T} - \lambda I$的行列式为$\prod_i (d_i - \lambda) f(\lambda) = \prod_i (\lambda_i - \lambda)$，在$\lambda = d_j$处由此得到
$$ z_j^{2} = \frac{\prod_{i} (\lambda_i - d_j)}{\rho \prod_{i \ne j} (d_i - d_j)} . $$ {#eq:qra-gu-eisenstat}
他们把计算出的根代入@eq:qra-gu-eisenstat，得到向量$\hat z$，计算出的根正是它的精确特征值。于是向量$(D - \hat\lambda_i I)^{-1} \hat z$在工作精度下相互正交。

::: proposition prop:qra-cuppen-cost (分治法的计算量)
设 $n = 2^{p}$。若每次合并都用 $O(n^{2})$ 次浮点运算求解其特征方程，并把 $Q$ 与 $D + \rho z z^{\mathsf T}$ 的特征向量矩阵按稠密矩阵相乘，则分治法的计算量为
$$ \sum_{j = 0}^{p - 1} 2^{j} \Bigl( \frac{n}{2^{j}} \Bigr)^{3} + O(n^{2}) = \frac{4}{3} n^{3} \bigl( 1 - 4^{-p} \bigr) + O(n^{2}) \text{ flops.} $$ {#eq:qra-cuppen-cost}
:::

::: proof
阶为 $r$ 的一次合并，是把含两个 $r / 2$ 阶子块的 $Q = \operatorname{diag}(Q_1, Q_2)$ 乘以一个 $r \times r$ 矩阵。这需要 $2 \cdot 2 (r / 2)^{2} r = r^{3}$ 次浮点运算。树的第 $j$ 层有 $2^{j}$ 次阶为 $n / 2^{j}$ 的合并，每次耗费 $n^{3} / 4^{j}$。对这个等比级数求和；@fig:qra-dc-tree给出了 $n = 16$ 时各层的情况。特征方程每次合并增加 $O(r^{2})$，所有层合计 $O(n^{2})$。
:::

::: figure fig:qra-dc-tree {fig=c3-qra-dc-tree width=0.9}
$n = 16$的分裂树，共31个节点。四层上的合并分别耗费$n^{3}$、$n^{3} / 4$、$n^{3} / 16$和$n^{3} / 64$；当$n = 16$时，总计$4096 + 1024 + 256 + 64 = 5440$次浮点运算。
:::

::: algorithm alg:qra-divide-conquer (分治法)
1. 若 $n = 1$，返回 $d_1$ 和 $Q = [1]$
2. 按 @eq:qra-dc-split 将 $T$ 分裂，并用本算法求解 $T_1'$ 和 $T_2'$
3. 按@eq:qra-dc-merge构造$D$、$z$和$\rho = \beta$；若$\rho < 0$，就把$D$和$\rho$取反，最后的特征值也取反
4. 将$u \lVert T \rVert$以下的$z_i$以及相近的成对$d_i, d_j$降阶
5. 对其余每个根，用二分法保护的牛顿法解特征方程
6. 由@eq:qra-gu-eisenstat和单位向量$w_i \parallel (D - \lambda_i I)^{-1} \hat z$构造$\hat z$
7. 返回已排序的$\lambda_i$和$Q [w_1, \dots, w_n]$
:::

`DivideConquer`在`examples/C3/hqr/`中实现了@alg:qra-divide-conquer。对于 100 阶拉普拉斯矩阵，其最大误差为$6.7 \cdot 10^{-16}$，且其特征向量与$10^{-14}$正交。使用降阶后，该方法通常比@eq:qra-cuppen-cost快得多，LAPACK 在求全部特征向量的子程序`dsyevd`中采用它。

Dhillon 和 Parlett 进一步发展了多重相对稳健表示法 [@dhillon2004]。它对$T$的移位副本的因式分解$L D L^{\mathsf T}$进行处理，求每个特征向量需 $O(n)$ 次浮点运算，求全部特征向量共需 $O(n^{2})$。

::: check chk:qra-symmetric
1. 由特征方程求出$\operatorname{diag}(1, 2) + z z^{\mathsf T}$在$z = (1, 1) / \sqrt{2}$下的特征值，并验证@eq:qra-interlace。
2. 写出四阶三对角矩阵的分裂@eq:qra-dc-split。
3. 要用二分法把$[0, 4]$中的特征值精确到$10^{-12}$，需要多少次斯图姆计数？
:::
