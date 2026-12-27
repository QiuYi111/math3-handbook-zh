---
title: 练习
---

::: exercise exr:svdc-running {level=1}
设 $A = \begin{pmatrix} 3 & 0 \\ 4 & 5 \end{pmatrix}$。

1. 计算 $A^{\mathsf T} A$ 及其特征值，并证明奇异值为 $3 \sqrt 5$ 和 $\sqrt 5$。
2. 验证 $\sigma_1 \sigma_2 = \lvert \det A \rvert$ 和 $\sigma_1^{2} + \sigma_2^{2} = \lVert A \rVert_F^{2}$。
3. 由@thm:svdc-perturbation可知，$\lVert E \rVert_2$必须多大才能使$A + E$成为奇异矩阵？
:::

::: exercise exr:svdc-rank-diag {level=1}
设 $A = \operatorname{diag}(1, 10^{-3}, 10^{-12})$。求 $\operatorname{rank}_\tau(A)$ 对于 $\tau = 10^{-8}$，以及在 2-范数意义下该秩的最近矩阵。对于哪些 $\eta$，@eq:svdc-rank-gap 能保证每一个满足 $\lVert E \rVert_2 \le \eta$ 的 $A + E$ 具有相同的数值秩？
:::

::: exercise exr:svdc-tik-half {level=1}
证明 Tikhonov 因子@eq:svdc-tik-filter在$\tfrac12$时为$\sigma = \lambda$。求出使该因子等于$0.99$和$0.01$的$\sigma$，并与@fig:svdc-filter比较。
:::

::: exercise exr:svdc-jordan-wielandt {level=2}
证明@prop:svdc-jordan-wielandt。求一个奇异值为 2 和 1 的$3 \times 2$矩阵的$J(A)$的特征值。
:::

::: exercise exr:svdc-bidiag-cost {level=2}
计算@alg:svdc-bidiagonalize的浮点运算次数。证明步骤$k$的代价在主项上为$4(m - k + 1)(n - k) + 4(m - k)(n - k)$次浮点运算，总数为$4 m n^{2} - \tfrac43 n^{3}$。
:::

::: exercise exr:svdc-distance {level=2}
设$A$为方阵且非奇异。证明$\sigma_n = \min \{ \lVert E \rVert_2 : A + E \text{ singular} \}$，并找出一个达到该值的秩一$E$。由此得出$\lVert A^{-1} \rVert_2^{-1}$是到最近奇异矩阵的距离。
:::

::: exercise exr:svdc-stacked {level=2}
证明@eq:svdc-stacked中堆叠矩阵的奇异值为$(\sigma_i^{2} + \lambda^{2})^{1/2}$，并求其条件数。当$\lambda$很小时，为什么对堆叠矩阵作 Householder QR 比直接对$A^{\mathsf T} A + \lambda^{2} I$作 Cholesky 分解更好？
:::

::: exercise exr:svdc-tsvd-min {level=2}
设$x_k = \sum_{i \le k} (u_i^{\mathsf T} b / \sigma_i) v_i$，其中$\sigma_k > 0$。证明$x_k$使$\lVert A_k x - b \rVert$最小，且其他极小值点均可写成$x_k + w$，其中$w \perp x_k$，因此$x_k$的范数最小。
:::

::: exercise exr:svdc-chan {level=2}
证明先对$R$作 QR 分解、再进行双对角化共需$2 m n^{2} + 2 n^{3}$次浮点运算，且当$m > \tfrac53 n$时比@alg:svdc-bidiagonalize更省。当$m / n \to \infty$时节省多少？
:::

::: exercise exr:svdc-perturbation {level=3}
利用 Weyl 不等式@lem:weyl-singular给出@thm:svdc-perturbation的第二个证明。再举一个二阶例子，说明同一界对非对称矩阵的特征值不成立。
:::

::: exercise exr:svdc-filter {level=3}
利用@prop:svdc-tikhonov-stacked中的方程，给出@thm:svdc-filter中$x_\lambda$公式的第二个证明。证明当$A$满列秩时，$\lambda \to 0$是多少时$x_\lambda \to x_{\mathrm{LS}}$成立，并给出一般情形下的$x_\lambda \to A^{+} b$。
:::

::: exercise exr:svdc-tls {level=3}
在@thm:svdc-tls的假设下，证明$(A^{\mathsf T} A - \sigma_{n + 1}(C)^{2} I) x_{\mathrm{TLS}} = A^{\mathsf T} b$和$\lVert x_{\mathrm{TLS}} \rVert \ge \lVert x_{\mathrm{LS}} \rVert$。
:::

::: exercise exr:svdc-implicit-shift {level=3}
证明@prop:svdc-implicit-shift。首先说明$Q^{\mathsf T} T Q$是一个未约化的三对角矩阵。然后使用第10章的兰茨过程（@eq:arn-lanczos），该过程根据前两列确定每一列，针对具有相同第一个向量的两个三对角矩阵。
:::

::: exercise exr:svdc-lcurve {level=3}
设$\rho(\lambda) = \lVert A x_\lambda - b \rVert$，$\eta(\lambda) = \lVert x_\lambda \rVert$。由@eq:svdc-lnorms证明：当$\lambda$增大时，$\rho$增大而$\eta$减小，除非$b$与$A$的值域正交；并证明$d(\eta^{2}) / d(\rho^{2}) = -1/\lambda^{2}$。
:::

::: exercise exr:svdc-demmel-kahan {level=4 source=demmel1990}
证明@thm:svdc-demmel-kahan。先证明对角矩阵$D_1$和$D_2$满足$\sigma_i(D_1 B D_2) \le \lVert D_1 \rVert_2 \lVert D_2 \rVert_2 \, \sigma_i(B)$。再把双对角矩阵中一个元素乘以因子$\alpha$的变化写成这样的缩放，其中取$\lVert D_1 \rVert_2 \lVert D_2 \rVert_2 = \max(\lvert \alpha \rvert, 1/\lvert \alpha \rvert)$。
:::

::: exercise exr:svdc-history {level=4 source=stewart1993}
Beltrami 和 Jordan 分别于 1873 年和 1874 年发现了 SVD [@beltrami1873; @jordan1874]。按 Stewart 的历史叙述，说明他们各自证明了什么。解释 Schmidt 以及 Eckart 和 Young 的逼近定理是如何与 SVD 联系起来的。
:::

::: exercise exr:svdc-deblur {level=2 compute=true}
使用软件包`examples/C3/svd`或你自己的程序。把$A$取为`Blur(128, 4)`，构造一个包含突变部分和光滑部分的自有信号，加入相对大小为$10^{-2}$的噪声，然后再加入$10^{-4}$。

1. 绘制皮卡德图，并找出噪声开始主导的位置。
2. 求最佳截断奇异值分解及L曲线的拐点，并比较它们的误差。
3. 在二维情形下重复：用$A X A^{\mathsf T}$模糊一幅 48 阶的图像$X$，再用$A$的 SVD 将其消除。
:::

::: exercise exr:svdc-lean {level=2 lean=true}
在 Mathlib 的 Lean 中证明：若$A$的行分别为$(3, 0)$和$(4, 5)$，则矩阵$A^{\mathsf T} A$的行分别为$(25, 20)$和$(20, 25)$，且行列式为 225。引理`Matrix.mul_fin_two`和`Matrix.det_fin_two_of`逐项写出乘积和行列式，`norm_num`完成其余部分。

```lean
import Mathlib

theorem svdc_gram :
    !![(3 : ℝ), 4; 0, 5] * !![(3 : ℝ), 0; 4, 5] = !![25, 20; 20, 25] ∧
      (!![(25 : ℝ), 20; 20, 25]).det = 225 := by
  sorry
```
:::

## 谈谈它

- 数值秩取决于一个容差。谁应选择这个容差：程序、用户，还是数据来源？
- L形曲线的拐角无需了解噪声。你何时可以信赖它？又在什么情况下更倾向于估计噪声水平？
- 总最小二乘法将每一列都视为有噪声的。请举一个该方法适用的拟合例子，以及一个不适用的例子。
