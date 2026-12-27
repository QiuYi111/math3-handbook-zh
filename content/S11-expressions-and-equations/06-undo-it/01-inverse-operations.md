---
title: 逆运算
---

向前走7步，再向后走7步，你回到起点。数字也如此行为。把7加到4上，得到11。从11中减去7，又回到4。把6乘以3，得到18。将18除以3，又回到6。@fig:und-pairs展示了这两段往返过程。

::: figure fig:und-pairs {fig=s11-und-pairs width=0.6}
两次往返。(a) 加7把4变成11，减7又把11变回4。(b) 乘3把6变成18，除以3又把18变回6。
:::

::: definition def:und-inverse (反运算) {lean="none: a word for a pair of operations; the facts are in the proposition below"}
能撤销另一个运算的运算，叫做它的**逆运算**。加上一个数和减去同一个数，是**逆运算**。乘以一个非$0$的数，再除以同一个数，也是逆运算。
:::

逆运算是相互的。减去7能撤销加7，加上7也能撤销减7。同样，除以3能撤销乘3，乘以3也能撤销除以3。

::: proposition prop:und-undo (逆运算能互相撤销)
设$x$和$a$是数，则

$$
(x + a) - a = x \quad \text{and} \quad (x - a) + a = x.
$$

如果$a \ne 0$，那么也有

$$
(x \cdot a) \div a = x \quad \text{and} \quad (x \div a) \cdot a = x.
$$
:::

::: proof
减去$a$就是加上$-a$。所以$(x + a) - a = x + (a + (-a)) = x + 0 = x$。同样，$(x - a) + a = x + ((-a) + a) = x + 0 = x$。除以$a$就是乘以$\frac{1}{a}$，这个数存在，因为$a \ne 0$。所以$(x \cdot a) \div a = x \cdot (a \cdot \frac{1}{a}) = x \cdot 1 = x$。同样，$(x \div a) \cdot a = x \cdot (\frac{1}{a} \cdot a) = x \cdot 1 = x$。
:::

::: lean prop:und-undo
:::

## 一步方程

像$x + 7 = 12$这样的方程，说明对未知数做了一步：加7。要找出$x$，就要撤销这一步。我们在两边做逆运算，即减7。第五章已证明，这个操作不会改变解集（@thm:bal-moves）。所以新方程与原方程等价，解相同。

::: example ex:und-add (撤销一个加法运算)
解方程$x + 7 = 12$。

$$
\begin{aligned} x + 7 &= 12 && \text{the equation} \\ x + 7 - 7 &= 12 - 7 && \text{subtract 7 from both sides} \\ x &= 5 && \text{compute both sides} \end{aligned}
$$

检验：$5 + 7 = 12$。解是$5$。遮住右边，在纸上重新做一遍步骤。
:::

在数轴上，$x + 7 = 12$表示从$x$向右跳7个单位，落在12上。@fig:und-jump画出了这个跳跃和跳回去的跳跃。

::: figure fig:und-jump {fig=s11-und-jump width=0.7}
从$x$向右跳7个单位，落在12上。从12向左跳7个单位（虚线），落在$x = 5$。
:::

::: example ex:und-subtract (撤销一个减法运算)
解方程$x - 4 = 9$。

$$
\begin{aligned} x - 4 &= 9 && \text{the equation} \\ x - 4 + 4 &= 9 + 4 && \text{add 4 to both sides} \\ x &= 13 && \text{compute both sides} \end{aligned}
$$

检验：$13 - 4 = 9$。
:::

方程$4x = 28$表示：把$x$乘以4。逆运算是除以4。@fig:und-bar-times说明了原因：把28平均分成4份，每份是28的四分之一。

::: figure fig:und-bar-times {fig=s11-und-bar-times width=0.6}
(a) 四份$x$组成一条长为28的条形。(b) 把长为28的条形平均分成4份：其中一份是7。
:::

::: example ex:und-multiply (撤销一个乘法运算)
解方程$4x = 28$。

$$
\begin{aligned} 4x &= 28 && \text{the equation} \\ 4x \div 4 &= 28 \div 4 && \text{divide both sides by 4} \\ x &= 7 && \text{compute both sides} \end{aligned}
$$

检验：$4 \cdot 7 = 28$。
:::

::: example ex:und-divide (撤销一个除法运算)
解方程$\frac{x}{5} = 3$。

$$
\begin{aligned} \frac{x}{5} &= 3 && \text{the equation} \\ \frac{x}{5} \cdot 5 &= 3 \cdot 5 && \text{multiply both sides by 5} \\ x &= 15 && \text{compute both sides} \end{aligned}
$$

检验：$15 \div 5 = 3$。
:::

## 乘以0没有逆运算

任何数乘以0都得0。所以$1 \cdot 0$、$2 \cdot 0$、$3 \cdot 0$和$4 \cdot 0$都等于0。@fig:und-zero画出了汇聚到0的四条箭头。

::: figure fig:und-zero {fig=s11-und-zero width=0.45}
1、2、3、4乘以0，都变成0。从0出发，没有唯一的路回去。
:::

::: example ex:und-zero (反例：乘以0)
乘以0不能用任何运算撤销。如果某个运算能把0带回去，它就得同时得到1、2、3和4。因此我们从不除以0；第五章中乘法那一步也要求乘的数不是0。
:::

::: pitfall pit:und-same-sign (用逆运算撤销，不要用同一步)
解$x - 4 = 9$时，有的学生又减去4，写出$x = 5$。但减4不能撤销减4：这样一共减了8。“减4”的逆运算是“加4”，所以$x = 13$。检验能发现错误：$5 - 4 = 1$，不是$9$。
:::

::: check chk:und-inverse
1. 说出每一步的逆运算：加9，减2，乘6，除以10。
2. 解方程$x + 15 = 40$和$x - 8 = 3$。
3. 解方程$6x = 54$和$\frac{x}{7} = 4$。
4. 为什么“乘以0”没有逆运算？
:::
