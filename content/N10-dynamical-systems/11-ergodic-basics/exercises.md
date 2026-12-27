---
title: 练习
---

::: exercise exr:erg-periodic-average {level=1}
设$x$是周期为$p$的周期点，且$J_x$如@prop:erg-periodic-integral所述。

1. 证明对每个$m \ge 1$，都有$A_{mp} \varphi(x) = J_x(\varphi)$。
2. 求旋转为$R_{1/3}$、且$\varphi(x) = \cos 2\pi x$时的$A_n \varphi(0)$，对所有$n$都要求出。
:::

::: exercise exr:erg-identity-integrals {level=1}
1. 求有限集$\{1, \ldots, m\}$上恒等映射的所有不变积分。
2. 证明：每个满足$J(1) = 1$的正线性$J \colon C(X) \to \mathbb{R}$都是$X$上恒等映射的不变积分。何时恒等映射是唯一遍历的？
:::

::: exercise exr:erg-n-sevenths {level=1}
1. 数列$x_n = \frac n7 \bmod 1$是等分布的吗？
2. 用@eq:erg-sorted计算$x_1, \ldots, x_{70}$的$D_{70}^*$，并证明对每个$N \ge 1$，都有$D_N^* \ge \frac1{14}$。
:::

::: exercise exr:erg-benford-seven {level=2}
1. 证明：$n \le N$中，使$2^n$的首位数字为$7$的比例趋于$\log_{10} \frac87 = 0.05799$。该包在$N = 10^5$中计入了$5797$个这样的$n$。求最小的$n$。
2. 求满足以下条件的$n \le N$的比例的极限：$2^n$以两位数字$77$开头。
:::

::: exercise exr:erg-tent-average {level=2}
设$T(y) = 1 - |2y - 1|$为帐篷映射，$h(y) = \sin^2(\pi y/2)$。

1. 求$\varphi(y) = y$沿$\frac15$的轨道的平均值。
2. 设$y_k = T^k(y)$。证明：$\varphi(x) = x$沿$h(y)$在$L$下的轨道的平均值等于$h$沿$y$在$T$下的轨道的平均值。
3. 用浮点数计算$0.3$在$T$下的轨道。为什么它在$55$步后达到$0$？它的平均值趋于什么？
:::

::: exercise exr:erg-unique-not-minimal {level=2}
1. 证明$f(x) = x/2$在$[0, 1]$上是唯一遍历的，其积分为$\varphi \mapsto \varphi(0)$；并证明$[0, 1]$不是极小集。
2. 给出圆周上的一个同胚，它唯一遍历，并且恰有一个不动点。
:::

::: exercise exr:erg-logistic-invariance {level=2}
设$\rho$为密度@eq:erg-logistic-density。

1. 证明对$0 \le c \le 1$，$\int_0^c \rho \, dx = \frac2\pi \arcsin \sqrt c$。
2. 证明$L^{-1}([0, c]) = [0, u] \cup [1 - u, 1]$，其中$u = \frac12 (1 - \sqrt{1 - c})$，并且该集合在$\rho$下的质量与$[0, c]$相同。这就证明了@prop:erg-logistic-density在区间情形下的不变性，无需用到帐篷映射。
:::

::: exercise exr:erg-doubling-many {level=2}
设$D(x) = 2x \bmod 1$，$\varphi(x) = \cos 2\pi x$。

1. 证明$D$有无穷多个不变积分。
2. 设$x$的二进制数字为$0^{m_1} (01)^{m_2} 0^{m_3} (01)^{m_4} \cdots$，其中$0^m$是$m$个零组成的块，$(01)^m$是$m$个$01$。证明：若$m_k$增长得足够快，例如$m_k = k!$，则$A_n \varphi(x)$的上极限为$1$，下极限为$-\frac12$。
:::

::: exercise exr:erg-kac-two-state {level=2}
取@ex:mk-two-state中的链，满足$0 < a, b \le 1$，使得第一状态以概率$a$转移到第二状态，第二状态以概率$b$转移到第一状态。

1. 从第一个状态出发，对每个$k \ge 1$，求首次返回恰好经过$k$步的概率。
2. 证明平均返回时间为$1 + a/b = 1/q_1$，正如Kac引理所述。
:::

::: exercise exr:erg-sqrt-n {level=2}
1. 设$0 \le a < b \le 1$。证明：满足$m^2 \le n < (m + 1)^2$和$\sqrt n - m \in [a, b)$的$n$的个数为$2m(b - a) + O(1)$，且误差界与$m$无关。
2. 推导出$\sqrt n$对$1$是等分布的，且具有$D_N^* = O(1/\sqrt N)$。
3. 证明$\log n$模$1$不是等分布的。
:::

::: exercise exr:erg-compute {level=2 compute=true}
使用`ergodic`包中的函数`Average`、`Discrepancy`、`Rotation`、`LeadingDigits`和`LeadingDigitsLog`。

1. 对$k\alpha$和$k < N$，取$N = 10, 10^2, \ldots, 10^5$，计算$N D_N^*$，其中$\alpha$是黄金数，$\alpha = \sqrt2$。哪一个增长更快？$N D_N^* / \log N$的行为如何？
2. 用两种方法统计$2^n$在$n \le 10^5$中的首位数字，并找出使小数部分$n \log_{10} 2$最接近$\log_{10} d$的$n$。
3. 把$10^7$个$0.1$相加，分别用有补偿求和和无补偿求和两种方法，将两种和与$10^6$比较。
:::

::: exercise exr:erg-lean {level=2 lean=true}
Mathlib 将`birkhoffSum f g n x`定义为`g (f^[k] x)`在`k ∈ Finset.range n`上的和，将`birkhoffAverage`定义为该和除以`n`。设`x`是`f`的一个不动点，即`Function.IsFixedPt f x`。用关于`n`的归纳法证明`birkhoffSum f g n x = n • g x`，其中`birkhoffSum_succ_apply`。然后找到引理`Function.IsFixedPt.birkhoffSum_eq`，并验证它给出同样的结论。
:::

::: exercise exr:erg-krylov-limits {level=3}
1. 对$X = [0, 1]$再次证明@thm:erg-krylov-bogolyubov，用单项式$x^m$代替@cor:sw-separable中的稠密序列。
2. 设 $\varphi \in C(X)$ 和 $x \in X$。证明序列 $A_n \varphi(x)$ 的每一个极限点都是 $J(\varphi)$，其中 $J$ 是某个不变积分。
3. 推导可知，若所有不变积分在$\varphi$处相等，则$A_n \varphi$在每一点处收敛。
:::

::: exercise exr:erg-strictly-ergodic {level=3}
设$f$是唯一遍历的，其积分是$J$。

1. 证明@thm:erg-unique-uniform的形式为：对任意$\varphi$和$\varepsilon > 0$，存在一个$N$，使得对所有$n \ge N$和所有$x$，都有$|A_n \varphi(x) - J(\varphi)| < \varepsilon$。
2. 假设对每一个$\psi \ge 0$，若它不恒等于$0$，则成立$J(\psi) > 0$。证明$f$的每一个轨道都是稠密的。
3. 证明第2部分的逆命题：若每个轨道都稠密，则对每个不恒等于$0$的$\psi \ge 0$，都有$J(\psi) > 0$。验证在@exr:erg-unique-not-minimal的映射中，这两个性质都不成立。
:::

::: exercise exr:erg-weyl-torus {level=3}
1. 陈述并证明环面$[0, 1)^2$上序列的韦伊准则，涉及函数$e^{2\pi i (k x + l y)}$和$(k, l) \ne (0, 0)$。
2. 证明$(n\alpha, n\beta)$在环面上是等分布的，当且仅当对任意整数$(k, l) \ne (0, 0)$，$k\alpha + l\beta$都不是整数。
3. 推出@fig:erg-recurrence的轨道稠密，其中$\alpha = \sqrt2 - 1$、$\beta = \sqrt3 - 1$；并且$(0, 0)$是一个回复点。
:::

::: exercise exr:erg-recurrence-proofs {level=3}
1. 证明@prop:erg-minimal-exists无需使用Zorn引理。设$U_1, U_2, \ldots$是$X$的一个可数基。构造嵌套的闭不变集$Y_0 = X \supseteq Y_1 \supseteq \cdots$，其中$Y_m$若存在$Y_{m-1}$的非空闭不变子集则避开$U_m$。
2. 设$M$是极小集，$x \in M$，$U$是与$M$相交的开集。证明存在$N$，使$M \subseteq U \cup f^{-1}(U) \cup \cdots \cup f^{-N}(U)$。
3. 推出满足$f^n(x) \in U$的时刻$n$，其间隔至多为$N + 1$。这样的点是均匀回复点。
:::

::: exercise exr:erg-weyl-paper {level=4 source=weyl1916}
阅读韦伊1916年的论文第一部分。

1. 韦伊用函数$e^{2\pi i k x}$和连续函数的夹逼法证明了他的判据。将他的论证与@thm:erg-weyl的证明进行比较。
2. 韦伊用关于次数的归纳法处理多项式$p(n)$，并采用差分步骤。详细完成从次数$1$到次数$2$的步骤，从而补全@sec:erg-weyl中关于$n^2\alpha$的概要。
:::

::: exercise exr:erg-birkhoff-paper {level=4 source=birkhoff1927}
阅读伯克霍夫1927年著作的第七章。

1. 伯克霍夫称一个运动是回复的，如果它的每一段固定长度的弧都离运动的每一点不超过$\varepsilon$。将此与@def:erg-recurrent以及@exr:erg-recurrence-proofs的第3部分比较。
2. 依照伯克霍夫的证明，闭不变集包含极小集；该证明写于Zorn引理出现之前。将其与@prop:erg-minimal-exists以及@exr:erg-recurrence-proofs的第1部分比较。
:::
