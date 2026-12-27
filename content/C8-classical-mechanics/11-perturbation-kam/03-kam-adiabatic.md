---
title: 绝热不变量
---

将一盏灯挂在绳子上，慢慢拉绳子的同时让灯摆动。能量会发生变化，因为你在做功。振幅和频率也会改变。但有一个量几乎保持不变，那就是作用量。

## 一个变化缓慢的参数

设$H(q, p, \tau)$为一个依赖于参数$\tau$的单自由度哈密顿函数。我们让该参数缓慢变化，其变化率为$\tau = \varepsilon t$。在时间$1/\varepsilon$内，参数从$0$变到$1$，因此发生有限的变化。能量一般也发生相同的变化。

::: definition def:kam-adiabatic-invariant (绝热不变量)
一个函数 $A(q, p, \tau)$ 是 $H(q, p, \varepsilon t)$ 的一个 **绝热不变量**，如果对每一个 $\kappa > 0$，存在一个 $\varepsilon_0 > 0$，使得在 $0 < \varepsilon < \varepsilon_0$ 时所考虑的解满足
$$ \bigl\lvert A\bigl( q(t), p(t), \varepsilon t \bigr) - A\bigl( q(0), p(0), 0 \bigr) \bigr\rvert < \kappa \qquad \text{for } 0 \le t \le \frac1\varepsilon . $$ {#eq:kam-adiabatic-def}
:::

::: lean def:kam-adiabatic-invariant
:::

::: proposition prop:kam-adiabatic (作用是一个绝热不变量)
假设对于包含$[0, 1]$的某个开区间内的每个固定$\tau$，系统$H(q, p, \tau)$在一个区域上具有作用-角变量$(\varphi, I)$，且满足$a < I < b$。这里$I$是闭轨所围面积除以$2\pi$。设变量关于$\tau$光滑变化，频率为$\nu(I, \tau) > 0$。设$a < a' < b' < b$。则存在$C$和$\varepsilon_0 > 0$，使得当$0 < \varepsilon < \varepsilon_0$时，每个满足$a' \le I(0) \le b'$的解都满足
$$ \lvert I(t) - I(0)\rvert \le C\varepsilon \qquad \text{for } 0 \le t \le \frac1\varepsilon . $$ {#eq:kam-adiabatic-bound}
:::

::: lean prop:kam-adiabatic
:::

你将在@exr:kam-adiabatic中证明这一点。证明依赖两个事实。第一，沿解曲线$I' = \varepsilon g(\varphi, I, \tau)$，对冻结的$\tau$而言$I$是常数。第二，$g$在$\varphi$上的平均值为$0$。原因在于面积：映射$(\varphi, I) \mapsto (q, p)$对每个$\tau$都保持面积。所以曲线$I = \text{const}$对每个$\tau$都围成相同的面积$2\pi I$，其上的点向外移动多少，就向内移动多少。平均原理于是给出$J' = 0$；在只有一个角变量且$\nu > 0$的情形，其误差规模为$\varepsilon$。

需要假设$\nu > 0$。在分界线附近，频率趋近于$0$，而在该处，作用量的变化不是$O(\varepsilon)$。

## 用绳子悬挂的单摆

::: example ex:kam-pendulum-rope (长度缓慢增长的单摆)
设单摆质量为$1$，长度为$\ell(\tau)$，其中$\tau = \varepsilon t$。哈密顿函数为
$$ H(q, p, \tau) = \frac{p^2}{2\ell(\tau)^2} - g\ell(\tau)\cos q , $$ {#eq:kam-rope}
差一个仅依赖于时间的项。对于围绕$q = 0$的小幅摆动，若能量$E$高于最低点，则系统是频率为$\nu = \sqrt{g/\ell}$的振子。其作用量为$I \approx E/\nu$。因此，作用量恒定意味着
$$ E \propto \ell^{-1/2} , \qquad \text{amplitude} \propto \ell^{-3/4} . $$ {#eq:kam-rope-laws}
第二个结论源自$E \approx \frac12g\ell\,q_{\max}^2$。若长度缓慢加倍，高于最低点的能量乘以$0.71$，摆角乘以$0.59$。
:::

对于大摆角，作用量没有初等公式，但@prop:larn-pendulum用椭圆积分把它写出来。程序包`examples/C8/kam`用算术-几何平均计算作用量，并用@alg:foe-rk4的方法追踪单摆。我们取$g = 1$、$\ell = 1 + \varepsilon t$，并设初始时刻静止，$q(0) = 1$。

| $\varepsilon$ | 0.01 | 0.005 | 0.0025 |
| --- | --- | --- | --- |
| $I$ 的最大相对变化量 | 0.0083 | 0.0041 | 0.0021 |

对于$\varepsilon = 0.01$，高于最低点的能量从$0.4597$降至$0.3329$，损失了$28$%。作用量的变化小于$1$%，且变化与$\varepsilon$成正比。

在@fig:kam-adiabatic中，轨道改变其形状但保持其面积。

::: figure fig:kam-adiabatic {fig=c8-kam-adiabatic width=0.95}
参数为$\ell = 1 + \varepsilon t$和$\varepsilon = 0.01$的单摆。(a) 在$q$—$p$平面内，第一次摆动（虚线）和最后一次摆动（高亮）的轨道。曲线变得又窄又高，面积保持不变。(b) 高于最低点的能量（浅色）和作用量（高亮），各自除以初始值，随$\varepsilon t$的变化。
:::

把@fig:kam-adiabatic(a)中的两条曲线看作证明的示意图。第一条曲线上的一族点移到靠近最后一条曲线的一族点。由@thm:hmec-liouville，流保持面积，而缓慢的变化对各点的处理几乎相同。

::: check chk:kam-adiabatic
1. 一个质量为$1$的球，在距离为$L$的两堵墙之间以速度$v$弹跳。求其作用量。若$L$缓慢变为原来的一半，其能量会发生什么变化？
2. 一个孩子通过移动身体，在几次摆动中就把秋千的振幅加倍。这为什么不违背@prop:kam-adiabatic？
:::
