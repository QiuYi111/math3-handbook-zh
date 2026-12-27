---
title: 乘积测度
---

@fig:fub-opening中集合$E$的面积，等于其竖直截面长度的积分。对于一般集合$E \in \mathcal{A} \otimes \mathcal{B}$，我们希望定义
$$ (\mu \otimes \nu)(E) = \int_X \nu(E_x) \, d\mu(x) . $$
先问两个问题：$x \mapsto \nu(E_x)$是否可测，从而积分存在？水平截面的积分是否给出相同的值？对于矩形，这两个问题都容易回答：$\nu((A \times B)_x) = \nu(B) \mathbf{1}_A(x)$和$\mu((A \times B)^y) = \mu(A) \mathbf{1}_B(y)$，且两个积分都是$\mu(A) \nu(B)$。只要测度是σ-有限的，π-λ定理就把这一结论从矩形推广到整个$\mathcal{A} \otimes \mathcal{B}$。

::: theorem thm:fub-product-measure (乘积测度)
设$\mu$和$\nu$为σ-有限的，且设$E \in \mathcal{A} \otimes \mathcal{B}$。则$x \mapsto \nu(E_x)$是$\mathcal{A}$-可测的，$y \mapsto \mu(E^y)$是$\mathcal{B}$-可测的，且
$$ \int_X \nu(E_x) \, d\mu(x) = \int_Y \mu(E^y) \, d\nu(y) . $$ {#eq:fub-cavalieri}
公共值$(\mu \otimes \nu)(E)$是$\mathcal{A} \otimes \mathcal{B}$上的测度。它是唯一满足对一切可测矩形都有$(\mu \otimes \nu)(A \times B) = \mu(A) \nu(B)$的测度。
:::

::: proof
第一步：有限测度。设$\mathcal{D}$为满足以下条件的集合$E \in \mathcal{A} \otimes \mathcal{B}$的全体：两个函数都可测，且@eq:fub-cavalieri成立。它包含矩形，而矩形构成π系。它是一个Dynkin系（@def:salg-dynkin）：

- $X \times Y$是一个矩形；
- 若$E \in \mathcal{D}$，则$\nu\big(((X \times Y) \setminus E)_x\big) = \nu(Y) - \nu(E_x)$，它是有限值的可测函数之差。补集的两个积分都等于$\mu(X) \nu(Y)$减去$E$的积分，因此二者相等；
- 若$E_1, E_2, \dots$两两不交，且都在$\mathcal{D}$中，并集为$E$，则截面$(E_n)_x$两两不交，且$\nu(E_x) = \sum_n \nu((E_n)_x)$可测。逐项积分（@prop:mct-series）。水平截面也同理。

根据π-λ定理（@thm:salg-pi-lambda），$\mathcal{D} = \mathcal{A} \otimes \mathcal{B}$。

第二步：σ-有限测度。设$X_n \uparrow X$和$Y_n \uparrow Y$，使$\mu_n(A) = \mu(A \cap X_n)$和$\nu_n(B) = \nu(B \cap Y_n)$都是有限测度。第一步对$\mu_n$和$\nu_n$成立。当$n \to \infty$时，$\nu_n(E_x)$递增趋于$\nu(E_x)$（@thm:salg-continuity），所以$x \mapsto \nu(E_x)$可测（@thm:mfn-limits）。另外，对$g \ge 0$有$\int g \, d\mu_n = \int g \mathbf{1}_{X_n} \, d\mu$，并且两边都用@thm:mct-monotone，得到@eq:fub-cavalieri。

第三步：测度。可数可加性就是第一步中第三点的计算，只是现在$\mu$和$\nu$是σ-有限的。唯一性由@prop:salg-sigma-finite-uniqueness得出，用到的π系是矩形，以及矩形$X_n \times Y_n$。
:::

::: definition def:fub-product-measure (乘积测度)
对于σ-有限的$\mu$和$\nu$，$\mu \otimes \nu$这个测度称为$\mu$与$\nu$的**乘积测度**（见@thm:fub-product-measure）。
:::

## 例子

::: example ex:fub-product-examples
1. 在$\mathbb{N}$上的计数测度的乘积是$\mathbb{N} \times \mathbb{N}$上的计数测度，因为两者都给每个点$\{(m, n)\} = \{m\} \times \{n\}$赋予值$1$。
2. 在$\mathbb{R}^2$上（配Borel集），有$m \otimes m = m_2$。这两个测度给每个盒子$(a, b] \times (c, d]$都赋以其面积。这些盒子构成一个生成$\mathcal{B}(\mathbb{R}^2)$的π系，因为每个开盒子都是它们的可数并（@prop:fub-borel-plane），所以@prop:salg-sigma-finite-uniqueness可用于正方形$(-n, n]^2$。因此，@fig:fub-opening中月牙形区域的面积是$\int m(E_x) \, dx$。
3. 设$\mu$是$\mathbb{R}$上的概率，且$\nu = \delta_0$。对每个Borel集$E$，有$(\mu \otimes \delta_0)(E) = \int \delta_0(E_x) \, d\mu(x) = \mu(\{x : (x, 0) \in E\})$。所以乘积把$\mu$放到$x$轴上。
:::

对于Lebesgue集，$m \otimes m$不是完备的。设$V$是一个Vitali集（@def:riem-vitali-set）。集合$E = \{0\} \times V$属于$\{0\} \times \mathbb{R}$，其$m \otimes m$测度为$0$。但$E_0 = V$不可测，所以由@prop:fub-sections可知$E$不在$\mathcal{L} \otimes \mathcal{L}$中。它的完备化是$\mathbb{R}^2$的Lebesgue集上的Lebesgue测度$m_2$（@exr:fub-lebesgue-completion）。

::: check chk:fub-product-measure
1. 求$(\mu \otimes \nu)(\{(1, 2), (2, 1), (2, 2)\})$，其中$\mu = \nu = \frac12(\delta_1 + \delta_2)$。
2. 在证明的第一步中，我们何时使用$\nu$是有限的？
3. 利用@eq:fub-cavalieri，用两种方法求三角形$\{0 \le y \le x \le 1\}$的$m_2$。
:::
