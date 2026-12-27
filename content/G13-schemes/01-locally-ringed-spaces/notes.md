---
title: 补充阅读
---

## 历史

勒雷在1946年关于连续映射同调的简短笔记中引入了层[@leray1946]。他的层给空间的每个闭集赋予一个模。1951年的一次演讲中，卡坦用茎来定义层：一个带有到基空间的投影、且该投影局部是同胚的空间。他把这种定义形式归功于拉扎尔[@cartan1951]。

塞尔在1955年把层引入了代数几何[@serre1955]。他论文中的代数簇是一个带有取值为代数闭域中元素的函数层的空间，由仿射部分粘合而成。格罗滕迪克保留了空间和层，但放弃了“截面是取值为同一域中元素的函数”这一条件[@grothendieck1960]。他书中的预备章介绍了定义在基上的层、层的粘合和环空间。

盖尔范德和柯尔莫哥洛夫在1939年证明，紧豪斯多夫空间由它的连续函数环决定[@gelfandkolmogorov1939]。你在@exr:lrs-gelfand中证明了这一点，那里的点作为极大理想重新出现。

## 它去了哪里

第二章用@thm:lrs-basis在环的谱上定义环层，其中$X_f$是基本开集$D(f)$。第三章定义概形，并用@thm:lrs-glue-spaces粘合它们。第九章的线丛通过单位来粘合，就像@ex:lrs-twisted的层通过符号来粘合一样。第十二章通过映到概形的态射来描述概形，它的起点是@prop:lrs-glue-morphisms。

直接像可能在右边失去精确性（@ex:lrs-not-exact）。体积A10通过层的上同调群来衡量这种损失，其中@exr:lrs-flasque的弗拉克层没有高阶上同调。

在 Mathlib [@mathlib2026] 中，空间上的层是`TopCat.Sheaf`，其茎是`TopCat.Presheaf.stalk`。本章中的空间是`AlgebraicGeometry.RingedSpace`和`AlgebraicGeometry.LocallyRingedSpace`，开集$X_f$是`AlgebraicGeometry.RingedSpace.basicOpen`。环同态要满足的条件是`IsLocalHom`。

## 其他书籍

哈特谢博在第二章第一节中讲述层，在第二节开头讲述局部环空间 [@hartshorne1977]。瓦基尔在第二章中介绍层，并配有大量小练习题 [@vakil2025]。戈尔茨和韦德霍恩在第二章中讲述层与局部环空间，以及环的谱 [@gortzwedhorn2010]。栈项目中的“空间上的层”一章提供了完整的证明，也包括不满足有限交封闭性的基的情况（标签 009H）[@stacksproject2026]。
