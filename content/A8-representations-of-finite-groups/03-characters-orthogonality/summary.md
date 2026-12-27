---
title: 本章小结
---

- 字符$\chi_\rho(g) = \operatorname{tr}\rho(g)$是类函数，具有$\chi(1) = \dim V$和$\chi(g^{-1}) = \overline{\chi(g)}$，其值是单位根的和（@prop:chor-basic）。
- 特征把直和、对偶、张量积以及映射空间化为和、共轭与乘积，平方给出$(\chi(g)^2 \pm \chi(g^2))/2$（@prop:chor-constructions，@prop:chor-sym-alt）。
- 不可约特征关于$\langle \varphi, \psi \rangle = \frac{1}{|G|}\sum_g \varphi(g)\overline{\psi(g)}$是标准正交的（@thm:chor-orthogonality）。
- 重数是内积，一个表示由其特征决定，且$\langle \chi, \chi \rangle = 1$可检验不可约性（@cor:chor-multiplicity、@cor:chor-determines、@thm:chor-irreducibility）。
- 不可约特征是类函数的一组基，因此它们的个数等于类的个数，且$|G| = \sum \chi(1)^2$（@thm:chor-basis，@cor:chor-sum-squares）。
- 在$G$上的函数可由其傅里叶系数$\hat{f}(\rho)$（@thm:chor-fourier-inversion）恢复。
- 类和构成$\mathbb{C}[G]$的中心的一组基，中心幂等元$e_\chi$投影到各同构分量上（@prop:chor-class-sums，@thm:chor-central-idempotents）。
- 范数为$1$且次数为正的虚拟特征不可约（@prop:chor-virtual-irreducible）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\chi_V$ | 表示$V$或$\rho$的特征，定义为$\chi_V(g) = \operatorname{tr} \rho(g)$ | @sec:chor-opening |
| $\operatorname{Irr}(G)$ | $G$的不可约特征集合 | @sec:chor-opening |
| $\mathcal{C}(G)$ | $G$上的类函数空间 | @sec:chor-constructions |
| $\langle \varphi, \psi \rangle$ | 类函数的内积，对第一个变量是线性的 | @sec:chor-orthogonality |
| $\chi_{\mathrm{reg}}$ | 正则表示的特征 | @sec:chor-decompose |
| $\hat{f}$ | 函数$f$在$\rho$处的傅里叶系数，记为$\hat f(\rho)$，等于$f(g) \rho(g)$的和 | @sec:chor-basis |
| $z_C$ | 群代数中共轭类$C$的类和 | @sec:chor-centre |
| $Z(\mathbb{C}[G])$ | 群代数的中心 | @sec:chor-centre |
| $e_\chi$ | 不可约特征的中心幂等元 $\chi$ | @sec:chor-centre |
| $\omega_\chi$ | 不可约特征的中心特征标 $\chi$ | @sec:chor-centre |
| $R(G)$ | 虚特征标环 $G$ | @sec:chor-virtual |
