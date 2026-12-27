---
title: 练习
---

::: exercise exr:ltis-convolve {level=1}
设$x = (1, 2, 3)$和$h = (1, -1)$，都从时间$0$开始。用$h$的平移副本之和以及反向响应，计算$x * h$。为什么输出样本加起来等于$0$？
:::

::: exercise exr:ltis-six-systems {level=1}
下列系统中哪些是线性的，哪些是时不变的？前五个作用于所有信号，最后一个作用于$\ell^1$中的信号。

1. $y[n] = x[n-2] - 3x[n]$
2. $y[n] = x[-n]$
3. $y[n] = x[n] + 1$
4. $y[n] = \lvert x[n] \rvert$
5. $y[n] = \cos\big(\frac{\pi n}{4}\big)\, x[n]$
6. $y[n] = \sum_{k \le n} x[k]$
:::

::: exercise exr:ltis-average-response {level=1}
计算因果平均$y[n] = \frac13(x[n] + x[n-1] + x[n-2])$的频率响应。求它在$[-\pi, \pi]$中的零点。这个滤波器从记录中去除了哪些周期？12 个月值的平均去除了哪些周期？
:::

::: exercise exr:ltis-chain {level=1}
设$h = \frac{1}{16}(1, 4, 6, 4, 1)$从时间$0$开始。把它的多项式写成乘积形式。求滤波器的增益，并求它在$\omega = \frac{\pi}{2}$处以分贝表示的增益。
:::

::: exercise exr:ltis-eigenvectors {level=2}
证明@prop:ltis-eigenvectors的（b）和（c）部分。
:::

::: exercise exr:ltis-step-response {level=2}
求单位阶跃输入$x = u$和$0 < a < 1$下，从静止开始的系统$y[n] = a\, y[n-1] + (1-a)\, x[n]$的输出$y$。对于$a = 0.9$，$y$首次达到$0.95$需要多少个采样点？证明任意稳定因果滤波器的阶跃响应趋于$\hat h(0)$。
:::

::: exercise exr:ltis-autocorrelation {level=2}
证明@prop:ltis-autocorrelation。（b）使用$r_x[k] = \langle S^k x, x \rangle$和@prop:ltwo-polarized。（c）的严格不等式，考虑柯西-施瓦茨不等式取等号的情形。
:::

::: exercise exr:ltis-remove-constant {level=2}
(a) 求有两个抽头$h[0], h[1]$的滤波器，使它把每个常数都映为$0$，并让音调$(-1)^n$保持不变。它的增益是多少？

(b) 设 $0 < a < 1$。证明递推关系 $y[n] = a\, y[n-1] + \frac{1+a}{2}\,(x[n] - x[n-1])$具有相同的两个性质。比较两种滤波器在 $\omega = 0.5$ 处当 $a = 0.9$ 时的增益。
:::

::: exercise exr:ltis-delay-at-zero {level=2}
设$-1 < a < 1$。证明频率响应为$\frac{1}{1 - a e^{-i\omega}}$的滤波器在$\omega = 0$处的群延迟为$\frac{a}{1-a}$。求在$\omega = \pi$处的延迟。
:::

::: exercise exr:ltis-noise-gain {level=2}
平滑器应保持常数，所以$\sum_n h[n] = 1$。设它的输入是一个常数加上方差为$\sigma^2$的白噪声。

(a) 证明有$L$个抽头的滤波器不能使噪声方差小于$\sigma^2/L$，并且只有普通平均能达到这个值。

(b) 设 $0 < a < 1$。证明递推关系式 $h[n] = (1-a)\, a^n$ 对于 $n \ge 0$ 的输出方差为 $\frac{1-a}{1+a} \sigma^2$。对于哪些 $L$，$L$ 个样本的平均值具有相同的方差？比较两个滤波器在 $\omega = 0$ 处的延迟。
:::

::: exercise exr:ltis-banach-limit {level=3}
证明@prop:ltis-banach-limit。对复信号的界，选择$\alpha$，使$e^{i\alpha} L(x)$为实数且非负。
:::

::: exercise exr:ltis-hilbert {level=3}
证明@prop:ltis-hilbert-filter。从定义在$(0, \pi)$上的函数$m(\omega) = -i$和定义在$(-\pi, 0)$上的函数$m(\omega) = i$出发，用此变换计算信号，并利用@thm:ltis-multiplier。
:::

::: exercise exr:ltis-unbounded {level=3}
找出一个$h \in \ell^2$，使$x \mapsto x * h$不能把$\ell^2$有界地映到$\ell^2$。先证明对每个$x \in \ell^2$，$x * h$存在且有界。哪些函数$\hat h$能给出例子？
:::

::: exercise exr:ltis-colored-noise {level=3}
一个记录有$N$个样本，$y = A s + w \in \mathbb{C}^N$，其中$s \ne 0$是已知的。噪声$w$的均值为$0$。它的协方差矩阵$K$，$K_{jk} = \mathbb{E}\, w_j \overline{w_k}$，是正定的。对于$g \in \mathbb{C}^N$，考虑数值$g^* y$，其中$g^*$是共轭转置。证明$\lvert g^* s \rvert^2 / \mathbb{E}\, \lvert g^* w \rvert^2 \le s^* K^{-1} s$，并找出使等号成立的所有$g \ne 0$。当$w$的各分量互不相关、方差分别为$\sigma_1^2, \dots, \sigma_N^2$时，哪个$g$最佳？
:::

::: exercise exr:ltis-barker-report {level=4 source=barker1953}
哪些由$N$组成的符号序列，对所有$k \ne 0$都有自相关大小不超过$1$？写一份报告。对长度 2、3、4、5、7 和 11，各找出这样的一个序列。证明把序列倒过来、改变所有符号、以及改变每第二个符号，都保持这个性质。说明关于奇数长度[@turyn1961]和长码[@borwein2014]证明了什么。
:::

::: exercise exr:ltis-radar-report {level=4 source=turin1960}
雷达接收机根据匹配滤波器的输出来判断有没有回波、回波何时到达。写一份报告。解释为什么是脉冲的能量，而不是它的形状，决定了看到回波的机会；以及为什么是形状决定了时间能读出得多准。当目标移动，使回波的频率改变时，会有什么变化？
:::

::: exercise exr:ltis-barker-search {level=2 compute=true}
计算所有由 13 个符号组成的$2^{13}$个序列的自相关，并统计满足$\lvert r[k] \rvert \le 1$的有多少个$1 \le k \le 12$。然后对长度 2 到 16 逐一照做。
:::

::: exercise exr:ltis-lean-energy {level=2 lean=true}
信号$h[n] = 2^{-n}$（$n \ge 0$）的能量为$\frac43$。在 Lean 中用`tsum_geometric_of_norm_lt_one`证明这一点。

```lean
import Mathlib

theorem ltis_energy_half : ∑' n : ℕ, ((1 / 2 : ℝ) ^ n) ^ 2 = 4 / 3 := by
  sorry
```
:::

::: lean exr:ltis-lean-energy
:::

## 谈谈它

- 向朋友解释：为什么对一次敲击的回答，能给出对所有记录的回答。你在哪里用到系统对所有时间一视同仁这一点？
- 用你自己的话讲匹配滤波器，以鼓掌和它的回声为例。
- 项目：用三种平滑器平滑你自己的记录，比如每天走的步数。画出四幅图。
