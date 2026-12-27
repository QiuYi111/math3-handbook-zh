---
title: Toeplitz 系统
---

滤波是一个矩阵乘积，$y = Tx$，其中$T$中第$j$行第$k$列的元素是$h[j - k]$。如果我们已知$y$，并寻求$x$，就必须解一个方程组。这类方程组出现在反滤波和根据信号的历史预测信号时（第四章）。消元的计算量约为$N^3$次运算，用于求解$N$个未知数。该矩阵仅有$2N - 1$个不同的元素，因此我们可以做得更好。

::: definition def:fftp-toeplitz (Toeplitz 和 circulant 矩阵)
$N \times N$矩阵的行和列从$0$编号到$N - 1$。一个**Toeplitz矩阵**的元素$T_{jk} = t[j - k]$仅依赖于$j - k$。一个**循环矩阵**的元素$C_{jk} = c[(j - k) \bmod N]$对应于长度为$N$的信号$c$，该信号即为其第一列。
:::

::: lean def:fftp-toeplitz
:::

一个Toeplitz矩阵在每条对角线上都是常数。在一个循环矩阵中，每一列是前一列向下移动一位后绕圈得到的。对于$N = 3$：
$$ T = \begin{pmatrix} t[0] & t[-1] & t[-2] \\ t[1] & t[0] & t[-1] \\ t[2] & t[1] & t[0] \end{pmatrix} , \qquad C = \begin{pmatrix} c[0] & c[2] & c[1] \\ c[1] & c[0] & c[2] \\ c[2] & c[1] & c[0] \end{pmatrix} . $$

::: proposition prop:fftp-toeplitz-product (Toeplitz 矩阵的乘积）{lean="none: 本库仅包含（a）部分) on circulant matrices, not the product with a Toeplitz matrix"}
（a）一个首列是$c$的循环矩阵满足$Cx = c \circledast x$。对每个$k$，entries 为$e^{2\pi i jk/N}$、$0 \le j < N$的向量是$C$的特征向量，对应的特征值是$c$的变换中的第$k$个元素。

(b) 设$T$为一个Toeplitz矩阵，其元素为$t[j - k]$，且$L \ge 2N - 1$。将$c[n] = t[n]$和$c[L - n] = t[-n]$填入位置$0 \le n < N$和$1 \le n < N$，其余位置填$0$。则$T$是循环矩阵$c$的左上角$N \times N$块，而$Tx$由$c \circledast (x, 0)$的前$N$个元素构成。
:::

证明是@exr:fftp-toeplitz-product，(a)也是@prop:fagr-circulant的一种情况。因此，若存储特征值，乘积$Cx$需要两次变换，解$Cz = r$也是如此：可直接除以特征值，而无需相乘。对于$Tx$，我们取一个带有$L \ge 2N - 1$的2的幂。一次乘法大约需要$N \log N$次运算，且我们从不存储矩阵。

## 一个循环预条件子

设$T$是对称正定矩阵。共轭梯度法每步需要一次与$T$的乘积。它需要多少步？由@cor:cgm-kappa-bound可知，当条件数较小时就足够了。对于托普利兹矩阵，我们可以从一个函数中读取其特征值。

设$t$为一个实信号，具有$t[-k] = t[k]$和$\sum_k \lvert t[k] \rvert < \infty$，即属于N7的维纳代数中的偶元素。其变换$\hat t(\omega) = \sum_k t[k]\, e^{-ik\omega}$为实值且连续。设$m$和$M$分别为其最小值和最大值，设$T_N$为$N \times N$托普利兹矩阵，其元素为$t[j - k]$。对于一个向量$x \in \mathbb{C}^N$，作为截断信号，
$$ x^* T_N\, x = \sum_{j,k} \overline{x[j]}\, t[j - k]\, x[k] = \frac{1}{2\pi} \int_{-\pi}^{\pi} \hat t(\omega)\, \lvert \hat x(\omega) \rvert^2 \, d\omega . $$ {#eq:fftp-toeplitz-form}
为了看到这一点，将$\hat t$的级数代入，该级数一致收敛，且利用$\frac{1}{2\pi} \int e^{-i\ell\omega} \, d\omega$在$\ell = 0$时为1，在其他整数时为0。对于$\hat t = 1$，公式说明$\lvert \hat x \rvert^2$的平均值是$\lVert x \rVert^2$。因此，积分介于$m \lVert x \rVert^2$与$M \lVert x \rVert^2$之间。所以，$T_N$的所有特征值位于$[m, M]$内，依据@thm:man-courant-fischer。若$\hat t > 0$，则每一个$T_N$都是正定矩阵，其条件数至多为$\frac Mm$。

这个数值可以很大。1986年，斯特朗提出将具有与$T_N$相同中对角线的循环矩阵作为预处理子。该矩阵的第一列
$$ c_N[n] = \begin{cases} t[n] & \text{if } 0 \le n \le \frac N2 , \\ t[N - n] & \text{if } \frac N2 < n < N . \end{cases} $$ {#eq:fftp-strang}
一个**循环预处理矩阵**是接近$C$的循环矩阵$T$，用于@alg:pcd-pcg。每一步则需要长度为$L \ge 2N - 1$的$T$两次变换，长度为$N$的$C$两次变换，以及一些求和运算。下一个定理说明斯特朗矩阵的接近程度。

::: theorem thm:fftp-circulant-preconditioner (斯特朗的预处理子) {lean="none: Mathlib has no clustering of the eigenvalues of a product of a Toeplitz matrix and the inverse of a circulant one, nor the Wielandt or Weyl bounds in this form"}
设$t$为实数，且满足$t[-k] = t[k]$、$\sum_k \lvert t[k] \rvert < \infty$和$\hat t(\omega) > 0$，对所有$\omega$成立。设$m$和$M$分别为$\hat t$的最小值和最大值。设$0 < \varepsilon \le \frac12$，并选择$K$足够大，使得
$$ \sum_{\lvert k \rvert > K} \lvert t[k] \rvert \le \varepsilon m . $$ {#eq:fftp-tail}
那么对每一个 $N > 2K$:

（a）循环矩阵$C_N$，其第一列是@eq:fftp-strang，是对称正定矩阵，特征值位于$[\frac m2, 2M]$。

（b）$C_N^{-1} T_N$的所有特征值位于$[\frac{m}{2M}, \frac{2M}{m}]$内，最多有$2K$个特征值在$[1 - \varepsilon, 1 + \varepsilon]$之外。

数字$K$取决于$t$和$\varepsilon$，但与$N$无关。
:::

::: proof
这样的$K$存在是因为$m > 0$且级数收敛。

(a) 由定义，$c_N[N - n] = c_N[n]$对所有$1 \le n < N$成立，所以$C_N$是对称的。由@prop:fftp-toeplitz-product，它的特征值是$\lambda_j = \sum_n c_N[n]\, e^{-2\pi i jn/N}$。把$n > \frac N2$换成$n - N$。于是$\lambda_j$变成$t[k]\, e^{-2\pi i jk/N}$对满足$-\frac N2 < k \le \frac N2$的整数$k$的求和。$\hat t(\frac{2\pi j}{N})$中缺少的项满足$\lvert k \rvert \ge \frac N2 > K$。因此$\lvert \lambda_j - \hat t(\frac{2\pi j}{N}) \rvert \le \varepsilon m \le \frac m2$，且$\frac m2 \le \lambda_j \le M + \frac m2 \le 2M$。

(b) 设 $d = \lvert j - k \rvert$。矩阵 $T_N$ 和 $C_N$ 的元素在 $d \le \frac N2$ 时相等。对于 $d > \frac N2$，差值 $T_N - C_N$ 的元素为 $t[d] - t[N - d]$。由于 $N > 2K$，得 $N - K > \frac N2$。将 $T_N - C_N = E + F$ 分解，其中 $F$ 的元素具有 $d \ge N - K$，$E$ 的元素具有 $\frac N2 < d < N - K$。

$F$的秩很小。一个具有$d \ge N - K$的元素位于前$K$行之一，或位于后$K$行之一。因此$F$的秩至多为$2K$。

*$E$ 是小的。* 在一行 $j$ 中，包含 $d > \frac N2$ 的项全部位于对角线左侧或全部位于对角线右侧，因为 $j > \frac N2$ 和 $N - 1 - j > \frac N2$ 不能同时成立。因此，$E$ 每行中各项的大小之和最多为
$$ \sum_{N/2 < d < N - K} \big( \lvert t[d] \rvert + \lvert t[N - d] \rvert \big) \le \sum_{k > K} \lvert t[k] \rvert \le \frac{\varepsilon m}{2} , $$
因为数$d$和$N - d$是大于$K$的不同整数。对称矩阵的特征值至多等于最大的行和：考察特征向量中取值最大的那一行。所以$\lVert E \rVert_2 \le \frac{\varepsilon m}{2}$。

计数。设$R = C_N^{-1/2}$为逆的正根，且$\lVert R \rVert_2 \le (\frac m2)^{-1/2}$。矩阵$C_N^{-1} T_N = R (R T_N R) R^{-1}$的特征值是对称矩阵$S = R T_N R = I + E' + F'$的特征值，其中$E' = RER$和$F' = RFR$。则$\lVert E' \rVert_2 \le \frac2m \cdot \frac{\varepsilon m}{2} = \varepsilon$，且$F'$的秩至多为$2K$。

设$V$为满足$\lvert \lambda - 1 \rvert > \varepsilon$的$S$的特征向量的张成空间。对于$v \in V$且满足$v \ne 0$，有$\lVert (S - I) v \rVert > \varepsilon \lVert v \rVert$。对于$v$且满足$F'v = 0$，有$\lVert (S - I) v \rVert = \lVert E'v \rVert \le \varepsilon \lVert v \rVert$。因此$V$仅在$0$处与$F'$的核相交，且$\dim V \le \operatorname{rank} F' \le 2K$。

最后，$S$的特征值是$\frac{x^* T_N x}{x^* C_N x}$的取值。分子属于$[m, M]$，分母属于$[\frac m2, 2M]$，适用于$\lVert x \rVert = 1$。
:::

现在，@prop:cgm-cluster的辐角限制了步长。设$\lambda'_1, \dots, \lambda'_r$与$r \le 2K$为位于$[1 - \varepsilon, 1 + \varepsilon]$之外的特征值，取多项式
$$ q(\lambda) = (1 - \lambda)^s \prod_{i=1}^{r} \Big( 1 - \frac{\lambda}{\lambda'_i} \Big) , \qquad q(0) = 1 . $$
在最外侧特征值处为$0$。在其余情况中由（b）得$\lvert 1 - \lambda \rvert \le \varepsilon$和$\lvert 1 - \lambda/\lambda'_i \rvert \le \frac{4M}{m}$。因此，由@eq:cgm-minmax和@prop:pcd-pcg可知，经过$2K + s$步后的误差最多为
$$ \Big( \frac{4M}{m} \Big)^{2K} \varepsilon^s $$ {#eq:fftp-steps}
乘以第一个误差，在范数$\lVert e \rVert_{T_N}$中。对于固定的精度，步数不依赖于$N$。整个求解过程的计算量约为$N \log N$次运算。

::: example ex:fftp-toeplitz-system ($0.9^{\lvert j-k \rvert}$的条目)
设 $t[k] = \rho^{\lvert k \rvert}$ 与 $\rho = 0.9$。两个几何级数得到 $\hat t(\omega) = \frac{1 - \rho^2}{1 - 2\rho \cos \omega + \rho^2}$，其最小值为 $m = \frac{1 - \rho}{1 + \rho} = \frac{1}{19}$，最大值为 $M = 19$。因此，对于每一个 $N$，条件数低于 $361$。对于 $N = 1024$，其值为 $360.7$。

兰兰的矩阵与$\varepsilon = 0.01$恰好有两个特征值在$[0.99, 1.01]$之外，对于$N = 256$和对于$N = 1024$。它们接近于$\frac{10}{19} = 0.5263$和$10$。证明在这里是宽松的：@eq:fftp-tail需要$K = 100$，因此该定理允许200。

我们用$b = (1, \dots, 1)$求解$T_N x = b$，直到残差达到$10^{-10}$的$b$。解在两端为$\frac{10}{19}$，中间为$\frac{1}{19}$。

| $N$ | 64 | 256 | 1024 |
| --- | --- | --- | --- |
| 不使用预处理的步数 | 40 | 92 | 144 |
| 斯特朗矩阵的步骤 | 3 | 3 | 2 |

第一行可能因机器的舍入而略有变化。右端为随机数且$N = 1024$时，计数约为$201$和$3$。@fig:fftp-eigenvalues给出了处理前后的特征值。
:::

::: figure fig:fftp-eigenvalues {fig=c6-fftp-eigenvalues width=1}
$t[k] = 0.9^{\lvert k \rvert}$的特征值，每个值对应于对数轴上的一个标记。对于每一个$N$，上排（空心圆）属于$T_N$，下排（实心点）属于$C_N^{-1} T_N$。两个实心点偏离1（虚线），分别位于$0.526$和$10$，且它们的位置不随$N$而改变。
:::

该定理需要在整个圆上满足$\hat t > 0$。如果$\hat t$有零点，则$T_N$的条件数随$N$增大，且$C_N$可能成为奇异矩阵。$t$的衰减也很重要：@eq:fftp-strang会削平$T_N$的角点，而这些角点必须很小。

::: remark rem:fftp-other-preconditioners (另一种选择)
T. F. Chan 提出了在 Frobenius 范数意义下最接近$T_N$的循环矩阵 [@chan1988]。它的第一列是$\frac{(N - n)\, t[n] + n\, t[n - N]}{N}$；只要$T_N$是正定的，它就是正定的。
:::

::: check chk:fftp-toeplitz
1. 每一个循环矩阵是否都是托普利兹矩阵？两个循环矩阵的乘积是否仍是循环矩阵？
2. 设$t[0] = 2$，$t[\pm 1] = -1$，其余$t[k] = 0$。求$\hat t$。@thm:fftp-circulant-preconditioner的哪一条假设不成立？对于$N \ge 3$，$C_N \cdot (1, \dots, 1)$是什么？
3. 设$t$如定理所述，其中$t[k] = 0$对应于$\lvert k \rvert > K$。对于$N > 2K$，$C_N^{-1} T_N$的特征值中最多有多少个不同于1？
:::
