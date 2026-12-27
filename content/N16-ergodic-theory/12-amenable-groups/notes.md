---
title: 补充阅读
---

## 历史

Banach 和 Tarski 于 1924 年发表了他们的悖论 [@banachtarski1924]。Von Neumann 1929 年的论文研究了具有不变平均的群，并找到了悖论背后的自由群 [@vonneumann1929c]。Følner 关于有限集的条件来自 1955 年 [@folner1955】。Day 关于不变平均的论文标题中有“amenable”一词 [@day1957】。

Wiener 于 1939 年证明了多维球体的极大不等式，并将其用于多个可交换流 [@wiener1939】。Calderón 1968 年的笔记处理了从群到系统的这一步 [@calderon1968】，我们在@prop:flr-maximal中使用了这一步。Lindenstrauss 于 2001 年证明了缓和序列的逐点定理 [@lindenstrauss2001】。

## 它去了哪里

N51 进一步研究顺从群，也包括不可数的群。N43 研究更大群的回归性。Einsiedler、Katok 和 Lindenstrauss 通过研究不变测度证明，Littlewood 猜想的例外集合的豪斯多夫维数为$0$[@einsiedlerkatoklindenstrauss2006]。

## 其他书籍

Einsiedler 和 Ward 讨论了不必可数的群 [@einsiedler2011, 第8章]。Kerr 和 Li 的书讨论可数群的作用，包括熵和 sofic 群 [@kerrli2016】。Glasner 以粘合（joinings）为基础建立了一般群的理论 [@glasner2003】。

Mathlib 中有 Følner 序列，即`IsFoelner`，用于作用在测度空间上的群；而`IsFoelner.amenable`给出一个不变平均 [@mathlib2026]。该文件本身指出，那里还缺少顺从群的定义。
