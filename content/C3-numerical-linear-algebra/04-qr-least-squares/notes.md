---
title: 补充阅读
---

## 历史

E. 施密特于1907年在积分方程研究中提出了他的正交化过程[@schmidt1907]。1958年，A. 豪斯霍尔德用反射法将矩阵三角化[@householder1958]，W. 吉文斯则用平面旋转实现了相同的目的[@givens1958]。G. 戈卢布于1965年使用豪斯霍尔德反射求解最小二乘问题，未使用正规方程[@golub1965b]。同年，P. 布辛格和G. 戈卢布发表了带列主元选择的@sec:qrl-pivoting程序[@businger1965]。

Å. 比约克于1967年证明，修正Gram-Schmidt方法能准确求解最小二乘问题，不过其$Q$会以正比于$\kappa$的方式失去正交性[@bjorck1967]。Å. 比约克和C. 佩奇于1992年通过@thm:qrl-mgs-householder的填充矩阵解释了这一现象[@bjorckpaige1992]。L. 吉罗、J. 朗古、M. 罗兹洛日尼克和J. 范登埃肖夫证明了经典Gram-Schmidt方法的界$u \kappa^{2}$，并表明两遍计算可使正交性接近$u$[@giraud2005; @giraud2005b]。P.-Å. 韦丁给出了@thm:qrl-ls-perturbation背后的伪逆与最小二乘扰动理论[@wedin1973]。

C. 比绍夫和C. 范伦于1987年引入了反射乘积的WY形式[@bischofvanloan1987]。R. 施赖伯和C. 范伦给出了紧凑形式@eq:qrl-wy，它只存储三角矩阵$T$及其旁边的$Y$[@schreibervanloan1989]。P. 洛伊希利于1961年用@exr:qrl-lauchli的矩阵证明了正规方程的失效[@lauchli1961]。W. 卡汉于1966年给出了@def:qrl-kahan-matrix的矩阵[@kahan1966]。T. 陈于1987年提出了秩揭示QR分解这一名称[@chan1987]，M. 顾和S. 艾森斯塔特于1996年给出了带$R_{11}^{-1} R_{12}$界的强形式[@gu1996]。

## 它出现在哪里

第5章从两侧作反射，将$A$化为双对角形式；当$m \gg n$时，先作一次QR分解。第7章用反射将矩阵化为Hessenberg形式，并用@sec:qrl-givens中的旋转运行QR算法：由@exr:qrl-hessenberg-rq得到的乘积$R Q$就是一步无位移迭代。第10章用修正Gram-Schmidt方法，或将经典Gram-Schmidt方法运行两遍，来构造Krylov子空间的正交基；@sec:qrl-gram-schmidt的正交性损失在那里再次出现。第11章用每次一步新增的旋转求解GMRES的小型Hessenberg最小二乘问题。

## 其他书籍

N. 海厄姆[@higham2002，第19章和第20章]证明了豪斯霍尔德QR、吉文斯QR和修正Gram-Schmidt的稳定性，并讨论了扰动理论与最小二乘方法。G. 戈卢布和C. 范伦[@golubvanloan2013，第5章]介绍了反射、旋转、WY形式、列主元选择以及各方法的计算量。L. 特雷费森和D. 鲍[@trefethenbau1997，第7讲至第11讲和第16讲至第19讲]给出了简要介绍。Å. 比约克[@bjorck1996，第1章和第2章]全面讨论了最小二乘问题，包括增广系统和对修正Gram-Schmidt方法的分析。
