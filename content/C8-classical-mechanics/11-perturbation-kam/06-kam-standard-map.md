---
title: 受踢转子
---

最简单、能看出KAM定理的系统是一个轮子，它每单位时间受到一次踢击。每次踢击之间的运动是平面上的一个显式映射。几行代码就能显示出环面、岛和混沌。

## 从踢击到映射

::: definition def:kam-kicked-rotor (受踢转子)
**受踢转子**的踢击强度为$K \ge 0$，它由角度$q$、动量$p$和哈密顿函数
$$ H = \frac{p^2}2 + K\cos q\sum_{m \in \mathbb{Z}}\delta(t - m) . $$ {#eq:kam-rotor-hamiltonian}
两次踢击之间，$p$保持不变，$q$以速率$p$增长。每次踢击时，$p$增大$K\sin q$。
:::

::: lean def:kam-kicked-rotor
:::

设$(q, p)$为某次踢击前一瞬间的状态。那么下一次踢击前一瞬间的状态是
$$ p' = p + K\sin q , \qquad q' = q + p' , $$ {#eq:kam-rotor}
其中$q$按$2\pi$取模。本节中，$q$或$p$上的撇号表示像，而不是导数。当$K = 0$时，每个圆$p = \text{const}$都是不变的，其上的点转过的角度为$p$。因此$p$既是作用量又是频率，扰动的大小为$K$。

映射@eq:kam-rotor在本卷中已经出现过。取$p = \sqrt K\,P$，它就是@def:cano-symplectic-euler中的辛欧拉法，步长为$\sqrt K$，用于单摆$\frac12P^2 + \cos q$。当$K$较小时，该方法能很好地模拟单摆的运动。该映射还与$p \mapsto p + 2\pi$可交换。因此，整个图像沿$p$以周期$2\pi$重复出现。

::: algorithm alg:kam-rotor (受踢转子的轨道)
*输入：*$K$，一个起点$(q, p)$和踢击次数$N$。

1. 令$M = \begin{pmatrix}1 & 0\\0 & 1\end{pmatrix}$，$r = \lvert p\rvert$。
2. 重复$N$次：将$M$左乘$\begin{pmatrix}1 + K\cos q & 1\\K\cos q & 1\end{pmatrix}$。然后把$K\sin q$加到$p$上，把新的$p$加到$q$上，并把$r$替换为$\max(r, \lvert p\rvert)$。

*输出：*最后一个点，第$N$次迭代关于变量$(q, p)$的导数$M$，以及$r$。
:::

```go file=examples/C8/kam/kam.go region=rotor
j := [2][2]float64{{1, 0}, {0, 1}}
top := math.Abs(p)
for i := 0; i < n; i++ {
    c := k * math.Cos(q)
    p += k * math.Sin(q)
    q = math.Mod(q+p, 2*math.Pi)
    for s := 0; s < 2; s++ {
        j[1][s] += c * j[0][s]
        j[0][s] += j[1][s]
    }
    top = math.Max(top, math.Abs(p))
}
return q, p, j, top
```

## 为什么截面保持面积

::: proposition prop:kam-section-area (面积守恒)
1. 映射@eq:kam-rotor在每一点处的行列式都是$1$。
2. 设$n = 1$，并设$H(q, p, t)$关于$t$的周期为$T$。将时刻$0$的状态映到时刻$T$的状态的映射保持$dq \wedge dp$。
3. 设$H(q, p)$有两个自由度。在曲面$q^2 = c$、$H = E$上，对满足$\partial H/\partial p_2 > 0$的点使用坐标$(q^1, p_1)$。流回到该曲面的返回映射在其有定义处保持$dq^1 \wedge dp_1$。
:::

::: lean prop:kam-section-area
:::

你将在@exr:kam-section-area中证明这一点。命题3说明了为什么庞加莱截面@def:pbt-poincare-map在力学中如此有用。三维的能量面变成了平面区域上的一个映射，不变环面变成了不变曲线。

## 图中所展示的内容

映射@eq:kam-rotor在圆柱面上的不动点满足$p \in 2\pi\mathbb{Z}$，且$q = 0$或$q = \pi$。在$q = 0$处，导数的迹为$2 + K$，所以当$K > 0$时该点是鞍点。在$q = \pi$处，迹为$2 - K$，所以当$0 < K < 4$时该点是椭圆点。你可以在@exr:kam-fixed-points中验证这一点。

当$K$较小时，椭圆点附近有闭曲线，@fig:kam-rotor-small画出了它们。

::: figure fig:kam-rotor-small {fig=c8-kam-rotor-small width=0.7}
$K = 0.5$时的受踢转子，从$40$个起点出发。围绕$(\pi, 0)$的是闭曲线，即主岛。上下的圆绕圆柱一周。较小的岛位于$p = \pm\pi$。两条强调曲线是黄金频率的圆。
:::

::: example ex:kam-portraits (三种踢击强度)
*弱踢*，$K = 0.5$。大多数轨道位于曲线上，如@fig:kam-rotor-small所示。从$(0.1, 0)$出发的轨道起始于鞍点附近。经过$100\,000$次踢击，其最大的$\lvert p\rvert$介于$1.44$和$1.47$之间。它无法越过绕圆柱一周的圆。

*中等踢击*，$K = 0.97$。这是@fig:kam-opening。混沌带在鞍点周围已经变大，还有少数圆将它们隔开。

*强踢*，$K = 2$。这是@fig:kam-rotor-large。没有圆绕圆柱一周。从$(0.1, 0)$出发的轨道不断上升，在我们的运行中，经过$100\,000$次踢击后，其最大的$\lvert p\rvert$超过$50$。精确值没有意义，因为初始相差$10^{-9}$的两条轨道，经过$1$次踢击后相差已超过$40$。而$K = 0.5$时，同样两条轨道经过$40$次踢击后仍相差在$10^{-6}$以内。
:::

::: figure fig:kam-rotor-large {fig=c8-kam-rotor-large width=0.7}
$K = 2$时的受踢转子。一条轨道填满了灰色区域。白色岛区是它永远不会进入的区域，其中画出了一些用强调色表示的轨道。动量会变得很大，图中显示的是它对$2\pi$取模后的结果。
:::

绕圆柱一周的不变圆是一堵墙。它在$p \mapsto p + 2\pi$下的像也是墙。映射是连续的，并且始终把圆柱的上端保持在顶部，因此两墙之间的轨道会留在原处。在更多自由度时，这个论证不成立，我们将在@sec:kam-resonances中回到这个问题。

## 莫泽定理

::: theorem thm:kam-twist (扭转定理) {lean="none: the book quotes the theorem without a proof, and Mathlib does not have it"}
设$\alpha \colon [a, b] \to \mathbb{R}$光滑，且$\alpha' \ne 0$，并设
$$ f_\varepsilon(\theta, r) = \bigl( \theta + \alpha(r) + \varepsilon F(\theta, r) , \; r + \varepsilon G(\theta, r) \bigr) $$ {#eq:kam-twist}
其中$F$和$G$光滑，且关于$\theta$的周期为$2\pi$。它们也可以光滑地依赖于$\varepsilon$。假设环面上每一条接近圆$r = \text{const}$的闭曲线，都与它在$f_\varepsilon$下的像相交。设$\beta$严格位于$\alpha(a)$和$\alpha(b)$之间，且$(\beta, 2\pi)$是丢番图的。那么当$\varepsilon > 0$足够小时，存在一条绕环面的闭不变曲线，它接近$\alpha(r) = \beta$，在适当的角坐标下，$f_\varepsilon$在其上表现为转角为$\beta$的旋转。
:::

莫泽于1962年证明了这一点[@moser1962]，并且只需$F$和$G$有足够多的导数。此处我们不证明它。关于闭曲线的条件替代了哈密顿结构。该条件对受踢转子成立。$K\sin q$的平均值为$0$，所以绕圆柱一周的曲线与它的像下方面积相同，因此二者必相交。取$\alpha(p) = p$和$\varepsilon = K$，该定理在$K$较小时给出无穷多条不变圆。

::: example ex:kam-forced (受迫转子保持有界)
设$H = \frac12p^2 + \varepsilon U(q, t)$，其中$U$光滑，且关于$q$和$t$的周期都是$2\pi$。将时刻$0$的状态映到时刻$2\pi$的状态的映射为
$$ q' = q + 2\pi p + O(\varepsilon) , \qquad p' = p + O(\varepsilon) . $$ {#eq:kam-forced}
它具有形式@eq:kam-twist，其中$\alpha(p) = 2\pi p$。由@prop:kam-section-area，它保持面积。动量以速率$-\varepsilon\,\partial U/\partial q$变化，这个量关于$q$的平均值为$0$。与受踢转子一样，绕圆柱一周的曲线与它的像下方面积相同。因此，当$\varepsilon$较小时，每个条带$m \le p \le m + 1$中都有不变圆，且满足$\lvert m\rvert \le M$。从$\lvert p\rvert \le M - 1$出发的轨道始终留在两个这样的圆之间，因此$p$始终有界。而@eq:kam-trivial给出的界则允许无界增长。
:::

$K$最大能有多大？格林研究了黄金频率的圆。他通过数值计算发现，这个圆在$K \approx 0.971635$处破裂，并且没有其他圆能比它存活更久[@greene1979]。这不是一个定理。已经证明，当$K > 4/3$时绕圆柱一周的圆不存在[@mather1984]，并且借助计算机证明了当$K > 63/64$时也不存在[@mackay1985]。

::: check chk:kam-standard-map
1. 由$(q, p) = (\pi/2, 0)$，对$K = \pi/2$，计算前三次踢击。
2. 为什么$q = \pi$、$p = 2\pi$是圆柱面上的不动点，而不是轮子的静止点？
3. 对于哪些$K$，不动点$(\pi, 0)$的特征值是复数，且其辐角为$\pi/2$？
:::
