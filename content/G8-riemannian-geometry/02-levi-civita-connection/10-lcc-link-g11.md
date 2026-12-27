---
title: 由曲率得到的闭形式
---

本节展望特征类。本书后续各节都不使用本节内容。

## 曲率的多项式 {#sec:lcc-g11-link}

由@prop:lcc-bianchi可知，对每个复向量丛$E$，形式$\frac{i}{2\pi} \operatorname{tr} \Omega$是闭的，并且它的类与联络无关。在$\mathbb{C}P^1$上的典范线丛上，由@eq:lcc-tautological-integral可知，其积分为$-1$。对闭定向曲面上的每个复向量丛，这个积分都是整数，这一点由 G11 证明。这个类就是$E$的第一陈类。

迹是矩阵上的多项式$f$的一个例子，它满足$f(a^{-1} B a) = f(B)$。其他例子有$\operatorname{tr}(B^k)$，以及$\det(1 + tB)$的系数。由于$2$-形式彼此可交换，$f(\Omega)$有意义。由比安基恒等式，它是闭的：
$$ d \operatorname{tr}(\Omega^k) = k \operatorname{tr}(d\Omega \wedge \Omega^{k - 1}) = k \operatorname{tr}\big( (\Omega \wedge \omega - \omega \wedge \Omega) \wedge \Omega^{k - 1} \big) = 0 . $$
陈省身和韦伊找到了把$f$映到$f(\Omega)$的类的映射。G11 用它构造向量丛的特征类。再加一个多项式，即反对称矩阵的行列式的平方根，就得到高斯-博内-陈省身定理。
