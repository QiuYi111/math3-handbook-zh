---
title: Ext、Tor与扩张
---

代数的各部分都出现两个函子：张量积与$\operatorname{Hom}$。它们在短正合序列中各自丢失一些信息。@fig:exto-opening同时展示了$0 \to \mathbb{Z} \xrightarrow{6} \mathbb{Z} \to \mathbb{Z}/6 \to 0$与群$\mathbb{Z}/4$的这两种损失。本章计算这些损失，即Tor与Ext，并说明它们各自计数的是什么。

::: figure fig:exto-opening {fig=a10-exto-opening width=0.95}
两种损失。左图：$\mathbb{Z}/4$上乘以$6$，核用颜色标出。右图：同态$g\colon \mathbb{Z}/4 \to \mathbb{Z}/6$不能提升到$\mathbb{Z}$，因为$4y = 0$迫使$y = 0$。
:::

Tor度量挠并检验平坦性。$\operatorname{Ext}^1$是由两个给定模构造一个模的所有方式组成的群，$\operatorname{Ext}^n$则对有$n$个中间项的正合序列做同样的事。借助这两者，我们证明：多项式环（$n$个变量）上的每个模都有长度至多$n$的分解；我们还求出带新系数的复形的同调。

## 目标

学完本章后，你可以：

- 由任一变量的分解计算$\operatorname{Tor}$和$\operatorname{Ext}$，并给出有限生成阿贝尔群的全部群。
- 在扩张、它在$\operatorname{Ext}^1$中的类与一个余循环之间往返转换，并把两个扩张相加；
- 用正合序列描述$\operatorname{Ext}^n$的一个元素，并通过拼接做乘法；
- 写出一个序列的Koszul复形，并在多项式环上用它进行计算；
- 求多项式环的整体维数，并证明Hilbert合冲定理；
- 从极小分解读出分次模的贝蒂数和Hilbert级数；
- 使用广泛系数定理与Künneth定理，并说明其中哪些不是自然的。

## 先决条件

第1章至第4章需要：复形的Hom复形、带符号的张量积，以及连接态射（@thm:lexh-long-exact、@prop:lexh-delta-formula）。还需要投射分解与内射分解（@thm:resl-comparison、@thm:resl-horseshoe），以及带维数平移的导出函子（@thm:drvf-long-exact、@prop:drvf-shifting）。A6中我们用到模的张量积、平坦模（@prop:injf-projective-flat）与Baer判别法（@thm:injf-baer）。
