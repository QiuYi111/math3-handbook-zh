---
title: 本章小结
---

- 算法是一份有限的指令列表，它对有限数据进行离散步骤的操作，每一步均由指令和数据共同确定（@sec:rgm-algorithms）。希尔伯特的判定问题询问是否存在一个能判定一阶逻辑有效性的算法。要证明其不存在，需要对所有算法有精确的定义。
- 寄存器机有寄存器$R_0, R_1, \dots$，存放自然数；程序是带编号的指令列表，指令有$\mathrm{inc}(r)$、$\mathrm{dec}(r, k)$和$\mathrm{halt}$（@def:rgm-machine、@def:rgm-program、@fig:rgm-instructions）。一个配置$(\ell; r_0, r_1, \dots)$决定下一个配置，运行的轨迹列出它经过的配置（@def:rgm-configuration、@alg:rgm-run）。Add执行$3x + 3y + 2$步后以$x + y$终止（@prop:rgm-add、@fig:rgm-opening）。若一次运行重复某个配置，它就永不终止（@fig:rgm-never-halts）。
- 一个部分函数$f \colon A \rightharpoonup B$定义在$A$的一个子集上；$f(a) \downarrow$和$f(a) \uparrow$说明它是否被定义，而$\simeq$是克林等于（@def:rgm-partial-function）。当程序在$x$上终止时，就计算出$f$，这等价于$f(x) \downarrow$，其中$f(x)$属于$R_0$，而$f$是可计算的，当且仅当存在某个程序能计算它（@def:rgm-computable）。Mult 需要$x(7y + 3) + 1$步（@prop:rgm-mult，@fig:rgm-flowchart），Div 计算商和余数，但在$y = 0$时永不终止（@prop:rgm-div，@fig:rgm-division）。
- 宏指令 goto、clear、copy 和 call 展开为使用新寄存器的简单指令，且展开过程保持运行序列（@alg:rgm-expand、@prop:rgm-macro、@fig:rgm-macro）。因此，可计算函数在组合下是封闭的。
- 配对$\pi(m, n) = T(m + n) + n$及其分量都是可计算的（@alg:rgm-pair、@thm:rgm-pairing-computable、@fig:rgm-pairing）。迭代配对能给有限序列一一对应地编码，长度和各项都可计算（@thm:rgm-sequence-coding、@fig:rgm-prime-powers）；以$b$为基数的双基数制给字符串编码（@prop:rgm-strings）。所以数字就是程序所需的全部数据。
- 若一个集合的指示函数是可计算的，则称该集合是可判定的（@def:rgm-decidable）。偶数集、素数集以及命题逻辑的重言式集都是可判定的；可判定集合对取补集、取并集和取交集封闭（@thm:rgm-decidable-closure）。
- 每一个数都是恰好一个程序的数目 $P_e$（@prop:rgm-numbering）。可计算函数有可数多个，而所有函数有不可数多个 $\mathbb{N} \to \{ 0, 1 \}$，对角函数 $d$是全定义的且不可计算（@thm:rgm-uncomputable-exists，@fig:rgm-counting）。

| 符号 | 含义 | 小节 |
| --- | --- | --- |
| $A \rightharpoonup B$ | 从一个集合到另一个集合的偏函数 | @sec:rgm-computable |
| $f(a) \downarrow$ | 有定义，用于描述部分函数的值 | @sec:rgm-computable |
| $f(a) \uparrow$ | 无定义，用于描述部分函数的值 | @sec:rgm-computable |
| $x \simeq y$ | 克莱尼相等，两边均未定义，或两边均定义且相等 | @sec:rgm-computable |
| $\varphi_e$ | 编号为$e$的程序所计算的部分函数 | @sec:rgm-counting |
