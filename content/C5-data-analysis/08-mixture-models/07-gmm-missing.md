---
title: 通过EM算法处理缺失值
---

在有空缺的表格中，缺失的项目是隐变量。@sec:dmx-missing用均值和回归线填补了Auto MPG中6个缺失的马力值。本节采用EM方法进行填补。

## 模型

设$(x_i, y_i)$、$i = 1, \dots, n$为来自双变量正态分布的独立样本对，其均值为$\mu_x, \mu_y$，协方差矩阵的元素为$\sigma_{xx}, \sigma_{xy}, \sigma_{yy}$。每一个$x_i$都被观测到。对于集合$O$中的$i$，其值$y_i$被观测到；而对于集合$\mathcal{M}$中其他$m$个索引的$i$，其值缺失，且满足$1 \le m < n$。在给定$x$的条件下，值缺失是随机的，如@def:dmx-missing-mechanisms所示，且缺失机制的参数与正态分布的参数不同。因此，我们可以将观测值的似然函数最大化，如同孔洞模式是固定的[@rubin1976]。

双变量正态分布给出在已知$x$时$y$的直线关系。
$$ \beta = \frac{\sigma_{xy}}{\sigma_{xx}} , \qquad \tau^2 = \sigma_{yy} - \beta^2 \sigma_{xx} , $$ {#eq:gmm-cond}
在已知$x_i$的条件下，$y_i$的条件分布为正态分布，均值为$\mu_y + \beta (x_i - \mu_x)$，方差为$\tau^2$。

## 两步

完全数据对数似然关于五个和$x_i$、$y_i$、$x_i^2$、$x_i y_i$和$y_i^2$是线性的，因此E步将每个和用其条件期望代替。对于$i \in \mathcal{M}$，
$$ E(y_i \mid x_i) = \hat y_i = \mu_y + \beta (x_i - \mu_x) , \qquad E(y_i^2 \mid x_i) = \hat y_i^2 + \tau^2 , $$
用当前参数计算。对于$i \in O$，令$\hat y_i = y_i$。M 步把补全后的和当作正态样本做极大似然拟合，除数为$n$：
$$ \mu_y' = \frac1n \sum_i \hat y_i , \qquad \sigma_{xy}' = \frac1n \sum_i (x_i - \mu_x')(\hat y_i - \mu_y') , \qquad \sigma_{yy}' = \frac1n \sum_i (\hat y_i - \mu_y')^2 + \frac{m}{n} \tau^2 , $$
$\mu_x'$和$\sigma_{xx}'$是$x_i$的均值和方差。项$\frac{m}{n}\tau^2$是@sec:dmx-missing的回归填补所漏掉的部分：填补只是一个带有离散程度$\tau^2$的猜测。

::: algorithm alg:gmm-em-missing (缺失$y$的正态对数据的 EM 算法)
1. 配对数据，其中$y_i$在$i \in \mathcal{M}$处缺失，以及一个起点，例如均值填补后的均值和协方差。
2. 重复直到$\ell$的改变量小于容差：
3. | E 步：对于 $i \in \mathcal{M}$，$\hat y_i \leftarrow \mu_y + \beta (x_i - \mu_x)$；对于 $i \in O$，$\hat y_i \leftarrow y_i$
4. | M 步：用$\hat y_i$计算五个和，给$\hat y_i^2$的和加上$m \tau^2$，再用除数$n$求均值和协方差
5. 返回参数和填充项 $\hat y_i$
:::

```go file=examples/C5/mixture/missing.go region=gmm-em-missing
n := float64(len(x))
fill := make([]float64, len(x))
var sx, sy, sxx, sxy, syy float64
for i := range x {
    yi, extra := y[i], 0.0
    if math.IsNaN(yi) { // the E step: E(y | x) and E(y^2 | x) = E(y | x)^2 + tau^2
        yi, extra = d.Cond(x[i]), d.Tau2()
    }
    fill[i] = yi
    sx += x[i]
    sy += yi
    sxx += x[i] * x[i]
    sxy += x[i] * yi
    syy += yi*yi + extra
}
mx, my := sx/n, sy/n // the M step: the mean and covariance of the completed sums
next := Normal2{Mx: mx, My: my, Sxx: sxx/n - mx*mx, Sxy: sxy/n - mx*my, Syy: syy/n - my*my}
```

## EM的极限

记$d_i = x_i - \bar x$，其中$\bar x$是所有$n$个$x_i$的均值。设$\hat a + \hat b \, d$为仅用$O$中的指标把$y$对$d$做最小二乘拟合所得的直线，并设$\mathrm{RSS}_O$为其残差平方和。

::: theorem thm:gmm-missing-normal (EM 对一个带有缺失值的正态对进行处理) {lean="none: the theorem is about the iterates of EM for a normal pair, and Mathlib has no EM algorithm and no conditional moments of a bivariate normal law, which define its steps"}
假设$x_i$与$i \in O$并非全部相等，从$\tau^2 \ge 0$开始进行EM算法。

1. 第一步之后，$\mu_x = \bar x$和$\sigma_{xx} = \frac1n \sum_i d_i^2$出现，并保持不变。
2. 设$t \ge 1$时$\theta_t = (\mu_y, \beta)$，并设$\theta^* = (\hat a, \hat b)$。则$\theta_{t+1} - \theta^* = J (\theta_t - \theta^*)$，其中$J$是固定的$2 \times 2$矩阵，其特征值位于$[0, 1)$内。因此填补值$\hat y_i$趋于$\hat a + \hat b \, d_i$，即完全样本上的最小二乘填补值。
3. $\tau^2$趋近于$\tau_*^2 = \mathrm{RSS}_O / (n - m)$。一旦$\theta_t = \theta^*$，$\tau^2_{t+1} - \tau_*^2 = \frac{m}{n} (\tau^2_t - \tau_*^2)$。
:::

::: proof
第 1 部分成立，因为$x_i$都能观测到，所以 M 步在每一步都根据数据计算它们的均值和方差。

对于第 2 部分，取$t \ge 1$，使得$\mu_x = \bar x$和$\hat y_i = \mu_y + \beta d_i$对$i \in \mathcal{M}$成立。由于$\sum_i d_i = 0$，M 步和@eq:gmm-cond给出
$$ \mu_y' = \frac1n \sum_i \hat y_i , \qquad \beta' = \frac{\sigma'_{xy}}{\sigma'_{xx}} = \frac{\sum_i d_i \hat y_i}{\sum_i d_i^2} . $$
设 $u_i = (1, d_i)^{\mathsf T}$、$A = \sum_{i} u_i u_i^{\mathsf T} = \operatorname{diag}(n, \sum_i d_i^2)$ 和 $C = \sum_{i \in \mathcal{M}} u_i u_i^{\mathsf T}$。则两个方程变为
$$ A \, \theta_{t+1} = \sum_i u_i \hat y_i = \sum_{i \in O} u_i y_i + C \, \theta_t . $$
矩阵$B = A - C = \sum_{i \in O} u_i u_i^{\mathsf T}$是正定的，因为当$i \in O$时，$d_i$不全相等。在$O$上的最小二乘正规方程为$B \theta^* = \sum_{i \in O} u_i y_i$，所以$A \theta^* = \sum_{i \in O} u_i y_i + C \theta^*$。两式相减得$A(\theta_{t+1} - \theta^*) = C(\theta_t - \theta^*)$，所以$J = A^{-1} C$。这个矩阵与对称矩阵$A^{-1/2} C A^{-1/2}$有相同的特征值。对单位向量$v$和$w = A^{-1/2} v$，
$$ v^{\mathsf T} A^{-1/2} C A^{-1/2} v = \frac{w^{\mathsf T} C w}{w^{\mathsf T} A w} = \frac{w^{\mathsf T} C w}{w^{\mathsf T} C w + w^{\mathsf T} B w} \in [0, 1) , $$
所以特征值位于$[0, 1)$，以及$J^t \to 0$。

第3部分，对所有$i$写$r_i = \hat y_i - \mu_y' - \beta' d_i$。M步和@eq:gmm-cond得到$\tau^{2\prime} = \sigma_{yy}' - \beta'^2 \sigma_{xx}' = \frac1n \sum_i r_i^2 + \frac{m}{n} \tau^2$，即完整数据的均方残差加上E步中的项。一旦$\theta_t = \theta^*$，也$\theta_{t+1} = \theta^*$，此时$i \in \mathcal{M}$的残差为0，且$\sum_i r_i^2 = \mathrm{RSS}_O$。因此$\tau^{2\prime} = \mathrm{RSS}_O / n + \frac{m}{n} \tau^2$，其不动点为$\tau_*^2$，差值按$\frac{m}{n}$缩小。一般地，$\sum_i r_i^2 \to \mathrm{RSS}_O$当$\theta_t \to \theta^*$时成立，且具有收敛首项的相同递推关系给出极限。
:::

@exr:gmm-missing-factor显示这个极限是最大似然估计。

## 自动油耗（英里/加仑）

取398辆汽车的$x$重量和$y$马力，其中包含$m = 6$个空缺。从@prop:dmx-mean-imputation的均值填补开始，其中$\ell = -4964.4461$。经过5步后，EM算法达到$\ell = -4964.3451$，斜率分别为$\beta = 0.039177$和$\tau^2 = 373.25$，其值等于$\hat b$和$\mathrm{RSS}_O / 392$，对应392辆完整汽车。这六次填补是回归线在@sec:dmx-missing中的结果。

| 马力的估计值 | 均值 | 方差 | 与重量的相关性 |
| --- | --- | --- | --- |
| 392辆完整汽车 | 104.47 | 1481.57 | 0.8645 |
| 均值填补 | 104.47 | 1459.18 | 0.8606 |
| EM | 104.19 | 1474.89 | 0.8639 |

方差使用除数$n - 1$，如@sec:dmx-missing所示。EM的均值较低，因为有缺失值的汽车较轻（@fig:gmm-missing）。

::: figure fig:gmm-missing {fig=c5-gmm-missing width=0.85}
Auto MPG数据集中392辆完整汽车的马力对重量散点图，以及最小二乘直线$-12.18 + 0.03918 \cdot \mathrm{weight}$。六辆缺少马力数据的汽车各显示两次：空心点位于均值填补值104.47处，实心点位于直线上的EM填补值处。条形从每个EM填补值向上、向下各延伸一个条件标准差$\tau = 19.32$。
:::

定理中的矩阵$J$给出收敛速率。其左上角元素为$\frac{m}{n} = 0.0151$，即$y$缺失值的比例。其最大特征值为0.0209。$\beta$相邻两步误差之比趋近于该值。若$y$中一半的值缺失，$\tau^2$的误差每步只会缩小为原来的$\frac12$倍。

::: check chk:gmm-missing
1. 为什么这个模型的EM方法在第一步之后，$\mu_x$和$\sigma_{xx}$永远不会改变？
2. 对于Auto MPG数据，EM在填补值的平方和上增加了什么？为什么？
3. 一个数据集中有40%的$y$值缺失。在接近极限时，$\tau^2$的误差大约每步减少多少？
:::

## 相关链接：EM与相对熵 {#sec:gmm-link-p3 link=P3}

@sec:gmm-em的证明使用了有限个潜在值上的求和。对于P3的相对熵，恒等式$\ell(\theta) - F(q, \theta) = D(q \,\|\, f(\cdot \mid x; \theta))$对任何类型的潜在变量——无论是离散、连续还是混合型——都成立，且上升的证明过程相同。
