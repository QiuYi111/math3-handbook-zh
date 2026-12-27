---
title: 似然比检验
---

奈曼-皮尔逊引理在似然比大时拒绝。当两个假设都是复合假设时，每个似然都是$\theta$的函数，而不是一个数。自然的做法是比较$H_0$下的最佳拟合与整个$\Theta$上的最佳拟合。

::: definition def:hyt-lrt (似然比检验)
设$L_n$为数据的似然（@def:mle-likelihood）。对$H_0 : \theta \in \Theta_0$的似然比统计量为
$$ \Lambda_n = \frac{\sup_{\theta \in \Theta_0} L_n(\theta)}{\sup_{\theta \in \Theta} L_n(\theta)} . $$
当$\Lambda_n$很小时，即$-2 \ln \Lambda_n$大于临界值时，**似然比检验**拒绝$H_0$。
:::

::: lean def:hyt-lrt
:::

总有$0 \le \Lambda_n \le 1$，因为较大集合上的上确界至少同样大。若$\hat\theta_n$在$\Theta$上使$L_n$取到最大值，$\hat\theta_{0}$在$\Theta_0$上使其取到最大值，则
$$ -2 \ln \Lambda_n = 2\bigl(\ell_n(\hat\theta_n) - \ell_n(\hat\theta_0)\bigr) , $$
原假设所强加的对数似然下降量的两倍。对简单原假设和简单备择假设，该检验就是奈曼-皮尔逊引理中的检验。一般它并不总是最优的，但凡是具有似然函数的模型都能定义它，并且大样本下它的水平是已知的。

## t 检验是一种似然比检验

::: proposition prop:hyt-t-test-lrt (t 检验作为似然比检验)
设$X_1, \ldots, X_n$相互独立，服从分布$\mathcal N(\mu, \sigma^2)$，两个参数都未知，并设$H_0 : \mu = \mu_0$。则
$$ \Lambda_n^{2/n} = \Bigl(1 + \frac{T^2}{n - 1}\Bigr)^{-1} , $$
其中$T$是 t 检验的统计量。所以似然比检验就是双侧 t 检验。
:::

::: proof
对于固定的$\mu$，对数似然$-\frac n2 \ln(2\pi\sigma^2) - \frac{1}{2\sigma^2} \sum_i (x_i - \mu)^2$在$\sigma^2 = \frac1n \sum_i (x_i - \mu)^2$处取得最大值，最大值为$-\frac n2 \ln\bigl(\frac{2\pi}{n}\sum_i (x_i - \mu)^2\bigr) - \frac n2$。在$\Theta$时最优的$\mu$是$\bar x$；在$H_0$时则是$\mu_0$。所以
$$ \Lambda_n = \Bigl(\frac{\sum_i (x_i - \bar x)^2}{\sum_i (x_i - \mu_0)^2}\Bigr)^{n/2} . $$
现在 $\sum_i (x_i - \mu_0)^2 = \sum_i (x_i - \bar x)^2 + n(\bar x - \mu_0)^2$，以及 $\sum_i (x_i - \bar x)^2 = (n - 1) s^2$。因此
$$ \Lambda_n^{-2/n} = 1 + \frac{n (\bar x - \mu_0)^2}{(n - 1) s^2} = 1 + \frac{T^2}{n - 1} . $$
因为$\Lambda_n$在$|T|$上递减，所以拒绝小的$\Lambda_n$等价于拒绝大的$|T|$。
:::

::: lean prop:hyt-t-test-lrt
:::

所以，学生根据其统计量的分布得到的 t 检验，也出自一条一般法则。两样本 t 检验和@sec:hyt-t-tests中的 F 检验同样是似然比检验（@exr:hyt-t-lrt）。

## 威尔克斯定理

在 t 检验中，$\Lambda_n$的分布是精确的。在大多数模型中并非如此，但在大样本$n$下，$H_0$下$-2 \ln \Lambda_n$的分布与模型无关。

::: theorem thm:hyt-wilks (威尔克斯) {lean="none: rests on thm:mle-asymptotic-normal"}
1. 设$\Theta \subseteq \mathbb R$为开区间，假设模型满足@thm:mle-asymptotic-normal的条件，且$H_0 : \theta = \theta_0$成立。在$\theta_0$下，$-2 \ln \Lambda_n$依分布收敛于$\chi^2(1)$。
2. 设$\Theta \subseteq \mathbb R^k$为开集，设$\Theta_0$为这样的点的集合：在$\theta$上，$r$阶光滑函数的梯度彼此独立且都为零。在正则条件下，当$\theta_0 \in \Theta_0$时，$-2 \ln \Lambda_n$在$\theta_0$下依分布收敛于$\chi^2(r)$。
:::

::: proof
我们证明第1部分。这里 $\Theta_0 = \{\theta_0\}$，所以 $-2 \ln \Lambda_n = 2\bigl(\ell_n(\hat\theta_n) - \ell_n(\theta_0)\bigr)$，其中@prop:cint-likelihood-asymptotic是统计量。该证明给出了事件 $B_n$满足 $P(B_n) \to 1$，以及变量 $W_n$满足 $W_n \to \mathcal N(0, 1)$（依分布），使得 $-2 \ln \Lambda_n = W_n^2$在 $B_n$ 上成立。映射 $w \mapsto w^2$ 是连续的，因此 $W_n^2 \to \chi^2(1)$ 依分布成立。差值 $-2 \ln \Lambda_n - W_n^2$ 在 $B_n$ 上为 0，因此依概率趋于 0，由 Slutsky 定理（@thm:sdist-slutsky）得到极限。
:::

这是**威尔克斯定理**。S. S. 威尔克斯于1938年发表了一般情形，针对复合假设[@wilks1938]；奈曼与皮尔逊自1928年起便在他们的检验理论中使用似然比[@miller2026l]。第2部分在P7中通过对$k$个变量的泰勒展开来证明。自由度计数的是$H_0$所固定的参数个数：$r = \dim \Theta - \dim \Theta_0$。当$-2 \ln \Lambda_n > \chi^2_{r, \alpha}$时拒绝的检验，在$n$很大时，其显著性水平接近$\alpha$。

第五章的似然区间是这个检验所接受的$\theta_0$的集合，其中$\chi^2_{1, 0.05} = 3.841$。@sec:hyt-duality在一般情形下建立了检验与区间的联系。

::: example ex:hyt-kenji-lrt (小金的车又来了)
检验$H_0 : \lambda = 0.8$对$\lambda \ne 0.8$，十分钟内有12辆车。取$\ell(\lambda) = 12 \ln \lambda - 10 \lambda$和$\hat\lambda = 1.2$，
$$ -2 \ln \Lambda = 2\Bigl(12 \ln \frac{1.2}{0.8} - 10\,(1.2 - 0.8)\Bigr) = 1.731 . $$
$\chi^2(1)$给出的p值是$P(\chi^2(1) > 1.731) = 0.188$。@ex:hyt-kenji-ump的精确单侧p值为0.112，因此乘以2后，双侧问题的p值为0.224。在十二个计数的情况下，近似较粗糙，但两者一致表明数据不拒绝0.8。
:::

$n$必须多大？@fig:hyt-wilks检验指数样本的速率。在$H_0 : \lambda = 1$下，对数似然$n \ln \lambda - \lambda n \bar x$在$\hat\lambda = \frac{1}{\bar x}$处取得最大值，且
$$ -2 \ln \Lambda_n = 2n\,(\bar x - 1 - \ln \bar x) . $$
当$n = 10$时，模拟的分布已经接近$\chi^2(1)$。

::: figure fig:hyt-wilks {fig=p2-hyt-wilks width=1}
$-2 \ln \Lambda_n = 2n(\bar x - 1 - \ln \bar x)$的直方图，来自20,000个大小为$n = 10$、速率为1的指数分布模拟样本，固定随机种子，并与$\chi^2(1)$密度对比。超过$\chi^2_{1, 0.05} = 3.841$的比例为0.053，接近0.05。
:::

::: pitfall pit:hyt-wilks-boundary (威尔克斯定理在边界上失效)
该定理要求$\theta_0$在$\Theta$的内部。设$X_1, \ldots, X_n$服从$\mathcal N(\mu, 1)$，其中$\mu \ge 0$已知，并检验$\mu = 0$。估计值为$\hat\mu = \max(\bar x, 0)$，且$-2 \ln \Lambda_n = n \max(\bar x, 0)^2$。在$H_0$下，这个值以概率$\frac12$为 0；在$\bar x > 0$的条件下，它服从$\chi^2(1)$。极限是 0 处的一半点质量，加上另一半$\chi^2(1)$。取$\chi^2_{1, 0.05}$的检验，其检验水平为 0.025，而不是 0.05。当$H_0$声称方差为 0 时，也会出现同样的情况。
:::

::: check chk:hyt-likelihood-ratio
1. 对于二项分布计数$x$，在$n$次试验中发生$H_0 : p = p_0$次，将$-2 \ln \Lambda$表示为$x$、$n$和$p_0$的函数。
2. 该模型有5个参数，$H_0$固定其中两个，并使第三个等于第四个。$-2 \ln \Lambda_n$的极限分布有多少个自由度？
3. 在$n = 10$的t检验中，求与$|T| = t_{9, 0.025} = 2.262$对应的$\Lambda_n$的值。
:::
