---
title: 二阶导数判别法
---

N1 的判别法说明，$f'(c) = 0$和$f''(c) > 0$给出严格局部极小值（@thm:second-derivative-test）。在多元情形中，海森矩阵代替了$f''(c)$，而由@sec:ext-quadratic判断其类型，代替了导数的符号。

::: theorem thm:second-derivative-test-rn ($\mathbb{R}^n$中的二阶导数判别法) {lean="none: the proof needs Taylor's formula of order two in R^n, which this library has not stated yet"}
设$U \subseteq \mathbb{R}^n$为开集，设$f \colon U \to \mathbb{R}$是$C^2$类函数，且$\mathbf{a} \in U$是$f$的临界点。记$H = H_f(\mathbf{a})$。

1. 若$H$正定，则$f$在$\mathbf{a}$处有严格局部极小值。
2. 若$H$负定，则$f$在$\mathbf{a}$处有严格局部极大值。
3. 若$H$不定，则$f$在$\mathbf{a}$处没有极值。存在方向$\mathbf{u}$和$\mathbf{v}$，使得对所有足够小的$t \ne 0$，都有$f(\mathbf{a} + t\mathbf{u}) > f(\mathbf{a})$和$f(\mathbf{a} + t\mathbf{v}) < f(\mathbf{a})$。
:::

::: proof
1. 由带皮亚诺余项的泰勒公式（@eq:hder-taylor-peano）和$\nabla f(\mathbf{a}) = \mathbf{0}$，得
$$ f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) = \tfrac12 \, \mathbf{h}^{\mathsf T} H \mathbf{h} + r(\mathbf{h}), \qquad \frac{r(\mathbf{h})}{\lVert \mathbf{h} \rVert^2} \to 0 \text{ as } \mathbf{h} \to \mathbf{0} . $$
取$m > 0$满足@lem:ext-definite-bound，使得$\mathbf{h}^{\mathsf T} H \mathbf{h} \ge m \lVert \mathbf{h} \rVert^2$。选$\delta > 0$，使得对$\lVert \mathbf{h} \rVert < \delta$有$B(\mathbf{a}, \delta) \subseteq U$和$|r(\mathbf{h})| \le \tfrac{m}{4} \lVert \mathbf{h} \rVert^2$。那么当$0 < \lVert \mathbf{h} \rVert < \delta$时，
$$ f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) \ge \tfrac{m}{2} \lVert \mathbf{h} \rVert^2 - \tfrac{m}{4} \lVert \mathbf{h} \rVert^2 = \tfrac{m}{4} \lVert \mathbf{h} \rVert^2 > 0 . $$
所以$f$在$\mathbf{a}$处有严格局部极小值。
2. 将第1部分应用于$-f$，其海森矩阵$-H$为正定矩阵。
3. 由于$H$不定，存在向量$\mathbf{u}$和$\mathbf{v}$，满足$\mathbf{u}^{\mathsf T} H \mathbf{u} > 0$和$\mathbf{v}^{\mathsf T} H \mathbf{v} < 0$。对小的$|t|$，令$\varphi(t) = f(\mathbf{a} + t\mathbf{u})$。由链式法则，$\varphi'(0) = \nabla f(\mathbf{a}) \cdot \mathbf{u} = 0$，再由@eq:hder-second-along-segment，得$\varphi''(0) = \mathbf{u}^{\mathsf T} H \mathbf{u} > 0$。N1 的判别法（@thm:second-derivative-test）说明$\varphi$在 0 处取严格局部极小值，所以对小的$t \ne 0$，$f(\mathbf{a} + t\mathbf{u}) > f(\mathbf{a})$。同理，对小的$t \ne 0$，$f(\mathbf{a} + t\mathbf{v}) < f(\mathbf{a})$。因此$\mathbf{a}$的每个邻域内都存在比 $f(\mathbf{a})$ 大和小的值。
:::

@exr:ext-second-test-full给出了使用拉格朗日余项的另一种证明。

当$H$半定但不正定时，该定理不起作用。此时某个特征值为 0，由三次及更高阶项决定。@sec:ext-saddle展示了可能出现的情形。

## 两个变量

对于二元函数，@prop:ext-two-by-two-forms把定理转化为只需检验一个数，即海森矩阵的行列式。

::: proposition prop:two-by-two-test (二元函数的二阶导数判别法) {lean="none: the proof needs Taylor's formula of order two in R^n, which this library has not stated yet"}
设$U \subseteq \mathbb{R}^2$为开集，设$f \colon U \to \mathbb{R}$属于$C^2$类，且$\mathbf{a} \in U$是$f$的临界点。定义
$$ D = f_{xx}(\mathbf{a}) \, f_{yy}(\mathbf{a}) - f_{xy}(\mathbf{a})^2 . $$

1. 若$D > 0$且$f_{xx}(\mathbf{a}) > 0$，则$f$在$\mathbf{a}$处有严格局部极小值。
2. 若$D > 0$且$f_{xx}(\mathbf{a}) < 0$，则$f$在$\mathbf{a}$处有严格局部极大值。
3. 若$D < 0$，则$f$在$\mathbf{a}$处没有极值。
4. 若$D = 0$，该判别法给不出任何信息。
:::

::: proof
海森矩阵是对称的（@prop:hessian-symmetric），其中$a = f_{xx}(\mathbf{a})$、$b = f_{xy}(\mathbf{a})$和$c = f_{yy}(\mathbf{a})$，所以$D$是它的行列式。第 1 至第 3 部分由@prop:ext-two-by-two-forms和@thm:second-derivative-test-rn得出。对于第 4 部分，函数$x^4 + y^4$、$-x^4 - y^4$和$x^4 - y^4$都满足$H_f(\mathbf{0}) = 0$，所以$D = 0$。第一个函数在原点处取极小值，第二个取极大值，第三个既非极小值也非极大值。
:::

当$D > 0$时，$f_{xx}$和$f_{yy}$同号，因为它们的乘积大于$f_{xy}^2 \ge 0$。所以在第 1 和第 2 部分中，可以检验$f_{yy}$或迹，代替$f_{xx}$。@exr:ext-two-by-two-from-general给出了用特征值的证明。

::: example ex:ext-classify-four (再次考察这四个临界点)
对于@ex:ext-four-critical中的$f(x, y) = x^3 - 3x + y^3 - 3y$，海森矩阵为
$$ H_f(x, y) = \begin{bmatrix} 6x & 0 \\ 0 & 6y \end{bmatrix}, \qquad D = 36xy . $$
在$(1, 1)$处，$D = 36 > 0$且$f_{xx} = 6 > 0$：严格局部极小值。在$(-1, -1)$处，$D = 36 > 0$且$f_{xx} = -6 < 0$：严格局部极大值。在$(1, -1)$和$(-1, 1)$处，$D = -36 < 0$：无极值。这与直接研究@ex:ext-four-critical的结果一致。
:::

::: example ex:ext-box-test (用判别法检验盒子问题)
对于@ex:ext-box中的盒子，$S_{xx} = 128/x^3$，$S_{yy} = 128/y^3$，$S_{xy} = 1$。在$(4, 4)$处得到$S_{xx} = S_{yy} = 2$和$D = 4 - 1 = 3 > 0$。所以$S$在$(4, 4)$处有严格局部极小值。
:::

## 三个变量

在多于两个变量的情形中，使用海森矩阵的顺序主子式或特征值。

::: example ex:ext-three-variables (三元函数的极小值)
设$f(x, y, z) = x^2 + 2y^2 + 3z^2 + 2xy + 2yz - 2z$。临界点满足
$$ 2x + 2y = 0, \qquad 2x + 4y + 2z = 0, \qquad 2y + 6z - 2 = 0 . $$
第一个方程给出 $x = -y$，然后第二个方程给出 $z = -y$。第三个方程变为 $2y - 6y = 2$，所以 $y = -\tfrac12$。唯一的临界点是 $\mathbf{a} = (\tfrac12, -\tfrac12, \tfrac12)$，其值为 $f(\mathbf{a}) = -\tfrac12$。海森矩阵是常数：
$$ H = \begin{bmatrix} 2 & 2 & 0 \\ 2 & 4 & 2 \\ 0 & 2 & 6 \end{bmatrix} , $$
其顺序主子式为$2$、$8 - 4 = 4$和$2(24 - 4) - 2(12 - 0) = 16$。它们都为正，所以$H$正定，$f$在$\mathbf{a}$处有严格局部极小值。由于$f$是二次多项式，泰勒公式精确成立：$f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \tfrac12 \mathbf{h}^{\mathsf T} H \mathbf{h}$。因此该极小值是全局极小值。
:::

::: check chk:ext-second-test
1. 判断$x^2 + 4xy + y^2$的临界点$(0, 0)$的类型。
2. 证明$(0, 0)$是$x^4 + y^2$的临界点，且$D = 0$。$f$在该点是否有极值？
:::
