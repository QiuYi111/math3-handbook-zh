---
title: 练习
---

::: exercise exr:svar-length-four {level=1}
兰兰在$S^2$上的一段弧长为$4$，受$0.1 \sin\frac{\pi t}{4}$推动。计算其长度变化到$O(\varepsilon^4)$阶，并与精确长度$3.996175$比较。
:::

::: exercise exr:svar-sphere-radius {level=1}
将@thm:svar-bonnet-myers的界与$\mathbb{R}^{n+1}$中半径为$r$的球面的直径进行比较。
:::

::: exercise exr:svar-index-seven {level=1}
$S^4$上长度为$7$的测地线的指数是多少？长度从多少起，指数至少为$10$？
:::

::: exercise exr:svar-which {level=1}
$S^1 \times S^3$、$S^2 \times S^2$和$T^3$中哪些具有$\operatorname{Ric} > 0$的度量？
:::

::: exercise exr:svar-surface {level=2}
设$\gamma$是表面上的单位速度测地线，长度为$L$，$E$是沿它的单位平行场，$E \perp \gamma'$，且$V = fE$与$f(0) = f(L) = 0$。

1. 证明长度的二阶变分为$\int_0^L (f'^2 - Kf^2) \, dt$。
2. 半轴为$1, 1, c$的椭球的赤道具有$K = \frac{1}{c^2}$。赤道弧长到多少时仍是最短的？对哪些$c$，半赤道不是最短的？
:::

::: exercise exr:svar-cut-examples {level=2}
求圆柱$S^1 \times \mathbb{R}$和$\mathbb{R}P^2$的$\operatorname{Cut}(p)$。每种情况下$M \setminus \operatorname{Cut}(p)$是什么？
:::

::: exercise exr:svar-cut-symmetric {level=2}
设$M$完备且连通，$q$是$p$沿$\gamma$的割点。证明$p$是$q$沿反向测地线的割点。
:::

::: exercise exr:svar-quotients {level=2}
设$\Gamma \ne \{1\}$是$S^n$的有限等距变换群，$n \ge 2$，且其中只有$1$有不动点。证明$\operatorname{diam}(S^n/\Gamma) < \pi$。因此$S^n/\Gamma$达不到@thm:svar-bonnet-myers的界。
:::

::: exercise exr:svar-two-closed {level=2}
证明：在满足$K > 0$的紧连通曲面上，两条闭测地线必有公共点。它们可能自交，所以@thm:svar-frankel不能直接应用。
:::

::: exercise exr:svar-ricci-decay {level=3}
设$M$完备且连通，$n \ge 2$，$p \in M$，$c > \frac14$，$r_0 > 0$。假设在与$p$距离为$r \ge r_0$的每一点处有$\operatorname{Ric}(v, v) \ge (n - 1) \frac{c}{r^2} |v|^2$。证明$M$紧致。在一条射线上使用函数$f(t) = \sqrt{t} \sin(\alpha \log\frac{t}{a})$。用@ex:svar-paraboloid说明$c = \frac14$不够。
:::

::: exercise exr:svar-weinstein {level=3}
设$M$紧致、连通、可定向、为偶数维，且截面曲率为正。设$\varphi$是$M$上保持定向的等距变换。证明$\varphi$有不动点（Weinstein）。推出@thm:svar-synge的第 1 部分。
:::

::: exercise exr:svar-minimal {level=3}
若超曲面的平均曲率向量为$0$，则称它为*极小*的。设$M$紧致且连通，对所有$v \ne 0$有$\operatorname{Ric}(v, v) > 0$。证明$M$中两个非空的紧致极小超曲面必有公共点。
:::

::: exercise exr:svar-cpn-index {level=3}
使用@ex:jac-cpn求出沿$\mathbb{C}P^2$的测地线的所有共轭点及其重数。求长度为$2$和$4$时的指数，并给出每个长度的公式。
:::

::: exercise exr:svar-cut-topology {level=3}
设$M$紧致且连通，$n \ge 2$，$p \in M$。

1. 证明$\operatorname{Cut}(p)$是连通的。
2. 证明$\operatorname{Cut}(p)$是$M \setminus \{p\}$的形变收缩。因此二者具有相同的同伦型。
3. 假设$\operatorname{Cut}(p)$是一个点。证明$M$与$S^n$是同胚的。
:::

::: exercise exr:svar-myers-ricci {level=4 source=myers1941}
迈尔斯把关于$K$的界换成了关于$\operatorname{Ric}$的界。设$M$完备且连通，$n \ge 2$，$k > 0$。

1. 证明$K \ge k$蕴含@eq:svar-ric-bound，且其逆命题不成立。
2. 假设$\operatorname{Ric}(\gamma', \gamma') \ge (n - 1)k$只沿从一点$p$出发的单位速度测地线$\gamma$成立。证明$M$紧致，且$\operatorname{diam} M \le 2\pi/\sqrt{k}$。
3. 假设对从一点$p$出发的每条单位速度测地线$\gamma$，有$\int_0^\infty \operatorname{Ric}(\gamma', \gamma') \, dt = \infty$。证明$M$紧致。使用@eq:jac-radial的迹。
:::

::: exercise exr:svar-negative-closed {level=4 source=synge1936}
对周期为$L$的闭测地线，用$I$作用于满足$V(L) = V(0)$的法向场$V$，并据此定义指数。设$M$为紧致连通曲面。

1. 设$K < 0$。证明每个非平凡的自由同伦类恰好包含一条闭测地线（相差参数平移）。对同一类中的两条闭测地线，将它们提升到万有覆盖，用一条测地线连接$\tilde\gamma_0(u)$和$\tilde\gamma_1(u)$，并研究其能量随$u$的变化。
2. 设 $K < 0$。证明每条闭测地线的索引为 $0$。
3. 设$K > 0$，且设$M$可定向。证明不存在指数为$0$的闭测地线。
:::

::: exercise exr:svar-ellipsoid-index {level=2 compute=true}
取@sec:svar-computing中的椭球和点，以及十个方向$\frac{2\pi i}{10}$。对每个方向，用二分法求出：由$I$构成的矩阵在分成$200$段时首次出现负特征值的长度。将其与到第一个共轭点的距离比较。
:::

::: exercise exr:svar-lean {level=2 lean=true}
在 Lean 中证明：对$L > \pi/\sqrt{k}$，@eq:svar-myers-sum中的最后一个表达式为负。省略因子$n - 1$。

```lean
example (L k : ℝ) (hk : 0 < k) (hL : Real.pi / Real.sqrt k < L) :
    L * (Real.pi ^ 2 / L ^ 2 - k) / 2 < 0 := by
  sorry
```
:::
