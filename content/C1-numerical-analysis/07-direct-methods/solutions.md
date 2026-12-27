---
title: 答案与解法
---

## 自我检测

::: answer chk:dls-lu
1. $y_1 = 3$ 和 $y_2 = 4 - 2 \cdot 3 = -2$。
2. $\frac{2}{3} \cdot 100^{3} \approx 6.7 \cdot 10^{5}$浮点运算次。
3. 分解耗费$\frac{2}{3} \cdot 300^{3} = 1.8 \cdot 10^{7}$次浮点运算，50 次求解耗费$50 \cdot 2 \cdot 300^{2} = 9 \cdot 10^{6}$次浮点运算。分解的运算量是后者的两倍。
:::

::: answer chk:dls-pivoting
1. 交换行：$P = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$、$L = \begin{pmatrix} 1 & 0 \\ \frac{1}{2} & 1 \end{pmatrix}$和$U = \begin{pmatrix} 4 & 1 \\ 0 & \frac{1}{2} \end{pmatrix}$。
2. $U$的最后一列是$(1, 2, 4)^{\mathsf T}$，所以$\rho_3 = 4$。
3. 主元是其所在列中绝对值最大的元素，因此每个乘数的绝对值都小于等于 1。但每一步都把主元行的某个倍数加到其他行上，元素仍可能每步加倍。
:::

::: answer chk:dls-backward
1. 证明用相加各项的大小来界定每个元素的误差，这些项就是乘积$\hat{l}_{ik} \hat{u}_{kj}$。当元素增长时，它们可能远大于$a_{ij}$，因此以$\lvert A \rvert$为界的说法就会不成立。
2. 相对误差约为$\kappa u \approx 10^{6} \cdot 1.1 \cdot 10^{-16} \approx 10^{-10}$，因此有约10位正确数字。增长因子为4时，其影响小于一位数字。
3. 两人都不会有太大改变。对这些矩阵来说，部分选主元下的增长本来就不大，因此向后误差保持在$u$附近，向前误差由$\kappa$决定。
:::

::: answer chk:dls-refinement
1. 它重复使用分解因子：计算残差耗费$2n^{2}$次浮点运算，两次三角求解再耗费$2n^{2}$次。
2. $\varphi/(1 - 2\eta) = 10^{-16}/(1/2) = 2 \cdot 10^{-16}$.
3. 这时$\eta$不再小于$\frac{1}{2}$：算出的修正量可能每一位都错，@thm:dls-refinement的假设也就不成立了。
:::

::: answer chk:dls-band
1. 下带宽为 0，上带宽为 1。
2. $8 \cdot 1{,}000 - 7 = 7{,}993$浮点运算次。
3. 按行来说，是的：每行都有$3 > 2$。按列来说，不是：第一列有$3 = 1 + 2$。
:::

::: answer chk:dls-sparse
1. `Val` $= (1, 1, 1)$，`Col` $= (0, 1, 2)$和`RowPtr` $= (0, 1, 2, 3)$。
2. 顶点 2 的邻居是 1 和 3，因此多出一条填充边$\{1, 3\}$。
3. 叶子的度为 1，这是多于一个顶点的连通树中最小的度，而且每棵树都有叶子。消去叶子时，它唯一的邻居不会与其他顶点相连，剩下的仍是一棵树。因此根本不会产生填充。
:::

::: answer chk:dls-least-squares
1. 正规方程给出的误差约为$\kappa^{2} u \approx 10^{-6}$，即约 6 位正确数字；QR 给出的约为$\kappa u \approx 10^{-11}$，即约 11 位正确数字。
2. 对$b$进行反射可直接得到$Q^{\mathsf T} b$。形成$Q$将耗费更多浮点运算和$m^{2}$或$mn$个存储单元，且并不必要。
3. 当$\operatorname{fl}(1 + \epsilon^{2}) = 1$，即当$\epsilon^{2} \le u$或$\epsilon \lesssim 1.05 \cdot 10^{-8}$。
:::

## 练习题

::: hint exr:dls-lu-3x3
第一个主元是 8，位于第三行。在第二步中，比较第2列的两个元素的大小。
:::

::: solution exr:dls-lu-3x3
1. 第一步将第3行提到最上面，乘数为$\frac{1}{4}$和$\frac{1}{2}$。第二步交换剩余各行，因为$\lvert -\frac{3}{4} \rvert > \lvert -\frac{1}{2} \rvert$。结果是
$$ P = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix} , \quad L = \begin{pmatrix} 1 & 0 & 0 \\ \frac{1}{4} & 1 & 0 \\ \frac{1}{2} & \frac{2}{3} & 1 \end{pmatrix} , \quad U = \begin{pmatrix} 8 & 7 & 9 \\ 0 & -\frac{3}{4} & -\frac{5}{4} \\ 0 & 0 & -\frac{2}{3} \end{pmatrix} . $$
2. 对角线以下的元素是 $\frac{1}{4}$、$\frac{1}{2}$ 和 $\frac{2}{3}$。
3. $Pb = (24, 4, 10)^{\mathsf T}$。前向代入得到$y = (24, -2, -\frac{2}{3})^{\mathsf T}$，回代得到$x = (1, 1, 1)^{\mathsf T}$。
:::

::: hint exr:dls-forward-cost
第$i$行需要$i - 1$次乘法和$i - 1$次减法，以及一次除法。
:::

::: solution exr:dls-forward-cost
1. 第$i$行花费$2(i - 1) + 1 = 2i - 1$次浮点运算，以及$\sum_{i = 1}^{n} (2i - 1) = n^{2}$。
2. 对角线上都是1时没有除法，因此计算量是$n^{2} - n$。
:::

::: hint exr:dls-thomas-4
这里$a_i = c_i = -1$和$b_i = 2$，所以$m_i = -1/u_{i - 1}$和$u_i = 2 + m_i$。
:::

::: solution exr:dls-thomas-4
前向扫除得到$u = (2, \frac{3}{2}, \frac{4}{3}, \frac{5}{4})$，$m = (-\frac{1}{2}, -\frac{2}{3}, -\frac{3}{4})$对应$i = 2, 3, 4$，以及$y = (1, \frac{1}{2}, \frac{1}{3}, \frac{5}{4})$。后向扫除得到$x_4 = 1$，$x_3 = (\frac{1}{3} + 1)/\frac{4}{3} = 1$，$x_2 = (\frac{1}{2} + 1)/\frac{3}{2} = 1$和$x_1 = (1 + 1)/2 = 1$。检查：$2 - 1 = 1$，$-1 + 2 - 1 = 0$各查两次，以及$-1 + 2 = 1$。
:::

::: hint exr:dls-growth-given
列出$A$的所有元素，以及消元过程中每个矩阵的所有元素，取其中最大值。
:::

::: solution exr:dls-growth-given
1. 不交换行时，元素$(2, 2)$变为$1 - 10 \cdot 1 = -9$，因此$\rho_2 = 9$。进行部分主元处理时交换这两行，该元素变为$1 - 0.1 = 0.9$，且$\rho_2 = 1$。
2. 第一列中的候选元素大小相等，因此无需交换。元素$(2, 2)$变为$-2 - 2 = -4$，所以$\rho_2 = 4/2 = 2$。
:::

::: hint exr:dls-no-pivot-fails
第2部分：算出$1/\epsilon$附近浮点数的间距，并判断何时$1$或$2$小于这个间距的一半。
:::

::: solution exr:dls-no-pivot-fails
1. $LU$中$(1, 1)$项等于$u_{11}$，所以$u_{11} = 0$。$(2, 1)$项是$l_{21} u_{11} = 0$，但它必须是1。
2. 乘数是$1/\epsilon = 2^{k}$，其中$k \ge 55$。在$2^{k}$以下，浮点数的间距为$2^{k - 53} \ge 4$。因此$\operatorname{fl}(1 - 2^{k}) = -2^{k}$，$\operatorname{fl}(2 - 2^{k}) = -2^{k}$也一样，因为2至多是间距的一半，而平局时舍入到偶数的相邻数$-2^{k}$。接着$\hat{x}_2 = 1$，$\hat{x}_1 = (1 - 1)/\epsilon = 0$。对于$\epsilon = u/2 = 2^{-54}$，在$2^{54}$以下的间距是2，所以$2^{54} - 2$是精确的，而$1 - 2^{54}$处于平局，舍入为$-2^{54}$。于是$\hat{x}_2 = 1 - 2^{-53}$，$\hat{x}_1 = 2^{-53}/2^{-54} = 2$，同样错误。
3. $A_\epsilon^{-1} = \frac{1}{\epsilon - 1} \begin{pmatrix} 1 & -1 \\ -1 & \epsilon \end{pmatrix}$，所以$\lVert A_\epsilon \rVert_\infty = 2$，$\lVert A_\epsilon^{-1} \rVert_\infty = 2/(1 - \epsilon)$，$\kappa_\infty \approx 4$。该问题条件数好，用部分主元消去法求解可达到完全精度。误差来自$\rho_2 \approx 1/\epsilon$的增长。
:::

::: hint exr:dls-wilkinson-growth
每一步中，主元行的对角线上是1，它右边全是0，最后一列除外。
:::

::: solution exr:dls-wilkinson-growth
1. $W_4 = \begin{pmatrix} 1 & 0 & 0 & 1 \\ -1 & 1 & 0 & 1 \\ -1 & -1 & 1 & 1 \\ -1 & -1 & -1 & 1 \end{pmatrix}$。第1列中所有候选元素的大小都是1，所以第一行不动。将第1行加到第2、3、4行，得到第$(0, 1, 0, 2)$、$(0, -1, 1, 2)$和$(0, -1, -1, 2)$行。第2步把新的第2行加到后两行：得$(0, 0, 1, 4)$和$(0, 0, -1, 4)$。第3步得到$(0, 0, 0, 8)$。因此$U$的最后一列是$(1, 2, 4, 8)^{\mathsf T}$。
2. 将主元行$j$加到它下面的一行，只会改变列$j$（该列变为 0）和最后一列，因为主元行在其他位置均为零。因此，对角线以下的列$k$中的元素$-1$直到第$k$步都保持不变。在那里主元是 1，乘数为$-1$。
:::

::: hint exr:dls-dominance-columns
第一列有$\lvert a_{11} \rvert > \sum_{i \ge 2} \lvert a_{i1} \rvert$。
:::

::: solution exr:dls-dominance-columns
1. $\lvert a_{11} \rvert > \sum_{i \ge 2} \lvert a_{i1} \rvert \ge \lvert a_{i1} \rvert$ 对应每个 $i \ge 2$，因此 $a_{11}$ 是最大的候选者，无需交换。
2. 公式$a'_{ij} = a_{ij} - a_{i1} a_{1j}/a_{11}$在把$A$换成$A^{\mathsf T}$、把$(i, j)$换成$(j, i)$时保持不变。因此，$A^{\mathsf T}$的剩余块是$A$的剩余块的转置。由于$A^{\mathsf T}$按行严格对角占优，它的剩余块也按@thm:dls-diagonal-dominance严格对角占优，并且$A$的剩余块按列严格对角占优。
3. 由归纳法可知，每一步都适用第1和第2部分。
:::

::: hint exr:dls-band-pivot
证明：在第$k$步开始时，位置$k, \dots, k + p$处的行只在第$k + p + q$列以内有非零元素，位置$k + p$以下的行还没有被改动。
:::

::: solution exr:dls-band-pivot
1. 第1步时，$A$的第$1, \dots, p + 1$行只在第$p + 1 + q$列以内有非零元素，下面的行还没有被改动。假设提示中的结论在第$k$步成立。只有位置$k, \dots, k + p$处的行才可能在第$k$列有非零元素，因为$A$中指标$i > k + p$的行在第$j < i - p$列都是0。所以主元行是这些行之一，它只在第$k + p + q$列以内有非零元素；它成为$U$的第$k$行，上带宽至多是$p + q$。第$k + 1, \dots, k + p$行加上主元行的若干倍，所以它们最远也在第$k + p + q$列结束，而$A$的第$k + p + 1$行在第$k + 1 + p + q$列结束。这就是第$k + 1$步的结论。第$k$步的乘数位于第$k + 1, \dots, k + p$行。
2. 第一步交换第1行和第2行，因为$2 > 1$：主元行$(2, 1, 1)$在第3列有非零元素。第二行变为$(0, \frac{1}{2}, -\frac{1}{2})$。第二步将其与$(0, 1, 1)$交换，最后一行变为$(0, 0, -1)$。因此得到$U = \begin{pmatrix} 2 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & -1 \end{pmatrix}$，其上带宽为$2 = p + q$。
:::

::: hint exr:dls-triangular-2
使用标准模型的第二种形式$\operatorname{fl}(x \mathbin{\mathrm{op}} y) = (x \mathbin{\mathrm{op}} y)/(1 + \delta)$进行减法和除法运算。
:::

::: solution exr:dls-triangular-2
$\hat{y}_1 = b_1 / (l_{11}(1 + \delta_1))$。对于第二行，$p = l_{21} \hat{y}_1 (1 + \delta_2)$，$s (1 + \delta_3) = b_2 - p$，$\hat{y}_2 = s/(l_{22}(1 + \delta_4))$。于是$b_1 = l_{11}(1 + \delta_1) \hat{y}_1$，$b_2 = l_{21}(1 + \delta_2) \hat{y}_1 + l_{22}(1 + \delta_3)(1 + \delta_4) \hat{y}_2$。所以$\Delta l_{11} = \delta_1 l_{11}$，$\Delta l_{21} = \delta_2 l_{21}$，$\Delta l_{22} = ((1 + \delta_3)(1 + \delta_4) - 1) l_{22}$。前两个的大小至多为$u \lvert l_{ij} \rvert \le \gamma_2 \lvert l_{ij} \rvert$，最后一个由@lem:nla-gamma可知大小至多为$\gamma_2 \lvert l_{22} \rvert$。
:::

::: hint exr:dls-inverse-cost
如果$Pe_j$处于$k$的位置，则$y_1 = \dots = y_{k - 1} = 0$。
:::

::: solution exr:dls-inverse-cost
1. 前向代入从第$k$行开始，第$k, \dots, n$行约需$(n - k)^{2}$次浮点运算。每个$k$只出现一次，因此总数约为$\sum_{k} (n - k)^{2} \approx \frac{1}{3} n^{3}$。
2. 因式分解需要$\frac{2}{3} n^{3}$，前向代入需要$\frac{1}{3} n^{3}$，$n$次回代需要$n \cdot n^{2} = n^{3}$。总计为$2n^{3}$，是$\frac{2}{3} n^{3}$的三倍。
3. 用因式分解：$\frac{2}{3} n^{3} + 2kn^{2}$。用逆矩阵：$2n^{3} + 2kn^{2}$。用逆矩阵从不占优，而且精度更低（@pit:dls-inverse）。
:::

::: hint exr:dls-cholesky-solve
第一部分将$(1 + \gamma_a)(1 + \gamma_b) = 1/((1 - au)(1 - bu))$与$1 + \gamma_{a + b}$进行比较。
:::

::: solution exr:dls-cholesky-solve
1. $(1 - au)(1 - bu) = 1 - (a + b)u + abu^{2} \ge 1 - (a + b)u$，所以$(1 + \gamma_a)(1 + \gamma_b) \le 1 + \gamma_{a + b}$，这是第一个不等式。第二个不等式也成立，因为$\gamma_a \gamma_b \ge 0$。
2. 由@thm:dls-cholesky-stable的证明，$\hat{L} \hat{L}^{\mathsf T} = A + \Delta A_0$，其中$\lvert \Delta A_0 \rvert \le \gamma_{n + 1} \lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T}$。由@thm:dls-triangular-backward，$(\hat{L} + \Delta L_1) \hat{y} = b$和$(\hat{L}^{\mathsf T} + \Delta L_2) \hat{x} = \hat{y}$，其中$\lvert \Delta L_1 \rvert \le \gamma_n \lvert \hat{L} \rvert$和$\lvert \Delta L_2 \rvert \le \gamma_n \lvert \hat{L} \rvert^{\mathsf T}$。因此$(A + \Delta A_0 + \Delta L_1 \hat{L}^{\mathsf T} + \hat{L} \Delta L_2 + \Delta L_1 \Delta L_2) \hat{x} = b$，由第1部分可知误差至多为$(\gamma_{n + 1} + 2\gamma_n + \gamma_n^{2}) \lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T} \le (\gamma_{n + 1} + \gamma_{2n}) \lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T} \le \gamma_{3n + 1} \lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T}$。
3. 如同证明@thm:dls-cholesky-stable一样，$(\lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T})_{ij} \le \lVert \ell_i \rVert_2 \lVert \ell_j \rVert_2 \le \sqrt{a_{ii} a_{jj}}/(1 - \gamma_{n + 1})$。所以$\lvert \Delta a_{ij} \rvert \le \gamma_{3n + 1} \sqrt{a_{ii} a_{jj}}/(1 - \gamma_{n + 1})$。
:::

::: hint exr:dls-cholesky-positive
第一部分，将$x = (t, y)$与$t = -\sum_{j \ge 2} a_{1j} y_j / a_{11}$相乘，计算$x^{\mathsf T} A x$。
:::

::: solution exr:dls-cholesky-positive
1. $a_{11} = e_1^{\mathsf T} A e_1 > 0$。写出右下角块的$c = (a_{12}, \dots, a_{1n})^{\mathsf T}$和$B$。取提示中的$x$，有$x^{\mathsf T} A x = a_{11} t^{2} + 2t c^{\mathsf T} y + y^{\mathsf T} B y = y^{\mathsf T} B y - (c^{\mathsf T} y)^{2}/a_{11} = y^{\mathsf T} S y$，其中$S$是剩余块。对于$y \ne 0$，也有$x \ne 0$，所以$y^{\mathsf T} S y > 0$。$S$是对称的，因为$A$是对称的。
2. $a'_{ii} = a_{ii} - a_{i1}^{2}/a_{11} \le a_{ii}$。第$2 \times 2$阶主子矩阵（行、列为$i$和$j$）是正定的，所以它的行列式$a_{ii} a_{jj} - a_{ij}^{2}$为正。
3. 由归纳法可知，每个剩余块都是正定的，因此每个主元均为正数。其元素大小至多为$\sqrt{a'_{ii} a'_{jj}} \le \max_i a_{ii}$，而$U$中的每一个元素都是此类块中的一个元素。因此没有元素超过$\max_i a_{ii} \le \max_{i, j} \lvert a_{ij} \rvert$，且$\rho_n \le 1$。
:::

::: hint exr:dls-arrow-fill
一阶消元时，步骤1把第一行的倍数加到其余每一行上。
:::

::: solution exr:dls-arrow-fill
1. 步骤1按$a'_{ij} = a_{ij} - a_{i1} a_{1j} / a_{11}$设定$i, j \ge 2$，并对所有元素设定$a_{i1} a_{1j} \ne 0$。若不发生消去，剩余块是满的，所以$L$和$U$都是满的。填充部分由$A$的所有零元素组成，共$n^{2} - (3n - 2) = (n - 1)(n - 2)$个条目。
2. 现在处理密集的行和列，这部分在最后。在步骤$k < n$中，位于主元下方且非零的唯一元素在第$n$行，而主元行除了主元外，仅在第$n$列有非零元素。因此该步骤仅改变元素$(n, n)$，而该元素原本已是非零。
3. 第一次运算大约需要 $\frac{2}{3} n^{3}$ 次浮点运算。第二次运算对每个 $k < n$ 需要一次除法、一次乘法和一次减法，因此共需 $3(n - 1)$ 次浮点运算。
4. 图是以 1 为中心的星形图。消去中心会把其余$n - 1$个顶点两两相连，产生$(n - 1)(n - 2)/2$条新边，每条新边各贡献$L$和$U$中的一个元素。消去叶子只把它唯一的邻居连接到空处，因此不产生填充。
:::

::: hint exr:dls-lauchli
$A^{\mathsf T} A = \epsilon^{2} I + \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$.
:::

::: solution exr:dls-lauchli
1. 全1矩阵的特征值为2和0，所以$A^{\mathsf T} A$的特征值是$2 + \epsilon^{2}$和$\epsilon^{2}$。矩阵$A$的奇异值是它们的平方根，且为$\kappa_2(A) = \sqrt{2 + \epsilon^{2}}/\epsilon$。
2. $A (1, 1)^{\mathsf T} = (2, \epsilon, \epsilon)^{\mathsf T} = b$.
3. 对于$\epsilon \le 2^{-27}$、$\epsilon^{2} \le 2^{-54} = u/2$和$1 + \epsilon^{2}$，距离1到下一个浮点数最多只有一半，因此会舍入为1。计算出的$A^{\mathsf T} A$是全1矩阵，该矩阵是奇异的。对于$\epsilon = 10^{-6}$、$\kappa_2(A) \approx 1.4 \cdot 10^{6}$和$\kappa_2(A)^{2} u \approx 2 \cdot 10^{12} \cdot 1.1 \cdot 10^{-16} \approx 2 \cdot 10^{-4}$。换句话说，存储的$1 + \epsilon^{2}$仅保留了$\epsilon^{2}$的约4位数字，而解依赖于这些精确的数字。
:::

::: hint exr:dls-compute-growth
用固定的种子从`math/rand/v2`中填入矩阵`rand.NormFloat64`，并针对每个矩阵调用`Growth`。
:::

::: solution exr:dls-compute-growth
1. 在测试机上运行一次得到$n = 10, 50, 100, 200$和$500$的均值分别为1.54、3.53、6.01、8.25和12.5，$n = 500$的最大值为18.3。其他随机种子会使均值发生百分之几的变动。
2. 经过$(\log n, \log \bar{\rho}_n)$的最小二乘线的斜率为$\alpha \approx 0.55$，接近@fig:dls-growth中均值的斜率0.54。因此$\rho_n$大致像$\sqrt{n}$那样增长。
3. $2^{499} \approx 1.6 \cdot 10^{150}$，而观测到的增长低于20。最坏情况对随机矩阵说 nothing。
:::
