---
title: 练习
---

::: exercise exr:tile-two-cells {level=1}
下列棋盘中，哪些可以用多米诺骨牌铺满？(a)$8 \times 8$棋盘去掉格子$(0, 0)$和$(3, 4)$。(b)$8 \times 8$棋盘去掉格子$(0, 0)$和$(3, 5)$。(c)$7 \times 7$棋盘去掉格子$(0, 1)$。
:::

::: exercise exr:tile-odd-tour {level=1}
(a) 车在一个格子数为奇数的棋盘上行走，每次走到同一行或同一列的一个相邻格子。证明：车不能恰好访问每个格子一次，再走一步回到起点。(b) 证明$5 \times 5$棋盘上不存在闭合的马步巡游。
:::

::: exercise exr:tile-ten-by-ten {level=1}
(a)$10 \times 10$棋盘能否用$1 \times 4$的条块铺满？(b) 能否用 T 形四连块铺满？(c)$10 \times 12$棋盘能否用$2 \times 4$的砖块铺满？
:::

::: exercise exr:tile-five-tetrominoes {level=1}
取 @chk:tile-polyominoes 中的五个四连块，各一个：条形块、方块、T 形块、L 形块和 S 形块。它们共有 20 个单元格。证明它们无法铺满 $4 \times 5$ 板。使用棋盘染色法。
:::

::: exercise exr:tile-tromino-four {level=1}
用@thm:tile-tromino的证明方法，用 L 形三连块铺满去掉格子$(1, 2)$的$4 \times 4$棋盘。列出每个三连块所占的格子。
:::

::: exercise exr:tile-two-by-ten {level=1}
对$n = 1, \dots, 10$，求出$T(2, n)$。$2 \times 10$棋盘的铺法中，有多少种没有使用竖放的多米诺？有多少种恰好用了两个竖放的多米诺？
:::

::: exercise exr:tile-three-table {level=1}
利用@prop:tile-three-by-n的递推关系，求出$f(n)$和$g(n)$关于$n \le 10$的表达式。验证：当$n$为偶数时$g(n) = 0$成立，当$n$为奇数时$f(n) = 0$成立。再用数格子的方法解释这两个结论。
:::

::: exercise exr:tile-five-by-five {level=2}
证明：$5 \times 5$棋盘去掉一个格子后，当且仅当去掉的是深色格子，即$x + y$为偶数时，才能用多米诺骨牌铺满。使用一条经过所有格子的路径：在每一行中，从左到右和从右到左交替行走。
:::

::: exercise exr:tile-monomino-build {level=2}
用 21 个$1 \times 3$的条块和一个位于$(2, 2)$的单格铺满$8 \times 8$棋盘，正如@ex:tile-monomino所证明的。先从$5 \times 5$的方块开始，它覆盖满足$x, y \le 4$的格子$(x, y)$。解释为什么另外三个位置同样可行。
:::

::: exercise exr:tile-replace {level=2}
一个矩形地板用两种瓷砖铺满：$2 \times 2$的方块和$1 \times 4$的条块，二者都可以横放或竖放。一块瓷砖破了，唯一的备用瓷砖是另一种。证明：不能用这块备用瓷砖替换破的那块，重新铺满地板。考虑满足$x$和$y$都为偶数的格子$(x, y)$。
:::

::: exercise exr:tile-l-tetromino {level=2}
L 形四连块由三个连成一行的格子组成，再在一端垂直方向接一个格子。证明：如果$m \times n$棋盘能用 L 形四连块铺满，那么$8$整除$mn$。把列或行交替染成深色和浅色。
:::

::: exercise exr:tile-seven-monomino {level=2}
$7 \times 7$棋盘由 16 个$1 \times 3$的条块和一个单格铺满。(a) 用@ex:tile-monomino的方法证明：这个单格必是满足$x$和$y$都在$\{0, 3, 6\}$中的格子$(x, y)$。(b) 找出单格位于$(0, 0)$和$(3, 3)$时的铺法。
:::

::: exercise exr:tile-four-by-n {level=2 compute=true}
用程序`examples/D11/tiling`求出$n \le 10$时的$T(4, n)$。验证$a_n = T(4, n)$满足$a_n = a_{n-1} + 5 a_{n-2} + a_{n-3} - a_{n-4}$对$4 \le n \le 10$是否成立。然后求出$T(5, 10)$、$T(6, 6)$和$T(8, 8)$，并用@eq:tile-kasteleyn核对后两个。
:::

::: exercise exr:tile-three-closed {level=2}
设$t_k = T(3, 2k)$。利用$t_k = 4 t_{k-1} - t_{k-2}$，取$t_0 = 1$和$t_1 = 3$，证明
$$ t_k = \frac{(3 + \sqrt3)(2 + \sqrt3)^k + (3 - \sqrt3)(2 - \sqrt3)^k}{6}. $$
验证$k = 2$时的公式，并说明为什么$t_k$是最接近$(3 + \sqrt3)(2 + \sqrt3)^k / 6$的整数。
:::

::: exercise exr:tile-kasteleyn-two {level=2}
当$m = 2$时，公式@eq:tile-kasteleyn变为$T(2, n) = \prod_{k=1}^{\lceil n/2 \rceil} \left(1 + 4 \cos^2 \frac{\pi k}{n + 1}\right)$。用精确计算验证$n = 1, 2, 3, 4$。对$n = 4$，利用$\cos \frac{\pi}{5} = \frac{1 + \sqrt5}{4}$和$\cos \frac{2\pi}{5} = \frac{\sqrt5 - 1}{4}$。
:::

::: exercise exr:tile-gomory-general {level=3}
设$m \ge 2$为偶数且$n \ge 2$。证明$m \times n$棋盘上存在一条经过所有格子的闭合路径，每一步都走到相邻格子。由此推出：去掉一个深色格和一个浅色格后的棋盘可以用多米诺骨牌铺满。
:::

::: exercise exr:tile-tromino-five {level=3}
证明：$5 \times 5$棋盘去掉格子$(x, y)$后，当且仅当$x$和$y$都是偶数时，才能用 L 形三连块铺满。必要性：考察两个坐标都为偶数的九个格子。充分性：利用棋盘的对称性，化归到三个格子的情形。
:::

::: exercise exr:tile-integer-side-complex {level=3}
利用复权重$f(x, y) = e^{2\pi i (x + y)}$，给出@thm:tile-integer-side的另一种证明。证明：函数$f$在矩形$[a, b] \times [c, d]$上的积分为 0，当且仅当$b - a$或$d - c$是整数。
:::

::: exercise exr:tile-bars-box {level=3}
一个$a \times b \times c$的长方体由$1 \times 1 \times k$的条块沿三个方向填满。证明$k$整除$a$、$b$或$c$。使用@sec:tile-weights中的权重$\omega^{x + y + z}$。
:::

::: exercise exr:tile-l-tetromino-sufficient {level=3}
证明：当$m, n \ge 2$时，$m \times n$棋盘能用 L 形四连块铺满，当且仅当$8$整除$mn$。利用@exr:tile-l-tetromino，以及$2 \times 4$和$3 \times 8$棋盘的铺法，还有每个整数$m \ge 2$都可以写成若干个 2 和 3 之和这一事实。
:::

::: exercise exr:tile-hooks {level=4 source=imo2004}
钩形由六个格子组成：一行三个格子，该行两端下方各接一个格子，再在左端下方那个格子的下面接一个格子。钩形旋转或翻转后仍是钩形。找出所有能用钩形铺满的$m \times n$棋盘。这是 2004 年在雅典举行的第 45 届国际数学奥林匹克竞赛的第 3 题。
:::

## 讨论

- 着色用来证明某种铺法不存在，构造用来证明铺法存在。和朋友讨论：在@prop:tile-solitaire、@thm:tile-tromino和@exr:tile-tromino-five中，哪一步更难，为什么。
- 用真实的棋盘和两枚硬币，给本演示@ex:tile-mutilated和@thm:tile-gomory。让本摆放硬币，再一起画出闭合路径。
- 一个小项目：将程序`examples/D11/tiling`扩展，以计算某些格子被移除后的铺砖方案数。找出在$8 \times 8$板上移除两个颜色相反的格子时的多米诺铺砖数量，针对几种不同的格子位置进行计算。然后将结果与$T(8, 8)$比较。
