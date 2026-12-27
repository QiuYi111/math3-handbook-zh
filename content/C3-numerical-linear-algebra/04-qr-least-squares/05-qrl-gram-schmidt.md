---
title: 浮点运算中的 Gram-Schmidt
---

A1 给出了 Gram-Schmidt 过程（@alg:gram-schmidt）。本节把它的各种形式写成算法，说明为什么改进 Gram-Schmidt 的正交性损失只与$\kappa$成正比，并给出关于每种形式目前已知的结论。

## 三种算法

在这三种算法中，$A = [a_1 \cdots a_n]$的列线性无关，输出为$Q = [q_1 \cdots q_n]$和上三角矩阵$R$。

::: algorithm alg:qrl-cgs (经典格拉姆-施密特方法)
1. 对于$j = 1, \dots, n$：
2. | $w \leftarrow a_j$
3. | 对于$i = 1, \dots, j - 1$：$r_{ij} \leftarrow q_i^{\mathsf T} a_j$，$w \leftarrow w - r_{ij} q_i$
4. | $r_{jj} \leftarrow \lVert w \rVert_2$, $q_j \leftarrow w / r_{jj}$
:::

::: algorithm alg:qrl-mgs (改进的 Gram-Schmidt)
1. 对于$j = 1, \dots, n$：
2. | $w \leftarrow a_j$
3. | 对于$i = 1, \dots, j - 1$：$r_{ij} \leftarrow q_i^{\mathsf T} w$，$w \leftarrow w - r_{ij} q_i$
4. | $r_{jj} \leftarrow \lVert w \rVert_2$, $q_j \leftarrow w / r_{jj}$
:::

唯一的区别在第3行：$q_i^{\mathsf T} a_j$与$q_i^{\mathsf T} w$。函数`CGS`和`MGS`逐行按这两个算法执行。两者都需要$2 m n^{2}$次浮点运算，当$m \gg n$时，这与 Householder QR 的运算量相同。经典 Gram-Schmidt 跑两遍，就是对自己得出的向量把第3行的循环再做一次，并把两组系数相加：

::: algorithm alg:qrl-cgs2 (经典 Gram-Schmidt 跑两遍)
1. 对于$j = 1, \dots, n$：
2. | $w \leftarrow a_j$, $r_{ij} \leftarrow 0$ 对应 $i < j$
3. | 重复两次：
4. | | $z \leftarrow w$
5. | | 对于 $i = 1, \dots, j - 1$：$s \leftarrow q_i^{\mathsf T} z$，$r_{ij} \leftarrow r_{ij} + s$，$w \leftarrow w - s q_i$
6. | $r_{jj} \leftarrow \lVert w \rVert_2$, $q_j \leftarrow w / r_{jj}$
:::

它需要 $4 m n^{2}$ 次浮点运算。在精确算术中，第二次迭代找出 $s = 0$ 且不作任何改变。在浮点运算中，它会消除第一次迭代遗留下来的沿 $q_1, \dots, q_{j - 1}$ 的分量。

## 改进的 Gram-Schmidt 就是变形后的 Householder QR

对改进 Gram-Schmidt 的分析基于 Björck 和 Paige 的一个观察［@bjorckpaige1992］。在$A$的上方放一个$n \times n$的零块，然后对所得矩阵做 Householder QR 分解。

::: theorem thm:qrl-mgs-householder (改进的 Gram-Schmidt 就是 Householder QR)
设$A \in \mathbb{R}^{m \times n}$的列线性无关，并用@alg:qrl-mgs求出$Q = [q_1 \cdots q_n]$和$R$。对下面的矩阵运行@alg:qrl-householder-qr，当$x_1 = 0$时取$\alpha = -\lVert x \rVert_2$：
$$ \tilde{A} = \begin{bmatrix} 0_{n \times n} \\ A \end{bmatrix} \in \mathbb{R}^{(n + m) \times n} . $$ {#eq:qrl-padded}
然后，在精确算术中，步骤$k$使用$\beta_k = 1$和长度为$n + m$的向量$v_k = \begin{bmatrix} e_k \\ q_k \end{bmatrix}$，三角因子是$-R$。
:::

::: proof
我们按$k$归纳证明：在做 Householder QR 的第$k$步之前，工作矩阵的第$j \ge k$列是
$$ \begin{bmatrix} -r_{1j} , \dots , -r_{k - 1, j} , 0 , \dots , 0 \\ w_j^{(k)} \end{bmatrix} , $$
其中上部有$n$个元素，$w_j^{(k)}$是对第$j$列做改进 Gram-Schmidt 时，在减去$q_1, \dots, q_{k - 1}$的$k - 1$次之后得到的向量$w$。当$k = 1$时，它就是@eq:qrl-padded，因为$w_j^{(1)} = a_j$。

第$k$步从第$k$行起向下处理第$k$列的元素。它们是$x = (0, \dots, 0, w_k^{(k)})$，前面有$n - k + 1$个零。$w_k^{(k)}$是对第$k$列做改进 Gram-Schmidt 得到的最终向量$w$，所以$\lVert x \rVert_2 = r_{kk}$且$\alpha = -r_{kk}$。范数为$x - \alpha e_1 = (r_{kk}, 0, \dots, 0, w_k^{(k)})$，归一化使第一个元素为 1 后得到$(1, 0, \dots, 0, q_k)$。在整个矩阵的坐标下，它就是$v_k = (e_k, q_k)$。其范数的平方为$1 + 1 = 2$，所以$\beta_k = 2/(v_k^{\mathsf T} v_k) = 1$。该步把$\alpha = -r_{kk}$存为对角元。

对于列$j > k$，反射$I - v_k v_k^{\mathsf T}$先计算$v_k^{\mathsf T} c$，其中$c$是当前列。$c$上部第$k$个元素是 0，所以$v_k^{\mathsf T} c = q_k^{\mathsf T} w_j^{(k)}$。这正是@alg:qrl-mgs中的系数$r_{kj}$。接着$c - r_{kj} v_k$在上部第$k$个元素处为$-r_{kj}$，上部其余元素不变，下部为$w_j^{(k)} - r_{kj} q_k = w_j^{(k + 1)}$。这就是对$k + 1$的结论。经过$n$步后，第$j$列的上部依次为$-r_{1j}, \dots, -r_{j - 1, j}$，对角元为$-r_{jj}$，因此三角因子为$-R$。
:::

两个程序对相同的数做相同的运算。Householder QR 多出的运算只是加零以及乘以 0 和 1，这些运算都是精确的。所以这个恒等式在浮点运算中也成立。测试`TestMGSPadded`对$\kappa = 10^{2}$、$10^{8}$和$10^{14}$分别在$A$上运行`MGS`，并在@eq:qrl-padded上运行`HouseholderQR`。它发现$\hat{R}_H = -\hat{R}$、$\hat{\beta}_k = 1$以及$\hat{v}_k$的下部都等于$\hat{q}_k$，精确到最后一位。

所以改进 Gram-Schmidt 得到的$\hat{R}$是向后稳定的，由@thm:qrl-householder-stable应用于@eq:qrl-padded可得。$\hat{q}_k$只是反射向量的下半部分，没有什么保证它们正交（@exr:qrl-padded-q）。Björck 和 Paige 把它们与@thm:qrl-householder-stable的正交因子比较，并用$u \kappa$的倍数来给出正交性损失的界［@bjorckpaige1992］。

## 目前已知的结论

::: theorem thm:qrl-mgs-orthogonality (Gram-Schmidt 的正交性损失)
设$A \in \mathbb{R}^{m \times n}$具有满列秩且$\kappa = \kappa_2(A)$，令$c_1$和$c_2$表示仅依赖于$m$和$n$的常数。在@eq:bks-model条件下：
1. 若$c_1 u \kappa < 1$，改进 Gram-Schmidt 计算出的$\hat{Q}$满足$\lVert I - \hat{Q}^{\mathsf T} \hat{Q} \rVert_2 \le c_2 u \kappa / (1 - c_1 u \kappa)$［@bjorck1967；@bjorckpaige1992］。
2. 若$c_1 u \kappa^{2} < 1$，经典 Gram-Schmidt 计算出的$\hat{Q}$满足$\lVert I - \hat{Q}^{\mathsf T} \hat{Q} \rVert_2 \le c_2 u \kappa^{2}$［@giraud2005］。
3. 若$c_1 u \kappa < 1$，将经典 Gram-Schmidt 执行两遍计算出的$\hat{Q}$满足$\lVert I - \hat{Q}^{\mathsf T} \hat{Q} \rVert_2 \le c_2 u$［@giraud2005b］。

三种情况下都有$\hat{Q} \hat{R} = A + \Delta A$，其中$\lVert \Delta A \rVert_2 \le c_2 u \lVert A \rVert_2$。
:::

我们不证明该定理。第1部分从@thm:qrl-mgs-householder开始，第2、3部分用按列的归纳法。@fig:qrl-orthogonality展示了三个斜率和`TestOrthogonality`中的数值，$\kappa = 10$到$10^{14}$在$60 \times 12$矩阵上成立。经典 Gram-Schmidt 遵循$u \kappa^{2}$，直到$\kappa = 10^{7}$，此时$u \kappa^{2} \approx 10^{-2}$。从$\kappa = 10^{9}$起，它的误差量级为 1，算出的列远非标准正交。修改型 Gram-Schmidt 遵循$u \kappa$直到范围末尾：它的误差在$\kappa = 10^{2}$处为$1.7 \cdot 10^{-14}$，在$\kappa = 10^{8}$处为$5.6 \cdot 10^{-9}$。运行两次的经典形式和 Householder QR 在整个范围内对每个$\kappa$都保持在$9.5 \cdot 10^{-16}$以下。

::: check chk:qrl-gram-schmidt
1. @alg:qrl-cgs与@alg:qrl-mgs在哪里不同？哪一个直到循环结束都需要$a_j$？
2. 在@thm:qrl-mgs-householder的证明中，为何是$\beta_k = 1$？
3. 当$\kappa$从$10^{2}$增大到$10^{8}$时，修改型 Gram-Schmidt 的误差按什么倍数增长？
:::
