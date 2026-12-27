---
title: 运动作为一条曲线
---

$N$个点的运动是$(\mathbb{R}^3)^N$中的一条曲线。要说明哪些曲线会在自然界中出现，我们需要一种所有观察者都认同的空间与时间描述，以及一条挑选出这些运动的定律。本节同时给出这两者 [@arnold1989, §§1-2]。

## 空间、时间与伽利略群

一个事件是$\mathbb{R} \times \mathbb{R}^3$中的一个点 $(t, \mathbf{x})$：一个时间，一个地点。对于两个事件之间的时间间隔 $t_2 - t_1$，以及两个同时发生的事件之间的距离 $\lvert \mathbf{x}_2 - \mathbf{x}_1 \rvert$，所有观察者的看法都一致。但对于发生在不同时刻的两个事件，他们的看法并不一致：火车上的乘客把杯子放在车内的一个位置，但在地面上看来，却是在两个不同的位置放下的。

::: definition def:nwtn-galilean-group (伽利略群)
伽利略变换是$\mathbb{R} \times \mathbb{R}^3$的一个仿射双射，它保持任意两个事件之间的时间间隔以及任意两个同时发生的事件之间的距离。这些映射在复合运算下构成一个群，称为**伽利略群**。
:::

::: lean def:nwtn-galilean-group
:::

有三种类型很容易看出来。设$\mathbf{u}, \mathbf{b} \in \mathbb{R}^3$，$s \in \mathbb{R}$和$R \in O(3)$。匀速运动是$g_1(t, \mathbf{x}) = (t, \mathbf{x} + \mathbf{u} t)$，平移是$g_2(t, \mathbf{x}) = (t + s, \mathbf{x} + \mathbf{b})$，旋转是$g_3(t, \mathbf{x}) = (t, R\mathbf{x})$（还可以是反射）。

::: proposition prop:nwtn-galilean-structure (伽利略变换的形式)
一个映射$g$为$\mathbb{R} \times \mathbb{R}^3$是伽利略变换当且仅当存在唯一的$s \in \mathbb{R}$、$\mathbf{u}, \mathbf{b} \in \mathbb{R}^3$和$R \in O(3)$。
$$ g(t, \mathbf{x}) = (t + s, \ R\mathbf{x} + \mathbf{u} t + \mathbf{b}) . $$ {#eq:nwtn-galilean}
因此，每个伽利略变换都可以写成匀速运动、平移和旋转的乘积 $g_1 \circ g_2 \circ g_3$，而且这种写法是唯一的。
:::

::: proof
形式为@eq:nwtn-galilean的映射是仿射的，并保持时间间隔。对于在时间$t$发生的两个事件，其像之间的差为$R(\mathbf{x}_2 - \mathbf{x}_1)$，其长度为$\lvert \mathbf{x}_2 - \mathbf{x}_1 \rvert$。其逆映射为$(t, \mathbf{x}) \mapsto (t - s, R^{\mathsf T}(\mathbf{x} - \mathbf{u}(t - s) - \mathbf{b}))$。

反之，仿射变换具有形式 $g(t, \mathbf{x}) = (\alpha t + \mathbf{a} \cdot \mathbf{x} + s, \ B\mathbf{x} + \mathbf{u} t + \mathbf{b})$，其中 $3 \times 3$为一个 $B$矩阵。若 $g$是伽利略变换，则对所有事件有 $\alpha(t_2 - t_1) + \mathbf{a} \cdot (\mathbf{x}_2 - \mathbf{x}_1) = t_2 - t_1$，因此 $\alpha = 1$且 $\mathbf{a} = \mathbf{0}$。对于同时发生的事件，其像在距离 $\lvert B(\mathbf{x}_2 - \mathbf{x}_1) \rvert$处也是同时的。所以对每一个 $\mathbf{w}$都有 $\lvert B\mathbf{w} \rvert = \lvert \mathbf{w} \rvert$，且 $B$是正交的。

参数是唯一的：$g(0, \mathbf{0}) = (s, \mathbf{b})$，而$g(t, \mathbf{0})$的位置是$\mathbf{u} t + \mathbf{b}$，$g(0, \mathbf{x})$的位置是$R\mathbf{x} + \mathbf{b}$。最后，$g_1 \circ g_2 \circ g_3 (t, \mathbf{x}) = (t + s, R\mathbf{x} + \mathbf{b} + \mathbf{u}(t + s))$。$g$恰好当平移使用$\mathbf{b} - \mathbf{u} s$而不是$\mathbf{b}$时才成立。
:::

::: lean prop:nwtn-galilean-structure
:::

这个群有$1 + 3 + 3 + 3 = 10$个参数，而@exr:nwtn-galilean-dimension表明它是一个10维流形。

## 惯性参考系

一个坐标系的选择就是一种参考系$(t, \mathbf{x})$。伽利略描述了在平静水面航行的船舱：在船舱内，没有任何实验能判断船是否在运动。

::: definition def:nwtn-inertial-frame (惯性参考系) {lean="none: it is a principle about nature and not a definition inside mathematics"}
伽利略相对性原理指出，存在一类参考系，称为**惯性参考系**，对任何一个惯性参考系做任意一个伽利略变换，得到的仍然是惯性参考系。封闭系统的运动定律在每个惯性参考系中都具有相同的形式。封闭系统是指不受外界作用的质点系统。
:::

这个原理是经验事实，不是定理。在旋转的旋转木马上，它就不成立：物体似乎没有原因地横向移动。@fig:nwtn-galilean展示了在两个惯性参考系中的同一个运动。轨迹不同，但加速度相同。

::: figure fig:nwtn-galilean {fig=c8-nwtn-galilean width=1.0}
在参考系$K$中，石头在时刻$0, 0.5, \dots, 4$的位置是$(t, 2t - t^2/2)$。在以速度$(1.5, 0)$运动的参考系$K'$中，石头的位置是$(-0.5 t, 2t - t^2/2)$。两条曲线形状不同，但加速度$(0, -1)$（箭头）相同。
:::

## 牛顿方程

牛顿的确定性原理指出，某一时刻所有质点的位置和速度决定了整个运动，因此也决定了加速度。对于$N$个质量分别为$m_i > 0$和$\mathbf{x} = (\mathbf{x}_1, \dots, \mathbf{x}_N)$的质点，方程为
$$ m_i \, \mathbf{x}_i'' = \mathbf{F}_i(\mathbf{x}, \mathbf{x}', t), \qquad i = 1, \dots, N , $$ {#eq:nwtn-newton}
这是**牛顿方程**，而$\mathbf{F}_i$是作用在点$i$上的力。物理学通过实验找出这些力，例如万有引力定律。数学则将其作为已知条件。

令$\mathbf{v} = \mathbf{x}'$，则@eq:nwtn-newton成为关于$\mathbb{R}^{6N}$的一阶方程组$\mathbf{x}' = \mathbf{v}$、$\mathbf{v}_i' = \mathbf{F}_i/m_i$。从现在起，假设这些力是$C^1$类的，因此它们是局部利普希茨的。于是，皮卡-林德洛夫定理（@thm:exu-picard-lindelof）保证：对每个初始时刻、初始位置和初始速度，都恰好有一个解。这与确定性原理相符。

## 相对论对力的看法

设一个封闭系统的力定义在一组$(\mathbf{x}, \mathbf{v}, t)$上，该组在伽利略变换下映射到自身，且对所有点整体具有$\mathbf{x}$和$\mathbf{v}$。引力定义在任意两点不相交的地方。伽利略变换$g$将每一运动事件$(t, \mathbf{x}_i(t))$移动至$g(t, \mathbf{x}_i(t))$。通过@def:nwtn-inertial-frame，每个运动的像仍然是一个运动。

::: proposition prop:nwtn-galilean-invariance (力的伽利略不变性)
设每一个伽利略变换都把@eq:nwtn-newton的解映射为解。那么：

1. 这些力与$t$无关；
2. 它们只通过差值$\mathbf{x}_i - \mathbf{x}_j$和$\mathbf{x}_i' - \mathbf{x}_j'$来依赖位置和速度；
3. 对每一个 $R \in O(3)$，都有 $\mathbf{F}_i(R\mathbf{x}, R\mathbf{v}) = R \, \mathbf{F}_i(\mathbf{x}, \mathbf{v})$，其中 $R$ 作用于每个点。
:::

::: proof
设$g$的参数为@eq:nwtn-galilean。解的像为$\mathbf{y}_i(t + s) = R\mathbf{x}_i(t) + \mathbf{u} t + \mathbf{b}$。则$\mathbf{y}_i' = R\mathbf{x}_i' + \mathbf{u}$且$\mathbf{y}_i'' = R\mathbf{x}_i''$。由于$\mathbf{y}$是解，
$$ R \, \mathbf{F}_i(\mathbf{x}, \mathbf{x}', t) = \mathbf{F}_i(R\mathbf{x} + \mathbf{u} t + \mathbf{b}, \ R\mathbf{x}' + \mathbf{u}, \ t + s) . $$
由@thm:exu-picard-lindelof可知，每条解在每个时间$t$都经过每个$(\mathbf{x}, \mathbf{v})$，因此在整个集合上成立。利用$R = I$和$\mathbf{u} = \mathbf{b} = \mathbf{0}$可得第一部分。利用$R = I$、$s = 0$、$\mathbf{u} = \mathbf{0}$和$\mathbf{b} = -\mathbf{x}_1$，作用力等于其在点$\mathbf{x}_j - \mathbf{x}_1$处的值。利用$t = 0$、$\mathbf{b} = \mathbf{0}$和$\mathbf{u} = -\mathbf{v}_1$，速度也满足相同关系。这是第二部分。第三部分是情形$s = 0$、$\mathbf{u} = \mathbf{b} = \mathbf{0}$。
:::

::: lean prop:nwtn-galilean-invariance
:::

::: example ex:nwtn-inertia (空间中的一个质点)
对于一个质点，没有差值，因此力$\mathbf{F}$是一个常向量。由第3部分，取$R = -I$，得$-\mathbf{F} = \mathbf{F}$，所以$\mathbf{F} = \mathbf{0}$。这个质点以恒定速度沿直线运动。这就是伽利略惯性定律，也就是牛顿第一定律。
:::

::: pitfall pit:nwtn-frame-earth (地球不是精确的惯性参考系)
地面每天自转一圈，因此固定在地面上的参考系不是惯性系。对于时间短、速度慢的运动，此误差很小。本章只使用惯性参考系。
:::

::: check chk:nwtn-opening
1. $(t, \mathbf{x}) \mapsto (2t, \mathbf{x})$是一次伽利略变换吗？$(t, \mathbf{x}) \mapsto (t, \mathbf{x} + (t^2, 0, 0))$呢？
2. $(t, \mathbf{x}) \mapsto (t + 1, \mathbf{x})$ 和 $(t, \mathbf{x}) \mapsto (t, \mathbf{x} + \mathbf{u} t)$ 的映射是否可交换？
3. 一个点能否在每一个惯性参考系中感受到力 $-\mathbf{x}$？
:::
