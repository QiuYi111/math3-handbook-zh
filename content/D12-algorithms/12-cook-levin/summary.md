---
title: 本章小结
---

- CNF-SAT 询问一个合取范式公式是否有一个满足赋值。它属于NP类；用回溯加单位传播可以判定它，在最坏情况下时间为指数级（@def:ckl-cnf-sat，@prop:ckl-sat-in-np，@alg:ckl-dpll）。
- 跑程的表逐行列出它的配置。三个单元格组成的窗口及其下方的单元格，根据上一行确定每一行（@def:ckl-tableau，@def:ckl-window，@lem:ckl-windows）。
- Cook-Levin定理：CNF-SAT是NP完全问题。该证明的公式中，表项的每个单元格和每个符号都有一个变量，对于单元格、起始状态、移动和接受共有$O(T^2)$个子句（@thm:ckl-cook-levin）。
- 长句可以拆分成带新变量的链，因此3-SAT是NP完全问题。2-SAT可在线性时间内求解（@def:ckl-three-sat，@thm:ckl-three-sat，@prop:ckl-two-sat）。
- 组件是实例中对应一个变量或一个子句的部分。为每个子句画一个三角形，并在相反文字之间画边，可将3-SAT归约到独立集问题，进而归约到团问题和顶点覆盖问题（@prop:ckl-independent-set，@cor:ckl-clique-cover）。
- 调色板、文字对和“或”型组件将3-SAT归约到3着色问题。两种颜色很容易，三种或更多颜色则是NP完全的（@lem:ckl-or-gadget，@thm:ckl-colouring）。
- 变量对应的行与子句对应的迂回路径将3-SAT归约到有向哈密顿回路问题。将节点拆分为三个部分可去掉方向性，进而得到旅行商问题（@lem:ckl-detour，@thm:ckl-hamiltonian，@prop:ckl-undirected，@cor:ckl-tsp）。
- 十进制数字将3-SAT归约到子集和问题，再归约到背包问题和划分问题。这些数字是指数级的，因此这并不违背伪多项式表（@thm:ckl-subset-sum，@cor:ckl-knapsack-partition）。
- Karp的21个问题和Garey与Johnson的目录是常见的归约来源。一个NP难问题需要指数级精确算法、特例、近似法或启发式方法，而随机3-SAT在比例接近4.27时最难。
- 在Lean中，一个CNF公式是一个子句列表，小规模公式的可满足性由`decide`检验，Mathlib中描述了图的独立集和染色。
