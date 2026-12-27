---
title: 抓取 e
---

数值$a_n$在增大。它们会像$2^n$那样无限增大，还是始终小于某个数？为了回答这个问题，我们再构造第二行，让它从上方降下来。

## 从上方降下来的一行

设
$$ b_n = \left(1 + \frac1n\right)^{n+1} = a_n \cdot \left(1 + \frac1n\right). $$
所以$b_n$是同样的增长再多一步，并且对每个$n$都有$b_n > a_n$。前几个值是$b_1 = 4$、$b_2 = 3.375$、$b_3 \approx 3.160$和$b_5 = 1.2^6 \approx 2.986$。

::: proposition prop:enum-fall (从上方降下来的这一行)
对每个整数$n \ge 2$，都有$b_{n-1} > b_n$。
:::

::: proof
我们要证明$\frac{b_{n-1}}{b_n} > 1$。像证明@prop:enum-rise那样，
$$ \frac{b_{n-1}}{b_n} = \frac{\left(\frac{n}{n-1}\right)^n}{\left(\frac{n+1}{n}\right)^{n+1}} = \left(\frac{n^2}{n^2 - 1}\right)^n \cdot \frac{n}{n+1} = \left(1 + \frac{1}{n^2 - 1}\right)^n \cdot \frac{n}{n+1}. $$
由伯努利不等式，$\left(1 + \frac{1}{n^2 - 1}\right)^n \ge 1 + \frac{n}{n^2 - 1}$。由于$n^2 - 1 < n^2$，我们有$\frac{n}{n^2 - 1} > \frac{n}{n^2} = \frac1n$。所以
$$ \frac{b_{n-1}}{b_n} > \left(1 + \frac1n\right) \cdot \frac{n}{n+1} = \frac{n+1}{n} \cdot \frac{n}{n+1} = 1. $$
:::

## 两条线相交

现在我们有一个上升的行和一个下降的行，且每个$a_n$都在相应的$b_n$之下。还有更进一步的结论：每个$a$都在每个$b$之下。

::: proposition prop:enum-between (每个 a 都小于每个 b)
对所有整数$m, n \ge 1$，$a_m < b_n$。特别地，$2 \le a_m < 3$对每一个$m$成立。
:::

::: proof
设$k$为$m$和$n$中的较大者。第$a$行上升，第$b$行下降，因此$a_m \le a_k < b_k \le b_n$。对于第二个命题，$a_1 = 2$且该行上升，所以$a_m \ge 2$。取$n = 5$：$a_m < b_5 = 1.2^6 = 2.985\,984 < 3$。
:::

两行之间的差距变小。由于$b_n = a_n \left(1 + \frac1n\right)$，
$$ b_n - a_n = \frac{a_n}{n} < \frac3n. $$
对于$n = 1000$，差距小于$0.003$，对于$n = 10^6$，差距小于$0.000\,003$。

所以这些区间$[a_n, b_n]$一个套在一个里面：每一个区间的起点比前一个高，终点比前一个低。它们的宽度小于任意正数（@fig:enum-nested）。这是第三章中所说的挤压情形，实数的完备性（@rem:rexp-complete）保证了所有这些区间中恰好包含一个数。

::: figure fig:enum-nested {fig=s18-enum-nested width=0.9}
$[a_n, b_n]$与$n = 1, 2, 3, 5, 10, 30$及100的区间，各自在一条数轴上，一条在另一条之下。每个区间都位于上方的区间之内，虚线在$2.718\ldots$处穿过所有这些区间。
:::

::: definition def:enum-e (数 e)
**数 e** 是所有区间 $\left[\left(1 + \frac1n\right)^n, \left(1 + \frac1n\right)^{n+1}\right]$（其中 $n = 1, 2, 3, \dots$）中唯一的实数。保留十位小数，
$$ e = 2.718\,281\,828\,4\ldots $$
:::

数字$e$是每年利率为 100% 时，利息加得越来越频繁，一枚硬币最终趋近的金额。对于每个$n$，都有$a_n < e < b_n$，因此$a_n$和$b_n$都能给出$e$，误差在$\frac3n$以内。@fig:enum-rows展示这两行逐渐逼近$e$的过程。

::: figure fig:enum-rows {fig=s18-enum-rows width=0.85}
下方的点$(n, a_n)$和上方的点$(n, b_n)$，对应$n = 1, \dots, 20$。下面一行上升，上面一行下降。两行都接近虚线$y = e$，但都没有越过它。
:::

::: example ex:enum-decimals (n 至少要多大？)
$n$必须多大，才能使$a_n$给出$e$的前两位小数？

我们希望$e - a_n < 0.005$。由于$e - a_n < b_n - a_n < \frac3n$，取$n = 600$就可以，因为$\frac{3}{600} = 0.005$。事实上$a_{600} \approx 2.7160$且$b_{600} \approx 2.7205$，所以$e$介于它们之间，并以$2.7$开头。各行逐渐逼近：每多一位小数，所需份数大约是原来的十倍。@sec:enum-series给出了一种更快的方法。
:::

::: pitfall pit:enum-not-fraction
"$e$约等于$2.718$，所以$e = \frac{2718}{1000}$。"没有任何分数等于$e$。和$\sqrt{2}$、$\pi$一样，数$e$是无理数：它的小数永远不结束，也不循环。欧拉在 1737 年证明了这一点。像$2.718$这样的小数只是近似值。
:::

::: check chk:enum-limit
1. 计算$b_4 = \left(\frac54\right)^5$到小数点后三位。这个结果告诉你关于$e$的什么信息？
2. 数值为$a_{10} \approx 2.594$和$b_{10} \approx 2.853$。给出一个宽度小于$0.3$且包含$e$的区间。
3. 为什么$e$不能等于$2.7$？取$n$的一个值，利用$a_n$和$b_n$说明。
4. 利用$b_n - a_n < \frac3n$，求一个$n$，使$a_n$与$b_n$之差小于$0.0001$。
:::
