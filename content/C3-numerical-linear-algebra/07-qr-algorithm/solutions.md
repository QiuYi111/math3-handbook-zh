---
title: 答案与解法
---

## 自我检测

::: answer chk:qra-subspace
1. $(3, 2)$的数值每步减少$0.5 / 2 = 0.25$，$(2, 1)$的数值每步减少$2 / 3$。
2. $A_k = Q_k^{\mathsf T} A_{k - 1} Q_k$，其中$Q_k$正交，所以$A_k = \bar Q_k^{\mathsf T} A \bar Q_k$，其中$\bar Q_k = Q_1 \cdots Q_k$。
3. $2 - 2 \cos(\pi / 7) = 0.19806$和$2 - 2 \cos(2 \pi / 7) = 0.75302$；比值是$0.26303$。
:::

::: answer chk:qra-hessenberg
1. 于是$P_1$在坐标1上是恒等变换，右乘它不会改变第1列及其新的零元素。
2. $4 n^{3} / 3 \approx 1.3 \cdot 10^{9}$次浮点运算。
3. 当$i > j + 1$时$h_{ij} = 0$；由对称性，当$j > i + 1$时$h_{ij} = h_{ji} = 0$。
:::

::: answer chk:qra-step
1. $6 n^{2} = 6 \cdot 10^{6}$次浮点运算，以及使用$Z$的$1.2 \cdot 10^{7}$。
2. 它的元素$h_{21}$为零；特征值是1和3。
3. 经过$G_1$后在$(3, 1)$，经过$G_2$后在$(4, 2)$。
:::

::: answer chk:qra-shifts
1. 一步之后是$10^{-6}$，两步之后是$10^{-12}$。
2. 这个块的特征值是$1 \pm \sqrt 2$，离0较近的是$1 - \sqrt 2 = -0.414$。
3. 比值为3，得到$-1, -3, -9, -27$。
:::

::: answer chk:qra-francis
1. $M e_1 = (1 + 6, 3 \cdot 5, 3 \cdot 6) = (7, 15, 18)$.
2. 在$(5, 3)$、$(6, 3)$和$(6, 4)$处。
3. 分级矩阵在某个小元素角落具有小特征值。与$\lVert H \rVert$比较的检验会丢弃那些相对于相邻元素而言较大的元素，从而破坏这些小特征值。
:::

::: answer chk:qra-schur
1. $1 \pm \sqrt{-2} = 1 \pm i \sqrt 2$.
2. $S$下面的块是$Q_2^{\mathsf T} A W$，它恰好在$A W$属于$W$的张成空间时为零。
3. $C$有行$(0, 0, 6)$、$(1, 0, -11)$和$(0, 1, 6)$。它的特征多项式是$(x - 1)(x - 2)(x - 3)$。
:::

::: answer chk:qra-symmetric
1. $f(\lambda) = 1 + 0.5 / (1 - \lambda) + 0.5 / (2 - \lambda) = 0$给出$\lambda^{2} - 4 \lambda + 3.5 = 0$，所以$\lambda = 2 \pm \sqrt{0.5}$，即1.293和2.707。然后$1 < 1.293 < 2 < 2.707 < 3$。
2. 用$m = 2$，$T_1'$有行$(a_1, b_1)$和$(b_1, a_2 - b_2)$，$T_2'$有行$(a_3 - b_2, b_3)$和$(b_3, a_4)$，以及$v = e_2 + e_3$。
3. $4 \cdot 2^{-k} \le 10^{-12}$需要$k = 42$。
:::

## 练习题

::: solution exr:qra-unshifted-2x2
第一列$(2, 1)$得到$Q$，其各行是$(2, -1)$和$(1, 2)$，并除以$\sqrt 5$；也得到$R$，其各行是$(\sqrt 5, 4 / \sqrt 5)$和$(0, 3 / \sqrt 5)$。然后$R Q$的各行是$(2.8, 0.6)$和$(0.6, 1.2)$。该元素减少了0.6，而不是$\lambda_2 / \lambda_1 = 1/3$。该元素是$(\lambda_1 - \lambda_2) \sin\theta \cos\theta$，而$\tan\theta$减少了$1/3$，从1降到$1/3$。当$\theta \to 0$时，因子趋于$1/3$。
:::

::: solution exr:qra-hessenberg-cost
第一步有$m = 3$：左侧$4 \cdot 3 \cdot 4 = 48$次浮点运算，右侧48次。第二步有$m = 2$：$4 \cdot 2 \cdot 3 = 24$和$4 \cdot 2 \cdot 4 = 32$。总计152（仅更新$H$；$Q$未累加），小于$10 \cdot 64 / 3 \approx 213$，因为对于较小的$n$，低阶项不可忽略。
:::

::: solution exr:qra-block-complex
$(a - \lambda)^{2} = b c$，所以 $\lambda = a \pm i \sqrt{-b c}$。
:::

::: solution exr:qra-tridiagonal-kept
$H' = Q^{\mathsf T} T Q$是对称的，由@prop:qra-step-cost可知是赫申伯格矩阵。对称的赫申伯格矩阵是三对角矩阵。
:::

::: solution exr:qra-rayleigh-fails
该命题的证明见后文。若$H$的各行是$(0, b)$和$(b, 0)$，且$b \ne 0$，则移位为0，$H = (H / \lvert b \rvert) \cdot \lvert b \rvert I$是QR分解，因为$H^{2} = b^{2} I$。于是$R Q = H$。
:::

::: solution exr:qra-first-column
$H e_1$有两个非零元素，$H (H e_1)$有三个，因为$H$将非零元素向下移动至多一位。由此得到@eq:qra-first-column。当$\sigma_2 = \bar\sigma_1$时，有$s = 2 \operatorname{Re} \sigma_1$和$t = \lvert \sigma_1 \rvert^{2}$，两者都是实数。
:::

::: solution exr:qra-interlace
特征多项式是$g(\lambda) = (d_1 + \rho z_1^{2} - \lambda)(d_2 + \rho z_2^{2} - \lambda) - \rho^{2} z_1^{2} z_2^{2}$。于是$g(d_1) = \rho z_1^{2} (d_2 - d_1) > 0$和$g(d_2) = \rho z_2^{2} (d_1 - d_2) < 0$，而在两端$g \to +\infty$。所以一个根在$(d_1, d_2)$内，另一个大于$d_2$。当$\rho < 0$时符号翻转，并且$\lambda_1 < d_1 < \lambda_2 < d_2$。
:::

::: solution exr:qra-cuppen-cost
见@prop:qra-cuppen-cost的证明。每合并花费$r^{2}$，第$j$层花费$2^{j} (n / 2^{j})^{2} = n^{2} / 2^{j}$，总成本低于$2 n^{2}$。
:::

::: solution exr:qra-exact-shift
在@eq:qra-step中，对每个$k < n$，$r_{kk}$的大小至少为$\lvert h_{k + 1, k} \rvert > 0$。由于$H - \lambda I$奇异，$r_{nn} = 0$，所以$R Q$的最后一行是零，而$H'$的最后一行是$\lambda e_n^{\mathsf T}$。
:::

::: solution exr:qra-cyclic
末尾块的行是$(0, 0)$和$(1, 0)$，因此$s = t = 0$和$M = H^{2}$。这是一个置换矩阵，所以$M = M \cdot I$是QR分解。因为$M$与$H$可交换，所以$M^{\mathsf T} H M = H$。结果不可约，因此由@thm:qra-implicit-q，弗朗西斯步骤得到$D H D$。
:::

::: solution exr:qra-implicit-q-proof
见定理的证明。例如取$Q = I$和$V = [e_1, e_3, e_2]$。两者都得到对角矩阵$\operatorname{diag}(1, 1, 2)$和$\operatorname{diag}(1, 2, 1)$，且首列同为$e_1$。该定理不适用，因为结果是降阶的。
:::

::: solution exr:qra-rayleigh-quadratic-proof
见定理的证明。对移位$s = h_{nn} + \eta$，最后一行变为$(\dots, h_{n, n - 1}, -\eta)$，同样的计算给出$\lvert h'_{n, n - 1} \rvert \le \varepsilon (\varepsilon \lvert y \rvert + \lvert x \eta \rvert) / x^{2}$。末尾块靠近$d = h_{nn}$的特征值是$d + b c / (d - a) + O(\varepsilon^{2})$，所以$\eta = O(\varepsilon)$。这给出$O(\varepsilon^{2})$；当$b = c = \varepsilon$时有$O(\varepsilon^{3})$。
:::

::: solution exr:qra-real-schur-proof
见定理的证明。在归纳过程的每一步，选择下一个要分离的特征值或特征值对。它会落入主块中，因此任何顺序均可达到。
:::

::: solution exr:qra-secular-proof
见定理的证明。对于公式$\det (D + \rho z z^{\mathsf T} - \lambda I) = \prod_i (d_i - \lambda) + \rho \sum_j z_j^{2} \prod_{i \ne j} (d_i - \lambda)$，它等于$\prod_i (\lambda_i - \lambda)$。设$\lambda = d_j$。
:::

::: solution exr:qra-francis-kublanovskaya
弗朗西斯从鲁蒂斯豪泽的LR算法出发，为提高稳定性用正交因子代替三角因子[@francis1961]。第二篇论文提出了隐式双移位和实用算法[@francis1962]。库布拉诺夫斯卡娅独立提出了同样的分解方法，并研究了它在特征值模互不相同情况下的收敛性[@kublanovskaya1962]。
:::

::: solution exr:qra-wilkinson-global
威尔金森考察一个由最后两个非对角元素构成的量，并证明该量每步递减并趋于零@wilkinson1968。雷利移位有像矩阵@prop:qra-rayleigh-fails这样的不动点，所以这种论证对它不适用。
:::

::: solution exr:qra-laplacian
该程序在137次双移位步后，得到$2.2 \cdot 10^{-14}$关于`Francis`的误差，在210步后得到$1.0 \cdot 10^{-14}$关于`SymmetricQR`的误差，并得到$6.7 \cdot 10^{-16}$关于`DivideConquer`的误差。
:::

::: solution exr:qra-lean-trace
将$Q$移至前面，移动量为`Matrix.trace_mul_comm`，并使用$Q Q^{\mathsf T} = I$，这由$Q^{\mathsf T} Q = I$对方阵成立得出。

```lean
import Mathlib

open Matrix

theorem qra_trace {n : Type*} [Fintype n] [DecidableEq n]
    (A : Matrix n n ℝ) (Q : Matrix.orthogonalGroup n ℝ) :
    ((Q : Matrix n n ℝ)ᵀ * A * Q).trace = A.trace := by
  have h : (Q : Matrix n n ℝ) * (Q : Matrix n n ℝ)ᵀ = 1 := by
    have h' : (Q : Matrix n n ℝ)ᵀ * (Q : Matrix n n ℝ) = 1 := by
      simpa [Matrix.star_eq_conjTranspose] using (Matrix.mem_orthogonalGroup_iff' n ℝ).1 Q.2
    exact mul_eq_one_comm.1 h'
  rw [Matrix.trace_mul_comm, ← Matrix.mul_assoc, h, Matrix.one_mul]
```
:::
