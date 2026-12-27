---
title: 补充阅读
---

## 历史背景

W. Johnson 和 J. Lindenstrauss 于1984年证明了这个引理，这是他们研究利普希茨映射延拓问题时的一步[@johnson1984]。他们的映射是把正交投影到随机子空间后得到的，并进行了缩放，而且常数没有明确给出。P. Frankl 和 H. Maehara 于1988年给出了一个更短的证明，并给出了行数的显式公式[@frankl1988]。W. Hoeffding 关于有界和的不等式发表于1963年[@hoeffding1963]。

P. Indyk 和 R. Motwani 于1998年使用了高斯矩阵，并把引理发展为近似最近邻搜索的工具[@indyk1998]。S. Dasgupta 和 A. Gupta 于2003年给出了随机子空间的初等证明，常数取@thm:jll-lemma[@dasgupta2003]。本章的高斯证明得到同样的常数。同年，D. Achlioptas 证明了符号和稀疏符号同样有效[@achlioptas2003]，N. Ailon 和 B. Chazelle 还提出了快速变换[@ailon2009]。

T. Sarlós 于2006年把引理用于整个子空间，并用草图求解最小二乘和低秩问题[@sarlos2006]。K. Larsen 和 J. Nelson 于2017年证明，无论映射是线性还是非线性，引理的行数在常数因子意义下都是最少的[@larsen2017]。

## 相关内容

核方法一章用随机特征的内积来近似核。分卷C26《随机化数值线性代数》介绍了@sec:jll-sketch中的草图：快速稀疏嵌入、行采样以及低秩逼近的草图。分卷P3《概率论》讨论测度集中现象，本章的尾界由此讲起。

## 其他参考书

R. Vershynin [@vershynin2018] 建立了次高斯变量、网和随机矩阵的理论，包含戈登定理及其在数据科学中的许多应用。A. Blum、J. Hopcroft 和 R. Kannan [@blumhopcroftkannan2020] 在关于高维的一章中证明了引理以及随机向量长度的集中性。N. Halko、P. Martinsson 和 J. Tropp 的综述 [@halko2011] 是随机低秩逼近的标准参考书。
