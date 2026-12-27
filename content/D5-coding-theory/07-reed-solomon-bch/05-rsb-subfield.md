---
title: 子域子码与迹
---

里德-所罗门码需要很多字母。对于二元信道，我们可以只保留字母为0和1的码字。

## 小域上的词

::: definition def:rsb-subfield-subcode (子域子码)
设$C$是长度为$n$、定义在$\mathbb{F}_{q^m}$上的线性码。其在$\mathbb{F}_q$上的**子域子码**为
$$ C|_{\mathbb{F}_q} = C \cap \mathbb{F}_q^n . $$
:::

::: lean def:rsb-subfield-subcode
:::

这是一个在 $\mathbb{F}_q$ 上的线性码。如果它不是 $\{0\}$，其最小距离至少与 $C$ 的一样大。这个码有多大？

::: proposition prop:rsb-subfield-dimension (子域子码的维数) {lean="none: needs a check matrix that is expanded over the subfield and a rank bound over two fields; the proof is long"}
设 $C$ 是 $\mathbb{F}_{q^m}$ 上的 $[n, k]$ 码。则
$$ n - m(n - k) \le \dim_{\mathbb{F}_q} C|_{\mathbb{F}_q} \le k . $$ {#eq:rsb-subfield-dimension}
:::

::: proof
设 $H$ 是 $C$ 的校验矩阵，有 $n - k$ 行；设 $\beta_1, \dots, \beta_m$ 是 $\mathbb{F}_{q^m}$ 在 $\mathbb{F}_q$ 上的一组基。把 $H$ 的一行写成 $\sum_s \beta_s h^{(s)}$，其中 $h^{(s)} \in \mathbb{F}_q^n$。对 $x \in \mathbb{F}_q^n$，该行与 $x$ 的乘积为 $\sum_s (h^{(s)} \cdot x) \beta_s$。它恰好当 $m$ 个方程 $h^{(s)} \cdot x = 0$ 成立时为0。所以 $C|_{\mathbb{F}_q}$ 由 $m(n - k)$ 个在 $\mathbb{F}_q$ 上的线性方程给出，其维数至少为 $n - m(n - k)$。

为求上界，取 $\mathbb{F}_q^n$ 中在 $\mathbb{F}_q$ 上线性无关的字。某个满阶方子阵的行列式非零，并且这个事实在更大的域中不变。所以这些字在 $C$ 中线性无关，其个数至多为 $k$。
:::

::: proposition prop:rsb-bch-subfield (里德-所罗门码中的BCH码) {lean="none: rests on thm:rsb-cyclic-rs"}
设 $n = q^m - 1 \ge 2$，设 $\alpha$ 生成 $\mathbb{F}_{q^m}^\times$，并设 $2 \le \delta \le n$。长度为 $n$、在 $\mathbb{F}_q$ 上、设计距离为 $\delta$ 的 BCH 码，是以 $1, \alpha, \dots, \alpha^{n-1}$ 为点的 $\operatorname{RS}_{q^m}[n, n - \delta + 1]$ 的子域子码。
:::

::: proof
设 $c \in \mathbb{F}_q^n$。由 @thm:rsb-cyclic-rs 和 @thm:cycc-zeros，$c$ 属于里德-所罗门码，恰好当对 $j = 1, \dots, \delta - 1$ 有 $c(\alpha^j) = 0$。由 @prop:ffc-conjugate-spectrum，对 $\mathbb{F}_q$ 上字的变换有 $C_{qj} = C_j^q$。于是对所有 $j$，只要它在陪集 $K_1, \dots, K_{\delta - 1}$ 中，就有 $c(\alpha^j) = 0$。这说明 $c$ 属于 BCH 码。反过来显然成立，因为这些陪集包含 $1, \dots, \delta - 1$。
:::

@fig:rsb-subfield 对长度为15的两种维数作了比较。

::: figure fig:rsb-subfield {fig=d5-rsb-subfield width=1}
$\operatorname{RS}_{16}[15, k]$ 中的二元字。对每个 $k$，浅色条是 $\mathbb{F}_{16}$ 上的维数 $k$，深色条是二元子码在 $\mathbb{F}_2$ 上的维数。
:::

当 $k = 11$ 时，有 $\delta = 5$，而二元子码是 $[15, 7, 5]$ 码。该界 $n - m(n - k) = 15 - 16$ 在这里不起作用。共轭零点使 BCH 码比一般界所示的大。

## 对偶码的迹

对 $\mathbb{F}_{q^m}$ 上的字 $y = (y_1, \dots, y_n)$，令 $\operatorname{Tr}(y) = (\operatorname{Tr}(y_1), \dots, \operatorname{Tr}(y_n))$，其中各项是 @eq:ffc-trace 中元素从 $\mathbb{F}_{q^m}$ 到 $\mathbb{F}_q$ 的迹。对 $\mathbb{F}_{q^m}$ 上的线性码 $D$，集合 $\operatorname{Tr}(D) = \{\operatorname{Tr}(y) : y \in D\}$ 是 $\mathbb{F}_q$ 上的线性码。

::: theorem thm:rsb-delsarte (Delsarte定理) {lean="none: needs the trace form between the two fields and a dual space argument over both fields; the proof is long"}
设 $C$ 是长度为 $n$、在 $\mathbb{F}_{q^m}$ 上的线性码。则
$$ \bigl( C|_{\mathbb{F}_q} \bigr)^{\perp} = \operatorname{Tr}(C^{\perp}) . $$ {#eq:rsb-delsarte}
左边的对偶在$\mathbb{F}_q^n$中取，右边的对偶在$\mathbb{F}_{q^m}^n$中取。
:::

::: proof
我们证明$\operatorname{Tr}(C^{\perp})$在$\mathbb{F}_q^n$中的对偶是$C|_{\mathbb{F}_q}$。取对偶（@prop:lcod-double-dual）即得结论。

对于$x \in \mathbb{F}_q^n$和$y \in \mathbb{F}_{q^m}^n$，迹是$\mathbb{F}_q$-线性的，所以
$$ x \cdot \operatorname{Tr}(y) = \sum_i x_i \operatorname{Tr}(y_i) = \operatorname{Tr}(x \cdot y) . $$ {#eq:rsb-trace-dot}
若$x \in C|_{\mathbb{F}_q}$且$y \in C^{\perp}$，则右边为$\operatorname{Tr}(0) = 0$。所以$x$与$\operatorname{Tr}(C^{\perp})$正交。

反过来，设$x \in \mathbb{F}_q^n$与$\operatorname{Tr}(C^{\perp})$正交，并设$y \in C^{\perp}$。对每个$\lambda \in \mathbb{F}_{q^m}$，词$\lambda y$也在$C^{\perp}$中。所以对所有$\lambda$都有$\operatorname{Tr}(\lambda (x \cdot y)) = 0$。由@thm:ffc-trace-functionals，只有$a = 0$能给出这个线性泛函$\lambda \mapsto \operatorname{Tr}(a \lambda) = 0$。所以$x \cdot y = 0$。这对所有$y \in C^{\perp}$都成立，因此$x \in (C^{\perp})^{\perp} = C$。
:::

::: example ex:rsb-trace-dual (二重纠错码的对偶码)
设$C = \operatorname{RS}_{32}[31, 27]$，其点为$\alpha^0, \dots, \alpha^{30}$。由@thm:rsb-cyclic-rs，它的校验矩阵以$(\alpha^{ij})_i$为行，其中$j = 1, 2, 3, 4$。因此$[31, 21, 5]$码的对偶码就是这样的词：它们的字母满足如下条件
$$ \operatorname{Tr}(a_1 X + a_2 X^2 + a_3 X^3 + a_4 X^4) \qquad (X = \alpha^i) . $$
有$\operatorname{Tr}(z^2) = \operatorname{Tr}(z)$，且每个元素都是平方。所以可把$a_2 X^2$和$a_4 X^4$移到第一项。这些词形如$\operatorname{Tr}(aX + bX^3)$，其中$a, b \in \mathbb{F}_{32}$。这样的词有$2^{10}$个，正如维数$31 - 21 = 10$所要求。
:::

## 交替码与戈帕码

GRS码的子域子码称为交替码。它的点和乘数可自由选择，所以比BCH码多得多。戈帕码属于这一族：取$\mathbb{F}_{q^m}$上的多项式$G$，它不在点$\alpha_i$上取零，并用它作为乘数。当$c_i/(x - \alpha_i)$之和模$G$为0时，词$c \in \mathbb{F}_q^n$属于戈帕码。[@macwilliams1977]的第12章研究了它们。它们与第8章共用多项式方法。

::: check chk:rsb-subfield
1. 设$C$是$\mathbb{F}_{q^m}$上长度为$n$的重复码。求$C|_{\mathbb{F}_q}$和$\operatorname{Tr}(C)$。
2. @prop:rsb-subfield-dimension对$\operatorname{RS}_{16}[15, 13]$的二元子码给出什么界？真实维数是多少？
3. @thm:rsb-delsarte的证明中，哪里用到$C^{\perp}$对$\mathbb{F}_{q^m}$中所有元素的乘法都封闭？
:::
