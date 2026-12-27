---
title: 答案与解法
---

## 自我检测

::: answer chk:cfi-estimate
1. $1.96\sqrt{\frac{0.25 \cdot 0.75}{400}} \approx 1.96 \cdot 0.0217 \approx 0.042$，约4.2个百分点。
2. 它没有涵盖样本的偏差：中午在市中心的人并不是全体人群的随机样本。误差范围只涵盖随机样本的偶然误差。
3. $1.96 \cdot \frac{10}{\sqrt{100}} = 1.96$.
:::

::: answer chk:cfi-proportion
1. 误差范围是$1.96\sqrt{\frac{0.6 \cdot 0.4}{500}} \approx 0.043$，所以区间是从0.557到0.643。
2. $\hat{p}$是中点，即$\frac{0.42 + 0.48}{2} = 0.45$，误差范围为长度的一半，即0.03。
3. 是。样本有$500 \cdot 0.6 = 300$次成功和200次失败，两者都至少为10。
:::

::: answer chk:cfi-meaning
1. 每个区间不命中的概率为0.10，所以其中约有$200 \cdot 0.10 = 20$个会不命中。
2. “我对$p$在0.30和0.38之间，有95%的信心。”这表示该方法对95%的所有样本都给出正确的区间。区间是固定的，所以它要么包含$p$，要么不包含。
3. $\operatorname{SE} \approx \sqrt{\frac{0.25}{400}} = 0.025$，且$2.576 \cdot 0.025 \approx 0.064$。区间从0.436到0.564。
:::

::: answer chk:cfi-difference
1. 标准误是$\sqrt{\frac{0.30 \cdot 0.70}{400} + \frac{0.20 \cdot 0.80}{400}} \approx 0.0304$，误差范围是$1.96 \cdot 0.0304 \approx 0.060$。区间是$0.10 \pm 0.060$，从0.040到0.160。
2. 不。区间中的所有值都为正，所以数据表明演奏乐器的女生比例更大。
3. 方差相加，标准误不相加。标准误是方差之和的平方根，对$a, b > 0$，有$\sqrt{a^2 + b^2} < a + b$。
:::

::: answer chk:cfi-size
1. $\left(\frac{1.96}{0.04}\right)^2 = 2401$，所以$n = 2401$。
2. $1.96 \cdot \sqrt{\frac{0.25}{2401}} = \frac{1.96}{2 \cdot 49} = 0.02$，所以是2个百分点。
3. $0.3 \cdot 0.7 = 0.21 < 0.25$.
:::

::: answer chk:cfi-mean
1. $\operatorname{SE} = \frac{5}{10} = 0.5$，区间为$40 \pm 0.98$，从39.02到40.98。
2. 自由度为4，$t^{*} = 2.776$。误差范围是$2.776 \cdot \frac{2}{\sqrt5} \approx 2.48$，所以区间从9.52到14.48。
3. 在小样本中，$s$可能远小于$\sigma$。$t$曲线的尾部更厚，以容纳这种情况，所以其中间面积为$C$时需要更大的界限。
:::

## 习题

::: solution exr:cfi-margin
估计的标准误是$\sqrt{\frac{0.3 \cdot 0.7}{200}} \approx 0.032$。误差范围是$1.96 \cdot 0.032 \approx 0.064$。区间从0.236到0.364。
:::

::: solution exr:cfi-read
区间从0.37到0.45，且$\hat{p} = 0.41$。
:::

::: solution exr:cfi-levels
$\operatorname{SE} = \sqrt{\frac{0.64 \cdot 0.36}{900}} = \frac{0.48}{30} = 0.016$。90%时：$1.645 \cdot 0.016 \approx 0.026$。99%时：$2.576 \cdot 0.016 \approx 0.041$。
:::

::: solution exr:cfi-mean-large
$\operatorname{SE} = \frac{15}{15} = 1$克，所以区间为$1003 \pm 1.96$，从1001.04克到1004.96克。
:::

::: solution exr:cfi-size-4
$\left(\frac{1.96}{0.08}\right)^2 = 600.25$，所以$n = 601$。
:::

::: solution exr:cfi-t-small
自由度为9，$t^{*} = 2.262$。误差范围是$2.262 \cdot \frac{3}{\sqrt{10}} \approx 2.15$，所以区间从17.85到22.15。
:::

::: solution exr:cfi-true-false
(a) 错。这个区间是关于所有选民比例的，算出之后就不再有概率。(b) 对。(c) 错。下一次调查的估计值围绕$p$变动，而不是围绕这个区间。(d) 错。区间包含大于0.5的值，比如0.51，所以它不能说明这一点。
:::

::: solution exr:cfi-90-size
$\left(\frac{1.645}{0.06}\right)^2 \approx 751.7$，所以$n = 752$。这比95%时少316人。
:::

::: solution exr:cfi-halve
误差范围减半需要样本量变为四倍：2个百分点需要2400人，1个百分点需要9600人。
:::

::: solution exr:cfi-small-t
自由度为19，$t^{*} = 2.093$，误差范围是$2.093 \cdot \frac{6}{\sqrt{20}} \approx 2.81$：从49.19到54.81分钟。若用$z^{*}$，误差范围约为2.63。应报告$t$区间：只有20名跑步者时，$s$不是$\sigma$的可靠取值，而$z$区间说得太满。
:::

::: solution exr:cfi-mean-size
$\sqrt{n} \ge \frac{1.96 \cdot 12}{2} = 11.76$，所以$n \ge 138.3$，该研究必须测量139名成年人。
:::

::: solution exr:cfi-count-misses
各样本相互独立，所以概率是$0.95^{20} \approx 0.358$。在约64%的这类班级中，至少有一个区间未能包含真值。
:::

::: solution exr:cfi-bias
投票的读者是自己选择参与的，所以他们不是任何总体的随机样本。误差范围只衡量随机样本的偶然误差。自选样本的偏差可能远大于0.8个百分点，而且没有公式能衡量它。
:::

::: solution exr:cfi-unbiased-small
这里 $\mu = 3$ 和 $\sigma^2 = \frac{4 + 0 + 4}{3} = \frac83$。对于大小为 2 的样本 $(a, b)$，有 $s^2 = \frac{(a - b)^2}{2}$。样本 $(1, 1)$、$(3, 3)$、$(5, 5)$ 的结果为 0。当 $a$ 与 $b$ 相差 2 时，四个样本的结果为 2。两个样本 $(1, 5)$ 和 $(5, 1)$ 的结果为 8。平均值为 $\frac{4 \cdot 2 + 2 \cdot 8}{9} = \frac{24}{9} = \frac83$。
:::

::: solution exr:cfi-spreadsheet-99
只有单元格 CX1 会变化：把 1.96 换成 2.576。大约 99% 的区间应包含 0.4；由于边际误差使用了$\hat{p}$，这一比例会略小一些。
:::

::: solution exr:cfi-diff-hospital
比例为$\hat{p}_A = \frac{30}{200} = 0.15$和$\hat{p}_B = \frac{33}{300} = 0.11$。差值的标准误是$\sqrt{\frac{0.15 \cdot 0.85}{200} + \frac{0.11 \cdot 0.89}{300}} \approx 0.0310$，边际误差是$1.96 \cdot 0.0310 \approx 0.061$。区间为$0.04 \pm 0.061$，从$-0.021$到 0.101。区间包含 0，因此数据没有显示出差异。
:::

::: hint exr:cfi-divisor-n
$v = \frac{n - 1}{n}s^2$，所以 $E(v) = \frac{n - 1}{n}\sigma^2$，且偏差是 $-\frac{\sigma^2}{n}$。当 $n$ 增大时，它趋近于 0。
:::

::: hint exr:cfi-quarter-check
$(2p - 1)^2 = 4p^2 - 4p + 1 = 1 - 4p(1 - p)$。接着 $\sqrt{\hat{p}(1 - \hat{p})} \le \frac12$，并且 $1.96 \cdot \frac12 = 0.98$。
:::

::: hint exr:cfi-length
区间从$\hat{p} - m$到$\hat{p} + m$，所以长度是$2m$。然后使用$\sqrt{4n} = 2\sqrt{n}$。
:::

::: hint exr:cfi-both
概率是$0.95 \cdot 0.95 = 0.9025$。当要求的概率为 0.95 时，每一级 $C$ 都必须满足$C^2 = 0.95$，所以 $C = \sqrt{0.95} \approx 0.975$。
:::

::: hint exr:cfi-zero
$\hat{p}(1 - \hat{p}) = 0$，因此边际误差为 0，区间就是单点 0。它声称，在仅抽取 20 次后，就能以 95% 的置信度说明$p = 0$。对于 10 次成功和 10 次失败的规则，这里并不适用：样本中没有成功。
:::

::: hint exr:cfi-overlap
设 $d = |\hat{p}_1 - \hat{p}_2|$。当 $d > m_1 + m_2$ 时，区间不重叠。差值的边际误差是 $\sqrt{m_1^2 + m_2^2}$。把两边平方，就能证明 $\sqrt{m_1^2 + m_2^2} \le m_1 + m_2$。
:::
