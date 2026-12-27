---
title: 趋近于极值特征值
---

@thm:arn-minimal的多项式观点解释了为什么最大和最小的 Ritz 值最先收敛。本节中，$A$是对称矩阵，特征值为$\lambda_1 > \lambda_2 \ge \dots \ge \lambda_n$，正交归一特征向量为$u_1, \dots, u_n$。初始向量是单位向量$v_1 = \sum_i c_i u_i$，且$c_1 \ne 0$；$\phi_1$是$v_1$与$u_1$之间的夹角，因此
$$ \tan^{2} \phi_1 = \frac{\sum_{i \ge 2} c_i^{2}}{c_1^{2}} . $$
我们把第$k$步的 Ritz 值排列为$\theta_1 \ge \theta_2 \ge \dots \ge \theta_k$。

## Kaniel 与 Paige 的界

最大的瑞茨值是$T_k$的最大特征值。由一维情形的柯朗–菲舍尔定理（@thm:man-courant-fischer）可知，它是瑞利商$s^{\mathsf T} T_k s / s^{\mathsf T} s$的最大值。取$y = V_k s$时，该商等于$y^{\mathsf T} A y / y^{\mathsf T} y$，而$y$遍历$\mathcal{K}_k$。所以
$$ \theta_1 = \max_{y \in \mathcal{K}_k, \, y \ne 0} \frac{y^{\mathsf T} A y}{y^{\mathsf T} y} = \max_{\deg p \le k - 1} \frac{v_1^{\mathsf T} p(A) A \, p(A) v_1}{v_1^{\mathsf T} p(A)^{2} v_1} . $$ {#eq:arn-theta-max}
每个多项式$p$都给出$\theta_1$的下界。幂法使用$p(t) = t^{k - 1}$。切比雪夫多项式要好得多。

::: theorem thm:arn-kaniel-paige (卡尼尔和佩奇)
设$\lambda_2 > \lambda_n$。在兰茨科斯迭代进行$k$步且未发生中断后，
$$ 0 \le \lambda_1 - \theta_1 \le (\lambda_1 - \lambda_n) \left( \frac{\tan \phi_1}{C_{k - 1}(1 + 2 \gamma)} \right)^{2} , \qquad \gamma = \frac{\lambda_1 - \lambda_2}{\lambda_2 - \lambda_n} , $$ {#eq:arn-kaniel-paige}
其中$C_{k - 1} = T_{k - 1}$是$k - 1$次切比雪夫多项式（@def:bap-chebyshev-t），之所以换名，是因为$T_k$是兰茨科斯矩阵。
:::

::: proof
瑞茨值位于$[\lambda_n, \lambda_1]$内，所以$\lambda_1 - \theta_1 \ge 0$。设$p$是次数至多为$k - 1$的多项式，且$p(\lambda_1) \ne 0$，$y = p(A) v_1$。则$y^{\mathsf T} y = \sum_i c_i^{2} p(\lambda_i)^{2}$，$y^{\mathsf T} A y = \sum_i c_i^{2} p(\lambda_i)^{2} \lambda_i$，所以
$$ \lambda_1 - \frac{y^{\mathsf T} A y}{y^{\mathsf T} y} = \frac{\sum_{i \ge 2} c_i^{2} p(\lambda_i)^{2} (\lambda_1 - \lambda_i)}{\sum_{i} c_i^{2} p(\lambda_i)^{2}} \le (\lambda_1 - \lambda_n) \frac{\sum_{i \ge 2} c_i^{2} p(\lambda_i)^{2}}{c_1^{2} p(\lambda_1)^{2}} \le (\lambda_1 - \lambda_n) \tan^{2} \phi_1 \max_{i \ge 2} \frac{p(\lambda_i)^{2}}{p(\lambda_1)^{2}} . $$
由@eq:arn-theta-max可知，左边至少为$\lambda_1 - \theta_1$。现在取
$$ p(t) = C_{k - 1} \Bigl( 1 + 2 \, \frac{t - \lambda_2}{\lambda_2 - \lambda_n} \Bigr) . $$
映射$t \mapsto 1 + 2 (t - \lambda_2)/(\lambda_2 - \lambda_n)$把$[\lambda_n, \lambda_2]$映到$[-1, 1]$上，其中$\lvert C_{k - 1} \rvert \le 1$。所以对$i \ge 2$有$\lvert p(\lambda_i) \rvert \le 1$，并且$p(\lambda_1) = C_{k - 1}(1 + 2 \gamma) \ge 1$，特别地不等于零。
:::

这个界有更简单的形式。由@eq:bap-chebyshev-outside可知，对$x \ge 1$有$C_m(x) \ge \frac{1}{2} \bigl( x + \sqrt{x^{2} - 1} \bigr)^{m}$。取$x = 1 + 2 \gamma$时，得到$x^{2} - 1 = 4 \gamma (1 + \gamma)$和
$$ x + \sqrt{x^{2} - 1} = 1 + 2 \gamma + 2 \sqrt{\gamma (1 + \gamma)} = \bigl( \sqrt{\gamma} + \sqrt{1 + \gamma} \bigr)^{2} . $$
所以
$$ \lambda_1 - \theta_1 \le 4 (\lambda_1 - \lambda_n) \tan^{2} \phi_1 \, \bigl( \sqrt{\gamma} + \sqrt{1 + \gamma} \bigr)^{-4(k - 1)} . $$ {#eq:arn-kp-rate}
误差每步至少缩小为原来的$\rho = (\sqrt{\gamma} + \sqrt{1 + \gamma})^{-4}$，当$\gamma$较小时，这个因子接近$1 - 4 \sqrt{\gamma}$。这时应选幂法，即$p(t) = t^{k - 1}$。对于正定矩阵$A$，同样的计算给出每步的因子$(\lambda_2 / \lambda_1)^{2}$。间隔很小时，幂法中出现的是$1 - \lambda_2 / \lambda_1$，而兰茨科斯迭代中出现的是它的平方根。共轭梯度法相对最速下降法有同样的加速。

## 一个例子

设$A = \operatorname{diag}(1, 2, \dots, 100)$，且$v_1$的各分量相等。则$\gamma = 1/98$，$\tan^{2} \phi_1 = 99$，兰茨科斯因子为$\rho = 0.668$，幂法的因子为$0.99^{2} = 0.9801$。经过30次乘积后，幂法比$\lambda_1 = 100$低1.22。@fig:arn-kaniel-paige把兰茨科斯误差与界@eq:arn-kaniel-paige作了比较。在$k = 30$处，误差为$6.4 \cdot 10^{-4}$，界为0.33，其中$C_{29}(1 + 2/98) = 173.44$。在$k = 40$处，误差为$7.2 \cdot 10^{-7}$，界为$5.8 \cdot 10^{-3}$。

::: figure fig:arn-kaniel-paige {fig=c3-arn-kaniel-paige width=0.85}
$k$步兰茨科斯迭代中最大瑞茨值的误差$\lambda_1 - \theta_1$，对应$A = \operatorname{diag}(1, \dots, 100)$和元素相等的$v_1$（点），与界@eq:arn-kaniel-paige对比，其中$\gamma = 1/98$，$\tan^{2} \phi_1 = 99$（曲线），采用对数坐标。在$k = 20$到$k = 40$之间，误差每步缩小为0.57倍，界缩小为0.67倍。
:::

误差比界下降得更快，且其速率随$k$增大而改善。当$\theta_2$接近$\lambda_2$时，兰茨科斯多项式在该处有一个零点，其余谱的相对间隔就更大。第12章中，共轭梯度法有同样的现象。

## 为何端点先出现

这个界取决于间隔$\lambda_1 - \lambda_2$相对于其余，即离散范围$\lambda_2 - \lambda_n$的大小。对于矩阵@fig:arn-opening，$\gamma = 3.6 \cdot 10^{-4}$，$\rho = 0.927$，所以瑞茨值需要很多步才能把$\lambda_1$与$\lambda_2$分开。它早得多就到达了靠近8的那簇特征值，30步后的误差为0.0126，相比谱宽8很小。

对于其他瑞茨值，Saad@saad1980证明了同样形式的界。对于$\lambda_j$，多项式是$(t - \theta_1) \cdots (t - \theta_{j - 1})$乘以一个$k - j$次切比雪夫多项式，间隔为$\gamma_j = (\lambda_j - \lambda_{j + 1})/(\lambda_{j + 1} - \lambda_n)$。对于谱中间的特征值，$j$较大，且两侧都有附近的特征值，所以这个界说明不了什么。一个在某点大、在其两侧都小的多项式，次数必须很高。最小的特征值是$-A$的最大特征值，它们满足同样的界，其中$\gamma = (\lambda_{n - 1} - \lambda_n)/(\lambda_1 - \lambda_{n - 1})$。

::: check chk:arn-convergence
1. 对于$A = \operatorname{diag}(1, \dots, 100)$，$\gamma$以及@eq:arn-kp-rate对应最小特征值的速率$\rho$分别是多少？
2. 为什么每一步后都有$\theta_1 \ge v_1^{\mathsf T} A v_1$？
3. 若$v_1 \perp u_1$，在精确计算中，$\theta_1$趋近于哪个特征值？
:::
