---
title: 单位根的和与积
---

画出从$0$出发的五个五次单位根，作为箭头，并将它们按向量首尾相接相加。这次行走最终回到起点（@fig:unity-sum-zero）。因此，五个数的和是$0$。对每一个$n \ge 2$也是如此。

::: figure fig:unity-sum-zero {fig=s23-unity-sum-zero width=0.75}
(a) 作为从$0$出发的箭头的五个单位根。(b) 同样的箭头首尾相接。每个箭头都是前一个箭头旋转$72^\circ$得到的，路径是一个正五边形，并闭合于$0$。
:::

::: theorem thm:uni-sum-zero (单位根的和为零)
设 $n \ge 2$，且设 $\omega$ 如 @eq:uni-omega 所述。则
$$ 1 + \omega + \omega^2 + \dots + \omega^{n - 1} = 0. $$ {#eq:uni-sum-zero}
:::

::: proof
设$S$为和。乘以$\omega$：
$$ \omega S = \omega + \omega^2 + \dots + \omega^{n - 1} + \omega^n = \omega + \omega^2 + \dots + \omega^{n - 1} + 1 = S, $$
因为$\omega^n = 1$，所以$(\omega - 1)\,S = 0$。$\omega$的角度是$\frac{2\pi}{n}$。当$n \ge 2$时，这个角严格在$0$和$2\pi$之间，所以$\omega \ne 1$。两个复数的乘积等于$0$，当且仅当其中一个是$0$，因为$|uv| = |u|\,|v|$。因此$S = 0$。
:::

::: lean thm:uni-sum-zero
:::

证明附有图示。乘以$\omega$会使所有根的集合映射到自身，因此也会使和$S$映射到自身。绕$0$旋转一个严格介于$0$与$2\pi$之间的角度，会移动除$0$外的所有点。所以$S = 0$。

@eq:uni-sum-zero的实部和虚部分别给出两个余弦和正弦的和：
$$ \sum_{k = 0}^{n - 1} \cos\frac{2\pi k}{n} = 0, \qquad \sum_{k = 0}^{n - 1} \sin\frac{2\pi k}{n} = 0 \qquad (n \ge 2). $$
对于$n = 3$而言，第一个式子为$1 - \frac{1}{2} - \frac{1}{2} = 0$。

同样的证明适用于$\omega$的幂的求和，其中步长固定。

::: proposition prop:uni-power-sums (幂的和)
设 $n \ge 1$，设 $m$ 为整数。则
$$ 1 + \omega^m + \omega^{2m} + \dots + \omega^{(n - 1)m} = \begin{cases} n & \text{if } n \text{ divides } m, \\ 0 & \text{otherwise.} \end{cases} $$
:::

::: proof
设 $\zeta = \omega^m$。若 $n$整除 $m$，则 $\zeta = 1$除以 @prop:uni-powers，且每一个 $n$项为 $1$。否则 $\zeta \ne 1$且 $\zeta^n = (\omega^n)^m = 1$。如同证明 @thm:uni-sum-zero一样，和 $S$满足 $\zeta S = S$，因此 $S = 0$。
:::

::: lean prop:uni-power-sums
:::

::: example ex:uni-cos72
精确计算 $\cos 72^\circ$。

取 $n = 5$，得 $\omega = \cos 72^\circ + i\sin 72^\circ$。将每个根与其共轭配对，即 $\overline{\omega} = \omega^4$ 和 $\overline{\omega^2} = \omega^3$，并让
$$ a = \omega + \omega^4 = 2\cos 72^\circ, \qquad b = \omega^2 + \omega^3 = 2\cos 144^\circ. $$
由@thm:uni-sum-zero，$1 + a + b = 0$，得$a + b = -1$。展开，并利用$\omega^5 = 1$：
$$ ab = \omega^3 + \omega^4 + \omega^6 + \omega^7 = \omega^3 + \omega^4 + \omega + \omega^2 = -1. $$
所以$a$和$b$是$t^2 + t - 1 = 0$的两个根，即$\frac{-1 \pm \sqrt{5}}{2}$。由于$72^\circ < 90^\circ$，得$a > 0$（@fig:unity-cos72）。因此$a = \frac{\sqrt{5} - 1}{2}$，并
$$ \cos 72^\circ = \frac{\sqrt{5} - 1}{4} \approx 0.309. $$ {#eq:uni-cos72}
:::

::: figure fig:unity-cos72 {fig=s23-unity-cos72 width=0.55}
共轭五次单位根的和$a = \omega + \omega^4$和$b = \omega^2 + \omega^3$位于实轴上。以$a + b = -1$和$ab = -1$为根，它们是方程$t^2 + t - 1 = 0$的根，因此$a \approx 0.618$和$b \approx -1.618$。
:::

## 根的乘积

::: proposition prop:uni-product (n次单位根的乘积)
设$n \ge 1$。$n$个不同的$n$次单位根的乘积是$(-1)^{n - 1}$。
:::

::: proof
由@thm:uni-roots-of-unity，乘积是$\omega^0\,\omega^1 \cdots \omega^{n - 1} = \omega^{0 + 1 + \dots + (n - 1)} = \omega^{n(n - 1)/2}$。若$n$是奇数，$\frac{n - 1}{2}$是整数，且$\omega^{n(n - 1)/2} = (\omega^n)^{(n - 1)/2} = 1 = (-1)^{n - 1}$。若$n$是偶数，$\omega^{n/2} = \cos\pi + i\sin\pi = -1$，且$\omega^{n(n - 1)/2} = (\omega^{n/2})^{n - 1} = (-1)^{n - 1}$。
:::

::: lean prop:uni-product
:::

对于$n = 4$：$1 \cdot i \cdot (-1) \cdot (-i) = i^2 = -1 = (-1)^3$。另一种证明方法是将每一个非实根$z$与其共轭根配对：$z\,\overline{z} = |z|^2 = 1$。剩下的部分是实根的乘积，当$n$为奇数时为$1$，当$n$为偶数时为$1 \cdot (-1) = -1$。

## 本原单位根

四次单位根是$1, i, -1, -i$。$i$的各次幂是$i, -1, -i, 1$，即全部四个。$-1$的各次幂只有$-1$和$1$。所以，有些单位根的幂能给出所有其它单位根，有些不能。

::: definition def:uni-primitive (本原单位根)
设$n \ge 1$。一个$n$次单位根$\zeta$称为**本原的**，如果对$m = 1, 2, \dots, n - 1$都有$\zeta^m \ne 1$。所以$n$是$\zeta$得到$1$的最小正次幂。
:::

::: lean def:uni-primitive
:::

数$i$是本原四次单位根，$-1$不是，因为$(-1)^2 = 1$。数$\omega$是@eq:uni-omega中的本原$n$次单位根，因为它的各次幂$\omega, \omega^2, \dots, \omega^{n - 1}$的角度是$\frac{2\pi}{n}, \dots, \frac{2\pi(n - 1)}{n}$，其中没有一个等于$1$。

::: proposition prop:uni-primitive (本原根)
设$n \ge 1$。

1. 如果$\zeta$是本原$n$次单位根，那么$1, \zeta, \zeta^2, \dots, \zeta^{n - 1}$是全部$n$次单位根，每个恰好出现一次。
2. 当$0 \le k \le n - 1$时，根$\omega^k$是本原的，当且仅当$k$和$n$没有大于$1$的公因数。
:::

::: proof
1. 每个幂$\zeta^j$都是$n$次单位根，因为$(\zeta^j)^n = (\zeta^n)^j = 1$。假设$\zeta^j = \zeta^l$，其中$0 \le j < l \le n - 1$。那么$\zeta^{l - j} = 1$，且$0 < l - j < n$，这对本原根是不可能的。所以这$n$个幂互不相同。单位根只有$n$个（@thm:uni-roots-of-unity），所以这些幂就是全部单位根。

2. 由@prop:uni-powers，$(\omega^k)^m = \omega^{km}$等于$1$当且仅当$n$整除$km$。设$d$是$k$和$n$的最大公因数。若$d > 1$，取$m = \frac{n}{d}$。那么$1 \le m < n$，并且$km = \frac{k}{d}\,n$是$n$的倍数，所以$\omega^k$不是本原的。若$d = 1$且$n$整除$km$，那么$n$整除$m$。这是整数算术中的事实：一个数整除一个乘积，且与其中一个因数没有公因数，它就整除另一个因数。所以满足$(\omega^k)^m = 1$的最小$m \ge 1$是$m = n$，$\omega^k$是本原的。@fig:unity-primitive展示了$n = 12$的两种情况。
:::

::: lean prop:uni-primitive
:::

::: figure fig:unity-primitive {fig=s23-unity-primitive width=1.0}
十二次单位根。(a) 本原的是$\omega$、$\omega^5$、$\omega^7$和$\omega^{11}$，因为$1$、$5$、$7$和$11$都与$12$没有公因数。(b) $\omega^5$的各次幂走遍全部十二个点。(c) $\omega^4$的各次幂只走遍三个点，因为$(\omega^4)^3 = 1$。
:::

在@fig:unity-primitive(c)中，$\omega^4$是十二次单位根，但它也是本原三次单位根。每个$n$次单位根恰好是某个数$d$对应的$d$次本原单位根，且$d$整除$n$（@exr:uni-order-divides）。

::: check chk:uni-sums
1. 计算 $1 + i + i^2 + \dots + i^{99}$。
2. 把八次本原单位根写成$a + bi$的形式，列出来。
3. 用两种方法计算三个立方单位根的乘积。
:::
