---
title: 补充阅读
---

## 历史

瑞利用试函数的频率给出了弦最低频率的上界，并指出约束会提高频率，附加质量会降低频率@rayleigh1877。里茨取有限多个函数的最佳组合，即@sec:mmax-ritz法@ritz1909。菲舍尔于1905年给出了实二次型的极小极大公式@fischer1905。韦伊于1912年证明了拉普拉斯算子的渐近律@weyl1912；库朗于1920年把极小极大原理用作微分算子的工具，@thm:mmax-bracketing背后的区域比较就源于此@courant1920。坦普尔于1928年求得@thm:mmax-temple的下界@temple1928，加藤于1949年给出了同类的双边界@kato1949。计数引理以格拉兹曼命名。西蒙于1976年证明弱吸引势阱在一维和二维中能产生束缚态，并求出了能量的主项@simon1976。

## 后续内容

第10章在@thm:mmax-coulomb-infinite的基础上求出氢原子的特征值。第11章用@thm:mmax-bracketing的夹逼方法，证明有界区域上狄利克雷拉普拉斯算子的韦伊定律。N11 第8章从紧预解式的情形出发。C3 卷用兰佐斯方法计算特征值，其数值就是@prop:mmax-ritz在 Krylov 子空间上的里茨值。

## 其他书籍

@reedsimon1978证明了下有界算子的极小极大原理，以及韦伊律的狄利克雷–诺伊曼夹逼。@teschl2014在同一情形下证明了极小极大定理。@liebloss2001讨论了变分原理、薛定谔算子的特征值以及氢原子。@franklaptevweidl2022从变分原理和计数函数出发，开始研究利布–瑟林不等式。

Mathlib 包含瑞利商 `ContinuousLinearMap.rayleighQuotient`，特征向量在极值处的情况 `IsSelfAdjoint.hasEigenvector_of_isMaxOn`，以及在有限维情形下的命题 `LinearMap.IsSymmetric.hasEigenvalue_iSup_of_finiteDimensional` 和 `LinearMap.IsSymmetric.hasEigenvalue_iInf_of_finiteDimensional`。它没有关于有下界算子的第 $k$ 个特征值的极小-极大公式，也没有计数函数和 Temple 不等式 [@mathlib2026]。@exr:mmax-lean-top 证明了对称映射的最大瑞利商是一个特征值。
