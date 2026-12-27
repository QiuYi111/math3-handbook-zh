---
title: 练习
---

::: exercise exr:cnq-type-ellipse {level=1}
证明$3x^2 + 2xy + 3y^2 = 1$是一个椭圆。求出它的轴以及半轴的长度。
:::

::: exercise exr:cnq-ecc-axes {level=1}
一个椭圆的半轴为$a = 13$和$b = 5$。求其离心率及两焦点之间的距离。哪些椭圆具有$e = 1/2$？
:::

::: exercise exr:cnq-parabola-matrix {level=1}
写出抛物线$y = x^2 + 2x$的矩阵$A$和$\hat A$。计算$\det A$和$\det \hat A$，并利用@thm:cnq-affine-classification的表格检验其类型。
:::

::: exercise exr:cnq-degenerate-family {level=1}
对于哪个$t$，二次曲线$x^2 - y^2 + 2x + t$是退化的？找出该$t$对应的直线。
:::

::: exercise exr:cnq-normal-form {level=2}
求二次曲线$x^2 + 4xy + y^2 - 6x - 6y + 8$的中心、轴和欧几里得标准形。用@prop:cnq-invariants的不变量验证你的答案。
:::

::: exercise exr:cnq-five-concrete {level=2}
求过$(0, 0)$、$(1, 0)$、$(0, 1)$、$(2, 1)$、$(1, 2)$的二次曲线，并判断其类型。
:::

::: exercise exr:cnq-hyperboloid-lines {level=2}
按@thm:cnq-rulings的证明中$u_\pm$的公式，求双曲面$x^2 + y^2 - z^2 = 1$上过点$(1, 1, 1)$的两条直线。验证每条直线都在该曲面上。
:::

::: exercise exr:cnq-hyperbola-reflect {level=2}
设$P$是双曲线上一点，其焦点为$F_1$和$F_2$。按照@prop:cnq-reflective第1部分的证明，证明$P$处的切线平分角$F_1 P F_2$。
:::

::: exercise exr:cnq-two-spheres {level=3}
设$\Pi$截锥面$K$的一侧得椭圆，如@thm:cnq-dandelin。证明存在两个达朗贝尔球（Dandelin spheres），分别位于$\Pi$两侧，且分别在$F_1$和$F_2$处与$\Pi$相切。证明椭圆上每一点$P$处的$|PF_1| + |PF_2|$都相同，且等于锥面的直线在两个切圆之间的线段长度。
:::

::: exercise exr:cnq-invariant-shape {level=3}
证明椭圆$q = 0$的面积是
$$ \frac{\pi \, |\det \hat A|}{(\det A)^{3/2}} . $$
先证明右边在$q \mapsto \lambda q$下或在等距变换下不变。在@ex:cnq-euclidean上检验该公式。
:::

::: exercise exr:cnq-ruling-meet {level=3}
证明双曲面$x^2 + y^2 - z^2 = 1$的同一族中两条不同的直线是异面直线，而不同族的两条直线相交或平行。哪些直线对平行？
:::

::: exercise exr:cnq-no-lines {level=3}
证明双叶双曲面$x^2 + y^2 - z^2 + 1 = 0$和椭圆抛物面$z = x^2 + y^2$都不含直线。
:::

::: exercise exr:cnq-compute-five {level=3 compute=true}
在$[-10, 10]$中随机选取五组整数坐标点，重复一万次。使用包 examples/G2/conic 求过这五点的二次曲线及其类型。椭圆、双曲线和抛物线各占多少比例？对每条非退化二次曲线，用`Meets`验证在$P_1$处的切线只与它相交一次。
:::

::: exercise exr:cnq-cylinder {level=4 source=dandelin1822}
达朗贝尔的方法也适用于圆柱。设一个平面与圆柱$x^2 + y^2 = r^2$的轴成夹角$\beta \in (0, \pi/2)$。用两个半径为$r$的球证明，截面是椭圆，其焦点在切点处，半轴长为$r$和$r / \sin\beta$，离心率为$\cos\beta$。与锥面的离心率$\cos\beta / \cos\alpha$比较。
:::

::: exercise exr:cnq-apollonius {level=4 source=heath1896}
将坐标原点置于圆锥曲线的一个顶点处，且$x$轴沿其对称轴方向。证明抛物线$y^2 = 2px$具有形式$y^2 = \ell x$，椭圆和双曲线@sec:cnq-conics分别具有形式$y^2 = \ell x - (\ell / d) x^2$和$y^2 = \ell x + (\ell / d) x^2$，其中$\ell = 2b^2/a$和$d = 2a$成立。因此，抛物线的面积$y^2$等于以边长为$\ell$和$x$的矩形面积$\ell x$，对于椭圆而言小于该值，对于双曲线则大于该值。参见海特（Heath）版本，了解阿波罗尼奥斯如何根据这一构造为三种曲线命名。
:::

::: exercise exr:cnq-sylvester {level=4 source=sylvester1852}
西尔维斯特（Sylvester）的标题说的是实正交代换。证明正交代换能把二次型化为对角形，但只能确定对角项的符号。证明通过可逆线性代换相联系的两个对角形$\sum_i d_i y_i^2$和$\sum_i e_i z_i^2$，其正系数和负系数的个数分别相同。将你的证明与西尔维斯特的证明比较。
:::

## 谈谈它

- 希腊人将圆锥曲线定义为圆锥的截面，学校以焦点来定义它们，而本章则通过二次方程来定义。每种定义使什么变得容易，又隐藏了什么？
- 为什么五个点确定一条二次曲线，而九个点确定一条三次曲线？数一数系数。
- 项目：编写一个程序，根据六个系数画出二次曲线。在接近退化二次曲线时会出现什么问题？
