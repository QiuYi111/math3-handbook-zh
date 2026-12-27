---
title: Morita 定理
---

投射生成元$P$给出一个等价，而每个等价都来自一个投射生成元。

## 一个模的函子

设$P$是左$R$-模，$E = \operatorname{End}_R(P)$，$S = E^{\mathrm{op}}$。则$P$是$(R, S)$-双模（@def:lmod-bimodule），其作用为$p \cdot s = s(p)$：在$S$中，乘积$st$是映射$t \circ s$，所以$p \cdot (st) = t(s(p)) = (p \cdot s) \cdot t$。对左$R$-模$M$，群$\operatorname{Hom}_R(P, M)$是左$S$-模，其作用为$(sf)(p) = f(s(p))$。这给出两个加法函子
$$ H = \operatorname{Hom}_R(P, -) \colon R\text{-Mod} \to S\text{-Mod}, \qquad T = P \otimes_S - \colon S\text{-Mod} \to R\text{-Mod} , $$
以及两个自然映射
$$ \mu_M \colon P \otimes_S \operatorname{Hom}_R(P, M) \to M, \ p \otimes f \mapsto f(p), \qquad \nu_N \colon N \to \operatorname{Hom}_R(P, P \otimes_S N), \ \nu_N(n)(p) = p \otimes n . $$ {#eq:mrt-unit-counit}
映射$\mu_M$是良定义的，因为$(p \cdot s, f)$和$(p, sf)$都映射到$f(s(p))$。映射$\nu_N$是$S$-线性的，因为$\nu_N(sn)$和$s\nu_N(n)$都把$p$映射到$p \cdot s \otimes n$。

## 定理

::: theorem thm:mrt-morita (Morita 定理) {lean="none: the Morita theorem for a progenerator is not in Mathlib"}
设$P$是$R\text{-Mod}$和$S = \operatorname{End}_R(P)^{\mathrm{op}}$的投射生成元。则@eq:mrt-unit-counit中的映射$\mu$和$\nu$是自然同构$TH \to 1$和$1 \to HT$。因此$H = \operatorname{Hom}_R(P, -)$和$T = P \otimes_S -$是等价的，且$\eta = \mu^{-1}$和$\varepsilon = \nu^{-1}$属于@def:mrt-equivalence。所以$R$和$S$是莫瑞等价的。若$R$是定义在交换环$k$上的代数，则它们在$k$上也是莫瑞等价的。
:::

::: proof
**第 1 步：正合性。** 因为$P$是投射模，所以$H$是正合的：它保持正合序列。因为$P$是有限生成的，所以$H$与直和可交换。自然映射$\bigoplus_i \operatorname{Hom}_R(P, M_i) \to \operatorname{Hom}_R(P, \bigoplus_i M_i)$是单射，也是满射：每个$f \colon P \to \bigoplus_i M_i$的像由$P$的生成元的像生成，所以落在某个有限直和中。函子$T$由@thm:tnsm-right-exact知是右正合的，由@prop:tnsm-direct-sums知与直和可交换。所以$TH$和$HT$都是右正合的，且与直和可交换。

**第 2 步：自由情形。** 左$S$-模$\operatorname{Hom}_R(P, P)$就等同于$S$本身，因为由$(sf)(p) = f(s(p))$可知$sf = f \circ s$，即$S$中的乘积。所以$\mu_P$是映射$P \otimes_S S \to P$，即$p \otimes s \mapsto p \cdot s$，由@prop:tnsm-unit知它是同构。在同一同构$P \otimes_S S \cong P$下，映射$\nu_S$把$s$映到映射$p \mapsto p \cdot s$，后者是$s$。所以$\nu_S$是恒等映射。由第 1 步和自然性，$\mu$在每个直和$P^{(I)}$上是同构，而$\nu$在每个自由模$S^{(I)}$上成立。

**第 3 步：所有模。** 设$M$是左$R$-模。因为$P$是生成元，由@lem:mrt-generator知存在满射$P^{(I)} \to M$，并且存在到其核的满射$P^{(J)}$。这给出正合序列$P^{(J)} \to P^{(I)} \to M \to 0$。对$TH$应用此序列，并利用$\mu$把新行映到旧行：
$$ \begin{array}{ccccccc} TH(P^{(J)}) & \to & TH(P^{(I)}) & \to & TH(M) & \to & 0 \\ \downarrow \mu & & \downarrow \mu & & \downarrow \mu_M & & \\ P^{(J)} & \to & P^{(I)} & \to & M & \to & 0 \end{array} $$
因为$\mu$是自然的，所以方块图可交换；由第 1 步知各行正合。在每行右端加上两个零模。向下的前两个映射由第 2 步知是同构，所以由五项引理（@thm:exsq-five），$\mu_M$是同构。对于$S$-模$N$，一个表示$S^{(J)} \to S^{(I)} \to N \to 0$和右正合函子$HT$用同样的方法说明$\nu_N$是同构。

如果$R$是$k$-代数，那么$E$和$S$是$k$-代数，且$H$和$T$在映射上是$k$-线性的。
:::

对于取满幂等元$e$的$P = Re$，由@prop:mrt-full-idempotent得$S = eRe$和$H(M) \cong eM$。

::: corollary cor:mrt-corner (角环) {lean="none: the proof rests on the Morita theorem, which is not in Lean yet"}
设$e$是$R$的一个满幂等元。则$R$与$eRe$是Morita等价的，对应函子$M \mapsto eM$和$N \mapsto Re \otimes_{eRe} N$。
:::

取$R = M_n(R')$和$e = E_{11}$，就回到了@thm:mrt-matrix。@fig:mrt-theorem展示了这两个函子。

::: figure fig:mrt-theorem {fig=a6-mrt-theorem width=0.9}
关于progenerator$P$的Morita定理，其中$S = \operatorname{End}_R(P)^{\mathrm{op}}$。函子$\operatorname{Hom}_R(P, -)$将$P$映到$S$，$P \otimes_S -$将$S$映回$P$。
:::

::: example ex:mrt-product ($k \times k$的一个投射生成元)
设$R = k \times k$，$e_1 = (1, 0)$和$e_2 = (0, 1)$，并设$P = Re_1 \oplus Re_1 \oplus Re_2$。它有限生成且是投射模；由于它包含直和项$Re_1 \oplus Re_2 = R$，它是生成元。从$Re_1$到$Re_2$的唯一映射是$0$，因为在$Re_1$上$e_1x = x$，并且$e_1Re_2 = 0$，反过来也一样。所以$\operatorname{End}_R(P) \cong \operatorname{End}_R(Re_1^2) \times \operatorname{End}_R(Re_2) \cong M_2(k) \times k$，它的转置又使其反环同构于$M_2(k) \times k$。因此$k \times k \sim M_2(k) \times k$。
:::

逆命题也成立。设$F \colon R\text{-Mod} \to S\text{-Mod}$是与$G$的一个等价，并令$P = G(S)$。则$P$是投射生成元，$\operatorname{End}_R(P) \cong \operatorname{End}_S(S) \cong S^{\mathrm{op}}$，且$F \cong \operatorname{Hom}_R(P, -)$，因为$\operatorname{Hom}_R(P, M) \cong \operatorname{Hom}_S(S, FM) \cong FM$。细节见@exr:mrt-converse。

::: check chk:mrt-theorem
1. 投射生成元$R^2$给出的是哪个环？
2. 证明中哪一步需要$P$有限生成？
3. $e = (1, 0)$是$k \times k$的一个满幂等元吗？
:::
