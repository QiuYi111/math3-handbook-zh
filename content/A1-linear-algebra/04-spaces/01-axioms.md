---
title: 公理
---

在第一章中，我们为$\mathbb{R}^n$的向量定义了加法和数乘，并证明了这两种运算的八条规则（@prop:vector-arithmetic）。之后关于$\mathbb{R}^n$中求和与数乘的每个证明都只用这些规则，不用数字列表的其他性质。因此，只要八条规则成立，这些证明对任何能做加法和数乘的对象都成立。本节把这些规则变成一个定义。

::: definition def:vector-space (向量空间)
**向量空间**是一个集合$V$，带有两种运算和两种选择：

- 一个加法，对$V$中的任意$\mathbf{u}$和$\mathbf{v}$，得到$V$中的向量$\mathbf{u} + \mathbf{v}$；
- 数乘：对任意实数$c$和$V$中的任意$\mathbf{v}$，得到$V$中的向量$c\mathbf{v}$；
- $V$中的一个向量$\mathbf{0}$，即零向量；
- 对$V$中的每个$\mathbf{v}$，$V$中有一个向量$-\mathbf{v}$，即$\mathbf{v}$的负向量；

使得对$V$中的任意$\mathbf{u}$、$\mathbf{v}$、$\mathbf{w}$和任意实数$c$、$d$，都有：

1. $\mathbf{u} + \mathbf{v} = \mathbf{v} + \mathbf{u}$;
2. $(\mathbf{u} + \mathbf{v}) + \mathbf{w} = \mathbf{u} + (\mathbf{v} + \mathbf{w})$;
3. $\mathbf{v} + \mathbf{0} = \mathbf{v}$;
4. $\mathbf{v} + (-\mathbf{v}) = \mathbf{0}$;
5. $1\mathbf{v} = \mathbf{v}$;
6. $(cd)\mathbf{v} = c(d\mathbf{v})$;
7. $c(\mathbf{u} + \mathbf{v}) = c\mathbf{u} + c\mathbf{v}$;
8. $(c + d)\mathbf{v} = c\mathbf{v} + d\mathbf{v}$.

$V$的元素称为向量，实数称为标量。严格来说，$V$是一个实向量空间；@sec:other-fields的标量来自其他数系。
:::

八条规则是向量空间的公理。它们是@prop:vector-arithmetic的规则，按相同顺序排列，因此$\mathbb{R}^n$在第一章的运算下构成一个向量空间。该命题现在成为定义的一个实例。下一节将给出更多例子，在每一个例子中，工作内容都是验证八条规则。

定义的前两行还包含两个条件：$V$中两个向量的和必须在$V$中，每个数乘也必须如此。我们说$V$对加法和数乘封闭。这些条件不满足的情况比八条规则不满足的情况更常见。下面看三个集合，它们在$\mathbb{R}^2$或$\mathbb{R}^3$的通常运算下不是向量空间。

::: example ex:not-spaces (三个不是向量空间的集合)
1. 在$\mathbb{R}^3$中的平面$z = 1$。和$(0, 0, 1) + (0, 0, 1) = (0, 0, 2)$不在这个平面内，所以这个平面不对加法封闭。
2. $\mathbb{R}^2$中分量为整数的向量。其中两个向量之和的分量是整数，但$\tfrac12 (1, 0)$不是。这个集合不对数乘封闭。
3. 集合$\mathbb{R}^2$配以通常的加法和一种新的乘法$c \odot (x, y) = (cx, 0)$。两种运算的结果仍属于$\mathbb{R}^2$，你可以验证规则1至4和规则6至8成立。规则5不成立：因为$1 \odot (1, 1) = (1, 0)$，它不等于$(1, 1)$。
:::

第三个例子说明规则5是必需的。它是唯一能防止乘法丢失信息的规则。

## 初步推论

在$\mathbb{R}^n$中，事实$0\mathbf{v} = \mathbf{0}$和$(-1)\mathbf{v} = -\mathbf{v}$是明确的，因为我们可以逐项计算它们。在一般的向量空间中，除了八条规则，我们对向量一无所知，所以必须从这些规则出发证明这类事实。下面每一步证明都注明了所用的规则。

::: proposition prop:zero-unique (一个零和一个负数)
设$V$为一个向量空间。

1. 如果$V$中的某个向量$\mathbf{z}$对$V$中的每个$\mathbf{v}$都满足$\mathbf{v} + \mathbf{z} = \mathbf{v}$，那么$\mathbf{z} = \mathbf{0}$。
2. 如果 $\mathbf{v} + \mathbf{w} = \mathbf{0}$，那么 $\mathbf{w} = -\mathbf{v}$。
:::

::: proof
第一部分，将$\mathbf{v} = \mathbf{0}$代入$\mathbf{z}$中的条件：得到$\mathbf{0} + \mathbf{z} = \mathbf{0}$。然后
$$ \mathbf{z} \overset{3}{=} \mathbf{z} + \mathbf{0} \overset{1}{=} \mathbf{0} + \mathbf{z} = \mathbf{0} , $$
每个符号上方的数字是所用的规则编号。第2部分：
$$ \mathbf{w} \overset{3}{=} \mathbf{w} + \mathbf{0} \overset{4}{=} \mathbf{w} + (\mathbf{v} + (-\mathbf{v})) \overset{2}{=} (\mathbf{w} + \mathbf{v}) + (-\mathbf{v}) \overset{1}{=} (\mathbf{v} + \mathbf{w}) + (-\mathbf{v}) = \mathbf{0} + (-\mathbf{v}) \overset{1}{=} -\mathbf{v} + \mathbf{0} \overset{3}{=} -\mathbf{v} . $$
:::

因此，零向量和负向量都由加法唯一确定。一个向量空间不能有两个零向量，一个向量也不能有两个负向量。第2部分给出了识别负向量的方法：任何与$\mathbf{v}$相加得$\mathbf{0}$的向量都是$-\mathbf{v}$。我们把$\mathbf{u} - \mathbf{v}$记为$\mathbf{u} + (-\mathbf{v})$。

还有一个事实有助于处理标量。如果向量$\mathbf{u}$满足$\mathbf{u} + \mathbf{u} = \mathbf{u}$，那么$\mathbf{u} = \mathbf{0}$。确实，在等式两边右端同加$-\mathbf{u}$，并应用规则2、4和3：
$$ \mathbf{u} \overset{3}{=} \mathbf{u} + \mathbf{0} \overset{4}{=} \mathbf{u} + (\mathbf{u} + (-\mathbf{u})) \overset{2}{=} (\mathbf{u} + \mathbf{u}) + (-\mathbf{u}) = \mathbf{u} + (-\mathbf{u}) \overset{4}{=} \mathbf{0} . $$ {#eq:self-sum}

::: proposition prop:scalar-rules (零和负一)
设$V$为一个向量空间，$\mathbf{v}$是$V$中的向量，$c$是实数。则
$$ 0\mathbf{v} = \mathbf{0}, \qquad c\mathbf{0} = \mathbf{0}, \qquad (-1)\mathbf{v} = -\mathbf{v} . $$
:::

::: proof
由规则8，$0\mathbf{v} = (0 + 0)\mathbf{v} = 0\mathbf{v} + 0\mathbf{v}$，所以由@eq:self-sum得$0\mathbf{v} = \mathbf{0}$。由规则3和7，$c\mathbf{0} = c(\mathbf{0} + \mathbf{0}) = c\mathbf{0} + c\mathbf{0}$，所以再由@eq:self-sum得$c\mathbf{0} = \mathbf{0}$。最后，
$$ \mathbf{v} + (-1)\mathbf{v} \overset{5}{=} 1\mathbf{v} + (-1)\mathbf{v} \overset{8}{=} (1 + (-1))\mathbf{v} = 0\mathbf{v} = \mathbf{0} , $$
所以由@prop:zero-unique的第2部分得$(-1)\mathbf{v} = -\mathbf{v}$。
:::

$(-1)\mathbf{v} = -\mathbf{v}$的证明是首次使用规则5的地方。在@ex:not-spaces的第三个例子中，规则5失效，此时$(-1) \odot (1, 1) = (-1, 0)$，而这并不是$(-1, -1)$的负向量。

本书的Lean库按正文顺序把定义表述为一个结构：两个运算、两个选择以及八条规则。它只从八条规则出发证明这两条命题，不依赖其他事实。接着它说明：这八条规则使集合在Mathlib的意义下成为关于$\mathbb{R}$的模；反过来，每个这样的模都满足这八条规则。从本章之后，库中采用Mathlib的形式，二者内容相同，且Mathlib有大量现成的结论。

::: lean def:vector-space
:::

::: pitfall pit:zero-of-space
向量空间的零向量就是规则3中的向量$\mathbf{0}$，它不必长得像数字0。在@sec:examples的函数空间中，零向量是在每一点取值都为0的函数。在@exr:axioms-check中，有一个向量空间的零向量是数字1。要从规则3出发找零向量，而不是从它的名称出发。
:::

::: pitfall pit:exact-degree
次数恰好为2的多项式在通常运算下不构成向量空间。它们的和$(x^2 + x) + (-x^2) = x$次数为1，所以这个集合对加法不封闭，而且它也不包含零多项式。次数不超过2的多项式确实构成向量空间，如@sec:examples所示。
:::

::: check chk:axioms
1. $\mathbb{R}^2$中的直线$y = 2x$对加法和数乘封闭吗？直线$y = 2x + 1$呢？
2. 从八条规则证明$-(-\mathbf{v}) = \mathbf{v}$。你使用了@prop:zero-unique中的哪一部分？
3. 在$\mathbb{R}^2$中保留通常的数乘，并定义一种新的加法$(x, y) \oplus (x', y') = (x + x', 0)$。八条规则中哪些不成立？
:::
