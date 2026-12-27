---
title: 本章小结
---

- 有限的无偏博弈在正常规则下，有一个玩家拥有获胜策略。P位是指上一步走棋的玩家最终能获胜的位置。这些位置构成一个集合：没有任何一步走棋能仍留在该集合中，而任何其他位置都有一步走棋能进入该集合（@thm:cgt-zermelo）。减法游戏可按顺序给各堆标号来解；而普特南2006年的取堆游戏，由于出现了一串合数，有无穷多个P位（@prop:cgt-prime-heap）。
- 配对策略把对方的每一步与其搭档配对回应，从而保持一类有利局面。它在圆桌取币游戏（@prop:cgt-round-table）和2020年普特南竞赛的取子游戏（@prop:cgt-pegs）中获胜。一步棋同时制造两个威胁，可在2002年普特南竞赛的多面体游戏中获胜（@prop:cgt-polyhedron）。
- 策略窃取说明：如果多走一步总不会更差，那么后手不可能有必胜策略。先手能赢“吃豆子”游戏（@thm:cgt-chomp）和“六边形”游戏（@prop:cgt-hex-first），而且在任何棋盘上下“井字棋”，先手都至少不会输（@prop:cgt-tic-tac-toe）。这些都是已知结果，但目前还不知道具体策略。
- 当且仅当各堆石子的尼姆和为0时，尼姆游戏处于P位。获胜的一步是把某堆$a_i$变为$a_i \oplus s$（@thm:cgt-bouton）。
- 一个位置的格雷迪值，是其各个后续位置（走一步能到达的位置）的格雷迪值的最小非负整数（mex）。它恰好在P位时等于0（@lem:cgt-grundy-zero）。若干游戏之和的值，等于各部分值的尼姆和（@thm:cgt-sprague-grundy）。因此，有限无偏游戏的每个位置，在游戏之和中都与某个尼姆堆表现相同。
- 减法游戏的值最终是周期性的（@lem:cgt-subtraction-period）。凯勒斯游戏从71开始，周期为12。威佐夫游戏的P位是数对$(\lfloor k \phi \rfloor, \lfloor k \phi^2 \rfloor)$及其镜像（@prop:cgt-wythoff）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $a \oplus b$ | $a$ 与 $b$ 的异或和：二进制数字相加时不进位 | @sec:cgt-nim |
| $\operatorname{mex} S$ | 不在有限集合$S$中的最小自然数 | @sec:cgt-sprague-grundy |
| $\mathcal{G}(x)$ | 位置$x$的格雷迪值 | @sec:cgt-sprague-grundy |
| $\phi$ | 黄金比例 $(1 + \sqrt{5})/2$ | @sec:cgt-computing |
