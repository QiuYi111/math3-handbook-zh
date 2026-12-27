---
title: 极限引理
---

$\Delta_2$ 集合的另一种描述不需要预言机：一个程序反复猜测，并只改变有限多次主意。

::: definition def:ahier-limit-computable (极限可计算)
总函数 $f \colon \mathbb{N} \to \mathbb{N}$ 称为**极限可计算**的，如果存在总可计算函数 $g \colon \mathbb{N}^2 \to \mathbb{N}$，使对每个 $x$ 都有 $f(x) = \lim_{s \to \infty} g(x, s)$。一个集合称为极限可计算的，如果它的特征函数是极限可计算的。
:::

::: lean def:ahier-limit-computable
:::

停机集是极限可计算的。当 $P_e$ 在 $e$ 上于 $s$ 步内停机时，令 $g(e, s) = 1$；否则令 $g(e, s) = 0$。猜测至多改变一次，其极限是 $\chi_K(e)$。

::: theorem thm:ahier-limit (极限引理) {lean="none: the proof needs the use principle, which this library has not stated yet"}
对于一个集合$A \subseteq \mathbb{N}$，下列条件等价：

1. $A$ 是 $\Delta_2$；
2. $A \le_T \emptyset'$;
3. $A$ 是极限可计算的。
:::

::: proof
($1 \Leftrightarrow 2$) 这就是 @thm:ahier-post 在 $n = 1$ 时的第3部分。

（$2 \Rightarrow 3$）由@prop:ahier-empty-jump和@prop:ahier-preorder可知，$A \le_T K$；让预言程序$e$在预言$K$的帮助下计算$\chi_A$。设$K[s]$为满足$P_d$在$d$上于$s$步内终止的所有$d < s$的集合。这些有限集合随着并集$K$而增大。设$g(x, s)$为程序$e$在$x$上使用预言$K[s]$时，若在$s$步内终止则输出的结果，否则为$0$。固定$x$。使用预言$K$的运行在某些$t$步内终止，并且仅询问不超过某个$u$的数。存在一个$s_0 \ge t$，使得对所有$s \ge s_0$都有$K[s] \cap \{ 0, \dots, u - 1 \} = K \cap \{ 0, \dots, u - 1 \}$。对于这样的$s$，有$g(x, s) = \chi_A(x)$由@prop:ahier-use得出。

($3 \Rightarrow 1$) 若 $\chi_A = \lim_s g(\cdot, s)$，则
$$ x \in A \iff \exists s \, \forall t \ge s \; g(x, t) = 1, \qquad x \notin A \iff \exists s \, \forall t \ge s \; g(x, t) = 0 . $$
所以 $A$ 既是 $\Sigma_2$，也是 $\Pi_2$。
:::

## $\Pi_2$ 集合的猜测

$\mathrm{Tot}$ 不是 $\Delta_2$（@sec:ahier-post），所以它的任何猜测都不收敛。但它有另一种猜测。令 $\ell(e, s)$ 为最大的 $n \le s$，使 $P_e$ 在每个输入 $x < n$ 上都在 $s$ 步内停机。若 $\ell(e, s) > \ell(e, s - 1)$，则称阶段 $s \ge 1$ 是扩张的。

::: algorithm alg:ahier-limit (全性的猜测)
输入：程序 $P_e$ 和阶段 $s$。输出：$1$ 或 $0$。

1. 计算 $\ell(e, s)$ 和 $\ell(e, s - 1)$，在输入 $0, 1, 2, \dots$ 上运行 $P_e$，直到某个输入未及时停机。
2. 若$s \ge 1$且$\ell(e, s) > \ell(e, s - 1)$，则输出$1$；否则输出$0$。
:::

```go file=examples/F5/hier/limit.go region=guess
if s > 0 && Length(p, s) > Length(p, s-1) {
    return 1
}
return 0
```

::: proposition prop:ahier-expansionary (扩张阶段) {lean="none: the proof is long and is left to a later pass"}
$e \in \mathrm{Tot}$ 当且仅当 @alg:ahier-limit 的猜测在无穷多个阶段取值为 $1$。
:::

::: proof
$\ell(e, s)$ 在 $s$ 中永不下降。若 $P_e$ 是全函数且给出 $n$，令 $s \ge n$ 界定小于 $n$ 的输入上的停机时间。那么 $\ell(e, s) \ge n$，所以 $\ell$ 无界上升，并在无穷多个阶段上升。若 $P_e$ 在 $x_0$ 上不停机，则 $\ell(e, s) \le x_0$，所以它至多上升 $x_0$ 次。
:::

这是 $\Pi_2$ 形式 $\forall s \, \exists t > s \, g(e, t) = 1$。@fig:ahier-limit 比较了两种猜测。倒计时程序 $P_{1298} = \mathrm{dec}(1, 3), \mathrm{dec}(0, 1)$ 对 $x$ 经过 $2x + 1$ 步停机，所以它的猜测在奇数阶段为 $1$。程序 `Three`$= \mathrm{dec}(1, 5), \mathrm{dec}(1, 5), \mathrm{dec}(1, 5), \mathrm{dec}(0, 4)$ 对 $0$、$1$、$2$ 分别经过 $1$、$2$、$3$ 步停机，而对更大的输入则循环不停。

::: figure fig:ahier-limit {fig=f5-ahier-limit width=1.0}
上图：$e \in K$ 的猜测：$P_2$ 在阶段 $1$ 变为 $1$，在阶段 $749$ 变为 $P_{374}$，而 $P_{22}$ 保持为 $0$。下图：关于全性的猜测，分别对应 $P_{1298}$ 和 `Three`。
:::

::: check chk:ahier-limit
1. 给出 $\overline{K}$ 的一个猜测。它最多能改变多少次？
2. 对于 $P_{22} = \mathrm{dec}(0, 1)$，$\ell(22, s)$ 是多少？
3. 为何@thm:ahier-limit的证明选用$s_0 \ge t$？
:::
