---
title: 精确值的计算
---

像$\frac{\sqrt3}{2}$这样的数是精确值，像0.8660这样的数是近似值。本节用第1节的精确值进行计算。我们化简表达式、解三角形，并检验公式。

## 精确值与近似值

**精确值**是用整数、分数和根号写出的数，没有经过舍入。$\frac12$、$\sqrt3$和$\frac{\sqrt2}{2}$都是精确值。像0.8660这样的小数是$\frac{\sqrt3}{2}$的近似值：它与精确值在前四位数字上相同，误差小于0.00005。

精确值遵循S15中平方根的运算法则。例如，$\left(\frac{\sqrt3}{2}\right)^2 = \frac{3}{4}$恰好成立；但$0.8660^2 = 0.74995600$，而它并不等于$\frac34$。用近似值计算时，舍入误差会累积。用精确值则没有这种误差；只有需要小数时，才在最后舍入一次。

::: example ex:spa-expressions (三个表达式)
求精确值。

(a) $\sin 30^\circ \cos 60^\circ + \cos 30^\circ \sin 60^\circ = \frac12 \cdot \frac12 + \frac{\sqrt3}{2} \cdot \frac{\sqrt3}{2} = \frac14 + \frac34 = 1$.

(b) $\tan^2 60^\circ - 2 \sin^2 45^\circ = (\sqrt3)^2 - 2 \cdot \left(\frac{\sqrt2}{2}\right)^2 = 3 - 2 \cdot \frac24 = 2$.

(c) $\dfrac{\sin 60^\circ}{1 + \cos 60^\circ} = \dfrac{\sqrt3 / 2}{3/2} = \dfrac{\sqrt3}{3}$.

（c）的答案是$\tan 30^\circ$。这是@exr:rtt-half-tangent中的法则$\tan \frac{A}{2} = \frac{\sin A}{1 + \cos A}$，其中$A = 60^\circ$。
:::

如同（a）和（c）所示，答案往往比问题本身更简单。第九章解释了为何（a）的结果是1。

## 分母有理化

$30^\circ$的正切是$\frac{1}{\sqrt3}$。我们更喜欢$\frac{\sqrt3}{3}$，即分母中不含根号，正如S15中的@def:surd-rationalize。两个数相等，但后者更方便比较和相加。要去掉分母中形如$a + \sqrt b$的式子，就把分子和分母同乘$a - \sqrt b$（@prop:surd-conjugate-product）。

::: example ex:spa-rationalize (和式中的根号)
将$\dfrac{1}{1 + \tan 30^\circ}$的分母有理化。

首先，$1 + \tan 30^\circ = 1 + \frac{\sqrt3}{3} = \frac{3 + \sqrt3}{3}$。所以
$$ \frac{1}{1 + \tan 30^\circ} = \frac{3}{3 + \sqrt3} = \frac{3(3 - \sqrt3)}{(3 + \sqrt3)(3 - \sqrt3)} = \frac{3(3 - \sqrt3)}{9 - 3} = \frac{3 - \sqrt3}{2} . $$
用计算器验证：两边约等于 0.6340。
:::

## 精确求解三角形

当直角三角形的角是特殊角时，它的边长是精确值。第一章的法则仍然成立：两条直角边分别是$c \sin A$和$c \cos A$，对边等于邻边乘$\tan A$。

::: example ex:spa-hypotenuse-ten (斜边 10 和角度 60°)
一个直角三角形的斜边是10，其中一个角是$60^\circ$。与$60^\circ$相对的边是$10 \sin 60^\circ = 5\sqrt3$，与它相邻的边是$10 \cos 60^\circ = 5$。面积是$\frac12 \cdot 5 \cdot 5\sqrt3 = \frac{25\sqrt3}{2}$。
:::

::: example ex:spa-hexagon (一个正六边形)
正六边形的边长为 2。求相对两边的距离和它的面积。

从中心到六个顶点的线段将六边形分成六个三角形。每个三角形在中心处的角是$\frac{360^\circ}{6} = 60^\circ$，且有两个相等的边，因此其另外两个角也是$60^\circ$（即@thm:cgr-base-angles和@thm:pll-angle-sum）。所以这六个三角形都是边长为2的等边三角形。每个三角形的高是$2 \sin 60^\circ = \sqrt3$。两条对边之间的距离是两个这样的高，即$2\sqrt3$。面积是$6 \cdot \frac12 \cdot 2 \cdot \sqrt3 = 6\sqrt3 \approx 10.39$。
:::

下一个例子用新的方式使用等腰三角形。第3节用同样的方法将角平分。

::: example ex:spa-two-angles (两个角，一个长度)
直角三角形$ABC$的直角在$C$，且$\angle A = 30^\circ$。直角边$CA$上有一点$D$，满足$\angle BDC = 60^\circ$和$AD = 20$。求$BC$。

角$ADB$等于$180^\circ - 60^\circ = 120^\circ$。三角形$ABD$的内角和为$180^\circ$，所以$\angle ABD = 180^\circ - 30^\circ - 120^\circ = 30^\circ$。三角形$ABD$有两个角都是$30^\circ$，所以$BD = AD = 20$（@thm:iso-converse）。在直角三角形$BCD$中，与角$60^\circ$相对的边是$BC = 20 \sin 60^\circ = 10\sqrt3 \approx 17.32$。
:::

在第三章中，$A$和$D$是地面上的两个位置，$B$是塔顶。例题随后测量塔的高度。

## 检验一个公式

精确值是检验公式的一个好方法。将特殊角代入公式两边。如果两边不相等，说明公式是错误的。如果两边相等，公式可能正确，但一个角度无法证明它一定成立。

::: pitfall pit:spa-add (比例并不相加)
$\sin(A + B) = \sin A + \sin B$？试一试$A = B = 30^\circ$。左边是$\sin 60^\circ = \frac{\sqrt3}{2} \approx 0.866$，右边是$\frac12 + \frac12 = 1$。所以这个规则是错误的。同样地，$\tan(30^\circ + 30^\circ) = \sqrt3$，但$2 \tan 30^\circ = \frac{2\sqrt3}{3} \approx 1.155$。第九章给出了$\sin(A + B)$和$\tan(A + B)$的正确规则。
:::

::: example ex:spa-test (一个通过检验的公式)
检验公式$\sin 2A = 2 \sin A \cos A$在$A = 30^\circ$时是否成立。左边是$\sin 60^\circ = \frac{\sqrt3}{2}$，右边是$2 \cdot \frac12 \cdot \frac{\sqrt3}{2} = \frac{\sqrt3}{2}$，两边相等。该公式对$A = 15^\circ$也成立，对$A = 22.5^\circ$也成立（取值见第3节）。第10章将证明它对所有角都成立。
:::

::: check chk:spa-exact
1. 求$\sin^2 60^\circ + \cos^2 45^\circ - \tan 45^\circ$的精确值。
2. 把$\dfrac{2}{\sqrt3 - 1}$的分母有理化。
3. 一个直角三角形的斜边是 8，其中一个角是 $45^\circ$。求它的两条直角边及其面积（精确值）。
4. 用$A = 30^\circ$检验公式$\cos 2A = 2 \cos A - 1$，它成立吗？
:::
