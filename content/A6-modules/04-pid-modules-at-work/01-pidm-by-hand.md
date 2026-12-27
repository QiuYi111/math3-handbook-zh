---
title: 手工求史密斯标准形
---

## 工具

设$R$为主理想整环。由@thm:snf-smith，$R$上每个$n \times k$矩阵$A$都等价于史密斯标准形矩阵$D = PAQ$，其中$P$和$Q$可逆。无论手工还是用程序，当$R$是$\mathbb{Z}$或$F[x]$时，@alg:snf-smith可求出$D$、$P$和$Q$。$D$的对角元$d_1 \mid d_2 \mid \dots$给出$A$所表示的模：
$$ R^n / AR^k \cong R/(d_1) \oplus \dots \oplus R/(d_r) \oplus R^{n - r} , $$ {#eq:pidm-presented}
其中$r$是$D$的秩。直和项$R/(d_i)$若$d_i$是单位，则为$0$。

本节对五个矩阵手工执行该算法。我们使用 A4 中的初等运算，它们得到一个与第一个矩阵在@def:snf-equivalent意义下等价的矩阵。这些运算包括交换两行或两列，把一行（或一列）的倍数加到另一行（或一列），或把一行或一列乘以单位。我们用$R_i$表示第$i$行，用$C_j$表示第$j$列，所以$R_2 - 4R_1$表示“从第$2$行减去$4$倍的第$1$行”。行变换的乘积按相同顺序作用于$I_n$得到$P$，列变换的乘积作用于$I_k$得到$Q$。

验证结果可用@prop:snf-minors。设$\Delta_j(A)$是$A$的所有$j \times j$阶子式的最大公因数。则$d_1 d_2 \cdots d_j \sim \Delta_j(A)$，所以在$\Delta_{j-1} \neq 0$时，$d_1 \sim \Delta_1$且$d_j \sim \Delta_j / \Delta_{j-1}$。@fig:pidm-opening展示了第一轮，对应的矩阵是@ex:pidm-diag-246。


## 三个整数矩阵

::: example ex:pidm-diag-246 (一个不是史密斯标准形的对角矩阵)
矩阵$A = \operatorname{diag}(2, 4, 6)$是对角的，但$4 \nmid 6$。它的变换依次是$C_2 + C_3$，然后$R_3 - R_2$——交换$R_2$和$R_3$，然后$R_3 - 2R_2$、$C_3 - 3C_2$，以及变号$-R_3$：
$$ \begin{pmatrix} 2 & 0 & 0 \\ 0 & 4 & 0 \\ 0 & 6 & 6 \end{pmatrix} \to \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 6 \\ 0 & 4 & 0 \end{pmatrix} \to \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 6 \\ 0 & 0 & -12 \end{pmatrix} \to \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 12 \end{pmatrix} . $$
行变换和列变换给出
$$ P = \begin{pmatrix} 1 & 0 & 0 \\ 0 & -1 & 1 \\ 0 & -3 & 2 \end{pmatrix}, \qquad Q = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & -3 \\ 0 & 1 & -2 \end{pmatrix}, \qquad PAQ = \operatorname{diag}(2, 2, 12) . $$
子式吻合：$\Delta_1 = 2$，$2 \times 2$阶子式为$8$、$12$和$24$，其最大公因数为$4 = 2 \cdot 2$，且$\Delta_3 = 48 = 2 \cdot 2 \cdot 12$。所以$\mathbb{Z}/2 \oplus \mathbb{Z}/4 \oplus \mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/12$。
:::

变换$C_2 + C_3$把$4$和$6$并入同一列，这样就能对它们应用欧几里得算法。

::: example ex:pidm-unimodular-block (含有一个单位元的矩阵)
设$A = \begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 10 \end{pmatrix}$。角落里的元素$1$可清除其所在的行和列：$R_2 - 4R_1$，$R_3 - 7R_1$，$C_2 - 2C_1$，$C_3 - 3C_1$。剩下的是块$\begin{pmatrix} -3 & -6 \\ -6 & -11 \end{pmatrix}$，$R_3 - 2R_2$把它的第二行变成$(0, 1)$。交换$R_2$与$R_3$，交换$C_2$与$C_3$，用$R_3 + 6R_2$清除，并改变$R_3$的符号：
$$ \begin{pmatrix} 1 & 0 & 0 \\ 0 & -3 & -6 \\ 0 & 0 & 1 \end{pmatrix} \to \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & -6 & -3 \end{pmatrix} \to \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 3 \end{pmatrix} , $$
$$ P = \begin{pmatrix} 1 & 0 & 0 \\ 1 & -2 & 1 \\ -2 & 11 & -6 \end{pmatrix}, \qquad Q = \begin{pmatrix} 1 & -3 & -2 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix} . $$
这里$\det A = -3$，且$\Delta_2 = 1$，因为子式$1 \cdot 5 - 2 \cdot 4 = -3$和$5 \cdot 10 - 6 \cdot 8 = 2$互素。所以$\mathbb{Z}^3 / A\mathbb{Z}^3 \cong \mathbb{Z}/3$，是循环群。
:::

::: example ex:pidm-circulant (一个循环矩阵)
设$A = \begin{pmatrix} 4 & 6 & 2 \\ 2 & 4 & 6 \\ 6 & 2 & 4 \end{pmatrix}$，其各行是同一行的循环移位。最小的元素是$2$。交换$C_1$与$C_3$，把一个$2$移到角落，用$R_2 - 3R_1$、$R_3 - 2R_1$、$C_2 - 3C_1$、$C_3 - 2C_1$清除，然后处理剩下的块：
$$ \begin{pmatrix} 2 & 0 & 0 \\ 0 & -14 & -10 \\ 0 & -10 & -2 \end{pmatrix} \xrightarrow{\text{swap } R_2, R_3;\ C_2, C_3} \begin{pmatrix} 2 & 0 & 0 \\ 0 & -2 & -10 \\ 0 & -10 & -14 \end{pmatrix} \xrightarrow{R_3 - 5R_2,\ C_3 - 5C_2,\ -R_2} \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 36 \end{pmatrix} , $$
$$ P = \begin{pmatrix} 1 & 0 & 0 \\ 2 & 0 & -1 \\ 7 & 1 & -5 \end{pmatrix}, \qquad Q = \begin{pmatrix} 0 & 1 & -5 \\ 0 & 0 & 1 \\ 1 & -2 & 7 \end{pmatrix} . $$
每个元素都是偶数，所以$\Delta_1 = 2$。$2 \times 2$阶子式的值为$\pm 4$、$\pm 20$和$\pm 28$，其最大公因数为$4$，且$\det A = 144$。所以$d_1 = 2$，$d_2 = 4/2 = 2$，$d_3 = 144/4 = 36$，以及$\mathbb{Z}^3 / A\mathbb{Z}^3 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/36$。
:::

移动的顺序并不固定，因此$P$和$Q$不唯一。对循环矩阵进行另一轮运算会得到其他矩阵，但$D$保持不变，由@prop:snf-minors可知。

## 两个多项式矩阵

在$F[x]$上，一个元素的大小是它的次数，单位是非零常数。

::: example ex:pidm-poly-crt (两个互质因子)
$A = \begin{pmatrix} x & 0 \\ 0 & x - 1 \end{pmatrix}$除以$\mathbb{Q}[x]$。动作$C_1 + C_2$接着$R_1 - R_2$使一个单位出现，因为$x - (x - 1) = 1$：
$$ \begin{pmatrix} x & 0 \\ x - 1 & x - 1 \end{pmatrix} \to \begin{pmatrix} 1 & 1 - x \\ x - 1 & x - 1 \end{pmatrix} \to \begin{pmatrix} 1 & 1 - x \\ 0 & x(x - 1) \end{pmatrix} \to \begin{pmatrix} 1 & 0 \\ 0 & x(x - 1) \end{pmatrix} , $$
以最后的步骤$R_2 - (x - 1)R_1$和$C_2 + (x - 1)C_1$结束。所以$\mathbb{Q}[x]/(x) \oplus \mathbb{Q}[x]/(x - 1) \cong \mathbb{Q}[x]/(x(x - 1))$。这是针对互素多项式$x$和$x - 1$的中国剩余定理，通过上述步骤得到。
:::

::: example ex:pidm-poly-two (一个公因数)
$A = \begin{pmatrix} x^2 & x \\ x & x^2 \end{pmatrix}$除以$\mathbb{Q}[x]$。最低次项是$x$。交换$C_1$与$C_2$，然后用$R_2 - xR_1$和$C_2 - xC_1$消去，再改变$R_2$的符号。
$$ \begin{pmatrix} x & x^2 \\ x^2 & x \end{pmatrix} \to \begin{pmatrix} x & x^2 \\ 0 & x - x^3 \end{pmatrix} \to \begin{pmatrix} x & 0 \\ 0 & x^3 - x \end{pmatrix} . $$
验证：$\Delta_1 = x$ 和 $\Delta_2 = \det A = x^4 - x^2$，所以 $d_2 = x^3 - x = x(x - 1)(x + 1)$。
:::

::: check chk:pidm-by-hand
1. 求矩阵$\operatorname{diag}(4, 6)$以及矩阵$P$和$Q$的Smith标准形。
2. 用余子式求$\begin{pmatrix} 2 & 4 & 4 \\ 2 & 6 & 8 \end{pmatrix}$的史密斯标准形。
3. 求 $\begin{pmatrix} x - 1 & 0 \\ 0 & (x - 1)^2 \end{pmatrix}$ 在 $\mathbb{Q}[x]$ 上的 Smith 正则形。它是否已经处于 Smith 形式？
:::
