---
title: 由两种材料构成的墙
---

## 热流是更合适的未知量

设 $u(x)$ 为静止墙中深度 $x \in (0, 1)$ 处的温度。傅里叶定律指出，热流为 $q = -A u'$，其中 $A(x) > 0$ 是材料的导热系数。在静止状态下，每一薄层流入的热量等于流出的热量。因此 $q$ 在各处取相同的值。若 $A$ 和 $u'$ 属于 $C^1$ 类，则得到方程 $-(A u')' = 0$。

::: example ex:ewk-wall (两层材料)
设 $A = 1$ 在 $(0, \frac12)$ 上，$A = 4$ 在 $(\frac12, 1)$ 上，且 $u(0) = 1$、$u(1) = 0$。在宽度为 $w$ 的一层中，温度下降 $\frac{qw}{A}$。合起来
$$ 1 = q \Big( \frac{1/2}{1} + \frac{1/2}{4} \Big) = \frac58 \, q , \qquad q = 1.6 . $$
在接合处，温度是 $1 - 0.8 = 0.2$。左侧的斜率是 $-1.6$，右侧的斜率是 $-0.4$（@fig:ewk-opening）。
:::

这些数 $\frac wA$ 相加的方式和串联电阻相同。这就是任意层数墙体计算的全部内容。

::: algorithm alg:ewk-layers (多层墙)
输入各层的宽度$w_i$和导热系数$A_i$，以及两端的温度。输出热流$q$和各接合处的温度。相加各层的电阻$\frac{w_i}{A_i}$。热流等于两端温度差除以总电阻。在每一层中，温度下降$q \, \frac{w_i}{A_i}$。
:::

```go file=examples/N11/fem/fem.go region=layers
// Layers returns the flux through a wall of layers with the given widths and
// conductivities, and the temperatures at the ends of the layers.
func Layers(width, cond []float64, left, right float64) (float64, []float64) {
    resistance := 0.0
    for i := range width {
        resistance += width[i] / cond[i]
    }
    flux := (left - right) / resistance
    temp := []float64{left}
    for i := range width {
        temp = append(temp, temp[i]-flux*width[i]/cond[i])
    }
    return flux, temp
}
```

$u$ 在什么意义下满足方程 $-(A u')' = 0$？在 $x = \frac12$ 处，$A$ 和 $u'$ 都没有值，因此经典意义不再适用。有两个思路可以帮助解决这个问题。

1. *要求方程在每一层中成立，并在接合处加上一个条件。* 这个条件是 $u$ 和 $A u'$ 连续。这对两层的情况有效。如果 $A$ 仅仅是可测的，这个方法就不适用，因为此时没有接合处。
2. *检验方程。* 乘以检验函数 $\varphi$ 并分部积分：
$$ \int_0^1 A u' \varphi' \, dx = 0 \qquad \text{for all } \varphi \in C_c^\infty(0, 1) . $$ {#eq:ewk-wall}
这只需要对 $u$ 求一次导数，不需要对 $A$ 求导，也不必提接合处。

函数 $u$ 属于 @ex:ewk-wall，满足 @eq:ewk-wall，因为 $A u' = -1.6$ 是常数且 $\int_0^1 \varphi' \, dx = 0$。反过来，@eq:ewk-wall 说明 $A u'$ 的弱导数为 $0$，所以由 @prop:esb-constant 可知热流是常数。接合处的条件已包含在第二个思路中。我们不必把它单独写出来。

::: check chk:ewk-opening
1. 在 @ex:ewk-wall 的墙后面添加第三层，其宽度为 $1$，导热系数为 $2$，而两侧的温度保持不变。求新的热流。
2. 如果我们在两层中都把方程写成 $-A u'' = 0$，并要求 $u$ 属于 $C^1$ 类，那么哪个函数 $u$ 能解这个问题？这样做有什么不妥？
3. 设$A$在$(0, 1)$上关于$1 \le A \le 4$可测。求@eq:ewk-wall在$H^1(0, 1)$中的解，满足$u(0) = 1$和$u(1) = 0$，并以公式形式表示。
:::
