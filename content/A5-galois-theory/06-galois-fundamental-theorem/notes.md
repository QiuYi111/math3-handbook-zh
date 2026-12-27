---
title: 补充阅读
---

## 历史

伽罗瓦于1830年和1831年写作了包含该定理的论文，论文在他去世十四年后的1846年才印出@galois1846。他把方程的群看作其根的一组置换，即@exr:ftgt-galois1846的容许置换。他的第一个命题说：根的一个有理函数，若其值在群作用下不变，则在基域上有理，反之亦然。这正是@thm:ftgt-galois-equiv中的条件（d）。他添加辅助方程的一个根，并说明群如何缩小为子群，这就是@thm:ftgt-fundamental的前一半。他没有域，也没有商群，并且没有把对应关系表述为双射。

戴德金用域及其自同构的语言重写了这一理论。他的《数论讲义》附录XI@dedekind1894把正规域在其子域上的群看作一组映射。附录证明了不同域同态的独立性，即@thm:ftgt-dedekind。阿廷的《圣母大学讲义》@artin1944给出了本章的形式。他从有限的自同构群出发，用线性代数（@thm:ftgt-artin）证明了$[L : L^H] = \lvert H\rvert$，并且不使用本原元就推出了对应关系。@sec:ftgt-consequences中用西罗定理以及$\mathbb{C}$没有二次扩张来证明代数基本定理，这一点也归功于阿廷。

克莱纳[@kleiner2007]沿着从拉格朗日、伽罗瓦到戴德金、阿廷的脉络展开，蒂尼奥尔[@tignol2016]则详细解读了伽罗瓦的论文，并用现代术语讲述了他各命题的论证。

## 后续去向

第七章把对应关系应用于分圆域。$\operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q}) \cong (\mathbb{Z}/n)^\times$，而$\mathbb{Q}(\zeta_7)$在@fig:ftgt-zeta7-preview中的子域是第一种情形。第八章用@thm:ftgt-dedekind证明：含有足够多单位根的域的循环扩张由根式生成。它结合@thm:ftgt-fundamental的第3部分，证明了伽罗瓦的根式可解性判据，第九章把该判据应用于五次方程。第十章从@prop:ftgt-transitive出发，把给定多项式的群作为其根的置换群来计算。

软件包`galois`通过轨道和的方法，求小置换群的子群格以及每个不变域的一个生成元。在Mathlib@mathlib2026中，$L/K$的自同构群是`L ≃ₐ[K] L`，它建立在`AlgEquiv`之上；多项式的群是`Polynomial.Gal`，它通过`Polynomial.Gal.galActionHom_injective`忠实地作用在根上。对不可约多项式，由`Polynomial.Gal.galAction_isPretransitive`可知该作用是传递的。不变域是`IntermediateField.fixedField`，而@thm:ftgt-dedekind是`linearIndependent_monoidHom`。@thm:ftgt-artin是`FixedPoints.finrank_eq_card`。Galois扩张就是类`IsGalois`，`IsGalois.tfae`列出了@thm:ftgt-galois-equiv的等价条件。@thm:ftgt-fundamental的对应是`IsGalois.intermediateFieldEquivSubgroup`，它包含两条互逆定律`IsGalois.fixedField_fixingSubgroup`和`IntermediateField.fixingSubgroup_fixedField`、指数`IntermediateField.finrank_eq_fixingSubgroup_index`以及商`IsGalois.normalAutEquivQuotient`。代数基本定理是`Complex.isAlgClosed`，在Mathlib中用分析的方法证明。

## 其他参考书

[@dummitfoote2004, 第14.1节] 定义了扩张的自同构群和不动域。第14.2节以$\mathbb{Q}(\sqrt 2, \sqrt 3)$、$\mathbb{Q}(\sqrt[3]{2}, \omega)$和$x^4 - 2$的分裂域为例证明了基本定理。第14.4节增加了复合扩张，第14.6节计算了三次和四次多项式的群。
