---
title: 系统F与参数性
---

在第二章的简单类型λ演算中，布尔值上的恒等函数和数上的恒等函数是两个不同的项；要写一个反转列表的程序，就得为每一种元素类型各写一遍。系统F只需把这样的程序写一次。它加入了类型变量，为类型变量引入λ，并允许把项应用到类型上。恒等函数变成了一个类型为$\forall X.X \to X$的项，我们可以在任何类型上使用它，包括它自己的类型（@fig:sysf-opening）。

::: figure fig:sysf-opening {fig=f7-sysf-opening width=1.0}
一个多态恒等函数在三种类型上的情形。类型为$\forall X.X \to X$的项$\mathrm{id} = \Lambda X.\lambda x{:}X.x$应用到类型$\mathrm{Nat}$、$\mathrm{Bool}$和$\forall X.X \to X$上。每次应用都得到该类型上的恒等函数，第三次应用以$\mathrm{id}$本身为参数。
:::

布尔值、数、积类型、和类型以及列表，都成为由$\to$和$\forall$构成的类型；前驱函数——第二章已证明它无法在简单类型λ演算中定义——现在有了简短的定义。把系统F当作逻辑来读，它就是二阶命题逻辑；其中$\wedge$、$\vee$、$\bot$和$\exists$都由$\to$和$\forall$定义。类型$\forall X.A$对所有类型进行量化，也包括它自身，因此这个演算很强，没有以集合为类型的模型。最后要讲的是雷诺兹的参数性。一个多态类型的项无法查看它被应用到的类型，所以它的类型会给出关于它的定理；例如，类型为$\forall X.X \to X$的每个闭项都是恒等函数。Go 语言包`examples/F7/sysf`负责检查系统F的项，打印它们的推导，以计步的方式对它们做归一化，并检验列表的自由定理。

## 学习目标

学完本章后，你能够：

- 写出系统F中的项并检查它们的类型，说明为什么$\forall$的规则带有一个附加条件；
- 证明系统F的主体归约定理，并把它与 Curry 风格的擦除后的项联系起来；
- 在系统F中编码布尔值、数、积类型、和类型以及列表，并用它们进行计算，包括前驱函数；
- 将系统F视为二阶命题逻辑，并从$\to$和$\forall$中定义联结词；
- 解释非直谓性，既在系统F中，也在 Lean 的`Prop`中；
- 陈述并证明雷诺兹的抽象定理，并从类型导出自由定理。

## 预备知识

你需要第二章的：类型规则（@def:stlc-typing）、替换引理（@prop:stlc-substitution）、主体归约（@thm:stlc-subject-reduction），以及在单一类型上数字的局限（@prop:stlc-no-predecessor）。第三章你需要：证明项（@def:cuho-proof-term）和 Curry–Howard 对应（@thm:cuho-curry-howard）。第一章你需要：替换（@def:ulc-substitution）和 Church–Rosser 定理（@thm:ulc-church-rosser）。F4 你需要：命题即类型（@def:typ-propositions-as-types）和宇宙（@def:typ-universe），F1 你需要关系。链接一节用到 F6 中的自然变换。
