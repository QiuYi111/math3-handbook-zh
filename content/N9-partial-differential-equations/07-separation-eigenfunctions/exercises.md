---
title: 练习
---

::: exercise exr:psv-rod-two {level=1}
在杆上求解热方程，其中$0 < x < \pi$，两端在$0$，初始条件为$\sin x + 3 \sin 2x$。在哪个时刻，第二波的大小是第一波的$1$%？
:::

::: exercise exr:psv-square-five {level=1}
求单位正方形的前五个不同的特征值及其重数。使用@eq:psv-box。
:::

::: exercise exr:psv-disc-data {level=1}
求单位圆盘内满足边界值$\cos^2\theta$的调和函数，写成$x$和$y$的多项式。然后把连续函数$g(\theta)$的解写成$r^m \cos m\theta$和$r^m \sin m\theta$的级数。为什么这个级数在$r < 1$时收敛？
:::

::: exercise exr:psv-p2 {level=1}
把$r^2 P_2(\cos\theta)$和$r^3 P_3(\cos\theta)$写成$x$、$y$、$z$的多项式，其中$z = r\cos\theta$。验证第一个函数是调和函数。单位球内哪个调和函数的边界值为$z^2$？
:::

::: exercise exr:psv-insulated {level=2}
杆$0 < x < L$的两端绝缘，即$u_x = 0$。设$g$在$[0, L]$上连续。用余弦级数求解热方程，并证明$u$在$t = 0$处连续。不用最大值原理，而用$K_t * G$由$\max |G|$界住这一事实，其中$K_t$是热核@eq:pht-kernel。证明$u$趋于$g$的平均值，并给出收敛速率。
:::

::: exercise exr:psv-rectangle-ab {level=2}
设$a \ge b$。求矩形$(0, a) \times (0, b)$的特征值。面积为$1$的矩形中，哪一个的$\lambda_1$最小？当$a$和$b$满足什么条件时，$\lambda_2$是二重的？若$a > b$，哪个乘积属于$\lambda_3$？
:::

::: exercise exr:psv-ball {level=2}
证明$\frac{\sin \pi r}{r}$在$0$处取值为$\pi$，并且是$\mathbb{R}^3$中单位球的特征函数，特征值为$\pi^2$。为什么$\lambda_1 = \pi^2$？
:::

::: exercise exr:psv-plucked {level=2}
一根长度为$L$的弦在中点被拉到高度$h$后释放。因此$g(x) = \frac{2h}{L} \min(x, L - x)$，初始速度为$0$。求对应的级数。证明它一致收敛，且@eq:psv-dalembert成立。$u$在哪里不可导？$u$在什么意义下解波方程？
:::

::: exercise exr:psv-trial-square {level=2}
在单位正方形上用$x(1 - x)y(1 - y)$作为试探函数。将此界限与$\lambda_1$比较。由此得到关于$\pi$的哪个界限？
:::

::: exercise exr:psv-poincare {level=3}
证明@prop:psv-poincare。从位于两平面之间空间中的一条线上取一个测试函数，用它的正弦级数。对于最后一个结论，设$(u_j)$是范数$D(u, u)^{1/2}$下的柯西序列。
:::

::: exercise exr:psv-dimension {level=3}
证明@prop:psv-dimension。设$p$和$q$是实系数多项式。令$p(\partial)$为微分算子，其中$\partial_i$代替了$x_i$。再令$[p, q] = (p(\partial) q)(0)$。证明这是$\mathcal{P}_l$上的内积，且$[r^2 s, q] = [s, \Delta q]$。第3部分用单位球中的格林第二恒等式。
:::

::: exercise exr:psv-addition {level=3}
设$Y_1, \dots, Y_{2l+1}$是次数为$l$的球谐函数的正交归一基。加法定理指出，对$\omega, y \in S$
$$ \sum_{j=1}^{2l+1} Y_j(\omega) Y_j(y) = \frac{2l+1}{4\pi} P_l(\omega \cdot y) . $$
通过直接计算验证$l = 1$。然后证明对所有$l$成立。
:::

::: exercise exr:psv-monotone {level=3}
证明@cor:psv-monotone。当各边绝缘时，矩形的特征值来自@prop:psv-rectangle中的余弦乘积，最低的是$0$。找出单位正方形内的一个矩形，使其绝缘边界下的第二个特征值小于正方形的第二个特征值。
:::

::: exercise exr:psv-neumann-cube {level=3}
@lem:psv-cube中的函数$N_1$计算各边绝缘的立方体的特征值个数。

1. 证明$N_0$和$N_1$遵循相同的法则@eq:psv-weyl。
2. 设 $n = 2$。证明 $N_1 - N_0 = 2\lfloor R \rfloor + 1$，并用 $N_0$ 和 $\lfloor R \rfloor$ 表示所有满足 $|m| \le R$ 的 $m \in \mathbb{Z}^2$ 的个数 $L(R)$。
3. 已知 $L(R) = \pi R^2 + o(R)$。求正方形情况下 $N_0$ 和 $N_1$ 的第二项，并比较其符号。
:::

::: exercise exr:psv-weyl-courant {level=4 source=weyl1912}
Weyl 研究积分算子，Courant 研究极小极大公式 [@courant1920]。对紧自伴算子$T$，设$\mu_1(T) \ge \mu_2(T) \ge \cdots$为其正特征值，按重数重复列出；若只有有限多个，则末尾补零。

1. 对$i, j \ge 1$，证明 Weyl 不等式$\mu_{i+j-1}(T_1 + T_2) \le \mu_i(T_1) + \mu_j(T_2)$。
2. 设$k \mu_k(T_1) \to A$，$k \mu_k(T_2) \to 0$，$k \mu_k(-T_2) \to 0$，且$k \to \infty$。证明$k \mu_k(T_1 + T_2) \to A$。所以算子的微小变化不改变这一规律。
3. 设$U \subset \mathbb{R}^2$有界且开。$0 < \rho \le 1$，设$\partial U$周围距离不超过$\rho$的点的集合面积至多为$C_0 \rho$。证明一个类似 Courant 所得到的误差界：
$$ \Big| N(\lambda) - \frac{|U| \lambda}{4\pi} \Big| \le C \sqrt\lambda \log \lambda \qquad (\lambda \ge 2) . $$
远离$\partial U$处用大正方形，靠近它处用小正方形，边长取$1, \frac12, \frac14, \dots$，最小约到$\frac{1}{\sqrt\lambda}$。
:::

::: exercise exr:psv-isospectral {level=4 source=gordonwebbwolpert1992}
Gordon、Webb 和 Wolpert 找到了两个不全等但有相同特征值的平面区域。Buser、Conway、Doyle 和 Semmler 为此类配对给出了一个证明 [@buserconwaydoylesemmler1994]。

设$T$是接近等边三角形的三角形，三边长分别为$a$、$b$、$c$，长度互不相同。把一个三角形沿其中一边粘贴上去，所得到的三角形是它关于该边的镜像。区域$U$是由七个三角形拼成的集合的内部。把$1$、$2$、$4$分别沿$a$、$b$、$c$粘贴到三角形$0$上。再把$6$沿$c$粘贴到$1$上，$5$沿$a$粘贴到$2$上，$3$沿$b$粘贴到$4$上。区域$U'$用$0'$按同样方法构造，但第二步改为：$6'$沿$b$粘贴到$1'$上，$5'$沿$c$粘贴到$2'$上，$3'$沿$a$粘贴到$4'$上。

1. 证明：若两个有界开集的边界都是零测集，那么特征值相同的两个有界开集体积相同。
2. 把$U$上的函数$f$折叠成$T$上的七个函数$f_0, \dots, f_6$。寻找一个从$V(U)$到$V(U')$的映射$f \mapsto f'$，它以$f_0' = f_1 + f_2 + f_4$和$f_1' = f_0 + f_5 - f_4$开始。证明它把特征函数映为特征函数，并且$U$与$U'$有相同的特征值，重数也相同。
3. 证明$U$与$U'$不全等。
:::

::: exercise exr:psv-count-disc {level=2 compute=true}
用贝塞尔函数的零点计算 $N(\lambda)$ 在单位圆盘上的值，对应 $\lambda = 100$、$400$、$1000$、$2500$ 和 $10000$。与 $\frac\lambda4$ 和 $\frac\lambda4 - \frac{\sqrt\lambda}{2}$ 进行比较。为什么可以停止在第一个没有零点的 $m$，即 $j_{m,k} \le \sqrt\lambda$？
:::

::: exercise exr:psv-lean {level=1 lean=true}
在 Lean 中使用 Mathlib，证明对每一个自然数 $n$，函数 $e^{-n^2 t} \sin nx$ 满足 $u_t = u_{xx}$ 且对 $x = 0$ 和 $x = \pi$ 是 $0$ 的。
:::

## 谈谈它

- 本听到一根弦能同时发出几个音调，于是断定每一种运动都是若干正弦波之和。他的耳朵证明了什么？又没能证明什么？
- 向朋友解释：为什么鼓没有明确的音高，而弦有？要改变鼓的什么，才能让它有音高？
- 韦伊定律能听出鼓面的面积。一份音调列表中还可能包含哪些其他事实？
- 项目：把一张薄片绷在圆碗上，撒上盐，对着它唱歌，或在旁边放一个扬声器。画出盐在不同音调下停留的线条，并为每幅图找出$m$和$k$。
