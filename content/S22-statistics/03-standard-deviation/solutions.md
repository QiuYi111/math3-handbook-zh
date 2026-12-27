---
title: 答案与解法
---

## 自我检测

::: answer chk:sdv-rms
1. 这些平方数是 9、16、25 和 0，其平均值为 12.5。均方根是 $\sqrt{12.5} \approx 3.54$。绝对值的平均值是 $\frac{12}{4} = 3$。
2. 每个平方是49，因此均方根是7。
3. 平方的平均值为0，所以每个平方都为0，因此列表中的每个数都是0。
:::

::: answer chk:sdv-sd
1. 均值为 $\frac{40}{8} = 5$。平方偏差为 9、1、1、1、0、0、4 和 16，其均值为 $\frac{32}{8} = 4$。所以 $\sigma = 2$。
2. 平方的平均值是 $\frac{730}{5} = 146$，平均值是 12，所以 $\sigma^2 = 146 - 144 = 2$ 和 $\sigma = \sqrt2 \approx 1.41$。
3. 不对。方差是平方偏差的平均值，而平均值至多等于其各个数值中的最大值。因此$\sigma^2$至多等于最大的平方偏差。
:::

::: answer chk:sdv-change
1. 平均数是66，标准差保持为8。
2. 一厘米等于10毫米，因此标准差是42毫米。
3. 平均值是5，所以该值是$\frac{26}{3} + (5 - 4)^2 = \frac{29}{3}$。直接计算：$\frac{4 + 0 + 25}{3} = \frac{29}{3}$。
:::

::: answer chk:sdv-chebyshev
1. 数值30和70位于均值两侧2个标准差处。至多25%的数据点距离均值2个标准差或更远，因此至少75%的数据点严格位于30和70之间。
2. 列表为$-3$，3 和 16 个零。其平均值为 0，方差为$\frac{18}{18} = 1$，且$\frac{2}{18} = \frac19$个数据点距离均值有 3 个标准差。
3. 不。由@thm:sdv-chebyshev与$k = 2$可知，最多为25%。
:::

::: answer chk:sdv-sample
1. 平均数是6，平方偏差之和是8。所以$\sigma = \sqrt{4} = 2$和$s = \sqrt{8} \approx 2.83$。
2. 平均数是15，平方偏差之和是18。所以$\sigma = \sqrt{4.5} \approx 2.12$和$s = \sqrt6 \approx 2.45$。
3. 由@prop:sdv-s-sigma，$s = 5 \sqrt{100/99} \approx 5.03$。
:::

## 练习题

::: solution exr:sdv-rms-list
两个列表的均方根都是 2：$\sqrt{16/4} = 2$。绝对值的平均值分别是 2 和 1。第一个列表的平均值更大。第二个列表有一个较大的数值，而平方会使其权重增加。
:::

::: solution exr:sdv-small
(a) 平均数为 5，$\sigma = 0$。(b) 平均数为 8，平方偏差为 16、4、0、4 和 16，$\sigma = \sqrt8 \approx 2.83$。(c) 平均数为 5，$\sigma = 5$。
:::

::: solution exr:sdv-guess
大约两年。年龄跨度覆盖约五年，因此平均值周围的典型距离为几年，0.2年太小了。标准差不能超过范围的一半，即2.5年，由@exr:sdv-range可知，因此20年是不可能的。
:::

::: solution exr:sdv-bonus
(a) 平均数为 65，标准差为 11。(b) 平均数为 87，标准差为$1.5 \cdot 11 = 16.5$。(c) 平均数为 42，标准差为$|-1| \cdot 11 = 11$。
:::

::: solution exr:sdv-cheb-read
最多$\frac19 \approx 11.1$%落在3个或更多标准差之外。对于$k = 1.5$，最多$\frac{1}{2.25} \approx 44.4$%落在1.5个或更多标准差之外，因此至少有55.6%落在1.5个标准差之内。
:::

::: solution exr:sdv-buttons
平均数是4，平方偏差之和是8。所以$\sigma = \sqrt{8/3} \approx 1.63$和$s = \sqrt{8/2} = 2$。$s$这个按钮给出较大的数值。
:::

::: solution exr:sdv-table
平均数是 $\frac{0 + 8 + 10 + 6}{20} = 1.2$。平方的平均数是 $\frac{0 + 8 + 20 + 18}{20} = 2.3$。所以有 $\sigma^2 = 2.3 - 1.44 = 0.86$ 和 $\sigma \approx 0.93$ 名儿童。
:::

::: solution exr:sdv-add-mean
总和变为$270 + 30 = 300$，因此平均数保持为30。平方偏差的总和保持为$9 \cdot 16 = 144$，因为新值的偏差为0。所以$\sigma^2 = \frac{144}{10} = 14.4$和$\sigma \approx 3.79$。
:::

::: solution exr:sdv-cheb-count
（a）两端距离均值2个标准差。最多有$\frac14 \cdot 200 = 50$个值超出范围。

(b) 距离 15 等于 1.5 个标准差。最多有$\frac{200}{2.25} \approx 88.9$个值，因此最多有 88 个。
:::

::: solution exr:sdv-q-min
直接地：$\frac{9 + 25 + 100}{3} = \frac{134}{3}$，$\frac{4 + 0 + 25}{3} = \frac{29}{3}$和$\frac{9 + 1 + 16}{3} = \frac{26}{3}$。平均数是6，且$\sigma^2 = \frac{26}{3}$。由@prop:sdv-min可知，数值为$\frac{26}{3} + 36 = \frac{134}{3}$，$\frac{26}{3} + 1 = \frac{29}{3}$和$\frac{26}{3} + 0$。
:::

::: solution exr:sdv-sample-est
平均值是 $\frac{785}{5} = 157$ 克。偏差分别是 $-5$、3、$-10$、14 和 $-2$，它们的平方和为 334。因此是 $s = \sqrt{334/4} \approx 9.14$ 克和 $\sigma = \sqrt{334/5} \approx 8.17$ 克。样本标准差 $s$ 估计了收获量的标准差。
:::

::: solution exr:sdv-ozone-k
它比平均数高$\frac{168 - 42.1}{32.8} \approx 3.83$个标准差。根据@thm:sdv-chebyshev，最多有$\frac{1}{3.83^2} \approx 0.068$的读数离平均数这么远，即最多$0.068 \cdot 116 \approx 7.9$个，所以最多有 7 个读数。实际上只有读数 168 本身满足这一点。
:::

::: hint exr:sdv-two-groups
每类使用@prop:sdv-min，所有20个分数的平均值用$c$表示。
:::

::: solution exr:sdv-two-groups
所有20个分数的平均值是65（@prop:dst-groups）。每个班级中，@prop:sdv-min等于$\frac{1}{10} \sum (x_i - 65)^2 = 25 + 5^2 = 50$。因此，每个班级的总分是500，所有20个分数的总和是1000，且$\sigma^2 = \frac{1000}{20} = 50$。标准差是$\sqrt{50} \approx 7.07$，大于5，因为两个平均值不同。
:::

::: hint exr:sdv-range
使用@prop:sdv-min与$c$求中点$\frac{a + b}{2}$。
:::

::: solution exr:sdv-range
设 $c = \frac{a + b}{2}$。每个值介于 $a$ 与 $b$ 之间，因此 $|x_i - c| \leq \frac{b - a}{2}$。由 @prop:sdv-min 得 $\sigma^2 \leq \frac1n \sum (x_i - c)^2 \leq \left(\frac{b - a}{2}\right)^2$。开平方根。对于列表 $a$，$b$ 的平均数是 $c$ 且 $\sigma = \frac{b - a}{2}$。
:::

::: hint exr:sdv-sharp
推广第4节中的列表 $-2$, 0, 0, 0, 0, 0, 0, 2。
:::

::: solution exr:sdv-sharp
设 $n = 2k^2 \geq 2$。取值 $-k$ 和 $k$ 各一次，以及 $n - 2$ 个零。平均数为 0，且 $\sigma^2 = \frac{k^2 + k^2}{2k^2} = 1$。至少距离平均数 $k\sigma = k$ 的数值是 $-k$ 和 $k$。它们的占比是 $\frac{2}{2k^2} = \frac{1}{k^2}$。
:::

::: hint exr:sdv-largest
假设每个数值都小于均值$\sigma$，计算平方偏差的平均值。
:::

::: solution exr:sdv-largest
若$\sigma = 0$，则每个值满足$|x_i - \bar{x}| \geq 0 = \sigma$。设$\sigma > 0$，且假设对每个$i$有$(x_i - \bar{x})^2 < \sigma^2$。则这些平方的平均值小于$\sigma^2$。但该平均值依定义为$\sigma^2$，矛盾。
:::

::: hint exr:sdv-bienayme
在@thm:sdv-chebyshev的证明中，将$k\sigma$替换为$t$。
:::

::: solution exr:sdv-bienayme
（a）设$m$的值满足$|x_i - \bar{x}| \geq t$。则$n\sigma^2 = \sum (x_i - \bar{x})^2 \geq m t^2$，所以$\frac{m}{n} \leq \frac{\sigma^2}{t^2}$。

（b）该上限为$\frac{192.3}{900} \approx 0.214$，因此最多有$0.214 \cdot 299 \approx 63.9$个等待，即最多63个等待。这样的等待时间最多为42.3分钟，或至少102.3分钟。只有108分钟的等待符合条件，因此有1个。

（c）这个界限仅依赖均值和标准差。它也必须适用于少数几个远离整体的数值。等待时间在43到108分钟之间，没有长尾，因此真实计数要小得多。
:::
