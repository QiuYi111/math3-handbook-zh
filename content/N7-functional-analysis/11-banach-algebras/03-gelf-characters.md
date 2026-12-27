---
title: 人物
---

在点 $s$ 处对 $K$ 的评价 $f \mapsto f(s)$ 是一个在 $C(K)$ 上的线性映射，且保持乘积。Gelfand 的想法是，在每个交换 Banach 代数上找到这样的映射，并将它们视为一个空间中的点。在本节中，$A$ 是一个带有单位的交换 Banach 代数。

::: definition def:gelf-character (特征)
$A$的一个**特征**是线性映射$\varphi \colon A \to \mathbb{C}$，它不恒为$0$，并且对所有$a, b \in A$都有$\varphi(a b) = \varphi(a) \varphi(b)$。
:::

::: lean def:gelf-character
:::

在$\ell^1(\mathbb{Z})$上，映射$\varphi(x) = \sum_n x_n$是一个特征，因为卷积@eq:gelf-convolution的和等于和之积。用$W$来说，这就是在$t = 0$处的求值。下一个结果表明，特征是有界的，无需连续性假设。

::: lemma lem:gelf-character-norm (特征的范数为 1)
设$\varphi$是$A$的一个特征。则$\varphi(1) = 1$，对每个$a \in A$都有$\varphi(a) \in \sigma(a)$；并且$\varphi$有界，且$\lVert \varphi \rVert = 1$。
:::

::: proof
取$a$，且$\varphi(a) \ne 0$。由$\varphi(a) = \varphi(a 1) = \varphi(a) \varphi(1)$得$\varphi(1) = 1$。若$b$可逆，则$1 = \varphi(b) \varphi(b^{-1})$，所以$\varphi(b) \ne 0$。又$\varphi(\varphi(a) - a) = \varphi(a) - \varphi(a) = 0$，所以$\varphi(a) - a$不可逆，且$\varphi(a) \in \sigma(a)$。由@prop:gelf-spectrum得$|\varphi(a)| \le \lVert a \rVert$。因此$\lVert \varphi \rVert \le 1$，而$\varphi(1) = 1 = \lVert 1 \rVert$给出等号。
:::

::: lean lem:gelf-character-norm
:::

## 理想

$A$的一个理想是线性子空间$J$，满足对所有$a \in A$和$j \in J$都有$a j \in J$。若$J \ne A$，则该理想称为真理想。极大理想是不包含在任何更大的真理想中的真理想。真理想不含可逆元$u$，否则对每个$a$都有$a = (a u^{-1}) u \in J$。因此由@prop:gelf-units-open的第 1 部分，真理想与以$1$为心、半径为$1$的开球不相交。它的闭包仍是理想，而且是真理想，因为它不含$1$。所以每个极大理想都是闭的。

对于特征$\varphi$，核$\ker \varphi$是一个理想。它是真理想，因为$\varphi(1) = 1$。对于$C(K)$和$s$处的求值，核是由所有在$s$处为零的函数组成的理想。

::: proposition prop:gelf-maximal (特征与极大理想)
1. 映射$\varphi \mapsto \ker \varphi$是从$A$的特征集到$A$的极大理想集的双射。
2. $A$的每个真理想都包含在一个极大理想中。因此$a \in A$可逆，当且仅当对每个特征$\varphi$都有$\varphi(a) \ne 0$。
:::

::: proof
对第 1 部分，设$\varphi$是一个特征。每个$a$都可写成$a = (a - \varphi(a) 1) + \varphi(a) 1$，其中$a - \varphi(a) 1 \in \ker \varphi$。所以$A = \ker \varphi + \mathbb{C} 1$。若理想$J$包含$\ker \varphi$以及一个满足$\varphi(b) \ne 0$的元素$b$，则它也包含$1 = (b - (b - \varphi(b) 1)) / \varphi(b)$。所以$J = A$，且$\ker \varphi$是极大的。若$\ker \varphi = \ker \psi$，则$a - \varphi(a) 1 \in \ker \psi$，所以$\psi(a) = \varphi(a)$。该映射是单射。

设$J$是一个极大理想。它是闭的，所以由@thm:bsp-quotient-banach，商空间$A / J$在商范数下是 Banach 空间。乘积$(a + J)(b + J) = a b + J$是良定义的，因为$J$是理想。对$j, k \in J$，有$(a + j)(b + k) \in a b + J$，所以$\lVert a b + J \rVert \le \lVert a + j \rVert \lVert b + k \rVert$。对$j$和$k$取下确界：商范数满足@def:gelf-banach-algebra中的不等式。又$\lVert 1 + J \rVert \le \lVert 1 \rVert = 1$，且$1 + J \ne 0$满足$\lVert 1 + J \rVert \le \lVert 1 + J \rVert^2$。所以$\lVert 1 + J \rVert = 1$，$A / J$是含单位的交换 Banach 代数。

设$a \notin J$。集合$J + a A$是比$J$大的理想，所以$A$，且对某个$j \in J$和$b \in A$有$1 = j + a b$。于是$(a + J)(b + J) = 1 + J$。所以 $A / J$ 中每个非零元素都可逆，由@thm:gelf-mazur得$A / J = \{ z (1 + J) \}$。设$\varphi(a)$是满足$a + J = \varphi(a) (1 + J)$的数。则$\varphi$是线性的，且保持乘法，$\varphi(1) = 1$，并且$\ker \varphi = J$。

对第 2 部分，设$J_0$是一个真理想。按包含关系排列，包含$J_0$的真理想满足：每条链都有上界，即其并集。该并集仍是真理想，因为它不含$1$。由 Zorn 引理得到一个极大元，即极大理想。若$a$不可逆，则$a A$是不含$1$的理想。它包含在某个极大理想$\ker \varphi$中，所以$\varphi(a) = 0$。反之，若$a$可逆，则由@lem:gelf-character-norm的证明得$\varphi(a) \ne 0$。
:::

::: lean prop:gelf-maximal
:::

## 字符空间

::: definition def:gelf-character-space (特征空间)
$A$的**特征空间**$\Delta(A)$是$A$的所有特征的集合，赋予$A^*$的弱*拓扑（@def:wtop-weak-star）。由@prop:gelf-maximal知，它与极大理想集之间存在双射，也称为$A$的**极大理想空间**。
:::

::: lean def:gelf-character-space
:::

特征网$(\varphi_\alpha)$在$\Delta(A)$中收敛到$\varphi$，当且仅当对每个$a \in A$都有$\varphi_\alpha(a) \to \varphi(a)$。这赋予了交换 Banach 代数的特征集弱*拓扑，而 Banach–Alaoglu 定理使它成为紧空间。

::: theorem thm:gelf-compact-space (特征空间是紧的)
特征空间$\Delta(A)$是非空紧致 Hausdorff 空间。
:::

::: proof
由@lem:gelf-character-norm知，$\Delta(A)$属于$A^*$的闭单位球。由@thm:wtop-alaoglu，该球是弱*紧的；它对复标量的证明用圆盘代替区间。设$\psi$属于$\Delta(A)$的弱*闭包。对固定的$a, b$，映射$\varphi \mapsto \varphi(a b) - \varphi(a) \varphi(b)$和$\varphi \mapsto \varphi(1)$在$A^*$上弱*连续。它们在$\Delta(A)$上的值分别为$0$和$1$，所以在$\psi$处取相同值。于是$\psi$保持乘法，且$\psi(1) = 1$，所以$\psi \in \Delta(A)$。因此$\Delta(A)$是紧空间的闭子集，所以是紧的。弱*拓扑是 Hausdorff 的（第 7.4 节）。理想$\{0\}$是真理想，所以由@prop:gelf-maximal知它包含在某个极大理想中，从而存在一个特征。
:::

::: lean thm:gelf-compact-space
:::

## C(K) 的特征

对$s \in K$，定义$C(K)$上的$\delta_s(f) = f(s)$。每个$\delta_s$都是特征。此外没有别的特征。

::: proposition prop:gelf-ck-characters ($C(K)$的字符)
设$K$是紧致 Hausdorff 空间。$C(K)$的特征是$s \in K$处的求值$\delta_s$，且$s \mapsto \delta_s$是从$K$到$\Delta(C(K))$的同胚。
:::

::: proof
设$\varphi$是特征，$J = \ker \varphi$。假设对每个$s \in K$，都有某个$f_s \in J$满足$f_s(s) \ne 0$。开集$\{ f_s \ne 0 \}$覆盖$K$，所以其中有有限个（对应$s_1, \dots, s_m$）就能覆盖它。函数$g = \sum_i \overline{f_{s_i}} \, f_{s_i} = \sum_i |f_{s_i}|^2$属于$J$，且在$K$上为正。所以$g$在$C(K)$中可逆，这与它在真理想中矛盾。因此存在$s$，使得对每个$f \in J$都有$f(s) = 0$，所以$J \subseteq \ker \delta_s$。两个理想都是极大的，所以由@prop:gelf-maximal得$J = \ker \delta_s$和$\varphi = \delta_s$。由@prop:wtop-dirac，映射$s \mapsto \delta_s$是同胚到其像上，且其像是整个$\Delta(C(K))$。
:::

::: lean prop:gelf-ck-characters
:::

所以空间$K$可以从代数$C(K)$中读出。图@fig:gelf-characters是对偶中$K = [0, 1]$的副本。每个泛函$\varphi$都画成点$(\varphi(u_1), \varphi(u_2))$，其中$u_1(s) = s$，$u_2(s) = s^2$。

::: figure fig:gelf-characters {fig=n7-gelf-characters width=0.95}
左：在$K = [0, 1]$上的函数$u_1(s) = s$和$u_2(s) = s^2$，以及一个点$s$。右：在$C[0, 1]$的对偶中画出的泛函，它们用自己在$u_1$和$u_2$处的值表示。特征$\delta_s$给出弧$(s, s^2)$，它是$K$的一个副本。泛函$u \mapsto \int_0^1 u \, ds$的范数为$1$，它给出的点$(\frac12, \frac13)$不在弧上。它不是特征。
:::

这个积分不具备乘法性，因为$\int_0^1 s^2 \, ds = \frac13$和$\big( \int_0^1 s \, ds \big)^2 = \frac14$。在图中，乘法条件$\varphi(u_2) = \varphi(u_1)^2$就是这条抛物线本身。

::: check chk:gelf-characters
1. 证明：特征的核是闭的，不用到@lem:gelf-character-norm。
2. 找出包含 $f(s) = s - \frac12$ 的 $C[0, 1]$ 的极大理想。
3. 由$[0, \frac12]$上恒为零的$f \in C[0, 1]$组成的理想是极大理想吗？
:::
