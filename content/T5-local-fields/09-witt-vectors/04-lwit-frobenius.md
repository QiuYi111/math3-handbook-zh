---
title: Frobenius 与 Verschiebung
---

$x$的幽灵分量构成一个序列。如果把它移动一位会怎样？向右移和向左移都来自$W(A)$上的运算。

::: definition def:lwit-verschiebung (Verschiebung（移位）)
**Verschiebung（移位）**是映射
$$ V: W(A) \to W(A) , \qquad V(x_0, x_1, x_2, \ldots) = (0, x_0, x_1, \ldots) . $$ {#eq:lwit-verschiebung}
:::

::: lean def:lwit-verschiebung
:::

这个词是德语“移位”的意思。我们有
$$ w_0(Vx) = 0 , \qquad w_n(Vx) = \sum_{i = 1}^{n} p^ix_{i - 1}^{p^{n - i}} = p\,w_{n - 1}(x) \quad (n \geq 1) . $$ {#eq:lwit-ghost-v}
对于向左移，我们需要多项式$f_n$，满足$w_n(f_0, \dots, f_n) = w_{n + 1}(X_0, \dots, X_{n + 1})$。

::: lemma lem:lwit-frobenius (Frobenius 的多项式) {lean="none: Mathlib has the Frobenius polynomials, but not their uniqueness and their first terms"}
恰好存在一个多项式序列$f_n \in \mathbb{Z}[X_0, \dots, X_{n + 1}]$（$n \geq 0$），满足
$$ w_n(f_0, \dots, f_n) = w_{n + 1}(X_0, \dots, X_{n + 1}) \qquad \text{for all } n \geq 0 . $$ {#eq:lwit-frobenius-polynomials}
我们有$f_0 = X_0^p + pX_1$，以及对所有$n$成立的$f_n \equiv X_n^p \pmod p$。
:::

::: proof
设$R = \mathbb{Z}[X_0, X_1, \ldots]$，带同态$\varphi$，$\varphi(X_i) = X_i^p$。对$u_n = w_{n + 1}(X_0, \dots, X_{n + 1})$，递推式@eq:lwit-recursion给出$u_n \equiv \varphi(u_{n - 1})$模$p^{n + 1}$，因此也模$p^n$。于是@lem:lwit-dwork给出$f_n$。如同在@thm:lwit-integral中一样，$f_n$中只出现$X_0, \dots, X_{n + 1}$。

由@eq:lwit-recursion，$w_n(f_0, \dots, f_n) = w_{n + 1}(X_0, \dots, X_{n + 1}) \equiv w_n(X_0^p, \dots, X_n^p)$模$p^{n + 1}$。假设对$i < n$有$f_i \equiv X_i^p$模$p$。那么由@lem:lwit-congruence，对$i < n$有$p^if_i^{p^{n - i}} \equiv p^i(X_i^p)^{p^{n - i}}$模$p^{n + 1}$。其余各项给出$p^nf_n \equiv p^nX_n^p$模$p^{n + 1}$，因此$f_n \equiv X_n^p$模$p$。
:::

满足$F(x) = (f_0(x), f_1(x), \ldots)$的映射$F: W(A) \to W(A)$称为$W(A)$的 *Frobenius*。所以$w_n(Fx) = w_{n + 1}(x)$。对$a \in A$，我们写作
$$ [a] = (a, 0, 0, \ldots) \in W(A) , \qquad w_n([a]) = a^{p^n} . $$ {#eq:lwit-teichmuller}
以后会看到，当$W(\mathbb{F}_p) = \mathbb{Z}_p$时，这就是 Teichmüller 代表元。

::: proposition prop:lwit-frobenius (F、V 和 [a] 的规则) {lean="none: this library has stated only two of the rules in part 2"}
设$A$为一个环，$x, y \in W(A)$和$a, b \in A$。

1. $F$是环同态，$V$是加群同态。对每个环同态$h$，它们都与$W(h)$可交换。
2. $F(Vx) = px$，$V(F(x)y) = x\,V(y)$，以及$V(x)V(y) = p\,V(xy)$。
3. $[ab] = [a][b]$，$F([a]) = [a^p]$，以及$[a]\,(x_0, x_1, x_2, \ldots) = (ax_0, \, a^px_1, \, a^{p^2}x_2, \ldots)$。
4. 对于每一个$n \geq 1$，我们有$x = (x_0, \dots, x_{n - 1}, 0, 0, \ldots) + V^n(x_n, x_{n + 1}, \ldots)$，并且
$$ x = [x_0] + V[x_1] + \dots + V^{n - 1}[x_{n - 1}] + V^n(x_n, x_{n + 1}, \ldots) . $$ {#eq:lwit-expansion}
5. 设 $pA = 0$。则 $F(x) = (x_0^p, x_1^p, x_2^p, \ldots)$，且 $FV = VF = p$。所以
$$ px = (0, x_0^p, x_1^p, x_2^p, \ldots) . $$ {#eq:lwit-times-p}
:::

::: proof
映射$F$和$V$由各分量上的整系数多项式给出，因此它们与$W(h)$可交换。如同@thm:lwit-ring的证明，只需在$\mathbb{Z}$上取多项式环$A$来证明第 1 到 4 部分，其中$x$和$y$的分量以及元素$a, b$都是变量。在该情形下$w$是单射，我们比较两边的幽灵分量。

对于$F$，我们有$w_n(Fx) = w_{n + 1}(x)$，且$w_{n + 1}$是同态。关于$V$，见@eq:lwit-ghost-v：右边对$x$是可加的。这就得到第 1 部分。

在第二部分，$w_n(FVx) = w_{n + 1}(Vx) = p\,w_n(x)$。$V(F(x)y)$和$x\,V(y)$的虚分量，对$n = 0$都是$0$，对$n \geq 1$都是$p\,w_n(x)w_{n - 1}(y)$。用$Vx$代替$x$，得到$V(x)V(y) = V(F(Vx)y) = V(pxy) = p\,V(xy)$。

在第3部分，$w_n([a][b]) = a^{p^n}b^{p^n}$和$w_n(F[a]) = a^{p^{n + 1}}$。最后一个公式成立是因为
$$ a^{p^n}\sum_{i = 0}^{n} p^ix_i^{p^{n - i}} = \sum_{i = 0}^{n} p^i\big(a^{p^i}x_i\big)^{p^{n - i}} . $$

在第四部分，设第一个向量为$x'$，第二个向量为$V^nx''$。对$m < n$，有$w_m(x') = w_m(x)$和$w_m(V^nx'') = 0$。对$m \geq n$，有$w_m(x') = \sum_{i < n} p^ix_i^{p^{m - i}}$和$w_m(V^nx'') = p^nw_{m - n}(x'') = \sum_{i = n}^{m} p^ix_i^{p^{m - i}}$。和为$w_m(x)$。反复以$n = 1$应用此法则，得到@eq:lwit-expansion。

在第五部分，公式$F$由$f_n \equiv X_n^p$模$p$推出。向量$F(Vx)$和$V(Fx)$的分量都是$0, x_0^p, x_1^p, \ldots$，由第二部分，它们都是$px$。
:::

@fig:lwit-frobenius展示了特征$p$下各分量上的两个映射。

::: figure fig:lwit-frobenius {fig=t5-lwit-frobenius width=0.95}
环$pA = 0$的映射如下。左图：$V$把每个分量向右移一位，并在第一位放$0$。中图：$F$把每个分量取$p$次幂，位置不变。右图：两者合在一起，顺序任意，都是乘以$p$。
:::

::: example ex:lwit-two-minus-one (向量 2 和 -1 位于 $\mathbb{F}_2$)
在$W(\mathbb{F}_2)$中，映射$F$是恒等映射，因为$a^2 = a$在$\mathbb{F}_2$中成立。所以@eq:lwit-times-p说明了$2x = V(x)$。对于$x = 1$而言，这即是
$$ 2 = (0, 1, 0, 0, \ldots) . $$
设 $y = -1 = (y_0, y_1, \ldots)$。则 $y = 1 + 2y = [1] + V(y)$，且由 @prop:lwit-frobenius的第4部分可知右边为 $(1, y_0, y_1, \ldots)$。我们比较各分量：$y_0 = 1$和$y_{i + 1} = y_i$。所以
$$ -1 = (1, 1, 1, \ldots) . $$
这与$\mathbb{Z}_2$中的$-1 = 1 + 2 + 4 + \cdots$一致。注意这里$-1 \neq [-1]$，因为$[-1] = [1] = 1$。
:::

::: pitfall pit:lwit-minus (p = 2 时的符号)
对奇数$p$，在$W(A)$中有$-x = (-x_0, -x_1, \ldots)$和$-[a] = [-a]$。对$p = 2$，这两条规则一般都不成立。在$W(\mathbb{Z})$中，$[-1]$的虚分量是$-1, 1, 1, 1, \ldots$，$-1$的虚分量是$-1, -1, -1, \ldots$。
:::

::: pitfall pit:lwit-vf (当 VF 等于 p 时？)
$FV = p$对每个环$A$成立。但$VF = p$仅在$pA = 0$时成立。事实上，$VF(1) = V(1) = (0, 1, 0, \ldots)$的第一个分量是$0$，而$p = p \cdot 1$的第一个分量是$w_0(p) = p$。
:::

## 理想 $V^nW(A)$

由@eq:lwit-expansion可知，$V^nW(A)$中的向量是那些具有$x_0 = \dots = x_{n - 1} = 0$的向量。这是$W(A) \to W_n(A)$的核。所以
$$ W(A) \supseteq VW(A) \supseteq V^2W(A) \supseteq \cdots , \qquad W(A)/V^nW(A) \cong W_n(A) $$ {#eq:lwit-ideals}
是一串理想，其交集为$0$。由$V^nx \mapsto x_0$，商$V^nW(A)/V^{n + 1}W(A)$同构于$A$的加法群。@fig:lwit-ring展示了这一串理想。

::: figure fig:lwit-ring {fig=t5-lwit-ring width=0.95}
理想$V^nW(A)$如同嵌套的盒子，用于容纳$n = 0, 1, 2, 3$。每一步的商群都是$A$。括号显示环$W_1(A) = A$、$W_2(A)$和$W_3(A)$是$W(A)$的商环。
:::

带上$x \in W(A)$的商$V^nW(A)/V^{n + 1}W(A)$的乘法，一般不是带上$x_0$的乘法。由$x\,V^n(y) = V^n(F^n(x)y)$可见，它是带上$w_n(x)$的乘法；若$pA = 0$，它就是$x_0^{p^n}$。

就@eq:lwit-expansion而言，每个向量都是$x = \sum_{i \geq 0} V^i[x_i]$。总和是无穷的，这意味着$x$与前$i = n - 1$项的部分和相差一个$V^nW(A)$中的元素，对每一个$n$都成立。

::: check chk:lwit-frobenius
1. 在$W(\mathbb{F}_p)$中计算$V(1)$、$V(1)^2$和$pV(1)$。
2. 设$p = 3$。求$3$和$9$在$W(\mathbb{F}_3)$中的分量，以及$3$在$W(\mathbb{Z})$中的前两个分量。
3. 证明对每个$A$，$V$是单射。若$pA = 0$，什么时候$F$是单射？
:::
