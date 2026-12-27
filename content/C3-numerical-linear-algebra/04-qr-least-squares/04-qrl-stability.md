---
title: Householder QR是向后稳定的
---

A2 指出 Householder QR 是向后稳定的（@prop:nla-householder-stable），并将证明留待本卷完成。该证明包含三个引理，我们遵循 [@higham2002] 第19章的内容。

## 我们未追踪的常数

这些界中的常数取决于范数如何计算等细节，所以我们不写出它们。对整数$k$，令
$$ \tilde{\gamma}_k = \frac{c k u}{1 - c k u} , $$ {#eq:qrl-gamma-tilde}
其中$c$是一个小整数常数，我们不给出它的值，而且它逐行可能不同。@lem:bks-gamma-rules的规则对$\tilde{\gamma}_k$成立，必要时把$c$放大；特别地，$(1 + \tilde{\gamma}_k)(1 + \tilde{\gamma}_j) \le 1 + \tilde{\gamma}_{k + j}$和$j \tilde{\gamma}_k \le \tilde{\gamma}_{jk}$。在全文中，向量$x \in \mathbb{R}^m$的反射为$P = I - \beta v v^{\mathsf T}$，其中$v = x - \alpha e_1$、$\alpha = -\operatorname{sign}(x_1) \lVert x \rVert_2$和$\beta = 2/(v^{\mathsf T} v)$。如`House`那样把$v$缩放为$v_1 = 1$，会给每个分量增加一次舍入，其余不变。

## 一次反射

::: lemma lem:qrl-house-computed (计算出的反射)
设$\hat{v}$和$\hat{\beta}$是按@eq:bks-model为$x \in \mathbb{R}^m$计算出的向量和数值。则$\hat{v} = v + \Delta v$，逐项有$\lvert \Delta v \rvert \le \tilde{\gamma}_m \lvert v \rvert$，并且$\hat{\beta} = \beta (1 + \tilde{\theta}_m)$，其中$\lvert \tilde{\theta}_m \rvert \le \tilde{\gamma}_m$。
:::

::: proof
当$i \ge 2$时，$v_i = x_i$是精确的。范数$\lVert x \rVert_2$是$m$个平方之和再开平方，因此由@lem:bks-gamma-rules，它的相对误差至多为$\gamma_{m + 2}$。于是$\hat{\alpha} = \alpha (1 + \theta_{m + 2})$。$v_1 = x_1 - \alpha$是两个同号数之和，所以各项的相对误差传到和中：$\hat{v}_1 = v_1 (1 + \theta_{m + 3})$。最后，由@eq:qrl-beta的计算得$v^{\mathsf T} v = 2 \lVert x \rVert_2 (\lVert x \rVert_2 + \lvert x_1 \rvert)$，所以$\beta = 1/(\lVert x \rVert_2 (\lVert x \rVert_2 + \lvert x_1 \rvert))$。它是由计算出的范数经两个正数相加、一次乘法和一次除法得到的，因此$\hat{\beta} = \beta (1 + \theta_{2m + 8})$，这正是所断言的形式。
:::

下一个引理是证明的核心。它把计算结果与向量$x$的精确反射$P$比较，而不是与计算出的$\hat{P}$比较，后者不正交。

::: lemma lem:qrl-apply-reflection (施加计算出的反射)
设$b \in \mathbb{R}^m$，并设$\hat{y}$是按@eq:bks-model计算$b - \hat{\beta} (\hat{v}^{\mathsf T} b) \hat{v}$的结果，其中$\hat{v}$和$\hat{\beta}$如@lem:qrl-house-computed所述。则
$$ \hat{y} = P b + f , \qquad \lVert f \rVert_2 \le \tilde{\gamma}_m \lVert b \rVert_2 . $$ {#eq:qrl-apply}
当$b = x$时同样成立，此时程序不计算$\hat{y}$，而是把它的第一个分量设为$\hat{\alpha}$，其余设为零。
:::

::: proof
由@prop:bks-dot-order，计算出的内积为$(\hat{v} + \Delta)^{\mathsf T} b$，其中$\lvert \Delta \rvert \le \gamma_m \lvert \hat{v} \rvert$。利用@lem:qrl-house-computed和$\tilde{\gamma}$的规则，计算出的数$\hat{s} = \operatorname{fl}(\hat{\beta} \, \hat{v}^{\mathsf T} b)$与向量$\hat{s} \hat{v}$满足
$$ \lvert \operatorname{fl}(\hat{s} \hat{v}) - \beta (v^{\mathsf T} b) v \rvert \le \tilde{\gamma}_m \, \beta \, (\lvert v \rvert^{\mathsf T} \lvert b \rvert) \, \lvert v \rvert $$
逐项成立。由Cauchy-Schwarz不等式和$\beta \lVert v \rVert_2^{2} = 2$，右边的2-范数至多为$\tilde{\gamma}_m \beta \lVert v \rVert_2^{2} \lVert b \rVert_2 = 2 \tilde{\gamma}_m \lVert b \rVert_2$。最后的减法$b_i - (\cdot)_i$给每个分量增加至多$u$的相对误差，因此给误差增加至多$u (\lVert P b \rVert_2 + 2 \tilde{\gamma}_m \lVert b \rVert_2)$，并且$\lVert P b \rVert_2 = \lVert b \rVert_2$。把$c$放大后，总和至多为$\tilde{\gamma}_m \lVert b \rVert_2$。

当$b = x$时，精确向量$P x$是$\alpha e_1$。程序存储$\hat{\alpha} e_1$，且由@lem:qrl-house-computed的证明，$\lvert \hat{\alpha} - \alpha \rvert \le \gamma_{m + 2} \lvert \alpha \rvert = \gamma_{m + 2} \lVert x \rVert_2$。所以$f = (\hat{\alpha} - \alpha) e_1$满足该界。
:::

## 一连串的反射

::: lemma lem:qrl-sequence (一串反射)
设$P_1, \dots, P_r$是$m$阶的精确反射，并设$b_0 = b$和$\hat{b}_k = P_k \hat{b}_{k - 1} + f_k$，其中$\lVert f_k \rVert_2 \le \tilde{\gamma}_m \lVert \hat{b}_{k - 1} \rVert_2$。则
$$ \hat{b}_r = P_r \cdots P_1 (b + \Delta b) , \qquad \lVert \Delta b \rVert_2 \le \bigl( (1 + \tilde{\gamma}_m)^{r} - 1 \bigr) \lVert b \rVert_2 \le \tilde{\gamma}_{rm} \lVert b \rVert_2 . $$ {#eq:qrl-sequence}
:::

::: proof
由于$P_k$是正交的，因此$\lVert \hat{b}_k \rVert_2 \le (1 + \tilde{\gamma}_m) \lVert \hat{b}_{k - 1} \rVert_2$，所以$\lVert \hat{b}_{k - 1} \rVert_2 \le (1 + \tilde{\gamma}_m)^{k - 1} \lVert b \rVert_2$。展开递推关系得
$$ \hat{b}_r = P_r \cdots P_1 b + \sum_{k = 1}^{r} P_r \cdots P_{k + 1} f_k = P_r \cdots P_1 \Bigl( b + \sum_{k = 1}^{r} P_1 \cdots P_k f_k \Bigr) , $$
因为每个$P_i$都是自身的逆。这个和为$\Delta b$。它的范数至多为$\sum_{k} \tilde{\gamma}_m (1 + \tilde{\gamma}_m)^{k - 1} \lVert b \rVert_2 = ((1 + \tilde{\gamma}_m)^{r} - 1) \lVert b \rVert_2$，而由$\tilde{\gamma}$的乘积规则应用$r - 1$次，得$(1 + \tilde{\gamma}_m)^{r} \le 1 + \tilde{\gamma}_{rm}$。
:::

@eq:qrl-sequence中的正交因子与$b$无关。这正是定理中的界能逐列成立的原因。

## 定理

::: theorem thm:qrl-householder-stable (Householder QR是向后稳定的)
设 $A \in \mathbb{R}^{m \times n}$与 $m \ge n$，设 $\hat{R}$为在 @eq:bks-model下由 @alg:qrl-householder-qr计算出的上三角因子。存在一个正交矩阵 $Q \in \mathbb{R}^{m \times m}$，使得
$$ A + \Delta A = Q \begin{bmatrix} \hat{R} \\ 0 \end{bmatrix} , \qquad \lVert \Delta a_j \rVert_2 \le \tilde{\gamma}_{mn} \lVert a_j \rVert_2 \quad (j = 1, \dots, n) . $$ {#eq:qrl-householder-stable}
程序用存储的反射生成的每一列$\hat{q}_j$都满足$\lVert \hat{q}_j - Q e_j \rVert_2 \le \tilde{\gamma}_{mn}$。因此，矩阵$\hat{Q}$的前$n$列与$Q$的前$n$列在$m \times n$矩阵意义下，在 Frobenius 范数下最多相差$\sqrt{n} \, \tilde{\gamma}_{mn}$。
:::

::: proof
算法的第$k$步从计算出的矩阵$\hat{A}^{(k)}$的第$k$列中算出$\hat{v}_k$和$\hat{\beta}_k$。设$P_k$是该计算列对应的$m$阶精确反射：在前$k - 1$个坐标上是单位矩阵，其余部分为$I - \beta v v^{\mathsf T}$，其中$v$和$\beta$是向量$\hat{A}^{(k)}(k \colon m, k)$的精确值。矩阵$P_1, \dots, P_n$取决于舍入误差，但它们是固定的、精确的。设$Q = P_1 P_2 \cdots P_n$。

$A$的第$j$列依次经过步骤$1, \dots, n$。在第$k$步，计算出的反射把它在第$k$到第$m$行的元素改变了。由@lem:qrl-apply-reflection可知，新列等于旧列的$P_k$倍再加上一个向量$f_k$，该向量的范数不超过旧列范数的$\lVert f_k \rVert_2 \le \tilde{\gamma}_m$倍。当$k = j$时，程序设定的元素$\hat{\alpha}$和零元素由该引理的第二部分覆盖。当$k > j$时，该列不变，且$f_k = 0$，因为$P_k$不会改变第$j$行以下的零元素。因此@lem:qrl-sequence在$r = n$时成立，最终矩阵的第$j$列是$\hat{r}_j = Q^{\mathsf T} (a_j + \Delta a_j)$，其中$\lVert \Delta a_j \rVert_2 \le \tilde{\gamma}_{nm} \lVert a_j \rVert_2$。乘以$Q$得到@eq:qrl-householder-stable。

程序按照顺序$n, \dots, 1$对单位向量$e_j$应用存储的反射，从而形成$\hat{Q}$。把顺序反过来做同样的论证，可得$\hat{q}_j = P_1 \cdots P_n (e_j + \Delta e_j) = Q (e_j + \Delta e_j)$，其中$\lVert \Delta e_j \rVert_2 \le \tilde{\gamma}_{mn}$。对所有$n$列求平方和，得到 Frobenius 范数的界。
:::

所以无论$A$的条件数多大，$\hat{Q}$在计算精度下都是正交的，且$\hat{Q} \hat{R}$与$A$相差一项，其阶为$\sqrt{n} \, \tilde{\gamma}_{mn} \lVert A \rVert_F$。这两句话都没有说$\hat{R}$接近精确的$R$；这个误差取决于$A$的条件数（@thm:bks-forward-from-backward）。

$\tilde{\gamma}_{mn}$这个界是最坏情况。在 10 个随机高斯矩阵上，规模从$30 \times 10$到$75 \times 28$，测试`TestHouseholderQR`发现最多为
$$ \frac{\lVert I - \hat{Q}^{\mathsf T} \hat{Q} \rVert_2}{n u} = 0.68 , \qquad \frac{\lVert A - \hat{Q} \hat{R} \rVert_F}{n u \lVert A \rVert_F} = 0.28 , $$
其中$\hat{Q}$由前$n$列组成。这个界中的常数$c m n$要大得多，因为符号随机的舍入误差会部分抵消（@prop:bks-probabilistic）。

## Givens QR 分解

这三个引理对旋转也成立（@exr:qrl-rotation-error），因此 Givens QR 也是向后稳定的，其常数随作用于同一列的旋转次数增加而增大［@higham2002，第 19 章］。

::: check chk:qrl-stability
1. 为什么@lem:qrl-apply-reflection在比较$\hat{y}$和精确的$P$时（针对$x$），而不是与用$\hat{v}$和$\hat{\beta}$构造出的矩阵$\hat{P}$比较？
2. 在证明@thm:qrl-householder-stable时，为什么$Q$对每一列$j$都相同？
3. @thm:qrl-householder-stable是否说明$\lVert \hat{R} - R \rVert$很小？
:::
