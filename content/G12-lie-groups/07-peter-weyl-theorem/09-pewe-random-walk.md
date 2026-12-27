---
title: 再次来看随机游走
---

设$\mu$是紧群$G$的博雷尔集上的概率测度，并设$g_1, g_2, \dots$是独立随机元素，其分布为$\mu$。我们问：乘积$g_n \cdots g_1$的分布$\mu_n$离哈尔测度有多远。总变差距离是任何检验所能发现的最大概率差：
$$ d_{TV}(\mu_n, \mu_G) = \sup_A |\mu_n(A) - \mu_G(A)| . $$ {#eq:pewe-tv}
若$\mu_n$具有密度$p$，则上确界在$A = \{p > 1\}$处取得。由于$\int (p - 1) \, dg = 0$，它为$\frac12\int_G |p - 1| \, dg$。

设$\mu$在共轭作用下不变，如同一个具有固定角度的随机轴。在不可约的$V$上，平均值$\int g|_V \, d\mu(g)$则与$G$对易。因此它是标量。
$$ r_V = \frac{1}{d_V}\int_G \chi_V \, d\mu , \qquad |r_V| \le 1 . $$ {#eq:pewe-factor}
独立矩阵乘积的期望等于期望的乘积。因此，$g_n \cdots g_1$在$V$上的期望是$r_V^n$。

::: theorem thm:pewe-random-walk (到哈尔测度的距离) {lean="none: the proof needs the Plancherel formula for compact groups, which this library has not stated yet"}
设$\mu$是紧群$G$上的一个概率测度，且在共轭下不变，设$n \ge 1$。

1. 若$\displaystyle B_n = \sum_{V \ne 1} d_V^2\,|r_V|^{2n} < \infty$，其中求和遍历非平凡$V \in \widehat G$，则$\mu_n$具有密度
$$ p_n = \sum_{V \in \widehat G} d_V \, \overline{r_V}^{\,n}\chi_V \in L^2(G) , \qquad \text{and} \quad d_{TV}(\mu_n, \mu_G) \le \tfrac12\sqrt{B_n} . $$ {#eq:pewe-walk-bound}
2. 对于每一个非平凡的$V \in \widehat G$，我们有$d_{TV}(\mu_n, \mu_G) \ge \frac12|r_V|^n$。
:::

::: proof
1\. 这些特征函数是标准正交的，所以该级数在$L^2(G)$和$\lVert p_n - 1 \rVert^2 = B_n$中收敛。设$\varphi(g) = \langle v, gw \rangle$是$V$的系数。则$\int \varphi \, d\mu_n = r_V^n\langle v, w \rangle$。在$\int \varphi\,p_n \, dg$中，由正交性，只有含特征函数$\overline{\chi_V}$的项有贡献。它属于$\overline V$，带有因子$r_{\overline V} = \overline{r_V}$。由@eq:pewe-orthogonality得$\int \overline{\chi_V}\,\varphi \, dg = \langle v, w \rangle/d_V$。故$\int \varphi\,p_n \, dg = d_V \, r_V^n\langle v, w \rangle/d_V = r_V^n\langle v, w \rangle$。这两个积分在$\mathcal{R}(G)$上一致。由@thm:pewe-peter-weyl它们在$C(G)$上一致。函数$p_n$是实值的，因为$V$与$\overline V$的项互为共轭。写$p_n = p^+ - p^-$，其中$p^\pm \ge 0$。则测度$\mu_n + p^- dg$和$p^+ dg$对每个连续函数给出相同的积分，故它们相等（@thm:rmk-regular与@thm:rmk-riesz）。从而$\mu_n = p_n \, dg$。最后$\int |p_n - 1| \, dg \le \lVert p_n - 1 \rVert$。

2\. 函数$\psi = \chi_V/d_V$具有$|\psi| \le 1$、$\int \psi \, d\mu_G = 0$和$\int \psi \, d\mu_n = r_V^n$。对适当的$c$，满足$|c| = 1$，$c\psi$的实部$u$具有均值$0$和$|r_V|^n$。则$-1 \le u \le 1$。对$-1 < s < 1$，集合$\{u > s\}$对$\mu_n$和$\mu_G$的概率至多相差$d_{TV}$。由于对每个概率测度$\nu$都有$\int u \, d\nu = -1 + \int_{-1}^1 \nu(u > s) \, ds$，我们得到$|r_V|^n \le 2\,d_{TV}$。
:::

假设对某个$k$，$B_k$有限。那么满足$V \ne 1$的因子中，最大绝对值为$r$，且对$n > k$有$B_n \le r^{2(n - k)}B_k$。因此距离介于$\frac12r^n$与某个常数乘以$r^n$之间，而$r$决定收敛速度。

::: example ex:pewe-quarter ($90^\circ$的转动)
绕均匀随机轴转过$\alpha$时，$V_{2l}$的因子是$r_l = \chi_{2l}(\alpha)/(2l + 1)$（@eq:pewe-chi）。对于$\alpha = 90^\circ$，因子是
$$ 1, \; \tfrac13, \; -\tfrac15, \; -\tfrac17, \; \tfrac19, \; \tfrac1{11}, \; \dots \qquad (l = 0, 1, 2, \dots) , $$ {#eq:pewe-quarter}
因为 $\sin(2l + 1)45^\circ = \pm\sin 45^\circ$。所以 $B_n = \sum_{l \ge 1} (2l + 1)^{2 - 2n}$。对于 $n = 1$，总和为无穷，且没有密度：角度始终是 $90^\circ$，距离是 $1$。对于 $n \ge 2$，总和是已知的：$B_2 = \frac{\pi^2}8 - 1$，$B_3 = \frac{\pi^4}{96} - 1$ 和 $B_4 = \frac{\pi^6}{960} - 1$。

| $n$ | $B_n$ | $\frac12\sqrt{B_n}$ | $d_{TV}(\mu_n, \mu_G)$ | $\frac12 \cdot 3^{-n}$ |
| --- | --- | --- | --- | --- |
| $2$ | $0.2337$ | $0.2417$ | $0.1154$ | $0.0556$ |
| $3$ | $0.01468$ | $0.0606$ | $0.0537$ | $0.0185$ |
| $4$ | $0.001447$ | $0.0190$ | $0.0143$ | $0.0062$ |
| $5$ | $0.000155$ | $0.0062$ | $0.0054$ | $0.0021$ |

经过四次转动后，对位置的任何检验，其优势都不超过$0.0191$。长期来看，每多转一次，距离大约除以$3$（@fig:pewe-walk）。
:::

::: figure fig:pewe-walk {fig=g12-pewe-walk width=0.9}
每次转过$90^\circ$的随机行走。横轴为转动次数$n$（对数刻度）。图中对比了@thm:pewe-random-walk给出的上界（方块）、真实距离（圆点）和下界$\frac12 \cdot 3^{-n}$（圆圈）。
:::

要算真实距离，需要密度。经过两次转动，由@eq:pewe-two-turns得$p_2 = \pi/(4\sin\frac\theta2)$，它无界。经过三次转动，对$0 \le x \le \pi$使用和式$\sum_{l \ge 0} \cos((2l + 1)x)/(2l + 1)^2 = \frac{\pi^2}8 - \frac{\pi x}4$。把$(2l + 1)r_l = \sqrt2\sin(2l + 1)\frac\pi4$和@eq:pewe-chi代入$p_3$的级数，并使用正弦的乘积公式：
$$ p_3(\theta) = \frac{\sqrt2\,\pi}8 \cdot \frac{\min(\theta, \frac\pi2)}{\sin\frac\theta2} . $$ {#eq:pewe-three-turns}
乘以$(1 - \cos\theta)/\pi$可得角度的密度，$\frac{\sqrt2}4\min(\theta, \frac\pi2)\sin\frac\theta2$（@fig:pewe-series）。

::: figure fig:pewe-series {fig=g12-pewe-series width=1.0}
经2次转动（左）和3次转动（右）后的角度密度，每次转过$90^\circ$。粗线：精确密度。细线：@eq:pewe-walk-bound的部分和，取$l \le 2$和$l \le 8$。虚线：哈尔测度。
:::

::: pitfall pit:pewe-finite-steps
如果$\mu$在有限个旋转下成立，那么每个$\mu_n$也成立，且$d_{TV}(\mu_n, \mu_G) = 1$对所有$n$成立。连续函数的平均值仍可收敛到哈尔测度的平均值。
:::

::: algorithm alg:pewe-walk (上界与模拟)
**输入：**一次转动的角度$\alpha \in (0, \pi]$，转动次数$n$，一个次数$L$。**输出：**距离的上界（$n \ge 2$），以及经过$n$次转动后的一个随机角度。

1. 加 $(2l + 1)^2r_l^{2n}$ 得 $1 \le l \le L$。
2. 由于$|(2l + 1)r_l| \le 1/\sin\frac\alpha2$，满足$l > L$的项对和$B_n$的贡献至多为$\dfrac{(2L + 1)^{3 - 2n}}{2(2n - 3)\sin^{2n}\frac\alpha2}$。再加上这个数，然后取平方根的一半。
3. 模拟从四元数$1$开始。在每一步中选择一个均匀轴$\mathbf{n}$，并从左边乘以$\cos\frac\alpha2 + \sin\frac\alpha2\,\mathbf{n}$。
:::

```go file=examples/G12/peterweyl/walk.go region=walk
func AngleAfter(r *rand.Rand, a float64, n int) float64 {
    w, x, y, z := 1.0, 0.0, 0.0, 0.0
    c, s := math.Cos(a/2), math.Sin(a/2)
    for range n {
        h, phi := 2*r.Float64()-1, 2*math.Pi*r.Float64()
        k := s * math.Sqrt(1-h*h)
        p, q, t := k*math.Cos(phi), k*math.Sin(phi), s*h
        w, x, y, z = c*w-p*x-q*y-t*z, c*x+p*w+q*z-t*y,
            c*y+q*w+t*x-p*z, c*z+t*w+p*y-q*x
    }
    return 2 * math.Atan2(math.Sqrt(x*x+y*y+z*z), math.Abs(w))
}
```

该包的`Bound`函数完成第1步和第2步。一次测试进行10万次三次转向的行走，并将角度分类到$20$个区间中。每个区间内的测得密度与@eq:pewe-three-turns的差异小于$0.02$。

::: check chk:pewe-random-walk
1. 求半转的因子$r_l$，其中$\alpha = 180^\circ$。这条随机游走有什么特别之处？
2. 要使距离至多为$10^{-3}$，上界需要多少次$90^\circ$的转动？
3. 设$\mu$是闭正规子群$N$上的哈尔测度。$r_V$能取哪些值？
:::
