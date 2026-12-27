---
title: 超出界限
---

界@eq:cgm-bound只看到谱的两端。CG 则通过@eq:cgm-minmax看到整个谱。当特征值在$[\lambda_1, \lambda_n]$上分布不均匀时，@eq:cgm-minmax中的其他多项式能给出更好的界。

## 异常值

一个大的离群值最多多花一步。C1（@exr:itm-cg-cluster）中遇到过这一结论；这里我们证明它。

::: theorem thm:cgm-outlier (一个大的离群点)
设$A$的特征值为$\lambda_n$，其余特征值位于$[a, b]$中，且$0 < a < b < \lambda_n$。则对$k \ge 1$
$$ \frac{\lVert e_k \rVert_A}{\lVert e_0 \rVert_A} \le \frac{1}{T_{k - 1}\bigl( (b + a)/(b - a) \bigr)} \le 2 \sigma_{b/a}^{k - 1} , $$
其中$\sigma_{b/a}$是@eq:cgm-sigma中$\sigma$的记号，用于$\kappa = b/a$。
:::

::: proof
取 $q(x) = (1 - x/\lambda_n) \, p^{*}_{k - 1}(x)$ 与 $p^{*}_{k - 1}$ 的 @eq:cgm-pstar 得 $[a, b]$。然后 $q \in \mathcal{P}_k^0$ 和 $q(\lambda_n) = 0$。对于 $a \le x \le b$，$0 < 1 - x/\lambda_n < 1$，因此 $\lvert q(x) \rvert \le 1/T_{k - 1}(\gamma)$。应用 @eq:cgm-minmax 和 @eq:cgm-minmax-value。
:::

所以无论一个大的离群值有多大，它最多只消耗一步。小的离群值则不同。若特征值为$q(x) = (1 - x/\lambda_1) p^{*}_{k - 1}(x)$，其余特征值位于$[a, b]$中，则因子$\lvert 1 - x/\lambda_1 \rvert$在$[a, b]$上最大可达$(b - \lambda_1)/\lambda_1$。该界要乘以这个因子。

@fig:cgm-outliers展示了这两种情形。对在$[1, 10]$中均匀分布的100个特征值，CG需要29步达到$10^{-8}$。把最大的特征值换成1000，仍是29步，且曲线始终在@thm:cgm-outlier的界之下。把最小的特征值换成0.01，便得到因子$999$，这使界所对应的步数增加约11步，CG则需要35步。

::: figure fig:cgm-outliers {fig=c3-cgm-outliers width=0.85}
使用完全重正交化的CG，作用于四个100阶对角矩阵。特征值在$[1, 10]$中均匀分布；或者是同样分布，但最大的换成1000，或最小的换成0.01；或者聚集在分别以1、2、5、10为中心、宽度约2%的四个簇中。达到$10^{-8}$的步数分别为29、29、35和16。虚线是在$\kappa = 10$时@eq:cgm-bound的取值。
:::

## 簇

::: proposition prop:cgm-cluster (成簇特征值)
设$A$的每一个特征值满足$\lvert \lambda - c_i \rvert \le \delta c_i$，对应其中一个中心$c_1, \dots, c_m > 0$，且满足$0 < \delta < 1$。令$C$为在接近$c_i$的特征值$\lambda$及所有$i$中$\prod_{j \ne i} \lvert 1 - \lambda / c_j \rvert$的最大值。则$\lVert e_m \rVert_A \le C \delta \lVert e_0 \rVert_A$。
:::

::: proof
取$q(\lambda) = \prod_{i = 1}^{m} (1 - \lambda / c_i) \in \mathcal{P}_m^0$。对接近$c_i$的特征值，因子$i$的大小至多为$\delta$，其余因子至多为$C$。应用@eq:cgm-minmax。
:::

每个紧致簇几乎像一个特征值，所以每当误差缩小因子$C\delta$时，$m$个簇约需$m$步。在@fig:cgm-outliers中，四个簇需要16步，而条件数$\kappa$大致相同的单个区间需要29步。

## 超线性收敛

@fig:cgm-opening中的模型问题没有离群值，但CG仍会加速。原因见@eq:cgm-ritz-poly。极值Ritz值最先收敛（@thm:arn-kaniel-paige应用于$-A$的下端）。一旦某个Ritz值$\theta$接近$\lambda_1$，$p_k$中的因子$1 - \lambda/\theta$就几乎把$\lambda_1$从@eq:cgm-weighted中去掉。此后，CG的表现就如同最小特征值是$\lambda_2$一样。

A. van der Sluis 和 H. A. van der Vorst 精确地刻画了这一点[@vandersluisvandervorst1986]。他们的结论用文字表述如下：从某一步$k$开始，此时最小的Ritz值已接近$\lambda_1$。从这一步起，误差的下降速度至少大致等同于在无$\lambda_1$的矩阵上、从$e_k$出发的CG的误差下降速度。当Ritz值趋近$\lambda_1$时，两者之比趋于1。在两端有多个特征值时也成立。因此，随着有效条件数$\lambda_n / \lambda_{j + 1}$逐步下降，收敛速度也逐步提高。

@fig:cgm-superlinear说明了这一点。该矩阵的特征值为1、2、4，另有397个特征值在$[10, 1000]$中，所以$\kappa = 1000$。到第50步为止，误差大致按$\sigma = 0.9387$的速率下降（$\kappa = 1000$）。在第68步时，三个最小的Ritz值分别与1、2、4相差不到1%。从第70步到第110步，误差下降得比速率$0.8182$更快（$\kappa = 100$，属于$[10, 1000]$）。CG在第133步达到$10^{-10}$，而该界需要375步。

::: figure fig:cgm-superlinear {fig=c3-cgm-superlinear width=0.85}
CG作用于对角矩阵，其特征值为1、2、4，另在$[10, 1000]$中有397个点。标在$k = 68$处的记号表示三个最小Ritz值分别与1、2、4相差不到1%的那一步。虚线的斜率分别为在$\kappa = 1000$时和在$\kappa = 100$时$\sigma$的斜率。
:::

::: check chk:cgm-superlinear
1. 为什么大的离群值只消耗一步，而不是更多步？
2. 当其余特征值位于$[1, 10]$中时，求小离群值$\lambda_1 = 0.1$对应因子的值。
3. 为什么决定模型问题加速的是最小特征值，而不是最大特征值？
:::
