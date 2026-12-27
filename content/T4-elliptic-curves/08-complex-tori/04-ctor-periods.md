---
title: 周期
---

@thm:ctor-j-agree为每条曲线给出了一个格，但没有给出求它的方法。本节通过曲线上的积分和算术-几何平均（AGM）来求出它。

## 不变微分

设$E$是定义在$\mathbb{C}$上的椭圆曲线，其方程为韦尔斯特拉斯方程。它的*不变微分*是
$$ \omega = \frac{dx}{2y + a_1x + a_3} . $$ {#eq:ctor-omega}
在@eq:ctor-to-lattice和$\omega = dX/Y$的坐标中，$dx/y$呈格点形式。由$X = \wp(z)$和$Y = \wp'(z)$得到$dX = Y\,dz$，所以
$$ \omega = dz . $$ {#eq:ctor-omega-dz}
平移保持$dz$，所以$\omega$在$P \mapsto P + Q$下不变。设$E^\circ$为$E(\mathbb{C})$去掉$O$和三个2阶点。

::: definition def:ctor-periods (椭圆曲线的周期)
设$E$是定义在$\mathbb{C}$上的椭圆曲线。椭圆曲线的**周期$E$** 是沿着$E^\circ$中的闭合路径$\gamma$的积分$\int_\gamma \omega$。我们用$\Lambda_E$表示所有周期的集合。
:::

周期构成格：$\Lambda_E = \Lambda$。在$U = \mathbb{C} \setminus \tfrac12\Lambda$上，$\wp' \neq 0$，所以$\psi \colon U \to E^\circ$有局部全纯逆，任意两个相差$\Lambda$的一个元素。因此路径$\gamma$在$E^\circ$中提升为路径$z(t)$在$U$中，且@eq:ctor-omega-dz给出$\int_\gamma \omega = z(1) - z(0)$。对于闭路径$\gamma$，这个值属于$\Lambda$。反过来，对$\lambda \in \Lambda$，从$z_0$到$z_0 + \lambda$的线段对大多数$z_0$避开$\tfrac12\Lambda$，它的像是闭路，积分为$\lambda$。@fig:ctor-loops画出了$\omega_1$和$\omega_2$的两个闭路。

::: figure fig:ctor-loops {fig=t4-ctor-loops width=0.95}
左：复环面$y^2 + y = x^3 - x$的周期矩形，其中沿实轴的环路是$\alpha$，沿经过$\omega_1/2$的竖直直线的环路是$\beta$。中：环面上的两条环路，它们相交一次。右：在$X$坐标下，$\alpha$在$[e_1, \infty)$上绕行两遍，$\beta$在$[e_2, e_1]$上绕行两遍。将它们稍微移离半周期点，就得到$E^\circ$中的环路。它们对$dX/Y$的积分分别为$\omega_1 \approx 2.9935$和$\omega_2 \approx 2.4514i$。
:::

这个提升也给出$\psi$的逆：从$O$到$P = \psi(z)$的$\omega$的积分等于$z$，相差一个周期。映射$\psi^{-1} \colon E(\mathbb{C}) \to \mathbb{C}/\Lambda_E$是$E$的**阿贝尔-雅可比映射**。在实点上，它是@sec:ctor-real的*椭圆对数*。

## 实周期

现在设$a_i$为实数，于是$f(X) = 4X^3 - g_2X - g_3$为实数。若$\Delta > 0$，则$f$有根$e_1 > e_2 > e_3$，实点由$X \geq e_1$组成，即分支$O$，或卵形$e_3 \leq X \leq e_2$。若$\Delta < 0$，则$f$有一个实根$e_1$和共轭根$e_2$、$e_3$，实点由$X \geq e_1$组成。在坐标$X$、$Y$中，这是@prop:glaw-real-components。

::: definition def:ctor-real-period (实周期)
设$E$是定义在$\mathbb{R}$上的椭圆曲线。它的**实周期**是
$$ \Omega_E = \int_{E(\mathbb{R})} |\omega| = 2\int_{e_1}^{\infty}\frac{dX}{\sqrt{f(X)}} + \begin{cases} 2\displaystyle\int_{e_3}^{e_2}\frac{dX}{\sqrt{f(X)}} , & \Delta > 0 , \\ 0 , & \Delta < 0 . \end{cases} $$
:::

因子2计入了$Y$的两个符号。这些椭圆积分（@def:ell-elliptic-integral）收敛，因为$f$有单根。

::: proposition prop:ctor-agm-period (用AGM求实周期)
设$E$是定义在$\mathbb{R}$上的椭圆曲线，$f$的根如上命名。

1. 若$\Delta > 0$，则$\Omega_E = 2\pi/M(\sqrt{e_1 - e_3}, \sqrt{e_1 - e_2})$，分支与卵形各自提供一半。
2. 若$\Delta < 0$，令$\beta = \sqrt{3e_1^2 - g_2/4}$。则$\Omega_E = 2\pi/M(2\sqrt\beta, \sqrt{2\beta + 3e_1})$。
:::

::: proof
1. 在分支上令$X = e_1 + s^2$。则$dX/\sqrt{f(X)} = ds/\sqrt{(s^2 + e_1 - e_2)(s^2 + e_1 - e_3)}$，@eq:ell-agm-period的第二种形式给出$\pi/(2M)$。在卵形上令$X = e_3 + (e_2 - e_3)\sin^2\theta$。则$e_1 - X = (e_1 - e_3)\cos^2\theta + (e_1 - e_2)\sin^2\theta$，且
$$ \int_{e_3}^{e_2}\frac{dX}{\sqrt{f(X)}} = \int_0^{\pi/2}\frac{d\theta}{\sqrt{(e_1 - e_3)\cos^2\theta + (e_1 - e_2)\sin^2\theta}} , $$
由@eq:ell-agm-period的第一种形式，这是同一个数。

2. 令$X = e_1 + s$，得$f = 4s(s^2 + 3e_1s + \beta^2)$，其中$\beta^2 = (e_1 - e_2)(e_1 - e_3) = |e_1 - e_2|^2 > 0$。所以$\Omega_E = I(3e_1)$，其中
$$ I(c) = \int_0^\infty \frac{ds}{\sqrt{s(s^2 + cs + \beta^2)}} \quad (|c| < 2\beta) . $$
把$s = \beta u^2$和$k = c/\beta$放在一起。然后得到$I(c) = (2/\sqrt\beta)\int_0^\infty du/\sqrt{u^4 + ku^2 + 1}$。被积函数在$u \mapsto 1/u$下不变，因此我们可以将积分区间加倍，即对$[1, \infty)$上的积分乘以2。在那里，$v = u - 1/u$给出$dv = (1 + u^{-2})\,du$和$u^4 + ku^2 + 1 = u^2(v^2 + 2 + k)$，所以
$$ \int_0^\infty \frac{du}{\sqrt{u^4 + ku^2 + 1}} = 2\int_0^\infty \frac{dv}{\sqrt{(v^2 + 4)(v^2 + 2 + k)}} = \frac{\pi}{M(2, \sqrt{2 + k})} . $$
由于$M(ta, tb) = tM(a, b)$，$I(c) = 2\pi/M(2\sqrt\beta, \sqrt{2\beta + c})$。最后，$|3e_1| < 2\beta$：令$w = e_1 - e_2$，则$\operatorname{Re}w = 3e_1/2$，因为$e_2 + e_3 = -e_1$，且$|w| = \beta$与$w \notin \mathbb{R}$。
:::

对于$y^2 + y = x^3 - x$，$\Delta = 37 > 0$，取@sec:ctor-torsion的根，AGM从$a_0 = \sqrt{e_1 - e_3}$和$b_0 = \sqrt{e_1 - e_2}$开始：

| $n$ | $a_n$ | $b_n$ |
| --- | --- | --- |
| 0 | 1.394534082398882 | 0.753638506764270 |
| 1 | 1.074086294581576 | 1.025170514349186 |
| 2 | 1.049628404465381 | 1.049343413316920 |
| 3 | 1.049485908891151 | 1.049485899217372 |
| 4 | 1.049485904054261 | 1.049485904054261 |

间隔$a_n - b_n$约为$0.64$、$0.049$、$2.8 \cdot 10^{-4}$、$9.7 \cdot 10^{-9}$和$1.1 \cdot 10^{-17}$，所以每一步正确数字的位数加倍（@fig:ctor-agm）。因此$M = 1.0494859040542612783\ldots$和$\Omega_E = 2\pi/M = 5.9869172924639192597\ldots$。LMFDB对曲线37.a1列出$5.98691729\ldots$，克雷莫纳的表中使用同一个AGM [@cremona1997]。

::: figure fig:ctor-agm {fig=t4-ctor-agm width=0.9}
$y^2 + y = x^3 - x$的实周期的AGM。左图：$a_n$（递减）和$b_n$（递增），$n = 0, \dots, 4$，在$M \approx 1.0495$处相遇。右图：间隔$a_n - b_n$的对数刻度，从$0.64$到$1.1 \cdot 10^{-17}$。
:::

## 用AGM求周期

同样的方法给出$\Lambda_E$的一组基。@sec:ctor-real证明了$\Delta > 0$时格为矩形、$\Delta < 0$时为菱形，并证明了第3步和第6步。

::: algorithm alg:ctor-periods (用AGM求周期)
输入：定义在$\mathbb{R}$上的韦尔斯特拉斯方程，且$\Delta \neq 0$。
1. $g_2, g_3, \Delta \gets$ @alg:ctor-invariants；$e_1, e_2, e_3 \gets$$4X^3 - g_2X - g_3$的根
2. 若$\Delta > 0$，其中$e_1 > e_2 > e_3$：
3. | $\omega_1 \gets \pi/M(\sqrt{e_1 - e_3}, \sqrt{e_1 - e_2})$; $\omega_2 \gets i\pi/M(\sqrt{e_1 - e_3}, \sqrt{e_2 - e_3})$
4. | 返回 $\omega_1$、$\omega_2$ 和 $\Omega_E = 2\omega_1$
5. 若$\Delta < 0$，且$e_1$为实数：$\beta \gets \sqrt{3e_1^2 - g_2/4}$
6. | $\omega_1 \gets 2\pi/M(2\sqrt\beta, \sqrt{2\beta + 3e_1})$; $\omega_2 \gets \omega_1/2 + i\pi/M(2\sqrt\beta, \sqrt{2\beta - 3e_1})$
7. | 返回 $\omega_1$、$\omega_2$ 和 $\Omega_E = \omega_1$
:::

程序包用卡尔丹公式求根，用牛顿法精化，并调用N5的AGM。`RealPeriod`把$\omega_1$乘以实分支的个数。

```go file=examples/T4/torus/periods.go region=periods
// Periods returns a basis (w1, w2) of the lattice of c, with w1 > 0 the
// least positive real period. If disc > 0 the lattice is rectangular and
// w2 is purely imaginary. If disc < 0 it is rhombic, with Re w2 = w1/2.
func (c Curve) Periods() (w1, w2 complex128, err error) {
    g2, g3, disc := c.Invariants()
    if disc == 0 {
        return 0, 0, ErrSingular
    }
    e := roots(g2, g3, disc)
    if disc > 0 {
        e1, e2, e3 := e[0], e[1], e[2]
        m1, _ := elliptic.AGM(math.Sqrt(e1-e3), math.Sqrt(e1-e2))
        m2, _ := elliptic.AGM(math.Sqrt(e1-e3), math.Sqrt(e2-e3))
        return complex(math.Pi/m1, 0), complex(0, math.Pi/m2), nil
    }
    e1 := e[0]
    beta := math.Sqrt(3*e1*e1 - g2/4) // sqrt((e1 - e2)(e1 - e3))
    m1, _ := elliptic.AGM(2*math.Sqrt(beta), math.Sqrt(2*beta+3*e1))
    m2, _ := elliptic.AGM(2*math.Sqrt(beta), math.Sqrt(2*beta-3*e1))
    p := 2 * math.Pi / m1
    return complex(p, 0), complex(p/2, math.Pi/m2), nil
}

```

测试`TestRealPeriod37a`把$\Omega_E$检验到13位数字。`PeriodsBig`用`big.Float`重复这个算法，`TestPeriodsBig`把$\Omega_E = 2\omega_1 = 5.9869172924639192597\ldots$和$\omega_2 = 2.4513893819867900609\ldots\,i$检验到20位数字。对$y^2 = x^3 - 2$，$\Delta = -1728$，它给出$\omega_1 = \Omega_E \approx 2.163682$和$\omega_2 \approx 1.081841 + 1.873803\,i$。

::: check chk:ctor-periods
1. $y^2 + y = x^3 - x$的不变微分是什么？它在@eq:ctor-37a的坐标$X$、$Y$中是什么？
2. 定义在$\mathbb{R}$上的曲线有$\Delta > 0$。它的分支对$\Omega_E$贡献$3.1$。卵形贡献多少？
3. 验证$\sqrt2$与$1$的AGM给出$y^2 = x^3 - x$的实周期$2\varpi \approx 5.244115$，其根为$1, 0, -1$。
:::
