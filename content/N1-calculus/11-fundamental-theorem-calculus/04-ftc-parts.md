---
title: 分部积分
---

每个导数法则都通过第二种形式给出对应的积分法则。乘积法则给出分部积分法。

::: theorem thm:integration-by-parts (分部积分)
设$f$和$g$在$[a, b]$上可导，$f'$和$g'$在$[a, b]$上可积。则
$$ \int_a^b f(x) \, g'(x) \, dx = \big[ f g \big]_a^b - \int_a^b f'(x) \, g(x) \, dx . $$ {#eq:ftc-parts}
:::

::: proof
乘积法则（@thm:derivative-rules）在$[a, b]$的每一点上给出$(fg)' = f'g + fg'$，在端点处，相同的证明适用于单侧导数。函数$f$和$g$是连续的（@thm:differentiable-continuous），因此它们可积。可积函数的乘积仍是可积的（@exr:ri-product），所以$f'g$和$fg'$可积，且由线性性质，其和$(fg)'$也可积。第二形式（@thm:ftc-second）应用于$fg$得到
$$ \int_a^b f'g + \int_a^b fg' = [fg]_a^b , $$
这就是@eq:ftc-parts。如果$f'$和$g'$是连续的，乘积也是连续的，就不需要@exr:ri-product。
:::

::: lean thm:integration-by-parts
:::

## 图片

@fig:ftc-parts-area展示了增函数的规则。写出$u = f(x)$和$v = g(x)$。当$x$从$a$变化到$b$时，点$(u, v)$沿着一条曲线从$(u(a), v(a))$移动到$(u(b), v(b))$。积分$\int v \, du$是曲线下的面积，而$\int u \, dv$是曲线左侧的面积。这两个区域以及角落处的小矩形填满了大矩形：
$$ \int v \, du + \int u \, dv = u(b) v(b) - u(a) v(a) . $$
依照@eq:ftc-parts、$\int v \, du = \int_a^b g f'$和$\int u \, dv = \int_a^b f g'$的记号。

::: figure fig:ftc-parts-area {fig=n1-parts-area width=0.7}
曲线$v = 0.4 + 0.5u^2$在$u$从$0.6$到$2$之间。曲线下方的面积是$\int v \, du = 1393/750 \approx 1.8573$，它左侧的面积是$\int u \, dv = 1946/750 \approx 2.5947$。两面积之和为$4.452 = 2 \cdot 2.4 - 0.6 \cdot 0.58$，即大矩形减去小矩形。
:::

## 如何使用它

该法则把导数从一个因式移到另一个因式。当$f'$比$f$简单，且你知道另一个因式的原函数$g$时，该法则很有用。使用法则时，选择因式$g'$，并由原函数求出$g$。

::: example ex:ftc-parts-polynomial (多项式的乘积)
计算$\int_0^1 x (1 - x)^4 \, dx$时，取$f(x) = x$和$g'(x) = (1 - x)^4$，其中$g(x) = -(1 - x)^5/5$。用链式法则检验：$g'(x) = -\tfrac15 \cdot 5 (1 - x)^4 \cdot (-1) = (1 - x)^4$。然后
$$ \int_0^1 x (1 - x)^4 \, dx = \Big[ -\frac{x (1 - x)^5}{5} \Big]_0^1 + \frac15 \int_0^1 (1 - x)^5 \, dx = 0 + \frac15 \cdot \Big[ -\frac{(1 - x)^6}{6} \Big]_0^1 = \frac{1}{30} . $$
你也可以展开$(1 - x)^4$，再分别积分各项幂，但这个法则更短；对$(1 - x)^{40}$来说则短得多。
:::

::: example ex:ftc-parts-recursion (一个递推关系)
设$I_n = \int_0^1 (1 - x^2)^n \, dx$，其中$n \ge 0$。则$I_0 = 1$。对于$n \ge 1$，取$f(x) = (1 - x^2)^n$和$g'(x) = 1$，其中$g(x) = x$。则$f'(x) = -2n x (1 - x^2)^{n-1}$，边界项为$[x (1 - x^2)^n]_0^1 = 0$。所以
$$ I_n = 2n \int_0^1 x^2 (1 - x^2)^{n-1} \, dx = 2n \int_0^1 \big( 1 - (1 - x^2) \big) (1 - x^2)^{n-1} \, dx = 2n (I_{n-1} - I_n) . $$
因此$(2n + 1) I_n = 2n \, I_{n-1}$，且
$$ I_1 = \tfrac23 , \qquad I_2 = \tfrac45 \cdot \tfrac23 = \tfrac{8}{15} , \qquad I_3 = \tfrac67 \cdot \tfrac{8}{15} = \tfrac{16}{35} . $$
@exr:ftc-wallis-integrals可得出一般公式，第12章也用同一递推关系处理沃利斯乘积。
:::

第二个例子展示了一个常见模式。该法则会返回你开始时的积分，然后你通过解方程求出它。第12章用这个模式求解$\exp(x) \sin(x)$的积分。

::: example ex:ftc-parts-sine (正弦函数的乘积)
利用第16章的函数$\sin$和$\cos$，其中$\sin' = \cos$和$\cos' = -\sin$，取$f(x) = x$和$g'(x) = \sin x$，$g(x) = -\cos x$。然后
$$ \int_0^\pi x \sin x \, dx = \big[ -x \cos x \big]_0^\pi + \int_0^\pi \cos x \, dx = \pi + [\sin x]_0^\pi = \pi . $$
:::

::: pitfall pit:ftc-parts-wrong-choice
该法则不决定哪个因式是$f$，哪个是$g'$。在@ex:ftc-parts-polynomial中，另一种选择$f(x) = (1 - x)^4$和$g'(x) = x$会使右边得到$x^2 (1 - x)^3$的积分，比左边的积分更难。如果新积分更难，就回头交换二者的角色。
:::

::: check chk:ftc-parts
1. 用分部积分计算$\int_0^1 x (1 - x)^3 \, dx$。
2. 用@ex:ftc-parts-recursion中的递推关系求$I_4$。
3. 设$f$和$g$如@thm:integration-by-parts所述，且满足$f(a) = f(b) = 0$。证明$\int_a^b f g' = -\int_a^b f' g$。
:::
