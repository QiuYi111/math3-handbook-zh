---
title: 补充阅读
---

## 历史

伽罗瓦@galois1830在去世前两年的一篇数论短文中谈到了有限域。他取一个模$p$的$\nu$次不可约同余式$F(x) \equiv 0$，并添加一个虚根$i$，就像在实数中添加$\sqrt{-1}$一样。他用$i$中的$p^\nu$个表达式进行计算，证明它们满足$x^{p^\nu} = x$，并断言其中一个是本原根（@exr:ffld-galois-imaginaries）。论文之后，这种域$\mathbb{F}_{p^n}$仍被称为伽罗瓦域。

摩尔@moore1893于1893年证明了每个有限域都是伽罗瓦域，并且对每个素数幂都有唯一一个（同构意义下）（@exr:ffld-moore）。他在构造一族单群时遇到了这些域，这些群现在记作$\operatorname{PSL}_2(\mathbb{F}_q)$。他的记号$\operatorname{GF}[p^n]$在编码理论中保留为$\operatorname{GF}(q)$。

移位寄存器是随着数字电子技术出现的。戈隆布@golomb1967写下了关于其序列的标准阐述，其中周期是$x$模$f$的阶。拉宾@rabin1980fields给出了@prop:ffld-rabin的判别法，还给出了一种快速概率方法，可以求多项式在$\mathbb{F}_q$上的根。达门和赖门@daemen2002为他们的密码选择了$\mathbb{F}_{256}$，因为它的逆映射在$\mathbb{F}_2$上远离线性；这个密码在2001年成为AES。

## 后续走向

第六章证明伽罗瓦理论基本定理，有限域是其中最清晰的情形：$\mathbb{F}_{p^n}$的子域格就是$\mathbb{Z}/n$的子群格上下翻转（@fig:ffld-lattices）。第七章把分圆多项式对$p$取模，它们按$p$的阶分解。第十章利用多项式模$p$的分解来求$\mathbb{Q}$上伽罗瓦群的元素，因为模$p$的弗罗贝尼乌斯映射给出循环类型。第十一章按@exr:ffld-closure的方法构造$\mathbb{F}_p$的代数闭包。数论和密码学以离散对数和$\mathbb{F}_{2^n}$为基础，编码理论则用$\mathbb{F}_q$上的多项式构造里德-所罗门码。

代码库`gf`建立在A4的`fpoly`之上。在Mathlib@mathlib2026中，`GaloisField p n`是有$p^n$个元素的域，构造为$x^{p^n} - x$的分裂域，而`GaloisField.card`给出它的大小。`FiniteField.pow_card`就是$a^q = a$，`FiniteField.roots_X_pow_card_sub_X`就是@prop:ffld-roots-xq。唯一性由`FiniteField.algEquivOfCardEq`和`GaloisField.algEquivGaloisField`给出。`FiniteField.nonempty_algHom_iff_finrank_dvd`说明一个有限域能嵌入另一个有限域，当且仅当它的次数整除另一个的次数；这是@thm:ffld-subfields的核心。有限基域上的弗罗贝尼乌斯自同构是`FiniteField.frobeniusAlgEquivOfAlgebraic`。$\mathbb{F}_q^\times$是循环的，这一点由`isCyclic_subgroup_units`推出；`ZMod.card_units_eq_totient`数出$\mathbb{Z}/n$的单位个数。

## 其他书籍

@dummitfoote2004第14.3节涵盖同样的内容：存在性与唯一性、子域、循环伽罗瓦群以及$x^{p^n} - x$的分解，并用莫比乌斯反演计算不可约多项式的个数。Lidl 和 Niederreiter@lidl1997是标准参考书。他们的第二章构造有限域，第三章研究多项式的阶和本原多项式，第八章讨论线性递推序列，即移位寄存器的输出。
