---
title: 子空间、积与商
---

取一张纸，将其上边粘贴到底边：得到一个管状表面。然后将这个管状表面弯曲，并将两个端面圆圈粘合在一起：得到一个环面，即环的表面。拓扑学对此给出了精确描述。被粘合的正方形是一个点类集合，它拥有使每个点映射到其类的函数连续的最细拓扑。@fig:spq-opening展示了正方形和环面。

::: figure fig:spq-opening {fig=g1-spq-opening width=1}
(a) 一个标有边记号的正方形：两条边$a$被粘合，使它们的箭头方向一致；两条边$b$也同样粘合。(b) 结果就是环面。边$a$变为绕洞的一个圆，边$b$变为绕管道的一个圆。
:::

这一章用三种方法从旧空间构造新空间。一个空间的子集配上开集的迹，就是一个空间。空间的乘积配上使投影连续的最粗拓扑，就是一个空间。一个空间对等价关系的商配上使商映射连续的最细拓扑，就是一个空间。这些就是第 2 章中的初始拓扑和终拓扑，每一种都有一个泛性质，说明哪些映入或映出它的映射是连续的。

用商空间我们来粘合空间。环面、莫比乌斯带、克莱因瓶和射影平面都源自一个正方形。一个圆盘将其边界收缩到一个点后得到一个球面，两个圆在一点相接形成一个八字形。本章以拓扑群结束，这些群作用于空间，并讨论这些作用的轨道空间。

## 目标

学完本章后，你可以：

- 找出子空间的开集和闭集，并使用子空间拓扑的普遍性质；
- 用基来描述积拓扑和盒拓扑，并判断映入积的映射何时连续；
- 描述商拓扑，证明一个映射是商映射，并利用商的万有性质；
- 通过粘合构造环面、莫比乌斯带、克莱因瓶、射影平面、楔、锥和悬挂。
- 给出拓扑群和轨道空间的例子。

## 预备知识

第一章你需要了解拓扑、闭集、闭包、邻域、收敛性和基（@def:tsp-topology、@def:tsp-closed、@def:tsp-closure、@def:tsp-neighbourhood、@def:tsp-convergence、@def:tsp-basis、@thm:tsp-basis-criterion）。第二章你需要了解连续映射、同胚、嵌入、开映射和闭映射，以及初始拓扑和最终拓扑（@def:tmap-continuous、@def:tmap-homeomorphism、@def:tmap-embedding、@def:tmap-open-map、@thm:tmap-initial-universal、@thm:tmap-final-universal）。F1部分你需要了解等价关系和商集（@def:quotient-set）。N3部分你需要了解度量子空间的开集、乘积度量以及$\mathbb{R}^n$中的紧集（@prop:mtop-relatively-open、@def:ms-product-metric、@thm:cpt-heine-borel）。
