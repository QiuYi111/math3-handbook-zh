---
title: Banach 极限（上确界意义）
---

第4.1节要求将极限从$c$扩展到$\ell^\infty$，使用范数$1$。@thm:hahn-norming立即给出了一个例子。巴拿赫提出了更多要求：一种函数，它为每一列有界序列赋予一个极限，并保持对所有有界序列都成立的极限性质[@banach1932]。

## 定义

设$S^*$为$\ell^\infty$上的左移算子，因此$S^* (x_1, x_2, \ldots) = (x_2, x_3, \ldots)$，如第3章所述。当$x_k \ge 0$对所有$k$成立时，写出$x \ge 0$，并令$\mathbf{1} = (1, 1, \ldots)$。

::: definition def:hahn-banach-limit (Banach 极限（定义）)
一个**巴拿赫极限**是定义在$\ell^\infty$上的线性泛函$L$，具有以下三个性质：

1. $L(S^* x) = L(x)$ 对应每个 $x \in \ell^\infty$；
2. $L(x) \ge 0$ 对应每个 $x \ge 0$；
3. $L(\mathbf{1}) = 1$.
:::

::: lean def:hahn-banach-limit
:::

普通极限具有$c$中的三个性质。性质1说明第一项无关紧要。性质2在$x_k \le y_k$对所有$k$成立时给出$L(x) \le L(y)$。

## 存在性

::: theorem thm:hahn-banach-limit-exists (Banach极限存在)
存在 Banach 极限。每个 Banach 极限$L$都满足
$$ \liminf_k x_k \le L(x) \le \limsup_k x_k \qquad \text{for each } x \in \ell^\infty . $$
因此对每个$x \in c$都有$L(x) = \lim_k x_k$，$L$有界，且$\lVert L \rVert = 1$。
:::

::: proof
对于$x \in \ell^\infty$，设$A_n x = (x_1 + \dots + x_n)/n$为前$n$项的平均值，且
$$ p(x) = \limsup_n A_n x . $$
每一个$|A_n x| \le \lVert x \rVert_\infty$，所以$p(x)$是一个实数。每一个$A_n$都是线性的，所以$p$是次线性的，根据@def:hahn-sublinear之后的说明。将@thm:hahn-dominated应用于$M = \{0\}$和$f = 0$。得到一个在$\ell^\infty$上的线性$L$，满足$L \le p$，因此$-p(-x) \le L(x) \le p(x)$成立。

我们逐条验证这三个性质。对每个$x$，
$$ A_n (S^* x - x) = \frac{(x_2 + \dots + x_{n+1}) - (x_1 + \dots + x_n)}{n} = \frac{x_{n+1} - x_1}{n} , $$
它趋近于$0$。因此$p(S^* x - x) = 0$和$p(x - S^* x) = 0$，且两个界限都给出$L(S^* x - x) = 0$。若$x \ge 0$，则$A_n(-x) \le 0$，所以$L(-x) \le p(-x) \le 0$和$L(x) \ge 0$。最后对每个$n$有$A_n \mathbf{1} = 1$，因此$p(\mathbf{1}) = 1 = -p(-\mathbf{1})$和$L(\mathbf{1}) = 1$。

现在设$L$为任一Banach极限，设$x \in \ell^\infty$，设$s > \limsup_k x_k$。则对所有$k > N$，存在$N$使得$x_k \le s$成立。序列$(S^*)^N x$的项为$x_{N+1}, x_{N+2}, \ldots$，所以$s \mathbf{1} - (S^*)^N x \ge 0$。由性质1、2和3得$L(x) = L((S^*)^N x) \le s$。因此$L(x) \le \limsup_k x_k$。对$-x$施加相同的上界得到$L(x) \ge \liminf_k x_k$。对于$x \in c$，两个上界都等于$\lim_k x_k$。它们也给出$|L(x)| \le \lVert x \rVert_\infty$和$L(\mathbf{1}) = 1$，所以$\lVert L \rVert = 1$。
:::

::: lean thm:hahn-banach-limit-exists
:::

证明中构造的 Banach 极限满足更强的界$\liminf_n A_n x \le L(x) \le \limsup_n A_n x$，因为$L \le p$。因此，它给每个平均值收敛的序列赋予其平均值的极限$\lim_n A_n x$。例如，$x = (1, 0, 1, 0, \ldots)$的平均值趋于$\frac12$，如@fig:hahn-banach-limit所示，因此$L(x) = \frac12$。事实上，每个 Banach 极限在$x$处的值都是$\frac12$（@exr:hahn-banach-limit-alternating）。

::: figure fig:hahn-banach-limit {fig=n7-hahn-banach-limit width=0.95}
左：序列 $x = (1, 0, 1, 0, \ldots)$，对于 $k \le 20$。右：其前 $n$ 项的平均值 $A_n x$，对于 $n \le 40$。当 $n$ 为偶数时为 $\frac12$，当 $n$ 为奇数时为 $(n + 1)/(2n)$，因此它趋近于 $\frac12$。
:::

所有巴拿赫极限在那些长期窗口上的平均值一致趋近于某个固定数值的序列上达成一致。下一个例子说明这一点。

::: example ex:hahn-squares (正方形)
令$x_k = 1$当$k$是完全平方数时成立，否则令$x_k = 0$。固定$n$，令$y_k = (x_k + x_{k+1} + \dots + x_{k+n-1})/n$为从$k$开始、长度为$n$的窗口上的平均值。则$y = \frac1n \sum_{j < n} (S^*)^j x$，所以每个 Banach 极限都有$L(y) = L(x)$。窗口中完全平方数的平方根都在$[\sqrt{k}, \sqrt{k + n - 1}]$中，它是一个长度小于$\sqrt{n}$的区间。所以窗口中至多有$1 + \sqrt{n}$个完全平方数，且$0 \le y_k \le (1 + \sqrt{n})/n$。由@thm:hahn-banach-limit-exists得$0 \le L(x) = L(y) \le (1 + \sqrt{n})/n$。令$n \to \infty$，就得到每个 Banach 极限$L$都满足$L(x) = 0$。
:::

## $\ell^\infty$的对偶

第3章发现$\ell^\infty$的对偶包含$\ell^1$，通过映射$b \mapsto \varphi_b$实现，并预告对偶会更大。

::: corollary cor:hahn-ellinfty-dual ($\ell^\infty$的对偶大于$\ell^1$)
没有 Banach 极限具有形式$\varphi_b(x) = \sum_k b_k x_k$，其中$b \in \ell^1$。因此映射$b \mapsto \varphi_b$从$\ell^1$到$(\ell^\infty)^*$不是满射。
:::

::: proof
设$L$为一个Banach极限。每个$e_k$属于$c$，且其极限为$0$，因此$L(e_k) = 0$由@thm:hahn-banach-limit-exists得出。若$L = \varphi_b$，则对每个$k$有$b_k = \varphi_b(e_k) = 0$，故$L = 0$。但这不成立，因为$L(\mathbf{1}) = 1$。
:::

::: lean cor:hahn-ellinfty-dual
:::

同样的证明适用于从$c$到$\ell^\infty$的每一种极限延拓，如第4.1节所述。目前还没有 Banach 极限的显式公式，我们的证明用到了佐恩引理，因为$\ell^\infty$不可分。

## 一个有限可加的密度

一个巴拿赫极限为正整数集的每一个子集赋予一个大小。对于$A \subseteq \{1, 2, 3, \ldots\}$，设$1_A$为序列，其在$A$的元素处取值$1$，其余位置取值$0$，并令$\mu(A) = L(1_A)$。则：

- $0 \le \mu(A) \le 1$，且所有正整数组成的集合的$\mu$是$1$；
- 对不相交的$A$和$B$有$\mu(A \cup B) = \mu(A) + \mu(B)$，因为$1_{A \cup B} = 1_A + 1_B$；
- $\mu(A + 1) = \mu(A)$，因为$S^* 1_{A + 1} = 1_A$，其中$A + 1 = \{ a + 1 : a \in A \}$；
- 对每个有限$A$都有$\mu(A) = 0$，因为此时$1_A \in c_0$；
- 平方数集合的$\mu$是$0$，由@ex:hahn-squares可知。

对于@thm:hahn-banach-limit-exists证明中的 Banach 极限，当极限存在时，$\mu(A)$是自然密度$\lim_n |A \cap \{1, \dots, n\}|/n$。但$\mu$不是 N6 意义下的测度。正整数是可数多个集合$\{ k \}$的并集，每个集合的$\mu(\{ k \}) = 0$都为零，而并集的$\mu$是$1$。因此$\mu$对有限并是可加的，但对可数并不可加。

::: check chk:hahn-banach-limit
1. 令$x_k = 1$当$k$是$2$的幂时成立，否则令$x_k = 0$。证明对每个 Banach 极限$L$都有$L(x) = 0$。
2. $x \mapsto \limsup_k x_k$在$\ell^\infty$上是否为线性函数？使用序列@ex:hahn-squares来判断。
3. 设$L$为一个Banach极限，且$x \in \ell^\infty$。证明当$L(x) = L(y)$成立时，对所有$k \ge 100$都有$x_k = y_k$。
:::
