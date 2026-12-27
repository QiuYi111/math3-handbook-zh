---
title: 答案与解法
---

## 自我检测

::: answer chk:evc-conditioning
1. 当$\lambda = 1$时：$x = (1, 0)^{\mathsf T}$和$y = (1, -100)^{\mathsf T}$，所以$\kappa = \sqrt{10001} \approx 100$。当$\lambda = 1.1$时：$x = (100, 1)^{\mathsf T}$和$y = (0, 1)^{\mathsf T}$，具有同样的$\kappa \approx 100$。
2. 由于$A^{\mathsf T} = A$，一个右特征向量$x$也是左特征向量，因此$y = x$和$\kappa = \lVert x \rVert^{2} / \lvert x^{\mathsf T} x \rvert = 1$。
3. 由@prop:evc-jordan-perturbation，至多为$(4 \cdot 10^{-12})^{1/4} \approx 1.4 \cdot 10^{-3}$。
:::

::: answer chk:evc-power
1. 比是$3.9/4 = 0.975$，所以一位数字需要$\ln 10 / (-\ln 0.975) \approx 91$步。
2. $\tan \theta_{10} \le 2^{-10} \approx 10^{-3}$，所以角度小于$10^{-3}$弧度。
3. 它的特征值是$\pm i$，大小相同，所以没有主导特征值。每一步都把向量旋转$90°$，方向永远不会稳定下来。
:::

::: answer chk:evc-inverse
1. 是特征值2即最接近的特征值的特征向量。下一个最近的是1，所以收敛率是$0.2/1.2 = \frac{1}{6}$。
2. 求解的大误差沿着所求特征向量的方向，所以它改变向量的长度，而不改变方向。向后稳定性使得计算出的这一步对附近的某个矩阵是精确的一步。
3. $M \tan^{2} \theta_0 = 10^{-3} < 1$，所以 $\tan \theta_1 \le 10 \cdot 10^{-6} = 10^{-5}$ 和 $\tan \theta_2 \le 10 \cdot 10^{-15} = 10^{-14}$。
:::

::: answer chk:evc-qr
1. 由$A_{k - 1} = Q_k R_k$得$R_k = Q_k^{\mathsf T} A_{k - 1}$，所以$A_k = R_k Q_k = Q_k^{\mathsf T} A_{k - 1} Q_k$。
2. 比值$4/8$、$2/4$和$1/2$都等于$\frac{1}{2}$，所以每一步次对角线上的每个元素都减半。
3. 这里$\delta = 0$，所以$s = 2 - 1 = 1$。这一块的特征值是1和3，它们到$d = 2$的距离都是1，按约定$\operatorname{sign}(0) = 1$选1。
:::

::: answer chk:evc-sturm
1. $d_1 = 1$、$d_2 = -2 - 1 = -3$和$d_3 = 1 + \frac{1}{3} = \frac{4}{3}$。其中一个主元是负的，因此有一个负特征值。
2. 需要$8 \cdot 2^{-m} \le 10^{-10}$，即$2^{m} \ge 8 \cdot 10^{10}$，所以需要$m = 37$步。
3. $6 - 2 \cdot 2 = 2$.
:::

::: answer chk:evc-uses
1. 对于根2，$C = \begin{pmatrix} 0 & -2 \\ 1 & 3 \end{pmatrix}$，且$(1, 2) C = (2, 4) = 2 \, (1, 2)$。
2. 一般的$E$会破坏伴随形式。$C + E$的特征多项式的系数变化是$\lVert E \rVert$乘以可能很大的因子，所以小的$E$并不立即意味着每个系数的相对变化都很小。
3. 特征值是 $\pm 1/\sqrt{3}$，对应的单位特征向量是 $(1, \pm 1)^{\mathsf T}/\sqrt{2}$。两个权重都是 $2 \cdot \frac{1}{2} = 1$。
:::

## 练习题

::: solution exr:evc-power-steps
1. $x_1 = (1, \frac{1}{2})$、$x_2 = (1, \frac{4}{5})$和$x_3 = (1, \frac{13}{14})$。当$x = (1, t)$时，商是$R = 2 + 2t/(1 + t^{2})$，由此得到$2.8$、$2.9756$和$2.99726$。
2. $\tan \angle(x, v_1) = (1 - t)/(1 + t)$，即$1$、$\frac{1}{3}$、$\frac{1}{9}$和$\frac{1}{27}$。每个比值都恰好是$\lambda_2 / \lambda_1 = \frac{1}{3}$：对$2 \times 2$矩阵，这个界取等号。
3. 误差是$3 - R = (1 - t)^{2}/(1 + t^{2})$：$0.2$、$0.0244$和$0.00274$，它们每次都缩小为$\frac{1}{9}$。它们等于$2 \sin^{2} \theta_k$，所以@eq:evc-rayleigh-error取等号。
:::

::: solution exr:evc-rayleigh-vector
1. $Ax = (3, 4, 3)^{\mathsf T}$，所以 $R(x) = 10/3 \approx 3.3333$，误差为 $2 + \sqrt{2} - \frac{10}{3} = \sqrt{2} - \frac{4}{3} \approx 0.0809$。
2. $\cos^{2} \angle(x, v) = (2 + \sqrt{2})^{2}/12$，所以$\sin^{2} = (6 - 4\sqrt{2})/12 \approx 0.0286$。这个界是$2\sqrt{2} \cdot 0.0286 = \sqrt{2} - \frac{4}{3}$，是同一个数。
3. $x$与特征值2的特征向量$(1, 0, -1)^{\mathsf T}$正交。所以$x$位于$\lambda_{\max}$和$\lambda_{\min}$的特征向量张成的空间中，且$R(x) = \lambda_{\max} \cos^{2} \theta + \lambda_{\min} \sin^{2} \theta$，其误差恰好是$(\lambda_{\max} - \lambda_{\min}) \sin^{2} \theta$。
:::

::: solution exr:evc-sturm-3x3
1. 在$x = 0$：$d = (2, \frac{3}{2}, \frac{4}{3})$和$\nu = 0$。在$1.5$：$(\frac{1}{2}, -\frac{3}{2}, \frac{7}{6})$和$\nu = 1$。在$2.5$：$(-\frac{1}{2}, \frac{3}{2}, -\frac{7}{6})$和$\nu = 2$。在$4$：$(-2, -\frac{3}{2}, -\frac{4}{3})$和$\nu = 3$。
2. 区间$(0, 1.5)$、$(1.5, 2.5)$和$(2.5, 4)$各自包含一个特征值：$0.586$、$2$和$3.414$。
3. 在$x = 1$、$d_1 = 1$和$d_2 = 1 - 1 = 0$处。点1是主块$T_2$的一个特征值，因此$q_2(1) = 0$和@thm:evc-sturm-count不适用。
:::

::: solution exr:evc-companion-cubic
1. 这里 $c_0 = -5$、$c_1 = -2$ 和 $c_2 = 0$，所以 $C = \begin{pmatrix} 0 & 0 & 5 \\ 1 & 0 & 2 \\ 0 & 1 & 0 \end{pmatrix}$。
2. 沿第一行展开 $\det \begin{pmatrix} x & 0 & -5 \\ -1 & x & -2 \\ 0 & -1 & x \end{pmatrix}$：$x(x^{2} - 2) - 5 \cdot 1 = x^{3} - 2x - 5$。
3. 取$r = 2.09455$，有$r^{2} = 4.38714$，且$(1, r, r^{2}) C = (r, r^{2}, 5 + 2r) = (2.09455, 4.38714, 9.18910)$。由于$r^{3} = 9.18910$也成立，所以这就是$r \, (1, r, r^{2})$。
:::

::: solution exr:evc-condition-triangular
1. $x = (1, 0)^{\mathsf T}$ 和 $y = (\delta, -1)^{\mathsf T}$，所以 $y^{\mathsf T} x = \delta$ 和 $\kappa = \sqrt{1 + \delta^{2}}/\delta \approx 1000$。
2. 特征值是 $1 + \frac{\delta}{2} \pm \sqrt{\delta^{2}/4 + \varepsilon}$。利用 $E = \varepsilon e_2 e_1^{\mathsf T}$，@eq:evc-first-order 给出变化 $y^{\mathsf T} E x / y^{\mathsf T} x = -\varepsilon/\delta$。
3. 当$\varepsilon = 10^{-8}$时，精确变化是$-9.90 \cdot 10^{-6}$，一阶预测是$-10^{-5}$。当$\varepsilon = 10^{-5}$时，它是$-2.70 \cdot 10^{-3}$，一阶预测是$-10^{-2}$。平方根的展开只在$\varepsilon$远小于$\delta^{2}/4 = 2.5 \cdot 10^{-7}$时成立；超过这个范围，两个特征值相互作用，一阶理论就不适用了。
:::

::: solution exr:evc-inverse-exact
1. $A - 2I = \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$，所以 $\ell_{21} = 1$ 和 $u_{22} = 1 - 1 = 0$。
2. $Lz = (1, 0)^{\mathsf T}$给出$z = (1, -1)^{\mathsf T}$，然后得到$y_2 = -1/\eta$和$y_1 = 1 + 1/\eta$。因此$y = \eta^{-1} (1, -1)^{\mathsf T} + (1, 0)^{\mathsf T}$。它沿$(1, -1)^{\mathsf T}/\sqrt{2}$和$(1, 1)^{\mathsf T}/\sqrt{2}$方向的分量分别为$(1 + 2/\eta)/\sqrt{2}$和$1/\sqrt{2}$，所以该角的正切值为$1/(1 + 2/\eta) \approx \eta/2$。
3. 小主元把沿所求特征向量方向的分量放大约$1/\eta$倍，其他分量保持正常大小。误差很大，但它沿着该特征向量的方向。
:::

::: solution exr:evc-power-opposite
1. $x_k$是$(1, (-1)^{k}, 2^{-k})^{\mathsf T}$的倍数。偶数次迭代趋于$(1, 1, 0)^{\mathsf T}/\sqrt{2}$，奇数次迭代趋于$(1, -1, 0)^{\mathsf T}/\sqrt{2}$。两者都不是特征向量，因为$A$把每一个映到另一个。
2. $R(x_k) = (1 - 1 + \frac{1}{2} 4^{-k}) / (2 + 4^{-k}) \to 0$.
3. $A + I = \operatorname{diag}(2, 0, \frac{3}{2})$。幂法求出$e_1$和特征值2，即$A$的特征值1，收敛率是$\frac{3}{4}$。
:::

::: solution exr:evc-jacobi-rotation
1. $\tau = 0$，所以 $t = 1$ 和 $c = s = 1/\sqrt{2}$。然后 $A' = \begin{pmatrix} 1 & 0 & -1/\sqrt{2} \\ 0 & 3 & 1/\sqrt{2} \\ -1/\sqrt{2} & 1/\sqrt{2} & 2 \end{pmatrix}$。
2. $\operatorname{off}(A)^{2} = 4$ 和 $\operatorname{off}(A')^{2} = 4 \cdot \frac{1}{2} = 2 = 4 - 2 \cdot 1$。
3. 在平面$(1, 3)$中的旋转把第1行换成第1行与第3行的组合，所以新元素$(1, 2)$是$c \, a'_{12} - s \, a'_{32} = -s/\sqrt{2} \ne 0$。
:::

::: solution exr:evc-qr-by-hand
1. $R = Q^{\mathsf T} A = \frac{1}{\sqrt{5}} \begin{pmatrix} 5 & 4 \\ 0 & 3 \end{pmatrix}$ 和 $A_1 = RQ = \begin{pmatrix} 2.8 & 0.6 \\ 0.6 & 1.2 \end{pmatrix}$。
2. 瑞利移位是$h_{22} = 2$，$A - 2I$是@ex:evc-qr-stall的矩阵，因此步骤返回$A$。威利金移位是$1$，是一个特征值，一步运算得到$\operatorname{diag}(3, 1)$，舍入误差范围内。
3. 这一步得到元素$0.105$。最后一列的角度正切值从1下降到$0.1/1.9 \approx 0.053$，正如@prop:evc-inverse-rate所述；该元素是$2 \sin\theta \cos\theta$（@exr:evc-qr-two），从1变为$0.105$。
:::

::: solution exr:evc-jordan-3
1. $x^{3} - \varepsilon$，所以特征值是$\varepsilon^{1/3}$乘以1的三个立方根。
2. 它们的大小是$10^{-3}$，上界是$(3 \cdot 10^{-9})^{1/3} \approx 1.44 \cdot 10^{-3}$。
3. 现在特征多项式是$x(x^{2} - \varepsilon)$，所以特征值为$0$和$\pm \sqrt{\varepsilon} \approx \pm 3.2 \cdot 10^{-5}$。角上的元素是对扰动最不敏感的位置。
:::

::: hint exr:evc-rqi-quadratic
1. 由于$(A - \lambda I) v = 0$，误差为$\bigl( v^{\mathsf T} (A - \lambda I) e + e^{\mathsf T} (A - \lambda I) e \bigr) / \lVert v + e \rVert^{2}$；其中第一项只在$v$也是左特征向量时才为零。试取$A = \begin{pmatrix} 1 & 1 \\ 0 & 2 \end{pmatrix}$，$v = e_1$和$e = (0, \eta)^{\mathsf T}$，其中$R - 1 \approx \eta$。
2. 使用$(A - \lambda I) v = 0$和$w^{\mathsf T} (A - \lambda I) = 0$。
3. 在特征向量基底下，@thm:evc-rqi-cubic的证明得到$\tan \theta_{k + 1} \le C \lvert \lambda - \sigma_k \rvert \tan \theta_k$，第一部分得到$\lvert \lambda - \sigma_k \rvert \le C' \sin \theta_k$。
:::

::: solution exr:evc-qr-two
1. 记$q_1 = \cos\theta_k \, v_1 + \sin\theta_k \, v_2$为$\bar Q_k$的第一列。第二列是$\pm(-\sin\theta_k \, v_1 + \cos\theta_k \, v_2)$。由@eq:evc-qr-power可知，$A_k$的$(2, 1)$元素是$q_2^{\mathsf T} A q_1 = \pm(\lambda_2 - \lambda_1) \sin\theta_k \cos\theta_k$。
2. 由@thm:evc-qr-simultaneous可知，$q_1$是$A^{k} e_1$缩放后的结果，因此$\tan\theta_k = \tan\theta_0 \, (\lambda_2/\lambda_1)^{k}$。由于$\sin\theta \cos\theta = \tan\theta / (1 + \tan^{2}\theta)$，该元素按一个趋于$\lambda_2/\lambda_1$的因子缩小。
3. $\tan\theta_0 = 1$，所以$\tan\theta_1 = \frac{1}{3}$和$\tan\theta_2 = \frac{1}{9}$。该公式给出$2 \cdot \frac{1/3}{10/9} = 0.6$和$2 \cdot \frac{1/9}{82/81} \approx 0.2195$，它们是$A_1$和$A_2$的元素。
:::

::: solution exr:evc-sturm-interlacing
1. 若$q_i(x) = q_{i - 1}(x) = 0$，则@eq:evc-sturm得出$b_{i - 1}^{2} q_{i - 2}(x) = 0$，所以$q_{i - 2}(x) = 0$。往下推得$q_0(x) = 0$，但$q_0 = 1$。
2. @cor:man-interlacing给出$\mu_j \le \mu'_j \le \mu_{j + 1}$。等式将是$q_{i - 1}$和$q_i$的一个公共零点，而第一部分已排除了这种情况。
3. 若$T_i$有二重特征值$\mu_j = \mu_{j + 1}$，就会迫使$\mu'_j = \mu_j$，与第2部分矛盾。因此，每个$T_i$以及$T$的特征值都是单重的。
:::

::: solution exr:evc-gershgorin-sturm
1. $[1, 3]$、$[-3, 1]$、$[1, 5]$、$[-2, 2]$、$[-1, 3]$和$[3, 5]$，其并集为$[-3, 5]$。
2. 在0处，主元为$2, -1.5, 3.67, -0.27, 4.67, 3.79$，所以$\nu(0) = 2$。在$2.1$处，主元为$-0.1, 6.9, 0.755, -3.42, -0.81, 3.14$，所以$\nu(2.1) = 3$。因此$[0, 2.1]$恰有一个特征值，即$1.2245$。
3. 每个特征值至多需要$\lceil \log_2 (8 \cdot 10^{12}) \rceil = 43$步，因此至多计数258次。维护一个区间列表，记录各端点的计数。若某区间满足$\nu(h) - \nu(\ell) = m \ge 2$，就在中点处将其分割，这一次计数即可用于其中的所有$m$个特征值，直到它们各自落在单独的区间中。
:::

::: hint exr:evc-francis
乘积$(H - sI)(H - \bar s I) = H^{2} - 2 \operatorname{Re}(s) H + \lvert s \rvert^{2} I$是实数，其第一列仅有三个非零项。寻找一个正交矩阵$Q$，其未约化赫申伯格形式为$Q^{\mathsf T} H Q$，其第一列被固定，这一结果被称为隐式Q定理。
:::

::: hint exr:evc-mises
本文将线性系统与特征值一起讨论。注意每一步向量如何被缩放，以及假设了矩阵的哪一性质。
:::

::: solution exr:evc-roots-compute
1. 所有二十个根都位于单位圆的$10^{-13}$之内。这些根是良好条件的：在每一个根处，$p'(r) = 20 r^{19}$的大小为20。
2. Go 测试发现的实部误差至多约为$0.33$。通过 NumPy 使用 LAPACK，发现的误差至多约为$0.04$。
3. 第一章表明，根16相对于系数$x^{19}$的条件数为$3.2 \cdot 10^{10}$，而将系数舍入到双精度时，根14已移动到$14.00055$。后向稳定的方法会在每个系数上引入几个单位舍入误差，这些误差的总影响使中间的根偏移，最大可达所观察到的大小。两个程序的差异源于平衡与移位的细节。造成错误的是问题本身，而非`Roots`：同一代码能以全精度求解$x^{20} - 1$。
:::
