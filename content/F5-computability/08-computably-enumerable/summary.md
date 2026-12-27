---
title: 本章小结
---

- 一个集合是可计算枚举的，当且仅当它是某个部分可计算函数的定义域$W_e$。等价地，它是一个（部分可计算）函数的值域，或为空集，或是某个全函数的值域，或是某个可判定关系的投影（@def:cenum-ce、@thm:cenum-equivalent-forms、@fig:cenum-forms）。可枚举集在并、交、前像和投影下封闭（@prop:cenum-union、@prop:cenum-projection）。
- 一个集合可判定，当且仅当它及其补集都是可枚举的；判定器会等待两个枚举器之一（@thm:cenum-complement、@alg:cenum-decide、@fig:cenum-two-listers）。$K$和$K_0$是可枚举的但不可判定，因此它们的补集不是可枚举的（@prop:cenum-k-ce）。
- 一个公理可枚举的理论，其所推出的句子构成一个可枚举集，而这样的完备理论是可判定的（@thm:cenum-theories，@prop:cenum-complete-decidable，@fig:cenum-theory）。
- Rice-Shapiro 定理：一个函数属于某个可枚举类，当且仅当它的某个有限部分属于该类。所以$\mathrm{Tot}$、$\overline{\mathrm{Tot}}$、$E$和$\mathrm{Fin}$不是可枚举的（@thm:cenum-rice-shapiro，@prop:cenum-tot，@fig:cenum-rice-shapiro，@fig:cenum-landscape）。
- 克莱尼递归定理：每一个全计算函数$f$都有一个$e$使其满足$\varphi_{f(e)} = \varphi_e$，事实上有无穷多个；带参数的版本也成立。它再次证明了理奇定理（@thm:cenum-recursion，@prop:cenum-parameters，@fig:cenum-recursion）。
- 有的程序会输出自己的编码，而一个 Go 程序通过带有一个洞的模板打印自身的文本。F2 中的对角引理是同样的构造（@prop:cenum-quine，@fig:cenum-quine）。
- $\{ e : \varphi_e(e) = 0 \}$和$\{ e : \varphi_e(e) = 1 \}$是可枚举的、互不相交的，且递归不可分离（@def:cenum-inseparable、@thm:cenum-inseparable、@fig:cenum-inseparable）。

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\overline{A}$ | 补集 $\mathbb{N} \setminus A$ | @sec:cenum-complement |
| $\theta \subseteq \psi$ | $\psi$扩展了有限函数$\theta$ | @sec:cenum-rice-shapiro |
| $E$ | 空函数的指数 | @sec:cenum-rice-shapiro |
| $\mathrm{Fin}$ | 有限域的指数 | @sec:cenum-rice-shapiro |
