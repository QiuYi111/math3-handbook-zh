---
title: 补充阅读
---

## 历史

1932年的λ演算原本是为作为一门逻辑而设计的[@church1932]，Kleene和Rosser证明了它是不一致的[@kleenerosser1935]。Church在1940年给出的解决办法是简单类型论：其中每个变量都带有一个类型，一个函数只能作用于其定义域内的参数[@church1940]。他的项就是@sec:stlc-rules中的Church式项，再加上高阶逻辑的逻辑常量。Curry在1934年就为组合子赋予了类型，并且看出$K$和$S$的类型正是蕴含逻辑的公理[@curry1934]。他的类型是赋给无类型项的，采用的是以他命名的@sec:stlc-rules的风格。Curry和Feys在他们的专著中发展了这一功能理论[@curry1958]。

Robinson于1965年找到了@sec:stlc-inference，用于一阶逻辑中的归结证明[@robinson1965]。Hindley将其应用于组合逻辑的类型，证明了每个可类型化的项都有主类型[@hindley1969]。Milner为ML语言找到了同一个算法，并加入了$\operatorname{let}$[@milner1978]；Damas和Milner于1982年证明了算法W能找到主类型[@damasmilner1982]。

@sec:stlc-weak中弱归约性的证明出自Turing一篇未发表的笔记，该证明由Gandy于1980年发表[@gandy1980turing]。Tait于1967年为Gödel的系统T引入了@sec:stlc-tait中的可归约项[@tait1967]。Girard于1971年将该方法推广到系统F，使用了可归约候选[@girard1971]，并在1972年的学位论文中进一步阐述。He and Lafont、Taylor的讲义中给出了本文所用的CR1至CR3形式[@girard1989]。Schwichtenberg于1975年确定了类型$N$下可定义的函数[@schwichtenberg1975]。

## 它去了哪里

第三章把本章的类型看作命题，把带类型的项看作证明。类型$A \to B$对应蕴涵，积对应合取，和对应析取，一个β步则对应自然演绎证明中绕路的消除。@thm:stlc-strong-normalization于是说明每个证明都有正规形式，而@lem:stlc-closed-normal和@exr:stlc-closed-normal中的闭正规项成为命题的正规证明。第四章证明序列演算的消去定理，即另一种证明形式的归约定理。第五章引入可绑定的类型变量，即Girard的系统F；在系统F中，$\overline{2}$的主类型$(\alpha \to \alpha) \to \alpha \to \alpha$成为所有自然数的同一个类型$\forall \alpha.(\alpha \to \alpha) \to \alpha \to \alpha$。第六章用Girard形式的Tait方法证明其强归约性。第七章和第八章让类型依赖于项，并引入带递归子的归纳类型，其中系统T是最简单的情形。第十二章回到Lean的内核，它通过归约来检查定义相等性，规则比β更多。

## 其他书籍

[@hindley2008, 第10至12章] 讨论了Church和Curry风格的简单类型，分别针对λ项和组合子，采用@sec:stlc-inference中的主类型。[@hindley2008, 附录A3] 用Tait方法给出了强归约性的证明。[@girard1989] 是@sec:stlc-weak和@sec:stlc-tait证明的最简叙述：第4章通过度数证明弱归约性，第6章通过可约性证明强归约性，第7章讨论系统T。Barendregt关于无类型的演算的著作[@barendregt1984] 中附有关于带类型的λ演算的内容。

de Moura和Ullrich[@demoura2021]介绍了Lean 4。它的推导器通过@sec:stlc-inference中那类统一，补全用户省略的类型；它的内核则以Church的方式检查结果。
