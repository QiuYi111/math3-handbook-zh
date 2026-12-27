---
title: 标准误差与轮廓似然性
---

一个估计需要衡量它的精确度。由@thm:mle-asymptotic-normal，最大似然估计的方差近似为$\frac{1}{n I(\theta_0)}$。真实的$\theta_0$未知，所以用它的一个估计值来代替。本节比较两种做法，然后处理含多个参数的模型。

## 两个标准误差

::: definition def:mle-observed-information (观测信息)
样本的**观测信息**是$J_n(\theta) = -\ell_n''(\theta)$，即对数似然函数的曲率。在最大似然估计处记作$J_n(\hat\theta)$。对于向量参数，$J_n(\theta) = -\nabla^2 \ell_n(\theta)$是负的 Hessian 矩阵。
:::

::: lean def:mle-observed-information
:::

期望信息$I_n(\theta) = E_\theta J_n(\theta)$是观测信息的均值，由@thm:mle-information-identity可得。两者都给出最大似然估计的标准误：
$$ \operatorname{se}_I = \frac{1}{\sqrt{I_n(\hat\theta)}} , \qquad \operatorname{se}_J = \frac{1}{\sqrt{J_n(\hat\theta)}} . $$
若$I$连续且$\hat\theta_n$相合，则$\frac{I(\hat\theta_n)}{I(\theta_0)} \to 1$依概率成立。于是由@thm:sdist-slutsky，$\frac{\hat\theta_n - \theta_0}{\operatorname{se}_I}$趋于$\mathcal N(0, 1)$；在@thm:mle-asymptotic-normal的条件下，对$\operatorname{se}_J$也成立。于是
$$ P_{\theta_0}\big( |\hat\theta_n - \theta_0| \le 1.96 \, \operatorname{se} \big) \to 0.95 , $$
并且$\hat\theta_n \pm 1.96 \, \operatorname{se}$是$\theta_0$的一个近似 95% 的区间。第五章一般地研究这类区间。

::: example ex:mle-seeds-se
对于明的种子，$\hat p = 0.35$且$n = 20$。在伯努利模型中，两种信息在最大似然估计处相等：$J_{20}(\hat p) = \frac{7}{\hat p^2} + \frac{13}{(1 - \hat p)^2} = \frac{20}{\hat p(1 - \hat p)} = I_{20}(\hat p)$。所以$\operatorname{se} = \sqrt{\frac{0.35 \cdot 0.65}{20}} \approx 0.107$，近似 95% 的区间为$0.35 \pm 0.21$，从$0.14$到$0.56$。对于兰兰的通话时间，$I_n(\lambda) = \frac{n}{\lambda^2}$给出在$\hat\lambda = 0.77$附近的$\operatorname{se} = \frac{\hat\lambda}{\sqrt 5} \approx 0.34$。五次观测对速率说明不了太多。
:::

在采用自然参数的指数族中，由@prop:mle-fisher-scoring知两个标准误相等。在其他情形下它们不同。对于兰兰的柯西数据，$I_6 = 3$给出$\operatorname{se}_I = 0.577$。在$\hat\theta = 0.509$处的曲率是$J_6(\hat\theta) = 2.55$，由此得到$\operatorname{se}_J = 0.626$。观测到的曲率描述的是我们手头的样本。这里六个点中有四个与$\hat\theta$的距离超过 1，而对柯西分布来说，这样的点会使曲率变小。

::: pitfall pit:mle-se-boundary (标准误差为 0)
汤姆测试了 15 个零件，全部通过。失效率的最大似然估计为$\hat p = 0$，代入式标准误为$\sqrt{\frac{0 \cdot 1}{15}} = 0$。区间$0 \pm 0$声称零件从不失效，而 15 次测试无法说明这一点。渐近理论要求$\theta_0$在$\Theta$内部，并且数据要足够多，使分布呈正态形状。在边界处，应使用似然函数本身：$L(p) = (1 - p)^{15}$在$p = 1 - e^{-1.92/15} \approx 0.12$处降到其最高值的$e^{-1.92}$。
:::

## 几个参数和干扰参数

对于参数$\theta \in \mathbb R^k$，渐近协方差矩阵是$\frac1n I(\theta_0)^{-1}$，坐标$\hat\theta_j$的标准误是对角线元素$(I_n(\hat\theta)^{-1})_{jj}$或$(J_n(\hat\theta)^{-1})_{jj}$的平方根。通常我们只关心其中一个坐标，其余的是冗余参数。在@ex:mle-gamma-shape的伽马模型中，一个观测在$(a, b)$处的信息为
$$ I(a, b) = \begin{pmatrix} \psi'(a) & -1/b \\ -1/b & a/b^2 \end{pmatrix} , \qquad (I^{-1})_{11} = \frac{a}{a\psi'(a) - 1} . $$
对于由$n = 500$和$\hat a = 2.623$给出的模拟样本，这样得到的是$\operatorname{se}(\hat a) = 0.157$，也就是`GammaFit`返回的值。如果速率已知，标准误就会是$\frac{1}{\sqrt{n\psi'(\hat a)}} = 0.066$。由于$b$未知，对$a$的误差会增加到原来的两倍以上，因为两个参数相互制约：更大的形状参数配更大的速率参数，可以使均值$\frac ab$保持不变。

## 轮廓似然

::: definition def:mle-profile (似然函数轮廓)
设参数为$(\psi, \lambda)$，其中$\psi$是我们关心的参数，$\lambda$是干扰参数。$\psi$的**轮廓似然函数**是
$$ \ell_p(\psi) = \sup_{\lambda} \ell_n(\psi, \lambda) . $$
:::

::: lean def:mle-profile
:::

$\ell_p$的最大值出现在最大似然估计$\hat\psi$处，因为先对$\lambda$取最大、再对$\psi$取最大，等价于对两者一起取最大。在伽马模型中，$n\,p(a)$是@ex:mle-gamma-shape的轮廓对数似然函数，其曲率$n(\psi'(\hat a) - \frac{1}{\hat a})$是上面$(I_n^{-1})_{11}$的倒数。这一点普遍成立：轮廓函数在其最大值处的曲率，给出了考虑了干扰参数的标准误。

轮廓函数还给出无需正态近似的区间。与最高点相差不超过$1.92$的那些取值，
$$ \{ \psi : \ell_p(\psi) \ge \ell_p(\hat\psi) - 1.92 \} , $$
构成一个近似的95%区间。数字$1.92$是$3.84$的一半，也就是自由度为1的卡方分布的0.95分位数。第6章会解释原因。当$\ell_p$是抛物线时，这个集合就是区间$\hat\psi \pm 1.96\,\operatorname{se}$。当$\ell_p$有偏斜时，这个集合也随之偏斜。

::: example ex:mle-profile-sigma
对于萨拉的十个数据，取$\psi = \sigma$和干扰参数$\mu$。对每个$\sigma$，最优的$\mu$是$\bar x$，所以$\ell_p(\sigma) = -10 \ln\sigma - \frac{15.54}{2\sigma^2}$，只差一个常数。$\hat\sigma = 1.247$处取到最大值。@fig:mle-profile画出了它。与最高点相差不超过1.92的集合是从$0.850$到$2.081$的区间。由单个观测值的$I(\sigma) = \frac{2}{\sigma^2}$给出的插值标准误是$\frac{\hat\sigma}{\sqrt{20}} = 0.279$，$\hat\sigma \pm 1.96 \cdot 0.279$对应的区间是从$0.700$到$1.793$。轮廓区间在上方延伸得更远，那里似然函数下降得慢，而下方延伸得较少。
:::

::: figure fig:mle-profile {fig=p2-mle-profile width=1}
萨拉十个数据对应的$\sigma$的轮廓对数似然函数，已平移使最大值为0。$\sigma$中与最高点相差不超过1.92的取值构成从0.85到2.08的区间，这个区间关于$\hat\sigma = 1.25$并不对称。
:::

对于种子数据，在$\ell(p) = 7\ln p + 13 \ln(1 - p)$上使用同样的规则得到从$0.168$到$0.568$的区间，与由标准误得到的$0.14$到$0.56$接近，但偏离0。样本量大时两种方法结果一致；样本量小或参数接近边界时，轮廓方法更好。

::: check chk:mle-standard-errors
1. 健二的四个计数 2、0、3、1 有 $\hat\lambda = 1.5$。求 $\operatorname{se}_I$ 和 $\operatorname{se}_J$。
2. 在单个观测值的$I(\theta) = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$模型中，求$\hat\theta_1$的渐近方差，以及$\theta_2$已知时的渐近方差。
3. 为什么在@ex:mle-profile-sigma中，$\sigma$的轮廓区间在$\hat\sigma$上方比在下方更长？
:::
