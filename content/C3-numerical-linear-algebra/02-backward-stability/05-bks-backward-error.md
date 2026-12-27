---
title: 线性方程组的后向误差
---

一个程序返回 $y$ 作为 $Ax = b$ 的解。这个解有多好？误差 $x - y$ 是未知的，因为 $x$ 未知。但残差 $r = b - Ay$ 可以算出，它回答的是另一个问题：对什么样的邻近数据，$y$ 是精确解？本节用两种衡量改变量的方法来求最小的这种改变。两个答案都是关于 $r$ 的显式公式。

## 范数意义下的后向误差

::: definition def:bks-normwise-backward-error (范数意义上的反向误差) {lean="none: a definition for the analysis of rounding errors, as in A2"}
设 $A$ 为 $n \times n$，$b \in \mathbb{R}^n$ 且 $y \in \mathbb{R}^n$，并设 $E$ 和 $f$ 分别为矩阵和向量的容差。$y$ 的**范数意义下的后向误差**为
$$ \eta_{E, f}(y) = \min \{ \varepsilon : (A + \Delta A) y = b + \Delta b , \ \lVert \Delta A \rVert \le \varepsilon \lVert E \rVert , \ \lVert \Delta b \rVert \le \varepsilon \lVert f \rVert \} . $$ {#eq:bks-eta-def}
我们用 $\eta(y)$ 表示通常的选择 $E = A$ 和 $f = b$。
:::

范数意义上的后向误差衡量了$A$相对于$\lVert A \rVert$的变化，以及$b$相对于$\lVert b \rVert$的变化。选择$f = 0$可使$b$不变，而$E = I$衡量的是$A$的绝对变化。J. Rigal 和 J. Gaches 得到了公式[@rigal1967]。

::: theorem thm:bks-rigal-gaches (拉吉尔和加谢斯) {lean="none: the theorem is proved over the reals in the text; the book ties no Lean proof to it"}
设矩阵范数为某个向量范数的诱导（算子）范数，设 $\lVert E \rVert \, \lVert y \rVert + \lVert f \rVert > 0$，并设 $r = b - Ay$。则
$$ \eta_{E, f}(y) = \frac{\lVert r \rVert}{\lVert E \rVert \, \lVert y \rVert + \lVert f \rVert} . $$ {#eq:bks-rigal-gaches}
:::

::: proof
方程 $(A + \Delta A) y = b + \Delta b$ 与 $r = \Delta A \, y - \Delta b$ 相同。设 $\Delta A$ 和 $\Delta b$ 满足该方程，并具有 @eq:bks-eta-def 中的界。则 $\lVert r \rVert \le \lVert \Delta A \rVert \, \lVert y \rVert + \lVert \Delta b \rVert \le \varepsilon (\lVert E \rVert \, \lVert y \rVert + \lVert f \rVert)$。所以 $\varepsilon$ 至少等于 @eq:bks-rigal-gaches 的右端 $\eta$。

下面证明 $\eta$ 可以达到。若 $y = 0$，取 $\Delta A = 0$ 和 $\Delta b = -r$。否则，设 $z$ 为 $y$ 的对偶向量（@def:cond-dual-norm），满足 $z^{\mathsf T} y = \lVert y \rVert$ 和 $\lVert z \rVert_D = 1$，并设 $\sigma = \lVert E \rVert \, \lVert y \rVert + \lVert f \rVert$。令
$$ \Delta A = \frac{\lVert E \rVert}{\sigma} \, r z^{\mathsf T} , \qquad \Delta b = -\frac{\lVert f \rVert}{\sigma} \, r . $$
然后$\Delta A \, y - \Delta b = (\lVert E \rVert \, \lVert y \rVert + \lVert f \rVert) r / \sigma = r$。由@lem:cond-rank-one、$\lVert \Delta A \rVert = \lVert E \rVert \, \lVert r \rVert \, \lVert z \rVert_D / \sigma = \eta \lVert E \rVert$和$\lVert \Delta b \rVert = \eta \lVert f \rVert$。
:::

证明明确给出了最接近的数据：在$A$中作秩一变化，在$b$中$r$的倍数。范数意义下的向后稳定求解器，总是返回$y$，且满足$\eta(y) \le c u$。于是第1章的@eq:cond-perturbation给出前向误差的上界：
$$ \frac{\lVert x - y \rVert}{\lVert x \rVert} \le \frac{2 \eta(y) \kappa(A)}{1 - \eta(y) \kappa(A)} \qquad (\eta(y) \kappa(A) < 1) . $$ {#eq:bks-eta-forward}

## 按分量的后向误差

范数测度允许扰动影响$A$的任意元素，甚至是零元素或极小元素。舍入误差并非如此：它使每个元素只发生很小的相对变化。按分量的测度考虑了这一点。

::: definition def:bks-componentwise-backward-error (按分量的后向误差) {lean="none: a definition for the analysis of rounding errors, as in A2"}
设$E \ge 0$为$n \times n$矩阵，$f \ge 0$为向量。$y$的**按分量后向误差**为
$$ \omega_{E, f}(y) = \min \{ \varepsilon : (A + \Delta A) y = b + \Delta b , \ \lvert \Delta A \rvert \le \varepsilon E , \ \lvert \Delta b \rvert \le \varepsilon f \} , $$ {#eq:bks-omega-def}
若不存在这样的$\varepsilon$，则为$\infty$。通常取$E = \lvert A \rvert$、$f = \lvert b \rvert$时，记作$\omega(y)$。
:::

取$E = \lvert A \rvert$时，$A$的零元素保持为零，因此稀疏或结构化的$A$能保持其结构。按分量的后向误差也有计算公式，由 W. Oettli 和 W. Prager 提出[@oettli1964]。

::: theorem thm:bks-oettli-prager (奥尔特利与普拉格) {lean="none: the theorem is proved over the reals in the text; the book ties no Lean proof to it"}
设$r = b - Ay$。则
$$ \omega_{E, f}(y) = \max_{i} \frac{\lvert r_i \rvert}{(E \lvert y \rvert + f)_i} , $$ {#eq:bks-oettli-prager}
其中$0/0$计为 0；当$\xi \ne 0$时，商$\xi/0$计为$\infty$。
:::

::: proof
和前面一样，条件是$r = \Delta A \, y - \Delta b$。若$\lvert \Delta A \rvert \le \varepsilon E$且$\lvert \Delta b \rvert \le \varepsilon f$，则逐元素有
$$ \lvert r \rvert \le \lvert \Delta A \rvert \, \lvert y \rvert + \lvert \Delta b \rvert \le \varepsilon (E \lvert y \rvert + f) . $$
所以$\varepsilon$至少等于@eq:bks-oettli-prager中的每个商。若某个商是$\xi/0$且$\xi \ne 0$，则不存在$\varepsilon$。否则，令$\omega$为最大值；令$D_1$为对角矩阵，其对角元为$d_i = r_i/(E \lvert y \rvert + f)_i$，当$r_i = 0$时取$d_i = 0$；令$D_2 = \operatorname{diag}(\operatorname{sign} y_j)$，使$D_2 y = \lvert y \rvert$。取
$$ \Delta A = D_1 E D_2 , \qquad \Delta b = -D_1 f . $$
则$\Delta A \, y - \Delta b = D_1 (E \lvert y \rvert + f) = r$，因为每一行都满足$d_i (E \lvert y \rvert + f)_i = r_i$。另外，$\lvert \Delta A \rvert \le \lvert D_1 \rvert E \le \omega E$，且$\lvert \Delta b \rvert \le \omega f$。
:::

$\omega(y)$对应第1章的分量条件数。由@eq:cond-componentwise-bound且$\varepsilon = \omega(y)$，得
$$ \frac{\lVert x - y \rVert_\infty}{\lVert x \rVert_\infty} \le \frac{2 \omega(y) \operatorname{cond}(A, x)}{1 - \omega(y) \operatorname{cond}(A)} \qquad (\omega(y) \operatorname{cond}(A) < 1) . $$ {#eq:bks-omega-forward}
由于由@eq:cond-order得$\operatorname{cond}(A, x) \le \kappa_\infty(A)$，较小的$\omega(y)$比$\eta(y)$较小时给出更好的保证。

## 计算这两个数

::: algorithm alg:bks-backward-error (近似解的后向误差)
1. $r \leftarrow b - Ay$
2. $\eta \leftarrow \lVert r \rVert_\infty / (\lVert A \rVert_\infty \lVert y \rVert_\infty + \lVert b \rVert_\infty)$
3. $w \leftarrow \lvert A \rvert \, \lvert y \rvert + \lvert b \rvert$
4. $\omega \leftarrow \max_i \lvert r_i \rvert / w_i$，其中$0/0 = 0$，$\xi/0 = \infty$
5. 返回$\eta$和$\omega$
:::

程序包`fpa`中的函数`NormwiseBackwardError`和`ComponentwiseBackwardError`分别执行第1、2行和第1、3、4行。

```go file=examples/C3/fpa/fpa.go region=eta
r := Residual(A, y, b)
return mat.NormInfVec(r) / (A.NormInf()*mat.NormInfVec(y) + mat.NormInfVec(b))
```

```go file=examples/C3/fpa/fpa.go region=omega
r := Residual(A, y, b)
ay := make([]float64, len(y))
for j, v := range y {
    ay[j] = math.Abs(v)
}
den := A.Abs().MulVec(ay)
w := 0.0
for i := range r {
    d := den[i] + math.Abs(b[i])
    switch {
    case r[i] == 0:
    case d == 0:
        return math.Inf(1)
    default:
        w = math.Max(w, math.Abs(r[i])/d)
    }
}
return w
```

残差用浮点数计算，因此由@prop:bks-dot-order，其误差约为$\gamma_{n + 1} (\lvert A \rvert \, \lvert y \rvert + \lvert b \rvert)$，因为每个$r_i$都是长度为$n + 1$的内积。所以对适中的$n$，$\omega$在$u$附近的值只准确到数量级。这对测试已经足够。

例：设$A$的两行为$(1, 2)$和$(3, 4)$，设$b = (3, 7)$，于是$x = (1, 1)$，再设$y = (1.01, 0.99)$。则$Ay = (2.99, 6.99)$和$r = (0.01, 0.01)$。在$\infty$-范数下$\lVert A \rVert_\infty = 7$，所以$\eta(y) = 0.01/(7 \cdot 1.01 + 7) = 0.01/14.07 \approx 7.11 \cdot 10^{-4}$。向量$\lvert A \rvert \, \lvert y \rvert + \lvert b \rvert$为$(5.99, 13.99)$，所以$\omega(y) = 0.01/5.99 \approx 1.67 \cdot 10^{-3}$。测试`TestBackwardErrors`计算这两个值。前向误差$\lVert x - y \rVert_\infty / \lVert x \rVert_\infty = 0.01$满足上界@eq:bks-eta-forward，其中$\kappa_\infty(A) = 21$。

## 一个严重病态缩放的方程组

部分主元高斯消去法在实践中范数型后向误差很小，但它的按分量后向误差可能很大。取
$$ A = \begin{bmatrix} 1 & 1 & \frac12 \\ 1 & e & e \\ \frac12 & e & 2e \end{bmatrix} , \qquad x = (e, 1, 1) , \qquad b = Ax , $$ {#eq:bks-eps-family}
其中$e = 10^{-k}$。最后两行除第一列外都很小，消元时会把它们和第一列混合起来。@fig:bks-oettli-prager显示了结果：对所有$k$有$\eta(y) \le 0.4 u$，而$\omega(y)$按$u/e$增长。在相同精度下做一步迭代修正（@def:dls-refinement），当$k \le 8$时，可使$\omega$回到约$u$。

::: figure fig:bks-oettli-prager {fig=c3-bks-oettli-prager width=0.95}
用部分主元消去法在双精度下求解@eq:bks-eps-family所得解的迭代误差，对$e = 10^{-k}$作图。按范数的$\eta$始终低于$u$。按分量的$\omega$大致沿直线$u/e$上升，在$e = 10^{-14}$处达到$3.8 \cdot 10^{12} u$。一步修正后，当$e \ge 10^{-8}$时$\omega$约为$u$，对更小的$e$则增大。
:::

测试`TestBackwardErrors`记录这些数值：当$e = 10^{-3}$时$\omega = 149u$，当$e = 10^{-8}$时$7.54 \cdot 10^6 u$，当$e = 10^{-14}$时$3.76 \cdot 10^{12} u$，而$\eta \le 0.394 u$。修正一步后，当$e \ge 10^{-8}$时$\omega \le 0.993 u$。对更小的$e$，一步已不够；第3章研究修正何时收敛。所以范数意义下残差小，并不能证明按分量的后向误差也小。对计算结果的检验应与数据误差相匹配：数据只已知到范数时用$\eta$，每个元素已知相对精度时用$\omega$。

::: check chk:bks-backward-error
1. 对$2 \times 2$例子，求出@thm:bks-oettli-prager的证明中的$\Delta A$和$\Delta b$，并验证$(A + \Delta A) y = b + \Delta b$。
2. 证明在$\infty$-范数下$\eta_{A, 0}(y) \ge \eta_{A, b}(y)$且$\omega(y) \ge \eta(y)$。何时$\omega(y) = \infty$？
3. 求解器对满足$\operatorname{cond}(A, x) = 100$和$\kappa_\infty(A) = 10^{12}$的矩阵返回$y$，且$\omega(y) = 2u$。关于$y$在双精度下的误差，你能得出什么结论？
:::
