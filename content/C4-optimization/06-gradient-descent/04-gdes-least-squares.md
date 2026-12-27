---
title: 最小二乘法作为测试问题
---

最小二乘问题是C4其余部分的测试问题。其常数$L$和$\mu$是奇异值的平方，因此@sec:gdes-convex和@sec:gdes-strong的收敛速率能给出精确预测。它还表现出一种新现象：在噪声数据情况下，迭代值先接近真实解，然后又偏离，因此提前终止比精确最小化解能得到更好的结果。

## 常数

设$A$为一个$m \times n$矩阵，$b \in \mathbb{R}^m$，并设
$$ f(x) = \frac12 \lVert Ax - b \rVert^2 , \qquad \nabla f(x) = A^{\mathsf T} (Ax - b) , \qquad \nabla^2 f(x) = A^{\mathsf T} A . $$ {#eq:gdes-ls}
$f$的极小值点就是$Ax = b$的最小二乘解。设$\sigma_1 \ge \sigma_2 \ge \dots \ge \sigma_n \ge 0$为$A$的奇异值；当$m < n$时，对$i > m$，有$\sigma_i = 0$。

::: proposition prop:gdes-least-squares-constants (最小二乘法的常数) {lean="none: the proof needs singular values of matrices, which Mathlib does not link to smoothness constants"}
函数$f$关于@eq:gdes-ls是凸的且L-光滑，满足$L = \sigma_1^2$，且这是最小的这样的$L$。当且仅当$A$的秩为$n$时，它是强凸的，此时最佳模数为$\mu = \sigma_n^2$，所以
$$ \kappa = \frac{L}{\mu} = \Big( \frac{\sigma_1}{\sigma_n} \Big)^2 . $$
:::

::: proof
黑塞矩阵$A^{\mathsf T} A$与$x$无关。由奇异值分解（@thm:svd）得$A = U \Sigma V^{\mathsf T}$，其中$U$和$V$是正交的，所以$A^{\mathsf T} A = V (\Sigma^{\mathsf T} \Sigma) V^{\mathsf T}$，而$A^{\mathsf T} A$的特征值为$\sigma_1^2, \dots, \sigma_n^2$。因此$\sigma_n^2 I \preceq A^{\mathsf T} A \preceq \sigma_1^2 I$，且特征向量$v_1$和$v_n$表明这两个界都无法改进。所以$f$是凸函数，由@prop:cvxf-hessian-bounds得$L = \sigma_1^2$。若秩为$n$，则$\sigma_n > 0$，同一命题给出$\mu = \sigma_n^2$。若秩小于$n$，则存在$v \ne 0$使$Av = 0$。此时对所有$s$都有$f(x + sv) = f(x)$，所以$f$在一条直线上取常值，而强凸函数不可能如此。
:::

若$A$是方阵且可逆，比值$\sigma_1 / \sigma_n$是条件数$\kappa(A)$，所以$f$的条件数是$\kappa(A)^2$。由@cor:gdes-iteration-count可知，$\kappa(A) = 10^3$意味着每位数约需$2.3 \cdot 10^6$步，步长为$1/L$。

岭惩罚加上$\frac{\lambda}{2} \lVert x \rVert^2$，其中$\lambda > 0$：
$$ f_\lambda(x) = \frac12 \lVert Ax - b \rVert^2 + \frac{\lambda}{2} \lVert x \rVert^2 , \qquad \nabla^2 f_\lambda = A^{\mathsf T} A + \lambda I . $$ {#eq:gdes-ridge}
黑塞矩阵的特征值增加$\lambda$，所以对每个$A$，$f_\lambda$都是强凸的，且
$$ \kappa = \frac{\sigma_1^2 + \lambda}{\sigma_n^2 + \lambda} \le 1 + \frac{\sigma_1^2}{\lambda} . $$
$\lambda$越大，收敛速度越快，但极小值点离最小二乘解越远。

函数`LeastSquares`（在包`gradient`中）把$\nabla f(x)$计算为$A^{\mathsf T} r$，残差为$r = Ax - b$。每步做一次与$A$的乘法、一次与$A^{\mathsf T}$的乘法，且从不构造矩阵$A^{\mathsf T} A$。

## 兰德韦伯迭代

取固定步长$t$时，@eq:gdes-ls上的梯度下降迭代为
$$ x_{k+1} = x_k - t A^{\mathsf T} (A x_k - b) . $$ {#eq:gdes-landweber}
这就是[兰德韦伯迭代]{.idx}，L. 兰德韦伯在 1951 年用一阶积分方程研究过它 [@landweber1951]。

奇异值分解可以解出@eq:gdes-landweber的闭式解。设$r$为$A$的秩，写出$A = \sum_{i = 1}^{r} \sigma_i u_i v_i^{\mathsf T}$，其中$u_1, \dots, u_r$在$\mathbb{R}^m$中正交归一，而$v_1, \dots, v_n$是$\mathbb{R}^n$的正交基。令$z_i = v_i^{\mathsf T} x$，$c_i = u_i^{\mathsf T} b$。对$i \le r$，有$v_i^{\mathsf T} A^{\mathsf T} (Ax - b) = \sigma_i (\sigma_i z_i - c_i)$；对$i > r$，向量$v_i$在$A$的零空间中，所以$v_i^{\mathsf T} A^{\mathsf T} = (A v_i)^{\mathsf T} = 0$。在这些坐标下，迭代分解为$n$个标量迭代：
$$ z_{k+1, i} - \frac{c_i}{\sigma_i} = (1 - t \sigma_i^2) \Big( z_{k, i} - \frac{c_i}{\sigma_i} \Big) \quad (i \le r) , \qquad z_{k+1, i} = z_{k, i} \quad (i > r) . $$
由$x_0 = 0$得到
$$ x_k = \sum_{i = 1}^{r} \varphi_i^{(k)} \, \frac{u_i^{\mathsf T} b}{\sigma_i} \, v_i , \qquad \varphi_i^{(k)} = 1 - (1 - t \sigma_i^2)^k . $$ {#eq:gdes-filter}
设 $0 < t < 2 / \sigma_1^2 = 2/L$。则对每一个 $i \le r$，都有 $\lvert 1 - t \sigma_i^2 \rvert < 1$，因此每个 $\varphi_i^{(k)}$趋近于 $1$，且 $x_k$趋近于 $\sum_{i \le r} (u_i^{\mathsf T} b / \sigma_i) v_i = A^{+} b$。由 @thm:pseudoinverse可知，这是最小二乘解中的最小范数解，即伪逆给出的解。当秩小于 $n$时这也成立，因为迭代过程始终位于 $v_1, \dots, v_r$的张成空间内。

当$t \le 1/L$时，所有因子都在$[0, 1]$中。和式@eq:gdes-filter是 C3（@eq:svdc-filtered）意义下的滤波解，而$\varphi_i^{(k)}$是它的滤波因子。当$t \sigma_i^2 k$较小时，$\varphi_i^{(k)} \approx k t \sigma_i^2$；当它较大时，$\varphi_i^{(k)} \approx 1$。岭惩罚项@eq:gdes-ridge给出的滤波因子是$\sigma_i^2 / (\sigma_i^2 + \lambda)$（@thm:svdc-filter，其中用$\lambda^2$代替$\lambda$），同样有两种情形，转变点在$\sigma_i^2 = \lambda$。所以$k$步大致相当于参数为$\lambda = 1/(tk)$的岭惩罚：步数是一个正则化参数 [@hansen2010]。

## 提前停止

假设数据来自一个真实解 $\bar x$，并存在误差：$b = A \bar x + e$。对于一个平方可逆矩阵 $A$，
$$ A^{-1} b = \bar x + \sum_{i = 1}^{n} \frac{u_i^{\mathsf T} e}{\sigma_i} \, v_i . $$
当某些$\sigma_i$非常小时，精确解没有用处。@eq:gdes-filter的滤波因子抑制这些成分：成分$i$在$x_k$中的噪声项大小为$\varphi_i^{(k)} \lvert u_i^{\mathsf T} e \rvert / \sigma_i$，由伯努利不等式$\varphi_i^{(k)} \le k t \sigma_i^2$，这一大小至多为$k t \sigma_i \lvert u_i^{\mathsf T} e \rvert$。早期的迭代值拟合那些$\sigma_i$较大的成分，而$\sigma_i$较小的成分大约要经过$1/(t \sigma_i^2)$步之后才被纳入。误差$\lVert x_k - \bar x \rVert$先下降，随后上升。这种行为称为[半收敛]{.idx}。

我们在阶数为$10$的希尔伯特矩阵$H$上进行测试，其元素为$h_{ij} = 1/(i + j - 1)$。其奇异值等于其特征值，从$\sigma_1 = 1.7519$递减到$\sigma_{10} = 1.09 \cdot 10^{-13}$，因此$\kappa \approx 2.6 \cdot 10^{26}$和@thm:gdes-strong-rate无实际意义。设$\bar x = (1, \dots, 1)$和$b = H \bar x + e$，其中$e_i = 0.01 (-1)^{i + 1} \lVert H \bar x \rVert / \sqrt{10}$，误差为百分之 one。精确解$H^{-1} b$的误差为$\lVert H^{-1} b - \bar x \rVert \approx 2.9 \cdot 10^{11}$。

带有$t = 1/L$的$x_0 = 0$梯度下降效果更好。误差在$\sqrt{10}$处为$k = 0$，在$1.23$处为$k = 10$，在$0.339$处为$k = 1000$，最少在$0.191$处为$k = 2949$，之后增长到$1.16$处的$k = 10^5$和$4.77$处的$k = 10^6$（`TestSemiconvergence`）。@fig:gdes-least-squares（a）绘制了误差，（b）部分对此进行了解释。在$k = 2949$处，滤波因子经过$\frac12$附近$\sigma = \sigma_1 \sqrt{(\log 2)/k} \approx 0.027$，因此仅拟合前三个最大的奇异值：$1.75$、$0.343$和$0.0357$。其余七个奇异值主要携带噪声，被保留下来。经过$10^6$步后，截断点接近$0.0015$，再有一个噪声成分进入。

::: figure fig:gdes-least-squares {fig=c4-gdes-least-squares width=0.95}
步长为$1/L$的梯度下降法作用于$\frac12 \lVert Hx - b \rVert^2$，其中$H$是阶数为$10$的希尔伯特矩阵，且$b$带有1%的误差。（a）误差$\lVert x_k - \bar x \rVert$随$k$变化的对数坐标图。（b）滤波因子$\varphi(\sigma) = 1 - (1 - \sigma^2/L)^k$在$k = 10$、$2949$和$10^6$时的图像，其中圆点标出了$H$在$k = 2949$时的十个奇异值。
:::

实际上 $\bar x$ 是未知的，必须从数据中选择停止点。假设误差 $e$ 的大小 $\delta$ 是已知的。根据[不一致原理]{.idx}，在第一个满足 $\lVert A x_k - b \rVert \le \tau \delta$ 的 $k$ 处停止，其中 $\tau$ 是略大于 $1$ 的固定值。拟合数据的精度不应超过噪声水平。Hansen 描述了这一规则及其他方法 [@hansen2010]。@sec:gdes-link-c1 比较了 Landweber 迭代法与求解正规方程组的方法。

::: check chk:gdes-least-squares
设$A = \operatorname{diag}(2, \frac12)$，$b = (2, 1)$。求$f(x) = \frac12 \lVert Ax - b \rVert^2$的$L$、$\mu$和$\kappa$，以及最小化点。以$t = 1/L$的步长从$x_0 = 0$出发，写出 Landweber 迭代的闭式表达式。经过多少步后，第二个坐标至少达到其极限值的一半？
:::
