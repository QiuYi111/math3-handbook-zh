---
title: 工作与点积
---

在物理中，一个恒定的力$\mathbf{F}$沿矢量$\mathbf{d}$移动物体时会做功。当力的方向与运动方向一致时，功等于力的大小乘以距离，即$\lVert \mathbf{F} \rVert \, \lVert \mathbf{d} \rVert$。50牛的拉力作用于20米的距离，做功1000焦（焦耳）。当力的方向与运动方向成角度时，只有其沿运动方向的分量起作用（@fig:dot-work）。

::: figure fig:dot-work {fig=s23-dot-work width=0.95}
力在三个步骤中的作用。（a）力$\mathbf{F}$指向移动方向$\mathbf{d}$。（b）力与移动方向成一定角度。（c）将力$\mathbf{F}$分解为沿方向$\mathbf{d}$的分量和垂直于该方向的分量；只有沿方向的分量做功。
:::

将$x$轴沿运动方向放置，使得$\mathbf{d} = (d_1, 0)$与$d_1 > 0$，并设$\mathbf{F} = (F_1, F_2)$。力沿运动方向的分量为$F_1\mathbf{e}_1$，而分量$F_2\mathbf{e}_2$与运动方向垂直。因此，功为$F_1 d_1$。由于$d_2 = 0$，我们也可写作$F_1 d_1 + F_2 d_2$。这些分量乘积的总和就是新的乘积。

::: definition def:dot-coordinates (点积的分量形式)
设$\mathbf{u} = (u_1, u_2)$和$\mathbf{v} = (v_1, v_2)$。向量$\mathbf{u}$与$\mathbf{v}$的点积是这个数
$$ \mathbf{u} \cdot \mathbf{v} = u_1 v_1 + u_2 v_2. $$ {#eq:dot-coordinates}
:::

::: lean def:dot-coordinates
:::

点积把第一个分量相乘，把第二个分量相乘，再把两个结果相加。它的结果是一个数，不是向量。因此，它也叫[数量积]{.idx}。$\mathbf{u} \cdot \mathbf{v}$读作“u点乘v”。我们在第3节中证明，点积给出沿任何方向移动所做的功，而不只是沿$x$轴移动时所做的功。

::: example ex:dot-compute
$$ \begin{bmatrix} 3 \\ -1 \end{bmatrix} \cdot \begin{bmatrix} 2 \\ 5 \end{bmatrix} = 3 \cdot 2 + (-1) \cdot 5 = 1, \qquad \begin{bmatrix} 1 \\ 2 \end{bmatrix} \cdot \begin{bmatrix} -2 \\ 1 \end{bmatrix} = -2 + 2 = 0. $$
也 $\mathbf{e}_1 \cdot \mathbf{e}_1 = 1$、$\mathbf{e}_2 \cdot \mathbf{e}_2 = 1$ 和 $\mathbf{e}_1 \cdot \mathbf{e}_2 = 0$。
:::

::: example ex:dot-sled
兰兰用50 N的力沿绳子拉雪橇，绳子与地面成$30^\circ$角，雪橇移动了20 m。取$x$轴沿地面方向，
$$ \mathbf{F} = 50\begin{bmatrix} \cos 30^\circ \\ \sin 30^\circ \end{bmatrix} \approx \begin{bmatrix} 43.3 \\ 25 \end{bmatrix}, \qquad \mathbf{d} = \begin{bmatrix} 20 \\ 0 \end{bmatrix}. $$
功为$\mathbf{F} \cdot \mathbf{d} \approx 43.3 \cdot 20 + 25 \cdot 0 = 866$ J。25 N的向上分量不做功。同样50 N的力若沿地面拉，会做1000 J的功。
:::

## 一个向量与自身的点积

点积与长度之间的第一个联系很直接。

::: proposition prop:dot-self (一个向量与自身做点积)
对每个向量$\mathbf{v}$，
$$ \mathbf{v} \cdot \mathbf{v} = \lVert \mathbf{v} \rVert^2. $$ {#eq:dot-self}
:::

::: proof
对于$\mathbf{v} = (v_1, v_2)$，$\mathbf{v} \cdot \mathbf{v} = v_1^2 + v_2^2$，由@eq:coord-length可知这就是$\lVert \mathbf{v} \rVert^2$。
:::

::: lean prop:dot-self
:::

所以$\lVert \mathbf{v} \rVert = \sqrt{\mathbf{v} \cdot \mathbf{v}}$。在《线性代数A1》中，对任意多个分量的向量，这就是长度的定义。

::: pitfall pit:dot-is-a-number (点积是一个数)
$(1, 2) \cdot (3, 4)$是$3 + 8 = 11$，一个数。它不是向量$(3, 8)$。因为结果是一个数，某些表达式没有意义。在$\mathbf{u} \cdot \mathbf{v} \cdot \mathbf{w}$中，第一个点运算得到一个数，而一个数无法与向量$\mathbf{w}$进行点运算。表达式$(\mathbf{u} \cdot \mathbf{v})\,\mathbf{w}$是有意义的：它是向量$\mathbf{w}$乘以数$\mathbf{u} \cdot \mathbf{v}$。在计算之前，请检查每一部分：这是个数还是个向量？
:::

同一个问题也暴露了另一个错误。向量的长度用双竖线表示，$\lVert \mathbf{v} \rVert$。点积是一个数，所以它的大小用表示绝对值的单竖线：$|\mathbf{u} \cdot \mathbf{v}|$。

::: check chk:dot-work
1. 计算 $(4, -3) \cdot (2, 6)$ 和 $(-1, -5) \cdot (-2, 3)$。
2. $(\mathbf{u} \cdot \mathbf{v})(\mathbf{v} \cdot \mathbf{w})$是一个数，一个向量，还是无意义的？而$\mathbf{u} + \mathbf{v} \cdot \mathbf{w}$呢？
3. 一个大小为$(6, 8)$牛的力使物体移动了$(3, 0)$米。求所做的功。
:::
