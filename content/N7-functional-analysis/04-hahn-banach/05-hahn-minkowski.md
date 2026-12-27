---
title: 闵可夫斯基泛函
---

哈恩-巴拿赫定理的几何形式用超平面分离凸集。要从分析形式得到它，需要由凸集构造一个次线性泛函。闵可夫斯基找到了它：用放大凸集直到包含某向量的倍数来度量每个向量。

## 吸收集与均衡集

::: definition def:hahn-absorbing (吸收集与均衡集)
设$C$是实向量空间$X$的子集。若对每个$x \in X$，都存在$t > 0$使得$x \in t C$，则称集合$C$是**吸收的**。若对每个满足$|\lambda| \le 1$的实数$\lambda$，都有$\lambda C \subseteq C$，则称集合$C$是**均衡的**。
:::

::: lean def:hahn-absorbing
:::

一个吸收集包含$0$，由情形$x = 0$可知。设$C$是凸且吸收的。若$x \in t C$和$s \ge t$成立，则$x/s = (t/s)(x/t) + (1 - t/s) \, 0$是$C$中两个点的凸组合，因此$x \in s C$。故所有满足$t > 0$且具有$x \in t C$的集合构成一个延伸至$\infty$的区间。一个具有$0 \in C$的凸集恰当于$C = -C$时是平衡的。

在赋范空间中，每个包含一个球$C$的集合$B(0, r)$都是吸收集，因为$x \in t C$对$t > \lVert x \rVert/r$成立。范数的单位球是凸的、吸收的且平衡的。一个位于$\mathbb{R}^2$中的三角形，其中$0$在内部，是凸的且吸收的，但不平衡。一段线段，其中点$0$在$\mathbb{R}^2$内，是凸的且平衡的，但不吸收。

## 闵可夫斯基泛函

::: definition def:hahn-gauge (闵可夫斯基泛函)
设$C$是实向量空间$X$中的凸吸收子集。$C$的**闵可夫斯基泛函**为
$$ p_C(x) = \inf \{ t > 0 : x \in t C \} . $$
也称为$C$的规范。
:::

::: lean def:hahn-gauge
:::

::: proposition prop:hahn-gauge (闵可夫斯基函数的性质)
设$C$是实向量空间$X$的一个凸吸收子集。

1. 函数$p_C$是次线性的，且$p_C \ge 0$。
2. $\{ x : p_C(x) < 1 \} \subseteq C \subseteq \{ x : p_C(x) \le 1 \}$.
3. 设$X$为赋范空间，设$C$为开集且$B(0, r) \subseteq C$。则$p_C(x) \le \lVert x \rVert/r$，界$|p_C(x) - p_C(y)| \le \lVert x - y \rVert/r$成立，且$C = \{ x : p_C(x) < 1 \}$。
4. 若$C$是均衡集，则$p_C$是半范数。
5. 若$C$是某个范数的开单位球或闭单位球，则$p_C$就是这个范数。
:::

::: proof
1. 对每个$x$及所有充分大的$t$，都有$t C$，所以$p_C(x)$是实数，且$\ge 0$。对$s > 0$，$x \in t C$当且仅当$s x \in s t C$，所以$p_C(s x) = s \, p_C(x)$。又$p_C(0) = 0$，因为对每个$t > 0$都有$0 \in t C$。设$x, y \in X$且$\varepsilon > 0$。由@def:hahn-absorbing后的注记，可取$x \in s C$满足$s = p_C(x) + \varepsilon$，并取$y \in t C$满足$t = p_C(y) + \varepsilon$。于是
$$ x + y = (s + t) \Big( \frac{s}{s + t} \cdot \frac{x}{s} + \frac{t}{s + t} \cdot \frac{y}{t} \Big) \in (s + t) C , $$
因为$C$是凸集。因此，对每个$\varepsilon > 0$，都有$p_C(x + y) \le p_C(x) + p_C(y) + 2 \varepsilon$。
2. 若$p_C(x) < 1$，则对某个$t < 1$有$x \in t C$，所以$x \in 1 \cdot C$。若$x \in C$，则$t = 1$属于定义中的集合，所以$p_C(x) \le 1$。
3. 对$s > \lVert x \rVert/r$，向量$x/s$属于$B(0, r) \subseteq C$，所以$p_C(x) \le s$。故$p_C(x) \le \lVert x \rVert/r$。由第1部分，$p_C(x) \le p_C(y) + p_C(x - y) \le p_C(y) + \lVert x - y \rVert/r$；将$x$与$y$互换也得同样结论。设$x \in C$。因为$C$是开集，所以对某个$\varepsilon > 0$有$(1 + \varepsilon) x \in C$。因此$p_C(x) \le 1/(1 + \varepsilon) < 1$。结合第2部分，得$C = \{ p_C < 1 \}$。
4. 若$C$是均衡集，则$-C = C$，所以$p_C(-x) = p_C(x)$。由第1部分，对所有实数$t$都有$p_C(t x) = |t| \, p_C(x)$，故$p_C$是半范数。
5. 对开球，$x \in t C$当且仅当$\lVert x \rVert < t$。对闭球，$x \in t C$当且仅当$\lVert x \rVert \le t$。两种情况下，这些$t > 0$的下确界都是$\lVert x \rVert$。
:::

::: lean prop:hahn-gauge
:::

第3部分说明，开凸集$C$的边界是水平集$p_C = 1$。对于满足$p_C(x) > 0$的向量$x$，从$0$出发经过$x$的射线在点$x/p_C(x)$处离开$C$。因此，$p_C(x)$是以从$0$到边界的射线为单位时$x$的长度。

::: example ex:hahn-gauge-triangle (三角形的规范)
设$C$是$\mathbb{R}^2$中以$(-1, -1)$、$(2, -1)$和$(-1, 2)$为顶点的三角形。它是满足$x \ge -1$、$y \ge -1$和$x + y \le 1$的所有$(x, y)$的集合。于是$t C$由$x \ge -t$、$y \ge -t$和$x + y \le t$给出，所以
$$ p_C(x, y) = \max(-x, -y, x + y) . $$
这个最大值永不为负。对$v = (1, \frac12)$，得$p_C(v) = \frac32$；从$0$出发经过$v$的射线在$v/p_C(v) = (\frac23, \frac13)$处离开$C$，该点位于边$x + y = 1$上。对$-v$，得$p_C(-v) = 1$，所以$p_C$不是偶函数，也不是半范数。@fig:hahn-gauge展示了三个等值线。
:::

::: figure fig:hahn-gauge {fig=n7-hahn-gauge width=0.5}
以$(-1, -1)$、$(2, -1)$和$(-1, 2)$为顶点的三角形$C$是下方水平集$p_C \le 1$。水平集$p_C = \frac12$和$p_C = \frac32$分别是三角形$\frac12 C$和$\frac32 C$的边界。点$v = (1, \frac12)$位于$p_C = \frac32$上，从$0$出发经过$v$的射线与$C$的边界相交于$(\frac23, \frac13)$。
:::

## 计算多边形的规范

@ex:hahn-gauge-triangle的方法适用于每个使得$0$位于其内部的凸多边形。按逆时针顺序，从顶点$v$到下一个顶点$w$的每条边都位于直线$\langle a, x \rangle = b$上。这里$a = (w_2 - v_2, v_1 - w_1)$是指向$C$外部的法向量，且$b = \langle a, v \rangle > 0$，因为$0$位于内部。该多边形是满足对每条边$i$都有$\langle a_i, x \rangle \le b_i$的点集，而$t C$是满足$\langle a_i, x \rangle \le t b_i$的点集。因此$p_C(x) = \max_i \langle a_i, x \rangle / b_i$，且该数$\ge 0$。

::: algorithm alg:hahn-gauge (凸多边形的规范)
1. 给定凸多边形$C$的顶点$v_1, \dots, v_N$，按逆时针顺序绕内部点$0$排列，且$C$在该多边形内，并给定点$x$，
2. 对每个$i$，设$w$为$v = v_i$之后的顶点，设$a_i = (w_2 - v_2, v_1 - w_1)$和$b_i = \langle a_i, v \rangle$
3. 返回$0$与数字$\langle a_i, x \rangle / b_i$中的较大值。
:::

```go file=examples/N7/hahnbanach/hahnbanach.go region=gauge
g := 0.0
n := len(corners)
for i := range corners {
    v, w := corners[i], corners[(i+1)%n]
    a := Vec{w[1] - v[1], v[0] - w[0]} // the outer normal of the edge
    b := dot(a, v)                     // b > 0 since 0 is inside
    g = math.Max(g, dot(a, x)/b)
}
return g
```

对于三角形@ex:hahn-gauge-triangle，三条边分别为$(a_i, b_i) = ((0, -3), 3)$、$((3, 3), 3)$和$((-3, 0), 3)$。因此，程序计算$\max(-y, x + y, -x)$，如示例所示。步骤3中的数值$0$，当$0$位于$C$内部时，其值不会改变。它仅防止程序因一组顶点未能包围$0$而出现错误。

::: check chk:hahn-minkowski
1. 求以$0$为中心、半径为$2$的圆盘在$\mathbb{R}^2$中的闵可夫斯基函数，以及半平面$\{ (x, y) : x < 1 \}$的闵可夫斯基函数。
2. 对于三角形@ex:hahn-gauge-triangle，求$p_C(-2, 3)$，以及从$0$经$(-2, 3)$射出的射线离开$C$的点。
3. 半径为$1$、以$(\frac12, 0)$为中心的开圆盘在$\mathbb{R}^2$中是吸收的吗？它是否平衡？
:::
