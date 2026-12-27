---
title: 古尔萨定理
---

圆盘上的全纯函数应当有原函数。由@cor:cint-primitive-star，只要证明它沿三角形边界的积分为零就可以了。当$f'$连续时，格林定理直接给出这一结论，如@sec:cint-disc所示。古尔萨找到了一个证明，只用到每一点处复导数的存在性。

## 三角形及其边界

设$T$是顶点为$z_0, z_1, z_2$的三角形，且$\partial T = [z_0, z_1, z_2, z_0]$。设$m_0, m_1, m_2$是边$[z_1, z_2]$、$[z_2, z_0]$和$[z_0, z_1]$的中点。连接中点的线段把$T$分成四个三角形，
$$ T^{(1)} = [z_0, m_2, m_1] , \quad T^{(2)} = [m_2, z_1, m_0] , \quad T^{(3)} = [m_1, m_0, z_2] , \quad T^{(4)} = [m_0, m_1, m_2] , $$
其中顶点列表给出了边界的定向。每条内部线段在四个边界中出现两次，方向各一次。由@prop:cint-reparametrization，这两个积分相互抵消，所以
$$ \oint_{\partial T} f(z) \, dz = \sum_{j=1}^{4} \oint_{\partial T^{(j)}} f(z) \, dz $$ {#eq:cint-four-triangles}
对每个在$T$上连续的函数$f$，都有上式成立。每个小三角形都与$T$相似，相似比为$\frac12$。所以它的直径$d$和周长$\ell$都是$T$的一半。

如果三个顶点共线，三角形就是一条线段，其边界沿线段的去、回两个方向行进。此时由@prop:cint-reparametrization的第3部分和第4部分，沿$\partial T$的所有积分都为零。所以只需对内部非空的三角形给出证明。

## 定理

下一个结果是**古尔萨定理**。它的第二部分允许有一个点，使$f$在该点只是连续的。

::: theorem thm:cint-goursat (古尔萨定理)
设$U$为开集，设$T \subseteq U$为一个三角形。

1. 如果$f$在$U$上是全纯的，则$\oint_{\partial T} f(z) \, dz = 0$。
2. 如果$f$在$U$上连续，且在$U \setminus \{p\}$上全纯，其中只去掉了一个点$p \in U$，则结论同样成立。
:::

::: proof
第1部分。令$\eta = \big| \oint_{\partial T} f \big|$。由@eq:cint-four-triangles，四个三角形中有一个（记作$T_1$）满足$\big| \oint_{\partial T_1} f \big| \ge \eta / 4$。用$T_1$代替$T$重复此过程，如此继续，就得到嵌套的三角形$T \supseteq T_1 \supseteq T_2 \supseteq \cdots$，满足
$$ \Big| \oint_{\partial T_n} f(z) \, dz \Big| \ge \frac{\eta}{4^n} , \qquad \operatorname{diam} T_n = \frac{d}{2^n} , \qquad L(\partial T_n) = \frac{\ell}{2^n} . $$
集合$T_n$闭、非空且嵌套，它们的直径趋于$0$。由于$\mathbb{C}$是完备的，由@thm:cmpl-cantor-intersection可知，它们恰好有一个公共点$z_0$，且$z_0 \in T \subseteq U$。

函数$f$在$z_0$处有复导数。所以
$$ f(z) = f(z_0) + f'(z_0)(z - z_0) + \varepsilon(z)(z - z_0) , $$
其中当$z \to z_0$时$\varepsilon(z) \to 0$。线性函数$f(z_0) + f'(z_0)(z - z_0)$有原函数，它是一个次数为$2$的多项式。由@thm:cint-primitive-integral，它沿闭曲线$\partial T_n$的积分为$0$。对$z \in \partial T_n$，有$|z - z_0| \le \operatorname{diam} T_n$，因为$z_0 \in T_n$。令$\varepsilon_n = \sup_{z \in T_n} |\varepsilon(z)|$。由长度估计可得
$$ \frac{\eta}{4^n} \le \Big| \oint_{\partial T_n} \varepsilon(z)(z - z_0) \, dz \Big| \le \varepsilon_n \, \frac{d}{2^n} \, \frac{\ell}{2^n} . $$
所以对每个$n$，都有$\eta \le d \, \ell \, \varepsilon_n$。三角形$T_n$收缩到$z_0$，所以$\varepsilon_n \to 0$，从而$\eta = 0$。

第2部分。如果$p \notin T$，则第1部分适用于开集$U \setminus \{p\}$上的$f$。假设$p$是三角形的一个顶点，比如$p = z_0$。对$0 < s < 1$，令$q = z_0 + s(z_1 - z_0)$和$r = z_0 + s(z_2 - z_0)$。三角形$T$是三角形$[z_0, q, r]$、$[q, z_1, z_2]$和$[q, z_2, r]$的并集，内部的边和前面一样相互抵消。后两个三角形不含$p$，所以它们的积分为$0$。第一个三角形的周长是$s \ell$。设$M$为$|f|$在$T$上的最大值。则
$$ \Big| \oint_{\partial T} f(z) \, dz \Big| = \Big| \oint_{[z_0, q, r, z_0]} f(z) \, dz \Big| \le M s \ell , $$
对每个$s > 0$都成立，所以积分为$0$。如果$p$在$T$内但不是顶点，那么从$p$到三个顶点的线段把$T$分成三个以$p$为顶点的三角形。其中有些可能退化成线段。它们的边界合起来就是$\partial T$，而且每个的积分都是$0$。
:::

::: lean thm:cint-goursat
:::

@fig:cint-goursat展示了嵌套的三角形。估计中只用到在$f'(z_0)$这一个点$z_0$处的值，但$z_0$事先是不知道的。

::: figure fig:cint-goursat {fig=n5-cint-goursat width=0.55}
左下角图中画出了@thm:cint-goursat的证明中细分的四步，所用三角形顶点为$0$、$4$和$1 + 3i$。每一步都用连接各边中点的线段把三角形分成四个，并保留其中一个。保留下来的三角形$T_1, \dots, T_4$着色越来越深。$T_4$的周长是$T$的周长$4 + \sqrt{10} + \sqrt{18} \approx 11.405$的$\frac{1}{16}$。
:::

## 矩形和其他形状

同样的证明对矩形也成立。一个边平行于坐标轴的矩形，被过它中心的直线分成四个矩形，边界积分和@eq:cint-four-triangles中一样相加。@exr:cint-goursat-rectangle要求写出细节。古尔萨的论文和 Mathlib 中用的就是这种形式。

对于没有复导数的函数，该定理不成立。取$f(z) = \bar z$以及顶点为$0$、$1$和$i$的三角形$T$，沿三条边计算可得$\oint_{\partial T} \bar z \, dz = i$，它等于$2i$乘以$T$的面积。@exr:cint-conjugate-area用格林定理说明了因子$2i$的来源。

::: check chk:cint-goursat
1. 在第1部分的证明中，为什么对$z \in \partial T_n$有$|z - z_0| \le \operatorname{diam} T_n$？
2. 对顶点为$0$、$1$和$i$的三角形计算$\oint_{\partial T} z^2 \, dz$，分别用古尔萨定理和原函数各算一次。
3. 第1部分的证明在哪里用到了$T \subseteq U$，而不只是用到$\partial T \subseteq U$？
:::
