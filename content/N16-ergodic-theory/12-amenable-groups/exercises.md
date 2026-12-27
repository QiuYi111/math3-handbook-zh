---
title: 练习
---

::: exercise exr:flr-intervals {level=1}
证明区间$[0, n)$和区间$[n^2, n^2 + n]$对于$n \ge 1$而言，是$\mathbb{Z}$的两个Følner序列。
:::

::: exercise exr:flr-finite {level=1}
设$\Gamma$是一个有限群。求$\Gamma$上的所有不变平均。
:::

::: exercise exr:flr-sphere {level=1}
由$a$和$b$生成的自由群中，恰好含$n$个字母的元素有多少个？由此计算球$B_n$的大小。
:::

::: exercise exr:flr-diagonal {level=1}
步骤$(1, 1)$改变了正方形$[0, n)^2$的多少份额？
:::

::: exercise exr:flr-not-tempered {level=2}
证明区间$F_n = [n^2, n^2 + n]$不是缓增序列。
:::

::: exercise exr:flr-tempered-subsequence {level=2}
证明每个 Følner 序列都有一个缓和子序列。
:::

::: exercise exr:flr-subexponential {level=2}
设$S$是满足以下条件的有限集：它生成$\Gamma$，且包含其中每个元素的逆元。设$B_n$为它的球。假设对每个$c > 1$，当$n$充分大时都有$\lvert B_n \rvert \le c^n$。证明：这些球的某个子列是 Følner 序列。
:::

::: exercise exr:flr-translates {level=2}
设$(F_n)$是 Følner 序列，$g_1, g_2, \dots$是$\Gamma$中的任意元素。证明$(F_ng_n)$也是 Følner 序列。
:::

::: exercise exr:flr-two-rotations {level=2}
设$T_{(i,j)}x = x + i\alpha + j\beta$是圆周$\mathbb{T}$上的变换，带有勒贝格测度。证明：这个$\mathbb{Z}^2$作用是遍历的，当且仅当$\alpha$或$\beta$是无理数。
:::

::: exercise exr:flr-lamplighter {level=3}
设$B_n$是提灯人（lamplighter）群对于列表$t, t^{-1}, a$的球。证明$\lvert B_{2n} \rvert \ge 2^n$，并且这些球不是 Følner 序列。
:::

::: exercise exr:flr-sl2 {level=3}
证明$\mathrm{SL}_2(\mathbb{Z})$不是顺从群。提示：设$A = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$，$B = \begin{pmatrix} 1 & 0 \\ 2 & 1 \end{pmatrix}$。满足$\lvert x \rvert < \lvert y \rvert$的向量在$A$的幂作用下会怎样变化？
:::

::: exercise exr:flr-heisenberg {level=3}
设$\Gamma$是对角线元素为$1$的上三角$3 \times 3$整数矩阵群。用$(x, y, z)$表示第一行为$1, x, z$，第二行为$0, 1, y$的矩阵。找出构成 Følner 序列的方框$0 \le x, y < n$、$0 \le z < h_n$，并计算三个生成元的份额。
:::

::: exercise exr:flr-ledrappier-patterns {level=3}
证明 Ledrappier 系统的点在正方形$[0, n)^2$上恰有$2^{2n-1}$种模式，且每种模式出现的概率相同。设$\zeta$是$X$的有限划分，设$\zeta^F$是$T_u^{-1}\zeta$与$u \in F$的连接。证明$\frac{1}{n^2} H(\zeta^{[0, n)^2}) \to 0$。
:::

::: exercise exr:flr-uniform {level=3}
设可数顺从群$\Gamma$通过同胚作用在紧致度量空间$X$上，且只有一个不变概率测度$\mu$。证明：对每个 Følner 序列和每个$f \in C(X)$，都有$A_{F_n}f \to \int f \, d\mu$在$X$上一致成立。
:::

::: exercise exr:flr-lindenstrauss {level=4 source=lindenstrauss2001}
设$(F_n)$是$\Gamma$的 Følner 序列。若存在一个$C$，使得对$\Gamma$的每个保持概率测度$\mu$的作用、每个$f \in L^1(\mu)$和每个$\lambda > 0$都有$\mu\{ \sup_n A_{F_n}\lvert f \rvert > \lambda \} \le \frac C\lambda \lVert f \rVert_1$，则称弱界成立。

1. 证明：若对所有$n$都有$F_1 \subseteq F_2 \subseteq \cdots$和$\lvert F_n^{-1}F_n \rvert \le C \lvert F_n \rvert$，则弱界成立。
2. 对每个满足弱界的序列，证明@thm:flr-lindenstrauss。
:::

::: exercise exr:flr-intermediate {level=4 source=grigorchuk1985}
设$a$改变$0$和$1$中每个有限词的首字母。用$b(0w) = c(0w) = 0a(w)$、$d(0w) = 0w$、$b(1w) = 1c(w)$、$c(1w) = 1d(w)$和$d(1w) = 1b(w)$定义$b, c, d$。这四个变换都保持空词不变。设$G$为它们生成的群，其球为$B_n$。设$H$为保持每个词首字母的元素组成的子群。对$g \in H$，记$g(0w) = 0g_0(w)$和$g(1w) = 1g_1(w)$。

1. 证明$a^2 = b^2 = c^2 = d^2 = 1$和$bc = d$，以及$cd = b$、$db = c$。证明$g \mapsto (g_0, g_1)$是从$H$到$G \times G$的单射同态，并计算它在$b, c, d, aba, aca, ada$上的值。
2. 设$0 < \eta < 1$和$\eta^3 + \eta^2 + \eta = 2$。给字母$a, b, c, d$赋权$1 - \eta^3, \eta^3, 1 - \eta^2, 1 - \eta$，并令$\lVert g \rVert$为表示$g$的词的最小权。证明$\lVert g_0 \rVert + \lVert g_1 \rVert \le \eta (\lVert g \rVert + 1 - \eta^3)$对$g \in H$成立。由此推出$\lvert B_n \rvert$的增长慢于任何指数函数。
3. 证明$\lvert B_n \rvert$的增长快于$n$的任何幂。提示：设$N$为包含$b$的最小正规子群。它的指数至多为$8$，并且$H$的像包含$N \times N$。
:::

::: exercise exr:flr-shares {level=2 compute=true}
计算提灯人（lamplighter）群在列表$t, t^{-1}, a$下、半径不超过$12$的球的大小和份额。
:::

::: exercise exr:flr-lean {level=2 lean=true}
设$n \ge 1$和$F = [0, n) \subset \mathbb{Z}$。在 Lean 中陈述并证明$\lvert (F + 1) \triangle F \rvert / \lvert F \rvert = \frac2n$。
:::

## 谈谈它

提灯人（lamplighter）群的球不是 Følner 序列。能否由此推出该群不是顺从群？在另一个群中，半径为$1000$的球的份额为$0.01$。能否由此推出该群是顺从群？
