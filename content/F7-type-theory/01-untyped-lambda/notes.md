---
title: 补充阅读
---

## 历史

丘奇于1932年引入λ记号，它是一套逻辑系统的一部分，其中公式和函数都是项 [@church1932]。他的学生克莱尼和罗瑟于1935年证明这套系统以及柯里的组合逻辑是不一致的 [@kleenerosser1935]。幸存下来的部分就是本章的演算。1936年，丘奇和罗瑟以@prop:ulc-unique-normal-form的形式证明了其一致性，所用的定理如今以他们的名字命名 [@churchrosser1936]。同年，丘奇用λ可定义性给“可有效计算”一个精确含义，并在此意义下证明：没有算法能判定一个项是否有规范形 [@church1936a]。丘奇本人对演算的论述见其1941年的书 [@church1941]，该书把@exr:ulc-church1941的λI演算与完整演算放在一起讨论。

柯里和费斯撰写了关于组合逻辑和λ演算的专著 [@curry1958]。他们按情况定义替换，并在第5条中重命名，这就是@def:ulc-substitution中的定义；他们还给出了@thm:ulc-normalization背后的标准化定理。泰特和马丁-洛夫在20世纪70年代初发现了用并行归约证明合流性的方法，高桥又补充了完全展开$M^*$和三角性质，从而缩短为@sec:ulc-confluence的证明 [@takahashi1995]。德布鲁因于1972年为证明检查器Automath引入他的索引 [@debruijn1972]。巴伦德雷格特1984年的书成为该领域的参考著作 [@barendregt1984]；@sec:ulc-terms中的变量约定出自他。

## 后续内容

第二章给每个项一个类型，排除$\lambda x.x x$，并证明每个有类型的项都是强规范化的。因此，对于有类型的项，@sec:ulc-strategies的问题——哪种策略能找到规范形——就不再出现。第三章把有类型的项看作证明，把步骤β看作从证明中删去一段绕路。第五、六章加入多态类型，第七到十章加入依赖类型、归纳类型和宇宙，一直到Lean的类型论。这些演算都保留@def:ulc-term中的项、@def:ulc-substitution中的替换和规则β，后面的合流性证明也沿用@sec:ulc-confluence的思路。第十二章回到Lean的内核，它用@sec:ulc-de-bruijn的德布鲁因索引存储项，并通过归约到弱头规范形来判定定义相等。Go程序包`examples/F7/ulc`是后续各章检查器的基础。

## 其他书籍

[@hindley2008，第1章及附录A1和A2]在本章的程度上讨论项、替换、α转换和合流性证明，其第2章讨论组合逻辑，即@exr:ulc-takahashi系统。[@barendregt1984]是参考著作，其第2、3章讲转换和归约。其第三部分是归约理论，第11章有丘奇-罗斯定理、λI演算的守恒定理和标准化，第13章讲策略。

Lean 4 由 de Moura 和 Ullrich 描述 [@demoura2021]。Mathlib 包含@sec:ulc-confluence的关系理论 [@mathlib2026】。`Relation.ReflTransGen r`是关系`r`的零步或多步，`Relation.ReflGen r`至多一步，`Relation.Join r a b`表示`a`和`b`有一个公共的`r`-归约。`Relation.church_rosser`是更强形式的@lem:ulc-tiling，假设更弱。它的假设是：`r`的一步和一步总能这样合并：一边至多一步，另一边任意多步。结论是任意两个归约都能合并。
