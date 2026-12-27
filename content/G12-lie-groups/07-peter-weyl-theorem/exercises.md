---
title: 练习
---

::: exercise exr:pewe-circle {level=1}
当$G = U(1)$时，把@thm:pewe-peter-weyl、@thm:pewe-plancherel和@cor:pewe-class-functions写成关于周期为$2\pi$的函数的命题。
:::

::: exercise exr:pewe-su2-entries {level=1}
在$SU(2)$上，把$a = \cos\eta \, e^{i\xi}$和$b = \sin\eta \, e^{i\zeta}$写成参数形式，其中$0 \le \eta \le \frac\pi2$。那么$\mu_G$是$\frac1{4\pi^2}\sin 2\eta \, d\eta \, d\xi \, d\zeta$。利用这些积分，对四个元素$a$、$-\bar b$、$b$、$\bar a$验证@eq:pewe-orthogonality。
:::

::: exercise exr:pewe-tensor {level=1}
证明$\mathcal{M}(V \otimes W)$是由乘积$\varphi\psi$张成的，其中$\varphi \in \mathcal{M}(V)$，$\psi \in \mathcal{M}(W)$。求$SU(2)$下$\mathcal{M}(\mathbb{C}^2 \otimes \mathbb{C}^2)$的一个基。
:::

::: exercise exr:pewe-character-convolution {level=1}
设$V, V' \in \widehat G$。计算$\chi_V * \chi_{V'}$。求出所有满足$f * f = f$、且位于特征标张成空间中的$f$。
:::

::: exercise exr:pewe-abelian {level=2}
设紧群$G$的所有不可约表示的维数为$1$。证明$G$是阿贝尔群。
:::

::: exercise exr:pewe-finite {level=2}
设有限群$G$有$N$个元素、$c$个共轭类。证明$\sum_{V \in \widehat G} d_V^2 = N$，且$\widehat G$有$c$个元素。求三个元素的置换对应的$d_V$。
:::

::: exercise exr:pewe-cp2 {level=2}
设$H \cong U(2)$是$SU(3)$中保持直线$\mathbb{C}\mathbf{e}_3$的子群，因此$\mathbb{CP}^2 = SU(3)/H$。设$\mathcal{P}_k$是$\mathbb{C}^3$上关于$z$为$k$次齐次、关于$\bar z$为$k$次齐次的多项式空间，$\mathcal{H}_k$是$p \in \mathcal{P}_k$中满足$\sum_i \frac{\partial^2p}{\partial z_i\partial\bar z_i} = 0$的子空间。

1. 证明 $\mathcal{P}_k = \mathcal{H}_k \oplus |z|^2\mathcal{P}_{k-1}$ 和 $\dim\mathcal{H}_k = (k + 1)^3$。
2. 证明 $\dim\mathcal{P}_k^H = k + 1$。
3. 可得$L^2(\mathbb{CP}^2)$是空间$\mathcal{H}_k$的正交和，且每个空间都是不可约的。
:::

::: exercise exr:pewe-random-angle {level=2}
每一步中，轴均匀选取，角度与轴无关，在$[0, \pi]$上的密度为$w$。求因子$r_l$。角度均匀时，它们是什么？把上界与@ex:pewe-quarter比较。对于哪些$w$，所有满足$l \ge 1$的$r_l$都等于$0$？
:::

::: exercise exr:pewe-countable {level=2}
设$G$是一个紧致李群。利用一个忠实表示，找出一个在$C(G)$中稠密的可数函数集。从而得出$L^2(G)$具有一个可数完备正交归一系。
:::

::: exercise exr:pewe-infinite-torus {level=2}
设$G$为可数无穷多个圆的乘积。求$\widehat G$，并证明$G$没有忠实表示。
:::

::: exercise exr:pewe-even {level=2}
设$\rho \colon SU(2) \to SO(3)$是二重覆盖。证明：$\varphi \mapsto \varphi \circ \rho$是从$\mathcal{R}(SO(3))$到全体满足$\psi(-g) = \psi(g)$的$\psi \in \mathcal{R}(SU(2))$所成集合的双射；其中后一个集合由$S^3$上的偶函数组成。奇函数中会出现哪些$V_m$？
:::

::: exercise exr:pewe-limit {level=3}
设$G$是一个紧致群。证明存在闭合正规子群$N_1 \supseteq N_2 \supseteq \cdots$，使得每个$G/N_j$同构于一个紧致李群，且$\bigcap_j N_j = \{e\}$。证明$g \mapsto (gN_1, gN_2, \dots)$是$G$到所有序列$(x_j)$的同构，这些序列满足$x_j \in G/N_j$，且当$j$趋于无穷时，$x_{j+1}$趋于$x_j$。
:::

::: exercise exr:pewe-uniform {level=3}
若对每个$f \in C(G)$都有$\frac1N\sum_{n \le N} f(x_n) \to \int_G f \, dg$，则紧群$G$中的序列$x_1, x_2, \dots$是一致分布的。证明：这当且仅当对每个非平凡不可约表示的每个矩阵系数$\varphi$都有$\frac1N\sum_{n \le N} \varphi(x_n) \to 0$。对哪些$x \in U(1)$，$x, x^2, x^3, \dots$是一致分布的？
:::

::: exercise exr:pewe-dense {level=3}
1. 证明：$SU(2)$中单个元素的幂永远不会在$SU(2)$中稠密。
2. 设$a = \frac15(3 + 4i)$和$b = \frac15(3 + 4j)$为单位四元数。证明对$n \ge 1$，$(3 + 4i)^n - (3 + 4i)$的坐标能被$5$整除，因此$a^n \ne 1$。证明$a$和$b$的各次幂的乘积在$SU(2)$中稠密。
:::

::: exercise exr:pewe-tannaka {level=4 source=tannaka1939}
紧群$G$的表示决定了$G$。对$G$的每个表示$V$，给定线性映射$u_V \colon V \to V$，使得

- 对每个 $G$-映射 $S \colon V \to V'$，有$Su_V = u_{V'}S$，
- $u_{V \otimes V'} = u_V \otimes u_{V'}$、$u_{\overline V} = \overline{u_V}$和$u_{\mathbb{C}} = 1$对应于平凡表示。

证明：恰好存在一个满足$u_V = g|_V$的$g \in G$，对所有$V$成立。先从任意一个$V$开始：如果$u_V$不在$G$的像$\rho(G)$中，就用关于各元素及其共轭的多项式把$\rho(G)$与$\rho(G)u_V$分开。
:::

::: exercise exr:pewe-planes {level=4 source=rosenthal1994}
在$\mathbb{R}^n$中选取一个均匀随机平面，在这个平面内以固定角度$\theta \in (0, \pi]$旋转，正反两个方向各以概率$\frac12$选取。独立重复。设$T_m$为经过$m$步后所得乘积的迹，并设$a = 1 - \cos\theta$。

1. 证明$T_m$的均值是$n(1 - \frac{2a}n)^m$。
2. 利用$\mathbb{C}$和$\Lambda^2$的部分以及$\mathbb{C}^n \otimes \mathbb{C}^n$中迹为$0$的对称矩阵，求$T_m^2$的均值。
3. 设$c > 0$，设$m$为$\frac{n(\log n - c)}{2a}$的整数部分。证明：当$n \to \infty$时，概率分布与$\mu_{SO(n)}$的距离$d_{TV}$的下极限至少为$1 - 8e^{-2c}$。因此大约需要$\frac{n\log n}{2(1 - \cos\theta)}$步。
:::

::: exercise exr:pewe-sixty {level=2 compute=true}
每次旋转的角度为$60^\circ$。计算前$12$个因子$r_l$，以及$n = 1, \dots, 10$的界$\frac12\sqrt{B_n}$。按该界估计，旋转多少次后距离不超过$0.05$？与旋转$90^\circ$相比如何？
:::

::: exercise exr:pewe-lean {level=1 lean=true}
设$G$是有限群，它在复向量空间$V$上的表示为$\rho$，其中只有$0$被所有$g$固定。在 Lean 中证明：对每个线性形式$f$和每个$v \in V$，有$\sum_g f(\rho(g)v) = 0$。
:::

::: lean exr:pewe-lean
:::
