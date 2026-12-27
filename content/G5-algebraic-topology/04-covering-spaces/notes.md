---
title: 补充阅读
---

## 历史

覆叠空间来自多值函数的黎曼面，例如$\sqrt{z}$和$\log z$，它们以若干“层”铺在平面上方。庞加莱于1895年定义了基本群@poincare1895，并在单值化工作中利用了这个群与这些曲面之间的联系。魏尔1913年关于黎曼面的书首次给出了覆叠曲面的严格定义，以及@thm:covr-universal的万有覆叠曲面的严格定义。

Tietze于1908年描述了透镜空间@tietze1908，把它们看作由实心透镜在$3$维时粘合而成的空间，并问：两个基本群相同的闭流形是否一定同胚？亚历山大在1919年证明$L(5, 1)$与$L(5, 2)$不同胚，尽管它们的基本群都是$\mathbb{Z}/5$。Reidemeister在1935年的分类中使用了一个新不变量——挠。怀特海德在1941年按同伦等价对它们进行了分类。

Nielsen在1921年证明：自由群的有限生成子群是自由群@nielsen1921。Schreier在1927年把这一结论推广到所有子群@schreier1927，用到了陪集和@prop:covr-schreier的图。Baer与Levi在1936年用覆叠空间给出了证明。Hall在1949年通过群在$n$个点上的传递作用，数出了自由群的有限指数子群@hall1949。Artin在1925年引入了辫群@artin1925。Fox与Neuwirth在1962年证明辫群是构形空间的基本群。Stallings在1983年引入了折叠@stallings1983，并用它重新证明了Howson和Marshall Hall在@exr:covr-stallings-howson中的定理。折叠现在是组合群论的标准算法。

## 它去了哪里

第五章把$\mathbb{R}P^n$和透镜空间构造为CW复形，每个维度恰有一个胞腔。第八章利用这些胞腔计算它们的同调，而同调也无法区分$L(7, 1)$与$L(7, 2)$。第九章计算它们的上同调。第十章证明所有维数下的Borsuk–Ulam定理，用到双覆叠$S^n \to \mathbb{R}P^n$和$\mathbb{R}P^n$的上同调环。@sec:covr-graphs中图的覆叠空间引出了群作用在树上的理论。

在 Mathlib [@mathlib2026] 中，覆叠映射是`IsCoveringMap`。提升的唯一性是`IsCoveringMap.eq_of_comp_eq`，同伦提升是`IsCoveringMap.liftHomotopy`，提升判别法是`IsCoveringMap.existsUnique_continuousMap_lifts_of_range_le`。对纤维的作用是`IsCoveringMap.monodromy`，覆叠变换群是`deck p`。@thm:covr-orbit的第3部分即`IsQuotientCoveringMap.fundamentalGroupEquiv`，它是对反群$G^{\mathrm{op}} \cong G$叙述的。Mathlib没有万有覆叠和分类定理。

## 其他书籍

Hatcher[@hatcher2002, 第1.3节]用同样的万有覆叠空间构造证明了提升判别法和分类定理，并画出了八字图具有$2$层和$3$层的覆叠空间。Massey[@massey1991]完整讲述了覆叠空间及其覆叠变换群，附有大量习题。Fulton[@fulton1995]从去掉一点的平面覆叠空间和黎曼面讲起，这些正是该理论的源头。Stillwell[@stillwell1993]讨论了图的覆叠空间、Nielsen–Schreier定理以及透镜空间及其历史。
