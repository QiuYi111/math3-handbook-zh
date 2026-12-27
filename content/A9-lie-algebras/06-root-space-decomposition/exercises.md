---
title: 练习
---

除非题目另作说明，$L$是$\mathbb{C}$上的半单李代数，$H$是极大环面子代数，$\Phi$是根的集合。

::: exercise exr:rtsp-sl3-roots {level=1}
将$\alpha_1 = \varepsilon_1 - \varepsilon_2$和$\alpha_2 = \varepsilon_2 - \varepsilon_3$代入$\mathfrak{sl}_3$。将六个根表示为$\alpha_1$与$\alpha_2$的组合，为每个根给出一个根向量，并求其在$\operatorname{diag}(3, -1, -2)$处的值。
:::

::: exercise exr:rtsp-toral-sl2 {level=1}
1. 证明$\mathfrak{sl}_2(\mathbb{C})$的环面子代数只有$0$，以及形如$\mathbb{C}x$的直线，其中$x \neq 0$半单。
2. $e + h$、$e - f$、$h + e - f$这三条直线中，哪些是环面的？
:::

::: exercise exr:rtsp-a2-strings {level=1}
设$\alpha_1, \alpha_2$是由@exr:rtsp-sl3-roots得出的$\mathfrak{sl}_3$的根。对每个根$\alpha \neq \pm\alpha_2$，求$\alpha_2$沿$\alpha$的根串，并把$r - q$与$\alpha_2(h_\alpha)$比较。
:::

::: exercise exr:rtsp-tensor-dual {level=1}
求$\mathfrak{sl}_3$在$\mathbb{C}^3 \otimes (\mathbb{C}^3)^*$上的对角矩阵的权重及其重数，并与伴随表示的权重进行比较。
:::

::: exercise exr:rtsp-toral-abelian {level=2}
给出@prop:rtsp-toral-abelian的第二个证明。设$x, y$属于一个托尔子代数，且满足$[x, y] = ay$和$a \neq 0$。对$\operatorname{ad} x$与$\operatorname{ad} y$张成的空间应用@cor:nsol-triangular。
:::

::: exercise exr:rtsp-additive {level=2}
给出$L_\alpha V_\mu \subseteq V_{\mu + \alpha}$的另一个证明。证明$x \otimes v \mapsto xv$是$L$-模$L \otimes V \to V$上的同态，并求出$x \otimes v$的权重。
:::

::: exercise exr:rtsp-orthogonality {level=2}
从迹的定义出发，给出@prop:rtsp-orthogonality第一部分$\kappa$的第二个证明。$\operatorname{ad} x \operatorname{ad} y$如何移动$L$的权空间？
:::

::: exercise exr:rtsp-sp4 {level=2}
把$\mathfrak{sp}_4$的一般元素写成含十个参数的$4 \times 4$矩阵。不用@prop:rtsp-classical-roots，直接读出$H$，即八个根及其根空间。
:::

::: exercise exr:rtsp-sln-length {level=2}
对$\mathfrak{sl}_n$的根$\alpha$，数一数满足$\langle\gamma, \alpha\rangle = 2, 1, 0, -1, -2$的根$\gamma$有几个。由此推出$(\alpha, \alpha) = \tfrac1n$，并对照@eq:rtsp-length。
:::

::: exercise exr:rtsp-direct-sum {level=2}
设$L = L_1 \oplus L_2$，其中$L_1$和$L_2$是半单理想。设$H_i$是$L_i$的极大环面子代数，其根集为$\Phi_i$。证明$H = H_1 \oplus H_2$是$L$的极大环面子代数。求$L$的根，并证明来自不同直和项的根互相正交。
:::

::: exercise exr:rtsp-compute {level=2 compute=true}
用 Go 函数`SP`、`SO`和`Roots`打印$\mathfrak{sp}_4$和$\mathfrak{so}_5$的根，以及它们余根的对角元。把输出与@eq:rtsp-classical-coroots比较。
:::

::: exercise exr:rtsp-lean {level=2 lean=true}
在 Lean 中证明：Killing 形式非退化的李代数，其根空间的维数为$1$。使用`LieAlgebra.IsKilling.finrank_rootSpace_eq_one`。

```lean
import Mathlib

open LieAlgebra LieModule

example (K L : Type*) [Field K] [CharZero K] [LieRing L] [LieAlgebra K L]
    [FiniteDimensional K L] [LieAlgebra.IsKilling K L]
    (H : LieSubalgebra K L) [H.IsCartanSubalgebra] [IsTriangularizable K H L]
    (α : Weight K H L) (hα : α.IsNonZero) :
    Module.finrank K (rootSpace H α) = 1 := by
  sorry
```
:::

::: exercise exr:rtsp-dim-one {level=3}
利用迹给出@thm:rtsp-dim-one的第二个证明。考虑由$\mathbb{C}f_\alpha$、$H$以及所有满足$k \geq 1$的$L_{k\alpha}$张成的空间，并以两种方式计算$\operatorname{ad} h_\alpha$在其上的迹。
:::

::: exercise exr:rtsp-string {level=3}
给出@prop:rtsp-string的第二种证明，不使用@cor:sltw-count。设$a \leq i \leq b$是一串整数，使得所有$\beta + i\alpha$都是根，而$\beta + (a - 1)\alpha$、$\beta + (b + 1)\alpha$不是根，计算$\operatorname{ad} h_\alpha$在$L_{\beta + i\alpha}$之和上的迹。
:::

::: exercise exr:rtsp-so-odd {level=3}
设$V = \mathbb{C}^{2n+1}$，带有第6.9节的对称形式$B$。对$v, w \in V$，令$\varphi(v \wedge w)$为算子$u \mapsto B(w, u)v - B(v, u)w$。证明$\varphi$是从$\Lambda^2V$到$\mathfrak{so}_{2n+1}$的$\mathfrak{so}_{2n+1}$-模同构。由$V$的权重推出$\mathfrak{so}_{2n+1}$的根。
:::

::: exercise exr:rtsp-nilpotent-cartan {level=3}
1. 设$L$是$\mathbb{C}$上有限维的幂零李代数，$K \neq L$是其子代数。用@thm:nsol-engel-common证明$N_L(K) \neq K$。
2. 推出$L$是它唯一的卡坦子代数。在$K = \mathbb{C}p$的海森堡代数上验证这一点：哪些元素正规化$K$？
:::

::: exercise exr:rtsp-sln-conjugate {level=4 source=humphreys1972}
设$n \geq 2$，并设$D$为$\mathfrak{sl}_n(\mathbb{C})$中的对角矩阵空间。

1. 设$T$是$\mathfrak{sl}_n$的一个环面子代数。证明存在$g \in \operatorname{SL}_n(\mathbb{C})$使得$gTg^{-1} \subseteq D$。
2. 推出$\mathfrak{sl}_n$的每个极大环面子代数都是$gDg^{-1}$，其中$g \in \operatorname{SL}_n(\mathbb{C})$。
3. 设$K$是$\mathfrak{sl}_n$的一个卡坦子代数。证明$K$对每个$x \in K$都包含$x_s$和$x_n$，而且$x_s$构成一个环面子代数$T$，满足$[T, K] = 0$。
4. 证明$K = T$，并证明$K$是极大环面子代数。考虑$T$在$\mathbb{C}^n$上的权重空间，并利用@exr:rtsp-nilpotent-cartan。
:::

::: exercise exr:rtsp-g2 {level=4 source=killing1888b}
基灵研究了特征方程$\det(t - \operatorname{ad} x) = 0$的根。设$\dim H = 2$，设$\alpha, \beta \in \Phi$满足$\beta(h_\alpha) = -3$和$\alpha(h_\beta) = -1$。

1. 证明这$12$个函数$\pm\alpha$、$\pm\beta$、$\pm(\alpha + \beta)$、$\pm(2\alpha + \beta)$、$\pm(3\alpha + \beta)$、$\pm(3\alpha + 2\beta)$都是根。
2. 求这些向量的长度和夹角，并证明没有别的根。
3. 设$h \in H$，且$a = \alpha(h)$，$b = \beta(h)$。写出$\operatorname{ad} h$的特征多项式，并求$\dim L$。
:::
