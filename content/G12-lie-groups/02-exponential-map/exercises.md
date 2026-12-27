---
title: 练习
---

::: exercise exr:gexp-axb {level=1}
设$G$为映射$x \mapsto ax + b$组成的群，其中$a > 0$。由矩阵$\begin{pmatrix} x & y \\ 0 & 0 \end{pmatrix}$的幂级数计算$\exp(x, y)$。证明$\exp$是从$\mathfrak{g}$到$G$的微分同胚，并求出$(x, y) * (x', y')$的闭式公式。
:::

::: exercise exr:gexp-right-angles {level=1}
求$\exp\hat{\mathbf{b}} \exp\hat{\mathbf{a}}$在$\mathbf{a} = (\frac{\pi}{2}, 0, 0)$和$\mathbf{b} = (0, \frac{\pi}{2}, 0)$下的旋转向量。这个旋转与$\exp\hat{\mathbf{a}} \exp\hat{\mathbf{b}}$之间的夹角是多少？
:::

::: exercise exr:gexp-degree-two {level=1}
设$X$和$Y$为矩阵。将$e^X$和$e^Y$的幂级数相乘，并将乘积代入对数的级数中。证明$\log(e^X e^Y)$中次数为$2$的项为$\frac{1}{2}(XY - YX)$。
:::

::: exercise exr:gexp-heisenberg {level=1}
设$X$和$Y$为$3 \times 3$阶严格上三角矩阵。计算$e^X e^Y$和$e^{X + Y + \frac{1}{2}[X, Y]}$，并比较二者。证明$\exp$是从这个李代数到对角线上全为1的上三角矩阵群$\mathrm{Heis}$的双射。
:::

::: exercise exr:gexp-unitary {level=2}
证明$\exp$将$\mathfrak{u}(n)$映射到$U(n)$，并将$\mathfrak{su}(n)$映射到$SU(n)$。
:::

::: exercise exr:gexp-sl2 {level=2}
证明$\exp \colon \mathfrak{sl}(2, \mathbb{R}) \to SL(2, \mathbb{R})$的像为$\{ g : \operatorname{tr} g > -2 \} \cup \{-I\}$。
:::

::: exercise exr:gexp-so3-dexp {level=2}
设$\mathbf{a} \in \mathbb{R}^3$，其中$\theta = |\mathbf{a}| > 0$。证明
$$ \beta(\operatorname{ad} \hat{\mathbf{a}}) = I - \frac{1 - \cos\theta}{\theta^2} \, \hat{\mathbf{a}} + \frac{\theta - \sin\theta}{\theta^3} \, \hat{\mathbf{a}}^2 , $$
若$\mathfrak{so}(3)$写成$\mathbb{R}^3$。以相同形式求其逆，并说明对于哪些$\theta$该逆存在。
:::

::: exercise exr:gexp-su2-singular {level=2}
证明：对$X \in \mathfrak{su}(2)$，当$\theta = |\mathbf{a}| > 0$如@ex:gexp-su2所述时，$\det \beta(\operatorname{ad} X) = \big( \frac{2}{\theta} \sin\frac{\theta}{2} \big)^2$成立。求$\exp \colon \mathfrak{su}(2) \to SU(2)$不是局部微分同胚的全部点，以及这些点处$d\exp_X$的核与像。$\exp$在这样的点附近是单射吗？
:::

::: exercise exr:gexp-closed-rn {level=2}
设$H$是$\mathbb{R}^n$的一个闭子群。求线性无关的向量$v_1, \dots, v_{p + q}$，满足$H = \mathbb{R} v_1 + \dots + \mathbb{R} v_p + \mathbb{Z} v_{p + 1} + \dots + \mathbb{Z} v_{p + q}$。
:::

::: exercise exr:gexp-degree-four {level=2}
由@prop:gexp-recursion求$Z_3 = \frac{1}{12} \big( [X, [X, Y]] + [Y, [Y, X]] \big)$和$Z_4 = -\frac{1}{24} [Y, [X, [X, Y]]]$。
:::

::: exercise exr:gexp-symmetric {level=3}
证明$\log\big( \exp(\frac{1}{2} X) \exp(Y) \exp(\frac{1}{2} X) \big)$中没有偶次项。求出次数为$3$的项。
:::

::: exercise exr:gexp-unipotent {level=3}
设$N$为对角线上全为 1 的实上三角$n \times n$矩阵构成的群，$\mathfrak{n}$为其李代数。证明$\exp \colon \mathfrak{n} \to N$是微分同胚，并且$\exp$和$\log$都是多项式映射。由此推出，对每个子代数$\mathfrak{h} \subseteq \mathfrak{n}$，$\exp \mathfrak{h}$都是闭子群。
:::

::: exercise exr:gexp-borel {level=3}
设$F \colon G \to H$是李群之间的同态，博雷尔可测，但不假定连续。证明$F$连续，因而光滑。先取$G = \mathbb{R}$，并利用：若博雷尔集$E \subset \mathbb{R}$的勒贝格测度为正，则差集$s - t$（$s, t \in E$）包含$0$的一个邻域（@exr:omeas-steinhaus）。
:::

::: exercise exr:gexp-sl2c {level=3}
证明$\exp \colon \mathfrak{sl}(2, \mathbb{C}) \to SL(2, \mathbb{C})$不是满射，且$\exp \colon \mathfrak{sl}(2, \mathbb{C}) \to SL(2, \mathbb{C})/\{I, -I\}$是满射。
:::

::: exercise exr:gexp-goldberg {level=4 source=goldberg1956}
把$\log(e^x e^y) = \sum_w c_w w$写成两个不交换字母组成的所有词的和。设$\gamma_1 = 1$，并对$s \ge 2$有$s \gamma_s(t) = \frac{d}{dt} \big( t(1 - t) \gamma_{s - 1}(t) \big)$。设$w$由$m$个相同字母的块组成，块长依次为$s_1, \dots, s_m$，并设$w$以$x$开头。证明
$$ c_w = \int_0^1 a_m(t) \, \gamma_{s_1}(t) \cdots \gamma_{s_m}(t) \, dt , \qquad a_{2k + 1} = t^k (t - 1)^k , \quad a_{2k} = -t^{k - 1} (t - 1)^k . $$
如果$w$以$y$开始会怎样？求$c_w$对应$xy$、$xxy$、$xyx$和$xyxy$。提示：$\log(1 + u) = \int_0^1 \frac{u}{1 + tu} \, dt$。
:::

::: exercise exr:gexp-zassenhaus {level=4 source=zassenhaus1938}
证明每一个李群$G$在$e$处有一个邻域$U$，具有如下性质：若$\Gamma$是$G$的一个离散子群，且由$U$中的元素生成，则$\Gamma$是nilpotent的。提示：在$e$附近，两个元素的交换子远比它们本身短。
:::

::: exercise exr:gexp-radius {level=2 compute=true}
设$X = \theta\hat{\mathbf{e}}_1$和$Y = \theta\hat{\mathbf{e}}_2$属于$\mathfrak{so}(3)$，使得$e^X$和$e^Y$分别是绕$x$轴和$y$轴旋转相同角度$\theta$的转动。设$Z_n(\theta) = \theta^n Z_n(1)$是$X * Y$的相应部分。根据数值$|Z_n(1)|^{-1/n}$到$n = 60$，估计使$\sum Z_n(\theta)$收敛的最大$\theta$。然后用复数值$\theta$下的@eq:gexp-quaternion精确求出这个半径。
:::

::: exercise exr:gexp-lean {level=2 lean=true}
证明：对两个可交换的复$n \times n$矩阵，有$e^{A + B} = e^A e^B$。并用 Lean 与 Mathlib 证明这一结论。

```lean
import Mathlib.Analysis.Normed.Algebra.MatrixExponential

open Matrix NormedSpace

theorem exp_add_of_commuting {n : Type*} [Fintype n] [DecidableEq n]
    (A B : Matrix n n ℂ) (h : A * B = B * A) :
    exp (A + B) = exp A * exp B := by
  sorry
```
:::

::: lean exr:gexp-lean
:::
