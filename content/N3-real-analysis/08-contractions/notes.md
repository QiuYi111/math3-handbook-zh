---
title: 补充阅读
---

## 历史

本章的方法比它的定理更早出现。卡尔·古斯塔夫·雅可比于1845年用迭代法求解最小二乘法的正规方程。他先用一次旋转把对角线元素变大，然后依次对每个方程解出其中的对角元未知数[@jacobi1845]。这就是@sec:cmap-linear的迭代法。埃米尔·皮卡于1890年用逐次逼近法证明微分方程的解存在[@picard1890]。恩斯特·林德洛夫于1894年证明，迭代序列收敛的区间比皮卡得到的更长[@lindelof1894]。伊瓦尔·弗雷德霍姆于1903年用有限线性方程组行列式的极限，求解了第二类积分方程[@fredholm1903]。

斯特凡·巴拿赫在1922年的论文中提出压缩原理，作为定理6，适用于完备赋范空间，并将它应用于积分方程@banach1922。这个证明只用到度量，1930年雷纳托·卡乔波利独立于巴拿赫，给出了完备度量空间中的形式@caccioppoli1930。许多作者称这一结果为巴拿赫-卡乔波利定理。雅采克·雅希姆斯基、伊扎贝拉·尤兹维克和玛乌戈热塔·泰雷佩塔在定理百年综述中讲述了这段历史@jachymski2024。亚当·别莱茨基于1956年引入了@def:cmap-weighted-norm中的加权范数。它使皮卡算子在整个区间上成为压缩映射@bielecki1956。托马斯·格伦沃尔于1919年证明了他的不等式@sec:cmap-parameters@gronwall1919。

约翰·哈钦森于1981年把豪斯多夫距离与压缩映射原理结合起来。他证明了@thm:cmap-hutchinson，并计算了@exr:cmap-self-similar中自相似集的维数[@hutchinson1981]。迈克尔·巴恩斯利和斯蒂芬·登科于1985年提出了迭代函数系统这一名称，并用随机迭代绘制了它们的吸引子[@barnsleydemko1985]。巴恩斯利的书让混沌游戏和蕨类植物广为人知[@barnsley1993]。

迈克尔·埃德尔斯坦于1962年证明了@prop:cmap-edelstein[@edelstein1962]。布劳威尔不动点定理比巴拿赫定理更早。根据上述综述，吕伊岑·布劳威尔于1909年在$\mathbb{R}^3$中证明了球体内的不动点定理，雅克·阿达马一年后对每个维数都给出了证明[@jachymski2024]。布劳威尔后来用映射的度数给出了每个维数的证明[@brouwer1911]。

## 后续去向

N4 第3章在本章的流动（微分方程的解流）以及解对数据的依赖中回顾本章内容。第11章用压缩映射证明 Banach 空间中的反函数定理，做法与 N2 在$\mathbb{R}^n$中相同，并用到@cor:cmap-invertible-open。C1 用压缩原理做不动点迭代，C3 用它处理线性方程组的迭代方法。N7 讨论紧核积分方程，其中 Fredholm 理论对每个$\lambda$成立，并证明 Schauder 不动点定理。G1 用度数证明布劳威尔定理，并给出它在拓扑学中的应用。

## 其他书籍

[@rudin1976, 第9章] 证明完备度量空间中的压缩原理，并用于反函数定理。[@pugh2015, 第4章] 证明连续函数空间中的压缩原理，并应用于微分方程。[@tao2016b, 第6章] 证明压缩原理，并在$\mathbb{R}^n$中用于反函数定理。[@searcoid2006] 在度量空间中证明 Banach 定理，并举例。[@barnsley1993] 详尽讨论 Hausdorff 距离和迭代函数系统，附有大量图片。Mathlib 把压缩映射称为`ContractingWith`，其不动点为`ContractingWith.fixedPoint`。它的性质是`ContractingWith.fixedPoint_isFixedPt`、`ContractingWith.fixedPoint_unique`和`ContractingWith.tendsto_iterate_fixedPoint`。@thm:cmap-banach和@prop:cmap-a-posteriori的界为`ContractingWith.apriori_dist_iterate_fixedPoint_le`和`ContractingWith.dist_fixedPoint_le`。Neumann 级数是`NormedRing.inverse_one_sub`，并用到`summable_geometric_of_norm_lt_one`和`mul_neg_geom_series`。Picard–Lindelöf 定理的假设构成结构`IsPicardLindelof`。Hausdorff 距离是`Metric.hausdorffDist`，非空紧集的空间是`TopologicalSpace.NonemptyCompacts`，由`EMetric.NonemptyCompacts.completeSpace`知其完备 [@mathlib2026]。
