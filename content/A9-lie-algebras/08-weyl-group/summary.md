---
title: 本章小结
---

- 韦伊群$W$由反射$s_\alpha$生成。它是$\Phi$的一个有限置换群，且$ws_\alpha w^{-1} = s_{w\alpha}$（@prop:wgrp-finite）。
- $W(A_n)$就是$S_{n+1}$。$W(B_n) = W(C_n)$有$2^nn!$个元素，且当$n \geq 2$时，$W(D_n)$有$2^{n-1}n!$个元素（@prop:wgrp-classical）。
- $s_i$ 对除 $\alpha_i$（@lem:wgrp-simple-permutes）以外的正根进行置换。基本反射生成 $W$，且每个根都是某个基本根的像（@thm:wgrp-generated）。
- 长度$\ell(w)$是$w$使正根变为负根的次数。$\ell(ws_i)$是$\ell(w) + 1$或$\ell(w) - 1$，由$w\alpha_i$（@prop:wgrp-length-inversions）的符号决定。一个不是最短长度的词可以失去两个字母（@lem:wgrp-deletion）。
- 对于任意两个室，恰好有一个$w \in W$将第一个送至第二个。同样的情形也适用于基底（@thm:wgrp-regular）。
- $E$中的每一个轨道都包含闭合基本室的一个点（@prop:wgrp-fundamental-domain）。固定这个点的简单反射生成其稳定子（@prop:wgrp-stabilizer）。
- 最长元素$w_0$将$\Phi^+$映射到$\Phi^-$，长度为$N$，且$w_0^2 = e$（@prop:wgrp-longest）。
- 关系式$(s_is_j)^{m_{ij}} = e$，其中$m_{ii} = 1$、$m_{ij} \in \{2, 3, 4, 6\}$，给出了$W$的一个表示（@thm:wgrp-presentation）。
- $W$的阶是$\ell$个轨道大小的乘积（@alg:wgrp-order）。在每个不可约类型中，$2N = \ell h_W$（@prop:wgrp-coxeter-table）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $W$，$W(\Phi)$ | 根系$\Phi$的韦伊群 | @sec:wgrp-definition |
| $s_i$ | 简单根$\alpha_i$的反射 | @sec:wgrp-simple |
| $a_{ij}$ | 两个简单根确定的整数$2(\alpha_i, \alpha_j)/(\alpha_j, \alpha_j)$ | @sec:wgrp-simple |
| $\ell(w)$ | $w$的长度，即由$w$的乘积表示时的最少简单反射个数 | @sec:wgrp-length |
| $\operatorname{Inv}(w)$ | 正根集合中被$w$映射为负根的那些根 | @sec:wgrp-length |
| $n(w)$ | $\operatorname{Inv}(w)$的元素个数，等于$w$的长度 | @sec:wgrp-length |
| $C$，$\overline{C}$ | 基本室，以及闭合基本室 | @sec:wgrp-chambers |
| $w_0$ | $W$的最长元素 | @sec:wgrp-longest |
| $N$ | 正根的个数 | @sec:wgrp-longest |
| $m_{ij}$ | 简单反射$s_i$与$s_j$的乘积的阶 | @sec:wgrp-presentation |
| $c$ | 所有简单反射按编号顺序的乘积 | @sec:wgrp-orders |
| $h_W$ | 考克斯特数，即$c$的阶 | @sec:wgrp-orders |
