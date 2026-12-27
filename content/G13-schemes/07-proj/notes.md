---
title: 补充阅读
---

## 历史

Serre 在 1955 年研究了代数闭域上射影空间上的层。在他的论文中，一个函数在$\mathbb{P}^r$上局部可表示为两个同次齐次多项式的分数$P/Q$。多项式环上的分次模给出$\mathbb{P}^r$上的层[@serre1955]。Grothendieck 在《Éléments》第二部分第 2 节中为每个带分次的环定义了齐次素理想谱[@grothendieck1961a]。该部分还包含射影态射（定义 5.5.2）以及“它们是恰当的”这一定理（定理 5.5.3）。它将闭子方案的吹胀定义为 Rees 代数的 Proj（定义 8.1.3）。

《Éléments》将定理 5.6.1 称为“Chow 引理”。Chow 1957 年的论文讨论的是齐次簇的射影嵌入@chow1957。首先发现非射影的恰当簇的是 Nagata：《Éléments》在注 5.5.4 中引用了他的例子。@ex:prj-hironaka中的光滑三维流形出自 Hironaka 关于复流形变形的一篇论文@hironaka1962。

## 后续内容

第八章为每个分次模赋予一个层，闭子方案变为理想层。第九章用线丛描述到$\mathbb{P}^n$的态射，并证明吹胀的万有性质。第十二章将从每个方案到$\mathbb{P}^n$的态射描述为一个函子。Rees 代数见 A7 的第八章。分次环$\bigoplus_n I^n/I^{n + 1}$在那里定义，并在第九章中研究；Hilbert 多项式也在第九章中。消元法见 A7 的第十三章。射影簇、Segre 嵌入以及点处的吹胀见 G7 的第 2、3 和 9 章。

在 Mathlib [@mathlib2026] 中，该方案是`AlgebraicGeometry.Proj`。@thm:prj-proj的同构是`Proj.basicOpenIsoSpec`，到$\operatorname{Spec} S_0$的态射是`Proj.toSpecZero`。该库证明了此态射是分离的，并且当$S_\bullet$是$S_0$上的有限生成代数时，它是恰当的。我们在其中没有找到闭子方案的吹胀。

## 其他书籍

Hartshorne 在第二章第 2 节构造了 Proj，并在第 4 节证明射影态射是恰当的[@hartshorne1977]。他在第 7 节中的吹胀使用了诺特方案上的相干理想层。Vakil 在第四章介绍 Proj，在第二十二章介绍吹胀，并经常比较“射影”的不同定义[@vakil2025]。Görtz 与 Wedhorn 在第 13 章中针对任意基上的准相干分次代数讨论射影态射[@gortzwedhorn2010]。Eisenbud 与 Harris 绘制了许多在$\mathbb{Z}$上的射影方案和吹胀的示意图[@eisenbudharris2000]。Stacks 项目区分“射影”与“H-射影”：后者是@def:prj-projective[@stacksproject2026]。
