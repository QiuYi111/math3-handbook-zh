---
title: 高斯和
---

第二个证明需要一个新的对象。设$p$为奇素数，$\zeta = e^{2\pi i/p} = \cos(2\pi/p) + i \sin(2\pi/p)$。则$\zeta^p = 1$，所以$\zeta^a$仅取决于$a$模$p$的余数，而$1, \zeta, \dots, \zeta^{p-1}$是单位圆上正$p$边形的顶点。对于满足$p \nmid m$的整数$m$，由几何级数求和得
$$
\sum_{a=0}^{p-1} \zeta^{am} = \frac{\zeta^{pm} - 1}{\zeta^m - 1} = 0.
$$

::: definition def:rcp-gauss-sum
设 $p$ 为奇素数。模 $p$ 的**高斯和**是复数
$$
g = \sum_{a=1}^{p-1} \left(\frac{a}{p}\right) \zeta^a.
$$
它是多项式$G(x) = \sum_{a=1}^{p-1} \left(\frac{a}{p}\right) x^a$在$g = G(\zeta)$处的值，其系数为$\pm 1$。
:::

因此，$g$对二次剩余$a$把角点$\zeta^a$相加，对二次非剩余则相减。

::: example ex:rcp-gauss-five
对于$p = 5$，二次剩余是1和4，所以$g = \zeta - \zeta^2 - \zeta^3 + \zeta^4$。由于$\zeta^4 = \overline{\zeta}$和$\zeta^3 = \overline{\zeta^2}$，这等于$2 \cos 72^\circ - 2 \cos 144^\circ$。代入$\cos 72^\circ = (\sqrt 5 - 1)/4$和$\cos 144^\circ = -(\sqrt 5 + 1)/4$，
$$
g = \frac{\sqrt 5 - 1}{2} + \frac{\sqrt 5 + 1}{2} = \sqrt 5.
$$
@fig:rcp-gauss-sum-five把四个项画成向量。
:::

::: figure fig:rcp-gauss-sum-five {fig=t1-rcp-gauss-sum-five width=0.5}
$p = 5$时的高斯和。项$\zeta$和$\zeta^4$（蓝色）是正五边形的顶点，$-\zeta^2$和$-\zeta^3$（橙色）是转过$180^\circ$的顶点。把这四个向量首尾相接，终点落在实轴上的$\sqrt 5 \approx 2.236$处。
:::

对于$p = 13$，二次剩余1、3、4、9、10、12成对出现$a$与$13 - a$，因为$-1$是二次剩余。所以
$$
g = 2\bigl(\cos\tfrac{2\pi}{13} + \cos\tfrac{6\pi}{13} + \cos\tfrac{8\pi}{13}\bigr) - 2\bigl(\cos\tfrac{4\pi}{13} + \cos\tfrac{10\pi}{13} + \cos\tfrac{12\pi}{13}\bigr) \approx 3.6056,
$$
且$\sqrt{13} \approx 3.6056$。@fig:rcp-gauss-sum展示了这十二项。在两个例子中都有$g^2 = p$。对于$p = 3$，$g = \zeta - \zeta^2 = i\sqrt 3$，且$g^2 = -3$。一般规律是本节的主要结果。

::: figure fig:rcp-gauss-sum {fig=t1-rcp-gauss-sum width=0.6}
模13的高斯和$\left(\frac{a}{13}\right) \zeta^a$的十二项首尾相接相加。对应于$a$和$13 - a$的项互为镜像，所以这条路径关于过其中点的竖直线对称。它终止于$\sqrt{13}$。
:::

## 代入

多项式模$x^p - 1$的同余关系记录了规则$\zeta^p = 1$。两个整系数多项式$A$和$B$在模$x^p - 1$下同余，是指$A - B = (x^p - 1) U$对某个整系数多项式$U$成立。由于当$m \geq p$时$x^p - 1$整除$x^m - x^{m-p}$，所以每个幂$x^m$都与$x^r$同余，其中$r$是$m$除以$p$的余数。将$x = \zeta$代入这样的同余关系会得到一个等式，因为$\zeta^p - 1 = 0$。

::: proposition prop:rcp-shift (带有因子的高斯和)
设 $p \nmid b$。则模$x^p - 1$有$G(x^b) \equiv \left(\frac{b}{p}\right) G(x)$。因此
$$
\sum_{a=1}^{p-1} \left(\frac{a}{p}\right) \zeta^{ab} = \left(\frac{b}{p}\right) g.
$$
:::

::: proof
$G(x^b) = \sum_a \left(\frac{a}{p}\right) x^{ab}$，又$x^{ab} \equiv x^{c}$且$c \equiv ab \pmod p$时$0 < c < p$。当$a$遍历$1, \dots, p - 1$时，$c$也随之遍历，因为$b$是单位。由@prop:qres-multiplicative，$\left(\frac{c}{p}\right) = \left(\frac{a}{p}\right)\left(\frac{b}{p}\right)$，所以$\left(\frac{a}{p}\right) = \left(\frac{b}{p}\right)\left(\frac{c}{p}\right)$。因此$G(x^b) \equiv \left(\frac{b}{p}\right) \sum_c \left(\frac{c}{p}\right) x^c$。对于第二个结论，令$x = \zeta$。
:::

## 高斯和的平方

设 $\Phi_p(x) = 1 + x + x^2 + \dots + x^{p-1}$。那么$(x - 1) \Phi_p(x) = x^p - 1$，并且由上述求和取$m = 1$得$\Phi_p(\zeta) = 0$。

::: theorem thm:rcp-gauss-sum-square (高斯和的平方)
设$p$为奇素数。则
$$
G(x)^2 \equiv \left(\frac{-1}{p}\right) \bigl(p - \Phi_p(x)\bigr) \pmod{x^p - 1}, \qquad g^2 = \left(\frac{-1}{p}\right) p.
$$
:::

::: proof
记$\varepsilon = \left(\frac{-1}{p}\right)$。展开$G(x)^2 = \sum_{a, b} \left(\frac{ab}{p}\right) x^{a+b}$，并将指数对$p$取模。对于$0 \leq m < p$，$x^m$的系数变为$c_m = \sum_{a} \left(\frac{a(m - a)}{p}\right)$，这是对模$p$的所有$a$求和，因为含$a \equiv 0$或$a \equiv m$的项为0。

对于$m = 0$：对每个$p - 1$个单位$a$都有$\left(\frac{-a^2}{p}\right) = \varepsilon$，所以$c_0 = \varepsilon (p - 1)$。

对于$m \not\equiv 0$：令$a = mt$。当$a$遍历模$p$的各同余类时，$t$也如此遍历，且$a(m - a) = m^2 t(1 - t)$。所以
$$
c_m = \sum_t \left(\frac{t(1 - t)}{p}\right) = \varepsilon \sum_t \left(\frac{t^2 - t}{p}\right) = \varepsilon \sum_t \left(\frac{4t^2 - 4t}{p}\right) = \varepsilon \sum_t \left(\frac{(2t - 1)^2 - 1}{p}\right).
$$
当$t$遍历各同余类时，$2t - 1$也是如此，所以将@prop:qres-quadratic-sum取$a = -1$得$c_m = -\varepsilon$。因此
$$
G(x)^2 \equiv \varepsilon (p - 1) - \varepsilon (x + x^2 + \dots + x^{p-1}) = \varepsilon \bigl(p - \Phi_p(x)\bigr).
$$
令$x = \zeta$，并利用$\Phi_p(\zeta) = 0$得到$g^2 = \varepsilon p$。
:::

所以当$p \equiv 1 \pmod 4$时$g = \pm\sqrt p$，当$p \equiv 3 \pmod 4$时$g = \pm i \sqrt p$。高斯在1801年就知道这一点，但符号却花了他四年时间。他在1805年证明了符号始终为$+$，并于1811年发表了证明。上面的例子$p = 3, 5, 13$与此相符。平方根$\sqrt{\pm p}$现在被写成单位根之和，而这正是下一节转化为该定律证明的事实。

::: check chk:rcp-gauss-sums
1. 将模 7 的高斯和表示为 $\zeta$ 的幂的和，并说明 $g^2$ 是什么。
2. 对于$p = 5$和$b = 2$，检验@prop:rcp-shift：写出$\sum_a \left(\frac{a}{5}\right) \zeta^{2a}$。
3. 列出各项，求出证明中$p = 5$且$m = 1$时的系数$c_m$。
:::
