---
title: 梯形法则与辛普森法则
---

大多数积分没有公式。黎曼和（@def:riemann-integral）由有限个$f$的值得出一个数值，但收敛速度很慢。对于$\int_1^2 dx/x = \ln 2$，用$n$等分的左黎曼和的误差为$2.5 \cdot 10^{-3}$（对$n = 100$），为$2.5 \cdot 10^{-4}$（对$n = 1000$）：多一位数字需要十倍的数值。

本节将$[a, b]$等分为$n$个宽度相等的面板$h = (b - a)/n$，节点为$x_k = a + kh$，对应值为$f_k = f(x_k)$（针对$k = 0, \ldots, n$）。

::: definition def:trapezoidal-rule (梯形法则)
用$n$个区间时的**梯形法则**为
$$ T_n(f) = h \Bigl( \frac{f_0}{2} + f_1 + f_2 + \cdots + f_{n-1} + \frac{f_n}{2} \Bigr) . $$ {#eq:num-trapezoid}
:::

在每个区间上，法则用一条弦代替$f$，弦下的面积即为梯形面积$h(f_{k-1} + f_k)/2$。对于$f(x) = 1/x$在$[1, 2]$上，
$$ T_2 = \frac12 \Bigl( \frac12 + \frac23 + \frac14 \Bigr) = \frac{17}{24} = 0.70833 , \qquad T_4 = \frac{1171}{1680} = 0.69702 , $$
且$\ln 2 = 0.69315$均偏大，@fig:num-trapezoid给出了原因：$1/x$的图像是凸的，所以每条弦都在图像上方。

::: figure fig:num-trapezoid {fig=n1-trapezoid width=0.9}
用于$\int_1^2 dx/x$的梯形法则。（a）$T_2 = 17/24$。（b）$T_4 = 1171/1680$。弦位于凸图像上方，因此两个和都大于$\ln 2$。（c）@lem:num-trapezoid-panel在区间$[c, d]$上的权重$w(t) = (t - c)(t - d)/2$：它在两端为0，在中间为负。
:::

**中点法则**使用每个区间的中点处的$f$值，而不是区间两端的值。
$$ M_n(f) = h \sum_{k=1}^n f\bigl(a + (k - \tfrac12) h\bigr) , $$
@exr:num-midpoint显示，对于一个凸函数$f$，它位于积分之下，而$T_n$位于积分之上。

每个区间的误差都有精确公式。

::: lemma lem:num-trapezoid-panel (单个区间的误差)
设$f''$在$[c, d]$上连续，定义$h = d - c$和$w(t) = (t - c)(t - d)/2$。则
$$ \int_c^d f(t)\,dt - \frac{h}{2} \bigl( f(c) + f(d) \bigr) = \int_c^d w(t) f''(t)\,dt , \qquad \int_c^d w(t)\,dt = -\frac{h^3}{12} . $$
:::

::: proof
重量具有$w(c) = w(d) = 0$、$w'(t) = t - (c + d)/2$和$w'' = 1$。分部积分（@thm:integration-by-parts）两次得
$$ \int_c^d w f'' = \bigl[ w f' \bigr]_c^d - \int_c^d w' f' = -\bigl[ w' f \bigr]_c^d + \int_c^d f = -\frac{h}{2} \bigl( f(d) + f(c) \bigr) + \int_c^d f , $$
由于$w'(d) = h/2$和$w'(c) = -h/2$。对于第二个公式，代入$t = c + sh$：$\int_c^d w = \tfrac{h^3}{2} \int_0^1 s(s - 1)\,ds = -\tfrac{h^3}{12}$。
:::

::: lean lem:num-trapezoid-panel
:::

::: theorem thm:trapezoidal-error (梯形法则的误差)
设$f''$在$[a, b]$上连续，且对所有$x$有$\lvert f''(x) \rvert \le M_2$。则
$$ \Bigl\lvert T_n(f) - \int_a^b f \Bigr\rvert \le \frac{(b - a) h^2}{12} M_2 . $$ {#eq:num-trapezoid-error}
如果$f'' \ge 0$在$[a, b]$上，则$T_n(f) \ge \int_a^b f$。
:::

::: proof
对每个区间应用@lem:num-trapezoid-panel再求和。在每个区间上$w \le 0$，所以由@thm:integral-properties得$\lvert \int w f'' \rvert \le M_2 \int \lvert w \rvert = M_2 h^3/12$。$n$个区间给出$n M_2 h^3/12 = (b - a) h^2 M_2/12$。若$f'' \ge 0$，则每个$\int w f''$至多为0，所以积分至多为$T_n(f)$。
:::

误差的量级为$h^2$。在$1/x$上关于$[1, 2]$有$f''(x) = 2/x^3 \le 2$，因此界为$h^2/6$，而$n \ge 409$个面板使其小于$10^{-6}$。

::: algorithm alg:trapezoid (梯形法则)
1. 给定$f$、区间$[a, b]$和区间个数$n \ge 1$
2. 设定$h = (b - a)/n$和$s = (f(a) + f(b))/2$
3. 对于$k = 1, \ldots, n - 1$
4. | 将$f(a + kh)$加到$s$上
5. 返回 $h s$
:::

过三个点的抛物线比弦更准确。在双面板$[c - h, c + h]$中，设$q$为在$c - h$、$c$和$c + h$处与$f$相等、次数不超过2的多项式。一个简短的计算（@exr:num-exactness）得出
$$ \int_{c-h}^{c+h} q(t)\,dt = \frac{h}{3} \bigl( f(c - h) + 4 f(c) + f(c + h) \bigr) . $$ {#eq:num-simpson-panel}
右边对$f(t) = (t - c)^3$也完全成立：两边均为0，因为函数关于$c$是奇函数。因此该公式对所有三次多项式都成立。将所有双面板的结果相加得到下一个公式。

::: definition def:simpson-rule (辛普森法则)
对于偶数个面板$n$，**辛普森法则**是
$$ S_n(f) = \frac{h}{3} \bigl( f_0 + 4 f_1 + 2 f_2 + 4 f_3 + \cdots + 2 f_{n-2} + 4 f_{n-1} + f_n \bigr) , $$ {#eq:num-simpson}
其中，在$(a, b)$内奇数节点处权重为4，偶数节点处权重为2。
:::

对于$1/x$在$[1, 2]$上，以$n = 2$和$h = \tfrac12$，$S_2 = \tfrac16 (1 + \tfrac83 + \tfrac12) = \tfrac{25}{36} = 0.69444$，误差为$1.3 \cdot 10^{-3}$，来自$f$的三个值。@fig:num-simpson在更长的区间上绘制抛物线。

::: figure fig:num-simpson {fig=n1-simpson-parabolas width=0.85}
对$\int_{1/2}^{5/2} dx/x = \ln 5 = 1.6094$用辛普森法则。(a) 过曲线上三点的抛物线：它与曲线的偏差最多可达$0.24$，且$S_2 = 76/45 = 1.6889$。(b) 两条抛物线：它们与曲线的偏差小于$0.1$，且$S_4 = 1.6222$。
:::

::: theorem thm:simpson-error (辛普森法则的误差)
设$f$在$[a, b]$上具有四阶导数，且对所有$x$有$\lvert f^{(4)}(x) \rvert \le M_4$，并设$n$为偶函数。则
$$ \Bigl\lvert S_n(f) - \int_a^b f \Bigr\rvert \le \frac{(b - a) h^4}{180} M_4 . $$ {#eq:num-simpson-error}
:::

::: proof
取一个双区间$[c - h, c + h]$，对$0 \le t \le h$令
$$ G(t) = \int_{c-t}^{c+t} f - \frac{t}{3} \bigl( f(c - t) + 4 f(c) + f(c + t) \bigr) . $$
则$G(h)$是@eq:num-simpson-panel的误差。三次求导，以@thm:ftc-first为积分，得到$G(0) = G'(0) = G''(0) = 0$和
$$ G'''(t) = -\frac{t}{3} \bigl( f'''(c + t) - f'''(c - t) \bigr) . $$
由@thm:mean-value，$\lvert f'''(c + t) - f'''(c - t) \rvert \le 2t M_4$，可知$\lvert G'''(t) \rvert \le \tfrac23 t^2 M_4$。由于$f'''$可导，$G'''$连续，且@thm:ftc-second得出$G''(t) = \int_0^t G'''$，因此$\lvert G''(t) \rvert \le \tfrac29 t^3 M_4$。再进行两次积分得$\lvert G'(t) \rvert \le \tfrac1{18} t^4 M_4$和$\lvert G(t) \rvert \le \tfrac1{90} t^5 M_4$。$n/2$个双面板最多给出$\tfrac{n}{2} \cdot \tfrac{h^5}{90} M_4 = \tfrac{(b - a) h^4}{180} M_4$。
:::

对于$1/x$在$[1, 2]$上，$f^{(4)}(x) = 24/x^5 \le 24$，误差界为$2h^4/15$。取$n = 20$即可使其小于$10^{-6}$，而梯形法则需要409个区间。@exr:num-simpson-sharp表明常数$\tfrac1{180}$不能取更小。

::: algorithm alg:simpson (辛普森法则)
1. 给定$f$、区间$[a, b]$和偶数个区间$n \ge 2$
2. 设定$h = (b - a)/n$和$s = f(a) + f(b)$
3. 对于$k = 1, \ldots, n - 1$
4. | 若$k$为奇数，把$4 f(a + kh)$加到$s$上；若$k$为偶数，则加上$2 f(a + kh)$
5. 返回 $h s/3$
:::

梯形法则的 Go 函数按该算法实现。

```go file=examples/N1/quadrature/quadrature.go region=trapezoid
h := (b - a) / float64(n)
s := (f(a) + f(b)) / 2
for k := 1; k < n; k++ {
    s += f(a + float64(k)*h)
}
return h * s
```

对于$\int_1^2 dx/x$进行测试打印$n$，然后打印$T_n$及其错误，再打印$S_n$及其错误：

```text
n=2  0.7083333333  1.5e-02  0.6944444444  1.3e-03
n=4  0.6970238095  3.9e-03  0.6932539683  1.1e-04
n=8  0.6941218504  9.7e-04  0.6931545307  7.4e-06
n=16  0.6933912022  2.4e-04  0.6931476528  4.7e-07
n=32  0.6932082083  6.1e-05  0.6931472103  3.0e-08
```

如@fig:num-quadrature-errors所示，每行的误差分别约缩小为原来的 1/4 和 1/16。

::: figure fig:num-quadrature-errors {fig=n1-quadrature-errors width=0.7}
$\int_1^2 dx/x$的$T_n$与$S_n$的误差（对数坐标），$n$从1到128。虚线为@thm:trapezoidal-error的界$h^2/6$和@thm:simpson-error的界$2h^4/15$。每当$n$加倍，梯形误差约缩小为原来的1/4，辛普森误差约缩小为原来的1/16。
:::

::: pitfall pit:num-smoothness (误差界需要导数)
阶数$h^2$和$h^4$来自对$f''$和$f^{(4)}$的界。对于$\int_0^1 \sqrt x\,dx = \tfrac23$，导数在0附近无界。$T_n$在$n = 4, 16, 64$时的误差为$-2.3 \cdot 10^{-2}$、$-3.1 \cdot 10^{-3}$、$-4.0 \cdot 10^{-4}$，$S_n$的误差以同样方式减小：两种法则的阶数都是$h^{1.5}$。像$x = s^2$这样的代换常能解决这个问题。
:::

::: check chk:num-quadrature
1. 计算$\int_0^2 x^3\,dx = 4$的$T_2$和$S_2$。哪一个更精确？为什么？
2. 要计算$\int_0^1 e^{-x^2}\,dx$至$10^{-4}$以内，@eq:num-trapezoid-error要求多少个面板？在$[0, 1]$上使用$\lvert f'' \rvert \le 2$。
3. 在$[0, \pi]$上，$T_n(f) \ge \int_a^b f$对于$f(x) = \sin x$成立吗？
:::
