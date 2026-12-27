---
title: 凯莱-哈密顿定理
---

上一节的维数计数给出一个次数至多为$n^2$的消去多项式。实际上要好得多：次数为$n$的特征多项式$\chi_A(x) = \det(xI - A)$就能消去$A$。

::: theorem thm:minp-cayley-hamilton (凯莱-哈密顿)
对域$F$上的每个$n \times n$矩阵$A$，有$\chi_A(A) = 0$。因此$m_A$整除$\chi_A$，且$\deg m_A \leq n$。维数为$n$的空间上的算子$T$也满足同样的结论。
:::

::: lean thm:minp-cayley-hamilton
:::

当$n = 2$时，该定理说明$A^2 - (\operatorname{tr} A) A + (\det A) I = 0$，这可以从矩阵元素直接验证。对于开头部分的矩阵，有$\operatorname{tr} A = 5$和$\det A = -2$，而这就是$A^2 = 5A + 2I$。

::: pitfall pit:minp-fake-proof (把 A 代入行列式)
"在$\det(xI - A)$中令$x = A$可得$\det(AI - A) = \det 0 = 0$。"这不是一个证明。数$\det(AI - A)$是一个标量，而$\chi_A(A)$是一个矩阵。矩阵$xI - A$的元素是标量变量$x$的多项式，我们不能把矩阵$x$代入元素的变量位置再取行列式。
:::

证明使用伴随矩阵。在 A1 中，我们已证明了域上矩阵的$M \operatorname{adj}(M) = \det(M) I$（A1，@prop:adjugate）。证明只用了余子式展开，即矩阵元素的和与积。因此，该恒等式对元素为$x$的多项式的矩阵也成立，因为这些元素的加法和乘法遵循同样的规则。

::: proof
设$B(x) = \operatorname{adj}(xI - A)$。$B(x)$的每个元素都是$xI - A$的余子式，即大小为$n - 1$的行列式，因此它是不超过$n - 1$次的多项式。把$x$的各次幂的系数收集成一个矩阵：
$$ B(x) = B_0 + B_1 x + \dots + B_{n-1} x^{n-1}, $$
其中$B_k$是$F$上的矩阵。写$\chi_A(x) = c_0 + c_1 x + \dots + c_{n-1} x^{n-1} + x^n$。恒等式$(xI - A) B(x) = \chi_A(x) I$对多项式元素成立。比较两边$x$各次幂的系数：
$$ -AB_0 = c_0 I, \qquad B_{k-1} - AB_k = c_k I \;\; (1 \leq k \leq n - 1), \qquad B_{n-1} = I. $$
把关于$x^k$的等式左乘$A^k$，再全部相加：
$$ -AB_0 + (AB_0 - A^2 B_1) + (A^2 B_1 - A^3 B_2) + \dots + A^n B_{n-1} = c_0 I + c_1 A + \dots + c_{n-1} A^{n-1} + A^n. $$
左边每项与下一项相消（@fig:minp-cayley-hamilton-2x2），和为$0$。右边是$\chi_A(A)$。其余结论由@thm:minp-minimal-polynomial以及在某个基下$T$的矩阵推出。
:::

::: figure fig:minp-cayley-hamilton-2x2 {fig=a2-minp-cayley-hamilton-2x2 width=0.85}
$A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$的证明，当$n = 2$。各行是$x^0$、$x^1$和$x^2$的等式分别乘以$I$、$A$和$A^2$得到的。左边每个乘积与下一行相消；右边的和是$\chi_A(A) = A^2 - 5A - 2I$。
:::

该定理以阿瑟·凯莱和威廉·罗恩·哈密顿命名：凯莱于 1858 年提出该定理，并验证了$2 \times 2$和$3 \times 3$矩阵的情形；哈密顿发现了四元数中的一个情形。费迪南德·格奥尔格·弗罗贝尼乌斯于 1878 年给出了对每个$n$的第一个证明（见注释）。

## 推论

最小多项式与特征多项式在$F$中有相同的根：由@thm:minp-minimal-polynomial和 A1 可知，两者都以特征值为根。当$\chi_T$分裂且有互异特征值$\lambda_1, \dots, \lambda_k$时，最小多项式必须是
$$ \chi_T = \prod_{i=1}^{k} (x - \lambda_i)^{a_i}, \qquad m_T = \prod_{i=1}^{k} (x - \lambda_i)^{e_i}, \qquad 1 \leq e_i \leq a_i, $$
其中$a_i$是$\lambda_i$的代数重数。第六章表明$e_i$是$\lambda_i$的最大若尔当块的阶。一般而言，$\chi_T$的每个不可约因式都整除$m_T$（@exr:minp-same-factors）。

该定理也可用于计算。若$\chi_A = c_0 + c_1 x + \dots + x^n$，则$c_0 = \chi_A(0) = \det(-A) = (-1)^n \det A$。当$A$可逆时，$c_0 \neq 0$，并且
$$ A(c_1 I + c_2 A + \dots + A^{n-1}) = -c_0 I \quad \text{gives} \quad A^{-1} = -\frac{1}{c_0}\left(c_1 I + c_2 A + \dots + A^{n-1}\right). $$
因此$A^{-1}$是$A$的多项式。用$m_A$代替$\chi_A$也一样，当$m_A \neq \chi_A$时得到次数更低的多项式。

高次幂也按同样方式化简。要求$A^N$，用$m_A$（或$\chi_A$）除$x^N$：$x^N = q(x) m_A(x) + r(x)$，其中$\deg r < \deg m_A$。于是$A^N = q(A) m_A(A) + r(A) = r(A)$。

::: example ex:minp-power (剪切矩阵的百次幂)
设$A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$，其中$m_A = (x - 1)^2$。用$(x - 1)^2$除$x^{100}$。余式$r(x) = \alpha + \beta x$满足$r(1) = 1$，这是$x^{100}$在$1$处的值。对$x^{100} = q(x)(x - 1)^2 + r(x)$求导并令$x = 1$：$\beta = r'(1) = 100$。因此$r(x) = 100x - 99$，并且
$$ A^{100} = 100A - 99I = \begin{bmatrix} 1 & 100 \\ 0 & 1 \end{bmatrix}. $$
:::

本例的方法在$m_A$分裂时都适用：在重数为$e$的根$\lambda$处，余式$r$与$x^N$在函数值及前$e - 1$阶导数上一致。第六章用它处理$e^{tA}$。

::: check chk:minp-cayley-hamilton
用凯莱-哈密顿定理把$A^{-1}$写成$A$的多项式，对$A = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$计算并检验结果。
:::
