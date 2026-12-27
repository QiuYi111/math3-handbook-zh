---
title: 借助一致化元的展开
---

## 数字

设 $K$ 有一个离散赋值，其一致化元为 $\pi$。*代表系*是 $S \subseteq \mathcal{O}_K$ 的一个子集，它在 $k = \mathcal{O}_K/\mathfrak{m}_K$ 的每个剩余类中恰含一个元素。我们总取 $0 \in S$。对于 $\mathbb{Q}_p$，通常取 $S = \{0, 1, \ldots, p - 1\}$。也允许使用数字 $-2, -1, 0, 1, 2$，例如 $p = 5$。

::: theorem thm:lcmp-expansion (借助一致化元的展开) {lean="none: Mathlib has no expansion in a uniformizer for a complete field with a discrete valuation"}
设完备域 $K$ 带有离散赋值，$\pi$ 是一个一致化元，$S$ 是一个代表系且 $0 \in S$。

1. 对每个 $m \in \mathbb{Z}$ 和所有 $s_i \in S$，级数 $\sum_{i \geq m} s_i\pi^i$ 在 $K$ 中收敛。
2. 每个 $x \in K^\times$ 都是唯一一个满足 $s_m \neq 0$ 的这类级数的和，此时 $m = v_K(x)$。
3. 设 $x, y \in \mathcal{O}_K$ 的 $i \geq 0$ 位数字为 $s_i$ 和 $s_i'$，且设 $n \geq 0$。则 $x \equiv y \pmod{\pi^n}$ 当且仅当对所有 $i < n$ 有 $s_i = s_i'$。
:::

::: proof
思路：一个剩余类给出首位数字，再除以 $\pi$ 就得到同类的下一个问题。要证唯一性，就看两个展开式首次出现不同的位置。

1. 我们有 $\lvert s_i\pi^i \rvert \leq \lvert \pi \rvert^i \to 0$，所以由 @prop:lcmp-series 可知该级数收敛。

部分2中的存在性。设$x \in \mathcal{O}_K$和$x_0 = x$。假定$x_n \in \mathcal{O}_K$已给出。设$s_n \in S$为$x_n$类的代表元。则$x_n - s_n \in \mathfrak{m}_K = \pi\mathcal{O}_K$，并定义
$$ x_{n + 1} = \frac{x_n - s_n}{\pi} \in \mathcal{O}_K . $$ {#eq:lcmp-digit-step}
对 $n$ 作归纳，
$$ x = s_0 + s_1\pi + \cdots + s_{n - 1}\pi^{n - 1} + \pi^nx_n . $$ {#eq:lcmp-digits}
由于 $\pi^nx_n \to 0$，级数 $\sum s_i\pi^i$ 的和为 $x$。对 $x \in K^\times$，令 $m = v_K(x)$。则 $x\pi^{-m}$ 是单位，所以它的数字 $s_0$ 不为 0。把它的展开式乘以 $\pi^m$。

*第三部分.* 如果前 $n$ 位数字相同，那么 $x - y$ 是若干项的和，这些项都能被 $\pi^n$ 整除，所以 $x - y \in \pi^n\mathcal{O}_K$。现在设数字首次在 $j < n$ 位不同。则 $x - y = (s_j - s_j')\pi^j + \pi^{j + 1}z$，其中 $z \in \mathcal{O}_K$。数字 $s_j$ 和 $s_j'$ 代表不同的类，所以 $s_j - s_j'$ 是单位。因此 $\lvert x - y \rvert = \lvert \pi \rvert^j > \lvert \pi \rvert^n$。

第2部分的唯一性。设$\sum_{i \geq m} s_i\pi^i$与$s_m \neq 0$的和为$x$。数字$s_m$是单位，因为它不代表0类，0类的代表是0。所有后续项都更小，因此$\lvert x \rvert = \lvert \pi \rvert^m$由@prop:lcmp-series得出，且$m = v_K(x)$成立。若两个这样的级数和为$x$，则将它们同时乘以$\pi^{-m}$。根据第3部分，对每一个$n$，所有数字均相同。
:::

级数$\sum_{i \geq m} s_i\pi^i$是$x$关于$\pi$的**一致化子展开**，其数字为$s_i \in S$。当$\mathbb{Q}_p$且$\pi = p$时，它是 T2 中的$p$进展开。

完备性只在第 1 部分用到。若 $K$ 不完备，每个 $x \in K^\times$ 仍恰有一个展开式，但并非每个数字序列都对应 $K$ 中的一个元素。序列 @eq:lcmp-root-two 不对应任何有理数。

::: example ex:lcmp-digit-sets (两套数字)
取 $x = \frac13$∈$\mathbb{Q}_5$。用 $S = \{0, 1, 2, 3, 4\}$，首位是 2，因为 $3 \cdot 2 = 6 \equiv 1$。由 @eq:lcmp-digit-step，$x_1 = \frac15(\frac13 - 2) = -\frac13$，数字是 3；接着 $x_2 = \frac15(-\frac13 - 3) = -\frac23$，数字是 1；然后 $x_3 = \frac15(-\frac23 - 1) = -\frac13 = x_1$。各位数字是 $2, 3, 1, 3, 1, \ldots$

若用 $S = \{-2, -1, 0, 1, 2\}$，首位仍是 2，且 $x_1 = -\frac13$。现在 $x_1$ 的数字是 $-2$，并且 $x_2 = \frac15(-\frac13 + 2) = \frac13 = x$。各位数字是 $2, -2, 2, -2, \ldots$。验证：$2(1 - 5 + 25 - \cdots) = \frac{2}{1 + 5} = \frac13$。
:::

::: example ex:lcmp-f9 (一个含九个元素的剩余域)
多项式 $P = t^2 + 1$ 在 $\mathbb{F}_3$ 上不可约。设 $K$ 是 $\mathbb{F}_3(t)$ 在 $P$ 处素位上的完备化。由 @thm:labs-rational-places 和 @prop:lcmp-invariants，$P$ 是 $K$ 的一致化元，剩余域为 $\mathbb{F}_3[t]/(t^2 + 1) = \mathbb{F}_9$。九个满足 $a, b \in \mathbb{F}_3$ 的多项式 $a + bt$ 构成一个代表系。因此 $\mathcal{O}_K$ 中的每个元素都是如下形式的级数
$$ (a_0 + b_0t) + (a_1 + b_1t)P + (a_2 + b_2t)P^2 + \cdots $$
并且写法唯一。对于 $t^4$，用 $P$ 除并取余：$t^2 = P - 1$，所以 $t^4 = P^2 - 2P + 1 = 1 + P + P^2$。$t^4$ 的数字是 $1, 1, 1$，之后全为 0。对于 $\frac1t$，利用 $t \cdot t = P - 1$，所以 $\frac1t = \frac{t}{P - 1} = -t(1 + P + P^2 + \cdots)$。它的所有数字都是 $-t = 2t$。

这些数字在乘法下不封闭，因为$t \cdot t = -1 + P$。与$\mathbb{Z}_p$中的数字一样，乘积可能产生进位，尽管$K$具有特征3。@sec:lcmp-laurent找到了更合适的数字。
:::

## 整数环作为极限

$n$的前几个数字决定了$x \in \mathcal{O}_K$对$\pi^n$的类，反之亦然。因此，$\mathcal{O}_K$中的一个元素等同于一组能够相互匹配的类。$\mathcal{O}_K/\pi^n\mathcal{O}_K$环的逆极限精确地表达了这一点。其元素是满足$x_n \in \mathcal{O}_K/\pi^n\mathcal{O}_K$和$x_{n + 1} \mapsto x_n$的$(x_n)$序列。其拓扑是使得每个投影到具有离散拓扑的$\mathcal{O}_K/\pi^n\mathcal{O}_K$环上连续的最粗拓扑。

::: proposition prop:lcmp-limit ($\mathcal{O}_K$ 作为逆向极限) {lean="none: Mathlib has the adic completion of a ring, but not its link with the topology of the absolute value"}
设 $K$ 带有离散赋值，其一致化元为 $\pi$。

1. 若 $K$ 完备，则
$$ \mathcal{O}_K \to \varprojlim_n \mathcal{O}_K/\pi^n\mathcal{O}_K , \qquad x \mapsto (x \bmod \pi^n)_{n \geq 1} , $$ {#eq:lcmp-limit}
是环同构且是同胚。
2. 一般地，完备化的整数环 $\mathcal{O}_{\hat K}$ 是整数环 $\mathcal{O}_K$ 的 $\mathfrak{m}_K$-进完备化（在 @def:acmp-completion 的意义下）。
:::

::: proof
1. 该映射是环同态。若 $x$ 映射到 0，则对所有 $n$ 有 $\lvert x \rvert \leq \lvert \pi \rvert^n$，所以 $x = 0$。设 $(x_n)$ 在极限中，并从类 $x_n$ 中选取 $a_n \in \mathcal{O}_K$。对 $m \geq n$ 有 $a_m \equiv a_n \pmod{\pi^n}$，所以 $(a_n)$ 是柯西序列。它有极限 $a$，且 $a \equiv a_n \pmod{\pi^n}$，因为圆盘 $a_n + \pi^n\mathcal{O}_K$ 是闭的。所以 $a \mapsto (x_n)$。

所有满足给定项 $x_N$ 的序列 $(x_n)$ 的集合构成极限拓扑的一组基，因为项 $x_N$ 决定了它前面的各项。这类集合的原像是圆盘 $a + \pi^N\mathcal{O}_K$，而这些圆盘构成 $\mathcal{O}_K$ 拓扑的一组基。因此该映射是同胚。

2. 由 @prop:lcmp-invariants 有 $\mathcal{O}_K/\pi^n\mathcal{O}_K \cong \mathcal{O}_{\hat K}/\pi^n\mathcal{O}_{\hat K}$，且 $\pi^n\mathcal{O}_K = \mathfrak{m}_K^n$。所以 $\mathcal{O}_K$ 的 $\mathfrak{m}_K$-进完备化是 $\varprojlim \mathcal{O}_{\hat K}/\pi^n\mathcal{O}_{\hat K}$。对 $\hat K$ 应用第 1 部分。
:::

@fig:lcmp-limit 描绘了 $\mathbb{Z}_3$ 的塔。$\mathcal{O}_K$ 的一个元素是一条从最底层出发、永不结束的路径。对带 $p$-进绝对值的 $K = \mathbb{Q}$，第 2 部分说明局部环 $\mathbb{Z}_{(p)}$ 的完备化是 $\mathbb{Z}_p$。

::: figure fig:lcmp-limit {fig=t5-lcmp-limit width=0.95}
$\mathcal{O}_K/\pi^n$ 展示 $K = \mathbb{Q}_3$ 且 $n = 1, 2, 3$ 时的环。每个模 $3^n$ 的类上方都有三个模 $3^{n + 1}$ 的类。标记的路径是 $\frac14$，其类依次为 1、7、7（模 3、9、27），数字为 $1, 2, 0$。
:::

知道 $x$ 模 $\pi^n$ 的值，就等于知道 $n$ 位数字，而且各投影都是环同态。因此，$\mathcal{O}_K$ 中和或积的前 $n$ 位数字只取决于两个元素的前 $n$ 位数字。@sec:lcmp-computing 用到了这一点。

::: check chk:lcmp-expansion
1. 求$-2$在$\mathbb{Q}_5$中的各位数字，分别考察$S = \{0, 1, 2, 3, 4\}$和$S = \{-2, -1, 0, 1, 2\}$两种情况。
2. 为什么定理中的$S$必须包含 0？试取$S = \{1, 2, 3, 4, 5\}$，在$\mathbb{Q}_5$中考察元素 5。
3. 在@ex:lcmp-f9中，求$t^3$的各位数字。
:::
