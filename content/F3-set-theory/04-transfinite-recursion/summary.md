---
title: 本章小结
---

- 超限归纳法只用一个步骤，就能为良序中的每个点和每个序数证明一个命题：若它在$\alpha$以下成立，则它在$\alpha$成立（@thm:tfr-induction）。这一步分成$0$、后继和极限三种情形（@prop:tfr-induction-three）。极限情形用于跨过$\omega$。
- 当每个非空子集都有极小元时，关系称为良基的（@def:tfr-well-founded）。归纳法对每个良基关系都适用（@prop:tfr-well-founded-induction）。由基础公理，属于关系在每个集合上都是良基的，且每个非空类都有一个$\in$-极小元（@prop:tfr-epsilon-well-founded）。
- 有限良基关系中点的秩，是从该点出发的最长下降链的长度。@alg:tfr-rank通过递归计算秩，并检测循环。
- 类函数由公式给出（@def:tfr-class-function）。对每个类函数$G$，恰有一个序数上的类函数$F$，满足$F(\alpha) = G(F \restriction \alpha)$（@thm:tfr-recursion，@prop:tfr-recursion-unique）。证明的办法是把近似粘合起来，并在极限处用替换公理把它们收集起来。同样的结论对良基关系也成立（@thm:tfr-recursion-wf）。
- 三分支递归由$F(\alpha)$给出$F(0)$和$F(\alpha + 1)$，并由先前的值给出$F(\lambda)$（@prop:tfr-three-cases）。例子有函数的迭代、和$\alpha + \beta$且$1 + \omega = \omega \ne \omega + 1$的情形，以及阶段$V_\alpha$。
- 正常函数是严格递增且在极限处连续的（@def:tfr-normal）。它满足$f(\alpha) \ge \alpha$，且$\sup_n f^n(\alpha)$是它不低于$\alpha$的最小不动点（@thm:tfr-fixed-point）。$\alpha \mapsto \omega + \alpha$的最小不动点是$\omega^2$。
- 一个良基础的扩张关系恰好同构于$\in$在恰好一个传递集上的作用，由坍缩$\pi(x) = \{\pi(y) : y \mathrel{R} x\}$（@def:tfr-extensional，@thm:tfr-mostowski）可得。一个良序的坍缩就是其序类型。@alg:tfr-collapse通过阿克曼码计算有限关系的坍缩。
- 在 Mathlib 中，`WellFounded.fix`是关于良基础关系的递归，`Ordinal.limitRecOn`是具有三种情况的递归，`Order.IsNormal`是一个正常函数，`Ordinal.nfp`是下一个不动点。Mathlib 没有 Mostowski 压缩。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{pred}_{R}(x)$ | 关系$R$下$x$的前驱集合 | @sec:tfr-well-founded |
| $\operatorname{rk}_{R}(x)$ | $x$ 在一个良序关系 $R$ 中的序数 | @sec:tfr-well-founded |
| $\pi$ | 兰兰对一个良基础扩展关系的莫斯科夫坍缩 | @sec:tfr-mostowski |
