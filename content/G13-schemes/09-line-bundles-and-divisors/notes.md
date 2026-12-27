---
title: 补充阅读
---

## 历史

戴德金和韦伯用理想建立了单变量代数函数论，方式与代数数论相同@dedekindweber1882。他们的除子是本章的第一类除子：曲线上的点之积。Weil 在任意域上建立了代数几何的基础，引入了抽象簇和交理论@weil1946。Serre 为簇引入了层$\mathcal{O}(n)$，并证明了相干层在充分大的扭转后具有足够多的截面@serre1955。这个定理是@def:lbd-ample的模型。Auslander 和 Buchsbaum 证明了每个正则局部环都有唯一分解@auslanderbuchsbaum1959。因此，在正则概形上，每个 Weil 除子都是 Cartier 除子。

格罗滕迪克在《元素》第二部分给出了通用形式[@grothendieck1961a]。命题4.2.3用可逆商描述了到射影丛的映射，而@thm:lbd-maps是自由模的情形。定义4.4.2和4.5.3引入了非常丰沛和丰沛层，而@thm:lbd-ample包含在命题4.5.10中。克拉伯恩证明了每个阿贝尔群都是某个戴德金整环的类群[@claborn1966]。克莱曼修正了关于非整概形上层$\mathcal{K}$的常见描述[@kleiman1979]。

## 它去了哪里

第十章定义了光滑概形的典范层，它在曲线上的除子就是G7（第九章）的典范除子。第十二章用到一族中纤维上线丛的次数。A10讲层上同调。$\operatorname{Pic}(X)$成为一个上同调群，@eq:lbd-cocycle是它的上循环条件，塞尔准则用上同调的消失来判定丰沛性。

在Mathlib [@mathlib2026]中，`CommRing.Pic`是环的皮卡德群，而对整环来说，`ClassGroup.equivPic`就是@prop:lbd-dedekind。沿余维为1的点的阶是`AlgebraicGeometry.Scheme.ord`。韦伊除子就是`AlgebraicGeometry.AlgebraicCycle.weilDivisors`，它是代数循环的一部分。我们在那里没有找到@thm:lbd-intersection、@thm:lbd-maps、@thm:lbd-ample或锥的类群。

## 其他书籍

哈茨霍恩在第二章第六节讲了除子，在第七节讲了丰沛层[@hartshorne1977]。他的韦伊除子定义在诺特、整、分离、且在余维1处正则的概形上。这样的概形不必是正规的。格茨和韦德霍恩在第十一章讨论除子，在第十三章讨论丰沛层[@gortzwedhorn2010]。瓦基尔给出了许多类群和到射影空间映射的例子[@vakil2025]。艾森伯格在第十一章讲了可逆模和除子的代数[@eisenbud1995]。Stacks Project讨论了不必是诺特的概形上的丰沛层[@stacksproject2026]。
