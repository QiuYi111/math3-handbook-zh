---
title: 补充阅读
---

## 历史

1935年，C. 兰兰提出的定理@chevalley1935以及施瓦茨与齐佩尔的界限，是首次将多项式的次数用于计数的问题。1984年，N. 阿隆、S. 弗里德兰和G. 卡拉伊利用有限域上的多项式研究了正则子图@alonfriedland1984。1993年，N. 阿隆与Z. 菲雷迪研究了立方体的覆盖问题@alonfuredi1993。1999年，阿隆将组合零点定理作为独立工具提出，并指出其广泛的应用@alon1999。1969年，J. 奥尔森提出了关于群阶为质数幂的定理@olson1969。

兰兰和麦格兰讲述了拥有81张卡片的这个游戏故事[@davismaclagan2003]。梅舒拉姆于1995年将傅里叶分析引入帽集问题[@meshulam1995]，巴特曼和卡茨则在2012年进一步推进了这一研究[@batemankatz2012]。2016年5月，克罗特、列夫和帕奇发表了关于$\mathbb{Z}_4^n$的论文[@crootlevpach2017]。同年5月，埃伦伯格和吉斯维特各自独立地发现如何将引理应用于$\mathbb{F}_3^n$，并共同发表了研究成果[@ellenberggijswijt2017]。陶涛于2016年5月18日的一篇博文中给出了对称形式[@tao2016slice]。纳斯隆和萨温同年将其应用于“花”结构[@naslundsawin2017]。

下界也有其历史。耶德尔建造了大型覆盖集，作为乘积的并集@edel2004，特雷尔继续了这项工作@tyrrell2023。三组@ex:capm-dimension-150是该方法最简单形式的一个例子。后来的记录来自计算机搜索@romeraparedes2024。

## 它去了哪里

第12章通过容器来计数没有给定模式的集合。D8《加法组合数学》将帽集的界与傅里叶分析结合使用，并包含柯西与达文波特定理在@exr:capm-cauchy-davenport中的内容。D23利用在给定点上为零的多项式来对交点进行估计。

## 其他书籍

赵在关于进展的章节中介绍了切片秩对帽集的界限 [@zhao2023]。朱克纳撰写了关于多项式方法和组合中的线性代数的章节 [@jukna2011]。在阅读了这一章之后，阿隆的原始论文就容易理解了 [@alon1999]。

Mathlib 包含组合零点定理 `MvPolynomial.combinatorial_nullstellensatz_exists_eval_ne_zero`。它包含一个多项式的 Chevalley 和 Warning 定理 `char_dvd_card_solutions`，以及适用于多个多项式的版本 [@mathlib2026]。据我们所知，Mathlib 并未包含切片秩或帽集的界限。S. Dahmen、J. Hölzl 和 R. Lewis 在 2019 年用 Lean 验证了 Ellenberg 和 Gijswijt 的界限 [@dahmen2019]。
