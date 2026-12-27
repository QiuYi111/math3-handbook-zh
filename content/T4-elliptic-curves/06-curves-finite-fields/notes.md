---
title: 补充阅读
---

## 历史

高斯数学日记的最后一项日期为1814年7月9日，其中计算了$x^2 + y^2 + x^2y^2 \equiv 1$在素数$p \equiv 1 \pmod 4$下的解数。加上四个无穷远点后，他的计数为$(A - 1)^2 + B^2 = p + 1 - 2A$；其中$A$和$B$如@sec:ecff-supersingular所定义。这也是$y^2 = x^3 - x$的点数。

埃米尔·阿廷1924年的博士论文研究了$\mathbb{F}_p$上有理函数域的二次扩张，即曲线$y^2 = f(x)$[@artin1924]的函数域。他定义了这些函数域的ζ函数，并在许多例子中验证零点都落在直线$\operatorname{Re} s = \tfrac12$上。赫尔穆特·哈塞于1933年证明了椭圆曲线的情形，并在三篇论文中发表了证明[@hasse1936]。他的证明使用了自同态环，正如@sec:ecff-hasse所做的那样。

马克斯·德林对所有域上的椭圆曲线的自同态环进行了分类[@deuring1941]。他找出了超奇异曲线——它们的自同态可以构成非交换环——并证明了@thm:ecff-deuring。安德烈·韦伊于1948年证明了有限域上每条曲线的黎曼假设，并于1949年提出了关于任意维代数簇的猜想[@weil1949]。

## 后续内容

第7章把群$E(\mathbb{F}_p)$用于密码学和伦斯特拉因数分解法，其中哈塞界控制群的阶。第9章证明@prop:ecff-degree中的结论，所依据的对偶与微分相关结果直接引用。第10章用复乘解释高斯公式$a_p = 2A$。在第12章中，对所有素数$p$取数$a_p$，它们构成$\mathbb{Q}$上曲线的$L$-函数。

## 其他书籍

[@silverman2009，第V章]证明了哈塞界（定理V.1.1），以及椭圆曲线ζ函数的有理性与黎曼假设（第V.2节）。它还给出了超奇异曲线的几种描述（定理V.3.1）。[@silvermantate2015，第4章]在本章层次上计算有限域上的点数，并涉及$\mathbb{Q}$上曲线的约化。

在 Mathlib [@mathlib2026] 中，`WeierstrassCurve.baseChange`把曲线从$\mathbb{F}_q$移到$\mathbb{F}_{q^n}$这样的扩张域上。对于局部域上具有好约化的曲线，`WeierstrassCurve.localPolynomial`是约化曲线在$1 - aT + qT^2$（见@eq:ecff-zeta-rational）中对应的多项式，而`WeierstrassCurve.localEulerFactor`是由它构造的欧拉因子。

## 链接

A5第5章构造有限域与弗罗贝尼乌斯自同构（@def:ffld-frobenius）。A5第12章把$\overline{\mathbb{F}}_p$在$\mathbb{F}_p$上的伽罗瓦群与射有限整数等同，并把弗罗贝尼乌斯自同构的$k$次幂与整数$k$等同（@thm:igal-galois-fp）。T1第2章给出大步小步法（@alg:ord-bsgs），T1第3章给出勒让德符号与欧拉判别法（@thm:qres-euler-criterion）。N5第12章陈述了黎曼ζ函数的黎曼假设，@sec:ecff-zeta则证明了$E$上的类比。
