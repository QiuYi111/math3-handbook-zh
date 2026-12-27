---
title: 相消
---

对$0 < x < 1$，函数$f(x) = (1 - \cos x)/x^2$介于$1/2 - x^2/24$与$1/2$之间。双精度下在$x = 1.2 \cdot 10^{-8}$处，真实的$\cos x = 1 - 7.2 \cdot 10^{-17}$舍入为$1 - 2^{-53}$，而$2^{-53}/x^2$给出$0.77098821\ldots$，没有一位数字正确。在$x = 10^{-8}$处，答案是$0$。每次运算的相对误差至多$u$；破坏来自一次减法。

## 减去带有误差的数

设$\hat{x} = x(1 + \delta_1)$和$\hat{y} = y(1 + \delta_2)$分别是实数$x \ne y$的近似值，满足$\lvert \delta_1 \rvert, \lvert \delta_2 \rvert \le \varepsilon$。它们可能来自舍入或先前的计算。即使差值$\hat{x} - \hat{y}$是精确计算的（当$\hat{x}$和$\hat{y}$接近时，@lem:flp-sterbenz保证如此），它的相对误差仍为
$$ \frac{\lvert (\hat{x} - \hat{y}) - (x - y) \rvert}{\lvert x - y \rvert} = \frac{\lvert x \delta_1 - y \delta_2 \rvert}{\lvert x - y \rvert} \le \varepsilon \, \frac{\lvert x \rvert + \lvert y \rvert}{\lvert x - y \rvert} . $$ {#eq:flp-cancel}
当$x$和$y$接近时，因子$(\lvert x \rvert + \lvert y \rvert)/\lvert x - y \rvert$很大。减法运算不会产生误差，但会保留$\hat{x}$和$\hat{y}$的绝对误差，而结果变得很小。

::: definition def:flp-cancellation (灾难性相消)
两个同号近似数$\hat{x}$和$\hat{y}$在$\lvert x - y \rvert \ll \lvert x \rvert + \lvert y \rvert$时相减，若$\hat{x}$和$\hat{y}$的误差比$x - y$大得多，则是**灾难性相消**。此时$\hat{x}$和$\hat{y}$的前导数字相同并抵消，剩下的数字大多是旧误差。
:::

::: lean def:flp-cancellation
:::

在该例中，$\operatorname{fl}(\cos x)$的误差为$3.9 \cdot 10^{-17}$，而$1 - \cos x \approx 7.2 \cdot 10^{-17}$，所以@eq:flp-cancel允许相对误差接近 1。

不是反例：若$x$和$y$是$F$中的精确数，则$\varepsilon = 0$，且由@lem:flp-sterbenz，当它们相差不超过 2 倍时差是精确的。这种良性相消不损失什么。但$1.000001 - 1$在约第十位出错，因为输入$1.000001$读入时已被舍入。

## 改写公式

相消是公式的性质，不是函数的性质。恒等式$1 - \cos x = 2 \sin^2(x/2)$给出
$$ \frac{1 - \cos x}{x^2} = \frac{2 \sin^2 (x/2)}{x^2} , $$ {#eq:flp-cos-stable}
右边只有乘积和商。@fig:flp-cancellation比较了两个公式。

::: figure fig:flp-cancellation {fig=c1-flp-cancellation width=0.9}
双精度下，对 400 个从$10^{-8.3}$到$10^{-0.5}$的$x$值（按十的幂取），计算$(1 - \cos x)/x^2$（点）和$2 \sin^2(x/2)/x^2$（强调色）的结果。第二个公式各处的相对误差都低于$8u$。第一个在$x = 10^{-4}$处损失约一半有效数字，在$x = 1.2 \cdot 10^{-8}$处给出$0.77$，在约$10^{-8}$以下给出$0$，此处$\cos x$舍入为$1$。
:::

标准情形下还有三种常见改写。对于较大的$x$，$\sqrt{x + 1} - \sqrt{x} = 1/(\sqrt{x + 1} + \sqrt{x})$。对于较小的$x$，Go 用`math.Expm1(x)`计算$e^{x} - 1$，用`math.Log1p(x)`计算$\log(1 + x)$，两者都能达到完整的相对精度。任何以$1 + x$表示的公式都做不到这一点，因为在调用$\log$之前，$x$中会在$1 + x$里丢掉的那些数字就已经丢失了。

## 求根公式

当$b^2 > 4ac$时，$ax^2 + bx + c$的根是$(-b \pm \sqrt{b^2 - 4ac})/(2a)$。当$b^2 \gg 4\lvert ac \rvert$时，一个符号会把两个相近的数相减：平方根的误差接近$u \lvert b \rvert$，小根约为$\lvert c/b \rvert$，所以它的相对误差可能约为$u b^2 / \lvert ac \rvert$。

对于$x^2 + 10^{8} x + 1$，小根是$-1.0000000000000001 \cdot 10^{-8}$，精确到17位数字。课本上的公式给出$-7.450580596923828 \cdot 10^{-9}$，错了25%。正确的做法是利用$b$的符号：
$$ q = -\frac{b + \operatorname{sign}(b) \sqrt{b^2 - 4ac}}{2} $$ {#eq:flp-q}
把两个同号的数相加，根为$x_1 = q/a$和$x_2 = c/q$，因为$x_1 x_2 = c/a$。

```go file=examples/C1/floating/cancel.go region=quadratic
d := math.Sqrt(b*b - 4*a*c)
q := -(b + math.Copysign(d, b)) / 2 // b and sign(b) d have one sign
if q == 0 {                         // b = 0 and c = 0: a double root 0
    return 0, 0
}
return q / a, c / q // x1 x2 = c/a gives the second root
```

::: proposition prop:flp-quadratic-stable (稳定的求根公式)
设$a$、$b \ne 0$和$c$为$F$的$b^2 > 4ac$，且计算出的判别式为$d(1 + \epsilon)$，具有$d = b^2 - 4ac$和$\lvert \epsilon \rvert \le \epsilon_d < 1$。在标准模型下，由@eq:flp-q计算出的根满足
$$ \hat{x}_i = x_i (1 + \rho_i) , \qquad \lvert \rho_i \rvert \le \frac{\epsilon_d}{2} + 3u + O(u^2 + \epsilon_d^2) , \quad i = 1, 2 . $$
:::

::: proof
计算出的平方根是$\sqrt{d (1 + \epsilon)} \, (1 + \delta_1) = \sqrt{d} \, (1 + \eta)$，其中$\lvert \eta \rvert \le \epsilon_d/2 + u + O(u^2 + \epsilon_d^2)$，因为$\sqrt{1 + \epsilon} = 1 + \epsilon/2 + O(\epsilon^2)$。数$b$和$\operatorname{sign}(b) \sqrt{d}$同号，所以@eq:flp-q中的和的大小为$\lvert b \rvert + \sqrt{d}$，而计算出的和是
$$ \bigl( \lvert b \rvert + \sqrt{d} (1 + \eta) \bigr)(1 + \delta_2) = \bigl( \lvert b \rvert + \sqrt{d} \bigr) \Bigl( 1 + \frac{\sqrt{d}}{\lvert b \rvert + \sqrt{d}} \, \eta \Bigr) (1 + \delta_2) $$
在符号上。该分数至多为1。除以2是精确的，因此$\hat{q} = q(1 + \rho)$，其中$\lvert \rho \rvert \le \epsilon_d/2 + 2u + O(u^2 + \epsilon_d^2)$。于是$\hat{x}_1 = (q/a)(1 + \rho)(1 + \delta_3)$和$\hat{x}_2 = (c/q)(1 + \delta_4)/(1 + \rho)$，两者的相对误差在一阶近似下至多为$\epsilon_d/2 + 3u$。
:::

::: lean prop:flp-quadratic-stable
:::

当$ac \le 0$时，判别式由两个非负项相加，且$\epsilon_d \le 2u + u^2$。当$0 < 4ac \le b^2/2$时，@eq:flp-cancel给出$\epsilon_d \le 4u$（一阶近似）。因此两根的相对误差至多约为$5u$。只有当$b^2 \approx 4ac$时，判别式才发生相消；这时两根接近重根，任何方法都会丢失精度（@sec:flp-conditioning）。@fig:flp-quadratic展示了$x^2 + bx + 1$的两种公式。

::: figure fig:flp-quadratic {fig=c1-flp-quadratic width=0.9}
双精度下$x^2 + bx + 1$的小根的相对误差，$b$从$10$到$10^{9}$，两轴均以10的幂表示。课本公式（点线）的误差按$b^2 u$增长（虚线），在$b = 10^{8}$附近达到1。稳定公式（带重音）（@eq:flp-q）始终低于$2u$。小于$10^{-17}$的误差画在$10^{-17}$处。
:::

下面的 Go 示例会打印出$b = 10^{8}$时课本公式和稳定公式给出的小根：

```text
-7.450580596923828e-09 -1e-08
```

## 方差

相消也会藏在看似无害的公式里。$x_1, \dots, x_n$以$m$为均值的样本方差是
$$ s^2 = \frac{1}{n - 1} \sum_{i = 1}^{n} (x_i - m)^2 = \frac{1}{n - 1} \Bigl( \sum_{i = 1}^{n} x_i^2 - n m^2 \Bigr) . $$ {#eq:flp-variance}
第二种形式需要遍历一遍数据，但会相减两个大数：

```go file=examples/C1/floating/cancel.go region=variance-one-pass
s, q := 0.0, 0.0 // the sums of x_i and of x_i^2
for _, xi := range x {
    s += xi
    q += float64(xi * xi)
}
n := float64(len(x))
m := s / n
return (q - float64(n*m*m)) / (n - 1) // two large numbers, nearly equal
```

两遍形式先减去均值，再把小差的平方相加，因此误差也小。

```go file=examples/C1/floating/cancel.go region=variance-two-pass
n := float64(len(x))
m := SumRecursive(x) / n
q := 0.0
for _, xi := range x {
    d := xi - m // small numbers, computed with a small error
    q += float64(d * d)
}
return q / (n - 1)
```

对于数据 $c + 4$、$c + 7$、$c + 13$、$c + 16$，方差为 $30$。该Go程序打印了对 $c = 10^{8}$ 和 $c = 10^{9}$ 的单次遍历值和两次遍历值：

```text
29.333333333333332 30
-170.66666666666666 30
```

对于$c = 10^{9}$，平方和接近$4 \cdot 10^{18}$，其中差距为$512$，大于应保留的差值$90$。单次遍历公式是针对一个好问题的糟糕算法。

::: pitfall pit:flp-hidden-cancel
不要只找减号。符号不同的项相加也会相消，例如$x = 20$时的级数$e^{-x} = \sum_k (-x)^k / k!$。它的各项达到$4.3 \cdot 10^{7}$，所以求和会带有接近$10^{-8}$的误差，而$e^{-20} \approx 2.1 \cdot 10^{-9}$。改算$1/e^{20}$。
:::

::: check chk:flp-cancellation
1. 对较大的$x > 0$改写$\sqrt{x^2 + 1} - x$，使它不相消。
2. 求 @eq:flp-cancel 对于 $x = 1$ 和 $y = \cos 10^{-4}$ 的因式 $(\lvert x \rvert + \lvert y \rvert)/\lvert x - y \rvert$。
3. 当$b$取哪个符号时，课本公式会丢掉根$(-b + \sqrt{b^2 - 4ac})/(2a)$？
:::
