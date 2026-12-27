---
title: 补充阅读
---

## 历史

牛顿1707年的《普遍算术》[@newton1707]给出了一个规则，由方程的系数计算根的幂和，即@prop:splf-newton-identities中的恒等式。他没有给出证明。在对称多项式基本定理（@thm:splf-symmetric-fundamental）得到一般的证明之前很久，这个规则就已被使用。@exr:splf-newton-arithmetica给出了一个体现这一规则思想的证明。

1770年和1771年，两篇文章改变了方程的研究。拉格朗日的《反思》[@lagrange1771]追问：为什么已知的三次和四次方程求根公式有效？他的回答是，每个公式都建立在一个随根置换只取少数几个值的根的表达式上，例如@exr:splf-lagrange中$t^3$的立方，它只取两个值。这样的表达式是某个低次多项式的根，而这个多项式的系数是对称的，因而是已知的。对于五次方程，他没有找到这种表达式，并怀疑这种表达式不存在。范德蒙的文章[@vandermonde1771]1770年在巴黎科学院宣读，也研究了根的对称函数，并用根式解出了$x^{11} - 1 = 0$。早在群有了名字的很久以前，两人就把根当作抽象的、被对称地置换的量来处理。

根本身仍然需要有栖身之处。对拉格朗日和高斯来说，它们是复数。克罗内克@kronecker1887希望在不选定一个根的情况下用根计算，于是他一次添加一个根，构造了@thm:splf-existence的域$K[x]/(p)$。他的构造适用于任意域，有了它，分裂域就成了代数的对象，而不是分析的对象。在施泰尼茨的域论抽象理论[@steinitz1910]中，分裂域本身就是独立的对象，如同@thm:splf-uniqueness中那样在同构意义下定义。

## 后续内容

第3章利用次数上界和塔律证明，尺规作图不能倍立方。第4章讨论多项式何时有互异根，使@thm:splf-aut-bound的计数取等号，以及扩张何时是分裂域；这些分别是可分扩张和正规扩张。第5章证明$x^{p^n} - x$在$\mathbb{F}_p$上的分裂域是唯一含$p^n$个元素的域。第6章证明，对于有互异根的分裂域，$\operatorname{Aut}(L/K)$的子群与中间域对应，正如$V_4$的子群与$\mathbb{Q}(\sqrt 2, \sqrt 3)$的五个域对应。第10章利用本章的对称函数计算判别式和预解式，进而计算伽罗瓦群。

包`symmetric`在第10章中再次使用。在Mathlib[@mathlib2026]中，能分解的多项式是`Polynomial.Splits`，分裂域是`Polynomial.SplittingField`，是分裂域这一性质是`Polynomial.IsSplittingField`。唯一性定理是`Polynomial.IsSplittingField.algEquiv`。$L$的K-自同构构成群`L ≃ₐ[K] L`。对称多项式是`MvPolynomial.IsSymmetric`，基本对称多项式是`MvPolynomial.esymm`，幂和是`MvPolynomial.psum`。结式是`Polynomial.resultant`。

## 其他书籍

[@dummitfoote2004，第13.4节]讨论分裂域及其唯一性，以$x^3 - 2$、$x^4 - 2$和$x^p - 1$为例；第14.6节讨论对称函数和判别式。
