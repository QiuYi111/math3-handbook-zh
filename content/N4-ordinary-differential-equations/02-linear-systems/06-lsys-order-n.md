---
title: n 阶方程
---

常系数的$n$ 阶线性方程，
$$ y^{(n)} + a_{n-1} y^{(n-1)} + \dots + a_1 y' + a_0 y = g(t) , $$
它即系统$\mathbf{x}' = C\mathbf{x} + g(t)\mathbf{e}_n$，其中矩阵为伴侣矩阵@eq:lsys-companion。因此，在$g$连续的整个区间上，对每一组$y(t_0), \dots, y^{(n-1)}(t_0)$，它都恰有一个解；由@cor:lsys-solution-space，其齐次解构成维数为$n$的空间。方程的结构比计算$C$的指数更快地给出其解。

## 特征方程

用$D$表示导数$d/dt$；对多项式$p(x) = x^n + a_{n-1}x^{n-1} + \dots + a_0$，记$p(D)y = y^{(n)} + a_{n-1}y^{(n-1)} + \dots + a_0 y$。方程为$p(D)y = g$。这些算子满足代数运算法则：$p(D)q(D) = (pq)(D)$，因为各阶导数彼此可交换，也与常数可交换。

由于 $De^{\lambda t} = \lambda e^{\lambda t}$，我们有 $p(D)e^{\lambda t} = p(\lambda)e^{\lambda t}$。所以当 $p(\lambda) = 0$成立时，$e^{\lambda t}$恰好解了齐次方程。这是 $p(D)y = 0$的**特征方程**，而 $p$是伴随矩阵（@exr:lsys-companion）的特征多项式。当 $\lambda$是重根时，我们需要更多解，它们来自一个将指数项移过算子的规则。

::: lemma lem:lsys-shift (平移规则)
对每个复数$\lambda$和每个属于$C^n$的函数$u$，都有 $p(D)(e^{\lambda t}u) = e^{\lambda t}\,p(D + \lambda)u$。
:::

::: proof
由乘积法则，$D(e^{\lambda t}u) = e^{\lambda t}(Du + \lambda u) = e^{\lambda t}(D + \lambda)u$。将此法则应用$k$次得$D^k(e^{\lambda t}u) = e^{\lambda t}(D + \lambda)^k u$。将这些结果与$p$的系数相加。
:::

::: theorem thm:lsys-order-n-basis ($p(D)y = 0$的解)
设 $p(x) = (x - \lambda_1)^{m_1} \cdots (x - \lambda_r)^{m_r}$，其中 $\lambda_j$ 是互异的复数。这 $n$ 个函数
$$ t^k e^{\lambda_j t} \qquad (j = 1, \dots, r, \quad 0 \le k < m_j) $$ {#eq:lsys-basis}
这些函数构成复数解的一组基：方程$p(D)y = 0$。若$p$的系数为实数，则把每一对$t^k e^{(a \pm ib)t}$（其中$b > 0$）用$t^k e^{at}\cos bt$和$t^k e^{at}\sin bt$替换，就得到实数解的一组基。
:::

::: proof
这些函数是解。把$p(x + \lambda_j) = s(x)\,x^{m_j}$写成含多项式$s$的形式。由@lem:lsys-shift可知，当$k < m_j$时，$p(D)(t^k e^{\lambda_j t}) = e^{\lambda_j t} s(D) D^{m_j} t^k = 0$成立。

这些函数线性无关。我们对$r$作归纳，证明：对所有$t$，若多项式$q_j$与互不相同的$\lambda_j$满足$\sum_{j=1}^{r} q_j(t)e^{\lambda_j t} = 0$，则所有$q_j = 0$都为零。当$r = 1$时，两边同除以$e^{\lambda_1 t}$。在归纳步骤中，乘以$e^{-\lambda_r t}$并应用$D^{d + 1}$，其中$d$是$q_r$的次数。这样消去了$q_r$，再由@lem:lsys-shift得到$\sum_{j < r} e^{(\lambda_j - \lambda_r)t} (D + \lambda_j - \lambda_r)^{d + 1} q_j = 0$。对于$\mu \ne 0$，多项式$(D + \mu)^{d + 1}q$与$q$次数相同，其首项系数乘以了$\mu^{d + 1}$。由于指数$\lambda_j - \lambda_r$（$j < r$）互不相同，由归纳假设得$(D + \lambda_j - \lambda_r)^{d + 1}q_j = 0$，因此对$j < r$有$q_j = 0$。于是$q_r = 0$也成立。

所以@eq:lsys-basis给出$n$个线性无关的解。复数解空间的维数是$n$，这由化为一阶方程组并利用复初值的@cor:lsys-solution-space可得，因此它们构成一组基。对实系数，$p(a - ib) = \overline{p(a + ib)}$，所以根$a \pm ib$成对出现，且重数相同。函数$t^k e^{at}\cos bt$是$t^k e^{(a + ib)t}$与$t^k e^{(a - ib)t}$之和的一半，$t^k e^{at}\sin bt$是它们之差的$1/(2i)$倍。所以这两个实函数张成的复空间与这对函数相同，新列出的函数仍是复数解的一组基，且其中每个函数都是实的。实解$y$是它们的复线性组合，而$y = \operatorname{Re} y$就是把系数换成其实部所得的组合。
:::

::: example ex:lsys-three-springs (三种阻尼)
对弹簧方程$y'' + cy' + y = 0$，特征方程是$\lambda^2 + c\lambda + 1 = 0$，根为$\lambda = -c/2 \pm \sqrt{c^2/4 - 1}$。

- 对于$c = 3$，根是实数$-0.382$和$-2.618$，且$y = c_1 e^{-0.382t} + c_2 e^{-2.618t}$。弹簧是[过阻尼]{.idx}的：它缓慢地回到静止状态，最多穿过$0$一次。
- 对于$c = 2$，根$-1$是重根，且$y = (c_1 + c_2 t)e^{-t}$。弹簧是[临界阻尼]{.idx}的。
- 对于$c = 1$，根为$-\frac12 \pm \frac{\sqrt 3}{2}i$，且$y = e^{-t/2}(c_1 \cos \frac{\sqrt 3}{2}t + c_2 \sin \frac{\sqrt 3}{2}t)$。弹簧是[欠阻尼]{.idx}的：它以逐渐衰减的振幅来回摆动。

在@sec:lsys-planar的语言中，这些分别称为一个节点、一个退化节点和一个焦点。
:::

## 待定系数法

对于形如$g$的强迫项，即多项式乘指数函数，存在一个同形的特解，它的系数可通过解线性方程组求得。这就是**待定系数法**。

::: proposition prop:lsys-undetermined (待定系数法)
设 $g(t) = q(t)e^{\mu t}$，其中多项式$q$的次数为$d$，$\mu$为复数；设$m \ge 0$为$\mu$作为$p$的根的重数（若$p(\mu) \ne 0$，则$m = 0$）。那么$p(D)y = g$恰好有一个形式为$y = t^m Q(t)e^{\mu t}$的解，其中$Q$是次数不超过$d$的多项式。
:::

::: proof
写出$p(x + \mu) = s(x)x^m$，其中$s(0) \ne 0$。由@lem:lsys-shift可知，需要$s(D)D^m(t^m Q) = q$。设$V$为次数不超过$d$的多项式构成的空间。映射$Q \mapsto D^m(t^m Q)$把$t^k$映到$\frac{(k + m)!}{k!}t^k$，所以它把$V$一一映到$V$上。映射$s(D)$把$t^k$映到$s(0)t^k$加上低次项，所以它在$V$上是三角的，对角线元素为$s(0)$且非零，因此也可逆。复合映射在$V$上可逆，并且$Q$唯一。
:::

正弦或余弦型的力是指数函数的实部，即$\cos \omega t = \operatorname{Re} e^{i\omega t}$，而复数解的实部是实方程的实解。@ex:lsys-forced-spring曾对弹簧的情形用过这一方法。

::: example ex:lsys-undetermined (两个力)
1. 对于$y'' - y = e^t$，数$\mu = 1$是$p(x) = x^2 - 1$的单根，所以试着设$y = Ate^t$。这里$p(x + 1) = x^2 + 2x$，且$(D^2 + 2D)(At) = 2A = 1$。所以$y = \frac12 te^t$，通解为$\frac12 te^t + c_1 e^t + c_2 e^{-t}$。
2. 对于$y'' + y = \cos t$，数$\mu = i$是$x^2 + 1$的单根。试着设$y = \operatorname{Re}(Ate^{it})$：由$p(x + i) = x^2 + 2ix$得到$2iA = 1$、$A = -\frac{i}{2}$，以及$y = \operatorname{Re}(-\frac{i}{2}te^{it}) = \frac12 t\sin t$。
:::

第二个解无界增长，尽管力保持有界。力作用在弹簧的固有频率上，每一次摆动都叠加在前一次之上。

## 共振

弹簧方程$y'' + cy' + \omega_0^2 y = \cos \omega t$的稳态振幅由@eq:lsys-amplitude给出，
$$ a(\omega) = \frac{1}{\sqrt{(\omega_0^2 - \omega^2)^2 + c^2\omega^2}} . $$
当强迫频率接近系统的自然频率时，振幅很大，这就是**共振**。

::: proposition prop:lsys-resonance (共振曲线)
设$\omega_0 > 0$和$c > 0$。若$c^2 < 2\omega_0^2$，则振幅$a(\omega)$在$\omega > 0$上于$\omega_r = \sqrt{\omega_0^2 - c^2/2}$处取得最大值，
$$ a(\omega_r) = \frac{1}{c\sqrt{\omega_0^2 - c^2/4}} . $$ {#eq:lsys-resonance-peak}
若$c^2 \ge 2\omega_0^2$，则$a$在$(0, \infty)$上递减。对于$c = 0$和$\omega = \omega_0$，该方程有无界解$t\sin(\omega_0 t)/(2\omega_0)$。
:::

::: proof
令$u = \omega^2$，$h(u) = (\omega_0^2 - u)^2 + c^2 u$，则$a = h^{-1/2}$。于是$h'(u) = 2(u - \omega_0^2) + c^2$，它在$u = \omega_0^2 - c^2/2$处为零，之前为负，之后为正。若该点为正，则$h$在此处取得最小值$h = c^4/4 + c^2(\omega_0^2 - c^2/2) = c^2(\omega_0^2 - c^2/4)$。否则$h$在$u > 0$上递增。情形$c = 0$即@ex:lsys-undetermined的第二部分，只需把$1$换成$\omega_0$。
:::

::: lean prop:lsys-resonance
:::

摩擦较小时，峰值接近$\omega_0$，高度约为$1/(c\omega_0)$，因此摩擦减半会使峰值加倍。@fig:lsys-resonance展示了这些曲线。工程师在设计桥梁、建筑和机器时，会确保它们所遇到的力的频率避开这些峰值。

::: figure fig:lsys-resonance {fig=n4-lsys-resonance width=0.75}
$y'' + cy' + y = \cos \omega t$的稳态振幅$a(\omega)$，其中$c = 0.25$、$0.5$、$1$。峰值位于$\omega_r = \sqrt{1 - c^2/2}$，用圆点标出，高度分别为$4.03$、$2.07$、$1.15$。在$\omega = 0$处，每条曲线都从$1$开始，即静态伸长量。
:::

摩擦力可不计，且$\omega$接近但不等于$\omega_0$时，从静止开始的解是两个频率相近的余弦函数之和。对于$y'' + y = \cos 0.9t$，其中$y(0) = y'(0) = 0$，待定系数法给出特解$\cos(0.9t)/0.19$，再由初值加上$-\cos(t)/0.19$：
$$ y = \frac{\cos 0.9t - \cos t}{0.19} = \frac{2}{0.19}\sin(0.05t)\sin(0.95t) . $$
快速振荡$\sin 0.95t$包含在慢变的包络$\pm 10.5\sin 0.05t$之中。这就是拍，与@fig:lsys-opening中两个耦合质点所示的能量交换相同。@fig:lsys-beats画出了它们。

::: figure fig:lsys-beats {fig=n4-lsys-beats width=0.9}
拍：方程$y'' + y = \cos 0.9t$从静止开始的解及其包络$\pm(2/0.19)\sin 0.05t$（虚线）。振幅在$t = 10\pi$时增大到$10.5$，在$t = 20\pi$时回落到$0$。
:::

::: check chk:lsys-order-n
1. 给出方程$y''' - y = 0$的实数解的一个基。
2. 对$y'' - 2y' + y = te^t$，用待定系数法时假设的解是什么形式？
3. 对于哪些$c$，弹簧$y'' + cy' + 4y = \cos \omega t$会在某个$\omega > 0$处出现共振峰？
:::
