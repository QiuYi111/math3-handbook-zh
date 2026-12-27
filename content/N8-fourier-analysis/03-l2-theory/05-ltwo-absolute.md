---
title: 绝对收敛的傅里叶级数
---

当$\sum_n |\hat f(n)| < \infty$时，傅里叶级数一致收敛到一个连续函数，该函数几乎处处等于$f$（@thm:fser-absolute-convergence）。这样的$f$构成一个代数。若$\sum |\hat f(n)|$和$\sum |\hat g(n)|$有限，则$fg$的系数为
$$ \widehat{fg}(n) = \sum_{m \in \mathbb{Z}} \hat f(m) \, \hat g(n - m) , \qquad \sum_n |\widehat{fg}(n)| \le \sum_m |\hat f(m)| \sum_k |\hat g(k)| , $$
由@exr:ltwo-polarized的第2部分可知，因为$f$和$g$属于$L^2(\mathbb{T})$（@exr:ltwo-algebra）。在范数$\sum_n |\hat f(n)|$下，这就是维纳代数；N7第11章将其作为Banach代数研究。

@thm:ltwo-sobolev-embedding说明，当$s > \frac12$时，$H^s(\mathbb{T})$属于维纳代数。连续性并不够：存在连续函数，其傅里叶级数在某一点发散（@thm:fejr-divergent），因此这些函数不可能满足$\sum |\hat f(n)| < \infty$。不用导数表述的光滑性条件是赫尔德连续性（@def:mcont-holder）。若对所有实数$x, y$，有$|f(x) - f(y)| \le C |x - y|^{\alpha}$，其中$f$视为以$2\pi$为周期的函数，则称圆上的函数$f$是阶数为$\alpha$的赫尔德函数。

::: theorem thm:ltwo-bernstein (伯恩斯坦绝对收敛定理) {lean="none: Mathlib has no Bernstein theorem on absolute convergence for Hölder functions"}
设$\frac12 < \alpha \le 1$，并设$f$是圆上的阶数为$\alpha$的赫尔德函数，常数为$C$。则$\sum_{n \in \mathbb{Z}} |\hat f(n)| < \infty$，且$f$的傅里叶级数绝对且一致收敛于$f$。
:::

这就是**伯恩斯坦绝对收敛定理**[@bernstein1914]。证明先用Parseval恒等式估计二进块$2^j \le |n| < 2^{j+1}$上系数的能量，再用柯西-施瓦茨不等式把能量化为绝对值的和。

::: proof
对于$h > 0$设$g_h(\theta) = f(\theta + h) - f(\theta - h)$。则$|g_h| \le C (2h)^{\alpha}$处处成立，且$\hat g_h(n) = (e^{inh} - e^{-inh}) \hat f(n) = 2 i \sin(nh) \hat f(n)$。Parseval恒等式给出
$$ \sum_{n \in \mathbb{Z}} 4 \sin^2(nh) \, |\hat f(n)|^2 = \lVert g_h \rVert_2^2 \le C^2 (2h)^{2\alpha} . $$

固定 $j \ge 0$，令 $B_j$为具有 $n$的 $2^j \le |n| < 2^{j+1}$的集合。取 $h = \pi / 2^{j+2}$。对于 $n \in B_j$，$|n| h$在 $[\frac{\pi}{4}, \frac{\pi}{2})$中，因此 $\sin^2(nh) \ge \frac12$。仅保留这些 $n$，
$$ \sum_{n \in B_j} |\hat f(n)|^2 \le \frac{C^2}{2} \Big( \frac{\pi}{2^{j+1}} \Big)^{2\alpha} . $$

块$B_j$有$2^{j+1}$个元素，因此柯西-施瓦茨不等式给出
$$ \sum_{n \in B_j} |\hat f(n)| \le 2^{(j+1)/2} \Big( \sum_{n \in B_j} |\hat f(n)|^2 \Big)^{1/2} \le \frac{C \pi^{\alpha}}{\sqrt 2} \, 2^{(j+1)(1/2 - \alpha)} . $$
由于$\alpha > \frac12$，右边是关于$j$的几何级数，公比为$2^{1/2 - \alpha} < 1$。对$j \ge 0$求和并加上$|\hat f(0)|$得$\sum_n |\hat f(n)| < \infty$。由于$f$连续，由@thm:fser-absolute-convergence可知该级数处处收敛于$f$。
:::

指数$\frac12$不能再降低[@katznelson2004，第I章]。Rudin-Shapiro多项式$P_k$有$2^k$个系数等于$\pm 1$，下标为$0, \dots, 2^k - 1$，其上确界至多为$2^{(k+1)/2}$。因此$e^{i 2^k \theta} P_k(\theta)$在块$B_k$的正下标处有$2^k$个系数。令$f = \sum_{k \ge 0} 2^{-k} e^{i 2^k \theta} P_k$。伯恩斯坦不等式$\lVert p' \rVert_\infty \le m \lVert p \rVert_\infty$对次数为$m$的三角多项式$p$给出导数界。由此$f$是阶数为$\frac12$的赫尔德函数，而$\sum |\hat f(n)| = \sum_k 1 = \infty$。

函数$f(\theta) = |\theta|^{0.6}$在$[-\pi, \pi]$上是阶数为$0.6$的赫尔德函数，因为$|x^{0.6} - y^{0.6}| \le |x - y|^{0.6}$（@ex:mcont-powers）。它在$0$处不可导。其系数的量级为$|n|^{-1.6}$，因此它属于$H^s(\mathbb{T})$当且仅当$s < 1.1$，并且@thm:ltwo-sobolev-embedding也适用。对$n \ne 0$，分部积分给出
$$ \hat f(n) = -\frac{0.6}{\pi n} \int_0^{\pi} \theta^{-0.4} \sin(n\theta) \, d\theta < 0 , $$
因为$\theta^{-0.4}$递减，且该积分是正负交替、大小递减的各段之和。在$\theta = 0$处，该级数给出$\sum_n \hat f(n) = f(0) = 0$，所以
$$ \sum_{n \in \mathbb{Z}} |\hat f(n)| = 2 \hat f(0) = \frac{2}{2\pi} \int_{-\pi}^{\pi} |\theta|^{0.6} \, d\theta = \frac{\pi^{0.6}}{0.8} \approx 2.4843 . $$
@fig:ltwo-holder将这些部分和与方波的部分和比较，后者按$\frac{2}{\pi} \log N$增长。

::: figure fig:ltwo-holder {fig=n8-ltwo-holder width=0.95}
(a) 函数$|\theta|^{0.6}$在$[-\pi, \pi]$上的图像，它是阶数为$0.6$的赫尔德函数。(b) $N$到$1000$的部分和$\sum_{|n| \le N} |\hat f(n)|$，纵轴为对数$N$轴。对于$|\theta|^{0.6}$，它们增长到$\pi^{0.6}/0.8 \approx 2.4843$（虚线）。方波则无界增长，按$\frac{2}{\pi} \log N$增长。
:::

维纳代数有一个逆性质，这是维纳在研究陶伯型定理时证明的[@wiener1932]。若$\sum |\hat f(n)| < \infty$且对每个$\theta$都有$f(\theta) \ne 0$，则$1/f$的傅里叶级数也绝对收敛。这就是维纳引理。$1/f$的系数无法用$\hat f(n)$写出有限公式，因此直接估计不可行。Gelfand的证明[@gelfand1941]找出了维纳代数的极大理想，它们是求值映射，见N7第11章。@exr:ltwo-wiener-inverse验证了$2 + \cos \theta$的引理。

::: check chk:ltwo-absolute
1. 用卷积公式计算$e_1 \cdot (1 + e_{-1})$的系数，并通过展开乘积验证这些系数。
2. 三角波是霍尔德阶数为$1$的函数。@thm:ltwo-bernstein对其给出了什么结果？公式$|\hat f(n)| = \frac{2}{\pi n^2}$又给出了什么？
3. @thm:ltwo-bernstein的哪一个假设对方波不成立？
:::
