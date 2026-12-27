---
title: 练习
---

::: exercise exr:hors-itinerary {level=1}
设$p = (0.1, 0.8)$，设$f$为@def:hors-horseshoe的马蹄映射。

1. 计算 $f(p)$、$f^2(p)$、$f^3(p)$ 和 $f^{-1}(p)$，并证明 $f^{-1}(p)$ 在 $S$ 中没有原像。
2. @fig:hors-opening 四个盒子中哪一个包含 $p$？给出 $f^k(p)$ 访问的条带的符号 $s_{-1}$、$s_0$、$s_1$、$s_2$ 和 $s_3$。
3. 证明$p$的正向轨道永远停留在$S$内，并且$f^k(p)$通过$(\frac{3}{10}, \frac{9}{10})$趋近于周期为$2$的轨道。
:::

::: exercise exr:hors-henon-inverse {level=1}
1. 通过复合验证 $H^{-1}$ 与 @eq:hors-henon 的乘积是 $H$ 的逆元，左右两边均成立。
2. 验证 $L \circ H = F \circ L$ 对于 $L(x, y) = (ax, ay/b)$ 和 $F$ 以及 @eq:hors-henon-f，并验证 $L \circ H^{-1} = F^{-1} \circ L$。
3. 对于$a = 1.4$和$b = 0.3$，计算$H(0, 0)$、$H^2(0, 0)$和$H^{-1}(0, 0)$。
:::

::: exercise exr:hors-henon-fixed {level=1}
1. 兰兰证明：$H$的不动点是满足$a x^2 + (1 - b) x - 1 = 0$的点$(x, bx)$，且当$4a \ge -(1 - b)^2$成立时，$a \ne 0$恰好存在。
2. 计算$a = 1.4$和$b = 0.3$，并与@ex:hgr-henon比较。
3. 证明$F$的不动点是满足$u^2 + (1 - b) u - a = 0$的点$(u, u)$，并计算$a = 5$和$b = 0.3$的情况。
:::

::: exercise exr:hors-period-two {level=2}
1. 求马蹄中满足$f^2(p) = p$的点，并求它们的编码。
2. 有多少个点具有$f^4(p) = p$，其中有多少个点具有素周期$4$，这些点形成了多少个轨道？
3. 找出重复代码$0001$的点，使用方法@ex:hors-period-three。
:::

::: exercise exr:hors-linear-dimension {level=2}
改变马蹄，使其按$4$拉伸、按$5$压缩：$V_0 = [0, \frac14] \times [0, 1]$，$V_1 = [\frac34, 1] \times [0, 1]$，以及在$V_0$上取$f(x, y) = (4x, \frac15 y)$，在$V_1$上取$(4 - 4x, 1 - \frac15 y)$。

1. 证明 $\Lambda = C' \times C''$，其中 $C'$是通过保留外侧四分之一构造出的康托尔集，$C''$是通过保留外侧五分之一构造出的康托尔集。
2. 由$2$个自身缩放$r$倍构成的康托尔集，其相似维数为$\log 2 / \log(1/r)$。计算$C'$和$C''$以及它们的和的相似维数。
3. 证明$f$在$\Lambda$上仍与双向移位共轭。
:::

::: exercise exr:hors-cat-cones {level=2}
设$A$为猫映射的矩阵，$F_k$为斐波那契数列，$F_0 = 0$、$F_1 = 1$。

1. 证明$A^n$的行是$(F_{2n+1}, F_{2n})$和$(F_{2n}, F_{2n-1})$，且$A^n C$在$C$象限的边的斜率趋近于$S = (\sqrt5 - 1)/2$。
2. 用范数$\lvert v_1 \rvert + \lvert v_2 \rvert$，证明对$\{ v_1, v_2 \ge 0 \}$中的$v$有$\lVert A v \rVert \ge 2 \lVert v \rVert$，并且$A^{-1}$把$\{ v_1 \ge 0 \ge v_2 \}$映射到自身，且满足$\lVert A^{-1} v \rVert \ge 2 \lVert v \rVert$。
3. 说明第2部分如何给出猫映射的、类似于@prop:hors-cones的不变锥判别法。
:::

::: exercise exr:hors-jacobian {level=2}
1. 证明在每一点处 $\det DH(x, y) = -b$ 成立，且 $\det DF = -b$ 也成立。
2. 用鞋带公式计算赫诺四边形$Q$的面积@fig:hors-henon-attractor，以及$H^5(Q)$的面积。
3. 通过追踪一个小正方形的顶点，说明为什么当$b > 0$时$H$反转定向。
:::

::: exercise exr:hors-henon-period-two {level=2}
1. 证明$F$具有素周期$2$当且仅当$4a > 3(1 - b)^2$，且此时$u_0 + u_1 = 1 - b$和$u_0 u_1 = (1 - b)^2 - a$成立。
2. 计算$a = 5$和$b = 0.3$的轨道，并与第9.5节中@alg:hors-periodic的输出结果进行比较。
3. 计算$H$在$a = 1.4$和$b = 0.3$下的周期为$2$的轨道，并验证其周期为$2$。
:::

::: exercise exr:hors-henon-expansive {level=2}
1. 设$a$满足@eq:hors-threshold。证明$F$在$\Lambda_F$上是扩张的，扩张常数可取最大范数下任意满足$c < 2m$的常数。
2. 计算 $2m$ 对于 $a = 5$、$b = 0.3$，以及对 $a = 10$、$b = 0.3$。
3. 为什么不可能有大于$2R$的常数（使上述结论成立）？
:::

::: exercise exr:hors-model {level=2}
采用第9.6节的模型，包含$\kappa = 2$、$\delta = 0.2$和$N = 1$。

1. 求最小的$n$，然后求$M$、$D_0$、$D_1$、$F(D_0)$和$F(D_1)$。
2. 求$F$在$D_1$中的不动点及其在$f$下的轨道。它的周期是多少？
3. 找出$F$的周期为$2$的点，其轨道经过$D_0$和$D_1$。
:::

::: exercise exr:hors-compute {level=2 compute=true}
使用`horseshoe`（@alg:hors-periodic，@alg:hors-henon）包中的函数`Orbit`、`Periodic`和`Boxes`，以及$a = 5$和$b = 0.3$。

1. 使用代码$0011$、$0111$和$0001$计算轨道及其残差。
2. 对$n \le 12$统计满足$F^n(z) = z$的点的个数，并与$2^n$比较。对$b = -0.3$和$n \le 4$重复。
3. 运行 `Boxes`，容差为 $0.01$，针对 $n = 1, 2, 3$，统计方块数量和不同的编码。`Orbit`报告了 $a = 4$的什么结果？
:::

::: exercise exr:hors-lean {level=2 lean=true}
在 Lean 中，定义赫诺映射以及@eq:hors-henon所示的映射作为参数为`a b : ℝ`的函数`ℝ × ℝ → ℝ × ℝ`。证明对于`b ≠ 0`，每一个都是另一个的左逆和右逆。将这对映射以`Prod.mk.injEq`拆分，并分别以`field_simp`和`ring`完成每个坐标。
:::

::: exercise exr:hors-two-branches {level=3}
设$I = [c, d]$，设$I_0, I_1 \subset I$为不相交的闭区间，存在仿射映射$g_i$，将$I_i$映射到$I$，其斜率的模至少为$\kappa > 1$。

1. 证明点集$K$——即属于$I$且在其关于$g = g_0 \cup g_1$的轨道下始终保留在$I_0 \cup I_1$内的点——是紧致的，并且没有内点。
2. 证明与@lem:hors-tent-itinerary类似的结论：轨道符号序列映射是从$K$到$\Sigma_2$的同胚。
3. 这完成了对@thm:hors-smale-birkhoff在模型中的证明。
:::

::: exercise exr:hors-cones {level=3}
完成@prop:hors-cones的证明：根据条件（S）构造$E^s_p \subset C^s$，证明它是一条具有$Df(p) E^s_p = E^s_{f(p)}$的直线，并证明$\lVert Df^n(p) v \rVert \le \mu^{-n} \lVert v \rVert$对$v \in E^s_p$成立。
:::

::: exercise exr:hors-henon-bound {level=3}
设$a$满足@eq:hors-threshold，设$u$和$u'$是$\Lambda_F$中的轨道，其码分别为$s$和$s'$，在位置$\lvert k \rvert \le n$处一致。

1. 证明$e_k = \lvert u_k - u'_k \rvert$对所有$k$满足$e_k \le 2R$，且$e_k \le \theta \max(e_{k-1}, e_{k+1})$对$\lvert k \rvert \le n$成立。
2. 推导出$e_k \le 2R \theta^{n + 1 - \lvert k \rvert}$对于$\lvert k \rvert \le n$成立，并且点$(u_0, u_{-1})$与点$(u'_0, u'_{-1})$之间的距离最多为$2R\theta^n$。
3. 利用第2部分直接证明码$h$的@thm:hors-henon的逆是连续的，并且对具有给定符号$s_{-n}, \ldots, s_{n-1}$的点集$\Lambda_F$的直径进行有界估计。
:::

::: exercise exr:hors-hyperbolic-limit {level=3}
在@prop:hors-cones的假设下，证明对每个满足$v \ne 0$的$v \in C^u$，过$Df^n(f^{-n}(p)) v$的直线收敛到$E^u_p$（当$n \to \infty$时），且收敛是几何速率的。利用这一点证明$E^u_p$连续依赖于$p$，而不使用@thm:hors-hyperbolic的第2部分。
:::

::: exercise exr:hors-smale-source {level=4 source=smale1965}
阅读斯马尔关于具有许多周期点的微分同胚的论文。将他的马蹄形结构与@def:hors-horseshoe进行比较。他如何得到与移位映射的共轭？他由此推导出具有横截同宿点的微分同胚的周期点具有什么性质？
:::

::: exercise exr:hors-henon-source {level=4 source=henon1976}
阅读亨诺（Hénon）关于以他名字命名的映射的论文。将他的映射与@eq:hors-henon进行比较，并对比其参数与@fig:hors-henon-attractor中的参数。编写一个简短的程序，验证他的四边形被映射到自身，描述他在放大吸引子时所观察到的现象。
:::
