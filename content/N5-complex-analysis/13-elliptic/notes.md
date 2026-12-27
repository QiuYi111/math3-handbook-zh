---
title: 补充阅读
---

## 历史

椭圆积分源于几何与力学。椭圆的长度、双纽线的弧以及单摆的周期都导致形如$1/\sqrt{p(t)}$的积分，其中$p$是三次或四次多项式。欧拉与勒让德发现了它们之间的许多关系。高斯计算了$1$和$\sqrt2$的算术-几何平均值，并于1799年5月30日发现它等于$\pi/\varpi$。他在日记中写道，这将开启分析的一个新领域，但他发表的内容很少。大卫·考克斯讲述了这段历史，并沿着算术-几何平均值进入模函数理论 [@cox1984]。

尼尔斯·亨里克·阿贝尔于1827年将积分倒过来处理 [@abel1827b]。他研究了该积分的反函数，将其推广到复自变量，并发现它有两个独立周期。他还像@exr:ell-lemniscate中那样，用直尺和圆规将双纽线等分。卡尔·古斯塔夫·雅可比于1829年发表了他自己的反函数理论 [@jacobi1829]，包括其变换及在theta级数中的展开。

约瑟夫·刘维尔于1847年开设了一门私人讲座课程，以双周期函数为起点。他证明了无极点的这类函数必为常数，并由此导出@sec:ell-liouville的结果。卡尔·威廉·博尔夏特于1880年发表了这些讲座的笔记 [@borchardt1880]。同样在1847年，戈特霍尔德·艾森斯坦通过格点上的求和构造椭圆函数，并研究了如今以他命名的双重级数 [@eisenstein1847]。

卡尔·魏尔斯特拉斯从1860年代起，将函数$\wp$、其微分方程以及不变量$g_2$和$g_3$作为他讲座的基础。他自己并未发表这些内容。赫尔曼·阿曼杜斯·施瓦茨整理了这些讲座中的公式 [@schwarz1893]。亨利·麦基恩与维克多·莫尔的著作从复分析的角度论述整个主题，从环面到模群及双纽线 [@mckeanmoll1997]。

## 它去了哪里

有理数域上的椭圆曲线是数论的核心课题。它们的点构成一个有限生成群，而@sec:ell-curves中的群运算正是该理论的起点。模群与@sec:ell-modular中的函数$j$是模函数与模形式的第一个例子。级数$G_k(\tau)$是权为$k$的模形式，而$j$在$q = e^{2\pi i \tau}$中有展开式$j(\tau) = q^{-1} + 744 + 196884 q + \cdots$。环面是亏格为$1$的紧黎曼曲面，而单值化定理以类似方式处理所有黎曼曲面。

## 其他书籍

[@ahlfors1979，第7章] 用$\wp$、微分方程和模函数$\lambda$讨论椭圆函数。[@steinshakarchi2003，第9章] 讨论函数$\wp$和艾森斯坦级数及其在$q$中的展开。[@serre1973，第VII章] 讨论模群、其基本域和模形式，并证明$j$是满射。[@mckeanmoll1997] 讨论本章的全部内容，以及算术-几何平均值。

在 Mathlib [@mathlib2026] 中，格由一个`PeriodPair`给出，并带有`PeriodPair.lattice`。函数$\wp$是`PeriodPair.weierstrassP`，具有`PeriodPair.periodic_weierstrassP`和`PeriodPair.weierstrassP_neg`，其导数为`PeriodPair.derivWeierstrassP`。不变量是`PeriodPair.g₂`和`PeriodPair.g₃`，而`PeriodPair.derivWeierstrassP_sq`是@thm:ell-differential-equation。基本域为`ModularGroup.fd`，而`ModularGroup.exists_smul_mem_fd`是@prop:ell-fundamental-domain的第一个结论。三次曲线由`WeierstrassCurve`表示，带有条件`WeierstrassCurve.IsElliptic`、不变量`WeierstrassCurve.j`和点群`WeierstrassCurve.Affine.Point`。椭圆函数的刘维尔定理和阿贝尔定理，即@thm:ell-rational-in-wp、@thm:ell-addition和@thm:ell-uniformization，尚未收入 Mathlib。

## 链接

A3将格作为群以及诸如$\mathbb{C}/\Lambda$的群的商群来处理。T4讨论有理数域上的椭圆曲线，其中@sec:ell-curves的群运算正是起点。T7讨论模形式，即函数$G_k(\tau)$和$j$所开启的主题。G6将环面作为亏格为$1$的黎曼曲面来处理。
