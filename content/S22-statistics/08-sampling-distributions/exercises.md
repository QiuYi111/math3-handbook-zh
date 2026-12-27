---
title: 练习
---

::: exercise exr:sdi-name {level=1}
说出每个斜体数字是参数还是统计量。(a) 一所学校全部 640 名学生中，*35%* 乘公交车上学。(b) 其中 80 人的一个样本，平均出行时间是 *18.5* 分钟。(c) 在某农场 200 个鸡蛋的测试中，有 *4%* 是破的。
:::

::: exercise exr:sdi-phat {level=1}
一项调查随机询问了 1500 名成年人上个月是否读过书，其中 840 人回答读过。指出总体、参数和统计量，并计算$\hat{p}$。
:::

::: exercise exr:sdi-se-calc {level=1}
求$\operatorname{SE}(\hat{p})$，其中$p = 0.3$，样本量分别为 (a) $n = 100$，(b) $n = 400$。用平方根定律比较两个答案。
:::

::: exercise exr:sdi-se-mean {level=1}
一个总体的标准差是$\sigma = 15$。求容量分别为 (a) 25，(b) 100 的随机样本中$\bar{x}$的标准误。
:::

::: exercise exr:sdi-four {level=1}
样本量为50时，$\hat{p}$的标准误为0.07。要使标准误为0.035，样本量大约需要多大？要使标准误为0.0175 呢？
:::

::: exercise exr:sdi-var-sum {level=1}
随机变量$X$、$Y$和$Z$相互独立，方差分别为 1、4 和 4。求$X + Y + Z$的方差及其标准差。
:::

::: exercise exr:sdi-exact-small {level=2}
设 $p = 0.2$ 和 $n = 4$。给出 $\hat{p}$ 的抽样分布表，并验证 $E(\hat{p}) = 0.2$。
:::

::: exercise exr:sdi-four-rolls {level=2}
求一个公平骰子掷4次的平均值的期望值和标准误。与@fig:sdi-dice比较。
:::

::: exercise exr:sdi-poll-normal {level=2}
一项调查随机询问400名选民，某个政党的真实支持比例为0.5。用正态曲线求调查结果显示支持率不低于55%的概率。使用$\Phi(2) \approx 0.977$。
:::

::: exercise exr:sdi-bags {level=2}
一台机器装米袋，平均重量为500克，标准差为6克。检验员随机称9袋，并计算它们的平均重量。求平均值的标准误，并用正态曲线求平均重量低于497克的可能性。使用$\Phi(1.5) \approx 0.933$。
:::

::: exercise exr:sdi-rule {level=2}
使用 10 个成功和 10 个失败的规则。下列哪些情形中，正态曲线是$\hat{p}$的良好近似？(a) $n = 30$，$p = 0.2$。(b) $n = 200$，$p = 0.1$。(c) $n = 1000$，$p = 0.005$。
:::

::: exercise exr:sdi-total {level=2}
某农场的苹果平均质量为 150 g，标准差为 20 g。一箱装有 25 个随机抽取的苹果。求这箱苹果总质量的期望值和标准差。
:::

::: exercise exr:sdi-town-country {level=2}
一项调查询问一个有20000名选民的城镇中的1000名选民。另一项调查询问一个有8000万选民的国家中的1000名选民。两地的真实比例都约为0.5。哪项调查的标准误更小？请解释。
:::

::: exercise exr:sdi-margin {level=2}
一项调查随机询问2500名选民，真实比例为0.5。求$\operatorname{SE}(\hat{p})$。在约95%的此类调查中，$\hat{p}$位于哪两个值之间？与第5节中调查1000名选民的例子比较。
:::

::: exercise exr:sdi-product-fail {level=3}
设$X$取值$-1$、0 和 1，每种取值的概率为$\frac13$，且设$Y = X^2$。证明$E(XY) = E(X)E(Y)$，但$X$和$Y$不独立。这说明@lem:sdi-product的逆命题如何？
:::

::: exercise exr:sdi-difference {level=3}
设$X$和$Y$为独立的随机变量，取有限个值。证明$\operatorname{Var}(X - Y) = \operatorname{Var}(X) + \operatorname{Var}(Y)$。
:::

::: exercise exr:sdi-max-pq {level=3}
证明对任意$p$，都有$p(1 - p) \le \frac14$，且仅当$p = \frac12$时取等号。由此推出：对任意$p$，都有$\operatorname{SE}(\hat{p}) \le \frac{1}{2\sqrt{n}}$。
:::

::: exercise exr:sdi-sample-size {level=3}
样本有多大才能使得$\operatorname{SE}(\hat{p}) \le 0.01$对每一个$p$的值都成立？使用@exr:sdi-max-pq。
:::

::: exercise exr:sdi-two-groups {level=3}
两个独立的随机样本：第一个来自均值为$p_1$、样本量为$n_1$的总体，得到$\hat{p}_1$；第二个来自均值为$p_2$、样本量为$n_2$的总体，得到$\hat{p}_2$。证明$\hat{p}_1 - \hat{p}_2$的标准差为$\sqrt{\frac{p_1(1 - p_1)}{n_1} + \frac{p_2(1 - p_2)}{n_2}}$。对$p_1 = 0.5$、$n_1 = 400$、$p_2 = 0.4$、$n_2 = 600$计算该标准差。
:::

::: exercise exr:sdi-sim-check {level=3}
在@fig:sdi-simulate中，对于$n = 25$，$\hat{p}$的1000个模拟值的标准差为0.095，但@thm:sdi-proportion给出的是0.098。是否有什么问题？请解释差异的来源，以及有100000个模拟样本时它如何变化。
:::

::: exercise exr:sdi-de-moivre {level=4 source=demoivre1756}
将一枚均匀硬币抛掷 3600 次。(a) 求正面朝上次数的期望值和标准差。(b) 用正态曲线求正面朝上次数在 1770 到 1830 之间的概率。(c) 用计算机求出精确的二项概率，并加以比较。
:::

::: exercise exr:sdi-without {level=4 source=freedman2007}
一个总体有$N \ge 2$个成员，其中$M$个具有某种特征，所以$p = \frac{M}{N}$。从中不放回地随机抽取2个成员，令$\hat{p}$为具有该特征的比例。证明$E(\hat{p}) = p$，且
$$ \operatorname{Var}(\hat{p}) = \frac{p(1 - p)}{2} \cdot \frac{N - 2}{N - 1} . $$
请解释，当$N$很大时，为什么这接近于有放回抽样时的值$\frac{p(1 - p)}{2}$。
:::

## 谈谈它

1. 请用自己的话向朋友解释：为什么掷骰子25次的平均值比掷一次骰子的结果波动更小。请使用“抽样分布”和“标准误”这两个词。
2. 一项对1000人的调查，在小城镇中的误差与在大国中的误差几乎相同。许多人难以相信这一点。你会如何说服他们？
3. 项目。每位学生在学校附近站十分钟，记录接下来25辆汽车的颜色，并计算白色汽车所占的比例。把全班所有学生算出的比例画成点图。用所有汽车中白色汽车的比例作为$p$，计算$\operatorname{SE}(\hat{p})$对于$n = 25$的值，并与点图的分散程度比较。
