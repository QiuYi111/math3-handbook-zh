---
title: 练习
---

::: exercise exr:pdual-torus-form {level=1}
设$\alpha$、$\beta$为$H^1(T)$在@prop:cup-surfaces中的基，因此$Q_T$的矩阵为$\left( \begin{smallmatrix} 0 & 1 \\ -1 & 0 \end{smallmatrix} \right)$。计算$Q_T(2 \alpha + \beta, \alpha + \beta)$和$Q_T(\alpha + \beta, \alpha + \beta)$。求$Q_T$在基$\alpha + \beta$、$\beta$下的矩阵，并验证其行列式为$1$。
:::

::: exercise exr:pdual-three-manifold {level=1}
设$M$为一个可定向的闭连通$3$维流形。假设$H_1(M) \cong \mathbb{Z}^2$。求出所有$k$对应的$H_k(M)$和$H^k(M)$。再在$H_1(M) \cong \mathbb{Z}^2 \oplus \mathbb{Z}/3$时做同样的计算。
:::

::: exercise exr:pdual-cpn-betti {level=1}
由@prop:cell-cpn写出$\mathbb{C}P^2$和$\mathbb{C}P^3$的贝蒂数，并检验@cor:pdual-betti-symmetry的对称性。计算所有$n$对应的$\chi(\mathbb{C}P^n)$。
:::

::: exercise exr:pdual-lean-det {level=1 lean=true}
在Lean中证明环面的交积形式的矩阵行列式为$1$。使用`Matrix.det_fin_two_of`。

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic
import Mathlib.Tactic

example : Matrix.det !![(0 : ℤ), 1; -1, 0] = 1 := by
  sorry
```
:::

::: exercise exr:pdual-rp2 {level=2}
利用$H_\bullet(\mathbb{R}P^2) = \mathbb{Z}, \mathbb{Z}/2, 0$和@prop:coh-rpn证明$H^k(\mathbb{R}P^2) \not\cong H_{2-k}(\mathbb{R}P^2)$对$k = 0$及对$k = 2$成立。然后计算系数在$\mathbb{Z}/2$下的群，并检查每个次数中的@thm:pdual-closed。
:::

::: exercise exr:pdual-odd-euler {level=2}
计算$\chi$在$\mathbb{R}P^3$、$L(m, r)$透镜空间以及$T^3$$3$-环面上的值，后者具有由$1$、$3$、$3$和$1$胞腔构成的 CW 结构。然后给出一个$4$维闭流形满足$\chi \ne 0$，以及一个满足$\chi = 0$的闭流形。为什么@prop:pdual-odd-euler的证明对$n = 4$不成立？
:::

::: exercise exr:pdual-cp2-ring {level=2}
对$n = 2$直接证明@prop:pdual-cpn的结果：说明$x^2$生成$H^4(\mathbb{C}P^2)$。再设$f \colon \mathbb{C}P^2 \to \mathbb{C}P^2$是一个满足$f^* x = d x$的映射。证明$f^* (x^2) = d^2 x^2$，且$f$的度为$d^2$。由此推出不存在度为$-1$的映射$\mathbb{C}P^2 \to \mathbb{C}P^2$。
:::

::: exercise exr:pdual-z2-class {level=2}
取11.1节中$\mathbb{R}P^2$的三角剖分，它有$6$个顶点。证明：其$10$个三角形之和是以$\mathbb{Z}/2$为系数的循环，而不是以任何符号选取下的$\mathbb{Z}$-循环。解释为什么这个和是以$\mathbb{Z}/2$为系数的@thm:pdual-fundamental-class的基本类。对由两个三角形构成的Delta复形表示的克莱因瓶做同样的事。
:::

::: exercise exr:pdual-noncompact {level=2}
设$M$是一个不紧的连通$n$维流形。证明：对每个环$R$都有$H_n(M; R) = 0$，其中当$M$为$R$-定向时，@thm:pdual-duality成立；一般情况下，@lem:pdual-compact成立。然后利用@thm:pdual-duality，对$M = S^1 \times \mathbb{R}$和$M = M_g \setminus \{ x \}$求出$H^k_c(M; \mathbb{Z})$，对开莫比乌斯带求出$H^k_c(M; \mathbb{Z}/2)$。
:::

::: exercise exr:pdual-pairing-compute {level=2 compute=true}
用`examples/G5/duality`中$7$个顶点的环面的函数`DualComplex`、`FundamentalClass`和`Pairing`，以及由它用`ConnectedSum`构造的亏格为$2$和$3$的曲面。对每个曲面，打印对偶复形的胞数，以及$H^1$上配对矩阵及其行列式。检验每个矩阵都是反对称的且行列式为$\pm 1$，$\mathbb{R}P^2$的模$2$矩阵为$(1)$。在第二次求和之前，重新编号顶点，使亏格为$2$的曲面再次有三角形$\{ 0, 1, 3 \}$。
:::

::: exercise exr:pdual-top-homology-proof {level=3}
第11.3节由@lem:pdual-compact推出@thm:pdual-top-homology，并只用两句话处理了第3部分。请详细证明第3部分。先证明：对$k = n$，有$H_k(M \mid x; \mathbb{Z}/2) \cong \mathbb{Z}/2$；否则为$0$；并且每个流形恰有一个$\mathbb{Z}/2$-定向。然后用$\mathbb{Z}/2$代替$\mathbb{Z}$重新推导@lem:pdual-compact的证明，并指出哪一步用到了定向。
:::

::: exercise exr:pdual-cap-cup-proof {level=3}
在链的层面证明@prop:pdual-cap-cup。证明对任意相应维数的奇异单纯形$\sigma$，有$f_\# (f^\# \varphi \frown \sigma) = \varphi \frown f_\# \sigma$、$\psi(\varphi \frown \sigma) = (\varphi \smile \psi)(\sigma)$和$(\varphi \smile \psi) \frown \sigma = \psi \frown (\varphi \frown \sigma)$。
:::

::: exercise exr:pdual-duality-rn {level=3}
对$M = \mathbb{R}^n$以及每个凸开集$U \subseteq \mathbb{R}^n$直接证明@thm:pdual-duality。使用由闭球或紧凸集组成的共终族@lem:pdual-convex和@eq:pdual-cap-top。当$U$的定向反转时，$R$的哪个元素会出现？
:::

::: exercise exr:pdual-cp2-sum {level=3}
对可定向的闭连通$4$维流形$M$和$N$，证明$H^2(M \# N) \cong H^2(M) \oplus H^2(N)$，且$Q_{M \# N}$是$Q_M$和$Q_N$的正交和。利用将两个部分沿胶合球面压扁的映射$M \# N \to M \vee N$和@prop:cup-wedge。再用@thm:cup-kunneth证明$Q_{S^2 \times S^2}$的矩阵为$\left( \begin{smallmatrix} 0 & 1 \\ 1 & 0 \end{smallmatrix} \right)$。证明$\mathbb{C}P^2 \# \mathbb{C}P^2$和$S^2 \times S^2$没有相同的同伦型。对$S^2 \times S^2$和$\mathbb{C}P^2 \# \overline{\mathbb{C}P^2}$做同样的事；其中横线表示反转定向，二者有相同的符号差。
:::

::: exercise exr:pdual-degree-one {level=3}
设$f \colon M \to N$是$n$维可定向的闭连通流形之间的映射，且满足$f_* [M] = [N]$。证明：对每个$a \in H^k(N)$都有$f_*(f^* a \frown [M]) = a \frown [N]$。推出对每个$k$，$f_* \colon H_k(M) \to H_k(N)$是满射，$f^* \colon H^k(N) \to H^k(M)$是单射。证明不存在满足$f_* [S^2] = [T]$的映射$S^2 \to T$。
:::

::: exercise exr:pdual-hc-mv {level=3}
用共终族$S^1 \times [-r, r]$由@def:pdual-compact-supports计算$H^k_c(S^1 \times \mathbb{R}; \mathbb{Z})$。将结果与@exr:pdual-noncompact比较。再证明$H^k_c$在同伦等价下不保持不变，且适当映射（紧集的原像仍为紧集的映射）诱导出$H^k_c$上的映射。
:::

::: exercise exr:pdual-poincare1899b {level=4 source=poincare1899b}
在第一次补充分析中，庞加莱用对偶胞应对了海格尔于1895年提出的关于对偶性的质疑。设$\mathcal{K}$为一个三角剖分的闭定向$n$维流形，其中每个$k$维单纯形的对偶胞是一个维度为$n - k$的胞。证明：对偶胞的胞链复形与$\mathcal{K}$的单纯上同调复形同构，其中度数$k$映射到$n - k$，并带有适当的符号，正如@prop:pdual-dual-surface所示于$n = 2$。由此推得$H_{n-k}(M) \cong H^k(M)$，以及贝蒂数与扭系数的对称性。对于$\mathbb{R}P^2$，哪一个假设失效？而$\mathbb{Z}/2$又保留了什么？
:::

::: exercise exr:pdual-lefschetz1926 {level=4 source=lefschetz1926}
莱夫谢茨将处于一般位置的互补维数的两个循环的交数定义为它们相交各点处符号之和。在环面$\mathbb{R}^2 / \mathbb{Z}^2$上，设$c_1$和$c_2$是过$0$、方向为$(p, q)$和$(r, s)$的两条直线的像，其中$\gcd(p, q) = \gcd(r, s) = 1$和$p s - q r \ne 0$。证明它们恰好交于$|p s - q r|$个点，且符号全都相同。设$a_1$和$a_2$是$H^1(T)$在$a_i \frown [T] = [c_i]$下的类。证明$Q_T(a_1, a_2) = \pm (p s - q r)$，因此交数等于交积形式，只差一个由约定确定的符号。
:::
