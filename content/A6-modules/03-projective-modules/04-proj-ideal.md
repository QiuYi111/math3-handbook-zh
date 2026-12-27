---
title: 投射但非自由的理想
---

## 理想

设$R = \mathbb{Z}[\sqrt{-5}]$，$I = (2, 1 + \sqrt{-5})$。$I$中的一个元素$2u + (1 + \sqrt{-5})v$，形如$a + b\sqrt{-5}$，其中$a \equiv b \pmod 2$。每个这样的元素都在$I$中，因为$a + b\sqrt{-5} = b(1 + \sqrt{-5}) + (a - b)$，而$a - b$是偶数。所以
$$ I = \{ a + b\sqrt{-5} : a \equiv b \pmod 2 \} . $$ {#eq:proj-ideal}
@sec:ufd-failure证明了$I$不是主理想的。若存在生成元，则其范数（@def:idom-norm）会整除$N(2) = 4$和$N(1 + \sqrt{-5}) = 6$，因此其范数为$1$或$2$。没有元素具有范数$a^2 + 5b^2 = 2$，而范数为$1$的元素是单位元，但$1 \notin I$。@fig:proj-ideal将$I$画入$R$内。

::: figure fig:proj-ideal {fig=a6-proj-ideal width=0.9}
环$\mathbb{Z}[\sqrt{-5}]$和理想$I = (2, 1 + \sqrt{-5})$作为复平面上的格。$I$是满足$a \equiv b \pmod 2$的所有$a + b\sqrt{-5}$组成的集合，其基本格子的面积是环的基本格子面积的两倍。没有元素的范数为$2$，所以$I$不是主理想。它是投射模，但不是自由模。
:::

## 手工拆分

为了证明$I$是投射模，我们将其写成$R^2$的一个直和因子。设
$$ \psi: R^2 \to I, \quad \psi(r, s) = 2r + (1 + \sqrt{-5})s, \qquad \varphi: I \to R^2, \quad \varphi(x) = \Bigl(-x, \tfrac{1 - \sqrt{-5}}{2}\,x\Bigr) . $$ {#eq:proj-psi-phi}
映射$\psi$由$I$的定义可知是满射。映射$\varphi$在域$\mathbb{Q}(\sqrt{-5})$中计算，其值属于$R^2$：对于$x = 2u + (1 + \sqrt{-5})v$，
$$ \tfrac{1 - \sqrt{-5}}{2}\,x = (1 - \sqrt{-5})u + 3v , $$
因为$(1 - \sqrt{-5})(1 + \sqrt{-5}) = 6$。两个映射都是$R$-线性的。

::: theorem thm:proj-ideal-not-free (不是自由的投射理想) {lean="none: the proof needs arithmetic in the ring ℤ[√-5], a long computation that is not in Lean yet"}
设 $R = \mathbb{Z}[\sqrt{-5}]$ 和 $I = (2, 1 + \sqrt{-5})$。

1. $\psi\varphi = \mathrm{id}_I$，所以$R^2 \cong I \oplus \ker \psi$和$I$是投射的。
2. $I$不是自由的。
3. $\ker \psi \cong I$，所以 $I \oplus I \cong R^2$。
:::

::: proof
1. 对$x \in I$，有$\psi\varphi(x) = -2x + (1 + \sqrt{-5})\tfrac{1 - \sqrt{-5}}{2}x = -2x + 3x = x$。所以$\varphi$使序列$0 \to \ker \psi \to R^2 \xrightarrow{\psi} I \to 0$分裂，且$R^2 \cong I \oplus \ker \psi$。于是由@thm:proj-equivalent可知$I$是投射的。

2. 任意两个元素$x, y$属于$I$，满足关系$y \cdot x - x \cdot y = 0$，该关系的系数为$y$和$-x$，位于$R$中。因此，$I$中的两个不同元素不可能同时属于一个基，且$I$的基至多只有一个元素。由于$I \neq 0$，基将是一个单元素$\alpha$，于是$I = R\alpha$将是主理想，但它并非如此。

3. 设$(r, s) \in \ker \psi$，即$2r = -(1 + \sqrt{-5})s$。映射$(r, s) \mapsto s$在$\ker \psi$上是一一的，因为在定义域$R$中，$r$被$s$固定。它的像是满足$(1 + \sqrt{-5})s \in 2R$的所有$s$组成的集合。对$s = a + b\sqrt{-5}$，乘积$(1 + \sqrt{-5})s = (a - 5b) + (a + b)\sqrt{-5}$属于$2R$当且仅当$a + b$和$a - 5b = (a + b) - 6b$都是偶数，即由@eq:proj-ideal可知$s \in I$。所以$\ker \psi \cong I$，且由1得$R^2 \cong I \oplus I$。
:::

2 的证明对交换整环的每一个非零理想都成立：这样的理想是自由的当且仅当它是主理想的。因此，整环中非主理想的理想永远不是自由的，而定理表明其中一些仍然是投射的。

## 理想的幂等元

复合$\varphi\psi: R^2 \to R^2$是一个幂等元，像为$\varphi(I) \cong I$，由@thm:proj-equivalent的第4种形式可知。其矩阵的列向量为$\varphi\psi(e_1) = \varphi(2)$和$\varphi\psi(e_2) = \varphi(1 + \sqrt{-5})$：
$$ e = \begin{pmatrix} -2 & -1 - \sqrt{-5} \\ 1 - \sqrt{-5} & 3 \end{pmatrix} . $$ {#eq:proj-ideal-idempotent}
它的迹是$1$。直接乘积验证了$e^2 = e$，@alg:proj-idempotent在@sec:proj-idempotents中用机器做了这项验证。矩阵$1 - e$是像为$\ker \psi$的幂等元，第3部分把它等同于$I$。

## 施泰尼茨定理

环$\mathbb{Z}[\sqrt{-5}]$是域$\mathbb{Q}(\sqrt{-5})$的整数环。施泰尼茨描述了这类环上的所有有限生成投射模 [@steinitz1911]。我们不加证明地陈述他的定理；A7对戴德金环证明了它，T2使用了它。

::: theorem thm:proj-steinitz (施泰尼茨) {lean="none: the Steinitz classification of modules over a Dedekind domain is not in Mathlib"}
设$R$为数域的整数环。

1. 对于非零理想$J$和$J'$，$J \oplus J' \cong R \oplus JJ'$。
2. 每一个有限生成的射影 $R$-模 $P \neq 0$都同构于 $R^{n - 1} \oplus J$，其中存在某个 $n \geq 1$ 和某个非零理想 $J$。
3. $R^{n - 1} \oplus J \cong R^{m - 1} \oplus J'$当且仅当$n = m$，且对分式域中的某个非零$\lambda$，有$J' = \lambda J$。
:::

对$R = \mathbb{Z}[\sqrt{-5}]$，第1部分给出$I \oplus I \cong R \oplus I^2$，而$I^2 = (2)$（@ex:ufd-ideal-factorization）同构于$R$。这又是@thm:proj-ideal-not-free的第3部分。定理的第3部分说明$R \oplus I$不与$R^2$同构，因为$I$不是$\lambda R$的形式。所以$I$加上一份$R$也不能变成自由模。@sec:proj-stably-free讨论能做到这一点的模。

::: check chk:proj-ideal
1. 判断$4$、$3 + \sqrt{-5}$、$1 + 2\sqrt{-5}$和$6$中哪些属于$I$。
2. 计算 $\varphi(2)$ 和 $\varphi(1 + \sqrt{-5})$，并检验 @eq:proj-ideal-idempotent 的列。
3. 找出 $\ker \psi$ 中的一个元素 $(r, s) \neq 0$。
:::
