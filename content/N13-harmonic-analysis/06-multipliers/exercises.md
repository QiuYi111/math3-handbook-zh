---
title: 练习
---

::: exercise exr:hml-symbols {level=1}
下列平面中的符号，哪些满足米赫林条件@eq:hml-mikhlin：$\frac{\xi_1}{|\xi|}$，$\frac{1}{1 + |\xi|^2}$，$\sin \xi_1$，$\operatorname{sgn} \xi_1$，$\cos(\log |\xi|)$？哪些对所有$1 < p < \infty$都是$L^p$乘子？
:::

::: exercise exr:hml-translation {level=1}
设 $a \in \mathbb{R}^n$, $a \ne 0$。求 $e^{2\pi i a \cdot \xi}$, $\cos(2\pi a \cdot \xi)$ 和 $\sin(2\pi a \cdot \xi)$ 在 $\mathcal{M}_p(\mathbb{R}^n)$ 中关于 $1 \le p \le \infty$ 的范数。
:::

::: exercise exr:hml-fejer {level=1}
设$S_N$为圆上傅里叶级数的$N$阶部分和，$\sigma_N$为$S_0, \dots, S_{N-1}$的平均。求在$\mathbb{R}$上连续（在整数点连续）的函数，使它们在这些整数点处的取值分别为$S_N$和$\sigma_N$的乘子。由此可得关于$L^p(\mathbb{T})$的哪些界？
:::

::: exercise exr:hml-resolvent {level=1}
求$\partial_1 \partial_2 (I - \Delta)^{-1}$在$\mathbb{R}^n$上的符号，$n \ge 2$，以及它在$p = 2$上的范数。对哪些$p$，它是乘子？
:::

::: exercise exr:hml-rules {level=2}
证明@prop:hml-rules中的规则1、规则2、规则4和规则5。
:::

::: exercise exr:hml-between {level=2}
设$1 \le p \le \infty$，$p \ne 2$，且$q$位于$p$与$2$之间。证明
$$ \lVert m \rVert_{\mathcal{M}_q} \le \lVert m \rVert_\infty^{1 - \theta} \lVert m \rVert_{\mathcal{M}_p}^\theta , \qquad \theta = \frac{|\frac1q - \frac12|}{|\frac1p - \frac12|} , $$
并证明@prop:hml-rules中的规则3。
:::

::: exercise exr:hml-one {level=2}
证明 @prop:hml-one。
:::

::: exercise exr:hml-mixed {level=2}
设 $1 < p < \infty$ 和 $n \ge 2$。证明对 $u \in \mathcal{S}(\mathbb{R}^n)$ 有 $\lVert \partial_1 \partial_2 u \rVert_p \le C_p (\lVert \partial_1^2 u \rVert_p + \lVert \partial_2^2 u \rVert_p)$，其中 $C_p$ 与 $n$ 无关。
:::

::: exercise exr:hml-homogeneous {level=2}
设$m$在$\mathbb{R}^n \setminus \{0\}$上光滑，且对$t > 0$满足$m(t\xi) = m(\xi)$。证明对$1 < p < \infty$有$m \in \mathcal{M}_p$。证明$m \in \mathcal{M}_1$当且仅当$m$为常数。
:::

::: exercise exr:hml-chirp {level=3}
证明 @prop:hml-chirp。
:::

::: exercise exr:hml-imaginary {level=3}
1. 证明 @eq:hml-imaginary。
2. 设 $k = [\frac n2] + 1$、$1 < p < \infty$ 和 $\varepsilon > 0$。证明 $\lVert \, |\xi|^{is} \rVert_{\mathcal{M}_p} \le C (1 + |s|)^{2k |\frac1p - \frac12| + \varepsilon}$，其中 $C$ 与 $s$ 无关。
:::

::: exercise exr:hml-l1 {level=3}
设 $n \ge 2$。证明不存在常数 $C$，使得对所有 $u \in \mathcal{S}(\mathbb{R}^n)$都有 $\lVert \partial_1^2 u \rVert_1 \le C \lVert \Delta u \rVert_1$。
:::

::: exercise exr:hml-heat {level=3}
设 $1 < p < \infty$ 和 $\kappa > 0$。证明当 $u \in \mathcal{S}(\mathbb{R}^n \times \mathbb{R})$ 和 $1 \le i, j \le n$ 时成立。
$$ \lVert \partial_t u \rVert_p + \kappa \lVert \partial_i \partial_j u \rVert_p \le C \lVert \partial_t u - \kappa \Delta u \rVert_p , $$
其中$C$仅依赖于$p$和$n$。
:::

::: exercise exr:hml-boxes {level=3}
设 $1 < p < \infty$ 和 $f \in L^p(\mathbb{T}^n)$。

1. 对$N \in \mathbb{N}^n$，设$S_N f$为$\hat f(k) e_k$对所有满足$|k_i| \le N_i$（对所有$i$）的$k$求和。证明当$\min_i N_i \to \infty$时，$S_N f \to f$在$L^p$中成立。
2. 设$P$是平面上的紧凸多边形，$0$在其内部，且$n = 2$。证明当$R \to \infty$时，对$k \in RP$的求和在$L^p$中收敛到$f$。
:::

::: exercise exr:hml-sharp {level=4 source=hormander1960}
设$\chi \ne 0$是$\mathbb{R}^n \setminus \{0\}$上的紧支光滑函数，并令$m_t(\xi) = e^{it|\xi|^2} \chi(\xi)$，$t \ge 1$。

1. 证明 $\lVert m_t \rVert_{\mathcal{M}_p} \ge c \, t^{n |\frac1p - \frac12|}$，其中 $c > 0$ 与 $t$ 无关。
2. 假设条件@eq:hml-mikhlin对所有$|\beta| \le k$成立，可推出$\lVert m \rVert_{\mathcal{M}_p} \le C_{p,n} A$对所有$1 < p < \infty$成立。证明$k \ge \frac n2$。对于哪些$n$，这表明数$[\frac n2] + 1$是最佳的？
:::

::: exercise exr:hml-subspace {level=4 source=deleeuw1965}
设 $1 < p < \infty$，且$m \in \mathcal{M}_p(\mathbb{R}^n \times \mathbb{R}^l)$有界，并且对几乎所有$\xi \in \mathbb{R}^n$在$(\xi, 0)$处连续。

1. 证明由$\lVert m_0 \rVert_{\mathcal{M}_p} \le \lVert m \rVert_{\mathcal{M}_p}$可得$m_0(\xi) = m(\xi, 0)$属于$\mathcal{M}_p(\mathbb{R}^n)$。
2. 假设对某个$p$，单位圆盘的指示函数不在$\mathcal{M}_p(\mathbb{R}^2)$中。由此，$\mathbb{R}^n$中的单位球（$n \ge 3$）有什么结论？
:::

::: exercise exr:hml-compute {level=2 compute=true}
运行 @alg:hml-lower-bound，对平面中的正方形和圆盘，各取 $20$ 步，分别取 $p = 4$、$6$、$8$ 和 $N = 2$、$4$、$8$。选择 $M > 2pN$。你知道正方形有哪些上界？哪些结果是单位圆盘指示函数范数的下界？
:::

::: exercise exr:hml-lean {level=2 lean=true}
Mathlib 中，施瓦茨函数上的算子 $T_g$ 定义为 `SchwartzMap.fourierMultiplierCLM`。在 Lean 中证明：对两个缓增增长（temperate growth）的符号有 $T_g T_h = T_{gh}$，并且 $T_g$ 与 $T_h$ 可交换。
:::

::: lean exr:hml-lean
:::

## 谈谈它

- 向朋友解释：为什么$e^{i\xi^2}$虽然光滑，却比跳跃更糟。
- 讨论：在米赫林定理的证明中，哪里用到了导数的个数？
- 用$1$阶部分和，讲一讲从直线过渡到圆。为什么切口必须避开整数？
- 项目：修改程序，使其用$k$条边的正多边形来切割，并把结果与$k$增大时的圆盘作比较。
