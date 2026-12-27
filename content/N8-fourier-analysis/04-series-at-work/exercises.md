---
title: 练习
---

::: exercise exr:fwrk-ellipse {level=1}
设$z(\theta) = 2 \cos\theta + i \sin\theta$，半轴分别为$2$和$1$的椭圆。

1. 求$z$的系数$c_n$，以及从@eq:fwrk-area得到的面积$A$。
2. 由@eq:fwrk-area求出$\frac{1}{2\pi} \int_{-\pi}^{\pi} |z'|^2$，并用柯西-施瓦茨不等式推出$L \le 2\pi \sqrt{5/2} = 9.93459$。为什么这里不是等号？
3. 长度为$L = 9.68845$。计算$4\pi A/L^2$，并检验@thm:fwrk-isoperimetric。
:::

::: exercise exr:fwrk-third {level=1}
设 $\alpha = \frac13$。计算 $\frac1N \sum_{n=1}^{N} e^{2\pi i k n \alpha}$ 对于 $N = 3, 6, 9, \dots$ 和每一个整数 $k$ 的平均值。对于哪些 $k$，条件（3）在 @thm:fwrk-weyl-criterion 中不成立？找出一个长度为 $\frac15$ 的区间，其中不包含 $n/3$ 的任何分数部分。
:::

::: exercise exr:fwrk-cos3 {level=1}
求解在圆上满足热方程、初始为$f(\theta) = \cos 3\theta$的解。其最大值何时低于$0.01$？与初始值$\cos\theta$比较。
:::

::: exercise exr:fwrk-digit-seven {level=1}
求 $n \le N$ 中 $2^n$ 以数字 $7$ 开头的比例的极限。求 $2^n$ 以两位数字 $12$ 开头的比例的极限。
:::

::: exercise exr:fwrk-deltoid {level=2}
设$z(\theta) = 2 e^{i\theta} + e^{-2i\theta}$，一条有三个尖点的曲线。

1. 求其有符号面积，从@eq:fwrk-area开始。
2. 证明$|z'(\theta)| = 4 |\sin \frac{3\theta}{2}|$，并求其长度$L$。
3. 计算 $4\pi A/L^2$。速度在尖点处为零。证明 @thm:fwrk-isoperimetric过程中哪一步需要非零的速度？为什么在此处不等式仍然成立？
:::

::: exercise exr:fwrk-wirtinger-neumann {level=2}
设$f$在$[0, \pi]$上属于$C^1$类，且$\int_0^\pi f = 0$。将$f$延拓为周期为$2\pi$的偶函数，并证明$\int_0^\pi f^2 \le \int_0^\pi (f')^2$。找出等号成立的情形，并与@prop:fwrk-wirtinger-interval比较，其中端点为$0$。
:::

::: exercise exr:fwrk-squares {level=2}
范德科普差分定理指出：若对每个整数$h \ge 1$，序列$x_{n+h} - x_n$模$1$均匀分布，则序列$x_n$也均匀分布[@kuipers1974，第1章]。假设该定理成立。

1. 证明：对于无理数$\alpha$，$n^2 \alpha$在模$1$下是均匀分布的。使用@chk:fwrk-weyl。
2. 对$d \ge 1$用数学归纳法证明：当$p$是首项系数为无理数的$d$次实系数多项式时，$p(n)$模$1$均匀分布。写出初始情形和归纳步骤。
:::

::: exercise exr:fwrk-log {level=2}
设$x_n = \log n$，其中log为自然对数。设$c(N)$为满足$n \le N$且小数部分$\log n - \lfloor \log n \rfloor$落在$[0, \frac12)$中的n的个数。

1. 证明：沿$N = \lfloor e^M \rfloor$，$c(N)/N \to \frac{1}{1 + \sqrt e} = 0.37754$，其中$M = 1, 2, \dots$。
2. 证明：沿$N = \lfloor e^{M + 1/2} \rfloor$，$c(N)/N \to \frac{\sqrt e}{1 + \sqrt e} = 0.62246$。由此推出$\log n$模$1$不均匀分布。
:::

::: exercise exr:fwrk-energy {level=2}
设$f \in L^2(\mathbb{T})$，且$u(\cdot, t) = H_t * f$。

1. 利用帕塞瓦尔恒等式证明 $\lVert u(\cdot, t) - \hat f(0) \rVert_2 \le e^{-t} \lVert f - \hat f(0) \rVert_2$。
2. 对于$t > 0$证明$\frac{d}{dt} \lVert u(\cdot, t) \rVert_2^2 = -2 \lVert u_\theta(\cdot, t) \rVert_2^2$，并利用@thm:fwrk-wirtinger给出第1部分的第二个证明。
:::

::: exercise exr:fwrk-block {level=2}
设$g(\theta) = \sum_{k \ge 0} a^k \cos(b^k \theta)$，其中$0 < a < 1$，$b \ge 2$为整数。证明$(T_{b^n - 1} - T_{b^{n-1} - 1}) * g = a^n \cos(b^n \theta)$对$n \ge 1$成立。证明：$T_N * g$是$g$的级数的部分和，当且仅当区间$(N + 1, 2N + 2)$不含$b$的幂。
:::

::: exercise exr:fwrk-discrete-wirtinger {level=3}
设$n \ge 3$，设$x_0, \dots, x_{n-1}$为实数且满足$\sum_k x_k = 0$。令$x_n = x_0$。

1. 证明 $\sum_{k=0}^{n-1} (x_{k+1} - x_k)^2 \ge 4 \sin^2 \frac{\pi}{n} \sum_{k=0}^{n-1} x_k^2$，使用离散傅里叶变换。找出等号成立的条件。
2. 取$x_k = f(2\pi k/n)$，其中$f$是周期为$2\pi$、平均值为$0$的$C^1$类函数。令$n \to \infty$，并假设级数收敛于积分，从而恢复@thm:fwrk-wirtinger。
:::

::: exercise exr:fwrk-stability {level=3}
设$C$、$L$、$A$和$z$如@thm:fwrk-isoperimetric的证明中所定义。

1. 证明对每一个整数$n \ne 0, 1$，有$n^2 - n \ge 2$，并推导出$\sum_{n \ne 0, 1} |c_n|^2 \le (L^2 - 4\pi A)/(8\pi^2)$。
2. 证明 $\sum_{n \ne 0, 1} \frac{1}{n^2 - n} = 2$。
3. 证明对所有$\theta$，有$|z(\theta) - c_0 - c_1 e^{i\theta}| \le \frac{1}{2\pi} \sqrt{2 (L^2 - 4\pi A)}$。因此，缺陷较小的曲线与圆在统一意义下接近。
:::

::: exercise exr:fwrk-two-dimensions {level=3}
平面上的一列点$(x_n, y_n)$模$1$均匀分布，是指：对每个矩形区域$[a, b) \times [c, d) \subset [0, 1)^2$，满足$n \le N$且各分量的小数部分落在该区域内的点所占的比例趋于$(b - a)(d - c)$。

1. 证明@thm:fwrk-weyl-criterion的类似结论，其中用$e^{2\pi i (k x_n + l y_n)}$的平均值，$(k, l) \ne (0, 0)$。对于二元三角多项式的稠密性，使用乘积$F_N(2\pi x) F_N(2\pi y)$作为好核。
2. 设$1$、$\alpha$和$\beta$在$\mathbb{Q}$上线性无关。证明$(n\alpha, n\beta)$模$1$均匀分布。
3. 证明$(n\sqrt2, n(\sqrt2 + 1))$不是均匀分布的。
:::

::: exercise exr:fwrk-backward {level=3}
逆热方程$u_t = -u_{\theta\theta}$要求求的是过去的温度。

1. 证明：形如@eq:fwrk-heat-series的解，其系数必定为$e^{n^2 t} \hat f(n)$。
2. 设$f_N(\theta) = \frac1N \cos N\theta$。证明$f_N \to 0$一致成立，而$t = 1$处的后向解的最大值为$\frac1N e^{N^2}$。
3. 假设对某个$T > 0$存在满足$u(\cdot, T) \in L^2(\mathbb{T})$的解。证明$\hat f(n) = O(e^{-n^2 T})$，因此$f$的各阶导数都存在。由此得出结论：对$[-\pi, \pi]$上的$f(\theta) = |\theta|$，不存在后向解。
:::

::: exercise exr:fwrk-weyl-differencing {level=4 source=weyl1916}
韦伊1916年的论文用它们与移位后的乘积之和，来界定绝对值不大于$1$的数之和。

1. 设 $|u_n| \le 1$。证明 $\big| \sum_{n=1}^{N} u_n \big|^2 \le N + 2 \sum_{h=1}^{N-1} \big| \sum_{n=1}^{N - h} u_{n+h} \overline{u_n} \big|$。
2. 设$\alpha$为无理数，$k \ne 0$，$u_n = e^{2\pi i k n^2 \alpha}$。证明内层和是等比数列，其绝对值不超过$\min\big( N, 1/|\sin 2\pi k h \alpha| \big)$。
3. 给定$\delta > 0$，利用@thm:fwrk-equidistribution证明：满足$|\sin 2\pi k h \alpha| < \delta$的$h \le N$所占的比例趋于一个极限，而当$\delta$时该极限趋于$0$。由此推出$n^2 \alpha$模$1$均匀分布，无需使用范德科普定理。
:::

::: exercise exr:fwrk-hurwitz {level=4 source=hurwitz1902}
赫尔维茨用实数级数给出了他的证明。设一条长度为$L$、围成面积为$A$的简单闭曲线，在时间$2\pi$内以恒定速度沿逆时针方向绕行，其速度为$x = \frac{a_0}{2} + \sum_{n \ge 1} (a_n \cos n\theta + b_n \sin n\theta)$和$y = \frac{c_0}{2} + \sum_{n \ge 1} (c_n \cos n\theta + d_n \sin n\theta)$。

1. 证明 $L^2 = 2\pi^2 \sum_{n \ge 1} n^2 (a_n^2 + b_n^2 + c_n^2 + d_n^2)$ 和 $A = \pi \sum_{n \ge 1} n (a_n d_n - b_n c_n)$。
2. 推导Hurwitz恒等式 $L^2 - 4\pi A = 2\pi^2 \sum_{n \ge 1} \big( (n a_n - d_n)^2 + (n b_n + c_n)^2 + (n^2 - 1)(c_n^2 + d_n^2) \big)$。
3. 从恒等式中找出等号成立的情况，并与@eq:fwrk-deficit比较。
:::

::: exercise exr:fwrk-counts-compute {level=2 compute=true}
使用程序@alg:fwrk-equidistribution与$\alpha = \sqrt2$。

1. 计算$n\sqrt2$的小数部分，其中$n \le N$，落在$[0, \frac12)$中的个数，分别取$N = 1000$和$N = 10^6$。用整数核对计数$501$和$500002$：$n\sqrt2$的小数部分落在$[0, \frac12)$中，当且仅当$\lfloor 2n\sqrt2 \rfloor = \lfloor \sqrt{8n^2} \rfloor$为偶数。
2. 将小数部分$x_{(1)} \le \dots \le x_{(N)}$排序，并对$N = 10^2, 10^3, \dots, 10^6$计算$D_N = \max_i \max\big( \frac iN - x_{(i)}, x_{(i)} - \frac{i - 1}{N} \big)$。这是区间$[0, t)$上计数的最大误差。列表给出$N D_N / \log N$。
:::

::: exercise exr:fwrk-lean {level=2 lean=true}
在Lean与Mathlib中，`fourierCoeffOn hab f n`是$f$在区间$[a, b]$上的傅里叶系数，`fourierCoeffOn_of_hasDerivAt`联系了$f$与$f'$的系数。设$f$在$[a, b]$的每一点有导数$f'$，设$f'$可积，且$f(b) = f(a)$。对$n \ne 0$，证明`fourierCoeffOn hab f n = (b - a) / (2 * π * I * n) * fourierCoeffOn hab f' n`。当$b - a = 2\pi$时，这就是@prop:fser-derivative中的规则$\widehat{f'}(n) = in \hat f(n)$，在第4.2节和第4.3节中使用。
:::

## 谈谈它

- 赫尔维茨的证明依赖于$n^2 \ge n$。向同学解释：为什么这个简单的不等式能支撑整个等周定理。
- 韦伊准则用波代替区间。讨论为什么波比区间容易检验。
- 热方程立刻平滑，且无法逆向运行。这两个事实可借助因子$e^{-n^2 t}$来解释。
- 项目：用$a = \frac12$和$b = 2$，或$3$和$5$，画出魏尔斯特拉斯函数，并任选一点放大。测量宽度为$h$的区间上方图像的高度如何依赖于$h$，并将该指数与$\log a/\log b$联系起来。
