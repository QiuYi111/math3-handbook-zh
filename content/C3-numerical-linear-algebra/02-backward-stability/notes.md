---
title: 补充阅读
---

## 历史

J. Wilkinson使后向误差分析成为数值线性代数的标准工具。他关于矩阵求逆的论文[@wilkinson1961]表明，带主元的消去法解的是一个邻近的方程组。他1963年的著作[@wilkinson1963]对基本运算做了同样的事，提出了模型@eq:bks-model以及@lem:bks-gamma-rules所汇总的误差界。几年前W. Givens就已用逆误差的思想研究特征值问题，但Wilkinson把它发展成了一种方法。

W. Oettli和W. Prager提出：当数据只精确到给定容差时，近似解与数据相容的条件是什么？他们得出了@thm:bks-oettli-prager[@oettli1964]。三年后，J. Rigal和J. Gachès回答了按范数提出的同一问题[@rigal1967]。这两篇论文都是针对带有测量误差的数据写的，把它们用作检验计算解的手段则是后来的事。

B. Welford曾在一篇短文中给出了方差的更新公式[@welford1962]。T. Chan、G. Golub和R. LeVeque比较了各种方差算法，定义了条件数@eq:bks-variance-kappa，并推荐了修正的两遍算法[@chan1983]。V. Strassen于1969年发表了他的方法[@strassen1969]。其误差分析后来由R. Brent和W. Miller等人给出，@prop:bks-strassen是Higham书中采用的形式。

1985年发布的IEEE标准，由W. Kahan主导设计，确定了二进制格式以及向最近值舍入、遇等值时向偶数舍入的规则。2008年的修订版增加了FMA和半精度格式，2019年的版本是当前最新版本[@ieee2019]。Bfloat16源自机器学习硬件。N. Higham与T. Mary证明了@prop:bks-probabilistic的概率界限[@highammary2019]。随机舍入可追溯到20世纪50年代。神经网络在低精度训练中重新激发了对该方法的兴趣，M. Connolly、N. Higham与T. Mary给出了其概率误差分析[@connollyhighammary2021]。

## 后续内容

第3章把本章的工具用于高斯消元法：LU分解的后向误差取决于增长因子，混合精度下的迭代改进能减小分量形式的后向误差，如@fig:bks-oettli-prager所示。第4章证明Householder QR在范数意义下是后向稳定的，而正规方程法不是。第6章和第7章用残差来度量特征值的后向误差，如@exr:bks-eigen-backward所示。

第9至13章的迭代方法在向后误差足够小时停止。检验$\lVert r \rVert \le \mathrm{tol} \, (\lVert A \rVert \, \lVert x \rVert + \lVert b \rVert)$实际上就是@thm:bks-rigal-gaches的变形。运行误差界又会出现在迭代求解器的误差估计中。

## 其他书籍

N. Higham的著作[@higham2002，第1至4、7、8章]是本章的标准参考：浮点模型、常数$\gamma_n$、求和与内积、线性方程组和三角方程组的后向误差。该书第23章介绍了Strassen方法。G. Golub和C. Van Loan[@golubvanloan2013，第2章]简要给出了浮点模型和矩阵乘法的误差。L. Trefethen和D. Bau[@trefethenbau1997，第13至15讲和第17讲]用记号$O(\epsilon_{\text{machine}})$定义了稳定性和后向稳定性，并在第17讲中证明了回代法的后向稳定性。
