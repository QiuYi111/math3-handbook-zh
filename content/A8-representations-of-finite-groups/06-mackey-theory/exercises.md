---
title: 练习
---

::: exercise exr:mck-s3-double-cosets {level=1}
设$H = K = \{1, (1\ 2)\}$，其中$S_3$。列出双陪集$HgK$，并用@prop:mck-double-coset-size验证它们的大小。
:::

::: exercise exr:mck-a4-inertia {level=1}
设$\mu$是$V_4 \le A_4$的一个不同于$1$的线性特征。求$I_{A_4}(\mu)$，并由此推出$\operatorname{Ind}_{V_4}^{A_4}\mu$是不可约的，次数为$3$。
:::

::: exercise exr:mck-gl2-order {level=1}
证明在含有$3$个元素的域上，$\mathrm{GL}_2$的阶为$48$。求$|B|$，即直线数，以及每个次数的不可约特征数。
:::

::: exercise exr:mck-s4-s3 {level=1}
设$S_3 \le S_4$固定点$4$。求双陪集$S_3 \backslash S_4 / S_3$，并用@thm:mck-formula计算$\operatorname{Res}_{S_3}\operatorname{Ind}_{S_3}^{S_4}1$。再与它在$\{1, 2, 3, 4\}$上的作用比较。
:::

::: exercise exr:mck-size-fibers {level=2}
用另一种方法证明@prop:mck-double-coset-size。证明映射$H \times K \to HgK$、$(h, k) \mapsto hgk$的每个纤维都有$|H \cap gKg^{-1}|$个元素。
:::

::: exercise exr:mck-normal-norm {level=2}
不利用@thm:mck-criterion证明@prop:mck-normal-criterion。利用互反律和$\operatorname{Res}_H\operatorname{Ind}_H\psi = \sum_{sH}{}^s\psi$，证明对不可约的$\psi$，$\langle \operatorname{Ind}\psi, \operatorname{Ind}\psi \rangle = [I_G(\psi) : H]$。
:::

::: exercise exr:mck-rank-pairs {level=2}
证明$G$在$G/H$上的秩为$|H \backslash G / H|$。利用这一点，求当$n \ge 4$时，$S_n$在$\{1, \dots, n\}$的$2$元子集上的秩。
:::

::: exercise exr:mck-affine-seven {level=2}
写出$\operatorname{Aff}(\mathbb{Z}/7)$的特征标表。列出其$7$个共轭类及其大小，并检验各行正交。
:::

::: exercise exr:mck-steinberg-norm {level=2}
由@prop:mck-steinberg中的值和第6.6节中的类大小，直接证明$\langle \mathrm{St}, \mathrm{St} \rangle = 1$。
:::

::: exercise exr:mck-index-two-induction {level=2}
设$N$在$G$中的指数为$2$，$\varepsilon$如@cor:mck-index-two所述。又设$\psi \in \operatorname{Irr}(N)$，对所有$s$都有${}^s\psi = \psi$。证明$\operatorname{Ind}_N^G\psi = \chi + \chi\varepsilon$，其中$\chi \ne \chi\varepsilon$，$\operatorname{Res}_N\chi = \psi$。
:::

::: exercise exr:mck-compute {level=2 compute=true}
对$q = 3, 5, 7$运行`mackey.Principal`。输出次数，并验证其平方和分别为$48$、$480$和$2016$。对照@thm:mck-gl2-degrees检查尖点特征数。
:::

::: exercise exr:mck-lean-double-coset {level=2 lean=true}
Mathlib 把双陪集$HaK$写作`DoubleCoset.doubleCoset a H K`。证明$a$属于它自己的双陪集。

```lean
import Mathlib.GroupTheory.DoubleCoset

example {G : Type*} [Group G] (H K : Subgroup G) (a : G) :
    a ∈ DoubleCoset.doubleCoset a (H : Set G) K := by
  sorry
```
:::

::: lean exr:mck-lean-double-coset
:::

::: exercise exr:mck-intertwining-direct {level=3}
由@def:indr-induced-character直接证明@cor:mck-intertwining：先对$G$求和，再对双陪集$KsH$求和。然后利用互反律推出@thm:mck-formula。
:::

::: exercise exr:mck-clifford-module {level=3}
设$V$是$G$的不可约表示，$N$是正规子群，$W \subseteq V$是不可约的$N$-子空间。证明$gW$是$N$-稳定的，且同构于${}^gW$；证明$V = \sum_g gW$；并证明$G$传递地置换$\operatorname{Res}_N V$的各同型部分。
:::

::: exercise exr:mck-little-group-count {level=3}
在@thm:mck-little-group中，不用 Clifford 定理证明第2和第3部分。用互反律和@thm:mck-formula计算$\langle \theta_{i, \rho}, \theta_{j, \rho'} \rangle$，然后用证明后的次数计数。
:::

::: exercise exr:mck-borel {level=3}
用@thm:mck-little-group求$B = U \rtimes T$在$\mathrm{GL}_2(F)$中的不可约特征标。推出$\mathrm{GL}_2(F)$的每个尖点特征限制到$B$上仍不可约。
:::

::: exercise exr:mck-cuspidal-values {level=4 source=fultonharris1991}
设$\varphi$是$E^{\times}$的线性特征，且$\varphi^q \ne \varphi$。设$\chi_{\varphi}$在$aI$处取$(q - 1)\varphi(a)$，在$J(a)$处取$-\varphi(a)$，在分裂类上取$0$，在椭圆$\zeta$上取$-(\varphi(\zeta) + \varphi(\zeta^q))$。证明$\langle \chi_{\varphi}, \chi_{\varphi} \rangle = 1$；证明$\chi_{\varphi}$与@thm:mck-gl2-degrees中列表1至3的特征正交；并证明对$\varphi' \notin \{\varphi, \varphi^q\}$，$\chi_{\varphi} \perp \chi_{\varphi'}$。
:::

::: exercise exr:mck-tensor {level=4 source=curtisreiner1962}
证明 Mackey 张量积定理：$\operatorname{Ind}_H^G\psi \cdot \operatorname{Ind}_K^G\varphi = \sum_{s \in S}\operatorname{Ind}_{K_s}^G(\operatorname{Res}_{K_s}{}^s\psi \cdot \operatorname{Res}_{K_s}\varphi)$。把它应用到$\psi = \varphi = 1$，并结合在$G/H \times G/K$上的作用进行解释。
:::
