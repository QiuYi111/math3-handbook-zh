---
title: 补充阅读
---

## 历史

复数的第一个几何图景来自挪威测量员卡斯帕·韦塞尔。他于1797年向丹麦皇家科学院提交了论文，该论文于1799年出版[@oconnor2000w]。韦塞尔研究平面上的有向线段。他把这些线段首尾相接来相加，就像第1章讲的那样，并把乘法定义为长度相乘、角度相加[@nahin2010]。也就是说，@thm:polar-product。

韦塞尔用丹麦语写作，他的论文读者很少。让-罗贝尔·阿尔冈于1806年独立发现了同样的图景，卡尔·弗里德里希·高斯则在1831年发表了它[@oconnor2000w]。直到1895年，几乎一个世纪之后，韦塞尔的工作才为人所知，1897年出现了法语译本[@oconnor2000w]。因此，许多书把复平面称为阿尔冈图。

## 它去了哪里

第9章讲一个数自乘许多次。借助@thm:polar-product，幂可以写成简单的极坐标形式，由此得到棣莫弗公式和指数形式$e^{i\theta}$。第10章解$z^n = 1$，并求出正多边形的顶点，它们是某一个数的幂。第11章追踪多项式在绕圆周时的辐角变化，以此证明每个多项式都有根。

在《线性代数A1》中，绕$0$旋转平面是一个线性映射，它的矩阵为
$$ \begin{bmatrix} \cos\alpha & -\sin\alpha \\ \sin\alpha & \cos\alpha \end{bmatrix}. $$
乘以$\cos\alpha + i\sin\alpha$是同一个映射，用一个复数表示。

在本书所用的Lean库中，主辐角是Mathlib的`Complex.arg`。Mathlib证明了它落在$(-\pi, \pi]$内，并把模记作$\lVert z \rVert$。Mathlib还给出了乘积辐角的规则，其中角度按模$2\pi$计算，形式见@rem:polar-arg-product。

## 其他书籍

Needham@needham2023第1章用大量图示把乘法解释为一次转动加一次伸缩，并在复分析中通篇使用这种观点。Andreescu和Andrica@andreescu2005有一章讲三角形式，包含许多关于旋转和正多边形的题目。Nahin@nahin2010详细讲述了韦塞尔和阿尔冈的故事。Stillwell@stillwell2010把几何图景放在代数史的背景中。Coxeter和Greitzer@coxeter1967用平面几何证明了拿破仑定理@exr:polar-napoleon。
