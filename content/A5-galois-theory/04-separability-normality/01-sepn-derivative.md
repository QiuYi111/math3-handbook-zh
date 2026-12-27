---
title: 多重根与导数
---

在N1中，$x^n$的导数是$nx^{n-1}$，这是通过差商的极限求得的。对多项式而言，结果是关于系数的公式，而这个公式在任何域上都有意义。我们就把它作为定义。

## 形式导数

::: definition def:sepn-formal-derivative (形式导数)
设$K$是域，且$f = a_0 + a_1x + a_2x^2 + \dots + a_nx^n \in K[x]$。则$f$的**形式导数**是
$$ f' = a_1 + 2a_2x + 3a_3x^2 + \dots + na_nx^{n-1} \in K[x] . $$
这里$ia_i$表示$a_i + \dots + a_i$与$i$项的乘积，即$a_i$与$i \cdot 1$的$K$元素的乘积。
:::

::: lean def:sepn-formal-derivative
:::

在$\mathbb{R}$上，N1的导数由幂函数法则和线性性质得出。A4章第6节采用了相同的定义，并写出$Df$（@lem:irrt-squarefree）。形式导数无需极限，因此在$\mathbb{F}_p$上成立，因为在该处极限无意义。

::: proposition prop:sepn-derivative-rules (形式导数的规则)
设 $f, g \in K[x]$、$c \in K$ 和 $n \geq 1$。则

1. $(f + g)' = f' + g'$ 和 $(cf)' = cf'$；
2. $(fg)' = f'g + fg'$;
3. $(f^n)' = nf^{n-1}f'$;
4. 当$f$是常数时，$f' = 0$。
:::

::: proof
第1部分和第4部分由定义逐项比较系数得出。把$g$固定，两边关于$f$是线性的；把$f$固定，两边关于$g$是线性的。所以只需对$f = x^i$和$g = x^j$验证第2部分。左边是$(i + j)x^{i+j-1}$，右边是$ix^{i-1}x^j + x^ijx^{j-1}$，两者相同。第3部分由第2部分关于$n$归纳得到：$(f^{n+1})' = (f^n)'f + f^nf' = nf^{n-1}f'f + f^nf' = (n + 1)f^nf'$。
:::

::: lean prop:sepn-derivative-rules
:::

微积分中的一些规则仍然成立，另一些则不成立。在特征0时，$f'$的次数是$\deg f - 1$，因为首项系数$na_n$不为0。在特征$p$时，因子$n$可能消失。

::: pitfall pit:sepn-derivative-zero (一个非常数的多项式，其导数为0)
在$\mathbb{F}_p$上，$x^p$的导数是$px^{p-1} = 0$。所以$f' = 0$不能推出$f$是常数。在$\mathbb{F}_5$上，多项式$x^5 + x + 1$的导数是1，次数下降了4。在$\mathbb{F}_3$上，多项式$2x^6 + x^3 + 1$的导数是$12x^5 + 3x^2 = 0$。以“$f' = 0$，所以$f$是常数”结尾的微积分论证在这里不成立。
:::

## 多重根

设$f \in K[x]$非零，$L$是$K$的扩张，$\alpha \in L$是$f$的根。由因式定理，在$L[x]$中$x - \alpha$整除$f$。使$(x - \alpha)^m \mid f$成立的最大$m$就是$\alpha$的重数，与S17相同。重数至少为2的根称为**重根**，重数为1的根称为单根。于是$f = (x - \alpha)^mg$，其中$g \in L[x]$，且$g(\alpha) \neq 0$。

::: theorem thm:sepn-multiple-root (多重根与导数)
设$f \in K[x]$不为零。

1. 在扩张 $L$ 中，$\alpha$ 是 $f$ 的一个重根，当且仅当 $f'(\alpha) = 0$。
2. 首一的最大公因式$d = \gcd(f, f')$，无论是在$K[x]$中计算，还是在$L[x]$中计算，对$K$的每个扩张$L$都相同。
3. $f$在$K$的某个扩张中有重根，当且仅当$d \neq 1$。这时$f$的重根就是$d$的根。
4. 如果$K$的特征为0，那么$f$的重数为$m$的根，是$f'$的重数为$m - 1$的根。
:::

::: proof
1. 用$g(\alpha) \neq 0$写出$f = (x - \alpha)^mg$。由@prop:sepn-derivative-rules，
$$ f' = m(x - \alpha)^{m-1}g + (x - \alpha)^mg' = (x - \alpha)^{m-1}\bigl(mg + (x - \alpha)g'\bigr) . $$
如果$m = 1$，那么$f'(\alpha) = g(\alpha) \neq 0$。如果$m \geq 2$，因子$(x - \alpha)^{m-1}$给出$f'(\alpha) = 0$。

2. 欧几里得算法（@thm:pdiv-euclid）做带余除法。在$K[x]$中做除法，在$L[x]$中得到相同的商和余式，因为余式是唯一的。所以该算法在$K[x]$中与在$L[x]$中步骤相同，最后得到同一个首一最大公因式。

3. 由@thm:splf-existence可知，在某个扩张$L$中，$f$分解。若$\alpha$在某个扩张中是重根，则$x - \alpha$整除$f$和$f'$（由第1部分可知），因此它也整除$d$和$d \neq 1$。若$d \neq 1$，则$d$整除$f$，故$d$在$L$上分解（@prop:splf-split-factors）。$d$的每一个根都是$f$和$f'$的根，因而由第1部分知其为重根。同样的论证表明，重根恰好是$d$的根。

4. 在$f'$的公式中，第二个因子在$\alpha$处的值是$m\,g(\alpha)$。在特征0时这个值不为0。所以$(x - \alpha)^{m-1}$整除$f'$，而$(x - \alpha)^m$不整除。
:::

::: lean thm:sepn-multiple-root
:::

第2部分是使这个定理有用的原因。要判断$f$是否有重根，我们从不离开$K[x]$：对$f$和$f'$做欧几里得算法，不用求出根就能回答这个问题。

::: example ex:sepn-gcd (五次方程的重根)
设 $f = x^5 - x^4 - 2x^3 + 2x^2 + x - 1$，则 $f' = 5x^4 - 4x^3 - 6x^2 + 4x + 1$。相除得
$$ f = \Bigl(\tfrac15x - \tfrac{1}{25}\Bigr)f' - \tfrac{24}{25}(x^3 - x^2 - x + 1) , $$
下一次除法的余数为0，因为$f' = (5x + 1)(x^3 - x^2 - x + 1)$。所以$\gcd(f, f') = x^3 - x^2 - x + 1 = (x - 1)^2(x + 1)$。$f$的重根是1和$-1$。由第4部分，它们的重数分别是3和2，并且确实有$f = (x - 1)^3(x + 1)^2$。@fig:sepn-gcd显示了过程中各步的次数。
:::

::: figure fig:sepn-gcd {fig=a5-sepn-gcd width=0.95}
对$f$和$f'$做欧几里得算法，画成高度为次数的条形图。左：对$f = (x - 1)^3(x + 1)^2$，次数是5、4、3，阴影的余式$r_1$次数为3，是最大公因式$(x - 1)^2(x + 1)$的倍数。右：对$f = x^3 - 2$，次数是3、2、0。最后一个非零余式是常数，所以最大公因式是1，根互不相同。
:::

在图的右侧，$x^3 - 2$和$3x^2$的最大公因式是1。所以$\mathbb{C}$中2的三个立方根互不相同，这一点我们已经从$\sqrt[3]{2}$、$\omega\sqrt[3]{2}$和$\omega^2\sqrt[3]{2}$得知。在特征为3的域上答案会改变：在那里$f' = 3x^2 = 0$，并且$\gcd(f, 0) = f$。

::: check chk:sepn-derivative
1. 计算$x^7 + 3x^3 + x$在$\mathbb{F}_7$上和在$\mathbb{F}_3$上的形式导数。
2. 使用与导数的最大公因式，判断$x^3 - 3x - 2$在$\mathbb{Q}$上是否有重根。
3. 在$\mathbb{F}_2$上，多项式$x^2 + 1$等于$(x + 1)^2$。它的导数是什么？@thm:sepn-multiple-root的第1部分在根1处说了什么？
:::
