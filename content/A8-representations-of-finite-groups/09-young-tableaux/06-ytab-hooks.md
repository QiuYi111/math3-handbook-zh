---
title: 钩长公式
---

次数$f^\lambda$计算标准杨表的个数，而@sec:symr-lattice的递推关系逐层计算它。本节给出 Frame、Robinson 和 Thrall 发现的闭式公式，以及 Greene、Nijenhuis 和 Wilf 给出的概率证明。

## 钩子

记$(i, j)$为图中第$i$行第$j$列的方格。

::: definition def:ytab-hook (钩长)
设$\lambda$是分拆，$(i, j)$是$\lambda$的方格。$(i, j)$的钩（hook）是由满足$j' \ge j$的方格$(i, j')$和满足$i' \ge i$的方格$(i', j)$构成的集合。**钩长**$h(i, j)$是钩中方格的个数：
$$ h(i, j) = (\lambda_i - j) + (\lambda'_j - i) + 1 . $$
:::

::: lean def:ytab-hook
:::

这两项分别计算$(i, j)$右边的方格数和它下方的方格数。一个方格满足$h(i, j) = 1$当且仅当它是角格。关于对角线的反射把$\lambda$中$(i, j)$的钩映到$\lambda'$中$(j, i)$的钩。@fig:ytab-hooks显示了$(4, 3, 2, 1)$的钩长。

::: figure fig:ytab-hooks {fig=a8-ytab-hooks width=0.95}
$(4, 3, 2, 1)$的钩长，写在方格中。阴影方格构成$(1, 2)$的钩，其长度为$5$。十个钩长的乘积是$4725$。
:::

## 钩游走

令$F(\lambda) = n!/\prod h(i, j)$，其中$\lambda \vdash n$，且$F(\emptyset) = 1$。我们想证明$F(\lambda) = f^\lambda$。由@sec:symr-lattice，$f^\lambda$由$f^\emptyset = 1$以及关于$\lambda$的角$c$的递推式$f^\lambda = \sum_c f^{\lambda - c}$决定，其中$\lambda - c$是$\lambda$去掉$c$所得。因此只需证明
$$ \sum_c \frac{F(\lambda - c)}{F(\lambda)} = 1 . $$ {#eq:ytab-hook-sum}
Greene、Nijenhuis 和 Wilf 发现了这些数之和为$1$的原因：它们是随机游走终点取到各处的概率。

在$\lambda$上的钩游走先选取$\lambda$的一个方格，每个方格被选中的概率为$1/n$。当方格$(a, b)$不是角格时，它移到其钩中其余$h(a, b) - 1$个方格之一，每个方格被选中的概率为$1/(h(a, b) - 1)$。每次移动都向右或向下，因此游走终止于一个角格。@fig:ytab-hook-walk显示了一次游走。

::: figure fig:ytab-hook-walk {fig=a8-ytab-hook-walk width=0.95}
在$(4, 3, 2, 1)$上的一次钩游走。它从$(1, 1)$出发，沿$(1, 1)$的钩走到$(1, 3)$，再沿$(1, 3)$的钩走到角格$(2, 3)$。其概率为$\frac{1}{10} \cdot \frac{1}{6} \cdot \frac{1}{2}$。
:::

::: theorem thm:ytab-hook-length (钩长公式) {lean="none: Mathlib does not have the hook length formula, and its proof is long and left to a later pass"}
对于$n$的每个分拆$\lambda$，
$$ f^\lambda = \frac{n!}{\prod_{(i, j) \in \lambda} h(i, j)} . $$ {#eq:ytab-hook-length}
:::

::: proof
固定一个角格$c = (\alpha, \beta)$。去掉$c$后，因子$n!$变为$(n - 1)!$，钩长$h(\alpha, \beta) = 1$消失，第$\alpha$行和第$\beta$列的钩长都减少$1$。其余钩长不变。因此
$$ \frac{F(\lambda - c)}{F(\lambda)} = \frac{1}{n}\prod_{i < \alpha}\Big(1 + \frac{1}{h(i, \beta) - 1}\Big)\prod_{j < \beta}\Big(1 + \frac{1}{h(\alpha, j) - 1}\Big) . $$ {#eq:ytab-hook-ratio}
我们证明这正是游走终止于$c$的概率。于是@eq:ytab-hook-sum成立，因为游走总终止于一个角格；再由对$n$的归纳，得$F(\lambda) = f^\lambda$。

一条路径走向$c$，访问行集合$A$和列集合$B$，满足$\max A = \alpha$和$\max B = \beta$，并从$(\min A, \min B)$出发。设$p(A, B)$为路径从$(a, b) = (\min A, \min B)$出发，访问行集合$A$和列集合$B$，最终到达$c$的概率。我们断言
$$ p(A, B) = \prod_{i \in A, i \ne \alpha}\frac{1}{h(i, \beta) - 1}\prod_{j \in B, j \ne \beta}\frac{1}{h(\alpha, j) - 1} . $$
我们对$|A| + |B|$进行归纳。若$A = \{\alpha\}$且$B = \{\beta\}$，路径从$c$出发并终止，两边均为$1$。否则$(a, b) \ne c$，第一次移动会进入$A$的下一行、第$b$列，或进入$B$的下一列、第$a$行。所以
$$ p(A, B) = \frac{1}{h(a, b) - 1}\big(p(A \setminus \{a\}, B) + p(A, B \setminus \{b\})\big) , $$
当$a = \alpha$或$b = \beta$时，省略一项。由归纳假设，括号中的第一项是$p(A, B)$乘以$h(a, \beta) - 1$，第二项是$p(A, B)$乘以$h(\alpha, b) - 1$。由钩长公式，
$$ h(a, \beta) + h(\alpha, b) = h(a, b) + h(\alpha, \beta) = h(a, b) + 1 . $$
所以括号内的值为$p(A, B)\,(h(a, b) - 1)$，结论得证。若省略一项，同样的计数仍然成立，因为此时$h(a, \beta) - 1 = h(a, b) - 1$或$h(\alpha, b) - 1 = h(a, b) - 1$。

现在将$\frac{1}{n}p(A, B)$对所有满足$\alpha \in A$的$A \subseteq \{1, \dots, \alpha\}$和满足$\beta \in B$的$B \subseteq \{1, \dots, \beta\}$求和。展开@eq:ytab-hook-ratio的乘积，得到相同的和。
:::

这是**钩长公式**。对于$\lambda = (3, 2)$，钩长为$4, 3, 1$和$2, 1$，所以$f^{(3, 2)} = 120/24 = 5$，即@fig:ytab-opening的五个表。对于$(4, 3, 2, 1)$，@fig:ytab-hooks给出$f^{(4, 3, 2, 1)} = 10!/4725 = 768$。这是$n = 10$的最大$f^\lambda$。该公式也表明$f^{\lambda'} = f^\lambda$，因为$\lambda'$的钩长就是$\lambda$的钩长。

## 计算次数

::: algorithm alg:ytab-hook (用钩长公式计算次数)
输入：一个划分$\lambda$，大小为$n$。输出：$f^\lambda$。

1. 对每个方格$(i, j)$，计算$h(i, j) = (\lambda_i - j) + (\lambda'_j - i) + 1$。
2. 返回$n!$除以所有$h(i, j)$的乘积。
:::

```go file=examples/A8/young/young.go region=hook
f := new(big.Int).MulRange(1, int64(size(lam)))
p := big.NewInt(1)
for _, row := range Hooks(lam) {
    for _, h := range row {
        p.Mul(p, big.NewInt(int64(h)))
    }
}
f.Quo(f, p)
```

程序使用大整数，因为当$n \ge 21$时，$n!$会溢出$64$位。测试检查$f^{(3, 2)} = 5$、$f^{(4, 3, 2, 1)} = 768$，@alg:ytab-standard的计数，以及@prop:ytab-sum-squares在$n = 10$时的情形。

::: check chk:ytab-hooks
1. 求$(2, 2, 1)$的钩长，并求$f^{(2, 2, 1)}$。
2. 使用公式来证明$f^{(n - 1, 1)} = n - 1$。
3. 在@fig:ytab-hook-walk中，从$(1, 1)$出发的游走第一步到达$(1, 3)$的概率是多少？
:::
