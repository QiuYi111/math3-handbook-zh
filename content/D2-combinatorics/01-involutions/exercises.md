---
title: 练习
---

::: exercise exr:invol-small-signed-sums {level=1}
对每个带符号集合，列出它的元素，求出带符号和，并给出一个符号反转对合来解释结果。

1. $[4]$的子集，带有符号$(-1)^{\lvert S \rvert}$。
2. 4 的合成，即把 4 写成正整数有序和的所有方式，其符号为$(-1)^{\text{number of parts}}$。
3. $[3]$的排列，带符号$\operatorname{sgn} \sigma$。
:::

::: exercise exr:invol-toggle-five {level=1}
对$n = 5$和$m = 2$运行@prop:invol-alternating-binomial的证明中的对合。列出所有配对的元素和不动点，并验证@eq:invol-alternating-binomial。
:::

::: exercise exr:invol-catalan-three {level=1}
写出半长度为 3 的五条 Dyck 路径。对每条路径，画出以它为轮廓的平面树，以及@thm:invol-catalan-bijections中映射 2 的二叉树和映射 4 的非交叉划分。
:::

::: exercise exr:invol-binomial-squares {level=2}
用符号反转对合证明
$$ \sum_{k=0}^{n} (-1)^k \binom{n}{k}^2 = \begin{cases} (-1)^{n/2} \binom{n}{n/2} & \text{if } n \text{ is even,} \\ 0 & \text{if } n \text{ is odd.} \end{cases} $$
使用$[n]$的子集对$(S, T)$，其中$\lvert S \rvert + \lvert T \rvert = n$，并赋予符号$(-1)^{\lvert S \rvert}$。
:::

::: exercise exr:invol-ternary-sum {level=2}
用一个对合操作证明$\sum_{k=0}^{n} (-1)^k \binom{n}{k} 2^{n-k} = 1$，考虑长度为$n$、字母为$a$、$b$和$c$的词。
:::

::: exercise exr:invol-nc-dyck {level=2}
按照@thm:invol-catalan-bijections中的映射 4，找出非交叉划分$\{1, 4\}, \{2, 3\}$和$\{1, 2, 5\}, \{3, 4\}$对应的 Dyck 路径。找出路径为$UUUDDUDDUD$的非交叉划分。然后证明：非交叉划分的块数等于其路径中峰$UD$的个数。
:::

::: exercise exr:invol-narayana-count {level=2 compute=true}
[纳拉亚纳数]{.idx}$N(n, k)$是半长度为$n$、有$k$个峰的 Dyck 路径的个数。证明$N(n, k)$也等于$[n]$中恰有$k$个块的非交叉划分的个数，以及具有$n$条边和$k$个叶子的平面树的个数。对$n \le 4$，手工检验公式$N(n, k) = \frac{1}{n}\binom{n}{k}\binom{n}{k-1}$；对$n \le 10$，用程序检验。
:::

::: exercise exr:invol-fuss-catalan {level=2 compute=true}
设 $m \ge 2$。利用循环引理证明，具有 $(m-1)n + 1$ 步 $+1$ 和 $n$ 步 $-(m-1)$，且所有部分和均为正的词的个数为
$$ \frac{1}{mn + 1} \binom{mn + 1}{n} = \frac{1}{(m-1)n + 1} \binom{mn}{n} . $$
列出$m = 3$和$n = 2$的好词。$m = 2$提供什么？
:::

::: exercise exr:invol-stirling-alternating {level=2}
证明$\sum_{k} (-1)^k k!\, S(n, k) = (-1)^n$对$n \ge 1$成立，其中$S(n, k)$是第二类斯特林数。使用$[n]$的有序集合划分$(B_1, \dots, B_k)$，赋予符号$(-1)^k$，并移动元素$n$。
:::

::: exercise exr:invol-gm-table {level=2}
在@sec:invol-garsia-milne的例子中，对$\alpha$的全部六个不动点$a$，计算$\Phi(a)$，并给出每个不动点对应的轮数。然后把$f$换成模 5 加 1 的映射，并解释新的表格。
:::

::: exercise exr:invol-ring-weights {level=3 lean=true}
设$\iota$是有限集$A$的一个对合，设$g: A \to R$是一个映射到交换环的函数，且对任意$a \notin \operatorname{Fix} \iota$有$g(\iota(a)) = -g(a)$。证明$\sum_{a \in A} g(a) = \sum_{a \in \operatorname{Fix} \iota} g(a)$。说明@thm:invol-signed-sum及其加权形式是特例。
:::

::: lean exr:invol-ring-weights
:::

::: exercise exr:invol-tournaments-small {level=3 compute=true}
1. 列出$[3]$中的 8 个锦标赛，注明各自的符号和权重，以及@thm:invol-vandermonde-tournaments的对合下的搭档，并验证不动点给出了行列式的六项。
2. 找出$[4]$上所有得分序列为$(1, 1, 2, 2)$的锦标赛，以及它们的搭档。
:::

::: exercise exr:invol-gm-general {level=3 lean=true}
在@thm:invol-garsia-milne中，证明交换$A$和$B$的角色、从$f^{-1}$开始做同样的过程，可以计算$\Phi$。证明：若$f$把$\operatorname{Fix} \alpha$映射到$\operatorname{Fix} \beta$中，则在$\operatorname{Fix} \alpha$上$\Phi = f$。
:::

::: exercise exr:invol-rotation {level=3}
设$T$是一棵有$n$条边的平面树。去掉根，把其余每个顶点$v$作为一个二叉树的节点。该节点的左孩子是$v$的第一个孩子，右孩子是$v$右边紧邻的兄弟。证明这是到有$n$个节点的二叉树的双射，并且等于先做@thm:invol-catalan-bijections中的映射 1、再做映射 2。
:::

::: exercise exr:invol-narayana-proof {level=4 source=stanley2015}
证明@exr:invol-narayana-count中关于纳拉亚纳数的公式。
:::

::: exercise exr:invol-kreweras {level=4 source=kreweras1972}
将点 $1, 1', 2, 2', \dots, n, n'$按此顺序放在一个圆上。对于$[n]$的非交叉划分 $\pi$，令 $K(\pi)$为$\{1', \dots, n'\}$的最粗划分，使得$\pi$和$K(\pi)$的块合在一起，构成所有$2n$个点的非交叉划分。证明$K$是从$[n]$的非交叉划分到自身的双射，$\pi$与$K(\pi)$合计有$n + 1$个块，并且$N(n, k) = N(n, n + 1 - k)$。
:::

::: exercise exr:invol-cayley-hamilton {level=4 source=straubing1983}
设$p_A$为$n \times n$矩阵$A$的特征多项式。通过符号相反的双射证明凯莱-哈密顿定理：将$p_A(A)$的每个元素表示为带符号的加权组合对象之和，并消去所有项。
:::
