---
title: 复合
---

理想类可以相乘。由@thm:qfld-forms，形式类也可以相乘。我们能否只用六个系数、不借助理想来做？

## 公式

对于两个形式的理想@eq:qfld-standard-ideal，由@prop:idfn-quadratic-ideals可知，它们的乘积仍是这类理想的倍数。我们只需找出这些数。

::: proposition prop:qfld-composition (形式的复合) {lean="none: the composition of forms rests on the classes of binary quadratic forms, which Mathlib does not have"}
设$[a_1, b_1, c_1]$和$[a_2, b_2, c_2]$是同一基本判别式$d$的型，且具有$a_1, a_2 > 0$，设$\mathfrak{a}_1, \mathfrak{a}_2$为其理想@eq:qfld-standard-ideal。设$e = \gcd\bigl(a_1, a_2, \frac{b_1 + b_2}{2}\bigr) = ua_1 + va_2 + w\frac{b_1 + b_2}{2}$且满足$u, v, w \in \mathbb{Z}$。则
$$ \mathfrak{a}_1\mathfrak{a}_2 = e\Bigl(\mathbb{Z}A + \mathbb{Z}\frac{B + \sqrt d}{2}\Bigr), \qquad A = \frac{a_1a_2}{e^2}, \quad B \equiv \frac1e\Bigl(ua_1b_2 + va_2b_1 + w\frac{b_1b_2 + d}{2}\Bigr) \pmod{2A} . $$ {#eq:qfld-composition}
所以这两个类的乘积是$[A, B, (B^2 - d)/(4A)]$所在的类。
:::

证明见@exr:qfld-composition。类的这个运算称为 **形式的复合**。判别式为 $d$ 的形式类连同这个运算构成 **形式类群**。由@thm:qfld-forms，它同构于$\operatorname{Cl}^+(K)$。单位元是主形式的类。$[a, b, c]$所在类的逆是$[a, -b, c]$所在的类。

这个公式包含一个恒等式。假设$e = 1$。数$(B + \sqrt d)/2$属于$\mathfrak{a}_1\mathfrak{a}_2$，所以它属于$\mathfrak{a}_1$，也属于$\mathfrak{a}_2$。因此$B \equiv b_1 \pmod{2a_1}$且$B \equiv b_2 \pmod{2a_2}$。所以我们可以把两个形式平移到同一个中间系数$B$。取$c = (B^2 - d)/(4a_1a_2)$，它们变为$[a_1, B, a_2c]$和$[a_2, B, a_1c]$。两个值的乘积是$[a_1a_2, B, c]$的一个值：
$$ (a_1x_1^2 + Bx_1y_1 + a_2cy_1^2)(a_2x_2^2 + Bx_2y_2 + a_1cy_2^2) = a_1a_2X^2 + BXY + cY^2 , $$ {#eq:qfld-united}
其中$X = x_1x_2 - cy_1y_2$且$Y = a_1x_1y_2 + a_2x_2y_1 + By_1y_2$。当$a_1 = a_2 = 1$且$B = 0$时，这就是两个数的乘积恒等式$x^2 + cy^2$。

::: algorithm alg:qfld-compose (两个类的复合) {lean="none: the algorithm carries out the composition of binary quadratic forms, which Mathlib does not have"}
输入：两个首项系数为正、基本判别式相同的形式。输出：它们类的乘积中的一个形式，首项系数为正。

```go file=examples/T2/quadratic/quadratic.go region=compose
// Compose returns a form in the product of the classes of f and g, two forms
// of the same fundamental discriminant with positive first coefficients.
func Compose(f, g Form) Form {
    d, s := f.Disc(), (f.B+g.B)/2
    r, u, v := gcdext(f.A, g.A)
    e, t, w := gcdext(r, s) // e = tu a1 + tv a2 + w s
    a := f.A / e * (g.A / e)
    b := t*u*f.A*g.B + t*v*g.A*f.B + w*((f.B*g.B+d)/2)
    b = mod(b/e, 2*a)
    return Form{a, b, (b*b - d) / (4 * a)}
}
```
:::

程序用两次扩展欧几里得算法计算$e$。当$d < 0$时，用@alg:qfld-class-number约化结果，类群是一张有限表。

## 三张表

::: example ex:qfld-group-23 (一个阶为3的群)
设$d = -23$，令$C$为$[2, 1, 3]$的等价类。对于$C \cdot C$，有$a_1 = a_2 = 2$和$(b_1 + b_2)/2 = 1$，所以$e = 1$，其中$u = v = 0$，$w = 1$。于是$A = 4$，$B \equiv (1 - 23)/2 = -11 \equiv 5 \pmod 8$。其形式为$[4, 5, 3]$，并可化简：
$$ [4, 5, 3] \sim [4, -3, 2] \sim [2, 3, 4] \sim [2, -1, 3] . $$
所以$C^2 = C^{-1}$，该群是阶为$3$的循环群。用理想的语言来说，这表示$\mathfrak{p}_2^3$是主理想，其中$\mathfrak{p}_2 = \mathbb{Z}2 + \mathbb{Z}(1 + \sqrt{-23})/2$。确实，$(3 + \sqrt{-23})/2$与其共轭的范数都是$8$。@fig:qfld-composition以形状的等式表明$C^2 = C^{-1}$。
:::

::: figure fig:qfld-composition {fig=t2-qfld-composition width=0.95}
类$\mathfrak{p}_2$与自身的乘积，其中$d = -23$。左图显示整数格中的$\mathfrak{p}_2$，中图显示$\mathfrak{p}_2^2$，右图显示$\mathfrak{p}_2'$。$\mathfrak{p}_2^2$的格是$\mathfrak{p}_2'$的格经过旋转并按因子$\sqrt 2$伸缩得到的。
:::

::: example ex:qfld-group-56 (阶为4的循环群)
对于$d = -56$，简化形式是$[1, 0, 14]$、$[2, 0, 7]$和$[3, \pm 2, 5]$。设$C$为$[3, 2, 5]$的类。现在$e = \gcd(3, 3, 2) = 1 = 3 - 2$，所以$u = 1$，$v = 0$，$w = -1$。我们得到$A = 9$和$B \equiv 6 - (4 - 56)/2 = 32 \equiv 14 \pmod{18}$。形式$[9, 14, 7]$化简为$[2, 0, 7]$。这个类的阶为$2$，因为$[2, 0, 7]$是它自己的相反形式。所以$C$的阶为$4$，该群是循环群。
:::

::: example ex:qfld-group-84 (阶至多为2的四个类)
对于$d = -84$，简化形式为$[1, 0, 21]$、$[2, 2, 11]$、$[3, 0, 7]$和$[5, 4, 5]$。每一个都通过$b = 0$、$a = b$或$a = c$与其相反形式等价。因此每个类的阶最多为$2$，该群是$\mathbb{Z}/2 \times \mathbb{Z}/2$。只有一种可能的表：两个不同的非单位类的乘积是第三个类。所以$[2, 2, 11] \cdot [3, 0, 7]$是$[5, 4, 5]$的类。
:::

$-56$和$-84$的群阶相同，但结构不同。阶至多为$2$的类数，一种情形是$2$，另一种情形是$4$。我们将在@sec:qfld-genus中看到，这个数只取决于整除$d$的素数个数。

::: check chk:qfld-composition
1. 用公式计算$[2, 1, 3]$与$[2, -1, 3]$的类的乘积。$e$是多少？
2. $d = -47$的类是$[1, 1, 12]$、$[2, \pm 1, 6]$和$[3, \pm 1, 4]$所代表的那些类。计算$[2, 1, 6]$的类的平方。
3. 用@eq:qfld-united把$21 \cdot 6$写成$x^2 + 5y^2$的形式，其中用了$21 = 4^2 + 5 \cdot 1^2$和$6 = 1^2 + 5 \cdot 1^2$。
:::
