---
title: 补充阅读
---

## 历史

G. 弗雷格1879年的《概念文字》给出了第一个带量词的逻辑形式语言，连同蕴含、否定和证明规则[@frege1879]。它的记号是二维的，其中对一切对象的量词就是本章的$\forall$。

C. S. 皮尔士在1885年一篇关于逻辑代数的论文中引入了“量词”一词[@peirce1885]。他把两个量词写作对所有对象的和与积：$\exists x \, \varphi$是$\varphi$的各实例的长“或”，$\forall x \, \varphi$则是长“且”。在有限论域上，这正是@alg:fol-eval所计算的内容。

A. 塔斯基关于形式化语言中真概念的论文通过对公式递归定义公式的满足，并由此定义句子的真[@tarski1971]。@def:fol-satisfaction是这一种定义的一种形式，@exr:fol-tarski-sequences把它与基于序列的定义作了比较。

## 本内容的位置

第6章在第3章规则的基础上，为$\forall$、$\exists$和$=$添加自然演绎规则。$\forall$消去和$\exists$引入的规则就是@cor:fol-instance，按规则来读；它们的附加条件正是@def:fol-substitutable的可替换性。可靠性通过对推导的归纳证明，用到@thm:fol-substitution和@thm:fol-coincidence。第7章证明这些规则能推出每一个语义后承$\Gamma \models \varphi$，沿用了第4章的思路，并以新的常量符号作为见证。第8章证明紧致性以及洛文海姆–斯科伦关于模型大小的定理；由紧致性可知，没有任何句子集恰好以有限结构为其模型。第9章证明$(\mathbb{Q}, <)$和$(\mathbb{R}, <)$满足相同的句子，并研究公式所定义的集合。F8《模型论》从这几章开始。

## 其他书籍

H. Enderton 在《A Mathematical Introduction to Logic》[@enderton2001] 中，像本章一样，用波兰记法定义术语和原子公式，通过计数证明唯一可读性，并采用相同的可代入项概念来处理代入。H.-D. Ebbinghaus、J. Flum 和 W. Thomas 在《Mathematical Logic》[@ebbinghaus2021] 中，用赋值来定义满足关系，并证明一致性、代入和同构引理。D. van Dalen 在《Logic and Structure》[@vandalen2013] 中，先引入结构，再介绍术语和公式的语法，同时也讨论了前束范式。
