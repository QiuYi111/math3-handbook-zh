---
title: 本章小结
---

- 一个文字是变量或其否定，一个子句是若干文字的析取（@def:bool-literal）。一个合取范式是若干子句的合取（@def:bool-cnf），一个析取范式是若干文字合取的析取（@def:bool-dnf）。
- 每个公式都等价于一个析取范式（DNF）和一个合取范式（CNF）（@thm:bool-normal-form）：可从表中读出，或用逻辑定律重写（@alg:bool-cnf）。某些公式需要指数级大小的合取范式（@prop:bool-cnf-blowup）。
- 每个布尔函数都是某个由$\neg$、$\wedge$、$\vee$构成的公式所表示的函数（@thm:bool-functional-completeness），因此$\{\neg, \wedge\}$、$\{\to, \bot\}$和$\{\uparrow\}$都是功能完备的。$\{\wedge, \vee, \to\}$则不是，因为它的公式在所有变量都为真时都为真（@prop:bool-monotone-incomplete）。
- 布尔代数具有并、交、补、0和1，并满足@def:bool-algebra中的公理。例子有：$\mathcal{P}(X)$、$\mathbf{2}$、$\mathbb{N}$的有限子集和余有限子集，以及公式模等价构成的林德鲍姆代数$\mathcal{L}_V$（@prop:bool-lindenbaum）。@prop:bool-laws中的定律可由公理推出；当$a \wedge b = a$时，有$a \leq b$；在$\mathcal{L}_V$中，这个序就是$\models$。布尔代数是有$aa = a$的环（@prop:bool-ring）。
- 原子是最小的非零元素（@def:bool-atom）。有限布尔代数同构于其原子集合的幂集（@thm:bool-finite-representation），因此它有$2^n$个元素。对于含$n$个变量的$\mathcal{L}_V$，这就给出了$2^{2^n}$个等价类，并再次得到DNF。
- 滤子是包含1、对交封闭且向上封闭的集合（@def:bool-filter），超滤子是极大的真滤子（@def:bool-ultrafilter）。真滤子是超滤子，当且仅当对每个$a$，它包含$a$或$a'$（@prop:bool-ultrafilter-char）。超滤子与到$\mathbf{2}$的同态一一对应；对于$\mathcal{L}_V$，它们与真值指派一一对应。
- 在可数布尔代数中，每个真滤子都包含在某个超滤子中（@lem:bool-ultrafilter-exists）；佐恩引理去掉了“可数”这个条件。斯通定理：每个布尔代数都同构于一个集合代数，同构由$a \mapsto \{U : a \in U\}$给出（@thm:bool-stone）。
- SAT问的是：一个有限的子句集是否可满足（@def:bool-sat）。对于霍恩公式，标记算法能在线性时间内判定（@thm:bool-horn-sat）。Tseitin变换把每个公式转换成一个线性大小的CNF，该CNF可满足当且仅当原公式可满足（@prop:bool-tseitin）。库克定理说，NP中的每个问题都可归约到SAT。
- DPLL 使用单位传播、纯文字和分裂（@alg:bool-dpll），且它是正确的（@prop:bool-dpll-correct）。在鸽巢原理公式$P_n$上，它需要指数时间。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $p \uparrow q$ | 连接词“与非”（NAND）：仅当两部分都为1时，其值为0 | @sec:bool-complete-sets |
| $a'$ | 布尔代数中元素的补 | @sec:bool-algebras |
| $a \oplus b$ | 一个布尔环的和，$(a \wedge b') \vee (a' \wedge b)$ | @sec:bool-algebras |
| $\mathbf{2}$ | 两个元素 0 和 1 构成的布尔代数 | @sec:bool-algebras |
| $\mathcal{L}_{V}$ | 公式集合在逻辑等价意义下的林德鲍姆代数 | @sec:bool-algebras |
| $\operatorname{At}(B)$ | 布尔代数中所有原子的集合 | @sec:bool-atoms |
| $\operatorname{Ult}(B)$ | 布尔代数中所有超滤子的集合 | @sec:bool-ultrafilters |
