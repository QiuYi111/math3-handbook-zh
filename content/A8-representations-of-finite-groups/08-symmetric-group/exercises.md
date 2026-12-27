---
title: 练习
---

::: exercise exr:symr-five-classes {level=1}
把$5$的每个划分写成$S_5$中一个置换的循环类型，并用@prop:symr-centralizer-order给出每个类的大小。哪些类在$A_5$中？
:::

::: exercise exr:symr-z-221 {level=1}
计算 $z_{(2, 2, 1)}$。列出 $(1\ 2)(3\ 4)$ 在 $S_5$ 中的中心化子的元素，并求出其共轭类的大小。
:::

::: exercise exr:symr-dim-m32 {level=1}
证明$\dim M^{(3, 2)} = 10$。通过数固定的 tabloid，在$S_5$的七个类上计算$\xi^{(3, 2)}$。
:::

::: exercise exr:symr-incomparable {level=1}
证明$5$的任意两个划分在支配序下都可比较。求出$6$的所有不可比较的划分对。
:::

::: exercise exr:symr-centralizer-count {level=2}
用另一种方法证明@prop:symr-centralizer-order。把类型为$\lambda$的置换的循环写成长度为$\lambda_1, \lambda_2, \dots$的括号，并以$n!$种方式把$1, \dots, n$填入括号。证明类型为$\lambda$的每个置换恰好由$z_\lambda$种填法得到。
:::

::: exercise exr:symr-transpose-min {level=2}
用另一种方法证明@prop:symr-dominance-transpose。说明$\lambda'_1 + \dots + \lambda'_j = \min_{r \ge 0}\left(rj + \sum_{i > r}\lambda_i\right)$，并利用这个公式比较$\lambda'$和$\mu'$。
:::

::: exercise exr:symr-hook-character {level=2}
证明$\chi^{(2, 1^{n - 2})} = \varepsilon(\pi - 1)$，其中$\pi$是在$n$个点上的置换特征。计算它在一个对换和一个$n$-循环处的值。
:::

::: exercise exr:symr-rational-powers {level=2}
用另一种方法证明@cor:symr-rational。设$\sigma \in S_n$的阶为$m$。证明：对每个与$m$互素的$k$，$\sigma^k$与$\sigma$共轭。对这些$k$取$\chi(\sigma^k)$的平均值，并证明：对每个特征$\chi$，$\chi(\sigma)$都是有理数。
:::

::: exercise exr:symr-sum-z {level=2}
证明$\sum_\lambda 1/z_\lambda = 1$，并且当$n \ge 2$时，证明$\sum_\lambda \varepsilon(\lambda)/z_\lambda = 0$，其中求和遍历$n$的所有划分。这里$\varepsilon(\lambda)$是循环类型为$\lambda$的置换的符号。
:::

::: exercise exr:symr-s4-matrices {level=2}
对$4$的所有划分$\lambda$和$\mu$，通过计数矩阵（@prop:symr-gram）计算$\langle \xi^\lambda, \xi^\mu \rangle$。用@prop:symr-triangular把每个$\xi^\lambda$写成$\chi^\mu$的和。
:::

::: exercise exr:symr-lean-inverse {level=2 lean=true}
Mathlib 把置换$\sigma$的循环类型写作`σ.cycleType`，而`Equiv.Perm.isConj_iff_cycleType_eq`表明：两个置换共轭，当且仅当它们的循环类型相同。用它证明每个置换都与其逆共轭，从而$S_n$的特征都是实值的。

```lean
import Mathlib.GroupTheory.Perm.Cycle.Type

example {n : ℕ} (σ : Equiv.Perm (Fin n)) : IsConj σ σ⁻¹ := by
  sorry
```
:::

::: lean exr:symr-lean-inverse
:::

::: exercise exr:symr-s6-table {level=2 compute=true}
利用@alg:symr-gram-schmidt，由特征$\xi^\lambda$计算$S_6$的特征表。检验：各行是标准正交的，次数依次为$1, 5, 9, 10, 5, 16, 10, 5, 9, 5, 1$，且只有$\chi^{(3, 2, 1)}$在所有奇置换处取零。
:::

::: exercise exr:symr-row-column-sort {level=3}
用另一种方法证明@lem:symr-row-column的第1部分。按$t$的行$i = 1, 2, \dots$逐步进行：对每一步$i$，把$t$的前$i$行中的数字移入新填充的前$i$行，使$s$中的数字在每一列内移动。
:::

::: exercise exr:symr-unique-orbits {level=3}
不用Mackey公式证明@thm:symr-unique-common的第3部分。利用互反性写出$\langle \xi^\lambda, \varepsilon\xi^{\lambda'} \rangle = \langle \operatorname{Res}_{S_{\lambda'}}\xi^\lambda, \varepsilon \rangle$。然后证明：在$S_{\lambda'}$作用于表板的一个轨道之置换特征中，$\varepsilon$出现当且仅当该轨道的稳定子为$1$，并找出唯一的这样的轨道。
:::

::: exercise exr:symr-split-direct {level=3}
不用Clifford理论证明@prop:symr-alternating-split的第1部分和第2部分。证明$\langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_{A_n} = 1 + \langle \chi, \varepsilon\chi \rangle$。当$\chi = \varepsilon\chi$时，写出$\operatorname{Res}\chi = \theta_1 + \theta_2$，并证明用$(1\ 2)$共轭会交换$\theta_1$和$\theta_2$。
:::

::: exercise exr:symr-s5-gram-schmidt {level=3}
用Gram-Schmidt过程，由特征$\xi^\lambda$以及@sec:symr-tables中求得的行，计算$S_5$的特征表的行$\chi^{(2, 2, 1)}$、$\chi^{(2, 1^3)}$和$\chi^{(1^5)}$。用@prop:symr-conjugate检验结果。
:::

::: exercise exr:symr-frobenius-formula {level=4 source=frobenius1900}
设$\alpha = (\alpha_1, \dots, \alpha_k)$是和为$n$的整数列表。当$\alpha_i \ge 0$排序后得到划分$\mu$时，令$\xi^\alpha = \xi^\mu$；当存在$\alpha_i < 0$时，令$\xi^\alpha = 0$。设$\lambda$有$k$个部分，并令$\delta = (k - 1, k - 2, \dots, 0)$。

1. 证明：在循环类型为$\rho$的置换处，$\xi^\alpha$是$\prod_j (x_1^{\rho_j} + \dots + x_k^{\rho_j})$中$x_1^{\alpha_1} \cdots x_k^{\alpha_k}$的系数。
2. 令$\omega_\lambda = \sum_{w \in S_k}\varepsilon(w)\,\xi^{\lambda + \delta - w(\delta)}$，其中$w(\delta)_i = \delta_{w(i)}$。证明每个$w \ne 1$项都含有一个严格支配$\lambda$的划分。由此推出$\omega_\lambda = \chi^\lambda + \sum_{\mu \triangleright \lambda} c_\mu\chi^\mu$，其中$c_\mu$是整数。
3. 验证$\omega_\lambda = \chi^\lambda$对$4$的所有划分都成立。Frobenius证明了$\omega_\lambda = \chi^\lambda$在一般情况下成立。
:::

::: exercise exr:symr-column-sums {level=4 source=young1901}
对于填充$t$的$(2, 2)$，令$e_t = \sum_q \varepsilon(q)\{qt\}$在$M^{(2, 2)}$中，求和范围为将$t$的每一列映射到自身的排列$q$。令$t_1$的行是$1, 2$和$3, 4$，令$t_2$的行是$1, 3$和$2, 4$。

1. 证明 $\sigma e_t = e_{\sigma t}$ 对于 $\sigma \in S_4$。
2. 证明$e_{t_1}$和$e_{t_2}$张成$M^{(2, 2)}$的一个$2$维子模，并求$(1\ 2)$、$(2\ 3)$和$(3\ 4)$在这组基下的矩阵。
3. 证明其特征为 $\chi^{(2, 2)}$。
:::
