---
title: 本章小结
---

- 含有零点的非退化形式可分解出双曲形式$H$，且它是通用的（@prop:lqfm-isotropic）。可以消去公共部分（@thm:lqfm-cancellation），每个形式都同构于$H^m \perp Q_0$，其各向异性部分$Q_0$唯一（@thm:lqfm-decomposition）。
- 在奇数阶有限域上，秩和判别式决定类，且秩为$3$的每个形式都有零点（@prop:lqfm-finite）。当剩余特征为奇数时，剩余域上的两个单位形式决定一个形式是否有零点（@cor:lqfm-two-parts）。
- 若$z^2 = ax^2 + by^2$有非平凡解，则希尔伯特符号$(a, b)$为$1$，这等价于$b$是来自$K(\sqrt a)$的范数（@prop:lqfm-norm）。在局部域上，它具有双乘性和非退化性（@thm:lqfm-symbol），并且对奇$q$以及对$\mathbb{Q}_2$有简短的公式（@thm:lqfm-formulas）。
- 哈塞不变量是符号$(a_i, a_j)$与$i < j$的乘积。它仅依赖于形式的类（@thm:lqfm-hasse-invariant）。
- 秩、$d$和$\varepsilon$决定一个形式是否有零点（@thm:lqfm-isotropy）。从秩$5$起总有零点。同样这三个不变量决定类（@thm:lqfm-classification）。
- 在局部域上，恰好有一个四元数代数$D$是除代数，它的范数是秩$4$的唯一各向异性形式（@thm:lqfm-quaternion）。
- 设对角形式的所有项赋值都是$0$或$1$。那么在模$p^3$时（或当$p = 2$时模$2^5$时）有一个单位坐标的零点，会给出$\mathbb{Q}_p$中的零点（@prop:lqfm-lifting）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\langle a_1, \dots, a_n \rangle$ | 对角形式 $a_1x_1^2 + \dots + a_nx_n^2$ | @sec:lqfm-forms |
| $d(Q)$ | 判别式，属于$K^\times/K^{\times 2}$类 | @sec:lqfm-forms |
| $Q \perp Q'$ | 正交和 | @sec:lqfm-forms |
| $H$ | 双曲形式 $xy$；形式 $H^m$ 是 $m$ 的正交和 | @sec:lqfm-forms |
| $(a, b)$ | 兰兰的希尔伯特符号 $a, b \in K^\times$ | @sec:lqfm-symbol |
| $(a, b)_v$ | 在$\mathbb{Q}_v$中的希尔伯特符号，对于素数$v$或$v = \infty$ | @sec:lqfm-symbol |
| $N_a$ | 规范群来自 $K(\sqrt a)$ | @sec:lqfm-symbol |
| $e(u)$ | $\frac{u - 1}2$对$2$的类，对于$u \in \mathbb{Z}_2^\times$ | @sec:lqfm-formulas |
| $o(u)$ | $\frac{u^2 - 1}8$对$2$的类，对于$u \in \mathbb{Z}_2^\times$ | @sec:lqfm-formulas |
| $\varepsilon(Q)$ | 哈塞不变量 | @sec:lqfm-hasse |
| $\mathsf A_{a, b}$ | 具有 $i^2 = a$ 和 $j^2 = b$ 的四元数代数 | @sec:lqfm-quaternion |

## 一个形式何时有零？

| 排名 | 若为零则 | 若表示$a$则 | 类别数量 |
| --- | --- | --- | --- |
| 排名 $1$ | 从不 | $a = d$ | $N$ |
| 排名 $2$ | $d = -1$ | $(a, -d) = \varepsilon$ | $2N - 1$ |
| 排名 $3$ | $\varepsilon = (-1, -d)$ | $a \neq -d$ 或 $\varepsilon = (-1, -d)$ | $2N$ |
| 排名 $4$ | $d \neq 1$ 或 $\varepsilon = (-1, -1)$ | 永远 | $2N$ |
| 排名 $5$ 或以上 | 总是 | 总是 | $2N$ |

这里$N$是$K$的平方等价类的个数。当剩余特征为奇数时，它为$4$；对于$\mathbb{Q}_2$的$d$次扩张，它为$2^{d + 2}$。
