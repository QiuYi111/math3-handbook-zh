---
title: 练习
---

测度$\mathcal{H}^s$的常数见@def:hcov-hausdorff；若无其他说明，$f$和$u$均为利普希茨连续的。

::: exercise exr:arco-three-jacobians {level=1}
对每个矩阵，分别用矩阵与其转置的乘积和子式计算雅可比行列式：
$$ \begin{pmatrix} 3 & 4 \end{pmatrix} , \qquad \begin{pmatrix} 1 & 2 \\ 2 & 1 \\ 2 & -2 \end{pmatrix} , \qquad \begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix} . $$
:::

::: exercise exr:arco-helix {level=1}
求螺旋线$\gamma(t) = (a \cos t, a \sin t, bt)$在$0 \le t \le 4\pi$上的长度，其中$a > 0$。对于哪个$b$，它等于像的$\mathcal{H}^1$？
:::

::: exercise exr:arco-cone {level=1}
求锥面$\{ (x, \frac{h}{r} |x|) : x \in \mathbb{R}^2 , |x| \le r \}$的面积，其中$r, h > 0$。为什么它的顶点不造成影响？
:::

::: exercise exr:arco-cylinder {level=1}
求半径$r$、高$h$的实心圆柱体在@thm:arco-cauchy下的平均影子。然后用@eq:arco-shadow求与轴线成$\varphi$角的方向上的影子，并检验平均值。
:::

::: exercise exr:arco-revolution {level=2}
设曲线$\rho \colon [a, b] \to [0, \infty)$满足利普希茨条件。证明曲面$\{ (\rho(z) \cos \theta, \rho(z) \sin \theta, z) \}$的面积为$2\pi \int_a^b \rho \sqrt{1 + \rho'^2} \, dz$。当$\rho(z) = |z|$是$[-1, 1]$时，它的面积是多少？
:::

::: exercise exr:arco-constant {level=2}
1. 设$f \colon \mathbb{R}^m \to \mathbb{R}^N$、$1 \le m \le N$在可测集$E$上为常数。由面积公式可得，$Jf = 0$几乎处处在$E$上成立。
2. 设$u(x)$为点$x$到点$[0, 1]$在线上的距离。计算$A = [-1, 2]$面积公式的两边。
:::

::: exercise exr:arco-ball {level=2}
设$s_n = \mathcal{H}^{n-1}(S^{n-1})$。利用$f(x) = |x|$下的余面积公式，推出$\omega_n = \frac{s_n}{n}$。取$f(x) = x_1$和$n \ge 2$，证明$\omega_n = \omega_{n-1} \int_{-1}^1 (1 - t^2)^{(n-1)/2} \, dt$。由$\omega_2 = \pi$求出$\omega_3$和$s_3$。
:::

::: exercise exr:arco-riesz {level=2}
设$B$为$\mathbb{R}^m$的单位球，$u \colon B \to \mathbb{R}$在$u(0) = 0$上满足利普希茨条件，$M$是$u$的图像。对于哪些$s \ge 0$，$\int_M |z|^{-s} \, d\mathcal{H}^m(z)$是有限的？计算$m = 2$和$u(x) = |x|$情形下的值。
:::

::: exercise exr:arco-critical {level=2}
设函数$u \colon \mathbb{R}^2 \to \mathbb{R}$。设$Z$为$u$可微且满足$Du = 0$的点的集合。

1. 对几乎每一个 $t$ 成立 $\mathcal{H}^1(Z \cap \{u = t\}) = 0$。
2. 集合$u(Z)$的测度不一定为$0$。设$C$是由满足$a_k \in \{0, 1\}$的数$\sum_{k \ge 1} a_k 3^{-k}$组成的集合（其中对每个 k 有 a_k∈{0,1}）。在点$\sum_k (a_k, b_k) 3^{-k}$处，根据$C \times C$取定$v = \sum_k (2a_k + b_k) 4^{-k}$。按@thm:lipf-whitney的方式把$v$扩充。
:::

::: exercise exr:arco-crofton {level=2}
设$\Gamma$是平面上若干线段的有限并集。其中任意两条线段至多有一个交点。设$\ell$为总长度。证明
$$ \int_{S^1} \int_{e^\perp} \mathcal{H}^0 \big( \Gamma \cap \pi_e^{-1}(q) \big) \, d\mathcal{H}^1(q) \, d\sigma(e) = 4 \ell . $$
从一条线段开始。与凸多边形的结果@thm:arco-cauchy作比较。克罗夫顿研究了随机画出的直线的此类平均值[@crofton1868]。
:::

::: exercise exr:arco-pappus {level=2}
让 $H = \{ (\rho, z) : \rho > 0 \}$ 绕 $z$ 轴（相对于 $\mathbb{R}^3$）旋转。让 $A \subset H$ 与 $0 < |A| < \infty$ 可测，且让 $\gamma \colon [a, b] \to H$ 是单射且利普希茨的，其长度为 $\ell > 0$。证明 $A$ 形成一个体积为 $2\pi \bar\rho_A |A|$ 的实体，且 $\gamma$ 的表面积为 $2\pi \bar\rho_\gamma \ell$，其中 $\bar\rho_A$ 和 $\bar\rho_\gamma$ 是到轴的平均距离。验证环面的情况。
:::

::: exercise exr:arco-graph-two {level=2}
设开集$U \subset \mathbb{R}^2$，映射$u = (v, w) \colon U \to \mathbb{R}^2$属于$C^1$类。用$|Dv|$、$|Dw|$和$\det Du$表示图$\{ (x, u(x)) \} \subset \mathbb{R}^4$的面积。对单位圆盘上的映射$u(z) = z^2$计算该面积。
:::

::: exercise exr:arco-quartic {level=2 compute=true}
设$u(x, y) = (x^2 - 1)^2 + y^2$。在$t = \frac14, 1, 2, 4$中，求@alg:arco-level-area对应的曲线$u = t$的长度。再用参数化$x^2 = 1 + \sqrt{t} \cos s$、$y = \sqrt{t} \sin s$计算这些长度。在直线上标出满足$|Du| \le 4 \sqrt{t (1 + \sqrt{t})}$的位置，并据此选择$\delta$。在哪个层级网格明显变差？为什么？
:::

::: exercise exr:arco-eilenberg-ball {level=2}
设$1 \le k < n$，函数$f(x) = (x_1, \dots, x_k)$。对$\mathbb{R}^n$的单位球和$s = n$分别求@eq:arco-eilenberg左右两边之商。计算$(n, k) = (2, 1)$和$(3, 1)$两种情形下的商。证明该商小于$1$，且任意满足$0 < |A| < \infty$的可测集$A$都具有相同的商。
:::

::: exercise exr:arco-tube-boundary {level=3}
设$F \subset \mathbb{R}^n$是非空且紧致的，$d(x) = d(x, F)$和$V(r) = |\{d \le r\}|$。

1. 对几乎每个$r > 0$，等式$V'(r) = \mathcal{H}^{n-1}(\partial \{d \le r\})$成立。
2. 设$F$为有限且$P(r) = \mathcal{H}^{n-1}(\{d = r\})$。证明$r^{1-n} P(r)$在$r > 0$上是非递增的。
:::

::: exercise exr:arco-superlevel {level=3}
设$u \colon \mathbb{R}^n \to [0, \infty)$，对所有$t > 0$都有$V(t) = |\{u > t\}|$为有限值；又设$Du \ne 0$在$\{u > 0\}$上几乎处处成立。证明：$V$在每个区间$[a, b]$上满足$0 < a < b$时绝对连续；并且
$$ -V'(t) = \int_{\{u = t\}} \frac{1}{|Du|} \, d\mathcal{H}^{n-1} \qquad \text{for almost every } t > 0 . $$ {#eq:arco-superlevel}
检查$u(x) = \max(0, 1 - |x|^2)$在$\mathbb{R}^3$中的出现情况。如果$V$在正测度的水平集上作用于$Du = 0$，会发生什么？
:::

::: exercise exr:arco-lean {level=3 lean=true}
设映射 $f$将可测集 $S \subset \mathbb{R}^n$映射到 $\mathbb{R}^n$，在 $S$内的每一点处具有一阶单射导数 $f'(x)$。用 Lean 与 Mathlib 证明：对任意 $g \ge 0$有 $\int_{f(S)} g = \int_S |\det f'(x)| \, g(f(x)) \, dx$，且若 $f(S)$可测，则 $S$的测度为 $0$。
:::

::: exercise exr:arco-weyl {level=4 source=weyl1939b}
设$M \subset \mathbb{R}^3$是$C^\infty$类的紧嵌入曲面，具有光滑单位法向量场$N$。令$K(p)$为$dN_p \colon T_pM \to T_pM$的行列式，令$\varepsilon$为@thm:vbd-tubular中给出的正数。对$0 < r < \varepsilon$证明
$$ |\{ x : d(x, M) \le r \}| = 2r \, \mathcal{H}^2(M) + \frac{2 r^3}{3} \int_M K \, d\mathcal{H}^2 . $$ {#eq:arco-weyl}
检查半径为$a$的球面。环面对$\int K$有何说明？
:::

## 谈谈它

1. 为何面积公式要计点？若不计点会失去什么？
2. 面包表面有一个一定的面积。你如何用影子来测量它？如果面包有个洞呢？
3. 在什么意义上，余面积公式是菲比尼定理？

项目：从远处沿$20$个随机方向给一块凸石头拍照。用@thm:arco-cauchy估算它的面积，再想第二种方法来检验结果。
