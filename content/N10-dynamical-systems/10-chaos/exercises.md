---
title: 练习
---

::: exercise exr:chao-tripling-exponent {level=1}
设圆上的$E(x) = 3x \bmod 1$。

1. 证明每一个点的李亚普诺夫指数为$\log 3$。
2. 将@ex:chao-doubling-entropy作适当调整，以证明$h(E) = \log 3$。
:::

::: exercise exr:chao-rotation-entropy {level=1}
1. 证明$f(x) = x/2$在$[0, 1]$上具有$d_n = d$，并推得$h(f) = 0$。
2. 证明：一个紧致度量空间上的映射$f$，对所有$x, y$满足$d(f(x), f(y)) \le d(x, y)$，则具有$h(f) = 0$。
:::

::: exercise exr:chao-identity {level=1}
每个映射满足@def:chao-devaney的三个条件中的哪一条？

1. $[0, 1]$上的恒等映射。
2. 圆的旋转$R_{1/3}$。
3. $\mathbb{R}$上的映射$x \mapsto 2x$。
:::

::: exercise exr:chao-exponent-periodic {level=1}
1. 求帐篷映射和$L(x) = 4x(1 - x)$每个不动点的李雅普诺夫指数。
2. 设 $\mu = 3.2$。求不动点 $p_\mu$的指数，并说明它是否吸引。
3. 证明一个超稳定周期，即包含 $f_\mu$ 的转折点 $\frac12$ 的周期，其指数在 @eq:chao-mean-log 的意义下为 $-\infty$。
:::

::: exercise exr:chao-doubling-devaney {level=2}
设$D$是圆上的二倍映射。

1. 证明$D^n$将每条弧$[j 2^{-n}, (j + 1) 2^{-n}]$映射到圆上。
2. 推导出$D$是拓扑传递的，且结合@prop:orb-doubling-periodic可知$D$在Devaney意义下是混沌的。
3. 找出一个在$D$的敏感依赖定义中起作用的$\delta$。
:::

::: exercise exr:chao-tent-laps {level=2}
1. 证明$\ell(T^n) = 2^n$对于帐篷映射成立。
2. 设$f$是单峰映射，转折点为$c$，且$f(c) \le c$。证明对所有$n$有$\ell(f^n) = 2$，并推出$h(f) = 0$。对哪些$\mu$，该结论适用于$f_\mu$？
3. 对$f_4$手动运行@alg:chao-laps三步。
:::

::: exercise exr:chao-two-cycle-exponent {level=2}
对于$3 < \mu < 1 + \sqrt6$，逻辑斯蒂映射有一个吸引的$2$-周期，其乘子为$5 - (\mu - 1)^2$（@prop:logi-two-cycle）。

1. 证明其李雅普诺夫指数为$\frac12 \log |4 + 2\mu - \mu^2|$。
2. 找出它在哪些参数下是$0$，以及在哪个参数下是$-\infty$。
3. 与@fig:chao-lyapunov-logistic比较。
:::

::: exercise exr:chao-middle-half {level=2}
去掉$[0, 1]$的中间开的一半，保留$[0, \frac14]$和$[\frac34, 1]$，并对每一段重复这一过程。令$C_{1/4}$为所有阶段的交集。

1. 证明$C_{1/4}$是$f_1(x) = x/4$和$f_2(x) = x/4 + \frac34$的吸引子。
2. 将@prop:chao-box-cantor作适当调整，以证明$\dim_B C_{1/4} = \frac12$。
:::

::: exercise exr:chao-kaplan-yorke {level=2}
1. 对@sec:chao-lyapunov中给出的猫映射、埃农映射和洛伦兹系统，计算$D_{KY}$。
2. 证明 $j \le D_{KY} < j + 1$ 在 @eq:chao-kaplan-yorke 中。
3. 一个平面映射的指数为$\lambda_1 > 0 > \lambda_2$，且$\lambda_1 + \lambda_2 < 0$。证明$1 < D_{KY} < 2$。$\lambda_1 + \lambda_2 < 0$对面积说明了什么？
:::

::: exercise exr:chao-henon-basics {level=2}
设$H$为@eq:chao-henon中的埃农映射，其中$b \ne 0$。

1. 证明$H$是平面到自身的双射，其反函数为$(x, y) \mapsto (y/b, \, x - 1 + a y^2/b^2)$。
2. 证明$\det DH = -b$处处成立，并推出每条具有指数的轨道都满足$\lambda_1 + \lambda_2 = \log |b|$。
3. 求$H$在$a = 1.4$和$b = 0.3$下的不动点。
:::

::: exercise exr:chao-lyapunov-compute {level=2 compute=true}
使用`chaos`包中的函数`Lyapunov`、`LyapunovFlow`和`KaplanYorke`（@alg:chao-lyapunov）。

1. 对$n = 10^3, 10^4, 10^5, 10^6$，计算埃农映射的指数。它们收敛得有多快？$\lambda_1 + \lambda_2$与$\log 0.3$有多接近？
2. 取步长$h = 0.01$和$0.005$，时间$1000$和$4000$，计算洛伦兹系统的指数。哪些数字是稳定的？
3. 分别计算两种情况下的$D_{KY}$，并把埃农映射的值与@fig:chao-box-counting中的盒计数作比较。
:::

::: exercise exr:chao-lean {level=2 lean=true}
在 Lean 中，用`def dbl (x : ℝ) : ℝ := 2 * x`在$\mathbb{R}$上定义映射$x \mapsto 2x$。证明第$n$次迭代在不动点$0$处的导数为$2^n$，即`HasDerivAt dbl^[n] (2 ^ n) 0`，其中`HasDerivAt.iterate`。再证明`dbl^[n] = fun x => 2 ^ n * x`，并由此推出每一点处的导数都相同。所以李雅普诺夫指数处处为$\log 2$。
:::

::: exercise exr:chao-banks-finite {level=3}
1. 设$X$是配备离散度量的有限集，$f$在其中作一个循环置换。证明$f$是传递的，周期点稠密，但没有敏感依赖性。@thm:chao-banks的证明中哪一步不成立？
2. 证明$x \mapsto 2x$在$(0, \infty)$上具有敏感依赖性，并且它与$\mathbb{R}$上一个不具有敏感依赖性的映射共轭。
3. 证明：紧度量空间上映射之间的共轭保持敏感依赖性。
:::

::: exercise exr:chao-entropy-power {level=3}
1. 设$(a_n)$是实数，且$a_{m+n} \le a_m + a_n$。证明$a_n/n \to \inf_n a_n/n$，它可能为$-\infty$。
2. 设$f$是紧度量空间上的连续映射，且$k \ge 1$。证明$h(f^k) = k \, h(f)$。
3. 推出逻辑斯蒂映射$f_\mu$具有$h(f_\mu^2) = 2 h(f_\mu)$，并求出$h(L^3)$。
:::

::: exercise exr:chao-doubling-shadowing {level=3}
设$D$是圆上的二倍映射。

1. 设$(y_k)_{0 \le k \le N}$为$\delta$-伪轨道，且$\delta < \frac18$。把$\tilde y_{k+1} = 2 \tilde y_k + e_k$写成$|e_k| \le \delta$，并证明$u_k = \sum_{j \ge 0} 2^{-(j+1)} e_{k+j}$给出一个真正的轨道$\tilde y_k + u_k$，它被$\delta$-跟踪。
2. 说明为什么有限伪轨道的跟踪轨道不必唯一，以及当伪轨道由$k \ge 0$索引且$\delta$很小时，为什么它是唯一的。
3. 程序用二进制浮点数计算$D$。它计算的是什么？它被哪条真正的轨道跟踪？
:::

::: exercise exr:chao-entropy-factor {level=3}
1. 证明帐篷映射满足$T \circ T = T \circ D$，因此$T$作为从圆到$[0, 1]$的映射，是从$D$到$T$的半共轭。
2. 利用@thm:chao-entropy-conjugacy证明$h(T) \le \log 2$。
3. 二进制数字给出从两个符号上的全移位到$D$的半共轭。它是共轭吗？
:::

::: exercise exr:chao-akm {level=4 source=adler1965}
Adler、Konheim 和 McAndrew 用开覆盖定义了熵。设$\mathcal{U}$是紧空间$X$的有限开覆盖，令$N(\mathcal{U})$为覆盖$X$所需的最少集合数，令$\mathcal{U}_n$为由满足$U_i \in \mathcal{U}$的集合$U_0 \cap f^{-1}(U_1) \cap \cdots \cap f^{-(n-1)}(U_{n-1})$构成的覆盖。

1. 证明$\lim \frac1n \log N(\mathcal{U}_n)$存在，且满足@exr:chao-entropy-power。
2. 设$h_{AKM}(f)$为这些极限对所有有限开覆盖取的上确界。在紧度量空间中，证明它与@def:chao-entropy一致，方法是用球覆盖并利用勒贝格数。
3. 不用度量，再次推导共轭下@thm:chao-entropy-conjugacy的不变性。
:::

::: exercise exr:chao-lorenz-paper {level=4 source=lorenz1963}
阅读洛伦兹1963年的论文。

1. 洛伦兹绘制了$z$的相继极大值，如@fig:chao-lorenz-map所示。证明：若区间上的连续映射在可导处处处满足$|g'| > 1$，且只有有限个尖角，则它没有吸引周期。这对洛伦兹系统意味着什么？
2. 洛伦兹用步长$0.01$和二阶方法进行了计算。改用欧拉法和步长$0.01$重做@fig:chao-opening。从同一初值出发，两种方法的结果在多久内一致？
3. 用@thm:chao-shadowing说明：为什么他的图即使这样仍然可信，以及为什么该定理不能直接用于洛伦兹系统。
:::
