---
title: 长度、角度与点积
---

箭头$(3, 4)$有多长？它是两条直角边分别为 3 和 4 的直角三角形的斜边，由勾股定理，它的长度是$\sqrt{3^2 + 4^2} = 5$。在空间中，勾股定理要用两次。空间@fig:arrow-in-space中的箭头$\mathbf{a} = (1, 2, 2)$是一个长方体的体对角线，这个长方体的三条棱长是 1、2、2。底面的对角线长的平方是$1^2 + 2^2 = 5$，并且它与竖直的棱成直角。所以$\mathbf{a}$的长度是$\sqrt{5 + 2^2} = 3$。

::: figure fig:arrow-in-space {fig=a1-arrow-in-space width=0.6}
箭头$\mathbf{a} = (1, 2, 2)$是三条棱长为 1、2、2 的长方体的体对角线。虚线画出了长方体的底面（边长为 1 和 2 的矩形）、底面的对角线，以及从底面竖直向上到$\mathbf{a}$的终点、长为 2 的棱。两次使用勾股定理，得到它的长度是 3。
:::

这两种情况下，长度的平方都等于各分量平方的和。这个和正是本节所讲的两个向量的乘积取$\mathbf{u} = \mathbf{v}$时的情形。

::: definition def:dot-product (点积)
设$\mathbf{u} = (u_1, \dots, u_n)$和$\mathbf{v} = (v_1, \dots, v_n)$为$\mathbb{R}^n$中的向量。它们的**点积**是数
$$ \mathbf{u} \cdot \mathbf{v} = u_1 v_1 + u_2 v_2 + \dots + u_n v_n . $$
:::

对于$\mathbf{u} = (2, 1)$和$\mathbf{v} = (1, 3)$我们得到$\mathbf{u} \cdot \mathbf{v} = 2 + 3 = 5$。对于$(1, 2, 2)$和$(2, 1, 2)$我们得到$2 + 2 + 4 = 8$。两个向量的点积是一个数，不是一个向量。

::: proposition prop:dot-product-rules (点积的运算律)
设$\mathbf{u}$、$\mathbf{v}$、$\mathbf{w}$为$\mathbb{R}^n$中的向量，设$c$为一个实数，则：

1. $\mathbf{u} \cdot \mathbf{v} = \mathbf{v} \cdot \mathbf{u}$;
2. $(\mathbf{u} + \mathbf{v}) \cdot \mathbf{w} = \mathbf{u} \cdot \mathbf{w} + \mathbf{v} \cdot \mathbf{w}$以及$(c\mathbf{u}) \cdot \mathbf{v} = c(\mathbf{u} \cdot \mathbf{v})$；
3. $\mathbf{v} \cdot \mathbf{v} \geq 0$，且$\mathbf{v} \cdot \mathbf{v} = 0$当且仅当$\mathbf{v} = \mathbf{0}$。
:::

::: proof
规则 1 成立，因为对每个$i$，$u_i v_i = v_i u_i$。对规则 2，$(\mathbf{u} + \mathbf{v}) \cdot \mathbf{w} = \sum_i (u_i + v_i) w_i = \sum_i u_i w_i + \sum_i v_i w_i$，且$(c\mathbf{u}) \cdot \mathbf{v} = \sum_i c u_i v_i = c \sum_i u_i v_i$。对规则 3，$\mathbf{v} \cdot \mathbf{v} = v_1^2 + \dots + v_n^2$是平方和，所以不小于 0。几个都不小于 0 的数相加，只有当每个数都是 0 时，和才是 0。而$v_i^2 = 0$当且仅当$v_i = 0$。所以$\mathbf{v} \cdot \mathbf{v} = 0$当且仅当$\mathbf{v}$的每个分量都是 0。
:::

由规则 1 和规则 2，点积对两个位置都是线性的。特别地，对任意向量$\mathbf{u}$和$\mathbf{v}$，
$$ (\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} + \mathbf{v}) = \mathbf{u} \cdot \mathbf{u} + 2\, \mathbf{u} \cdot \mathbf{v} + \mathbf{v} \cdot \mathbf{v} , $$ {#eq:expand-square}
这与数字的$(a + b)^2 = a^2 + 2ab + b^2$形式相同。

## 长度

::: definition def:length (长度)
$\mathbb{R}^n$中向量$\mathbf{v}$的**长度**是数$\lVert \mathbf{v} \rVert = \sqrt{\mathbf{v} \cdot \mathbf{v}} = \sqrt{v_1^2 + \dots + v_n^2}$。长度为 1 的向量叫做**单位向量**。
:::

平方根存在是因为 $\mathbf{v} \cdot \mathbf{v} \geq 0$。在 $\mathbb{R}^2$ 和 $\mathbb{R}^3$ 中，长度是箭头的长度，由本节开头的计算得出。在 $\mathbb{R}^n$ 中没有箭头可测量，其定义就是该词的含义。

::: proposition prop:length-rules (长度的运算律)
设$\mathbf{v}$是$\mathbb{R}^n$中的向量，$c$是实数。那么$\lVert c\mathbf{v} \rVert = |c| \, \lVert \mathbf{v} \rVert$，并且$\lVert \mathbf{v} \rVert = 0$当且仅当$\mathbf{v} = \mathbf{0}$。
:::

::: proof
由@prop:dot-product-rules，$(c\mathbf{v}) \cdot (c\mathbf{v}) = c^2 (\mathbf{v} \cdot \mathbf{v})$。两边开平方得$\sqrt{c^2} = |c|$，所以$\lVert c\mathbf{v} \rVert = |c| \, \lVert \mathbf{v} \rVert$。第二个结论就是@prop:dot-product-rules中的规则 3，因为$\sqrt{x} = 0$当且仅当$x = 0$。
:::

如果$\mathbf{v} \neq \mathbf{0}$，那么取$c = 1 / \lVert \mathbf{v} \rVert$时，由第一条规则可知，$\mathbf{v} / \lVert \mathbf{v} \rVert$是沿$\mathbf{v}$方向的单位向量。对于$\mathbf{v} = (3, 4)$，得到的就是$(\tfrac35, \tfrac45)$。@sec:linear-combinations的标准单位向量$\mathbf{e}_i$都是单位向量。

## 正交向量与投影影子

::: definition def:orthogonal (正交向量)
$\mathbb{R}^n$中的两个向量$\mathbf{u}$和$\mathbf{v}$**正交**，是指$\mathbf{u} \cdot \mathbf{v} = 0$。
:::

这个词的意思是“成直角”。下面的结论说明了这个定义为什么符合这幅图像：正交向量的勾股定理成立。

::: proposition prop:pythagoras (向量的勾股定理)
设$\mathbf{u}$和$\mathbf{v}$是$\mathbb{R}^n$中的正交向量，则$\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2$。
:::

::: proof
由@eq:expand-square、$\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + 2\, \mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2$，中间项为0。
:::

零向量与每一个向量都正交。向量$(2, 1)$和$(-1, 2)$是正交的，因为$-2 + 2 = 0$；同样，$(1, 1, 0)$和$(1, -1, 5)$也是正交的。

现在取两个不正交的向量 $\mathbf{u} = (4, 2)$ 和 $\mathbf{v} = (1, 3)$，如图 @fig:dot-shadow 所示。让光线垂直照向 $\mathbf{u}$ 所在的直线。向量 $\mathbf{v}$ 的影子是该直线上的一个向量 $\mathbf{p} = t\mathbf{u}$，而光线截下的部分 $\mathbf{v} - \mathbf{p}$ 必须与 $\mathbf{u}$ 正交。这个条件确定了 $t$：
$$ \mathbf{u} \cdot (\mathbf{v} - t\mathbf{u}) = 0 \quad\Longleftrightarrow\quad t = \frac{\mathbf{u} \cdot \mathbf{v}}{\mathbf{u} \cdot \mathbf{u}} . $$
这里 $\mathbf{u} \cdot \mathbf{v} = 4 + 6 = 10$ 且 $\mathbf{u} \cdot \mathbf{u} = 20$，所以 $t = \tfrac12$ 且 $\mathbf{p} = (2, 1)$。截下的部分是 $\mathbf{v} - \mathbf{p} = (-1, 2)$，且 $\mathbf{u} \cdot (-1, 2) = -4 + 4 = 0$。向量 $\mathbf{p}$ 是 $\mathbf{v}$ 在 $\mathbf{u}$ 所在直线上的[投影]。应保留原文的 [projection]{.idx} 标记。

::: figure fig:dot-shadow {fig=a1-dot-projection width=0.7}
点积即影子。向量 $\mathbf{v} = (1, 3)$ 在 $\mathbf{u} = (4, 2)$ 所在直线上的投影 $\mathbf{p} = (2, 1)$ 长度为 $\sqrt5$，且 $\mathbf{u} \cdot \mathbf{v} = 10 = \lVert \mathbf{u} \rVert \cdot \sqrt5$：即 $\mathbf{u}$ 的长度乘以影子的长度。
:::

图示了点积所衡量的内容。$\mathbf{u}$ 的长度是 $\sqrt{20}$，影子的长度是 $\lVert \mathbf{p} \rVert = \sqrt5$，它们的乘积是 $\sqrt{100} = 10 = \mathbf{u} \cdot \mathbf{v}$。一般地，$\mathbf{u} \cdot \mathbf{v}$ 等于 $\mathbf{u}$ 的长度乘以 $\mathbf{v}$ 在 $\mathbf{u}$ 上的影子长度。当影子指向背离 $\mathbf{u}$ 的方向时，乘积为负。

## 柯西—施瓦茨不等式

影子的长度永远不会超过投射它的物体。用向量来说，这就是点积与两个长度之间的一个不等式，它对 $\mathbb{R}^n$ 中的每一个 $n$ 都成立。

::: theorem thm:cauchy-schwarz (柯西—施瓦茨不等式)
设$\mathbf{u}$和$\mathbf{v}$是$\mathbb{R}^n$中的向量，则
$$ |\mathbf{u} \cdot \mathbf{v}| \leq \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert , $$
而且当且仅当两个向量中有一个是另一个的倍数时，等号成立。
:::

::: proof
若 $\mathbf{u} = \mathbf{0}$，则两边都为 0，且 $\mathbf{u} = 0\mathbf{v}$ 是 $\mathbf{v}$ 的倍数，所以命题成立。设 $\mathbf{u} \neq \mathbf{0}$。令 $t = (\mathbf{u} \cdot \mathbf{v}) / (\mathbf{u} \cdot \mathbf{u})$、$\mathbf{p} = t\mathbf{u}$ 和 $\mathbf{r} = \mathbf{v} - \mathbf{p}$。则 $\mathbf{u} \cdot \mathbf{r} = \mathbf{u} \cdot \mathbf{v} - t\, \mathbf{u} \cdot \mathbf{u} = 0$，所以 $\mathbf{p} \cdot \mathbf{r} = t\, (\mathbf{u} \cdot \mathbf{r}) = 0$。将 @prop:pythagoras 应用于 $\mathbf{v} = \mathbf{p} + \mathbf{r}$，得
$$ \lVert \mathbf{v} \rVert^2 = \lVert \mathbf{p} \rVert^2 + \lVert \mathbf{r} \rVert^2 \geq \lVert \mathbf{p} \rVert^2 = t^2 \lVert \mathbf{u} \rVert^2 = \frac{(\mathbf{u} \cdot \mathbf{v})^2}{\lVert \mathbf{u} \rVert^2} . $$
乘以$\lVert \mathbf{u} \rVert^2$并开平方得到$|\mathbf{u} \cdot \mathbf{v}| \leq \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$。

等号成立，当且仅当 $\lVert \mathbf{r} \rVert = 0$，也就是当且仅当 $\mathbf{v} = t\mathbf{u}$。所以，如果等号成立，$\mathbf{v}$ 就是 $\mathbf{u}$ 的倍数。反过来，设其中一个向量是另一个的倍数。若 $\mathbf{v} = c\mathbf{u}$，则由 @prop:length-rules 得 $|\mathbf{u} \cdot \mathbf{v}| = |c| \, \lVert \mathbf{u} \rVert^2 = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$。若 $\mathbf{u} = c\mathbf{v}$ 且 $\mathbf{u} \neq \mathbf{0}$，则 $c \neq 0$ 且 $\mathbf{v} = c^{-1}\mathbf{u}$，这正是前面的情形。
:::

@fig:cauchy-schwarz 展示了证明中的两种情况。当 $\mathbf{v}$ 不在 $\mathbf{u}$ 所在直线上时，截下的部分 $\mathbf{r}$ 不为零，影子比 $\mathbf{v}$ 短。当 $\mathbf{v}$ 位于这条直线上时，影子就是 $\mathbf{v}$ 本身。

::: figure fig:cauchy-schwarz {fig=a1-cauchy-schwarz width=0.9}
柯西—施瓦茨不等式的两种情形 $\mathbf{u} = (3, 1)$。在 (a) 中，$\mathbf{v}$ 不在 $\mathbf{u}$ 所在直线上，投影 $\mathbf{p}$（着色线段）比 $\mathbf{v}$ 短：不等号是严格的。在 (b) 中，$\mathbf{v}$ 位于 $\mathbf{u}$ 所在直线上，所以 $\mathbf{p} = \mathbf{v}$，等号成立。
:::

Lean 在 math3-lean 库中检查这个定理，下面的框显示了它所检查的陈述。这是本卷的第一个这样的框。附录“How to read Lean”说明了怎么读这个框；其余内容不受影响，你可以跳过每一个框。Lean 是人名，不要译成“兰兰”。

::: lean thm:cauchy-schwarz
:::

## 两个向量之间的夹角

在一个三角形中，两边为 $a$ 和 $b$，它们的夹角为 $\theta$，第三边 $c$ 满足余弦定理 $c^2 = a^2 + b^2 - 2ab\cos\theta$。把它用到 @fig:angle-cosine 的三角形上，三边为 $\mathbf{u}$、$\mathbf{v}$ 和 $\mathbf{u} - \mathbf{v}$。将 @eq:expand-square 中的 $\mathbf{v}$ 换成 $-\mathbf{v}$，得
$$ \lVert \mathbf{u} - \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 - 2\, \mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2 . $$
比较这两个公式：$\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$。在平面和空间中，这是关于三角形的一个事实。在 $\mathbb{R}^n$ 中，我们反过来用它来定义角度。

::: figure fig:angle-cosine {fig=a1-angle-cosine width=0.65}
边 $\mathbf{u} = (4, 1)$、$\mathbf{v} = (1, 3)$ 和 $\mathbf{u} - \mathbf{v}$ 组成的三角形，其边长分别为 $a$、$b$ 和 $c$。对这个三角形用余弦定理 $c^2 = a^2 + b^2 - 2ab\cos\theta$，得 $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$。
:::

::: definition def:angle (角度)
设 $\mathbf{u}$ 和 $\mathbf{v}$ 是 $\mathbb{R}^n$ 中的向量，且都不等于 $\mathbf{0}$。它们之间的**夹角**是数 $\theta$，满足 $0 \leq \theta \leq \pi$ 且
$$ \cos\theta = \frac{\mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert} . $$
:::

定义需要@thm:cauchy-schwarz：商位于$-1$与$1$之间，因此存在唯一的$\theta$。角度是$\pi/2$当且仅当$\mathbf{u} \cdot \mathbf{v} = 0$，因此对于不同于$\mathbf{0}$的向量，正交意味着“夹角为$\pi/2$”。当$\mathbf{v}$是$\mathbf{u}$的正倍数时，角度为0；当它是负倍数时，角度为$\pi$。

::: example ex:angles (两个角)
对于 $\mathbf{u} = (2, 1)$ 和 $\mathbf{v} = (1, 3)$：$\mathbf{u} \cdot \mathbf{v} = 5$，$\lVert \mathbf{u} \rVert = \sqrt5$ 和 $\lVert \mathbf{v} \rVert = \sqrt{10}$，所以 $\cos\theta = 5 / \sqrt{50} = 1/\sqrt2$ 且 $\theta = \pi/4$，即 45 度。对于 @fig:angle-cosine 的三角形，$\cos\theta = 7 / \sqrt{170} \approx 0.537$ 和 $\theta \approx 57.5$ 度。
:::

## 三角不等式

三角形的一条直边，长度永远不会超过沿另两条边走的路程。在 @fig:triangle-inequality 中，路程先走 $\mathbf{u}$，再走 $\mathbf{v}$，直边是 $\mathbf{u} + \mathbf{v}$。

::: figure fig:triangle-inequality {fig=a1-triangle-inequality width=0.6}
三角不等式：箭头 $\mathbf{u} + \mathbf{v}$ 的长度永远不会超过先走 $\mathbf{u}$ 再走 $\mathbf{v}$ 的路程。只有当 $\mathbf{u}$ 和 $\mathbf{v}$ 方向相同时，两个长度才相等。
:::

::: theorem thm:triangle-inequality (三角不等式)
设 $\mathbf{u}$ 和 $\mathbf{v}$ 是 $\mathbb{R}^n$ 中的向量。则 $\lVert \mathbf{u} + \mathbf{v} \rVert \leq \lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$。
:::

::: proof
由@eq:expand-square和@thm:cauchy-schwarz可知，
$$ \lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + 2\, \mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2 \leq \lVert \mathbf{u} \rVert^2 + 2 \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert + \lVert \mathbf{v} \rVert^2 = \left( \lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert \right)^2 . $$
$\lVert \mathbf{u} + \mathbf{v} \rVert$ 和 $\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$ 都至少为 0，所以可以开平方，不等号方向不变。
:::

相同的展开式还给出一个恒等式，它将平行四边形的两条对角线与其边长进行比较，如@fig:parallelogram-law所示。

::: proposition prop:parallelogram-law (平行四边形恒等式)
设$\mathbf{u}$和$\mathbf{v}$是$\mathbb{R}^n$中的向量，则
$$ \lVert \mathbf{u} + \mathbf{v} \rVert^2 + \lVert \mathbf{u} - \mathbf{v} \rVert^2 = 2\lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{v} \rVert^2 . $$
:::

::: proof
将$\lVert \mathbf{u} + \mathbf{v} \rVert^2$的展开式@eq:expand-square与$\lVert \mathbf{u} - \mathbf{v} \rVert^2$的展开式相加。项$2\, \mathbf{u} \cdot \mathbf{v}$和$-2\, \mathbf{u} \cdot \mathbf{v}$相互抵消。
:::

::: figure fig:parallelogram-law {fig=a1-parallelogram-law width=0.65}
平行四边形恒等式。两条对角线 $\mathbf{u} + \mathbf{v}$ 和 $\mathbf{u} - \mathbf{v}$ 的平方和，等于四条边的平方和。
:::

::: pitfall
和的长度不是长度之和。对于 $\mathbf{u} = (3, 0)$ 和 $\mathbf{v} = (0, 4)$，$\lVert \mathbf{u} + \mathbf{v} \rVert = 5$，但 $\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert = 7$。@exr:triangle-equality-case 问的是这两个数什么时候相等。
:::

::: pitfall
角度公式要求两个向量都不等于 $\mathbf{0}$。零向量没有方向，它与任何向量都没有夹角，尽管它与每一个向量都正交。
:::

::: check chk:dot-product
1. 计算 $(1, -2, 2) \cdot (3, 0, 4)$以及两个向量的长度。
2. 求与 $(1, -2, 2)$ 同方向的单位向量。
3. 求向量$(1, 0)$与向量$(-1, 1)$之间的夹角。
4. 对于哪些$h$，$(h, 2)$和$(3, -6)$是正交的？
:::
