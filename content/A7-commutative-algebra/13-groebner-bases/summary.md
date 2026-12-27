---
title: 本章小结
---

- 单项式序是单项式上的全序：乘积保持这个序，且$1$最小。它是良序（@prop:grob-well-ordered）。字典序、分次字典序和分次反字典序是主要的例子。分次字典序和分次反字典序在两个变量时一致，但在三个变量时不一致。
- 除以非零的$f_1, \dots, f_s$得到$f = \sum_i q_i f_i + r$，其中$r$没有哪一项能被任何$\mathrm{LM}(f_i)$整除，且$\mathrm{LM}(q_i f_i) \le \mathrm{LM}(f)$（@thm:grob-division）。一般来说，$r$取决于列表的顺序。
- $I$的一个格罗布纳基是$I$中一组非零元素的有限集合，其首项单项式生成$\operatorname{in}(I)$。每个理想都有一个，且它生成$I$（@prop:grob-exists）。
- 对格罗布纳基而言，余式是唯一的（@prop:grob-unique-remainder），且$f \in I$当且仅当它是$0$（@cor:grob-membership）。
- 非零生成元构成格罗布纳基，当且仅当它们的所有S-多项式的余式都是$0$（@thm:grob-criterion）。Buchberger算法把不为$0$的余式加入，并且会停止（@thm:grob-algorithm）。
- 每个理想对于每种顺序都有且仅有一个约化格罗布纳基（@thm:grob-reduced）。这决定了两个理想是否相等。
- 对于字典序下的格罗布纳基，不含$x_1, \dots, x_l$的元素构成消元理想$I_l$的格罗布纳基（@thm:grob-elimination）。对于点$(t^2, t^3)$，这给出$y^3 - z^2$。
- 标准单项式构成$P/I$的一个基。若$I$是齐次的，则对于任意顺序（@prop:grob-macaulay），$I$与$\operatorname{in}(I)$具有相同的希尔伯特函数。扭曲三次曲线有$3d + 1$。
- $f$属于$\operatorname{rad}(I)$，当且仅当$I$和$1 - tf$的约化基是$\{1\}$（@prop:grob-radical-membership）。消元$t$后，由$tI$和$(1 - t)J$得到$I \cap J$（@prop:grob-intersection）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathrm{LT}(f)$ | 非零多项式$f$的首项，及其系数 | @sec:grob-orders |
| $\mathrm{LM}(f)$ | 非零多项式$f$的首项，系数为1 | @sec:grob-orders |
| $\mathrm{LC}(f)$ | 非零多项式的首项系数 $f$ | @sec:grob-orders |
| $\operatorname{in}(I)$ | 理想$I$的初始理想，由其非零元素的首项单项式生成 | @sec:grob-orders |
| $S(f, g)$ | 两个非零多项式 $f$ 和 $g$ 的 S-多项式 | @sec:grob-buchberger |
| $I_l$ | 第$l$步消元理想 of $I$，其不含$x_1, \dots, x_l$的元素 | @sec:grob-elimination |
