---
title: 练习
---

::: exercise exr:bap-t4-t5 {level=1}
1. 由@eq:bap-chebyshev-rec计算$T_4$和$T_5$。
2. 验证$T_4(\cos \theta) = \cos 4\theta$在$\theta = \frac{\pi}{3}$处成立。
3. 将$x^4$表示为$T_0$、$T_2$和$T_4$的组合。
:::

::: exercise exr:bap-zeros-t3 {level=1}
1. 用@eq:bap-chebyshev-zeros求$T_3$在$[-1, 1]$上的零点和极值点。
2. 验证$\frac{1}{4} T_3$是首一多项式，且其最大范数为$\frac{1}{4}$。
3. 与首一三次多项式$x (x^2 - 1)$的最大范数比较，后者的零点等间距。
:::

::: exercise exr:bap-ls-line {level=1}
设$f(x) = e^{x}$在$[0, 1]$上。

1. 解2-范数下的正规方程@eq:bap-normal以求最佳直线。你应该会得到$0.8731 + 1.6903 x$。
2. 求这条直线在$[0, 1]$上的最大误差。
3. 极小极大直线的斜率为$e - 1$。用@thm:bap-equioscillation求出它，并比较两个最大误差。
:::

::: exercise exr:bap-check-alternation {level=1}
用@thm:bap-equioscillation判断每一个说法是否正确。

1. 在$[-1, 1]$上，$x^2$的最佳直线是常数$\frac{1}{2}$。
2. 在$[-1, 1]$上，$x^3$的最佳二次多项式为$\frac{3}{4} x$。
3. 在$[0, 1]$上，$x^2$的最佳直线是$x$。
:::

::: exercise exr:bap-strict-convex {level=2}
一个范数是严格凸的，如果$\lVert u \rVert = \lVert v \rVert = 1$和$u \ne v$蕴含$\lVert \frac{1}{2}(u + v) \rVert < 1$。

1. 在严格凸范数下，有限维子空间上的最佳逼近是唯一的。
2. 证明 2-范数是严格凸的。
3. 证明$C[0, 1]$上的最大范数不是严格凸的，取$u = 1$和$v = x$。
:::

::: exercise exr:bap-nonhaar {level=2}
设$f(x) = 1 - \lvert x \rvert$定义在$[-1, 1]$上，并设$W = \operatorname{span}\{x\}$。

1. 证明对每一个$c$，当满足$\lvert c \rvert \le 1$时，有$\lVert f - c x \rVert_\infty = 1$，且在$\lvert c \rvert > 1$情况下其值更大。
2. 可得，从$W$出发的最佳一致逼近不唯一。
3. $W$中每一个非零元素都在$0$处消失。这破坏了@thm:bap-equioscillation中唯一性的论证。
:::

::: exercise exr:bap-legendre-rec {level=2}
利用@thm:bap-three-term中的递推关系，求$w = 1$在$[-1, 1]$上的表达式。

1. 证明所有$\alpha_k$均为$0$，由对称性可知。
2. 计算 $\beta_1 = \frac{1}{3}$ 和 $\beta_2 = \frac{4}{15}$，求出首一多项式 $p_2 = x^2 - \frac{1}{3}$ 和 $p_3 = x^3 - \frac{3}{5} x$。
3. 验证@eq:bap-legendre中的$p_2$和$p_3$分别是$P_2$和$P_3$的倍数。
:::

::: exercise exr:bap-best-constant {level=2}
1. 在区间$[-1, 1]$上，求$e^{x}$在 1-范数、2-范数和最大范数下的最佳常数逼近。
2. 在 1-范数下，$f$的最佳常数是中位数值：使得$f > c$和$f < c$所对应的集合长度相等。
3. 将三个常数按顺序排列，并从$e^{x}$的形状解释其顺序。
:::

::: exercise exr:bap-sqrt-line {level=2}
1. 求$\sqrt{x}$在$[0, 1]$上的最佳一致逼近直线，并证明它是$x + \frac{1}{8}$，且$E_1 = \frac{1}{8}$。
2. 在 2-范数意义下，求$\sqrt{x}$在$[0, 1]$上的最佳直线及其最大误差。
3. 证明代换 $x = t^2$ 将第一部分转化为 $t$ 由 $a + b t^2$ 在 $[0, 1]$ 上的最佳逼近，并以这种形式验证你的答案。
:::

::: exercise exr:bap-abs-coeffs {level=2}
1. 由@eq:bap-cheb-coeff可知，$\lvert x \rvert$的切比雪夫系数为$a_0 = \frac{2}{\pi}$，$a_{2m} = \frac{4}{\pi} \cdot \frac{(-1)^{m + 1}}{4m^2 - 1}$对应$m \ge 1$，以及$0$对应奇数$k$。
2. 用被省略的系数之和来界定 $\lVert \lvert x \rvert - f_n \rVert_\infty$，并证明它等于 $O(1/n)$。
3. 与@fig:bap-equioscillation中的$E_n(\lvert x \rvert)$比较。
:::

::: exercise exr:bap-remez-exp {level=2 compute=true}
使用`approx`包中的Go函数`Remez`，在$[-1, 1]$上对$E_n(e^{x})$进行$n = 1, \dots, 10$的计算。

1. 打印$E_n \cdot 2^{n} (n + 1)!$并检查它趋近于$1$；你应该在$n = 4$处得到约$1.0496$，在$n = 8$处得到$1.0278$。
2. 利用@sec:bap-series中的系数$a_k = 2 I_k(1)$，以及@prop:bap-de-la-vallee-poussin，解释这个极限。
3. 将$E_n$与相同次数的切比雪夫插值的误差进行比较。
:::

::: exercise exr:bap-weak-alternation {level=3}
设$x_0 < x_1 < \dots < x_n$，且设$q \in \mathcal{P}_{n - 1}$满足：对一切$j$，都有$(-1)^{j} q(x_j) \ge 0$。

1. 证明 $\sum_j q(x_j)/\ell'(x_j) = 0$，其中 @def:itp-node-polynomial 的节点多项式为 $\ell$。
2. 求$\ell'(x_j)$的符号，并由此得出$q = 0$。
3. 利用这一结论，证明$2^{1 - n} T_n$是$[-1, 1]$上最大范数为$2^{1 - n}$的唯一$n$次首一多项式。
4. 给出@thm:bap-equioscillation中唯一性部分的另一个证明。
:::

::: exercise exr:bap-gauss-nodes {level=3}
设$p_n$为关于权重$w$在$[a, b]$上的次数为$n$的正交多项式，其零点为$x_1, \dots, x_n$（@prop:bap-zeros-real）。

1. 证明存在权重$w_1, \dots, w_n$，使得对一切$q \in \mathcal{P}_{n - 1}$，都有$\sum_j w_j q(x_j) = \int_a^b q \, w \, dx$。
2. 将$q \in \mathcal{P}_{2n - 1}$除以$p_n$，并证明该公式对$q$也成立。
3. 取拉格朗日基多项式$\ell_j$，将公式用于$\ell_j^2$，以证明$w_j > 0$。
:::

::: exercise exr:bap-hilbert-cond {level=3}
1. 证明：对一切$c \ne 0$，都有$\lambda_{\max}(H_n) \ge 1$和$\lambda_{\min}(H_n) \le c^{\mathsf T} H_n c / c^{\mathsf T} c$。
2. 取$c$为在$[0, 1]$上具有最小最大范数的次数为$n - 1$的首一多项式的系数。证明该范数为$2 \cdot 4^{1 - n}$。
3. 得出$\kappa_2(H_n) \ge 16^{n}/64$，并与@fig:bap-hilbert比较。
:::

::: exercise exr:bap-bv-one {level=3}
设$f$在$[-1, 1]$上连续，其切比雪夫系数为$a_k$，设$f'$属于@prop:bap-bv-decay类，其系数为$b_k$，总变分为$V$。

1. 使用$T_{k + 1}'/(k + 1) - T_{k - 1}'/(k - 1) = 2T_k$来证明$a_k = (b_{k - 1} - b_{k + 1})/(2k)$对$k \ge 2$成立。
2. 由情形$\nu = 0$推导出$\lvert a_k \rvert \le 2V/(\pi (k^2 - 1))$。
3. 证明该上界对 $\lvert x \rvert$ 是紧的。
:::

::: exercise exr:bap-remez-convergence {level=4 source=remez1934}
依照雷梅斯的论文，证明雷梅斯算法中的分层误差$\lvert E \rvert$递增并收敛于$E_n(f)$，且对光滑的$f$，其收敛是二次的。
:::

::: exercise exr:bap-cheb-lebesgue {level=4 source=trefethen2019}
证明$n + 1$个切比雪夫点处的勒贝格常数满足$\Lambda_n \le \frac{2}{\pi} \log(n + 1) + 1$，且常数$\frac{2}{\pi}$不能再小。
:::

## 谈谈它

- 2-范数通过求解线性方程组可得最佳逼近，而最大范数需迭代计算。为何人们仍偏好使用最大范数来实现库函数如$e^{x}$和$\sin x$？
- 切比雪夫插值从未比最佳逼近差几倍。何时这个倍数值得采用雷梅斯算法的代价？
- 切比雪夫系数的衰减速度告诉我们函数$f$的光滑程度。程序如何利用这一点来决定停止位置？
- 小项目：编写一个 Go 程序，接受一个函数，计算其切比雪夫系数，逐步增加$n$，当最后几项系数小于$10^{-15}$时停止。然后报告次数、积分以及在细网格上的最大误差。
