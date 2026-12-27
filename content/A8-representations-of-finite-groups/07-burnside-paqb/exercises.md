---
title: 练习
---

::: exercise exr:bpq-golden {level=1}
证明$(1 + \sqrt 5)/2$是一个代数整数，而$\frac12$和$(1 + \sqrt 5)/4$不是。
:::

::: exercise exr:bpq-order-15 {level=1}
用度数说明阶为$15$的群有$15$个线性特征标，因此它是阿贝尔群。
:::

::: exercise exr:bpq-order-8 {level=1}
求一个阶为$8$、非交换且具有@cor:bpq-order-p2的群的所有不可约特征的度，并与第四章中的$D_4$和$Q_8$表进行比较。
:::

::: exercise exr:bpq-determinant {level=2}
证明@prop:bpq-module-criterion的第3部分蕴含第1部分，无需借助$\mathbb{Z}$中的模论理论。设$m_1, \dots, m_r$生成$M$，将$\alpha m_i = \sum_j a_{ij}m_j$表示为$a_{ij} \in \mathbb{Z}$，并使用$\alpha I - A$的行列式。
:::

::: exercise exr:bpq-rational-root {level=2}
直接证明@prop:bpq-rational的第2部分。将有理根写成最简形式$a/b$，并将方程乘以$b^n$。
:::

::: exercise exr:bpq-order-p3 {level=2}
设$G$是一个阶为$p^3$的非交换群。证明$|Z(G)| = p$。再证明：对每个$\chi \in \operatorname{Irr}(G)$，都有$\chi(1)^2 \le [G : Z(G)]$；并用@cor:bpq-center-degree给出第二种证明，说明每个度都是$1$或$p$。
:::

::: exercise exr:bpq-mobius {level=2}
证明：@prop:bpq-primitive-sums的$r_n(1)$在$p^2 \mid n$（其中$p$是素数）时等于$0$，在$n$是$r$个不同素数的乘积时等于$(-1)^r$。先证明：当$\gcd(a, b) = 1$时，$r_{ab}(1) = r_a(1)r_b(1)$。
:::

::: exercise exr:bpq-pq {level=2}
设 $p < q$ 为素数，且 $p \nmid q - 1$ 成立。用特征证明：每个阶为 $pq$ 的群是阿贝尔群，因而也是循环群。
:::

::: exercise exr:bpq-half-sums {level=2}
设$\varepsilon$和$\eta$是$n$次单位根。证明：$(\varepsilon + \eta)/2$是代数整数当且仅当$\eta = \pm\varepsilon$。把它写成$\eta\beta$，其中$\beta = (1 + \xi)/2$，并证明$\beta$的每个共轭都在$\mathbb{Z}[\beta]$中。
:::

::: exercise exr:bpq-frobenius-count {level=2}
设$G$是一个弗罗贝尼乌斯群，补群为$H$，核为$N$。证明：除$1$外，$H$中的任何元素都不与$N$中除$1$外的任何元素交换。由此推出$|H|$整除$|N| - 1$，并在$S_3$、$A_4$和$F_{20}$中验证这一点。
:::

::: exercise exr:bpq-compute {level=2 compute=true}
用包`examples/A8/algint`计算$S_5$和$\mathrm{GL}_2(\mathbb{F}_3)$的中心特征，列出它们表中@thm:bpq-class-lemma适用的单元格，但去掉$1$所在的类以及线性特征。验证：$S_5$的$5$-循环类和在度为$6$的表示中作用为$4$。
:::

::: exercise exr:bpq-lean {level=2 lean=true}
Mathlib 证明了@prop:bpq-character-values等于`Representation.isIntegral_character`，且@thm:bpq-ring等于`IsIntegral.add`和`IsIntegral.mul`。证明$\chi(g)\chi(h) + \chi(gh)$是一个代数整数。

```lean
import Mathlib.RepresentationTheory.Character

example {k G V : Type*} [Field k] [Group G] [Finite G] [AddCommGroup V] [Module k V]
    [FiniteDimensional k V] (ρ : Representation k G V) (g h : G) :
    IsIntegral ℤ (ρ.character g * ρ.character h + ρ.character (g * h)) := by
  sorry
```
:::

::: lean exr:bpq-lean
:::

::: exercise exr:bpq-kronecker {level=3}
设$\alpha = c(\zeta)$，其中$c \in \mathbb{Q}[x]$，$\zeta = e^{2\pi i/n}$，且$\alpha \ne 0$。假设每个$c(\zeta^j)$（其中$j$与$n$互素）都是绝对值至多为$1$的代数整数。证明$\alpha$是单位根。对$m \ge 1$使用多项式$\prod_j (x - c(\zeta^j)^m)$。
:::

::: exercise exr:bpq-class-center {level=3}
设$\chi \in \operatorname{Irr}(G)$，核为$K$，并设$C$是一个共轭类，满足$\gcd(|C|, \chi(1)) = 1$，且对$g \in C$中的【g】有$\chi(g) \ne 0$。证明$gK$在$G/K$的中心。由此推出：在非阿贝尔单群中，只要$\chi \ne 1$、$g \ne 1$和$\gcd(|C|, \chi(1)) = 1$成立，就有$\chi(g) = 0$。在$A_5$的表中验证这一点。
:::

::: exercise exr:bpq-minimal-normal {level=3}
设$G$的阶为$p^aq^b$，并设$N$是$G$的一个极小正规子群。证明$N$是阿贝尔群，$N$是$p$-群或$q$-群，且$N$中除$1$外每个元素的阶都是素数。
:::

::: exercise exr:bpq-frobenius-abelian {level=3}
设$G$是一个弗罗贝尼乌斯群，补群$H$为阿贝尔群，核为$N$。证明@thm:bpq-frobenius-kernel的每个$\theta_\psi$都是线性的，映射$\psi \mapsto \theta_\psi$保持乘法，且$G/N \cong H$。求$F_{20}$的四个$\theta_\psi$。
:::

::: exercise exr:bpq-tate {level=4 source=serre1977}
证明@cor:bpq-center-degree。设$\rho$的特征为$\chi$，度为$d$，并设$Z = Z(G)$。对$m \ge 1$，令$G^m$通过$\rho(g_1) \otimes \dots \otimes \rho(g_m)$作用在$V^{\otimes m}$上。证明这个表示是不可约的，且$(z_1, \dots, z_m) \in Z^m$中满足$z_1 \cdots z_m = 1$的子群作用为恒等变换；由此推出：对每个$m$，$d^m$整除$[G : Z]^m|Z|$。
:::

::: exercise exr:bpq-matsuyama {level=4 source=matsuyama1973}
本题开始给出@thm:bpq-burnside的一个不用特征的证明，参考[@goldschmidt1970]和[@matsuyama1973]。设$G$是阶为$p^aq^b$的不可解群，且阶最小。

1. 证明$G$的每个真子群都可解，并且$G$是单群、非阿贝尔，且$a, b \ge 1$。
2. 设$P$是 Sylow $p$-子群，$Q$是 Sylow $q$-子群。证明作为集合有$G = PQ$。
3. 设$g \in Z(Q)$，其中$g \ne 1$，并设【g】属于类$C$。证明$|C| = p^k$，其中$k \ge 1$；并证明$P$通过共轭传递地作用在$C$上。
4. 证明$G$由$xgx^{-1}$（其中$x \in P$）的共轭生成，且$C_G(g)$是包含$Q$的真可解子群。

这些论文随后表明，这样的群不可能存在。
:::
