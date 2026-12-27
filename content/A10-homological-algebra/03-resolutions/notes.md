---
title: 补充阅读
---

## 历史注记

希尔伯特在1890年用自由模分解多项式环上的分次模，并证明了这一分解过程会终止@hilbert1890。本把任意环上的模用自由模分解，并证明了他由此分解定义的同调不依赖于所作的选择@hopf1945。他把这一方法用于群的上同调。贝尔在1940年研究了内射模。他把每个模嵌入一个内射模中，并证明了他的同名判别法@baer1940。投射模出现在稍晚的卡坦与艾伦伯格著作中@cartaneilenberg1956。该书还引入了两个维数。

布赫斯鲍姆把"有足够多的投射对象"和"有足够多的内射对象"作为范畴的公理（@buchsbaum1955）。格罗滕迪克证明了：空间上阿贝尔群的层有足够多的内射对象@grothendieck1957。埃克曼和肖普夫发现了内射包络@eckmannschopf1953。以斯蒂芬·沙努尔命名的引理是@prop:resl-schanuel。韦贝尔写了一部这一领域的历史@weibel1999。

## 本书的走向

第四章把函子用于分解，以@thm:resl-comparison和@thm:resl-horseshoe为基础。第五章从马蹄形的箭头$\theta_1$读出扩张。第十二章以@thm:resl-injective-qis为基础。

Mathlib@mathlib2026包含类`EnoughProjectives`和`EnoughInjectives`，结构`ProjectiveResolution`和`InjectiveResolution`，以及用于@cor:resl-unique的`InjectiveResolution.homotopyEquiv`。它的`projectiveDimension`把值$-\infty$赋给零对象，而我们赋给它$0$。类`IsGrothendieckAbelian`是@def:resl-grothendieck-category。

## 其他书籍

@weibel1994的第2章讲述分解与导出函子。@gelfandmanin2003的第III章通过分解复形引出导出范畴。@kashiwaraschapira2006证明了@thm:resl-grothendieck。
