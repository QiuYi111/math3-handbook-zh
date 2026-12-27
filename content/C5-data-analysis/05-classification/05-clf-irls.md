---
title: 牛顿法与迭代重加权最小二乘
---

对数似然函数@eq:clf-loglik没有闭式解。其海森矩阵已知且负定，因此牛顿法是自然的选择。每次牛顿迭代实际上都是一个加权最小二乘拟合。

## 牛顿步作为最小二乘法

设$X$满列秩，$\beta$为当前点，且$\eta_i = x_i^T \beta$、$p_i = \sigma(\eta_i)$、$w_i = p_i (1 - p_i) > 0$。工作响应为
$$ z_i = \eta_i + \frac{y_i - p_i}{w_i} . $$

::: theorem thm:clf-irls-newton (牛顿步是加权最小二乘拟合)
对数似然@eq:clf-loglik的牛顿步$\beta^+ = \beta - (\nabla^2 \ell(\beta))^{-1} \nabla \ell(\beta)$是下式的唯一最小值点
$$ \sum_{i=1}^n w_i \big( z_i - x_i^T b \big)^2 , \qquad \text{that is} \qquad \beta^+ = (X^T W X)^{-1} X^T W z . $$
:::

::: proof
由@eq:clf-gradient可知，牛顿步为$\beta^+ = \beta + (X^T W X)^{-1} X^T (y - p)$。由于$W z = W X \beta + (y - p)$，故有$X^T W z = X^T W X \beta + X^T (y - p)$，因此$(X^T W X)^{-1} X^T W z = \beta^+$。加权平方和是关于$b$的严格凸二次函数，因为$X^T W X$是正定矩阵。其最小值点满足正规方程$X^T W X \, b = X^T W z$，即为$\beta^+$。
:::

::: lean thm:clf-irls-newton
:::

牛顿法在每一步都重新拟合一个加权最小二乘问题，其中权重和工作响应来自上一次的拟合结果。这种方法称为迭代重加权最小二乘（IRLS）。第二章中曾使用过相同名称@def:linm-irls，当时权重来自残差。而在这里，权重来自$Y_i$的方差$p_i (1 - p_i)$。

Hessian $-X^T W X$与$y$无关，因此等于其期望值，即负的费舍尔信息。牛顿法此时等同于费舍尔评分法（@prop:mle-fisher-scoring）。这同样适用于指数族在其自然参数下的每一类情况。

我们还允许岭惩罚，本节末尾会用到。设$D$为对角矩阵，其中$D_{11} = 0$、当$j \ge 2$时$D_{jj} = 1$，因此截距不被惩罚，并设
$$ \ell_\lambda(\beta) = \ell(\beta) - \tfrac{\lambda}{2} \beta^T D \beta , \qquad \lambda \ge 0 . $$ {#eq:clf-ridge}
同样的计算表明，$\ell_\lambda$的牛顿步满足$(X^T W X + \lambda D) \beta^+ = X^T W z$。

::: algorithm alg:clf-irls (逻辑模型的迭代重加权最小二乘法（IRLS）)
输入：$n \times q$矩阵$X$，第一列为1，类别$y_i \in \{0, 1\}$，惩罚$\lambda \ge 0$，容差$\varepsilon$，以及步数上限。
1. 设$\beta = 0$。
2. 对每一个$i$，计算$\eta_i = x_i^T \beta$、$p_i = \sigma(\eta_i)$、$w_i = p_i (1 - p_i)$和$u_i = w_i z_i = w_i \eta_i + y_i - p_i$。
3. 计算$A = X^T W X + \lambda D$和$b = X^T u$。
4. 用Cholesky分解求解$A \beta^+ = b$，并设$\beta = \beta^+$。
5. 当$|\nabla \ell_\lambda(\beta)| < \varepsilon$或达到步数上限时停止。否则转到第2步。
:::

每步构形$A$需要$O(n q^2)$次运算，求解需要$O(q^3)$次运算。函数`IRLS`按如下方式执行第2至第4步。

```go file=examples/C5/classify/logistic.go region=clf-irls
A := make([][]float64, q)
for a := range A {
    A[a] = make([]float64, q)
    if a > 0 {
        A[a][a] = lambda
    }
}
b := make([]float64, q)
for i, x := range D {
    eta := dot(beta, x)
    p := Sigmoid(eta)
    w := p * (1 - p)
    u := w*eta + float64(y[i]) - p // u_i = w_i z_i
    for a := 0; a < q; a++ {
        b[a] += x[a] * u
        for c := 0; c < q; c++ {
            A[a][c] += w * x[a] * x[c]
        }
    }
}
next, err := solve(A, b)
```

## 二次收敛性

在400个训练肿瘤的10个平均测量值上，IRLS从$\ell(0) = -400 \log 2 = -277.26$开始。10步后到达$\ell(\hat\beta) = -54.0822$，梯度范数约为$10^{-13}$。第6至第9步的梯度范数依次为$0.414$、$2.13 \times 10^{-2}$、$6.27 \times 10^{-5}$、$5.17 \times 10^{-10}$。每一个约为前一个平方的0.13倍，这正是@thm:qnwt-local-quadratic的二次收敛性。

梯度上升不需要海森矩阵。由于$X^T W X \preceq \frac14 X^T X$，步长$4 / \lambda_{\max}(X^T X)$是安全的。其误差$\ell(\hat\beta) - \ell$在10步后仍为23.0，100步后为5.81，100000步后为0.090。半径、周长和面积近似共线，使海森矩阵严重病态，梯度步只能沿其平坦方向缓慢前进。@fig:clf-newton比较了这两种方法。

::: figure fig:clf-newton {fig=c5-clf-newton width=0.95}
误差$\ell(\hat\beta) - \ell$随步数$s$的变化，与$s + 1$对比，均为对数坐标；数据为训练肿瘤的10个平均测量值。IRLS（实心点）在8步内从223降到低于$10^{-9}$。梯度上升（实线）在100000步后仍为0.090。
:::

## 第一步

在$\beta = 0$处，每个$p_i$都是$1/2$，每个$w_i$都是$1/4$，因此$z_i = 4 (y_i - \frac12)$。各权重相等，由@thm:clf-irls-newton可知，第一步是$z_i$对$X$的普通最小二乘拟合。该拟合已经找出LDA的方向。

::: proposition prop:clf-first-step (第一轮IRLS步骤沿LDA进行。)
设有两个类别，均值分别为$\hat\mu_0 \ne \hat\mu_1$，@sec:clf-lda的类内矩阵$S_W$为正定矩阵。则从$\beta = 0$出发、取$\lambda = 0$的第一步IRLS的斜率为$c \, S_W^{-1} (\hat\mu_1 - \hat\mu_0)$，其中$c > 0$为某个数。
:::

::: proof
记不含前导1的测量值为$x_i$，令$d = \hat\mu_1 - \hat\mu_0$，并设$m = n_0 n_1 / n$。带截距时，对应响应$r_i$的最小二乘斜率$\gamma$满足$S \gamma = \sum_i (x_i - \bar x) r_i$，其中$S = \sum_i (x_i - \bar x)(x_i - \bar x)^T$。记$x_i - \bar x = (x_i - \hat\mu_{y_i}) + (\hat\mu_{y_i} - \bar x)$。交叉项为零，因为每一类内偏差之和为零，因此$S = S_W + B$。由@prop:clf-fisher-lda和$B = m \, d d^T$可知，$S$正定。

对于$r_i = 4 y_i - 2$，常数$-2$消失，因为$\sum_i (x_i - \bar x) = 0$。右边变为$4 n_1 (\hat\mu_1 - \bar x) = 4 m d$。令$v = S_W^{-1} d$。然后
$$ S v = S_W v + m \, d \, (d^T v) = (1 + m \, d^T S_W^{-1} d) \, d , $$
所以 $\gamma = 4 m \, v / (1 + m \, d^T S_W^{-1} d)$。由于 $d^T S_W^{-1} d > 0$，因子 $c$为正数。
:::

::: lean prop:clf-first-step
:::

第一步先求得带最小二乘截距的@sec:clf-lda的Fisher方向。它在训练肿瘤样本上把$\ell$从$-277.26$提高到$-117.40$。它的截距与LDA阈值不同，但对569个肿瘤，它的判定和LDA完全相同：训练错误29个，测试错误9个。后续各步改变了方向；最大似然规则在训练集上错24个，在测试集上错12个（@sec:clf-logistic）。对训练集拟合得更好，并不能保证测试错误更小。

## 可分离的类别与岭惩罚

使用全部30个测量值时，两类可以分开（@sec:clf-logistic），IRLS无法收敛。迭代值沿一个分离方向越走越远。对数似然在10步后为$-0.64$，20步后为$-3.0 \times 10^{-5}$，30步后为$-1.3 \times 10^{-9}$，每步大约乘以$0.37 \approx e^{-1}$。离得很远时，沿该方向$\ell$的行为类似$-c \, e^{-a t}$，对这个函数做一次牛顿步会使$t$移动$1/a$。随后梯度检验在第32步终止程序，此时$|\beta| = 7378$。小梯度并不一定意味着到达了最大值。

如第4章的岭回归（@eq:rgl-ridge）那样，加入岭惩罚$\lambda > 0$可以解决这个问题。带惩罚的$\ell_\lambda$是@eq:clf-ridge的严格凹函数。当$|\beta| \to \infty$时，它趋于$-\infty$：惩罚项处理斜率，两个类别负责截距。因此$\ell_\lambda$有唯一的最大值点。取$\lambda = 1$时，对30个测量值做IRLS，9步后停止，此时$|\beta| = 3.63$，拟合出的规则在169个测试肿瘤上错2个。取$\lambda = 0.1$或$\lambda = 10$时，同样错2个。这是本章最好的测试结果。第4章用测试集选择权重（@sec:rgl-choose），下一章用交叉验证选择这类权重。

## 多类别

::: definition def:clf-softmax (Softmax函数与多项逻辑模型)
**softmax函数**把$\eta \in \mathbb{R}^K$映射为概率向量，其分量为
$$ \operatorname{softmax}(\eta)_k = \frac{e^{\eta_k}}{\sum_{l=1}^K e^{\eta_l}} . $$
类别$y_i \in \{1, \dots, K\}$的**多项逻辑模型**有系数向量$\beta_1, \dots, \beta_K \in \mathbb{R}^q$，并假定各$Y_i$相互独立，且$P(Y_i = k) = p_{ik} = \operatorname{softmax}(\eta_i)_k$，其中$\eta_{ik} = x_i^T \beta_k$。
:::

::: lean def:clf-softmax
:::

给每个$\beta_k$加上同一个向量不会改变概率，所以模型需要约束或惩罚项。我们对所有系数使用惩罚项$\frac{\lambda}{2} \sum_k |\beta_k|^2$，它选出一个解。当$K = 2$且$\beta_1 = 0$时，类别2在逻辑模型中扮演$y = 1$的角色。对数似然
$$ \ell(\beta_1, \dots, \beta_K) = \sum_{i=1}^n \Big( \eta_{i y_i} - \log \sum_{l=1}^K e^{\eta_{il}} \Big) $$
包含C4的对数和指数函数。加上惩罚项后，我们最大化$\ell_\lambda = \ell - \frac{\lambda}{2} \sum_k |\beta_k|^2$，做法与@eq:clf-ridge相同，但截距也要惩罚。

::: proposition prop:clf-softmax-hessian (多项逻辑对数似然的Hessian矩阵) {lean="none: this library has the gradient and the concavity, but not that the formula gives the second derivatives"}
$\ell$在$\beta_k$中的梯度是$\sum_i (\mathbf{1}\{y_i = k\} - p_{ik}) \, x_i$。Hessian矩阵的$(k, l)$块是
$$ \frac{\partial^2 \ell}{\partial \beta_k \, \partial \beta_l^T} = -\sum_{i=1}^n p_{ik} (\delta_{kl} - p_{il}) \, x_i x_i^T . $$
Hessian矩阵是半负定的，所以$\ell$是凹函数。
:::

证明见@exr:clf-softmax-hessian。加上惩罚项后，牛顿步要求解一个线性方程组，其矩阵是$H + \lambda I$，其中$-H$是该Hessian矩阵。

::: algorithm alg:clf-softmax-newton (多项逻辑模型的牛顿法)
输入：一个$n \times q$矩阵$X$，第一列为1；类别$y_i \in \{1, \dots, K\}$；惩罚项$\lambda > 0$；容差$\varepsilon$；以及步数上限。
1. 令每个$\beta_k = 0$。
2. 对每个$i$，计算$\eta_{ik} = x_i^T \beta_k$；对每个$\eta_{ik}$减去$\max_k \eta_{ik}$，再用softmax函数求出$p_{ik}$。
3. 组成梯度$g$，其分块为$g_k = \sum_i (\mathbf{1}\{y_i = k\} - p_{ik}) x_i - \lambda \beta_k$。
4. 组成$Kq \times Kq$矩阵$H + \lambda I$，其分块为@prop:clf-softmax-hessian中的分块，但不带负号。
5. 用Cholesky分解求解$(H + \lambda I) d = g$，并对每个$k$，把分块$d_k$加到$\beta_k$上。
6. 当$|g| < \varepsilon$时停止，或到达步数上限时停止。否则回到步骤2。
:::

第4步的代价为$O(n K^2 q^2)$，第5步的代价为$O(K^3 q^3)$。在步骤2中减去最大值，可以防止$e^{\eta}$溢出。

下面用数字识别来检验这个方法。第1章的1797个手写数字各有64个像素，我们把这些像素值除以16。用种子20260505打乱后，测试集有597个数字，训练集有1200个。这里$K = 10$，$q = 65$，所以步骤5的方程组有650个未知数。取$\lambda = 0.1$，牛顿法在8步内把$\ell_\lambda$从$-1200 \log 10 = -2763.10$提高到$-85.07$，最终梯度为$3.1 \times 10^{-9}$。在拟合点，对数似然$\ell$本身为$-37.81$。模型在训练数字上错3个，在597个测试数字上错23个，排序见@fig:clf-digits-confusion。

::: figure fig:clf-digits-confusion {fig=c5-clf-digits-confusion width=0.95}
多项逻辑模型（$\lambda = 0.1$）在597个测试数字上的混淆矩阵：行是真实数字，列是预测数字。对角线是574个正确判断，另有23个数字落在对角线外。最大的错误是4个“五”被判成“九”，3个“八”被判成“一”。
:::

当$\lambda = 0.01$时，模型在训练集上不出错，所以训练数字像肿瘤一样是可分离的。此时无惩罚估计不存在，因此又需要惩罚项。

::: check chk:clf-irls
1. 当$\eta_i = 0$且$y_i = 1$时，求工作响应$z_i$。
2. 为什么在不存在最大值时，梯度检验也能让IRLS在可分离的类别上停止？
3. 证明：对任意实数$c$，$\operatorname{softmax}(\eta + c \mathbf{1}) = \operatorname{softmax}(\eta)$。
:::
