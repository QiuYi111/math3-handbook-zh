---
title: Farkas引理与择一定理
---

线性方程组$Ax = b$要么有解，要么存在向量$y$满足$A^{\mathsf T} y = 0$和$b^{\mathsf T} y \ne 0$：这是方程的线性组合，可写成$0 = c$的形式，其中$c \ne 0$。这就是 A1 的陈述：$b$属于列空间，当且仅当它与$A^{\mathsf T}$的零空间正交。Farkas引理就是加上条件$x \ge 0$时的同一陈述。证明是把@thm:cvxs-separation的分离定理应用于由列向量生成的锥。

## Farkas引理

::: theorem thm:cvxs-farkas (Farkas引理) {lean="none: Mathlib has no matrix form of the Farkas lemma and no proof that a finitely generated cone is closed"}
设$A$为一个$m \times k$矩阵，且$b \in \mathbb{R}^m$。以下两个方程组中，恰好有一个有解。

1. $Ax = b$和$x \ge 0$，其中$x \in \mathbb{R}^k$。
2. $A^{\mathsf T} y \ge 0$和$b^{\mathsf T} y < 0$，其中$y \in \mathbb{R}^m$。
:::

::: proof
两个系统不能都有解：若$x$解第一个系统，$y$解第二个系统，则
$$ 0 \le (A^{\mathsf T} y)^{\mathsf T} x = y^{\mathsf T} A x = y^{\mathsf T} b < 0 , $$
因为$A^{\mathsf T} y \ge 0$且$x \ge 0$。现在设第一个系统无解。则$b$不在$A$的列向量生成的锥$K = \{ Ax : x \ge 0 \}$中。这个锥是凸的，且由@prop:cvxs-cone-closed知其是闭的。令$p = P_K(b)$，$y = p - b \ne 0$。由@lem:cvxs-cone-projection，对所有$z \in K$有$\langle y, z \rangle \ge 0$，且$\langle y, p \rangle = 0$。取$z = a_i$为$A$的列，可得$A^{\mathsf T} y \ge 0$。且$b^{\mathsf T} y = \langle p - y, y \rangle = 0 - \lVert y \rVert^2 < 0$。
:::

这就是**Farkas引理**[@farkas1902]。这类命题说两个系统中恰有一个有解，称为**择一定理**。它的价值在于给出证明。要说明$Ax = b$、$x \ge 0$有解，只需给出一个解$x$。要说明它无解，只需给出第二个系统的一个向量$y$；任何人做几次乘法就能验证两个条件$A^{\mathsf T} y \ge 0$和$b^{\mathsf T} y < 0$。从不需要搜索所有$x$。

在锥的语言中，@eq:cvxs-dual-finite表示$A^{\mathsf T} y \ge 0$意味着$y \in K^*$。因此，这个引理说：要么$b \in K$，要么某个$y \in K^*$具有$\langle y, b \rangle < 0$。过原点的超平面$\{ z : \langle y, z \rangle = 0 \}$一侧是锥，另一侧是$b$严格地分布在。@fig:cvxs-farkas展示了两种情形。

::: figure fig:cvxs-farkas {fig=c4-cvxs-farkas width=0.95}
@thm:cvxs-farkas 对于列 $a_1 = (1, 0)$、$a_2 = (1, 1)$ 和 $a_3 = (0, 1)$ 的两种情况，其锥为象限。 (a) $b = (2, 3)$ 位于锥内，$Ax = b$ 的解为 $x = (0, 2, 1) \ge 0$。 (b) $b = (1, -1)$ 位于锥外。其在锥上的投影为 $p = (1, 0)$，$y = p - b = (0, 1)$ 是证书：$A^{\mathsf T} y = (0, 1, 1) \ge 0$ 和 $\langle b, y \rangle = -1 < 0$。直线 $\langle y, z \rangle = 0$ 将 $b$ 与锥分开。
:::

例：设矩阵$A$的列向量为$(1, 0)$、$(1, 1)$和$(0, 1)$，它们生成象限$\mathbb{R}^2_+$。当$b = (2, 3)$时，第一个系统有解$x = (0, 2, 1)$，还有许多其他解。当$b = (1, -1)$时，它无解，因为锥中每个点的第二个坐标都非负。证书是$y = (0, 1)$：$A^{\mathsf T} y = (0, 1, 1) \ge 0$和$b^{\mathsf T} y = -1 < 0$。

证明通过将$b$投影到列向量构成的锥上，得到证书。该投影是一个满足条件$x \ge 0$的最小二乘问题：
$$ \text{minimize } \lVert Ax - b \rVert \quad \text{subject to } x \ge 0 . $$ {#eq:cvxs-nnls}
由@lem:cvxs-cone-projection，当$w \ge 0$满足$z = Aw$时，点$x \ge 0$恰好是@eq:cvxs-nnls的解，当且仅当残差$r = b - Ax$满足$A^{\mathsf T} r \le 0$和$x^{\mathsf T} A^{\mathsf T} r = 0$。最后这个和的每一项$x_j (A^{\mathsf T} r)_j$都是$\le 0$，所以每一项都为 0：满足$x_j > 0$的列，有$(A^{\mathsf T} r)_j = 0$。C. 劳森和 R. 汉森的方法维护一个正在使用的列集合$P$。它加入$(A^{\mathsf T} r)_j > 0$最大的列$j$，也就是使$\lVert Ax - b \rVert$下降最快的方向[@lawson1974]。然后它在$P$的列上求解最小二乘问题；当某个权重将变为负数时，就退回$x \ge 0$的边界。

::: algorithm alg:cvxs-nnls-cone (用非负最小二乘法求沿有限生成锥的投影) {lean="none: the routine is an iterative method on floating point numbers, and Mathlib has no specification for its output"}
1. $x \leftarrow 0$, $P \leftarrow \emptyset$
2. 循环
3. | $r \leftarrow b - Ax$, $w \leftarrow A^{\mathsf T} r$
4. | 若对所有$j \notin P$都有$w_j \le \text{tol}$：停止
5. | 向$P$加入不在其中的$j \notin P$，使其$w_j$最大
6. | 循环
7. | | 在$P$的列上求解最小二乘，得到$z \leftarrow$$z_j = 0$，其中$j \notin P$
8. | | 若对所有$j \in P$都有$z_j > \text{tol}$：$x \leftarrow z$，并退出该循环
9. | | $\alpha \leftarrow \min \{ x_j / (x_j - z_j) : j \in P , \ z_j \le \text{tol} \}$, $x \leftarrow x + \alpha (z - x)$
10. | | 从$P$中移除每个满足$x_j \le \text{tol}$的$j$，并令$x_j \leftarrow 0$
11. 返回$x$和$r = b - Ax$；若$r \ne 0$，传输为是$y = -r$，它就是@thm:cvxs-farkas的证书
:::

`convex`包中的函数`NNLS`运行算法，`Farkas`返回一个解$x$或一个证书$y = -r = p - b$。最小二乘步骤使用正规方程，这对于本章的小规模例子是安全的；C3第4章介绍了使用QR分解的稳定方法。测试`TestNNLSConditions`在200个随机问题上检验$x \ge 0$、$A^{\mathsf T} r \le 0$和$x_j (A^{\mathsf T} r)_j = 0$，测试`TestFarkasCertificate`找出上述例子的证书$y = (0, 1)$。

## 不等式

本卷中的大多数系统是带有$x$自由项的不等式$Ax \le b$，它们可化为引理。

::: corollary cor:cvxs-farkas-inequalities (不等式的Farkas引理) {lean="none: the proof needs the Farkas lemma, which Mathlib does not have in this form"}
设$A$为一个$m \times n$矩阵，且$b \in \mathbb{R}^m$。以下两个方程组中，恰好有一个有解。

1. $Ax \le b$，其中$x \in \mathbb{R}^n$。
2. $u \ge 0$、$A^{\mathsf T} u = 0$和$b^{\mathsf T} u < 0$，其中$u \in \mathbb{R}^m$。
:::

::: proof
用$x^+, x^- \ge 0$写出$x = x^+ - x^-$，并加入松弛变量$s = b - Ax \ge 0$。那么第一个系统有解，当且仅当$A x^+ - A x^- + s = b$有满足$x^+, x^-, s \ge 0$的解。这正是矩阵$[A, \ -A, \ I]$在@thm:cvxs-farkas中的第一个系统。它的第二个系统要求$u$满足$A^{\mathsf T} u \ge 0$、$-A^{\mathsf T} u \ge 0$、$u \ge 0$和$b^{\mathsf T} u < 0$，这正是这里的第二个系统。
:::

向量$u$说明如何把不等式相加：$u^{\mathsf T} A x \le u^{\mathsf T} b$对每个解$x$成立，因为$u \ge 0$。结合$A^{\mathsf T} u = 0$和$b^{\mathsf T} u < 0$，它给出$0 \le$一个负数。因此无解。推论指出，每个无解的系统都可以用这一种方式被否定。

例：给@eq:cvxs-diet的饮食问题加上预算。农场每天最多花6元，所以$3x + 2y \le 6$。写成$Ax \le b$的形式，六行是
$$ -2x - y \le -4 , \quad -x - y \le -3 , \quad -x - 3y \le -6 , \quad 3x + 2y \le 6 , \quad -x \le 0 , \quad -y \le 0 . $$
向量$u = (1, 1, 0, 1, 0, 0)$是$\ge 0$，并且满足$A^{\mathsf T} u = (-2 - 1 + 3, \ -1 - 1 + 2) = (0, 0)$和$b^{\mathsf T} u = -4 - 3 + 6 = -1 < 0$。换句话说：前两个需求相加得到$3x + 2y \ge 7$，而预算给出的是$3x + 2y \le 6$。这正是把开头的界反过来用。`TestDietBudgetCertificate`检验$u$，并从方程组$A^{\mathsf T} u = 0$、$b^{\mathsf T} u = -1$、$u \ge 0$中找到一个`Farkas`的证书。

## 戈丹定理

严格不等式需要多一步：$Ax < 0$有解当且仅当$Ax \le -\mathbf{1}$有解，其中$\mathbf{1}$是全1向量。事实上，若$Ax < 0$，则$tx$对较大的$t > 0$满足$A(tx) \le -\mathbf{1}$。

::: corollary cor:cvxs-gordan (戈丹定理) {lean="none: the proof needs the Farkas lemma, which Mathlib does not have in this form"}
设$A$是一个$m \times n$矩阵。下面两个方程组中，恰有一个有解。

1. $Ax < 0$，其中$x \in \mathbb{R}^n$。
2. $y \ge 0$，$y \ne 0$且$A^{\mathsf T} y = 0$，其中$y \in \mathbb{R}^m$。
:::

::: proof
第一个方程组有解，当且仅当$Ax \le -\mathbf{1}$有解。由@cor:cvxs-farkas-inequalities取$b = -\mathbf{1}$，这恰好不成立，当且仅当存在某个$y \ge 0$，使$A^{\mathsf T} y = 0$和$-\mathbf{1}^{\mathsf T} y < 0$成立。对$y \ge 0$，最后一个条件就是$y \ne 0$。
:::

P. Gordan 于1873年证明了这一点，早于 Farkas@gordan1873。在第3章中，它给出了 Fritz John 条件。在不等式约束下的局部极小点处，目标函数梯度和积极约束梯度的某个非负组合等于零，且其权重不全为0。T. Motzkin 把严格不等式和弱不等式统一在同一类定理中@motzkin1936。

::: check chk:cvxs-farkas
1. 证明$x_1 + 2x_2 = -1$、$x \ge 0$无解，并给出证书$y$。
2. 找出一个证书，证明$x \le 1$和$-x \le -2$没有公共解，并用语言解释它。
3. 用戈丹定理判断方程组$x_1 - x_2 < 0$、$x_2 - x_1 < 0$是否有解。
:::
