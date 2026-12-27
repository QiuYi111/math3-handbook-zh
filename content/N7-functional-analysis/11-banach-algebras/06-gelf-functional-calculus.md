---
title: 连续函数演算
---

正规矩阵$T$可以写成$\sum_j \lambda_j P_j$，其中$\lambda_j$是它的不同特征值，$P_j$是到各特征子空间的正交投影（@thm:spec-complex）。于是，对特征值上的每个函数$f$，A2给出$f(T) = \sum_j f(\lambda_j) P_j$。本节定义$f(T)$，其中$T$是希尔伯特空间$H \ne \{0\}$上的正规算子，$f$是$\sigma(T)$上的连续函数。本节中，$\sigma(T)$表示$B(H)$中的谱，$u(z) = z$是恒等函数。

## 子代数中的谱

$T$在$C^*(T)$中的谱可能比它在$B(H)$中的谱大，例如$e_1$在$\ell^1(\mathbb{N})$中与在$\ell^1(\mathbb{Z})$中的情况。对C*-代数而言，这种情况不会发生。

::: lemma lem:gelf-permanence (一个C*-子代数中的谱)
设$B$是$B(H)$的闭子代数，包含$I$，且对每个$T \in B$都包含$T^*$。若$b \in B$在$B(H)$中可逆，则$b^{-1} \in B$。所以$b$在$B$中的谱是$\sigma(b)$。
:::

::: proof
先设$b$是自伴的。$B$是C*-代数，所以由@prop:gelf-self-adjoint-real，$b$在$B$中的谱是实数。因此点$z_n = i / n$在$B$中有逆元$(z_n - b)^{-1}$。当$n \to \infty$时，由@prop:gelf-units-open的第3部分，这些逆元在$B(H)$中趋于$(-b)^{-1}$。$B$是闭的，所以$(-b)^{-1} \in B$，从而$b^{-1} \in B$。对于一般的$b$，算子$b^* b$是自伴的，并且在$B(H)$中可逆，所以$(b^* b)^{-1} \in B$。于是$b^{-1} = (b^* b)^{-1} b^* \in B$。
:::

::: lean lem:gelf-permanence
:::

## 定理

::: theorem thm:gelf-functional-calculus (连续函数演算)
设$T \in B(H)$是正规的。从$C(\sigma(T))$到$B(H)$恰好有一个线性、保持乘法的映射$f \mapsto f(T)$，它满足以下条件：
$$ \overline{f}(T) = f(T)^* , \qquad \lVert f(T) \rVert = \max_{z \in \sigma(T)} |f(z)| , \qquad 1(T) = I , \qquad u(T) = T . $$
它的值域是$C^*(T)$。对于多项式$p(z) = \sum_{j, k} c_{j k} z^j \overline{z}^k$，有$p(T) = \sum_{j, k} c_{j k} T^j (T^*)^k$。
:::

::: proof
设 $B = C^*(T)$。它是一个交换的 C*-代数，且由 @thm:gelf-naimark可知，其格尔凡德变换 $\Gamma$是 $B$到 $C(\Delta(B))$的双射，保持范数、乘积和伴随运算。设 $\Phi(\varphi) = \varphi(T)$对于 $\varphi \in \Delta(B)$。这是 $T$的变换，因此 $\Phi$是连续的，其值域是 $T$在 $B$中的谱（@thm:gelf-transform）。由 @lem:gelf-permanence知，该值域为 $\sigma(T)$。若 $\varphi(T) = \psi(T)$，则 $\varphi(T^*) = \psi(T^*)$由 @thm:gelf-naimark得出。所以 $\varphi$与 $\psi$在 $T$和 $T^*$的多项式上一致，而这些多项式在 $B$中稠密，故 $\varphi = \psi$。由 @thm:tcpt-homeomorphism知，$\Phi$是 $\Delta(B)$到 $\sigma(T)$的同胚。

取$f(T) = \Gamma^{-1}(f \circ \Phi)$。映射$f \mapsto f \circ \Phi$是从$C(\sigma(T))$到$C(\Delta(B))$的双射，保持范数、乘积和复共轭。因此$f \mapsto f(T)$具有所述的全部性质，其值域为$B$。由$u \circ \Phi = \Gamma(T)$、$u(T) = T$和$\overline{u}(T) = T^*$，可得$p(T)$的公式。

具有这些性质的两个映射在每个以$z$和$\overline{z}$为变量的多项式$p$上一致。这些多项式构成$C(\sigma(T))$的自伴子代数，它包含常数且分离点，因为它包含$u$。由@lem:gelf-complex-sw，它们是稠密的。两个映射都保持范数，所以它们在$C(\sigma(T))$上一致。
:::

::: lean thm:gelf-functional-calculus
:::

映射$f \mapsto f(T)$称为$T$的**连续函数演算**。若$p$是仅关于$z$的多项式，则$p(T)$是@prop:sptr-polynomial-mapping的算子。对于紧自伴算子$T$，第10章通过@eq:cst-function定义了$f(T)$。该映射是线性的且是乘法的，因为$f(T) g(T)$与$(f g)(T)$在每个$e_n$上以及在$\ker T$上一致。它将$1$映为$I$，将$u$映为$T$，并满足$\lVert f(T) \rVert \le \max |f|$。因此它与我们的定义在多项式上一致，再由@lem:gelf-complex-sw在$C(\sigma(T))$上一致。

::: proposition prop:gelf-spectral-mapping (谱映射)
设正常算子$T \in B(H)$，并设$f \in C(\sigma(T))$。

1. $f(T)$是正常的，且$\sigma(f(T)) = f(\sigma(T))$。
2. 对每一个$g \in C(f(\sigma(T)))$，$(g \circ f)(T) = g(f(T))$。
:::

::: proof
第一部分中，$f(T)$与$f(T)^* = \overline{f}(T)$可交换，因为$f \overline{f} = \overline{f} f$。由@lem:gelf-permanence可知，$f(T)$的谱等于其在$C^*(T)$中的谱。@thm:gelf-functional-calculus的映射是将$C(\sigma(T))$同构到$C^*(T)$的代数同构，因此$z - f(T)$在$C^*(T)$中可逆，当且仅当$z - f$在$C(\sigma(T))$中可逆。这成立当且仅当$z - f$无零点，即当且仅当$z \notin f(\sigma(T))$。

第二部分：右边是正常算子$f(T)$的函数演算，由第一部分可知其谱为$f(\sigma(T))$。左边作为$g$上的映射，是线性的且是乘法的，将$\overline{g}$映为伴随算子，将$1$映为$I$，将$u$映为$f(T)$，且范数为$\max_{\sigma(T)} |g \circ f| = \max_{f(\sigma(T))} |g|$。由@thm:gelf-functional-calculus中的唯一性，两个映射一致。
:::

::: lean prop:gelf-spectral-mapping
:::

## 平方根

自伴算子$T \in B(H)$若对每个$x \in H$都有$\langle x, T x \rangle \ge 0$，则称为正的。由@thm:sptr-self-adjoint可知，此时它的谱位于$[0, \infty)$中，因为单位向量上$\langle x, T x \rangle$的下确界就是谱中的最小点。反之，谱位于$[0, \infty)$中的自伴算子也是正的，依据是同一定理。对于矩阵，@thm:spec-square-root给出了唯一的正平方根。函数演算对每个正算子都给出了这个平方根。

::: proposition prop:gelf-square-root (平方根与极分解)
1. 设$T \in B(H)$为正数。存在且仅存在一个正数$R \in B(H)$满足$R^2 = T$，即$R = f(T)$（当$f(t) = \sqrt{t}$时）。我们记作$R = \sqrt{T}$。
2. 设$T \in B(H)$，并令$|T| = \sqrt{T^* T}$。那么对每个$x$，都有$\lVert |T| x \rVert = \lVert T x \rVert$；并且存在算子$U$，它在$|T|$的值域的闭包上保持范数，在其正交补上为$0$，使得$T = U |T|$。
3. 如果第2部分中的$T$在$B(H)$中有逆，则$U = T |T|^{-1}$是酉算子。
:::

::: proof
第一部分：$f$是$\sigma(T) \subseteq [0, \infty)$上的实值连续函数，所以$R = f(T)$是自伴的，且$R^2 = (f^2)(T) = u(T) = T$。由@prop:gelf-spectral-mapping可知，$\sigma(R) = f(\sigma(T)) \subseteq [0, \infty)$，所以$R$是正的。设正算子$Q$满足$Q^2 = T$。则对$g(s) = s^2$有$T = g(Q)$，且$f \circ g$在$\sigma(Q) \subseteq [0, \infty)$上是恒等映射。@prop:gelf-spectral-mapping的第2部分给出$\sqrt{T} = f(g(Q)) = (f \circ g)(Q) = Q$。

第二部分：$T^* T$是自伴的，且是正的，因为$\langle x, T^* T x \rangle = \lVert T x \rVert^2$。于是，
$$ \lVert |T| x \rVert^2 = \langle |T| x, |T| x \rangle = \langle x, |T|^2 x \rangle = \langle x, T^* T x \rangle = \lVert T x \rVert^2 . $$
于是$U(|T| x) = T x$在$|T|$的值域上有定义，并且在该值域上保持范数。由连续性，它延拓到值域的闭包$L$。在$L^\perp$上令$U = 0$。于是$U |T| = T$。

第3部分：$T^* T$有逆，所以$0 \notin \sigma(T^* T)$且$0 \notin \sigma(|T|) = f(\sigma(T^* T))$。因此$|T|$有逆，即$L = H$，且$U = T |T|^{-1}$在$H$上保持范数。于是$U^* U = I$。由于$U$有逆，$U^* = U^{-1}$，且$U$是酉算子。
:::

::: lean prop:gelf-square-root
:::

这是@thm:spec-polar的极分解$T = U |T|$，现在针对算子而言。如果$T$没有逆，则$U$未必是酉算子：例如$\ell^2$（按第3章的做法从1开始编号）上的右移算子$S$，由@prop:bop-shift-isometry可知$S^* S = I$，所以$|S| = I$且$U = S$。

::: example ex:gelf-matrix-root (用函数演算求平方根)
设$T$为实对称矩阵，其行向量为$(5, 2)$和$(2, 2)$。它的特征值是$6$和$1$，对应的单位特征向量为$\frac{1}{\sqrt5}(2, 1)$和$\frac{1}{\sqrt5}(1, -2)$。所以$\sigma(T) = \{1, 6\}$，且$f(T) = f(6) P_1 + f(1) P_2$，其中投影为$P_1 = \frac15 \begin{pmatrix} 4 & 2 \\ 2 & 1 \end{pmatrix}$和$P_2 = \frac15 \begin{pmatrix} 1 & -2 \\ -2 & 4 \end{pmatrix}$。取$f(t) = \sqrt{t}$，则
$$ \sqrt{T} = \frac15 \begin{pmatrix} 4 \sqrt6 + 1 & 2 \sqrt6 - 2 \\ 2 \sqrt6 - 2 & \sqrt6 + 4 \end{pmatrix} \approx \begin{pmatrix} 2.1596 & 0.5798 \\ 0.5798 & 1.2899 \end{pmatrix} . $$
:::

@fig:gelf-functional-calculus展示了例子。矩阵$T$和$\sqrt{T}$具有相同的特征向量，矩阵$\sqrt{T}$的特征值是$\sqrt{t}$在$\sigma(T)$上的取值。

::: figure fig:gelf-functional-calculus {fig=n7-gelf-functional-calculus width=0.95}
左图：$\sqrt{t}$的图像，横轴上标出@ex:gelf-matrix-root的矩阵$T$的谱$\{1, 6\}$，上方标出函数值$1$和$\sqrt6$。右图：单位圆，以及它在$T$和$\sqrt{T}$下的像。这两个像都是椭圆，长轴方向相同，沿$T$的特征向量方向。
:::

对于一个正对称的$2 \times 2$矩阵，@ex:gelf-matrix-root的步骤是一种算法。

::: algorithm alg:gelf-sqrt (正$2 \times 2$矩阵的平方根)
1. 给定实对称矩阵$T$，其行向量为$(p, b)$和$(b, q)$
2. 计算特征值$\lambda_{1, 2} = \frac{p + q}{2} \pm \sqrt{(p - q)^2/4 + b^2}$；若$\lambda_2 < 0$，则报告$T$不是正算子
3. 计算$\lambda_1$对应的单位特征向量$v = (\cos \theta, \sin \theta)$，其中$\theta = \frac12 \operatorname{atan2}(2 b, p - q)$
4. 返回 $\sqrt{\lambda_1} \, v v^{T} + \sqrt{\lambda_2} \, (I - v v^{T})$
:::

```go file=examples/N7/gelfand/gelfand.go region=sqrt
p, q, b := t[0][0], t[1][1], t[0][1]
m, d := (p+q)/2, math.Hypot((p-q)/2, b)
l1, l2 := m+d, m-d
if l2 < 0 {
    return Mat2{}, ErrNotPositive
}
// a unit eigenvector (c, s) for l1
theta := 0.5 * math.Atan2(2*b, p-q)
c, s := math.Cos(theta), math.Sin(theta)
f1, f2 := math.Sqrt(l1), math.Sqrt(l2)
// f(T) = f(l1) P1 + f(l2) P2 with P1 = v v^T and P2 = I - P1
return Mat2{
    {f1*c*c + f2*s*s, (f1 - f2) * c * s},
    {(f1 - f2) * c * s, f1*s*s + f2*c*c},
}, nil
```

该程序包还按迭代$X \mapsto \frac12 (X + X^{-1} T)$，从$X = I$出发计算$\sqrt{T}$。迭代$8$步后，对于@ex:gelf-matrix-root中的矩阵，两个结果与精确元素之差都在$10^{-14}$以内。

## 谱定理

对于矩阵，$f(T) = \sum_j f(\lambda_j) P_j$只用到$f$在谱上的取值和投影$P_j$。对于算子，例如$L^2[0, 1]$上的乘法算子$M$，谱$[0, 1]$中没有特征值，求和就变成了积分。谱定理将有界自伴算子写成$T = \int_{\sigma(T)} \lambda \, dE(\lambda)$的形式，其中$E$是$\sigma(T)$的博雷尔集上的测度，取值为正交投影。它把$f(T)$推广到有界博雷尔函数$f$。N12证明了这一结果，以及无界自伴算子的相应定理。

::: check chk:gelf-functional-calculus
1. 对于@ex:gelf-matrix-root中的矩阵$T$，求$f(t) = 1/t$对应的$f(T)$，并验证它就是$T^{-1}$。
2. 设$T$是正常算子，且$\sigma(T) \subseteq \mathbb{R}$。利用@thm:gelf-functional-calculus证明$T$是自伴的。
3. 对于$\ell^2$上的左移算子$S^*$，求@prop:gelf-square-root第2部分中的$|T|$和$U$。
:::
