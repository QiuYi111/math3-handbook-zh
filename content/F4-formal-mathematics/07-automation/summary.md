---
title: 本章小结
---

- 根据目标的形式选择策略，如@fig:auto-opening所示。有些策略针对某一类固定的目标，另一些策略则进行搜索。
- `simp`用 simp 集（@def:auto-simp-set）进行重写，直到达到正规形（@def:auto-normal-form）。使用`simp?`，并保留它打印出的`simp only`行，分支末尾除外。将 simp 引理从复杂形式指向简单形式，且绝不同时标记两个方向。
- `norm_num` 对数值进行计算并证明素性。`decide` 在内核中运行决策过程（@def:auto-decision-procedure），需要一个没有自由变量的目标。`omega` 处理 `ℕ` 和 `ℤ` 上的线性算术，并支持从 `ℕ`、`/` 和 `%` 中减去常量。`push_cast`、`norm_cast` 和 `exact_mod_cast` 负责移动类型转换。
- `ring` 通过比较正规形来证明交换环中的等式（@prop:auto-ring-normal-form）。`field_simp` 消去分母，这些分母由假设可知非零。`linear_combination` 从假设的组合中证明等式，`abel` 和 `group` 在群中工作。
- `linarith`找出一个证明（@def:auto-certificate）：非负系数，把假设变成 $0 < 0$。根据 Farkas 引理（@thm:auto-farkas），只要有序域上的线性系统无解，就存在这样的系数，而 Fourier–Motzkin 消元法可以找出这些系数。
- `nlinarith`先把假设和提示相乘，`positivity`给语法树的每个节点赋予一个符号，`gcongr`比较两个形状相同的表达式，`bound`把它们结合起来。
- `tauto` 判定命题逻辑。`aesop` 用安全规则和不安全规则搜索目标树，`grind` 把同余闭包与求解器结合，`fun_prop` 从函数的结构证明连续性及类似性质。
- 没有一种策略能解决所有问题，有些策略在其适用范围内也不完备：`omega`在`grind`能证明的方程组上会失效。阅读错误信息中的原子部分，给策略补上它缺少的引理，把较慢的目标拆成更小的步骤，并把那些可能因 Mathlib 变化而失效的步骤显式写出来。
