---
title: 本章小结
---

- 一个具有非阿基米德绝对值的域的完备化具有相同的值群和相同的剩余域（@prop:lcmp-invariants）。将绝对值保持不变地嵌入到完备域中的映射以唯一方式延拓（@prop:lcmp-extension），因此具有稠密子域的完备域是其完备化（@cor:lcmp-recognize）。
- 在具有非阿基米德绝对值的完备域中，一个级数收敛当且仅当它的项趋于 0。项的顺序无关紧要（@prop:lcmp-series），且若对每个 $\varepsilon > 0$，仅有有限项大于 $\varepsilon$（@lem:lcmp-double-series），则双级数可以按行或按列相加。
- 每个具有离散赋值的完备域中的元素，都可以唯一地表示为级数$\sum s_i\pi^i$，其中数字$s_i$来自一组代表元（@thm:lcmp-expansion）。环$\mathcal{O}_K$是环$\mathcal{O}_K/\pi^n$的逆极限（@prop:lcmp-limit）。
- $k((t))$是$k(t)$在$t$（@prop:lcmp-laurent-field）处的完备化。一个级数是有理函数，当且仅当它的系数从某一项开始满足一个线性递推关系，而对于有限$k$，当且仅当它的系数从某一项开始是周期性的（@prop:lcmp-rational）。
- 具有非平凡非阿基米德绝对值的域，当且仅当是完备的、带有离散赋值且残差域有限时，才是局部紧致的（@thm:lcmp-locally-compact）。这类域称为局部域。在这些局部域中，若一个方程组对每个$\pi^n$模意义下有整数解，则它就有整数解（@cor:lcmp-congruences）。
- $K^\times \cong \mathbb{Z} \times U_K$，且对于局部域$U_K$是紧致且开集（@prop:lcmp-units）。有限指数的闭子群是开集（@lem:lcmp-open-subgroups）。
- 对于次数为$n$的扩张，有$ef \leq n$（@lem:lcmp-ef-bound）。全局域在其非阿基米德位处的完备化是局部域（@prop:lcmp-global）。
- 第$w \mapsto w(2 - uw)$步使$u^{-1}$（@alg:lcmp-inverse）的正确数字位数加倍。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\hat K$ | 域$K$的完备化 | @sec:lcmp-completion |
| $K_v$ | $K$在位置$v$处的完备化 | @sec:lcmp-completion |
| $\lvert K^\times \rvert$ | $K$的取值群，一个由正实数构成的群 | @sec:lcmp-completion |
| $\sum_{i \geq m} s_i\pi^i$ | 以一组代表元为数字，关于一个一致化元的展开 | @sec:lcmp-expansion |
| $k((t))$ | $k$上的形式洛朗级数域 | @sec:lcmp-laurent |
| $\lvert x \rvert_K$ | 局部域的归一化绝对值 $K$ | @sec:lcmp-local-fields |
| $U_K$ | $K$ 的整数环的单位群 | @sec:lcmp-units |
| $U_K^{(n)}$ | 模一致化元的$n$次幂同余于 1 的单位群 | @sec:lcmp-units |
