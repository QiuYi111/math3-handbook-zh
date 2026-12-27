---
title: 高阶泰勒公式
---

对于高于二阶的项，索引$i_1, \dots, i_m$的求和变得很长。从@prop:hder-order-free开始，对于属于$C^m$类的函数，索引的顺序不再重要；只关心每个索引出现的次数。多重索引记录这些次数。

::: definition def:multi-index (多指标)
长度为$n$的**多指标**是一列整数$\alpha = (\alpha_1, \dots, \alpha_n)$，其中$\alpha_i \ge 0$。它的阶是$|\alpha| = \alpha_1 + \dots + \alpha_n$，阶乘是$\alpha! = \alpha_1! \cdots \alpha_n!$。当$\mathbf{h} \in \mathbb{R}^n$时，记$\mathbf{h}^\alpha = h_1^{\alpha_1} \cdots h_n^{\alpha_n}$。对属于$C^{|\alpha|}$类的函数$f$，记
$$ \partial^\alpha f = \partial_1^{\alpha_1} \cdots \partial_n^{\alpha_n} f , $$
对每个$i$，关于$x_i$求$\alpha_i$次偏导数，顺序任意。
:::

::: lean def:multi-index
:::

例如，在两个变量的情形下，多指标$\alpha = (1, 2)$的阶为$3$，阶乘为$1! \, 2! = 2$；当$\mathbf{h} = (h, k)$时，$\mathbf{h}^\alpha = h k^2$，且$\partial^\alpha f = f_{xyy}$。多指标$(0, 0)$给出$\partial^{(0,0)} f = f$。@fig:hder-multi-index-grid展示了两变量中阶数不超过3的多指标。

::: figure fig:hder-multi-index-grid {fig=n2-multi-index-grid width=0.55}
两变量中阶数不超过3的多指标$\alpha = (\alpha_1, \alpha_2)$，画成网格上的点。每个点标出对应的单项式$x^{\alpha_1} y^{\alpha_2}$。阶为$m$的点在直线$\alpha_1 + \alpha_2 = m$上，共有$m + 1$个。
:::

$n$个变量中，阶为$m$的多指标个数，等于把$m$写成$n$个非负整数$\ge 0$之和的有序方式数，即$\binom{m + n - 1}{n - 1}$。两个变量时，这是$m + 1$，如图所示。用这一记号，多项式定理写作：
$$ (h_1 + \dots + h_n)^m = \sum_{|\alpha| = m} \frac{m!}{\alpha!} \, \mathbf{h}^\alpha . $$ {#eq:hder-multinomial}
系数$m!/\alpha!$计数下标列表$(i_1, \dots, i_m)$的个数，其中每个$i$出现$\alpha_i$次。共有$m!$种$m$个位置的排列，而把占着$i$的那些位置的$\alpha_i!$种排列视为相同，得到同一个列表。

::: lemma lem:hder-derivatives-along-segment (沿线段求导) {lean="none: the statement uses multi-indices and the partial derivatives for them, which this library has not defined yet"}
设$f$在开集$U \subseteq \mathbb{R}^n$上属于$C^m$类，且$\varphi(t) = f(\mathbf{a} + t\mathbf{h})$为值$t$在开区间上的函数，满足$\mathbf{a} + t\mathbf{h} \in U$。则
$$ \frac{\varphi^{(m)}(t)}{m!} = \sum_{|\alpha| = m} \frac{\partial^\alpha f(\mathbf{a} + t\mathbf{h})}{\alpha!} \, \mathbf{h}^\alpha . $$ {#eq:hder-phi-m}
:::

::: proof
我们对$j \le m$用归纳法证明
$$ \varphi^{(j)}(t) = \sum_{i_1, \dots, i_j = 1}^{n} h_{i_1} \cdots h_{i_j} \, \partial_{i_j} \cdots \partial_{i_1} f(\mathbf{a} + t\mathbf{h}) . $$
当$j = 0$时，这就是$\varphi$的定义。若它对$j < m$成立，则每一项都是常数乘以函数$g(\mathbf{a} + t\mathbf{h})$，其中$g$属于$C^1$类。由@eq:chain-along-curve，其导数为$\sum_{i} h_{i} \, \partial_{i} g(\mathbf{a} + t\mathbf{h})$，由此得到$j + 1$的公式。当$j = m$时，按记录下标出现次数的多指标$\alpha$把列表$(i_1, \dots, i_m)$分组。由@prop:hder-order-free，同组的所有列表给出相同的导数$\partial^\alpha f$和相同的乘积$\mathbf{h}^\alpha$；由上面的计数，每组有$m!/\alpha!$个列表。再除以$m!$。
:::

借助这一引理，N1 的定理可以像@sec:hder-taylor中那样推广到任意阶。

::: theorem thm:taylor-higher-order-rn ($k$阶泰勒公式) {lean="none: the statement uses multi-indices and the partial derivatives for them, which this library has not defined yet"}
设$U \subseteq \mathbb{R}^n$为开集，设$k \ge 1$，且设$[\mathbf{a}, \mathbf{a} + \mathbf{h}] \subseteq U$。

1. 若$f$在$U$上属于类$C^{k+1}$，则线段$[\mathbf{a}, \mathbf{a} + \mathbf{h}]$上存在一点$\mathbf{c}$，使得
$$ f(\mathbf{a} + \mathbf{h}) = \sum_{|\alpha| \le k} \frac{\partial^\alpha f(\mathbf{a})}{\alpha!} \, \mathbf{h}^\alpha + \sum_{|\alpha| = k + 1} \frac{\partial^\alpha f(\mathbf{c})}{\alpha!} \, \mathbf{h}^\alpha . $$ {#eq:hder-taylor-k-lagrange}
2. 若$f$在$U$上属于类$C^k$，则当$\mathbf{h} \to \mathbf{0}$
$$ f(\mathbf{a} + \mathbf{h}) = \sum_{|\alpha| \le k} \frac{\partial^\alpha f(\mathbf{a})}{\alpha!} \, \mathbf{h}^\alpha + o(\lVert \mathbf{h} \rVert^k) . $$ {#eq:hder-taylor-k-peano}
:::

::: proof
1. 函数$\varphi(t) = f(\mathbf{a} + t\mathbf{h})$在包含$[0, 1]$的开区间上$k + 1$次可导。由@thm:taylor-lagrange，存在$\tau \in (0, 1)$，使得
$$ \varphi(1) = \sum_{m=0}^{k} \frac{\varphi^{(m)}(0)}{m!} + \frac{\varphi^{(k+1)}(\tau)}{(k+1)!} . $$
将每一项替换为@eq:hder-phi-m，并令$\mathbf{c} = \mathbf{a} + \tau\mathbf{h}$。
2. 取球$B(\mathbf{a}, r) \subseteq U$，并取$\lVert \mathbf{h} \rVert < r$。将第一部分中的$k$换成$k - 1$（当$k = 1$时，这就是中值定理，@prop:chain-mvt-scalar），得到线段上的一点$\mathbf{c}$，使得
$$ f(\mathbf{a} + \mathbf{h}) = \sum_{|\alpha| \le k} \frac{\partial^\alpha f(\mathbf{a})}{\alpha!} \, \mathbf{h}^\alpha + \sum_{|\alpha| = k} \frac{\partial^\alpha f(\mathbf{c}) - \partial^\alpha f(\mathbf{a})}{\alpha!} \, \mathbf{h}^\alpha . $$
每个坐标满足$|h_i| \le \lVert \mathbf{h} \rVert$，所以当$|\alpha| = k$时，$|\mathbf{h}^\alpha| \le \lVert \mathbf{h} \rVert^k$。因为$\alpha! \ge 1$，最后的和不超过$\lVert \mathbf{h} \rVert^k$乘以$\sum_{|\alpha| = k} |\partial^\alpha f(\mathbf{c}) - \partial^\alpha f(\mathbf{a})|$，而且这个有限项的和当$\mathbf{h} \to \mathbf{0}$时趋于 0，这是由$k$阶导数在$\mathbf{a}$处的连续性得到的。
:::

当$k = 2$时，对$|\alpha| = 2$求和得到$\tfrac12 \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \mathbf{h}$，定理就还原出@thm:taylor-second-order-rn，且第一部分中的光滑性提高了一阶。两个变量时，阶为$m$的项是
$$ \sum_{j=0}^{m} \frac{1}{j! \, (m - j)!} \, \frac{\partial^m f}{\partial x^j \, \partial y^{m-j}}(\mathbf{a}) \, h^j k^{m-j} = \frac{1}{m!} \sum_{j=0}^{m} \binom{m}{j} \frac{\partial^m f}{\partial x^j \, \partial y^{m-j}}(\mathbf{a}) \, h^j k^{m-j} , $$
其中用到 N1 的二项式系数。

::: example ex:hder-taylor-three (三阶泰勒多项式)
设$f(x, y) = e^x \cos y$在原点处。三阶导数为$f_{xxx} = e^x \cos y$、$f_{xxy} = -e^x \sin y$、$f_{xyy} = -e^x \cos y$和$f_{yyy} = e^x \sin y$，它们在原点处的值分别为$1, 0, -1, 0$。多重指标$(3, 0)$和$(1, 2)$对应的阶乘分别为$6$和$2$。因此三阶项为$x^3/6 - xy^2/2$，且
$$ T_3(x, y) = 1 + x + \tfrac12 (x^2 - y^2) + \tfrac16 (x^3 - 3xy^2) . $$
在$(0.1, 0.2)$处，得到$1.0831667$，而$f$的值为$1.0831411$。误差由$T_2$的$0.0019$降至$0.000026$。
:::

::: check chk:hder-multi-index
1. 列出三个变量的二阶多重指标，并写出各自的阶乘。共有多少个？
2. 在二元函数的四阶泰勒多项式中，$h^2 k^2$的系数是多少？
:::
