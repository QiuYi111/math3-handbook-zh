---
title: 逐次超松弛法
---

在每一点上，高斯-赛德尔法把$x_i$移向使方程$i$成立的值。由于误差是平滑的，各邻居的误差与该点的误差大致相同，所以这一步移动得不够。弗兰克尔和杨约在1950年提出的补救办法[@frankel1950; @young1954]是：比高斯-赛德尔法所给的走得更远。

## 方法介绍

::: definition def:itm-sor (超松弛迭代法)
设$A$的对角线非零，且$\omega$是实数。**逐次超松弛法**（SOR）以[松弛参数]{.idx}$\omega$依次对$i = 1, \dots, n$计算：
$$ (x_{k + 1})_i = (x_k)_i + \omega \bigl( \tilde{x}_i - (x_k)_i \bigr) , \qquad \tilde{x}_i = \frac{1}{a_{ii}} \Bigl( b_i - \sum_{j < i} a_{ij} (x_{k + 1})_j - \sum_{j > i} a_{ij} (x_k)_j \Bigr) . $$ {#eq:itm-sor}
:::

::: lean def:itm-sor
:::

这里$\tilde{x}_i$是高斯-赛德尔值，SOR从原值向它移动其$\omega$倍的距离。当$\omega = 1$时就是高斯-赛德尔法；当$\omega > 1$时是超松弛；当$\omega < 1$时称为欠松弛。把@eq:itm-sor两边乘以$a_{ii}$，并把新值移到左边：
$$ (D - \omega L) x_{k + 1} = \bigl( (1 - \omega) D + \omega U \bigr) x_k + \omega b . $$
所以SOR是具有$M = \frac{1}{\omega} D - L$的分裂，其迭代矩阵是
$$ G_\omega = (D - \omega L)^{-1} \bigl( (1 - \omega) D + \omega U \bigr) . $$ {#eq:itm-sor-matrix}
代码只比高斯-赛德尔法多一行。按行顺序更新一个点时，它下方和左边的邻居已经存有新值：

```go file=examples/C1/iterative/iterative.go region=sor
for i := 0; i < m; i++ {
    for j := 0; j < m; j++ {
        k := i*m + j
        s := h2 * b[k]
        if i > 0 {
            s += x[k-m] // already new
        }
        if i < m-1 {
            s += x[k+m] // still old
        }
        if j > 0 {
            s += x[k-1] // already new
        }
        if j < m-1 {
            s += x[k+1] // still old
        }
        x[k] += omega * (s/4 - x[k]) // omega = 1 is Gauss-Seidel
    }
}
```

每一步约需$8n$次浮点运算，而高斯-赛德尔法需要$6n$次。例：在$m = 16$的模型问题上，高斯-赛德尔法需533步才能把残差缩小到原来的$10^{8}$，而取$\omega = 1.69$的SOR只需64步。

反例：SOR 方法中，当使用$\omega = 2$时，对任何对称正定矩阵都不收敛，$\omega \le 0$也是如此。下一项结果说明了原因。

## 哪些参数可以使用

::: proposition prop:itm-kahan-bound (卡汉的界) {lean="none: the proof needs the determinant of the SOR matrix as the product of its eigenvalues with multiplicity, and it is long"}
对于每一个对角线非零的$A$和每一个$\omega$，都有$\rho(G_\omega) \ge \lvert \omega - 1 \rvert$。因此，SOR 只有在$0 < \omega < 2$时才能对任意初始值收敛。
:::

::: proof
矩阵$D - \omega L$和$(1 - \omega) D + \omega U$是三角矩阵，其对角线分别为$D$和$(1 - \omega) D$。所以
$$ \det G_\omega = \frac{\det\bigl( (1 - \omega) D \bigr)}{\det D} = (1 - \omega)^{n} . $$
行列式是$n$特征值的乘积，因此至少有一个特征值为$\lvert \lambda \rvert \ge \lvert 1 - \omega \rvert$。若为$\omega \le 0$或$\omega \ge 2$，则为$\rho(G_\omega) \ge 1$，而@thm:itm-splitting-converges会导致SOR方法不收敛。
:::

对于对称正定矩阵，该条件也充分。证明是@prop:itm-gauss-seidel-spd的证明多了一个参数。

::: theorem thm:itm-ostrowski-reich (Ostrowski-Reich 定理) {lean="none: the proof needs the energy norm of a positive definite matrix and the spectral radius of a matrix, and it is long"}
若$A$是实对称正定矩阵且$0 < \omega < 2$，则$\rho(G_\omega) < 1$，SOR法对任意初值均收敛。
:::

::: proof
如前$U = L^{\mathsf T}$。设$G_\omega v = \lambda v$，其中$v \ne 0$，令$\delta = v^{*} D v > 0$和$\alpha = v^{*} L v = a + \mathrm{i} c$，使得$v^{*} L^{\mathsf T} v = \bar{\alpha}$和$v^{*} A v = \delta - 2a > 0$。将$\bigl( (1 - \omega) D + \omega L^{\mathsf T} \bigr) v = \lambda (D - \omega L) v$乘以$v^{*}$：
$$ (1 - \omega) \delta + \omega \bar{\alpha} = \lambda (\delta - \omega \alpha) . $$
将左边称为$p$，将右边的因式称为$q$。两者都有虚部$-\omega c$，所以
$$ \lvert q \rvert^{2} - \lvert p \rvert^{2} = (\delta - \omega a)^{2} - \bigl( (1 - \omega) \delta + \omega a \bigr)^{2} . $$
这是一个平方差。它的因式是 $\delta - \omega a - (1 - \omega)\delta - \omega a = \omega(\delta - 2a)$ 和 $\delta - \omega a + (1 - \omega)\delta + \omega a = (2 - \omega)\delta$。所以
$$ \lvert q \rvert^{2} - \lvert p \rvert^{2} = \omega (2 - \omega) \, \delta \, (\delta - 2a) > 0 . $$
特别是 $q \ne 0$，因此 $\lambda = p/q$ 和 $\lvert \lambda \rvert < 1$。
:::

该定理由雷奇提出，适用于$\omega = 1$；由奥斯特罗夫斯基推广到$(0, 2)$中的所有$\omega$[@reich1949; @ostrowski1954]。

## 最佳参数

对于模型问题，@prop:itm-model-rates中的层次参数给出了SOR与雅可比方法特征值之间的精确关系。

::: proposition prop:itm-optimal-omega (杨氏关系与最优参数) {lean="none: the proof needs all the eigenvalues of the model problem and Young's relation for consistently ordered matrices, and it is long"}
按行顺序考虑模型问题，并设$0 < \omega < 2$，$\omega \ne 1$。

1. 一个数$\lambda \ne 0$是$G_\omega$的特征值，当且仅当$(\lambda + \omega - 1)^{2} = \lambda \omega^{2} \mu^{2}$对$G_J$的特征值$\mu$成立。
2. 用$\bar{\mu} = \rho(G_J) = \cos \pi h$可知，谱半径$\rho(G_\omega)$最小在
$$ \omega_{\mathrm{opt}} = \frac{2}{1 + \sqrt{1 - \bar{\mu}^{2}}} = \frac{2}{1 + \sin \pi h} , \qquad \rho(G_{\omega_{\mathrm{opt}}}) = \omega_{\mathrm{opt}} - 1 = \frac{1 - \sin \pi h}{1 + \sin \pi h} . $$ {#eq:itm-omega-opt}
:::

::: proof
1. 由$B_L = D^{-1} L$和$B_U = D^{-1} U$可知$\lambda (D - \omega L) - (1 - \omega) D - \omega U = D \bigl( (\lambda + \omega - 1) I - \omega (\lambda B_L + B_U) \bigr)$。选择$t$与$t^{2} = \lambda$。在@prop:itm-model-rates的证明中我们看到$\lambda B_L + B_U$与$t\, G_J$相似。因此$\lambda$是$G_\omega$的特征值，当且仅当对$G_J$的特征值$\mu$有$\lambda + \omega - 1 = \omega t \mu$。由于$\pm\mu$均为特征值，这等价于$(\lambda + \omega - 1)^{2} = \omega^{2} \lambda \mu^{2}$。

2. 固定一个特征值 $\mu \in [0, \bar{\mu}]$，将第1项的关系写成关于 $t = \sqrt{\lambda}$的二次方程：
$$ t^{2} - \omega \mu t + (\omega - 1) = 0 . $$
它的判别式$\omega^{2} \mu^{2} - 4(\omega - 1)$在$\omega_\mu = 2 / (1 + \sqrt{1 - \mu^{2}})$处为零。当$\omega \ge \omega_\mu$时，两个根是共轭复数，其乘积为$\omega - 1$，因此$\lvert \lambda \rvert = \lvert t \rvert^{2} = \omega - 1$。当$\omega < \omega_\mu$时，根是实数，较大的根为$t = \frac{1}{2} \bigl( \omega\mu + \sqrt{\omega^{2}\mu^{2} - 4(\omega - 1)} \bigr)$。该根随$\mu$增大而增长，因此$\rho(G_\omega)$由$\mu = \bar{\mu}$给出，且$\omega_{\bar{\mu}}$是$\omega_\mu$中的最大值。在$[\omega_{\bar{\mu}}, 2)$上，每个特征值都有$\lvert \lambda \rvert \le \omega - 1$，当且仅当$\mu = \bar{\mu}$时取等，因此$\rho(G_\omega) = \omega - 1$在此处增加。在$(0, \omega_{\bar{\mu}})$上，根$t^{2}$随着$\omega$的增长而减小，这是微积分的一个练习题[@young1954, 第4节]。因此最小值出现在$\omega_{\bar{\mu}}$，其值为@eq:itm-omega-opt，对应$\sqrt{1 - \cos^{2} \pi h} = \sin \pi h$。
:::

该关系对所有雅可比特征值为实数的一致有序矩阵成立，小金在1950年的博士论文中证明了这一一般情形@young1954。@fig:itm-sor-omega展示了$\rho(G_\omega)$在$h = 1/16$中的情况。该曲线在$\omega_{\mathrm{opt}} \approx 1.67$处有一个尖角。

::: figure fig:itm-sor-omega {fig=c1-itm-sor-omega width=0.8}
SOR方法对$\omega$的谱半径，针对模型问题中的$h = 1/16$。曲线为Young公式来自@prop:itm-optimal-omega，点表示使用numpy计算出的$G_\omega$的最大特征值，对应$m = 15$。在$\omega = 1$（雅可比迭代）时，谱半径为$\cos^{2}(\pi/16) \approx 0.96$；在$\omega_{\mathrm{opt}} \approx 1.67$（虚线）时约为$0.67$。
:::

由于曲线左侧较陡，不如猜测$\omega$略大一些，而不是略小一些。对于$h = 1/16$，$\omega = 1.6$得到$\rho \approx 0.83$，而$\omega = 1.75$得到$0.75$。

对于小的 $h$、$\sin \pi h \approx \pi h$、和
$$ \rho(G_{\omega_{\mathrm{opt}}}) \approx 1 - 2\pi h . $$
差距$1 - \rho$对SOR而言为阶$h$，对Gauss-Seidel而言为阶$h^{2}$。@fig:itm-spectral-radius以对数尺度展示了三个差距。对于$h = 1/1{,}000$，一次最优SOR迭代约等于$2/(\pi h) \approx 640$次Gauss-Seidel迭代。

::: figure fig:itm-spectral-radius {fig=c1-itm-spectral-radius width=0.8}
对数坐标下，雅可比法（$1 - \cos \pi h$）、高斯-赛德尔法（$1 - \cos^{2} \pi h$）及超松弛法（SOR，参数为$\omega_{\mathrm{opt}}$，$1 - \rho \approx 2\pi h$）的间隙$1 - \rho$与$h$。数据点为$m = 3$、7 和 15 的计算特征值。前两种方法的斜率为 2、2，因此步长增长趋势为$h^{-2}$；SOR 方法的斜率为 1，步长增长趋势为$h^{-1}$。
:::

将$h$减半后，步骤数量翻倍：对于$m = 16, 32, 64, 128$，Go代码分别需要64、124、248和501个SOR步。总工作量为阶数$n h^{-1} = n^{3/2}$，无需额外存储。在模型问题之外，必须估算$\omega_{\mathrm{opt}}$。

::: pitfall pit:itm-sor-count
$m = 16$的计数64大于@eq:itm-steps的预测：$\rho = 0.69$指出八位数字约需50步。在$\omega_{\mathrm{opt}}$时，二次方程的两个根重合，$G_\omega$不可对角化，误差表现得像$k \rho^{k}$而非$\rho^{k}$。谱半径在长期行为中是正确的指导，但前几步可能较慢（@pit:itm-transient）。
:::

::: check chk:itm-sor
1. $\det G_\omega$对于$\omega = 1.5$和$n = 4$是什么？这说明了$\rho(G_\omega)$的什么？
2. 计算 $\omega_{\mathrm{opt}}$ 和 $\rho$ 对于 $h = 1/100$。大约多少步能得到八位数字？
3. 为什么使用SOR方法结合$\omega_{\mathrm{opt}}$仍不足以应对具有$m = 10^{4}$的网格？
:::
