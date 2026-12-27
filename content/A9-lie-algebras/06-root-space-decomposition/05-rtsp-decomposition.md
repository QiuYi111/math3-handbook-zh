---
title: 根空间分解
---

从这里到本章末尾，$H$是半单代数$L$的一个固定的极大环面子代数。所有根都是关于这个$H$的根。

## 根

::: definition def:rtsp-root (根)
李代数$L$关于$H$的一个**根**，是关于$H$的伴随模的一个非零权。所以，$\alpha \in H^*$是根，当且仅当$\alpha \neq 0$且$L_\alpha \neq 0$。所有根组成的集合是$\Phi$。
:::

::: lean def:rtsp-root
:::

::: definition def:rtsp-root-space (根空间)
对$\alpha \in \Phi$，权空间$L_\alpha = \{x \in L : [h, x] = \alpha(h)x \text{ for all } h \in H\}$是$\alpha$的**根空间**。它的非零元素是关于$\alpha$的根向量。
:::

::: lean def:rtsp-root-space
:::

函数$0$是伴随模的一个权，但不是根。它的权空间另有作用：它是$H$。

::: proposition prop:rtsp-decomposition (分解)
设$H$是半单李代数$L$在$\mathbb{C}$上的一个极大环面子代数，设$\Phi$是根的集合。则$\Phi$是有限的，且
$$ L = H \oplus \bigoplus_{\alpha \in \Phi} L_\alpha . $$ {#eq:rtsp-decomposition}
这是$L$的**根空间分解**。各个子空间满足：

1. $[H, H] = 0$，以及$[h, x] = \alpha(h)x$对于$h \in H$和$x \in L_\alpha$；
2. 对$\alpha, \beta \in \Phi$，$[L_\alpha, L_\beta] \subseteq L_{\alpha + \beta}$。所以当$\beta = -\alpha$时，这个括号属于$H$；当$\alpha + \beta$既不是根也不是$0$时，它为$0$；
3. $\kappa(H, L_\alpha) = 0$，且当$\alpha + \beta \neq 0$时，$\kappa(L_\alpha, L_\beta) = 0$。
:::

::: proof
由@prop:rtsp-weight-decomposition，$L$是伴随模的有限多个权空间的直和。非零权就是根，且由@thm:rtsp-centralizer，$L_0 = C_L(H) = H$。第1部分就是@prop:rtsp-toral-abelian，也正是$L_\alpha$的定义。第2部分是@prop:rtsp-additive，其中取$L_0 = H$，且当$\alpha + \beta$不是权时，$L_{\alpha + \beta} = 0$。第3部分是@prop:rtsp-orthogonality。
:::

::: lean prop:rtsp-decomposition
:::

::: example ex:rtsp-sln-roots ($\mathfrak{sl}_n$的根)
设 $n \geq 2$，设 $H$为在 $\mathfrak{sl}_n$中迹为 $0$的对角矩阵空间。它是托尔型的，因为由 @eq:lalg-matrix-units可知，每个 $\operatorname{ad} h$在 $E_{ij}$的基下以 $i \neq j$和 $H$的基对角化。与所有 $H$都可交换的矩阵是对角矩阵，因此 $H$是最大的。根是
$$ \Phi = \{\varepsilon_i - \varepsilon_j : 1 \leq i, j \leq n,\ i \neq j\}, \qquad L_{\varepsilon_i - \varepsilon_j} = \mathbb{C}E_{ij} . $$
这些函数在$H$上不同。对于$n = 2$，有两个。对于$n \geq 3$，我们可以选择$h$的元素，满足$h_1 + \dots + h_n = 0$，使得所有差值$h_i - h_j$互不相同。总数为$n^2 - 1 = (n - 1) + n(n - 1)$。
:::

## 按块写出 Killing 形式

从$H$的基以及各根空间的基中选取$L$的基，使$\alpha$紧邻$-\alpha$。根据命题第3部分，$\kappa$的矩阵沿对角线分块：一个块对应$H$，每对$\pm\alpha$各有一个块。在每一对根对应的块中，$L_\alpha$与自身的矩阵元为 $0$。图@fig:rtsp-orthogonality展示了$\mathfrak{sl}_3$，其中$\kappa(x, y) = 6\operatorname{tr}(xy)$。在基$E_{11} - E_{22}$、$E_{22} - E_{33}$下，$H$的块是
$$ \begin{bmatrix} 12 & -6 \\ -6 & 12 \end{bmatrix} . $$ {#eq:rtsp-sl3-gram}

::: figure fig:rtsp-orthogonality {fig=a9-rtsp-orthogonality width=0.65}
在两个对角矩阵及六个$E_{ij}$（按反向配对顺序）所构成的基底下，$\kappa = 6\operatorname{tr}(xy)$在$\mathfrak{sl}_3$上的矩阵，其四个大小为$2$的块之外的所有元素均为$0$。
:::

在$H$上，根直接给出 Killing 形式。

::: proposition prop:rtsp-form-sum ($H$上的 Killing 形式)
对于$h, h' \in H$，
$$ \kappa(h, h') = \sum_{\alpha \in \Phi} \dim(L_\alpha)\,\alpha(h)\alpha(h') . $$ {#eq:rtsp-form-sum}
:::

::: proof
算子$\operatorname{ad} h \operatorname{ad} h'$在$H$上为$0$，在$L_\alpha$上乘以$\alpha(h)\alpha(h')$。它的迹是右边的和。
:::

::: lean prop:rtsp-form-sum
:::

::: example ex:rtsp-form-sum (查验 $\mathfrak{sl}_3$)
设 $h = E_{11} - E_{22} = \operatorname{diag}(1, -1, 0)$。六个根在 $h$ 处的值分别为 $\pm2$、$\pm1$、$\pm1$。平方和为 $8 + 2 + 2 = 12$，这是 @eq:rtsp-sl3-gram 的第一个分量。对于 $h' = \operatorname{diag}(0, 1, -1)$，根 $\varepsilon_1 - \varepsilon_2$、$\varepsilon_2 - \varepsilon_3$、$\varepsilon_1 - \varepsilon_3$ 的值为 $-1, 2, 1$。因此 $\kappa(h, h') = 2(2 \cdot (-1) + (-1) \cdot 2 + 1 \cdot 1) = -6$。
:::

## 分解目前尚未说明什么

在$\mathfrak{sl}_3$中，每个根空间都是一条直线；并且当$[L_\alpha, L_\beta]$是根空间时，它就是整个$L_{\alpha + \beta}$。该命题既没有给出这些事实，也没有排除$2\alpha$与$\alpha$同为根的情况。为得到这些事实，我们需要再添一个工具：对每个根取一个$\mathfrak{sl}_2$的副本。

::: check chk:rtsp-decomposition
1. 设 $\alpha$ 为一个根，且设 $x \in L_\alpha$。$\kappa(x, x)$ 是什么？$\kappa$ 能否在整个 $L_\alpha \oplus L_{-\alpha}$ 上为 $0$？
2. 将$x = E_{12} + 2E_{21} + \operatorname{diag}(1, 1, -2)$在$\mathfrak{sl}_3$中表示为根空间分解的和，并由此计算$\kappa(x, x)$。
3. $L$ 的维数是 $14$，$H$ 的维数是 $2$。各根空间维数之和是多少？为什么根的个数必须是偶数？
:::
