---
title: 练习
---

::: exercise exr:sutw-small-products {level=1}
把$V_2 \otimes V_2$和$V_1 \otimes V_1 \otimes V_1$分解为不可约表示。检验维数。
:::

::: exercise exr:sutw-character-value {level=1}
在$t = \pi/4$处，分别由@eq:sutw-character和由权重计算特征标$V_3$在$d(t)$上的值。
:::

::: exercise exr:sutw-descend {level=1}
哪些$V_m$给出$SO(3)$的表示？$V_1 \otimes V_1$和$V_1 \otimes V_2$呢？
:::

::: exercise exr:sutw-trace {level=1}
将$\begin{pmatrix} 2 & 1 & 0 \\ 1 & 0 & 3 \\ 0 & 3 & 4 \end{pmatrix}$表示为$I$的倍数加上一个迹为$0$的矩阵。两部分的二次型分别在哪些$\mathcal{H}_l$中？
:::

::: exercise exr:sutw-squares {level=2}
用映射 $T_r$ 证明 $\operatorname{Sym}^2 V_m = V_{2m} \oplus V_{2m-4} \oplus \cdots$ 和 $\Lambda^2 V_m = V_{2m-2} \oplus V_{2m-6} \oplus \cdots$。
:::

::: exercise exr:sutw-cubic {level=2}
将 $x^2y$ 和 $xyz$ 按 @ex:sutw-cubic 的方式分解。找出 $\mathcal{H}_3$ 中实系数多项式的一个基，使得每绕一个坐标轴旋转 $90^\circ$ 后，这些基向量在符号上相互置换。
:::

::: exercise exr:sutw-elastic-law {level=2}
拆分 @ex:sutw-elastic 的弹性定律中的 $21$ 个系数。找出对称矩阵上的两个二次型，使它们被所有旋转保持不变。
:::

::: exercise exr:sutw-y-turn {level=2}
求出函数$x$、$y$、$z$和@eq:sutw-linear-functions的变换矩阵$D^2(r(\beta))$。
:::

::: exercise exr:sutw-casimir-polynomials {level=2}
直接证明：对$p \in \mathcal{H}_l$中的元素，$Cp = -l(l + 1)p$成立。用$|v|^2$、$L$和$\mathcal{E} = x\frac{\partial}{\partial x} + y\frac{\partial}{\partial y} + z\frac{\partial}{\partial z}$，将多项式上的$\sum_k Y_k^2$表示出来。
:::

::: exercise exr:sutw-u2 {level=2}
求所有有限维的不可约表示$U(2)$。
:::

::: exercise exr:sutw-catalan {level=2}
证明$\int_{SU(2)} \chi_1^{2n} \, dg = \frac{1}{n+1}\binom{2n}{n}$是一个卡塔兰数。这个数在$V_1^{\otimes 2n}$中表示什么？在$t$上均匀取值时，$(2\cos t)^{2n}$的平均值是多少？
:::

::: exercise exr:sutw-so4 {level=3}
1. 证明$SU(2) \times SU(2)$按$(g, h)(v \otimes w) = gv \otimes hw$的方式不可约地作用于$V_m \otimes V_n$，并且这些就是它的全部有限维不可约表示。
2. 哪些是$SO(4)$（@thm:lcor-low-rank）的表示？哪一个是$\mathbb{C}^4$？
3. 证明$\Lambda^2\,\mathbb{C}^4$是两个不可约表示之和，每个表示的维数都是$3$。
:::

::: exercise exr:sutw-curvature {level=3}
在$\mathbb{R}^3$上的曲率张量是形式$R(x, y, z, w)$，对每个向量线性，具有$R(y, x, z, w) = -R(x, y, z, w)$、$R(z, w, x, y) = R(x, y, z, w)$和$R(x, y, z, w) + R(y, z, x, w) + R(z, x, y, w) = 0$。证明这些形式构成一个维度为$6$的空间，并且在$SO(3)$下分解为$1 + 5$。
:::

::: exercise exr:sutw-triple {level=3}
对于哪些$a, b, c$，$V_a \otimes V_b \otimes V_c$有不变向量$v \ne 0$？证明它在相差一个常数倍的意义下唯一，并把它写成$z, w, u \in \mathbb{C}^2$的多项式。
:::

::: exercise exr:sutw-hermite {level=4 source=hermite1854}
证明$\operatorname{Sym}^n V_m \cong \operatorname{Sym}^m V_n$。这就是埃尔米特互反律。
:::

::: exercise exr:sutw-coefficients {level=4 source=racah1942}
设$M = a + b - 2r$，$k = j + r - i$。证明：在@alg:sutw-cg-coefficient的向量$q_j$中，$p_i \otimes p_k$的系数为
$$ \frac{\sqrt{(M-j)!\,j!\,(a-i)!\,i!\,(b-k)!\,k!}}{M!\,\nu} \sum_s (-1)^s \binom rs \binom{a-r}{i-s} \binom{b-r}{j-i+s} , \qquad \nu^2 = \frac{(r!)^2(a-r)!\,(b-r)!}{M!}\binom{a+b-r+1}{r} . $$
提示：对每个线性形式$\ell$，找出一个$G$-映射$V_M \to V_a \otimes V_b$，把$\ell(z)^M$映到$(z_1w_2 - z_2w_1)^r\,\ell(z)^{a-r}\ell(w)^{b-r}$。
:::

::: exercise exr:sutw-forms-table {level=2 compute=true}
编写一个程序，通过计算权重来找出次数为$d$、在$\mathbb{R}^3$上的不可约部分。对$d = 1, \dots, 10$运行该程序，并与@thm:sutw-harmonics进行比较。
:::

::: exercise exr:sutw-lean {level=1 lean=true}
当$\sin t \ne 0$时，特征的值满足$\chi_1\chi_m = \chi_{m+1} + \chi_{m-1}$。在 Lean 中把它作为正弦恒等式来证明。当$m = 0$时，最后一项是$0$。

```lean
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Basic

open Real

example (m : ℕ) (t : ℝ) (ht : sin t ≠ 0) :
    sin (2 * t) / sin t * (sin ((m + 1) * t) / sin t) =
      sin ((m + 2) * t) / sin t + sin (m * t) / sin t := by
  sorry
```
:::

::: lean exr:sutw-lean
:::
