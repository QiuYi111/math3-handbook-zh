---
title: 线性递推关系
---

斐波那契数列从$F_0 = 0$和$F_1 = 1$开始，每个后续数字是前两个数字的和：
$$ F_{k+2} = F_{k+1} + F_k , \qquad 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, \dots $$ {#eq:eig-fibonacci}
要求出$F_{100}$，必须从递推规则算出它前面的所有数。特征值给出了不需要循环计算$F_k$的公式，也解释了为什么比值$F_{k+1}/F_k$趋近于数$1.618\ldots$。

## 由递推关系到矩阵

这个规则每一步用到两个数，所以把两个数放在一个向量里。令$\mathbf{u}_k = (F_{k+1}, F_k)$。那么
$$ \mathbf{u}_{k+1} = \begin{bmatrix} F_{k+2} \\ F_{k+1} \end{bmatrix} = \begin{bmatrix} F_{k+1} + F_k \\ F_{k+1} \end{bmatrix} = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}\begin{bmatrix} F_{k+1} \\ F_k \end{bmatrix} = F\mathbf{u}_k , $$
其中矩阵为$F = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}$，初始向量为$\mathbf{u}_0 = (1, 0)$。所以$\mathbf{u}_k = F^k\mathbf{u}_0$，问题就变成了求$F$的幂。形如$\mathbf{u}_{k+1} = A\mathbf{u}_k$的规则称为[线性递推关系]{.idx}，也称为[差分方程]{.idx}。@sec:diagonalization已对可对角化的$A$解过这个问题。下面我们再用要用的形式重述这个结果。

::: proposition prop:eig-recurrence (求解$\mathbf{u}_{k+1} = A\mathbf{u}_k$)
设$A$是$n \times n$矩阵，有一组特征向量基$\mathbf{v}_1, \dots, \mathbf{v}_n$，对应的特征值为$\lambda_1, \dots, \lambda_n$。把初始向量写成$\mathbf{u}_0 = c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$。那么$\mathbf{u}_{k+1} = A\mathbf{u}_k$的解是
$$ \mathbf{u}_k = A^k\mathbf{u}_0 = c_1\lambda_1^k\mathbf{v}_1 + c_2\lambda_2^k\mathbf{v}_2 + \dots + c_n\lambda_n^k\mathbf{v}_n . $$ {#eq:eig-recurrence}
:::

::: proof
由@prop:eig-powers，得$A^k\mathbf{v}_i = \lambda_i^k\mathbf{v}_i$。把$A^k$作用于$\mathbf{u}_0$的和式，并利用线性性质。由归纳法可知，序列$A^k\mathbf{u}_0$是唯一满足该规则且以$\mathbf{u}_0$为初始向量的序列。
:::

::: lean prop:eig-recurrence
:::

系数$c_i$是$\mathbf{u}_0$在特征向量基下的坐标，即$\mathbf{c} = P^{-1}\mathbf{u}_0$，其中$P = [\mathbf{v}_1 \cdots \mathbf{v}_n]$。实际计算时，解$P\mathbf{c} = \mathbf{u}_0$即可求出它们。

## 斐波那契数列

::: example ex:eig-fibonacci ($F_k$的公式)
矩阵$F$的迹为1，行列式为$-1$，因此$p_F(\lambda) = \lambda^2 - \lambda - 1$。根为
$$ \varphi = \frac{1 + \sqrt{5}}{2} \approx 1.618 \qquad\text{and}\qquad \psi = \frac{1 - \sqrt{5}}{2} \approx -0.618 . $$
对于$p_F$的根$r$，向量$(r, 1)$是特征向量，因为$F(r, 1) = (r + 1, r)$且$r + 1 = r^2$。所以$\mathbf{v}_1 = (\varphi, 1)$和$\mathbf{v}_2 = (\psi, 1)$。由于$\varphi - \psi = \sqrt{5}$，
$$ \mathbf{u}_0 = \begin{bmatrix} 1 \\ 0 \end{bmatrix} = \frac{1}{\sqrt{5}}\left( \begin{bmatrix} \varphi \\ 1 \end{bmatrix} - \begin{bmatrix} \psi \\ 1 \end{bmatrix} \right) . $$
由@prop:eig-recurrence，$\mathbf{u}_k = \frac{1}{\sqrt{5}}(\varphi^k\mathbf{v}_1 - \psi^k\mathbf{v}_2)$。$\mathbf{u}_k$的第二个分量为$F_k$：
$$ F_k = \frac{\varphi^k - \psi^k}{\sqrt{5}} . $$ {#eq:eig-binet}
对于$k = 10$：$\varphi^{10} \approx 122.992$和$\psi^{10} \approx 0.008$，所以$F_{10} = (122.992 - 0.008)/2.236 \approx 55.000$。
:::

公式@eq:eig-binet称为[比内公式]{.idx}。所有数$F_k$都是整数，但公式用$\sqrt{5}$来表示它们。由于$|\psi| < 1$，对所有$k \ge 0$，项$\psi^k/\sqrt{5}$的绝对值都小于$1/2$，因此$F_k$是最接近$\varphi^k/\sqrt{5}$的整数。

这个公式也解释了数列的增长。特征值$\varphi$大于$|\psi|$，所以含$\varphi^k$的项占主导。向量$\mathbf{u}_k$转向过$\mathbf{v}_1 = (\varphi, 1)$的直线，并且比值
$$ \frac{F_{k+1}}{F_k} = \frac{\varphi^{k+1} - \psi^{k+1}}{\varphi^k - \psi^k} \longrightarrow \varphi $$
当$k \to \infty$时。$\psi$为负，所以比值交替地在$\varphi$的上方和下方。@fig:fibonacci-growth展示了这两个事实。

::: figure fig:fibonacci-growth {fig=a1-fibonacci-growth}
(a) 向量$\mathbf{u}_k = (F_{k+1}, F_k)$（$k = 0, \dots, 7$），其中$\varphi$的特征直线用强调色标出。这些点从两侧交替趋近这条特征直线。(b) 比值$F_{k+1}/F_k$（$k = 1, \dots, 12$）。它们在$\varphi \approx 1.618$两侧交替，且每一步距离缩小为原来的$|\psi/\varphi| \approx 0.38$。
:::

## 二阶递推关系

同样的方法可以解每个常系数递推关系$a_{k+2} = p\,a_{k+1} + q\,a_k$，其中$p$和$q$是常数。向量$\mathbf{u}_k = (a_{k+1}, a_k)$满足$\mathbf{u}_{k+1} = A\mathbf{u}_k$，其中[友矩阵]{.idx}为
$$ A = \begin{bmatrix} p & q \\ 1 & 0 \end{bmatrix} , \qquad p_A(\lambda) = \lambda^2 - p\lambda - q . $$ {#eq:eig-companion}
特征方程$\lambda^2 = p\lambda + q$是这样得到的递推式：把$a_k$换成$\lambda^k$，再除以$\lambda^k$。对于根$r$，向量$(r, 1)$是特征向量，因为$A(r, 1) = (pr + q, r) = (r^2, r)$。

::: corollary cor:eig-two-term (两个不同根)
若$\lambda^2 - p\lambda - q$有两个不同的根$r_1$和$r_2$，则$a_{k+2} = p\,a_{k+1} + q\,a_k$的每一个解都具有如下形式
$$ a_k = c_1 r_1^k + c_2 r_2^k , $$
其中数值$c_1, c_2$由$a_0$和$a_1$确定。
:::

::: proof
特征值$r_1 \neq r_2$互不相同，所以由@cor:distinct-eigenvalues，$(r_1, 1)$和$(r_2, 1)$构成一组特征向量基。由@prop:eig-recurrence，$\mathbf{u}_k = c_1 r_1^k(r_1, 1) + c_2 r_2^k(r_2, 1)$，其中$c_1, c_2$。第二个分量为$a_k$。分别取$k = 0$和$k = 1$，公式给出$c_1 + c_2 = a_0$和$c_1 r_1 + c_2 r_2 = a_1$。因为$r_1 \neq r_2$，这个方程组有唯一解。
:::

若根为复数，公式在复数$c_1, c_2$下仍成立，而@sec:complex-eigenvalues将其改写为含正弦和余弦的实数公式。

::: example ex:eig-two-term (另一个递推关系)
求解$a_{k+2} = a_{k+1} + 2a_k$，其中$a_0 = 0$，$a_1 = 1$。方程$\lambda^2 - \lambda - 2 = (\lambda - 2)(\lambda + 1) = 0$的根为 2 和$-1$。所以$a_k = c_1 2^k + c_2(-1)^k$。初始值给出$c_1 + c_2 = 0$和$2c_1 - c_2 = 1$，因此$c_1 = 1/3$且$c_2 = -1/3$：
$$ a_k = \frac{2^k - (-1)^k}{3} : \quad 0, 1, 1, 3, 5, 11, 21, 43, \dots $$
依照规则：$a_4 = a_3 + 2a_2 = 3 + 2 = 5$，公式得出$(16 - 1)/3 = 5$。
:::

::: example ex:eig-repeated-root (一个反例)
递推关系$a_{k+2} = 4a_{k+1} - 4a_k$有$\lambda^2 - 4\lambda + 4 = (\lambda - 2)^2$，重根为2。其伴随矩阵$\begin{bmatrix} 4 & -4 \\ 1 & 0 \end{bmatrix}$不可对角化：$A - 2I = \begin{bmatrix} 2 & -4 \\ 1 & -2 \end{bmatrix}$的秩为1。推论不适用，且形式$c_1 2^k + c_2 2^k$过于狭窄，因为它无法同时给出$a_0 = 0$和$a_1 = 1$。你可以验证$a_k = k\,2^{k-1}$是该初值对应的解。一般而言，二重根$r$产生解$(c_1 + c_2 k)r^k$，如@exr:eig-double-root所示。
:::

::: pitfall pit:eig-recurrence-index
向量是$\mathbf{u}_k = (a_{k+1}, a_k)$，所以$a_k$是它的第二个分量，而不是第一个。宾奈公式中许多错误都源于读取了错误的分量，或从$\mathbf{u}_1$开始，而非从$\mathbf{u}_0$开始。
:::

::: pitfall pit:eig-floating-binet
在电脑上，@eq:eig-binet在$k$较大时会产生错误数字。双精度浮点数大约有16位有效数字，$\varphi^k$的舍入误差会随着$k$增大。在双精度下，四舍五入后的公式算出的值与精确递推直到$k = 70$都一致。之后第一个错误值取决于库如何计算$\varphi^k$：使用Python的幂函数时，它出现在$k = 71$；使用Go的幂函数时，它出现在$k = 76$。要获得精确值，应使用递推关系，或使用$F$的整数次幂。
:::

::: check chk:eig-recurrences
1. 将$a_{k+2} = 3a_{k+1} - 2a_k$写成$\mathbf{u}_{k+1} = A\mathbf{u}_k$，并求$A$的特征值。
2. 用$a_0 = 1$和$a_1 = 3$解第1题的递推关系。
3. 哪个特征值决定卢卡斯数列的增长：$L_{k+2} = L_{k+1} + L_k$，$L_0 = 2$，$L_1 = 1$？
:::
