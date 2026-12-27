---
title: 答案与解法
---

## 自我检测

::: answer chk:mis-graphs
1. 画出的长度是$80 - 70 = 10$和$90 - 70 = 20$，它们的比是2。真实比是$\frac{90}{80} = 1.125$。
2. 高度显示的比是3。由@prop:mis-area，面积显示的比是$3^2 = 9$。
3. 不一定，如果坐标轴有明确的标注。折线图把数值作为相对于坐标轴的点显示，所以坐标轴不必从0开始。价格上涨了$\frac{0.40}{2.00} = 20\%$，读者可以从标注中读出这一点。
:::

::: answer chk:mis-simpson
1. $0.8 \cdot 90\% + 0.2 \cdot 75\% = 72\% + 15\% = 87\%$，超过诊所Q的82%。
2. 不能。合起来看，两门学科的男生及格率是70%和70%的加权平均值，即70%；女生的及格率是60%和60%的加权平均值，即60%。当数值相等时，权重不会改变平均值。
3. $\frac{512 + 89}{825 + 108} = \frac{601}{933} \approx 64.4\%$.
:::

::: answer chk:mis-cause
1. 背痛常常在几天内自行好转。她是在最糟糕的一天去看疗愈师的，所以由于回归效应，接下来几天本来就更可能好转。
2. 由@prop:mis-regression，$\frac{5 + 3}{2} = 4$。
3. 以$t = 3$计，从1到5的每项技能都可能出现，而$\ell_1 = 3 - s$从$-2$到2。因此该组的各项技能出现得同样频繁，平均值为3，而$\ell_2$的平均值为0。
:::

::: answer chk:mis-pvalue
1. 真实效应产生了$0.8 \cdot 500 = 400$个显著结果，真实的零假设产生了$0.05 \cdot 500 = 25$个。这一比例是$\frac{25}{425} \approx 0.059$。
2. $\frac{0.05}{50} = 0.001$.
3. p值0.01表示：如果药物没有效果，得到至少与这些结果同样极端的结果的概率。它并不是药物没有效果的概率。这个概率还取决于这类被测试的药物通常有效的频率（@prop:mis-false-share）。
:::

::: answer chk:mis-percent
1. 下降6个百分点，百分比变化为$\frac{24 - 30}{30} = -20\%$。
2. $40 \cdot 1.25 = 50$欧元，然后$50 \cdot 0.75 = 37.50$欧元。
3. 它必须以$\frac{0.2}{0.8} = 25\%$增长，因为$0.8 \cdot 1.25 = 1$。
:::

## 练习题

::: solution exr:mis-bars
画出的长度是 2 和 6，比例为 3。真实比例是 $\frac{44}{40} = 1.1$。
:::

::: solution exr:mis-circle
这些面积的比值是$3^2 = 9$。要使面积的比值真实地等于3，半径的比值必须是$\sqrt{3} \approx 1.73$。
:::

::: solution exr:mis-points
上升了1个百分点，百分比变化是$\frac{1}{5} = 20\%$。标题是：“失业率上升1个百分点，达到6%”和“失业率上升五分之一，从5%到6%”。
:::

::: solution exr:mis-updown
$100 \cdot 1.3 \cdot 0.7 = 91$欧元。总的变化是$-9\%$，因为按@cor:mis-up-down计算得：$1 - 0.3^2 = 0.91$。
:::

::: solution exr:mis-library
这是事后谬误（@def:mis-post-hoc）：事故发生在开张之后，但这并不能说明原因。其他可能的原因：警察巡逻增多、经济变化、全国犯罪率长期下降，或是在入室盗窃很多的一年后恢复正常。
:::

::: solution exr:mis-grid
真实效应：$0.5 \cdot 400 = 200$。真实的零假设：$0.05 \cdot 1600 = 80$。这一比例是$\frac{80}{280} = \frac{2}{7} \approx 0.29$。
:::

::: solution exr:mis-cut
我们需要$\frac{60 - c}{50 - c} = 3$，所以需要$60 - c = 150 - 3c$和$c = 45$。对于比值6，$60 - c = 300 - 6c$给出$c = 48$。
:::

::: solution exr:mis-berkeley
(a) $\frac{22 + 24}{373 + 341} = \frac{46}{714} \approx 6.4\%$.

（b）男性：$\frac{825 + 560}{2691} \approx 51.5\%$。女性：$\frac{108 + 25}{1835} \approx 7.2\%$。

（c）男性的总录取率是一个加权平均值，约一半的权重落在A部门和B部门上，这两个部门录取了超过60%的申请者。女性的总录取率则把几乎全部权重放在最多只录取35%的院系上。
:::

::: solution exr:mis-make
一张表格：治疗 S 在第一组中治愈 10 名患者中的 9 名（90%），在第二组中治愈 90 名患者中的 30 名（33.3%），总计治愈 39 名患者（39/100）。治疗 T 在第一组中治愈 90 名患者中的 80 名（88.9%），在第二组中治愈 10 名患者中的 3 名（30%），总计治愈 83 名患者（83/100）。在每组中，S 更有效，而在总体上，T 更有效。根据@prop:mis-rate-weights，S 的权重为 0.1 和 0.9，且$0.1 \cdot 0.9 + 0.9 \cdot 0.333 = 0.39$。T 的权重为 0.9 和 0.1，且$0.9 \cdot 0.889 + 0.1 \cdot 0.3 = 0.83$。
:::

::: solution exr:mis-top
得分为5、6、7的学生分别有15人、10人和5人，共30名学生。他们第一次得分的平均值是$\frac{15 \cdot 5 + 10 \cdot 6 + 5 \cdot 7}{30} = \frac{170}{30} = \frac{17}{3} \approx 5.67$。根据@prop:mis-regression，他们第二次得分的平均值是$\frac{15 \cdot 4 + 10 \cdot 4.5 + 5 \cdot 5}{30} = \frac{130}{30} = \frac{13}{3} \approx 4.33$。
:::

::: solution exr:mis-back
（a）$0.8 \cdot (1 + b) = 1$得到$1 + b = 1.25$，增加了25%。

（b）我们需要$(1 - a)(1 + b) = 1$，所以需要$1 + b = \frac{1}{1 - a}$和$b = \frac{1}{1 - a} - 1 = \frac{a}{1 - a}$。
:::

::: solution exr:mis-fifty
（a）$1 - 0.95^{50} \approx 0.92$。（b）每项检验使用$\frac{0.05}{50} = 0.001$，且$1 - 0.999^{50} \approx 0.049$低于0.05，如@prop:mis-bonferroni所述。
:::

::: hint exr:mis-mix
将两个总速率与$a q_m + (1 - a) q_s$进行比较。
:::

::: solution exr:mis-mix
根据@prop:mis-rate-weights，P的总和是$a p_m + (1 - a) p_s$。由于$p_m > q_m$和$p_s > q_s$，它大于$a q_m + (1 - a) q_s$。Q的总和是$b q_m + (1 - b) q_s = q_s + b(q_m - q_s)$。由于$q_m - q_s \geq 0$和$a \geq b$，我们得到$q_s + a(q_m - q_s) \geq q_s + b(q_m - q_s)$，即$a q_m + (1 - a) q_s \geq b q_m + (1 - b) q_s$。因此P的总和大于Q的总和。在@ex:mis-clinics中，轻症患者更多会康复，所以要出现逆转就需要$a < b$：在每组中都更好的诊所必须治疗较低比例的轻症患者。
:::

::: hint exr:mis-small-luck
如同证明@prop:mis-regression一样，拥有$t_1 = t$的学生都具备从$\max(1, t - 1)$到$\min(5, t + 1)$的所有技能，且频率相等。
:::

::: solution exr:mis-small-luck
具有$t_1 = t$的这一组学生的技能是从$u = \max(1, t - 1)$到$v = \min(5, t + 1)$的所有整数，每个技能对应3名学生，而$\ell_2$的平均值为0。因此第二次得分的平均值是$\frac{u + v}{2}$。这样对$t = 0, 1, \ldots, 6$就得到1、1.5、2、3、4、4.5和5。对于$t = 2$，即3和4时，第二次得分的平均值等于$t$，所以没有回归。在@prop:mis-regression中，只有$t = 3$没有回归。现在，围绕$t$的技能窗口宽度为3，两端的1和5只对$t \leq 1$和$t \geq 5$把它截断。运气相对于技能越小，回归就越弱。
:::

::: hint exr:mis-falls
将分子和分母同时除以$(1 - f)\alpha$。
:::

::: solution exr:mis-falls
这个分数等于$\dfrac{1}{1 + \frac{w}{\alpha} \cdot \frac{f}{1 - f}}$。令$0 < f < g < 1$。于是$f(1 - g) = f - fg < g - fg = g(1 - f)$，所以$\frac{f}{1 - f} < \frac{g}{1 - g}$。由于$\frac{w}{\alpha} > 0$，$g$时分母比$f$时大，所以这个分数更小。
:::

::: hint exr:mis-bonferroni-lower
对$k$用归纳法。设$B = A_1 \cup \cdots \cup A_{k-1}$，记$P(B \cup A_k) = P(B) + P(A_k) - P(B \cap A_k)$，并注意$B \cap A_k$是$A_i \cap A_k$在$i < k$中的并集。
:::

::: solution exr:mis-bonferroni-lower
对于$k = 1$没有成对的情形，两边都是$P(A_1)$。对于$k = 2$，不等式成为等式，依据是@thm:eql-union。

假设不等式对$k - 1$个事件成立，设$B = A_1 \cup \cdots \cup A_{k-1}$。由@thm:eql-union，
$$ P(B \cup A_k) = P(B) + P(A_k) - P(B \cap A_k) . $$
当结果位于$A_k$中，并且位于某个满足$i < k$的$A_i$中时，该结果位于$B \cap A_k$中。因此，$B \cap A_k$是$A_i \cap A_k$对$i = 1, \ldots, k - 1$取并所得的事件，并且根据@prop:mis-union
$$ P(B \cap A_k) \leq \sum_{i=1}^{k-1} P(A_i \cap A_k) . $$
根据对$k - 1$个事件的结论，$P(B) \geq \sum_{i=1}^{k-1} P(A_i) - \sum_{1 \leq i < j \leq k-1} P(A_i \cap A_j)$。把这两个界代入方程。有$j \leq k - 1$的成对项之和，与有$j = k$的成对项之和，合起来就是所有满足$i < j \leq k$的成对项。所以
$$ P(A_1 \cup \cdots \cup A_k) \geq \sum_{i=1}^{k} P(A_i) - \sum_{1 \leq i < j \leq k} P(A_i \cap A_j) . $$
对于$k = 3$，三个集合的容斥原理表明，两边之差是$P(A_1 \cap A_2 \cap A_3) \geq 0$。
:::
