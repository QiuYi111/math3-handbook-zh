---
title: 不用分部积分法
---

## 没有弱形式的方程

考虑
$$ -\sum_{i,j=1}^n a_{ij}(x) \, \partial_{ij} u = f . $$ {#eq:eks-equation}
如果$a_{ij}$的导数有界，我们可以把它写成$-\operatorname{div}(A \nabla u) + b \cdot \nabla u = f$，其中$b_j = \sum_i \partial_i a_{ij}$，这时可以套用第三章的方法。如果$a_{ij}$只是可测的，就不存在这样的$b$。我们不能把导数从$u$移到测试函数上，因为那样导数也会落到$a_{ij}$上。所以@eq:eks-equation没有弱形式，$u$必须有二阶导数。

第七章的强解具有二阶导数：对某个$p$，它属于$W^{2,p}_{\mathrm{loc}}(U)$，且方程几乎处处成立。当$A$连续时，该章的估计对所有满足$1 < p < \infty$的$p$都成立。那么$p$的选择只是个人喜好吗？不是，@pit:ecz-discontinuous已经说明了原因。我们再用具体的数来看这个例子。

::: proposition prop:eks-nonuniqueness (两个解)
设 $n \ge 2$, $b > n - 2$, $\gamma = 1 - \frac{n-1}{1+b}$ 和
$$ A(x) = I + b \, \frac{x \otimes x}{|x|^2} \qquad (x \ne 0) . $$ {#eq:eks-radial-matrix}
于是$0 < \gamma < 1$，$A$在方向$x$上的特征值为$1 + b$，在所有与$x$正交的方向上的特征值为$1$。函数$u(x) = |x|^\gamma - 1$在$B_1$内除$0$外处处满足$A : D^2 u = 0$，在$\partial B_1$上满足$u = 0$。它属于$W^{2,p}(B_1)$当且仅当$p < \frac{n}{2 - \gamma}$。
:::

$|x|^\gamma$的二阶导数沿射线方向为$\gamma (\gamma - 1) |x|^{\gamma - 2}$，垂直于射线方向为$\gamma |x|^{\gamma - 2}$。所以$A : D^2 u = \gamma \, |x|^{\gamma - 2} \big( (1 + b)(\gamma - 1) + n - 1 \big)$对一切$\gamma$成立，而括号内的值为$0$。其余步骤的验证见@exr:eks-nonuniqueness。

::: pitfall pit:eks-almost-everywhere (几乎处处成立的方程并不足够)
对$1 \le p < \frac{n}{2-\gamma}$，$B_1$中的 Dirichlet 问题$A : D^2 u = 0$（边界条件为在$\partial B_1$上$u = 0$）在$W^{2,p}(B_1)$中有两个解，且$|x|^\gamma - 1$的所有倍数也都是解。系数有界，并且只在一个点跳跃。函数$u$在$\bar B_1$上连续。它甚至在内部有严格极小值，所以对它不成立最大值原理。
:::

::: example ex:eks-numbers (三维空间中的数字)
设 $n = 3$。对于 $b = 4$，我们得到 $\gamma = 1 - \frac25 = 0.6$，且 $u = |x|^{0.6} - 1$ 恰好在 $W^{2,p}(B_1)$ 中当且仅当 $p < \frac{3}{1.4} = 2.1429$。对于 $b = 9$，数值是 $\gamma = 0.8$ 和 $p < 2.5$，而对于 $b = 2$，它们是 $\gamma = \frac13$ 和 $p < 1.8$。一般情况下，极限是 $\frac{3(1+b)}{3+b}$。它随 $b$ 增大而增大，并始终低于 $3$（@fig:eks-exponent）。
:::

::: figure fig:eks-exponent {fig=n11-eks-exponent width=0.8}
$n = 3$维中@prop:eks-nonuniqueness关于$b$的上限$\frac{n}{2 - \gamma} = \frac{3(1+b)}{3+b}$。在曲线下方阴影区域内取$p$时，函数$|x|^\gamma - 1$是$W^{2,p}(B_1)$中的第二个解。虚线为$p = n$。
:::

## 指数 $n$

由于$\gamma < 1$，极限$\frac{n}{2 - \gamma}$始终小于$n$，且当$b \to \infty$时趋近于$n$。因此，对每一个$p < n$，都存在一个矩阵，使得在$W^{2,p}$中解的唯一性失效。该例子并未涉及$p = n$。事实上，对于每一个有界可测函数$A$（@cor:eks-uniqueness），唯一性均成立。所以$n$是一个精确的极限：当$p \ge n$时解是唯一的，而当$p < n$时解可能不唯一。

$n$是从哪里来的？$D^2 u$的行列式是$n$个二阶导数乘积的和，所以当$u \in W^{2,n}$时可积。而行列式又是一个体积：它表示映射$x \mapsto \nabla u(x)$把空间拉伸了多少。下一节将用到这一点。

在维度$n = 1$中没有例子。方程是$-a u'' = f$，它等同于$-u'' = f / a$。椭圆性使得除以$a$是安全的。

::: check chk:eks-opening
1. 设 $n = 2$。当 $b$ 为何值时，@prop:eks-nonuniqueness 给出第二个解？若 $b = 1$，则 $p$ 的极限是多少？
2. 为什么@cor:emx-comparison与@prop:eks-nonuniqueness不矛盾？
3. 对于哪些$b$，适当选取$A(0)$后，矩阵@eq:eks-radial-matrix在$0$处连续？
:::
