---
title: 本章小结
---

- 根系是一个有限集合$\Phi$，它张成$E$，不含$0$，并且除了$\pm\alpha$之外不含其他倍数。反射$s_\alpha$保持该集合不变，数$\langle\beta, \alpha\rangle$都是整数（@def:rsys-root-system）。半单李代数的根构成一个根系（@thm:rsys-from-lie），余根也构成一个根系（@prop:rsys-dual）。
- 对于$\beta \neq \pm\alpha$，乘积$\langle\alpha, \beta\rangle\langle\beta, \alpha\rangle = 4\cos^2\theta$为$0$、$1$、$2$或$3$。由此得到七个角度；除$90^\circ$之外，长度之比为（@prop:rsys-pairs）。
- 若$\beta \neq \pm\alpha$且$(\alpha, \beta) > 0$，则$\alpha - \beta$是根（@cor:rsys-difference）。根链没有空隙，至多有四个根（@prop:rsys-strings）。
- 秩为$2$的根系有$A_1 \times A_1$、$A_2$、$B_2$和$G_2$（@thm:rsys-rank-two）。
- 正则向量给出一组基，而且每组基都这样得到（@thm:rsys-base-exists）。简单根之间的夹角是钝角或直角（@lem:rsys-obtuse）。
- 韦伊室与基一一对应（@prop:rsys-chambers-bases）。
- 从简单根出发，每次加上一个简单根，就能得到每一个正根，而且每一步得到的都是根（@prop:rsys-add-simple）。
- 每个根系都可以唯一地写成不可约根系的正交并（@prop:rsys-decomposition）；由一组基可以看出$\Phi$是否不可约（@prop:rsys-irreducible-base）。
- 半单李代数是单李代数，当且仅当它的根系不可约（@thm:rsys-simple-irreducible）。
- $A_n$、$B_n$、$C_n$、$D_n$分别有$n(n + 1)$、$2n^2$、$2n^2$、$2n(n - 1)$个根（@prop:rsys-classical）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\langle v, \alpha \rangle$ | 数$2(v, \alpha)/(\alpha, \alpha)$，它关于$v$是线性的 | @sec:rsys-axioms |
| $s_\alpha$ | 关于垂直于$\alpha$的超平面的反射 | @sec:rsys-axioms |
| $\Phi$ | 欧几里得空间$E$中的一个根系 | @sec:rsys-axioms |
| $\alpha^\vee$ | 根 $\alpha$ 的余根 $2 \alpha/(\alpha, \alpha)$ | @sec:rsys-axioms |
| $\Phi^\vee$ | 对偶根系，即余根的集合 | @sec:rsys-axioms |
| $\Delta$ | 根系的一组基 | @sec:rsys-bases |
| $\Phi^+$ | 关于一组基的正根集合 | @sec:rsys-bases |
| $\Phi^-$ | 关于一组基的负根集合 | @sec:rsys-bases |
| $P_\alpha$ | 垂直于根$\alpha$的超平面 | @sec:rsys-chambers |
| $C(\Delta)$ | 一组基的基本室 | @sec:rsys-chambers |
| $\operatorname{ht}(\beta)$ | 根$\beta$的高度，即该根的系数之和 | @sec:rsys-heights |
| $Q$ | 根格 | @sec:rsys-heights |
| $G_2$ | 秩为2、有12个根的根系 | @sec:rsys-rank-two |
| $A_n$、$B_n$、$C_n$、$D_n$ | 秩为$n$的经典根系 | @sec:rsys-classical |
