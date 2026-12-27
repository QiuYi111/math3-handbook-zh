---
title: 本章小结
---

- 规则${\forall}\mathrm{E}$由$\forall x \, \varphi$推出$\varphi[t/x]$，规则${\forall}\mathrm{I}$由$\varphi$推出$\forall x \, \varphi$（@def:fnd-forall-rules）。各替换必须合法（可代入）。
- ${\forall}\mathrm{I}$的特征变量条件说：$x$在前提（@def:fnd-eigenvariable）的开放假设中不自由。它是“令$x$为任意”的形式化表达，没有它，这些规则会推出错误的句子（@fig:fnd-faulty-forall）。
- 规则${\exists}\mathrm{I}$由实例$\varphi[t/x]$推出$\exists x \, \varphi$。规则${\exists}\mathrm{E}$由$\exists x \, \varphi$和一个从$\varphi$推出$\psi$的推导得到$\psi$，其中$x$在$\psi$中不自由，在其他开放假设（@def:fnd-exists-rules）中也不自由。它是“取$x$使得……”的形式。
- 等式规则是$t = t$，以及由$t = u$把$t$替换为$u$（@def:fnd-equality-rules）。对称性、传递性和同余性随之成立（@prop:fnd-equality-derived）。
- 一阶推导使用这些规则和第三章的规则（@def:fnd-derivable）。它们推出量词的否定律（@prop:fnd-quantifier-negation）、交换关系$\exists x \, \forall y \, \varphi \vdash \forall y \, \exists x \, \varphi$（@prop:fnd-exchange）、饮者公式（@prop:fnd-drinker），以及由公理得到的关于群的事实（@prop:fnd-group-identity）。
- 可靠度：如果$\Gamma \vdash \varphi$，则$\Gamma \models \varphi$（@thm:fnd-soundness）。${\forall}\mathrm{I}$和${\exists}\mathrm{E}$两种情形使用重合引理，特征变量条件正是在这里需要的。反模型证明不存在推导（@cor:fnd-countermodel）。
- 理论是句子的集合；当它不能推出$\bot$时，称它是一致的（@def:fnd-consistent-theory）。有模型的理论是一致的（@cor:fnd-consistent-if-model）。对句子，演绎定理成立（@thm:fnd-deduction）。
- 检查器在按规则推演的同时检验特征变量条件，并维护一个当前生效条件的栈（@alg:fnd-eigenvariable）。其代价随一条路径上量词步骤的数目增长（@prop:fnd-check）。
