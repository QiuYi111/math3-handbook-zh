---
title: 补充阅读
---

## 历史

伯恩哈德·黎曼于1854年定义了他的积分，见于他为获得哥廷根大学授课资格而写的关于三角级数的论文。该论文在他去世后的1867年才发表[@riemann1867]。黎曼给出两个可积条件。第二个是@prop:leb-bad-length：对每个$\sigma > 0$，当分片变短时，振幅超过$\sigma$的分片的总长度必须变小。他还构造了一个可积函数，它在每个分母为偶数的有理点处不连续，由锯齿函数级数构造而成。

黎曼条件促使人们研究集合的大小。赫尔曼·汉克尔于1870年撰文讨论无限次振荡的函数；该论文于1882年被重新刊登在《数学年刊》中@hankel1882。汉克尔声称，当函数的剧烈振荡点构成一个处处不稠密的集合时，该函数是可积的。亨利·史密斯于1875年证明了这一说法是错误的@smith1875。他通过无限多阶段逐步移除区间的一部分，且每次移除的部分迅速变小。最终得到一个处处不稠密的闭集，其总长度很小，无法被任何总长度很小的区间覆盖。这类集合被称为@sec:leb-consequences中的“胖康托集”，比康托本人构造的集合早八年。维托·沃尔泰拉当时是比萨大学的学生，于1881年利用此类集合构造了一个导数有界但不可积的函数@volterra1881。这个函数即为@rem:leb-volterra和@exr:leb-volterra。

1892年，Camille Jordan用有限个区间定义了一个集的内容度和外容度[@jordan1892]。一个集的外容度为$0$时，它就有零容度；一个区域的容度就是N2中的面积。1895年，Émile Borel允许使用可数个区间[@borel1895]。他证明了：一个区间不能被总长度更小的可数个开区间覆盖，这就是@thm:leb-interval-not-null。

亨利·勒贝格在其1902年的博士论文[@lebesgue1902]中建立了测度和积分，该论文还包含了@thm:leb-criterion的判据。他于1904年在法国学院的讲义中，以值域的切片方式介绍了积分，如@fig:leb-slicing[@lebesgue1904]所示。这些讲义也讨论了沃尔泰拉函数的问题：借助新的积分，有界导数总是可积的，其积分会还原回原函数。

@sec:leb-riesz-integral的构造无需测度，源自两个方向。珀西·约翰·丹尼尔从1918年开始，基于定义在简单函数空间上的初等积分，并通过单调极限进行推广[@daniell1918]。弗里吉斯·里斯于1920年从阶梯函数出发，借助@thm:leb-monotone-lemmas中的两个引理给出了该构造[@riesz1920]。里斯与贝拉·绍克法利-内吉将这一内容作为其泛函分析著作中第一章关于积分的构建[@riesznagy1955]。托马斯·霍金斯撰写了从黎曼到勒贝格积分的历史[@hawkins1970]。戴维·布雷索德则沿用相同的历史脉络编写课程，强调推动每一步发展的具体问题[@bressoud2008]。

## 它去了哪里

N6 建立了勒贝格测度$\mathbb{R}^n$以及对一般测度的积分。它证明了@sec:leb-next的收敛定理、多重积分的福比尼定理，以及勒贝格定理：单调函数几乎处处可导。N7 研究了空间$L^p$，其完备性推广了@thm:leb-l1-complete。在概率论中，P1 计算密度函数与分布函数下的期望值，极限期望的定理即为收敛定理。傅里叶分析的各卷使用$L^1$和$L^2$作为傅里叶级数的系数。

## 其他书籍

[@apostol1974] 用振荡性证明了勒贝格准则，如本章所述。[@apostol1974] 第10章通过阶梯函数和上函数的方式，仿照里斯的方法构建勒贝格积分。[@rudin1976] 第11章先构建测度，再比较两个积分，并利用上函数和下函数证明勒贝格准则。[@riesznagy1955] 第2章是方法@sec:leb-riesz-integral的来源。在Mathlib中，$\mathbb{R}$上的长度即为测度`volume`，而`Real.volume_Icc`给出了区间长度。可数集的测度为零，依据`Set.Countable.measure_zero`。几乎处处成立的性质使用滤子`MeasureTheory.ae`，结合`MeasureTheory.ae_iff`。满足`MeasureTheory.Integrable`的函数的积分为`MeasureTheory.integral`，`intervalIntegral`表示区间上的积分。收敛定理为`MeasureTheory.integral_tendsto_of_tendsto_of_monotone`和`MeasureTheory.tendsto_integral_of_dominated_convergence`，空间$L^1$是`MeasureTheory.Lp`，由`MeasureTheory.Lp.instCompleteSpace`完成完备性。Mathlib没有N1形式的黎曼积分，因此也没有@thm:leb-criterion的形式。其盒积分，借助`MeasureTheory.IntegrableOn.hasBoxIntegral`，最接近@thm:leb-riemann-agree@mathlib2026的形式。
