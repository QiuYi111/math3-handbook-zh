---
title: 迭代改进
---

方程组的计算解$\hat{x}$有误差$e = \hat{x} - x$，该误差本身满足一个线性方程组：$Ae = A\hat{x} - b = -r$，其中$r = b - A\hat{x}$是残差。我们已经有了$A$的因子，所以一次修正只需$O(n^{2})$次浮点运算。求解$Ad = r$，并将$\hat{x}$替换为$\hat{x} + d$。如果一切精确，一步即可得到$x$。在浮点运算中，问题是这一步能改进多少，而答案取决于残差的精度。

## 方法

::: definition def:dls-refinement (迭代改进)
设$\hat{L} \hat{U} \approx PA$为计算出的因子，$x_0$为$Ax = b$的计算解。**迭代改进**对$k = 0, 1, 2, \dots$重复：

1. 计算残差$r_k = b - A x_k$；
2. 用因子$\hat{L}$和$\hat{U}$求解$A d_k = r_k$；
3. 设$x_{k + 1} = x_k + d_k$。
:::

::: lean def:dls-refinement
:::

在 Go 函数`Refine`中，一步就是下面的循环。标志`extra`选择残差：`Residual`按工作精度计算残差，`Residual2`用融合乘加和无误差求和计算残差，因此精度约为工作精度的两倍。

```go file=examples/C1/linsys/linsys.go region=refine
for i := 0; i < n; i++ { // r = b - Ax
    if extra {
        r[i] = Residual2(A[i], x, b[i])
    } else {
        r[i] = Residual(A[i], x, b[i])
    }
}
d := f.Solve(r) // solve Ad = r with the old factors
for i := range x {
    x[i] += d[i]
}
```

残差是危险的一步。它的各元素是近似相等的两个数$b_i$和$(A x_k)_i$之差，因此按工作精度计算时，其绝对误差大小为$u (\lvert b \rvert + \lvert A \rvert \lvert x_k \rvert)$，可能与残差本身一样大。

## 收敛性

下面的定理区分两种误差来源：用旧因子求解的误差，以及残差的误差。

::: theorem thm:dls-refinement (迭代改进的收敛性)
假设计算出的修正满足$(A + E_k) d_k = r_k + f_k$，其中$r_k = b - A x_k$是精确残差，且更新$x_{k + 1} = x_k + d_k$是精确的。设$\lVert \cdot \rVert$为算子范数，并假设对所有$k$，都有$\lVert A^{-1} E_k \rVert \le \eta < \frac{1}{2}$和$\lVert A^{-1} f_k \rVert \le \varphi$。那么误差$e_k = x_k - x$满足
$$ \lVert e_{k + 1} \rVert \le \frac{\eta}{1 - \eta} \lVert e_k \rVert + \frac{\varphi}{1 - \eta} , \qquad \limsup_{k \to \infty} \lVert e_k \rVert \le \frac{\varphi}{1 - 2\eta} . $$ {#eq:dls-refinement}
:::

::: proof
令$F = A^{-1} E_k$。由于$\lVert F \rVert < 1$，由 Neumann 级数知矩阵$I + F$可逆，且$\lVert (I + F)^{-1} \rVert \le 1/(1 - \eta)$，并且$A + E_k = A(I + F)$。由于$r_k = -A e_k$，
$$ e_{k + 1} = e_k + d_k = (A + E_k)^{-1} \bigl( (A + E_k) e_k - A e_k + f_k \bigr) = (I + F)^{-1} A^{-1} (E_k e_k + f_k) . $$
取范数：$\lVert e_{k + 1} \rVert \le (\eta \lVert e_k \rVert + \varphi)/(1 - \eta)$。因子$c = \eta/(1 - \eta)$小于 1，因为$\eta < \frac{1}{2}$。由归纳法得$\lVert e_k \rVert \le c^{k} \lVert e_0 \rVert + \frac{\varphi}{1 - \eta}(1 + c + \dots + c^{k - 1})$，且和趋于$\frac{\varphi}{1 - \eta} \cdot \frac{1}{1 - c} = \frac{\varphi}{1 - 2\eta}$。
:::

::: lean thm:dls-refinement
:::

现在代入各项大小。由@thm:dls-wilkinson，$E_k$是求解的向后误差，因此$\eta \approx \kappa(A) \gamma_{3n} n^{2} \rho_n$，而条件$\eta < \frac{1}{2}$要求$A$对于该精度不是过于病态。项$f_k$是残差的误差。

- 残差按工作精度计算时，$\lVert A^{-1} f_k \rVert \lesssim u \lVert \lvert A^{-1} \rvert (\lvert b \rvert + \lvert A \rvert \lvert x_k \rvert) \rVert$，其大小为$\kappa(A) u \lVert x \rVert$。极限不会比初始解更好：向前误差停留在$\kappa u$。
- 残差按两倍精度计算时，$f_k$是$r_k$舍入到工作精度的结果加上阶为$\kappa u^{2}$的误差。这个舍入是$u \lvert r_k \rvert = u \lvert A e_k \rvert$，属于$\eta$项。因此$\varphi$的阶为$\kappa(A) u^{2} \lVert x \rVert$，再加上更新时的舍入，极限的阶为$u \lVert x \rVert$：解在工作精度下是正确的 [@moler1967]。

例：@fig:dls-refinement对来自@sec:dls-backward的$H_8$执行两种改进。工作精度残差使误差在$10^{-8}$量级上下浮动；两倍精度残差经过两步得到正确舍入的精确解。每步计算残差需$2n^{2}$次浮点运算，求解需$2n^{2}$次，与因式分解的$\frac{2}{3} n^{3}$相比很小。

::: figure fig:dls-refinement {fig=c1-dls-refinement width=0.85}
八阶希尔伯特矩阵上迭代改进的相对误差，其中$b$为全 1 向量，$\kappa_2 \approx 1.5 \cdot 10^{10}$，相对于步数$k$，采用十的幂刻度。两种运行都从带部分主元选取的 LU 分解的误差$1.0 \cdot 10^{-8}$开始。残差按工作精度计算时（黑色），误差保持在$10^{-8}$和$10^{-7}$之间。残差按两倍精度计算时（强调色），一步后误差为$1.3 \cdot 10^{-16}$，两步后为 0：每个元素都是正确舍入的解。
:::

提高计算精度仍然有用。它不能改善前向误差，但可以把一个逐分量后向误差较差的解，变成后向误差为 $u$ 阶的解；通常一步就够了 [@higham2002, 第12章]。这对那些不是逐项后向稳定的求解器尤其重要，例如主元选择不佳的高斯消去法。

该定理也适用于相反方向。可以用低精度对$A$进行分解，在支持快速单精度或半精度运算的硬件上成本很低；然后用双精度残差进行修正。此时$\eta$的量级为$\kappa(A) u_{\text{low}}$，只要$\kappa(A) u_{\text{low}}$远小于$\frac{1}{2}$，该方法就能收敛到双精度解 [@higham2002, 第12章]。

反例：对于12阶希尔伯特矩阵，$\kappa_2 \approx 1.7 \cdot 10^{16}$且$\kappa u > 1$。这时$\eta$并不小，算出的修正量可能一位正确数字都没有，迭代修正甚至可能完全不收敛。

::: pitfall pit:dls-refinement
如果用与因子相同的精度计算残差，那么无论迭代多少步，修正都不会增加正确数字的位数。要增加正确数字，残差必须比因子算得更精确。
:::

::: check chk:dls-refinement
1. 为什么一步修正只需 $O(n^{2})$ 次浮点运算？
2. 在@thm:dls-refinement中，若$\eta = \frac{1}{4}$且$\varphi = 10^{-16}$，误差的极限是多少？
3. 为什么当$\kappa(A) u \ge 1$时，修正不起作用？
:::
