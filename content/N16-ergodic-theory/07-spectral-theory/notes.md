---
title: 补充阅读
---

## 历史

1931年，科普曼将流转化为一组酉算子@koopman1931。一年后，他与冯·诺依曼用无特征值来描述弱混合性@koopmanvonneumann1932。哈尔莫斯与冯·诺依曼于1942年证明了@thm:kpm-halmos-von-neumann@halmosvonneumann1942。赫尔戈茨于1911年发现@thm:kpm-herglotz，适用于实部为正的幂级数@herglotz1911。关于@thm:kpm-wiener，参见维纳的著作@wiener1933。

1927年，维纳研究了序列的谱通过其相关性@wiener1927。在同一论文的第二部分，马勒研究了以二进制表示中1的个数奇偶性构成的序列$2$，并发现了规则@eq:kpm-morse-rules@mahler1927。1938年，维纳与温特纳构造了系数趋于$0$的奇异测度@wienerwintner1938。1967年， Kakutani研究了Thue-Morse型序列的移位@kakutani1967。

## 它去了哪里

第八章定义了熵，它将具有相同算子的系统区分开来。第九章研究同构，第十章研究更一般的因子。Herglotz 定理在 N8 中再次讨论。所有有界正规算子的谱定理见 N12，紧群的特征在 N13 中。关于具有谱测度的随机过程，参见 P4。

也存在具有函数$f$的混合系统，其测度$\sigma_f$无密度，例如某些高斯系统。高斯系统是由圆上的对称测度构成的。详见Cornfeld、Fomin和Sinai著作第14章[@cornfeld1982]。

## 其他书籍

哈洛斯的讲座是一本关于该主题的早期简明著作 [@halmos1956]。沃尔特斯在第二章讨论谱同构，在第三章讨论离散谱 [@walters1982]，科尔内夫、福明和辛钦有一整节专门讲述谱 [@cornfeld1982]。奎费勒的书是关于代换的 [@queffelec2010]。另参见艾恩西德勒与沃德 [@einsiedler2011] 和彼得森 [@petersen1983]。

Mathlib 中的运算符$U_T$是等距映射`MeasureTheory.Lp.compMeasurePreservingₗᵢ`[@mathlib2026]。
