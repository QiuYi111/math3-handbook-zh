---
title: 里茨值
---

Arnoldi过程得到一组基。要从这组基得到特征值的估计，我们要求在子空间中找一个近似特征向量，使其残差与子空间正交。这就是伽勒金条件，其思想与有限元方法相同。

## 瑞利-里茨法

::: definition def:arn-ritz (瑞利-里茨方法)
设$\mathcal{K}$是$\mathbb{R}^{n}$的维数为$k$的子空间，其正交归一基是$V$的列。**瑞利-里茨过程**求出数对$(\theta, y)$，其中$y \in \mathcal{K}$，$y \ne 0$。
$$ A y - \theta y \perp \mathcal{K} . $$
令$y = V s$，条件可写为$V^{\mathsf T} A V s = \theta s$，因此$\theta$是$k \times k$矩阵$V^{\mathsf T} A V$的特征值，$s$是相应的特征向量。每个这样的$\theta$都是$A$关于$\mathcal{K}$的**里茨值**，而$y$是**里茨向量**。
:::

对于配有Arnoldi基的Krylov子空间，由@thm:arn-arnoldi-relation得$V_k^{\mathsf T} A V_k = H_k$。所以Ritz值是小的Hessenberg矩阵$H_k$的特征值，第7章的QR算法用$O(k^{3})$次浮点运算就能算出它。若$A$是对称的，则$H_k$也是对称的，Ritz值是实数，且$\theta = y^{\mathsf T} A y / y^{\mathsf T} y$是其Ritz向量的Rayleigh商。它们于是位于$[\lambda_{\min}, \lambda_{\max}]$中。

瑞茨向量直到需要时才生成。一个Ritz对的残差由小矩阵给出，无需额外计算。

::: proposition prop:arn-residual (一个Ritz对的残差)
假设Arnoldi过程运行$k$步而不中断，令$H_k s = \theta s$，其中$\lVert s \rVert = 1$和$y = V_k s$。则
$$ \lVert A y - \theta y \rVert = \lvert h_{k + 1, k} \rvert \, \lvert e_k^{\mathsf T} s \rvert . $$ {#eq:arn-residual}
如果$A$是对称的，则$A$的某个特征值$\lambda$满足$\lvert \lambda - \theta \rvert \le \lvert h_{k + 1, k} \rvert \, \lvert e_k^{\mathsf T} s \rvert$。
:::

::: proof
由@eq:arn-arnoldi，得$A y = A V_k s = V_k H_k s + h_{k + 1, k} v_{k + 1} e_k^{\mathsf T} s = \theta y + h_{k + 1, k} (e_k^{\mathsf T} s) \, v_{k + 1}$。由于$\lVert v_{k + 1} \rVert = 1$，由此得到@eq:arn-residual。

设$A$是对称的，其特征向量$u_i$正交归一，特征值为$\lambda_i$。向量$y$是单位向量，因为$V_k$的列正交归一，所以$y = \sum_i c_i u_i$，其中$\sum_i c_i^{2} = 1$。于是
$$ \lVert A y - \theta y \rVert^{2} = \sum_i c_i^{2} (\lambda_i - \theta)^{2} \ge \min_i (\lambda_i - \theta)^{2} . $$
:::

当每个所需Ritz对的残差小于容差乘以$\lvert \theta \rvert$时，程序停止。

## 最好的首一多项式

$\mathcal{K}_k(A, v_1)$中的每个向量都具有形式$q(A) v_1$，其中$q$是次数小于$k$的多项式。Ritz值可以用多项式来描述，这是本章所有收敛性结果的基础。

::: theorem thm:arn-minimal ($H_k$的特征多项式是最佳的)
假设Arnoldi过程运行$k$步而不中断，令$p_k(t) = \det(t I - H_k)$。那么，对每个次数为$k$的首一多项式$p$，
$$ \lVert p_k(A) v_1 \rVert \le \lVert p(A) v_1 \rVert , $$
仅当$p = p_k$时取等。此外$p_k(A) v_1 = (h_{21} h_{32} \cdots h_{k + 1, k}) \, v_{k + 1}$。
:::

::: proof
首先我们证明，对于$0 \le j \le k - 1$，有$A^{j} v_1 = V_k H_k^{j} e_1$，并且
$$ A^{k} v_1 = V_k H_k^{k} e_1 + c \, v_{k + 1} , \qquad c = h_{21} h_{32} \cdots h_{k + 1, k} . $$
对于$j = 0$我们有$v_1 = V_k e_1$。假设$A^{j} v_1 = V_k H_k^{j} e_1$满足$j \le k - 1$。由@eq:arn-arnoldi，
$$ A^{j + 1} v_1 = A V_k H_k^{j} e_1 = V_k H_k^{j + 1} e_1 + h_{k + 1, k} (e_k^{\mathsf T} H_k^{j} e_1) \, v_{k + 1} . $$
由于$H_k$是上赫申伯格矩阵，$H_k^{j} e_1$在其元素$j + 1$之后全为零，且该元素为$h_{21} h_{32} \cdots h_{j + 1, j}$。因此，对于$j \le k - 2$，有$e_k^{\mathsf T} H_k^{j} e_1 = 0$，并且$e_k^{\mathsf T} H_k^{k - 1} e_1 = h_{21} \cdots h_{k, k - 1}$。这证明了两个结论。

所以对每个次数小于$k$的多项式$q$，都有$q(A) v_1 = V_k q(H_k) e_1$，且$p_k(A) v_1 = V_k p_k(H_k) e_1 + c v_{k + 1}$。由凯利-哈密顿定理（@thm:minp-cayley-hamilton），有$p_k(H_k) = 0$，因此$p_k(A) v_1 = c v_{k + 1}$，它与$\mathcal{K}_k$正交。

一个次数为$k$的首一多项式$p$可写为$p = p_k + q$，其中$\deg q < k$。那么$p(A) v_1 = c v_{k + 1} + q(A) v_1$，其中$q(A) v_1 \in \mathcal{K}_k$与$v_{k + 1}$正交。所以
$$ \lVert p(A) v_1 \rVert^{2} = c^{2} + \lVert q(A) v_1 \rVert^{2} \ge c^{2} = \lVert p_k(A) v_1 \rVert^{2} . $$
相等迫使 $q(A) v_1 = 0$。向量 $v_1, A v_1, \dots, A^{k - 1} v_1$ 张成 $\mathcal{K}_k$，其维数为 $k$，因此它们线性无关且 $q = 0$。
:::

所以Ritz值是使$v_1$上取值最小的首一多项式的根。如果$A$关于$v_1 = \sum_i c_i u_i$是对称的，则$\lVert p(A) v_1 \rVert^{2} = \sum_i c_i^{2} p(\lambda_i)^{2}$，且该多项式必须在$v_1$有权重的每个特征值处都取小值。@fig:arn-ritz-polynomial用取相同元素的$A = \operatorname{diag}(1, \dots, 20)$和$v_1$展示了这一点。四步之后，Ritz值是1.9327、7.1256、13.8744和19.0673，并且$\lVert p_4(A) v_1 \rVert = h_{21} h_{32} h_{43} h_{54} = 733.4$。在$[1, 20]$的切比雪夫点处取四个根得到751.1；取四个等间距的内部根4.8、8.6、12.4和16.2得到1851.8。

::: figure fig:arn-ritz-polynomial {fig=c3-arn-ritz-polynomial width=0.85}
首一多项式$p_4$，其根是$A = \operatorname{diag}(1, \dots, 20)$与取相同元素的$v_1$做四步Lanczos迭代得到的四个Ritz值（实线）；以及根在$[1, 20]$中四个等间距点上的首一多项式（虚线）。特征值标在轴上。程序验证了$\lVert p_4(A) v_1 \rVert = 733.4$，对应的虚线多项式为1851.8。
:::

最外侧的Ritz值靠近谱的两端，就像切比雪夫点一样。@sec:arn-convergence将这一点化为一个上界。

## 谐波里茨值与非正规矩阵

Ritz值能很好地逼近极端特征值，但谱内部的特征值难以达到。**调和Ritz值**是满足$A y - \theta y \perp A \mathcal{K}_k$的数$\theta$，其中$y \in \mathcal{K}_k$为某个非零向量。那么$1/\theta$是$A^{-1}$关于子空间$A \mathcal{K}_k$的Ritz值，因此$\theta$逼近$A$最接近0的特征值。第11章将这些数作为GMRES多项式的根来讨论。

对非正规矩阵，Ritz 值可能在很多步中都远离特征值。Ritz 值是$\theta = s^{*} H_k s = y^{*} A y$，其中$s$是$H_k$的单位特征向量，且$y = V_k s$。所以它落在 A2 的数值域$W(A)$中；数值域是数$x^{*} A x$的集合，其中$x \in \mathbb{C}^{n}$是单位向量（@exr:arn-field-of-values）。对正规矩阵，$W(A)$是特征值的凸包。对非正规矩阵，它可以大得多。

@fig:arn-nonsymmetric显示了阶为 100 的 Grcar 矩阵，其主对角线和三条上对角线上的元素为 1，下对角线上的元素为$-1$。其特征值的实部在 0.07 到 1.68 之间，但$W(A)$在实轴上达到 2.99。20 步和 40 步后的 Ritz 值位于特征值与$W(A)$的边界之间。40 步后，最接近的 Ritz 值与某个特征值仍相差 0.058。

::: figure fig:arn-nonsymmetric {fig=c3-arn-nonsymmetric width=0.85}
对阶为 100 的 Grcar 矩阵，从伪随机元素的初始向量出发进行 Arnoldi 迭代。闭合曲线是数值域$W(A)$的边界，点是特征值，灰色和彩色标记分别是 20 步和 40 步后的 Ritz 值。程序验证了每个 Ritz 值都位于$W(A)$内，$W(A)$在实轴上达到 2.99，且 40 步后最接近的 Ritz 值与某个特征值相差 0.058。
:::

::: check chk:arn-ritz
1. 经过$k$步后，$h_{k + 1, k} = 10^{-3}$，且$H_k$的单位特征向量的最后几项为$0.9$、$0.1$和$10^{-6}$。哪些 Ritz 对的残差较小？
2. 为什么对称矩阵的 Ritz 值位于$[\lambda_{\min}, \lambda_{\max}]$中？
3. 对于$A = \operatorname{diag}(1, \dots, 20)$，为什么无需计算 Ritz 值就能知道$\lVert p_4(A) v_1 \rVert$至多为 751.1？
:::
