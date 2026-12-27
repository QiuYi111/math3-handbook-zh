---
title: 答案与解法
---

## 自我检测

::: answer chk:tst-hypotheses
1. $H_0\colon \mu = 1000$和$H_a\colon \mu < 1000$，其中$\mu$是该工厂所有灯泡的平均寿命。
2. $\binom{6}{3} = 20$.
3. 只有一组3只杯子是正确的，所以概率是$\frac{1}{20} = 0.05$。
:::

::: answer chk:tst-pvalue
1. 如果原假设为真，观察到的结果至少同样极端的情况大约每1000次会出现2次。
2. 不对。p值$\frac{1}{70} \approx 0.014$不低于0.01。
3. p值是在假设$H_0$成立的前提下计算的。它不是$H_0$发生的概率，也不是$H_a$发生的概率。
:::

::: answer chk:tst-proportion
1. $\hat{p} = 0.56$和$H_0$下的标准误为$\sqrt{0.25/400} = 0.025$，因此$z = \frac{0.06}{0.025} = 2.4$。
2. 单侧：$1 - \Phi(2.4) \approx 0.008$。双侧：约 0.016。
3. p值是在假设$H_0$为真的情况下计算出的概率。在$H_0$下，标准误为$\sqrt{p_0(1 - p_0)/n}$。
:::

::: answer chk:tst-mean
1. $\operatorname{SE} = \frac{1.0}{10} = 0.1$和$z = \frac{6.8 - 7}{0.1} = -2$。双侧p值为$2\bigl(1 - \Phi(2)\bigr) \approx 0.046$，在5%水平上显著。
2. 数值12和14.6在区间之外，因此被拒绝。数值13在区间之内，因此不被拒绝。
3. 该区间排除了$\bar{x}$两侧的值。单侧检验只在一边拒绝，所以它对应的是单侧界限，而不是整个区间。
:::

::: answer chk:tst-errors
1. 第一类错误：药物实际上没有效果，我们却断定它有效。第二类错误：药物实际上有效，我们却断定它没有效果。
2. 在$p = 0.65$处的标准误是$\sqrt{0.65 \cdot 0.35/100} \approx 0.0477$。功效是$1 - \Phi\left(\frac{0.582 - 0.65}{0.0477}\right) = 1 - \Phi(-1.42) \approx 0.92$。
3. 只有更大的$n$才会提高功效。较小的$\alpha$会使临界值向外移动，而更接近0.5的$p$会使曲线向临界值移动；这两者都会降低功效。
:::

::: answer chk:tst-important
1. 它显著，因为$0.001 < 0.05$。但它并不重要：100中的0.3只是一个微小的差异。大样本使微小的差异变得显著。
2. $1 - 0.95^{10} \approx 0.40$.
3. 区间显示效应的大小及其不确定性。p值仅表明反对$H_0$的证据有多强。
:::

## 练习题

::: solution exr:tst-state
（a）$H_0\colon p = \frac16$，$H_a\colon p > \frac16$，单侧。（b）$H_0\colon \mu = 165$，$H_a\colon \mu \neq 165$，双侧。（c）$H_0\colon p = 0.5$，$H_a\colon p < 0.5$，单侧。
:::

::: solution exr:tst-read-p
（a）对：这是对p值的正确理解。（b）错：p值不是$H_0$为真的概率。（c）错，因为$0.08 > 0.05$。（d）对，因为$0.08 < 0.10$。
:::

::: solution exr:tst-z-compute
$\hat{p} = \frac{315}{900} = 0.35$，且在$H_0$下的标准误为$\sqrt{0.4 \cdot 0.6/900} \approx 0.0163$。因此$z = \frac{0.35 - 0.40}{0.0163} \approx -3.06$。
:::

::: solution exr:tst-sides-p
单侧：$1 - \Phi(1.5) \approx 0.067$。双侧：约 0.134。两者均不低于 0.05。
:::

::: solution exr:tst-level-decide
在 0.05 时：0.003 和 0.04。在 0.01 时：仅有 0.003。
:::

::: solution exr:tst-errors-name
第一类错误是没着火时报警，第二类错误是着火时不报警。第二类错误更严重，因为它可能危及生命，所以警报被设计得容易响起。
:::

::: solution exr:tst-tea-six
频数为$\binom{3}{k}\binom{3}{3 - k}$ = 1, 9, 9, 1（共20次），所以概率分别为 0.05, 0.45, 0.45 和 0.05。最好的结果（3个全部找到）的p值为$\frac{1}{20} = 0.05$，不低于0.05。因此这个设计永远不可能在5%水平上得到显著结果。
:::

::: solution exr:tst-dice
$\hat{p} = 0.2$，且在$H_0$下的标准误为$\sqrt{\frac16 \cdot \frac56/600} \approx 0.0152$。因此$z = \frac{0.2 - 0.1667}{0.0152} \approx 2.19$，p值为$1 - \Phi(2.19) \approx 0.014$。六点出现得太多了，说明这不是一枚均匀的骰子，显著性水平为0.05。
:::

::: solution exr:tst-mean-test
$\operatorname{SE} = \frac{8}{10} = 0.8$和$z = \frac{52.1 - 50}{0.8} \approx 2.63$。双侧p值为$2\bigl(1 - \Phi(2.63)\bigr) \approx 0.009$。数据在5%和1%的水平上都拒绝了$\mu = 50$这一主张；电池的寿命比宣称的更长。
:::

::: solution exr:tst-interval-test
数值 3.0 和 5.0 在区间之外，被拒绝。数值 3.5 和 4.0 在区间之内，不被拒绝。
:::

::: solution exr:tst-restate
这里给出一种写法。如果$H_0$为真，p值就是我们看到的数据与$H_0$的偏离至少和我们的一样大的频率。（a）p值假设只有偶然因素在起作用；它不是这一假设为真的概率。（b）较大的p值只说明数据与$H_0$相符；其他参数值也可能与这些数据相符。
:::

::: solution exr:tst-power-200
$H_0$下的标准误是$\sqrt{0.25/200} \approx 0.0354$，所以临界值为$0.5 + 1.645 \cdot 0.0354 \approx 0.558$。在$p = 0.6$处的标准误是$\sqrt{0.24/200} \approx 0.0346$。功效为$1 - \Phi\left(\frac{0.558 - 0.6}{0.0346}\right) = 1 - \Phi(-1.21) \approx 0.89$，如图所示。
:::

::: solution exr:tst-many-10
$1 - 0.95^{10} \approx 0.40$。如果每个检验的水平都取0.005，则$1 - 0.995^{10} \approx 0.049$。
:::

::: solution exr:tst-big-n
抛掷100次时，标准误为0.05，所以$z = 0.2$，p值约为0.84。抛掷10 000次时，标准误为0.005，所以$z = 2$，p值约为0.046。同样的差异0.01，在小样本中是偶然的，在大样本中却显著，因为标准误按$\frac{1}{\sqrt{n}}$缩小。
:::

::: solution exr:tst-t-small
$\bar{x} = 498$，各偏差$0, 4, -1, -3, 0$得出$s = \sqrt{26/4} \approx 2.55$。所以$\operatorname{SE} \approx 1.14$，$t = \frac{498 - 500}{1.14} \approx -1.75$。由于$|t| < 2.776$，该检验在5%水平上不显著。
:::

::: hint exr:tst-duality-level
按照@thm:tst-duality的证明。当$2\bigl(1 - \Phi(|z|)\bigr) < 1 - C$时检验显著，即当$\Phi(|z|) > \frac{1 + C}{2} = \Phi(z^{*})$时。
:::

::: hint exr:tst-half
对于$z > 0$，双侧p值为$2\bigl(1 - \Phi(z)\bigr)$，由@prop:tst-two-sided给出。对于$z < 0$，单侧p值$1 - \Phi(z)$大于$\frac12$。
:::

::: hint exr:tst-tea-general
$\binom{2m}{m}$组各含$m$只杯子，每组的机会相同，其中只有一组是正确的。因此$\binom{8}{4} = 70$，$\binom{10}{5} = 252$。
:::

::: hint exr:tst-bonferroni
设$A_i$表示测验$i$显著这一事件。用对$k$的数学归纳法证明$P(A_1 \text{ or } \cdots \text{ or } A_k) \le P(A_1) + \cdots + P(A_k)$。
:::

::: hint exr:tst-power-grow
当$\hat{p} > 0.5 + 1.645\sqrt{0.25/n}$时，检验拒绝。以0.6为中心、标准误为$\sqrt{0.24/n}$进行标准化。注意$1.645 \cdot 0.5 = 0.8225$，并且当$w$趋向$-\infty$时，$\Phi(w)$趋向0。
:::
