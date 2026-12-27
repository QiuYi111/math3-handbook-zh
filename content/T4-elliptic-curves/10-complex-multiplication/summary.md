---
title: 本章小结
---

- 曲线$\mathbb{C}/\Lambda_\tau$有$\mathbb{Z}$以外的自同态，当且仅当$\tau$是虚二次域（@lem:cmul-quadratic-tau，@def:cmul-cm）。
- 虚二次域$K$中的阶为$\mathbb{Z} + f\mathcal{O}_K$，其判别式为$f^2 d_K$，每个判别式$D$对应唯一一个阶$\mathcal{O}_D$。CM格就是理想，相差一个位似（@thm:cmul-orders，@prop:cmul-lattice-ideal）。
- 每个本原正定二元二次型都等价于唯一一个约化型。类数$h(D)$统计判别式为$D$的约化型个数（@thm:cmul-reduced-unique，@def:cmul-class-number）。
- 判别式$D$的约化型对应于$\mathbb{C}$上自同态环为$\mathcal{O}_D$的$h(D)$条曲线（@prop:cmul-forms-curves）。
- q展开可计算$j$，并可计算$j(\sqrt{-2}) = 8000$。恰有13个判别式的类数为1，这是引用的一个定理（@prop:cmul-j-values，@thm:cmul-class-one）。
- 希尔伯特类多项式$H_D$的系数为整数，这是引用的一个定理。因此$e^{\pi\sqrt{163}}$与某个整数相差不到$10^{-12}$（@thm:cmul-integrality，@prop:cmul-163）。
- 当$p \equiv 1 \pmod 4$时，曲线$y^2 = x^3 - x$满足$a_p = 2A$，其中$p = A^2 + B^2$，$B$为偶数且$A + B \equiv 1 \pmod 4$。对$y^2 = x^3 + 1$也有类似公式（@thm:cmul-gaussian-count，@prop:cmul-eisenstein-count）。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $[i]$ | $y^2 = x^3 - x$的自同构$(x, y) \mapsto (-x, iy)$ | @sec:cmul-examples |
| $[\omega]$ | $y^2 = x^3 + 1$的自同构$(x, y) \mapsto (\omega x, y)$ | @sec:cmul-examples |
| $\omega$ | 由$(-1 + \sqrt{-3})/2$给出的1的立方根 | @sec:cmul-examples |
| $R(\Lambda)$ | 乘子$c$：满足$c \Lambda$包含于$\Lambda$ | @sec:cmul-examples |
| $\mathcal{O}_K$ | 虚二次域$K$的整数环 | @sec:cmul-orders |
| $d_K$ | 虚二次域$K$的判别式 | @sec:cmul-orders |
| $\mathcal{O}_D$ | 判别式为$D$的阶 | @sec:cmul-orders |
| $[a, b, c]$ | 二元二次型 $ax^2 + bxy + cy^2$ | @sec:cmul-forms |
| $\tau_f$ | 形式$f$在上半平面中的根 | @sec:cmul-forms |
| $h(D)$ | 判别式$D$的类数 | @sec:cmul-forms |
| $q$ | 数$e^{2 \pi i \tau}$ | @sec:cmul-j-values |
| $H_D(x)$ | $D$的希尔伯特类多项式 | @sec:cmul-integrality |
