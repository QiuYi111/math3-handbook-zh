---
title: 练习
---

::: exercise exr:bsth-circle {level=1}
设$n \in \mathbb{Z}$通过$x \mapsto x + 3n$作用于直线。描述商图，并检验@eq:bsth-rank。
:::

::: exercise exr:bsth-five-letters {level=1}
求$su^5s^3u^{-2}su^3sus$在$\mathbb{Z}/2 * \mathbb{Z}/3 = \langle s, u \mid s^2, u^3 \rangle$中的正规形，及其逆的正规形。
:::

::: exercise exr:bsth-valences {level=1}
$\mathbb{Z}/4 *_{\mathbb{Z}/2} \mathbb{Z}/6$的树中各顶点的度是多少？对哪些合并群，这棵树是一条直线？
:::

::: exercise exr:bsth-fa-quotient {level=1}
证明：一个具有性质 FA 的群，它的每个商群也具有性质 FA。
:::

::: exercise exr:bsth-free-in-amalgam {level=2}
设 $[A : C] \geq 2$ 和 $[B : C] \geq 3$。证明 $A *_C B$ 包含一个秩为 $2$ 的自由群。从 $a \in A \setminus C$ 出发，考虑满足 $bC \neq b'C$ 的元素 $b, b' \in B \setminus C$。
:::

::: exercise exr:bsth-centre {level=2}
设$C \neq A$和$C \neq B$。证明$A *_C B$的中心位于$C$。
:::

::: exercise exr:bsth-trefoil {level=2}
证明三叶结群 $\langle a, b \mid a^2 = b^3 \rangle$ 的中心是无限循环群。
:::

::: exercise exr:bsth-hnn-torsion {level=2}
用 Britton 引理且不用树，证明 HNN 扩张中每个有限阶元素都共轭于基群中的元素。
:::

::: exercise exr:bsth-bs-finite {level=3}
证明：$BS(m, n)$是剩余有限群，仅当$|m| = 1$、$|n| = 1$或$|m| = |n|$。在某个有限商中比较子群$\langle a^m \rangle$和$\langle a^n \rangle$。
:::

::: exercise exr:bsth-fa-amalgam {level=3}
设$H$是$A *_C B$的子群，且具有性质 FA。证明$H$包含于$A$的某个共轭或$B$的某个共轭中。由此推出：从$SL(3, \mathbb{Z})$到$SL(2, \mathbb{Z})$的每个同态都是平凡的。
:::

::: exercise exr:bsth-area {level=3}
证明单词$[t^nat^{-n}, a]$在$BS(1, 2)$中的面积为$2^{n+1} - 2$。对于下界，统计每个$g$处单词经过从$g$到$ga$的边的次数，并让$\mathbb{Z}[G]$记录该次数。
:::

::: exercise exr:bsth-two-generators {level=4 source=higmanneumann1949}
证明：每个可数群都是某个有两个生成元的群的子群。
:::

::: exercise exr:bsth-random-matrices {level=2 compute=true}
把$SL(2, \mathbb{Z})$的$200$个随机矩阵写成$S$和$U$的词，并检验这些词。它们有多长？
:::

::: exercise exr:bsth-lean-orders {level=2 lean=true}
在 Lean 中证明：@thm:bsth-sl2中的矩阵$S$和$U$满足$S^2 = U^3 = -I$，并且它们的阶分别为$4$和$6$。
:::

## 讨论一下

1. 不用公式解释：为什么作用在树上的群比作用在网格上的群更容易理解？
2. $BS(2, 3)$中的一个词是树中的一段路径。对行走者来说，“压缩”是什么样子？为什么一段很长的路径最终能回到起点，必然是因为存在压缩？
