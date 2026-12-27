---
title: 本章小结
---

- 一个 h-配边是带有$\partial W = V \sqcup V'$的紧致流形$W$，且两个包含映射都是同伦等价（@def:hcob-h-cobordism）。对于单连通的$W$、$V$和$V'$，条件$H_*(W, V) = 0$已经足够（@prop:hcob-homology-form）。
- h-配边定理：若再加上$\dim W \geq 6$，则$W$与$V \times [0, 1]$微分同胚（@thm:hcob-h-cobordism）。
- 一个$\lambda$-柄和一个$(\lambda+1)$-柄若其第二个柄的附着球与第一个柄的带球在一点处相交且横截，则可相互抵消。纽结的缠绕方式无关紧要（@thm:hcob-first-cancellation，@cor:hcob-remove-pair）。
- 如果两个符号相反的交点之间存在一个 Whitney 圆盘，则这两个交点会消失。当维数至少为$5$时，只要一个环可缩，这样的圆盘就存在；而符号给出了圆盘上的框架（@lem:hcob-disc-exists，@lem:hcob-frame，@thm:hcob-whitney-trick）。
- 因此，若$2 \leq \lambda \leq n - 4$和$n \geq 6$成立且$V$单连通，则交数$\pm 1$就足以实现抵消（@thm:hcob-second-cancellation）。
- 在维数至少为$5$的单连通$W$中，我们可以把每个 1-柄换成一个 3-柄（@prop:hcob-index-0-1）。原因是，在维数至少为$4$时，同伦的圆彼此同痕（@lem:hcob-circles）。
- 滑动和定向的改变可将每个行列式为$\pm 1$的整数矩阵实现为基变换（@lem:hcob-elementary，@thm:hcob-basis）。
- 一个维数为$n \geq 6$的紧致流形，若其同调群与一点相同，且它和它的边界都单连通，则它是一个圆盘（@thm:hcob-disc）。
- 一个维度为$n \geq 6$的同伦球由两个盘通过一个微分同胚$S^{n-1}$粘合而成。因此它同胚于$S^n$，但并不总是微分同胚于它（@thm:hcob-poincare）。
- 维数至少为$5$的闭单连通流形，恰好在微分同胚时才 h-配边（@cor:hcob-diffeomorphic）。
- 对其他的基本群，$\operatorname{Wh}(\pi)$中的挠是障碍（@thm:hcob-s-cobordism）。对于$\dim W = 5$，该定理对同胚成立，对微分同胚不成立（@thm:hcob-freedman-donaldson）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $V \sqcup V'$ | 配边$W$的下边界和上边界 | @sec:hcob-statement |
| $C$, $C'$ | 从$p$到$q$的两条弧，构成一个怀特尼盘的边界 | @sec:hcob-whitney |
| $D^n \cup_\varphi D^n$ | 两个通过边界微分同胚粘合的圆盘 | @sec:hcob-spheres |
| $\mathbb{Z}[\pi]$ | 基本群的群环 | @sec:hcob-limits |
| $\operatorname{Wh}(\pi)$ | 基本群的怀特海德群 | @sec:hcob-limits |
| $\tau(W, V)$ | 一个 h-配边的挠 | @sec:hcob-limits |
