---
title: 答案与解法
---

## 检验一下自己

::: answer chk:lmm-adams
1. 拉格朗日基函数之和等于 1，因为它们能精确插值常数 1。将$\sum_j \ell_j = 1$在最后一个步长上积分：以$h$为单位，权重之和等于步长 1。
2. $y_2 = e^{-0.1} + 0.1 \, (-\frac{3}{2} e^{-0.1} + \frac{1}{2}) = 0.819112$，与$e^{-0.2} = 0.818731$相比。误差为$-3.8 \cdot 10^{-4}$。
3. 由@eq:lmm-milne乘以因子$-\frac{1}{6}$得到：$-\frac{1}{6} (1.2316 - 1.2340) = 4 \cdot 10^{-4}$。
:::

::: answer chk:lmm-general
1. AB3 方法得到 $\rho(\zeta) = \zeta^{3} - \zeta^{2}$、$\sigma(\zeta) = \frac{1}{12} (23 \zeta^{2} - 16 \zeta + 5)$。BDF2 方法得到 $\rho(\zeta) = \zeta^{2} - \frac{4}{3} \zeta + \frac{1}{3}$、$\sigma(\zeta) = \frac{2}{3} \zeta^{2}$。
2. 由$\alpha = (0, -1, 1)$和$\beta = (-\frac{1}{2}, \frac{3}{2}, 0)$得：$C_0 = 0$，$C_1 = 1 - 1 = 0$，$C_2 = \frac{3}{2} - \frac{3}{2} = 0$和$C_3 = \frac{7}{6} - \frac{3}{4} = \frac{5}{12}$。由于$\sigma(1) = 1$，误差常数为$\frac{5}{12}$。
3. $C_0 = a - (1 + a) + 1 = 0$对每个$a$成立，且$C_1 = a + 2 - 2 = a$。所以$a = 0$。
:::

::: answer chk:lmm-consistency
1. AB3：$\rho'(1) = 3 - 2 = 1 = \sigma(1)$。BDF2：$\rho'(1) = 2 - \frac{4}{3} = \frac{2}{3} = \sigma(1)$。Milne-Simpson：$\rho'(1) = 2$和$\sigma(1) = \frac{1}{3} (1 + 4 + 1) = 2$。三种方法都满足$\rho(1) = 0$。
2. 是的：$\rho(1) = 0$和$\rho'(1) = 1 = \sigma(1)$成立。但$C_2 = \frac{3}{2} - 2 = -\frac{1}{2}$，所以阶为 1。
3. $\rho'(1) = 2$和$\sigma(1) = 1 + \beta_0$，所以$\beta_0 = 1$。这就是两步的梯形法则。
:::

::: answer chk:lmm-zero-stability
1. $\zeta^{2} - \zeta - 1$的根是$\phi = \frac{1}{2} (1 + \sqrt{5})$和$\psi = \frac{1}{2} (1 - \sqrt{5})$，以及$x_n = (\phi^{n} - \psi^{n})/\sqrt{5}$，即斐波那契数。
2. $\zeta^{3} - \zeta = \zeta (\zeta - 1)(\zeta + 1)$有单根$0, \pm 1$，所以是。$\zeta^{3} - \zeta^{2} - \zeta + 1 = (\zeta - 1)^{2} (\zeta + 1)$在圆上有一个二重根 1，所以不是。
3. $A = \begin{bmatrix} 0 & 1 \\ -\frac{1}{3} & \frac{4}{3} \end{bmatrix}$，其特征值为 1 和$\frac{1}{3}$，二者是$\rho$的根。
:::

::: answer chk:lmm-equivalence
1. 收敛只要求初始值随$h \to 0$趋于精确值。$x_n$不趋于 0，但$\sqrt{h} \, x_n$趋于 0。$x_n$在$n = (T - t_0)/h$中的增长仍快于$1/\sqrt{h}$，因此误差不趋于 0。
2. 零稳定性给出了一个范数，使$\lVert A \rVert \le 1$，因此旧误差的传播保持有界。一致性给出局部误差$\tau_{n + k} = o(h)$，这由@eq:lmm-tau-small得到，因此所有步上的局部误差之和趋于 0。
3. 误差为$O(h^{3})$，因此误差缩小为原来的八分之一，约为$10^{-6}$。
:::

::: answer chk:lmm-first-barrier
1. 显式格式的阶至多为 3，隐式格式的阶至多为 4，因为 3 是奇数。
2. 两步的阿当斯-莫尔顿方法有$\rho(\zeta) = \zeta^{2} - \zeta$，所以$a = 0$。于是$\beta = (-\frac{1}{12}, \frac{2}{3}, \frac{5}{12})$，即 AM3 的系数。
3. 不对。对$k = 3$，界限为$k + 1 = 4$。
:::

::: answer chk:lmm-practice
1. AB4 每步进行一次求值：4000 次，加上初始值的几次。PECE 对每步进行两次：8000 次。
2. 一步法仅使用$y_n$，因此任何$h$都可用于下一步。多步法在具有步长$h$的网格上使用过去值，且新步长需要新的过去值。
3. 由@thm:lmm-order-convergence可知，初始误差必须为$O(h^{6})$。否则它们会限制全局误差，使该方法表现得像低阶方法。
:::

## 练习题

::: solution exr:lmm-ab2
令$t = t_n + sh$，节点$s = 0, 1$处的基函数为$\ell_0(s) = 1 - s$和$\ell_1(s) = s$。在从$s = 1$到$s = 2$的一步上，
$$ \int_1^2 (1 - s) \, ds = -\tfrac{1}{2} , \qquad \int_1^2 s \, ds = \tfrac{3}{2} , $$
所以 $y_{n + 2} = y_{n + 1} + h (\frac{3}{2} f_{n + 1} - \frac{1}{2} f_n)$。由 @prop:lmm-adams-coefficients，得 $\gamma_2 = \frac{1}{2} \int_1^2 s (s - 1) \, ds = \frac{1}{2} \big( \frac{7}{3} - \frac{3}{2} \big) = \frac{5}{12}$。
:::

::: solution exr:lmm-am-polys
AM2 是梯形法：$\rho(\zeta) = \zeta - 1$和$\sigma(\zeta) = \frac{1}{2} (\zeta + 1)$，其中$\rho'(1) = 1 = \sigma(1)$。AM3 有$\rho(\zeta) = \zeta^{2} - \zeta$和$\sigma(\zeta) = \frac{1}{12} (5 \zeta^{2} + 8 \zeta - 1)$，其中$\rho'(1) = 1$和$\sigma(1) = \frac{12}{12} = 1$。两种方法都满足$\rho(1) = 0$。
:::

::: solution exr:lmm-consistency-three
1. $\rho(\zeta) = \zeta^{2} - 1$和$\sigma(\zeta) = 2 \zeta^{2}$：$\rho(1) = 0$和$\rho'(1) = 2 = \sigma(1)$，所以是一致的。根$\pm 1$是单根，所以是零稳定的。
2. $\rho(\zeta) = \zeta^{3} - 1$和$\sigma(\zeta) = 3 \zeta$：因为$\rho'(1) = 3 = \sigma(1)$，所以是一致的。根是 1 的三个立方根，都是单根且在圆上，所以是零稳定的。它的阶为 1，因为$C_2 = \frac{9}{2} - 3 \ne 0$。
3. $\rho(\zeta) = (\zeta - 1)^{2}$和$\sigma(\zeta) = \zeta - 1$：$\rho(1) = 0$和$\rho'(1) = 0 = \sigma(1)$，所以是一致的。二重根 1 破坏了根条件，所以不是零稳定的，由@thm:lmm-equivalence可知它不收敛。
:::

::: solution exr:lmm-bdf2-roots
$\rho(\zeta) = \zeta^{2} - \frac{4}{3} \zeta + \frac{1}{3} = (\zeta - 1)(\zeta - \frac{1}{3})$。对$y' = 0$，方程$y_n = c_1 + c_2 3^{-n}$在条件$c_1 + c_2 = 1$下，由$c_1 + \frac{1}{3} c_2 = 1 + \varepsilon$得到$c_2 = -\frac{3}{2} \varepsilon$和$c_1 = 1 + \frac{3}{2} \varepsilon$。所以$y_n \to 1 + \frac{3}{2} \varepsilon$。初始误差保持有界，并随$\varepsilon$趋于 0。
:::

::: solution exr:lmm-leapfrog-order
这里$\alpha = (-1, 0, 1)$，且$\beta = (0, 2, 0)$。于是$C_0 = 0$、$C_1 = 2 - 2 = 0$、$C_2 = \frac{4}{2} - 2 = 0$和$C_3 = \frac{8}{6} - \frac{2}{2} = \frac{1}{3}$。所以阶为 2；结合$\sigma(1) = 2$，误差常数为$\frac{1}{6}$。$\rho(\zeta) = \zeta^{2} - 1$的根$\pm 1$都是单根，所以该方法是零稳定的。
:::

::: solution exr:lmm-error-constants
AB2 有$C_3 = \frac{5}{12}$（@chk:lmm-general）和$\sigma(1) = 1$。AM2 有$\alpha = (-1, 1)$和$\beta = (\frac{1}{2}, \frac{1}{2})$，所以$C_3 = \frac{1}{6} - \frac{1}{2} \cdot \frac{1}{2} = -\frac{1}{12}$，且$\sigma(1) = 1$。局部误差的主项为$\frac{5}{12} h^{3} y'''$和$-\frac{1}{12} h^{3} y'''$。在同一问题上，全局误差在最低阶近似下是局部误差主项的线性函数。所以两个全局误差相差因子$-5$，在对数坐标下，两条二阶的误差曲线平行，彼此相差因子 5。
:::

::: solution exr:lmm-double-root
$\rho(\zeta) = (\zeta - 1)^{2}$有一个二重根1，因此由@thm:lmm-difference-equation得$x_n = a + bn$。由$x_0 = 1$和$x_1 = 1.1$可知$x_n = 1 + 0.1 n$。关于$y' = 0$的方法，取$y_0 = 0$和$y_1 = h$。初始值趋近于精确值0，但$y_n = nh$，所以在$t = T$处，对每一个$h$，其值为$T - t_0$。误差不趋近于0。
:::

::: solution exr:lmm-milne-stable
$\rho(\zeta) = \zeta^{2} - 1$有单根$\pm 1$，所以该方法是零稳定的。对于$\sigma(\zeta) = \frac{1}{3} (\zeta^{2} + 4 \zeta + 1)$，在$\pm 1$附近寻找$\rho - h \lambda \sigma$的根。取$\zeta = 1 + \delta$：一阶近似下，$2 \delta = h \lambda \sigma(1) = 2 h \lambda$，所以$\zeta_1 \approx 1 + h \lambda$。取$\zeta = -1 + \delta$：$-2 \delta = h \lambda \sigma(-1) = -\frac{2}{3} h \lambda$，所以$\zeta_2 \approx -1 + \frac{1}{3} h \lambda$。第一个根趋于$e^{h \lambda}$，第二个根是@sec:lmm-first-barrier的寄生根。
:::

::: solution exr:lmm-pece2
P: $y^{P} = e^{-0.1} + 0.1 \, (-\frac{3}{2} e^{-0.1} + \frac{1}{2}) = 0.8191118$。E: $f^{P} = -0.8191118$。C: $y^{C} = e^{-0.1} + 0.05 \, (f^{P} - e^{-0.1}) = 0.8186400$。精确值为$e^{-0.2} = 0.8187308$，所以真实误差为$9.08 \cdot 10^{-5}$。Milne 的估计为$-\frac{1}{6} (y^{C} - y^{P}) = -\frac{1}{6} \cdot (-4.72 \cdot 10^{-4}) = 7.86 \cdot 10^{-5}$，是真实误差的 0.87 倍。
:::

::: solution exr:lmm-bdf3
在节点$0, 1, 2, 3$上，基函数在$s = 3$处的导数为$\ell_0'(3) = -\frac{1}{3}$、$\ell_1'(3) = \frac{3}{2}$、$\ell_2'(3) = -3$和$\ell_3'(3) = \frac{11}{6}$。除以$\frac{11}{6}$：
$$ y_{n + 3} - \tfrac{18}{11} y_{n + 2} + \tfrac{9}{11} y_{n + 1} - \tfrac{2}{11} y_n = \tfrac{6}{11} h f_{n + 3} . $$
由@eq:lmm-constants、$C_0 = C_1 = C_2 = C_3 = 0$和$C_4 = \frac{1}{24} \cdot \frac{612}{11} - \frac{1}{6} \cdot 27 \cdot \frac{6}{11} = \frac{51}{22} - \frac{54}{22} = -\frac{3}{22}$。由$\sigma(1) = \frac{6}{11}$，误差常数为$-\frac{3}{22} \cdot \frac{11}{6} = -\frac{1}{4}$。
:::

::: solution exr:lmm-barrier-compute
1. `New("3/8", []string{"-1", "0", "0", "1"}, []string{"3/8", "9/8", "9/8", "3/8"})`给出阶 4，有$C_5 = -\frac{3}{80}$，误差常数为$-\frac{1}{80}$。$\zeta^{3} - 1$的根在圆上都是单根，所以该方法是零稳定的，并且处在界限$k + 1 = 4$上。
2. 条件$C_0 = \dots = C_p = 0$与$\alpha_k = 1$构成一个线性方程组，两种情况下均为方阵。使用`big.Rat`求解该方程组。阶数为6的隐式三步法是
$$ \alpha = (-1, -\tfrac{27}{11}, \tfrac{27}{11}, 1) , \qquad \beta = \tfrac{1}{11} (3, 27, 27, 3) , $$
有$C_7 = -\frac{3}{1540}$；$\rho$的根为$1$、$-0.319$和$-3.136$。阶为 7 的显式四步方法为$\alpha = (-\frac{47}{3}, -64, 36, \frac{128}{3}, 1)$、$\beta = (4, 48, 72, 16, 0)$，有$C_8 = \frac{1}{70}$；$\rho$的根为$1$、$-0.224$、$-1.674$和$-41.77$。`RootCondition`对两者都返回 false，正如界限所要求的。
3. `AdamsMoulton(5)`有 4 步，阶为 5，误差常数为$-\frac{3}{160}$；$k = 4$的界限为 6。`BDF(4)`的阶为 4，误差常数为$-\frac{1}{5}$，$\rho$的根为$1$、$0.381$和$0.269 \pm 0.492 i$，大小为$0.561$。两者都是零稳定的，且低于界限。
:::

::: hint exr:lmm-repeated-root
如果 $\zeta$ 是重数为 $m$ 的根，则 $\rho(\zeta) = \rho'(\zeta) = \dots = \rho^{(m - 1)}(\zeta) = 0$。对 $\zeta^{n} \rho(\zeta) = \sum_j \alpha_j \zeta^{n + j}$ 应用算子 $(\zeta \frac{d}{d\zeta})^{l}$。为证明线性无关性，证明：以多项式 $q_i$ 为系数的组合 $\sum_i q_i(n) \zeta_i^{n}$ 对所有 $n$ 都为零，当且仅当所有 $q_i = 0$。
:::

::: hint exr:lmm-explicit-two
使用@sec:lmm-first-barrier的族，结合$\rho(\zeta) = (\zeta - 1)(\zeta - a)$。三阶需要$\beta_2 = \frac{5 + a}{12} = 0$，因此$a = -5$，然后是$\beta_1 = 4$和$\beta_0 = 2$。对每个$a$，条件$C_1 = C_2 = 0$与$\beta_2 = 0$确定了$\beta_0$和$\beta_1$，所以存在一个阶数至少为2的显式方法。仅当$a = -5$时，该方法的阶数才为3；根条件需要$-1 \le a < 1$。
:::

::: hint exr:lmm-wrong-equation
用$K = \sigma(1)/\rho'(1)$写出$\sigma(\zeta) = K \tilde{\sigma}(\zeta)$。方法$(\rho, \tilde{\sigma})$相容且零稳定。将它用于$y' = K f$，得到的结果与将$(\rho, \sigma)$用于$y' = f$相同。然后使用@thm:lmm-equivalence。例如，$K = \frac{1}{2}$。
:::

::: hint exr:lmm-leapfrog
$y' = -y$ 方法是 $y_{n + 2} + 2h y_{n + 1} - y_n = 0$，因此 $y_n = c_1 \zeta_1^{n} + c_2 \zeta_2^{n}$ 与 $\zeta_{1, 2} = -h \pm \sqrt{1 + h^{2}}$。展开得：$\zeta_1 = 1 - h + \frac{1}{2} h^{2} + O(h^{3}) = e^{-h} + O(h^{3})$ 和 $\zeta_2 = -(1 + h + \frac{1}{2} h^{2}) + O(h^{3})$。初始值使 $c_2$ 较小但不为 0。在 $h = 0.01$ 和 $y_1 = e^{-h}$ 的作用下，$t = 20$ 的计算值约为 40，与 $e^{-20} \approx 2 \cdot 10^{-9}$ 相比。
:::

::: hint exr:lmm-dahlquist
Dahlquist 的论文很长。请参考@hairer1993第III.3节的版本。首先证明$r$的系数同号。然后从$\log \frac{1 + z}{1 - z} = 2 (z + z^{3}/3 + z^{5}/5 + \dots)$计算$z / \log \frac{1 + z}{1 - z}$的级数，并通过其系数的积分公式证明这些系数的符号。
:::

::: hint exr:lmm-adams-history
在[@bashforth1883]中查找差分表：Adams 列公式时用的是后向差分$\nabla^{j} f_n$，而不是值$f_{n + j}$。为了比较，把$\nabla^{j} f_n$用这些值展开，再将权重与@sec:lmm-adams中的表格比较。
:::
