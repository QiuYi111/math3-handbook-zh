---
title: Householder 反射
---

A1 定义了以正常向量 $v$（@def:householder-reflection）构造的 Householder 反射 $H = I - 2 v v^{\mathsf T}/(v^{\mathsf T} v)$。该反射矩阵是对称且正交的（@prop:orth-householder），并与 $v = x - \alpha e_1$、$\alpha = \pm \lVert x \rVert_2$ 一起将 $x$ 映射到 $\alpha e_1$。A1 还给出了 Householder QR 分解（@alg:householder-qr）。本节补充了 $v$ 的缩放、计算代价以及分块形式。

## 符号与缩放

$v = x - \alpha e_1$的第一个元素是$x_1 - \alpha$。如果$\alpha$具有$x_1$的符号，且$x$接近$e_1$的方向，那么这个差值会抵消。因此$\alpha = -\operatorname{sign}(x_1) \lVert x \rVert_2$，而$v_1 = x_1 - \alpha$是两个同号数的和。@fig:qrl-reflection展示了两种选择。

::: figure fig:qrl-reflection {fig=c3-qrl-reflection width=0.9}
两个反射将$x = (3, 1)$映射到第一轴。$+\lVert x \rVert e_1$（灰色）的镜面法向量为$x - \lVert x \rVert e_1 = (3 - \sqrt{10}, 1)$，其第一个分量是近似相等的两个数之差。$-\lVert x \rVert e_1$（斜线）的镜面法向量为$x + \lVert x \rVert e_1 = (3 + \sqrt{10}, 1)$，由一个加法得到。虚线为镜面，半径为$\lVert x \rVert = \sqrt{10}$的弧连接$x$与其两个像点。
:::

只有$v$的方向重要，因此库将其缩放为$v_1 = 1$。然后该向量在对角线以下的位置替代它所变为零的项，仅保留数值。
$$ \beta = \frac{2}{v^{\mathsf T} v} = \frac{x_1 - \alpha}{-\alpha} $$ {#eq:qrl-beta}
存储在别处。第二种形式成立是因为在被 $1/(x_1 - \alpha)$ 缩放之前，$\lVert x - \alpha e_1 \rVert^{2} = 2 \alpha (\alpha - x_1)$ 的值存在。由于 $\alpha$ 与 $x_1$、$\beta = 1 + \lvert x_1 \rvert / \lVert x \rVert_2$ 符号相反，因此 $1 \le \beta \le 2$。函数 `House` 以这种方式计算 $v$、$\beta$ 和 $\alpha$。对于 $x = (3, 4)$，它返回 $\alpha = -5$、$v = (1, \tfrac12)$ 和 $\beta = \tfrac85$。

进行反射时并不形成它。对于一个向量$y$，
$$ H y = y - \beta v (v^{\mathsf T} y) , $$
一个内积和一次更新，对长度为$m$的向量需要$4m$次浮点运算。对于一个有$p$列的矩阵$C$，需要$H C = C - \beta v (v^{\mathsf T} C)$次浮点运算，共$4mp$次浮点运算。

## Householder QR 及其计算成本

::: algorithm alg:qrl-householder-qr (Householder QR 分解)
1. 设$k = 1, \dots, n$，则
2. | $(v_k, \beta_k, \alpha_k) \leftarrow \operatorname{House}(A(k{:}m, k))$
3. | $A(k{:}m, k{+}1{:}n) \leftarrow A(k{:}m, k{+}1{:}n) - \beta_k v_k (v_k^{\mathsf T} A(k{:}m, k{+}1{:}n))$
4. | $a_{kk} \leftarrow \alpha_k$，将$v_k$的第$2, \dots, m - k + 1$个元素赋给$A(k{+}1{:}m, k) \leftarrow$
:::

循环结束后，$A$的上三角部分保持$R$，对角线以下的部分保存向量$v_k$，但去除了它们的首项1。矩阵$Q = H_1 H_2 \cdots H_n$不会形成：$Q^{\mathsf T} b = H_n \cdots H_1 b$和$Q y$依次应用反射。函数`HouseholderQR`将向量保留在列表中。@fig:qrl-householder-steps显示了每次反射所改变的元素。

::: figure fig:qrl-householder-steps {fig=c3-qrl-householder-steps width=0.95}
兰兰对一个$6 \times 4$矩阵进行Householder QR分解。每个面板显示矩阵在进行一次反射后的结果。反射改变的元素被阴影突出，反射产生的零值以空心并标注0的形式表示，先前已产生的零值也以空心形式表示，未被触及的元素则为灰色。反射$k$将第$k$到6行的第$k$到4列进行变换。
:::

::: proposition prop:qrl-householder-cost (Householder QR 法的计算成本)
对$m \times n$矩阵$m \ge n$，Householder QR 分解的主要计算量是$2 m n^{2} - \tfrac{2}{3} n^{3}$次浮点运算。用保存的向量形成$Q$的前$n$列，另需$2 m n^{2} - \tfrac{2}{3} n^{3}$次浮点运算。
:::

::: proof
第$k$步对$n - k$列做长度为$m - k + 1$的反射，每列需$4 (m - k + 1)$次浮点运算。向量本身需$O(m)$次浮点运算。代入$j = k - 1$，忽略低阶项后的总和是
$$ \sum_{j = 0}^{n - 1} 4 (m - j)(n - j) = 4 \sum_{j = 0}^{n - 1} \bigl( m n - (m + n) j + j^{2} \bigr) \approx 4 \Bigl( m n^{2} - (m + n) \frac{n^{2}}{2} + \frac{n^{3}}{3} \Bigr) = 2 m n^{2} - \frac{2}{3} n^{3} . $$
要形成$Q(:, 1{:}n)$，从$I_m$的前$n$列出发，按顺序作用$H_n, \dots, H_1$。作用$H_k$时，第$1, \dots, k - 1$列仍是$I_m$在第$k, \dots, m$行中的内容，而这些位置都是 0，所以$H_k$不改变它们。因此$H_k$作用于$m - k + 1$长的$n - k + 1$列，得到同样的和。
:::

对方阵，计算$R$需要$\tfrac43 n^{3}$次浮点运算，是 LU 分解的两倍。Gram-Schmidt 方法计算$Q$和$R$共需$2 m n^{2}$次浮点运算。当$m \gg n$时，Householder QR 计算$R$的代价与单独计算$Q$大致相当。

## WY 形式

每次反射都是一个二级运算，每读取一个元素需要4次浮点运算；第3章已解释过，这类运算的运行速度远低于峰值速度（@prop:luc-blas-ratio）。与处理 LU 时一样，解决办法是收集$b$个反射，将它们作为矩阵乘积一起作用。

::: definition def:qrl-wy (WY 形式)
设$Q = H_1 H_2 \cdots H_b$是阶为$m$的 Householder 反射$H_k = I - \beta_k v_k v_k^{\mathsf T}$的乘积。$Q$的**WY 表示**是一对阶为$m \times b$的矩阵$W$和$Y$，满足$Q = I - W Y^{\mathsf T}$。紧凑 WY 形式是$Q = I - Y T Y^{\mathsf T}$，其中$Y = [v_1 \; \cdots \; v_b]$和$T$是阶为$b$的上三角矩阵。
:::

::: proposition prop:qrl-wy (紧凑的WY形式)
设 $Y_1 = [v_1]$ 和 $T_1 = [\beta_1]$。对于 $k = 2, \dots, b$，设 $Y_k = [Y_{k - 1} \; v_k]$ 和
$$ T_k = \begin{pmatrix} T_{k - 1} & -\beta_k T_{k - 1} Y_{k - 1}^{\mathsf T} v_k \\ 0 & \beta_k \end{pmatrix} . $$ {#eq:qrl-wy}
则对所有$k$有$H_1 \cdots H_k = I - Y_k T_k Y_k^{\mathsf T}$。如果$v_k$的前$k - 1$项为零、第$k$项为 1，就像 Householder QR 中那样，那么$Y_b$是单位下梯形矩阵。
:::

::: proof
当$k = 1$时，$I - Y_1 T_1 Y_1^{\mathsf T} = I - \beta_1 v_1 v_1^{\mathsf T} = H_1$。假设$k - 1$时结论成立，并写成$Q_{k - 1} = I - Y T Y^{\mathsf T}$，其中$Y = Y_{k - 1}$，$T = T_{k - 1}$。于是
$$ Q_{k - 1} H_k = (I - Y T Y^{\mathsf T})(I - \beta_k v_k v_k^{\mathsf T}) = I - Y T Y^{\mathsf T} - \beta_k v_k v_k^{\mathsf T} + \beta_k Y T Y^{\mathsf T} v_k v_k^{\mathsf T} . $$
令$z = -\beta_k T Y^{\mathsf T} v_k$。这个分块乘积
$$ \begin{pmatrix} Y & v_k \end{pmatrix} \begin{pmatrix} T & z \\ 0 & \beta_k \end{pmatrix} \begin{pmatrix} Y^{\mathsf T} \\ v_k^{\mathsf T} \end{pmatrix} = Y T Y^{\mathsf T} + Y z v_k^{\mathsf T} + \beta_k v_k v_k^{\mathsf T} $$
等于$Y z v_k^{\mathsf T} = -\beta_k Y T Y^{\mathsf T} v_k v_k^{\mathsf T}$。所以$I$减去这个乘积就是$Q_{k - 1} H_k$。$Y_b$的零元素分布就是其各列的零元素分布。
:::

要把$Q^{\mathsf T} = I - Y T^{\mathsf T} Y^{\mathsf T}$作用到大小为$m \times p$的尾部块$C$上，先算$Y^{\mathsf T} C$，再乘以$T^{\mathsf T}$，最后算$C - Y(\cdot)$。这是三个矩阵乘积，约需$4 m b p$次浮点运算，与分别做$b$次反射的计算量相同。LAPACK 中的分块 QR 分解分解由$b$列组成的面板，用@eq:qrl-wy构造$T$，再用这些乘积更新其余部分。对阶数 12 的$b = 4$个反射，$Y$和$T$只需保存$38 + 10 = 48$个数，而不是$Q$的 144 个元素。

对一个随机$12 \times 4$矩阵，测试`TestWY`发现$I - Y T Y^{\mathsf T}$与$Q$相差在$1.5 \cdot 10^{-16}$以内。

::: check chk:qrl-householder
1. 对$x = (-3, 4)$，计算`House`的$v$、$\beta$和$\alpha$。
2. 为什么是$1 \le \beta \le 2$？
3. 对一个$1000 \times 1000$矩阵，Householder QR 需要多少次浮点运算？LU 分解呢？
:::
