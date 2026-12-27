---
title: 练习
---

::: exercise exr:mnct-pentagon-sets {level=1}
设$X$、$Y$、$Z$和$T$是集合。沿集合乘积的五边形的两条路径追踪元素$(((x, y), z), t)$，再沿三角形的两边追踪元素$((x, \ast), y)$。
:::

::: exercise exr:mnct-rho-unit {level=1}
证明单子范畴的每个对象$A$都满足$\rho_{A \otimes I} = \rho_A \otimes 1_I$和$\lambda_{I \otimes A} = 1_I \otimes \lambda_A$。你需要哪一条公理？
:::

::: exercise exr:mnct-end-unit {level=1}
求具有乘积 $X \times Y$ 的集合、具有不相交并的集合、$K$-空间以及 $G$-分级空间的 $\operatorname{End}(I)$。若 $K$ 有 $q$ 个元素，每种情况下它有多少个元素？
:::

::: exercise exr:mnct-power-set {level=1}
设$P(X)$为$X$的子集族，其中$\varphi(S, T) = S \times T$和$\varphi_0(\ast) = \{\ast\}$如@ex:mnct-functors所述。

1. 对元素验证@eq:mnct-lax-assoc和@eq:mnct-lax-unit。
2. 证明：无论怎样选择$\varphi$和$\varphi_0$，$P$都不是强单态函子。
3. 对$M \subseteq X \times Y$，令$\psi(M) = (p(M), q(M))$，其中$p$和$q$分别是到$X$和$Y$的投影。计算$\psi(\varphi(S, T))$。注意空集的情形。
:::

::: exercise exr:mnct-topological-group {level=2}
供学过G1的读者。设$G$是拓扑群，单位元为$e$。基本群$\pi_1(G, e)$的乘积$[f] \cdot [g] = [f * g]$定义为：先走闭路$f$，再走闭路$g$。设$[f] \star [g]$是闭路$t \mapsto f(t) g(t)$的同伦类。

1. 证明乘积$\star$是良定义的，并且两种乘积都以常值闭路所在的类为单位元。
2. 由@thm:mnct-eckmann-hilton推出$\pi_1(G, e)$是交换的，并且$f * g$同伦于$t \mapsto f(t) g(t)$。
3. 在定义$G$的乘积时，你用到了群的哪些性质？
:::

::: exercise exr:mnct-invariants {level=2}
对$G$的一个表示$V$，设$V^G$是所有满足$gv = v$（对一切$g \in G$）的向量$v$组成的空间。证明$V \mapsto V^G$是从$\operatorname{Rep}_K(G)$到$\mathsf{Vect}_K$的松弛单态函子，并且每个映射$\varphi_{V, W} \colon V^G \otimes W^G \to (V \otimes W)^G$都是单射。设$V$和$W$的维数都是$1$，对应的同态为$\chi, \psi \colon G \to K^\times$。问$\varphi_{V, W}$何时是同构？
:::

::: exercise exr:mnct-graded-characters {level=2}
取$\mathsf{Vect}_K(G)$的恒等函子，以恒等映射作为单态结构。证明：它到自身的单态自然变换对应于同态$\chi \colon G \to K^\times$。对于$G = \mathbb{Z}/2$，共有多少个？
:::

::: exercise exr:mnct-one-object {level=2}
幺半群$M$给出一个单对象范畴，对象为$\ast$，态射为$M$中的元素，复合为$M$的乘积。

1. 证明：这个范畴具有单态结构，当且仅当$M$是交换的。
2. 设$M$是交换的，并令$\otimes$为$M$在态射上的乘积。证明$\alpha = 1$和$\lambda = \rho$，并且$M$中每个可逆元素都可以作为这个$\lambda$。
:::

::: exercise exr:mnct-equivalence-compose {level=2}
证明：两个单态等价的复合仍是单态等价。由此可知，“单态等价”是单态范畴上的等价关系。
:::

::: exercise exr:mnct-identity-endomorphisms {level=3}
1. 求以下几类情形下，恒等函子$\mathsf{Mod}_R$到自身的自然变换：$R = \mathbb{Z}$；环$M_n(K)$；群代数$K[S_3]$。
2. 证明：对于有限阿贝尔群范畴，它们对应于这样的族$(c_n)_{n \ge 1}$：其中$c_n \in \mathbb{Z}/n$，且对每个整除$n$的$m$，$c_n$被$\mathbb{Z}/n \to \mathbb{Z}/m$映为$c_m$。找出一个不是整数乘法的例子。
:::

::: exercise exr:mnct-normalize {level=3}
设$\omega \colon G^3 \to K^\times$是一个3-上循环。

1. 证明每个上边界都是3-上循环。
2. 证明$\omega(1, 1, 1) = 1$。
3. 找出映射$\beta \colon G^2 \to K^\times$，使得$\omega \cdot \partial \beta$是正规化的。提示：$\omega(a, 1, b) = \omega(a, 1, 1) \, \omega(1, 1, b)$。
:::

::: exercise exr:mnct-z3 {level=3}
设$n \ge 2$。对$0 \le b, c < n$，若$b + c \ge n$则令$\kappa(b, c) = 1$，否则令$0$。这就是把$b$和$c$模$n$相加时的进位。对$\zeta \in K$，其中$\zeta^n = 1$，令
$$ \omega_\zeta(a, b, c) = \zeta^{a \kappa(b, c)} \qquad (0 \le a, b, c < n) . $$ {#eq:mnct-cyclic}

1. 证明$\omega_\zeta$是$\mathbb{Z}/n$的正规化3-上循环。提示：$\kappa(b, c) = (b + c - [b + c])/n$，其中$[x]$是$x$除以$n$的余数。
2. 设$\omega$是$\mathbb{Z}/n$上的3-上循环，令$N(\omega) = \prod_{j = 0}^{n - 1} \omega(1, j, 1)$。证明：对每个$\beta$，有$N(\partial \beta) = 1$；并且$N(\omega_\zeta) = \zeta$。
3. 设$n = 3$、$K = \mathbb{C}$和$\zeta, \xi \in \{1, e^{2 \pi i/3}, e^{4 \pi i/3}\}$。证明：恒等函子仅在$\zeta = \xi$时才能扩充为强单态函子$\mathsf{Vect}_{\mathbb{C}}(\mathbb{Z}/3, \omega_\zeta) \to \mathsf{Vect}_{\mathbb{C}}(\mathbb{Z}/3, \omega_\xi)$。
:::

::: exercise exr:mnct-cyclic-classes {level=4 source=etingof2015}
若两个3-上循环的商是上边界，则称它们属于同一类。证明：当$n \ge 2$时，循环群$\mathbb{Z}/n$取值于$\mathbb{C}^\times$的3-上循环恰好有$n$个类。提示：对一个上循环$\omega$，令$F(a) = \prod_{j} \omega(a, j, 1)$，再把方程@eq:mnct-cocycle对$(a, b, j, 1)$中的所有$j$相乘。
:::

::: exercise exr:mnct-compute-z4 {level=2 compute=true}
对$G = \mathbb{Z}/4$使用软件包`cocycle`。函数`Carry(4, k)`给出$\zeta = i^k$对应的上循环@eq:mnct-cyclic，而`Invariant`计算$N(\omega)$的指数。

1. 对$k = 0, 1, 2, 3$检查五边形恒等式，并计算`Invariant`。每项检查包含$256$个方程。
2. 将`Carry(4, 1)`在$(1, 1, 1)$处的值乘以因子$i$。现在有多少个$256$方程不成立？
:::

::: exercise exr:mnct-lean-units {level=2 lean=true}
在 Mathlib 中，`λ_ X`和`ρ_ X`是对象`X`的单位映射，`𝟙_ C`是单位对象，`f ▷ X`和`X ◁ f`分别是$f \otimes 1_X$和$1_X \otimes f$。在 Lean 中证明@eq:mnct-kelly-unit，不使用引理`unitors_equal`。

```lean
import Mathlib.CategoryTheory.Monoidal.Category
open CategoryTheory MonoidalCategory

example {C : Type*} [Category C] [MonoidalCategory C] :
    (λ_ (𝟙_ C)).hom = (ρ_ (𝟙_ C)).hom := by
  sorry
```
:::

## 讨论

- *教一教。* 向朋友解释：为什么五边形要用四个因子，而不是三个。使用向量空间上的映射$-\alpha$，让朋友数一数符号。
- 有本书对集合写成$(A \times B) \times C = A \times (B \times C)$，并说“在通常的等同意义下”。如果把本章所有同构都当作相等来读，哪些命题会失效？
- 项目：选一个阶为$4$或$6$的群，编写程序，列出它取值于$\pm 1$的正规化3-上循环。找出其中哪些相差一个上边界。
