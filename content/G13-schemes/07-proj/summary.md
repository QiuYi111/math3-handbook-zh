---
title: 本章小结
---

- $\operatorname{Proj} S_\bullet$的点是不包含$S_+$的齐次素理想。对于正次数的$f$齐次元素，$D_+(f)$是仿射的，其环是次数为$0$的分式组成的环$S_{(f)}$（@thm:prj-proj）。
- Proj 在$S_0$上总是分离的，但不总是拟紧的（@prop:prj-separated）。对于次数为$1$的多项式环，它是$\mathbb{P}^n_A$（@prop:prj-projective-space）。
- 形式为次数$d$的倍数的分次给出相同的 Proj（@prop:prj-veronese）。$\mathbb{P}(1, 1, 2)$是$\mathbb{P}^3$中的一个锥（@prop:prj-weighted）。
- 如果$S_\bullet$由有限多个次数为$1$的元素生成，那么闭子概形对应于饱和的齐次理想（@thm:prj-saturation）。
- 分次环的同态给出开集上的态射（@prop:prj-maps），且 Proj 与基变换可交换（@prop:prj-base-change）。
- $\mathbb{P}^n_S \to S$是真的（@thm:prj-space-proper）。$V_+(I)$的像是$I^{\mathrm{sat}} \cap A$的零点集，也是某些子式的零点集（@thm:prj-elimination）。
- 射影态射是先闭浸入到$\mathbb{P}^n_S$再作投影（@def:prj-projective）。射影态射是真的（@thm:prj-projective-proper）。由 Segre 嵌入，它们的基变换和复合仍是射影的（@prop:prj-segre）。
- $I$处的吹胀是$\operatorname{Proj} A[It]$，其组成部分为$\operatorname{Spec} A[I/f]$，在这些部分上由$f$生成$I$（@prop:prj-blow-up-pieces）。在代数簇的一个点处，它是G7（@prop:prj-blow-up-g7）的吹胀。
- 拟射影与紧致一起意味着射影（@prop:prj-quasi-proper）。每个有限型且在诺特基底上的分离方案，都有一个拟射影方案与其在稠密开集上同构（@thm:prj-chow）。紧致方案不必是射影的（@ex:prj-hironaka）。
- 消元计算饱和，饱和判定两个理想是否定义同一个子概形（@alg:prj-saturate）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $S_\bullet$ | 分次环，其部分为$S_n$、$n \ge 0$ | @sec:prj-proj |
| $S_+$ | 无关理想，即$S_n$在$n \ge 1$时的和 | @sec:prj-proj |
| $\operatorname{Proj} S_\bullet$ | 不含$S_+$的齐次素理想所构成的概形 | @sec:prj-proj |
| $D_+(f)$、$V_+(I)$ | 满足$f \notin \mathfrak{p}$且$I \subseteq \mathfrak{p}$的点$\mathfrak{p}$ | @sec:prj-proj |
| $S_{(f)}$ | $S_f$的$0$次部分 | @sec:prj-proj |
| $\mathbb{P}_A(a_0, \dots, a_n)$ | 加权射影空间 | @sec:prj-examples |
| $S_\bullet^{(d)}$ | 分次环，其中$S_{nd}$在$n$次 | @sec:prj-examples |
| $I^{\mathrm{sat}}$ | $I$的饱和 | @sec:prj-examples |
| $\operatorname{Bl}_Z X$ | $X$沿$Z$的吹胀 | @sec:prj-blow-up |
| $A[I/f]$ | $A_f$的子环，由$A$和所有$a/f$（其中$a \in I$）生成 | @sec:prj-blow-up |
| $(I : x_i^\infty)$ | 满足$x_i^NF \in I$（对某个$N$）的$F$ | @sec:prj-computing |
