---
title: 练习
---

::: exercise exr:ivt-board-thirty {level=1}
板上有一些数 $1, 2, \dots, 30$。一次操作擦去两个数 $a$ 和 $b$，并写上 $\lvert a - b \rvert$。证明最后剩下的数是奇数。
:::

::: exercise exr:ivt-cups {level=1}
七只杯子倒立着。证明如果一次操作恰好翻转四个杯子，那么杯子永远不可能全部立正。然后找出三个操作，使得每次操作恰好翻转五个杯子，通过这三个操作可以使所有七只杯子都立正。
:::

::: exercise exr:ivt-inversions-count {level=1}
计算$5\,1\,4\,2\,3$和$2\,3\,4\,5\,1$的逆序数。它们分别是偶数还是奇数？
:::

::: exercise exr:ivt-sum-board {level=1}
板上有一些数 $1, 2, \dots, 20$。一次操作擦去两个数 $a$ 和 $b$，并写上 $a + b - 1$。找出一个不变的量，并利用它求出最后剩下的数。
:::

::: exercise exr:ivt-difference-final {level=2}
在板上写$1, 2, \dots, 10$，采用第1节的$a, b \mapsto \lvert a - b \rvert$，证明最后剩下的数可以是$1, 3, 5, 7, 9$中的任何一个，且不可能是别的数。
:::

::: exercise exr:ivt-chameleons {level=2}
一个岛上有 14 只灰色、15 只棕色和 17 只深红色变色龙，规则同第3节。证明它们可以全部变成棕色，并给出相遇的过程。
:::

::: exercise exr:ivt-product-board {level=2}
板上有一些数字$1, 2, \dots, n$，一次操作会擦去$a$和$b$，并写上$a + b + ab$。求最后剩下的数字。
:::

::: exercise exr:ivt-harmonic {level=2}
板上有一些数字$1, 2, 3, 4, 5, 6$，一次操作会擦去$a$和$b$，并写上$\frac{ab}{a + b}$。求最后剩下的数字。
:::

::: exercise exr:ivt-cycle-parity {level=2}
一个排列$p$的$n$个元素有$c$个循环，包含不动点。证明$\operatorname{inv}(p) \equiv n - c \pmod 2$。利用它证明偶数长度的循环是奇排列。
:::

::: exercise exr:ivt-shifted-fifteen {level=2}
一个十五拼图的空白格位于左上角，接着按行顺序排列瓷砖$1, 2, \dots, 15$。它能被解出吗？
:::

::: exercise exr:ivt-knights {level=2}
一个古老的谜题把两个白马放在 3×3 棋盘的上面两个角上，两个黑马放在下面两个角上。一步是把一匹马按国际象棋规则跳到空格上。证明这些马永远不可能处于这样的状态：白马占据两个相对的角，黑马占据另外两个角。（画出除去中心外的八个格子的马步图。）
:::

::: exercise exr:ivt-bfs-code {level=2 compute=true}
修改第6节的程序，用于 2×3 的棋盘，棋子为 1 到 5，目标状态为：$1\,2\,3$在$4\,5$上方，空格在末尾。有多少个状态能到达目标状态？最远的需要多少步，是哪些状态？验证@thm:ivt-fifteen的奇偶性判定改为适用于这个棋盘后是否完备。
:::

::: exercise exr:ivt-lean {level=2 lean=true}
在 Lean 4 中使用 Mathlib，将 MIU 谜题的字符串定义为一个包含三个字母 M、I 和 U 的类型上的列表，并将四个规则定义为一个关系。证明可导出字符串中字母 I 的个数不能被 3 整除，从而得出 @prop:ivt-miu。然后陈述 @thm:ivt-swap-parity，其中包含 `Equiv.Perm.sign` 和 `Equiv.swap`。
:::

::: exercise exr:ivt-pentagon-win {level=3}
完成 @ex:ivt-pentagon 的五边形游戏：证明该游戏可以在顶点 $k$ 处获胜，使用 $k \equiv W \pmod 5$。 （找出一种操作组合，使得两个紧邻 $v$ 和 $-2$ 的顶点各增加 1 并变为 $v$，以及一种将 5 从一个顶点移动到其邻接顶点的操作。）
:::

::: exercise exr:ivt-miu-complete {level=3}
在MIU谜题中，每一个形如$\mathrm{M}\mathrm{I}^k$且满足$3 \nmid k$的字符串都可以被推导出来，其中$\mathrm{I}^k$是包含$k$个字母I的字符串。
:::

::: exercise exr:ivt-lamps-circle {level=3}
现在$n \ge 4$盏灯围成一个圈，初始时全熄灭，一次操作翻转相邻的三盏灯。证明：若$3 \nmid n$，则任何状态都能达到；若$3 \mid n$，则恰好有$2^{n-2}$种状态可以达到。
:::

::: exercise exr:ivt-chameleon-rule {level=3}
一个岛上有$g$只灰色、$b$只棕色和$c$只深红色变色龙，规则同第3节。证明：当且仅当$g \equiv b \pmod 3$时，它们可以全部变成深红色；但有一个例外：变色龙全部是灰色，或者全部是棕色，且它们的总数是 3 的倍数。
:::

::: exercise exr:ivt-fifteen-solvable {level=4 source=johnson1879}
证明：十五拼图中所有满足$\operatorname{inv} + d$为偶数的位置都可以解出。
:::

## 谈谈它

- 一个不变量证明某事不可能发生，而一个构造证明某事可以发生。取本章的一个问题，与朋友讨论哪个部分更难，以及为什么。
- 第4节指出，数阵的不变量必须具有对称性。当数字排成一列，且每次操作只能合并相邻两个数时，讨论会发生什么变化。
- 把十五拼图讲给没见过证明的人听。先给他 1880 年的那个局面，让他试一试。然后借助@fig:ivt-inversions的字符串图，引导他理解逆序。
- 小项目：编写程序，找出$n$从 3 到 12 时一行灯的状态图，并数出连通分量的个数。把数出的个数与@prop:ivt-lamps中不变量的四个值比较。
