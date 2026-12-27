---
title: 累积层次与反射原理
---

从空集开始。取已有集合的所有子集，再反复这样做，超限多次。在每个极限处，收集到目前为止构建的一切。得到的集合构成累积层次的阶段$V_\alpha$，@fig:cum-opening把它们画成字母V。本章证明，在基础公理下，每个集合都出现在某个阶段。因此，这些阶段给出了整个集合宇宙的图景。

::: figure fig:cum-opening {fig=f3-cum-opening width=0.75}
宇宙$V$画成字母V。序数沿轴向上延伸，阶段$V_\alpha$是$\alpha$水平以下的部分。阶段随$\alpha$增长，每个集合都在某个阶段中。
:::

第10.1节定义阶段，并求出小指标下阶段的大小；$V_\omega$是第一章中的遗传有限集。第10.2节定义集合的秩，即集合首次出现的阶段；第10.3节将基础公理转化为关于$\in$的归纳和递归原理。第10.4节把第二章的数系放入层次中。第10.5节证明：当$\kappa$是不可达基数时，$V_\kappa$是ZFC的模型，所以ZFC不能证明这样的基数存在。第10.6节证明反射原理：每个在$V$中为真的公式，都在某个阶段中为真。第10.7节给出Mathlib中的名称。

## 目标

学完本章后，你可以：

- 用@alg:cum-stage计算小$n$时的阶段$V_n$，以及它们的大小和阿克曼编码；
- 证明每个阶段都是传递的，并且由基础公理可知每个集合都在某个阶段中；
- 手算一个集合的秩和传递闭包，并用@alg:cum-rank和@alg:cum-transitive-closure计算；
- 用$\in$-归纳法证明关于所有集合的命题，用$\in$-递归法定义函数；
- 求$\omega$、$\mathbb{R}$和$\mathcal{P}(\mathbb{R})$所在的阶段，并证明$V_{\omega + \omega}$是策梅洛公理的模型，但不是替换公理的模型；
- 证明对于不可达基数$\kappa$，$V_\kappa$是ZFC的模型，并解释为什么ZFC不证明$\kappa$存在；
- 陈述并证明反射原理，并推出ZFC没有有限条公理；
- 阅读 Mathlib 名称 `ZFSet.vonNeumann`、`ZFSet.rank`、`ZFSet.inductionOn` 和 `Cardinal.IsInaccessible`。

## 先决条件

你需要第一章的公理，特别是基础公理（@def:zfc-foundation、@def:zfc-replacement），以及带阿克曼编码的遗传有限集（@def:zfc-hereditarily-finite、@thm:zfc-ackermann）。你需要第二章的传递集和有序对（@def:zrel-transitive、@def:zrel-kuratowski-pair）。你需要第三章的序数（@def:wo-ordinal、@def:wo-limit），以及第四章关于良基关系的递归（@thm:tfr-recursion、@thm:tfr-recursion-wf、@prop:tfr-epsilon-well-founded）。你还需要第六、八章的贝特数、正则基数和强极限（@def:crd-beth、@def:cof-regular、@def:cof-strong-limit）。第10.5节陈述了F2中的哥德尔第二不完备性定理（@thm:inc-second）。
