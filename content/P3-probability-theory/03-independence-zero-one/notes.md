---
title: 补充阅读
---

## 历史

埃米尔·博雷尔于1909年证明了几乎每一个数都是正规数@borel1909。在此过程中，他指出：当事件的概率之和为无穷大时，无穷多个独立事件会发生；而当概率之和为有限值时，仅有有限个事件发生。弗朗西斯科·保罗·坎蒂利于1917年发现，后者一半的结论无需事件相互独立@cantelli1917。柯尔莫哥洛夫在1933年的《基础》中建立了无限乘积上的测度，并借助其扩展定理，证明了0-1定律@kolmogorov1933。

保罗·埃尔德什与阿尔弗雷德·雷尼于1959年证明，在事件仅成对独立的情况下，第二个引理成立，该成果发表在他们关于康托尔级数的论文中 [@erdosrenyi1959]。1970年，他们发现，在 $n$ 次公平抛硬币试验中，连续出现正面的最大长度接近 $\log_2 n$ [@erdosrenyi1970]。纳斯鲁拉·艾特马迪于1981年证明，成对独立性也足以保证强定律成立 [@etemadi1981]。埃德温·海维特与伦纳德·萨维奇于1955年证明了他们的0-1律，该成果发表在一篇关于对称测度的论文中，该论文扩展了德·菲涅蒂定理 [@hewittsavage1955]。西蒙·布罗德本特与约翰·哈默斯利于1957年引入了渗流理论 [@broadbent1957]，哈里·凯斯特恩于1980年求出了正方形晶格上的临界值 [@kesten1980]。

20世纪80年代，从少量随机比特中获得的成对独立比特成为计算机科学的一项工具。它们被用于诸如@ex:indep-max-cut的大割算法中以节省随机比特，并成为去随机化研究的起点。

## 接下来讲什么

第四章证明一般形式的强大数定律，以及柯尔莫哥洛夫三系列定理；该定理判定随机级数@ex:indep-sign-series是否收敛。第九章定义条件期望，0-1律在第十一章以鞅的定理的形式再次出现。莱维的0-1律指出$\mathbb{P}(A \mid X_1, \ldots, X_n) \to \mathbf{1}_A$，并给出了柯尔莫哥洛夫定律的另一个证明。用逆鞅证明强大数定律时，要用到赫维特-萨维奇定律，以说明极限是一个常数。第十三章陈述了布朗运动的布卢门塔尔0-1律，即关于路径起点的0-1律。P4 证明了柯尔莫哥洛夫的扩展定理。

## 进一步阅读

Rick Durrett（2019）在第二章和第四章中讨论了独立性、博雷尔引理和坎泰利引理以及两条0-1律 [@durrett2019, 第2.1、2.3、2.5节和第4.1节]。David Williams（1991）简明清晰地介绍了π-系统引理、独立性和柯尔莫哥洛夫定律 [@williams1991, 第4章]。Patrick Billingsley（1995）在单位区间上构造了独立随机变量的无限序列，并用许多关于连续出现（连串）的例子证明了这两条引理和0-1律 [@billingsley1995, 第4章和第5章]。

## 兰兰

在 Mathlib 中，`ProbabilityTheory.Indep m₁ m₂ μ`说明两个 σ-代数是独立的，`ProbabilityTheory.iIndep m μ`说明一族 σ-代数的独立性。对于事件和函数，相应的名称是 `IndepSet`、`iIndepSet`、`IndepFun` 和 `iIndepFun`，而 `iIndepSet_iff_iIndep`将独立事件转化为独立的 σ-代数。@thm:indep-pi-system的 π-系统准则为 `ProbabilityTheory.IndepSets.indep`。@prop:indep-mean-product乘积的期望规则是 `ProbabilityTheory.IndepFun.integral_mul_eq_mul_integral`。

柯尔莫哥洛夫的0-1律在`Mathlib.Probability.Independence.ZeroOne`中。`indep_limsup_atTop_self`指出，尾 σ-代数`limsup m atTop`与自身独立，`measure_eq_zero_or_one_of_indepSet_self`把它转化为取值$0$或$1$，而`measure_zero_or_one_of_measurableSet_limsup_atTop`就是整条定律；@exr:indep-lean用到了这些名称。博雷尔引理和坎泰利引理是`MeasureTheory.measure_limsup_atTop_eq_zero`；在独立事件的情形下，`ProbabilityTheory.measure_limsup_eq_one`。
