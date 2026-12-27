---
title: 本章小结
---

- 元素$b \in B$在$A$上整，是指它是$A$上首一多项式的根。这恰好等价于$A[b]$是有限$A$-模，或等价于$b$作用在一个忠实的$A[b]$-模上，且该模在$A$上有限（@thm:intx-integral-criteria）。证明用的是行列式技巧（@lem:intx-determinant-trick）。
- 整元的和与积仍是整元，且整扩张可以复合（@prop:intx-tower）。所以$A$在$B$中的整闭包是子环。
- 唯一分解整环是整闭的（@prop:intx-ufd-normal）。$\mathbb{Z}$在$\mathbb{Q}(\sqrt d)$中的整闭包，当$d \equiv 2, 3 \pmod 4$时是$\mathbb{Z}[\sqrt d]$，当$d \equiv 1 \pmod 4$时是$\mathbb{Z}[(1 + \sqrt d)/2]$（@prop:intx-quadratic）。
- 整闭包与局部化可交换，且整闭性是局部性质（@prop:intx-normal-local）。
- 在整环的整扩张中，$A$是域当且仅当$B$是域（@prop:intx-field）。对每个整扩张，均有覆盖性、不可比性和上升性（@thm:intx-lying-over，@prop:intx-incomparability，@thm:intx-going-up），所以$\dim B = \dim A$（@cor:intx-dimension）。
- 当$B$是整环且$A$是整闭的时，整扩张$A \subseteq B$满足下降性（@thm:intx-going-down）。若没有第二个条件，则可能不成立（@exr:intx-going-down-fails）。
- 在素数$p$上，$\mathbb{Z}[i]$的纤维：$p = 2$时有一个素理想，$p \equiv 1 \pmod 4$时有两个，$p \equiv 3 \pmod 4$时有一个。纤维由$x^2 + 1$模$p$得到，并且$efg = 2$（@prop:intx-gaussian-fibres）。
- 设$A$是整闭的诺特整环，$L$是其分式域的有限可分扩张。$A$在$L$中的整闭包是有限$A$-模（@thm:intx-finite-closure）。证明使用迹形式，它是非退化的（@lem:intx-trace-form）。
- $\mathbb{Z}[\sqrt d]$的判别式是$4d$，$\mathbb{Z}[(1 + \sqrt d)/2]$的判别式是$d$。指数为$m$的子环，其判别式是$m^2$倍（@prop:intx-discriminant）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\overline{A}$ | 一个整环在其分式域中的积分闭包 $A$ | @sec:intx-closure |
| $\mathcal{O}$ | $\mathbb{Z}$在$\mathbb{Q}(\sqrt d)$中的积分闭包 | @sec:intx-closure |
| $\operatorname{disc}(w_1, \dots, w_n)$ | 一个基的判别式，$\det(\operatorname{Tr}(w_i w_j))$ | @sec:intx-finite |
| $\mathcal{O}_L$ | 数域的整数环 $L$ | @sec:intx-closure |
