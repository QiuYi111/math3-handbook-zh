---
title: 答案与解法
---

## 自我检测

::: answer chk:man-norms
1. $\lVert x \rVert_1 = 7$，$\lVert x \rVert_2 = 5$和$\lVert x \rVert_\infty = 4$。
2. 列和是$4$和$6$，所以$\lVert A \rVert_1 = 6$。行和是$3$和$7$，所以$\lVert A \rVert_\infty = 7$。并且$\lVert A \rVert_F = \sqrt{1 + 4 + 9 + 16} = \sqrt{30}$。
3. $\lVert A \rVert = \lVert A^2 \rVert \le \lVert A \rVert^2$，且$\lVert A \rVert > 0$，所以$\lVert A \rVert \ge 1$。
:::

::: answer chk:man-spectral-radius
1. 第一个是三角矩阵，其特征值$1$出现两次，因此$\rho = 1$。第二个的特征值为$\pm 2$，所以$\rho = 2$。
2. 是的。唯一的特征值是$0.5$，所以由@thm:man-gelfand得$\rho(A) = 0.5 < 1$和$A^k \to 0$，尽管$\lVert A \rVert_\infty = 100.5$。
3. $\rho(A) = 0.5$，所以和是 $(I - A)^{-1} = \frac{1}{0.75} \begin{bmatrix} 1 & 0.5 \\ 0.5 & 1 \end{bmatrix} = \begin{bmatrix} 4/3 & 2/3 \\ 2/3 & 4/3 \end{bmatrix}$。
:::

::: answer chk:man-perturbation
1. $\det A = 0.01$和$A^{-1} = \begin{bmatrix} 101 & -100 \\ -100 & 100 \end{bmatrix}$。所以$\lVert A \rVert_\infty = 2.01$，$\lVert A^{-1} \rVert_\infty = 201$和$\kappa_\infty(A) = 404.01$。
2. 由@eq:man-residual-bound可知，相对误差最多为$10^8 \cdot 10^{-15} = 10^{-7}$，因此大约有七位数字是正确的。
3. $r = b - y = (0, 1)$且$\lVert y \rVert_2 = 1$，所以$E = r y^{\mathsf T} = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$，其中$\lVert E \rVert_2 = 1$。
:::

::: answer chk:man-gershgorin
1. 这些圆盘的中心是$4$、$0$和$-4$，半径分别是$1$、$2$和$1$。它们与实轴的交点为$[3, 5]$、$[-2, 2]$和$[-5, -3]$，且彼此不相交。因此，每个圆盘包含一个特征值，且该特征值是实数，因为矩阵是对称的。
2. 是的，它严格对角占优：$3 > 2$、$4 > 3$和$2 > 1$。
3. 由@prop:man-bauer-fike和$\kappa_2(V) = 1$，每个特征值与$1$、$2$或$3$的距离不超过$0.1$。三个圆盘互不相交；@thm:man-gershgorin中用于$A + tE$的论证使每个圆盘各含一个特征值。
:::

::: answer chk:man-min-max
1. 由@cor:man-interlacing，$5 \ge \mu_1 \ge 2 \ge \mu_2 \ge -1$。
2. $E$是对称的，因此$\lVert E \rVert_2 = \rho(E) \le \lVert E \rVert_\infty \le 10 \cdot 0.01 = 0.1$。由@cor:man-weyl可知，每个特征值的变化最多为$0.1$。
3. 由@thm:man-courant-fischer（取$k = 1$）得$a_{ii} = R_A(e_i) \le \lambda_1(A)$。
:::

::: answer chk:man-perron-frobenius
1. 第一个是不可约的，但不是原始的。第二个不是不可约的：$a_{21} = 0$，所以图中没有从 1 到 2 的路径。第三个是原始的，因为它的平方$\begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}$是正的。
2. 图中包含圈$1 \to 3 \to 2 \to 1$，所以矩阵是不可约的。行和是$3$、$4$和$3$，所以由@cor:man-collatz-wielandt得$3 \le r \le 4$。
3. 特征值是 $0$ 和 $3$，因此 $r = 3$。由 $x_1 + x_2 = 3x_1$ 得到 $x_2 = 2x_1$，且佩龙向量是 $(1, 2)/3$。
:::

::: answer chk:man-markov
1. 特征值是$1$和$0.7$，和@exr:man-two-state-rate中一样，有$P^k x - q = 0.7^k (x - q)$。我们需要$0.7^k \le 10^{-6}$，所以$k \ge 6 / \log_{10}(1/0.7) \approx 38.7$，而$39$步就够了。
2. $\gamma = (1 + \cos(\pi/2))/2 = 1/2$。特征值是$1$、$1/2$、$0$和$1/2$。
3. 它的矩阵有特征值$\cos \pi = -1$。从状态1出发，走偶数步后在奇数状态，走奇数步后在偶数状态，所以$P^k e_1$在两个向量之间交替。
:::

## 练习题

::: solution exr:man-norms-compute
1. $\lVert x \rVert_1 = 5$、$\lVert x \rVert_2 = 3$和$\lVert x \rVert_\infty = 2$，以及$2 \le 3 \le 5 \le 3 \cdot 2$。
2. 列和与行和均为$3$，所以$\lVert A \rVert_1 = \lVert A \rVert_\infty = 3$。$A$与$3$和$1$的特征值对称，所以$\lVert A \rVert_2 = 3$。且$\lVert A \rVert_F = \sqrt{4 + 1 + 1 + 4} = \sqrt{10} \approx 3.16$。
3. $\rho(A) = 3$。它等于三种算子范数，这是 @prop:man-rho-norm 所允许的，并且它小于 $\lVert A \rVert_F$。
:::

::: solution exr:man-gershgorin-compute
1. 行圆盘的中心为$4$、$1$和$0.5$，半径分别为$2$、$0.2$和$0.2$。它们互不相交，所以每个圆盘包含一个特征值。列圆盘的半径分别为$0.1$、$2.2$和$0.1$。第二个列圆盘包含第三个列圆盘，因此列圆盘在中心为$4$、半径为$0.1$的圆盘中给出一个特征值，并在其余圆盘的并集中给出两个特征值。
2. 矩阵是实矩阵，所以非实特征值成对出现：$\lambda$ 和 $\overline{\lambda}$。以实数为圆心的圆盘关于实轴对称。如果它包含一个非实的$\lambda$，它也会包含$\overline{\lambda}$，这就有两个特征值。
3. $S^{-1} A S$的$(i, j)$项是$a_{ij} s_j / s_i$。半径变为$2/10 = 0.2$、$0.1 \cdot 10 + 0.1 = 1.1$和$0.2$。第一个圆盘的中心为$4$、半径为$0.2$，它与其他圆盘都不相交，因为第二个圆盘到$2.1$为止。所以最大特征值位于$[3.8, 4.2]$。它等于$4.065$。
:::

::: solution exr:man-cond-compute
1. $\det A = -1$和$A^{-1} = \begin{bmatrix} -7 & 10 \\ 5 & -7 \end{bmatrix}$。两者都有最大的行和$17$，所以$\kappa_\infty(A) = 289$。
2. $x = (0, 0.1)$ 和 $x' = (-0.17, 0.22)$。
3. 把$x$变为$(-0.17, 0.12)$，按最大范数计算变化量为$0.17$，相对变化为$0.17 / 0.1 = 1.7$。$b$的相对变化是$0.01$。比值$170$小于$\kappa_\infty(A) = 289$，因此上界$2.89$成立。
:::

::: solution exr:man-interlacing-check
1. $A$的特征值为$2 + \sqrt{2} \approx 3.414$、$2$和$2 - \sqrt{2} \approx 0.586$。其$2 \times 2$阶顺序主子式的特征值为$3$和$1$，$1 \times 1$阶顺序主子式的特征值为$2$。
2. $3.414 \ge 3 \ge 2 \ge 1 \ge 0.586$，和 $3 \ge 2 \ge 1$。
3. 这个子矩阵是 $2I$，其特征值为 $2$ 和 $2$，以及 $3.414 \ge 2 \ge 2 \ge 2 \ge 0.586$。
:::

::: solution exr:man-irreducible-check
第一个矩阵有边$2 \to 1$、$3 \to 2$和$1 \to 3$，构成经过所有顶点的环，因此是不可约的。它的幂是置换矩阵，所以它不是原始矩阵。第二个矩阵多了一条边$2 \to 3$，因此有长度为3和2的环。它是原始矩阵，最小$m$是$5$。它的行和为$1$、$1$和$2$，所以$1 \le r \le 2$；事实上$r \approx 1.325$是方程$x^3 = x + 1$的实根。第三个矩阵是上三角矩阵，因此其图中没有从较小索引指向较大索引的边，它不是不可约的。
:::

::: solution exr:man-two-state-rate
1. 迹是$2 - a - b$，所以特征值是$1$和$1 - a - b$。稳态是$q = (b, a)/(a + b)$。
2. $x - q$的各项相加得$0$，所以$x - q = c(1, -1)$。又因为$P(1, -1) = (1 - a - b)(1, -1)$，所以$P^k x - q = P^k (x - q) = (1 - a - b)^k (x - q)$。
3. 当$a = b = 1$时不成立，否则$P$是原始矩阵。若$a, b < 1$，则$P > 0$；若其中一个为$1$，则$P^2 > 0$。当$a = b = 1$时，$P$是以$-1$为特征值的循环移位矩阵，且只要$x = q$不成立，$P^k x$就交替变化。
:::

::: solution exr:man-one-norm
对每个$x$，都有$\lVert Ax \rVert_1 = \sum_i |\sum_j a_{ij} x_j| \le \sum_j |x_j| \sum_i |a_{ij}|$，其值不超过最大列和乘$\lVert x \rVert_1$。若第$j$列的和最大，则$x = e_j$能达到这个上界。$|a_{ji}|$的列和（也就是$A^*$的各项）正是$|a_{ij}|$的行和，所以$\lVert A^* \rVert_1 = \lVert A \rVert_\infty$。
:::

::: solution exr:man-frobenius
1. $\lVert A \rVert_F^2 = \operatorname{tr}(A^* A)$是$A^* A$的特征值$\sigma_i^2$之和，其中恰有$r$个非零。所以$\sigma_1^2 \le \lVert A \rVert_F^2 \le r \sigma_1^2$，且$\lVert A \rVert_2 = \sigma_1$。
2. 设$b_j$为$B$的列向量。则$\lVert AB \rVert_F^2 = \sum_j \lVert A b_j \rVert_2^2 \le \lVert A \rVert_2^2 \sum_j \lVert b_j \rVert_2^2 = \lVert A \rVert_2^2 \lVert B \rVert_F^2$。
3. 每一个算子范数都有$\lVert I \rVert = 1$，但没有$\lVert I \rVert_F = \sqrt{n}$。
:::

::: solution exr:man-normal-powers
1. 由@thm:spec-complex，$A = U \Lambda U^*$，其中$U$是酉矩阵。则$\lVert A \rVert_2 = \lVert \Lambda \rVert_2 = \max |\lambda_i| = \rho(A)$。幂$A^k = U \Lambda^k U^*$也是正规矩阵，所以$\lVert A^k \rVert_2 = \rho(A^k) = \rho(A)^k$。
2. $\lVert A \rVert_2 \approx 2.31$，而$A^2 = \begin{bmatrix} 0.81 & 3.4 \\ 0 & 0.64 \end{bmatrix}$有$\lVert A^2 \rVert_2 \approx 3.55$，同时$\rho(A) = 0.9$。该矩阵不是正规矩阵：$A A^*$的$(1, 1)$元素是$4.81$，而$A^* A$的对应元素是$0.81$。
:::

::: solution exr:man-iteration
1. 由$D x_{k+1} = b - R x_k$可得$x_{k+1} = -D^{-1} R x_k + D^{-1} b$，即$B = -D^{-1} R$和$c = D^{-1} b$。不动点满足$Dx + Rx = b$，也就是$Ax = b$。
2. $B$的第$i$行中，$j \ne i$处的各项为$-a_{ij}/a_{ii}$，对角元为$0$，所以这些量的大小之和为$R_i / |a_{ii}| < 1$。由@prop:man-rho-norm可得$\rho(B) \le \lVert B \rVert_\infty < 1$。
3. 解是$(1, 1)$，且$\lVert B \rVert_\infty = 1/3$。迭代步骤得到$x_1 = (1.25, 1.333)$、$x_2 = (0.917, 0.917)$和$x_3 = (1.021, 1.028)$。
:::

::: solution exr:man-diag-dominant
由@thm:cip-self-adjoint-real知，特征值为实数。由@thm:man-gershgorin知，每个特征值都在一个圆盘$|z - a_{ii}| \le R_i$内，且$R_i < a_{ii}$，所以每个特征值都为正，从而$A$正定。逆命题不成立：$\begin{bmatrix} 2 & 2 \\ 2 & 3 \end{bmatrix}$的特征值为$(5 \pm \sqrt{17})/2 > 0$，但它的第一行不占优。
:::

::: solution exr:man-row-sums
1. 由$A \mathbf{1} = c \mathbf{1}$和$\mathbf{1} > 0$，根据@thm:man-perron-frobenius的第3部分，$\mathbf{1}$是佩龙向量的倍数，且$c = r$。佩龙向量是$\mathbf{1}/n$。
2. $P^{\mathsf T}$的行和等于$P$的列和，全为$1$，且$P^{\mathsf T}$不可约。所以$\rho(P) = \rho(P^{\mathsf T}) = 1$。
3. 图中有边$2 \to 1$、$1 \to 2$、$3 \to 2$和$2 \to 3$，所以矩阵不可约。所有行和都是$4$，所以$r = 4$。
:::

::: solution exr:man-steady-exists
1. 由@exr:man-row-sums得$\rho(P) = 1$，再由@thm:man-perron-frobenius得特征值为$1$的特征向量$x > 0$。把它缩放到和为$1$，得到稳态$q > 0$。每个稳态都是特征值为$1$的特征向量$y \ge 0$，所以由第3部分知它是$x$的倍数，而和$1$确定了这个倍数。
2. $q = (1, 1, 1, 1)/4$。于是$P e_1 = (e_2 + e_4)/2$且$P^2 e_1 = (e_1 + e_3)/2$，从这里开始，两个向量交替出现。
:::

::: solution exr:man-hilbert-digits
在一台测试机器上，估计值分别为$2.84 \times 10^4$、$3.39 \times 10^{10}$和$3.9 \times 10^{16}$。最大误差分别为$5 \times 10^{-13}$、$7 \times 10^{-7}$和$2.5 \times 10^{-2}$，对应的误差界分别为$\kappa_1 u \approx 3 \times 10^{-12}$、$4 \times 10^{-6}$和$4$。因此$y$分别约有12、6和1位正确的数字。对$n = 12$，这个界什么也保证不了，但结果仍比该界稍好一些，如@fig:man-error-bound所示。最后几位数字在另一台机器上可能不同。
:::

::: hint exr:man-weyl-general
取$A$对应特征值$\lambda_i, \dots, \lambda_n$的特征向量张成的空间，取$B$对应特征值$\lambda_j, \dots, \lambda_n$的特征向量张成的空间，取$A + B$对应特征值$\lambda_1, \dots, \lambda_{i+j-1}$的特征向量张成的空间。计算维数，找出一个同时属于这三个空间的非零向量$x \ne 0$，再比较在$x$处的瑞利商。
:::

::: hint exr:man-jordan-split
向量$(1, \lambda, \dots, \lambda^{n-1})$是$\varepsilon$的每个$n$次方根$\lambda$的特征向量。所以$V = DF$，其中$D = \operatorname{diag}(1, \delta, \dots, \delta^{n-1})$，$\delta = |\varepsilon|^{1/n}$，且$F$的各列互相正交且长度相等。在第2部分中，上界是$\kappa_2(V) |\varepsilon|$。
:::

::: hint exr:man-periodic
设$Aw = \lambda w$。对@thm:man-perron-frobenius的证明中的第5步进行缩放后得到$|w| = x > 0$，所以$w = Dx$，其中$D$是对角矩阵，且$|d_{ii}| = 1$。设$C = e^{-i\theta} D^{-1} A D$。则$Cx = rx$和$|c_{ij}| = a_{ij}$；证明$C = A$。于是数$e^{i\theta}$在乘法下构成一个有限群。
:::
