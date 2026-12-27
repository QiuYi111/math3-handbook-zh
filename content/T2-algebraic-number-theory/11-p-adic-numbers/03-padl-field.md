---
title: p进数域
---

## 域的完备化

N3 把$\mathbb{Q}$作为度量空间完备化，并把结果称为$\mathbb{Q}_p$。我们需要它仍是一个域，数域的情形也是如此。

::: lemma lem:padl-completion (域的完备化)
设$F$是带有绝对值的域，$\hat F$是它作为度量空间的完备化。$F$的和、积与绝对值通过取极限延拓到$\hat F$，它们使$\hat F$成为带有绝对值的域。若$F$的绝对值是非阿基米德的，则$\hat F$的绝对值也是。
:::

::: proof
设$x_n \to x$且$y_n \to y$，其中$x_n, y_n \in F$。收敛序列有界，设界为$M$。由$\lvert x_ny_n - x_my_m \rvert \leq M\lvert x_n - x_m \rvert + M\lvert y_n - y_m \rvert$可知$(x_ny_n)$是柯西序列。同样的估计表明，它的极限只依赖于$x$和$y$。对和的情形，这更简单。若$x \neq 0$，则存在$c > 0$，使得从某个$n$起有$\lvert x_n \rvert \geq c$，且$\lvert 1/x_n - 1/x_m \rvert \leq c^{-2}\lvert x_n - x_m \rvert$。因此$(1/x_n)$收敛于$x$的逆元。域的公理和绝对值的规则对各项成立，因此对极限也成立。
:::

::: lean lem:padl-completion
:::

所以$\mathbb{Q}_p$是一个域，包含$\mathbb{Q}$作为稠密子域，且$\lvert x \rvert_p$是其上的非阿基米德绝对值（N3，@exr:cmpl-qp-field）。它是完备的。设$x_n \to x \neq 0$，其中$x_n \in \mathbb{Q}$。由@eq:padl-isosceles，只要$\lvert x_n - x \rvert_p < \lvert x \rvert_p$，就有$\lvert x_n \rvert_p = \lvert x \rvert_p$。所以$\lvert x \rvert_p$仍然是$p$的幂，且$\lvert x \rvert_p = p^{-v_p(x)}$对每个非零的$x \in \mathbb{Q}_p$定义了$v_p(x) \in \mathbb{Z}$。

## p进整数环

依规则2及强三角不等式，闭单位球在加法与乘法下封闭。

::: definition def:padl-integers (p进整数作为环)
**p进整数环**是 $\mathbb{Z}_p = \{x \in \mathbb{Q}_p : \lvert x \rvert_p \leq 1\}$。
:::

::: lean def:padl-integers
:::

::: proposition prop:padl-ring (环 $\mathbb{Z}_p$)
1. $\mathbb{Z}_p$是离散赋值环，一致化元为$p$，分式域为$\mathbb{Q}_p$。它的单位是满足$\lvert x \rvert_p = 1$的$x$，非零理想是$p^k\mathbb{Z}_p$，其中$k \geq 0$。
2. 对于$k \geq 0$，映射$\mathbb{Z} \to \mathbb{Z}_p$给出同构$\mathbb{Z}/p^k\mathbb{Z} \cong \mathbb{Z}_p/p^k\mathbb{Z}_p$。特别地，$\mathbb{Z}$在$\mathbb{Z}_p$中稠密，剩余域是$\mathbb{F}_p$。
:::

::: proof
1. 映射$v_p$是$\mathbb{Q}_p$上的离散赋值，满足$v_p(p) = 1$，且$\mathbb{Z}_p$是它的环（A7，@def:dede-dvr，@def:dede-uniformizer）。满足$v_p(x) = k$的元素是$p^k$乘以一个单位。所以一个理想由其中$v_p$最小的任一元素生成。
2. 一个整数属于$p^k\mathbb{Z}_p$当且仅当$p^k$整除它，因此该映射是单射。设$x \in \mathbb{Z}_p$。存在一个最简分数$\frac ab$，使得$\lvert x - \frac ab \rvert_p \leq p^{-k}$。于是$\lvert \frac ab \rvert_p \leq 1$，因此$p$不整除$b$。设$c$为整数，满足$bc \equiv 1 \pmod{p^k}$。则$\frac ab - ac = \frac ab(1 - bc)$属于$p^k\mathbb{Z}_p$，而$x - ac$也属于。因此该映射是满射。
:::

::: lean prop:padl-ring
:::

若 $x - y \in p^k\mathbb{Z}_p$，我们记 $x \equiv y \pmod{p^k}$，其中 $x, y \in \mathbb{Z}_p$。由第2部分可知，这就是整数的通常同余关系。$a$ 模 $p^k$ 的类是半径为 $p^{-k}$、以 $a$ 为中心的闭球。因此，$\mathbb{Z}_p$ 是 $p$ 个半径为 $1/p$ 的球的并集，每个球又是 $p$ 个半径为 $1/p^2$ 的球的并集，依此类推。这些球构成一棵树，如图 @fig:padl-tree 所示（对应于 $p = 3$）。

::: figure fig:padl-tree {fig=t2-padl-tree width=0.95}
$\mathbb{Z}_3$中半径为$1$、$\frac13$和$\frac19$的球。每个球分成三部分，对应下一位数字的每个取值。$\mathbb{Z}_3$中的元素是一条贯穿所有层级的路径。
:::

::: proposition prop:padl-compact (紧致性)
空间$\mathbb{Z}_p$是紧致的。因此，$\mathbb{Q}_p$中的每一个闭球都是紧致的，且$\mathbb{Q}_p$中每一个有界序列都有收敛的子列。
:::

::: proof
空间$\mathbb{Q}_p$是完备的，$\mathbb{Z}_p$在其中是闭集。对每个$k$，它是 $p^k$ 个球 $a + p^k\mathbb{Z}_p$（其中 $0 \leq a < p^k$）的并，因此是全有界的。由 N3，@cor:cpt-closed-totally-bounded，它是紧致的。$\mathbb{Q}_p$中多于一个点的闭球都是$c + p^k\mathbb{Z}_p$的形式，其中$c \in \mathbb{Q}_p$、$k \in \mathbb{Z}$，且映射$x \mapsto c + p^kx$是连续的。
:::

::: lean prop:padl-compact
:::

## 数字

::: theorem thm:padl-expansion (p进制展开) {lean="none: Mathlib has no bijection between the digit sequences and the p-adic integers, and it needs a construction by limits"}
每一位数字序列$a_0, a_1, a_2, \dots$在$\{0, 1, \dots, p - 1\}$中对应一个元素
$$ x = a_0 + a_1p + a_2p^2 + \cdots $$ {#eq:padl-expansion}
是$\mathbb{Z}_p$中的一个元素。$\mathbb{Z}_p$的每个元素都有且仅有一个这样的展开。两个元素$x, y \in \mathbb{Z}_p$满足$\lvert x - y \rvert_p \leq p^{-k}$，当且仅当它们的前$k$位数字相同。
:::

::: proof
设 $s_k = a_0 + a_1p + \dots + a_{k - 1}p^{k - 1}$。则 $s_{k + 1} \equiv s_k \pmod{p^k}$，所以 $(s_k)$是整数构成的柯西序列。其极限 $x$属于 $\mathbb{Z}_p$，且满足 $x \equiv s_k \pmod{p^k}$。

当各位数字遍历所有取值时，整数$s_k$恰好遍历$0, 1, \dots, p^k - 1$一次，因为这正是$p$进制记数法。由@prop:padl-ring第2部分，每个$x \in \mathbb{Z}_p$都恰好与其中一个同余于模$p^k$。不同的$k$对应的这些整数相互契合，因为$s_{k + 1}$由它的前$k$位数字唯一确定$s_k$。因此$x$有且仅有一个展开。最后，$x \equiv y \pmod{p^k}$成立当且仅当两个整数$s_k$相同。
:::

级数 @eq:padl-expansion 是 $x$ 的 **p-进展开式**。非零的$x \in \mathbb{Q}_p$可写成$p^{v}u$，其中 $v = v_p(x)$ 且$u$是单位。因此，它的展开式从项 $a_vp^v$ 开始，$a_v \neq 0$，并且$v$可以为负数。

要找出$x \in \mathbb{Z}_p$的各位数字，取$a_0 \equiv x \pmod p$，将$x$替换为$(x - a_0)/p$，然后重复此过程。

::: example ex:padl-digits (有理数的数字)
- 在$\mathbb{Q}_5$中，$-1 = 4 + 5 \cdot (-1)$。因此$-1$的所有数字都是$4$。
- 在$\mathbb{Q}_5$中取$x = \frac13$：由于$3 \cdot 2 \equiv 1 \pmod 5$，第一位是$2$，且$(\frac13 - 2)/5 = -\frac13$。然后$-\frac13 \equiv 3$，且$(-\frac13 - 3)/5 = -\frac23$。再然后$-\frac23 \equiv 1$，且$(-\frac23 - 1)/5 = -\frac13$。我们又回到了$-\frac13$。因此数字是$2, 3, 1, 3, 1, \dots$，周期为$3, 1$。
- @sec:padl-opening的极限$\xi$属于$\mathbb{Q}_7$，从最低位起各位数字是$3, 1, 2, 6, 1, 2, \dots$。
:::

::: proposition prop:padl-periodic (有理数) {lean="none: the proposition is stated through the p-adic digits, and Mathlib has no p-adic expansion"}
$\mathbb{Z}_p$的一个元素是有理数，当且仅当它的数字序列从某一位开始是周期性的。
:::

证明是@exr:padl-periodic。它与小数的证明相同，仅有一个不同之处：负数不需要符号。

加法和乘法像在学校里那样，从最低位开始逐位计算，并处理进位。@fig:padl-digits各给出了一个例子。右端不会产生进位，所以结果的前$k$位只需原数的前$k$位。

::: figure fig:padl-digits {fig=t2-padl-digits width=0.95}
$\frac13$与$\frac72$在$\mathbb{Q}_5$中的和与积（各保留六位数字）。最低位在右边，小数字是进位。
:::

计算机只保存有限位数字。在@alg:padl-arithmetic中，数$x$存储为$p^v u$，其中$u$在模$p^n$下已知。若$u$是单位，则$n$是正确位数。相加可能丢失位数：若单位$x$和$y$已知六位且$x + y$的值为$4$，则$x + y$只有两位已知。

::: algorithm alg:padl-arithmetic (带精度说明的算术运算) {lean="none: this library has not stated the count of the certain digits yet"}
输入：两个 $p$-进数 $p^v(u + O(p^n))$，以类型 `Num` 的形式给出。输出：它们的和与积，只保留确定的数字位。

```go file=examples/T2/padic/padic.go region=arithmetic
// Add returns x + y with the digits that are certain.
func (x Num) Add(y Num) Num {
    v := min(x.V, y.V)
    n := min(x.V+x.N, y.V+y.N) - v
    s := new(big.Int).Mul(x.U, pow(x.P, x.V-v))
    t := new(big.Int).Mul(y.U, pow(y.P, y.V-v))
    return reduce(x.P, v, n, s.Add(s, t))
}

// Mul returns xy with the digits that are certain.
func (x Num) Mul(y Num) Num {
    u := new(big.Int).Mul(x.U, y.U)
    return reduce(x.P, x.V+y.V, min(x.N, y.N), u)
}
```
:::

::: check chk:padl-field
1. 求$-\frac12$和$\frac12$在$\mathbb{Q}_3$中的数字。
2. $\frac{10}{3}$、$\frac{3}{10}$和$\frac{7}{9}$中哪些数属于$\mathbb{Z}_5$？哪些是单位？
3. 证明球 $a + p^k\mathbb{Z}_p$ 既开又闭。它是有限多个更小球的并集吗？
:::
