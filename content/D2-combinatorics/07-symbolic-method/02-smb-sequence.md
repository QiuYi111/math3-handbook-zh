---
title: 序列
---

一个字词是字母的序列，一个组合是各部分的序列，一个条带的铺砖是瓷砖的序列。序列构造一次就涵盖这几种情形。它在生成函数上的运算就是形式几何级数$1/(1 - A)$，本节用它来计数带各种限制条件的组合。

## 序列的构造

::: definition def:smb-sequence (序列构造)
设$\mathcal{B}$是一个没有大小为0的对象的类。**序列构造**$\operatorname{SEQ}(\mathcal{B})$是由所有有限序列$(\beta_1, \dots, \beta_k)$组成的类，其中$k \ge 0$，且每个$\beta_i \in \mathcal{B}$，大小为$\lvert \beta_1 \rvert + \dots + \lvert \beta_k \rvert$。因此
$$ \operatorname{SEQ}(\mathcal{B}) = \mathcal{E} + \mathcal{B} + \mathcal{B} \times \mathcal{B} + \mathcal{B} \times \mathcal{B} \times \mathcal{B} + \cdots . $$
:::

::: lean def:smb-sequence
:::

空序列，即$k = 0$的情形，是大小为0的对象。条件$b_0 = 0$是必需的。如果$\mathcal{B}$有一个大小为0的对象$\varepsilon$，那么序列$(\varepsilon)$、$(\varepsilon, \varepsilon)$、$(\varepsilon, \varepsilon, \varepsilon)$等等的大小都是0，这样$\operatorname{SEQ}(\mathcal{B})$就不是组合类了。

::: theorem thm:smb-sequence (序列的构造) {lean="none: needs `Nat.card` of the fibers of lists of an infinite class, long"}
设$\mathcal{B}$是一个具有$b_0 = 0$的类。则$\operatorname{SEQ}(\mathcal{B})$是一个类，其生成函数是
$$ \operatorname{SEQ}(\mathcal{B})(x) = \frac{1}{1 - B(x)} . $$ {#eq:smb-sequence}
:::

::: proof
由于$b_0 = 0$，$\mathcal{B}$中每个对象的大小至少为1，所以大小为$n$的序列最多有$n$项。因此，大小为$n$的序列落在有限个乘积$\mathcal{B}^k$（其中$k \le n$）的并集里，只有有限多个。由@thm:smb-sum-product可知，含$k$项的序列的生成函数为$B(x)^k$。由于$B(x)^k$中没有次数低于$x^k$的项，和$\sum_{k \ge 0} B(x)^k$是形式幂级数，其中$x^n$的系数是对满足$k \le n$的有限个项求和。它是$1 - B(x)$的逆，正如@thm:geometric-series-formal中的形式几何级数；这是因为$(1 - B) \sum_{k=0}^{K} B^k = 1 - B^{K+1}$在次数低于$x^{K+1}$时与1一致。
:::

以由$m$个字母组成的字母表上的字词构成的类为$\operatorname{SEQ}(\mathcal{Z} + \dots + \mathcal{Z})$，所以其生成函数为$1/(1 - mx)$，长度为$n$的字词有$m^n$个。@sec:tfm-automata中的正则语言由字母出发，经和、积以及序列构造得到，这也是它们的生成函数是有理函数的一个原因。

## 组合

::: definition def:smb-composition (组合)
**整数的一个组合** $n \ge 0$ 是一个由正整数组成的序列 $(c_1, \dots, c_k)$，满足 $c_1 + \dots + c_k = n$。这些 $c_i$ 是它的部分，而 $k$ 是部分的个数。
:::

::: lean def:smb-composition
:::

一个划分是忽略部分顺序的组合。3 的组合有 $3$、$2 + 1$、$1 + 2$ 和 $1 + 1 + 1$，而 3 只有三个划分。@fig:smb-compositions 画出了 4 的组合。

::: figure fig:smb-compositions {fig=d2-smb-compositions width=0.85}
4 的 8 个组合可以画成一条由 4 个单位方块组成的带子，被切成若干块。每一块是一个部分，都有自己的颜色。一个组合就是在方块之间 3 个缝隙中选择几处切开的方案，因此共有 $2^3$ 种。
:::

::: proposition prop:smb-compositions (计数组合) {lean="none: this library has only the number of all compositions, not the generating function"}
设 $S$ 是一个正整数集合，设 $c_S(n)$ 是把 $n$ 写成各部分都属于 $S$ 的组合的个数。那么
$$ \sum_{n \ge 0} c_S(n) \, x^n = \frac{1}{1 - \sum_{s \in S} x^s} . $$ {#eq:smb-compositions}
当 $S$ 是所有正整数的集合时，这个级数是 $(1 - x)/(1 - 2x)$，而 $n \ge 1$ 有 $2^{n-1}$ 个组合。其中恰好有 $\binom{n-1}{k-1}$ 个组合由 $k$ 个部分组成。
:::

::: proof
设$\mathcal{I}_S$是$S$中整数构成的类，其中每个元素$s$的大小为$s$。类的生成函数是$\sum_{s \in S} x^s$，各部件属于$S$的组合构成$\operatorname{SEQ}(\mathcal{I}_S)$。所以@eq:smb-compositions就是@eq:smb-sequence。对于所有正整数，$\sum_{s \ge 1} x^s = x/(1 - x)$，并且
$$ \frac{1}{1 - \frac{x}{1 - x}} = \frac{1 - x}{1 - 2x} = 1 + \sum_{n \ge 1} 2^{n-1} x^n . $$
由 $k$ 个部分组成的组合类是 $\mathcal{I}^k$，它的级数是 $x^k/(1 - x)^k$；根据 @eq:gf-negative-powers，它的 $x^n$ 的系数是 $\binom{n-1}{k-1}$。
:::

@fig:smb-compositions 的图不用级数就给出了同样的计数结果。一个 $n$ 的组合就是在这条带子的 $n - 1$ 个缝隙中选取若干处切开的方案，而由 $k$ 个部分组成的组合就是选取 $k - 1$ 处切开。当各部分受到限制时，级数才真正发挥作用。

- 各部分属于 $\{1, 2\}$ 时：级数是 $1/(1 - x - x^2)$，个数是斐波那契数 $F_{n+1}$。它们也是用正方形和骨牌铺满 $1 \times n$ 条带的方法，又是 $2 \times n$ 条带的多米诺骨牌铺法，也就是 @prop:tfm-domino-2n。
- 各部分都是奇数时：$\sum_{s \text{ odd}} x^s = x/(1 - x^2)$，级数是 $(1 - x^2)/(1 - x - x^2)$。它的系数在 $n \ge 1$ 时为 $F_n$，这一点由 @exr:smb-odd-parts 请你证明。
- 各部分至少为 2 时：级数是 $(1 - x)/(1 - x - x^2)$，在 $n \ge 2$ 时个数为 $F_{n-1}$。

## 受限序列

$\operatorname{SEQ}$ 的变体固定了项数。恰好由 $k$ 项组成的序列构成的类 $\operatorname{SEQ}_k(\mathcal{B}) = \mathcal{B}^k$ 的级数是 $B(x)^k$，而 $\operatorname{SEQ}_{\ge k}(\mathcal{B})$ 的级数是 $B(x)^k/(1 - B(x))$。所以正整数构成的类 $\mathcal{I}$ 是 $\operatorname{SEQ}_{\ge 1}(\mathcal{Z})$，其级数为 $x/(1 - x)$：一个整数就是一个非空的单位序列。这个构造可以嵌套。一个组合是 $\operatorname{SEQ}(\operatorname{SEQ}_{\ge 1}(\mathcal{Z}))$，而 @prop:smb-compositions 的级数就是把运算 $1/(1 - A)$ 作用于 $A = x/(1 - x)$ 的结果。

在 $\{0, 1\}$ 上且没有两个相邻的 1 的字，可以写成若干个块 $0$ 和 $10$ 组成的序列，后面还可以再加一个 $1$。所以这个类 $\operatorname{SEQ}(\mathcal{Z} + \mathcal{Z}^2) \times (\mathcal{E} + \mathcal{Z})$ 的级数是 $(1 + x)/(1 - x - x^2)$。第 6 章用转移矩阵得到了同样的级数。这里的描述本身就是证明，不需要选择状态。

::: check chk:smb-sequence
1. 把 6 写成各部分都属于 $\{1, 3\}$ 的组合，有多少个？
2. 把 7 写成恰好由 3 部分组成的组合，有多少个？
3. 用构造法描述在 $\{a, b\}$ 上、其中每一段连续的 $a$ 长度都是偶数的字，并求出它们的级数。
:::
