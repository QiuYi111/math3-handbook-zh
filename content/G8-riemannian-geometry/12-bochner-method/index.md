---
title: 博赫纳方法：调和形式与基灵场
---

本章中$R(X, Y)Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z$，所以单位球面的曲率是$+1$。平直环面上形式$dx$是闭的，且每一点处的长度均为$1$。在亏格为$2$的曲面上，每个$1$-形式在任何度量下都有零点（@fig:boch-opening）。

::: figure fig:boch-opening {fig=g8-boch-opening width=1.0}
调和$1$-形式$\omega$的等值线：对直线的每个切向量$v$，有$\omega(v) = 0$。(a) 平直环面上的形式$2 \, dx + dy$。正方形的对边粘合。(b) $\mathbb{R}^3$中亏格为$2$的曲面，俯视图。下半部分是它的镜像。在交叉点附近，这些线构成鞍点：那里$\omega = 0$。第二个零点在它下方。
:::

调和形式是其上同调类中最短的闭形式。博赫纳方法计算其长度函数的二阶导数，结果中包含里奇曲率。若紧致流形上$\operatorname{Ric} \ge 0$，则每个调和$1$-形式长度恒定，且线性无关的至多$n$个。所以曲率限制了属于拓扑的第一贝蒂数。同一方法也用于处理$\operatorname{Ric} \le 0$的基灵场，并给出拉普拉斯算子第一特征值的下界。

## 目标

学完本章后，你可以：

- 计算$\delta\omega$和$\Delta_H\omega$，并判断一个形式是否为调和形式；
- 证明一类闭形式至多有一个调和形式，且该形式是最短的。
- 推导魏岑伯克公式与博赫纳公式；
- 在$\operatorname{Ric} \ge 0$下给$b_1$作上界估计，并用该界排除此类度量；
- 证明具有$\operatorname{Ric} < 0$的紧致流形的等距群是有限的。
- 证明利希内罗维茨的估计及等号成立的情形；
- 用程序计算最初几个特征值与调和形式。

## 先决条件

第2章：散度（@prop:lcc-divergence）、Hessian 与基灵方程（@prop:lcc-killing）。第4章：里奇曲率与曲率算子。第5章：雅可比场。第6章：等距群（@prop:hori-isometry-compact）。第10章：基灵–霍普夫定理（@thm:scc-killing-hopf）。G4：外微分与 de Rham 上同调。A2：霍奇星算子。
