---
title: 答案与解法
---

## 自我检测

::: answer chk:sdi-parameter
1. $n = 200$、$X = 6$和$\hat{p} = \frac{6}{200} = 0.03$。该参数是本周50000只灯泡中不工作的比例。
2. (a) 参数，因为普查测量整个总体。(b) 统计量，由30个样本算出。(c) 统计量。
3. 每次抽取的概率是$\frac25$，且抽取相互独立，因此总概率是$\left(\frac25\right)^3 = \frac{8}{125} = 0.064$。
:::

::: answer chk:sdi-simulation
1. $\hat{p} = 0.76$。在@fig:sdi-simulate中，许多样本的值接近0.44，几乎没有样本的值接近0.76。
2. `=IF(RAND()<1/6,1,0)`.
3. $\hat{p}$是$0$，$\frac12$或$1$，概率分别为$\frac14$、$\frac12$和$\frac14$。
:::

::: answer chk:sdi-proportion
1. $\sqrt{\frac{0.1 \cdot 0.9}{400}} = \sqrt{0.000225} = 0.015$.
2. 标准误差减半需要样本量变为原来的四倍，所以大约需要2400人。
3. $\operatorname{Var}(X + Y) = 4 + 9 = 13$，标准差是$\sqrt{13} \approx 3.61$。这小于$2 + 3 = 5$：标准差不会相加，方差会相加。
:::

::: answer chk:sdi-mean
1. 期望值是150克，标准误差是$\frac{20}{\sqrt{16}} = 5$克。
2. 由$\frac{20}{\sqrt{n}} = 2$得$\sqrt{n} = 10$，所以$n = 100$。
3. 由$\mu = 0.5$和$\sigma^2 = \frac{4 \cdot 0.25}{4} = 0.25$得$\sigma = 0.5$。2次抽取的均值的标准误差是$\frac{0.5}{\sqrt2} \approx 0.354$。
:::

::: answer chk:sdi-clt
1. $\operatorname{SE}(\bar{x}) = \frac{12}{6} = 2$，所以63的$z$得分为1.5。概率约为$1 - 0.933 = 0.067$。
2. $np = 5$小于10，所以正态曲线不是好的近似。
3. $1.96 \operatorname{SE} \approx 0.031$，所以$\hat{p}$大约在 0.469 和 0.531 之间。
:::

## 练习题

::: solution exr:sdi-name
(a) 参数，涉及所有学生。(b) 统计量，来自样本。(c) 统计量，来自鸡蛋样本。
:::

::: solution exr:sdi-phat
总体是该调查所在国家或地区的所有成年人。参数是其中上个月读过书的人所占的比例。统计量是$\hat{p} = \frac{840}{1500} = 0.56$。
:::

::: solution exr:sdi-se-calc
(a) $\sqrt{\frac{0.21}{100}} \approx 0.046$。(b) $\sqrt{\frac{0.21}{400}} \approx 0.023$。样本量变为原来的四倍，标准误差减半。
:::

::: solution exr:sdi-se-mean
(a) $\frac{15}{5} = 3$. (b) $\frac{15}{10} = 1.5$.
:::

::: solution exr:sdi-four
误差减半需要样本量变为原来的四倍：约200。误差变为四分之一需要样本量变为原来的十六倍：约800。
:::

::: solution exr:sdi-var-sum
由@thm:sdi-variance-sum可知，方差为$1 + 4 + 4 = 9$，标准差是3。
:::

::: solution exr:sdi-exact-small
$\hat{p}$取值$0, 0.25, 0.5, 0.75, 1$，概率为$0.4096, 0.4096, 0.1536, 0.0256, 0.0016$。则$E(\hat{p}) = 0.25 \cdot 0.4096 + 0.5 \cdot 0.1536 + 0.75 \cdot 0.0256 + 1 \cdot 0.0016 = 0.1024 + 0.0768 + 0.0192 + 0.0016 = 0.2$。
:::

::: solution exr:sdi-four-rolls
期望值是3.5，标准误差是$\frac{1.708}{\sqrt4} \approx 0.854$。它介于@fig:sdi-dice中投掷2次的标准差1.21和投掷5次的标准差0.76之间。
:::

::: solution exr:sdi-poll-normal
$\operatorname{SE}(\hat{p}) = \sqrt{\frac{0.25}{400}} = 0.025$，所以0.55的$z$值为2。概率约为$1 - 0.977 = 0.023$。
:::

::: solution exr:sdi-bags
标准误差是 $\frac{6}{\sqrt9} = 2$ 克。数值 497 的 $z$ 得分为 $-1.5$，因此概率约为 $\Phi(-1.5) = 1 - 0.933 = 0.067$。
:::

::: solution exr:sdi-rule
(a) $np = 6 < 10$，所以不满足。(b) $np = 20$且$n(1 - p) = 180$，所以满足。(c) $np = 5 < 10$，所以不满足，虽然$n$很大。
:::

::: solution exr:sdi-total
总和是 $X_1 + \cdots + X_{25}$。其期望值是 $25 \cdot 150 = 3750$ 克。由 @thm:sdi-variance-sum 得其方差为 $25 \cdot 20^2 = 10000$，因此标准差是 100 克。
:::

::: solution exr:sdi-town-country
两个标准误差相同，约为$\sqrt{\frac{0.25}{1000}} \approx 0.016$。@thm:sdi-proportion的公式只含$p$和$n$，不含总体大小。镇上的调查从较小的总体中抽样，所以不放回时误差略小，但差别很小，如第4节所述。
:::

::: solution exr:sdi-margin
$\operatorname{SE}(\hat{p}) = \sqrt{\frac{0.25}{2500}} = \frac{0.5}{50} = 0.01$。由@prop:sdi-95可知，$\hat{p}$与0.5相差不超过$1.96 \cdot 0.01 \approx 0.02$，所以大约在0.48和0.52之间。1000人的调查误差范围是0.031；样本量变为原来的2.5倍，误差范围变为原来的$\sqrt{2.5} \approx 1.58$分之1。
:::

::: hint exr:sdi-product-fail
$XY = X^3 = X$，所以$E(XY) = 0 = E(X)$，且$E(X)E(Y) = 0$。但$P(X = 0 \text{ and } Y = 1) = 0$，而$P(X = 0)P(Y = 1) = \frac13 \cdot \frac23 = \frac29$。所以该引理的逆命题不成立。
:::

::: hint exr:sdi-difference
变量$-Y$与$X$相互独立，因为$-Y = -b$当且仅当$Y = b$。将@thm:sdi-variance-sum应用于$X$和$-Y$，并使用$\operatorname{Var}(-Y) = (-1)^2\operatorname{Var}(Y)$。
:::

::: hint exr:sdi-max-pq
证明：$\frac14 - p(1 - p) = \left(p - \frac12\right)^2$。平方至少为0，且只有当$p = \frac12$时平方为0。
:::

::: hint exr:sdi-sample-size
由@exr:sdi-max-pq可知，只需满足$\frac{1}{2\sqrt{n}} \le 0.01$，即$\sqrt{n} \ge 50$。当$p = \frac12$时也需要这个条件，所以答案是$n = 2500$。
:::

::: hint exr:sdi-two-groups
两个样本相互独立，所以$\hat{p}_1$和$-\hat{p}_2$相互独立。用@exr:sdi-difference和@thm:sdi-proportion。结果是$\sqrt{0.000625 + 0.0004} \approx 0.032$。
:::

::: hint exr:sdi-sim-check
1000个模拟值的标准差本身是一个统计量：它在不同模拟之间会有所变化。随着模拟样本数量的增加，直方图逐渐接近抽样分布，这些值的标准差也逐渐趋近于0.098。
:::
