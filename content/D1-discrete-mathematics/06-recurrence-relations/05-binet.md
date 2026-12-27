---
title: 比奈公式与黄金比例
---

斐波那契递推式$F_n = F_{n-1} + F_{n-2}$的特征多项式是$x^2 - x - 1$。由求根公式，它的根为$(1 \pm \sqrt{5})/2$。较大的那个根有专门的名称。

## 黄金比

::: definition def:golden-ratio (黄金比)
**黄金比**是数$\phi = \frac{1 + \sqrt{5}}{2} \approx 1.618$。用$\psi = \frac{1 - \sqrt{5}}{2} \approx -0.618$表示$x^2 - x - 1$的另一个根。
:::

::: lean def:golden-ratio
:::

$x^2 - x - 1$的两个根之和为1，积为$-1$，所以
$$ \phi^2 = \phi + 1 , \qquad \psi^2 = \psi + 1 , \qquad \phi + \psi = 1 , \qquad \phi \psi = -1 , \qquad \phi - \psi = \sqrt{5} . $$ {#eq:rec-phi-facts}
特别地，$\psi = -1/\phi$，所以$\lvert \psi \rvert < 1$。这个名字来自几何学。边长为$\phi$和1的矩形形状特殊。切去一个边长为1的正方形，剩下的是边长为1和$\phi - 1 = 1/\phi$的矩形，它与原矩形形状相同。@fig:rec-spiral展示了由边长等于斐波那契数的正方形拼成的矩形，它们的形状接近这个矩形。

::: figure fig:rec-spiral {fig=d1-golden-spiral width=0.7}
边长为1、1、2、3、5、8和13的正方形拼成一个21×13的矩形。每个正方形都接在由前面的正方形拼成的矩形的长边上，每个正方形内画一段四分之一圆弧，连成一条螺线。放好$k$个正方形后，矩形的边长为$F_k$和$F_{k+1}$。
:::

## 比奈公式

::: theorem thm:binet (比奈公式)
对于每一个$n \ge 0$，
$$ F_n = \frac{\phi^n - \psi^n}{\sqrt{5}} . $$ {#eq:rec-binet}
:::

::: proof
$\phi$和$\psi$是$x^2 - x - 1$的两个不同根。由@thm:distinct-roots-solution知，$F_n = b_1 \phi^n + b_2 \psi^n$对某些数$b_1$和$b_2$成立。初始值给出$b_1 + b_2 = F_0 = 0$和$b_1 \phi + b_2 \psi = F_1 = 1$。因此$b_2 = -b_1$和$b_1 (\phi - \psi) = 1$，即$b_1 = 1/\sqrt{5}$。
:::

::: lean thm:binet
:::

F1 第七章用强归纳法证明了同一个公式（@exr:ind-binet），但该证明需要先假定公式成立。在这里，公式是通过方法推导出来的。这是一个奇特的公式：右边含有√5的平方根，但对每一个$n$，其值都是整数。第二项很小，因此可以得到一个更简洁的公式。

::: proposition prop:rec-fib-nearest (最接近的整数)
对于每一个$n \ge 0$，$F_n$是接近$\phi^n / \sqrt{5}$的整数。
:::

::: proof
由@eq:rec-binet，$F_n - \phi^n/\sqrt{5} = -\psi^n/\sqrt{5}$。由于$\lvert \psi \rvert < 1$和$\sqrt{5} > 2$，此差的绝对值小于$\frac12$。
:::

::: lean prop:rec-fib-nearest
:::

所以，$F_n$像$\phi$的幂那样增长，每一步约乘以1.618，如@fig:rec-growth所示。写成十进制，$F_n$约有$n \log_{10} \phi \approx 0.209 n$位数字：$F_{100} = 354224848179261915075$有21位数字。相邻两项的商接近$\phi$，如@fig:rec-ratio所示。

::: proposition prop:rec-fib-ratio (相邻两项的商)
对每一个$n \ge 0$，$F_{n+1} - \phi F_n = \psi^n$。所以对$n \ge 1$，
$$ \frac{F_{n+1}}{F_n} - \phi = \frac{\psi^n}{F_n} , $$
它对奇数$n$为负，对偶数$n$为正，且绝对值小于$0.62^n$。
:::

::: proof
由@eq:rec-binet，$\sqrt{5} (F_{n+1} - \phi F_n) = \phi^{n+1} - \psi^{n+1} - \phi^{n+1} + \phi \psi^n = \psi^n (\phi - \psi) = \sqrt{5} \, \psi^n$。两边除以$F_n \ge 1$。其符号取决于$\psi^n$的符号，且$\lvert \psi \rvert < 0.62$。
:::

::: lean prop:rec-fib-ratio
:::

::: figure fig:rec-ratio {fig=d1-fibonacci-ratio width=0.85}
商$F_{n+1}/F_n$在$n = 1$到12时的值。当$n$为奇数时，这些点在数值为$\phi$的虚线下方；当$n$为偶数时，在上方。从$n = 9$起，它们与$\phi$的差小于0.001。
:::

差值$\psi^n / F_n$每一步约缩小为原来的1/$\phi^2 \approx 2.6$。所以商$F_{n+1}/F_n$可以任意接近$\phi$，N1会称它们趋近于$\phi$。

## 快速倍增法

对于很大的$n$，比如$n = 10^6$，如何计算$F_n$？F1（@alg:fib-iter）的循环要做$n$次加法。@prop:rec-fib-nearest看起来更快，但它需要把$\phi$算到约$0.209n$位，而浮点数只有约16位精度。第三种方法能从$F_k$直接跳到$F_{2k}$。

::: proposition prop:rec-doubling (倍角公式)
对每一个$m \ge 1$和$n \ge 0$，都有$F_{m+n} = F_m F_{n+1} + F_{m-1} F_n$。特别地，对每一个$k \ge 0$，
$$ F_{2k} = F_k (2F_{k+1} - F_k) , \qquad F_{2k+1} = F_k^2 + F_{k+1}^2 . $$
:::

::: proof
固定$m \ge 1$，对$n$作强归纳。当$n = 0$时，右边是$F_m \cdot 1 + F_{m-1} \cdot 0 = F_m$；当$n = 1$时，右边是$F_m + F_{m-1} = F_{m+1}$。若公式对$n$和$n + 1$成立，把两式相加：左边得到$F_{m+n} + F_{m+n+1} = F_{m+n+2}$，右边得到$F_m F_{n+3} + F_{m-1} F_{n+2}$。这就是$n + 2$时的公式。

对于$m = n = k \ge 1$，公式给出$F_{2k} = F_k F_{k+1} + F_{k-1} F_k = F_k (F_{k+1} + F_{k-1})$和$F_{k-1} = F_{k+1} - F_k$。对于$m = k + 1$和$n = k$，它给出$F_{2k+1} = F_{k+1}^2 + F_k^2$。两者也适用于$k = 0$，因为$F_0 = 0$和$F_1 = 1$。
:::

::: lean prop:rec-doubling
:::

倍角公式把数对$(F_k, F_{k+1})$变为$(F_{2k}, F_{2k+1})$，再做一次加法就得到$(F_{2k+1}, F_{2k+2})$。把$n$写成二进制，从左向右读各位。设$k$是已读各位所表示的整数，则下一个二进制位$\beta$把$k$变成$2k + \beta$。

::: algorithm alg:fast-doubling (快速倍增法)
1. 给定$n \in \mathbb{N}$，其二进制表示为$\beta_{\ell-1} \dots \beta_1 \beta_0$
2. 设 $(a, b) = (0, 1)$
3. $i$从$\ell - 1$递减到0
4. | 设$(c, d) = \bigl( a(2b - a), \; a^2 + b^2 \bigr)$
5. | 如果 $\beta_i = 1$ 则设 $(a, b) = (d, c + d)$，否则设 $(a, b) = (c, d)$
6. 返回 $a$
:::

::: lean alg:fast-doubling
:::

每轮开始时，$(a, b) = (F_k, F_{k+1})$，其中$k$是目前已读各位所表示的整数；开始时$k = 0$。由@prop:rec-doubling，该轮结束时$(a, b) = (F_{2k+\beta_i}, F_{2k+\beta_i+1})$，这就是下一轮$k$的不变量。最后一轮后$k = n$。循环执行$\ell \approx \log_2 n$次，每次只需几次乘法。在Go语言中，使用`math/big`包的大整数：

```go file=examples/D1/fibonacci/fibonacci.go region=doubling
a, b := big.NewInt(0), big.NewInt(1) // a = F_k and b = F_{k+1}, for k = 0
for i := bits.Len(uint(n)) - 1; i >= 0; i-- {
    t := new(big.Int).Lsh(b, 1)
    t.Sub(t, a)
    c := new(big.Int).Mul(a, t) // F_{2k} = F_k (2 F_{k+1} - F_k)
    d := new(big.Int).Mul(a, a)
    d.Add(d, new(big.Int).Mul(b, b)) // F_{2k+1} = F_k^2 + F_{k+1}^2
    if n>>i&1 == 1 {
        c.Add(c, d) // F_{2k+2} = F_{2k} + F_{2k+1}
        c, d = d, c // now k becomes 2k + 1
    }
    a, b = c, d // k is now 2k or 2k + 1: the bits of n read so far
}
return a
```

`examples/D1/fibonacci`的测试把快速倍增法与$n \le 2000$的循环方法作比较，并验证$n \le 300$的卡西尼恒等式。测试还计算$\phi^n/\sqrt{5}$在`float64`中的值，按@prop:rec-fib-nearest的方法四舍五入，然后找出第一个使结果出错的$n$。包中的示例先打印$F_{100}$以及$F_{300}$的位数，再打印该$n$的真值$F_n$与舍入后的值，最后打印一段@exr:rec-pisano的说明：

```text
354224848179261915075 208
76 3416454622906707 3416454622906706
60
```

因此浮点公式首次在$n = 76$处失效，此时$F_{76}$有16位数字。`float64`保存53位，约合16位十进制数字，而$\phi$存储值的微小误差会随幂次增大而放大。公式本身是精确的，但计算机无法精确算出它。

::: check chk:rec-binet
1. 用@eq:rec-phi-facts计算$\phi^3$和$\phi^4$，并把结果写成$a + b\phi$的形式，其中$a$和$b$是整数。
2. 用@prop:rec-fib-nearest和$\phi^{10} \approx 122.99$求$F_{10}$。
3. 利用$F_5 = 5$和$F_6 = 8$，按倍增公式计算$F_{10}$、$F_{11}$、$F_{20}$和$F_{21}$。
:::
