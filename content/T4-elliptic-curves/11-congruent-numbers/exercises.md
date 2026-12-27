---
title: 练习
---

::: exercise exr:cnum-area-six {level=1}
点 $(12, 36)$位于 $E_6 : y^2 = x^3 - 36x$上。通过 @eq:cnum-to-triangle求其三元组，并验证该三元组构成面积为 6 的三角形。然后通过 @eq:cnum-to-point将三元组映射回原点。
:::

::: exercise exr:cnum-four {level=1}
4 是一个同余数吗？用两种方法回答：通过缩放一个三角形，以及通过 $E_4$ 和 $E_1$ 之间的同构。
:::

::: exercise exr:cnum-tunnell-one {level=1}
计算兰兰的计数$A(1)$和$B(1)$，以及$C(1)$和$D(1)$，手动完成。它们对数字1和2说明了什么？
:::

::: exercise exr:cnum-lean {level=1 lean=true}
在Lean中证明$(-3, 9)$位于$y^2 = x^3 - 36x$上。首先在$\mathbb{Q}$中通过`norm_num`证明恒等式$9^2 = (-3)^3 - 36 \cdot (-3)$。然后定义`E6 : WeierstrassCurve ℚ := ⟨0, 0, 0, -36, 0⟩`，并利用`WeierstrassCurve.Affine.equation_iff`和`norm_num`证明`E6.toAffine.Equation (-3) 9`。
:::

::: exercise exr:cnum-thirty-four {level=1}
验证$(-2, 48)$位于$E_{34}$上。求它所给出的面积为34的三角形，检验该三角形的面积及其斜边。
:::

::: exercise exr:cnum-area-seven {level=2}
点$(25, 120)$位于$E_7$上。求它的三角形，并与@fig:cnum-opening比较。然后求三元组$(35/12, 24/5, 337/60)$的点，其边按此顺序排列，并与@sec:cnum-torsion中@alg:cnum-search的输出结果比较。
:::

::: exercise exr:cnum-counts-five-eleven {level=2}
手算求出$A(5)$、$B(5)$、$A(11)$和$B(11)$，列出解。判断@thm:cnum-tunnell对5和11的说法。
:::

::: exercise exr:cnum-progression {level=2}
证明：$n$ 是同余数，当且仅当存在有理数 $r$，使得 $r^2 - n$、$r^2$ 和 $r^2 + n$ 都是有理数的平方。并用它找出公差为 6 的三个平方数，以及公差为 7 的三个平方数。
:::

::: exercise exr:cnum-torsion-five {level=2}
(a) 列出 $\tilde{E}_5(\mathbb{F}_3)$ 的点，不用 Dirichlet 定理，由 @thm:tors-reduction-injective 推出 $E_5(\mathbb{Q})_{\mathrm{tors}}$。(b) 推出 $P = (-4, 6)$ 的阶为无穷。(c) 计算 $2P$ 及其给出的三角形，并验证面积为 5。
:::

::: exercise exr:cnum-twist-five {level=2}
列举$E_n$在$\mathbb{F}_5$上的点，对于$n = 1, 2, 3, 4$。用$5 = 1^2 + 2^2$与@eq:cnum-twist-count比较。
:::

::: exercise exr:cnum-scaling {level=2}
设$k \geq 1$为一个整数。证明从$E_n$到$E_{nk^2}$的同构$(x, y) \mapsto (k^2x, k^3y)$将三元组$(a, b, c) \in \mathcal{T}_n$的点映射到$(ka, kb, kc) \in \mathcal{T}_{nk^2}$的点。在$(3, 4, 5)$与$k = 2$上验证之。
:::

::: exercise exr:cnum-compute {level=2 compute=true}
(a) 用 `examples/T4/congruent` 中的 `Counts`，列出使 @thm:cnum-tunnell 的准则不成立的平方自由（即不含平方因子的）$n < 1000$，并按模 8 的剩余类计数。(b) 用第 5 章的 2-下降核对 $n \leq 50$ 的结果：哪些 $n$ 的 Selmer 秩为 $s = 0$？哪个数虽然满足 $s > 0$，却不满足该准则？(c) 对哪些满足 $n \equiv 1, 2, 3 \pmod 8$ 的 $n < 1000$，该准则成立？
:::

::: exercise exr:cnum-triangles-points-proof {level=3}
本习题利用圆（@prop:dio-rational-circle）上的有理点，给出 @thm:cnum-triangles-points 的第二个证明。设 $(a, b, c) \in \mathcal{T}_n$，并令 $t = (c - a)/b$。(a) 证明 $a/c = (1 - t^2)/(1 + t^2)$ 和 $b/c = 2t/(1 + t^2)$，即圆上参数为 $t$ 的点。(b) 用 $t$ 和 $c$ 表示 $ab = 2n$，并推出 $x = n/t$ 和 $y = n^2(1 + t^2)/(t^2c)$ 满足 $y^2 = x^3 - n^2x$。(c) 证明这就是 @eq:cnum-to-point 的点。(d) 逆推各步，求出逆映射。
:::

::: exercise exr:cnum-torsion-proof {level=3}
本题通过马祖尔定理（@thm:tors-mazur）给出@thm:cnum-torsion的另一种证明。（a）若$E_n(\mathbb{Q})_{\mathrm{tors}}$的阶大于4，则$E_n$存在一个有理点，其阶为3或4。（b）若点$P$满足$2P = (n, 0)$，则有$x^2 - 2nx - n^2 = 0$，且$2P = (0, 0)$与$2P = (-n, 0)$不可能成立。（c）利用除法多项式@eq:tors-psi3可证：不存在有理数$x$是阶为3的点的$x$坐标。（d）得出结论。
:::

::: exercise exr:cnum-twist-count-proof {level=3}
本习题不用特征和，给出 @prop:cnum-twist-count 的第二个证明。设 $p$ 为奇素数，且 $p \nmid n$，令 $f(x) = x^3 - x$。(a) 若 $n \equiv m^2 \pmod p$，证明 $E_n$ 和 $E_1$ 在 $\mathbb{F}_p$ 上同构。(b) 若 $n$ 不是模 $p$ 的平方数，证明对每个 $x \in \mathbb{F}_p$，方程 $y^2 = f(x)$ 和 $ny^2 = f(x)$ 共有 2 个解。(c) 在情形 (b) 中推出 $\#E_1(\mathbb{F}_p) + \#E_n(\mathbb{F}_p) = 2p + 2$，并完成结论。
:::

::: exercise exr:cnum-congruent-rank-proof {level=3}
(a) 用 @thm:cnum-torsion 给出第二个证明：同余数 $n$ 给出秩为正的曲线 $E_n$。(b) @sec:cnum-curve 中 @thm:cnum-congruent-rank 的证明假定了 $n$ 平方自由。找出对 $n = 24$ 和三角形 $(6, 8, 10)$ 不成立的步骤，并说明为什么化到平方自由的 $n$ 可以修补这一点。
:::

::: exercise exr:cnum-fermat1670 {level=4 source=fermat1670}
费马在研究丢番图《算术》第六卷第26题时指出，边长为整数的直角三角形的面积永远不会是完全平方数 [@fermat1670]。（a）证明在非零整数解下，方程$X^4 - Y^4 = Z^2$对应于曲线$E_1$上的点$(X^2/Y^2, XZ/Y^3)$。（b）通过@eq:cnum-to-point和@thm:cnum-triangles-points说明面积为1的三角形会给出这样的解。（c）阅读该笔记（如有需要可参考翻译），指出其中哪一步骤与第11.2节中点$E_1$的二分操作相对应。
:::

::: exercise exr:cnum-tunnell1983 {level=4 source=tunnell1983}
塔内尔的证明使用了两个权为 $3/2$ [@tunnell1983] 的模形式。其中一个就是乘积
$$ g = q \prod_{k \geq 1} (1 - q^{8k})(1 - q^{16k}) \sum_{m \in \mathbb{Z}} q^{2m^2} = \sum_{n \geq 1} g_n q^n . $$
(a) 用乘积对奇 $n < 40$ 计算 $g_n$，并验证 $A(n) - 2B(n) = -2g_n$。(b) 把 $q^{2m^2}$ 换成 $q^{4m^2}$，对奇 $n$ 找出与 $C(n) - 2D(n)$ 的关系。(c) 阅读 Tunnell 主定理的陈述，并把它的各部分与 @thm:cnum-tunnell 的各部分对应起来。
:::

## 谈谈它

1. 为什么@eq:cnum-to-point的映射需要$c \neq a$？为何对于$\mathcal{T}_n$的三元组而言，这永远不会失败？
2. @prop:cnum-tunnell-table证明了50以内的列表而无需任何猜想。当一个较大的$n$通过该准则时，证明的哪一部分变得困难，以及原因是什么？
3. 教它：用@fig:cnum-ellipsoid说明塔内尔计数是有限的，并解释计算机如何找到这些计数。
4. 项目：在$E_{53}$或$E_{79}$上找一个点。以更大的上界搜索@alg:cnum-search，或者在写成四次曲线的曲线$ny^2 = x^3 - x$上进行搜索，是两种起始方法。
