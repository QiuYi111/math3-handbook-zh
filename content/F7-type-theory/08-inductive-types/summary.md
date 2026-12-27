---
title: 本章小结
---

- 系统T在简单类型演算（@def:indt-system-t，@fig:indt-system-t）中加入数和每个类型上的递归子$R_A$。它的项是强规范化的（@thm:indt-system-t-sn），它们定义皮亚诺算术证明为全的函数（@thm:indt-system-t-pa）。
- 一个声明给出形成、引入、消去和计算规则（@def:indt-declaration，@fig:indt-opening）。递归子对每个构造子有一个小前提，对每个递归参数有一个假设，并有一个可依赖于该值的动机（@def:indt-recursor，@fig:indt-recursor）。它的ι-规则保持类型（@thm:indt-recursor-type）；当每个递归参数的类型是$T\,\vec{p}$时，一个含$n$个构造子的值需要$n$个ι-步（@prop:indt-iota，@fig:indt-iota），而消去到`Prop`就是归纳（@prop:indt-induction）。
- 负构造子给出没有正规形的项，在`Prop`中则给出`False`的证明（@thm:indt-negative，@fig:indt-negative），所以声明必须是严格正的（@def:indt-positive）。
- W型是良基树的类型（@def:indt-w-type，@fig:indt-w-tree）。它们包含ℕ、列表和树（在函数外延性下）（@prop:indt-nat-w），并且是初始代数（@thm:indt-w-initial）。
- 族具有由构造子确定的索引（@def:indt-family，@fig:indt-families）。结构是只有一个构造子的类型，其投影来自递归子（@prop:indt-projection）。
- Lean通过`brecOn`编译结构递归（@prop:indt-compile，@fig:indt-compile），通过`Acc`和`WellFounded.fix`编译良基递归，其方程是一个定理（@prop:indt-acc，@fig:indt-acc）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $R_A$ | 系统T在类型$A$上的递归子 | @sec:indt-system-t |
| $\underline{k}$ | 系统T中$k$的数词 | @sec:indt-system-t |
| $T.\mathrm{rec}$ | 归纳类型$T$的递归子 | @sec:indt-recursor |
| $M_c$ | 构造子$c$的小前提 | @sec:indt-recursor |
| $\mathrm{W}_{a : A}\,B\,a$ | 标签为$A$、分支为$B$的W型 | @sec:indt-w-types |
| $\mathrm{sup}\,a\,f$ | 标签为$a$的W树节点 | @sec:indt-w-types |
| $b_l$ | $l$的各个尾部的值表 | @sec:indt-compile |
