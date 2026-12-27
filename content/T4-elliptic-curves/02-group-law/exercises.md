---
title: 练习
---

::: exercise exr:glaw-double-three-five {level=1}
在$y^2 = x^3 - 2$上，用@eq:glaw-short-add计算$P = (3, 5)$的$2P$。检查结果是否在曲线上。
:::

::: exercise exr:glaw-37a-inverse {level=1}
在$y^2 + y = x^3 - x$中求$(2, -3)$的逆点。验证两个点都在曲线上。
:::

::: exercise exr:glaw-delta-32a {level=1}
对$y^2 = x^3 - x$计算$b_2$、$b_4$、$b_6$、$b_8$、$c_4$、$c_6$、$\Delta$和$j$。它的实数图有多少个连通分支？
:::

::: exercise exr:glaw-collinear-sum {level=1}
证明：$E(K)$中的三点$P$、$Q$、$R$计重数共线，当且仅当$P + Q + R = O$。由此推出$P * Q = -(P + Q)$。
:::

::: exercise exr:glaw-lean-delta {level=1 lean=true}
在 Mathlib 中，环$R$上的 Weierstrass 方程是一个`WeierstrassCurve R`，它的判别式`WeierstrassCurve.Δ`按@def:glaw-discriminant中的定义给出。在$\mathbb{Q}$上定义曲线$y^2 = x^3 - x$，并通过展开定义、调用`norm_num`来证明其判别式为 64。
:::

::: exercise exr:glaw-37a-multiples {level=2}
在$y^2 + y = x^3 - x$上令$P = (0, 0)$。从@ex:glaw-37a-multiples的$2P = (1, 0)$和$3P = (-1, -1)$出发，用@prop:glaw-formulas计算$4P$、$5P$和$6P$。
:::

::: exercise exr:glaw-xy-weierstrass {level=2}
通过配方和凑立方，把$y^2 + xy = x^3 - 1$化为$Y^2 = X^3 - 27c_4X - 54c_6$的形式。计算其判别式和 j 不变量，并验证$\Delta$的变化倍数与@prop:glaw-delta-scale预测的倍数一致。
:::

::: exercise exr:glaw-j-zero-f7 {level=2}
在$\mathbb{F}_7$上，找出所有满足$j = 0$的椭圆曲线，在$\mathbb{F}_7$上同构意义下分类。证明它们就是$y^2 = x^3 + b$，其中$b \in \{1, \dots, 6\}$，并计算每条曲线的点数。
:::

::: exercise exr:glaw-order-f5 {level=2}
在$\mathbb{F}_5$上的曲线$y^2 = x^3 + x + 1$上，计算倍数，证明$(0, 1)$的阶是9。然后不做新的计算，求出$(2, 1)$和$(3, 4)$的阶。
:::

::: exercise exr:glaw-flex-order-three {level=2}
设$E$是$K$上的椭圆曲线，$P \in E(K)$且$P \neq O$。证明：$P$是拐点，当且仅当$3P = O$。求$y^2 = x^3 + 1$的有理拐点，并用@prop:glaw-e1-z6验证。
:::

::: exercise exr:glaw-sum-cubes-26 {level=2}
由于$26 = 3^3 + (-1)^3$，三次方程$u^3 + v^3 = 26$有有理点$(3, -1)$。将它映射到@prop:glaw-fermat-cubic的模型，在那里加倍，再映射回来。证明 26 是两个正有理数的立方和。
:::

::: exercise exr:glaw-assoc-thousand {level=2 compute=true}
在$y^2 = x^3 - 2$上取1000个随机的三元组$A$、$B$、$C$，其中每个是$P = (3, 5)$的倍数$kP$，且$-10 \le k \le 10$。用精确有理数运算检验$(A + B) + C = A + (B + C)$。$30P$的$x$坐标在分数线上下各有多少位小数？
:::

::: exercise exr:glaw-cayley-bacharach-distinct {level=3}
设$K$是一个满足$2 \neq 0$的域，$F_1$和$F_2$是$K$上没有公因子的三次型，它们共同在$\mathbb{P}^2(K)$的九个不同点处为零。(a) 证明这九点中没有四点共线。(b) 证明其中没有七点在一条二次曲线上。在(b)中转到$\overline{K}$上，并使用@prop:cubc-bezout-conic。(c) 推出：经过其中八点的每条三次曲线都经过第九点。
:::

::: exercise exr:glaw-delta-scale {level=3}
证明@prop:glaw-delta-scale。(a) 把每种变换写成平移、剪切和缩放的组合。(b) 计算$b_i$在每种变换下的变化。(c) 由此推出任意特征下$c_4$、$c_6$和$\Delta$的规则。
:::

::: exercise exr:glaw-j-classifies {level=3}
完成@thm:glaw-j-classifies的证明：对代数闭域$K$上具有相同 j 不变量且$ab \neq 0$的简式，找出满足$u^4 = a/a'$和$u^6 = b/b'$的$u$。然后举例说明：在$\mathbb{Q}$上，当$ab \neq 0$时该命题不成立。
:::

::: exercise exr:glaw-real-circles {level=3}
设$E$是$\mathbb{R}$上的$y^2 = x^3 + ax + b$。证明$E(\mathbb{R})$是$\mathbb{R}/\mathbb{Z}$或$\mathbb{R}/\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$。(a) 证明$E$的格$\Lambda$满足$\bar\Lambda = \Lambda$。(b) 证明实点来自满足$\bar z - z \in \Lambda$的$z$。(c) 分别在$\Lambda$为矩形时和非矩形时，求出$\mathbb{C}/\Lambda$的这个子群。(d) 把这两种情况与$\Delta$的符号对应起来。
:::

::: exercise exr:glaw-poincare {level=4 source=poincare1901}
庞加莱以三次曲线上的任意有理点作为起点。设$E$是$\mathbb{Q}$上的椭圆曲线，零元为$O$，且$T \in E(\mathbb{Q})$。(a) 证明$P \oplus Q = T * (P * Q)$使$E(\mathbb{Q})$成为以$T$为零元的阿贝尔群。(b) 证明$P \oplus Q = P + Q - T$，且$P \mapsto P - T$是从$(E(\mathbb{Q}), \oplus)$到$(E(\mathbb{Q}), +)$的同构。(c) 由此推出：群的结构与零元的选择无关。
:::

::: exercise exr:glaw-nagell {level=4 source=nagell1928}
设$C$是一条非奇异三次曲线，它有一个不是拐点的有理点$P$。(a) 证明$P$处的切线与$C$交于有理点$Q \neq P$。(b) 取坐标使$Q = [0 : 1 : 0]$，并证明$F = y^2L + yM + N$，其中$L$、$M$、$N$分别是$x$和$z$上的1次、2次和3次型。(c) 证明$4LF = (2Ly + M)^2 - G$，其中$G = M^2 - 4LN$是4次型；并证明$G$在$\mathbb{P}^1$上对应于过$Q$和$P$的直线的点处为零。(d) 设$\eta^2 = g(x)$，其中四次式$g$有单有理根$r$。证明$x = r + 1/t$把它变成$t$中的三次方程，并把该三次方程化为 Weierstrass 形式。
:::
