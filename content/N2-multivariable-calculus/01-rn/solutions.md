---
title: 答案与解法
---

## 自我检测

::: answer chk:rn-points
1. 差向量是$(3 - 1, 1 - 0, 0 - 2, 1 + 1) = (2, 1, -2, 2)$，中点是$\tfrac12\big((1, 0, 2, -1) + (3, 1, 0, 1)\big) = (2, \tfrac12, 1, 0)$。
2. $(4, -1, 2) = 4\mathbf{e}_1 - \mathbf{e}_2 + 2\mathbf{e}_3$.
3. 各个分量是$f_1(x, y) = x^2 - y^2$和$f_2(x, y) = 2xy$，且$\mathbf{f}(1, 2) = (1 - 4, 4) = (-3, 4)$。
:::

::: answer chk:rn-norm
1. $\lVert (1, -2, 2, 4) \rVert = \sqrt{1 + 4 + 4 + 16} = 5$。这两个点的差是$(-2, 2, 1)$，所以它们的距离是$\sqrt{4 + 4 + 1} = 3$。
2. $\mathbf{x} \cdot \mathbf{y} = 4 + 10 + 18 = 32$，而$\lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert = \sqrt{14} \sqrt{77} = \sqrt{1078} \approx 32.83$。等号成立当且仅当是$\mathbf{y} = c\mathbf{x}$的倍数。
3. 条件$x^2 + y^2 = (x - 2)^2 + y^2$变为$0 = -4x + 4$，因此这些点构成直线$x = 1$。
:::

::: answer chk:rn-other-norms
1. $\lVert \mathbf{x} \rVert_\infty = 2$、$\lVert \mathbf{x} \rVert = \sqrt{4 + 1 + 0 + 4} = 3$和$\lVert \mathbf{x} \rVert_1 = 5$。当$n = 4$时，这一串不等式是$2 \le 3 \le 5 \le 2 \cdot 3 \le 4 \cdot 2$。
2. 不是。虽然$(0, 1) \ne \mathbf{0}$，但$\nu(0, 1) = 0$，所以规则1不成立。规则2和规则3成立。
3. $|x| + |y| = \max(|x|, |y|)$在$|x|$和$|y|$中较小者为0时恰好成立，即在两条坐标轴上。
:::

::: answer chk:rn-linear-maps
1. $\lVert A\mathbf{x} \rVert^2 = 9x^2 + 25y^2 \le 25(x^2 + y^2)$，在$\mathbf{e}_2$处取等，所以$\lVert A \rVert = 5$。旋转保持每个向量的长度不变，所以它的范数为1。
2. 最大的元素是2，弗罗贝尼乌斯范数是$\sqrt{1 + 4 + 4 + 1} = \sqrt{10} \approx 3.16$，所以$2 \le \lVert A \rVert \le 3.16$。真实值3介于两者之间。
3. 由@prop:linear-maps-continuous，$\lVert T\mathbf{x} - T\mathbf{y} \rVert \le 2 \cdot 0.01 = 0.02$。
:::

::: answer chk:rn-hyperplanes
1. 法向量是$(2, 0, -1, 1)$，$(2, 0, 0, 0)$是超平面上的一个点，因为$2 \cdot 2 = 4$。
2. 法向量方程是 $x + y + z = 1$，法向量为 $(1, 1, 1)$。有两个方向时，平面是点集 $(1, 0, 0) + s(-1, 1, 0) + t(-1, 0, 1)$。
3. 这里$\mathbf{a} = (1, 2, 2)$，且有$\lVert \mathbf{a} \rVert = 3$，以及$\mathbf{a} \cdot \mathbf{q} - 6 = -1$。距离是$\tfrac13$，垂足是$(1, 1, 1) + \tfrac19(1, 2, 2) = (\tfrac{10}{9}, \tfrac{11}{9}, \tfrac{11}{9})$。
:::

## 练习题

::: solution exr:rn-norms-practice
1. $\lVert \mathbf{x} \rVert = \sqrt{1 + 4 + 0 + 4} = 3$，$\lVert \mathbf{x} \rVert_1 = 5$和$\lVert \mathbf{x} \rVert_\infty = 2$。$\lVert \mathbf{y} \rVert = \sqrt{9 + 0 + 1 + 1} = \sqrt{11}$，$\lVert \mathbf{y} \rVert_1 = 5$和$\lVert \mathbf{y} \rVert_\infty = 3$。
2. $\mathbf{x} - \mathbf{y} = (-2, -2, 1, 1)$，所以$d(\mathbf{x}, \mathbf{y}) = \sqrt{10}$。1-范数下的距离是6，最大范数下的距离是2。
3. $\mathbf{x} \cdot \mathbf{y} = 3 + 0 + 0 + 2 = 5$。夹角$\theta$满足$\cos\theta = 5/(3\sqrt{11}) \approx 0.5025$，所以$\theta \approx 1.044$，约为$59.8$度。
:::

::: solution exr:rn-cauchy-schwarz-practice
1. $\mathbf{x} \cdot \mathbf{y} = 2 + 3 - 2 = 3$，且$\lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert = 3\sqrt{11} \approx 9.95$，所以$|3| \le 9.95$。
2. 当$\mathbf{a} = (1, 2, 2)$时，该函数为$\mathbf{a} \cdot \mathbf{x}$，且柯西-施瓦茨不等式在球面上给出$\mathbf{a} \cdot \mathbf{x} \le \lVert \mathbf{a} \rVert \, \lVert \mathbf{x} \rVert = 3$。当$\mathbf{x} = \mathbf{a}/3 = (\tfrac13, \tfrac23, \tfrac23)$时取等，此时值为$\tfrac13 + \tfrac43 + \tfrac43 = 3$。因此最大值为3。
3. 将@eq:rn-cauchy-schwarz应用于$(a, b, c)$和$(1, 1, 1)$：$|a + b + c| \le \sqrt{a^2 + b^2 + c^2} \, \sqrt 3$。两边平方。
:::

::: solution exr:rn-lines-planes
1. 方向是$(2, 0, 4) - (1, 2, 3) = (1, -2, 1)$，所以直线是点集$(1 + t, 2 - 2t, 3 + t)$。在平面上，对每个$t$都有$(1 + t) + (2 - 2t) + (3 + t) = 6$，而它永远不等于3。所以直线与平面不相交：它的方向与法向量$(1, 1, 1)$正交，直线位于平行平面$x + y + z = 6$内。在第二个平面上，$2(1 + t) + (2 - 2t) + (3 + t) = 7 + t$，当$t = -4$时为3。所以直线与它交于$(-3, 10, -1)$。
2. 平面上的两个方向是$(0, 1, 1) - (1, 1, 0) = (-1, 0, 1)$和$(1, 0, 1) - (1, 1, 0) = (0, -1, 1)$。它们的叉积是$(1, 1, 1)$，用$(1, 1, 0)$计算得$1 + 1 + 0 = 2$。所以平面是$x + y + z = 2$，三个点都满足它。
3. 这里$\mathbf{a} = (1, -1, 2, -3, 1)$，且$\lVert \mathbf{a} \rVert^2 = 16$。距离是$|0 - 8|/4 = 2$，垂足是$\mathbf{0} + \tfrac{8}{16}\mathbf{a} = (\tfrac12, -\tfrac12, 1, -\tfrac32, \tfrac12)$。
:::

::: solution exr:rn-unit-spheres
1. 第一个集合是以$(\pm 2, 0)$和$(0, \pm 2)$为顶点的正方形，第二个是以原点为圆心、半径为2的圆，第三个是以$(\pm 2, \pm 2)$为顶点的正方形。每个都包含在下一个之内，三个图形都经过四个点$(\pm 2, 0)$和$(0, \pm 2)$。
2. 条件是$|x - 1| \le \tfrac12$且$|y - 1| \le \tfrac12$：即正方形$[\tfrac12, \tfrac32] \times [\tfrac12, \tfrac32]$。
3. $\max(|x|, |y|)^2 = x^2 + y^2$恰好当$|x|$和$|y|$中较小者为0时成立：即两条坐标轴上的点。
:::

::: solution exr:rn-operator-practice
1. 该映射将$\mathbf{e}_1$映射到$(0, -3)$，并将$\mathbf{e}_2$映射到$(2, 0)$。边界为$3 \le \lVert A \rVert \le \sqrt{13}$。由于$\lVert A\mathbf{x} \rVert^2 = 4y^2 + 9x^2 \le 9(x^2 + y^2)$，在$\mathbf{e}_1$处取等号，范数为3。
2. 界限为$1 \le \lVert A \rVert \le 2$。这里$A\mathbf{x} = (x + y, x + y)$，所以由柯西-施瓦茨不等式得$\lVert A\mathbf{x} \rVert = \sqrt 2 \, |x + y| \le \sqrt 2 \cdot \sqrt 2 \, \lVert \mathbf{x} \rVert$。在$(1, 1)/\sqrt 2$处取等，所以$\lVert A \rVert = 2$，即上界。
3. 这个映射是$\mathbf{x} \mapsto (1, 2, 2) \cdot \mathbf{x}$，界限为$2 \le \lVert A \rVert \le 3$。由柯西-施瓦茨不等式$|(1, 2, 2) \cdot \mathbf{x}| \le 3 \lVert \mathbf{x} \rVert$，在$\mathbf{x} = (1, 2, 2)/3$处取等。所以$\lVert A \rVert = 3$。
:::

::: solution exr:rn-reverse-triangle
1. 依规则 3，$\nu(\mathbf{x}) = \nu\big((\mathbf{x} - \mathbf{y}) + \mathbf{y}\big) \le \nu(\mathbf{x} - \mathbf{y}) + \nu(\mathbf{y})$，所以 $\nu(\mathbf{x}) - \nu(\mathbf{y}) \le \nu(\mathbf{x} - \mathbf{y})$。交换 $\mathbf{x}$ 与 $\mathbf{y}$ 得到 $\nu(\mathbf{y}) - \nu(\mathbf{x}) \le \nu(\mathbf{y} - \mathbf{x})$，且 $\nu(\mathbf{y} - \mathbf{x}) = \nu(\mathbf{x} - \mathbf{y})$ 由规则 2 与 $c = -1$ 得出。两个不等式合起来即为结论。
2. 由第1部分$0 \le |\nu(\mathbf{x}_k) - \nu(\mathbf{a})| \le \nu(\mathbf{x}_k - \mathbf{a})$及夹逼定理可得$\nu(\mathbf{x}_k) \to \nu(\mathbf{a})$。
3. 设$\lVert \mathbf{x} \rVert \ge \lVert \mathbf{y} \rVert$。由等号条件得$\lVert \mathbf{x} \rVert = \lVert \mathbf{x} - \mathbf{y} \rVert + \lVert \mathbf{y} \rVert$，即$\mathbf{u} = \mathbf{x} - \mathbf{y}$和$\mathbf{v} = \mathbf{y}$在三角不等式中取等。像三角不等式的证明那样平方，这意味着$\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$。由柯西-施瓦茨不等式取等的情形，$\mathbf{u}$和$\mathbf{v}$中一个是另一个的倍数；由于点积非负，倍数$\ge 0$。用$\mathbf{x}$和$\mathbf{y}$来说：当且仅当两个向量中一个是另一个的非负倍数时取等，即两者位于从原点出发的同一条射线上。
:::

::: solution exr:rn-diagonal-norm
1. 设$|d_j|$是$|d_i|$中最大的。则$\lVert D\mathbf{x} \rVert^2 = \sum_i d_i^2 x_i^2 \le d_j^2 \sum_i x_i^2$，所以$\lVert D \rVert \le |d_j|$。又$\lVert D\mathbf{e}_j \rVert = |d_j|$且$\lVert \mathbf{e}_j \rVert = 1$，所以$\lVert D \rVert = |d_j|$。
2. 对正交矩阵$Q$，有$\lVert Q\mathbf{x} \rVert^2 = \mathbf{x}^{\mathsf T} Q^{\mathsf T} Q \mathbf{x} = \mathbf{x}^{\mathsf T}\mathbf{x} = \lVert \mathbf{x} \rVert^2$。所以对每个单位向量都有$\lVert Q\mathbf{x} \rVert = 1$，且$\lVert Q \rVert = 1$。同样，对每个$\mathbf{x}$都有$\lVert QA\mathbf{x} \rVert = \lVert A\mathbf{x} \rVert$，所以范数定义中的两个集合相等，且$\lVert QA \rVert = \lVert A \rVert$。
3. 由第1和第2部分可知，$\lVert QD \rVert = \lVert D \rVert = \max_i |d_i|$。
:::

::: solution exr:rn-is-it-a-norm
1. 范数。它仅在$x = y = 0$时为0，满足规则2，且规则3由$|x + x'| \le |x| + |x'|$和$|y + y'| \le |y| + |y'|$推导得出。
2. 是范数。记$\nu(x, y) = \lVert (x, 2y) \rVert = \lVert B\mathbf{v} \rVert$，其中$\mathbf{v} = (x, y)$且$B = \operatorname{diag}(1, 2)$。由于$B$可逆，$B\mathbf{v} = \mathbf{0}$只在$\mathbf{v} = \mathbf{0}$时成立。规则2显然成立，而$\lVert B(\mathbf{v} + \mathbf{w}) \rVert \le \lVert B\mathbf{v} \rVert + \lVert B\mathbf{w} \rVert$给出规则3。
3. 不是范数：$\nu(1, 1) = 0$，因此规则1不成立。
4. 不是范数：$\nu(1, 0) = \nu(0, 1) = 1$，但$\nu(1, 1) = 4 > 1 + 1$，所以规则3不成立。
5. 一个范数。如果$\nu(x, y) = 0$，则$x = 0$和$x + y = 0$，所以$y = 0$。规则2是明确的。对于规则3，$|x + x'| \le |x| + |x'| \le \nu(\mathbf{v}) + \nu(\mathbf{v}')$，且$|(x + x') + (y + y')| \le |x + y| + |x' + y'| \le \nu(\mathbf{v}) + \nu(\mathbf{v}')$。因此两个值中的较大者至多为$\nu(\mathbf{v}) + \nu(\mathbf{v}')$。
:::

::: solution exr:rn-norm-constants
1. 由$x^2 + y^2 \le x^2 + 4y^2 \le 4(x^2 + y^2)$得$\lVert \mathbf{x} \rVert \le \nu(\mathbf{x}) \le 2 \lVert \mathbf{x} \rVert$。常数$c = 1$和$C = 2$是最优的，因为$\mathbf{e}_1$在左边取等，$\mathbf{e}_2$在右边取等。$\nu$的单位球是椭圆$x^2 + 4y^2 \le 1$，其半轴分别为1和$\tfrac12$。它位于单位圆盘内部，并在$(\pm 1, 0)$处与单位圆盘相切。
2. 每一个$|x_i| \le \lVert \mathbf{x} \rVert_\infty$，将$n$个这样的不等式相加即可得到结论。对于$\mathbf{x} = (1, \dots, 1)$，两边都是$n$，因此更小的常数不成立。
3. 这个不等式是@eq:rn-cauchy-schwarz，取$(|x_1|, \dots, |x_n|)$和$(1, \dots, 1)$。当且仅当$(|x_1|, \dots, |x_n|)$是$(1, \dots, 1)$的倍数时取等，即当$|x_1| = |x_2| = \dots = |x_n|$时。
:::

::: solution exr:rn-distance-sets
1. 平方条件：$\lVert \mathbf{x} - \mathbf{p} \rVert^2 = \lVert \mathbf{x} - \mathbf{q} \rVert^2$变为$-2\mathbf{p} \cdot \mathbf{x} + \lVert \mathbf{p} \rVert^2 = -2\mathbf{q} \cdot \mathbf{x} + \lVert \mathbf{q} \rVert^2$，即
$$ 2(\mathbf{q} - \mathbf{p}) \cdot \mathbf{x} = \lVert \mathbf{q} \rVert^2 - \lVert \mathbf{p} \rVert^2 . $$
由于$\mathbf{q} - \mathbf{p} \ne \mathbf{0}$，这是一个法向量为$\mathbf{q} - \mathbf{p}$的超平面。中点$\tfrac12(\mathbf{p} + \mathbf{q})$位于其上，因为$(\mathbf{q} - \mathbf{p}) \cdot (\mathbf{p} + \mathbf{q}) = \lVert \mathbf{q} \rVert^2 - \lVert \mathbf{p} \rVert^2$。
2. 设 $\mathbf{x}$ 位于第一个超平面之上。根据 @prop:rn-distance-hyperplane，它到第二个超平面的距离为 $|\mathbf{a} \cdot \mathbf{x} - b_2| / \lVert \mathbf{a} \rVert = |b_1 - b_2| / \lVert \mathbf{a} \rVert$，对每个 $\mathbf{x}$ 都是相同的数值。因此，两个超平面之间的最小距离为 $|b_1 - b_2| / \lVert \mathbf{a} \rVert$。
:::

::: solution exr:rn-operator-compute
1. 对称矩阵$A$的特征值为$(5 \pm \sqrt 5)/2$，因此$\lVert A \rVert = (5 + \sqrt 5)/2 \approx 3.6180339887$。用`float64`编写的程序输出如下：

| $m$ | 估计 | 误差 |
| --- | --- | --- |
| 4 | 3.5355339059 | $8.3 \cdot 10^{-2}$ |
| 16 | 3.6160899109 | $1.9 \cdot 10^{-3}$ |
| 64 | 3.6177476645 | $2.9 \cdot 10^{-4}$ |
| 256 | 3.6180312091 | $2.8 \cdot 10^{-6}$ |

2. $A(-\mathbf{u}) = -A\mathbf{u}$与$A\mathbf{u}$的模相同，当角度从$\pi$变到$2\pi$时，向量$-\mathbf{u}$对应于从0到$\pi$的角度。
3. 函数$g(t) = \lVert A\mathbf{u}(t) \rVert^2$是$\cos^2 t$、$\sin^2 t$和$\sin t \cos t$的组合，所以它是光滑的，并且在最佳角度$t^*$处的导数为0，此处为$\arctan\big((1 + \sqrt 5)/2\big) \approx 58.3$度。在$t^*$附近，$g(t) = g(t^*) - c(t - t^*)^2$，相差的只是更小的项，就像抛物线的顶点一样。最近的网格角度与$t^*$最多相差$\pi/(2m)$，所以误差最多约为$c\pi^2/(4m^2)$。该表的下降至少也这么快；其具体步长取决于网格角度离$t^*$有多近。
:::

::: solution exr:rn-triangle-lean
Mathlib 为每个赋范群证明了这两个不等式，因此它们在 `EuclideanSpace ℝ (Fin 3)`中成立：

```lean
example (x y : EuclideanSpace ℝ (Fin 3)) : ‖x + y‖ ≤ ‖x‖ + ‖y‖ :=
  norm_add_le x y

example (x y : EuclideanSpace ℝ (Fin 3)) : |‖x‖ - ‖y‖| ≤ ‖x - y‖ :=
  abs_norm_sub_norm_le x y
```

Mathlib 中的证明遵循正文内容。`EuclideanSpace`的范数来自其内积，三角不等式由柯西-施瓦茨不等式`real_inner_le_norm`推出，反向不等式则由@exr:rn-reverse-triangle中的三角不等式得出。公式$\lVert \mathbf{x} \rVert = \sqrt{x_1^2 + x_2^2 + x_3^2}$就是定理`EuclideanSpace.norm_eq`。
:::

::: hint exr:rn-max-row-sum
1. 对于$\lVert \mathbf{x} \rVert_\infty \le 1$，$|(A\mathbf{x})_i| \le \sum_j |a_{ij}| \, |x_j| \le \sum_j |a_{ij}|$。要使等号成立，取和最大的那一行$i$：当$a_{ij} \ge 0$时取$x_j = 1$，当$a_{ij} < 0$时取$x_j = -1$。
2. $\lVert A\mathbf{x} \rVert_1 \le \sum_i \sum_j |a_{ij}| \, |x_j| = \sum_j |x_j| \sum_i |a_{ij}|$，它至多等于最大列和乘以$\lVert \mathbf{x} \rVert_1$。要使等号成立，对最佳的那一列取$\mathbf{x} = \mathbf{e}_j$。
3. 对于$S$两者都是2，大于$\lVert S \rVert \approx 1.618$。
:::

::: hint exr:rn-two-by-two
$A^{\mathsf T} A$的迹是$A$中各元素平方的和，即$s$，其行列式为$\Delta^2$。因此其特征值是$\lambda^2 - s\lambda + \Delta^2 = 0$的根，而根据@thm:norm-sigma，$\lVert A \rVert^2$是较大的根。对于$S$，$s = 3$和$\Delta = 1$给出$(3 + \sqrt 5)/2$。在第3部分中，等号成立意味着$s = 2|\Delta|$，并且$s - 2\Delta = (a - d)^2 + (b + c)^2$、$s + 2\Delta = (a + d)^2 + (b - c)^2$。
:::

::: hint exr:rn-norms-compact
由@exr:rn-reverse-triangle及证明中的上界，得$|\nu(\mathbf{x}) - \nu(\mathbf{y})| \le \nu(\mathbf{x} - \mathbf{y}) \le C \lVert \mathbf{x} - \mathbf{y} \rVert$，所以$\nu$是连续的。单位球是闭集且是有界的，因此$\nu$在其上取到最小值$c = \nu(\mathbf{a})$，且$c > 0$，因为$\mathbf{a} \ne \mathbf{0}$。对于$\mathbf{x} \ne \mathbf{0}$，$\nu(\mathbf{x}) = \lVert \mathbf{x} \rVert \, \nu(\mathbf{x} / \lVert \mathbf{x} \rVert) \ge c \lVert \mathbf{x} \rVert$。
:::

::: hint exr:rn-equality-triangle
1. 像三角不等式的证明中那样平方后，等号成立意味着$\mathbf{x} \cdot \mathbf{y} = \lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert$。利用柯西-施瓦茨不等式的等号成立情形，并考察该因子的符号。
2. 对于最大范数，取$(1, 0)$和$(1, 1)$；对于1-范数，取$(1, 0)$和$(0, 1)$。
3. 如果存在这样的$B$，就对最大范数取第2部分中的向量，把第1部分应用于$B\mathbf{x}$和$B\mathbf{y}$。由于$B$是可逆的，$B\mathbf{x}$和$B\mathbf{y}$不是彼此的倍数。
:::

::: hint exr:rn-minkowski
对于一个范数，其单位球是有界的，而且由@thm:norms-equivalent可知它包含一个球；由规则2可知它是对称的；由规则2和规则3可知它是凸的；并且对所有的$t < 1$，$\nu(t\mathbf{x}) = t\nu(\mathbf{x}) \le 1$给出$\nu(\mathbf{x}) \le 1$。反过来，因为$K$包含一个球，所以其规范函数取有限值；因为$K$是有界的，所以它仅在$\mathbf{0}$处为0。对称性给出规则2。对于规则3，若$\mathbf{x}/s$和$\mathbf{y}/t$位于$K$中，则$(\mathbf{x} + \mathbf{y})/(s + t)$是连接它们的线段上的一点。最后一个性质给出$\{\nu \le 1\} = K$。闵可夫斯基在他的数的几何[@minkowski1896]中使用了范数与凸体之间的这种对应关系。
:::
