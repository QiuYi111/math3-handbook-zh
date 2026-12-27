---
title: 整元素
---

以下始终设$A \subseteq B$是子环，因此$B$是一个$A$-代数。下面的一切也适用于环映射$\varphi : A \to B$，只需用$\varphi(A)$代替$A$。

::: definition def:intx-integral (整元素)
当$f(b) = 0$对某个首一多项式$f \in A[x]$成立时，称元素$b \in B$在$A$上是**整的**，也就是说，
$$ b^n + a_1 b^{n-1} + \dots + a_{n-1} b + a_n = 0 $$ {#eq:intx-integral-equation}
对某个$n \ge 1$和$a_1, \dots, a_n \in A$成立。我们也说$b$在$A$上是整的，并称@eq:intx-integral-equation为整性方程。
:::

::: lean def:intx-integral
:::

::: definition def:intx-integral-extension (整扩张)
当$B$中每个元素在$A$上都是整的时，称环$B$在$A$上是整的。此时称$A \subseteq B$为**整扩张**。当$B$在$\varphi(A)$上是整的时，称环映射$\varphi : A \to B$是整的。
:::

::: lean def:intx-integral-extension
:::

::: definition def:intx-finite-algebra (有限代数)
当$B$作为$A$-模是有限生成的时，称$A$-代数$B$是$A$上的**有限代数**。
:::

::: lean def:intx-finite-algebra
:::

我们也把有限生成的$A$-模称为有限$A$-模。

有些书用“模有限”代替“有限”，以强调它与有限型代数的区别；有限型代数是指作为环是有限生成的代数。环$k[x]$在$k$上是有限型的，由$x$生成，但它在$k$上不是有限代数。

每个$a \in A$都是整的，因为它是$x - a$的根。环$\mathbb{Z}[i]$在$\mathbb{Z}$上是整的，因为$i$是$x^2 + 1$的根，并且它是一个以$1, i$为基的有限代数。环$k[x, y]/(y^2 - x)$是$k[x]$上的有限代数，以$1, y$为基，且$y$是$T^2 - x$的根。在域$K$上，扩域中的元素是整的当且仅当它是代数的，因为我们可以把非零多项式除以它的首项系数。所以域的整扩张就是代数扩张。

$k[x, 1/x]$中的元素$1/x$在$k[x]$上不是整的。若把$b = 1/x$的方程@eq:intx-integral-equation乘以$x^{n-1}$，将得到
$$ \frac1x = -(a_1 + a_2 x + \dots + a_n x^{n-1}) \in k[x] , $$
这是错的。几何上，双曲线$xy = 1$位于直线上方，在$0$上方缺少一个点，如@fig:lclz-hyperbola所示。@sec:intx-going-up表明，在整扩张中没有点缺失。

## 行列式技巧

关于$b$的首一方程来自一个矩阵。下面的引理把生成元之间的线性关系转化为这样的方程。

::: lemma lem:intx-determinant-trick (行列式技巧)
设$M$是$A$-模，由$m_1, \dots, m_n$生成；设$I$是$A$的理想；设$\theta : M \to M$是$A$-线性的，且满足$\theta(M) \subseteq IM$。则存在$a_1, \dots, a_n \in I$，使得
$$ \theta^n + a_1 \theta^{n-1} + \dots + a_{n-1}\theta + a_n = 0 $$ {#eq:intx-determinant-trick}
作为映射$M \to M$。
:::

::: proof
由于$\theta(m_i) \in IM$，且$IM$是和$\sum_j c_j m_j$的集合，带有$c_j \in I$，我们可以将$\theta(m_i) = \sum_j p_{ij} m_j$表示为$p_{ij} \in I$。让$x$作用于$M$为$\theta$。由于$\theta$是$A$-线性的，这使得$M$成为交换环$A[x]$上的模。设$P = (p_{ij})$和$Q = x I_n - P$，一个$n \times n$阶的$A[x]$矩阵。关系表明，对每个$i$有$\sum_j Q_{ij} m_j = 0$。由A6可知，@prop:talg-adjugate，$\operatorname{adj}(Q) Q = \det(Q) I_n$，因此对每个$l$
$$ \det(Q)\, m_l = \sum_i \operatorname{adj}(Q)_{li} \sum_j Q_{ij} m_j = 0 . $$
所以$\det(Q)$在$M$上的作用为零。展开行列式得到$\det(Q) = x^n + a_1 x^{n-1} + \dots + a_n$，其中$a_l$是由$l$个$P$中元素构成的乘积之和。每个这样的乘积都属于$I$。把$x$换成$\theta$得到@eq:intx-determinant-trick。
:::

::: lean lem:intx-determinant-trick
:::

多项式$\det(xI_n - P)$是$P$的特征多项式。当$M = A^n$是以$m_1, \dots, m_n$为基的自由模时，对$I = A$的引理就是$P$的转置的凯莱-哈密顿定理（A6，@thm:talg-cayley-hamilton），其证明正是该定理背后的伴随矩阵论证。这个引理的要点是：$M$不必是自由的（@fig:intx-determinant-trick）。

::: figure fig:intx-determinant-trick {fig=a7-intx-determinant-trick width=0.9}
行列式技巧。$M$的生成元$m_1, \dots, m_n$满足矩阵方程$(\theta I_n - P)\,\mathbf{m} = 0$。用$\theta I_n - P$的伴随矩阵相乘，得到$\det(\theta I_n - P)\,\mathbf{m} = 0$，因此$P$的特征多项式在$\theta$处的值使$M$为零。
:::

例如，乘以$\omega$在$M = \mathbb{Z}[\omega]$上把生成元$1, \omega$分别送到$\omega = 0 \cdot 1 + 1 \cdot \omega$和$\omega^2 = -1 \cdot 1 + 1 \cdot \omega$。所以
$$ P = \begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}, \qquad \det(x I_2 - P) = x(x - 1) + 1 = x^2 - x + 1 , $$
该引理给出方程@eq:intx-omega。

## 整性与有限模

::: theorem thm:intx-integral-criteria (整元素与有限模)
设$A \subseteq B$和$b \in B$。下列条件等价。

1. 元素$b$在$A$上是整的。
2. 环$A[b]$是有限生成的$A$-模。
3. 环$A[b]$位于子环$C$中，该子环是$B$的一个有限生成$A$-模。
4. 存在一个$A[b]$-模$M$，它作为$A$-模是忠实且有限生成的。忠实是指：对$y \in A[b]$，$yM = 0$蕴含$y = 0$。
:::

::: proof
(1) 推出 (2)。由@eq:intx-integral-equation，$b^n$属于$A$-模$N = A + Ab + \dots + Ab^{n-1}$。若$b^t \in N$，则$b^{t+1} = b \cdot b^t$属于$bN \subseteq N + Ab^n \subseteq N$。因此$b$的每个幂都属于$N$，所以$A[b] = N$。

(2) 推出 (3)。取$C = A[b]$。

(3) 推出 (4)。取$M = C$。由于$A[b] \subseteq C$，它是$A[b]$-模。若$yC = 0$，则$y = y \cdot 1 = 0$。

(4) 推出 (1)。设$\theta : M \to M$为乘以$b$的映射，它是$A$-线性的，且满足$\theta(M) \subseteq M = AM$。对@lem:intx-determinant-trick取$I = A$，得到$a_1, \dots, a_n \in A$，其中$(b^n + a_1 b^{n-1} + \dots + a_n) M = 0$。由于$M$是忠实的，$b^n + a_1 b^{n-1} + \dots + a_n = 0$。
:::

::: lean thm:intx-integral-criteria
:::

第四部分最有用：它不用方程就能给出整性。下一个命题用第三部分说明整元素的和与积仍是整的。像@exr:intx-sqrt2-sqrt3所显示的那样，手算它们的方程很费力。

::: proposition prop:intx-tower (整元素构成一个环，以及塔形定理)
设$A \subseteq B \subseteq C$为环。

1. 若$B$是$A$上的有限代数，则$B$在$A$上是整的。
2. 若$b_1, \dots, b_n \in B$在$A$上是整的，则$A[b_1, \dots, b_n]$是$A$上的有限代数。
3. $B$中在$A$上为整的元素构成$B$的一个子环，且包含$A$。
4. 若$B$在$A$上是整的，且$C$在$B$上是整的，则$C$在$A$上是整的。
:::

::: proof
1. 对于 $b \in B$，取 @thm:intx-integral-criteria 第 3 部分中的 $C = B$。
2. 置入$A_l = A[b_1, \dots, b_l]$。元素$b_l$在$A$上是整的，因此在$A_{l-1}$上也是整的，且$A_l = A_{l-1}[b_l]$作为$A_{l-1}$-模由某些$y_1, \dots, y_s$生成。若$x_1, \dots, x_r$作为$A$-模生成$A_{l-1}$，则乘积$x_i y_j$作为$A$-模生成$A_l$。对$l$进行归纳，即可完成证明。
3. 设$b, c \in B$都是整的。由第2部分，$A[b, c]$是有限$A$-模，且包含$b + c$、$b - c$和$bc$。@thm:intx-integral-criteria的第3部分表明，这些元素都是整的。
4. 设$c \in C$，且$c^n + b_1 c^{n-1} + \dots + b_n = 0$，$b_i \in B$。由第2部分，$B' = A[b_1, \dots, b_n]$是有限$A$-模。元素$c$在$B'$上是整的，因此$B'[c]$是有限$B'$-模，并且如同第2部分那样，也是有限$A$-模。@thm:intx-integral-criteria的第3部分表明，$c$在$A$上是整的。
:::

::: lean prop:intx-tower
:::

第1部分和第2部分合起来说明：有限型代数恰好在其为整的时候才是有限的。对于$A = \mathbb{Z}$和$B = \mathbb{C}$，第3部分说明，在$\mathbb{Z}$上整的复数构成一个环。本章最后一节会回到这一点。

::: check chk:intx-integral
1. 对$\mathbb{Z}[i]$使用乘以$i$的行列式技巧，生成元为$1, i$。
2. 证明$\mathbb{Z}[\tfrac12]$是$\mathbb{Z}$上的有限型代数，但不是有限代数。
3. 设$b \in B$满足@eq:intx-integral-equation，且设$a \in A$。写出$ab$和$a + b$的次数为$n$的首一方程。
:::
