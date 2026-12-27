---
title: 练习
---

::: exercise exr:sst-c1-distance {level=1}
1. 求$f(x) = \frac x2$和$g(x) = \frac x2 + 0.01 \sin 10x$在$[0, 1]$上的$d_1(f, g)$。
2. 求$f(x) = x^2$和$g(x) = x^2 + \delta x^2(1 - x)$在$[0, 1]$上的$d_1(f, g)$，其中$\delta > 0$。
3. 对于具有提升$F(x) = 2x$和$G(x) = 2x + 0.05 \sin 2\pi x + 1$的圆映射，求$d_1(f, g)$。
:::

::: exercise exr:sst-cat-fixed {level=1}
通过求解$(A - I)x \in \mathbb{Z}^2$得到$x \in [0, 1)^2$，证明$0$是猫映射唯一的不动点。与$|\det(A - I)|$比较。
:::

::: exercise exr:sst-cat-fifth {level=1}
计算点$(\frac15, 0)$在猫映射下的轨道，并求其最小周期。这条轨道上有多少个点在网格$G_5$上？
:::

::: exercise exr:sst-linear-line {level=1}
设$f(x) = x + a x(1 - x)$是$[0, 1]$上的映射，其中$0 < |a| < 1$。

1. 证明$f$是$[0, 1]$上的递增微分同胚，并求其不动点及相应的乘子。
2. 由@thm:sst-interval推出$f$是结构稳定的。当$a > 0$时，哪个端点吸引轨道？
3. 为何排除情形$a = 0$？
:::

::: exercise exr:sst-cat-period-two {level=2}
1. 求猫映射的$A^2 - I$，并求其行列式。
2. 求$[0, 1)^2$中$(A^2 - I)x \in \mathbb{Z}^2$的五个解。
3. 证明除$0$以外的四个解构成两个最小周期为$2$的轨道。
:::

::: exercise exr:sst-cubic {level=2}
$f(x) = x + x^3$的不动点$0$不是双曲的。对$\varepsilon \in \mathbb{R}$，设$g_\varepsilon(x) = x + x^3 - \varepsilon x$。

1. 证明 $d_1(f, g_\varepsilon) = 2|\varepsilon|$ 在 $[-1, 1]$ 上成立。
2. 对于$0 < \varepsilon < 1$，在$[-1, 1]$中求$g_\varepsilon$的不动点，并证明它们是双曲型的。哪些是吸引的？
3. 对于$\varepsilon < 0$，证明$0$是$g_\varepsilon$在$[-1, 1]$内的唯一不动点。得出结论：@thm:sst-persistence的结论在$0$处失效：靠近$0$的不动点个数不稳定。
:::

::: exercise exr:sst-pendulum-connection {level=2}
设$x' = y$，$y' = -\sin x - \varepsilon y$，其中$\varepsilon \ge 0$，并设$E(x, y) = \frac12 y^2 - \cos x$。

1. 对于$\varepsilon = 0$，证明曲线$y = \pm 2\cos(x/2)$、$-\pi < x < \pi$都是不变的，并且它们都是鞍点$(-\pi, 0)$与$(\pi, 0)$之间的鞍点连接。
2. 对于 $\varepsilon > 0$，证明 $\frac{d}{dt} E = -\varepsilon y^2$，并且不存在从 $(-\pi, 0)$ 到 $(\pi, 0)$ 或返回的轨道。
3. 未阻尼单摆在一个包含$[-\pi, \pi] \times [-2, 2]$的区域上是否结构稳定？
:::

::: exercise exr:sst-doubling-first-order {level=2}
对小$\varepsilon$，设$F_\varepsilon(x) = 2x + \varepsilon \sin 2\pi x$，并设$H_\varepsilon = I + u_\varepsilon$为@thm:sst-expanding中的共轭。

1. 写出$u_\varepsilon = \varepsilon u_1 + O(\varepsilon^2)$，并从@eq:sst-expanding-equation推导出$2u_1(x) - u_1(2x) = \sin 2\pi x$。
2. 用级数$u_1(x) = \sum_{k \ge 0} 2^{-k-1} \sin(2^{k+1} \pi x)$求解此方程，并证明该级数一致收敛。
3. $u_1$的最大值约为$0.665$。将$0.12 \cdot 0.665$与$h(x) - x$在@fig:sst-expanding中所示的最大值$0.0635$比较，并解释二者的差异。
:::

::: exercise exr:sst-gradient-torus {level=2}
设$V(x, y) = \cos 2\pi x + \cos 4\pi y$在环面上。

1. 找出$V$的八个临界点，并将它们分类为极大值点、极小值点或鞍点。
2. 求梯度流中鞍点的稳定流形和不稳定流形。
3. 证明梯度流是一个Morse-Smale系统。
:::

::: exercise exr:sst-persistence-family {level=2}
对于@ex:sst-fold-family中的族$f_\mu(x) = x + 0.2(\mu + x - x^3)$：

1. 由@eq:sst-branch导出$p'(\mu) = 1/(3p^2 - 1)$，再通过对$\mu = p^3 - p$求导得到。
2. 在$\mu = 0$处，不动点$p = 1$有$L = (f'(1) - 1)^{-1}$。用@eq:sst-move估计它在$\mu = 0.01$时移动多远，并与$p'(0) \cdot 0.01$比较。
3. 证明：$f_\mu$的不动点$p$是吸引的，当且仅当$1/\sqrt3 < |p| < \sqrt{11/3}$。
:::

::: exercise exr:sst-periodic-persistence {level=3}
设$f$是开集$U \subseteq \mathbb{R}^n$上的$C^1$映射，$p$是它的一个最小周期为$k$的双曲周期点。

1. 设$K \subseteq U$为紧集，且在$f^j(K) \subseteq U$上满足$j < k$。证明：对任意$\eta > 0$，存在$\varepsilon > 0$，使得当$d_1(f, g) < \varepsilon$在$K \cup f(K) \cup \cdots \cup f^{k-1}(K)$的邻域上成立时，$d_1(f^k, g^k) < \eta$在$K$上成立。利用链式法则以及$Df$在紧集上的均匀连续性。
2. 推出：若$g$在$p$的轨道附近是$C^1$（C¹）接近$f$的，则它在$p$附近有一个最小周期为$k$的双曲周期点。
:::

::: exercise exr:sst-homoclinic-dense {level=3}
对于猫映射，将每个$m \in \mathbb{Z}^2$写成$m = a(m) e_u + b(m) e_s$。

1. 证明不稳定直线上的点$a(m) e_u$模$\mathbb{Z}^2$后，也是过$0$的稳定直线上的点。所以它是$0$的同宿点，除非它在$T^2$中等于$0$。
2. 证明：当$\alpha/\beta$为无理数时，$a(m) = \alpha m_1 + \beta m_2$成立，并由此推出数$a(m)$在$\mathbb{R}$中稠密。
3. 利用@prop:sst-cat-dense-lines，证明$0$的同宿点在$T^2$中是稠密的。
:::

::: exercise exr:sst-expanding-reversing {level=3}
设$f$是圆上的$C^1$映射，具有$f' < -1$，次数为$d \le -2$。

1. 证明@thm:sst-expanding的证明中出现的算子$S$仍是压缩映射。
2. 证明对每个$n$，$H_n = F^n/d^n$都是递增的，并完成$f$与$E_d$共轭的证明。
3. 对$d = -2$且$F(0) = 0$的情形，找出起$[0, c)$和$[c, 1)$作用的两段弧，它们出现在@eq:sst-coding中。
:::

::: exercise exr:sst-upright-torus {level=3}
把环面竖直立起，设高度为$V(\theta, \varphi) = (R + r\cos\varphi) \sin\theta$，其中$R > r > 0$，以角度$(\theta, \varphi)$为环面上的坐标。取梯度流$\theta' = -\partial_\theta V$，$\varphi' = -\partial_\varphi V$。

1. 求$V$的四个临界点，及其对应的函数值和类型。
2. 证明圆$\varphi = \pi$是不变的，并且它由两个鞍点和两条鞍点连接组成。
3. 对小的$\delta \ne 0$，设$V_\delta = V + \delta \sin\varphi$，即略微倾斜的高度。证明$V_\delta$仍有四个非退化临界点，并解释为什么第2部分的论证不再适用。
:::

::: exercise exr:sst-anosov {level=4 source=anosov1967}
阿诺索夫的专著@anosov1967证明了以他的名字命名的系统的结构稳定性。

1. 写出阿诺索夫对微分同胚和流分别给出的U系统定义，并验证猫映射是一种U系统。
2. 找出他关于测地流的定理。他要求曲率满足什么条件？为什么这个条件能给出U系统？
3. 把他关于结构稳定性的证明与@thm:sst-cat-map的证明作比较。在比较中，他的证明用哪一步代替了提升映射的周期性？
:::

::: exercise exr:sst-peixoto-paper {level=4 source=peixoto1962}
佩索托的论文@peixoto1962证明了以@thm:sst-peixoto表述的定理。

1. 他提出的主要定理是什么？他对奇点、闭轨线和分离轨线施加了哪些条件？
2. 他在向量场空间上使用哪种拓扑？这种拓扑与$C^1$距离相比如何？
3. 佩索托通过把向量场作微小改动来证明稠密性。描述他如何改动以消除鞍点连接，并与@prop:sst-saddle-connection比较。
:::

::: exercise exr:sst-compute-periods {level=2 compute=true}
使用软件包`torus`，或用你自己的程序@alg:sst-cat-period，完成下面各题。

1. 对$2 \le N \le 200$中的$N \times N$网格，计算猫映射的周期。验证它等于$N \ge 3$时皮萨诺周期$\pi(N)$的一半，并找出最大周期，以及这个最大周期出现在哪个$N$。
2. 由卡西尼恒等式$F_{m+1}F_{m-1} - F_m^2 = (-1)^m$证明$F_{m-1}^2 \equiv (-1)^m$模$F_m$，再推出$M^m \equiv F_{m-1} I$模$F_m$；并证明：当$m$为偶数时，$F_m \times F_m$网格上的周期整除$m$；当$m$为奇数时，该周期整除$2m$。
3. 计算$N = 55$、$89$、$144$、$233$和$377$时的周期，并与第2部分比较。
:::

::: exercise exr:sst-lean {level=2 lean=true}
在Lean中定义猫矩阵为`!![2, 1; 1, 1]`，类型为`Matrix (Fin 2) (Fin 2) ℤ`。证明其行列式为$1$与`Matrix.det_fin_two_of`，其平方为`!![5, 3; 3, 2]`与`Matrix.mul_fin_two`，且$\det(A^2 - I) = -5$。
:::
