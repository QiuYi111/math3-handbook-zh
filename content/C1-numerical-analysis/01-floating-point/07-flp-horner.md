---
title: 求多项式的值
---

用二项式定理展开 $(x - 2)^9$：
$$ p(x) = x^9 - 18 x^8 + 144 x^7 - 672 x^6 + 2016 x^5 - 4032 x^4 + 5376 x^3 - 4608 x^2 + 2304 x - 512 . $$
系数被精确存储。在$x = 2.01$处，双精度给出$-3.752 \cdot 10^{-12}$，而真实值是$10^{-18}$。本节用已知最好的方法计算多项式，解释为什么结果仍然错误，并让程序告诉我们这一点。

## 霍纳法

多项式$p(x) = a_0 + a_1 x + \dots + a_n x^n$的系数可以嵌套为
$$ p(x) = a_0 + x \Bigl( a_1 + x \bigl( a_2 + \dots + x (a_{n - 1} + x a_n) \cdots \bigr) \Bigr) . $$ {#eq:flp-nested}

::: definition def:flp-horner (霍纳法)
**霍纳法**通过递推关系计算$p(x) = \sum_{i = 0}^{n} a_i x^{i}$的值
$$ q_n = a_n , \qquad q_i = x \, q_{i + 1} + a_i \quad (i = n - 1, \dots, 0) , $$ {#eq:flp-horner}
并返回 $q_0 = p(x)$。
:::

::: lean def:flp-horner
:::

它需要$n$次乘法和$n$次加法，而使用累乘幂$x^{i}$逐项求和需要$2n$次乘法。奥斯特洛夫斯基（A. Ostrowski）在1954年证明了，对$n \le 4$的情形，潘（V. Pan）在1966年证明了，对每个$n$的情形：任何只用加法和乘法的算法，对每个多项式都至少需要$n$次乘法 [@knuth1997, 第4.6.4节]。

::: example ex:flp-horner-hand (手工使用霍纳法)
取$p(x) = 2x^3 - 6x^2 + 2x - 1$，在$x = 3$处求值。于是$q_3 = 2$、$q_2 = 3 \cdot 2 - 6 = 0$、$q_1 = 3 \cdot 0 + 2 = 2$、$q_0 = 3 \cdot 2 - 1 = 5$，因此$p(3) = 5$。数字$2, 0, 2$给出商式：$p(x) = (x - 3)(2x^2 + 2) + 5$。这就是综合除法，第2章用它来降低多项式的次数，除去一个根。
:::

反例：形式$(x - 2)^9$不是霍纳法。在$x = 2$附近，减法$x - 2$由@lem:flp-sterbenz精确完成，因此该形式的相对误差至多为$\gamma_8$。展开形式描述同一个函数，但效果更差，就像威尔金森多项式的系数那样。

## 霍纳法的逆向误差

::: theorem thm:flp-horner-backward (霍纳法是逆向稳定的)
设$a_0, \dots, a_n$和$x$是$F$在$2nu < 1$下的数值，设$\hat{q}_0$是$p(x)$在标准模型下由@eq:flp-horner计算出的值。则
$$ \hat{q}_0 = \sum_{i = 0}^{n} a_i (1 + \theta_i) x^{i} , \qquad \lvert \theta_i \rvert \le \gamma_{2n} , $$ {#eq:flp-horner-backward}
于是
$$ \lvert \hat{q}_0 - p(x) \rvert \le \gamma_{2n} \sum_{i = 0}^{n} \lvert a_i \rvert \lvert x \rvert^{i} . $$ {#eq:flp-horner-forward}
:::

::: proof
每一步有两次舍入：$\hat{q}_i = \bigl( x \hat{q}_{i + 1} (1 + \epsilon_i) + a_i \bigr)(1 + \delta_i)$与$\lvert \epsilon_i \rvert, \lvert \delta_i \rvert \le u$，以及$\hat{q}_n = a_n$。把递推关系从$i = n - 1$展开到$0$：
$$ \hat{q}_0 = \sum_{i = 0}^{n - 1} a_i x^{i} (1 + \delta_i) \prod_{j = 0}^{i - 1} (1 + \epsilon_j)(1 + \delta_j) + a_n x^{n} \prod_{j = 0}^{n - 1} (1 + \epsilon_j)(1 + \delta_j) . $$
系数$a_i$（其中$i < n$）带有$2i + 1 \le 2n - 1$个因子，而$a_n$带有$2n$个因子。由@lem:nla-gamma可知，每个乘积等于$1 + \theta_i$，其中$\lvert \theta_i \rvert \le \gamma_{2n}$。由三角不等式得到前向界。
:::

::: lean thm:flp-horner-backward
:::

因此，如果系数变化不超过$\gamma_{2n}$，或者在使用融合乘加时变化不超过$\gamma_n$，计算出的值就是精确的。在系数发生相对变化时，$p(x)$的条件数是
$$ \operatorname{cond}(p, x) = \frac{\sum_{i = 0}^{n} \lvert a_i x^{i} \rvert}{\lvert p(x) \rvert} , $$ {#eq:flp-cond-poly}
而@eq:flp-horner-forward正是@thm:flp-forward-backward的规则：相对误差至多为$\gamma_{2n} \operatorname{cond}(p, x)$。对于$(x - 2)^9$，符号交替，因此两端的和之差为$(x + 2)^9$和$\operatorname{cond}(p, 2.01) = 401^9 \approx 2.7 \cdot 10^{23}$。即使乘以$u$倍，也只有$3 \cdot 10^{7}$，所以没有一位数字可信。

## 运行中的误差界

界@eq:flp-horner-forward在程序运行前就已成立，而且往往比实际误差悲观约$n$倍。运行中的误差界利用计算过程中出现的数值一并算出 [@higham2002, 第5.1节]。根据模型的第二种形式，$t_i = \operatorname{fl}(x \hat{q}_{i + 1})$满足$t_i (1 + \epsilon_i) = x \hat{q}_{i + 1}$和$\hat{q}_i (1 + \delta_i) = t_i + a_i$。因此
$$ \hat{q}_i = x \hat{q}_{i + 1} + a_i + f_i , \qquad f_i = -\epsilon_i t_i - \delta_i \hat{q}_i , \qquad \lvert f_i \rvert \le u \bigl( \lvert t_i \rvert + \lvert \hat{q}_i \rvert \bigr) . $$
误差$e_i = \hat{q}_i - q_i$满足$e_n = 0$和$e_i = x e_{i + 1} + f_i$，因此$e_0 = \sum_{i = 0}^{n - 1} x^{i} f_i$。在忽略高阶项（一阶近似）时，代入$\lvert t_i \rvert \le \lvert x \rvert \lvert \hat{q}_{i + 1} \rvert$得到
$$ \lvert \hat{q}_0 - p(x) \rvert \le u \Bigl( 2 \sum_{i = 0}^{n} \lvert \hat{q}_i \rvert \lvert x \rvert^{i} - \lvert \hat{q}_0 \rvert - \lvert \hat{q}_n \rvert \lvert x \rvert^{n} \Bigr) . $$ {#eq:flp-running}
这个和本身也用霍纳递推计算，$\mu_n = \lvert \hat{q}_n \rvert / 2$和$\mu_i = \lvert x \rvert \mu_{i + 1} + \lvert \hat{q}_i \rvert$。于是$2 \mu_0 - \lvert \hat{q}_0 \rvert$就是@eq:flp-running中的括号部分。

::: algorithm alg:flp-horner-running (霍纳法并带有运行误差界)
1. $q \leftarrow a_n$, $\mu \leftarrow \lvert q \rvert / 2$
2. 对于$i = n - 1, \dots, 0$
3. | $q \leftarrow x q + a_i$
4. | $\mu \leftarrow \lvert x \rvert \mu + \lvert q \rvert$
5. 返回$q$和上界$u (2 \mu - \lvert q \rvert)$
:::

该界忽略了量级为$u^2$的项，比如$\mu$中的舍入误差，并且使计算量加倍。在Go中：

```go file=examples/C1/floating/horner.go region=horner
n := len(a) - 1
p = a[n]
mu := math.Abs(p) / 2
for i := n - 1; i >= 0; i-- {
    p = float64(p*x) + a[i] // float64(): no fused multiply-add
    mu = mu*math.Abs(x) + math.Abs(p)
}
bound = U * (2*mu - math.Abs(p))
return p, bound
```

转换`float64(p*x)`阻止Go融合乘积和加法，所以每个处理器上得到的数字都相同。对于$(x - 2)^9$在$x = 2.01$处，Go示例会打印计算值、运行误差界和真实值：

```text
-3.752e-12 2.971e-11 1.000e-18
```

数值错了，但程序知道这一点：误差界大于数值。先验误差界是$\gamma_{18} \, 4.01^9 \approx 5.4 \cdot 10^{-10}$，比它大十八倍。@fig:flp-horner显示许多点都接近$2$。

::: figure fig:flp-horner {fig=c1-flp-horner width=0.9}
用霍纳法在双精度下计算$(x - 2)^9$的展开形式，取$[1.92, 2.08]$（点）中的8000个点，单位为$10^{-10}$。真实曲线以斜体显示，位于两条细线之间；这两条线是运行误差界（@alg:flp-horner-running）的正负值，且每个计算值都落在它们之间。
:::

在多重根附近，数值中的噪声大小约为$u \sum \lvert a_i x^{i} \rvert$。第2章把这种噪声看作牛顿法精度的极限，并用运行误差界来判断何时停止。

::: pitfall pit:flp-power-form
如果你知道多项式有更好的表示形式，就不要用单项式系数来存储它。应保留因式分解形式，或使用第3章和第4章中的基底，它们在区间上条件数较小。
:::

::: check chk:flp-horner
1. 用霍纳法求$p(x) = x^3 - 2x + 5$在$x = -2$处的值，并求$p$除以$x + 2$的商。
2. 一个次数为 $n$ 的多项式，@eq:flp-horner 会进行多少次舍入？
3. 求 $\operatorname{cond}(p, x)$ 除以 @eq:flp-cond-poly 得到 $p(x) = 1 + x + x^2$ 在 $x = 1$ 处的值，并解释该值。
:::
