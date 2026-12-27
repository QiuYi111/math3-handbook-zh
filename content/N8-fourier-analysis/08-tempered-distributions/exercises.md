---
title: 练习
---

::: exercise exr:tdis-delta-pairs {level=1}
设 $a > 0$。求 $\frac12(\delta_a + \delta_{-a})$、$\delta_a - \delta_{-a}$ 和 $\delta_a'$ 在 $\mathbb{R}$ 上的变换。
:::

::: exercise exr:tdis-square {level=1}
求$(x - 1)^2$在$\mathbb{R}$上的变换。用测试函数$e^{-\pi x^2}$验证。
:::

::: exercise exr:tdis-sign {level=1}
由定义证明$|x|' = \operatorname{sgn}$和$|x|'' = 2\delta$在$\mathcal{S}'(\mathbb{R})$中成立。推得$|x|$的变换$U$满足$\xi^2 U = -\frac{1}{2\pi^2}$。
:::

::: exercise exr:tdis-not-tempered {level=2}
1. 证明$e^x \cos(e^x)$作为有界函数的导数，在$\mathbb{R}$上定义缓增分布。
2. 证明$\sum_{k \ge 1} k^5 \delta_k$是缓增的，而分布$\sum_{k \ge 1} e^k \delta_k$不是。
:::

::: exercise exr:tdis-cos {level=2}
设 $a > 0$。求 $\cos 2\pi a x$、$\cos^2 2\pi a x$ 和 $\operatorname{sgn}(x) \cos 2\pi a x$ 在 $\mathbb{R}$ 上的变换。
:::

::: exercise exr:tdis-pv {level=2}
求$\operatorname{pv} \frac1x$的变换，不用符号函数。对$0 < \varepsilon < R$，将$\int_{\varepsilon \le |x| \le R} \frac{\hat \varphi(x)}{x} \, dx$写成$\int m_{\varepsilon, R}(\xi) \varphi(\xi) \, d\xi$，并使用狄利克雷积分（@prop:res-dirichlet-integral）。
:::

::: exercise exr:tdis-delta-h {level=2}
对哪些$s$，$\delta^{(m)}$（$m \ge 0$）和$\operatorname{pv} \frac1x$属于$H^s(\mathbb{R})$？证明$\operatorname{sgn}$不属于任何$H^s(\mathbb{R})$。
:::

::: exercise exr:tdis-division {level=2}
1. 设$T \in \mathcal{S}'(\mathbb{R})$满足$xT = 0$。证明$T = c \, \delta$，其中$c$为常数。
2. 求出所有满足$xT = 1$的$T \in \mathcal{S}'(\mathbb{R})$。其中哪些是奇分布？
3. 由$\operatorname{sgn}' = 2\delta$推导出$\operatorname{sgn}$的变换。
:::

::: exercise exr:tdis-chirp {level=2}
对$\operatorname{Re} z > 0$，函数$e^{-\pi z x^2}$的变换是$z^{-1/2} e^{-\pi \xi^2 / z}$，其根位于正实轴上。从情形$z > 0$出发，令$z \to -i$即可证明这一点，并说明函数$e^{i\pi x^2}$的变换是$e^{i\pi/4} e^{-i\pi \xi^2}$。
:::

::: exercise exr:tdis-isomorphism {level=3}
1. 设$T \in \mathcal{S}'(\mathbb{R}^n)$。求函数$f_j \in C_c^\infty(\mathbb{R}^n)$，使得$f_j \to T$在$\mathcal{S}'(\mathbb{R}^n)$中成立。
2. 证明$T \mapsto \hat T$是将$\mathcal{S}'(\mathbb{R}^n)$弱*连续地映射到自身的唯一一个由$C_c^\infty(\mathbb{R}^n)$上的积分给出的映射。
:::

::: exercise exr:tdis-l2-restriction {level=3}
给出@thm:tdis-l2-restriction的一个第二证明，该证明使用@thm:plch-schwartz但不使用@thm:plch-plancherel。首先证明$T \in \mathcal{S}'(\mathbb{R}^n)$是函数$f \in L^2(\mathbb{R}^n)$当且仅当$|T(\varphi)| \le C \lVert \varphi \rVert_2$对所有$\varphi \in \mathcal{S}(\mathbb{R}^n)$成立，并且最小的$C$是$\lVert f \rVert_2$。
:::

::: exercise exr:tdis-comb {level=3}
证明$\hat \delta_{\mathbb{Z}} = \delta_{\mathbb{Z}}$，但不使用泊松求和公式。

1. 设$T \in \mathcal{S}'(\mathbb{R})$满足$T(\cdot - 1) = T$和$e^{2\pi i x} T = T$。证明$T = c \, \delta_{\mathbb{Z}}$。
2. 证明$\hat \delta_{\mathbb{Z}}$同时具有这两个性质，并用高斯函数求出$c$。
:::

::: exercise exr:tdis-sobolev-embedding {level=3}
1. 设$0 < \sigma < 1$，$s = \frac n2 + \sigma$。证明：对$f \in H^s(\mathbb{R}^n)$有$|f(x) - f(y)| \le C |x - y|^\sigma \lVert f \rVert_{H^s}$。
2. 设$\hat T(\xi) = \frac{(1 + |\xi|^2)^{-n/2}}{\log(2 + |\xi|^2)}$。证明$T \in H^{n/2}(\mathbb{R}^n)$，并证明$T$不是有界函数。
:::

::: exercise exr:tdis-liouville {level=3}
设$T \in \mathcal{S}'(\mathbb{R}^n)$满足$\Delta T = 0$。证明$T$是一个多项式。由此推出：$\mathbb{R}^n$上的有界调和函数必为常数。
:::

::: exercise exr:tdis-schwartz-structure {level=4 source=schwartz1950}
在$\mathbb{R}$上证明@thm:tdis-structure。设$|T(\varphi)| \le C q_N(\varphi)$。

1. 证明$|T(\varphi)| \le C' \sum_{j \le N + 1} \int (1 + |x|)^N |\varphi^{(j)}(x)| \, dx$。
2. 由此推出$T = \sum_{j \le N + 1} g_j^{(j)}$，其中$g_j$可测，且满足$|g_j(x)| \le C''(1 + |x|)^N$。
3. 把$T$写成某个多项式增长的连续函数的一阶导数。
:::

::: exercise exr:tdis-bochner {level=4 source=bochner1932}
在分布理论出现之前，博赫纳就为多项式增长函数给出了变换。设$\int_{\mathbb{R}} \frac{|f(x)|}{1 + x^2} \, dx < \infty$，并且
$$ E(\xi) = \int_{\mathbb{R}} f(x) \, \frac{e^{-2\pi i x \xi} - \ell(x, \xi)}{(-2\pi i x)^2} \, dx , \qquad \ell(x, \xi) = \begin{cases} 1 - 2\pi i x \xi , & |x| \le 1 , \\ 0 , & |x| > 1 . \end{cases} $$
证明$E$是连续的，且$|E(\xi)| \le C(1 + \xi^2)$；并证明$\hat f = E''$在$\mathcal{S}'(\mathbb{R})$中成立。求$E$，在$f = 1$时，允许差一个次数不超过$1$的多项式。
:::

::: exercise exr:tdis-delta-compute {level=2 compute=true}
设$b(x) = e^{1 - 1/(1 - x^2)}$在$|x| < 1$时成立，在其他地方$b(x) = 0$。计算$\sum_{|k| \le N} e^{2\pi i k x}$与$b$的配对，其中$N = 4, 8, 16, 32$。极限是什么？为什么当$N$很大时，误差比$\frac1N$的任何次幂都小？
:::

::: exercise exr:tdis-lean {level=2 lean=true}
在 Lean 中陈述：$\mathbb{R}$上位于$0$的 delta 函数，其变换作为缓增分布是勒贝格测度。并基于 Mathlib 给出证明。
:::

## 谈一谈

- 向朋友解释：为什么检验函数的类越大，泛函的类反而越小。用$e^x$和高斯函数来说明。
- 与小组讨论：纯波只有一个频率，而 delta 函数在所有频率上都有相同的量。哪些缓增分布介于两者之间？
- 用自己的话讲主要思想：我们怎样才能只改变用来检验一个对象的函数，就对它做变换？
- 项目：画出部分和$\sum_{|k| \le N} e^{2\pi i k x}$以及它们在$N$上的平均，即第二章中的费耶核。两幅图都画出来，并说明每幅图展示的是哪种收敛。
