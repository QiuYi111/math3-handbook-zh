---
title: 补充阅读
---

## 历史

模$V(m)$比李代数更早。19世纪，不变量理论研究二元形式，即关于$x$和$y$的次数为$m$的齐次多项式，在变量的线性变换下的性质。西尔维斯特于1878年[@sylvester1878b]用这种语言证明了第2.9节的定理。关于划分上$\mathfrak{sl}_2$作用的证明来自斯坦利[@stanley1980]，普罗克特还写了一个只用线性代数的版本[@proctor1982]。

在量子力学中，相同的模描述自旋和角动量。其中$e$和$f$是升降算子，$\tfrac12 c$是总角动量平方，@thm:sltw-clebsch-gordan是两个角动量相加的规则[@hall2015]。@exr:sltw-spin完成了这个转换。

## 它去了哪里

第5章为每个半单李代数定义了算子$c$，并证明其有限维模都是半单的。第6章为每个根找到了一组 sl₂-三元组。第2.4节中的整数随之成为卡坦矩阵的元素。第11章按最高权对每个半单李代数的不可约模进行分类，其中$V(m)$是第一个例子。

在 Mathlib [@mathlib2026] 中，sl2-三元组对应 `IsSl2Triple`，原始向量对应 `IsSl2Triple.HasPrimitiveVectorWith`。@prop:sltw-primitive-exists对应 `IsSl2Triple.exists_hasPrimitiveVectorWith`。@thm:sltw-classification 中的整数权是 `IsSl2Triple.HasPrimitiveVectorWith.exists_nat`。不可约模的列表，@thm:sltw-clebsch-gordan 和 @prop:sltw-c-scalar 尚未加入 Mathlib。

## 其他书籍

@fultonharris1991在第11讲中讨论$\mathfrak{sl}_2(\mathbb{C})$，给出了张量幂和对称幂的许多分解，并把它作为$\mathfrak{sl}_3$的范例。@humphreys1972第7节在半单模的一般定理之后给出了分类。@erdmannwildon2006用多项式构造模，和本章一样。@hall2015用群$SU(2)$和$SO(3)$讨论同样的理论。
