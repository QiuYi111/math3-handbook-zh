---
title: 逻辑回归模型
---

在具有相同协方差的高斯类中，对数几率@eq:clf-lda-odds是$x$的仿射函数。估计贝叶斯分类器的第二种方法将此作为模型，并且不假设密度函数$f_k$的具体形式。

## 模型

我们有 $n$ 对 $(x_i, y_i)$ 和 $y_i \in \{0, 1\}$。我们在每个测量向量前加上第一个坐标 1，使得 $x_i \in \mathbb{R}^q$ 与 $q = p + 1$ 相对应，且第一个系数是截距。设 $X$ 为由 $x_i^T$ 构成的 $n \times q$ 矩阵，设 $\sigma(t) = 1 / (1 + e^{-t})$ 为逻辑函数。

::: definition def:clf-logistic-model (逻辑回归模型)
**逻辑回归模型**指出，$Y_1, \dots, Y_n$是独立的，其中
$$ P(Y_i = 1) = p_i = \sigma(x_i^T \beta) , \quad \text{that is} \quad \log \frac{p_i}{1 - p_i} = x_i^T \beta , $$
其中$\beta \in \mathbb{R}^q$是系数向量。拟合的分类器在$\sigma(x^T \hat\beta) > 1/2$时把$x$判为类别1，也就是在$x^T \hat\beta > 0$时。
:::

::: lean def:clf-logistic-model
:::

系数$\beta_j$是$x_j$每增加一个单位时对数几率的变化。因此$e^{\beta_j}$是几率变化的倍数。

用$\eta_i = x_i^T \beta$，对数似然为
$$ \ell(\beta) = \sum_{i=1}^n \big( y_i \log p_i + (1 - y_i) \log (1 - p_i) \big) = \sum_{i=1}^n \big( y_i \eta_i - \log (1 + e^{\eta_i}) \big) . $$ {#eq:clf-loglik}
放入$s_i = 2 y_i - 1 \in \{-1, 1\}$。每一项等于$-\log (1 + e^{-s_i \eta_i})$，因此$-\ell$是C4在边界$s_i \eta_i$处的逻辑损失之和@def:sgd-logistic-loss。C4通过随机梯度进行了最小化；在这里我们通过牛顿法最大化$\ell$。

::: proposition prop:clf-concave (对数似然函数是凹函数)
设 $p = (p_1, \dots, p_n)$ 和 $W = \operatorname{diag}(p_i (1 - p_i))$。函数 $\ell$ 的梯度和海森矩阵为
$$ \nabla \ell(\beta) = X^T (y - p) , \qquad \nabla^2 \ell(\beta) = -X^T W X . $$ {#eq:clf-gradient}
因此$\ell$是凹函数，当$X$满列秩时是严格凹函数。
:::

::: proof
由于$\sigma' = \sigma (1 - \sigma)$，项$y_i \eta - \log (1 + e^{\eta})$在$\eta$中的导数为$y_i - \sigma(\eta)$，二阶导数为$-\sigma(\eta)(1 - \sigma(\eta))$。由$\eta_i = x_i^T \beta$，链式法则得到梯度$\sum_i (y_i - p_i) x_i$和Hessian矩阵$-\sum_i p_i (1 - p_i) x_i x_i^T$。对于$v \in \mathbb{R}^q$，
$$ v^T X^T W X v = \sum_{i=1}^n p_i (1 - p_i) (x_i^T v)^2 \ge 0 . $$
每个权重都是正数。若$X$满列秩且$v \ne 0$，则$X v \ne 0$为正，其和也为正。对$-\ell$应用Hessian检验（@prop:cvxf-hessian-test）可得上述结论。
:::

::: lean prop:clf-concave
:::

海森矩阵与$y$无关。这一事实使得牛顿法和费舍尔打分法在@sec:clf-irls中成为同一种方法。

## 当估计值存在时

凹函数不一定达到其上确界。此处失败的原因在于数据本身。

::: theorem thm:clf-logistic-existence (阿尔伯特和安德森)
设$X$具有满列秩。若存在一个$b \ne 0$，使得
$$ x_i^T b \ge 0 \text{ for every } y_i = 1 \quad \text{and} \quad x_i^T b \le 0 \text{ for every } y_i = 0 . $$
若所有这些不等式都是严格的，则称之为完全分离；否则称为近似完全分离。最大似然估计$\hat\beta$恰好当各类未被分离时存在，且此时它唯一。
:::

::: proof
每一项@eq:clf-loglik、$-\log (1 + e^{-s_i \eta_i})$随着$s_i \eta_i$增加。假设班级由$b$分隔。则对所有$i$，有$s_i x_i^T b \ge 0$，因此$t \mapsto \ell(\beta + t b)$在$t \ge 0$上不递减，对每一个$\beta$成立。若$\beta$是极大值点，则对所有$t \in [0, 1]$有$\ell(\beta + t b) = \ell(\beta)$。这与@prop:clf-concave的严格凹性矛盾，因为$b \ne 0$。

假设各类别没有被分开。对于一个单位向量$b$，令$g(b) = \max_i (-s_i x_i^T b)$。那么$g(b) > 0$对每一个单位向量$b$成立：如果$g(b) \le 0$，则$b$会将类别分开。由于$g$在紧致的单位球面上连续，因此$g(b) \ge m > 0$在该球面上有界。将$\beta = r b$表示为$r = |\beta|$与$|b| = 1$之和。某些$i$满足$s_i \eta_i \le -r m$，因此该项至多为$-\log (1 + e^{r m}) < -r m$。其余各项均为负，故$\ell(\beta) < -r m$。所以集合$\{\beta : \ell(\beta) \ge \ell(0)\}$位于半径为$-\ell(0) / m = n \log 2 / m$的球内。该集合是闭且有界的，因此连续函数$\ell$在其上存在最大值，且该最大值也是在$\mathbb{R}^q$上的最大值。由于$\ell$是严格凹的，该最大值是唯一的。
:::

::: lean thm:clf-logistic-existence
:::

在分离条件下，当$t \to \infty$时，$\ell(\beta + t b)$趋近于其上确界。在完全分离下，该上确界为0，即一个给每个点以其自身类别的概率1的模型的值。

在@fig:clf-separation中，方向$b = (-2, 1, 1)$使类别0上的$x_1 + x_2 - 2$至多为$-0.46$，类别1上至少为$0.93$。沿该方向，$\ell(t b)$在$t = 0, 1, 2, 4, 8$处分别为$-27.73$、$-6.40$、$-1.86$、$-0.31$和$-0.028$。不存在最优的有限$\beta$。

::: figure fig:clf-separation {fig=c5-clf-separation width=0.95}
左图：两个各含20个点的模拟类别（种子20260503），服从协方差为$0.25 I$的正态分布，均值分别为$(0, 0)$（实心）和$(2, 2)$（空心）。直线$x_1 + x_2 = 2$将它们完全分离。右图：对数似然$\ell(t b)$在$b = (-2, 1, 1)$时取值为$-27.73$，随着$t = 0$趋近于0而增大，但从未达到0。
:::

肿瘤提供了真实案例。在所有30个测量值下，迭代公式@sec:clf-irls能正确分类全部400个训练肿瘤，因此完全分离了各类。根据@thm:clf-logistic-existence，对于30个测量值，最大似然估计不存在。每个肿瘤的30个数值提供了足够的空间，可以在153个恶性点与247个良性点之间通过一个超平面。

## 肿瘤拟合

在10个平均测量值下，按@sec:clf-opening所示进行标准化后，各类未被分离，估计存在。面积的最大系数为12.95，半径的为$-11.76$，周长的为5.36。这三个指标衡量同一细胞核的大小，且几乎共线。它们符号相反的大系数大部分相互抵消，因此单独看都没有意义。纹理的系数1.61更容易解读：在其他测量值不变时，纹理每多一个标准差，恶性几率乘以$e^{1.61} \approx 5.0$。截距为0.96，凹点的系数为2.03。

拟合的分类器在169个测试肿瘤上犯了12个错误，在400个训练肿瘤上犯了24个错误。在@fig:clf-logistic中，大多数肿瘤远离$\eta = 0$，在那里概率接近0或1。错误出现在曲线上升的带状区域。

::: figure fig:clf-logistic {fig=c5-clf-logistic width=0.95}
恶性概率的拟合值$\sigma(\eta)$随10个平均测量值的线性预测量$\eta = x^T \hat\beta$的变化。刻度为169个测试肿瘤，顶部为恶性，底部为良性；14个满足$\eta > 15$的恶性肿瘤位于右边缘之外。规则$\eta > 0$将9个良性肿瘤判为恶性，将3个恶性肿瘤判为良性。
:::

::: check chk:clf-logistic
1. 若$p = 0.8$，几率和对数几率各是多少？
2. 为什么海森矩阵$-X^T W X$与类别$y_i$无关？
3. 一条直线上有三个点，位置为$x = 1, 2, 3$，其类别分别为 0、1、0。带有截距时，最大似然估计是否存在？
:::
