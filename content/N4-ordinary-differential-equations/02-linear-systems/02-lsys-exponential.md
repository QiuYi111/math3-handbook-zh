---
title: 指数函数解这个方程组
---

A1 用级数$e^A = \sum_{k \ge 0} A^k/k!$（@def:matrix-exponential）定义了方阵的指数，并在@thm:linear-ode中证明了$e^{tA}\mathbf{x}_0$是满足$\mathbf{x}(0) = \mathbf{x}_0$的$\mathbf{x}' = A\mathbf{x}$的唯一解。该证明利用了逐项收敛和幂级数的导数。本节用范数重新给出该证明。范数使估计变得简短，并且同样的估计在第4章和第5章中会再次出现。

## 算子范数下的收敛性

我们给$\mathbb{R}^n$赋予欧几里得范数，给$n \times n$矩阵赋予$\lVert A \rVert$的算子范数@def:operator-norm。由@prop:rn-operator-norm-rules$\lVert AB \rVert \le \lVert A \rVert \lVert B \rVert$，所以$\lVert A^k \rVert \le \lVert A \rVert^k$对每个$k$成立。然后
$$ \sum_{k = 0}^{\infty} \Big\lVert \frac{A^k}{k!} \Big\rVert \le \sum_{k = 0}^{\infty} \frac{\lVert A \rVert^k}{k!} = e^{\lVert A \rVert} , $$
所以$e^A$的级数绝对收敛。$n \times n$矩阵的空间是有限维的，因此在任何一种范数下都完备；由@thm:nsp-absolute-series可知级数收敛，且
$$ \lVert e^A \rVert \le e^{\lVert A \rVert} . $$ {#eq:lsys-exp-bound}
矩阵序列在算子范数下收敛，当且仅当它按分量收敛，所以这里的矩阵就是A1中的矩阵。

::: lemma lem:lsys-exp-commute (和的指数)
如果 $AB = BA$，那么 $e^{A + B} = e^A e^B$。
:::

::: proof
因为$A$和$B$可交换，二项式公式成立：$(A + B)^k = \sum_{j = 0}^{k} \binom{k}{j} A^j B^{k - j}$。所以
$$ \frac{(A + B)^k}{k!} = \sum_{j = 0}^{k} \frac{A^j}{j!} \cdot \frac{B^{k - j}}{(k - j)!} , $$
而$\sum_k (A + B)^k/k!$是级数$\sum_j A^j/j!$和$\sum_m B^m/m!$的柯西乘积。这两个级数都绝对收敛。@thm:cauchy-product的证明对矩阵的绝对收敛级数同样适用：只需用范数代替绝对值，用$\lVert XY \rVert \le \lVert X \rVert \lVert Y \rVert$代替$|xy| = |x||y|$。因此柯西乘积收敛到两个和的乘积，即$e^A e^B$。
:::

::: lean lem:lsys-exp-commute
:::

对每个$s$和$t$，矩阵$sA$和$tA$可交换，因此由引理得到
$$ e^{(s + t)A} = e^{sA} e^{tA}, \qquad e^{tA} e^{-tA} = e^{0} = I . $$ {#eq:lsys-group}
所以每个$e^{tA}$都可逆，其逆为$e^{-tA}$。映射族$t \mapsto e^{tA}$把时间相加变成矩阵相乘，就像$e^{ta}$对数的情形一样。@pit:dyn-exp-sum表明，去掉$AB = BA$，引理就不成立。

## 导数

::: proposition prop:lsys-exp-derivative ($e^{tA}$的导数)
对每个实$n \times n$矩阵$A$，函数$t \mapsto e^{tA}$在$\mathbb{R}$上可微，并且
$$ \frac{d}{dt} e^{tA} = A e^{tA} = e^{tA} A . $$
:::

::: proof
$e^{hA}$的级数给出
$$ \Big\lVert e^{hA} - I - hA \Big\rVert \le \sum_{k = 2}^{\infty} \frac{|h|^k \lVert A \rVert^k}{k!} \le \frac{(|h| \lVert A \rVert)^2}{2} e^{|h| \lVert A \rVert} , $$
因为对$k \ge 2$有$1/k! \le 1/(2 \cdot (k - 2)!)$。除以$|h|$：当$h \to 0$时，商$(e^{hA} - I)/h$趋于$A$。由@eq:lsys-group，
$$ \frac{e^{(t + h)A} - e^{tA}}{h} = e^{tA} \, \frac{e^{hA} - I}{h} = \frac{e^{hA} - I}{h} \, e^{tA} , $$
右边趋于$e^{tA}A$和$Ae^{tA}$。乘以固定的矩阵$e^{tA}$是连续的，因此极限存在且相等。
:::

::: lean prop:lsys-exp-derivative
:::

## 存在性与唯一性

::: theorem thm:lsys-exp-solution ($\mathbf{x}' = A\mathbf{x}$的解)
设$A$为实$n \times n$矩阵，$t_0 \in \mathbb{R}$，$\mathbf{x}_0 \in \mathbb{R}^n$。函数
$$ \mathbf{x}(t) = e^{(t - t_0)A} \mathbf{x}_0 $$ {#eq:lsys-exp-solution}
在$\mathbb{R}$上满足$\mathbf{x}' = A\mathbf{x}$和$\mathbf{x}(t_0) = \mathbf{x}_0$。在每个包含$t_0$的区间$J$上，它是具有此初值的唯一解。
:::

::: proof
由@prop:lsys-exp-derivative和链式法则，$\mathbf{x}'(t) = Ae^{(t - t_0)A}\mathbf{x}_0 = A\mathbf{x}(t)$，且$\mathbf{x}(t_0) = I\mathbf{x}_0 = \mathbf{x}_0$。

设$\mathbf{y}$在$J$上满足$\mathbf{y}(t_0) = \mathbf{x}_0$，并令$\mathbf{z}(t) = e^{-(t - t_0)A}\mathbf{y}(t)$。矩阵函数与向量函数的乘积法则成立，因子顺序保持不变，因为每个分量都是实函数乘积的和。因此
$$ \mathbf{z}'(t) = -Ae^{-(t - t_0)A}\mathbf{y}(t) + e^{-(t - t_0)A}A\mathbf{y}(t) = \mathbf{0} , $$
因为$A$与$e^{-(t - t_0)A}$可交换。$\mathbf{z}$的每个分量在区间$J$上的导数为$0$，所以$\mathbf{z}$是常数，$\mathbf{z}(t) = \mathbf{z}(t_0) = \mathbf{x}_0$。乘以$e^{(t - t_0)A}$：$\mathbf{y}(t) = \mathbf{x}(t)$。
:::

::: lean thm:lsys-exp-solution
:::

证明并不需要皮卡-林德罗夫定理或利普希茨常数，它甚至比该定理给出更多内容：解对所有 $t$都存在。非线性系统可能在有限时间内失去其解，例如 $y' = y^2$所示，第三章研究这种情况何时发生。线性系统则不会：由 @eq:lsys-exp-bound、$\lVert \mathbf{x}(t) \rVert \le e^{|t - t_0| \lVert A \rVert} \lVert \mathbf{x}_0 \rVert$可知，解的增长至多呈指数型。

::: corollary cor:lsys-solution-space (解的空间)
$\mathbf{x}' = A\mathbf{x}$在$\mathbb{R}$上的解构成一个$n$维向量空间。对每个$t_0$，把解$\mathbf{x}$映到它的值$\mathbf{x}(t_0)$的映射，是到$\mathbb{R}^n$的同构。
:::

::: proof
这个映射是线性的。由@thm:lsys-exp-solution可知它是满射，因为$e^{(t - t_0)A}\mathbf{x}_0$的值是$\mathbf{x}_0$；它也是单射，因为在$t_0$处取值为$\mathbf{0}$的解是零解。
:::

$e^{tA}$的列是满足$t = 0$处初始值$\mathbf{e}_1, \dots, \mathbf{e}_n$的解。它们构成解空间的一组基，且$e^{tA}$是满足$X(0) = I$的矩阵方程$X' = AX$的解。由该定理逐列应用可知，任何其他矩阵$X(t)$，只要其各列是$n$个线性无关的解，就满足$X(t) = e^{tA}X(0)$。第五章将这样的矩阵称为基本矩阵，并用于变系数系统。

由@prop:jor-det-exp，得$\det e^{tA} = e^{t \operatorname{tr} A}$。映射$\mathbf{x}_0 \mapsto e^{tA}\mathbf{x}_0$将时刻$0$的解映射到时刻$t$的解，并将所有体积乘以$e^{t \operatorname{tr} A}$。迹为$0$的系统保持体积。第四章证明了非线性系统也具有这一性质，其中场的散度取代了迹。

::: pitfall pit:lsys-variable-coefficients
对于单个方程$x' = a(t)x$，解为$e^{\int_0^t a} x_0$。对于含变矩阵的方程组，类似公式$e^{B(t)}\mathbf{x}_0$在$B(t) = \int_0^t A(s) \, ds$下一般不成立。取$A(t) = \begin{bmatrix} 1 & t \\ 0 & 0 \end{bmatrix}$和$\mathbf{x}_0 = (0, 1)$。该方程组为$x_1' = x_1 + t x_2$、$x_2' = 0$，解为$x_2 = 1$和$x_1 = e^t - 1 - t$。这里$B(t) = \begin{bmatrix} t & t^2/2 \\ 0 & 0 \end{bmatrix}$满足$B^2 = tB$，因此$e^{B(t)} = I + \frac{e^t - 1}{t} B(t)$，它在$\mathbf{x}_0$处的第一个分量为$t(e^t - 1)/2$。在$t = 1$处，这两个解的的第一个分量分别为$0.718$和$0.859$。该公式失效是因为$A(t)$和$B(t)$不可交换。第五章讨论变系数情形。
:::

::: check chk:lsys-exponential
1. 计算$e^{tA}$，其中$A = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$，可由级数求出，并验证$\frac{d}{dt}e^{tA} = Ae^{tA}$。
2. 证明$\lVert e^{tA}\mathbf{x}_0 \rVert \ge e^{-|t| \lVert A \rVert} \lVert \mathbf{x}_0 \rVert$。方程$\mathbf{x}' = A\mathbf{x}$的非零解是否可能到达$\mathbf{0}$？
3. 如果 $\operatorname{tr} A = 0$，那么 $\det e^{tA}$是什么？
:::
