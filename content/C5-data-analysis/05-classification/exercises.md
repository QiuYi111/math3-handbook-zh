---
title: 练习
---

::: exercise exr:clf-bayes-1d {level=1}
第0类服从均值为$a$的正态分布，第1类服从均值为$b > a$的正态分布，两者方差均为$s^2$，先验概率相等。求贝叶斯分类器，并证明$R^* = \Phi(-(b - a) / (2 s))$。
:::

::: exercise exr:clf-logit {level=1}
求$p = 0.1$、$0.5$和$0.99$的 logit$\log (p / (1 - p))$。证明 logit 是逻辑函数$\sigma$的反函数，并证明$\sigma(-t) = 1 - \sigma(t)$。
:::

::: exercise exr:clf-sens-spec {level=1}
根据@sec:clf-opening的混淆矩阵，求阈值规则的敏感性、特异性和错误率。患良性肿瘤的病人最关心哪个数？
:::

::: exercise exr:clf-penguins-two {level=1 compute=true}
保留阿德利企鹅和金图企鹅及其喙长和喙深数据。拟合LDA模型和逻辑回归模型，在点上绘制两个分类边界，并计算每种模型的训练误差。
:::

::: exercise exr:clf-cost-matrix {level=2}
设把一个$k$类点判为$l$类的代价为$C_{kl} \ge 0$，其中$C_{kk} = 0$。证明：把$x$判为使$\sum_k C_{kl} \, p_k(x)$最小的类别$l$，可以达到最小的期望代价。证明当$K = 2$时，这给出@prop:clf-cost-threshold。
:::

::: exercise exr:clf-concave {level=2}
证明@prop:clf-concave的逆命题：如果$X$没有满列秩，则$\ell$不是严格凹的。此时如果存在最大值点，它们是什么样子？
:::

::: exercise exr:clf-softmax-hessian {level=2}
证明@prop:clf-softmax-hessian。关于半正定性，说明对单个点来说，矩阵$\operatorname{diag}(p) - p p^T$满足$P(Y = k) = p_k$的随机单位向量$e_Y$的协方差矩阵。
:::

::: exercise exr:clf-first-step-midpoint {level=2}
在@prop:clf-first-step中，设两类大小相等，$n_0 = n_1$。证明从$\beta = 0$出发做第一步 IRLS 所得规则，恰好与 LDA 一样把$x$判为类别 1。
:::

::: exercise exr:clf-auc-small {level=2}
五个正例的分数为 0.9、0.8、0.6、0.6、0.3，四个负例的分数为 0.7、0.6、0.2、0.1。画出 ROC 曲线，并分别用@alg:clf-roc和数对的方法求 AUC。
:::

::: exercise exr:clf-digits-k {level=2 compute=true}
用@sec:clf-irls的划分，对数字数据集求 k-NN 在$k = 1, \dots, 15$时的测试误差。然后按训练集的均值和标准差对每个像素做标准化，去掉恒定像素，重复计算。为什么标准化在这里没有帮助？
:::

::: exercise exr:clf-ridge-path {level=2 compute=true}
用训练肿瘤的全部 30 个测量值，对$\lambda = 10^{-3}, 10^{-2}, \dots, 10^{2}$拟合惩罚逻辑模型@eq:clf-ridge。画出$|\beta|$、IRLS 步数和测试误差随$\lambda$变化的图。
:::

::: exercise exr:clf-lean-sigmoid {level=2 lean=true}
在 Lean 中使用 Mathlib，证明 sigmoid 函数（即逻辑函数）满足 $\sigma(-x) = 1 - \sigma(x)$。Mathlib 定义 `Real.sigmoid x = (1 + exp (-x))⁻¹`。

```lean
import Mathlib.Analysis.SpecialFunctions.Sigmoid

theorem clf_sigmoid_neg (x : ℝ) : Real.sigmoid (-x) = 1 - Real.sigmoid x := by
  sorry
```
:::

::: lean exr:clf-lean-sigmoid
:::

::: exercise exr:clf-tumour-four {level=2 compute=true}
用10个均值测量值及@sec:clf-opening的划分，计算 LDA、QDA、逻辑模型和5-NN 的测试误差。然后用全部30个测量值重复该过程，并对逻辑模型施加$\lambda = 1$的惩罚。
:::

::: exercise exr:clf-excess-risk {level=3}
对于两个类别，证明任意分类器$g$都满足$R(g) - R^* = E\big[ |2 p(X) - 1| \, \mathbf{1}\{g(X) \ne g^*(X)\} \big]$。由此推出，如果$\hat p$估计$p$，且$g$在$\hat p > 1/2$时判定为类别1，那么$R(g) - R^* \le 2 E |\hat p(X) - p(X)|$。
:::

::: exercise exr:clf-fisher-nearest-mean {level=3}
将@thm:clf-fisher的方向进行缩放，使得$w_j^T S_W w_j = 1$成立。证明$S_W^{-1} = \sum_j w_j w_j^T$，并证明当$\lambda_j = 0$成立时，$w_j^T \hat\mu_k$对所有$k$都相同。由此推出，在先验相等的条件下，LDA 将$x$判为在第一个$K - 1$判别坐标下、均值最接近的类别。
:::

::: exercise exr:clf-separation-limits {level=3}
一条直线上有四个点，带截距项。第0类为$x = -1$和$x = 0$，第1类为$x = 0$和$x = 1$。证明这种分离是准完全的，并且$\sup \ell = -2 \log 2$取不到。在完全分离的情况下，证明$\sup \ell = 0$。
:::

::: exercise exr:clf-auc-ranks {level=3}
将$n$个分数从小到大排序，相同得分的取它们秩的平均值，令$S_1$为正类样本的秩之和。证明 AUC 等于$\big( S_1 - n_1 (n_1 + 1) / 2 \big) / (n_0 n_1)$。
:::

::: exercise exr:clf-cover-hart {level=4 source=cover1967}
假设@prop:clf-cover-hart的极限$R_{\mathrm{NN}} = E[2 p(X)(1 - p(X))]$成立。用 Jensen 不等式证明界$R^* \le R_{\mathrm{NN}} \le 2 R^* (1 - R^*)$。对于$K$个类别，该极限为$E[1 - \sum_k p_k(X)^2]$；证明$R_{\mathrm{NN}} \le R^* (2 - K R^* / (K - 1))$。
:::

::: exercise exr:clf-albert-anderson {level=4 source=albert1984}
去掉@thm:clf-logistic-existence的秩条件。证明$\ell$有最大值点，当且仅当不存在满足$X b \ne 0$的$b$能将各类分开；并且此时最大值点构成一个集合$\hat\beta + \ker X$。
:::

## 讨论一下

- 一种肿瘤分类器在169个肿瘤中犯了9个错误。在信任它之前，你想知道它犯的是哪一类错误吗？
- 逻辑模型给出的是概率。医生应如何向患者解释恶性概率为0.3？
- 这些肿瘤来自20世纪90年代的一家医院。如果将分类器用于当今另一家医院的肿瘤，情况会有什么变化？
