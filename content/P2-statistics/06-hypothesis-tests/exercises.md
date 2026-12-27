---
title: 练习
---

::: exercise exr:hyt-t-data {level=1}
@ex:cint-batteries中品牌 B 的 10 节电池平均寿命为 17.58 小时，且$s^2 = 1.753$。在 0.05 的水平下，用$t_{9, 0.025} = 2.262$对$\mu = 18$做双侧 t 检验，并从$t(9)$的表中给出 p 值的范围。该检验是否表明均值为 18？
:::

::: exercise exr:hyt-binomial-p {level=1}
一项调查发现，20 名学生中有 8 名步行上学。检验$H_0 : p = \frac12$，备择为$H_1 : p < \frac12$，其中$p$是步行上学的学生比例。给出精确 p 值和双侧 p 值。
:::

::: exercise exr:hyt-size-region {level=1}
一枚硬币抛掷五次，$X$表示出现正面的次数。检验$H_0 : p = \frac12$对$H_1 : p > \frac12$。

1. 求当$X = 5$时拒绝的检验的大小，以及当$X \ge 4$时拒绝的检验的大小。
2. 求两个检验在$p = 0.8$时的功效。
3. 这种形式的非随机化检验可以有哪些大小？
:::

::: exercise exr:hyt-exponential-np {level=2}
设$X_1, \ldots, X_5$为相互独立的指数等待时间，速率为$\lambda$。

1. 使用@thm:hyt-neyman-pearson求出检验水准为0.05的$\lambda = 1$对$\lambda = 2$的最佳检验。利用$2 \lambda \sum_i X_i$服从分布$\chi^2(10)$，且$\chi^2_{10, 0.95} = 3.940$。
2. 计算它的幂。
3. 说明为何相同的检验是$\lambda \le 1$相对于$\lambda > 1$的一致最有力检验（UMP检验）。
:::

::: exercise exr:hyt-z-power {level=2}
对于水平为0.05的单侧 z 检验（@prop:hyt-power-normal）：

1. 求在效应$d = 0.3$和$z_{0.2} = 0.842$下，使功效为0.8的样本量。
2. 求两尾检验在相同功效和效应下的样本量，忽略远尾的小概率部分。
3. 证明：对固定的$n$，$\beta$是$d$中的分布函数，并求其中位数。
:::

::: exercise exr:hyt-die {level=2}
掷一枚骰子60次，各面出现的次数分别为5、8、9、8、10和20。用皮尔逊检验在显著性水平0.05下检验这枚骰子是否公平，使用$\chi^2_{5, 0.05} = 11.070$。哪个面对$X^2$的贡献最大？
:::

::: exercise exr:hyt-two-by-two {level=2}
2×2 的表格第一行的数值为$a$、$b$，第二行的数值为$c$、$d$，总计为$n = a + b + c + d$。

1. 证明
$$ X^2 = \frac{n\,(ad - bc)^2}{(a + b)(c + d)(a + c)(b + d)} . $$
2. 在50名接受新疗法的患者中，有30人康复；在50名接受旧疗法的患者中，有15人康复。在显著性水平0.01下，检验独立性，使用$\chi^2_{1, 0.01} = 6.635$。
:::

::: exercise exr:hyt-sleep-paired {level=2}
使用@ex:hyt-sleep-t的睡眠差异。

1. 检验$H_0 : \mu \le 1$对$H_1 : \mu > 1$，其中$\mu$是以小时计的平均增益，使用$t_{9, 0.05} = 1.833$。
2. 忽略配对关系，对这两列数据进行韦尔奇检验，两列的均值分别为 0.75 和 2.33，方差分别为 3.201 和 4.009。将韦尔奇检验的 p 值与配对检验的 p 值进行比较，并解释差异。
:::

::: exercise exr:hyt-t-power-compute {level=2 compute=true}
使用包 `examples/P2/hypothesis`。

1. 用`TPower`求出满足以下条件的最小$n$：双侧 t 检验在水平0.05下，在$d = 0.5$处具有功效0.8。并与@sec:hyt-logic中双侧检验的 z 公式比较。
2. 用`TPowerSim`和20,000次运行检查你的$n$。两个数相差多少，它们本应相差多少？
3. 对$d = 0.2$和$d = 0.8$重复操作，并以对数刻度绘制$n$与$d$的关系图。
:::

::: exercise exr:hyt-prove-np {level=3}
1. 设$\phi^*$是检验$f_0$对$f_1$在显著性水平$\alpha \in (0, 1)$下的最优检验。证明其功效至少为$\alpha$。提示：将其与检验$\phi \equiv \alpha$比较。
2. 证明：只有当$f_0 = f_1$几乎处处成立时，检验功效才等于$\alpha$。
3. 直接证明离散分布的引理，将$E_1 \phi^* - E_1 \phi$写成样本空间中各点的和。
:::

::: exercise exr:hyt-prove-p-uniform {level=3}
1. 设$T$具有连续分布函数，设$p = P_0(T \ge t)$为简单原假设的p值。从@thm:quantile-transform重新证明@thm:hyt-p-uniform的第二部分。
2. 设$p_1, \ldots, p_k$为真正简单零假设下的独立p值，其统计量连续。证明$-2 \sum_i \ln p_i$服从分布$\chi^2(2k)$。
3. 利用第2部分，将三个独立研究的p值0.08、0.11和0.06合并为一个显著性水平为0.05的检验，使用$\chi^2_{6, 0.05} = 12.592$。
:::

::: exercise exr:hyt-t-lrt {level=3}
对于两个独立的正态样本，样本量分别为$m$和$n$，均值未知，方差相同但未知。证明关于$H_0 : \mu_1 = \mu_2$的似然比统计量满足
$$ \Lambda^{2/(m+n)} = \Bigl(1 + \frac{T^2}{m + n - 2}\Bigr)^{-1} , $$
其中$T$是两样本t检验的统计量。
:::

::: exercise exr:hyt-prove-holm {level=3}
对于排序后的p值$p_{(1)} \le \cdots \le p_{(m)}$，定义调整后的p值
$$ \tilde p_{(j)} = \max_{i \le j} \min\bigl(1, (m - i + 1)\, p_{(i)}\bigr) . $$
1. 证明：霍尔方法在水平$\alpha$下拒绝$H_{(j)}$，当且仅当$\tilde p_{(j)} \le \alpha$。
2. 计算@ex:hyt-ten-p-values的调整后p值，并检验三次拒绝。
3. 再次证明@prop:hyt-holm，写成这种形式：证明若存在某个真原假设使得$\tilde p_{(j)} \le \alpha$，则有$\min_{i \in I_0} p_i \le \frac{\alpha}{m_0}$。
:::

::: exercise exr:hyt-uniform-ump {level=3}
设$X_1, \ldots, X_n$是来自$(0, \theta)$上的均匀分布的样本，检验$H_0 : \theta \le 1$对$H_1 : \theta > 1$。

1. 证明：当$\max_i X_i > (1 - \alpha)^{1/n}$时拒绝的检验，其水平为$\alpha$，并求其功效函数。
2. 证明：它是在水平$\alpha$下的UMP检验，且不需要用到@thm:hyt-karlin-rubin。提示：对$\theta_1 > 1$，用两个集合$\{\max_i x_i \le 1\}$和$\{\max_i x_i > 1\}$，分别限定水平为$\alpha$的任意检验的功效。
3. 求$\theta = 1.2$处检验的功效，其中$n = 10$，$\alpha = 0.05$。
:::

::: exercise exr:hyt-neyman-pearson-1933 {level=4 source=neyman1933}
阅读尼曼与皮尔逊1933年的论文前几节。找出他们所说的两种错误及其选择临界区域的方法，并用@thm:hyt-neyman-pearson的符号表述他们的主要结论。随机化检验如何融入他们的论证之中？
:::

::: exercise exr:hyt-pearson-1900 {level=4 source=pearson1900}
皮尔逊1900年的论文将他的准则应用于数据。选取其中一个例子，重新计算$X^2$。他如何计算自由度？@prop:hyt-pearson-df是否会改变他的结论？将他的“P值”与@def:hyt-p-value的 p 值进行比较。
:::

::: exercise exr:hyt-holm-1979 {level=4 source=holm1979}
依照霍尔1979年论文中关于水平的证明，与@prop:hyt-holm的证明进行比较。然后为每一个假设赋予权重$w_i > 0$与$\sum_i w_i = 1$，按$\frac{p_i}{w_i}$对这些假设进行排序，将剩余假设的阈值替换为$\alpha w_{(j)} / \sum_{i \ge j} w_{(i)}$，并证明新方法能控制家族错误率。
:::

## 讨论

- 一项药物试验报告其主要结果为$p = 0.049$，另一项报告为$p = 0.051$。报纸称第一种药物是成功，第二种是失败。你应该告诉读者什么？
- 实验室检验一个假设，没有拒绝，又收集了二十个数据，再次检验，直到拒绝为止。为什么这会使错误拒绝的概率高于设定的水平？
- 一个大规模研究若拒绝$\mu = 0$，并给出估计值0.03，是否应以与一个样本量小、估计值为0.5但p值相同的研究报告方式相同？
