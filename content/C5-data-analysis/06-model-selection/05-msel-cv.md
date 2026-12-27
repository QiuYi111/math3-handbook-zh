---
title: 交叉验证
---

交叉验证留出一部分训练数据，用其余数据拟合，再在被留出的部分上衡量拟合效果。P2 每次只留出一行，就是这样做的（@def:ols-loocv）。本节留出更大的部分，并把@thm:ols-loocv-shortcut的简捷公式推广到带惩罚的拟合。

## k折交叉验证

::: definition def:msel-kfold (k折交叉验证)
把行$1, \dots, n$分成$k$份大小几乎相等的折，并令$\kappa(i)$为行$i$所在的折。令$\hat f^{-j}$为用折$j$以外的行拟合得到的函数。**k折交叉验证**误差为
$$ \operatorname{CV} = \frac{1}{n} \sum_{i=1}^n L\big(y_i, \hat f^{-\kappa(i)}(x_i)\big) . $$ {#eq:msel-kfold}
:::

::: lean def:msel-kfold
:::

当$k = n$时，每折只有一行，交叉验证就是 P2 的留一误差。每次拟合用$n(k-1)/k$行，所以交叉验证估计的是用比现有数据更少的行拟合时的测试误差。当$k = 5$或$k = 10$时，这个偏差很小，而且做$k$次拟合的开销比做$n$次小。

::: algorithm alg:msel-kfold (k折交叉验证)
数据、折数 $k$、随机种子和拟合规则。
1. 用该随机种子创建一个随机数生成器，为每一行抽取一个均匀分布的数
2. 把从 0 数起排名为$r$的行分到第$(r \bmod k) + 1$折
3. 对于$j = 1, \dots, k$：
4. | 用折$j$以外的行按规则拟合
5. | 把该拟合在折$j$每一行上的损失加进总和，并记下折平均损失$e_j$
6. 返回总和除以$n$所得的商，以及$e_1, \dots, e_k$
:::

`examples/C5/selection/selection.go`中的函数`KFold`执行第3到第6行。它的拟合规则接收训练行，并返回在留出行上的损失：

```go file=examples/C5/selection/selection.go region=kfold
n := len(fold)
total, errs := 0.0, make([]float64, k)
for j := range k {
    var train, held []int
    for i, f := range fold {
        if f == j {
            held = append(held, i)
        } else {
            train = append(train, i)
        }
    }
    loss := fit(train) // fit on the other folds
    for _, i := range held {
        l := loss(i)
        total += l
        errs[j] += l / float64(len(held))
    }
}
```

对@sec:msel-opening中的 50 辆训练汽车，我们取$k = 10$，随机种子取 6，所以每折有 5 辆车（@fig:msel-folds）。第一折包含训练汽车中按文件顺序排列的第 2、6、17、30 和 48 辆。

::: figure fig:msel-folds {fig=c5-msel-folds width=0.85}
10折交叉验证中50辆训练汽车的10折划分。每行代表一轮，每列代表一辆车，按文件顺序排列。每行中的五个深色方块是该轮中被留出的汽车，每辆车恰好被留出一次。
:::

各多项式在交叉验证中的误差，1 次为 28.0，2 次时最小，为 26.6。此后起伏上升，到 12 次时为$5.5 \cdot 10^{7}$。所以交叉验证选择 2 次，和测试集一样，而且没用任何测试汽车。但它的值 26.6 与测试误差 19.1 相差较大。在 50 辆训练汽车上，各点比测试汽车更分散地分布在曲线周围：即使 2 次多项式的训练误差也有 22.8。每折 5 辆车，估计值的波动较大；@exr:msel-cars-folds用其他随机种子重复了这一选择。

## 带惩罚最小二乘法的简捷公式

留一法交叉验证需要 $n$ 次拟合。对于最小二乘法，仅需一次拟合，由 @thm:ols-loocv-shortcut 可知。同样的结论也适用于带有二次惩罚的最小二乘法，这包括岭回归和平滑样条。

设$X$为$n \times p$矩阵，其各行是$x_i^{\mathsf T}$；设$\Omega$为对称半正定的$p \times p$矩阵，且设$\lambda \ge 0$。拟合最小化
$$ Q(b) = \sum_{i=1}^n (y_i - x_i^{\mathsf T} b)^2 + \lambda\, b^{\mathsf T} \Omega b . $$ {#eq:msel-penalized}
若$A = X^{\mathsf T} X + \lambda\Omega$可逆，则极小点是$\hat b = A^{-1} X^{\mathsf T} y$，且$\hat y = S y$，其中$S = X A^{-1} X^{\mathsf T}$。岭回归取$\Omega = I$；若截距项不惩罚，则取$I$，其中截距项的取值为 0。

::: theorem thm:msel-smoother-loocv (二次惩罚的留一法捷径)
设$A$可逆，对每个$i$，设$A_{-i} = A - x_i x_i^{\mathsf T}$可逆。设$\hat b_{-i}$在不包含第$i$行的条件下最小化@eq:msel-penalized，并设$\hat y_{-i} = x_i^{\mathsf T} \hat b_{-i}$。则$S_{ii} < 1$且
$$ y_i - \hat y_{-i} = \frac{y_i - \hat y_i}{1 - S_{ii}} . $$ {#eq:msel-loocv-shortcut}
:::

::: proof
矩阵$A$和$A_{-i}$半正定且可逆，因此是正定的。由矩阵行列式引理，$\det A_{-i} = \det A \,(1 - x_i^{\mathsf T} A^{-1} x_i)$。两个行列式都是正的，所以$S_{ii} = x_i^{\mathsf T} A^{-1} x_i < 1$。

设$Q_{-i}$为@eq:msel-penalized去掉第$i$行的项后的目标函数。它的海森矩阵是$2A_{-i}$，所以$\hat b_{-i}$是它的唯一极小点。设$z$为把$y$中的$y_i$换成$\hat y_{-i}$后的结果，设$Q_z$为把@eq:msel-penalized中的$y$换成$z$后的结果。对每个$b$，
$$ Q_z(b) = Q_{-i}(b) + (\hat y_{-i} - x_i^{\mathsf T} b)^2 \ge Q_{-i}(b) \ge Q_{-i}(\hat b_{-i}) = Q_z(\hat b_{-i}) . $$
所以$\hat b_{-i}$使$Q_z$最小，并且$\hat b_{-i} = A^{-1} X^{\mathsf T} z$。于是$Sz$的第$i$行是
$$ \hat y_{-i} = \sum_{j \ne i} S_{ij} y_j + S_{ii} \hat y_{-i} = \hat y_i - S_{ii} y_i + S_{ii} \hat y_{-i} . $$
所以$\hat y_i - \hat y_{-i} = S_{ii}(y_i - \hat y_{-i})$。用$y_i - \hat y_{-i}$减去等式两边，得$y_i - \hat y_i = (1 - S_{ii})(y_i - \hat y_{-i})$。再除以$1 - S_{ii} > 0$。
:::

::: lean thm:msel-smoother-loocv
:::

::: algorithm alg:msel-loocv-smoother (带惩罚拟合的留一误差)
$X$、$y$、$\Omega$和$\lambda$，且$A = X^{\mathsf T} X + \lambda\Omega$可逆。
1. 分解出$A$的因子，并求解$A\hat b = X^{\mathsf T} y$
2. 对于$i = 1, \dots, n$：
3. | $\hat y_i \leftarrow x_i^{\mathsf T} \hat b$，解$Aw = x_i$，并$S_{ii} \leftarrow x_i^{\mathsf T} w$
4. | $r_i \leftarrow (y_i - \hat y_i)/(1 - S_{ii})$
5. 返回 $\frac{1}{n} \sum_i r_i^2$
:::

函数`FitPenalized`和`LOOShortcut`分别完成第1到第3行以及第4和第5行。测试`TestLOOShortcut`对全部 392 辆汽车拟合 10 次岭回归，取$\lambda = 1$，截距项不惩罚。简捷公式得到的 392 个残差，与把$10^{-9}$进行 392 次显式重新拟合的结果一致。

::: pitfall pit:msel-knn-shortcut (这一简捷公式不适用于最近邻法)
在设计点处的k近邻拟合是一个线性平滑器。对于不同的设计点，第$i$行是其自身的最近邻，因此$S_{ii} = 1/k$。但该拟合并不最小化像@eq:msel-penalized这样的准则，且当去掉第$i$行时，邻近点集合会发生变化。式@eq:msel-loocv-shortcut右边是$k - 1$个其他行均值的残差，而不是$k$个最近邻（@exr:msel-knn-shortcut）的残差。
:::

## 广义交叉验证

捷径需要每一个$S_{ii}$。广义交叉验证只需要它们的和。

::: definition def:msel-gcv (广义交叉验证)
对于线性平滑器 $\hat y = Sy$ 与 $\operatorname{tr} S < n$，其**广义交叉验证**误差为
$$ \operatorname{GCV} = \frac{1}{n} \sum_{i=1}^n \Big(\frac{y_i - \hat y_i}{1 - \operatorname{tr}(S)/n}\Big)^2 . $$
:::

::: lean def:msel-gcv
:::

它把@eq:msel-loocv-shortcut中的每个$S_{ii}$用其均值代替。Golub、Heath和Wahba证明：GCV是对数据进行旋转，使$S$的所有对角元都等于[@golub1979]（@exr:msel-gcv-rotation）之后的留一误差。对于岭回归，迹是$1 + \operatorname{df}(\lambda)$，SVD可一次给出所有$\lambda$对应的值。当$\operatorname{tr}(S)/n$较小时，它接近Cp（@exr:msel-gcv-ls）。

::: algorithm alg:msel-gcv (广义交叉验证)
$y$，拟合值$\hat y = Sy$和$\operatorname{tr} S$。
1. $\operatorname{RSS} \leftarrow \sum_i (y_i - \hat y_i)^2$
2. 返回$(\operatorname{RSS}/n) / (1 - \operatorname{tr}(S)/n)^2$
:::

在50辆训练车中，留一法误差在二阶时最小，为26.4，GCV在二阶时最小，为25.8。三种估计方法均选择二阶。

## 一标准误差法则

交叉验证误差是$k$个折误差$e_j$的均值，它们的离散程度给出标准误差
$$ \operatorname{se} = \frac{s_e}{\sqrt k} , $$
其中$s_e$是$e_1, \dots, e_k$的样本标准差。这忽略了各折共享训练行，所以只是粗略参考。一标准误差法则取最小的交叉验证误差及其标准误差，选择误差不超过二者之和的最简单模型。

我们这样为葡萄酒的 lasso 选择权重（@fig:msel-cv-curve）。网格包含第 4 章的 100 个权重，从$\lambda_{\max} = 0.39$到$\lambda_{\max}/1000$。折由种子 6 生成。每一折都用本折训练行的均值和尺度来标准化测量值，因此留出的行不参与拟合。

::: figure fig:msel-cv-curve {fig=c5-msel-cv-curve width=0.85}
1199 个训练葡萄酒样本上，lasso 的 10 折交叉验证误差随权重变化的曲线；权重为对数刻度，向右递减；每第 4 个权重值处标有 ±1 个标准误差的线。水平虚线为最小误差加上其标准误差。竖直虚线标出最小误差处$\lambda = 0.0042$，以及一标准误差法则选择处$\lambda = 0.045$，即曲线首次达到水平线的位置。
:::

在$\lambda_{\max}$处误差为 0.66，此时所有系数均为 0。误差在$\lambda = 0.00422$处最小：为 0.422，标准误差为 0.013，有 10 个非零系数。一标准误差法则改选$\lambda = 0.0453$，有 7 个非零系数：固定酸度、挥发性酸度、氯化物、总二氧化硫、pH 值、硫酸盐和酒精度。在 400 个测试葡萄酒上，两种选择的测试误差分别为 0.435 和 0.434。较简单的模型预测效果一样好，而且这次测试集未参与模型选择。

::: check chk:msel-cv
1. 在有$n = 1000$行的情况下，每一轮10折交叉验证使用多少行？
2. 对于有$p$列的最小二乘拟合，$S_{ii}$的平均值是多少？
3. 为何每次折叠都要以其自身的训练行来标准化测量值？
:::
