---
title: 本章小结
---

- 图灵把按规则计算的人分析成有限个符号、有限种心理状态、有限的视野、一次只改一处、移动距离有限（@sec:turm-analysis，@fig:turm-machine）。剩下的就是一台有有限表格、一条无限长的纸带和一个读写头的机器。
- 图灵机有一个带空白符号$\sqcup$的纸带字母表、一个有限状态集和一个部分转移函数$\delta(q, a) = (b, D, p)$（@def:turm-machine）。一个格局$u\,q\,v$由状态、纸带和读写头下的格子组成；转移函数$\delta$没有定义时，一次运行就停止（@def:turm-configuration，@alg:turm-run）。若图灵机在输入$1^{x_1} \sqcup \cdots \sqcup 1^{x_k}$上的运行恰好当$f(x) \downarrow$时停止，且从读写头处起写下$1^{f(x)}$，其余为空白，则它计算$f$（@def:turm-computable，@fig:turm-trace）。
- 时空图逐行画出一段运行（@fig:turm-opening，@fig:turm-copy）。Succ 用$2n + 2$或$2n + 3$步以二进制加$1$（@eq:turm-succ，@prop:turm-binary-successor）。Copy 需要$2(n + 1)^2$步，Pal 至多用$\frac{(n + 1)(n + 2)}{2} + 1$步判定回文（@prop:turm-palindromes，@fig:turm-state-diagram）。
- 一根单向带、两个符号以及多根带可以计算相同的函数（@thm:turm-one-way，@prop:turm-two-symbols，@def:turm-multitape）。一根带通过轨道模拟$k$根带，代价为$O((n + t)^2)$步对应$t$步（@alg:turm-multitape，@thm:turm-multitape，@fig:turm-multitape，@fig:turm-slowdown）。
- 图灵机在其纸带上运行寄存器程序，寄存器用一元表示。寄存器程序运行图灵机，把纸带看成以$d$为底的两个数（@thm:turm-simulates-regm，@thm:turm-regm-simulates，@fig:turm-regm-on-tape，@fig:turm-tape-as-numbers）。因此，图灵机和寄存器机计算同样的部分函数（@thm:turm-equivalence）；若输入和输出用编码给出，两个寄存器就够了（@prop:turm-two-counters）。
- $\Sigma(n)$和$S(n)$是在空白纸带上停机的、有$n$个状态的机器能达到的最大$1$数和最大步数（@def:turm-busy-beaver）。对所有$\bigl(4(n + 1)\bigr)^{2n}$台机器进行搜索可得到下界，$\Sigma(3) = 6$、$S(3) = 21$（@alg:turm-busy-beaver、@fig:turm-busy-beaver）。第6章证明$\Sigma$不可计算。

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\sqcup$ | 磁带的空白符号 | @sec:turm-machine |
| $\Sigma(n)$ | 一台有 $n$ 个状态的机器停机时留下的最多 1 的个数 | @sec:turm-busy-beaver |
| $S(n)$ | 一台有 $n$ 个状态的机器停机前走过的最多步数 | @sec:turm-busy-beaver |
