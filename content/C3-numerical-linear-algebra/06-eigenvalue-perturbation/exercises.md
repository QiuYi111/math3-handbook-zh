---
title: 练习
---

::: exercise exr:ept-kappa-2x2 {level=1}
设$A$的行分别为$(1, c)$和$(0, 2)$。

1. 求两个特征值对应的右特征向量和左特征向量，并证明两个条件数均为 $\sqrt{1 + c^{2}}$。
2. 对于约当块$J_2$，证明左特征向量和右特征向量满足$y^{*} x = 0$。
:::

::: exercise exr:ept-field-diagonal {level=1}
1. 证明 $W(\operatorname{diag}(1, 2)) = [1, 2]$。
2. 求 $W(\operatorname{diag}(1, i, -1))$。
:::

::: exercise exr:ept-diagonal-pseudospectra {level=1}
设 $A = \operatorname{diag}(0, 1)$。对每一个 $\varepsilon > 0$ 描述 $\Lambda_\varepsilon(A)$。对于哪些 $\varepsilon$ 它是连通的？
:::

::: exercise exr:ept-dep-2x2 {level=2}
1. 证明具有行$(1, c)$和$(0, 2)$的矩阵有$\operatorname{dep}(A) = \lvert c \rvert$，且有$\operatorname{dep}(J_n) = \sqrt{n - 1}$。
2. 证明具有行向量$(p, q)$和$(r, s)$的实矩阵是正规矩阵，当且仅当$q = r$，或$q = -r$和$p = s$。
:::

::: exercise exr:ept-elliptical {level=2}
1. 使用@prop:ept-elliptical-range求$W(A)$，对于行向量为$(1, 2)$和$(0, 3)$的矩阵，并验证@fig:ept-field中的方程。
2. 证明矩阵行向量为$(0, 2)$和$(0, 0)$时，$W(A)$是闭单位圆盘。
3. 数值半径是$r(A) = \max \{ \lvert z \rvert : z \in W(A) \}$。证明$\lVert A \rVert / 2 \le r(A) \le \lVert A \rVert$，其中第 2 部分中的矩阵使左端取等号。
:::

::: exercise exr:ept-field-basic {level=2}
证明@prop:ept-spectrum-in-field的第二、第三部分。
:::

::: exercise exr:ept-nonnormal {level=2}
设$A$的行分别为$(0, t)$和$(0, 0)$，其中$t > 0$。

1. 设$E$在位置$(2, 1)$处仅有元素$\delta > 0$。证明当$2 t > \delta$成立时，@eq:ept-hw不成立，无论怎样排列特征值。
2. 设$x = (\cos \varphi, \sin \varphi)$，且$\theta = x^{*} A x$。证明$\lVert A x - \theta x \rVert = t \sin^{2} \varphi$，而$\theta = t \cos \varphi \sin \varphi$离唯一特征值 0 有那么远。因此@prop:ept-residual可以相差任意倍数地失效。
:::

::: exercise exr:ept-canonical-svd {level=2}
求$\operatorname{span}(e_1, e_2)$与$(1, 1, 1, 1) / 2$和$(1, -1, 1, -1) / 2$的张成空间在$\mathbb{R}^4$中的标准角及主向量。
:::

::: exercise exr:ept-kato-temple-2x2 {level=2}
设$A = \operatorname{diag}(1, 3)$和$x = (\cos \varphi, \sin \varphi)$满足$0 < \varphi < \pi / 4$。计算$\theta$和$\lVert r \rVert$，并证明@eq:ept-kato-temple在满足$\beta = 3$时的下界恰好为1。
:::

::: exercise exr:ept-wilkinson {level=2}
设$A$的行分别为$(1, c)$和$(0, 2)$，其中$c > 0$。求位于位置$(2, 1)$的元素$e$，使$A + e \, e_2 e_1^{\mathsf T}$的特征值相等。将$\lvert e \rvert$与$c = 100$时的界@eq:ept-wilkinson比较。
:::

::: exercise exr:ept-henrici-2x2 {level=3}
1. 仿照 @thm:ept-henrici 的证明来证明 $n = 2$，并说明 $A + E$ 的每一个特征值都距离 $A$ 的某个特征值不超过 $\lVert E \rVert + (\nu \lVert E \rVert)^{1/2}$。
2. 对于$J_n$，在$\nu = \lVert N \rVert = 1$且角扰动大小为$\varepsilon$时，将定理的界与$\varepsilon^{1/n}$比较，取$\varepsilon \to 0$的极限。
:::

::: exercise exr:ept-davis-kahan-residual {level=3}
设$A$为埃尔米特矩阵，设$\hat{X}$有$k$个正交归一列向量，且$M = \hat{X}^{*} A \hat{X}$和$R = A \hat{X} - \hat{X} M$。假设$M$的特征值位于$[a, b]$内，而$A$的特征值中位于$\Lambda_2$内的都在$(a - \delta, b + \delta)$外。证明$\lVert \sin \Theta(X_1, \hat{X}) \rVert \le \lVert R \rVert / \delta$，其中$X_1$如@thm:ept-davis-kahan所述。
:::

::: exercise exr:ept-pseudospectra-components {level=3}
1. 证明$\Lambda_\varepsilon(A)$是开集且位于圆盘$\lvert z \rvert < \lVert A \rVert + \varepsilon$内。
2. 证明$\Lambda_\varepsilon(A^{*})$是$\Lambda_\varepsilon(A)$的复共轭。
3. 证明$\Lambda_\varepsilon(A)$的每一个连通分支都包含$A$的一个特征值。提示：对固定的单位向量$u$和$v$，将最大原理应用于$u^{*} (z I - A)^{-1} v$。
:::

::: exercise exr:ept-support {level=3}
设 $H_\phi = (e^{-i \phi} A + e^{i \phi} A^{*}) / 2$。

1. 证明$\max \{ \operatorname{Re} (e^{-i \phi} z) : z \in W(A) \} = \lambda_1(H_\phi)$，并在矩阵$H_\phi$的单位特征向量$x$处取得$x^{*} A x$。
2. 使用@thm:ept-toeplitz-hausdorff证明$W(A)$是所有$\phi$对应的半平面$\operatorname{Re}(e^{-i \phi} z) \le \lambda_1(H_\phi)$的交集。这证明了@alg:ept-field-boundary。
:::

::: exercise exr:ept-kreiss {level=4 source=trefethen2005}
1. 将$A^k$表示为$z^k (z I - A)^{-1}$在圆$\lvert z \rvert = 1 + 1 / (k + 1)$上的柯西积分，并证明$\lVert A^k \rVert \le e (k + 1) K(A)$。
2. 阅读Trefethen和Embree的书，了解Spijker的一个引理如何把$k + 1$换成$n$。
:::

::: exercise exr:ept-gershgorin {level=4 source=gershgorin1931}
阅读格尔施戈林的论文。用他关于$V^{-1} (A + E) V$的定理（如@fig:ept-bauer-fike所示），在$\lVert V^{-1} E V \rVert_\infty$小于最小间隙的一半时，把$A + E$的特征值与$A$的特征值一一对应。说明对角相似变换如何以其他圆盘为代价，缩小其中一个圆盘。
:::

::: exercise exr:ept-convection {level=3 compute=true}
在$(0, 1)$上以$u(0) = u(1) = 0$、$\nu = 0.02$和$h = 1 / 41$对$- \nu u'' + u'$作中心差分，得到 40 阶三对角矩阵$A$，其对角线上为$2 \nu / h^{2}$，下对角线为$- \nu / h^{2} - 1 / (2 h)$，上对角线为$- \nu / h^{2} + 1 / (2 h)$。

1. 证明特征值是实数，并通过对角相似变换化为对称矩阵来求出它们。
2. 用`Grid`画出$\varepsilon = 10^{-1}, 10^{-2}, 10^{-3}$的$\Lambda_\varepsilon(A)$，并与特征值比较。
3. 求第 1 部分中对角相似变换的$\kappa(D)$，并解释图示。
:::

::: exercise exr:ept-lean {level=2 lean=true}
行向量为$(4, 1)$和$(2, 5)$的矩阵是严格对角占优的。使用`det_ne_zero_of_sum_row_lt_diag`在Lean中证明它是非奇异的。

```lean
import Mathlib

theorem ept_nonsingular : (!![(4 : ℝ), 1; 2, 5]).det ≠ 0 := by
  sorry
```
:::

## 谈谈它

- 一个程序报告了一个非正规矩阵的特征值，精确到16位数字。你会相信哪些数字？你将如何计算来判断？
- 特征值、场值和伪谱是复平面上的三个集合。对于关于$A^k$和$e^{tA}$的哪些问题，每个集合是最合适的？
- 为什么图书馆应计算一组特征值的不变子空间，而不是单个特征向量？
