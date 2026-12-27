---
title: 补充阅读
---

## 历史

韦伊[@weyl1909]证明了有界二次型的谱的极限点，连同其无限重数的特征值，在加上一个完全连续的型后不变。在同一篇论文中，他证明了每个有界自伴算子经过紧扰动后都会对角化（@exr:essp-weyl-form）。关于@thm:essp-weyl-criterion的准则以他的名字命名。弗洛凯[@floquet1883]研究了具有周期系数的线性微分方程及其单值矩阵，布洛赫于1928年将这一思想应用于晶体中的电子。克罗尼格和彭尼[@kronigpenney1931]精确求解了一个周期势垒模型，并在薄势垒极限下得到了@eq:essp-kronig-penney的能带（@exr:essp-kronig-wells）。齐斯林、范温特和洪齐克在1960至1966年间确定了多电子原子的本质谱。西蒙[@simon1983]证明了$x^2 y^2$给出紧预解式，尽管它不趋于无穷。

## 它去了哪里

第9章用极小极大原理数出$\inf \sigma_{ess}$以下的特征值，第10章中，@thm:essp-schrodinger允许的在$0$以下的氢原子特征值都位于这一部分。第12章用波算子研究$[0, \infty)$上的连续谱。C14卷把洪齐克、范温特和齐斯林的定理用于原子，N47研究几乎马蒂厄算子和随机势；几乎马蒂厄算子的谱可以是康托尔集。@sec:essp-fredholm的弗雷德霍姆理论见N7第9章。

## 其他书籍

[@reedsimon1978，XIII.4节和XIII.16节] 证明了韦伊定理、洪齐克-范温特-齐斯林定理，以及周期薛定谔算子的能带结构。[@teschl2014，第6章] 讨论了薛定谔算子的本质谱和相对紧扰动。[@hislopsigal1996，第7章和第14章] 给出了韦伊准则和韦伊定理，并附有很多例子。[@kuchment2016] 综述了周期算子、弗洛凯-布洛赫理论以及能带的结构。

Mathlib 包含紧算子`IsCompactOperator`，以及有界算子的和与积对应的`IsCompactOperator.add`、`IsCompactOperator.comp_clm`和`IsCompactOperator.clm_comp`。Mathlib 没有本质谱，也没有 Weyl 序列，也没有带谱测度的无界自伴算子 [@mathlib2026]。由@exr:essp-lean-compact可证紧差是传递关系。
