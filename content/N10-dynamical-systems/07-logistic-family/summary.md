---
title: 本章小结
---

- 对逻辑斯蒂方程作欧拉步，得到$[0, 1]$上的逻辑斯蒂映射$f_\mu(x) = \mu x (1 - x)$，$0 < \mu \le 4$（@eq:logi-euler，@def:logi-logistic-map）。其不动点$0$和$p_\mu = 1 - 1/\mu$的乘子分别为$\mu$和$2 - \mu$。对于$0 < \mu \le 3$，每条轨道都趋于一个不动点；这可以用$f$或$f^2$的单调性论证证明（@lem:logi-monotone，@thm:logi-global，@fig:logi-cobwebs）。
- 在$\mu = 3$处产生一个乘子为$5 - (\mu - 1)^2$的吸引$2$-周期，它一直吸引到$1 + \sqrt6$（@prop:logi-two-cycle，@fig:logi-two-cycle）。倍周期级联$\mu_1 < \mu_2 < \cdots$趋向$\mu_\infty = 3.5699456$（@eq:logi-mu-infinity）。分岔图追踪$\frac12$的轨道并检测其周期（@alg:logi-diagram，@fig:logi-opening），但接近倍增时，周期轨道被逼近得很慢（@pit:logi-near-flip）。
- 谢尔科夫斯基序先列出奇数，再列出它们的2倍、4倍，依此类推，最后以降序列出$2$的幂（@def:logi-sharkovskii-order，@eq:logi-sharkovskii，@fig:logi-sharkovskii）。若区间上的连续映射有一个素周期为$n$的点，则它也有一切排在$n$之后的素周期的点（@thm:logi-sharkovskii）。证明使用区间覆盖图（@prop:logi-covering，@fig:logi-covering），由此得到从周期三起的全部周期（@thm:logi-period-three），以及迭代的周期（@lem:logi-iterate-period）。倍增算子构造出周期恰为该序各尾段中周期的映射（@eq:logi-doubling，@prop:logi-tails）。
- 三周期窗口在$1 + \sqrt8$处打开，此时出现一个$3$-周期，此后该映射具有从三周期起的所有周期（@fig:logi-window）。一个三周期点还给出一个不可数的混乱集，其中的轨道不断靠近又分开，永无止境（@def:logi-scrambled，@thm:logi-li-yorke）。
- Schwarzian 导数$S f = f'''/f' - \frac32 (f''/f')^2$在$f_\mu$上为负，并且在复合下仍为负（@def:logi-schwarzian，@eq:logi-schwarzian，@prop:logi-schwarzian-composition，@fig:logi-schwarzian）。于是$|f'|$没有正的局部极小值（@lem:logi-minimum），并且每个吸引周期的直接吸引域都包含一个临界点或一个端点（@thm:logi-singer）。所以$f_\mu$至多有一个吸引周期，而$\frac12$的轨道会找到它（@cor:logi-one-cycle）。
- 周期中包含$\frac12$的周期称为超稳定周期，周期为$2^n$的超稳定参数$s_n$与级联交错（@prop:logi-superstable）。在$\mu$处使用导数的牛顿法可以算出这些参数（@eq:logi-parameter-derivative，@alg:logi-superstable）。它们的间隙之比趋于费根鲍姆常数$\delta = 4.6692016$，而$\frac12$附近按$\alpha = 2.5029079$缩小尺度；这在每个经过级联的具有二次极大值的族中都成立（@thm:logi-feigenbaum，@eq:logi-feigenbaum，@fig:logi-feigenbaum）。重整化算子解释了这种普遍性（@eq:logi-renormalization，@fig:logi-self-similar）。
- 单峰映射给每个点指定一个由字母$L$、$C$和$R$组成的行程，其揉捏序列是临界值的行程（@def:logi-unimodal，@eq:logi-itinerary，@def:logi-kneading）。在奇偶字典序下，行程随点单调（@def:logi-parity-order，@prop:logi-itinerary-order）。对于逻辑斯蒂族，揉捏序列随$\mu$增大而增大，所以周期集只会扩大；级联中的超稳定字按一条简单规则加倍（@thm:logi-monotone-kneading，@eq:logi-doubling-word，@fig:logi-kneading）。
