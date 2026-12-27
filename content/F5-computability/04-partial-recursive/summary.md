---
title: 本章小结
---

- 最小化$\mu y \, [\, f(x, y) = 0 \,]$是满足$f(x, y) = 0$的最小$y$，前提是所有更早的值都有定义。若不存在这样的$y$，或搜索先遇到未定义的值（@def:murec-minimization，@fig:murec-search），则结果未定义。若搜索跳过未定义的值，就能判定停机问题。
- 偏递归函数由初始函数经复合、原始递归和最小化构造而成，其定义域见@prop:murec-composition-partial（@def:murec-partial-recursive）。全函数是总递归函数；这类函数比原始递归函数更广，因为它包含阿克曼–彼得函数（@def:murec-total-recursive）。递增函数的逆和反例搜索都是例子（@prop:murec-inverse，@eq:murec-goldbach）。带调用预算的求值器会返回值或“目前未定义”，而任何预算都无法区分这两种情况（@alg:murec-eval）。
- 编译器把每个项转换成寄存器程序：复合变成调用，递归变成计数循环，最小化变成检测$0$的循环（@alg:murec-compile，@thm:murec-recursive-computable，@fig:murec-compile）。这些程序是正确的，但很长。
- 寄存器程序的配置和运行过程用数字编码（@eq:murec-config-code，@fig:murec-coding）。一步是原始递归的（@lem:murec-set，@thm:murec-step-primitive），克莱尼谓词$T_k(e, x, s)$“$s$是$P_e$在$x$上的停机运行”也是，输出函数$U$同样是（@def:murec-t-predicate，@alg:murec-t-predicate，@fig:murec-t-predicate）。
- 克莱尼标准型：$\varphi^{(k)}_e(x) \simeq U(\mu s \, [\, T_k(e, x, s) \,])$，因此每个可计算函数都是部分递归的，且只需一次搜索即可（@thm:murec-normal-form、@fig:murec-normal-form、@prop:murec-one-mu）。
- 注册机、图灵机和偏递归函数计算相同的偏函数（@thm:murec-equivalence，@fig:murec-opening）。编码把结果推广到字符串、整数和列表（@prop:murec-strings）。
- 丘奇–图灵论题说，这些就是算法所能计算的函数（@def:murec-church-turing）。它依据的是各模型之间的一致性，以及图灵的分析和甘迪的原则（@fig:murec-thesis，@fig:murec-gandy）。它不涉及物理或速度；本书把它当作一个承诺：有人能写出程序。
- Mathlib 有相同的理论：`Nat.rfind`，`Nat.Partrec`，代码`Nat.Partrec.Code`与`eval`，以及带有预算`evaln`的求值器，该求值器是原始递归的（@fig:murec-code-tree）。

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mu y \, [\, f(x, y) = 0 \,]$ | 最小 $y$ 使得 $f(x, y) = 0$ 和 $f(x, z)$ 对每一个 $z < y$ 有定义，若不存在则未定义 | @sec:murec-minimization |
| $\operatorname{Mu}(f)$ | $f$的最小化项 | @sec:murec-partial |
| $\ulcorner c \urcorner$ | 寄存器程序的配置$c$的代码 | @sec:murec-from-machines |
| $\operatorname{set}(z, i, a)$ | 代码$z$，其第$i$项替换为$a$ | @sec:murec-from-machines |
| $\operatorname{rep}(v, n)$ | $n$个$v$的副本的代码 | @sec:murec-from-machines |
| $\operatorname{init}_k(e, x)$ | 程序$e$在$x$上运行的首个配置的代码 | @sec:murec-from-machines |
| $\operatorname{step}(e, c)$ | 具有代码$c$的配置之后的配置代码 | @sec:murec-from-machines |
| $\operatorname{Halt}(e, c)$ | 代码$c$对应的配置是终止的 | @sec:murec-from-machines |
| $T_k(e, x, s)$ | 克莱尼T谓词：$s$编码程序$e$在$k$个参数$x$上的停机运行 | @sec:murec-from-machines |
| $U(s)$ | 输出函数：以$s$编码的最后一个配置中$R_0$的内容 | @sec:murec-from-machines |
| $\zeta(n)$ | 整数$n$的代码，$2n$用于$n \ge 0$，$-2n - 1$用于$n < 0$ | @sec:murec-equivalence |
