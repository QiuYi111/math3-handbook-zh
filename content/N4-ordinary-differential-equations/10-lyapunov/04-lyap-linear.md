---
title: 线性系统与李雅普诺夫方程
---

取$\mathbf{x}' = A\mathbf{x}$，其中
$$ A = \begin{pmatrix} 0 & 1 \\ -2 & -3 \end{pmatrix} , $$
其特征值为$-1$和$-2$。每一个解都趋向于$\mathbf{0}$，因此应存在一个李雅普诺夫函数。首次尝试是$V = \lVert \mathbf{x} \rVert^2$，其为$\dot V = 2 \mathbf{x} \cdot A\mathbf{x} = -2 x_1 x_2 - 6 x_2^2$。在$\mathbf{x} = (1, -0.2)$处，该表达式为$0.16 > 0$：经过该点的解会暂时远离$\mathbf{0}$。因此，欧几里得范数不是一个李雅普诺夫函数，我们需要一个符合$A$的二次型。本节说明，当$A$的所有特征值的实部为负时，这样的二次型就存在，并展示如何计算它。

## 李雅普诺夫方程

设$P$为一个实对称矩阵且$V(\mathbf{x}) = \mathbf{x}^{\mathsf T} P \mathbf{x}$。在$\mathbf{x}' = A\mathbf{x}$的解上，
$$ \dot V(\mathbf{x}) = (A\mathbf{x})^{\mathsf T} P \mathbf{x} + \mathbf{x}^{\mathsf T} P A \mathbf{x} = \mathbf{x}^{\mathsf T} \big( A^{\mathsf T} P + P A \big) \mathbf{x} . $$
所以，当$P$正定且$A^{\mathsf T} P + PA$负定时，$V$在$\mathbb{R}^n$上是$\mathbf{0}$处的严格李雅普诺夫函数。这引导我们预先指定右端项。对对称的$n \times n$矩阵$Q$，线性方程
$$ A^{\mathsf T} P + P A = -Q $$ {#eq:lyap-equation}
该方程中未知矩阵为$P$，它就是$A$和$Q$的**李雅普诺夫方程**。若$P$满足它，那么$P^{\mathsf T}$也满足它，因为$Q$是对称的。

::: example ex:lyap-equation-2x2 (手算求解)
对于上面的矩阵$A$和$Q = I$，写出$P = \begin{pmatrix} a & b \\ b & c \end{pmatrix}$。然后
$$ A^{\mathsf T} P = \begin{pmatrix} -2b & -2c \\ a - 3b & b - 3c \end{pmatrix} , $$
且$PA$为其转置。@eq:lyap-equation对角线及其上方三个元素为：
$$ -4b = -1 , \qquad a - 3b - 2c = 0 , \qquad 2b - 6c = -1 . $$
所以$b = \frac14$，$c = \frac14$，$a = \frac54$。前主子式$\frac54$和$\frac54 \cdot \frac14 - \frac1{16} = \frac14$为正，因此由@thm:positive-definite-tests可知$P$正定。@fig:lyap-quadratic的左图显示了椭圆$\mathbf{x}^{\mathsf T} P \mathbf{x} = c$，轨道向内穿过这些椭圆。
:::

::: theorem thm:lyap-equation (李雅普诺夫方程)
设$A$为一个实$n \times n$矩阵。下列条件等价。

1. $A$的每一个特征值都有负实部。
2. 对每个对称正定矩阵$Q$，方程@eq:lyap-equation恰有一个解$P$，且$P$是对称正定的。
3. 存在某个对称正定矩阵$Q$，使方程@eq:lyap-equation有一个对称正完全解$P$。

当它们成立时，解是
$$ P = \int_0^\infty e^{tA^{\mathsf T}} Q \, e^{tA} \, dt . $$ {#eq:lyap-integral}
:::

::: proof
思路：在 1 下，积分收敛并满足该方程；反之，用特征向量可将方程化为关于其特征值的符号条件。

从 1 到 2。选取$\alpha > 0$，使$A$的每个特征值的实部都小于$-\alpha$。矩阵$B = A + \alpha I$的特征值为$\lambda + \alpha$，它们都有负实部，因此由@cor:jor-stability可知，当$t \to \infty$时$e^{tB} \to 0$。定义在$[0, \infty)$上的连续函数若趋于$0$，则有界，因此对所有$t \ge 0$都有$\lVert e^{tB} \rVert \le M$。由于$A$和$\alpha I$可交换，由@lem:lsys-exp-commute得$e^{tA} = e^{-\alpha t} e^{tB}$，并且有$\lVert e^{tA} \rVert \le M e^{-\alpha t}$。同样的界对$e^{tA^{\mathsf T}} = (e^{tA})^{\mathsf T}$也成立。因此@eq:lyap-integral的被积函数被$M^2 \lVert Q \rVert e^{-2\alpha t}$所界，积分收敛。

矩阵$P$是对称的，因为被积函数是对称的。对$\mathbf{x} \ne \mathbf{0}$，
$$ \mathbf{x}^{\mathsf T} P \mathbf{x} = \int_0^\infty (e^{tA}\mathbf{x})^{\mathsf T} Q (e^{tA}\mathbf{x}) \, dt > 0 , $$
因为被积函数连续、从不为负，且在$t = 0$处为正。所以$P$正定。由@prop:lsys-exp-derivative和乘积求导法则，
$$ \frac{d}{dt} \Big( e^{tA^{\mathsf T}} Q e^{tA} \Big) = A^{\mathsf T} \big( e^{tA^{\mathsf T}} Q e^{tA} \big) + \big( e^{tA^{\mathsf T}} Q e^{tA} \big) A . $$
从$0$积分到$T$，并令$T \to \infty$。左边得到$e^{TA^{\mathsf T}} Q e^{TA} - Q \to -Q$，右边得到$A^{\mathsf T} P + PA$。所以$P$满足@eq:lyap-equation。

为证唯一性，设$X$满足$A^{\mathsf T} X + XA = 0$。则$\frac{d}{dt} \big( e^{tA^{\mathsf T}} X e^{tA} \big) = e^{tA^{\mathsf T}} (A^{\mathsf T} X + XA) e^{tA} = 0$，所以对所有$t$都有$e^{tA^{\mathsf T}} X e^{tA} = X$。左边趋于$0$，因此$X = 0$。@eq:lyap-equation的两个解之差就是这样的一个$X$。

从 2 到 3。取$Q = I$。

从 3 到 1。设$\lambda \in \mathbb{C}$是$A$的特征值，对应特征向量$\mathbf{v} \in \mathbb{C}^n$，并记$\mathbf{v}^* = \overline{\mathbf{v}}^{\mathsf T}$。由于$A$是实的，$\mathbf{v}^* A^{\mathsf T} = (A\mathbf{v})^* = \overline{\lambda} \mathbf{v}^*$成立。将@eq:lyap-equation左乘$\mathbf{v}^*$，右乘$\mathbf{v}$：
$$ (\overline{\lambda} + \lambda) \, \mathbf{v}^* P \mathbf{v} = -\mathbf{v}^* Q \mathbf{v} . $$
当$\mathbf{v} = \mathbf{a} + i\mathbf{b}$中$\mathbf{a}$和$\mathbf{b}$为实数时，实的对称矩阵$P$给出$\mathbf{v}^* P \mathbf{v} = \mathbf{a}^{\mathsf T} P \mathbf{a} + \mathbf{b}^{\mathsf T} P \mathbf{b}$，其值为正，因为$\mathbf{v} \ne \mathbf{0}$。对$Q$也一样成立。因此$2 \operatorname{Re} \lambda = -\mathbf{v}^* Q \mathbf{v} / \mathbf{v}^* P \mathbf{v} < 0$。
:::

从 3 到 1 这一步说明的更多：只要有一个正定矩阵$P$使$A^{\mathsf T} P + PA$负定，就足以证明所有特征值都在左半平面，而无需计算它们。对于含有正实部特征值的矩阵，该方程仍可能有解，但解不是正定的。对鞍点$A = \operatorname{diag}(2, -1)$和$Q = I$，解为$P = \operatorname{diag}(-\frac14, \frac12)$。对中心点，解不唯一：当$A$的特征值为$\pm i\omega$时，方程@eq:lyap-equation的左边对某些$P \ne 0$为零（@exr:lyap-sylvester）。

## 再次线性化

李雅普诺夫方程给出了第九章关于吸引平衡点定理的另一种证明，并给出显式的李雅普诺夫函数。用$\lVert P \rVert$表示算子范数。

::: corollary cor:lyap-linearization (一个来自线性化的二次李雅普诺夫函数) {lean="none: this library has only the identity for the linear case, not the stability of the nonlinear system"}
设$\mathbf{f}$在开集$W \subseteq \mathbb{R}^n$上属于类$C^1$，设$\mathbf{p} \in W$为一个平衡点，并假设$A = D\mathbf{f}(\mathbf{p})$的所有特征值的实部均为负。设$P$满足方程$A^{\mathsf T} P + PA = -I$。则$V(\mathbf{x}) = (\mathbf{x} - \mathbf{p})^{\mathsf T} P (\mathbf{x} - \mathbf{p})$是$\mathbf{f}$在以$\mathbf{p}$为球心的某个球$B_\rho$上的严格李雅普诺夫函数，且$\mathbf{p}$是渐近稳定的。
:::

::: proof
由@thm:lyap-equation可知，$P$是对称正定矩阵，因此$V$在整个$\mathbb{R}^n$上满足@def:lyap-function的条件1。写出$\mathbf{y} = \mathbf{x} - \mathbf{p}$和$\mathbf{f}(\mathbf{x}) = A\mathbf{y} + \mathbf{g}(\mathbf{x})$。由于$\mathbf{f}(\mathbf{p}) = \mathbf{0}$，
$$ \mathbf{g}(\mathbf{x}) = \int_0^1 \big( D\mathbf{f}(\mathbf{p} + s\mathbf{y}) - A \big) \mathbf{y} \, ds , $$
所以对$\lVert \mathbf{y} \rVert \le r$以及每个满足$\overline{B}_r \subseteq W$的$r > 0$，都有$\lVert \mathbf{g}(\mathbf{x}) \rVert \le \omega(r) \lVert \mathbf{y} \rVert$成立。其中$\omega(r)$是$\lVert D\mathbf{f}(\mathbf{z}) - A \rVert$在$\overline{B}_r$上的最大值。由于$D\mathbf{f}$连续，当$r \to 0$时，$\omega(r) \to 0$。现在$\nabla V(\mathbf{x}) = 2P\mathbf{y}$，且
$$ \dot V(\mathbf{x}) = 2 \mathbf{y}^{\mathsf T} P A \mathbf{y} + 2 \mathbf{y}^{\mathsf T} P \mathbf{g}(\mathbf{x}) = -\lVert \mathbf{y} \rVert^2 + 2 \mathbf{y}^{\mathsf T} P \mathbf{g}(\mathbf{x}) \le \big( -1 + 2 \lVert P \rVert \omega(r) \big) \lVert \mathbf{y} \rVert^2 , $$
其中$2 \mathbf{y}^{\mathsf T} P A \mathbf{y} = \mathbf{y}^{\mathsf T} (A^{\mathsf T} P + PA) \mathbf{y}$。选取$\rho > 0$，使$\overline{B}_\rho \subseteq W$且$\omega(\rho) < 1 / (4 \lVert P \rVert)$。则在$B_\rho$去掉$\mathbf{p}$的集合上$\dot V \le -\frac12 \lVert \mathbf{y} \rVert^2 < 0$，且@thm:lyap-asymptotic适用。
:::

这个推论比第9章的定理给出了更多信息：它给出了衰减速率（@exr:lyap-exponential），并且结合@prop:lyap-sublevel，还给出了吸引域中的一个区域。

::: example ex:lyap-pendulum-quadratic (阻尼摆)
对于$x_1' = x_2$，$x_2' = -\sin x_1 - \frac12 x_2$在$\mathbf{0}$处线性化后的矩阵为$A = \begin{pmatrix} 0 & 1 \\ -1 & -\frac12 \end{pmatrix}$，其特征值为$(-1 \pm i\sqrt{15})/4$。用@ex:lyap-equation-2x2的方法可得
$$ P = \begin{pmatrix} 9/4 & 1/2 \\ 1/2 & 2 \end{pmatrix} . $$
$V = \mathbf{x}^{\mathsf T} P \mathbf{x}$沿非线性向量场的导数为$2 \mathbf{x}^{\mathsf T} P \mathbf{f}(\mathbf{x})$。程序发现，当$0 < c < c_1 \approx 9.28$时，该导数在椭圆$V = c$上为负，并在椭圆$V = c_1$上的某一点为零。由@prop:lyap-sublevel和$U = \{ V < c_1 \}$可知，每个满足$c < c_1$的闭椭圆$V \le c$都位于$\mathbf{0}$的吸引域内。@fig:lyap-quadratic的右图展示了这一点。程序采样了$2000$个等值线和$720$个角度，因此这只是计算，不是证明。@exr:lyap-pendulum-level要求对更小的$c$给出证明。
:::

::: figure fig:lyap-quadratic {fig=n4-lyap-quadratic width=1.0}
由@eq:lyap-equation（取$Q = I$）得到的二次李雅普诺夫函数。左图：$A = \begin{pmatrix} 0 & 1 \\ -2 & -3 \end{pmatrix}$以及当$c = 0.25$、$0.5$、$1$和$1.5$时的椭圆$\mathbf{x}^{\mathsf T} P \mathbf{x} = c$，$\mathbf{x}' = A\mathbf{x}$的轨线从外向内穿过这些椭圆。右图：阻尼摆@ex:lyap-pendulum-quadratic。其$\dot V$在当$c < c_1 \approx 9.28$时的椭圆上为负，并在椭圆$c = c_1$（标出的点）上为零。
:::

## 用程序解方程

方程@eq:lyap-equation关于$P$的$n^2$个元素是线性的。其第$(i, j)$个元素的方程为
$$ \sum_{k=1}^n \big( a_{ki} \, p_{kj} + p_{ik} \, a_{kj} \big) = -q_{ij} . $$
对于$n = 2$或$n = 3$，这是一个$4$或$9$方程组，可由高斯消元法求解。

::: algorithm alg:lyap-solve (将李雅普诺夫方程写成线性方程组)
1. 输入：一个实$n \times n$矩阵$A$和一个对称的$n \times n$矩阵$Q$
2. 将未知数$p_{kj}$编号为$kn + j$，其中$k, j = 0$到$n - 1$
3. 对每一对$(i, j)$，把第$(i, j)$个元素的方程写成$n^2 \times (n^2 + 1)$矩阵的第$in + j$行。对每个$k$，在第$kn + j$列加上$a_{ki}$，在第$in + k$列加上$a_{kj}$，并在最后一列填入$-q_{ij}$
4. 用高斯消元法配合部分主元法求解；若某个主元小于$10^{-12}$倍的最大系数，则报告该方程无唯一解。
5. 返回 $P$，其元素为 $(p_{ij} + p_{ji})/2$
6. 用 Cholesky 分解（@thm:cholesky）检验$P$是否为正定矩阵：该分解存在且主元为正，当且仅当$P$为正定矩阵
:::

Go 包`lyapunov`把第2步到第5步实现为`Solve`，把第6步实现为`PosDef`。第2步和第3步就是下面这几行。

```go file=examples/N4/lyapunov/lyapunov.go region=lyap-solve
m := n * n
M := make([][]float64, m)
for i := 0; i < n; i++ {
    for j := 0; j < n; j++ {
        // equation (i, j): sum_k A[k][i] P[k][j] + P[i][k] A[k][j] = -Q[i][j]
        row := make([]float64, m+1)
        for k := 0; k < n; k++ {
            row[k*n+j] += A[k][i]
            row[i*n+k] += A[k][j]
        }
        row[m] = -Q[i][j]
        M[i*n+j] = row
    }
}
```

测试将`Solve`与@ex:lyap-equation-2x2以及@ex:lyap-pendulum-quadratic中的摆进行比较。测试还使用矩阵$\begin{pmatrix} -1 & 2 & 0 \\ 0 & -1 & 2 \\ 0 & 0 & -1 \end{pmatrix}$，它的解为$P = \begin{pmatrix} \frac12 & \frac12 & \frac12 \\ \frac12 & \frac32 & 2 \\ \frac12 & 2 & \frac92 \end{pmatrix}$，残差小于$10^{-12}$。对于鞍点$\operatorname{diag}(2, -1)$，测试检查$P$是否不正定；对于特征值为$\pm i$的中心，测试检查该方法是否报告方程组奇异。

::: check chk:lyap-linear
1. 解 $A^{\mathsf T} P + PA = -I$得 $A = \operatorname{diag}(-1, -3)$。
2. 对于哪些实数$a$，$A = \begin{pmatrix} a & 1 \\ 0 & -1 \end{pmatrix}$能给出$A^{\mathsf T} P + PA = -I$的正定解？
3. 当@eq:lyap-equation有唯一解时，它的解为什么是对称的？
:::
