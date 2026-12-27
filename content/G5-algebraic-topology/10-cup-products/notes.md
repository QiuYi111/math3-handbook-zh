---
title: 补充阅读
---

## 历史

Künneth于1923年[@kunneth1923]计算了流形乘积的贝蒂数，于1924年[@kunneth1924]计算了其挠元，即@thm:cup-kunneth的同调形式。上同调上的乘法要等到上同调本身出现之后才有。Alexander于1936年[@alexander1936]定义了它，所用余链乘积被他称为连通环。Whitney 1938年的论文[@whitney1938b]用前后面给出了@eq:cup-cup的公式，还引入了帽积，并把它命名为杯积。

Hopf于1931年[@hopf1931]定义了映射$S^3 \to S^2$的不变量，即两个点原像的环绕数。他证明了自己的映射具有不变量$1$，这是首个不同维球面之间的非零伦映射。用$C_f$中的杯积平方给出的定义，出现在杯积之后。Borsuk于1933年[@borsuk1933]证明了关于对径点的定理，并附注说Ulam曾提出此猜想。Stone与Tukey于1942年[@stonetukey1942]证明了任意维数下测度的火腿三明治定理。

## 后续内容

第11章把第10章[@exr:cup-whitney1938b]中的杯积与帽积配对，并证明庞加莱对偶。在那里，闭可定向流形上的乘积$H^k \times H^{n-k} \to H^n$是完全配对，@prop:cup-surfaces对$M_g$的情形说明了这一点，而杯积成为@fig:cup-intersection中闭链的交。在光滑流形上，微分形式的楔积诱导出实系数杯积[@bott1982]。

在Mathlib[@mathlib2026]中，@prop:cup-tn的外代数是`ExteriorAlgebra`，规则$\alpha_i^2 = 0$即`ExteriorAlgebra.ι_sq_zero`，@exr:cup-lean-square用到了它。$H^*(X; R)$的分次结构符合`GradedAlgebra`，即环的内直和分解。该结构不带符号规则，因此分次交换性必须单独陈述。奇异上同调与杯积、Künneth公式以及关于射影空间、对径映射和Hopf不变量的定理尚未收入Mathlib。

## 其他书籍

Hatcher[@hatcher2002，3.2节]的杯积讲法与本教材相同，并在3.B节证明Künneth公式及其Tor形式。4.B节讲Hopf不变量。Massey[@massey1991]用胞腔链定义乘积，并给出曲面和射影空间上的大量计算。Bott与Tu[@bott1982]用微分形式构造上同调环，其中的乘积就是A2中的楔积。
