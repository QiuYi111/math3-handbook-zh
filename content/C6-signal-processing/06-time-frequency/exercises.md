---
title: 练习
---

::: exercise exr:tfrq-count {level=1}
一秒的记录包含$8000$个样本。长度为$N = 256$、跳步为$H = 64$的片段中，有多少个完全落在记录内？一个片段中相邻频率相隔多少赫兹？
:::

::: exercise exr:tfrq-tone-window {level=1}
两个音的频率为$440$和$450$赫兹。哪些高斯窗会显示两条脊线？求极限情况下该窗的框。
:::

::: exercise exr:tfrq-mercedes {level=1}
证明三个向量@eq:tfrq-mercedes构成$\mathbb{R}^2$的紧框架，且$A = \frac32$。用@eq:tfrq-tight把$f = (2, 1)$写成它们的线性组合。
:::

::: exercise exr:tfrq-overlap-add {level=2}
证明 @prop:tfrq-overlap-add。假设 $H \le N$在何处起作用？
:::

::: exercise exr:tfrq-hann-third {level=2}
设$3 \mid N$，设$w$为跳步$H = \frac N3$的汉宁窗。证明平移后的各窗之和为$\frac32$，各窗平方之和为$\frac98$。对于$H = \frac N2$，什么地方会出错？
:::

::: exercise exr:tfrq-three-vectors {level=2}
求$(1, 0)$、$(1, 1)$、$(1, -1)$在$\mathbb{R}^2$中的最佳帧界及对偶帧。
:::

::: exercise exr:tfrq-triangle-window {level=2}
设$g(t) = \max(0, 1 - |t|)$、$a = 1$且$b = \frac12$。求$G$、@thm:tfrq-painless的最佳框架界及其对偶窗。
:::

::: exercise exr:tfrq-density {level=2}
设$g$如同@thm:tfrq-painless，其 Gabor 系统是一个框架，框架界为$A$、$B$。证明$abA \le \lVert g \rVert^2 \le abB$。若该系统是规范正交基，则$ab$的结论是什么？
:::

::: exercise exr:tfrq-envelope {level=2}
设$u \in L^2(\mathbb{R})$为实函数，当$|\xi| \ge \nu$时$\hat u(\xi) = 0$，并设$f(t) = u(t) \cos 2\pi\nu t$。证明$f_+(t) = u(t) \, e^{2\pi i \nu t}$，并求瞬时频率。
:::

::: exercise exr:tfrq-sine-window {level=2}
证明正弦窗$w[n] = \sin \frac{\pi (n + 1/2)}{2N}$满足@eq:tfrq-pb。然后设$\beta[0], \dots, \beta[N - 1]$为实数，且对所有$n$有$\beta[n] + \beta[N - 1 - n] = \frac\pi2$。从这些数中找出一个满足@eq:tfrq-pb的窗。
:::

::: exercise exr:tfrq-frame-algorithm {level=3}
证明@prop:tfrq-frame-algorithm。对哪些框架，一步就能得到精确解？
:::

::: exercise exr:tfrq-chirp {level=3}
用@exr:tdis-chirp证明@prop:tfrq-chirp的第 2 部分。然后求固定$\xi$时脊线在$x$中的标准差，并求使该标准差最小的窗。
:::

::: exercise exr:tfrq-marginals {level=3}
证明@prop:tfrq-wigner的第一部分。推导出$\iint W_f \, dx \, d\xi = \lVert f \rVert^2$。
:::

::: exercise exr:tfrq-unit-tight {level=3}
设$\varphi_1, \dots, \varphi_n$是$\mathbb{C}^d$的紧框架，且对所有$j$有$\lVert \varphi_j \rVert = 1$。证明$A = \frac nd$，并证明$\sum_{i, j} |\langle \varphi_i, \varphi_j \rangle|^2 = \frac{n^2}{d}$。证明对任意单位向量，无论是否为紧框架，左边至少为$\frac{n^2}{d}$。
:::

::: exercise exr:tfrq-painless-report {level=4 source=daubechiesgrossmannmeyer1986}
阅读论文并写一份一页的报告。证明其中一个构造：设$a < \frac1b \le 2a$，设$\lambda = \frac1b - a$，设$\nu$是光滑函数，当$x \le 0$时$\nu(x) = 0$，当$x \ge 1$时$\nu(x) = 1$。由$\nu$构造一个光滑窗，其支集包含在$[0, \frac1b]$中，在$[\lambda, a]$上等于$1$，且其 Gabor 系统是紧框架。当$ab$趋于$1$时会发生什么？
:::

::: exercise exr:tfrq-hudson {level=4 source=hudson1974}
证明 Hudson 定理的一个方向：设 $f \in L^2(\mathbb{R})$，$f \ne 0$，处处有 $W_f \ge 0$。证明 $f(t) = e^{-\alpha t^2 + \beta t + \gamma}$ 且 $\operatorname{Re} \alpha > 0$。

1. 使用@eq:tfrq-smoothing证明$V_g f$在窗口$g(t) = e^{-\pi t^2}$内没有零点。
2. 证明$F(z) = \int_{\mathbb{R}} f(t) \, e^{-\pi t^2 + 2\pi t z} \, dt$是无零点的整函数，且阶至多为$2$。
3. 由@thm:ent-hadamard可得结论。
:::

::: exercise exr:tfrq-compute {level=2 compute=true}
对十个随机选取的初始记录，以模长$x[n] = \cos \frac{\pi n^2}{64}$（周期$64$，汉宁窗，$N = 16$，$H = 4$）运行@alg:tfrq-griffin-lim，每次运行$200$步。输出相对误差$d(x_{200})/\lVert A \rVert$。有多少次运行得到$\pm x$？
:::

::: exercise exr:tfrq-lean {level=2 lean=true}
用 Lean 4 与 Mathlib 说明并证明：$(x, y)$与向量@eq:tfrq-mercedes的三个内积的平方相加等于$\frac32 (x^2 + y^2)$。引理`Real.sq_sqrt`有助于证明。
:::

::: lean exr:tfrq-lean
:::

## 谈一谈

- 向朋友解释：为什么乐谱是一幅时间和频率的图，以及它为什么不违反海森堡界限。
- 与小组讨论：谱图会丢失相位，但很少丢失信号。其中哪些数值携带关于相位的信息？
- 用五句话讲清@thm:tfrq-balian-low的证明思路。
- 项目：录制一只鸟或一阵警报声，从轮廓线中找出其瞬时频率，并通过@eq:tfrq-best-window选择窗函数。
